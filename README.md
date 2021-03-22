# Scene-Mapper

A comprehensive framework for visualizing scene data, managing complex workflow states, and handling real-time graphical rendering. Scene-Mapper is designed to provide a unified system for processing complex scene information, orchestrating operational workflows, and performing dynamic graphical updates.

## Features

*   **Scene Visualization:** Dedicated components for visualizing complex scene data in real-time.
*   **Workflow Management:** Robust handling of complex workflow states and scheduling mechanisms to ensure sequential operations.
*   **Real-Time Rendering:** Implementation of systems for handling and rendering dynamic graphical outputs based on scenario data.
*   **Data Persistence:** Integrated services for managing data using distinct layers for application settings, internal data logs, and tool store information.
*   **Modular Architecture:** A structured framework built upon core components for networking, utility functions, core state management, and specific agent/view modules.

## Setup Instructions

### Prerequisites

This project relies on a multi-faceted architecture including infrastructural definitions, core processing modules, and state management.

1.  **Infrastructure Tooling:** Ensure you have the necessary provisioning tools (e.g., Terraform) installed to manage the underlying infrastructure resources defined in the repository files.
2.  **Runtime Environment:** Since core logic is implemented primarily in Swift, development and deployment environments must be configured for Swift compiler support (e.g., Xcode, appropriate command-line tools).

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev420/Scene-Mapper.git
    cd Scene-Mapper
    ```

2.  **Infrastructure Setup (Terraform):**
    To provision the required cloud and backend infrastructure defined in `.tf` files, initialize and apply the necessary configuration:
    ```bash
    terraform init
    terraform apply
    ```

3.  **Application Logic Setup:**
    To develop or execute the core framework logic (Swift files), ensure your project settings correctly handle the Swift package or module dependencies and compilation targets.

## Architecture Overview

Scene-Mapper employs a layered architecture to successfully manage complex tasks:

### Core Logic Modules (`src/`)

The central components handle the crucial aspects of mapping, scheduling, and state management:

*   **Scene Scheduling (`src/core/scene_scheduler.swift`, `src/core/phase_3_workflow.swift`):** Manages the sequenced execution of scene operations and workflow states.
*   **Issue and Data Management (`src/core/issue_model.swift`, `src/db/counter_log_sheet.swift`, `src/db/appsettingsstore.swift`):** Provides interfaces for storing application settings, tracking workflow logs, and managing dynamic data entities.
*   **Rendering and State (`src/core/graphics_state.swift`, `src/enginerenderer.swift`):** Responsible for managing the global state of the scene data and executing the real-time graphical rendering process.

### Connectivity and Utility (`src/network/`, `src/utils/`)

Modules focused on I/O and helper functions:

*   **Network Services (`src/network/compressionlayer.swift`, `src/network/translation_service.swift`):** Handle data communication, including compressed payload handling and translation services necessary for external data interaction.
*   **Utility Functions (`src/utils/paleerparser.swift`, `src/utils/ls_tree.swift`):** Provide cross-cutting utilities for data parsing, directory listings, configuration, and command-line formatting.

### View and Agent Layer (`src/views/`, `src/agents/`)

These sections handle user interaction interfaces and external operational tasks:

*   **Visualization Views (`src/views/browser_state_views.swift`, `src/views/johnny_screensaver_view.swift`):** Components focused on presenting scene data and real-time graphical feedback to the user.
*   **Agents (`src/agents/powermate_agent.swift`):** Represents active agents designed to execute specific functions within the scene workflow.

## Development Notes

The repository contains detailed testing suites (`tests/`) ensuring the reliability and correctness of the scene calculations, command-line interfaces (`tests/jq_executable_tests.swift`), network logic, and state handling before feature integration.