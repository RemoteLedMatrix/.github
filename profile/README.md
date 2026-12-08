# RemoteLedMatrix

RemoteLedMatrix is a web service for remotely programming small LED displays.
Each display is an ESP32 board with two MAX7219 LED matrices forming a 16×8 pixel screen.
Instead of reflashing firmware, a user writes a tiny Lua function, previews the animation and sends it to a board over the internet through a REST API.

The project consists of two repositories:
- **Producer**: the backend (FastAPI, ASGI) with a REST API and Swagger UI, deployed on AWS;
- **Consumer**: the ESP32 firmware and the provisioning script.

## Business Context

### Problem
Changing what a microcontroller-driven LED display shows normally requires physical access to the device, a development toolchain and a firmware reflash. This makes simple experiments slow and limits who can control the display.

### Solution
RemoteLedMatrix separates the *device* from the *content*:

- the board is flashed once with fixed firmware that contains a Lua interpreter;
- the content is a **pattern**: a Lua function `f(x, y, t)` that returns `true` if the pixel at column `x`, row `y` should be lit at time `t` (milliseconds);
- the backend stores users and boards, validates patterns, renders previews and delivers patterns to boards through AWS IoT Core (MQTT).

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
- Let users preview a pattern before sending it to a real board.
- Control who can use a board with a shareable access key, while keeping device credentials secret.

## Glossary

| Term | Meaning |
|------|---------|
| **Board** | An ESP32 with two MAX7219 matrices (16×8 pixels) connected to AWS IoT Core via MQTT |
| **Device certificate** | An X.509 certificate and private key issued by AWS IoT Core for one board. Stored only in the board's firmware config; the board uses it to authenticate. Never shown to users or stored by the backend |
| **Access key** | A short shareable code for a board. Anyone who enters it can add the board to their account and control it |
| **Provisioning script** | A script in the consumer repository that registers a new board, generates the firmware config and flashes the board |
| **Pattern** | A Lua function `f(x, y, t) → boolean` that defines which pixels are lit; `t` is time in milliseconds since the pattern started |
| **Preview** | A server-side simulation of a pattern, returned by the API as a sequence of frames |
| **Frame** | One full 16×8 image produced by evaluating the pattern for every pixel at a given `t` |

## Actors

| Actor | Description |
|-------|-------------|
| **Guest** | Unauthenticated visitor; can register or log in |
| **User** | Registered person who sets up boards, writes patterns and controls boards |
| **Board** | ESP32 device that receives patterns and renders them on the LED matrix |
| **AWS IoT Core** | External managed MQTT broker; registers boards, issues certificates, authenticates boards and delivers messages |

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
| UC-08 | Connect and run the current pattern | Board |
| UC-09 | View my boards, their online status and current pattern | User |
| UC-10 | Regenerate a board's access key | User (board creator) |

### UC-03: Provision a new board (detailed)

**Precondition:** the user has an account, the ESP32 is connected to their computer over USB, and they have cloned the consumer repository.

**Main flow:**
1. The user runs the provisioning script.
2. The script asks for Wi-Fi credentials and the user's account credentials.
3. The script calls the backend to register a new board.
4. The backend creates the board, registers it as a thing in AWS IoT Core, obtains a device certificate and attaches a policy that limits the board to its own topics.
5. The backend returns `board_id`, the device certificate with its private key and the `access_key`. The private key is not stored on the server. The board is added to the user's account.
6. The script generates a local firmware config (excluded from git) and flashes the board.
7. The board boots, connects to Wi-Fi and AWS IoT Core, and is shown as online by the API.
8. The script prints the access key so that the user can share it.

**Alternative flows:**
- **3a. Wrong account credentials:** the script stops; no board is created.
- **6a. Flashing fails:** the board already exists on the server, and the user can re-run flashing with the same config.

### UC-07: Send a pattern to a board (detailed)

**Precondition:** the user is logged in and the board is in their account.

**Main flow:**
1. The user picks a board and submits a pattern.
2. The backend validates the pattern (syntax, allowed functions, size and execution-time limits).
3. The backend saves the pattern as the board's current pattern.
4. The backend publishes the pattern to the board's topic in AWS IoT Core as a retained message.
5. The board receives the pattern, replaces the previous one and starts rendering it.
6. The API confirms that the pattern was sent.

