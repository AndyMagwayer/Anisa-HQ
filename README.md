# Anisa HQ

Anisa HQ is the orchestration and visualization hub for the Anisa AI-agent ecosystem. This repository serves as a centralized workspace for agent operational protocols and task automation logic.

## Project Overview

This repository provides a unified environment containing documentation for agent management (`Офис агентов.md`), a visual operations dashboard (`Офис агентов.html`), and a Node.js-based bot framework for task execution.

## Features

- **Agent Dashboard**: A web-based interface for visualizing agent operations and office flow.
- **Operational Protocols**: Comprehensive documentation defining agent behavior and project standards.
- **Automation Backend**: A Node.js service located in `Anisa-HQ/bot/` for executing orchestrated tasks.
- **Operational Scripts**: Includes helper scripts for Git synchronization (`push.bat`) and bot service initiation (`start.bat`).

## Technology Stack

- **Frontend**: HTML5, Vanilla JavaScript
- **Backend**: Node.js
- **Tooling**: Windows Batch scripting

## Prerequisites

- Node.js (v16.x or higher)
- npm
- Git

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   ```

2. Navigate to the bot directory and install dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running & Development

- **Dashboard**: Open `Офис агентов.html` in your web browser.
- **Backend**: Execute `Anisa-HQ/bot/start.bat` to initialize the Node.js service.
- **Synchronization**: Run `Anisa-HQ/push.bat` to automate Git repository synchronization.

## Project Structure

```text
.
├── .github/              # CI/CD and automation workflows
├── Anisa-HQ/
│   ├── archive/          # Legacy UI prototypes
│   ├── bot/              # Node.js orchestration logic
│   └── push.bat          # Repository sync utility
├── assets/               # Media assets
├── Офис агентов.html     # Main operations dashboard
└── Офис агентов.md       # Operational protocols
```

## Contribution Guidelines

- Maintain the established repository structure.
- Update `Офис агентов.md` when modifying agent behavior rules.
- Ensure all new dependencies in `Anisa-HQ/bot/package.json` are audited before inclusion.

## License

Licensed under the terms of the LICENSE file included in this repository.