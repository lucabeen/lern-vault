# Material-Index — 2. Semester (WiSe 2026/27)

> **A8 Nexus/Planer** · Stand: 16.12.2026 · Karte `t_55cba76a`
> **Zugriff (Read-Contract über A2/Robin):** Paperless-Such-Webhook
> `POST http://192.168.178.43:5678/webhook/paperless-search` · Body
> `{"query":"…","limit":n}` · Header `X-Paperless-Secret` (Wert in
> `~/.hermes/.env`, Variable `PAPERLESS_WEBHOOK_SECRET`).
> Probe-Skript: `~/.hermes/profiles/uni-planer/cache/scratch/pl_search.py <query> [limit]`.
> **Nur-Lesen-Regel:** Volltexte/Abruf/Dock-Pflege laufen über A2 (verw-paperless);
> Nexus liest. Webhook-Lieferung = Treffer + 400-Zeichen-Exzerpt; Voll-PDF bei
> Bedarf via A2 anfordern.
> **Doc-ID** = Paperless-Dokument-ID (Tantivy-Volltextindex, OCR deu+eng).

---

## 1. Ernährung (Prüfungsleistung: Praxisbericht)

- **Doc 243** — `01_Lernplan: Ben / 2.Semester / Ernährung` (19.11.2026, 21.699 Z.) · **Lernplan, 6 Einheiten** · Einheit 1 = Prüfungsorganisation/Formalia.
- **Doc 237** — `00_MasterIndex: Ben / 2.Semester / Ernährung` (19.11.2026, 20.061 Z.) · **Master-Index + Quellenliste** des Moduls.
- **Doc 392** — `Hinweise_Praxisbericht_Ernaehrung_WiSe2026_2027` (Doz. Tanja Nething, Stand 18.11.2026, 9.397 Z.) · **Prüfungsleitfaden** (Anforderungen, Ziel, Formalia).
- **Doc 376** — `Baukasten-System Praxisbericht Ernährung` (19.11.2026, 8.902 Z.) · **Planungshilfe** Ernährungsintervention (WiSe 26/27).
- **Doc 542** — `Exkurs - Zitation` (Prof. Kistler, 19.11.2026, 9.805 Z.) · **Zitierstandard** (K.o.- relevant).
- **Doc 488** — `Wartha_2016_Entwicklung einer settingspezifischen Intervention (Intervention Mapping)` (18.03.2026, 42.123 Z.) · **Methodik-Quelle** für Interventionsdesign.
- **Doc 296** — `Modul-Ernährung` (20.02.2026, 6.506 Z.) · Modulbeschreibung (Stundenumfang, Dozentin Kistler).

## 2. Wissenschaftliches Arbeiten & Technische Umsetzung

- **Doc 250** — `01_Lernplan: Ben / 2.Semester / Wissenschaftliches Arbeiten` (30.10.2026, 25.120 Z.) · **Lernplan, 10 Einheiten** · Einheit 1 = Wissenschaftsbegriff/Erkenntnisgewinnung/Gütekriterien.
- **Doc 205** — `00_MASTER_INDEX: Ben / 2.Semester / WissA & Technische Umsetzung` (30.10.2026, 9.225 Z.) · **Master-Index**.
- **Doc 775** — `Wissenschaftliches Arbeiten_BGMPt DLS_BSAt …_Konrad` (01.09.2026, 77.887 Z.) · **Orientierungsskript** (Prof. Konrad; SoSe26–WiSe26/27) — Kernlektüre.
- **Doc 413** — `Zusatz Inhaltsverzeichnis_Wissenschaftliches Arbeiten` (30.10.2026, 6.751 Z.) · Struktur der Seminararbeit (Verzeichnisse etc.).
- **Doc 612** — `Hinweise_Organisation_Hausarbeiterstellung` (Möltner/Vollmers, 03.03.2026, 22.936 Z.) · Ablauf Hausarbeit/Akademisches Mentoring.
- **Doc 404** — `Vorlage_Hausarbeit_Literatur-Review` (07.08.2026, 18.762 Z.) · **LaTeX/Word-Vorlage** Literatur-Review.

## 3. Medizin Pädagogik und ihre Didaktik

- **Doc 227** — `01_Lernplan: Ben / 2.Semester / Medizin Pädagogik und ihre Didaktik` (30.10.2026, 15.851 Z.) · **Lernplan, 6 Einheiten** · Einheit 1 = Prüfungsanforderungen & Lehrkonzepterstellung.
- **Doc 240** — `00_MASTER_INDEX: …/ Medizin Pädagogik und ihre Didaktik` (30.10.2026, 19.079 Z.) · **Master-Index**.
- **Doc 721** — `FOM-Medizinpaedagogik-Infomaterial` (21.01.2026, 58.772 Z.) · Studiengang-Infomaterial (Anforderungen, Aufbau).
- **Doc 301** — `Modul-Andragogik` (20.02.2026, 5.856 Z.) · Modulbeschreibung (Didaktik-Teilgebiet; Doz. Killersreiter).
- **Doc 326** — `Projektarbeit: Kita vs. Senioren-Internat` (19.03.2026, 65.047 Z.) · Conceptsample: theoriegeleitete Vergleichsanalyse (Bewegungsförderung).
- **Doc 269** — `Manueller KI Lernsystem Setup Guide` (16.10.2026) · **System-Referenz** (Lernzyklus, Rekonstruktion: `~/.hermes/LERNSYSTEM_PROMPTS.md`).

