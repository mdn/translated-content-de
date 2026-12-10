---
title: id
slug: Web/Progressive_web_apps/Manifest/Reference/id
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

Der Manifest-Eintrag `id` wird verwendet, um einen eindeutigen Bezeichner für Ihre Webanwendung festzulegen.

## Syntax

```json-nolint
/* Absolute URL */
"id": "https://example.com/myapp"

/* Relative URL */
"id": "myapp/v2"

/* URL with query parameters */
"id": "myapp?version=2&mode=trial"
```

### Werte

- `id`
  - : Eine Zeichenfolge in Form einer URL.
    Die URL muss denselben Ursprung wie die [`start_url`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/start_url) Ihrer Webanwendung haben.
    Wenn `id` eine relative URL ist, wird sie anhand des Ursprungs von `start_url` aufgelöst. Ein Fragment in `id` wird immer ignoriert.
    Wenn `id` nicht angegeben ist oder der Wert in irgendeiner Weise ungültig ist (etwa weil er keine Zeichenfolge oder keine gültige URL ist oder nicht denselben Ursprung wie `start_url` hat), wird der Wert von `start_url` verwendet.

## Beschreibung

Der Manifest-Eintrag `id` dient als eindeutiger Bezeichner für Ihre Webanwendung. Er ermöglicht es Browsern, zwischen verschiedenen Anwendungen zu unterscheiden:

- Wenn ein Browser auf ein App-Manifest mit einer `id` stößt, die keiner bereits installierten Anwendung entspricht, behandelt er das Manifest als Beschreibung einer eigenständigen Anwendung – auch wenn es von derselben URL wie eine andere Anwendung bereitgestellt wird.
- Wenn ein Browser auf ein App-Manifest mit einer `id` stößt, die mit der Kennung einer bereits installierten Anwendung übereinstimmt, behandelt er das neue Manifest als Ersatz für das Manifest der bestehenden Anwendung – auch wenn die Anwendung von einer anderen URL als zuvor bereitgestellt wird.

> [!NOTE]
> Obwohl `id` wie eine URL verarbeitet wird, verweist sie nicht auf eine zugängliche Ressource. Daher muss sie nicht innerhalb des [Geltungsbereichs](/de/docs/Web/Progressive_web_apps/Manifest/Reference/scope) der Anwendung liegen.

Die `id` kann auch von Diensten, die Listen von Webanwendungen zusammenstellen, zur eindeutigen Identifizierung von Anwendungen verwendet werden sowie bei der Installation von Anwendungen als PWAs über das Element {{htmlelement("install")}} oder die Methode [`Navigator.install()`](/de/docs/Web/API/Navigator/install).

### Geben Sie immer eine `id` an

Sie sollten in Ihrem Manifest immer eine `id` angeben, denn:

- Der Browser kann die ID im Manifest finden. Daher sind bei der Installation Ihrer Anwendung über `<install>` oder `install()` keine `manifestId`-Attribute erforderlich.
- Die Kennung der Anwendung bleibt dadurch stabil, wenn sich ihre `start_url` ändert. Enthält das Manifest keine `id`, verwendet der Browser die `start_url` der Anwendung als `id`.

> [!NOTE]
> Zur Fehlersuche können Sie die ID einer Anwendung in den Entwicklertools Ihres Browsers finden: Chrome/Edge und Firefox zeigen die ID einer Anwendung unter _Application_ > _Manifest_ an.

### Hinweise zur Verwendung

Bei der Verwendung des Eintrags `id` sollten Sie einige wichtige Punkte beachten:

- Es wird empfohlen, ein führendes `/` zu verwenden, um `id` als URL-Pfad relativ zum Ursprung anzugeben.
- Da `id` anhand des Ursprungs von `start_url` aufgelöst wird, ergeben Werte wie `../foo`, `foo`, `/foo` und `./foo` denselben Bezeichner relativ zum Ursprung. Wenn `start_url` beispielsweise `https://example.com/app/` ist, werden alle diese `id`-Werte zu `https://example.com/foo/` aufgelöst.
- Beim Auflösen des `id`-Werts gelten die üblichen Regeln für die URL-Kodierung und -Dekodierung.
- Fragmente in `id` werden bei der Verarbeitung entfernt. Wenn `id` beispielsweise auf `foo#bar` gesetzt ist, wird sie als `foo` aufgelöst. Ist `id` nicht definiert und lautet `start_url` `https://example.com/app/#home`, wird `id` entsprechend zu `https://example.com/app/` aufgelöst.
- Query-Parameter in `id` bleiben erhalten und sind im endgültig aufgelösten Bezeichner enthalten.

