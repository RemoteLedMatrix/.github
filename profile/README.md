# RemoteLedMatrix

RemoteLedMatrix is a web service for remotely programming small LED displays.
Each display is an ESP32 board with a chain of MAX7219 LED matrices; a typical one has two of them and forms a 16×8 pixel screen.
Instead of reflashing firmware, a user writes a tiny Lua function, previews the animation in the browser and sends it to a board over the internet.

> **Status:** all components are implemented and have been tested together locally, with a real board. The AWS infrastructure is not deployed yet.

---

## Table of Contents

- [Repositories](#repositories)
- [Business Context](#business-context)
- [Glossary](#glossary)
- [Actors](#actors)
- [Use Cases](#use-cases)
- [User Stories](#user-stories)
- [Business Rules](#business-rules)
- [Non-functional Requirements](#non-functional-requirements)
- [Architecture](#architecture)
- [Key Decisions](#key-decisions)
- [Tech Stack](#tech-stack)
- [Contracts Between Services](#contracts-between-services)
- [Pattern Language](#pattern-language)
- [Quick Board Setup](#quick-board-setup)

---

## Repositories

| Repository | What it is | Responsibility |
|------------|------------|----------------|
| [backend](https://github.com/RemoteLedMatrix/backend) | REST API | Manages users and boards, validates and stores patterns, notifies boards |
| [frontend](https://github.com/RemoteLedMatrix/frontend) | Web client | Lets users write, preview and send patterns, shows their boards |
| [authorizer](https://github.com/RemoteLedMatrix/authorizer) | AWS Lambda function | Decides whether a board may connect to AWS IoT Core |
| [board-firmware](https://github.com/RemoteLedMatrix/board-firmware) | ESP32 firmware | Downloads patterns and runs them on the display |
| [setup-script](https://github.com/RemoteLedMatrix/setup-script) | Command line tool | Installs the firmware, registers a board and saves its settings |
| [diagrams](https://github.com/RemoteLedMatrix/diagrams) | PlantUML sources | Diagrams used in this document |

The README of each repository describes its features, setup and design. This document covers what they have in common.

## Business Context

### Problem
Changing what a microcontroller-driven LED display shows normally requires physical access to the device, a development toolchain and a firmware reflash. This makes simple experiments slow and limits who can control the display.

### Solution
RemoteLedMatrix separates the *device* from the *content*:

- the board is flashed once with ready-made firmware that contains a Lua interpreter;
- the content is a **pattern**: a Lua function `f(x, y, context)` that returns `true` if the pixel at column `x`, row `y` should be lit; `context` contains the time and the size of the display;
- the web client lets the user write a pattern and preview it right in the browser;
- the backend stores users, boards and patterns, validates patterns and notifies boards about changes through AWS IoT Core (MQTT); boards then download the code over HTTPS.

Example pattern (moving diagonal stripes):

```lua
function f(x, y, context)
  return (x + y + context.elapsed_millis // 250) % 4 == 0
end
```

### Goals
- Let users change the display content remotely in seconds, without touching the hardware.
- Make setting up a new board a single command.
- Make sure only valid and safe scripts reach the device.
- Let users preview a pattern before sending it to a real board.
- Support displays of different sizes without changing patterns or firmware.
- Let only the owner control a board, and keep device credentials secret.

## Glossary

| Term | Meaning |
|------|---------|
| **Board** | An ESP32 with one or more MAX7219 matrices, registered in its owner's account |
| **Matrix** | An LED module of 8×8 pixels. The number and arrangement of matrices are set during the setup |
| **Board token** | A secret which, together with the board ID, authenticates the board to the API and AWS IoT Core. Issued once when the board is registered and stored on the board; the backend keeps only its hash |
| **Setup script** | A command line tool that installs the firmware, registers the board and saves its settings |
| **Firmware** | A program on the board, the same for all boards. Distributed as a ready-made file through GitHub Releases |
| **Pattern** | A Lua function `f(x, y, context) → boolean` that defines which pixels are lit; `context` contains the time since the pattern started, Unix time and the size of the display |
| **Context** | The third argument of a pattern: a table with values which are the same for all pixels of a frame |
| **Preview** | An animation of a pattern in the browser, for a display size chosen by the user |
| **Frame** | One full image produced by evaluating the pattern for every pixel at a given moment |
| **AWS IoT Core** | The managed MQTT broker of the system; delivers events to boards and authenticates them with the authorizer |
| **Event** | A short MQTT message which tells a board that its pattern has changed or that the board is deleted. Contains no code |

## Actors

| Actor | Description |
|-------|-------------|
| **Guest** | Unauthenticated visitor; can register or log in |
| **User** | Registered person who sets up boards, writes patterns and controls their own boards |
| **Board** | ESP32 device that downloads patterns and renders them on the LED matrices |

## Use Cases

| ID | Use case | Primary actor |
|----|----------|---------------|
| UC-01 | Register an account | Guest |
| UC-02 | Log in / log out | Guest / User |
| UC-03 | Set up a new board | User |
| UC-04 | Change Wi-Fi or display settings of a board, or update its firmware | User |
| UC-05 | Delete a board | User |
| UC-06 | Write a pattern and preview it | User |
| UC-07 | Send a pattern to a board | User |
| UC-08 | Clear the display of a board | User |
| UC-09 | Connect and run the current pattern | Board |
| UC-10 | View my boards, their last activity and current pattern | User |

### UC-03: Set up a new board (detailed)

**Precondition:** the user has an account, the board is connected to their computer over USB, and they have downloaded and configured the setup script.

**Main flow:**
1. The user runs the `setup` command.
2. The script reads the board's memory to check whether it is already set up, and downloads the latest firmware from GitHub Releases.
3. The user logs in with their account credentials, and enters the board name and the display settings.
4. The script installs the firmware and asks for Wi-Fi credentials.
5. The script registers the board. The backend creates it in the user's account and returns `board_id` and the board token.
6. The script saves the token and all settings to the board's memory.
7. The board restarts, connects to Wi-Fi and makes its first request to the backend.
8. The script sees that the board has connected and reports success.

**Alternative flows:**
- **2a. The board is already set up:** the script warns the user and, after a confirmation, deletes the old registration before continuing.
- **3a. Wrong account credentials:** the user can try again, up to three times in total; no board is created.
- **7a. The board does not connect in time:** the script deletes it from the account and offers to enter the Wi-Fi credentials again.

### UC-07: Send a pattern to a board (detailed)

**Precondition:** the user is logged in and the board belongs to their account.

**Main flow:**
1. The user opens a board in the web client, writes a pattern and watches the preview.
2. The user sends the pattern. The web client checks it in the browser first.
3. The backend validates the pattern (syntax, allowed functions, results, size, memory and execution limits).
4. The backend saves the pattern as the board's current pattern and confirms it to the user.
5. The backend publishes a retained `pattern_changed` event to the board's topic in AWS IoT Core.
6. The board receives the event, requests a temporary link from the API and downloads the pattern.
7. The board replaces the previous pattern and starts rendering the new one.

**Alternative flows:**
- **2a, 3a. Validation fails:** the user sees an error description, and the previous pattern stays on the board.
- **6a. Board is offline:** the pattern stays stored as current, and the board downloads it as soon as it reconnects.

### UC-09: Connect and run the current pattern (detailed)

1. The board connects to Wi-Fi, and then to AWS IoT Core over TLS using its ID and token.
2. AWS IoT Core calls the authorizer, which verifies the credentials with the backend and returns a policy for this board.
3. The board subscribes to its own topic; the policy denies access to any other board's topics.
4. The board requests its current pattern from the API and downloads it. This happens as soon as it is connected to Wi-Fi, and again after the subscription. If there is no pattern, the display stays off.
5. The board evaluates `f(x, y, context)` for all pixels on every frame and updates the display.
6. The board keeps running the pattern until a new one arrives, even if the connection is lost.

**Alternative flows:**
- **2a. The authorizer or the API is unavailable:** the connection is denied, and the board tries again with a growing pause.
- **4a. The board has been deleted:** the API rejects its credentials, and the board erases its settings and waits for a new setup.
- **5a. The pattern fails:** the board turns off the display and waits for the next pattern.

## User Stories

**US-01: Account**
As a guest, I want to create an account and log in, so that I can manage boards and patterns.
- *Acceptance:* registration requires a unique email and a password of at least 8 characters; after logging in I can see my boards.

**US-02: One-command setup**
As a user, I want to set up a new board with a single script, so that I don't have to compile firmware or handle credentials manually.
- *Acceptance:* after the script finishes, the board is connected and appears in my account. The board token is saved only to the board and is not written to files on my computer.

**US-03: Changing settings**
As a user, I want to change the Wi-Fi network, the display arrangement or the firmware of my board, so that I don't have to register it again.
- *Acceptance:* the board keeps its registration and current pattern.

**US-04: Display size**
As a user, I want to build a display from any number of matrices, so that I am not limited to one size.
- *Acceptance:* the size and arrangement are set by the setup script; the same pattern works on displays of different sizes.

**US-05: Preview**
As a user, I want to preview my pattern before sending it, so that I can check it without a real device.
- *Acceptance:* the preview is updated as I type, its size can be changed up to 32×32, and it can be paused and rewound.

**US-06: Validation feedback**
As a user, I want clear error messages when my pattern is invalid, so that I can fix it quickly.
- *Acceptance:* syntax errors, forbidden functions, oversized scripts and scripts that use too much memory or run too long are rejected with an explanation.

**US-07: Send to board**
As a user, I want to send a pattern to a board with one click, so that the display changes within seconds.
- *Acceptance:* a valid pattern appears on a connected board within a few seconds.

**US-08: Offline delivery**
As a user, I want a board that was offline to pick up the latest pattern when it reconnects, so that I don't have to resend it.

**US-09: Board information**
As a user, I want to see when each of my boards last requested its pattern and when the pattern was changed, so that I know whether it has been picked up.

**US-10: Safe execution**
As a user, I want the board to receive only validated scripts and to survive any error in them, so that a bad script cannot crash or hang the device.

**US-11: Deleting a board**
As a user, I want to delete a board from my account, so that it can no longer connect and can be set up again.
- *Acceptance:* the board token stops working, and the board erases its settings.

## Business Rules

- **BR-01:** A board belongs to exactly one user, the one who set it up. Other users cannot see or control it.
- **BR-02:** User and board credentials are separate: a board token gives no access to the account, and a user's token cannot be used in place of a board token.
- **BR-03:** A board token is issued only once. If it is lost, the board has to be set up again.
- **BR-04:** A board can subscribe only to its own topic. Only the backend can publish events.
- **BR-05:** A board runs exactly one pattern at a time, until a new one replaces it or the pattern is deleted.
- **BR-06:** A pattern is never delivered to a board without passing server-side validation.
- **BR-07:** Patterns run in a sandbox: no file, OS, network or module-loading access. The source code is limited to 4096 bytes, memory to 48 KB and each call to 10,000 Lua instructions. These limits are the same on the server, in the preview and on boards.
- **BR-08:** A pattern is not tied to one display size: it gets the actual size from the board. The server does not know it.
- **BR-09:** Deleting a board also deletes its pattern and makes its token invalid.

## Non-functional Requirements

- The system is designed to run on AWS: the API on EC2 behind a load balancer, the web client on S3 and CloudFront, and the authorizer on Lambda.
- The API is stateless, so it can run on several instances at once. It is documented in Swagger UI.
- In AWS, all connections of users and boards are encrypted with TLS. Boards verify server certificates and need no client certificates.
- Users and boards are stored in Amazon Aurora, and source code of patterns in Amazon S3.
- Passwords and tokens are stored only as hashes. Access tokens of users live for 15 minutes, and refresh tokens can be used only once.
- The number of requests is limited for each user and IP address.
- Delivery from sending a pattern to the display takes no more than a few seconds when the board is online.
- The board keeps working without a connection and reconnects automatically.
- The board gets the current time over NTP. Only patterns use it: nothing else depends on the clock.

## Architecture

### System Context
![System Context diagram](https://raw.githubusercontent.com/RemoteLedMatrix/diagrams/main/system_context_diagram.png)

### Containers
![Container diagram](https://raw.githubusercontent.com/RemoteLedMatrix/diagrams/main/container_diagram.png)

## Key Decisions

- **The device is separated from the content.** The firmware is the same for all boards and is installed once. Everything specific to a board is in its settings, and everything specific to the picture is in the pattern.
- **A pattern is a function, not a list of frames.** It takes a few hundred bytes, never ends, needs no connection while it runs and adapts to the size of the display.
- **MQTT only notifies, HTTPS delivers.** Events contain no code. A board gets its pattern in the same way after an event, a restart or a week offline, so there is no separate logic for catching up. A lost or repeated event does no harm.
- **Patterns are stored in S3 and downloaded directly from it.** The API only checks the board and issues a temporary link, so the code does not pass through it.
- **Boards use a token, not a certificate.** The same ID and token work for the API and for AWS IoT Core. The authorizer makes this possible, and no certificates have to be issued or revoked. The cost is that new MQTT connections depend on the API being available.
- **The API is the only place with access to user data.** The authorizer, boards and the web client have no access to the database and ask the API.
- **Patterns are checked three times.** The browser gives a quick answer, the server makes the decision, and the board protects itself from what could not be foreseen, such as another display size.
- **The preview works in the browser.** It responds while the user is typing and does not load the server.
- **The server does not know the size of displays.** Only the board knows how its matrices are connected, and it passes the size to the pattern.

## Tech Stack

| Area | Technologies |
|------|--------------|
| **API** | Python 3.14, FastAPI, SQLAlchemy 2, Alembic, Pydantic 2 |
| **Web client** | React 19, TypeScript, Vite, TanStack Query, CodeMirror 6 |
| **Firmware** | C++, ESP-IDF 5.5, FreeRTOS |
| **Setup script** | Python 3.14, esptool, httpx, Pydantic 2 |
| **Authorizer** | Python 3.14, AWS Lambda, boto3 |
| **Patterns** | Lua 5.4: lupa on the server, wasmoon in the browser, the original C sources on the board |
| **Data** | Amazon Aurora PostgreSQL, Amazon S3, Amazon ElastiCache |
| **Messages** | MQTT, AWS IoT Core |
| **Local replacements of AWS** | PostgreSQL, SeaweedFS, Redis and Mosquitto in Docker |
| **Tests** | pytest, Vitest, C++ tests of the firmware which run on a computer |
| **Releases of the firmware** | GitHub Actions, GitHub Releases |

## Contracts Between Services

The repositories share no code, so some things must be the same in several of them. When one of them is changed, the others must be changed too.

| What | Where | What happens if it differs |
|------|-------|----------------------------|
| Functions available to patterns, limits and fields of `context` | `backend`, `frontend`, `board-firmware` | The preview does not match the display, or an accepted pattern fails on the board |
| REST API: paths, fields and error codes | `backend`; `frontend`, `setup-script`, `board-firmware` and `authorizer` use it | Requests fail |
| The `Invalid board credentials` error text | `backend`, `board-firmware` | A deleted board does not erase its settings |
| MQTT topic `boards/{board_id}/events` and names of events | `backend`, `board-firmware`; `authorizer` allows access to the topic | Boards do not learn about changes |
| Address, size and keys of the `nvs` settings partition | `setup-script`, `board-firmware` | A board does not see its settings |
| The name of the release file, `firmware.bin` | `board-firmware`, `setup-script` | The firmware cannot be downloaded |

Some values are set in the configuration of several services:

| Value | Where |
|-------|-------|
| API key of the authorizer | `API_KEY` in `backend`, and the same key in `authorizer` |
| Address of the API | `VITE_API_URL` in `frontend`, `API_URL` in `authorizer` and `setup-script`, which also saves it to boards |
| Address of the web client | `CORS_ORIGINS` in `backend` |
| Address of the MQTT broker | `BROKER_URI` in `backend`, `MQTT_URI` in `setup-script`, which also saves it to boards |
| Name of the authorizer | AWS IoT Core, and `MQTT_AUTHORIZER` in `setup-script` |

The Lua sandbox has one intended difference: on the board, the depth of nested C calls is limited to 60 instead of 200, because of the stack size.

## Pattern Language

A pattern is written in Lua 5.4 and must define a global function `f`:

```lua
function f(x, y, context)
  return (x + y + context.elapsed_millis // 250) % 4 == 0
end
```

It is called for every pixel of every frame and must return a boolean: `true` if the pixel is lit. Numbers and `nil` are errors.

### Arguments

| Argument | Value |
|----------|-------|
| `x` | Column, from 0, left to right |
| `y` | Row, from 0, top to bottom |
| `context.elapsed_millis` | Milliseconds since the pattern started |
| `context.unix_millis` | Unix time in milliseconds, UTC; 0 until the board knows the time |
| `context.display_width` | Width of the display in pixels |
| `context.display_height` | Height of the display in pixels |

All values are integers. `context` is the same for all pixels of a frame. There is no time zone setting: a pattern adds the offset itself, for example `3 * 3600 * 1000` for UTC+3.

### Available Functions

| Library | Functions |
|---------|-----------|
| Basic | `assert` `error` `ipairs` `next` `pairs` `select` `tonumber` `tostring` `type` |
| `math` | `abs` `acos` `asin` `atan` `ceil` `cos` `deg` `exp` `floor` `fmod` `huge` `log` `max` `maxinteger` `min` `mininteger` `modf` `pi` `rad` `random` `sin` `sqrt` `tan` `tointeger` `type` `ult` |
| `string` | `byte` `char` `format` `len` `lower` `rep` `reverse` `sub` `upper` |
| `table` | `concat` `insert` `pack` `remove` `sort` `unpack` |

Nothing else is available, including `print`, `pcall`, `require`, `os`, `io` and search in strings.

### Limits

| Limit | Value |
|-------|-------|
| Source code | 4096 bytes |
| Memory | 48 KB |
| Lua instructions per call of `f`, and for the code outside of it | 10,000 |

### Rules

- Code outside of `f` runs once, when the pattern is loaded. It is a good place for tables with data.
- The picture must depend only on the arguments. The number and order of calls are not guaranteed, so do not keep the state of the animation in variables.
- A pattern can run on a display of any size. Use `context.display_width` and `context.display_height` instead of fixed numbers.

### Examples

A frame around the display which blinks every half a second:

```lua
function f(x, y, context)
  local on_edge = x == 0 or y == 0
    or x == context.display_width - 1 or y == context.display_height - 1

  return on_edge and context.elapsed_millis // 500 % 2 == 0
end
```

A bar which fills the display every minute, in step with a real clock:

```lua
function f(x, y, context)
  return x < context.unix_millis % 60000 * context.display_width // 60000
end
```

A moving wave:

```lua
function f(x, y, context)
  local angle = x * math.pi / 8 + context.elapsed_millis * math.pi / 1250
  local middle = (context.display_height - 1) / 2

  return math.abs(y - middle - middle * math.sin(angle)) < 0.8
end
```

## Quick Board Setup

These commands download the [setup script](https://github.com/RemoteLedMatrix/setup-script) to a temporary folder, run it and delete the folder afterwards, even if the setup fails. They need [git](https://git-scm.com/) and [uv](https://docs.astral.sh/uv/), a board connected over USB and an account created in the web client.

Replace the addresses with the ones of your server. For Mosquitto, use `mqtt://<host>:1883` and leave `MQTT_AUTHORIZER` empty.

**Bash**

```bash
(d=$(mktemp -d) && trap 'rm -rf "$d"' EXIT && git clone -q --depth 1 https://github.com/RemoteLedMatrix/setup-script "$d" && printf '%s\n' "API_URL=https://api.example.com" "MQTT_URI=mqtts://prefix-ats.iot.eu-north-1.amazonaws.com:443" "MQTT_AUTHORIZER=board-auth" "FIRMWARE_REPOSITORY=RemoteLedMatrix/board-firmware" > "$d/.env" && uv run --no-cache --no-dev --project "$d" "$d/main.py" setup)
```

**PowerShell**

```powershell
& { $d = Join-Path $env:TEMP "setup-script-$(New-Guid)"; try { git clone -q --depth 1 https://github.com/RemoteLedMatrix/setup-script $d; if ($?) { Set-Content "$d\.env" "API_URL=https://api.example.com", "MQTT_URI=mqtts://prefix-ats.iot.eu-north-1.amazonaws.com:443", "MQTT_AUTHORIZER=board-auth", "FIRMWARE_REPOSITORY=RemoteLedMatrix/board-firmware"; uv run --no-cache --no-dev --project $d "$d\main.py" setup } } finally { Remove-Item $d -Recurse -Force -ErrorAction SilentlyContinue } }
```

To run another command, replace `setup` at the end with `reset-wifi`, `reset-display`, `reflash` or `unregister`.
