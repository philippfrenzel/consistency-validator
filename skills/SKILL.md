---
name: consistency-validator
description: Prueft die Konsistenz geplanter Datenbank-Aenderungen ueber alle Finanzdimensionen hinweg. Erkennt Widersprueche zwischen Budget, Sparzielen, Schulden, Risikoprofil und Lebensplan. Klassifiziert Befunde als Warning oder Blocking. Wird intern von post-consultation-auto-persist aufgerufen. Triggert nicht direkt.
metadata:
  internal: true
  pipeline-role: validator
---

# Consistency Validator — Cross-Dimension Validierung

## Overview

Dieser Skill prueft den vom `db-diff-planner` erstellten WritePlan auf logische Konsistenz ueber alle Finanzdimensionen hinweg. Er ist der dritte Schritt der Persistierungs-Pipeline und verhindert, dass widersprüchliche oder unplausible Daten in die Datenbank geschrieben werden.

**Nicht direkt vom Nutzer aufrufbar** (metadata.internal: true).

**Kernaufgaben:**
- Cross-Dimension Konsistenzpruefung (Budget vs. Sparziele vs. Schulden etc.)
- Plausibilitaetspruefung (Werte in realistischen Bereichen?)
- Klassifikation: Warning (informativ) vs. Blocking (verhindert Schreiben)
- ValidationReport-JSON erstellen

Validierungsregeln siehe `references/cross-dimension-rules.md`.

## Workflow

### Step 1 — Daten zusammenfuehren

**Ziel:** Alle relevanten Daten fuer die Validierung bereitstellen.

**Vorgehen:**
1. Lade den WritePlan vom `db-diff-planner`.
2. Lade den aktuellen DB-Zustand.
3. Erstelle eine "Projected State"-Ansicht: DB-Zustand + geplante Aenderungen angewendet.
4. Diese projizierte Ansicht ist die Basis fuer alle Validierungsregeln.

**Output:** `projected_state` (FinancialState nach Anwendung aller geplanten Operationen).

---

### Step 2 — Validierungsregeln anwenden

**Ziel:** Alle Cross-Dimension-Regeln auf den projizierten Zustand anwenden.

**Regelkategorien:**

**A. Budget-Konsistenz:**
1. `monthly_savings >= 0` (Ausgaben duerfen Einkommen nicht uebersteigen)
2. `savings_rate_pct` muss konsistent mit `monthly_income_net` und `monthly_savings` sein
3. Summe aller `expense_categories` soll ungefaehr `monthly_expenses` ergeben (Toleranz ±10%)

**B. Sparziel-Machbarkeit:**
1. Summe aller `monthly_contribution` aus savings_goals <= `monthly_savings`
2. Fuer jedes Sparziel: `monthly_contribution × Monate bis target_date >= target_amount - current_amount` (ohne Rendite) oder Warnung
3. Kein Sparziel mit `target_date` in der Vergangenheit

**C. Schulden-Konsistenz:**
1. Summe aller `monthly_payment` aus debts + Summe `monthly_contribution` aus savings_goals <= `monthly_income_net`
2. Hypothek `outstanding_amount` sollte bei Eigenheim-Sparziel plausibel sein

**D. Risikoprofil-Alignment:**
1. Wenn `risk_category = "conservative"` und Sparziele sehr aggressiv (z.B. Zeithorizont < 3 Jahre fuer grosse Betraege): Warnung
2. `investment_horizon_years` sollte konsistent mit `retirement_age - current_age` sein

**E. Lebensplan-Konsistenz:**
1. `retirement_age` >= `current_age`
2. Lebensziele-Zeithorizonte liegen in der Zukunft
3. Ziel-Prioritaeten sind eindeutig (keine doppelten Prioritaet-1-Ziele, ausser explizit)

**F. Versicherungs-Plausibilitaet:**
1. Jaehrliche Gesamtpraemien sollten nicht mehr als 15-20% des Jahreseinkommens betragen (Warnung)
2. Keine doppelten Policen des gleichen Typs beim gleichen Anbieter

**Regeldetails und Schwellenwerte:** Siehe `references/cross-dimension-rules.md`.

---

### Step 3 — Befunde klassifizieren

**Ziel:** Jeden Validierungsbefund als Warning oder Blocking klassifizieren.

**Klassifikationslogik:**

| Kategorie | Severity | Pipeline-Auswirkung | Beispiel |
|-----------|----------|---------------------|---------|
| Blocking | `blocking` | Pipeline pausiert, Nutzer-Rueckfrage | Sparraten uebersteigen verfuegbares Einkommen |
| Warning | `warning` | Pipeline fortsetzen, Warnung loggen | Sparziel knapp kalkuliert |
| Info | `info` | Nur loggen | Confidence nah am Schwellenwert |

**Blocking-Kriterien:**
- Mathematische Unmoglichkeit (z.B. Ausgaben > Einkommen)
- Widerspruch zwischen zwei expliziten Nutzer-Aussagen
- Kritische Plausibilitaetsverletzung (z.B. Alter < 0, Betrag negativ)

**Warning-Kriterien:**
- Knappe Kalkulation (z.B. Sparrate deckt Ziel nur knapp)
- Leichte Inkonsistenz zwischen Dimensionen
- Ungewoehnliche aber nicht unmoeglich Werte

---

### Step 4 — ValidationReport erstellen

**Ziel:** Strukturierten Validierungsbericht als JSON erzeugen.

**ValidationReport-Schema:**

```json
{
  "report_id": "vr-<uuid>",
  "created_at": "<ISO-8601>",
  "plan_id": "<wp-uuid>",
  "status": "passed|warnings|blocked",
  "findings": [
    {
      "finding_id": "f-001",
      "rule": "<Regelname>",
      "severity": "blocking|warning|info",
      "dimension_a": "<dimension>",
      "dimension_b": "<dimension|null>",
      "message_de": "<Verstaendliche Beschreibung auf Deutsch>",
      "details": {
        "expected": "...",
        "actual": "...",
        "difference": "..."
      },
      "affected_operations": ["op-001", "op-003"],
      "suggested_resolution": "<Loesungsvorschlag>"
    }
  ],
  "summary": {
    "total_findings": 0,
    "blocking_count": 0,
    "warning_count": 0,
    "info_count": 0,
    "status": "passed|warnings|blocked"
  }
}
```

**Regeln:**
1. `status: "passed"` wenn keine Findings oder nur Info.
2. `status: "warnings"` wenn Warnings aber keine Blockings.
3. `status: "blocked"` wenn mindestens ein Blocking-Finding.
4. Jedes Finding referenziert die betroffenen Operationen aus dem WritePlan.
5. `message_de` ist immer auf Deutsch und fuer den Nutzer verstaendlich formuliert.
6. `suggested_resolution` enthaelt einen konkreten Loesungsvorschlag.

**Output:** `ValidationReport JSON` zur Weitergabe an Orchestrator / `transactional-db-writer`.
