# Anisa HQ

Anisa HQ is the centralized operations and visualization interface for the Anisa AI-agent ecosystem. This repository contains the project documentation, agent operational guidelines, and the core automation logic for agent task orchestration.

## Overview

Anisa HQ serves as the interface for agent management, task tracking, and environmental monitoring. It bridges the gap between high-level operational documentation and low-level agent automation.

## Project Structure

```text
.
├── .github/workflows/    # Automated maintenance tasks
├── Anisa-HQ/             # Core application modules
│   ├── bot/              # Node.js bot orchestration logic
│   └── archive/          # Legacy UI prototypes
├── assets/               # Branding and UI assets
├── Офис агентов.html     # Main operations interface
└── Офис агентов.md       # Operational regulations
```

## Features

- **Agent Command Interface**: Visual dashboard (`Офис агентов.html`) for monitoring agent status.
- **Operational Documentation**: Centralized project guidelines and agent regulations via `Офис агентов.md`.
- **Automation Backend**: Node.js based bot implementation for task execution and coordination.

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript.
- **Backend**: Node.js (via `Anisa-HQ/bot`).
- **Automation**: Custom task scripts residing in `Anisa-HQ/bot/src`.

## Prerequisites

- Node.js (v16.x or higher)
- npm (Node Package Manager)

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   cd Anisa-HQ
   ```

2. Navigate to the bot directory and install required dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running & Development

- **Web Interface**: Open `Офис агентов.html` in a modern web browser.
- **Bot Execution**: Use the provided `start.bat` script located in `Anisa-HQ/bot/` to initiate the automation service.
- **Deployment**: Use `push.bat` at the repository root to streamline git operations.

## Contribution Guidelines

- All modifications to operational rules must be documented in `Офис агентов.md`.
- UI improvements should remain scoped to the `Anisa-HQ/` directory.
- Adhere to the existing Node.js code style within the `bot/` module.

## License

Licensed under the terms of the LICENSE file included in this repository.