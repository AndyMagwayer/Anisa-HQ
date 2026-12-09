# Anisa-HQ

Anisa-HQ is the central repository for the Anisa agent orchestration system. It integrates a Node.js automation backend with a browser-based visualization suite for agent environment monitoring.

## Features

* **Agent Dashboard**: A browser-based interface provided by `Офис агентов.html` for visual monitoring.
* **Automation Backend**: A Node.js service located in `Anisa-HQ/bot` for task orchestration.
* **Operational Protocols**: Centralized documentation of agent workflows in `Офис агентов.md`.
* **Interface Archive**: Historical UI prototypes located in `Anisa-HQ/archive` for architectural reference.

## Technology Stack

* **Runtime**: Node.js (v18+)
* **Frontend**: Vanilla HTML5, CSS, and JavaScript

## Prerequisites

* [Node.js](https://nodejs.org/) (v18 or higher)
* npm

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

* **Backend Service**: Start the automation bot from the bot directory:
  ```bash
  npm start
  ```
* **Dashboard**: Open `Офис агентов.html` in any modern web browser to view the agent status visualization.

## Project Structure

```text
./
├── .github/              # CI/CD workflows
├── Anisa-HQ/             # Core application modules
│   ├── archive/          # Legacy UI prototypes
│   ├── bot/              # Node.js backend service
│   └── index.html        # Secondary entry point
├── assets/               # Project images and assets
├── Офис агентов.html     # Primary agent dashboard
├── Офис агентов.md       # Operational protocols
└── README.md             # Project documentation
```

## Contribution

Contributions are welcome. Please ensure that modifications follow existing architectural patterns. Submit a Pull Request with a clear description of the proposed changes.

## License

This project is licensed under the terms defined in the [LICENSE](LICENSE) file.