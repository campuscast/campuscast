# CampusCast — Distributed Media CMS

## Overview

CampusCast is a distributed microservice-based Content Management System
designed for digital signage networks with offline-consistent schedule editing.

The system supports:
	•	Zone-scoped RBAC / ABAC
	•	CRDT-optional scheduling engine
	•	Offline operation ingest pipeline
	•	Content hashing + cryptographic signing
	•	MQTT-based rollout to players
	•	Pre-publish validation gate
	•	Full observability (Prometheus, Grafana, Loki, OpenTelemetry)
	•	Docker-based local stack
	•	CI pipelines and test scaffolding

## Architecture

Microservices:
- repo-api-gateway-bff
- repo-auth-iam
- repo-zone-policy
- repo-device-management
- repo-content-service
- repo-schedule-service
- repo-sync-service
- repo-validation-qa
- repo-signing-kms
 repo-audit-service
- repo-contracts
- repo-infra
- repo-shared-libs

Internal communication: gRPC
External access: REST + WSS via Gateway
Data: PostgreSQL + Redis + MinIO

## Key Architectural Concepts

	•	CRDT Optionality — runtime switch between locking and CRDT strategy
	•	Zone Isolation — strict zone-scoped access enforcement
	•	Secure Content Delivery — SHA-256 hashing + signature verification
	•	Offline Sync Pipeline — schema validation → signature check → dedup → policy check → merge → invariant validation → audit
	•	Observability-first design

## Local Development

```bash
cd repo-infra
docker-compose up -d
```

Gateway:
http://localhost:3000

Prometheus:
http://localhost:9090

Grafana:
http://localhost:3001

## Status

Production-like scaffold complete.
Designed for academic research and architectural demonstration.