## 4. Pädagogische Anthropologie

- **Doc 199** — `01_Lernplan: Ben / 2.Semester / Pädagogische Anthroposophie` (01.09.2026, 10.844 Z.) · **Lernplan, 5 Einheiten** (Titel-Tippfehler im Doc) · Einheit 1 = Grundlagen der Päd. Anthropologie.
- **Doc 128** — `00_MASTER_INDEX: Ben / 2.Semester / Pädagogische Anthropologie` (01.09.2026, 4.718 Z.) · **Master-Index**.
- **Doc 771** — `Pädagogische Anthropologie Skript WS 2026/2027` (Behler, 01.09.2026, **365.613 Z. — größter Einzeltext**) · **Hauptskript**.
- **Doc 407** — `Einladungen Malik Übung` (Behler, 30.10.2026, 12.159 Z.) · **Übung** (SoSe25-Variante) — Prüfungsanker.
- **Doc 397** — `Reflexion eigenes Menschenbild Übung` (Behler, 30.10.2026, 5.139 Z.) · **Übung** „Spiegelbilder des Menschseins".
- **Docs 331, 334, 341** — `Klausur 01–03 TPT Päd Anthropologie` (30.10.2026) · **Klausur-Trainingsätze**.
- **Docs 344, 369** — `01/02 Päd. Anthropologie Beispielfragen Klausur` · **Beispielfragen** → Brennstoff für A11 (Prüfer).

## 5. Medizin Basics (VMBuG)

- **Doc 261** — `01_Lernplan: Ben / 2.Semester / Medizin Basics` (13.11.2026, 35.231 Z.) · **Lernplan, 12 Einheiten** · Einheit 1 = WissA, Demografie & epidemiologische Transition.
- **Doc 181** — `00_Master_Index: Ben / 2.Semester / Medizin Basics` (13.11.2026, 14.123 Z.) · **Master-Index**.
- **Doc 770** — `VMBuG DLS 01` (04.09.2026, 23.116 Z.) · **Einführungsveranstaltung** (Lehrelement 1/4).
- **Doc 676** — `Lernskript_1_Sitzung` (10.04.2026, 32.727 Z.) · LE 1.2 Geschichte der Medizin (theurgisches → ontologisches Konzept).
- **Docs 729, 730** — `Geschichte_und_Ethik der Public Health … Sitzung 4 Teil 2` (30./31.03.2026, je 31.102 Z.) · Ethik/Geschichte in der Public Health (Lehrelement 2/6).

## 6. Querschnitt / System-Dokumente

- **Doc 525** — `Immatrikulationsbescheinigung_Wintersemester_2026` (24.07.2026) · Matrikel 877292, Studienort DLS, 2026 WS.
- **Doc 524** — `Immatrikulationsbescheinigung_Sommersemester_2026` (20.02.2026) · 2026 SS.
- **Docs 690, 381** — `Leitfaden Durchführung Online-Klausuren_202508` / `Checkliste Online-Klausuren_202408` · **Prüfungsablauf-Regelwerk** (A11-relevant).
- **Doc 210** — `Prompt Übersicht` (05.01.2026, 7.948 Z.) · alte Nexus-Prompt-Fassung (V2 Librarian) — Historie.
- **Doc 218** — `Nexus neu` (13.03.2026, 10.797 Z.) · Nexus-Prompt-Historie.

## 7. Nebengebiete & Tandem (Referenz, noch nicht semester-aktiv)

