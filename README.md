# Anisa HQ

Anisa HQ serves as the virtual command center and operations interface for AI-agent orchestration. It provides a visual hub for monitoring autonomous tasks, managing agent workflows, and maintaining project documentation for the Anisa project.

## Overview

This project provides an interactive interface for visualizing agent roles and operational workflows. It acts as the central point for task tracking and collaborative environment management.

## Project Structure

```text
.
├── .github/workflows/    # CI/CD and automation
├── Anisa-HQ/             # Core application source code
│   ├── bot/              # Node.js bot automation logic
│   └── archive/          # Historical prototypes
├── assets/               # Branding and UI assets
├── Офис агентов.html     # Main operations interface
└── Офис агентов.md       # Operational regulations
```

## Features

- **Visual Operations Hub**: Interactive dashboard for agent task tracking.
- **Agent Orchestration**: Integrated Node.js bot backend for autonomous task management.
- **Operational Documentation**: Centralized project guidelines and agent regulations via `Офис агентов.md`.

## Technology Stack

- **UI**: HTML5, CSS3, JavaScript.
- **Automation**: Node.js.
- **Orchestration**: Custom task management scripts located in `Anisa-HQ/bot/src`.

## Prerequisites

- Node.js (v16+ recommended)
- npm

## Installation & Setup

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

## Running & Development

- **Dashboard**: Open `Офис агентов.html` in any modern web browser.
- **Bot Initialization**: Run `start.bat` inside the `Anisa-HQ/bot` folder.
- **Development**: Modifications to the UI should be scoped to the `Anisa-HQ` directory. Backend logic resides in `Anisa-HQ/bot/src`.

## Contribution Guidelines

- Adhere to the architectural standards defined in `Офис агентов.md`.
- Ensure all new agent roles are documented before implementation.
- Follow conventional commit messages for all pull requests.

## License

Licensed under the terms of the LICENSE file included in this repository.