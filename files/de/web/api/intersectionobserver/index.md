---
title: IntersectionObserver
slug: Web/API/IntersectionObserver
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("Intersection Observer API")}}

Die Schnittstelle **`IntersectionObserver`** der [Intersection Observer API](/de/docs/Web/API/Intersection_Observer_API) ermöglicht es, Änderungen an der Überschneidung eines Zielelements mit einem übergeordneten Element oder mit dem {{Glossary("viewport", "Viewport")}} eines Top-Level-Dokuments asynchron zu beobachten. Das übergeordnete Element oder der Viewport wird als Root bezeichnet.

Beim Erstellen eines `IntersectionObserver` wird festgelegt, bei welchen Sichtbarkeitsverhältnissen innerhalb des Root-Bereichs er Änderungen beobachten soll. Diese Konfiguration kann nach der Erstellung des `IntersectionObserver` nicht mehr geändert werden. Ein bestimmtes Observer-Objekt eignet sich daher nur zum Beobachten bestimmter Änderungen des Sichtbarkeitsgrads. Sie können jedoch mit demselben Observer mehrere Zielelemente beobachten.

## Konstruktor

- [`IntersectionObserver()`](/de/docs/Web/API/IntersectionObserver/IntersectionObserver)
  - : Erstellt ein neues `IntersectionObserver`-Objekt, das eine angegebene Callback-Funktion ausführt, wenn die Sichtbarkeit eines Zielelements einen oder mehrere Schwellenwerte überschreitet.

## Instanzeigenschaften

- [`IntersectionObserver.delay`](/de/docs/Web/API/IntersectionObserver/delay) {{ReadOnlyInline}}
  - : Eine Ganzzahl, die die Mindestverzögerung zwischen Benachrichtigungen dieses Observers angibt.
- [`IntersectionObserver.root`](/de/docs/Web/API/IntersectionObserver/root) {{ReadOnlyInline}}
  - : Das [`Element`](/de/docs/Web/API/Element) oder [`Document`](/de/docs/Web/API/Document), dessen Begrenzungen beim Prüfen auf Überschneidungen als Begrenzungsrahmen verwendet werden. Wurde dem Konstruktor kein Wert für `root` übergeben oder ist der Wert `null`, wird der Viewport des Top-Level-Dokuments verwendet.
- [`IntersectionObserver.rootMargin`](/de/docs/Web/API/IntersectionObserver/rootMargin) {{ReadOnlyInline}}
  - : Ein Versatzrechteck, das bei der Berechnung von Überschneidungen auf den {{Glossary("bounding_box", "Begrenzungsrahmen")}} des Root-Bereichs angewendet wird und diesen für die Berechnung effektiv verkleinert oder vergrößert. Der von dieser Eigenschaft zurückgegebene Wert kann sich von dem beim Aufruf des Konstruktors angegebenen Wert unterscheiden, da er an interne Anforderungen angepasst werden kann. Jeder Versatz kann in Pixeln (`px`) oder Prozent (`%`) angegeben werden. Der Standardwert ist „0px 0px 0px 0px“.
- [`IntersectionObserver.scrollMargin`](/de/docs/Web/API/IntersectionObserver/scrollMargin) {{ReadOnlyInline}}
  - : Ein Versatzrechteck, das auf jeden {{Glossary("scroll_container", "Scroll-Container")}} auf dem Weg vom Root-Bereich der Überschneidung zum Zielelement angewendet wird. Dadurch werden die für die Berechnung von Überschneidungen verwendeten Beschneidungsrechtecke effektiv verkleinert oder vergrößert.
    Der von dieser Eigenschaft zurückgegebene Wert kann sich von dem beim Aufruf des Konstruktors angegebenen Wert unterscheiden.
- [`IntersectionObserver.thresholds`](/de/docs/Web/API/IntersectionObserver/thresholds) {{ReadOnlyInline}}
  - : Eine in aufsteigender numerischer Reihenfolge sortierte Liste von Schwellenwerten. Jeder Schwellenwert gibt das Verhältnis der Überschneidungsfläche zur Fläche des Begrenzungsrahmens eines beobachteten Zielelements an. Für ein Zielelement werden Benachrichtigungen erzeugt, wenn einer dieser Schwellenwerte überschritten wird. Wurde dem Konstruktor kein Wert übergeben, wird 0 verwendet.
- [`IntersectionObserver.trackVisibility`](/de/docs/Web/API/IntersectionObserver/trackVisibility) {{ReadOnlyInline}} {{experimental_inline}}
  - : Ein boolescher Wert, der angibt, ob dieser `IntersectionObserver` prüft, dass die Sichtbarkeit des Zielelements nicht beeinträchtigt ist.

## Instanzmethoden

- [`IntersectionObserver.disconnect()`](/de/docs/Web/API/IntersectionObserver/disconnect)
  - : Beendet die Beobachtung aller Ziele durch das `IntersectionObserver`-Objekt.
- [`IntersectionObserver.observe()`](/de/docs/Web/API/IntersectionObserver/observe)
  - : Weist den `IntersectionObserver` an, ein Zielelement zu beobachten.
- [`IntersectionObserver.takeRecords()`](/de/docs/Web/API/IntersectionObserver/takeRecords)
  - : Gibt ein Array von [`IntersectionObserverEntry`](/de/docs/Web/API/IntersectionObserverEntry)-Objekten für alle beobachteten Ziele zurück.
- [`IntersectionObserver.unobserve()`](/de/docs/Web/API/IntersectionObserver/unobserve)
  - : Weist den `IntersectionObserver` an, die Beobachtung eines bestimmten Zielelements zu beenden.

## Beispiele

```js
const intersectionObserver = new IntersectionObserver((entries) => {
  // If intersectionRatio is 0, the target is out of view
  // and we do not need to do anything.
  if (entries[0].intersectionRatio <= 0) return;

  loadItems(10);
  console.log("Loaded new items");
});
// start observing
intersectionObserver.observe(document.querySelector(".scrollerFooter"));
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`MutationObserver`](/de/docs/Web/API/MutationObserver)
- [`PerformanceObserver`](/de/docs/Web/API/PerformanceObserver)
- [`ResizeObserver`](/de/docs/Web/API/ResizeObserver)
