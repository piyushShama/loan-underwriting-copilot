# Loan Underwriting Copilot

**Problem.** Loan underwriters at banks and NBFCs spend most of a file's turnaround time on manual work: reading salary slips, bank statements and KYC documents, re-typing figures into the loan system, checking them against a thick credit policy, and writing a justification for every approve, reject or refer decision. It is slow (days per file), inconsistent between underwriters, and hard to audit. This project is an AI copilot for that desk: an LLM extracts the fields from the documents, a deterministic rules engine makes the eligibility decision, and the copilot explains each decision with citations to the exact policy clauses it relied on, so a human underwriter can review and sign off in minutes. The design rule is simple: **rules decide, the LLM extracts and explains**, and every step is logged for audit.

## Status

Week 0: repository created. v1 (document extraction, rules engine, cited explanations, evals) is in progress.

## Planned stack

Java 25 (LTS) · Spring Boot 4 · Spring AI 2 · PostgreSQL + pgvector · Drools · Kafka · Testcontainers · OpenTelemetry · Docker · AWS + Terraform

## Run locally

```bash
./mvnw spring-boot:run
curl localhost:8080/actuator/health
```

## Roadmap

- **v1:** loan application API, document field extraction, rules-based eligibility, RAG explanations with policy citations, evaluation tests, cost and latency metrics
- **v2:** approval agent with human-in-the-loop, MCP tools, Saga across services, AWS deployment with Terraform
