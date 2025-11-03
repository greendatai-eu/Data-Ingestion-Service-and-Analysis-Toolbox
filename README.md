![GreenDataI Logo](./docs/greendatailogo.png)

# T3.5: Data Ingestion Service and Analysis Toolbox (overview)

A knowledge-graph–driven system for defining, validating, and materializing data-processing flows. It lets users describe “flows” of tasks (source → optional processing → sink), persists the flow semantics in a graph database using an underlying GraphQL-based ontology, and materializes executable pipelines (Airflow DAGs) to run those flows against real data endpoints (e.g., REST APIs, TinyDB, HDFS, Kafka).

This repository contains documentation only as well as a video demonstration of the system. However, the actual implementation lives in Konnecta's private GitLab repositories. Further information on the system and its implementation can be found in the GREEN.DAT.AI project's deliverables D3.1 and D3.2.

## What the system does

- Models flows, tasks, and data endpoints as a graph and validates their relationships.
- Provides a frontend to create and manage flows, tasks, endpoints, and schemas.
- Exposes an API for flow/task lifecycle operations and data-endpoint management.
- Translates finalized flows into Airflow DAGs and deploys them for execution.
- Stores resulting data in configured sinks (e.g., HDFS folders, Kafka topics, TinyDB tables).

## Why it exists

- Make data pipelines explicit, consistent, and queryable as a knowledge graph.
- Separate semantic flow design from execution details.
- Automate pipeline generation to reduce operational toil and drift.

## How it works (high-level)

1. Design
   - Users create a Flow and add Tasks:
     - SourceTask (ingest from REST/TinyDB/etc.)
     - Optional processing: 
        - FilterTask (filter specific parts of the ingested data), 
        - TransformTask (change the ingested data structure), 
        - ThresholdTask (set data-based thresholds and act upon them), 
        - StatisticsTask (analyse ingested data).
     - SinkTask (write to HDFS/Kafka/TinyDB, etc.)
   - Users configure Data Endpoints (HDFS/Kafka/TinyDB/REST) and, where applicable, containers (folders, topics, tables).

2. Persist and validate
   - The API records flow/task metadata and relationships in Neo4j via a GraphQL schema and performs consistency checks (e.g., container existence, type compatibility, task ordering).

3. Finalize and generate
   - When a flow is finalized, a DAG Builder compiles a Jinja-based Airflow DAG composed of task functions matching the designed flow, and deploys it to Airflow.

4. Execute
   - Airflow runs the DAG on schedule or ad hoc, calling task functions that read from sources, process data, and write to sinks. Outputs are stored per the configured endpoint/format.

An architecture flowchart of the system follows:
![Architecture](./docs/architecture.png)

## Core components

- Frontend (React)
  - Management UI with pages for:
    - Overview: summarized flow list
    - Flows: initialize/finalize flows
    - Tasks: create and configure tasks per flow
    - Data Endpoints: configure HDFS/Kafka/TinyDB/REST endpoints and containers
    - Schemas: manage text-based schemas (CSV/JSON/XML)
  - Talks to the API via Axios; environment-driven API base URL.

- Graph API (FastAPI)
  - REST endpoints for:
    - Flows: initialize/finalize
    - Tasks: source, sink, transform, threshold, filter, statistics (init → enrich → finalize)
    - Data Endpoints: CRUD for REST/HDFS/Kafka/TinyDB and container helpers
    - Text Data Artifacts: schema and format helpers
  - Orchestrates validations, maps business actions to GraphQL operations, and keeps the graph consistent.

- Apollo GraphQL Server
  - GraphQL schema for the domain (flows, tasks, endpoints, artifacts).
  - Powered by @neo4j/graphql to persist/query Neo4j with minimal boilerplate.

- DAG Builder (Airflow integration)
  - Python package that:
    - Fetches the finalized flow graph and task metadata.
    - Assembles per-task Python functions (source/transform/filter/threshold/statistics/sink).
    - Renders a DAG via Jinja and writes it into Airflow’s DAGs directory for scheduling.

- Storage & Messaging
  - Neo4j: knowledge graph backing the entire model.
  - HDFS: sink for files (folders as containers).
  - Kafka: topics as containers for streaming sinks.
  - TinyDB: lightweight source/sink for tabular JSON-like data.

## Flow and task model (summary)

- Flow lifecycle
  - Initialize → add tasks in order → finalize (locks semantics, enables DAG generation)
- Task types
  - SourceTask: ingest (REST, TinyDB, etc.)
  - TransformTask: JSON-to-JSON style transforms
  - FilterTask: JSON filters with conditions
  - ThresholdTask: rule-based triggers
  - StatisticsTask: descriptive stats and forecasts (AR, MA, ARMA, ARIMA, SARIMA)
  - SinkTask: write to HDFS/Kafka/TinyDB; validates container/type compatibility
- Data endpoints
  - REST (method, parameters, base URL)
  - HDFS (folders)
  - Kafka (topics)
  - TinyDB (tables, fields)

## Development notes

- Monorepo structure (private):
  - Frontend (React 18, React Router, Axios)
  - Graph API (FastAPI, Pydantic, Uvicorn)
  - Apollo Server (Node, @neo4j/graphql)
  - DAG Builder (Python package; Jinja2, Airflow integration)
  - Infra targets (Neo4j, Kafka/ZooKeeper, HDFS, Airflow)
- Containerized development
  - Docker Compose orchestrates services.
  - Key ports (typical defaults):
    - Frontend: 3000/3001
    - Graph API: 5000
    - Apollo: 4000
    - Neo4j: 7474 (browser), 7687 (bolt)
    - Airflow Webserver: 8080
- Configuration
  - Frontend: REACT_APP_GRAPH_API_URL
  - Graph/API/DB: Neo4j bolt URL, credentials, and service URLs via env vars
  - Airflow mounts for DAGs/logs, and TinyDB storage

## Typical user journey

1. Create or select a Flow.
2. Create a SourceTask (pick a source endpoint and options).
3. Optionally add Filter/Transform/Threshold/Statistics tasks.
4. Create a SinkTask (select sink endpoint and container).
5. Finalize the Flow.
6. Trigger DAG generation and run from Airflow.
7. Validate outputs in the chosen sink.

Please consult the video demonstration included in this folder for an example of the above.

## Non-goals and scope

- This platform focuses on orchestrating declarative flow semantics and materializing them into Airflow DAGs.
- It is not a generic streaming engine; execution is delegated to Airflow and task-specific functions.

## License and usage

- The implementation is private. This public repository shares documentation for evaluation and collaboration purposes.
- If you need code access, please request it through the project maintainers.
