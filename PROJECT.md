# Projekt: 2. Semester

> Hermes-Projekt (projects.db `2-semester`) · Root: `~/Projekte/2-semester`
> Charter-Stand: 16.12.2026

## Zweck
Lern- & Uni-System (Gruppe G6): Lernpläne pro Fach/Woche, Materialien, Lern-Podcasts,
Probeklausuren — pipeline-artig aus einem Hub betrieben.

## Struktur
- `plan/` — Lernpläne (A8 output; kanonisch)
- `materialien/` — Arbeitsblätter, Docs, Quellen (Auszug via A2/Paperless)
- `pruefungen/` — Probeklausuren + Auswertungen (A11)
- `inbox/` `aktiv/` `archiv/` — Arbeitsfluss

## Agenten & Schnittstellen
- **A8 Nexus/Planer** (`uni-planer`) — DER Hub: einziger, der Lernpläne schreibt
- **A9 Lehrkraft** (`uni-lehrkraft`) — Unterricht entlang des Plans
- **A10 Podcasts** (`uni-podcast`) — Lern-Podcasts aus dem Plan
- **A11 Prüfer** (`uni-pruefer`) — Probeklausuren + Auswertung
- **Gruppenraum „Lernen"** (Lead: A8) — Multi-Agent-Arbeit; Push-Ergebnisse → Telegram (Thema 📚 Lernen, noch neu zu eröffnen)
- **Read-Contract:** Dokumente aus Paperless nur über A2 (verw-paperless)
- Bens Prompt-System für G6: liegt bereit (Übergabe, wenn so weit) → dann hier einarbeiten

## Arbeitsweise
1. A8 schreibt/wartet `plan/` (einziger Schreibzugriff auf Pläne)
2. A9/A10/A11 konsumieren den Plan, arbeiten in `aktiv/`, Ergebnis → Task-Result + Raum/Telegram
3. Material-Einlagerung läuft über A2 (Nexus schreibt keine Ablage)
