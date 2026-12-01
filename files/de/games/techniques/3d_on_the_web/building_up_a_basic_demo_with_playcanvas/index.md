---
title: Eine einfache Demo mit PlayCanvas erstellen
slug: Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

**PlayCanvas** ist eine beliebte 3D-Spiele-Engine für das Web, die Projekte mit [WebGL 2](/de/docs/Web/API/WebGL_API) und [WebGPU](/de/docs/Web/API/WebGPU_API) rendern kann. Sie ist unter der MIT-Lizenz [als Open Source auf GitHub verfügbar](https://github.com/playcanvas/engine) und bietet einen browserbasierten [Editor](https://developer.playcanvas.com/user-manual/editor/) sowie eine gute [Dokumentation](https://developer.playcanvas.com/). Der Editor kann für öffentliche Projekte kostenlos genutzt werden. Daneben gibt es [kostenpflichtige Tarife](https://playcanvas.com/plans), die private Projekte, mehr Speicherplatz und Teamverwaltung ermöglichen.

![PlayCanvas-Website.](playcanvas-cover.png)

## Spiele und Demos

PlayCanvas hat einige bekannte Demos veröffentlicht, die seine Möglichkeiten zeigen.

- [Tanx](https://tanx.io/) ist ein Multiplayer-Panzerspiel, in dem Sie Ihren Panzer steuern und auf andere Spieler schießen können.
- [Swooop](https://playcanv.as/p/JtL2iqIH) ist ein Flugspiel, in dem Sie Ihr Flugzeug über eine magische Insel steuern und dabei Juwelen und Treibstoff sammeln.
- Auch Visualisierungen wie [Star-Lord](https://playcanv.as/p/SA7hVBLt/) und [BMW i8](https://playcanv.as/p/RqJJ9oU9) nutzen die Engine und zeigen, was damit möglich ist.

![Eine Liste von PlayCanvas-Demos: Tanx, Swooop, Star Lord, BMW i8.](playcanvas-demos.png)

> [!NOTE]
> Sehen Sie sich die Liste der [vorgestellten Projekte](https://playcanvas.com/explore) an, um weitere Beispiele zu finden, oder stöbern Sie in den [Engine-Beispielen](https://playcanvas.com/examples/), um einzelne Funktionen in Aktion zu sehen.

## PlayCanvas-Engine

Die für moderne Browser entwickelte [PlayCanvas-Engine](https://github.com/playcanvas/engine) ist eine voll ausgestattete 3D-Spiele-Engine mit Ressourcenverwaltung, einem Entity-Component-System, fortgeschrittenen Grafikfunktionen, einer Physik-Engine (auf Basis von [ammo.js](https://github.com/kripken/ammo.js/)), Audiofunktionen und Möglichkeiten zur Verarbeitung von Eingaben verschiedener Geräte (einschließlich Gamepads).

Die Engine selbst lässt sich als Bibliothek nutzen, indem Sie sie von einem CDN importieren oder mit npm installieren. So können Sie sofort mit dem Programmieren beginnen. PlayCanvas bietet außerdem Wrapper für [React](https://developer.playcanvas.com/user-manual/react/) und [Web Components](https://developer.playcanvas.com/user-manual/web-components/) an, falls Sie Szenen lieber deklarativ erstellen möchten.

Unter [Eine einfache Demo mit der PlayCanvas-Engine erstellen](/de/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas/engine) sehen Sie einige Funktionen in Aktion.

## PlayCanvas-Editor

Statt alles von Grund auf zu programmieren, können Sie den [Online-Editor von PlayCanvas](https://developer.playcanvas.com/user-manual/editor/) verwenden. Damit können Sie Komponenten per Drag-and-drop zu einer Szene hinzufügen und diese in Echtzeit gemeinsam mit anderen bearbeiten. Wenn Sie eher gestalten als programmieren möchten, kann das eine angenehmere Arbeitsumgebung sein.

Weitere Informationen finden Sie unter [Eine einfache Demo mit dem PlayCanvas-Editor erstellen](/de/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas/editor).
