# Anisa HQ

Anisa HQ serves as the centralized operations hub for managing autonomous AI agent workflows. This repository hosts the core infrastructure for agent task execution and visual environment monitoring.

## Project Overview

Anisa HQ integrates operational protocols, web-based dashboards for situational awareness, and a Node.js-based automation backend. The project is designed to facilitate the coordination of autonomous agents through modular scripts and interactive interfaces.

## Features

- **Operational Protocols**: Centralized documentation and guidelines managed via `Офис агентов.md`.
- **Agent Dashboards**: Interactive HTML interfaces (`index.html`, `Офис агентов.html`) providing situational awareness of agent environments.
- **Automation Backend**: A modular Node.js engine located in `Anisa-HQ/bot` for executing operational tasks.
- **Historical Archive**: Versioned prototypes and previous interface iterations maintained in `Anisa-HQ/archive/`.

## Technology Stack

- **Frontend**: HTML5, JavaScript.
- **Backend**: Node.js.
- **Utilities**: Windows Batch scripts for local process automation.

## Prerequisites

- **Node.js**: v18.x or higher.
- **npm**: Distributed with Node.js.
- **Git**: Required for version control.

## Installation and Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   ```

2. Navigate to the bot directory and install necessary dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running the Project

### Web Interface
The project dashboards can be viewed by opening the following files directly in a web browser:
- `index.html`
- `Офис агентов.html`

Alternatively, use a static server:
```bash
npx serve .
```

### Bot Execution
To run the agentic backend:

**Windows:**
```bash
cd Anisa-HQ/bot
start.bat
```

**Cross-Platform:**
```bash
cd Anisa-HQ/bot
npm start
```

## Project Structure

```text
.
├── Anisa-HQ/
│   ├── archive/         # Legacy prototypes
│   ├── bot/             # Node.js backend logic
│   └── index.html       # Primary dashboard
├── assets/              # Static assets
├── Офис агентов.html    # Operational environment UI
├── Офис агентов.md      # Operational guidelines
└── README.md            # Project documentation
```

## Contribution Guidelines

- **Commits**: Follow [Conventional Commits](https://www.conventionalcommits.org/).
- **Code Quality**: Ensure any additions to `Anisa-HQ/bot/package.json` are validated for security and performance.
- **Documentation**: All updates to agent operational protocols must be documented in `Офис агентов.md`.

## License

Distributed under the LICENSE file in the root directory.
<!-- David Maintenance Verified: 2026-12-16 10:04:29 (Asia/Tashkent) -->
