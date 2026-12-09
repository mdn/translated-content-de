---
title: Ein Rezept beitragen
slug: Web/CSS/How_to/Layout_cookbook/Contribute_a_recipe
l10n:
  sourceCommit: c2e454dac293b285512568e79cb30ed83f14b327
---

Wenn Sie ein Beispiel zum Layout Cookbook beitragen möchten, erfahren Sie auf dieser Seite, welche Schritte nötig sind, damit Ihr Beispiel veröffentlicht wird.

## Was macht ein gutes Rezept aus?

**Die einfachste mögliche Version eines nützlichen Webdesign-Musters**. Jede CSS-Zeile, die Sie einfügen, sollte dazu beitragen, das Muster zu veranschaulichen. Lassen Sie alles weg, was lediglich dazu dient, das Beispiel schöner aussehen zu lassen. Die Idee ist, dass andere das Muster übernehmen und auf einer Website mit eigenen Stilen verwenden können.

Ein Rezept ist eine Seite im Bereich [CSS-Layout-Cookbook](/de/docs/Web/CSS/How_to/Layout_cookbook) mit einem oder mehreren interaktiven Beispielen. Es sollte die folgenden Bestandteile enthalten:

1. Einführung
2. Anforderungen
3. Rezept
4. Getroffene Entscheidungen
5. Nützliche Fallbacks oder alternative Methoden (falls relevant)
6. Aspekte der Barrierefreiheit (falls relevant)
7. Siehe auch

## Schritte zur Veröffentlichung eines Rezepts

Um ein Rezept zu erstellen und dem CSS-Layout-Cookbook hinzuzufügen, gehen Sie wie folgt vor.

### 1. Ein Muster erstellen

Bevor Sie Ihr Beispiel in ein Rezept umwandeln, erstellen Sie das Muster zunächst als einfache HTML-Seite. Überlegen Sie, was Sie demonstrieren möchten, und halten Sie das Beispiel so einfach wie möglich. Verwenden Sie aussagekräftige Wörter wie „container“ oder „item“, wenn Sie Klassennamen hinzufügen.

Testen Sie HTML und CSS in mehreren Browsern, bei verschiedenen Viewport-Größen und auf unterschiedlichen Geräten. Stellen Sie außerdem sicher, dass alle CSS-Stile den Richtlinien zur Barrierefreiheit entsprechen. Sie können CSS-Eigenschaften mit eingeschränkter Unterstützung verwenden, sollten dies aber auf der Seite erwähnen. In manchen Fällen kann es hilfreich sein, eine zweite Version Ihres Beispiels mit einem Fallback zu erstellen.

### 2. Ihre Seite erstellen

Erstellen Sie eine neue Seite im [Verzeichnis des Layout Cookbooks](https://github.com/mdn/content/tree/main/files/en-us/web/css/how_to/layout_cookbook).
Verwenden Sie unsere [Vorlage für Cookbook-Seiten](https://github.com/mdn/content/blob/main/files/en-us/web/css/how_to/layout_cookbook/contribute_a_recipe/cookbook_template/index.md?plain=1).
Die Vorlage erläutert die Anforderungen an die einzelnen Abschnitte. Weitere Hilfe finden Sie in den anderen Cookbook-Beispielen.

Anhand der interaktiven Beispiele auf Cookbook-Seiten, etwa zum [Zentrieren eines Elements](/de/docs/Web/CSS/How_to/Layout_cookbook/Center_an_element), können Leserinnen und Leser das Ergebnis sehen und den Code im MDN Playground öffnen, um ihn auszuprobieren. Fügen Sie HTML und CSS Ihres Musters als Codeblöcke auf der Seite ein und zeigen Sie das Ergebnis mit dem Makro `{{EmbedLiveSample}}` an. Wie das funktioniert, erfahren Sie unter [Interaktive Beispiele](/de/docs/MDN/Writing_guidelines/Page_structures/Live_samples).

Vergessen Sie nicht, auf der Hauptseite des [Layout Cookbooks](/de/docs/Web/CSS/How_to/Layout_cookbook) einen Link zu Ihrem neuen Rezept hinzuzufügen.

### 3. Einen Pull Request öffnen

Öffnen Sie einen Pull Request (PR) im [MDN-Content-Repository](https://github.com/mdn/content/pulls). Erläutern Sie in Ihrem PR das Muster und was Sie damit demonstrieren. Beachten Sie unsere [Richtlinien zum Öffnen eines Pull Requests](/de/docs/MDN/Community/Pull_requests#open_a_pull_request).

Wenn Sie Fragen haben oder möchten, dass sich jemand Ihre Seite ansieht, kontaktieren Sie uns über einen unserer [Kommunikationskanäle](/de/docs/MDN/Community/Communication_channels).

## Siehe auch

- [Vorlage für Cookbook-Seiten](/de/docs/Web/CSS/How_to/Layout_cookbook/Contribute_a_recipe/Cookbook_template)
- [Interaktive Beispiele](/de/docs/MDN/Writing_guidelines/Page_structures/Live_samples)
