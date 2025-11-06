# Next-Generation GPS Tracking Platform - Technical Specification

## Executive Summary

This document specifies a **modern, enterprise-grade GPS tracking platform** designed to replace the existing Traccar system with a focus on **speed, performance, reliability, and massive scalability**. The platform will support 260+ GPS device protocols, handle millions of concurrent device connections, process high-velocity position data streams, and deliver real-time updates to web and mobile clients with sub-second latency.

**Performance Targets:**
- Support 1M+ concurrent device connections
- Process 100K+ position updates per second
- Real-time update latency < 100ms (p99)
- API response time < 50ms (p95)
- 99.99% uptime SLA
- Horizontal scalability to handle 10x growth

---

## 1. Project Overview

### 1.1 Vision

Build a **high-performance, cloud-native GPS tracking backend** that serves as the foundation for a multi-platform tracking ecosystem (Web, Android, iOS). The system must handle enterprise-scale workloads while maintaining real-time responsiveness and reliability.

### 1.2 Core Principles

1. **Performance First**: Every architectural decision prioritizes speed and efficiency
2. **Horizontal Scalability**: Design for elastic scaling from day one
3. **Fault Tolerance**: Zero single points of failure, graceful degradation
4. **Real-time Everything**: Sub-second latency for critical data paths
5. **API-Driven**: Clean, versioned REST/GraphQL APIs for all clients
6. **Observability**: Deep instrumentation for monitoring and optimization
7. **Security by Design**: Zero-trust architecture with defense in depth

### 1.3 Key Features Inherited from Traccar

**Device Protocol Support:**
- 260+ GPS device protocols (GT06, Wialon, Teltonika, OsmAnd, etc.)
- TCP, UDP, HTTP, MQTT transport layers
- Binary and text protocol parsing
- Command injection to devices (40+ command types)

**Core Tracking Features:**
- Real-time position tracking with WebSocket updates
- Geofencing with complex polygon support
- Event detection (motion, overspeed, geofence, alarms)
- Device status monitoring (online/offline/unknown)
- Historical position storage and replay

**Fleet Management:**
- Device grouping and hierarchies
- Driver management and assignment
- Maintenance scheduling and alerts
- Computed attributes (custom formulas)
- Calendar-based scheduling

**Reporting & Analytics:**
- Route reports with timeline visualization
- Trip/stop analysis with aggregated metrics
- Summary reports (daily/weekly/monthly)
- Event reports with filtering
- Export formats: JSON, Excel, CSV, GPX, KML

**Notifications & Alerts:**
- Multi-channel delivery (Email, SMS, Push, Telegram, Webhooks)
- Event-based triggers (geofence, overspeed, maintenance, etc.)
- Schedule-based notifications
- Customizable templates

**Access Control:**
- Multi-tenant architecture with user isolation
- Role-based permissions (admin, user, readonly)
- Granular object-level permissions
- Device sharing and temporary access tokens
- API keys for programmatic access

---

## 2. Technology Stack

### 2.1 Backend Core

**Language & Runtime:**
- **Primary**: Go 1.22+ (for performance, concurrency, low memory footprint)
  - Device protocol handlers (high-throughput I/O)
  - Real-time message broker
  - Position processing pipeline
- **Secondary**: Node.js 20+ / TypeScript 5+ (for rapid API development)
  - REST API layer
  - WebSocket gateway
  - Business logic services

**Why Go + Node.js Hybrid:**
- Go: C-level performance for I/O-bound device connections (handles millions of TCP/UDP sockets)
- Node.js: Developer velocity for API/business logic, rich ecosystem
- Both: Excellent async/concurrent programming models

### 2.2 Database Layer

**Primary Database (Transactional):**
- **PostgreSQL 16+** with TimescaleDB extension
  - ACID guarantees for critical data (users, devices, permissions)
  - TimescaleDB for hyper-optimized time-series position data
  - Built-in JSON support for flexible attributes
  - Mature replication and high-availability

**Caching Layer:**
- **Redis 7+** (Redis Cluster for scalability)
  - Session storage
  - Real-time device state cache (online/offline status)
  - Rate limiting and throttling
  - Pub/Sub for event broadcasting
  - Geospatial queries (GEORADIUS for geofencing)

**Time-Series Optimization:**
- **TimescaleDB** for position data
  - Automatic partitioning by time
  - Compression for historical data (10x space reduction)
  - Continuous aggregates for fast queries
  - Retention policies (auto-delete old data)

**Search Engine (Optional):**
- **Elasticsearch 8+** or **Meilisearch**
  - Full-text search for devices, users, events
  - Complex analytics queries
  - Audit log searching

### 2.3 Message Queue / Event Bus

**Primary Message Broker:**
- **Apache Kafka** (Confluent Platform or Redpanda)
  - High-throughput position event stream (millions of events/sec)
  - Event sourcing for audit trails
  - Stream processing for analytics
  - Guaranteed ordering and durability

**Alternative (Lighter Weight):**
- **NATS JetStream** or **RabbitMQ**
  - Simpler operations, lower resource requirements
  - Good for < 100K messages/sec workloads

### 2.4 Real-Time Communication

**WebSocket Gateway:**
- **Socket.IO** (Node.js) or **Gorilla WebSocket** (Go)
- Sticky sessions via Redis adapter
- Binary protocol support (MessagePack/Protocol Buffers)
- Automatic reconnection with exponential backoff
- Room-based broadcasting (per-user position updates)

### 2.5 API Layer

**REST API:**
- **Node.js + Express/Fastify** or **Go + Gin/Fiber**
- OpenAPI 3.1 specification
- Versioned endpoints (/api/v1/, /api/v2/)
- Rate limiting per API key/user
- Request validation (JSON Schema)
- Response compression (gzip, brotli)

**GraphQL (Optional):**
- **Apollo Server** or **gqlgen** (Go)
- Efficient data fetching for mobile clients
- Real-time subscriptions for position updates

### 2.6 Authentication & Authorization

**Auth System:**
- **JWT tokens** (access + refresh token pattern)
- **OAuth2/OIDC** (Google, Microsoft, Okta integration)
- **API Keys** (for device integrations)
- **2FA/MFA** (TOTP via Google Authenticator, SMS)

**Authorization:**
- **Casbin** (policy-based access control)
- RBAC (Role-Based Access Control)
- ABAC (Attribute-Based Access Control)
- Fine-grained permissions (per device, group, resource)

### 2.7 Observability

**Metrics:**
- **Prometheus** + **Grafana**
- RED metrics (Rate, Errors, Duration)
- Business metrics (devices online, positions/sec, API latency)
- Infrastructure metrics (CPU, memory, network)

**Logging:**
- **Loki** or **ELK Stack** (Elasticsearch, Logstash, Kibana)
- Structured logging (JSON format)
- Log levels with dynamic configuration
- Distributed tracing correlation IDs