### So wird `id` aufgelöst

Angenommen, die `start_url` Ihrer Anwendung lautet `https://example.com/my-app/home`. Die folgende Tabelle zeigt, wie verschiedene `id`-Werte im Manifest aufgelöst werden:

| `id` im Manifest              | Aufgelöste `id`                    | Erklärung                                                                                                 |
| ----------------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------- |
| nicht definiert               | `https://example.com/my-app/home`  | Verwendet standardmäßig `start_url`                                                                       |
| `""`                          | `https://example.com/my-app/home`  | Eine leere Zeichenfolge wird zu `start_url` aufgelöst                                                     |
| `/`                           | `https://example.com/`             | URL relativ zum Ursprung                                                                                  |
| `foo?x=y`                     | `https://example.com/foo?x=y`      | Relativer Pfad, der anhand des Ursprungs von `start_url` aufgelöst wird; Query-Parameter bleiben erhalten |
| `foo#heading`                 | `https://example.com/foo`          | Relativer Pfad, der anhand des Ursprungs von `start_url` aufgelöst wird; das Fragment wird entfernt       |
| `https://anothersite.com/foo` | `https://example.com/my-app/home`  | Eine URL mit einem anderen Ursprung ist nicht zulässig; stattdessen wird `start_url` verwendet            |
| `😀`                          | `https://example.com/%F0%9F%98%80` | Nicht-ASCII-Zeichen wird in der URL kodiert                                                               |

## Beispiele

### Eine eigenständige Anwendungsversion erstellen

Angenommen, Sie erstellen eine Webanwendung mit folgendem Manifest:

```json
{
  "name": "My Weather Application",
  "id": "https://example.com/weatherapp/v1",
  "start_url": "https://example.com/app"
}
```

Wenn Sie später eine weitere Version dieser Anwendung mit wesentlichen Änderungen erstellen und möchten, dass sie als andere Anwendung behandelt wird, können Sie das Manifest wie folgt angeben:

```json
{
  "name": "My Weather Application",
  "id": "https://example.com/weatherapp/v2",
  "start_url": "https://example.com/app"
}
```

Obwohl beide Manifestdateien von derselben URL bereitgestellt werden, behandeln Browser das neue Manifest in diesem Fall als Beschreibung einer eigenständigen Anwendung, weil sich die `id` unterscheidet. Dadurch können Benutzer beide Versionen gleichzeitig installiert haben.

### Eine bestehende Anwendung aktualisieren

Angenommen, Sie stellen eine Webanwendung mit folgendem Manifest bereit:

```json
{
  "name": "My Weather Application",
  "id": "https://example.com/weatherapp/",
  "start_url": "https://example.com/old-app"
}
```

Später entscheiden Sie jedoch, die Anwendung unter einen anderen Pfad zu verschieben. Dann aktualisieren Sie das Manifest wie folgt:

```json
{
  "name": "My Weather Application",
  "id": "https://example.com/weatherapp/",
  "start_url": "https://example.com/new-app"
}
```

Browser behandeln dieses neue Manifest als Aktualisierung der bestehenden Anwendung, weil die `id`-Werte übereinstimmen. In diesem Fall erhalten Benutzer eine Aktualisierung ihrer bestehenden Anwendung, statt zur Installation einer neuen Anwendung aufgefordert zu werden.

## Spezifikationen

{{Specifications}}

## Browser-Kompatibilität

{{Compat}}

## Siehe auch

- Manifest-Eintrag [`scope`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/scope)
- Manifest-Eintrag [`start_url`](/de/docs/Web/Progressive_web_apps/Manifest/Reference/start_url)
