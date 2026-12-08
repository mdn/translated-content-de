---
title: UserActivation
slug: Web/API/UserActivation
l10n:
  sourceCommit: a6ffd8652853633f4563bc8a653f200818d3b793
---

{{APIRef("HTML DOM")}}

Die Schnittstelle **`UserActivation`** gibt an, ob ein Benutzer derzeit mit der Seite interagiert oder zu irgendeinem Zeitpunkt mit ihr (oder einer vorherigen Seite desselben Ursprungs) interagiert hat.

Diese API ist nur im Fensterkontext verfügbar und steht Workern nicht zur Verfügung.

## Instanzeigenschaften

- [`UserActivation.hasBeenActive`](/de/docs/Web/API/UserActivation/hasBeenActive) {{ReadOnlyInline}}
  - : Gibt an, ob das aktuelle Fenster über eine dauerhafte Benutzeraktivierung verfügt.
- [`UserActivation.isActive`](/de/docs/Web/API/UserActivation/isActive) {{ReadOnlyInline}}
  - : Gibt an, ob das aktuelle Fenster über eine vorübergehende Benutzeraktivierung verfügt.

## Beschreibung

Auf ein Objekt dieses Typs wird über die Eigenschaft [`navigator.userActivation`](/de/docs/Web/API/Navigator/userActivation) zugegriffen. Es kann verwendet werden, um Informationen über den Zustand der Benutzeraktivierung eines Fensters abzufragen.

Eine Benutzeraktivierung bedeutet entweder, dass der Benutzer derzeit mit der Seite interagiert oder dass er zu irgendeinem Zeitpunkt mit ihr interagiert hat (beziehungsweise bei einer dauerhaften Aktivierung mit einer vorherigen Seite desselben Ursprungs).
Eine Benutzeraktivierung kann durch einen Klick auf eine Schaltfläche, eine Berührung mit einem Zeigegerät oder eine andere Benutzerinteraktion mit der Seite ausgelöst werden.
Weitere Informationen und eine Liste der APIs, die eine Benutzeraktivierung erfordern, finden Sie unter [Funktionen, die eine Benutzeraktivierung voraussetzen](/de/docs/Web/Security/Defenses/User_activation).

Ein Fenster kann zwei Arten von Benutzeraktivierung aufweisen: vorübergehende und dauerhafte Aktivierung.

### Vorübergehende Aktivierung

Eine {{Glossary("Transient_activation", "vorübergehende Aktivierung")}} zeigt an, dass der Benutzer _gerade_ mit der Seite interagiert.
Sie wird durch [`UserActivation.isActive`](/de/docs/Web/API/UserActivation/isActive) angezeigt.

### Dauerhafte Aktivierung

Eine {{Glossary("Sticky_activation", "dauerhafte Aktivierung")}} zeigt an, dass der Benutzer seit dem Laden der Seite mindestens einmal mit ihr interagiert hat oder dass die Aktivierung von der vorherigen Seite im selben Tab oder Frame übernommen wurde.
Sie wird durch [`UserActivation.hasBeenActive`](/de/docs/Web/API/UserActivation/hasBeenActive) angezeigt. Dessen Wert kann daher `true` sein, auch wenn der Benutzer nicht mit der aktuellen Seite interagiert hat.

Die dauerhafte Aktivierung wird auf eine Seite übertragen, wenn:

- von einer anderen Seite desselben {{Glossary("Origin", "Ursprungs")}} zu ihr navigiert wird, beispielsweise wenn der Benutzer einem Link folgt.
- sie neu geladen wird.
- durch Zurück- oder Vorwärtsnavigation im Sitzungsverlauf von einer Seite desselben Ursprungs zu ihr navigiert wird.

Sie wird nicht übertragen, wenn:

- die Seite einen anderen Ursprung hat.
- die Seite erstmals über die Bedienelemente des Browsers (etwa die Adressleiste oder ein Lesezeichen) oder von einer Seite mit einem anderen Ursprung aus geöffnet wurde (es sei denn, sie wird neu geladen).
- die Navigation über einen anderen Ursprung umgeleitet wurde.

## Beispiele

### Prüfen, ob kürzlich eine Benutzeraktion ausgeführt wurde

Verwenden Sie [`navigator.userActivation`](/de/docs/Web/API/Navigator/userActivation), um auf das `UserActivation`-Objekt zuzugreifen. Prüfen Sie anschließend mit [`UserActivation.isActive`](/de/docs/Web/API/UserActivation/isActive), ob der Benutzer derzeit mit der Seite interagiert ({{Glossary("Transient_activation", "vorübergehende Aktivierung")}}).

```js
if (navigator.userActivation.isActive) {
  // proceed to request playing media, for example
}
```

### Prüfen, ob jemals eine Benutzeraktion ausgeführt wurde

Verwenden Sie [`UserActivation.hasBeenActive`](/de/docs/Web/API/UserActivation/hasBeenActive), um zu prüfen, ob der Benutzer jemals mit der Seite interagiert hat ({{Glossary("Sticky_activation", "dauerhafte Aktivierung")}}).

```js
if (navigator.userActivation.hasBeenActive) {
  // proceed with auto-playing an animation, for example
}
```

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- [`navigator.userActivation`](/de/docs/Web/API/Navigator/userActivation)
- [Funktionen, die eine Benutzeraktivierung voraussetzen](/de/docs/Web/Security/Defenses/User_activation)
