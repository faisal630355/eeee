# AI-Powered Mule Account & Financial Fraud Network Detection
Temporal Graph Neural Networks (TGNN) + Explainable AI (XAI)  
Major Project — Phase 1 (Design & Proposal)  
University College of Engineering (A), Osmania University — Academic Year 2025–2026

[![Status: Phase-1 Complete](https://img.shields.io/badge/status-phase--1%20complete-brightgreen)](https://github.com/)
[![Tech: PyTorch / Kafka / FastAPI (planned)](https://img.shields.io/badge/tech-pytorch%20%7C%20kafka%20%7C%20fastapi-blue)](https://github.com/)

Elevator pitch
--------------
We model UPI-style transaction flows as dynamic temporal graphs and design an explainable TGNN-based system to detect fast-moving, multi-hop mule account networks—closing a major blind spot in traditional AML systems while remaining audit-ready for regulators.

TL;DR (for recruiters)
----------------------
- Role-ready project demonstrating systems design, graph ML reasoning, temporal modeling, and XAI for regulated finance.
- Phase-1 finished: problem analysis, literature review, system & data design, UML diagrams, algorithmic pseudocode, and implementation plan.
- No production code or model training yet — this repo is the blueprint and technical pitch for Phase-2 implementation.
- Ideal candidate showcase for roles in ML engineering, graph ML research, AML product teams, or fintech startups.

Why this matters
----------------
- Real-world problem: mule accounts enable rapid money laundering via coordinated, multi-hop transfers that evade static-rule AML systems.
- Business & compliance impact: faster detection, fewer false positives, richer explanations for SAR/STR filings, and better alignment with RBI/financial regulations.
- Technical novelty: combines dynamic graph modeling (time-aware) with explainable risk scoring — bridging research and operational AML needs.

What we delivered in Phase‑1
---------------------------
- Problem statement, stakeholders, and threat model
- Comprehensive literature review (TGNNs, GNN explainability, AML practices)
- Data model & privacy-conscious design (no real data processed)
- Detailed system architecture (real-time ingestion → TGNN → XAI → STR)
- UML diagrams and sequence flows for each module
- Algorithmic designs and clear pseudocode for:
  - Dynamic transaction graph construction
  - Temporal feature extraction & encoding
  - TGNN model architecture (design-time)
  - Multi-modal risk scoring & explanation pipeline
  - STR generation templates (auditable)
- Implementation roadmap and performance/scale planning (UPI-scale considerations)

Key features (planned for Phase‑2)
----------------------------------
- Real-time streaming ingestion (Apache Kafka)
- Temporal Graph Neural Network (PyTorch Geometric / TGNN variants)
- Multi-modal features: transaction patterns, KYC metadata, device & geo signals
- Explainability: GNNExplainer + SHAP-driven post-hoc reports for each alert
- Auditor-ready STR templates and confidence / explanation artifacts
- Scalable storage: hybrid relational + graph DB design
- API layer (FastAPI) + Monitoring & AML Officer Dashboard

Architecture (concise)
----------------------
Transaction Stream → Preprocessor → Sliding-window Dynamic Graph Builder → TGNN Scoring Service → Multi-modal Risk Engine → XAI Explanation Store → STR Generator → AML Dashboard / Case Manager

Candidate skills demonstrated
-----------------------------
- Graph ML & temporal modeling (TGNN design, feature engineering)
- System design for reliability and scale (streaming, storage, processing)
- Explainable AI for regulated domains (traceable decisions, audit logs)
- Threat modeling & compliance mindset (RBI/AML alignment)
- Research synthesis & reproducible design documentation

Project highlights (why hire us)
-------------------------------
- Practical, regulator-aware ML system design — not just research.
- Focus on reducing false positives and providing human-interpretable evidence.
- Thoughtful privacy-first approach — design without real transaction data.
- Clear roadmap: Phase-2 describes exactly what to implement, benchmark, and deploy.

How recruiters / hiring managers can evaluate this work
-------------------------------------------------------
- Review the system design, UMLs, and pseudocode — they show architecture thinking and engineering maturity.
- Interview topics we excel at: TGNN trade-offs, explainability in GNNs, streaming system design, STR workflows, performance at scale.
- For technical interviews or internships: we can deliver Phase‑2 milestones (data pipelines, baseline TGNN) in a sprint-based plan.

Current status & next steps
---------------------------
Phase-1 complete. Phase-2 (implementation & evaluation) is planned and ready to start:
1. Build ingestion & sandbox dataset (synthetic, privacy-preserving)
2. Implement baseline TGNN + training pipeline
3. Validate detection on synthetic & partner datasets
4. Integrate XAI and STR generation
5. Dashboard & user acceptance with AML officers

Team
----
- Faisal Durrani — Project lead (system design, TGNN design) — GitHub: [faisal630355](https://github.com/faisal630355)  
- Abdul Rahman Bin Mahfooz — Data modeling & feature engineering  
- Munzer Ahmed — DevOps & architecture diagrams  
- Guide: Dr. B. Sujatha — Asst. Professor, Dept. of CSE, UCE (A)

Disclaimer
----------
Phase‑1 = design & planning only. No production deployments or processing of real financial data were performed. All designs prioritize privacy, compliance, and ethical AI.
