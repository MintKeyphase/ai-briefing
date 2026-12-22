# Daily AI Briefing & Open-Weight Watch

Automated daily broadsheet summarizing substantiated AI releases, benchmarks, inference engineering records, hardware/memory market trends, and unverified industry rumors. Compiled automatically every morning at **08:00 HKT**.

**Live Edition:** [https://mintkeyphase.github.io/ai-briefing/](https://mintkeyphase.github.io/ai-briefing/)  
**Edition Archive:** [https://mintkeyphase.github.io/ai-briefing/archive/](https://mintkeyphase.github.io/ai-briefing/archive/)

## Sections

- **Front Page & General News:** Major open-weight model drops, frontier API releases, architectural updates, and benchmark evaluations.
- **Flagship Open-Weight Watch:** Release status tracker for major open-weight model families (Qwen, DeepSeek, Z.ai / GLM, NVIDIA, Meta, Mistral, Kimi).
- **Emergent Feats & Engineering Records:** Reproducible inference throughput records, extreme quantization/offloading setups, and emergent agentic behavior.
- **Finance & Hardware Markets:** 30-day and 1-year indexed price tracking for Western GPUs, Chinese AI accelerators, DRAM/HBM/NAND spot trends, API rate card shifts, and data center/ITAD distress.
- **The Rumor Mill & Vagueposting Dossier:** Uncorroborated leaks, anonymous insider claims, and social media speculation (strictly separated from verified reporting).

## Repository Layout

```text
├── .agents/skills/ai-briefing/   # Automation skill, HTML template, price ledger, and static site builder
└── docs/                         # GitHub Pages output
    ├── index.html                # Latest daily edition
    ├── archive/                  # Historical dated editions (briefing-YYYY-MM-DD.html)
    └── robots.txt                # Crawler exclusion rules
