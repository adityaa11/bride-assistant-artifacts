# Context index

**M3.1-T03 planning source binding:** https://github.com/adityaa11/bride-assistant.git at `d054e8a18c63a22ed3298e883143b73832e8c610`.

**PA-M2-T07-01 planning source binding:** https://github.com/adityaa11/bride-assistant.git at `ad10fb47284517d0a77bdc39d228764f03b4c630`.

Source code repository / current M3 exit commit: `https://github.com/adityaa11/bride-assistant.git` at `1981c95d1d8bd487e78b830c5bab6d282a6e16d9` (M3 planning baseline: `fcaae2455308f10f2e46a0092fa097135b56994d`).

| Artifact | Status | Purpose |
| --- | --- | --- |
| [Project Context](project.md) v3.3 | ready | Durable product definition, automatic non-overlapping booking promotions, admin date-closure and uploaded-media boundaries, governance, and acceptance basis for Bride Assistant Planner / Ranur Bridal Care. |
| [Stack Context](stack.md) v1.5 | ready | Selected technology baseline reconciled with M2 technical exit, universal `DocumentStore` upload boundary, pending Neon production adapter, and production-aligned environment configurability. |
| [Implementation Context](implementation.md) v3.6 | ready | M1/M1.1/M2/M2.1/M3 exits recorded; M3.1 shared package component T03 ready; route integration T04 planned; M4 exception planning consumes M3's shared reservation/date transaction. M4/M5 policy, provider, recovery and activation gates remain open. |

## Canonical use

Use the Project Context before making product-scope, stack-context, or implementation-context decisions. Use the Stack Context and Implementation Context together before creating implementation work. When a change could affect the booking lifecycle, payment commitment, availability policy, authority model, or business boundary, explain the possible drift plainly and obtain the decision owner's explicit choice before updating this context.
