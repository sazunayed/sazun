# Sazun

A voice AI butler with a British attitude. Talk to it, and it browses the web, searches, clicks and types for you.

## Features

- Real-time voice chat with Gemini Live
- Controls a Chromium browser with Playwright
- Asks before actions like sending, buying or deleting
- Camera input
- Web app (Next.js) and mobile app (Flutter)

## Requirements

- Python 3.10+ and [uv](https://docs.astral.sh/uv/)
- Node.js 24 and pnpm
- A [LiveKit Cloud](https://cloud.livekit.io/) account
- A Google Gemini API key
- Flutter SDK (only for the mobile app)

## Setup

### 1. Agent

```bash
cd sazun
uv sync
uv run playwright install chromium
cp .env.example .env.local
```

Add these to `.env.local`:

```
LIVEKIT_URL=
LIVEKIT_API_KEY=
LIVEKIT_API_SECRET=
GOOGLE_API_KEY=
```

Run it:

```bash
uv run python src/agent.py dev
```

To talk in the terminal, use `console` instead of `dev`.

### 2. Web app

In a new terminal:

```bash
cd sazun/frontend
pnpm install
cp .env.example .env.local
```

Add your LiveKit keys, set `AGENT_NAME=my-agent`, then run:

```bash
pnpm dev
```

Open http://localhost:3000.

### 3. Mobile app (optional)

See [agent-starter-flutter](agent-starter-flutter/README.md).

## Credits

Built on the [LiveKit Agents](https://docs.livekit.io/agents/) starter templates.
