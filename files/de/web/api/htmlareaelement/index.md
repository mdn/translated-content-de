---
title: HTMLAreaElement
slug: Web/API/HTMLAreaElement
l10n:
  sourceCommit: 4c49a3a8522efd16ed41d9e1852ca932e15c6a87
---

{{APIRef("HTML DOM")}}

Die Schnittstelle **`HTMLAreaElement`** stellt spezielle Eigenschaften und Methoden zur Verfügung, mit denen sich das Layout und die Darstellung von {{HtmlElement("area")}}-Elementen beeinflussen lassen. Sie erbt außerdem die Eigenschaften und Methoden der Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement).

{{InheritanceDiagram}}

## Instanzeigenschaften

_Erbt Eigenschaften von der übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

- [`HTMLAreaElement.alt`](/de/docs/Web/API/HTMLAreaElement/alt)
  - : Eine Zeichenfolge, die das HTML-Attribut [`alt`](/de/docs/Web/HTML/Reference/Elements/area#alt) widerspiegelt und einen alternativen Text für das Element enthält.
- [`HTMLAreaElement.coords`](/de/docs/Web/API/HTMLAreaElement/coords)
  - : Eine Zeichenfolge, die das HTML-Attribut [`coords`](/de/docs/Web/HTML/Reference/Elements/area#coords) widerspiegelt und Koordinaten zur Definition des anklickbaren Bereichs enthält.
- [`HTMLAreaElement.download`](/de/docs/Web/API/HTMLAreaElement/download)
  - : Eine Zeichenfolge, die angibt, dass die verlinkte Ressource heruntergeladen und nicht im Browser angezeigt werden soll. Der Wert gibt den vorgeschlagenen Dateinamen an. Ist dieser unter dem zugrunde liegenden Betriebssystem kein gültiger Dateiname, passt der Browser ihn entsprechend an.
- [`HTMLAreaElement.hash`](/de/docs/Web/API/HTMLAreaElement/hash)
  - : Eine Zeichenfolge mit dem Fragmentbezeichner der referenzierten URL, falls vorhanden, einschließlich des vorangestellten Rautezeichens (#).
- [`HTMLAreaElement.host`](/de/docs/Web/API/HTMLAreaElement/host)
  - : Eine Zeichenfolge mit dem Hostnamen und dem Port der referenzierten URL, sofern es sich nicht um den Standardport handelt.
- [`HTMLAreaElement.hostname`](/de/docs/Web/API/HTMLAreaElement/hostname)
  - : Eine Zeichenfolge mit dem Hostnamen der referenzierten URL.
- [`HTMLAreaElement.href`](/de/docs/Web/API/HTMLAreaElement/href)
  - : Eine Zeichenfolge, die das HTML-Attribut [`href`](/de/docs/Web/HTML/Reference/Elements/area#href) widerspiegelt und eine gültige URL der verlinkten Ressource enthält.
- [`HTMLAreaElement.hreflang`](/de/docs/Web/API/HTMLAreaElement/hreflang) {{experimental_inline}}
  - : Eine Zeichenfolge, die das HTML-Attribut [`hreflang`](/de/docs/Web/HTML/Reference/Elements/area#hreflang) widerspiegelt und die Sprache der verlinkten Ressource angibt.
- [`HTMLAreaElement.interestForElement`](/de/docs/Web/API/HTMLAreaElement/interestForElement) {{experimental_inline}} {{non-standard_inline}}
  - : Ruft das Zielelement eines Interest Invokers ab oder legt es fest, wenn das zugehörige {{htmlelement("area")}}-Element als [Interest Invoker](/de/docs/Web/API/Popover_API/Using_interest_invokers#creating_an_interest_invoker) angegeben ist.
- `HTMLAreaElement.noHref` {{deprecated_inline}}
  - : Ein boolescher Wert, der angibt, ob der Bereich inaktiv (`true`) oder aktiv (`false`) ist.
- [`HTMLAreaElement.origin`](/de/docs/Web/API/HTMLAreaElement/origin) {{ReadOnlyInline}}
  - : Gibt eine Zeichenfolge mit dem Ursprung der URL zurück, also ihrem Schema, ihrer Domain und ihrem Port.
- [`HTMLAreaElement.password`](/de/docs/Web/API/HTMLAreaElement/password)
  - : Eine Zeichenfolge mit dem vor dem Domainnamen angegebenen Passwort.
- [`HTMLAreaElement.pathname`](/de/docs/Web/API/HTMLAreaElement/pathname)
  - : Eine Zeichenfolge mit der Pfadkomponente der referenzierten URL, falls vorhanden.
- [`HTMLAreaElement.ping`](/de/docs/Web/API/HTMLAreaElement/ping)
  - : Eine durch Leerzeichen getrennte Liste von URLs. Wenn dem Link gefolgt wird, sendet der Browser {{HTTPMethod("POST")}}-Anfragen mit dem Body PING an diese URLs.
- [`HTMLAreaElement.port`](/de/docs/Web/API/HTMLAreaElement/port)
  - : Eine Zeichenfolge mit der Portkomponente der referenzierten URL, falls vorhanden.
- [`HTMLAreaElement.protocol`](/de/docs/Web/API/HTMLAreaElement/protocol)
  - : Eine Zeichenfolge mit der Protokollkomponente der referenzierten URL, einschließlich des abschließenden Doppelpunkts `':'`.
- [`HTMLAreaElement.referrerPolicy`](/de/docs/Web/API/HTMLAreaElement/referrerPolicy)
  - : Eine Zeichenfolge, die das HTML-Attribut [`referrerpolicy`](/de/docs/Web/HTML/Reference/Elements/area#referrerpolicy) widerspiegelt und angibt, welcher Referrer beim Abrufen der verlinkten Ressource verwendet wird.
- [`HTMLAreaElement.rel`](/de/docs/Web/API/HTMLAreaElement/rel)
  - : Eine Zeichenfolge, die das HTML-Attribut [`rel`](/de/docs/Web/HTML/Reference/Elements/area#rel) widerspiegelt und die Beziehungen des aktuellen Dokuments zur verlinkten Ressource angibt.
- [`HTMLAreaElement.relList`](/de/docs/Web/API/HTMLAreaElement/relList) {{ReadOnlyInline}}
  - : Gibt eine [`DOMTokenList`](/de/docs/Web/API/DOMTokenList) zurück, die das HTML-Attribut [`rel`](/de/docs/Web/HTML/Reference/Elements/area#rel) widerspiegelt und die Beziehungen des aktuellen Dokuments zur verlinkten Ressource als Liste von Tokens angibt.
- [`HTMLAreaElement.search`](/de/docs/Web/API/HTMLAreaElement/search)
  - : Eine Zeichenfolge mit der Abfragekomponente der referenzierten URL, falls vorhanden, einschließlich des vorangestellten Fragezeichens `'?'`.
- [`HTMLAreaElement.shape`](/de/docs/Web/API/HTMLAreaElement/shape)
  - : Eine Zeichenfolge, die das HTML-Attribut [`shape`](/de/docs/Web/HTML/Reference/Elements/area#shape) widerspiegelt und die Form des anklickbaren Bereichs angibt. Der Wert ist auf bekannte Werte beschränkt.
- [`HTMLAreaElement.target`](/de/docs/Web/API/HTMLAreaElement/target)
  - : Eine Zeichenfolge, die das HTML-Attribut [`target`](/de/docs/Web/HTML/Reference/Elements/area#target) widerspiegelt und den Browsing-Kontext angibt, in dem die verlinkte Ressource geöffnet werden soll.
- [`HTMLAreaElement.type`](/de/docs/Web/API/HTMLAreaElement/type) {{experimental_inline}}
  - : Eine Zeichenfolge, die das HTML-Attribut [`type`](/de/docs/Web/HTML/Reference/Elements/area#type) widerspiegelt und den MIME-Typ der verlinkten Ressource angibt.
- [`HTMLAreaElement.username`](/de/docs/Web/API/HTMLAreaElement/username)
  - : Eine Zeichenfolge mit dem vor dem Domainnamen angegebenen Benutzernamen.

## Instanzmethoden

_Erbt Methoden von der übergeordneten Schnittstelle [`HTMLElement`](/de/docs/Web/API/HTMLElement)._

- [`HTMLAreaElement.toString()`](/de/docs/Web/API/HTMLAreaElement/toString)
  - : Gibt eine Zeichenfolge mit der vollständigen URL zurück. Die Methode ist gleichbedeutend mit [`HTMLAreaElement.href`](/de/docs/Web/API/HTMLAreaElement/href).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- HTML-Element, das diese Schnittstelle implementiert: {{ HTMLElement("area") }}
