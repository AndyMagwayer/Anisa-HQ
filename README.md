# Anisa HQ

Anisa HQ is the centralized operations hub for managing autonomous AI agent workflows. This repository provides core infrastructure for task execution and visual environment monitoring.

## Project Overview

Anisa HQ integrates operational protocols, web-based dashboards, and a Node.js-based automation backend. The project is designed to coordinate autonomous agents through modular scripts and interactive web interfaces.

## Features

- **Operational Protocols**: Centralized documentation and guidelines managed via `Офис агентов.md`.
- **Agent Dashboards**: Interactive HTML interfaces (`Anisa-HQ/index.html`, `Офис агентов.html`) providing visualization of agent environments.
- **Automation Backend**: A modular Node.js engine located in `Anisa-HQ/bot` for executing operational tasks.
- **Historical Archive**: Versioned prototypes and previous interface iterations maintained in `Anisa-HQ/archive/`.

## Technology Stack

- **Frontend**: HTML5, JavaScript.
- **Backend**: Node.js.
- **Utilities**: Windows Batch scripts (`.bat`) for local automation.

## Prerequisites

- **Node.js**: v18.x or higher.
- **npm**: Distributed with Node.js.
- **Git**: Required for version control.

## Installation and Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   ```

2. Navigate to the bot directory and install dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running the Project

### Web Interface
The project dashboards can be viewed by opening these files directly in a web browser:
- `Anisa-HQ/index.html`
- `Офис агентов.html`

Alternatively, serve the root directory using a static server:
```bash
npx serve .
```

### Bot Execution
To run the agentic backend located in `Anisa-HQ/bot`:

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
├── assets/              # Static media assets
├── Офис агентов.html    # Operational environment UI
├── Офис агентов.md      # Operational guidelines
└── README.md            # Project documentation
```

## Contribution Guidelines

- **Commits**: Follow [Conventional Commits](https://www.conventionalcommits.org/).
- **Documentation**: All updates to agent operational protocols must be recorded in `Офис агентов.md`.
- **Bot Development**: Ensure any additions to `Anisa-HQ/bot/package.json` are validated for security and performance.

## License

Distributed under the MIT License. See the `LICENSE` file for details.
<!-- David Maintenance Verified: 2026-12-20 11:31:24 (Asia/Tashkent) -->
