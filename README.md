# Event-Driven Drone Fleet Management Platform

> A multi-service backend for managing drone fleets, missions and campaigns, with real-time telemetry ingestion, live video streaming and a drone simulator for testing.

**Period:** Apr 2021 – Jun 2024 · **Role:** Backend Engineer · **Team:** Product engineering team

## Overview

The platform serves organisations that operate fleets of drones, for example for agricultural imaging. Operators need to define missions and campaigns, send commands to drones, watch their status live and collect the imagery and telemetry they produce.

The system exposes a REST API and real-time WebSocket channels to web and mobile clients. It talks to drones over a lightweight messaging protocol, stores telemetry and heartbeats in a geospatial database, and relays live video through a WebRTC gateway. A drone simulator with its own control UI lets the team test the whole pipeline without hardware.

## My contribution

- Built event-driven services that connect drones to the platform through a message broker, queues and Celery workers
- Implemented the real-time layer with Django Channels and geospatial models with PostGIS
- Worked on the drone simulator for end-to-end testing, Pydantic message validation, and CI/CD with centralized logging

## Architecture

The system is an event-driven set of services. Drones publish telemetry and heartbeats to an MQTT broker. Standalone ingest services and in-app subscribers route those messages into a message queue, where consumers in the main web application persist them to a PostGIS database and push updates to connected clients over WebSockets. Commands travel back to drones over MQTT. A WebRTC gateway handles live video, background workers run asynchronous tasks, and the whole stack runs in containers with centralised logging.

```mermaid
flowchart LR
    subgraph sg1["Client"]
        n_client["Web/mobile clients"]
    end
    subgraph sg2["Backend"]
        n_django["REST API and WebSocket application"]
        n_ingest["MQTT ingest services"]
        n_celery["Background task worker"]
    end
    subgraph sg3["Data"]
        n_db[("Geospatial relational database")]
        n_mqtt[/"MQTT broker"/]
        n_rabbit[/"Message queue"/]
    end
    subgraph sg4["Infrastructure"]
        n_janus["WebRTC video gateway"]
        n_logs["Centralised logging stack"]
    end
    subgraph sg5["External services"]
        n_drone{{"Drones / simulator"}}
        n_partner{{"External partner API"}}
    end
    n_client -->|REST and WebSocket| n_django
    n_drone -->|telemetry and heartbeats| n_mqtt
    n_mqtt -->|subscribe| n_ingest
    n_ingest -->|route by key| n_rabbit
    n_rabbit -->|consumers| n_django
    n_django -->|persist| n_db
    n_django -->|commands| n_mqtt
    n_drone -->|video| n_janus
    n_client -->|WebRTC| n_janus
    n_django -->|forward telemetry| n_partner
    n_django -->|tasks| n_celery
    n_django -->|logs| n_logs
```

### How it works

1. Drones, or the simulator, publish telemetry and heartbeats to the MQTT broker.
2. Ingest services subscribe to the broker and route messages into RabbitMQ by routing key.
3. Consumers in the Django application read from the queue and save the data to PostgreSQL/PostGIS.
4. Channels consumers push drone status, images and presence updates to clients over WebSockets.
5. Operators issue commands through the REST API, and the backend publishes them to drones over MQTT.
6. Live video flows from drones to the WebRTC gateway, and clients view it with one video room per campaign.
7. Celery workers run background tasks. The backend can also forward telemetry to an external partner API.
8. Container logs are shipped to an Elasticsearch and Kibana stack.

## Key capabilities

**Fleet and mission management**
- REST API for drones, profiles, devices, missions, waypoints, campaigns, flights and commands.
- Account management with JWT authentication and email flows.
- Auto-generated Swagger API documentation.

**Telemetry and real-time communication**
- Telemetry and heartbeat ingestion from MQTT and RabbitMQ into a geospatial database.
- Standalone MQTT ingest services that route messages by key.
- WebSocket channels for drone status, images, messages and user presence.
- Forwarding of telemetry to an external partner API.

**Video and imagery**
- Live drone video streaming through a WebRTC gateway.
- Image upload, metadata and mission-image APIs, with an activity log for the camera.

**Simulation and tooling**
- Drone simulator with an HTTP API, an MQTT publisher and a React control UI.
- Partial support for launching per-mission containers.

**Operations**
- Containerised deployment for dev, QA, staging and production, with optional profiles and systemd units.
- Centralised logging.

## Engineering highlights

- Event-driven design that decouples drone connectivity from the web application through a broker and queue.
- Routing-key based message distribution shared across services.
- Asynchronous processing with Celery and queue consumers.
- ASGI real-time layer built on Channels.
- Geospatial data modelling with PostGIS.
- Containerised services with Compose profiles for environment-specific stacks.
- Staged CI/CD pipelines on GitHub Actions.
- Centralised log aggregation and search with Filebeat, Elasticsearch and Kibana.
- Automated tests with pytest, plus Black and Ruff for code quality.
- Pydantic models for validating messages.
- A simulator that makes end-to-end testing possible without physical drones.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.12, TypeScript |
| Backend | Django 5, Django REST Framework, Channels/Daphne |
| Async and messaging | Celery, RabbitMQ, MQTT (Mosquitto) |
| Database | PostgreSQL/PostGIS |
| Video | Janus WebRTC Gateway, aiortc, OpenCV |
| Frontend | React 19, Vite |
| Infrastructure | Docker, Docker Compose |
| Logging | Elasticsearch, Kibana, Filebeat |
| CI/CD | GitHub Actions |
| Tooling | Poetry, pytest, Black, Ruff, Pydantic, drf-yasg |

## About this repository

The source code for this system is proprietary and is not included here. This repository only holds the case study.
