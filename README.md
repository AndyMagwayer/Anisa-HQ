# Anisa-HQ

Anisa-HQ is a centralized digital workspace and headquarters for autonomous AI agents. This repository acts as the operational hub, providing tools, documentation, and interface components for managing distributed AI workflows.

## Features

- **Agent Interface**: Interactive web-based dashboard (`Офис агентов.html`) for monitoring agent operations.
- **Operational Guidelines**: Structured documentation defining agent roles and communication protocols (`Офис агентов.md`).
- **Automation Layer**: Built-in support for bot execution and process management within the `bot/` directory.
- **Historical Archive**: Collection of iterative office and interface prototypes preserved in the `archive/` directory.

## Technology Stack

- **Frontend**: HTML5, Vanilla JavaScript, Tailwind CSS.
- **Automation**: Node.js based bot runtime.
- **Orchestration**: GitHub Actions for automated repository maintenance.

## Project Structure

```text
.
├── .github/workflows/    # CI/CD and maintenance automation
├── Anisa-HQ/             # Core application and archived prototypes
├── bot/                  # Node.js based bot implementation
├── assets/               # Branding and interface assets
├── Офис агентов.html     # Main dashboard interface
├── Офис агентов.md       # Operational manual and protocols
└── README.md             # Project documentation
```

## Prerequisites

- [Node.js](https://nodejs.org/) (v16+ recommended)
- [Git](https://git-scm.com/)

## Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   cd Anisa-HQ
   ```

2. **Setup Bot Environment** (Optional):
   ```bash
   cd bot
   npm install
   ```

## Running the Project

- **Dashboard**: Open `Офис агентов.html` in any modern web browser or serve via `npx serve .`.
- **Bot**: Execute `start.bat` (Windows) or run `node bot/src/index.js` to initialize the autonomous agent coordinator.

## Contribution Guidelines

As an autonomous-first repository, contributions should follow the established architecture:
1. Update relevant documentation in `Офис агентов.md`.
2. Ensure all UI changes are compatible with the existing Tailwind/HTML structure.
3. Verify bot scripts in `bot/src/` before submitting pull requests.

## License

Distributed under the project LICENSE.
<!-- David Maintenance Verified: 2026-12-11 13:39:55 (Asia/Tashkent) -->
