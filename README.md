# PharmIQ — Pharmacy Platform
> Software a pharmacist actually uses every day — scheduling, stock and regulation, grounded in real sources.

![Private source](https://img.shields.io/badge/source-private-8A1C1C?style=flat-square)
![Case study](https://img.shields.io/badge/type-case%20study-C8A24A?style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-C8A24A?style=flat-square)
![Live](https://img.shields.io/badge/live-pharmiq.cl-2ea44f?style=flat-square)

<p align="center">
  🚀 <a href="https://pharmiq.cl"><b>Live demo</b></a>
</p>

![Hero](assets/hero-pharmiq.jpg)

## The problem

Pharmacists juggle shift planning, expiring stock and regulation lookups by hand — slow, error-prone, and risky when a wrong answer has clinical or legal weight. PharmIQ turns those three chores into one tool that answers with **citations, not guesses**.

## What it does

- **AI-generated shift scheduling** from the pharmacist's own constraints.
- **Inventory with expiry control** and automatic email alerts before stock lapses.
- **A RAG assistant grounded in MINSAL regulation** that answers with its sources, so every reply is auditable.

In daily use by a real client, and currently in a sales conversation.

## Architecture

```mermaid
flowchart LR
  U[Pharmacist] --> A[Next.js app]
  A --> S[Scheduling engine<br/>constraint-based]
  A --> I[Inventory + expiry alerts]
  A --> Q[RAG assistant]
  Q --> C[MINSAL regulation corpus]
  C --> Q
```

## Results & impact

- **In daily production use** by a practicing pharmacist
- In an active commercial (sales) conversation
- Every regulatory answer is source-cited and auditable

## Stack

Next.js · RAG · MINSAL regulation corpus · email alerting

## Source & access

Private (product IP). Happy to walk through the architecture or grant **read-only access on request**.
Live product: [pharmiq.cl](https://pharmiq.cl).

**Contact:** [Portfolio](https://cs-portfolio-psi-topaz.vercel.app) · [LinkedIn](https://www.linkedin.com/in/akhan-espinoza) · castrolorenzosegundo@gmail.com

---
<sub>Docs © 2026 Akhan Lorenzo Espinoza Rojas — All rights reserved.</sub>
