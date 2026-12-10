---
title: CSS-Medienmerkmal `prefers-reduced-motion`
short-title: prefers-reduced-motion
slug: Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
l10n:
  sourceCommit: 2e98afae2b43a891db22dd1651ee7e0abcb9b8db
---

> [!WARNING]
> Ein eingebettetes Beispiel am Ende dieser Seite enthält eine Skalierungsanimation, die für manche Leser problematisch sein kann. Personen mit vestibulären Bewegungsstörungen sollten vor dem Ansehen der Animation gegebenenfalls die Einstellung zur Reduzierung von Bewegungen auf ihrem Gerät aktivieren.

Das **`prefers-reduced-motion`**-[CSS](/de/docs/Web/CSS)-[Medienmerkmal](/de/docs/Web/CSS/Reference/At-rules/@media#media_features) erkennt, ob eine Person auf ihrem Gerät eine Einstellung aktiviert hat, die nicht notwendige Bewegungen minimiert. Diese Einstellung teilt dem Browser mit, dass die Person eine Benutzeroberfläche bevorzugt, die bewegungsbasierte Animationen entfernt, reduziert oder ersetzt.

Solche Animationen können bei Personen mit [vestibulären Bewegungsstörungen](https://www.a11yproject.com/posts/understanding-vestibular-disorders/) Beschwerden auslösen. Insbesondere Animationen, bei denen große Objekte skaliert oder verschoben werden, können solche Beschwerden auslösen.

## Syntax

- `no-preference`
  - : Gibt an, dass auf dem Gerät keine Präferenz festgelegt wurde. Dieser Schlüsselwortwert wird als falsch ausgewertet.
- `reduce`
  - : Gibt an, dass auf dem Gerät die Einstellung zur Reduzierung von Bewegungen aktiviert wurde. Der Schlüsselwortwert `reduce` wird als wahr ausgewertet; daher ist `@media (prefers-reduced-motion)` gleichbedeutend mit `@media (prefers-reduced-motion: reduce)`.

## Benutzereinstellungen

Mit den folgenden Einstellungen können Sie die Präferenz `reduce` festlegen:

- In GTK/GNOME: Einstellungen > Barrierefreiheit > Sehen > „Reduzierte Animationen“ aktivieren.
  - In älteren GNOME-Versionen: In GNOME Tweaks unter „Allgemein“ (oder je nach Version „Erscheinungsbild“) die Option „Animationen“ deaktivieren.
  - Alternativ können Sie `gtk-enable-animations = false` zum Block `[Settings]` der [GTK-3-Konfigurationsdatei](https://wiki.archlinux.org/title/GTK#Configuration) hinzufügen.
  - Führen Sie zusätzlich `gsettings set org.gnome.desktop.interface enable-animations false` aus, damit Firefox (und andere Programme, die GTK Version 4 verwenden) die Einstellung `reduce` berücksichtigen.

- In Plasma/KDE: Systemeinstellungen > Verhalten des Arbeitsbereichs > Allgemeines Verhalten > „Animationsgeschwindigkeit“ auf „Sofort“ stellen.
  - Alternativ können Sie `AnimationDurationFactor=0` zum Block `[KDE]` in `~/.config/kdeglobals` hinzufügen.
  - Oder führen Sie `kwriteconfig6 --key AnimationDurationFactor 0` im Terminal aus.
- In Windows 10: Einstellungen > Erleichterte Bedienung > Anzeige > Animationen in Windows anzeigen.
- In Windows 11: Einstellungen > Barrierefreiheit > Visuelle Effekte > Animationseffekte.
- In macOS bis Version 15 (Sequoia): Systemeinstellungen > Bedienungshilfen > Anzeige > Bewegung reduzieren.
- In macOS ab Version 26 (Tahoe): Systemeinstellungen > Bedienungshilfen > Bewegung > Bewegung reduzieren.
- In iOS: Einstellungen > Bedienungshilfen > Bewegung.
- In Android 9 und höher: Einstellungen > Bedienungshilfen > Animationen entfernen.
- In Firefox unter `about:config`: Fügen Sie eine numerische Einstellung namens `ui.prefersReducedMotion` hinzu. Setzen Sie ihren Wert auf `0` für vollständige Animationen oder auf `1`, um eine Präferenz für reduzierte Bewegungen anzugeben. Änderungen an dieser Einstellung werden sofort wirksam.

## Beispiele

Dieses Beispiel veranschaulicht `prefers-reduced-motion` anhand einer Skalierungsanimation. Wenn Sie auf Ihrem Gerät in den Einstellungen für Barrierefreiheit die Reduzierung von Bewegungen aktivieren, erkennt die Medienabfrage `prefers-reduced-motion` Ihre Präferenz. Die CSS-Regeln für reduzierte Bewegungen haben dieselbe [Spezifität](/de/docs/Web/CSS/Guides/Cascade/Specificity), stehen aber in der [CSS-Quellreihenfolge](/de/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts#source_order) weiter hinten und haben deshalb Vorrang. Dadurch wird die [Animation](/de/docs/Web/CSS/Guides/Animations/Using) des Kastens durch die zurückhaltendere Animation `dissolve` ersetzt, die keine vestibulären Beschwerden durch Bewegung auslöst.

### Skalierungsanimation abschwächen

#### HTML

```html
<div class="animation">animated box</div>
```

#### CSS

```css
.animation {
  animation: pulse 1s linear infinite both;
  background-color: purple;
}

/* Tone down the animation to avoid vestibular motion triggers. */
@media (prefers-reduced-motion: reduce) {
  .animation {
    animation: dissolve 4s linear infinite both;
    background-color: green;
    text-decoration: overline;
  }
}
```

```css hidden
.animation {
  color: white;
  font: 1.2em sans-serif;
  width: 10em;
  padding: 1em;
  border-radius: 1em;
  text-align: center;
}

@keyframes pulse {
  0% {
    transform: scale(1);
  }
  25% {
    transform: scale(0.9);
  }
  50% {
    transform: scale(1);
  }
  75% {
    transform: scale(1.1);
  }
  100% {
    transform: scale(1);
  }
}

@keyframes dissolve {
  0% {
    opacity: 1;
  }
  50% {
    opacity: 0.3;
  }
  100% {
    opacity: 1;
  }
}
```

#### Ergebnis

{{EmbedLiveSample("Toning down the animation scaling")}}

Sie können die Einstellung zur Reduzierung von Bewegungen auf [Ihrem Gerät](#benutzereinstellungen) aktivieren, um die Änderung der Skalierungsanimation zu sehen. Dieses Beispiel verwendet die Hintergrundfarbe und die Linie über dem Text, um sichtbar zu machen, wann die Keyframe-Animation als Reaktion auf das Aktivieren oder Deaktivieren der Einstellung wechselt.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- {{HTTPHeader("Sec-CH-Prefers-Reduced-Motion")}}-HTTP-Header als [User Agent Client Hint](/de/docs/Web/HTTP/Guides/Client_hints#user_agent_client_hints)
- [Eine Einführung in die Medienabfrage für reduzierte Bewegungen](https://css-tricks.com/introduction-reduced-motion-media-query/) auf CSS-Tricks (2019)
- [Responsives Design für Bewegung](https://webkit.org/blog/7551/responsive-design-for-motion/) im WebKit Blog (2017)
