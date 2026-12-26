# SIE — Unified Local Inference Layer

**Status:** RESEARCH  
**Priority:** HIGH  
**Category:** Local AI Infrastructure / Agent Runtime  
**Candidate:** Superlinked Inference Engine (SIE)  
**Decision intent:** Evaluate as the local inference orchestration layer for Sky365.

## Core idea

Sky365 agents should request a capability, not know model server details.

**Before:** Agent/Router → dedicated Embedding / Reranker / OCR / Extractor / LLM endpoints.

**Target:** Agent/Workflow → Capability Router → Unified Local Inference Layer (SIE candidate) → Model Registry / Lifecycle Manager → CPU / RAM / GPU / NVMe.

## Architectural principle

> Agents should know **what capability they need**, not **where or how the model is running**.

This decouples agent logic from model infrastructure and allows models/runtimes to change without rewriting agents.

## Why SIE matters for the local architecture

- Unified inference surface for multiple model capabilities.
- Dynamic model loading and LRU eviction.
- Better sharing of constrained VRAM across specialized models.
- Reduced need for permanently running per-model servers.
- Local/private inference is compatible with Sky365's small-specialist-model direction.
- Model pool can live on NVMe/SSD while only active models occupy GPU memory.

## Important constraint

SIE does **not** increase physical VRAM. A model that cannot fit still requires quantization, CPU/RAM offload, layer-wise loading, another backend, or a smaller model. SIE primarily solves model orchestration, lifecycle, and resource sharing.

## Proposed POC

Test four representative workloads:

1. Embedding
2. Reranking
3. Structured extraction or OCR
4. Small LLM generation

Measure VRAM, RAM, disk footprint, cold-start time, warm latency, model-switch latency, throughput, GPU utilization, and stability under repeated model switching.

## Strategic rule

Do not name the architecture after SIE. Treat SIE as a replaceable implementation candidate inside a **Capability-Oriented Local Inference Fabric**.

## Decision gate

If the POC demonstrates acceptable switching latency and meaningful resource savings, promote SIE from **RESEARCH** to **Core Local Infrastructure Candidate**.

## Related Sky365 research

Local model routing; limited-VRAM inference; model swapping; MK7/MoE; OCR/RAG; specialized small models; Model Gateway and Developer Runtime.

## Visuals

- [Before SIE](../visual-docs/sie-before.svg)
- [After SIE](../visual-docs/sie-after.svg)
