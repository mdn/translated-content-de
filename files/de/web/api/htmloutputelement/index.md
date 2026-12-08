---
title: HTMLOutputElement
slug: Web/API/HTMLOutputElement
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{APIRef("HTML DOM")}}

Die Schnittstelle **`HTMLOutputElement`** stellt Eigenschaften und Methoden bereit, die über die von [`HTMLElement`](/de/docs/Web/API/HTMLElement) geerbten hinausgehen und mit denen sich das Layout und die Darstellung von {{HTMLElement("output")}}-Elementen beeinflussen lassen.

{{InheritanceDiagram}}

## Konstruktor

- [`HTMLOutputElement()`](/de/docs/Web/API/HTMLOutputElement/HTMLOutputElement)
  - : Erstellt ein neues `HTMLOutputElement`-Objekt.

## Instanzeigenschaften

_Diese Schnittstelle erbt außerdem Eigenschaften von ihrer übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

- [`HTMLOutputElement.defaultValue`](/de/docs/Web/API/HTMLOutputElement/defaultValue)
  - : Ein String, der den Standardwert des Elements darstellt. Anfangs ist er leer.
- [`HTMLOutputElement.form`](/de/docs/Web/API/HTMLOutputElement/form) {{ReadOnlyInline}}
  - : Ein [`HTMLFormElement`](/de/docs/Web/API/HTMLFormElement), das das mit dem Steuerelement verknüpfte Formular angibt und das HTML-Attribut [`form`](/de/docs/Web/HTML/Reference/Elements/output#form) widerspiegelt, sofern dieses definiert ist.
- [`HTMLOutputElement.htmlFor`](/de/docs/Web/API/HTMLOutputElement/htmlFor) {{ReadOnlyInline}}
  - : Eine [`DOMTokenList`](/de/docs/Web/API/DOMTokenList), die das HTML-Attribut [`for`](/de/docs/Web/HTML/Reference/Elements/output#for) widerspiegelt. Sie enthält eine Liste von IDs anderer Elemente im selben Dokument, die zum berechneten `value` beitragen oder ihn anderweitig beeinflussen.
- [`HTMLOutputElement.labels`](/de/docs/Web/API/HTMLOutputElement/labels) {{ReadOnlyInline}}
  - : Eine [`NodeList`](/de/docs/Web/API/NodeList) mit {{HTMLElement("label")}}-Elementen, die dem Element zugeordnet sind.
- [`HTMLOutputElement.name`](/de/docs/Web/API/HTMLOutputElement/name)
  - : Ein String, der das HTML-Attribut [`name`](/de/docs/Web/HTML/Reference/Elements/output#name) widerspiegelt und den Namen des Steuerelements enthält, der mit den Formulardaten übermittelt wird.
- [`HTMLOutputElement.type`](/de/docs/Web/API/HTMLOutputElement/type) {{ReadOnlyInline}}
  - : Der String `"output"`.
- [`HTMLOutputElement.validationMessage`](/de/docs/Web/API/HTMLOutputElement/validationMessage) {{ReadOnlyInline}}
  - : Ein String mit einer lokalisierten Meldung, die beschreibt, welche Validierungsbedingungen das Steuerelement gegebenenfalls nicht erfüllt. Der String ist leer, wenn das Steuerelement nicht für die Einschränkungsvalidierung infrage kommt (`willValidate` ist `false`) oder wenn es seine Validierungsbedingungen erfüllt.
- [`HTMLOutputElement.validity`](/de/docs/Web/API/HTMLOutputElement/validity) {{ReadOnlyInline}}
  - : Ein [`ValidityState`](/de/docs/Web/API/ValidityState), der die Validitätszustände des Elements darstellt.
- [`HTMLOutputElement.value`](/de/docs/Web/API/HTMLOutputElement/value)
  - : Ein String, der den Wert des Elementinhalts darstellt. Verhält sich wie die Eigenschaft [`Node.textContent`](/de/docs/Web/API/Node/textContent).
- [`HTMLOutputElement.willValidate`](/de/docs/Web/API/HTMLOutputElement/willValidate) {{ReadOnlyInline}}
  - : Gibt einen booleschen Wert zurück, der angibt, ob das Element für die Einschränkungsvalidierung infrage kommt. Bei `HTMLOutputElement`-Objekten immer `false`.

## Instanzmethoden

_Diese Schnittstelle erbt außerdem Methoden von ihrer übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

- [`HTMLOutputElement.checkValidity()`](/de/docs/Web/API/HTMLOutputElement/checkValidity)
  - : Prüft die Validität des Elements und gibt das Prüfergebnis als booleschen Wert zurück.
- [`HTMLOutputElement.reportValidity()`](/de/docs/Web/API/HTMLOutputElement/reportValidity)
  - : Meldet dem Benutzer gegebenenfalls Probleme mit den Validierungsbedingungen des Elements. Falls Probleme vorliegen, löst die Methode am Element ein [`invalid`](/de/docs/Web/API/HTMLInputElement/invalid_event)-Ereignis aus und gibt `false` zurück. Andernfalls gibt sie `true` zurück.

    Wenn ein Problem gemeldet wird, kann der User Agent das Element fokussieren, die Scrollposition des Dokuments ändern oder eine andere Aktion ausführen, die den Benutzer auf das Element aufmerksam macht. User Agents können mehrere Verstöße gegen Validierungsbedingungen melden, wenn bei diesem Element mehrere Probleme gleichzeitig vorliegen. Wenn das Element nicht gerendert wird, kann der User Agent den Fehler stattdessen dem ausgeführten Skript melden, ohne den Benutzer zu benachrichtigen.

- [`HTMLOutputElement.setCustomValidity()`](/de/docs/Web/API/HTMLOutputElement/setCustomValidity)
  - : Legt eine benutzerdefinierte Validitätsmeldung für das Element fest. Ist diese Meldung kein leerer String, weist das Element einen benutzerdefinierten Validitätsfehler auf und besteht die Validierung nicht.

## Modi

Dieses Element verhält sich in einem von zwei Modi: dem _Standardmodus_ oder dem _Wertmodus_.

### Standardmodus

Anfangs befindet sich das Element im Standardmodus. Der Inhalt des Elements stellt daher sowohl seinen Wert als auch seinen Standardwert dar.

Wenn sich das Element im Standardmodus befindet und seine Nachkommen in irgendeiner Weise geändert werden, wird die Eigenschaft `defaultValue` auf den Wert der Eigenschaft [`textContent`](/de/docs/Web/API/Node/textContent) gesetzt.

Durch das Zurücksetzen des Formulars wird das Element in den Standardmodus versetzt und die Eigenschaft [`textContent`](/de/docs/Web/API/Node/textContent) auf den Wert der Eigenschaft `defaultValue` gesetzt.

### Wertmodus

Das Element wechselt in den Wertmodus, wenn die Eigenschaft `value` gesetzt wird. Ansonsten verhält sich `value` wie die Eigenschaft [`textContent`](/de/docs/Web/API/Node/textContent). Im Wertmodus ist der Standardwert nur über die Eigenschaft `defaultValue` zugänglich.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Das HTML-Element, das diese Schnittstelle implementiert: {{HTMLElement("output")}}.
