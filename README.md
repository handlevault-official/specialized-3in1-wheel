# HandleVault · Specialized 3-in-1 Wheel

A local-first, interactive double-wheel timeline pacer for **Restock & Lead-Time**, **Client Approval & Handover**, and **Event & Launch Countdown**, featuring 7 surface palette themes, Web Audio tick feedback, and one-click workflow briefs.

![Specialized 3-in-1 Wheel Preview](assets/specialized-3in1-wheel.svg)

## Features

- **3 Specialized Workflows**
  - **Restock & Lead-Time Pacer** (`7d Fast`, `14d Standard`, `28d Extended`) — tracks stock audit & PO lock, supplier/transit checks, buffer watch, and QC/ready-to-sell dates.
  - **Client Approval & Handover** (`7d Quick`, `14d Sprint`, `30d Retainer`) — tracks draft & scope alignment, client feedback/revisions, formal sign-off, and final asset handover.
  - **Event & Launch Countdown** (`10d Drop`, `21d Launch`, `35d Event`) — tracks brief & scope lock, asset/prep build, QA & dress rehearsal, and go-live.
- **Interactive Double-Wheel Dial**
  - **Outer Dial**: Drag smoothly (15° per day) to step the target anchor date forward or backward, or tap the center hub for `+1d`.
  - **Inner Ring & Slider**: Drag the inner ring or use the Safety Buffer slider to shift checkpoints from `-7d` to `+14d`.
  - **Precision Controls**: Includes `-1 Day` / `+1 Day` buttons, native date picker, and per-mode reset.
- **7 Surface Palette Themes**: `Slate Teal`, `Navy Ops`, `Amber Ledger`, `Indigo Studio`, `Forest Field`, `Rose Craft`, and `Graphite Dark`.
- **Workflow & Status Brief**: Automatically generates a structured summary of all checkpoints with one-click clipboard copy.
- **Soft Tick Audio**: Synthesized Web Audio feedback on dial turns and actions, with a mute toggle.
- **Local-First Persistence**: Saves active workflow, selected profile, anchor dates, buffer shifts, theme, and sound preference in browser `localStorage`.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+ (tested on Node.js 22)
- npm

### Quick Start (Bash)

```bash
chmod +x start.sh
./start.sh
```

### Manual Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Express static server on `0.0.0.0:3000` |
| `npm start` | Starts the production Express server on `0.0.0.0:3000` |
| `npm run build` | Validates server syntax (`node --check server.js`) |
| `npm run lint` | Runs syntax verification (`node --check server.js`) |

## Environment Variables

Copy `.env.example` to `.env` if you need to override defaults:

```bash
cp .env.example .env
```

- `PORT` — HTTP port for the Express server (default: `3000`)

## Project Structure

```text
.
├── .github/
│   └── FUNDING.yml          # Ko-fi funding metadata
├── assets/
│   └── specialized-3in1-wheel.svg
├── index.html               # Self-contained 3-in-1 wheel application
├── server.js                # Express static server (port 3000)
├── start.sh                 # Bash setup and startup script
├── package.json             # Node.js manifest & scripts
├── .env.example             # Environment variable template
├── .editorconfig            # Editor formatting defaults
├── .gitignore               # Git ignore rules
└── LICENSE                  # MIT License
```

## License

Licensed under the [MIT License](LICENSE).

## Support

If you find this tool useful, you can support HandleVault on [Ko-fi](https://ko-fi.com/handlevaultofficial).