**Tracing:**
- **OpenTelemetry** + **Jaeger** or **Tempo**
- Distributed tracing across services
- Performance bottleneck identification
- Request flow visualization

**Alerting:**
- **Alertmanager** (Prometheus)
- PagerDuty / OpsGenie integration
- Slack / Discord notifications

### 2.8 Deployment & Infrastructure

**Containerization:**
- **Docker** (multi-stage builds for minimal image size)
- **Docker Compose** (local development)

**Orchestration:**
- **Kubernetes** (k3s for lightweight, or managed EKS/GKE/AKS)
- Helm charts for deployment
- Horizontal Pod Autoscaling (HPA) based on CPU/memory/custom metrics
- Liveness/readiness probes

**CI/CD:**
- **GitHub Actions** or **GitLab CI**
- Automated testing (unit, integration, load tests)
- Automated security scanning (Trivy, Snyk)
- Blue-green or canary deployments

**Infrastructure as Code:**
- **Terraform** or **Pulumi**
- VPS provisioning (Hetzner, DigitalOcean)
- DNS management (Cloudflare)
- TLS certificate automation (Let's Encrypt, Cloudflare Origin Certs)

**Cloud Provider:**
- **Hetzner** (cost-effective dedicated servers, 10Gbps network)
- **DigitalOcean** (managed databases, simpler operations)
- Multi-region deployment for disaster recovery

**CDN & DDoS Protection:**
- **Cloudflare** (free/pro tier)
  - DNS management
  - SSL/TLS termination
  - DDoS protection
  - Rate limiting at edge
  - Web Application Firewall (WAF)
  - Caching for static assets

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLOUDFLARE                              │
│              (DNS, SSL/TLS, DDoS, WAF, CDN)                    │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    LOAD BALANCER (HAProxy/Nginx)                │
│              (SSL Termination, Health Checks)                   │
└────────┬───────────────────────────────┬──────────────────────┘
         │                               │
         ▼                               ▼
┌─────────────────────┐        ┌──────────────────────────┐
│   WEB/MOBILE API    │        │   WEBSOCKET GATEWAY      │
│   (Node.js Cluster) │        │   (Node.js + Socket.IO)  │
│   - REST Endpoints  │        │   - Real-time Updates    │
│   - GraphQL (opt)   │        │   - Redis Adapter        │
│   - Auth/AuthZ      │        │   - Binary Protocol      │
└──────────┬──────────┘        └────────────┬─────────────┘
           │                                │
           ▼                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      REDIS CLUSTER                              │
│     (Sessions, Cache, Pub/Sub, Geospatial, Rate Limiting)      │
└─────────────────────────────────────────────────────────────────┘
           │                                │
           ▼                                ▼
┌─────────────────────┐        ┌──────────────────────────┐
│  BUSINESS LOGIC     │        │   DEVICE PROTOCOL        │
│  SERVICES           │        │   HANDLERS (Go)          │
│  (Node.js/Go)       │        │   - TCP/UDP Servers      │
│  - User Management  │        │   - 260+ Protocols       │
│  - Device Mgmt      │        │   - Binary Parsing       │
│  - Geofencing       │        │   - Command Encoding     │
│  - Notifications    │        │   - Connection Pool      │
│  - Reports          │        │   (Millions of conns)    │
└──────────┬──────────┘        └────────────┬─────────────┘
           │                                │
           ▼                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      KAFKA CLUSTER                              │
│              (Position Events, Device Events)                   │
│    Topics: positions, events, commands, notifications           │
└─────────────────────────────────────────────────────────────────┘
           │                                │
           ▼                                ▼
┌─────────────────────┐        ┌──────────────────────────┐
│  EVENT PROCESSORS   │        │   NOTIFICATION SERVICE   │
│  (Stream Workers)   │        │   (Email, SMS, Push)     │
│  - Motion Detection │        │   - Template Rendering   │
│  - Geofence Check   │        │   - Multi-channel        │
│  - Overspeed Alert  │        │   - Retry Logic          │
│  - Computed Attrs   │        │   - Rate Limiting        │
└──────────┬──────────┘        └────────────┬─────────────┘
           │                                │
           ▼                                ▼
┌─────────────────────────────────────────────────────────────────┐
│              POSTGRESQL + TIMESCALEDB                           │
│   - Users, Devices, Groups, Permissions (ACID)                  │
│   - Positions (Time-series, Compressed)                         │
│   - Events, Notifications, Maintenance                          │
│   - Primary-Replica Replication                                 │
└─────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   OBJECT STORAGE (S3/MinIO)                     │
│        (Device Images, Report Exports, Backups)                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Service Architecture (Microservices)

**Device Gateway Service (Go)**
- Purpose: Handle device protocol connections
- Scale: 10-100 instances based on device count
- Tech: Go, Netty-style event loops
- Responsibilities:
  - Accept TCP/UDP/HTTP connections from devices
  - Parse 260+ device protocols
  - Validate and normalize position data
  - Publish to Kafka position stream
  - Send commands to devices
  - Maintain connection state in Redis

**API Service (Node.js/Go)**
- Purpose: REST/GraphQL API for clients
- Scale: 5-20 instances (horizontally scalable)
- Tech: Node.js (Express/Fastify) or Go (Gin)
- Responsibilities:
  - User authentication and authorization
  - CRUD operations (devices, users, groups, etc.)
  - Query positions and events
  - Generate reports
  - Serve OpenAPI documentation

**WebSocket Gateway (Node.js)**
- Purpose: Real-time updates to web/mobile clients
- Scale: 5-20 instances with sticky sessions
- Tech: Node.js + Socket.IO + Redis adapter
- Responsibilities:
  - Maintain WebSocket connections
  - Subscribe to Kafka position/event topics
  - Broadcast updates to connected clients (filtered by permissions)
  - Handle reconnection and backpressure

**Position Processor (Go/Node.js)**
- Purpose: Process position stream
- Scale: 5-50 instances (Kafka consumer group)
- Tech: Go or Node.js with Kafka consumer
- Responsibilities:
  - Consume from Kafka positions topic
  - Calculate computed attributes
  - Detect motion/stop events
  - Calculate distance and odometer
  - Check geofence boundaries
  - Detect overspeed
  - Persist to TimescaleDB
  - Publish events to Kafka

**Event Processor (Node.js/Go)**
- Purpose: Handle event generation and routing
- Scale: 3-10 instances
- Responsibilities:
  - Consume from Kafka events topic
  - Match events to notification rules
  - Trigger notifications
  - Create audit logs
  - Update device status cache

**Notification Service (Node.js)**
- Purpose: Multi-channel notification delivery
- Scale: 2-5 instances
- Tech: Node.js with worker queues
- Responsibilities:
  - Email (SMTP/SendGrid/AWS SES)
  - SMS (Twilio/AWS SNS)
  - Push notifications (Firebase/APNs)
  - Telegram bot API
  - Webhooks (HTTP POST)
  - Template rendering (Handlebars)
  - Retry logic with exponential backoff

**Report Service (Node.js)**
- Purpose: Generate complex reports
- Scale: 2-5 instances
- Tech: Node.js with worker queues
- Responsibilities:
  - Query TimescaleDB aggregates
  - Generate Excel/PDF reports
  - Export to CSV, GPX, KML
  - Email report delivery
  - Cache frequent queries

**Command Service (Go/Node.js)**
- Purpose: Send commands to devices
- Scale: 2-5 instances
- Responsibilities:
  - Queue commands in PostgreSQL
  - Encode commands per protocol
  - Deliver via device gateway
  - Track command status
  - Handle timeouts and retries

### 3.3 Data Flow

**Device Position Update Flow:**
```
1. GPS Device → Device Gateway (TCP/UDP)
2. Device Gateway → Parse Protocol → Normalize Data
3. Device Gateway → Kafka (positions topic)
4. Position Processor (Consumer Group) → Process Position
   - Calculate attributes
   - Detect events
   - Check geofences
5. Position Processor → TimescaleDB (persist)
6. Position Processor → Redis (update device state cache)
7. Position Processor → Kafka (events topic if events detected)
8. WebSocket Gateway (Consumer) → Filter by user permissions
9. WebSocket Gateway → Push to connected clients (< 100ms)
```

**API Request Flow:**
```
1. Client (Web/Mobile) → Cloudflare → Load Balancer
2. Load Balancer → API Service
3. API Service → Authenticate JWT
4. API Service → Check Permissions (Casbin)
5. API Service → Query PostgreSQL/Redis
6. API Service → Return JSON (< 50ms p95)
```

**Command to Device Flow:**
```
1. User → API → Create Command
2. API → PostgreSQL (commands_queue table)
3. Command Service → Poll Queue
4. Command Service → Encode Command (protocol-specific)
5. Command Service → Device Gateway (via Redis/gRPC)
6. Device Gateway → Send to Device (TCP/UDP)
7. Device → Response
8. Device Gateway → Kafka (command_results topic)
9. API → Notify User (WebSocket or polling)
```

---

## 4. Database Design

### 4.1 PostgreSQL Schema

**Core Tables:**

```sql
-- Users and Authentication
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255),
    name VARCHAR(255),
    phone VARCHAR(50),
    role VARCHAR(50) NOT NULL DEFAULT 'user', -- admin, user, readonly
    disabled BOOLEAN DEFAULT FALSE,
    timezone VARCHAR(100) DEFAULT 'UTC',
    attributes JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);

-- API Keys and Tokens
CREATE TABLE api_keys (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    key_hash VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    scopes TEXT[], -- ['read:devices', 'write:commands']
    expires_at TIMESTAMPTZ,
    last_used_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_api_keys_user_id ON api_keys(user_id);
CREATE INDEX idx_api_keys_hash ON api_keys(key_hash);

-- Devices
CREATE TABLE devices (
    id BIGSERIAL PRIMARY KEY,
    unique_id VARCHAR(255) UNIQUE NOT NULL, -- IMEI, serial number
    name VARCHAR(255) NOT NULL,
    protocol VARCHAR(50), -- 'gt06', 'wialon', 'teltonika'
    phone VARCHAR(50),
    model VARCHAR(100),
    category VARCHAR(50), -- 'car', 'truck', 'motorcycle', 'person'
    status VARCHAR(20) DEFAULT 'unknown', -- online, offline, unknown
    last_update TIMESTAMPTZ,
    position_id BIGINT,
    group_id BIGINT REFERENCES groups(id) ON DELETE SET NULL,
    disabled BOOLEAN DEFAULT FALSE,
    attributes JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_devices_unique_id ON devices(unique_id);
CREATE INDEX idx_devices_status ON devices(status);
CREATE INDEX idx_devices_group_id ON devices(group_id);

-- Groups (Hierarchical)
CREATE TABLE groups (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    parent_group_id BIGINT REFERENCES groups(id) ON DELETE SET NULL,
    attributes JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_groups_parent ON groups(parent_group_id);

-- Positions (TimescaleDB Hypertable)
CREATE TABLE positions (
    id BIGSERIAL,
    device_id BIGINT NOT NULL REFERENCES devices(id) ON DELETE CASCADE,
    device_time TIMESTAMPTZ NOT NULL,
    server_time TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    altitude REAL,
    speed REAL, -- km/h
    course REAL, -- degrees (0-360)
    accuracy REAL, -- meters
    protocol VARCHAR(50),
    valid BOOLEAN DEFAULT TRUE,
    attributes JSONB DEFAULT '{}', -- {satellites, hdop, odometer, fuel, etc}
    PRIMARY KEY (device_id, device_time)
);

-- Convert to TimescaleDB hypertable (partitioned by device_time)
SELECT create_hypertable('positions', 'device_time',
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

-- Add compression (compress data older than 7 days)
ALTER TABLE positions SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'device_id',
    timescaledb.compress_orderby = 'device_time DESC'
);

SELECT add_compression_policy('positions', INTERVAL '7 days');

-- Retention policy (delete data older than 1 year)
SELECT add_retention_policy('positions', INTERVAL '1 year');

-- Indexes for common queries
CREATE INDEX idx_positions_device_time ON positions(device_id, device_time DESC);
CREATE INDEX idx_positions_server_time ON positions(server_time DESC);

-- Geospatial index for proximity queries
CREATE INDEX idx_positions_geom ON positions USING GIST(
    ST_SetSRID(ST_MakePoint(longitude, latitude), 4326)
);

-- Events
CREATE TABLE events (
    id BIGSERIAL PRIMARY KEY,
    device_id BIGINT NOT NULL REFERENCES devices(id) ON DELETE CASCADE,
    position_id BIGINT,
    type VARCHAR(50) NOT NULL, -- 'geofence_enter', 'overspeed', 'alarm', etc.
    event_time TIMESTAMPTZ NOT NULL,
    server_time TIMESTAMPTZ DEFAULT NOW(),
    geofence_id BIGINT REFERENCES geofences(id) ON DELETE SET NULL,
    attributes JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_events_device_time ON events(device_id, event_time DESC);
CREATE INDEX idx_events_type ON events(type, event_time DESC);

-- Geofences
CREATE TABLE geofences (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    area GEOMETRY(Geometry, 4326) NOT NULL, -- polygon, circle, or multi-polygon
    attributes JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_geofences_area ON geofences USING GIST(area);

-- Notifications
CREATE TABLE notifications (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(50) NOT NULL, -- event type to trigger on
    channels TEXT[] NOT NULL, -- ['email', 'sms', 'push', 'webhook']
    attributes JSONB DEFAULT '{}', -- channel-specific config
    enabled BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Maintenance Schedules
CREATE TABLE maintenances (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(50) NOT NULL, -- odometer, engine_hours, time
    start_value DOUBLE PRECISION DEFAULT 0,
    interval_value DOUBLE PRECISION NOT NULL,
    attributes JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Drivers
CREATE TABLE drivers (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    unique_id VARCHAR(255) UNIQUE NOT NULL, -- RFID, driver card
    attributes JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Computed Attributes
CREATE TABLE computed_attributes (
    id BIGSERIAL PRIMARY KEY,
    description TEXT NOT NULL,
    attribute VARCHAR(100) NOT NULL,
    expression TEXT NOT NULL, -- formula (e.g., "speed > 80")
    type VARCHAR(50) NOT NULL, -- string, number, boolean
    priority INT DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Commands Queue
CREATE TABLE commands_queue (
    id BIGSERIAL PRIMARY KEY,
    device_id BIGINT NOT NULL REFERENCES devices(id) ON DELETE CASCADE,
    type VARCHAR(50) NOT NULL,
    attributes JSONB DEFAULT '{}',
    status VARCHAR(20) DEFAULT 'pending', -- pending, sent, acked, failed
    text_channel BOOLEAN DEFAULT FALSE,
    sent_at TIMESTAMPTZ,
    acked_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_commands_device_status ON commands_queue(device_id, status, created_at);

-- Permissions (Many-to-Many)
CREATE TABLE user_device_permissions (
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    device_id BIGINT REFERENCES devices(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, device_id)
);

CREATE TABLE user_group_permissions (
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    group_id BIGINT REFERENCES groups(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, group_id)
);

-- Audit Logs
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    action VARCHAR(100) NOT NULL, -- 'user.login', 'device.update', 'command.send'
    resource_type VARCHAR(50),
    resource_id BIGINT,
    ip_address INET,
    user_agent TEXT,
    attributes JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_audit_logs_user ON audit_logs(user_id, created_at DESC);
CREATE INDEX idx_audit_logs_action ON audit_logs(action, created_at DESC);
```

### 4.2 Redis Schema

**Keys Structure:**

```
# Session storage
session:{token}                    → User session data (hash)
                                     TTL: 7 days

# Device state cache
device:state:{device_id}           → {status, last_position, last_update} (hash)
                                     TTL: 30 days

# Device connection tracking
device:connection:{device_id}      → {gateway_instance, socket_id, connected_at} (hash)
                                     TTL: 1 hour (refreshed on heartbeat)

# Geospatial index (for fast proximity queries)
geo:devices                        → Sorted set with lat/lon (GEOADD/GEORADIUS)

# Rate limiting
ratelimit:api:{user_id}:{minute}   → Request count (string)
                                     TTL: 60 seconds

# WebSocket room subscriptions
ws:user:{user_id}:devices          → Set of device IDs user can access
                                     TTL: 1 hour (refreshed on API call)

# Pub/Sub channels
channel:positions                  → Position updates (all)
channel:events                     → Event notifications (all)
channel:user:{user_id}             → User-specific updates
```

### 4.3 Kafka Topics

```
# High-volume position stream
positions
  - Partitions: 50 (scale based on throughput)
  - Retention: 7 days
  - Schema: {device_id, timestamp, lat, lon, speed, attributes}

# Device events
events
  - Partitions: 20
  - Retention: 30 days
  - Schema: {event_type, device_id, timestamp, attributes}

# Commands to devices
commands
  - Partitions: 10
  - Retention: 3 days
  - Schema: {command_type, device_id, attributes}

# Command results
command_results
  - Partitions: 10
  - Retention: 7 days
  - Schema: {command_id, status, response}

# Notifications queue
notifications
  - Partitions: 5
  - Retention: 3 days
  - Schema: {channel, recipient, message, priority}
```

---

## 5. API Design

### 5.1 REST API Endpoints

**Base URL:** `https://api.yourdomain.com/v1`

**Authentication:**
- Bearer token in Authorization header
- API key in X-API-Key header

**Standard Response Format:**
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "request_id": "req_abc123"
  }
}

