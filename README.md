# Consistency Validator — Cross-Dimension Validierung

An [OpenClaw](https://openclaw.com) skill and [ayaiay.org](https://ayaiay.org) pack for the post-consultation persistence pipeline.

## What it does

Validates planned database changes for cross-dimensional consistency. Detects contradictions between budget, savings goals, debts, risk profile, and life plan.

1. **Daten zusammenfuehren** — Creates projected state (DB + planned changes)
2. **Regeln anwenden** — Runs budget, savings, debt, risk, life plan, and insurance rules
3. **Befunde klassifizieren** — Classifies findings as Blocking, Warning, or Info
4. **ValidationReport** — Generates structured report with suggested resolutions

## Part of the Persistence Pipeline

This skill is part of the 6-skill post-consultation persistence pipeline:

1. **post-consultation-auto-persist** — Orchestrator
2. **financial-state-extractor** — Extract structured data from conversation
3. **db-diff-planner** — Compare extract vs DB, create write plan
4. **consistency-validator** — Cross-dimension validation
5. **transactional-db-writer** — Atomic DB write with audit
6. **user-persistence-confirmation** — User-facing summary

## Installation

### As OpenClaw skill

Copy the `skills/SKILL.md` and `references/` directory into your OpenClaw workspace skills folder, or install via the `.skill` package.

### As ayaiay pack

```bash
ayaiay install philippfrenzel/consistency-validator@1.0.0
```

## Files

```
consistency-validator/
├── ayaiay.yaml              # Pack manifest
├── README.md
├── skills/
│   └── SKILL.md             # Main skill definition
└── references/
    └── cross-dimension-rules.md
```

## License

MIT
