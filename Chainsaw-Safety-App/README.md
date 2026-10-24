# Saw Ready — Chainsaw Safety App

A phone-friendly web app for people new to chainsaws, covering **maintenance,
cross-cutting and ground work** with petrol chainsaws. Operation and maintenance
detail is based on **STIHL** saws (the app has no connection with STIHL).

It is a single self-contained file: `app/index.html`. Open it in any browser, or
use the hosted copy at `/chainsaw/` on this repo's GitHub Pages site.

## What's in it

| Tab | Contents |
|---|---|
| **Home** | Six golden rules, progress (modules read, today's checks, best quiz score) |
| **Learn** | 12 modules: scope & training · know your saw · PPE (with EN/ISO standards) · fuel, oil & refuelling · pre-use checks & starting · kickback, pull-in, push-back · planning the site · cross-cutting (tension/compression, cut sequences, diagrams) · ground work · maintenance & sharpening · noise, vibration, manual handling · emergencies & RIDDOR |
| **Checks** | 26-item daily pre-use checklist (PPE, saw engine-off, saw running, site). Any failed *critical* item shows **DO NOT USE**. Resets each day. |
| **Tools** | 1:50 fuel mix calculator · HSE exposure-points vibration calculator · chain file / depth gauge table by pitch · noise time-to-85 dB(A) table |
| **Quiz** | 22 questions, marked instantly with explanations, 80% pass mark |
| **Law** | Plain-English summary of the GB legislation (HSWA, MHSWR, PUWER, PPE Regs 2022, Noise, Vibration, COSHH, DSEAR, Manual Handling, First-Aid, RIDDOR, Supply of Machinery, wildlife, waste, felling licences) plus key HSE/FISA guidance |

Progress is stored only in the browser it's used on (`localStorage`).

## Important

This app supports, but does not replace, an accredited course (Lantra Awards or
City & Guilds NPTC *Chainsaw Maintenance and Cross-cutting*), supervised
practice, the employer's risk assessment and the manual for the specific saw.
Legislation is summarised for Great Britain; Northern Ireland has equivalent
regulations. Have the content checked by a qualified chainsaw instructor before
relying on it for training, and review it against hse.gov.uk when laws change.

## Editing content

All text lives in the `MODULES`, `CHECKS`, `QUIZ`, `LAW`, `GUIDANCE` and
`FILES` arrays near the top of the `<script>` in `app/index.html`.
