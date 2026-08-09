# MK7 Terms Glossary

## Explicit adapter
A business-defined LoRA or adapter with a known role such as ERP, Arabic, Customer/Tenant, Tool-Use, or Format.

## Semantic router
A low-cost system-level routing layer that selects the business/domain path.

## MoLoRA
Mixture-of-LoRA: multiple LoRA experts selected or combined by a router.

## Latent expert
An expert whose specialization emerges from training rather than a fixed human-assigned label.

## Learned router
A trainable gating component mapping hidden representations to expert-selection scores.

## Hard Top-K routing
Select only the highest-scoring K adapters/experts. Routing weights are not human-readable semantic percentages.

## Soft composition
Weighted adapter combination. Requires interference and stability testing before production use.

## Native MoE
Mixture-of-Experts implemented inside the model architecture and trained end-to-end.

## Enterprise control plane
The explicit MK7 layer responsible for domain selection, tenant boundaries, permissions, audit, and business governance.

## Canonical doctrine
The authoritative MK7 doctrine stored in the Knowledge-OS repository.
