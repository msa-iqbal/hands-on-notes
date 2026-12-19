# Observability

Observability is the ability to understand the internal state and behavior of a software system by examining the data it produces during execution.

In backend development, applications run across multiple services, databases, message brokers, APIs, containers, and infrastructure components. When something goes wrong, developers need to understand what happened, where it happened, why it happened, and how it affected users.

Observability provides the tools and practices needed to investigate these questions.

It helps development and operations teams monitor application behavior, detect failures, troubleshoot production incidents, and maintain system reliability.

## Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Logging|Application logs, log levels, log output, context, and logging practices|
|02|Structured Logging|Structured log formats, JSON logs, fields, correlation IDs, and log aggregation|
|03|Metrics|Metrics fundamentals, counters, gauges, histograms, application metrics, and system metrics|
|04|Tracing|Distributed tracing, spans, traces, context propagation, and request flow analysis|
|05|Health Checks|Liveness, readiness, dependency checks, health endpoints, and service health|
|06|Alerting|Alert rules, thresholds, conditions, notifications, and alert management|
|07|OpenTelemetry|OpenTelemetry concepts, instrumentation, traces, metrics, logs, collectors, and exporters|

## Structure

The notes progress from **logging → structured logging → metrics → distributed tracing → health checks → alerting → OpenTelemetry**.

Each topic is separated into focused notes for easier learning, reference, and expansion.

## Focus

* Application and system logging
* Structured and machine-readable logs
* Metrics and monitoring
* Distributed tracing
* Request and dependency tracing
* Liveness and readiness checks
* Alerting and incident detection
* OpenTelemetry
* Production diagnostics
* Observability architecture

## Goal

> Learn observability systematically, understand what is happening inside production systems, and diagnose problems quickly and reliably.
