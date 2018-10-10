# router-agent

A unified system integrating data storage, state management, and autonomous agents to orchestrate complex application workflows and information routing.

## Description

router-agent is an advanced framework designed to manage and automate complex workflows by unifying disparate elements of data storage, state tracking, system configuration, and autonomous execution agents. It focuses on the routing and orchestration of information and application tasks, serving as a centralized hub for sophisticated data retrieval, process execution, and intelligent decision-making.

The system leverages a layered architecture, utilizing robust data models, real-time networking capabilities, and dedicated autonomous agent modules to orchestrate workflows seamlessly.

## Features

*   **Autonomous Agent Orchestration:** Provides core functionalities for autonomous agents, utilizing a Retrieval-Augmented Generation (RAG) agent and an Electrolite Engine for complex information processing and decision-making.
*   **State Management:** Comprehensive state management capabilities for tracking complex workflow progress and maintaining system consistency, managed through a dedicated hooks system.
*   **Data Persistence:** Integrated data storage mechanisms ensuring that workflow states and routing information are reliably persisted via a dedicated web message store.
*   **Application Routing & Networking:** Includes specialized network modules (e.g., Arcnext Bridge, External Host Search) enabling intelligent information routing and integration between services.
*   **Workflow Tracking:** Tools to track editing source details and monitor step executions, facilitating end-to-end transparency of complex application flows.
*   **Infrastructure as Code (IaC):** Deployable infrastructure definition using Terraform for robust and repeatable environment setup.

## Architecture

The `router-agent` is built on a unified structure that separates concerns into Infrastructure, Core Logic (Agents and Engines), Data Management, and User Interfaces.

*   **Infrastructure Layer:** Defines environment setup using Terraform.
*   **Core Engine Layer:** Houses the autonomous agents (`rag_agent.ts`), advanced computation engines (`electrolite_engine.ts`), and state managers (`hooks_manager.ts`).
*   **Network & Integration Layer:** Manages external communications and service discovery through bridge and search utilities.
*   **Data Layer:** Provides persistent storage for interactions and messages via the Web Message Store.
*   **Interface Layer (Front-end/Tools):** Connects the backend logic to user interaction, including specific page configurations (e.g., investment page, calendar forms).

## Setup

### Prerequisites

*   Node.js and npm
*   Terraform
*   Docker (may be required for environment setup)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/britcummings1837/router-agent.git
    cd router-agent
    ```

2.  Set up Terraform environment and initialize infrastructure:
    (Follow instructions specified in `infrastructure.tf`)

3.  Install project dependencies:
    ```bash
    npm install
    ```

## Usage

The core functionality involves interacting with the agent services and the defined state management layers:

*   **Workflow Orchestration:** Complex application workflows are initiated and managed via the core agent logic, driven by states tracked through the `hooks_manager`.
*   **Information Routing:** Utilize network services like the Arcnext Bridge or External Host Search for efficient routing and data access between systems.
*   **Data Flow:** Messages and state updates are persisted through the `web_message_store` database module.
*   **Agent Execution:** Agents process complex information using the Electrolite Engine and RAG for contextualized outcomes.

## Development

For contributions and detailed implementation, please refer to the file structure in the repository.