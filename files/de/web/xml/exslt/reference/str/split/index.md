---
title: str:split()
slug: Web/XML/EXSLT/Reference/str/split
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`str:split()` teilt eine Zeichenfolge anhand einer Musterzeichenfolge auf, die bestimmt, an welchen Stellen die Aufteilung erfolgt. Die Funktion gibt ein Node-Set mit den entstandenen Zeichenfolgen zurück.

## Syntax

```plain
str:split(string, pattern)
```

### Parameter

- `string`
  - : Die aufzuteilende Zeichenfolge.
- `pattern`
  - : Das Muster, das angibt, an welchen Stellen die Zeichenfolge aufgeteilt wird.

### Rückgabewert

Ein Node-Set aus `token`-Elementen, die jeweils ein Token aus `string` enthalten.

## Beispiel

```plain
str:split('book, phone, computer, chair', ', ')
```

Gibt ein Node-Set wie dieses zurück:

```xml
<token>book</token>
<token>phone</token>
<token>computer</token>
<token>chair</token>
```

## Spezifikationen

[EXSLT – STR:SPLIT](https://exslt.github.io/str/functions/split/index.html)

## Siehe auch

- [`str:tokenize()`](/de/docs/Web/XML/EXSLT/Reference/str/tokenize)
