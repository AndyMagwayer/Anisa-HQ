# Anisa HQ

Anisa HQ is a centralized operations hub for managing autonomous AI agents. The platform provides a visual interface for monitoring agent activities and managing project workflows through a modular Node.js bot and web-based dashboarding.

## Project Overview

This repository serves as the core infrastructure for the Anisa project. It integrates operational agent guidelines, visual web-based interfaces, and a Node.js-based backend for automation.

## Features

- **Agent Operational Protocols**: Centralized documentation and guidelines managed via `Офис агентов.md`.
- **Visual Dashboards**: Web-based interfaces (`index.html`, `Офис агентов.html`) providing situational awareness of agent environments.
- **Automation Backend**: A dedicated Node.js environment located in `Anisa-HQ/bot` for executing core agent tasks.
- **Historical Archive**: Versioned prototypes and previous interface iterations preserved in `Anisa-HQ/archive/`.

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
Open any `.html` file located in the root or `Anisa-HQ/` directory directly in your browser, or serve the project locally:
```bash
# Using npx to serve static files
npx serve .
```

### Bot Execution
To start the agentic backend:
```bash
# Windows Environment
cd Anisa-HQ/bot
start.bat

# Cross-platform / CLI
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