# CLAUDE.md — WebRTC.NodeJs

## Project Overview

A WebRTC video call and chat messenger application built with Node.js. Supports peer-to-peer video calls and chat using WebRTC with Socket.IO signaling, served over HTTPS with self-signed certificates.

## Tech Stack

**Backend:** Node.js, Express 4.18, Socket.IO 4.7, HTTPS (self-signed certs)  
**Frontend:** Vanilla JavaScript (ES6 modules), WebRTC API, Socket.IO client  
**Database:** MongoDB/Mongoose (configured but currently disabled)

## Repository Structure

```
app.js                  # Entry point — HTTPS server, Express, Socket.IO signaling
cert/                   # SSL certificates (cert.pem, key.pem, csr.epm)
public/
  index.html            # Single-page app
  css/style.css         # All styling (489 lines)
  js/
    main.js             # Entry point — event listeners, initialization
    constans.js          # Constants/enums (callType, preOfferAnswer, webRTCSignaling)
    wss.js              # Socket.IO client wrapper
    store.js            # Simple state management (getter/setter pattern)
    webRTCHandler.js    # WebRTC peer connection logic (179 lines)
    ui.js               # DOM update functions
    element.js          # DOM element factory (dialogs)
  utils/images/         # UI icon images (19 PNGs)
```

## Running the Application

```bash
npm install             # Install dependencies
node app.js             # Start HTTPS server on port 8080
```

Open `https://localhost:8080` in browser (accept self-signed certificate warning).

There are no build, lint, or test scripts configured.

## Architecture

### Server (app.js)
Express serves static files from `/public`. Socket.IO handles WebRTC signaling. The server maintains an in-memory `connectedPeers` array tracking active socket connections.

**Socket.IO Events:**
- `connect` / `disconnect` — peer tracking
- `pre-offer` — initial call request (routes to callee by socket ID)
- `pre-offer-answer` — callee accepts/rejects
- `webRTC-signaling` — SDP offers/answers and ICE candidates

### Frontend Modules
- **store.js** — state object with getters/setters (socketId, localStream, remoteStream, screenSharingStream, flags)
- **wss.js** — Socket.IO event registration and emitters
- **webRTCHandler.js** — RTCPeerConnection setup, getUserMedia, offer/answer/ICE exchange. Uses Google STUN server (`stun.l.google.com:13902`)
- **ui.js** — DOM updates (personal code display, video streams, dialogs)
- **element.js** — creates dialog HTML (incoming call, calling, info)
- **constans.js** — enum objects for call types, pre-offer answers, signaling types
- **main.js** — initializes socket connection, binds button event listeners

### WebRTC Call Flow
1. Caller enters callee's personal code (socket ID) and clicks call
2. `pre-offer` sent via Socket.IO to server, routed to callee
3. Callee sees incoming call dialog, accepts or rejects
4. `pre-offer-answer` sent back via server
5. On accept: caller creates RTCPeerConnection and SDP offer
6. Callee creates RTCPeerConnection and SDP answer
7. Both exchange ICE candidates via `webRTC-signaling`
8. P2P media connection established

## Coding Conventions

- camelCase for variables and functions
- UPPER_CASE for enum-like object keys
- ES6 module pattern (import/export) for frontend
- No TypeScript, no build step, no bundler
- Some comments in Farsi (Persian)
- Known typos in filenames/identifiers: `constans.js` (constants), `preeOfferAnswer` (preOfferAnswer), `CIDEO_STRANGER` (VIDEO_STRANGER), `CALL_UNACAILABLE` (CALL_UNAVAILABLE)

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| express | 4.18.2 | HTTP framework |
| socket.io | 4.7.2 | WebSocket signaling |
| mongoose | 7.4.4 | MongoDB ODM (unused) |
| mongodb | 5.8.0 | MongoDB driver (unused) |
| openssl | 2.0.0 | Certificate utilities |

## Configuration

- **Port:** Hardcoded to 8080 in `app.js`
- **Certificates:** Read from `cert/key.pem` and `cert/cert.pem`
- **STUN server:** `stun.l.google.com:13902` (hardcoded in webRTCHandler.js)
- **MongoDB:** Connection code exists but is commented out in `app.js`
- No `.env` file or environment variable support
- No `.gitignore` file

## Known Limitations

- No test framework or tests
- No CI/CD pipeline
- No error handling on Socket.IO events or frontend
- No input validation
- In-memory peer tracking (lost on restart)
- MongoDB integration disabled
- No authentication or authorization
- Hardcoded port and certificate paths
- No TURN server configured (P2P may fail behind symmetric NATs)
