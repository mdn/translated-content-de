---
title: "InstallResultEvent: result-Eigenschaft"
short-title: result
slug: Web/API/InstallResultEvent/result
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

Die schreibgeschützte Eigenschaft **`result`** der Schnittstelle [`InstallResultEvent`](/de/docs/Web/API/InstallResultEvent) gibt das Ergebnis der Installation einer {{Glossary("Progressive_web_apps", "Progressive Web App (PWA)")}} an.

## Wert

Ein Aufzählungswert, der das Ergebnis der PWA-Installation angibt. Er kann einen der folgenden Werte haben:

- `success`
  - : Die Installation war erfolgreich.
- `aborted`
  - : Die Installation wurde vom Benutzer oder User Agent abgebrochen.
- `invalid-data`
  - : Die Installation ist aufgrund eines Datenproblems fehlgeschlagen, etwa wegen eines fehlerhaft formatierten Manifests oder einer fehlenden [`manifest`](/de/docs/Web/HTML/Reference/Elements/install#manifest)-URL beziehungsweise einer fehlenden [`manifestId`](/de/docs/Web/HTML/Reference/Elements/install#manifestId).

## Beispiele

Ein Beispiel finden Sie auf der Hauptseite zu [`InstallResultEvent`](/de/docs/Web/API/InstallResultEvent).

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Ereignis [`installresult`](/de/docs/Web/API/HTMLInstallElement/installresult_event)
