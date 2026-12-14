# Anisa HQ

Anisa HQ is the centralized operations and visualization interface for the Anisa AI-agent ecosystem. This repository contains the operational documentation, agent guidelines, and the Node.js automation logic for task orchestration.

## Project Overview

Anisa HQ provides a dashboard for agent management and environmental monitoring. It links operational regulations with a Node.js-based bot infrastructure to facilitate task execution within the ecosystem.

## Project Structure

```text
.
├── .github/workflows/    # CI/CD maintenance scripts
├── Anisa-HQ/             # Core modules
│   ├── bot/              # Node.js orchestration logic
│   └── archive/          # Legacy UI prototypes
├── assets/               # Branding and UI assets
├── Офис агентов.html     # Main operations interface
└── Офис агентов.md       # Operational regulations
```

## Features

- **Agent Command Interface**: Visual operations dashboard via `Офис агентов.html`.
- **Operational Documentation**: Managed project guidelines and agent regulations via `Офис агентов.md`.
- **Automation Backend**: Node.js implementation for agent task execution and coordination.

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript.
- **Backend**: Node.js.
- **Utilities**: Batch scripts for operational automation (`start.bat`, `push.bat`).

## Prerequisites

- Node.js (v16.x or higher)
- npm

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   ```

2. Install dependencies for the bot module:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running & Development

- **Web Interface**: Open `Офис агентов.html` in any standard web browser.
- **Bot Execution**: Run `start.bat` located in `Anisa-HQ/bot/` to initiate the service.
- **Maintenance**: Use `push.bat` at the repository root to perform git synchronization.

## Contribution Guidelines

- Updates to operational rules must be documented in `Офис агентов.md`.
- UI/UX changes should be localized within the `Anisa-HQ/` directory.
- Ensure all bot-related modifications maintain the existing directory structure.

## License

Licensed under the terms of the LICENSE file included in this repository.