**Alternative flows:**
- **2a. Validation fails:** the backend rejects the pattern with an error description, and nothing is sent to the board.
- **5a. Board is offline:** the pattern stays stored as current; AWS IoT Core delivers it as soon as the board reconnects.

### UC-08: Connect and run the current pattern (detailed)

1. The board connects to AWS IoT Core over TLS using its device certificate.
2. AWS IoT Core verifies the certificate and its policy, and accepts the connection.
3. The board subscribes to its own pattern topic; the policy denies access to any other board's topics.
4. The board receives the current (retained) pattern.
5. The board evaluates `f(x, y, t)` for all 128 pixels on every frame and updates the display.
6. The board keeps running the pattern until a new one arrives.
7. AWS IoT Core publishes connect / disconnect events, which the backend uses to track the board's online status.

## User Stories

**US-01: Account**
As a guest, I want to create an account and log in, so that I can manage boards and patterns.
- *Acceptance:* registration requires a unique username/email and password; after logging in I can call the protected API endpoints.

**US-02: One-command setup**
As a user, I want to set up a new board with a single script, so that I don't have to edit config files or handle certificates manually.
- *Acceptance:* after the script finishes, the board is flashed, shown as online, and I get its access key. No secrets are written to tracked files in the repository.

**US-03: Add a board by access key**
As a user, I want to add a board by entering its access key, so that I can control a board that someone shared with me.
- *Acceptance:* a valid key adds the board to my list; an invalid key returns an error.

**US-04: Regenerate access key**
As the creator of a board, I want to regenerate its access key, so that I can stop new people from adding the board after the key has leaked.
- *Acceptance:* the old key no longer works for adding the board; the board does not need to be reflashed.

**US-05: Preview**
As a user, I want to preview my pattern before sending it, so that I can check it without a real device.
- *Acceptance:* the API returns the 16×8 frames of the pattern over a given time range, and they match what the board will display.

**US-06: Validation feedback**
As a user, I want clear error messages when my pattern is invalid, so that I can fix it quickly.
- *Acceptance:* syntax errors, forbidden functions, oversized scripts and scripts that run too long are rejected with an explanation.

**US-07: Send to board**
As a user, I want to send a pattern to a board with one request, so that the display changes within seconds.
- *Acceptance:* a valid pattern appears on an online board within a few seconds.

**US-08: Offline delivery**
As a user, I want a board that was offline to pick up the latest pattern when it reconnects, so that I don't have to resend it.

**US-09: Board status**
As a user, I want to see whether each of my boards is online and which pattern it is running, so that I know what is on the display.

**US-10: Safe execution**
As a user, I want the board to receive only validated scripts, so that a bad script cannot crash or hang the device.

## Business Rules

- **BR-01:** Each board has two separate credentials. The **device certificate** authenticates the board to AWS IoT Core and is never shown to users. The **access key** is the shareable credential for people.
- **BR-02:** Any user who enters a board's access key gets full control over that board.
- **BR-03:** Several users can control the same board. The most recently sent pattern wins.
- **BR-04:** Only the creator of a board can regenerate its access key. Users who already added the board keep access.
- **BR-05:** A board can subscribe only to its own topic. Only the backend can publish patterns.
- **BR-06:** A board runs exactly one pattern at a time, until a new one replaces it.
- **BR-07:** A pattern is never delivered to a board without passing server-side validation.
- **BR-08:** Patterns run in a sandbox: no file, OS, network or module-loading access; limited size and execution time per frame.

## Non-functional Requirements

- The backend (FastAPI) is deployed on AWS and reachable over HTTPS; the API is documented and usable through Swagger UI.
- Backend and boards communicate through AWS IoT Core over MQTT with TLS.
- Boards authenticate with per-device X.509 certificates; IoT policies restrict each board to its own topics.
- Users, boards and patterns are stored in Amazon Aurora; passwords are stored only as hashes, and device private keys are not stored by the backend.
- Delivery from sending a pattern to the display takes no more than a few seconds when the board is online.

## Architecture

### System Context
![System Context diagram](https://raw.githubusercontent.com/RemoteLedMatrix/diagrams/main/system_context_diagram.png)

### Containers
![Container diagram](https://raw.githubusercontent.com/RemoteLedMatrix/diagrams/main/container_diagram.png)