// Error response
{
  "success": false,
  "error": {
    "code": "DEVICE_NOT_FOUND",
    "message": "Device with ID 123 not found",
    "details": {}
  },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "request_id": "req_abc123"
  }
}
```

**Core Endpoints:**

```
Authentication:
POST   /auth/login                 - Login with email/password
POST   /auth/logout                - Logout (invalidate token)
POST   /auth/refresh               - Refresh access token
GET    /auth/me                    - Get current user profile
POST   /auth/register              - Register new user (if enabled)
POST   /auth/forgot-password       - Request password reset
POST   /auth/reset-password        - Reset password with token

Users:
GET    /users                      - List users (admin only)
GET    /users/:id                  - Get user by ID
POST   /users                      - Create user (admin only)
PUT    /users/:id                  - Update user
DELETE /users/:id                  - Delete user (admin only)
GET    /users/:id/permissions      - Get user permissions

Devices:
GET    /devices                    - List devices (paginated, filtered)
                                    Query params: ?group_id=1&status=online&page=1&limit=50
GET    /devices/:id                - Get device details
POST   /devices                    - Register new device
PUT    /devices/:id                - Update device
DELETE /devices/:id                - Delete device
GET    /devices/:id/positions      - Get device position history
                                    Query params: ?from=2025-01-01&to=2025-01-15&limit=1000
