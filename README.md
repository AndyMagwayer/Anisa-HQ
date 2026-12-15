# Anisa HQ

Anisa HQ is the orchestration hub for the Anisa AI-agent ecosystem, providing centralized management for agent protocols, operational visualization, and task automation.

## Project Overview

This repository acts as the primary workspace for Anisa-related operations. It contains the visual operations dashboard, core operational documentation, and the Node.js orchestration backend.

## Features

- **Agent Dashboard**: A web-based interface (`Офис агентов.html`) for monitoring and visualizing agent office flow.
- **Operational Protocols**: Centralized documentation (`Офис агентов.md`) defining agent standards and behavior.
- **Automation Backend**: A modular Node.js bot (`Anisa-HQ/bot/`) for executing orchestration logic.
- **Workflow Utilities**: Batch-based helpers for local development and repository synchronization.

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
- **Backend**: Execute `Anisa-HQ/bot/start.bat` to launch the Node.js orchestration service.
- **Synchronization**: Run `Anisa-HQ/push.bat` to execute automated Git synchronization.

## Project Structure

```text
. 
├── .github/              # CI/CD and automation workflows
├── Anisa-HQ/
│   ├── archive/          # UI prototypes and legacy versions
│   ├── bot/              # Node.js orchestration logic
│   └── push.bat          # Repository sync utility
├── assets/               # Visual assets
├── Офис агентов.html     # Main operations dashboard
└── Офис агентов.md       # Operational protocols
```

## Contribution Guidelines

- Keep documentation (`Офис агентов.md`) synchronized with backend logic.
- Ensure all new dependencies added to `Anisa-HQ/bot/package.json` are vetted.
- Preserve the existing folder hierarchy when adding new modules.

## License

Licensed under the terms of the LICENSE file included in this repository.