# Project Folder Structure

## High-Level Organization

```
observability-research/
├── infrastructure/        # All IaC code and infrastructure configurations
├── application/           # Sample microservices application
├── observability-config/  # Observability stack configurations
├── scripts/              # Utility and automation scripts
└── docs/                 # Documentation and diagrams
```

## Detailed Structure

### 1. Infrastructure Directory
Contains all Infrastructure as Code for provisioning and managing the observability stack.

```
infrastructure/
├── terraform/                 # Terraform IaC modules
│   ├── modules/              # Reusable Terraform modules
│   │   ├── eks/             # EKS cluster module
│   │   ├── monitoring/      # Prometheus/Grafana setup
│   │   ├── logging/         # ELK/OpenSearch setup
│   │   ├── tracing/         # Jaeger/Tempo setup
│   │   ├── networking/      # VPC, subnets, security groups
│   │   └── storage/         # S3, EBS for persistence
│   ├── environments/         # Environment-specific configurations
│   │   ├── local/           # Local development (Docker)
│   │   ├── dev/             # Development environment
│   │   └── prod/            # Production environment
│   └── terraform.tf         # Main Terraform configuration
├── kubernetes/               # Kubernetes manifests
│   ├── namespaces/          # Namespace definitions
│   ├── base/                # Base Kustomize configurations
│   ├── overlays/            # Environment-specific overlays
│   └── helm/                # Helm charts
│       ├── observability/   # Custom observability stack chart
│       └── values/          # Environment-specific values
└── docker/                   # Docker configurations
    ├── compose/             # Docker Compose files
    │   ├── observability.yml # Observability stack
    │   └── application.yml   # Sample application
    └── images/              # Custom Docker images
```

### 2. Application Directory
Sample microservices application demonstrating observability instrumentation.

```
application/
├── frontend/                 # React frontend application
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── services/        # API services
│   │   ├── telemetry/       # Frontend observability
│   │   └── utils/
│   ├── public/
│   ├── Dockerfile
│   └── package.json
├── backend-api/              # Main API service
│   ├── src/
│   │   ├── api/            # API routes
│   │   ├── models/         # Data models
│   │   ├── services/       # Business logic
│   │   ├── middleware/     # Express middleware
│   │   └── telemetry/      # Observability instrumentation
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
├── backend-worker/           # Background worker service
│   ├── src/
│   │   ├── workers/        # Worker implementations
│   │   ├── queues/         # Queue management
│   │   ├── tasks/          # Task definitions
│   │   └── telemetry/      # Worker observability
│   ├── tests/
│   ├── Dockerfile
│   └── requirements.txt
└── database/                 # Database schemas and migrations
    ├── migrations/          # Database migrations
    ├── seeds/              # Seed data
    └── schemas/            # Schema definitions
```

### 3. Observability Configuration
Centralized configurations for all observability tools.

```
observability-config/
├── prometheus/               # Prometheus configurations
│   ├── prometheus.yml       # Main configuration
│   ├── alerts/              # Alert rules
│   │   ├── application.yml  # Application alerts
│   │   ├── infrastructure.yml # Infra alerts
│   │   └── slo.yml         # SLO-based alerts
│   └── recording-rules/     # Recording rules
├── grafana/                  # Grafana configurations
│   ├── dashboards/          # Dashboard JSON files
│   │   ├── overview.json    # System overview
│   │   ├── application.json # Application metrics
│   │   ├── infrastructure.json # Infra metrics
│   │   └── slo.json        # SLO dashboard
│   ├── provisioning/        # Datasource configs
│   └── plugins/             # Custom plugins
├── elasticsearch/            # Elasticsearch/OpenSearch configs
│   ├── indices/             # Index templates
│   ├── pipelines/           # Ingest pipelines
│   └── ilm-policies/        # Lifecycle policies
├── jaeger/                   # Jaeger configurations
│   ├── sampling/            # Sampling strategies
│   └── storage/             # Storage configs
├── opentelemetry/           # OpenTelemetry collector configs
│   ├── collector.yml        # Main collector config
│   └── processors/          # Custom processors
└── alertmanager/            # AlertManager configuration
    ├── alertmanager.yml     # Main config
    └── templates/           # Notification templates
```

### 4. Scripts Directory
Automation and utility scripts.

```
scripts/
├── setup/                    # Initial setup scripts
│   ├── install-dependencies.sh
│   ├── configure-local-env.sh
│   └── init-terraform.sh
├── deploy/                   # Deployment scripts
│   ├── deploy-infrastructure.sh
│   ├── deploy-application.sh
│   └── rollback.sh
├── monitoring/              # Monitoring utilities
│   ├── health-check.sh
│   ├── backup-metrics.sh
│   └── export-dashboards.sh
└── development/             # Development helpers
    ├── generate-load.sh     # Load testing
    ├── seed-data.sh        # Database seeding
    └── port-forward.sh     # K8s port forwarding
```

### 5. Documentation Directory
Project documentation and architecture diagrams.

```
docs/
├── architecture/            # Architecture documentation
│   ├── README.md           # Architecture overview
│   ├── diagrams/           # Architecture diagrams
│   │   ├── c4-context.puml
│   │   ├── c4-container.puml
│   │   └── data-flow.puml
│   └── decisions/          # Architecture Decision Records (ADRs)
├── deployment/             # Deployment guides
│   ├── local-setup.md
│   ├── aws-deployment.md
│   └── troubleshooting.md
├── runbooks/               # Operational runbooks
│   ├── incident-response.md
│   ├── scaling.md
│   └── disaster-recovery.md
└── api/                    # API documentation
    ├── openapi.yml         # OpenAPI specification
    └── postman/            # Postman collections
```

## Root Level Files

```
observability-research/
├── README.md               # Project overview and quick start
├── PROJECT_OVERVIEW.md     # Detailed project documentation
├── FOLDER_STRUCTURE.md     # This file
├── Makefile               # Common commands and shortcuts
├── .env.example           # Environment variables template
├── .gitignore             # Git ignore rules
└── LICENSE                # License file
```

## Key Design Principles

### 1. Separation of Concerns
- **Infrastructure**: All IaC code isolated from application code
- **Configuration**: Centralized observability configurations
- **Application**: Clean separation between frontend, backend, and worker services

### 2. Environment Parity
- Consistent structure across local/dev/prod environments
- Environment-specific configs in dedicated directories
- Shared base configurations with overlays

### 3. Modularity
- Reusable Terraform modules
- Helm charts for Kubernetes deployments
- Shared telemetry libraries across services

### 4. Documentation as Code
- Architecture diagrams in PlantUML
- API specs in OpenAPI format
- Runbooks in Markdown

### 5. Automation First
- Scripts for common operations
- Infrastructure provisioning via code
- Makefile for common tasks

## Usage Guidelines

### Starting New Development
1. Clone repository
2. Run `scripts/setup/install-dependencies.sh`
3. Configure `.env` from `.env.example`
4. Run `make local-up` to start local environment

### Adding New Services
1. Create service directory under `application/`
2. Add Dockerfile and docker-compose service
3. Create telemetry module following existing patterns
4. Update Kubernetes manifests and Helm values

### Modifying Infrastructure
1. Create/modify Terraform modules
2. Test in local environment first
3. Apply to dev environment
4. Create PR for production changes

### Adding Observability Features
1. Update configurations in `observability-config/`
2. Add corresponding dashboards/alerts
3. Document in runbooks
4. Update integration tests