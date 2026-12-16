# Anisa HQ

Anisa HQ is the centralized operations hub for managing autonomous AI agent workflows. This repository hosts the core infrastructure, including visual dashboards and a Node.js-based automation backend.

## Project Overview

This repository integrates operational agent protocols, web-based situational awareness interfaces, and a Node.js environment designed for agent task execution.

## Features

- **Operational Protocols**: Centralized documentation managed via `Офис агентов.md`.
- **Agent Dashboards**: Interactive HTML-based interfaces (`index.html`, `Офис агентов.html`) for environment monitoring.
- **Automation Backend**: A modular Node.js engine located in `Anisa-HQ/bot` for operational tasks.
- **Historical Archive**: Versioned prototypes and previous interface iterations maintained in `Anisa-HQ/archive/`.

## Technology Stack

- **Frontend**: HTML5, JavaScript.
- **Backend**: Node.js.
- **Utilities**: Windows Batch scripts for local environment automation.

## Prerequisites

- **Node.js**: v18.x or higher.
- **npm**: Included with Node.js.
- **Git**: Required for version control.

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
Open any `.html` file located in the root or `Anisa-HQ/` directory directly in your browser, or use a local static server:
```bash
npx serve .
```

### Bot Execution
To execute the agentic backend:
```bash
# Windows Environment
cd Anisa-HQ/bot
start.bat

# CLI / Cross-platform
cd Anisa-HQ/bot
npm start
```

## Project Structure

```text
.
├── Anisa-HQ/            # Core application and bot components
│   ├── archive/         # Experimental UI prototypes
│   ├── bot/             # Node.js bot logic
│   └── index.html       # Primary dashboard entry
├── assets/              # Project static assets
├── Офис агентов.html    # Interactive agent environment
├── Офис агентов.md      # Operational guidelines
└── README.md            # Project documentation
```

## Contribution Guidelines

- **Commits**: Follow [Conventional Commits](https://www.conventionalcommits.org/).
- **Dependencies**: Ensure any additions to `Anisa-HQ/bot/package.json` are validated for security and compatibility.
- **Documentation**: Updates to agent behaviors must be reflected in `Офис агентов.md`.

## License

Distributed under the LICENSE file in the root directory.