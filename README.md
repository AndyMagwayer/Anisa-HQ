# Anisa HQ

![Anisa HQ](assets/anisa-hq.png)

Anisa HQ serves as the central coordination hub and visualization portal for the Anisa AI-agent ecosystem, pairing operational protocols and UI prototypes with a Node.js orchestration backend.

## Project Overview

This repository organizes the assets, behavioral specifications, and operational interfaces used in managing multi-agent workflows. It bridges browser-based operational interfaces with an autonomous Node.js bot backend.

## Features

- **Agent Operations Dashboard**: Standalone HTML/JS dashboards (`Офис агентов.html` and `Anisa-HQ/index.html`) visualizing active agent rooms, statuses, and workflow pipelines.
- **Operational Specifications**: Detailed protocol documentation (`Офис агентов.md`) defining agent roles, states, and coordination rules.
- **Bot Orchestration Backend**: Node.js service (`Anisa-HQ/bot/`) running scheduled task executions, agent handlers, and runtime integrations.
- **Interface Prototype Archive**: Historical visual layouts and design iterations stored under `Anisa-HQ/archive/` (room flows, top-down layouts, skinning prototypes, and chat prototypes).
- **Deployment & Sync Utilities**: Batch automation scripts (`start.bat`, `push.bat`) for streamlined local execution and repository synchronization on Windows environments.

## Technology Stack

- **Backend**: Node.js, JavaScript (CommonJS)
- **Frontend**: HTML5, Vanilla JavaScript, CSS3
- **Automation / Scripting**: Windows Command Script (Batch), GitHub Actions

## Prerequisites

- [Node.js](https://nodejs.org/) (version 16.x or later)
- [npm](https://www.npmjs.com/) (version 7.x or later)
- Git
- Modern web browser (Chrome, Firefox, Edge, or Safari)

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   cd Anisa-HQ
   ```

2. Install backend dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running & Development

### Web Dashboards
Open the dashboards directly in any standard web browser:
- Primary Agent Office: Open `Офис агентов.html` in your browser.
- HQ Workspace View: Open `Anisa-HQ/index.html` in your browser.
- Prototypes: Open any layout prototype inside `Anisa-HQ/archive/`.

### Backend Service
From the `Anisa-HQ/bot` directory:
- **Using npm**:
  ```bash
  npm start
  # or run directly
  node src/index.js
  ```
- **Using Windows Batch Script**:
  Run `start.bat` to launch the Node.js agent loop in a terminal window.

### Git Sync
To execute local workspace synchronization on Windows:
```cmd
Anisa-HQ\push.bat
```

## Project Structure

```text
. 
├── .github/workflows/        # CI/CD and automation workflows
├── assets/                   # Visual branding and static imagery
│   └── anisa-hq.png
├── Anisa-HQ/
│   ├── archive/              # Prototypes (chat, office skins, room flows)
│   ├── bot/                  # Node.js orchestration bot
│   │   ├── src/
│   │   │   └── index.js      # Backend runtime entrypoint
│   │   ├── package.json      # Dependencies and scripts
│   │   └── start.bat         # Service startup script
│   ├── index.html            # Workspace web interface
│   └── push.bat              # Repository sync script
├── Офис агентов.html         # Agent office dashboard interface
├── Офис агентов.md           # Operational agent guidelines and protocol reference
├── LICENSE                   # Repository license
└── README.md                 # Project documentation
```

## Contribution Guidelines

1. Keep `Офис агентов.md` aligned with any new agent roles, logic shifts, or operational state definitions.
2. When updating dependencies or bot logic, test changes within `Anisa-HQ/bot/` using `npm test` or manual verification before opening a pull request.
3. Avoid committing temporary archive files or build artifacts directly into the repository root.

## License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.