GET    /devices/:id/events         - Get device events
POST   /devices/:id/commands       - Send command to device
GET    /devices/:id/image          - Upload device image
PUT    /devices/:id/share          - Share device (generate temp token)

Groups:
GET    /groups                     - List groups
GET    /groups/:id                 - Get group details
POST   /groups                     - Create group
PUT    /groups/:id                 - Update group
DELETE /groups/:id                 - Delete group
GET    /groups/:id/devices         - Get devices in group

Positions:
GET    /positions                  - Get latest positions for all accessible devices
GET    /positions/:id              - Get position by ID
DELETE /positions/:id              - Delete position (admin only)

Events:
GET    /events                     - List events (paginated, filtered)
                                    Query params: ?type=overspeed&device_id=123&from=...
GET    /events/:id                 - Get event details

Geofences:
GET    /geofences                  - List geofences
GET    /geofences/:id              - Get geofence details
POST   /geofences                  - Create geofence
PUT    /geofences/:id              - Update geofence
DELETE /geofences/:id              - Delete geofence
POST   /geofences/test             - Test if point is inside geofence

Notifications:
GET    /notifications              - List notification rules
GET    /notifications/:id          - Get notification rule
POST   /notifications              - Create notification rule
PUT    /notifications/:id          - Update notification rule
DELETE /notifications/:id          - Delete notification rule
POST   /notifications/test         - Test notification delivery

