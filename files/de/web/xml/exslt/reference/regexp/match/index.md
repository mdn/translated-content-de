---
title: regexp:match()
slug: Web/XML/EXSLT/Reference/regexp/match
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`regexp:match()` gleicht einen String mit einem regulären Ausdruck ab und gibt die dabei gefundenen Teiltreffer zurück.

## Syntax

```plain
regexp:match(targetString, regExpString[, flagsString])
```

### Parameter

- `targetString`
  - : Der String, der mit dem regulären Ausdruck abgeglichen werden soll.
- `regExpString`
  - : Der auszuwertende reguläre Ausdruck im JavaScript-Stil.
- `flagsString` {{optional_inline}}
  - : Ein optionaler String mit Flags.

Die folgenden Flags stehen zur Verfügung:

- `g`
  - : Globaler Abgleich. Die Teiltreffer aller Übereinstimmungen im String werden zurückgegeben. Wenn dieses Flag nicht angegeben ist, werden nur die Teiltreffer der ersten Übereinstimmung zurückgegeben.
- `i`
  - : Abgleich ohne Berücksichtigung der Groß- und Kleinschreibung. Wenn dieses Flag angegeben ist, wird beim Abgleich nicht zwischen Groß- und Kleinschreibung unterschieden.

### Rückgabewert

Eine Knotenmenge aus `match`-Elementen. Der String-Wert jedes Elements entspricht einem Teil des ersten Parameter-Strings, der vom regulären Ausdruck erfasst wurde. Wenn kein globaler Abgleich erfolgt, enthält das erste `match`-Element den Teil des Strings, der mit dem gesamten regulären Ausdruck übereinstimmt.

Beispiel:

```xml
<xsl:for-each select="regExp:match('https://developer.mozilla.org/en/docs/Firefox_3_for_developers',
                                   '(\w+):\/\/([^/:]+)(:\d*)?([^# ]*)')">
   Part <xsl:value-of select="position()" /> = <xsl:value-of select="." />
</xsl:for-each>
```

Dieser Code erzeugt die folgende Ausgabe:

```plain
Part 1 = https://developer.mozilla.org/en/docs/Firefox_3_for_developers
Part 2 = https
Part 3 = developer.mozilla.org
Part 4 =
Part 5 = /en/docs/Firefox_3_for_developers
```

## Spezifikationen

[EXSLT - REGEXP:MATCH](https://exslt.github.io/regexp/functions/match/index.html)
