# AI-Powered Mule Account & Financial Fraud Network Detection
## Temporal Graph Neural Networks (TGNN) + Explainable AI (XAI)

[![Project Phase](https://img.shields.io/badge/phase-1-design%20%26%20proposal-blue)]()
[![Status](https://img.shields.io/badge/status-complete-green)]()
[![License](https://img.shields.io/badge/license-UNSPECIFIED-lightgrey)]()

> Major Project — Phase 1 (Analysis, Design & Proposal)  
> Bachelor of Engineering — Artificial Intelligence & Machine Learning  
> University College of Engineering (Autonomous), Osmania University  
> Academic Year: 2025–2026

---

Table of Contents
- [Overview](#overview)
- [Motivation](#motivation)
- [Problem Statement](#problem-statement)
- [Key Contributions (Phase‑1)](#key-contributions-phase-1)
- [Goals & Objectives](#goals--objectives)
- [High-Level Design & Architecture](#high-level-design--architecture)
- [Algorithms & Methods (Design)](#algorithms--methods-design)
- [Planned Tech Stack](#planned-tech-stack)
- [Repository Contents (What’s in Phase‑1)](#repository-contents-whats-in-phase-1)
- [Evaluation & Metrics (Planned)](#evaluation--metrics-planned)
- [Roadmap & Future Work](#roadmap--future-work)
- [Team & Acknowledgements](#team--acknowledgements)
- [How to Contribute](#how-to-contribute)
- [Ethics & Disclaimer](#ethics--disclaimer)
- [References](#references)
- [Contact](#contact)

---

## Overview
This project proposes an explainable, graph-based framework to detect mule accounts and coordinated multi-hop financial fraud in near real time. We represent payment flows as dynamic temporal graphs and design Temporal Graph Neural Network (TGNN) models augmented with Explainable AI (XAI) modules to produce actionable, regulator-friendly alerts.

Phase‑1 delivers the full problem analysis, literature review, system design (including UML diagrams), algorithmic pseudocode, and an implementation plan. No model training or production code is included in this phase.

---

## Motivation
Modern payment rails (e.g., UPI) enable rapid, high-volume transfers. Fraudsters exploit this velocity by using mule accounts and orchestrating multi-hop transfers to obscure origin and destination of illicit funds. Traditional AML approaches — rule-based systems and transaction-level ML — lack the relational and temporal awareness necessary to detect these coordinated networks reliably.

---

## Problem Statement
Financial institutions lack an effective, real-time, explainable graph-based detection system that:
- models account relationships and multi-hop money flows,
- captures temporal evolution of fraud patterns,
- provides regulator-friendly explanations for flagged cases,
- scales to large payment networks with low latency.

---

## Key Contributions (Phase‑1)
- Formal problem definition and threat modeling for mule-account networks.
- Comprehensive literature review of TGNNs, GNN explainability, and AML practices.
- System architecture design with component responsibilities and dataflows.
- UML artifacts: use-case, sequence, class, component, and deployment diagrams.
- Algorithmic designs and pseudocode for graph construction, TGNN, and XAI.
- Evaluation plan, metric definitions, and risk/mitigation analysis.
- STR (Suspicious Transaction Report) templates and analyst workflow designs.

---

## Goals & Objectives

Primary
- Model transactions as dynamic directed graphs.
- Detect mule accounts and coordinated networks using TGNNs.
- Produce interpretable explanations to support STR filing and audits.

Secondary
- Integrate multi-modal signals (KYC, device, geo, behavioral).
- Reduce false positives vs. legacy AML rules.
- Design a scalable, modular architecture ready for Phase‑2 implementation.

---

## High-Level Design & Architecture
Conceptual pipeline (planned):
1. Transaction ingestion (streaming)
2. Preprocessing & feature engineering
3. Dynamic transaction graph construction (time-stamped directed edges)
4. Temporal GNN inference (TGNN)
5. Multi-modal risk scoring & aggregation
6. Explainability module (feature and subgraph attribution)
7. STR generation and analyst dashboard

Design notes:
- Use sliding windows and stream-updates for near-real-time detection.
- Nodes: accounts (with KYC & behavioral features). Edges: transactions (amount, timestamp, channel).
- Explanations: feature-level (SHAP-like) + structural (GNNExplainer / subgraph attribution).

Architecture diagram: (See /docs/diagrams/*.png in repository — conceptual and detailed views)

---

## Algorithms & Methods (Design)
All algorithms in Phase‑1 are documented as conceptual designs and pseudocode.

1. Transaction Graph Construction
   - Stream-to-graph ingestion, time-windowing strategies (sliding/tumbling), edge deduplication, and aggregation.

2. Temporal Encoding & Feature Engineering
   - Time-relative features, inter-event intervals, rolling statistics, behavior histograms, and KYC-derived features.

3. Temporal Graph Neural Network (TGNN) Architecture
   - Time-aware message passing, temporal attention or recurrent aggregation, multi-hop propagation for chain detection, and incremental embedding updates.

4. Multi-Modal Risk Scoring
   - Ensemble of TGNN output, behavioral anomaly detectors, KYC checks, and rule-based heuristics; weighted aggregation and thresholding.

5. Explainability
   - SHAP-style feature attributions for node-level scores and GNNExplainer-style subgraph explanations for network-level alarms.

6. STR Generation
   - Template-based STR with risk scores, prioritized evidence transactions, and an explanation summary for investigators.

---

## Planned Tech Stack
(Phase‑2 onward — technologies chosen for prototyping and productionization)
- Language: Python
- Model & Graph Libraries: PyTorch, PyTorch Geometric / PyG-Temporal
- Streaming: Apache Kafka
- API: FastAPI
- Graph DB: Neo4j / Dgraph (for graph analytics & visualization)
- Storage: PostgreSQL (feature store), object storage for artifacts
- Explainability: SHAP, GNNExplainer, custom attribution tools
- Frontend: React / Vue dashboard for analysts

---

## Repository Contents (Phase‑1)
Suggested / present structure (Phase‑1 artifacts)
- /docs/                — design docs, diagrams, evaluation plans
- /papers/              — curated literature references and notes
- /design/              — UML diagrams and architecture blueprints
- /algorithms/          — pseudocode & algorithm walkthroughs
- /templates/           — STR templates, investigation playbooks
- /risk-assessment/     — threat model, risk & mitigation
- README.md             — this file

Note: No runnable detection code or datasets are included in Phase‑1.

---

## Evaluation & Metrics (Planned)
Planned evaluation metrics and operational KPIs:
- Precision, Recall, F1-score
- ROC-AUC
- False Positive Rate (FPR)
- Time-to-Detect (latency)
- Analyst triage time and workload reduction
- Robustness checks: adversarial simulations and data drift analysis

Datasets: combination of synthetic benchmarks, anonymized/consented datasets, and industry collaborations (subject to approvals).

---

## Roadmap & Future Work
Phase‑2: Prototype
- Implement ingestion & graph-construction primitives
- TGNN model prototyping and training pipelines
- XAI module integration and STR automation

Phase‑3: Evaluation & Pilot
- Synthetic and real-world dataset testing
- Model benchmarking, hyperparameter search, adverse-case analysis
- RBI sandbox / bank pilot integrations

Phase‑4: Productionization
- Scalability & latency optimization
- Monitoring, governance, privacy (federated learning, differential privacy)
- Compliance review and deployment

---

## How to Contribute
Contributions are welcome (design, literature, implementation in later phases):
- Read Phase‑1 docs and design artifacts in /docs and /design
- Open issues for discussion or improvement suggestions
- Propose pull requests for documentation, diagrams, and algorithms
- For Phase‑2 coding contributions: follow coding standards and add tests

Guidelines:
- Use descriptive issues and link to relevant diagrams/docs
- Keep changes scoped and add tests/docs for any design edits

---

## Team & Acknowledgements
Team
- Faisal Durrani
- Abdul Rahman Bin Mahfooz
- Munzer Ahmed

Project Guide
- Dr. B. Sujatha — Assistant Professor, Dept. of CSE, UCE (A), Osmania University

## Ethics & Disclaimer
This repository contains academic Phase‑1 work only. It does NOT process or store real financial or personally identifiable information (PII). Any future handling of sensitive or production data must strictly follow legal, regulatory, and institutional review board (IRB) requirements, and will adopt privacy-preserving techniques where applicable.

This design is for research and academic purposes; any operational deployment requires thorough compliance, security assessments, and domain approvals.

---

## References
(Representative topics — see /papers for curated readings)
- Temporal Graph Neural Networks and temporal GNN literature
- Explainable AI for graph models (GNNExplainer, SHAP adaptations)
- AML guidelines and Suspicious Transaction Report (STR) regulations

---

## Contact
Project lead: Faisal Durrani  

---
