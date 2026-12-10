---
title: "InstallResultEvent: result-Eigenschaft"
short-title: result
slug: Web/API/InstallResultEvent/result
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}

Die schreibgeschützte Eigenschaft **`result`** der Schnittstelle [`InstallResultEvent`](/de/docs/Web/API/InstallResultEvent) gibt das Ergebnis der Installation einer {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} an.

## Wert

Ein Aufzählungswert, der das Ergebnis der PWA-Installation angibt. Er kann einen der folgenden Werte haben:

- `success`
  - : Die Installation war erfolgreich.
- `aborted`
  - : Die Installation wurde durch den Benutzer oder den User Agent abgebrochen.
- `invalid-data`
  - : Die Installation ist aufgrund eines Datenproblems fehlgeschlagen, beispielsweise wegen eines fehlerhaft formatierten Manifests oder einer fehlenden [`manifest`](/de/docs/Web/HTML/Reference/Elements/install#manifest)-URL bzw. [`manifestId`](/de/docs/Web/HTML/Reference/Elements/install#manifestId).

## Beispiele

Ein Beispiel finden Sie auf der Hauptseite zu [`InstallResultEvent`](/de/docs/Web/API/InstallResultEvent).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event)-Ereignis
