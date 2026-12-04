---
title: regexp:replace()
slug: Web/XML/EXSLT/Reference/regexp/replace
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`regexp:replace()` ersetzt die Teile einer Zeichenfolge, die einem angegebenen regulären Ausdruck entsprechen, durch den Inhalt einer anderen Zeichenfolge.

## Syntax

```plain
regexp:replace(originalString, regExpString, flagsString, replaceString)
```

### Parameter

- `originalString`
  - : Die Zeichenfolge, in der eine Suchen-und-Ersetzen-Operation durchgeführt wird.
- `regExpString`
  - : Der reguläre Ausdruck im JavaScript-Stil, der ausgewertet wird.
- `flagsString`
  - : Die Zeichenfolge mit den Flags.
- `replaceString`
  - : Die Zeichenfolge, durch die die übereinstimmenden Teilzeichenfolgen ersetzt werden.

Die Flags sind:

- `g` - Globales Ersetzen
  - : Wenn dieses Flag angegeben ist, werden alle Vorkommen des regulären Ausdrucks in `originalString` ersetzt. Andernfalls wird nur das erste Vorkommen ersetzt.
- `i` - Groß- und Kleinschreibung ignorieren
  - : Wenn dieses Flag angegeben ist, wird bei der Suche nicht zwischen Groß- und Kleinschreibung unterschieden.

### Rückgabewert

Die überarbeitete Version der Zeichenfolge.

## Spezifikationen

[EXSLT - REGEXP:REPLACE](https://exslt.github.io/regexp/functions/replace/index.html)
