---
title: Dauerhafte Aktivierung
slug: Glossary/Sticky_activation
l10n:
  sourceCommit: a6ffd8652853633f4563bc8a653f200818d3b793
---

**Dauerhafte Aktivierung** (oder „dauerhafte Benutzeraktivierung“) ist ein Zustand eines Fensters. Er zeigt an, dass der Benutzer seit dem Laden der Seite direkt und in relevanter Weise mit dem Fenster interagiert hat oder dass die Aktivierung von der vorherigen Seite im selben Tab oder Frame übernommen wurde.
Sobald dieser Zustand aktiv ist, bleibt er für die Dauer der Sitzung bestehen.

Die Aktivierung kann nur von einer vorherigen Seite übernommen werden, wenn diese denselben {{Glossary("Origin", "Origin")}} hatte und ebenfalls dauerhaft aktiviert war. Auch die Aktivierung der vorherigen Seite kann von deren Vorgängerseite übernommen worden sein und so weiter – entlang einer Kette von Seiten mit demselben Origin.
Eine Seite kann daher dauerhaft aktiviert sein, obwohl der Benutzer nicht mit ihr interagiert hat.

Der Zustand wird durch eine Benutzerinteraktion aktiviert, wenn das Fenster den Fokus hat und der Browser dadurch eines oder mehrere der folgenden Ereignisse erzeugt:

- Ein `mousedown`- oder `pointerdown`-Ereignis bei einer Maus.
- Ein `pointerup`-Ereignis bei einer anderen Art von Zeigegerät.
- Ein `touchend`-Ereignis.
- Ein `keydown`-Ereignis, sofern es nicht durch die Escape-Taste oder ein Browser-Tastenkürzel ausgelöst wird.

Ereignisse, die nicht unbedingt auf eine beabsichtigte Interaktion mit dem Fenster zurückgehen, aktivieren es nicht. Dazu gehören etwa Mausbewegungen und `wheel`-Ereignisse.

Dauerhafte Aktivierung steuert den Zugriff auf bestimmte Funktionen und sperrt sie, wenn der Benutzer nicht mit der Seite interagiert hat.
So kann beispielsweise verhindert werden, dass geschützte Funktionen in Frames mit einem anderen Origin beim Laden der Seite Code ausführen.
Weitere Informationen finden Sie unter [Funktionen, die eine Benutzeraktivierung voraussetzen](/de/docs/Web/Security/Defenses/User_activation).

Mit der Eigenschaft [`UserActivation.hasBeenActive`](/de/docs/Web/API/UserActivation/hasBeenActive) können Sie den Zustand der dauerhaften Aktivierung des aktuellen Fensters programmatisch prüfen.

## Siehe auch

- [Vergleich zwischen vorübergehender und dauerhafter Aktivierung](/de/docs/Web/Security/Defenses/User_activation#comparison_between_transient_and_sticky_activation) in _Funktionen, die eine Benutzeraktivierung voraussetzen_
- Verwandte Glossarbegriffe:
  - {{Glossary("Transient_activation", "Vorübergehende Aktivierung")}}
- [`UserActivation`](/de/docs/Web/API/UserActivation)
- [`UserActivation.hasBeenActive`](/de/docs/Web/API/UserActivation/hasBeenActive)
- [HTML Living Standard > Dauerhafte Aktivierung](https://html.spec.whatwg.org/multipage/interaction.html#sticky-activation)
