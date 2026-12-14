# Anisa HQ

Anisa HQ is a virtual command center and operations interface designed for AI-agent orchestration. It serves as a visual hub for monitoring autonomous tasks, managing agent workflows, and maintaining project documentation.

## Overview

This project provides an interactive interface for visualizing agent roles (Architect, Coordinator, Developer, QA, Analyst) and operational workflows. It acts as the central point for tracking tasks and maintaining the collaborative environment for the Anisa project.

## Project Structure

```text
.
├── .github/workflows/    # CI/CD and automation scripts
├── Anisa-HQ/             # Core application source code
│   ├── bot/              # Bot automation logic and package definitions
│   └── archive/          # Historical prototypes and UI iterations
├── assets/               # Branding and interface assets
├── Офис агентов.html     # Main interactive operations interface
├── Офис агентов.md       # Operational regulations and documentation
└── README.md             # Project documentation
```

## Technology Stack

- **Interface**: HTML5, CSS3 (Tailwind CSS implementation)
- **Automation**: Node.js based bot architecture
- **Orchestration**: Autonomous task management scripts

## Prerequisites

- Node.js (v16+ recommended)
- npm or yarn

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   cd Anisa-HQ
   ```

2. To work with the bot modules, navigate to the bot directory and install dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Usage

- **Interface**: Open `Офис агентов.html` in any modern web browser to access the command center dashboard.
- **Automation**: Use the provided `start.bat` script inside the `Anisa-HQ/bot` folder to initialize the local agent backend.

## Development

- Modifications to the UI should be made within the `Anisa-HQ` directory.
- Bot logic and autonomous scripts are located in `Anisa-HQ/bot/src`.
- Maintain architectural integrity by referencing `Офис агентов.md` before implementing new agent roles or workflows.

## License

Licensed under the terms of the LICENSE file included in this repository.