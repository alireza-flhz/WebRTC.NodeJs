# CLAUDE.md

## Project Overview

WebRTC peer-to-peer video calling and chat application built with Node.js, Express, Socket.IO, and vanilla JavaScript. Users connect via personal socket IDs to initiate video calls or chat sessions directly in the browser.

## Tech Stack

- **Runtime:** Node.js (v22+)
- **Server:** Express + HTTPS (self-signed certs in `cert/`)
- **Real-time:** Socket.IO for signaling
- **Frontend:** Vanilla JS (ES modules), plain CSS
- **WebRTC:** Native browser RTCPeerConnection with Google STUN server
- **Database:** Mongoose/MongoDB (imported but not active — connection code is commented out)

## Repository Structure

```
app.js                  # HTTPS + Socket.IO signaling server (port 8080)
package.json            # Dependencies (express, socket.io, mongoose)
cert/                   # Self-signed TLS certs (key.pem, cert.pem)
public/                 # Static frontend served by Express
  index.html            # Single-page UI
  css/style.css         # All styles
  js/
    main.js             # Entry point — wires up DOM events, initializes socket + media
    wss.js              # Socket.IO client wrapper (emit/receive signaling events)
    webRTCHandler.js    # Peer connection lifecycle (offer/answer/ICE)
    ui.js               # DOM updates (video elements, dialogs, mic/camera toggles)
    element.js          # Dialog element factory functions (incoming call, info)
    constans.js         # Enums: callType, preeOfferAnswer, webRTCSignaling
    store.js            # Simple in-memory state (socketId, streams, flags)
  utils/images/         # UI icons (mic, camera, call buttons, etc.)
```

## Running the App

```bash
npm install
node app.js
```

Server starts on `https://0.0.0.0:8080` (HTTPS with self-signed certs). Accept the browser security warning to proceed. Two browser tabs/windows with different socket IDs can call each other.

## Signaling Flow

1. Caller sends `pre-offer` with callee's socket ID and call type
2. Server forwards to callee (or responds `CALLEE_NOT_FOUND`)
3. Callee accepts/rejects via `pre-offer-answer`
4. On accept: both sides create `RTCPeerConnection`, exchange `webRTC-signaling` messages (OFFER, ANSWER, ICE_CANDIDATE)
5. Media streams connect peer-to-peer

## Socket Events

| Event | Direction | Purpose |
|---|---|---|
| `pre-offer` | client→server→client | Initiate call |
| `pre-offer-answer` | client→server→client | Accept/reject call |
| `webRTC-signaling` | client→server→client | SDP offers/answers + ICE candidates |

## Key Conventions

- **No build step** — frontend uses native ES modules (`type="module"` script tags)
- **No test suite** — `npm test` is a placeholder
- **No `.gitignore`** — `node_modules/` is committed (not ideal but currently the state)
- **State management** — `store.js` uses a simple immutable-style pattern: spread the previous state object on each setter
- **Module pattern** — each JS file exports functions; `main.js` imports and orchestrates
- **Spelling note** — `constans.js` (not "constants") is intentional (existing convention); similarly `preeOfferAnswer`, `CALL_UNACAILABLE`, `CIDEO_STRANGER` are the actual enum keys used throughout

## Development Notes

- The server logs the connected socket ID on the `console.log` message says port 3000 but actually listens on port 8080
- TLS certs in `cert/` are self-signed; browsers will show a security warning
- MongoDB/Mongoose is listed as a dependency and imported in `app.js` but all DB code is commented out
- The STUN server configured is `stun:stun.l.google.com:13902`
- Frontend JS uses `document.createElement` for dynamic UI (no template engine)
- `innerHTML` is used in `element.js` and `ui.js` — be cautious about XSS if user-supplied data flows into those calls
