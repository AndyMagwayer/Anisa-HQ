# Anisa HQ

Anisa HQ is the central orchestration and visualization hub for the Anisa AI-agent ecosystem. This repository serves as a workspace for managing agent operational protocols and task automation.

## Project Overview

This repository provides a unified environment containing documentation for agent management (`Офис агентов.md`), a visual operations dashboard (`Офис агентов.html`), and a Node.js-based bot framework (`Anisa-HQ/bot/`) for task execution.

## Features

- **Agent Dashboard**: A web-based interface for visualizing agent operations and office flow.
- **Operational Protocols**: Comprehensive documentation defining agent behavior and project standards.
- **Automation Backend**: A Node.js service for executing orchestrated tasks.
- **Operational Scripts**: Includes helper scripts for Git synchronization (`push.bat`) and bot service initiation (`start.bat`).

## Project Structure

```text
.
├── .github/workflows/    # CI/CD maintenance
├── Anisa-HQ/
│   ├── archive/          # UI/UX legacy prototypes
│   ├── bot/              # Node.js orchestration logic
│   └── push.bat          # Git synchronization utility
├── assets/               # Media assets
├── Офис агентов.html     # Main operations dashboard
└── Офис агентов.md       # Agent operational protocols
```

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
- **Synchronization**: Run `Anisa-HQ/push.bat` to automate adding, committing, and pushing changes to the repository.

## Contribution Guidelines

- Adhere to the established repository structure.
- Update `Офис агентов.md` when introducing new protocols or modifying agent behavior rules.
- Ensure all new dependencies in `Anisa-HQ/bot/package.json` are audited before inclusion.

## License

Licensed under the terms of the LICENSE file included in this repository.
<!-- David Maintenance Verified: 2026-12-14 20:47:18 (Asia/Tashkent) -->
