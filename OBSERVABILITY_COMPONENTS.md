# Observability Components Architecture

## Overview
This document details the observability stack components, their interactions, and configuration approaches for the three pillars of observability: Metrics, Logs, and Traces.

## Core Components Stack

```
┌─────────────────────────────────────────────────────────────┐
│                     Application Layer                        │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │ Frontend │    │   API    │    │  Worker  │              │
│  └──────────┘    └──────────┘    └──────────┘              │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              OpenTelemetry Instrumentation                   │
│         (Auto-instrumentation + Custom Metrics)              │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              OpenTelemetry Collector                         │
│         (Receive → Process → Export)                         │
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
    ┌──────────┐        ┌──────────┐        ┌──────────┐
    │Prometheus│        │   ELK    │        │  Jaeger  │
    │          │        │  Stack   │        │          │
    └──────────┘        └──────────┘        └──────────┘
          │                   │                   │
          ▼                   ▼                   ▼
    ┌──────────┐        ┌──────────┐        ┌──────────┐
    │ Grafana  │        │  Kibana  │        │    UI    │
    └──────────┘        └──────────┘        └──────────┘
```

## 1. Metrics Collection

### Prometheus Stack

#### Prometheus Server
- **Purpose**: Time-series database for metrics storage and querying
- **Key Features**:
  - Pull-based metrics collection
  - PromQL query language
  - Service discovery
  - Recording and alerting rules
- **Configuration**:
  ```yaml
  global:
    scrape_interval: 15s
    evaluation_interval: 15s
  
  scrape_configs:
    - job_name: 'kubernetes-pods'
      kubernetes_sd_configs:
        - role: pod
      relabel_configs:
        - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
          action: keep
          regex: true
  ```

#### Metrics Types to Collect
1. **Application Metrics**:
   - Request rate, error rate, duration (RED metrics)
   - Business metrics (orders, payments, user actions)
   - Cache hit rates
   - Queue depths

2. **Infrastructure Metrics**:
   - CPU, Memory, Disk, Network
   - Container metrics
   - Kubernetes cluster metrics
   - Database performance

3. **Custom Metrics**:
   - Feature usage
   - Performance indicators
   - SLI metrics for SLO tracking

#### Exporters
- **Node Exporter**: System-level metrics
- **cAdvisor**: Container metrics
- **Kube-state-metrics**: Kubernetes object metrics
- **Postgres Exporter**: Database metrics
- **Redis Exporter**: Cache metrics
- **Custom Exporters**: Application-specific metrics

### Grafana
- **Purpose**: Visualization and dashboarding
- **Key Dashboards**:
  1. System Overview Dashboard
  2. Application Performance Dashboard
  3. Business Metrics Dashboard
  4. SLO/Error Budget Dashboard
  5. Infrastructure Health Dashboard
- **Features**:
  - Multi-datasource support
  - Alerting integration
  - Dashboard templating
  - Annotations for events

## 2. Logging Infrastructure

### ELK Stack Alternative Options

#### Option A: Traditional ELK
- **Elasticsearch**: Log storage and indexing
- **Logstash**: Log processing and enrichment
- **Kibana**: Log visualization and search

#### Option B: Modern OpenSearch
- **OpenSearch**: Open-source Elasticsearch fork
- **Data Prepper**: Log collection and processing
- **OpenSearch Dashboards**: Visualization

#### Option C: Cloud-Native Loki
- **Grafana Loki**: Log aggregation optimized for Kubernetes
- **Promtail**: Log collection agent
- **Grafana**: Unified visualization with metrics

### Log Collection Strategy

#### Structured Logging Format
```json
{
  "timestamp": "2024-01-15T10:30:45.123Z",
  "level": "INFO",
  "service": "backend-api",
  "trace_id": "abc123def456",
  "span_id": "789ghi012",
  "user_id": "user-12345",
  "method": "POST",
  "path": "/api/orders",
  "duration_ms": 145,
  "status_code": 200,
  "message": "Order created successfully",
  "metadata": {
    "order_id": "ord-98765",
    "amount": 299.99
  }
}
```

