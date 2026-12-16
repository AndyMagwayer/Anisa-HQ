# Anisa HQ

Anisa HQ is a centralized operations hub for managing autonomous AI agents. The platform provides a visual interface for monitoring agent activities and managing project workflows through a modular Node.js bot and web-based dashboarding.

## Project Overview

This repository serves as the core infrastructure for the Anisa project. It contains:
- **Web Interfaces**: Interactive dashboards for monitoring and operations.
- **Bot Module**: A Node.js-based core located in `Anisa-HQ/bot` for operational automation.
- **Documentation**: Standardized operational protocols and agent guidelines.

## Features

- **Interactive Command Center**: Browser-based dashboards (`Anisa-HQ/index.html`, `Офис агентов.html`) for real-time overview.
- **Agent Operational Protocols**: Defined in `Офис агентов.md` to establish consistent agent behaviors.
- **Modular Bot Architecture**: A Node.js environment configured for automation via `Anisa-HQ/bot`.
- **Version Control Archive**: Historical iterations of the interface available in `Anisa-HQ/archive/`.

## Technology Stack

- **Frontend**: HTML5, JavaScript, TailwindCSS
- **Backend**: Node.js
- **Deployment**: Windows Batch scripts for environment management

## Prerequisites

- **Node.js**: v18.x or higher
- **npm**: Included with Node.js
- **Git**: For version control management

## Installation and Setup

### 1. Clone the repository
```bash
git clone https://github.com/AndyMagwayer/Anisa-HQ.git
cd Anisa-HQ
```

### 2. Bot Configuration
Navigate to the bot directory and install dependencies:
```bash
cd Anisa-HQ/bot
npm install
```

## Running the Project

### Web Interface
Open the desired HTML files directly in your browser or serve via a local static server:
```bash
npx serve .
```

### Bot Execution
To start the agentic bot:
```bash
# On Windows
cd Anisa-HQ/bot
start.bat

# Or via CLI
npm start
```

## Project Structure

```text
.
├── Anisa-HQ/            # Core application and bot components
│   ├── archive/         # Experimental UI prototypes
│   ├── bot/             # Node.js bot logic and config
│   └── index.html       # Primary dashboard entry point
├── assets/              # Project static assets
├── Офис агентов.html    # Interactive agent environment
├── Офис агентов.md      # Operational guidelines
└── README.md            # This documentation
```

## Contribution Guidelines

- Maintainers: Please ensure all commits follow conventional commit messages.
- Bot changes: Always verify dependencies in `Anisa-HQ/bot/package.json` before upgrading.
- Documentation: Update `Офис агентов.md` whenever operational protocols change.

## License

Distributed under the LICENSE file provided in the root directory.