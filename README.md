# CodifyAI Config Server

Centralized configuration repository for **CodifyAI**, a distributed AI-powered application built using Spring Boot microservices.

This repository contains externalized configuration files for individual services, allowing configuration to be managed independently from application code through Spring Cloud Config Server.

## Architecture

The configuration server provides centralized configuration to the following services:

| Service | Configuration |
|---|---|
| Account Service | `account-service.yml` |
| API Gateway | `api-gateway.yml` |
| Intelligence Service | `intelligence-service.yml` |
| Workspace Service | `workspace-service.yml` |

## Repository Structure

```text
codify-ai-config-server/
├── account-service.yml
├── api-gateway.yml
├── application.yml
├── intelligence-service.yml
└── workspace-service.yml
```

## Features

- **Centralized Configuration:** Maintains configuration for all microservices in one place.
- **Externalized Configuration:** Separates application configuration from service implementation.
- **Service-Specific Configuration:** Provides dedicated configuration files for individual services.
- **Environment Management:** Supports managing configuration across different deployment environments.
- **Kubernetes Integration:** Includes Kubernetes-oriented configuration for containerized deployments.
- **Configuration Refresh:** Supports centralized configuration updates through the Spring Cloud Config ecosystem.

## Technology Stack

- Java
- Spring Boot
- Spring Cloud Config
- YAML
- Docker
- Kubernetes

## Related Services

This repository is part of the CodifyAI distributed architecture, consisting of:

- Account Service
- Workspace Service
- Intelligence Service
- API Gateway

## Purpose

The goal of this repository is to establish a single source of truth for service configurations, making the CodifyAI microservices architecture easier to maintain, configure, and deploy.

## Author

**Robiul Hassan**

[GitHub](https://github.com/MDRobiulhassan)
