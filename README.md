# AgentFlowDesk

AgentFlowDesk is a comprehensive framework designed for coordinating multi-agent actions, enabling dynamic runtime execution, and providing contextual file management within remote systems. It acts as an orchestration layer, allowing complex operations to be broken down into manageable agent workflows with real-time feedback and system monitoring.

This repository implements the core components required to build scalable and context-aware agent systems, focusing on orchestration, performance tracking, input handling, and file system interaction.

## Features

*   **Multi-Agent Coordination:** A framework for coordinating and managing interactions between multiple autonomous agents.
*   **Dynamic Runtime Execution:** Supports the execution of workflows based on dynamic conditions and runtime states.
*   **Contextual File Management:** Tools designed for managing file hierarchies, defining data paths, and handling file operations in a remote context.
*   **Runtime Analysis & Monitoring:** Dedicated modules for tracking performance events, logging, and inspecting real-time data flow.
*   **Agent Capabilities:** Includes modules for agent definitions, command interaction, and external tool calling/response handling.
*   **System Configurability:** Features components for argument parsing, options routing, deployment control, and configuration viewing (e.g., environment settings, security guides).

## Installation

AgentFlowDesk is designed to be deployed via Docker.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/samantha-wu-1029/AgentFlowDesk.git
    cd AgentFlowDesk
    ```

2.  **Build and Run the Docker container:**
    (Refer to the local `dockerfile` for specific setup details.)
    ```bash
    docker build -t agentflowdesk .
    docker run -d --name agentflowdesk agentflowdesk:latest
    ```

## Setup

The system uses a layered approach, integrating UI/component definitions with back-end executive logic. Core functionality involves mapping agent definitions, parsing commands, and facilitating context-aware remote system access.

Detailed setup requires configuring the various routing mechanisms (e.g., extensions, msw handlers) and establishing agent definitions before activating runtime flows.

## Architecture Highlights

The framework's architecture is divided into several core functional areas:

*   **Agent and Flow Management:** Defines the logic for agent interactions, execution scheduling (`runtime_executor.ts`, `daemon_step.ts`), agent explorers (`explorer_agent.ts`), and transaction processing.
*   **Context and Input Handling:** Manages how commands, arguments, and system parameters are parsed and used to guide agent decisions (`options_parser.ts`, `args_parser.ts`, `tag_search_params.ts`).
*   **Remote System and File Interface:** Modules provide methods for interacting with external states, including command scanning, static file serving, and file storage adapter logic (`static_file_server.ts`, `library_storage_adapter.ts`, `folderable_layout.tsx`).
*   **Observability:** Comprehensive logging and performance tracking systems (`performance_events.ts`, `logger_config.ts`).
*   **User Interface Components:** Components for displaying complex information and managing user interaction in a dynamic way (`info_card.tsx`, `deploy_dialog.tsx`, `example_combobox_responsive.tsx`).

---
*A full understanding of the internal mechanics, security protocols, and workflow definitions can be found by exploring the `src/` directories.*