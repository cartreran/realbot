# realbot — Real Sports App Bot

A TypeScript bot/service I built to integrate with **Real** (a sports app) in real time. It connects to Real’s live backend (WebSocket / Socket.IO), reacts to events as they happen, and can fetch/enrich data via HTTP APIs.

## Highlights

- **Real-time event handling** via WebSocket / Socket.IO
- **TypeScript-first** codebase with a clean build pipeline
- **Config-driven** (environment variables with `dotenv`)
- **API integrations** using Axios
- **Developer-friendly output** (readable logs with Chalk)

## What I built / What I learned

- Designing a small, maintainable Node.js service around **event-driven** architecture
- Managing **connection lifecycle** (connect/reconnect, heartbeats, error handling)
- Separating concerns: transport (socket), domain logic, and utilities
- Working with third-party APIs safely (timeouts, retries, validation)

## Tech

- TypeScript, Node.js
- `socket.io-client`, `ws`
- `axios`
- `dotenv`
- `chalk`

## Repo layout

- `src/` — main implementation
- `examples/` — demos / usage samples
- `docs/` — generated docs
- `out/` — compiled output

## Notes

This repo is intended as a portfolio piece. Some configuration details (URLs/tokens) are intentionally omitted and should be provided via environment variables.

## License

ISC
