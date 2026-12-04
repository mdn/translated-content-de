---
title: exsl:object-type()
slug: Web/XML/EXSLT/Reference/exsl/object-type
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`exsl:object-type()` gibt einen String zurück, der den Typ des angegebenen Objekts angibt.

> [!NOTE]
> Die meisten [XSLT](/de/docs/Web/XML/XSLT)-Objekttypen können problemlos ineinander umgewandelt werden. Bestimmte Umwandlungen führen jedoch zu Fehlern. Das ist insbesondere dann der Fall, wenn etwas, das kein Node-Set ist, als Node-Set behandelt wird. Mit dieser Funktion können Autoren benannter Templates und Erweiterungsfunktionen flexibel festlegen, welche Parameterwerte sie akzeptieren.

## Syntax

```plain
exsl:object-type(object)
```

### Parameter

- `object`
  - : Das Objekt, dessen Typ zurückgegeben werden soll.

### Rückgabewert

Der Typ des Objekts. Er ist einer der folgenden Werte:

- `string`
- `number`
- `boolean`
- `node-set`
- `RTF`
- `external`

## Spezifikationen

[EXSLT – EXSL:OBJECT-TYPE](https://exslt.github.io/exsl/functions/object-type/index.html)
