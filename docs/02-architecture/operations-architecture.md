# Cognigraph Operations Architecture

**Version:** 0.1
**Status:** Proposed
**Project:** Cognigraph

## 1. Purpose

This document defines the initial operational responsibilities
and procedures for self-hosted Cognigraph deployments.

## 2. Operational Responsibilities

The deployment operator is responsible for:

- PostgreSQL backup execution.
- Backup storage and protection.
- Backup verification.
- Database restoration.
- Configuration backup.
- Periodic restoration exercises.
- Recording recovery test results.

The application must provide the necessary deployment and
database documentation to support these responsibilities.

## 3. Backup Scope

The backup scope includes:

- PostgreSQL architecture data.
- Architecture relationships.
- Governance information.
- User and role information.
- Architecture change history.
- Architecture versions.
- Analysis execution metadata and retained results.
- Required deployment configuration.

## 4. Backup Strategy

The initial deployment supports PostgreSQL logical or physical
backup procedures.

The selected procedure must be documented and reproducible.

Backups must be stored separately from the active database
storage.

Sensitive configuration and secrets must be protected.

## 5. Recovery Procedure

The recovery procedure must document:

1. Required recovery prerequisites.
2. Database restoration.
3. Configuration restoration.
4. Application startup.
5. Database integrity verification.
6. Application health verification.
7. Recovery test documentation.

## 6. Restoration Exercises

Restoration procedures must be tested periodically.

The deployment operator must record:

- Exercise date.
- Backup used.
- Restoration outcome.
- Data integrity verification.
- Observed recovery duration.
- Identified issues.

## 7. Recovery Objectives

Recovery Time Objective (RTO), Recovery Point Objective (RPO)
and backup retention targets remain open project decisions.

They must be established before production deployment.

## 8. Operational Monitoring

The initial deployment should monitor:

- Application health.
- PostgreSQL availability.
- Request latency.
- Application errors.
- Dependency analysis execution time.
- Backup execution and failure status.

## 9. Open Questions

- Backup frequency.
- Retention period.
- RTO.
- RPO.
- Restoration exercise cadence.
- Backup storage location.
- Responsibility allocation in different deployment environments.