Reports:
GET    /reports/route              - Route report
                                    Query params: ?device_id=123&from=...&to=...&format=json
GET    /reports/trips              - Trips report (aggregated)
GET    /reports/stops              - Stops report
GET    /reports/summary            - Summary report (daily/weekly/monthly)
GET    /reports/events             - Events report
GET    /reports/export             - Export report (Excel, CSV, GPX, KML)
                                    Query params: ?report_type=route&format=xlsx
POST   /reports/schedule           - Schedule report email delivery

Commands:
GET    /commands/types             - List supported command types for device
POST   /commands/send              - Send command to device
GET    /commands/:id               - Get command status
GET    /commands                   - List queued/sent commands

Drivers:
GET    /drivers                    - List drivers
POST   /drivers                    - Create driver
PUT    /drivers/:id                - Update driver
DELETE /drivers/:id                - Delete driver

Maintenance:
GET    /maintenances               - List maintenance schedules
POST   /maintenances               - Create maintenance schedule
PUT    /maintenances/:id           - Update maintenance schedule
DELETE /maintenances/:id           - Delete maintenance schedule

Computed Attributes:
GET    /computed-attributes        - List computed attributes
POST   /computed-attributes        - Create computed attribute
PUT    /computed-attributes/:id    - Update computed attribute
DELETE /computed-attributes/:id    - Delete computed attribute

Statistics:
GET    /statistics/devices         - Device statistics (online, offline, total)
GET    /statistics/positions       - Position statistics (count, rate)
GET    /statistics/events          - Event statistics by type

System:
GET    /health                     - Health check (no auth required)
GET    /version                    - API version info
GET    /protocols                  - List supported device protocols
```

### 5.2 WebSocket API

**Connection URL:** `wss://api.yourdomain.com/v1/ws`

**Authentication:**
- Connect with query param: `?token=<jwt_token>`
- Or send auth message after connect: `{"type": "auth", "token": "..."}`

**Message Format (Binary - MessagePack or Protocol Buffers):**

```typescript
// Client → Server
{
  type: 'subscribe',
  devices: [123, 456, 789] // Subscribe to specific devices
}

{
  type: 'unsubscribe',
  devices: [123]
}

// Server → Client
{
  type: 'position',
  data: {
    id: 123456,
    deviceId: 123,
    deviceTime: '2025-01-15T10:30:00Z',
    latitude: 37.7749,
    longitude: -122.4194,
    speed: 65.5,
    course: 180,
    attributes: {
      satellites: 12,
      odometer: 123456.78
    }
  }
}

{
  type: 'event',
  data: {
    id: 789,
    deviceId: 123,
    type: 'overspeed',
    eventTime: '2025-01-15T10:30:00Z',
    attributes: {
      speed: 95.5,
      speedLimit: 80
    }
  }
}

{
  type: 'device_status',
  data: {
    deviceId: 123,
    status: 'offline',
    lastUpdate: '2025-01-15T10:30:00Z'
  }
}
```

**Performance Optimizations:**
- Binary protocol (MessagePack) reduces message size by 30-50% vs JSON
- Server-side filtering: Only send updates for devices user has access to
- Client-side subscription: Only receive updates for visible devices
- Compression: Enable WebSocket compression (permessage-deflate)
- Batching: Group multiple position updates into single message

### 5.3 GraphQL API (Optional)

**Endpoint:** `https://api.yourdomain.com/v1/graphql`

**Sample Queries:**

```graphql
# Get device with latest position and events
query GetDevice($id: ID!) {
  device(id: $id) {
    id
    name
    status
    lastUpdate
    position {
      latitude
      longitude
      speed
      deviceTime
    }
    events(limit: 10) {
      id
      type
      eventTime
    }
  }
}

# Real-time subscription
subscription DevicePositions($deviceIds: [ID!]!) {
  positions(deviceIds: $deviceIds) {
    deviceId
    latitude
    longitude
    speed
    deviceTime
  }
}
```

---

## 6. Device Protocol Support

### 6.1 Protocol Architecture

**Challenge:** Support 260+ GPS device protocols efficiently

**Solution:** Plugin-based protocol system with code generation

**Protocol Handler Interface (Go):**

```go
type ProtocolHandler interface {
    // Protocol metadata
    Name() string
    DefaultPort() int
    Transport() TransportType // TCP, UDP, HTTP, MQTT

    // Connection lifecycle
    OnConnect(conn net.Conn) error
    OnDisconnect(conn net.Conn)

    // Message parsing
    Decode(data []byte) (*Position, error)

    // Command encoding
    Encode(cmd *Command) ([]byte, error)
    CanSendCommand(cmdType string) bool

    // Frame detection (for TCP)
    FindFrame(buffer []byte) (frame []byte, remaining []byte, err error)
}
```

**Protocol Registration:**

```go
// Auto-discovery via init() functions
func init() {
    RegisterProtocol(&GT06Protocol{})
    RegisterProtocol(&WialonProtocol{})
    RegisterProtocol(&TeltonikaProtocol{})
    // ... 260+ protocols
}
```

### 6.2 High-Performance Device Gateway

**Architecture:**
- **Go** with goroutines (1 goroutine per connection, minimal memory overhead)
- **Epoll/Kqueue** via netpoll for efficient I/O multiplexing
- **Connection pooling** for UDP (reuse sockets)
- **Zero-copy** buffer management

**Scaling Strategy:**
1. **Vertical Scaling**: Single instance can handle 100K+ concurrent TCP connections
2. **Horizontal Scaling**: Multiple gateway instances, load balanced at L4 (IP hash)
3. **Port Sharding**: Each protocol on dedicated ports (5001-5300+)

**Connection Flow:**

```
1. Device connects on protocol-specific port (e.g., 5023 for GT06)
2. Gateway accepts connection, spawns goroutine
3. Read loop:
   a. Read bytes from socket (with timeout)
   b. Find frame boundary
   c. Decode protocol
   d. Validate position data
   e. Normalize to standard format
   f. Publish to Kafka positions topic (async)
   g. Update Redis device state
4. If device sends heartbeat, respond with ACK
5. If command queued for device, encode and send
```

**Performance Optimizations:**
- **Buffer pooling**: Reuse byte buffers (sync.Pool)
- **Batch publishing**: Accumulate 100 positions, publish to Kafka in batch
- **Connection state in Redis**: Share state across gateway instances
- **Graceful degradation**: If Kafka is slow, buffer in memory (with limit)

### 6.3 Priority Protocols (Phase 1)

Implement most popular 20 protocols first (covers 80% of devices):

