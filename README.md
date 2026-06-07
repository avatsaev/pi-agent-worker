# pi-agent-worker-template

Minimal TypeScript template for running a [pi](https://pi.dev) agent session using the `@earendil-works/pi-coding-agent` SDK.

## Project structure

```
├── src/index.ts       # Entry point — creates a session and runs a prompt
├── Dockerfile
├── package.json
└── tsconfig.json
```

## Requirements

- Node.js 24+
- An API key for your chosen model provider (e.g. `ANTHROPIC_API_KEY`)

## Local development

```bash
npm install
npm start
```

## Docker

Build:

```bash
docker build -t pi-agent-worker .
```

Run (pass your API key as an env var):

```bash
docker run --rm -e ANTHROPIC_API_KEY=sk-... pi-agent-worker
```

## How it works

`src/index.ts` uses the pi SDK to:

1. Create an `AuthStorage` + `ModelRegistry` — reads credentials from `~/.pi/agent/auth.json` or environment variables
2. Spin up an in-memory agent session via `createAgentSession()`
3. Subscribe to `message_update` events and stream text deltas to stdout
4. Send a prompt and wait for the agent to finish

## SDK docs

https://pi.dev/docs/latest/sdk
