# MK7 Doctrine Summary

Canonical source: `saskw2010/Knowledge-OS/docs/architecture/MK7-HYBRID-INTELLIGENCE-DOCTRINE.md`

MK7 combines explicit business routing with latent learned LoRA specialization.

```text
MK7 Semantic Router
        ↓
Business Domain
        ↓
Domain MoLoRA Router
        ↓
Latent LoRA Experts
        ↓
Base Model
```

Native MoE systems such as Kimi/GLM route among latent experts inside the model. MK7 adds an explicit enterprise routing layer above learned specialization to preserve policy, auditability, tenant boundaries, and business semantics.

> Enterprise-first intelligence: controlled at the top, adaptive at the bottom.

> ذكاء مؤسسي أولًا: تحكم في الأعلى، وتكيّف في الأسفل.

## Evolution
- v1: single explicit adapter routing
- v1.5: registry, hot swap, hard Top-K experiments
- v2: learned domain-internal Mixture-of-LoRA
- v3+: native sparse/MoE base under MK7 control
