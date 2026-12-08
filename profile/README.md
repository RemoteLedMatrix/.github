# RemoteLedMatrix

RemoteLedMatrix is a web service for remotely programming small LED displays.
Each display is an ESP32 board with two MAX7219 LED matrices forming a 16×8 pixel screen.
Instead of reflashing firmware, a user writes a tiny Lua function in the browser, previews the animation, and sends it to a board over the internet.

The project consists of two repositories:
- **Producer**: the backend (FastAPI, ASGI) with the web interface, deployed on AWS;
- **Consumer**: the ESP32 firmware and the provisioning script.

## Business Context

### Problem
Changing what a microcontroller-driven LED display shows normally requires physical access to the device, a development toolchain and a firmware reflash. This makes simple experiments slow and limits who can control the display.

### Solution
RemoteLedMatrix separates the *device* from the *content*:

- the board is flashed once with fixed firmware that contains a Lua interpreter;
- the content is a **pattern**: a Lua function `f(x, y, t)` that returns `true` if the pixel at column `x`, row `y` should be lit at time `t` (milliseconds);
- the server stores users and boards, validates patterns, renders previews and delivers patterns to boards via MQTT.

Example pattern (moving diagonal stripes):

```lua
function f(x, y, t)
  return (x + y + math.floor(t / 250)) % 4 == 0
end
```

### Goals
- Let users change the display content remotely in seconds, without touching the hardware.
- Make setting up a new board a single command.
- Make sure only valid and safe scripts reach the device.
- Let users see the result in the browser before sending it to a real board.
- Control who can use a board with a shareable access key, while keeping device credentials secret.

### System Overview

```mermaid
flowchart LR
    U[User / Browser] -- HTTPS --> B[Backend<br/>FastAPI]
    B --> DB[(Database)]
    B -- publish pattern --> M[MQTT Broker]
    M -- auth / ACL check --> B
    M -- deliver pattern --> E[ESP32 Board<br/>16×8 LED]
    E -- status --> M
```

## Glossary

| Term | Meaning |
|------|---------|
| **Board** | An ESP32 with two MAX7219 matrices (16×8 pixels) connected to the server via MQTT |
| **Device secret** | A long random password stored only in the board's firmware config and, hashed, on the server. The board uses it to authenticate to the MQTT broker. It is never shown to users |
| **Access key** | A short shareable code for a board. Anyone who enters it can add the board to their account and control it |
| **Provisioning script** | A script in the consumer repository that registers a new board on the server, generates the firmware config and flashes the board |
| **Pattern** | A Lua function `f(x, y, t) → boolean` that defines which pixels are lit; `t` is time in milliseconds since the pattern started |
| **Preview** | A server-side simulation of a pattern rendered as an animation in the browser |
| **Frame** | One full 16×8 image produced by evaluating the pattern for every pixel at a given `t` |

## Actors

| Actor | Description |
|-------|-------------|
| **Guest** | Unauthenticated visitor; can register or log in |
| **User** | Registered person who sets up boards, writes patterns and controls boards |
| **Board** | ESP32 device that receives patterns and renders them on the LED matrix |
| **MQTT Broker** | Delivers messages between the backend and boards; asks the backend to authenticate every client |

## Use Cases

| ID | Use case | Primary actor |
|----|----------|---------------|
| UC-01 | Register an account | Guest |
| UC-02 | Log in / log out | Guest / User |
| UC-03 | Provision a new board | User |
| UC-04 | Add a board to my account using its access key | User |
| UC-05 | Remove a board from my account | User |
| UC-06 | Write a pattern and preview it | User |
| UC-07 | Send a pattern to a board | User |
| UC-08 | Connect to the server and run the current pattern | Board |
| UC-09 | View my boards, their online status and current pattern | User |
| UC-10 | Regenerate a board's access key | User (board creator) |

### UC-03: Provision a new board (detailed)

**Precondition:** the user has an account, the ESP32 is connected to their computer over USB, and they have cloned the consumer repository.

**Main flow:**
1. The user runs the provisioning script.
2. The script asks for Wi-Fi credentials and the user's account credentials.
3. The script calls the backend to register a new board.
4. The backend creates the board and returns its `board_id`, `device_secret` and `access_key`. The board is added to the user's account.
5. The script generates a local firmware config (excluded from git) and flashes the board.
6. The board boots, connects to Wi-Fi and the MQTT broker, and appears as online in the web interface.
7. The script prints the access key so that the user can share it.