#### Log Levels
- **DEBUG**: Detailed diagnostic information
- **INFO**: General informational messages
- **WARN**: Warning messages for potentially harmful situations
- **ERROR**: Error events that might still allow the application to continue
- **FATAL**: Severe errors that cause the application to abort

#### Log Aggregation Patterns
1. **Sidecar Pattern**: Each pod has a logging sidecar container
2. **DaemonSet Pattern**: Node-level log collection agents
3. **Direct Integration**: Applications send logs directly to storage

## 3. Distributed Tracing

### Jaeger Components

#### Architecture
```
Application → OpenTelemetry SDK → Collector → Jaeger Backend → Storage
```

#### Components
1. **Jaeger Agent**: Accepts spans from applications (optional with OTel)
2. **Jaeger Collector**: Receives and processes traces
3. **Jaeger Query**: Serves the UI and API
4. **Jaeger Ingester**: Reads from Kafka and writes to storage (streaming mode)

#### Storage Backends
- **In-Memory**: Development and testing
- **Elasticsearch**: Production, good for small-medium scale
- **Cassandra**: Production, highly scalable
- **ClickHouse**: Modern alternative, excellent compression

### Tracing Strategy

#### What to Trace
1. **All HTTP requests**: Incoming and outgoing
2. **Database queries**: With query sanitization
3. **Cache operations**: Redis/Memcached calls
4. **Message queue operations**: Publish and consume
5. **External API calls**: Third-party integrations
6. **Critical business operations**: Custom spans

#### Trace Context Propagation
- **HTTP Headers**: W3C Trace Context standard
- **Message Headers**: For async communication
- **Database Comments**: For query correlation

## 4. OpenTelemetry Integration

### OpenTelemetry Collector

#### Configuration
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024
  
  attributes:
    actions:
      - key: environment
        value: production
        action: upsert
  
  resource_detection:
    detectors: [env, system, docker, k8s]

exporters:
  prometheus:
    endpoint: 0.0.0.0:8889
  
  elasticsearch:
    endpoints: ["http://elasticsearch:9200"]
    logs_index: logs-otel
  
  jaeger:
    endpoint: jaeger-collector:14250
    tls:
      insecure: true

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [prometheus]
    
    logs:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [elasticsearch]
    
    traces:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [jaeger]
```

### Auto-Instrumentation

#### Node.js Example
```javascript
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');

const sdk = new NodeSDK({
  instrumentations: [
    getNodeAutoInstrumentations({
      '@opentelemetry/instrumentation-fs': {
        enabled: false,
      },
    }),
  ],
});

sdk.start();
```

#### Python Example
```python
from opentelemetry.instrumentation.auto_instrumentation import sitecustomize
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

trace.set_tracer_provider(TracerProvider())
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter())
)
```

## 5. Alerting Architecture

### AlertManager

#### Configuration Structure
```yaml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 12h
  receiver: 'default'
  
  routes:
  - match:
      severity: critical
    receiver: pagerduty
    continue: true
  
  - match:
      severity: warning
    receiver: slack

receivers:
- name: 'default'
  webhook_configs:
  - url: 'http://alertmanager-webhook:5001/'

- name: 'pagerduty'
  pagerduty_configs:
  - service_key: '<pagerduty-key>'

- name: 'slack'
  slack_configs:
  - api_url: '<slack-webhook-url>'
    channel: '#alerts'
```

### Alert Rules Categories

#### 1. Infrastructure Alerts
```yaml
- alert: HighCPUUsage
  expr: rate(container_cpu_usage_seconds_total[5m]) > 0.8
  for: 5m
  annotations:
    summary: "High CPU usage detected"
    description: "CPU usage is above 80% for 5 minutes"

- alert: LowDiskSpace
  expr: node_filesystem_avail_bytes / node_filesystem_size_bytes < 0.1
  for: 10m
```

#### 2. Application Alerts
```yaml
- alert: HighErrorRate
  expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
  for: 5m
  annotations:
    summary: "High error rate detected"
    description: "Error rate is above 5% for 5 minutes"

- alert: HighLatency
  expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 1
  for: 10m
