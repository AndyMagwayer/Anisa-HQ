# Anisa HQ

Anisa HQ is a centralized operations hub for managing autonomous AI agents. The platform provides a visual interface for monitoring agent activities and managing project workflows through a modular Node.js bot and web-based dashboarding.

## Project Overview

This repository serves as the core infrastructure for the Anisa project, housing the operational bot, web-based control interfaces, and agent documentation.

## Features

- **Web Dashboards**: Interactive interfaces (`Anisa-HQ/index.html`, `Офис агентов.html`) for monitoring agent status.
- **Agent Operational Protocols**: Centralized guidelines defined in `Офис агентов.md`.
- **Bot Module**: A dedicated Node.js environment (`Anisa-HQ/bot`) for handling automation tasks.
- **Historical Archive**: Reference implementations and prototypes available in `Anisa-HQ/archive/`.

## Technology Stack

- **Frontend**: HTML5, CSS/TailwindCSS (where utilized), JavaScript.
- **Backend**: Node.js.
- **Utility**: Windows Batch scripts for localized environment management.

## Prerequisites

- **Node.js**: v18.x or higher.
- **npm**: Distributed with Node.js.
- **Git**: Required for repository management.

## Installation and Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   cd Anisa-HQ
   ```

2. Navigate to the bot directory and install dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running the Project

### Web Interface
Open the desired HTML files directly in your browser or serve via a static file server:
```bash
npx serve .
```

### Bot Execution
To start the agentic bot via the provided script or CLI:
```bash
# Windows
cd Anisa-HQ/bot
start.bat

# CLI
cd Anisa-HQ/bot
npm start
```

## Project Structure

```text
.
├── Anisa-HQ/            # Core application and bot components
│   ├── archive/         # Experimental UI prototypes
│   ├── bot/             # Node.js bot logic
│   └── index.html       # Primary dashboard entry point
├── assets/              # Project static assets
├── Офис агентов.html    # Interactive agent environment
├── Офис агентов.md      # Operational guidelines
└── README.md            # Project documentation
```

## Contribution Guidelines

- **Commits**: Follow conventional commit message standards.
- **Dependencies**: Verify any changes to `Anisa-HQ/bot/package.json` against current project requirements.
- **Documentation**: Update `Офис агентов.md` whenever operational protocols or agent behaviors are modified.

## License

Distributed under the LICENSE file in the root directory.