# Cross-Dimension Validierungsregeln — Referenz

---

## 1. Budget-Regeln

### R-B01: Budget-Balance
- **Regel:** `monthly_income_net - monthly_expenses = monthly_savings` (Toleranz ±5%)
- **Severity:** Blocking (bei Abweichung >20%), Warning (bei 5-20%)
- **Nachricht:** "Dein Budget stimmt nicht: Einkommen (CHF X) minus Ausgaben (CHF Y) ergibt CHF Z, aber dein Sparbetrag ist CHF W."

### R-B02: Sparquoten-Konsistenz
- **Regel:** `savings_rate_pct ≈ monthly_savings / monthly_income_net × 100`
- **Severity:** Warning
- **Nachricht:** "Deine Sparquote (X%) passt nicht zu deinem Sparbetrag (CHF Y bei Einkommen CHF Z)."

### R-B03: Ausgaben-Kategorien-Summe
- **Regel:** Summe aller `expense_categories.amount` ≈ `monthly_expenses` (Toleranz ±10%)
- **Severity:** Info
- **Nachricht:** "Die Summe deiner Ausgabenkategorien weicht von deinen Gesamtausgaben ab."

### R-B04: Plausible Einkommensspanne
- **Regel:** `monthly_income_net` zwischen CHF 2'000 und CHF 100'000
- **Severity:** Warning (ausserhalb), Info (Grenzbereich)
- **Nachricht:** "Dein Nettoeinkommen von CHF X liegt ausserhalb des ueblichen Bereichs."

---

## 2. Sparziel-Regeln

### R-S01: Sparraten-Deckung
- **Regel:** Summe aller `savings_goals.monthly_contribution` <= `budget.monthly_savings`
- **Severity:** Blocking (Ueberschreitung >10%), Warning (0-10%)
- **Nachricht:** "Deine geplanten Sparraten (CHF X/Monat) uebersteigen dein verfuegbares Spargeld (CHF Y/Monat)."

### R-S02: Ziel-Erreichbarkeit
- **Regel:** `monthly_contribution × months_remaining >= target_amount - current_amount`
- **Severity:** Warning
- **Nachricht:** "Bei CHF X/Monat erreichst du dein Ziel 'Y' bis Z nicht. Es fehlen ca. CHF W."

### R-S03: Vergangenes Zieldatum
- **Regel:** `target_date > heute`
- **Severity:** Warning
- **Nachricht:** "Das Zieldatum fuer 'X' liegt in der Vergangenheit."

### R-S04: Doppelte Sparziele
- **Regel:** Keine zwei Sparziele mit identischem Namen
- **Severity:** Blocking
- **Nachricht:** "Es gibt bereits ein Sparziel mit dem Namen 'X'."

---

## 3. Schulden-Regeln

### R-D01: Gesamtbelastung
- **Regel:** Summe `debts.monthly_payment` + Summe `savings_goals.monthly_contribution` <= `monthly_income_net × 0.9`
- **Severity:** Blocking (>100% Einkommen), Warning (>90%)
- **Nachricht:** "Deine monatlichen Verpflichtungen (Schulden + Sparziele) uebersteigen X% deines Einkommens."

### R-D02: Hypothek-Tragbarkeit
- **Regel:** Hypothek-Kosten (Zins + Amortisation + Nebenkosten) <= 33% des Bruttoeinkommens (Schweizer Standard)
- **Severity:** Warning
- **Nachricht:** "Deine Hypothekarbelastung liegt ueber der Schweizer Tragbarkeitsgrenze von 33%."

### R-D03: Negative Restschuld
- **Regel:** `outstanding_amount >= 0`
- **Severity:** Blocking
- **Nachricht:** "Die Restschuld fuer 'X' ist negativ — Datenfehler."

---

## 4. Risikoprofil-Regeln

### R-R01: Horizon-Alignment
- **Regel:** `investment_horizon_years` ≈ `retirement_age - current_age` (Toleranz ±5 Jahre)
- **Severity:** Warning
- **Nachricht:** "Dein Anlagehorizont (X Jahre) weicht stark von deinem Zeithorizont bis zur Pension (Y Jahre) ab."

### R-R02: Risiko-Sparziel-Alignment
- **Regel:** Wenn `risk_category = "conservative"` und Sparziel mit Zeithorizont < 3 Jahre und grossem Betrag vorhanden: OK. Wenn `risk_category = "aggressive"` und nur kurzfristige Ziele: Warnung.
- **Severity:** Info
- **Nachricht:** "Dein Risikoprofil (X) passt moeglicherweise nicht zu deinem Zeithorizont fuer Sparziel 'Y'."

### R-R03: Score-Bereich
- **Regel:** `willingness_score` und `capacity_score` zwischen 0 und 100
- **Severity:** Blocking (ausserhalb)
- **Nachricht:** "Risikoprofil-Score ausserhalb des gueltigen Bereichs (0-100)."

---

## 5. Lebensplan-Regeln

### R-L01: Alter-Plausibilitaet
- **Regel:** `current_age` zwischen 16 und 100, `retirement_age > current_age`
- **Severity:** Blocking
- **Nachricht:** "Alter oder Pensionierungsalter ausserhalb des plausiblen Bereichs."

### R-L02: Ziele in der Zukunft
- **Regel:** Alle `goals.target_year > aktuelles Jahr`
- **Severity:** Warning
- **Nachricht:** "Das Lebensziel 'X' hat ein Zieljahr in der Vergangenheit."

### R-L03: Prioritaeten-Eindeutigkeit
- **Regel:** Maximal 2 Ziele mit Prioritaet 1
- **Severity:** Info
- **Nachricht:** "Du hast X Ziele mit hoechster Prioritaet — moeglicherweise schwierig gleichzeitig zu verfolgen."

---

## 6. Versicherungs-Regeln

### R-I01: Praemien-Anteil
- **Regel:** Summe jaehrliche Praemien <= `monthly_income_net × 12 × 0.20`
- **Severity:** Warning (>15%), Info (>10%)
- **Nachricht:** "Deine Versicherungspraemien machen X% deines Jahreseinkommens aus."

### R-I02: Doppeldeckung
- **Regel:** Keine zwei Policen mit identischem `type` + `provider`
- **Severity:** Warning
- **Nachricht:** "Moeglich Doppeldeckung: Zwei X-Policen bei Y."

### R-I03: Kritische Luecken
- **Regel:** Wenn `identified_gaps` mit `severity: "critical"` vorhanden: Warnung ausgeben
- **Severity:** Info (nur Hinweis, da Luecke bereits dokumentiert)
- **Nachricht:** "Kritische Versicherungsluecke erkannt: X."

---

## 7. Cross-Dimension-Regeln

### R-X01: Sparziele vs. Lebensziele
- **Regel:** Jedes Lebensziel mit `estimated_cost > 0` sollte ein korrespondierendes Sparziel haben
- **Severity:** Info
- **Nachricht:** "Fuer dein Lebensziel 'X' gibt es noch kein Sparziel."

### R-X02: Notgroschen-Prioritaet
- **Regel:** Wenn kein Sparziel mit `category: "emergency"` und `debts` vorhanden: Warnung
- **Severity:** Warning
- **Nachricht:** "Du hast Schulden, aber keinen Notgroschen als Sparziel — Empfehlung: Notgroschen priorisieren."

### R-X03: Gesamtbild-Plausibilitaet
- **Regel:** Summe aller Verpflichtungen (Schulden + Sparziele + Versicherungen + Ausgaben) <= Einkommen
- **Severity:** Blocking
- **Nachricht:** "Deine gesamten monatlichen Verpflichtungen uebersteigen dein Einkommen."
