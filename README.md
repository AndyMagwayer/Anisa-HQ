# Anisa-HQ

Anisa-HQ is the central repository for the Anisa agent orchestration system. It provides a structured environment for managing agent workflows, monitoring operational status, and executing automated tasks via a Node.js backend.

## Project Overview

The repository integrates a Node.js-based automation backend with browser-based visualization tools. It serves as the primary hub for deploying and monitoring agent-driven tasks, documentation, and interface prototypes.

## Features

* **Agent Dashboard**: A browser-based interface (`Офис агентов.html`) for monitoring agent environments.
* **Automation Backend**: A Node.js service (`Anisa-HQ/bot`) for executing and orchestrating agent workflows.
* **Operational Protocols**: Centralized documentation detailing agent workflows in `Офис агентов.md`.
* **Interface Archive**: Historical UI prototypes and legacy visualizations stored in `Anisa-HQ/archive`.

## Technology Stack

* **Runtime**: Node.js (v18+ recommended)
* **Frontend**: Vanilla HTML5, CSS, and JavaScript

## Prerequisites

* [Node.js](https://nodejs.org/) (v18 or higher)
* npm (included with Node.js)

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AndyMagwayer/Anisa-HQ.git
   ```

2. Navigate to the bot directory:
   ```bash
   cd Anisa-HQ/bot
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

## Running & Development

* **Backend Service**: Run the automation bot from the `Anisa-HQ/bot` directory:
  ```bash
  npm start
  ```
* **Dashboard**: Open `Офис агентов.html` in any modern web browser to view the agent status visualization.

## Project Structure

```text
./
├── .github/              # CI/CD maintenance workflows
├── Anisa-HQ/
│   ├── archive/          # UI prototypes and legacy files
│   ├── bot/              # Node.js backend logic
│   └── index.html        # Secondary entry point
├── assets/               # Project images
├── Офис агентов.html     # Primary agent dashboard
├── Офис агентов.md       # Operational protocols
└── README.md             # Project documentation
```

## Contribution

Contributions are welcome. Please ensure that modifications follow the established architectural patterns and maintain internal consistency. Submit a Pull Request with a clear description of the proposed changes.

## License

This project is licensed under the terms defined in the [LICENSE](LICENSE) file.