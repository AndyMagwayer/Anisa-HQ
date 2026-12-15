# Anisa HQ

![Anisa HQ](assets/anisa-hq.png)

Anisa HQ is the central coordination hub and visualization portal for the Anisa AI-agent ecosystem. This repository contains the operational protocols, dashboard interfaces, and the core Node.js orchestration backend required to manage multi-agent workflows.

## Project Overview

This project bridges browser-based operational interfaces with an autonomous Node.js backend. It serves as the primary workspace for visualizing agent status, managing room flows, and executing automation tasks.

## Features

- **Agent Operations Dashboard**: Visualization portals (`Офис агентов.html` and `Anisa-HQ/index.html`) for monitoring active agent rooms and workflow pipelines.
- **Operational Specifications**: Protocol documentation (`Офис агентов.md`) detailing agent roles, states, and coordination rules.
- **Bot Orchestration Backend**: Node.js service (`Anisa-HQ/bot/`) for task execution and runtime logic.
- **Interface Prototype Archive**: A collection of historical UI iterations and design prototypes (`Anisa-HQ/archive/`) covering chat prototypes, top-down layouts, and room flows.
- **Automation Utilities**: Batch scripts (`start.bat`, `push.bat`) for streamlined local service execution and repository synchronization on Windows.

## Technology Stack

- **Backend**: Node.js, JavaScript (CommonJS)
- **Frontend**: HTML5, Vanilla JavaScript, CSS3
- **Automation**: Windows Batch Scripting (.bat)

## Prerequisites

- [Node.js](https://nodejs.org/) (version 16.x or later)
- Git
- A modern web browser

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   cd Anisa-HQ
   ```

2. Install backend dependencies:
   ```bash
   cd Anisa-HQ/bot
   npm install
   ```

## Running & Development

### Web Dashboards
Open the following files directly in your browser:
- **Agent Office**: `Офис агентов.html`
- **HQ Workspace**: `Anisa-HQ/index.html`

### Backend Service
From the `Anisa-HQ/bot` directory:
- Use `start.bat` to launch the Node.js service, or run `node src/index.js` directly.

### Git Sync
- Use `Anisa-HQ\push.bat` to automate local repository synchronization on Windows.

## Project Structure

```text
. 
├── .github/                  # Automation workflows
├── assets/                   # Static branding assets
├── Anisa-HQ/
│   ├── archive/              # UI/UX design prototypes
│   ├── bot/                  # Node.js orchestration backend
│   ├── index.html            # Main workspace view
│   └── push.bat              # Repository sync script
├── Офис агентов.html         # Agent operations interface
├── Офис агентов.md           # Operational guidelines
└── README.md                 # Project documentation
```

## Contribution Guidelines

1. Ensure `Офис агентов.md` is updated to reflect changes in agent protocols.
2. Verify all backend logic within `Anisa-HQ/bot/` before submission.
3. Do not include temporary build artifacts or large archives in new commits.

## License

Licensed under the terms of the LICENSE file.