1. GT06 / Jimilab (most common Chinese trackers)
2. Wialon (fleet management devices)
3. Teltonika (professional fleet devices)
4. OsmAnd (mobile app protocol)
5. H02 (common Chinese protocol)
6. TK103 (personal trackers)
7. GPS103 (older trackers)
8. Queclink GL200/GL300
9. CalAmp LMU
10. Suntech ST600
11. Meitrack / Meiligao
12. Concox GT710
13. Topflytech
14. Ruptela
15. Galileosky
16. Aplicom
17. Navtelecom
18. GalileoSky
19. ATrack
20. Coban GPS

**Phase 2-5:** Add remaining 240+ protocols incrementally

---

## 7. Performance & Scalability

### 7.1 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Position Ingestion | 100K positions/sec | Kafka throughput |
| WebSocket Latency | < 100ms (p99) | Device → Client |
| API Latency (Read) | < 50ms (p95) | PostgreSQL query time |
| API Latency (Write) | < 100ms (p95) | Including Kafka publish |
| Concurrent Devices | 1M+ connections | Per cluster |
| Concurrent WebSocket | 100K connections | Per cluster |
| Database Query | < 10ms (p95) | Simple queries |
| Report Generation | < 5 sec (p95) | Route report, 1000 points |
| Uptime | 99.99% | 4.38 min downtime/month |

### 7.2 Scalability Strategy

**Horizontal Scaling:**

| Component | Scaling Dimension | Notes |
|-----------|------------------|-------|
| Device Gateway | Device count | Add instances, L4 load balancing |
| API Service | Request rate | Add instances, L7 load balancing |
| WebSocket Gateway | Connection count | Add instances, sticky sessions via Redis |
| Position Processor | Position throughput | Add Kafka consumers (auto-rebalance) |
| PostgreSQL | Data size | Read replicas for queries, sharding if needed |
| Redis | Memory/ops | Redis Cluster (16 shards by default) |
| Kafka | Throughput | Add brokers, increase partitions |

**Database Scaling:**

1. **Read Replicas**: 1 primary + 2-5 replicas for read queries
2. **Connection Pooling**: PgBouncer in transaction mode (6000 connections → 100 backend)
3. **TimescaleDB Compression**: Reduce storage by 10x for historical positions
4. **Partitioning**: Positions table partitioned by time (1 day chunks)
5. **Archival**: Move old positions to cold storage (S3/Glacier) after 1 year

**Caching Strategy:**

- **L1 (Application)**: In-memory cache for hot data (device list, permissions)
- **L2 (Redis)**: Distributed cache (device state, sessions, recent positions)
- **L3 (Database)**: PostgreSQL query cache

**CDN Strategy:**

- **Static Assets**: Serve from Cloudflare CDN
- **API Responses**: Cache read-only endpoints (device list, geofences) with short TTL
- **Reports**: Cache generated reports for 1 hour

### 7.3 Optimization Techniques

**Position Pipeline Optimization:**
- **Batching**: Process positions in batches of 100
- **Async Processing**: Non-critical tasks (notifications, reports) are async
- **Database Batch Inserts**: Insert 1000 positions at once (10x faster than individual)
- **Geofence Optimization**: Use PostGIS spatial index, pre-filter by bounding box
- **Skip Unchanged**: If position hasn't moved significantly, skip some processing

**API Optimization:**
- **Database Indexes**: Ensure all frequent queries have indexes
- **Query Optimization**: Use EXPLAIN ANALYZE, optimize slow queries
- **Pagination**: Limit result sets (max 1000 items per request)
- **Field Selection**: Only return requested fields (e.g., ?fields=id,name,status)
- **ETag/If-None-Match**: HTTP caching for unchanged resources

**WebSocket Optimization:**
- **Binary Protocol**: MessagePack reduces message size by 40%
- **Delta Updates**: Only send changed fields
- **Aggregation**: Group multiple updates into single message
- **Throttling**: Limit update rate (max 1 update per second per device)
- **Backpressure**: Slow clients go into "slow consumer" mode (lossy queue)

---

## 8. Reliability & High Availability

### 8.1 Fault Tolerance

**Principles:**
1. No single point of failure
2. Graceful degradation (system remains partially functional)
3. Self-healing (auto-restart failed services)
4. Circuit breakers (prevent cascade failures)
5. Retry logic with exponential backoff

**Component-Level HA:**

| Component | HA Strategy | RPO/RTO |
|-----------|-------------|---------|
| Device Gateway | Active-active (multiple instances) | 0 / < 1 min |
| API Service | Active-active (stateless) | 0 / < 1 min |
| WebSocket Gateway | Active-active (sticky sessions) | 0 / < 1 min |
| PostgreSQL | Primary + sync replica (Patroni) | 0 / < 30 sec |
| Redis | Redis Sentinel or Cluster | < 1 min / < 1 min |
| Kafka | Replication factor 3, min ISR 2 | 0 / < 1 min |

**Deployment Strategy:**

1. **Multi-Zone Deployment**: Services across 3 availability zones
2. **Health Checks**: Kubernetes liveness/readiness probes
3. **Auto-Restart**: Failed pods restart automatically
4. **Rolling Updates**: Zero-downtime deployments (update 1 pod at a time)
5. **Rollback**: Instant rollback on failure detection

### 8.2 Disaster Recovery

**Backup Strategy:**

- **PostgreSQL**: Continuous archiving (WAL) + daily full backup
  - Backup retention: 30 days
  - Backup storage: S3 (encrypted)
  - Restore time: < 1 hour

- **Redis**: RDB snapshots every 1 hour + AOF
  - Recovery: Rebuild from PostgreSQL if needed (not critical data)

- **Kafka**: Replicated across 3 brokers
  - Retention: 7 days (can replay events)

**Disaster Recovery Plan:**

1. **Database Failure**: Promote read replica to primary (< 30 sec)
2. **Region Failure**: Failover to secondary region (manual, < 15 min)
3. **Data Corruption**: Restore from backup (< 1 hour)
4. **Complete Outage**: Rebuild from infrastructure-as-code (< 2 hours)

### 8.3 Monitoring & Alerting

**Critical Metrics:**

- **Golden Signals**: Latency, Traffic, Errors, Saturation
- **Device Gateway**: Connections, position rate, parse errors
- **API**: Request rate, latency (p50/p95/p99), error rate
- **WebSocket**: Active connections, message rate, slow consumers
- **Database**: Connection pool usage, query latency, replication lag
- **Kafka**: Consumer lag, partition distribution

**Alerting Rules:**

| Alert | Condition | Severity | Action |
|-------|-----------|----------|--------|
| High Error Rate | Error rate > 5% for 5 min | Critical | Page on-call |
| High Latency | p99 latency > 500ms for 5 min | Critical | Page on-call |
| Database Replication Lag | Lag > 10 sec | Critical | Page on-call |
| Kafka Consumer Lag | Lag > 100K messages | Warning | Investigate |
| Device Connection Drop | 20% drop in 5 min | Warning | Investigate |
| Disk Usage | > 80% full | Warning | Provision more space |
| Certificate Expiration | Expires in < 7 days | Warning | Renew certificate |

