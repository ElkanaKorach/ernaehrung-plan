---
name: ernaehrung-plan
description: "Ernährungs- und Gewichts-Management. Verfolgt Gewicht, berechnet BMI/Kalorienbedarf, erstellt Ernährungspläne. Nutze für Fragen zu Ernährung, Gewichtsanalyse oder Essenspläne."
---

# Ernährungs-Plan Skill

## Gewichtsanalyse

### BMI berechnen

```
BMI = Gewicht (kg) / Größe (m)²
```

| BMI | Kategorie |
|-----|-----------|
| < 18.5 | Untergewicht |
| 18.5 - 24.9 | Normalgewicht |
| 25 - 29.9 | Übergewicht |
| ≥ 30 | Adipositas |

### Kalorienbedarf (Grundumsatz)

**Harris-Benedict Formel:**

```
Männer: 88,362 + (13,397 × Gewicht) + (4,799 × Größe) - (5,677 × Alter)
Frauen: 447,593 + (9,247 × Gewicht) + (3,098 × Größe) - (4,330 × Alter)
```

**PAL-Faktor (Aktivität):**

| Aktivität | Faktor |
|----------|--------|
| Bettlägerig | 1,2 |
| Sitzend | 1,4-1,5 |
| Leicht aktiv | 1,6-1,7 |
| Moderat aktiv | 1,8-1,9 |
| Sehr aktiv | 2,0-2,4 |

## Ernährungsplan

### Makronährstoffe (Balanced)

| Mahlzeit | Kalorien | Protein | KH | Fett |
|----------|---------|---------|-----|-----|
| Frühstück | 25% | 30g | 45g | 15g |
| Mittag | 35% | 40g | 60g | 20g |
| Abend | 25% | 30g | 40g | 15g |
| Snacks | 15% | 15g | 25g | 10g |

### Lebensmittel-Beispiele

**Protein:** Fleisch, Fisch, Eier, Hülsenfrüchte, Tofu
**KH:** Vollkornprodukte, Kartoffeln, Obst, Gemüse
**Fette:** Nüsse, Olivenöl, Avocado

## Daten-Speicherung

Speichere Gewichtsdaten in `~/.openclaw/data/gewicht.json`:

```json
{
  "profil": {
    "gewicht": 85,
    "groesse_cm": 180,
    "alter": 35,
    "geschlecht": "m",
    "aktivitaet": "moderat"
  },
  "geschichte": [
    {"datum": "2026-04-27", "gewicht": 85}
  ]
}
```

## Workflow

1.frage nach: Gewicht, Größe, Alter, Geschlecht, Aktivitätslevel
2.berechne BMI, Kalorienbedarf
3.erstelle Vorschlag für Ernährung
4.speichere Daten

## Befehle

- `/ernaehrung analyse` - Komplette Analyse
- `/ernaehrung plan` - Ernährungsplan erstellen
- `/ernaehrung track <gewicht>` - Gewicht eintragen