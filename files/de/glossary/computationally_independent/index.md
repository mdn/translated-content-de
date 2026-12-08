---
title: Rechnerisch unabhängig
slug: Glossary/Computationally_independent
l10n:
  sourceCommit: 06a95119a227e3359291881df04b52fe97774f75
---

Ein Eigenschaftswert ist **rechnerisch unabhängig**, wenn er allein anhand des Werts der Eigenschaft auf dem Element und „globaler“ Informationen, die nicht durch CSS geändert werden können, in einen [berechneten Wert](/de/docs/Web/CSS/Guides/Cascade/Property_value_processing#computed_value) umgewandelt werden kann.

Beispielsweise ist `5px` rechnerisch unabhängig, da sich der Wert bei der Umwandlung in einen berechneten Wert nicht ändert. Andere [absolute Längeneinheiten](/de/docs/Web/CSS/Reference/Values/length#absolute_length_units) wie `2cm` oder `1in` sind ebenfalls rechnerisch unabhängig: Ihre Umwandlung beruht lediglich auf der „globalen“ Festlegung, dass `1in` immer `96px` entspricht. Diese Festlegung kann nicht durch CSS geändert werden.

Dagegen sind [relative Längeneinheiten](/de/docs/Web/CSS/Reference/Values/length#relative_length_units) wie `3em`, `45ch` oder `30vi` nicht rechnerisch unabhängig, da sie von einer Schriftgröße oder der Größe des Viewports abhängen. Auch ein Wert mit einer {{cssxref("var()")}}-Funktion ist nicht rechnerisch unabhängig, da er vom Wert einer benutzerdefinierten Eigenschaft abhängt.

## Siehe auch

- {{cssxref("@property/initial-value", "initial-value")}}-Deskriptor von `@property`
- [Rechnerische Unabhängigkeit](https://drafts.css-houdini.org/css-properties-values-api-1/#computationally-independent) in der Spezifikation „CSS Properties and Values API Level 1“
- [CSS-Benutzereigenschaften registrieren](/de/docs/Web/CSS/Guides/Properties_and_values_API/Registering_properties)
