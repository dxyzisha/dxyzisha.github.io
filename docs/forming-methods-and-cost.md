---
type: ReferenceGuide
title: "Yixing Teapot Forming: Process and Trace Guide"
description: "A process map and trace-reading table for distinguishing four Yixing teapot body-forming routes."
source_reference: "https://dxyzisha.com/fully-handmade-vs-semi-handmade"
locale: "en-US"
tags: [forming, fully-handmade, semi-handmade, machine-pressed, slip-cast]
last_updated: "2026-12-25"
---

# Yixing Teapot Forming: Process and Trace Guide

The forming route is determined by how the body takes shape. Hand-finishing can follow any route, so a handmade-looking spout or a single inner-wall mark does not identify the body-forming method. Read the traces as a process: the method should explain the marks across the body, rim, and joined parts.

## Body-forming routes

```mermaid
flowchart TD
    A[Prepare clay] --> B{How does the body take shape?}
    B --> C[Fully handmade]
    C --> C1[Join clay slabs]
    C1 --> C2[Hand-paddle and shape without a forming mold]
    B --> D[Semi-handmade]
    D --> D1[Hand-paddle a clay body]
    D1 --> D2[Use a pao mother mold to set contour and wall thickness]
    D2 --> D3[Finish and attach parts by hand]
    B --> E[Machine-pressed]
    E --> E1[Place clay in a mold]
    E1 --> E2[Rotating roller head presses the body]
    B --> F[Slip-cast]
    F --> F1[Pour clay slip into a plaster mold]
    F1 --> F2[Plaster draws out water as the body takes shape]
    C2 --> G[Attach and finish components]
    D3 --> G
    E2 --> G
    F2 --> G
    G --> H[Dry] --> I[Fire] --> J[Finished pot]
```

## Read traces as a process

| Trace on the pot | Process it supports | What it does not establish by itself |
| --- | --- | --- |
| Joined slab edges, varied *ni men*, and changing particle compression that follow hand-paddling | Fully handmade body forming | One scraped or regular inner-wall line is not a hand-paddling trace. Read the marks together with joins and transitions. |
| *Wei ni* at the rim, a more regular body, and hand-finished spout, handle, and lid | Semi-handmade body forming with a *pao* mother mold | Hand-finished components do not make the body fully handmade. |
| Regular inner-wall spirals from the rotating head; press halo or sharp inner transitions | Machine-pressed body forming | A spiral-like line alone needs comparison with its spacing, direction, and other body traces. |
| Smooth inner and outer walls; mold seams or raised pouring-gate marks near the spout or handle roots | Slip-cast forming | Smoothness alone is not enough; locate mold-related traces and compare the body as a whole. |
| Similar dimensions and weight across a batch | Repeatable mold or machine production | Batch similarity does not separate machine pressing from slip casting. Check the body traces. |

The *pao* fixes the semi-handmade body's contour and wall thickness. The maker still attaches and finishes the spout, handle, and lid by hand. *Wei ni* is the strip of clay added around the rim to reinforce it. Fully handmade forming builds the body from joined slabs and hand-paddling; the method leaves a connected pattern of joins and pressure changes rather than one isolated mark. Hard quartz and mica in genuine raw Yixing ore abrade the rotating roller head, so a claim of both machine pressing and genuine raw ore conflicts with the material and forming process.

## Where forming cost comes from

```mermaid
flowchart LR
    A[Forming route] --> B[Hand labor]
    A --> C[Material loss]
    A --> D[Firing yield]
    E[Form complexity] --> B
    F[Clay shrinkage and body thickness] --> D
    G[Assembly, finishing, and drying] --> H[Total production cost]
    B --> H
    C --> H
    D --> H
```

For the same form, working time, failed bodies, and firing yield explain more of the cost difference than clay alone. Complex forms need more hand adjustment; higher-shrinkage clay raises forming and firing demands. The route describes how the body was made, while the price also reflects the maker, finish, and production risk.

## References

- [Fully Handmade vs. Semi-Handmade](https://dxyzisha.com/fully-handmade-vs-semi-handmade)
- [Machine-Made Yixing Teapot: Traces That Give It Away](https://dxyzisha.com/forensic-markers)
- [How to Spot a Fake Yixing Teapot](https://dxyzisha.com/how-to-spot-fake-yixing-teapot)
