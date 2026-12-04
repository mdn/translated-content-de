---
title: Bereinigung
slug: Glossary/Sanitization
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

**Bereinigung** (Sanitization) ist das Entfernen von Bestandteilen aus einer Eingabezeichenfolge, die für einen Sicherheitsangriff verwendet werden könnten. Im Web bezeichnet dies üblicherweise das Entfernen von Bestandteilen aus einer HTML-haltigen Zeichenfolge, mit denen Angreifer einen {{Glossary("Cross-site_scripting", "Cross-Site-Scripting-Angriff (XSS)")}} ausführen könnten. Dazu gehören Elemente wie {{htmlelement("script")}} und Event-Handler-Attribute wie `onerror`.

Die [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API) bietet integrierte Unterstützung für die Bereinigung von HTML im Web. Entwickler können auch bewährte Bibliotheken von Drittanbietern wie [DOMPurify](https://github.com/cure53/DOMPurify) verwenden. Da eine korrekte Bereinigung schwierig umzusetzen ist, sollten Entwickler in der Regel keine eigene Bereinigungslogik implementieren.

## Siehe auch

- [Bereinigung zum Schutz vor XSS](/de/docs/Web/Security/Attacks/XSS#sanitization)
- [HTML Sanitizer API](/de/docs/Web/API/HTML_Sanitizer_API)
- Verwandte Glossarbegriffe:
  - {{Glossary("Cross-site_scripting", "Cross-Site-Scripting")}}
