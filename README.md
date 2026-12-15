# Anisa HQ

Anisa HQ serves as the primary coordination hub for the Anisa AI-agent ecosystem, centralizing operational protocols, visualization tools, and backend orchestration logic.

## Project Overview

This repository provides the infrastructure for managing Anisa-related operations. It bridges operational documentation with active Node.js orchestration and browser-based visualization tools.

## Features

- **Agent Operations Dashboard**: A visual interface (`Офис агентов.html`) providing an overview of agent office flows and system status.
- **Operational Protocols**: Centralized documentation (`Офис агентов.md`) outlining behavioral standards and system logic.
- **Orchestration Backend**: A dedicated Node.js service located in `Anisa-HQ/bot/` for task execution and agent management.
- **Automation Scripts**: Repository-level batch scripts for Git synchronization and local service management.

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
- **Backend**: Execute `Anisa-HQ/bot/start.bat` to launch the orchestration service.
- **Synchronization**: Run `Anisa-HQ/push.bat` to execute automated Git synchronization.

## Project Structure

```text
. 
├── .github/              # GitHub Actions and automation
├── Anisa-HQ/
│   ├── archive/          # Legacy UI prototypes
│   ├── bot/              # Node.js orchestration source code
│   └── push.bat          # Git synchronization script
├── assets/               # Branding and visual assets
├── Офис агентов.html     # Main operations dashboard
└── Офис агентов.md       # Operational protocols and standards
```

## Contribution Guidelines

- Keep `Офис агентов.md` updated as the primary source of truth for agent behavior.
- Validate all new dependencies in `Anisa-HQ/bot/package.json` before submission.
- Maintain the existing directory hierarchy when introducing new modules.

## License

Licensed under the terms of the LICENSE file included in this repository.
<!-- David Maintenance Verified: 2026-12-15 15:59:36 (Asia/Tashkent) -->
