# Anisa HQ

Anisa HQ serves as the central orchestration hub and visualization interface for the Anisa AI-agent ecosystem. This repository manages the operational framework, agent guidelines, and the Node.js automation logic required for task execution.

## Project Overview

Anisa HQ provides a structured environment for agent management. It consolidates operational regulations (`Офис агентов.md`) with a frontend visualization layer and a Node.js-based backend to facilitate task coordination within the ecosystem.

## Features

- **Operations Interface**: A visual dashboard for agent management provided by `Офис агентов.html`.
- **Operational Guidelines**: Centralized documentation for agent behavior and project rules located in `Офис агентов.md`.
- **Orchestration Backend**: A Node.js module within `Anisa-HQ/bot/` for task automation.
- **Historical Prototypes**: Legacy UI iterations available in `Anisa-HQ/archive/`.

## Project Structure

```text
.
├── .github/workflows/    # CI/CD maintenance
├── Anisa-HQ/
│   ├── bot/              # Node.js orchestration logic
│   └── archive/          # Legacy UI files
├── assets/               # Branding assets
├── Офис агентов.html     # Main operations dashboard
└── Офис агентов.md       # Agent operational regulations
```

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: Node.js
- **Automation**: Windows Batch scripts (`.bat`)

## Prerequisites

- Node.js (v16.x or higher)
- npm

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   ```

2. Install the backend dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running & Development

- **Visual Interface**: Open `Офис агентов.html` in your web browser to access the dashboard.
- **Bot Execution**: Execute `Anisa-HQ/bot/start.bat` to initialize the automation service.
- **Git Synchronization**: Use `Anisa-HQ/push.bat` at the root directory to commit and push changes.

## Contribution Guidelines

- Maintain current file naming conventions for all UI/UX updates.
- Any modifications to agent protocols must be updated in `Офис агентов.md`.
- Ensure `Anisa-HQ/bot/` dependencies remain stable; avoid introducing unnecessary packages.

## License

Licensed under the terms of the LICENSE file included in this repository.