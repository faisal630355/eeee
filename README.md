# AI-Powered Mule Account & Financial Fraud Network Detection
### Temporal Graph Neural Networks (TGNN) + Explainable AI (XAI)

> Major Project — Phase 1 (Design & Proposal)  
> Dept. of Computer Science & Engineering, University College of Engineering (Autonomous), Osmania University  
> Academic Year: 2025–2026

---

Table of Contents
- [Project Summary](#project-summary)
- [Why this matters](#why-this-matters)
- [Scope & Current Status](#scope--current-status)
- [Goals & Deliverables](#goals--deliverables)
- [High-level Architecture](#high-level-architecture)
- [Core Concepts & Algorithms](#core-concepts--algorithms)
- [Planned Technology Stack](#planned-technology-stack)
- [Evaluation & Metrics](#evaluation--metrics)
- [Repository Contents (Phase‑1)](#repository-contents-phase-1)
- [Roadmap (Next Phases)](#roadmap-next-phases)
- [Team & Acknowledgements](#team--acknowledgements)
- [Disclaimer & Ethics](#disclaimer--ethics)
- [Contact](#contact)

---

## Project Summary
This project proposes an explainable, graph-based framework to detect mule accounts and coordinated multi-hop financial fraud in near real time. We model payment flows as dynamic temporal graphs and apply Temporal Graph Neural Networks (TGNNs) together with Explainable AI (XAI) techniques to produce actionable, regulator-friendly alerts.

Key ideas:
- Represent accounts as nodes and transactions as time-stamped directed edges.
- Model temporal evolution of transaction networks to detect coordinated behavior.
- Provide human-interpretable explanations for flagged entities and alerts.

## Why this matters
Modern digital payment systems (e.g., UPI) enable high-volume, high-velocity transfers. Fraudsters leverage mule accounts and multi-hop transfers to obfuscate illicit proceeds. Traditional rule-based AML systems that analyze transactions in isolation struggle to detect such coordinated, temporally-evolving networks and often produce many false positives.

## Scope & Current Status
Phase-1 (Design & Proposal) — COMPLETED: problem analysis, literature review, requirement analysis, system architecture, UML diagrams, algorithm designs, and implementation planning.

Important: This repository contains design artifacts and planning material only. There is no model training, production code, or processing of live financial data in this phase.

## Goals & Deliverables

Primary goals
- Model transactions as dynamic graphs and detect mule networks using TGNNs.
- Produce explainable alerts suitable for STR (Suspicious Transaction Report) workflows.

Secondary goals
- Incorporate multi-modal signals (KYC, device, geo, behavioral).
- Design a scalable, real-time architecture for large payment systems.
- Reduce false positives relative to legacy AML rules.

## High-level Architecture
Modular pipeline (planned):
1. Transaction ingestion (streaming)
2. Preprocessing & feature engineering
3. Dynamic graph construction (time-stamped edges)
4. Temporal GNN model for anomaly/score generation
5. Multi-modal risk scoring & thresholding
6. Explainability module (e.g., SHAP, GNNExplainer)
7. STR generation & AML officer dashboard

Notes:
- Nodes = accounts; edges = directed transactions with timestamps and features (amount, channel, metadata).
- System is designed for real-time or near-real-time detection and analyst-in-the-loop review.

## Core Concepts & Algorithms (Phase-1 designs)
- Transaction graph construction and windowing strategies (sliding vs. tumbling)
- Temporal encoding (relative/absolute time features, event histories)
- TGNN architectures (recurrent-temporal message passing, temporal attention)
- Multi-hop influence tracing to detect coordinated chains
- Explainability techniques to attribute risk to subgraphs, features, and events
- STR generation templates mapping model signals to investigative narratives

All algorithms currently exist as conceptual designs and pseudocode documented in the repo.

## Planned Technology Stack (Phase-2 onward)
- Language: Python
- APIs: FastAPI
- Streaming: Apache Kafka
- Graph ML: PyTorch / PyTorch Geometric Temporal
- Explainability: SHAP, GNNExplainer, custom subgraph attribution
- Storage: Relational DB + Graph DB (e.g., Neo4j or Dgraph)
- Dashboard: Web UI (React / Vue)

(Technologies listed are planned for implementation in later phases.)

## Evaluation & Metrics (planned)
- Precision, Recall, F1
- ROC-AUC
- False Positive Rate (FPR)
- Time-to-detect (latency)
- Analyst workload reduction (operational metric)

Datasets, synthetic benchmarks, and evaluation protocols are planned for Phase‑2 and documented in the proposal.

## Repository Contents (Phase‑1)
What you will find in this repo now:
- Problem statement, requirements, and use-cases
- Literature review and references
- System architecture diagrams (UML)
- Algorithm designs and pseudocode
- Data model and feature design documents
- Implementation plan, timelines, and risk assessment
- Templates for STR and analyst workflows

No runnable detection model or production pipeline is included in Phase‑1.

## Roadmap (Next Phases)
Phase‑2 (Implementation)
- Build ingestion and graph-construction primitives
- Implement TGNN prototypes and training pipelines
- Integrate XAI modules and STR templates

Phase‑3 (Evaluation & Pilot)
- Dataset collection / synthetic data generation
- Model benchmarking and optimization
- Pilot deployments and RBI sandbox testing

Phase‑4 (Productionization)
- Scalability, monitoring, adversarial robustness, privacy-preserving approaches (federation)

## Team & Acknowledgements
Team
- Faisal Durrani
- Abdul Rahman Bin Mahfooz
- Munzer Ahmed

Project Guide
- Dr. B. Sujatha — Assistant Professor, Dept. of CSE, UCE (A), Osmania University

Acknowledgements
- Faculty and departmental support; references to prior research (TGNNs, XAI, AML guidelines).

## Disclaimer & Ethics
This is academic research and design work (Phase‑1) only. The repository does not process any real financial or PII data. Any future handling of sensitive data will follow applicable laws, institutional review, and privacy-preserving practices. Use of any proposed methods in production must comply with legal, regulatory, and ethical requirements.

## Contact
For questions, collaborations, or guidance:
- Project lead: Faisal Durrani
- (Add institutional email or GitHub contact as appropriate)

---

If you find this work interesting, please star the repository and reach out if you'd like to collaborate on later phases.