**On-Call Runbooks:**

- Documented procedures for common incidents
- Automated remediation where possible (auto-scaling, restart)
- Incident response workflow (detect → mitigate → resolve → postmortem)

---

## 9. Security

### 9.1 Authentication & Authorization

**Authentication Methods:**
1. **JWT Tokens**: Short-lived access tokens (15 min) + refresh tokens (7 days)
2. **API Keys**: For device integrations and third-party apps
3. **OAuth2/OIDC**: Social login (Google, Microsoft, GitHub)
4. **2FA/MFA**: TOTP (Google Authenticator) for admin accounts

**Authorization Model:**

- **RBAC**: Roles (admin, user, readonly, guest)
- **ABAC**: Attribute-based (device owner, group membership)
- **Resource-level**: Permissions per device, group, geofence
- **Hierarchical**: Group permissions inherit to child groups and devices

**Security Best Practices:**

- **Password Policy**: Min 10 chars, complexity requirements, bcrypt hashing (cost 12)
- **Session Management**: Secure cookies (HttpOnly, Secure, SameSite)
- **Token Rotation**: Refresh tokens invalidated after use (one-time use)
- **Token Revocation**: Blacklist in Redis (check on every request)
- **Rate Limiting**: Per user, per API key (100 req/min, 10K req/day)
- **Audit Logging**: Log all authentication attempts, permission changes

### 9.2 Data Security

**Encryption:**

- **At Rest**: Database encryption (PostgreSQL transparent encryption)
- **In Transit**: TLS 1.3 everywhere (API, WebSocket, device connections)
- **Backups**: Encrypted with KMS keys

**Data Privacy:**

- **PII Handling**: Minimize collection, encrypt sensitive fields
- **Data Retention**: Configurable retention policies (GDPR compliance)
- **Right to Erasure**: API endpoint to delete user data
- **Data Export**: API endpoint to export user data (GDPR compliance)

**Network Security:**

- **Firewall**: Only expose necessary ports (443 for API, 5001-5300 for devices)
- **DDoS Protection**: Cloudflare (L7) + iptables (L3/L4)
- **VPC/Private Network**: Database and Redis in private network
- **IP Allowlisting**: Restrict admin API access to trusted IPs

### 9.3 Application Security

**OWASP Top 10 Mitigations:**

1. **Injection**: Parameterized queries, input validation
2. **Broken Auth**: Secure session management, MFA
3. **Sensitive Data Exposure**: Encryption, HTTPS everywhere
4. **XXE**: Disable XML external entities
5. **Broken Access Control**: Strict permission checks on every request
6. **Security Misconfiguration**: Security headers, disable debug mode
7. **XSS**: Input sanitization, Content Security Policy
8. **Insecure Deserialization**: Validate and sanitize all input
9. **Using Components with Known Vulnerabilities**: Automated dependency scanning
10. **Insufficient Logging**: Comprehensive audit logs

**Security Headers:**

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'self'
Referrer-Policy: strict-origin-when-cross-origin
```

**Vulnerability Management:**

- **Dependency Scanning**: Snyk, Trivy (automated in CI/CD)
- **Code Scanning**: SonarQube, ESLint security rules
- **Penetration Testing**: Annual third-party security audit
- **Bug Bounty**: HackerOne program for responsible disclosure

---

## 10. Deployment & Operations

### 10.1 Infrastructure Setup

**VPS Providers:**

**Hetzner (Recommended for cost/performance):**
- **AX102**: AMD Ryzen 9 7950X, 128GB RAM, 2x3.84TB NVMe RAID1
  - Use for: Database primary, Redis, Kafka
  - Cost: ~€120/month
- **CPX51**: 16 vCPU, 32GB RAM, 360GB SSD
  - Use for: API services, device gateways
  - Cost: ~€30/month each (need 3-5 instances)

**DigitalOcean (Easier management):**
- **Managed PostgreSQL**: $60/month (2 vCPU, 4GB RAM, 115GB storage)
- **Managed Redis**: $15/month (1GB RAM)
- **Droplets**: $24/month (2 vCPU, 4GB RAM) x5 for services

**Architecture (Hetzner Example):**

```
┌─────────────────────────────────────────────────────────────────┐
│                          CLOUDFLARE                             │
│                   (DNS, SSL, DDoS, WAF)                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Load Balancer VM                           │
│              HAProxy (SSL termination, L7 routing)              │
│                    Hetzner CX22 (€5.39/month)                   │
└────────┬───────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster (k3s)                     │
│                                                                  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │  Control Plane   │  │  Worker Node 1   │  │ Worker Node 2│  │
│  │  Hetzner CPX11   │  │  Hetzner CPX31   │  │ Hetzner CPX31│  │
│  │  (€4.90/month)   │  │  (€13.90/month)  │  │ (€13.90/month)│  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
│                                                                  │
│  Pods:                                                           │
│  - API Service (3 replicas)                                     │
│  - WebSocket Gateway (2 replicas)                               │
│  - Device Gateway (3 replicas)                                  │
│  - Position Processor (5 replicas)                              │
│  - Event Processor (2 replicas)                                 │
│  - Notification Service (2 replicas)                            │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Database & Messaging Server                  │
│                      Hetzner AX102                              │
│                                                                  │
│  - PostgreSQL 16 + TimescaleDB (Primary)                        │
│  - Redis Cluster (6 nodes)                                      │
│  - Kafka (3 brokers)                                            │
│  - Monitoring (Prometheus, Grafana)                             │
└─────────────────────────────────────────────────────────────────┘

Total Cost: ~€170/month (~$180/month)
Capacity: 500K devices, 50K pos/sec
```

### 10.2 Kubernetes Deployment

**Namespace Structure:**

```
production/
├── api/           # API services
├── gateway/       # Device gateways
├── processors/    # Stream processors
├── websocket/     # WebSocket gateways
├── jobs/          # Cron jobs (reports, cleanup)
└── monitoring/    # Prometheus, Grafana
```

**Sample Deployment (API Service):**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-service
  template:
    metadata:
      labels:
        app: api-service
        version: v1.2.3
    spec:
      containers:
      - name: api
        image: registry.yourdomain.com/api-service:v1.2.3
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-secret
              key: url
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 2000m
            memory: 2Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
  namespace: production
spec:
  selector:
    app: api-service
  ports:
  - port: 80
    targetPort: 3000
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-service-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-service
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 10.3 CI/CD Pipeline

**GitHub Actions Workflow:**

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm test
      - run: npm run lint

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: docker/build-push-action@v4
        with:
          push: true
          tags: registry.yourdomain.com/api-service:${{ github.sha }}
          cache-from: type=registry,ref=registry.yourdomain.com/api-service:latest

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBE_CONFIG }}
      - run: |
          kubectl set image deployment/api-service \
            api=registry.yourdomain.com/api-service:${{ github.sha }} \
            -n production
          kubectl rollout status deployment/api-service -n production
```

