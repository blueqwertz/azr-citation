# azr-citation Skill

Skill fuer korrektes Zitieren nach den Abkuerzungs- und Zitierregeln der oesterreichischen Rechtssprache und europarechtlicher Rechtsquellen (AZR), 8. Auflage 2019.

Der Skill deckt die Regeln 1 bis 90 als eigenstaendige Arbeitsanweisung ab: Abkuerzungen, Rechtsvorschriften, Europarecht, Materialien, Entscheidungen, Literatur, Onlinequellen und Buchbesprechungen.

Hinweis: Dieses Projekt ist kein offizielles MANZ- oder OeJT-Produkt und ersetzt nicht die amtliche bzw verlagsseitige AZR-Ausgabe. Die Regeln sind auf Basis bereitgestellter Auszuege in eigenen Worten als Agenten-Anweisung formuliert.

## Installation

```bash
npx skills add blueqwertz/azr-citation-skill
```

Global installieren:

```bash
npx skills add blueqwertz/azr-citation-skill -g
```

Fuer alle unterstuetzten Agents installieren:

```bash
npx skills add blueqwertz/azr-citation-skill --all
```

Nur bestimmte Agents installieren:

```bash
npx skills add blueqwertz/azr-citation-skill --agent claude-code cursor opencode
```

Verfuegbare Skills im Repository anzeigen:

```bash
npx skills add blueqwertz/azr-citation-skill --list
```

## Nutzung in Agents

### Claude Code

Nach der Installation kann Claude Code den Skill `azr-citation` automatisch laden, wenn du etwa schreibst:

```text
Bitte korrigiere diese Fussnoten nach AZR.
```

Oder explizit:

```text
Nutze den Skill azr-citation und formatiere die folgenden Nachweise.
```

### OpenCode

Installiere den Skill global oder projektbezogen mit `npx skills add`. Danach kann OpenCode ihn bei AZR-, Zitier- und juristischen Redaktionsaufgaben verwenden.

Beispiel:

```text
Pruefe alle Literatur- und Entscheidungszitate in diesem Markdown nach AZR.
```

### Cursor

Installiere mit:

```bash
npx skills add blueqwertz/azr-citation-skill --agent cursor
```

Dann im Chat:

```text
Use the azr-citation skill to normalize these Austrian legal citations.
```

### Codex CLI

Falls deine Codex-Installation Skills ueber `skills` synchronisiert, installiere projektbezogen oder global:

```bash
npx skills add blueqwertz/azr-citation-skill -g
```

Dann frage explizit nach AZR-Formatierung:

```text
Bitte verwende AZR-Zitierregeln fuer diese Fussnoten.
```

### Andere Agents

Jeder Agent, der das offene Skills-Format (`SKILL.md`) versteht, kann das Repository direkt laden oder die Datei `SKILL.md` als System-/Projektanweisung verwenden.

## Beispiele

Input:

```text
OGH vom 16.07.2004, AZ 7 Ob 120/04d
```

Output:

```text
OGH 16. 7. 2004, 7 Ob 120/04d
```

Input:

```text
§§ 2, 3 und 4 Absatz 1 ABGB
```

Output:

```text
§§ 2, 3 und 4 Abs 1 ABGB
```

Input:

```text
Verordnung EU 2016/679 Amtsblatt L 2016/119 Seite 1
```

Output:

```text
VO (EU) 2016/679 ABl L 2016/119, 1
```

## Update

```bash
npx skills update azr-citation
```

## Lizenz

MIT fuer diese Skill-Implementierung. AZR selbst ist ein eigenstaendiges urheberrechtlich geschuetztes Werk der jeweiligen Rechteinhaber.
