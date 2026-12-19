---
title: Modul `storage`
short-title: storage
slug: Web/WebDriver/Reference/BiDi/Modules/storage
l10n:
  sourceCommit: 4d9c18cdec3999fd8c559cdf590ac8e4b5d973e6
---

Das Modul **`storage`** enthält Befehle zum Verwalten von {{Glossary("Cookie", "Cookies")}} in [Speicherpartitionen](#speicherpartitionen), einschließlich des Setzens, Abrufens und Löschens von Cookies.

## Speicherpartitionen

Eine Speicherpartition ist ein {{Glossary("Namespace", "Namensraum")}}, in dem ein Browser gespeicherte Daten wie Cookies und lokalen Speicher organisiert, um sie von Daten in anderen Partitionen getrennt zu halten.
Obwohl eine Partition verschiedene Arten von Daten enthalten kann, greifen die Befehle im Modul `storage` von WebDriver BiDi auf ihren **Cookie-Speicher** zu, also auf die Gesamtheit der Cookies innerhalb dieser Partition.

## Partitionsschlüssel

Ein Partitionsschlüssel ist eine Gruppe von Attributen, die eine Speicherpartition eindeutig identifiziert.
Ein Browser kann neben den Standardattributen [`sourceOrigin`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies#sourceorigin) und [`userContext`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies#usercontext) weitere browserspezifische Partitionsschlüsselattribute unterstützen.

Welche Partitionsschlüsselattribute erforderlich sind und welche Standardwerte sie haben, hängt vom Speicherpartitionierungsmodell des Browsers ab.
Wenn ein erforderliches Attribut keinen Standardwert hat, muss der Client es angeben, wenn er eine Partition anhand ihrer Attribute auswählt.

## Befehle

- [`storage.deleteCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/deleteCookies)
- [`storage.getCookies`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/getCookies)
- [`storage.setCookie`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/storage/setCookie)

## Ereignisse

Dem Modul `storage` sind keine Ereignisse zugeordnet.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Leitfaden zu [HTTP-Cookies](/de/docs/Web/HTTP/Guides/Cookies)
- Leitfaden zur [Zustandspartitionierung](/de/docs/Web/Privacy/Guides/State_Partitioning)
- Modul [`browser`](/de/docs/Web/WebDriver/Reference/BiDi/Modules/browser)