### 10.4 Cloudflare Configuration

**DNS Setup:**
- `api.yourdomain.com` → Load Balancer IP (proxied, SSL Full Strict)
- `ws.yourdomain.com` → Load Balancer IP (proxied, WebSocket enabled)
- `*.devices.yourdomain.com` → Device Gateway IPs (DNS only, no proxy)

**Firewall Rules:**
- Block suspicious traffic (high request rate from single IP)
- Allow only HTTPS (redirect HTTP → HTTPS)
- Rate limit API endpoints (100 req/10sec per IP)

**Page Rules:**
- Cache static assets (max age 1 year)
- Bypass cache for API endpoints

**SSL/TLS:**
- Mode: Full (Strict) - Validate origin certificate
- Min TLS Version: 1.2
- HSTS: Enabled with subdomains

---

## 11. Development Roadmap

### Phase 1: Foundation (Months 1-3)

**Sprint 1-2: Core Infrastructure**
- [ ] Set up development environment (Docker Compose)
- [ ] PostgreSQL + TimescaleDB setup
- [ ] Redis cluster setup
- [ ] Kafka setup (local)
- [ ] Basic CI/CD pipeline

**Sprint 3-4: Authentication & Users**
- [ ] User registration and login (JWT)
- [ ] API key management
- [ ] Role-based permissions
- [ ] Audit logging

**Sprint 5-6: Device Management**
- [ ] Device CRUD API
- [ ] Group management
- [ ] Device permissions
- [ ] Device state tracking

### Phase 2: Device Protocols (Months 4-6)

**Sprint 7-8: Protocol Framework**
- [ ] Protocol handler interface
- [ ] Device gateway (Go) with TCP/UDP servers
- [ ] Protocol auto-discovery
- [ ] Connection management

**Sprint 9-12: Top 20 Protocols**
- [ ] Implement GT06, Wialon, Teltonika, OsmAnd
- [ ] Implement H02, TK103, GPS103, Queclink
- [ ] Implement remaining 12 protocols
- [ ] Protocol testing framework

### Phase 3: Real-Time Tracking (Months 7-9)

**Sprint 13-14: Position Pipeline**
- [ ] Kafka position stream
- [ ] Position processor (validation, normalization)
- [ ] TimescaleDB storage
- [ ] Redis device state cache

**Sprint 15-16: WebSocket Gateway**
- [ ] Socket.IO setup with Redis adapter
- [ ] Real-time position broadcasting
- [ ] Permission-based filtering
- [ ] WebSocket authentication

**Sprint 17-18: Events & Alerts**
- [ ] Event detection (motion, geofence, overspeed)
- [ ] Event processing pipeline
- [ ] Notification rules engine
- [ ] Email/SMS/Push notifications

### Phase 4: Fleet Management (Months 10-12)

**Sprint 19-20: Geofencing**
- [ ] Geofence CRUD API
- [ ] PostGIS spatial queries
- [ ] Geofence enter/exit detection
- [ ] Geofence alerts

**Sprint 21-22: Reporting**
- [ ] Route report
- [ ] Trip/stop analysis
- [ ] Summary reports
- [ ] Excel/CSV export

**Sprint 23-24: Advanced Features**
- [ ] Driver management
- [ ] Maintenance scheduling
- [ ] Computed attributes
- [ ] Command injection to devices

### Phase 5: Production Ready (Months 13-15)

**Sprint 25-26: Performance Optimization**
- [ ] Load testing (100K devices, 10K pos/sec)
- [ ] Database query optimization
- [ ] Redis caching strategy
- [ ] WebSocket backpressure handling

**Sprint 27-28: Operations**
- [ ] Prometheus monitoring
- [ ] Grafana dashboards
- [ ] Alerting rules
- [ ] Runbooks

**Sprint 29-30: Production Deployment**
- [ ] Hetzner/DigitalOcean provisioning
- [ ] Kubernetes cluster setup
- [ ] Cloudflare configuration
- [ ] Production deployment
- [ ] Smoke testing

### Phase 6: Scaling (Months 16-18)

**Sprint 31-36: Remaining Protocols**
- [ ] Implement 240 remaining device protocols (batch of 40/sprint)
- [ ] Protocol compatibility testing

**Sprint 37-42: Advanced Features**
- [ ] GraphQL API
- [ ] Advanced analytics
- [ ] Fuel consumption tracking
- [ ] Driver behavior analysis
- [ ] Route optimization
- [ ] Mobile SDK (Android/iOS)

---

## 12. Success Metrics

### 12.1 Technical KPIs

| Metric | Target | Current | Status |
|--------|--------|---------|--------|
| API Uptime | 99.99% | - | 🔴 Not Started |
| Position Ingestion Rate | 100K/sec | - | 🔴 Not Started |
| WebSocket Latency (p99) | < 100ms | - | 🔴 Not Started |
| API Latency (p95) | < 50ms | - | 🔴 Not Started |
| Database Query Time (p95) | < 10ms | - | 🔴 Not Started |
| Concurrent Devices | 1M+ | - | 🔴 Not Started |
| Protocol Support | 260+ | - | 🔴 Not Started |

### 12.2 Business KPIs

- **Time to Market**: Launch MVP in 6 months
- **Migration Path**: 100% feature parity with Traccar
- **Cost Efficiency**: < $500/month for 100K devices
- **Developer Velocity**: Deploy 10+ times per day
- **Customer Satisfaction**: NPS > 50

---

## 13. Conclusion

This specification outlines a **modern, high-performance GPS tracking platform** designed to replace Traccar with a focus on **speed, reliability, and scalability**. The architecture leverages modern technologies (Go, Node.js, PostgreSQL+TimescaleDB, Redis, Kafka) to achieve enterprise-grade performance targets while maintaining operational simplicity.

**Key Differentiators:**
- ⚡ **10x Performance**: Process 100K positions/sec vs 10K in Traccar
- 📈 **Elastic Scalability**: Horizontal scaling from 1K to 1M+ devices
- 🛡️ **Enterprise Security**: Modern auth (JWT, OAuth2, 2FA), encryption everywhere
- 🚀 **Cloud-Native**: Kubernetes-ready, multi-region deployment
- 📊 **Deep Observability**: Prometheus metrics, distributed tracing, real-time dashboards
- 🔧 **DevOps First**: Infrastructure-as-code, automated CI/CD, zero-downtime deployments

**Next Steps:**
1. Review and approve this specification
2. Set up development environment
3. Begin Phase 1: Foundation
4. Iterate based on feedback and performance testing

---

**Document Version**: 1.0
**Last Updated**: 2025-01-15
**Status**: DRAFT - Pending Approval
