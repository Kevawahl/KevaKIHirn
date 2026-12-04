---
name: ablauf-als-skill
description: Macht aus einer Aufgabe, die der Nutzer gerade mit Claude erledigt hat oder regelmäßig erledigt, einen neuen wiederverwendbaren Skill zum Hochladen. Verwende diesen Skill, wenn der Nutzer sagt "mach daraus einen Skill", "so will ich das immer", "das mache ich jede Woche/jeden Monat", "merk dir diesen Ablauf", "nächstes Mal genauso", oder wenn er dieselbe Art Aufgabe zum zweiten Mal mit denselben Korrekturen erklärt.
---

# Ablauf als Skill festhalten

Ziel: Der Nutzer erklärt eine wiederkehrende Aufgabe nur einmal. Danach erledigt
Claude sie in jedem Chat in seiner Art – ohne erneute Erklärungen und Korrekturen.

## 1. Ablauf aus dem Chat herauslesen

Bevor du fragst, sammle aus dem bisherigen Gespräch:

- **Auslöser:** Wann kommt die Aufgabe vor, mit welchen Worten fragt der Nutzer?
- **Eingaben:** Welche Dateien, Daten, Quellen (z. B. Excel mit Spalten …, Gmail-Label …)?
- **Schritte:** Was wurde in welcher Reihenfolge gemacht?
- **Ergebnis:** Format, Länge, Aufbau, Dateityp, Tonfall.
- **Korrekturen:** Alles, was der Nutzer verbessert hat. Das ist der wertvollste
  Teil, denn genau das würde Claude sonst wieder falsch machen.

Zeig dem Nutzer diese Zusammenfassung in 5–10 Zeilen und frag nur nach echten
Lücken (höchstens 3 Fragen). Fehlt ein Beispiel für ein gutes Ergebnis, bitte
um eines – ein echtes Beispiel ist mehr wert als jede Beschreibung.

## 2. Skill schreiben

Ordnerstruktur:

```
<skill-name>/
├── SKILL.md
└── vorlagen/        (optional: Beispielergebnis, Textbausteine, Vorlage-Dateien)
```

`SKILL.md`:

```markdown
---
name: <kurz-mit-bindestrichen>
description: <Was der Skill tut> Verwende ihn, wenn <typische Formulierungen,
  Dateinamen, Situationen – auch indirekte>.
---

# <Titel>

## Wann
## Eingaben
## Ablauf
1. …
## Ergebnis
<genaues Format, ggf. Vorlage>
## Worauf achten
<die Korrekturen des Nutzers, jeweils mit kurzem Warum>
```

Hinweise:

- Die **description** entscheidet, ob der Skill später überhaupt benutzt wird.
  Nenne darin konkrete Auslöse-Wörter und Situationen, ruhig großzügig.
- Erkläre bei Regeln das *Warum*, statt nur IMMER/NIE zu schreiben. Dann wendet
  Claude sie auch in leicht anderen Fällen richtig an.
- Allgemein halten: nicht nur für genau diesen einen Fall, sondern für die ganze
  Art Aufgabe. Konkrete Werte (Daten, Namen) gehören in Beispiele, nicht in Regeln.
- Unter ca. 200 Zeilen bleiben. Lange Vorlagen in `vorlagen/` auslagern und in
  SKILL.md sagen, wann sie zu lesen sind.
- Keine Zugangsdaten in den Skill schreiben.

## 3. Testen und ausliefern

1. Wende den neuen Skill einmal auf die Aufgabe aus dem Chat an und prüfe, ob
   das Ergebnis dem entspricht, was der Nutzer am Ende wollte.
2. Packe den Ordner als ZIP (der Ordner selbst muss in der ZIP liegen):
   `cd <eltern-ordner> && zip -r <skill-name>.zip <skill-name>`
3. Gib die ZIP-Datei aus und erkläre in zwei Sätzen: claude.ai → Einstellungen →
   Fähigkeiten → Skills → Skill hochladen. Danach steht er in jedem Chat bereit.
4. Wenn sich später etwas ändert: denselben `name` behalten, neue ZIP hochladen
   und die alte Version ersetzen.

## In Claude Code (Repository KevaKIHirn)

Lege neue Skills unter `.claude/skills/<skill-name>/` ab, committe und pushe sie.
Zusätzlich die ZIP unter `zips/<skill-name>.zip` ablegen und mitcommitten, damit der
Nutzer sie auch in normalen claude.ai-Chats hochladen kann.
