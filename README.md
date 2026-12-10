# Anisa-HQ

Anisa-HQ serves as the central repository for the Anisa agent orchestration system, providing a foundation for managing agent workflows and operational monitoring via a Node.js-based backend and browser-integrated dashboards.

## Project Overview

The repository contains the logic and interface components required to orchestrate agent-driven tasks. It separates core automation services from visual dashboard prototypes, providing a lightweight environment for deploying and managing operational protocols.

## Features

* **Agent Dashboard**: Interactive browser-based visualization located at `Офис агентов.html`.
* **Automation Backend**: A modular Node.js service located in `Anisa-HQ/bot` for handling task execution.
* **Operational Protocols**: Centralized documentation in `Офис агентов.md` detailing system workflows.
* **Interface Archive**: Historical UI prototypes and legacy visualizations stored in `Anisa-HQ/archive`.

## Technology Stack

* **Runtime**: Node.js (v18+ recommended)
* **Frontend**: Vanilla HTML5, CSS, and JavaScript
* **Dependency Management**: npm

## Prerequisites

* [Node.js](https://nodejs.org/) (v18 or higher)
* npm (bundled with Node.js)

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   ```

2. Navigate to the bot directory:
   ```bash
   cd Anisa-HQ/bot
   ```

3. Install the required Node.js dependencies:
   ```bash
   npm install
   ```

## Running & Development

* **Backend Service**: Execute the automation bot from the `Anisa-HQ/bot` directory:
  ```bash
  npm start
  ```
* **Dashboard**: Open `Офис агентов.html` directly in any modern web browser to view the agent monitoring interface.

## Project Structure

```text
./
├── .github/              # CI/CD maintenance workflows
├── Anisa-HQ/
│   ├── archive/          # Legacy UI prototypes
│   ├── bot/              # Node.js automation backend
│   └── index.html        # Secondary entry point
├── assets/               # Project imagery
├── Офис агентов.html     # Primary agent dashboard
├── Офис агентов.md       # Operational protocols
└── README.md             # Project documentation
```

## Contribution

Contributions are welcome. Please ensure that modifications follow the established architectural patterns. Submit a Pull Request with a clear description of the proposed changes for review.

## License

This project is licensed under the terms defined in the [LICENSE](LICENSE) file.
<!-- David Maintenance Verified: 2026-12-10 12:05:25 (Asia/Tashkent) -->
