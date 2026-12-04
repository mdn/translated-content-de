---
title: regexp:test()
slug: Web/XML/EXSLT/Reference/regexp/test
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`regexp:test()` prüft, ob eine Zeichenfolge mit einem angegebenen regulären Ausdruck übereinstimmt.

## Syntax

```plain
regexp:test(testString, regExpString[, flagsString])
```

### Parameter

- `testString`
  - : Die zu prüfende Zeichenfolge.
- `regExpString`
  - : Der auszuwertende reguläre Ausdruck im JavaScript-Stil.
- `flagsString` {{optional_inline}}
  - : Eine optionale Zeichenfolge mit Flags.

Die Flags sind:

- `g`
  - : Globale Übereinstimmung. Hat für diese Funktion keine Auswirkung; das Flag ist aus Gründen der Konsistenz mit anderen regexp-Funktionen zulässig.
- `i`
  - : Übereinstimmung ohne Berücksichtigung der Groß- und Kleinschreibung. Wenn dieses Flag angegeben ist, wird die Übereinstimmung ohne Berücksichtigung der Groß- und Kleinschreibung geprüft.

### Rückgabewert

`true`, wenn der angegebene reguläre Ausdruck mit der zu prüfenden Zeichenfolge übereinstimmt.

## Spezifikationen

[EXSLT – REGEXP:TEST](https://exslt.github.io/regexp/functions/test/index.html)
