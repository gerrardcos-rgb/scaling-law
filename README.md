# SCALING LAW — AI Incremental & Tycoon Prototype

Play live in your browser: **https://gerrardcos-rgb.github.io/scaling-law/**

## Features
- **Stage 1 (Bedroom Lab, 2016–2021):** Start with a single GPU, survive monthly rent & power bills, overclock your rig, reset sparking breakers, discover Sergei's Transformer paper, and swap hardware across competing brands (*AMX*, *Intex*, *Nvidio*).
- **Stage 2 (AI Company & Data Center, 2021–2027):** Commit to a permanent **Lab Charter** & **Kernel Architecture Fork**, hire scalable Foundational Engineering Teams + up to 5 Executive Star Legends from a 16-character roster, click live Office & Hot-Rack speech bubbles, and race Industry SOTA.
- **Stage 3 (Global Hyperscale & 3D Earth, 2027–2035+):** Drag the 3D Globe to build gigawatt data centers worldwide, outbid 5 rival labs in live ~25-second **Flashpoint Auctions**, unlock Recursive Self-Improvement, and compete for the Singularity.
- **Model Launch Day & Live Frontier Arena:** Name every model release, choose your Launch Play (*Live Keynote Demo*, *Quiet API Release*, or *Open-Weights Bomb*), then watch launch day play out: a sign-up counter, critic cards, a live reaction feed, and the Arena revealed from the bottom up to your rank.
- **Keynote Gamble:** Live keynotes show real odds of landing (SOTA, safety, harness focus and staff all shift them). If the demo stalls on stage you choose: ad-lib for a legendary save, switch to the backup demo, or cut to the video.
- **Rival Model Releases:** ApexAI, TitanX, DeepVertex, JadeMind and Aegis ship their own named models on their own schedules, with rumors ~40s ahead. They can knock you off #1 on the Arena.
- **One GPU Pool:** Training runs, client contracts and research experiments each reserve a share of your GPUs. Whatever is free serves rental/API traffic. Every job you take slows something else down.
- **Name Your Lab & Models:** Name your lab at the start and keep or rebrand it at each new stage (or click the name any time). Name each model when you start its run and change it again on launch day.
- **Contract Board:** Clients post expiring offers (Routine, Standard, Stretch, Rush) with a required IQ, a GPU share and a payout. Each job needs the right kind of model: in Stage 1 your architecture and dataset (Vision, Sequence, Language jobs), later the focus of your last run (Reasoning, Agents, Regulated). Fine-tune for a poor fit at the cost of time. Over-deliver for a bonus and a retainer; under-deliver and they may reject it.
- **Client Twists:** Mid-job, clients call with scope creep, rushed deadlines, edge-case bugs or early praise, and you decide how to respond.
- **Recurring Clients:** Five clients (like Riverside Radiology → Riverside Health Network → Riverside Global Health) grow with you each stage. Treat them well and they bring loyal-client jobs; burn them and they sign with a rival.
- **Longer, Bigger Training Runs:** Runs take minutes, not seconds. Pick a run size, watch the loss curve against the scaling-law forecast, and at each checkpoint decide whether to continue, extend for more IQ, ship early or scrap the run.
- **Research Experiments:** Breakthroughs cost RP and cash to design, then need GPU time to prove out. Run them Fast (40% of GPUs) or Lean (15%, slower).
- **Starter Goals:** A guided chain of eight early goals, each with a cash or RP reward, so the first 10 minutes always have a next step. Your first model is always a real step up.
- **Threat Warnings & Board Meetings:** Anything that can end your run soon (missed rent, a board coup, running out of cash, a rival nearing the Singularity) shows a warning with its cause. From Stage 2, a quarterly board meeting shows trust, safety, cash and what's moving the board, and you choose the agenda.
- **Drafts:** Three executive legends are on the market at a time (wait for a new batch or pay headhunters). Your first hardware purchase in each stage locks in that brand as your supplier until the next stage.
- **Training-Run Incidents:** Loss spikes, dead racks, leaked benchmark data and emergent capabilities interrupt runs with real choices: roll back, push through, pay to fix, double down, or ship early to beat a rival.

## Development
Styles come from a prebuilt `tailwind.css` (Tailwind v3), not the Tailwind CDN. After adding new Tailwind utility classes to `index.html`, rebuild it:

```bash
npx tailwindcss@3 -i <(printf '@tailwind base;\n@tailwind components;\n@tailwind utilities;\n') --content index.html -o tailwind.css --minify
```
