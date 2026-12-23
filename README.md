# GeoDispatch · From earthquake alert to rescue task

**DevOps and observability · Four-person project at 1337, 42 Network**

An earthquake alert arrives. Which devices are inside the danger zone? Is someone already responding? Our prototype brings the map, recommended actions and task assignments into one dashboard.

[Explore the interactive walkthrough](https://houssam-idrissi.vercel.app/#projects/geodispatch)

## What happens to an alert

```mermaid
flowchart TD
    A[Earthquake alert] --> B[PostGIS identifies devices in the danger zone]
    B --> C[Local AI suggests actions]
    C --> D[Operator review]
    C -->|Model unavailable| E[Rule-based recommendations]
    E --> D
    D --> F[Record the decision]
    F --> G[Update dashboard via WebSockets]
    G --> H[Claim and resolve rescue task]
```

Two operators can see the same task at once. A database lock prevents both from claiming it. Role permissions determine who can act. The dashboard supports English, French and Arabic, including right-to-left navigation.

## My work

I focused on two questions the team would face during a demo.

### An alert is missing. Where did it stop?

I configured Prometheus to collect service, host and PostgreSQL metrics, then built Grafana dashboards and alert rules. The dashboards help identify when a slowdown started. To investigate individual requests, I routed logs from Filebeat through Logstash into Elasticsearch so we could search across services in Kibana.

I also added health and readiness checks to Docker Compose, configured HTTPS through Nginx and wrote Python integration checks for GitHub Actions. A running process can still be waiting for its database. Readiness makes that distinction visible.

### If the database fails, what can we recover?

I automated PostgreSQL backups, retention and status reporting. A SQL check counts tables after restoration. This is an initial check that the schema is present. Verifying every record would require additional checks.

## Outcome and limits

The team can run the workflow locally from intake through task resolution and review the decisions afterward. The prototype covers earthquakes only. SMS delivery is simulated, local inference can be slow on a CPU, and real-world effectiveness has not been established.

**Team stack** · Go, Python/FastAPI, SolidJS, MapLibre, PostgreSQL/PostGIS, Ollama and WebSockets.

This public case study documents the workflow and my contributions. Team source code is excluded.
