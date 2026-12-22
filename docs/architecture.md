# Voltiq: proposed AWS architecture

Voltiq runs on AWS so millions of meter readings can be processed as they arrive, each operator's data stays isolated in its agreed region, and every loss figure traces back to its source.

## Request flow

1. Meters and feeders
2. AWS IoT Core
3. Amazon S3
4. Timestream
5. SageMaker AI
6. DynamoDB
7. Field review
8. Bedrock summary

## Services

### AWS IoT Core

**Role:** Receive meter and feeder readings

Accepts readings and events from smart meters, data concentrators and head-end systems over secure connections, per operator.

### Amazon Timestream

**Role:** Store time-series readings

Holds interval readings and load profiles for fast energy-balance and trend queries.

### Amazon SageMaker AI

**Role:** Train and host loss models

Trains anomaly-detection and classification models on confirmed investigation outcomes, evaluating every new version before it scores live meters.

### Amazon S3

**Role:** Store raw data and evidence

Keeps raw reads, billing extracts and investigation evidence with encryption, versioning and per-operator prefixes.

### Amazon DynamoDB

**Role:** Keep flags, visits and decisions

Stores flags, crew worklists, visit outcomes and audit events with fast reads for the workspace.

### Amazon Bedrock

**Role:** Draft loss summaries

Turns reviewed findings into plain-language summaries for managers and regulators, grounded in the operator's data and edited by a person.

## Principles

- **Data stays with the operator**. Readings remain in the AWS region agreed with each operator, isolated from every other customer.
- **Loss figures are traceable**. Raw readings are versioned and never edited; every total links back to the meters behind it.
- **Scales with the network**. Serverless and managed services handle new meters and feeders without idle infrastructure.

## Safeguards

- **People decide**. Voltiq flags anomalies. An engineer or investigator reviews every flag before any visit outcome, bill adjustment or disconnection.
- **Explainable flags**. Each flag shows the readings and signals behind it, so staff can challenge it.
- **A flag is not proof of theft**. Many anomalies are faulty meters or network issues. Voltiq presents evidence, not accusations.
- **Least-privilege access**. Role-based permissions, encrypted data and a full log of who viewed and decided what.

## MVP scope

We start with a few feeders in one business unit. Your team shares meter, feeder and billing data; Voltiq balances energy and classifies gaps; crews investigate the ranked list and their findings form the first loss report.

- Smart-meter, feeder and billing data import
- Transformer-level energy balance
- Theft, fault and technical loss classification
- Ranked crew worklists
- Monthly loss report
