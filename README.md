# Notes on Car Rental Driver Verification, built with Linux Docker Node.js

> Confirm the driver's identity at handover against the booking.

**Engine:** Liveness service, port 8093  
**Deployment:** On-premise Linux or Docker  
**Language:** JavaScript  
**SDK repo:** [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux)

## Run it

1. Run `npm install`.
2. Start the liveness service on port 8093 and activate it.
3. Run `node server.js`, or `FACE_SDK_URL=http://127.0.0.1:8093 node server.js`.

## Troubleshooting

- **Error -19, image not suitable.** Send a clear, decodable JPEG with one face.
- **No authentication on the service.** Keep it on 127.0.0.1 or behind a gateway before exposing it.

## How it works

```
Browser  ->  Backend (JavaScript, :8000)  ->  FaceOnLive service (:8093)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `server.js`
- `package.json`
- `Dockerfile`

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8093` | Address of the on-premise service |
| `PORT` | `8000` | Port for this backend |

## About the use case

Handover desks need a short check that matches the driver to the licence and booking photo before keys are released.

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux).
