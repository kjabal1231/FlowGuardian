# FlowGuardian

An orchestration framework built for monitoring goal-driven agent execution, ensuring safe operational deployment, and managing persistent data streams.

FlowGuardian provides the infrastructure necessary to manage complex agent workflows by integrating safety protocols, intelligent goal execution pipelines, persistent data tracking, and communication layer management. It is designed to ensure safe and auditable deployment of generative AI agents.

## Features

*   **Goal-Driven Orchestration:** Manages the entire lifecycle of agent execution based on defined goals and timelines.
*   **Safety Pipeline:** Implements systems to monitor agent execution, enforce safety protocols, and prevent unsafe operational deployments.
*   **Protocol Management:** Handles communication and motion protocols (`mcp_server.py`, `motion_protocol.py`).
*   **Data Persistence:** Manages persistent data streams, token tracking, and inference data management via dedicated database modules.
*   **Deployment Control:** Features a reliable deployer component for ensuring controlled and stable releases of orchestrated agents.
*   **System Metadata Tracking:** Collects and manages critical system metadata related to agent activities and states.
*   **Testing Assurance:** Comprehensive test suites (`tests/`) verifying the functionality and safety mechanisms of the orchestration flow.

## Structure

The repository is organized to separate core system components, agent workflows, monitoring processes, persistence layer, and governance logic.

### Core Logic
*   `src/`: Contains the main implementation for all framework components.
    *   `src/goal_api.py`: Handles interactions with the overarching goal definitions.
    *   `src/deployer.py`: Manages the safe operational deployment process.
    *   `src/safety_pipeline.py`: Implements the safety checks and monitoring pipeline.
    *   `src/timeline_generator.py`: Structures and manages agent timelines.
    *   `src/motion_protocol.py`: Defines communication protocols used by agents.
    *   `src/network/mcp_server.py`: Manages network-based communication endpoints.
    *   `src/core/slayer_search_design.py`: Contains the design for efficient searches and agent routing logic.
    *   Other modular scripts cover core tasks like monitoring, prompting, training oversight, and utility functions (e.g., `src/prompting_guide.py`, `src/training_monitor.py`, `src/system_metadata.py`).

### Data Management
*   `src/db/`: Directory housing all database-related classes for data management.
    *   `src/db/db_manager.py`: High-level database interaction manager.
    *   `src/db/inference_data.py`: Manages storage and retrieval of inference results.
    *   `src/db/token_persistence.py`: Handles the persistent tracking of system and session tokens.

### Utilities and Examples
*   `src/utils/`: Utility scripts for supplementary operational tasks.
    *   `src/utils/weight_streaming_benchmarks.py`: Benchmarks and metrics for performance weights.
    *   `src/utils/json_repair_script.py`: Tools for maintaining data integrity through scriptable repair functions.
*   `src/promptise_agent_example.py`: Provides an example implementation of an agent prompting sequence.
*   `src/fm_chunk_driver.py`: Focuses on managing functionality for process or data chunking.

### Testing
*   `tests/`: Contains unit and integration tests ensuring the integrity and correctness of the orchestration framework.
    *   `tests/test_governance.py`
    *   `tests/test_ducklake.py`
    *   `tests/test_filesystem_cache.py`
    *   `tests/test_native_assembly_composition.py`

## Setup

As an orchestration framework built on established Python components, general setup follows standard practices. Specific dependency details should be reviewed in ancillary documentation or within the project's environment configuration files (such as `zero_native.toml`).

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kjabal1231/FlowGuardian.git
    cd FlowGuardian
    ```

2.  **Environment Setup:**
    Install necessary Python dependencies using configuration specifications detailed in `zero_native.toml` to ensure the correct runtime environment for dependencies like networking, database connectors, and performance metrics is met.

3.  **Execution:**
    Orchestrated agent flows are initiated via the `goal_api.py` interface, governed by the `safety_pipeline.py` ensuring compliance with all operational constraints defined by the system metadata (`system_metadata.py`).