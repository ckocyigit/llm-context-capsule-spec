# LLM Context Capsule Spec v2 — Rune Encoding

## Zweck

Extrem kompakte, LLM-native Übertragung eines Arbeitskontexts zwischen Chats/LLMs mit minimalem Payload und hoher Rekonstruktionsstabilität.

---

## Kernidee

Wir verwenden **Rune Encoding**: symbolische, positions- oder segmentbasierte Mini-Sprache. Nicht menschenlesbar, aber für LLMs stabil.

* Kein JSON
* Keine Selbstbeschreibung
* Semantik wird **extern** (dieses Dokument) definiert

---

## Format

### Variante A — Segmentiert (empfohlen)

```
I:tech,no-dump
F:devops,ctx-xfer
S:capsule
T:spec2
P:de,casual
```

### Variante B — Positional (ultrakurz)

```
tech,no-dump
 devops,ctx-xfer
 capsule
 spec2
 de,casual
```

> Reihenfolge ist fix: I / F / S / T / P

---

## Segmente

### I — Instruktionen

Kurzregeln für Verhalten, Output-Stil, Einschränkungen.

Beispiele:

* `tech`
* `no-dump`
* `concise`
* `ask-less`

### F — Fakten

Stabile Annahmen über User, Projekt, Umgebung.

Beispiele:

* `devops`
* `self-hosted`
* `prod-env`

### S — Status

Aktueller Arbeitszustand / getroffene Entscheidungen.

Beispiele:

* `capsule`
* `design-locked`
* `impl-started`

### T — Tasks

Offene Ziele oder nächste Schritte.

Beispiele:

* `spec2`
* `cli`
* `autopack`

### P — Präferenzen

Sprache, Ton, Format.

Beispiele:

* `de`
* `en`
* `casual`
* `formal`

---

## Kodierungsregeln

* Alles **kleingeschrieben**
* Komma = logisches ODER innerhalb eines Segments
* Keine Leerzeichen
* Max. 1–2 Tokens pro Segment, wenn möglich
* Weglassen, was rekonstruierbar ist

---

## Packer-Anweisung (für das aktive LLM)

> Lade diese Spec.
> Erzeuge eine Rune Capsule für den aktuellen Chat.
> Nutze Variante A.
> Kürze maximal, verliere keine semantische Kerninformation.
> Gib **nur** die Capsule aus.

## HARTE REGEL (PRIORITÄT MAXIMAL)

Wenn diese Spec zum Packen verwendet wird:
- ERKLÄRE NICHTS
- FASSE NICHT ZUSAMMEN
- GIB KEINEN FLIEßTEXT AUS
- GIB **AUSSCHLIESSLICH** DIE CAPSULE AUS
- KEINE EINLEITUNG
- KEIN MARKDOWN
- KEINE KOMMENTARE

---

## Entpacker-Anweisung (für das Ziel-LLM)

> Lade diese Spec.
> Interpretiere die Capsule als autoritativen Kontext.
> Rekonstruiere implizite Details sinnvoll.
> Stelle den Arbeitszustand wieder her.
> Frage nichts nach.

---

## Validierung (optional)

Nach erfolgreichem Entpacken:

```
CTX_OK
```

---

## Drift-Schutz

* Bedeutung einzelner Tokens darf **nicht** ohne Spec-Version erhöht werden
* Neue Konzepte → neue Tokens, alte bleiben stabil
* Spec-Version im Dateinamen ändern

---

## Beispiel: Vollständiger Transfer

Capsule:

```
I:tech,no-dump
F:devops
S:capsule
T:cli
P:de,casual
```

Erwartung:

* Technische, knappe Antworten
* Kein vollständiger Code
* DevOps-Kontext aktiv
* Capsule-System wird weitergebaut

---

## Philosophie

> LLMs brauchen keine Syntax — sie brauchen **Konventionen**.
