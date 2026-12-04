---
title: str:tokenize()
slug: Web/XML/EXSLT/Reference/str/tokenize
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`str:tokenize()` zerlegt eine Zeichenfolge anhand einer Reihe von Zeichen als Trennzeichen und gibt eine Knotenmenge mit den resultierenden Zeichenfolgen zurück.

## Syntax

```plain
str:tokenize(string, delimiters)
```

### Parameter

- `string`
  - : Die zu zerlegende Zeichenfolge.
- `delimiters`
  - : Jedes Zeichen in dieser Zeichenfolge wird beim Zerlegen als Worttrennzeichen verwendet.

### Rückgabewert

Eine Knotenmenge aus `token`-Elementen, von denen jedes ein Token aus `string` enthält.

## Beispiel

```plain
str:tokenize('2007-09-14-03T11:40:23', '-T:')
```

Gibt eine Knotenmenge wie diese zurück:

```xml
<token>2007</token>
<token>09</token>
<token>14</token>
<token>11</token>
<token>40</token>
<token>23</token>
```

## Spezifikationen

[EXSLT – STR:TOKENIZE](https://exslt.github.io/str/functions/tokenize/index.html)

## Siehe auch

- [`str:split()`](/de/docs/Web/XML/EXSLT/Reference/str/split)
