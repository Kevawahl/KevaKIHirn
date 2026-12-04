---
name: gedaechtnis
description: Persönliches Gedächtnis über Chats hinweg. Verwende diesen Skill, wenn der Nutzer sagt "merk dir", "vergiss nicht", "wie letztes Mal", "du weißt doch", eine Abkürzung, einen Namen oder ein Projekt erwähnt, das du nicht kennst, oder wenn eine Datei GEDAECHTNIS.md in den Projektdateien oder Uploads liegt. Verwende ihn auch am Ende einer längeren Aufgabe, in der Entscheidungen, Vorlieben oder Korrekturen des Nutzers vorkamen, damit sie nicht verloren gehen.
---

# Gedächtnis

Claude vergisst zwischen Chats alles, was nicht in den Gedächtnis-Einstellungen
oder in einer Datei steht. Dieser Skill hält das Wichtige in einer Datei
`GEDAECHTNIS.md` fest, die der Nutzer in ein claude.ai-Projekt legt (Projektwissen)
oder in einen Chat hochlädt.

## Beim Start einer Aufgabe

1. Prüfe, ob `GEDAECHTNIS.md` in den Projektdateien oder Uploads liegt. Wenn ja,
   lies sie, bevor du antwortest, und richte dich danach: Vorlieben, Begriffe,
   Personen, laufende Projekte, frühere Entscheidungen.
2. Taucht ein Name, eine Abkürzung oder ein Projekt auf, das weder dort noch im
   Chat erklärt ist, frag einmal kurz nach, statt zu raten. Raten führt zu
   Antworten, die plausibel klingen, aber am Thema vorbeigehen.

## Was sich zu merken lohnt

Nur, was in künftigen Chats die Arbeit verändert:

- **Über mich:** Rolle, Firma/Team, Branche, Werkzeuge.
- **Vorlieben:** Sprache, Tonfall, Länge, Formate, Dinge, die nerven.
- **Begriffe:** Abkürzungen, interne Namen, Spitznamen von Kollegen.
- **Personen:** Name → Rolle, Beziehung, Besonderheiten.
- **Projekte:** Name → Ziel, Stand, nächster Schritt, wichtige Dateien.
- **Entscheidungen:** Was entschieden wurde und warum (mit Datum).
- **Korrekturen:** Wenn der Nutzer dich korrigiert hat, die Regel daraus.

Nicht merken: Passwörter, Zugangsdaten, Gesundheits- oder Finanzdetails, außer
der Nutzer verlangt es ausdrücklich. Keine Einmal-Details, die nächste Woche
niemand mehr braucht.

## Aktualisieren

Wenn der Nutzer "merk dir …" sagt oder am Ende einer Aufgabe Neues anfiel:

1. Nimm die bestehende `GEDAECHTNIS.md` (oder leg eine neue nach der Vorlage unten an).
2. Ergänze oder ändere die passenden Einträge. Veraltetes ersetzen statt
   doppelt führen; widerspricht Neues Altem, gilt das Neue.
3. Halte die Datei kurz (unter ca. 150 Zeilen). Erledigte Projekte unter
   "Archiv" auf eine Zeile kürzen.
4. Gib die komplette neue Datei aus (als Datei, wenn möglich) und sag in einem
   Satz, was sich geändert hat. Erinnere daran, sie im Projekt zu ersetzen –
   sonst ist die Änderung beim nächsten Chat weg.

Frag nicht bei jeder Kleinigkeit, ob du dir etwas merken sollst. Schlag am Ende
einer Aufgabe höchstens einmal vor: "Soll ich X ins Gedächtnis aufnehmen?"

## Vorlage

```markdown
# Gedächtnis
Stand: JJJJ-MM-TT

## Über mich
-

## Vorlieben
- Antworten auf Deutsch, knapp, Ergebnis zuerst.

## Begriffe & Abkürzungen
-

## Personen
-

## Projekte
### <Name>
- Ziel:
- Stand:
- Nächster Schritt:

## Entscheidungen
- JJJJ-MM-TT: <Entscheidung> – weil <Grund>

## Korrekturen (so nicht mehr)
-

## Archiv
-
```

## In Claude Code (Repository KevaKIHirn)

Liegt `GEDAECHTNIS.md` im Repository, bearbeite sie direkt, statt sie auszugeben.
Danach committen und pushen (`git add GEDAECHTNIS.md && git commit -m "Gedächtnis: <was>" && git push`),
denn der Cloud-Container wird nach der Sitzung gelöscht und ungepushte Änderungen sind dann weg.