- **Sport-Achse:** Docs 226 (Sportwissenschaften, 8 E), 188 (Physiotherapie), 230 (FitnessTrainer B-Lizenz), 222 (Ernährungsmanagement), 221 (SquadUniversity) · Pläne Apr–Jun 2026.
- **Zu-Hause:** Docs 219/228 (Angewandte Mathematik), 183 (Mikrobiom), 224 (Ernährungsberater B-Lizenz), 110 (Marx & Engels), 163 (Wie man lernt).
- **TandemCare:** Docs 254 (Lernplan 9 E), 58 (Master-Index), 220 (Gesundheitssport-Plan), 297 (Wissenschaftliche Ausarbeitung), 328 (Deep Research).
- **Sofia-Tandem (Ownership offen):** Docs 768 (PM Orientierungsskript WS26, 08.12.2026), 788 (PM Lernzettel+Aufgaben), 731 (PM Zusammenfassung), 304 (Modul-PM-1), 351/348 (Übungsaufgaben Stakeholder/Schätzmethoden), 607 (Angew. Themen DiffPsy: Anforderungen+Termine 8.9.26), 776/680 (BWPt DiffPsy SoSe26 Skript), 299 (Modul DuS), 253/249 (Sofia 1.Semester-Pläne), 251 (Sofia 2.Semester DuS „(Ben)").
- **1. Semester (Archiv/Tabula-Rasa-Rohmaterial):** Docs 212 (Gesundheitspsychologie-Plan), 606/666/645/620/591/635/656 (GP-Termine 1–9), 127 (GP-Theory-Überblick), 426 (GP Klausur-Zusammenfassung), 232/203 (MedBasics 1.Semester), 159 (Gesundheitssport), 190 (Zeit-und Selbstmanagement), 544 (Sofia-Abgabe ZSM).

## 8. Volltexte-Bestand (lokal, via A2-Zapf-Batch)

- **Zapf-Liste:** `materialien/zapfliste_a2_batch.md` (Batch-Spec + Auffrischung
  1.1; Abgriff via `paperless_all_20261215.json`, content-Feld).
- **Landung:** `materialien/volltexte/<doc-id>_<kurztitel>.md` — Meta-Kopf je
  Datei (Doc-ID, Titel, Seiten, Abrufdatum, Quelle).
- **Batch 1 (Woche 01, 21 Titel, alle gelandet):** 5× `01_Lernplan` (243 Ernährung,
  250 WissA, 227 MedPäd, 199 Anthropologie, 261 MedBasics) · 5× `00_MasterIndex`
  (237, 205, 240, 128, 181) · Block-Materialien (392 + 542 + 376 Ernährung,
  775 + 413 WissA, 721 + 301 MedPäd, 771 + 407 Anthropologie, 770 + 676 MedBasics).
- **Batch 2 (Anthropologie-Prüfungsmaterial, 8 Titel, alle gelandet):** 331, 334,
  341 (Klausur-Trainingsätze) · 344, 369 (Beispielfragen) · 690, 381 (Online-
  Klausuren-Regelwerk) · 397 (Übung Menschenbild).
- **Status 17.12. 08:30 (Re-Lauf `t_fcd53933`):** 29 Files, Volltext + Meta-Kopf,
  Escapes dekodiert (einziger Fund war der alte 542-Stumpf → `.bak-stumpf-931B`) ·
  392/542 voll · 771 als Gesamtskript (375k) · Kalibrierung 531/429 bleibt offen.
- **Listen-Reparatur (A8, 17.12.):** der vorherige Status-Block (Robin-Re-Lauf)
  nannte 21 Docs — acht gelandete Files fehlten in der Liste (128, 199, 205, 227,
  240, 250, 376, 775), und der Markdown-Block war zu einer Zeile zusammengefallen.
  Dateibestand war vollständig; Liste + Format nachgezogen.
- **Nächster Schritt:** Re-Verbatim-Lauf A9 (Unit + Klausur, `reverbatim_check.md`)
  fällig vor 21.12.

## 9. Einheit-Arbeitsblätter (A9/Lehrkraft)

- **`materialien/einheit_01/`** — Ernährung, Einheit 1/6 (Prüfungsorganisation,
  Formalia & Wiss. Standards; Block Mo 21.12.2026): `00_einheit_01.md` (Leit-Struktur,
  Checklisten-IDs 1.1–3.5, DoD-Hürden), `input_text.md` (Texte 1–8, Docs 392/542/376/243),
  `arbeitsblatt_01.md` + `.docx` + `.pdf` (8 Übungen A–H), `loesungen.md` (Quellenanker je
  Lösung). Gebaut 17.12.2026, Karte `t_af2c1168` (A9 → A8-Plan-Verbrauchertest).
- **`materialien/karten/2026-12-21_ernaehrung_einheit-1.csv`** — Karten-Seed Einheit 1
  (17 Karten, Semikolon-Format; wird in der Live-Session um Fehler-Karten erweitert).
- **Hinweis A2/A8 (Stand 17.12., aktualisiert):** Re-Verbatim-Scope = **Unit +
  Klausur-Anker in einem Lauf** (`reverbatim_check.md`, Urteilsleiste deckt /
  gestutzt / korrigiert) — alle Texte gelandet (§8, 08:30), Lauf fällig vor 21.12.

## Pflege-Regeln

- **Neues Material** (Abgaben, Skripte, Klausuren) → hier eintragen: Doc-ID,
  Titel, Fach, Zweck, Stand-Datum. Ablage-Physik (Paperless-Write) bleibt bei A2.
- **Doc-IDs sind stabil** (Paperless-PK); Titel können sich ändern → bei
  Zweifeln per Webhook `query=<Titel-Fragment>` verifizieren.
- Diese Datei wächst pro Woche (A8-Wochenreview); Volltext-Bestandteile
  (365k-Zeichen-Skripte etc.) bleiben in Paperless, hier nur Referenz.