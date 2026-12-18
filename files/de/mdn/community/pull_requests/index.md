---
title: Einreichen und Prüfen von Pull Requests
slug: MDN/Community/Pull_requests
l10n:
  sourceCommit: 98e7116b463d915a006f9e7211f56b1a29b66fb0
---

Dieses Dokument beschreibt, wie Mitwirkende Änderungen an MDN Web Docs vornehmen, wie diese geprüft werden und wie sie auf der Website veröffentlicht werden.
Zu den inhaltlichen Änderungen an MDN Web Docs gehören:

- **Regelmäßige Verbesserungen** an der Dokumentation von APIs und CSS-Eigenschaften sowie Aktualisierungen zu Webplattform-Funktionen und neue Inhalte.
  Diese Arbeiten werden in der Regel von Mitarbeitenden von MDN Web Docs bei Mozilla, Google, Open Web Docs und Samsung, aber auch von Freiwilligen aus der Community durchgeführt.
- **Kleinere Korrekturen** und Aktualisierungen der Website, etwa zur Behebung von Tippfehlern, Grammatikfehlern und fachlichen Ungenauigkeiten.
  Auf solche Probleme stoßen meist Leserinnen und Leser von MDN Web Docs.
- **Behebungen von Fehlern in Inhalten**, die üblicherweise von Freiwilligen vorgenommen werden, um [Issues im Repository `mdn/content`](https://github.com/mdn/content/issues) zu schließen.

Unabhängig von der Art der inhaltlichen Änderung wird sie als Pull Request auf GitHub eingereicht.
Bevor Änderungen auf MDN Web Docs veröffentlicht werden, durchlaufen sie die folgenden Phasen:

1. **Änderungen einreichen:** Als Autorin oder Autor reichen Sie Ihre Änderungen ein, indem Sie einen Pull Request öffnen.
   Weitere Informationen zu unseren Abläufen finden Sie in den Abschnitten [Bevor Sie beginnen](#bevor_sie_beginnen), [Einen Pull Request öffnen](#einen_pull_request_öffnen) und [Nachdem Sie einen Pull Request geöffnet haben](#nachdem_sie_einen_pull_request_geöffnet_haben).
2. **Änderungen prüfen:** Ihre Änderungen werden von MDN-Mitgliedern und Freiwilligen geprüft.
   Weitere Einzelheiten finden Sie im Abschnitt [Prüfprozess für Pull Requests](#prüfprozess_für_pull_requests).
3. **Veröffentlichte Änderungen ansehen:** Inhalte, die in `mdn/content` aktualisiert wurden, erscheinen nach dem Zusammenführen innerhalb eines Tages auf der Website. Dazu wird die Website alle 24 Stunden neu erstellt.

## Änderungen einreichen

### Werte und Mitwirkung

Wir möchten, dass MDN Web Docs eine einladende, freundliche Community ist, auf die wir alle stolz sein können.
Alle Beteiligten müssen unsere [Richtlinien für die Teilnahme an der Community](/de/docs/MDN/Community/Community_Participation_Guidelines) befolgen, die auf den [Richtlinien von Mozilla für die Teilnahme an der Community](https://www.mozilla.org/en-US/about/governance/policies/participation/) beruhen.
Seien Sie höflich und konstruktiv, wenn Sie Pull Requests öffnen, Kommentare zu Prüfungen schreiben oder mit Autorinnen und Autoren von Pull Requests oder anderen Community-Mitgliedern interagieren.
Wenn Sie oder jemand anderes ein Verhalten erlebt haben, das möglicherweise rechtswidrig ist oder dazu führt, dass Sie sich unsicher, nicht willkommen oder unwohl fühlen, bitten wir Sie, [dies zu melden](/de/docs/MDN/Community/Community_Participation_Guidelines#reporting_process).

### Bevor Sie beginnen

Bevor Sie mit der Arbeit an MDN beginnen, lesen Sie bitte die folgenden Empfehlungen und Richtlinien.

**Pull Requests müssen ein bestehendes Issue vollständig oder teilweise beheben.**
Mit dieser Einschränkung möchten wir verhindern, dass Sie eine Aufgabe beginnen, an der möglicherweise bereits jemand anderes arbeitet.
Durchsuchen Sie die Issues und Pull Requests in dem [MDN-Repository](https://github.com/orgs/mdn/repositories), zu dem Sie beitragen möchten, und vergewissern Sie sich, dass Ihre geplante Arbeit nicht bereits von jemand anderem übernommen wurde.
Wenn Sie zum MDN-Projekt beitragen möchten, befinden Sie sich wahrscheinlich in einer der folgenden Situationen:

- **Wenn Sie nach einer Möglichkeit suchen, zum Projekt beizutragen**, finden Sie Aufgaben unter „Issues“ in einem der [MDN-Repositories auf GitHub](https://github.com/orgs/mdn/repositories) (beispielsweise bei den [Issues von `mdn/content`](https://github.com/mdn/content/issues)) und auf unseren [öffentlichen GitHub-Projektboards](https://github.com/orgs/mdn/projects).
  Stellen Sie sicher, dass das Issue niemandem zugewiesen ist und noch niemand einen Pull Request für die Aufgabe geöffnet hat.
  Issues mit dem Label `good first issue` sind ein guter Einstieg.

- **Wenn Sie ein Problem auf MDN gefunden haben**, sollten Sie zuerst ein Issue öffnen.
  **Bevor Sie mit der Arbeit beginnen, muss das Issue eine Antwort von den Verantwortlichen erhalten.** So wissen Sie, dass das Problem, das Sie mit einem Pull Request beheben möchten, bestätigt wurde und Ihr Pull Request angenommen werden kann.
  Weitere Informationen zu Issues finden Sie auf unseren [Community-Seiten zu GitHub-Issues](https://github.com/mdn/mdn/issues/new?labels=proposal%2Cneeds+triage&template=content-or-feature-suggestion.yml&title=Enter+your+proposal+here).

- **Wenn Sie neue Inhalte oder eine neue Funktion vorschlagen möchten**, reichen Sie einen Vorschlag über die [GitHub-Issue-Vorlage](https://github.com/mdn/mdn/issues/new/choose) „New content or feature suggestion“ ein.

Wenn Sie nicht wissen, wo Sie anfangen sollen, wenden Sie sich auf [dem Discord-Server](/discord) an uns und bitten Sie um Rückmeldung.

### Einen Pull Request öffnen

Wenn Sie einen Pull Request öffnen möchten, beachten Sie die folgenden Richtlinien:

- **Prüfen Sie Ihre Änderungen, bevor Sie einen Pull Request öffnen:** Jeder Pull Request muss vor dem Öffnen von einem Menschen geprüft werden. Das gilt auch für Pull Requests, die automatisierte Werkzeuge in Ihrem Auftrag erstellt haben.
  Stellen Sie sicher, dass Sie jede Änderung verstehen und jeglichen Code getestet haben.
- **Halten Sie Pull Requests kurz und beschränken Sie sie auf ein Issue:** Teilen Sie zusammengehörige Änderungen nach Möglichkeit auf mehrere kleine Pull Requests auf.
  Wenn ein Pull Request zu umfangreich wird, können Prüfende ihn schließen und Sie bitten, für jede logisch zusammengehörige Gruppe von Änderungen einen eigenen Pull Request einzureichen.
- **Fügen Sie eine Beschreibung der Änderungen hinzu:** Erklären Sie in Ihren eigenen Worten, was Sie geändert haben und warum.
- **Fügen Sie einen Link zum Issue hinzu, das Sie schließen möchten:** Schreiben Sie in die Beschreibung des Pull Requests „Fixes“, wenn er das Issue vollständig behebt, oder „Relates to“, wenn er mit dem Issue zusammenhängt.
  Weitere Informationen zum Verknüpfen von Issues mit Pull Requests finden Sie in der [GitHub-Dokumentation](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword).
- **Fügen Sie „depends on“** mit einem Link zur Abhängigkeit hinzu, wenn andere Pull Requests zuerst zusammengeführt werden müssen (z. B. Codebeispiele in anderen Repositories).
- **Ergänzen Sie Änderungen an Codebeispielen durch Änderungen am Inhalt:** Das ist wichtig, damit aktualisierte Beispiele korrekt bereitgestellt werden.
  Wenn Ihre inhaltlichen Änderungen beeinflussen, wie Beispiele verwendet werden, sollten Sie auch die zugehörigen Codebeispiele aktualisieren.
- **Fügen Sie eine prüfende Person hinzu:** Wenn Sie bereits wissen, wer Ihren Pull Request prüfen sollte, können Sie diese Person hinzufügen, beispielsweise ein Teammitglied oder eine für das Thema verantwortliche Person.
- **Nehmen Sie keine Änderungen vor, die ausschließlich den Schreibstil betreffen:**
  MDN Web Docs enthält technische Dokumentation. Schlagen Sie daher keine stilistischen Änderungen am Fließtext vor, es sei denn, Sie beheben damit einen Grammatikfehler.
- **Fügen Sie auf Seiten mit einem bestimmten Formatierungsstil nicht unnötig Zeilenumbrüche hinzu und entfernen Sie keine unnötig.**

Wir behalten uns vor, Pull Requests zu schließen, die diese Richtlinien nicht befolgen.

### Nachdem Sie einen Pull Request geöffnet haben

- **Beheben Sie CI-Fehler**, die bei den automatisierten Tests als GitHub Actions auftreten (siehe `.github/workflows`).
  Wenn einer oder mehrere dieser Tests fehlschlagen, liegt es in Ihrer Verantwortung, eine Lösung zu versuchen.
  Wenn Sie nicht wissen, wie Sie die zugrunde liegenden Probleme beheben können, bitten Sie um Hilfe.
- **Lösen Sie Merge-Konflikte** mit dem Hauptbranch; dafür sind Sie verantwortlich.
  Sie können dazu den Branch `mdn/main` in Ihren Branch zusammenführen.
  Weitere Informationen finden Sie in der GitHub-Dokumentation zum [Aktualisieren Ihres Branches](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/keeping-your-pull-request-in-sync-with-the-base-branch#about-keeping-your-pull-request-in-sync).
- **Reagieren Sie auf Rückmeldungen.**
  Seien Sie bereit, Ihren Pull Request anhand der Prüfung zu ändern.
  Wenn nach einer Prüfung die erforderlichen Änderungen ausbleiben, kann der Pull Request geschlossen werden.
- **Haben Sie während der Prüfung Geduld.**
  Die MDN-Organisation erhält viele Pull Requests. Das Team benötigt daher möglicherweise Zeit, um Ihre Beiträge zu prüfen.
- **Öffnen Sie geschlossene Pull Requests nicht erneut.**
  Wenn Sie einen neuen Pull Request erstellen müssen, können Sie darin auf den geschlossenen verweisen.

## Prüfprozess für Pull Requests

Wenn Sie einen Pull Request öffnen, werden anhand einer `CODEOWNERS`-Datei automatisch Prüfende zugewiesen. Wenn Sie die Prüfung durch eine bestimmte Person wünschen, können Sie [manuell eine Prüfung anfordern](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/requesting-a-pull-request-review).
Außerdem versehen wir Pull Requests automatisch mit Labels, um ihre Einordnung zu erleichtern.
Die Verantwortlichen können Pull Requests weiter einordnen und je nach Kontext zusätzliche Labels wie `needs-info` oder `on-hold` hinzufügen.

Wenn Sie einen Pull Request prüfen möchten, aber nicht als prüfende Person eingetragen sind, können Sie sich selbst hinzufügen.
Es ist höflich, zunächst die bereits eingetragenen Prüfenden zu fragen, indem Sie im Pull Request kommentieren, dass Sie eine Prüfung beginnen möchten.

### Prüfende und zugewiesene Personen

Das Team von MDN Web Docs verwendet Prüfende und zugewiesene Personen, um den Status von Pull Requests nachzuverfolgen.

- **Prüfende** bewerten die Änderungen in einem Pull Request und geben der Autorin oder dem Autor Rückmeldung.
- **Zugewiesene Personen** sind dafür verantwortlich, dass ein Pull Request nicht blockiert bleibt.
  Nicht jedem Pull Request ist eine Person zugewiesen. Ist dies jedoch der Fall, sorgt diese Person dafür, dass die Arbeit vorankommt.
  Sie trägt dazu bei, dass die Arbeit abgeschlossen wird: indem sie den Pull Request zusammenführt oder schließt oder selbst die Blockade beseitigt.

Prüfende oder zugewiesene Personen sind dafür verantwortlich, die Änderungen eines Pull Requests zusammenzuführen.

Bevor Sie mit einer Prüfung beginnen, sehen Sie in der Beschreibung des Pull Requests nach, ob eine bestimmte Person ihn prüfen soll.
Vergewissern Sie sich, dass alle Aufgaben der kontinuierlichen Integration (CI) erfolgreich abgeschlossen wurden und keine Merge-Konflikte vorliegen.

Wenn Aufgaben fehlschlagen oder Merge-Konflikte vorliegen, teilen Sie dies der Autorin oder dem Autor mit. Die Behebung liegt in deren Verantwortung.
Sie können die Autorin oder den Autor als **zugewiesene Person** eintragen, um darauf hinzuweisen, dass der Pull Request vor Beginn der Prüfung ihre oder seine Aufmerksamkeit erfordert.
Geben Sie der Person Gelegenheit, um Hilfe zu bitten – insbesondere dann, wenn sie neu zum Projekt beiträgt.

### Einen Pull Request prüfen

Änderungen an Inhalt und Fließtext eines Pull Requests müssen dem [MDN-Leitfaden für den Schreibstil](/de/docs/MDN/Writing_guidelines/Writing_style_guide) entsprechen; Beispielcode muss dem [Leitfaden für den Codestil](/de/docs/MDN/Writing_guidelines/Code_style_guide) folgen.

Wenn Sie einen Pull Request prüfen, sollten Sie:

- **Einen Kommentar** im Pull Request hinterlassen, damit die Autorin oder der Autor weiß, dass Sie ihn gesehen haben und mit der Prüfung beginnen.
  So vermeiden Sie, dass jemand anderes unnötigerweise gleichzeitig eine Prüfung beginnt.
- **Den Umfang Ihrer Prüfung** auf die Änderungen im Pull Request beschränken.
  Eröffnen Sie für weitere Verbesserungen, die nicht Teil des Pull Requests sind, ein Folge-Issue oder einen weiteren Pull Request.
- **Um Hilfe bitten** und das Label `review-help-needed` hinzufügen, wenn Sie bei der Prüfung technische Unterstützung benötigen.
- **Pull Requests mit nicht zusammengehörigen Änderungen schließen**, wenn sie zu komplex sind oder mehrere voneinander unabhängige Änderungen enthalten.
  Bitten Sie die Autorin oder den Autor in solchen Fällen, die Änderungen in kleineren Teilen einzureichen.
- **Um eine Verteilung der Prüfaufgaben bitten**, wenn Sie ausgelastet sind und keine Zeit für die Prüfung haben.
  Erwähnen Sie das Team `@content-reviewers` und fragen Sie, ob jemand anderes die Prüfung übernehmen kann.
- **Nicht zusammenführen, bevor Pull Requests, von denen dieser Pull Request mit „depends on“ abhängt, zusammengeführt wurden.**
- **Pull Requests mit fehlgeschlagenen Tests nicht zusammenführen.**
  Es gehört zur guten [Etikette bei Open-Source-Projekten](/de/docs/MDN/Community/Open_source_etiquette), den Branch `main` stabil zu halten, damit die Arbeit von Mitwirkenden und Verantwortlichen sowie automatisierte Prozesse nicht beeinträchtigt werden.
  Ein instabiler Branch `main` blockiert alle anderen Pull Requests und erschwert es anderen, Beiträge zu prüfen und zusammenzuführen.
  Zudem erhalten Mitwirkende, die Repositories beobachten, viele Benachrichtigungen. Unnötige Meldungen aufgrund fehlgeschlagener Tests können frustrierend sein.
  Wenn Sie nicht wissen, wie Sie fehlgeschlagene Tests beheben können, [bitten Sie um Hilfe](/de/docs/MDN/Community/Communication_channels) oder weisen Sie den Pull Request jemand anderem zu.

Wenn ein Pull Request bis auf kleine Tippfehler oder andere geringfügige Probleme gut aussieht, können Sie diese direkt beheben.
Das ist möglich, sofern der Pull Request [so eingerichtet ist, dass Änderungen durch andere erlaubt sind](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/allowing-changes-to-a-pull-request-branch-created-from-a-fork).
Für kleinere Korrekturen empfehlen sich [Kommentare mit Vorschlägen](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/commenting-on-a-pull-request#adding-comments-to-a-pull-request). Diese können gesammelt und gemeinsam als Commit übernommen werden.

Beim Einreichen Ihrer Prüfung haben Sie drei Möglichkeiten: **freigeben**, **kommentieren** oder **Änderungen anfordern**.
In den folgenden Abschnitten wird erläutert, wann Sie welche Möglichkeit verwenden sollten.

### Änderungen anfordern

Wählen Sie „Änderungen anfordern“, wenn Ihre Rückmeldung _zwingend_ von der Autorin oder dem Autor berücksichtigt und anschließend erneut geprüft werden muss, bevor der Pull Request freigegeben und zusammengeführt werden kann.

#### Kommentieren

Wählen Sie „Kommentieren“, wenn Ihre Rückmeldung nicht kritisch ist und keine erneute Prüfung erfordert.
Sie vertrauen also darauf, dass die Autorin oder der Autor und andere Prüfende eine gute Entscheidung treffen.

#### Freigeben

Wählen Sie „Freigeben“, wenn aus Ihrer Sicht alles in Ordnung und zum Zusammenführen bereit ist.
Nach dem Einreichen Ihrer Prüfung können Sie den Pull Request zusammenführen, sofern keine weiteren Prüfenden beteiligt sind und keine offenen Prüfungskommentare zu klären sind.

#### Was tun, wenn Sie nicht weiterkommen?

Wenn Sie eine inhaltliche Änderung nicht verstehen oder sie Ihnen zu umfangreich und komplex erscheint, geraten Sie nicht in Panik!
Bitten Sie zunächst die Autorin oder den Autor des Pull Requests um weitere Informationen.

Es kommt selten vor, dass Sie ohne Vorwarnung eine umfangreiche, komplexe inhaltliche Änderung prüfen müssen.
Falls es doch geschieht, sollte die Beschreibung des Pull Requests auf ein Issue mit Hintergrundinformationen verweisen.

Wenn Sie weiterhin unsicher sind oder Ihnen der Inhalt verdächtig erscheint, wenden Sie sich an das Team von MDN Web Docs und bitten Sie um Hilfe.

### Richtlinien für Antwortzeiten von Autorinnen, Autoren und Prüfenden

Dieser Abschnitt beschreibt die erwarteten Antwortzeiten: für Autorinnen und Autoren von Pull Requests beim Reagieren auf Prüfungskommentare und für Prüfende bei der Prüfung von Pull Requests.

- **Prüfung:**
  Prüfende sollten die Änderungen innerhalb von zwei Wochen prüfen können.
  Innerhalb der ersten zwei Wochen nach dem Öffnen eines Pull Requests können Prüfende:
  - Einen Kommentar hinterlassen, wann sie mit der Prüfung beginnen können
  - Um technische Unterstützung oder zusätzliche Ressourcen bitten
- **Angeforderte Änderungen bearbeiten:**
  Autorinnen und Autoren von Pull Requests sollten innerhalb von vier Wochen auf die Kommentare antworten oder die beanstandeten Punkte beheben können.
  Wenn dies in dieser Zeit nicht möglich ist, können Prüfende:
  - Die Änderungen selbst als Commit übernehmen und den Pull Request zusammenführen
  - Den Pull Request schließen

### Externe Prüfende

Einige Pull Requests im MDN-Content-Repository beziehen sich auf bestimmte Arbeiten von Browserherstellern oder Organisationen, für die Autorinnen, Autoren und Prüfende festgelegt sind.
In solchen Fällen fügt die Autorin oder der Autor am Ende der Beschreibung des Pull Requests den Benutzernamen der prüfenden Person hinzu, beispielsweise:

```md
reviewer: @jpmedley
```

Wenn Sie eine Prüfungsanfrage erhalten, aber wie oben beschrieben durch eine andere prüfende Person ersetzt wurden, prüfen Sie die Änderungen nicht.
Sobald die in der Beschreibung genannte Person die Änderungen freigegeben hat, wird sie um die gemäß `CODEOWNERS` erforderliche Freigabe bitten.

## Leseliste

Prüfenden empfehlen wir die folgenden Artikel als Hilfe bei häufigen Aufgaben:

- [The Art of Closing](https://blog.jessfraz.com/post/the-art-of-closing/) erläutert, wie Sie einen unvollendeten oder abgelehnten Pull Request schließen.
- [Code Review Guidelines for the Reviewer](https://phauer.com/2018/code-review-guidelines/#code-reviews-guidelines-for-the-reviewer) enthält Beispiele für gute und schlechte Rückmeldungen.
- [How to do a code review](https://google.github.io/eng-practices/review/reviewer/) auf google.github.io/eng-practices.