```

#### 3. Business Alerts
```yaml
- alert: LowOrderRate
  expr: rate(business_orders_total[1h]) < 10
  for: 30m
  annotations:
    summary: "Low order rate"
    description: "Order rate has dropped below 10 per hour"
```

## 6. Service Level Objectives (SLOs)

### SLO Configuration

#### Availability SLO
```yaml
slo:
  name: api-availability
  objective: 99.9
  window: 30d
  sli:
    events:
      error_query: sum(rate(http_requests_total{status=~"5.."}[5m]))
      total_query: sum(rate(http_requests_total[5m]))
```

#### Latency SLO
```yaml
slo:
  name: api-latency
  objective: 99
  window: 30d
  sli:
    histogram:
      metric: http_request_duration_seconds
      threshold: 0.5
```

### Error Budget Monitoring
- **Burn Rate Alerts**: Alert when error budget burns too quickly
- **Budget Exhaustion**: Alert when error budget is nearly depleted
- **Multi-window Alerts**: Short and long window burn rates

## 7. Data Retention and Storage

### Retention Policies

#### Metrics (Prometheus)
- **Hot Storage**: 15 days (local SSD)
- **Warm Storage**: 90 days (object storage via Thanos)
- **Cold Storage**: 1 year (compressed in S3/GCS)

#### Logs (Elasticsearch)
- **Hot**: 7 days (SSD, all fields indexed)
- **Warm**: 30 days (HDD, reduced replicas)
- **Cold**: 90 days (searchable snapshots)
- **Frozen**: 1 year (S3/GCS snapshots)

#### Traces (Jaeger)
- **Recent**: 7 days (full traces)
- **Sampled**: 30 days (10% sampling)
- **Archive**: 90 days (1% sampling)

### Storage Optimization

#### Prometheus
- **Recording Rules**: Pre-compute expensive queries
- **Downsampling**: Reduce resolution for old data
- **Metric Relabeling**: Drop unnecessary labels

#### Elasticsearch
- **Index Lifecycle Management**: Automatic rollover and deletion
- **Compression**: Best compression for cold indices
- **Field Optimization**: Disable unused fields

#### Jaeger
- **Adaptive Sampling**: Adjust sampling based on traffic
- **Tail-based Sampling**: Keep interesting traces
- **Span Filtering**: Remove verbose spans

## 8. Security Considerations

### Authentication & Authorization
- **RBAC**: Role-based access control for all components
- **OAuth/OIDC**: Single sign-on integration
- **API Keys**: For programmatic access

### Data Security
- **TLS Everywhere**: Encrypted communication
- **Secrets Management**: Vault/Sealed Secrets for credentials
- **Data Masking**: PII redaction in logs and traces

### Network Security
- **Network Policies**: Kubernetes network segmentation
- **Service Mesh**: mTLS between services
- **Ingress Control**: WAF and rate limiting

## 9. Performance Optimization

### Collector Optimization
- **Batch Processing**: Optimize batch sizes
- **Memory Limits**: Prevent OOM kills
- **Queue Sizing**: Balance latency vs resource usage

### Query Optimization
- **Caching**: Query result caching
- **Aggregation**: Pre-aggregate common queries
- **Indexing**: Optimize index strategies

### Resource Allocation
```yaml
resources:
  prometheus:
    requests:
      cpu: 2
      memory: 8Gi
    limits:
      cpu: 4
      memory: 16Gi
  
  elasticsearch:
    requests:
      cpu: 4
      memory: 16Gi
    limits:
      cpu: 8
      memory: 32Gi
  
  jaeger-collector:
    requests:
      cpu: 1
      memory: 2Gi
    limits:
      cpu: 2
      memory: 4Gi
```

## 10. Integration Points

### CI/CD Integration
- **Build Metrics**: Build duration, success rate
- **Deployment Tracking**: Annotation in Grafana
- **Performance Testing**: Automatic baseline comparison

### Incident Management
- **PagerDuty**: Critical alert escalation
- **Slack**: Team notifications
- **Jira**: Automatic ticket creation

### External Systems
- **Cloud Provider Metrics**: AWS CloudWatch, GCP Monitoring
- **APM Tools**: Integration with existing tools
- **SIEM**: Security event correlation