**Alternative flows:**
- **3a. Wrong account credentials:** the script stops; no board is created.
- **5a. Flashing fails:** the board already exists on the server, and the user can re-run flashing with the same config.

### UC-07: Send a pattern to a board (detailed)

**Precondition:** the user is logged in and the board is in their account.

**Main flow:**
1. The user picks a board and enters or edits a pattern.
2. The user clicks **Send**.
3. The backend validates the pattern (syntax, allowed functions, size and execution-time limits).
4. The backend saves the pattern as the board's current pattern.
5. The backend publishes the pattern to the board's MQTT topic as a retained message.
6. The board receives the pattern, replaces the previous one and starts rendering it.
7. The user sees a confirmation in the UI.

**Alternative flows:**
- **3a. Validation fails:** the backend rejects the pattern, shows the error to the user, and nothing is sent to the board.
- **6a. Board is offline:** the pattern stays stored as current; the broker delivers it as soon as the board reconnects.

### UC-08: Connect and run the current pattern (detailed)

1. The board connects to the MQTT broker with `board_id` as username and `device_secret` as password.
2. The broker asks the backend to verify the credentials and accepts the connection.
3. The board subscribes to its own pattern topic; the broker allows only this board's topic.
4. The board receives the current (retained) pattern.
5. The board evaluates `f(x, y, t)` for all 128 pixels on every frame and updates the display.
6. The board keeps running the pattern until a new one arrives.
7. If the board disconnects, the broker publishes its offline status automatically.

## User Stories

**US-01: Account**
As a guest, I want to create an account and log in, so that I can manage boards and patterns.
- *Acceptance:* registration requires a unique username/email and password; after logging in I see my dashboard.

**US-02: One-command setup**
As a user, I want to set up a new board with a single script, so that I don't have to edit config files or handle secrets manually.
- *Acceptance:* after the script finishes, the board is flashed, appears in my list as online, and I get its access key. No secrets are written to tracked files in the repository.

**US-03: Add a board by access key**
As a user, I want to add a board by entering its access key, so that I can control a board that someone shared with me.
- *Acceptance:* a valid key adds the board to my list; an invalid key shows an error.

**US-04: Regenerate access key**
As the creator of a board, I want to regenerate its access key, so that I can stop new people from adding the board after the key has leaked.
- *Acceptance:* the old key no longer works for adding the board; the board does not need to be reflashed.

**US-05: Preview**
As a user, I want to see an animated preview of my pattern in the browser, so that I can check it before sending it to a real device.
- *Acceptance:* the preview shows a 16×8 grid animated over time and matches what the board will display.

**US-06: Validation feedback**
As a user, I want clear error messages when my pattern is invalid, so that I can fix it quickly.
- *Acceptance:* syntax errors, forbidden functions, oversized scripts and scripts that run too long are rejected with an explanation.

**US-07: Send to board**
As a user, I want to send a pattern to a board with one click, so that the display changes within seconds.
- *Acceptance:* a valid pattern appears on an online board within a few seconds.

**US-08: Offline delivery**
As a user, I want a board that was offline to pick up the latest pattern when it reconnects, so that I don't have to resend it.

**US-09: Board status**
As a user, I want to see whether each of my boards is online and which pattern it is running, so that I know what is on the display.

**US-10: Safe execution**
As a user, I want the board to receive only validated scripts, so that a bad script cannot crash or hang the device.

## Business Rules

- **BR-01:** Each board has two separate secrets. The **device secret** authenticates the board to the broker and is never shown to users. The **access key** is the shareable credential for people.
- **BR-02:** Any user who enters a board's access key gets full control over that board.
- **BR-03:** Several users can control the same board. The most recently sent pattern wins.
- **BR-04:** Only the creator of a board can regenerate its access key. Users who already added the board keep access.
- **BR-05:** A board can subscribe only to its own topic. Only the backend can publish patterns.
- **BR-06:** A board runs exactly one pattern at a time, until a new one replaces it.
- **BR-07:** A pattern is never delivered to a board without passing server-side validation.
- **BR-08:** Patterns run in a sandbox: no file, OS, network or module-loading access; limited size and execution time per frame.

## Non-functional Requirements

- The backend (FastAPI) is deployed on AWS and reachable over HTTPS.
- Backend and boards communicate via an MQTT broker over TLS.
- The broker delegates authentication and topic access control to the backend.
- Users, boards and patterns are stored in a database; device secrets and passwords are stored only as hashes.
- Delivery from **Send** to the display takes no more than a few seconds when the board is online.