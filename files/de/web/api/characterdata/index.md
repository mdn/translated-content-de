---
title: CharacterData
slug: Web/API/CharacterData
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

Die abstrakte Schnittstelle **`CharacterData`** repräsentiert ein [`Node`](/de/docs/Web/API/Node)-Objekt, das Zeichen enthält. Da sie abstrakt ist, gibt es keine Objekte vom Typ `CharacterData`. Stattdessen wird sie von nicht abstrakten Schnittstellen wie [`Text`](/de/docs/Web/API/Text), [`Comment`](/de/docs/Web/API/Comment), [`CDATASection`](/de/docs/Web/API/CDATASection) und [`ProcessingInstruction`](/de/docs/Web/API/ProcessingInstruction) implementiert.

{{InheritanceDiagram}}

## Instanzeigenschaften

_Diese Schnittstelle erbt außerdem Eigenschaften von ihren übergeordneten Schnittstellen [`Node`](/de/docs/Web/API/Node) und [`EventTarget`](/de/docs/Web/API/EventTarget)._

- [`CharacterData.data`](/de/docs/Web/API/CharacterData/data)
  - : Ein String, der die in diesem Objekt enthaltenen Textdaten repräsentiert.
- [`CharacterData.length`](/de/docs/Web/API/CharacterData/length) {{ReadOnlyInline}}
  - : Gibt eine Zahl zurück, die die Länge des im Objekt enthaltenen Strings angibt.
- [`CharacterData.nextElementSibling`](/de/docs/Web/API/CharacterData/nextElementSibling) {{ReadOnlyInline}}
  - : Gibt das erste [`Element`](/de/docs/Web/API/Element) zurück, das _nach_ diesem Knoten steht und ein Geschwisterknoten ist.
- [`CharacterData.previousElementSibling`](/de/docs/Web/API/CharacterData/previousElementSibling) {{ReadOnlyInline}}
  - : Gibt das erste [`Element`](/de/docs/Web/API/Element) zurück, das _vor_ diesem Knoten steht und ein Geschwisterknoten ist.

## Instanzmethoden

_Diese Schnittstelle erbt außerdem Methoden von ihren übergeordneten Schnittstellen [`Node`](/de/docs/Web/API/Node) und [`EventTarget`](/de/docs/Web/API/EventTarget)._

- [`CharacterData.after()`](/de/docs/Web/API/CharacterData/after)
  - : Fügt eine Reihe von [`Node`](/de/docs/Web/API/Node)-Objekten oder Strings in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar nach dem `CharacterData`-Objekt.
- [`CharacterData.afterHTML()`](/de/docs/Web/API/CharacterData/afterHTML) {{Experimental_Inline}}
  - : Parst und [bereinigt](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem Dokumentfragment und fügt dieses anschließend in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar nach `CharacterData`.
- [`CharacterData.afterHTMLUnsafe()`](/de/docs/Web/API/CharacterData/afterHTMLUnsafe) {{Experimental_Inline}}
  - : Parst einen HTML-String ohne Bereinigung zu einem Dokumentfragment und fügt dieses anschließend in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar nach `CharacterData`.
- [`CharacterData.appendData()`](/de/docs/Web/API/CharacterData/appendData)
  - : Hängt den angegebenen String an den String `CharacterData.data` an. Nach Abschluss der Methode enthält `data` den verketteten String.
- [`CharacterData.before()`](/de/docs/Web/API/CharacterData/before)
  - : Fügt eine Reihe von [`Node`](/de/docs/Web/API/Node)-Objekten oder Strings in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar vor dem `CharacterData`-Objekt.
- [`CharacterData.beforeHTML()`](/de/docs/Web/API/CharacterData/beforeHTML) {{Experimental_Inline}}
  - : Parst und [bereinigt](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem Dokumentfragment und fügt dieses anschließend in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar vor `CharacterData`.
- [`CharacterData.beforeHTMLUnsafe()`](/de/docs/Web/API/CharacterData/beforeHTMLUnsafe) {{Experimental_Inline}}
  - : Parst einen HTML-String ohne Bereinigung zu einem Dokumentfragment und fügt dieses anschließend in die Liste der Kindknoten des übergeordneten Knotens von `CharacterData` ein, unmittelbar vor `CharacterData`.
- [`CharacterData.deleteData()`](/de/docs/Web/API/CharacterData/deleteData)
  - : Entfernt ab dem angegebenen Offset die angegebene Anzahl von Zeichen aus dem String `CharacterData.data`. Nach Abschluss der Methode enthält `data` den gekürzten String.
- [`CharacterData.insertData()`](/de/docs/Web/API/CharacterData/insertData)
  - : Fügt die angegebenen Zeichen am angegebenen Offset in den String `CharacterData.data` ein. Nach Abschluss der Methode enthält `data` den geänderten String.
- [`CharacterData.remove()`](/de/docs/Web/API/CharacterData/remove)
  - : Entfernt das Objekt aus der Liste der Kindknoten seines übergeordneten Knotens.
- [`CharacterData.replaceData()`](/de/docs/Web/API/CharacterData/replaceData)
  - : Ersetzt ab dem angegebenen Offset die angegebene Anzahl von Zeichen durch den angegebenen String. Nach Abschluss der Methode enthält `data` den geänderten String.
- [`CharacterData.replaceWith()`](/de/docs/Web/API/CharacterData/replaceWith)
  - : Ersetzt das Objekt in der Liste der Kindknoten seines übergeordneten Knotens durch eine Reihe von [`Node`](/de/docs/Web/API/Node)-Objekten oder Strings.
- [`CharacterData.replaceWithHTML()`](/de/docs/Web/API/CharacterData/replaceWithHTML) {{Experimental_Inline}}
  - : Parst und [bereinigt](/de/docs/Web/API/HTML_Sanitizer_API) einen HTML-String zu einem Dokumentfragment, das anschließend `CharacterData` im DOM ersetzt.
- [`CharacterData.replaceWithHTMLUnsafe()`](/de/docs/Web/API/CharacterData/replaceWithHTMLUnsafe) {{Experimental_Inline}}
  - : Parst einen HTML-String ohne Bereinigung zu einem Dokumentfragment, das anschließend `CharacterData` im DOM ersetzt.
- [`CharacterData.substringData()`](/de/docs/Web/API/CharacterData/substringData)
  - : Gibt einen String zurück, der den Teil von `CharacterData.data` enthält, der am angegebenen Offset beginnt und die angegebene Länge hat.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [Überblick über das DOM](/de/docs/Web/API/Document_Object_Model).
- Die konkreten Schnittstellen, die `CharacterData` implementieren: [`Text`](/de/docs/Web/API/Text), [`CDATASection`](/de/docs/Web/API/CDATASection), [`ProcessingInstruction`](/de/docs/Web/API/ProcessingInstruction) und [`Comment`](/de/docs/Web/API/Comment).
