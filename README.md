<img src="docs/assets/hero.svg" width="100%" alt="Verixa: Rehearse every action. Ship with evidence.">

# Verixa

<p align="center"><b>Watch what an agent does before it does it for real.</b></p>

Verixa tests AI agents by what they do, not only what they say: it rehearses their actions against a stateful sandbox, injects failures and checks the final state. It is for teams shipping agents that act on real systems. [Website](https://zyvorai.github.io/zyvor-verixa-site/)

This repository holds the public website for Verixa. There is no public download: the container image is not public and this repository has no releases. To request access or a trial key, write to sales@zyvor.dev or use https://zyvor.dev/trial/start.

## How it works

```mermaid
flowchart LR
  A[Your agent] -- actions --> S[[Stateful sandbox]]
  F[Injected failures] --> S
  S --> C[Check the final state]
```

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

A 30-day trial key is available from sales@zyvor.dev.

The source repository is private; to request access, write to sales@zyvor.dev.
