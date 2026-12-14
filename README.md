# Anisa HQ

Anisa HQ is the central orchestration and visualization hub for the Anisa AI-agent ecosystem. This repository facilitates agent management through a combination of operational documentation and Node.js-based automation.

## Project Overview

This repository integrates agent operational protocols (`Офис агентов.md`) with a frontend management dashboard (`Офис агентов.html`) and a Node.js-powered backend (`Anisa-HQ/bot/`) to handle task orchestration.

## Features

- **Agent Dashboard**: A centralized visual interface for monitoring agent states.
- **Operational Protocols**: Definitive guidelines for agent behavior and project rules.
- **Automation Backend**: Node.js service for executing task automation scripts.
- **Version Control Integration**: Pre-configured batch scripts for simplified repository synchronization.

## Project Structure

```text
.
├── .github/workflows/    # CI/CD maintenance
├── Anisa-HQ/
│   ├── archive/          # Legacy UI prototypes
│   ├── bot/              # Node.js orchestration logic
│   └── push.bat          # Git synchronization script
├── assets/               # Project media assets
├── Офис агентов.html     # Main operations dashboard
└── Офис агентов.md       # Agent operational regulations
```

## Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js
- **Tooling**: Windows Batch scripting for automation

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

- **Dashboard**: Open `Офис агентов.html` in any standard web browser.
- **Backend**: Run `Anisa-HQ/bot/start.bat` to initialize the automation service.
- **Synchronization**: Execute `Anisa-HQ/push.bat` to commit and push local changes to the remote repository.

## Contribution Guidelines

- Follow existing naming conventions for UI/UX modifications.
- Update `Офис агентов.md` whenever new operational rules are established.
- Keep `Anisa-HQ/bot/` dependencies minimal; strictly audit new packages before introduction.

## License

Licensed under the terms of the LICENSE file included in this repository.