# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.0] - 2026-02-21

### Fixed

- Burst scaling rate: corrected from 500 to 1,000 new executions per 10 seconds (SKILL.md)
- DynamoDB Streams ESM max BatchSize: corrected from 1,000 to 10,000 (event-sources.md, optimization.md)
- EventBridge event detail max size: corrected from 256 KB to 1 MB (event-driven-architecture.md)
- Removed broken `tracer.provider.is_cold_start` code example that throws AttributeError at runtime (observability.md)
- Python SQS batch processor: replaced deprecated `@batch_processor` decorator with `process_partial_response` (event-sources.md)
- TypeScript SQS batch processor: replaced deprecated `BatchProcessorSync`/`processPartialResponseSync` with async `BatchProcessor`/`processPartialResponse` (event-sources.md)
- Kafka Consumer import path: corrected from `utilities.kafka_consumer` to `utilities.kafka` (event-sources.md)
- Step Functions integration pattern: corrected `.sync:2` ARN suffix to `.sync` (orchestration-and-workflows.md)
- Lambda Managed Instances: replaced invalid `ManagedInstanceConfig.TargetUtilization: CPU` SAM snippet with CLI example (optimization.md)

## [1.0.0] - 2026-02-20

### Added

- Main skill with workflow guidance, best practices, Lambda limits reference, and troubleshooting quick reference
- Decision tree for choosing the right serverless approach (getting-started.md)
- SAM project initialization and development workflow guide with container image packaging and testing strategy (sam-project-setup.md)
- CDK constructs, testing, pipelines, and SAM coexistence guide (cdk-project-setup.md)
- Full-stack deployment patterns with Lambda Web Adapter, authentication and authorization (web-app-deployment.md)
- Lambda event sources: S3, SNS, DynamoDB, Kinesis, SQS, Kafka, MQ, and DocumentDB with Powertools Kafka Consumer (event-sources.md)
- EventBridge event design, routing, Pipes, and schema registry guide (event-driven-architecture.md)
- Lambda Durable Functions and Step Functions workflow patterns (orchestration-and-workflows.md)
- Performance tuning, cost optimization, Lambda Power Tuning, and Powertools guide with deep dives on Feature Flags, Parameters, Parser, environment variable validation, and Streaming (optimization.md)
- Observability guide: structured logging, distributed tracing, CloudWatch Application Signals (APM), custom metrics (EMF) with business KPI distinction, CloudWatch alarms (p90/p99), Logs Insights queries, Lambda Insights, two-tier dashboards, Powertools decorator stacking order, correlation ID propagation, and cost management (observability.md)
- Symptom-based troubleshooting guide (troubleshooting.md)
- Multi-runtime Powertools coverage: install instructions, TypeScript examples, and environment variables for Python, TypeScript, Java, and .NET
- SAM template validation hook: automatically runs `sam validate` after template.yaml edits
- MCP server integration with AWS Serverless MCP Server
