---
title: Arrays
slug: Learn_web_development/Core/Scripting/Arrays
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/Strings", "Learn_web_development/Core/Scripting/Test_your_skills/Arrays", "Learn_web_development/Core/Scripting")}}

In dieser Lektion betrachten wir Arrays – eine praktische Möglichkeit, eine Liste von Datenelementen unter einem einzigen Variablennamen zu speichern. Wir sehen uns an, warum das nützlich ist, und untersuchen dann, wie Sie ein [Array](/de/docs/Web/JavaScript/Reference/Global_Objects/Array) erstellen und darin gespeicherte Elemente abrufen, hinzufügen und entfernen können.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>Kenntnisse in <a href="/de/docs/Learn_web_development/Core/Structuring_content">HTML</a> und den <a href="/de/docs/Learn_web_development/Core/Styling_basics">Grundlagen von CSS</a> sowie Vertrautheit mit grundlegenden Datentypen wie Zahlen und Strings, die in früheren Lektionen behandelt wurden.</td>
    </tr>
    <tr>
      <th scope="row">Lernziele:</th>
      <td>
        <ul>
          <li>Was ein Array ist – eine Struktur, die eine Liste von Werten enthält.</li>
          <li>Die Syntax von Arrays – <code>[a, b, c]</code> – und die Syntax für den Zugriff auf Elemente: <code>myArray[x]</code>.</li>
          <li>Das Ändern von Array-Werten mit <code>myArray[x] = y</code>.</li>
          <li>Die Arbeit mit Arrays mithilfe gängiger Properties und Methoden wie <code>length</code>, <code>push()</code>, <code>pop()</code>, <code>join()</code> und <code>split()</code>.</li>
          <li>Fortgeschrittene Array-Methoden wie <code>forEach()</code>, <code>map()</code> und <code>filter()</code>.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Was ist ein Array?

Arrays werden häufig als „listenartige Objekte“ beschrieben. Im Grunde sind sie einzelne Objekte, die mehrere Werte in einer Liste enthalten. Array-Objekte können in Variablen gespeichert und ähnlich wie andere Werte verwendet werden. Der Unterschied besteht darin, dass wir auf jeden Wert in der Liste einzeln zugreifen und die Liste auf nützliche und effiziente Weise verarbeiten können: Wir können sie beispielsweise durchlaufen und für jeden Wert dieselbe Aktion ausführen. Angenommen, wir haben Produkte und ihre Preise in einem Array gespeichert. Dann könnten wir alle Produkte durchlaufen und auf einer Rechnung ausgeben, dabei die Preise addieren und den Gesamtpreis unten auf der Rechnung ausgeben.

Ohne Arrays müssten wir jedes Produkt in einer eigenen Variable speichern und den Code zum Ausgeben und Addieren für jedes Produkt einzeln aufrufen. Das wäre deutlich aufwendiger, weniger effizient und fehleranfälliger. Schon bei 10 Produkten auf einer Rechnung wäre das lästig – aber was wäre bei 100 oder 1000 Produkten? Wir kommen später in diesem Artikel auf dieses Beispiel zurück.

Wie in den vorherigen Artikeln lernen wir die Grundlagen von Arrays kennen, indem wir einige Beispiele in die [Entwicklerkonsole des Browsers](/de/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools) eingeben.

> [!NOTE]
> Das Scrimba-Scrim [Aside: Intro to arrays](https://scrimba.com/frontend-path-c0j/~06e?via=mdn) <sup>[_MDN-Lernpartner_](/de/docs/MDN/Writing_guidelines/Learning_content#partner_links_and_embeds)</sup> bietet eine nützliche interaktive Einführung in Arrays mit Schritt-für-Schritt-Beispielen und einer Aufgabe, mit der Sie Ihr Wissen testen können.

## Arrays erstellen

Arrays bestehen aus eckigen Klammern und Elementen, die durch Kommas getrennt sind.

1. Angenommen, wir möchten eine Einkaufsliste in einem Array speichern. Fügen Sie den folgenden Code in die Konsole ein:

   ```js
   const shopping = ["bread", "milk", "cheese", "hummus", "noodles"];
   console.log(shopping);
   ```

2. Im obigen Beispiel ist jedes Element ein String. In einem Array können wir jedoch verschiedene Datentypen speichern – Strings, Zahlen, Objekte und sogar weitere Arrays. Wir können auch unterschiedliche Datentypen in einem Array mischen: Wir müssen nicht in einem Array ausschließlich Zahlen und in einem anderen ausschließlich Strings speichern. Zum Beispiel:

   ```js
   const sequence = [1, 1, 2, 3, 5, 8, 13];
   const random = ["tree", 795, [0, 1, 2]];
   ```

3. Erstellen Sie einige Beispiel-Arrays, bevor Sie fortfahren.

## Die Länge eines Arrays ermitteln

Die Länge eines Arrays – also die Anzahl seiner Elemente – können Sie auf genau dieselbe Weise ermitteln wie die Länge eines Strings in Zeichen: mit der Property {{jsxref("Array.prototype.length","length")}}. Probieren Sie Folgendes aus:

```js
const shopping = ["bread", "milk", "cheese", "hummus", "noodles"];
console.log(shopping.length); // 5
```

## Auf Array-Elemente zugreifen und sie ändern

Arrays sind [indizierte Sammlungen](/de/docs/Web/JavaScript/Guide/Indexed_collections). Die Elemente eines Arrays sind nummeriert, beginnend bei null. Diese Nummer heißt _Index_ des Elements. Das erste Element hat also den Index 0, das zweite den Index 1 und so weiter. Mit eckigen Klammern und dem Index des Elements können Sie auf einzelne Elemente zugreifen – genauso, wie Sie [auf die Zeichen eines Strings zugegriffen haben](/de/docs/Learn_web_development/Core/Scripting/Useful_string_methods#retrieving_a_specific_string_character).

1. Geben Sie Folgendes in Ihre Konsole ein:

   ```js
   const shopping = ["bread", "milk", "cheese", "hummus", "noodles"];
   console.log(shopping[0]);
   // returns "bread"
   ```

2. Sie können ein Element in einem Array auch ändern, indem Sie ihm einen neuen Wert zuweisen. Probieren Sie Folgendes aus:

   ```js
   const shopping = ["bread", "milk", "cheese", "hummus", "noodles"];
   shopping[0] = "tahini";
   console.log(shopping);
   // shopping will now return [ "tahini", "milk", "cheese", "hummus", "noodles" ]
   ```

   > [!NOTE]
   > Wir haben es bereits erwähnt, aber zur Erinnerung: Bei JavaScript beginnt die Indizierung von Arrays bei null!

3. Ein Array innerhalb eines Arrays heißt mehrdimensionales Array. Auf ein Element in einem solchen verschachtelten Array können Sie zugreifen, indem Sie zwei Paare eckiger Klammern hintereinander verwenden. Um beispielsweise auf eines der Elemente im Array zuzugreifen, das das dritte Element des Arrays `random` ist (siehe vorheriger Abschnitt), könnten wir Folgendes tun:

   ```js
   const random = ["tree", 795, [0, 1, 2]];
   random[2][2];
   ```

4. Versuchen Sie, weitere Änderungen an Ihren Beispiel-Arrays vorzunehmen, bevor Sie fortfahren. Experimentieren Sie ein wenig und sehen Sie, was funktioniert und was nicht.

## Den Index eines Elements in einem Array ermitteln

Wenn Sie den Index eines Elements nicht kennen, können Sie die Methode {{jsxref("Array.prototype.indexOf()","indexOf()")}} verwenden.
Die Methode `indexOf()` nimmt ein Element als Argument entgegen und gibt entweder dessen Index zurück oder `-1`, falls das Element nicht im Array enthalten ist:

```js
const birds = ["Parrot", "Falcon", "Owl"];
console.log(birds.indexOf("Owl")); //  2
console.log(birds.indexOf("Rabbit")); // -1
```

## Elemente hinzufügen

Um ein oder mehrere Elemente am Ende eines Arrays hinzuzufügen, können wir {{jsxref("Array.prototype.push()","push()")}} verwenden. Übergeben Sie dabei die Elemente, die Sie hinzufügen möchten.

```js
const cities = ["Manchester", "Liverpool"];
cities.push("Cardiff");
console.log(cities); // [ "Manchester", "Liverpool", "Cardiff" ]
cities.push("Bradford", "Brighton");
console.log(cities); // [ "Manchester", "Liverpool", "Cardiff", "Bradford", "Brighton" ]
```

Der Methodenaufruf gibt die neue Länge des Arrays zurück. Wenn Sie diese Länge in einer Variablen speichern möchten, könnten Sie Folgendes tun:

```js
const cities = ["Manchester", "Liverpool"];
const newLength = cities.push("Bristol");
console.log(cities); // [ "Manchester", "Liverpool", "Bristol" ]
console.log(newLength); // 3
```

Um ein Element am Anfang des Arrays hinzuzufügen, verwenden Sie {{jsxref("Array.prototype.unshift()","unshift()")}}:

```js
const cities = ["Manchester", "Liverpool"];
cities.unshift("Edinburgh");
console.log(cities); // [ "Edinburgh", "Manchester", "Liverpool" ]
```

## Elemente entfernen

Um das letzte Element aus einem Array zu entfernen, verwenden Sie {{jsxref("Array.prototype.pop()","pop()")}}.

```js
const cities = ["Manchester", "Liverpool"];
cities.pop();
console.log(cities); // [ "Manchester" ]
```

Die Methode `pop()` gibt das entfernte Element zurück. Um dieses Element in einer neuen Variablen zu speichern, könnten Sie Folgendes tun:

```js
const cities = ["Manchester", "Liverpool"];
const removedCity = cities.pop();
console.log(removedCity); // "Liverpool"
```

Um das erste Element aus einem Array zu entfernen, verwenden Sie {{jsxref("Array.prototype.shift()","shift()")}}:

```js
const cities = ["Manchester", "Liverpool"];
cities.shift();
console.log(cities); // [ "Liverpool" ]
```

Wenn Sie den Index eines Elements kennen, können Sie es mit {{jsxref("Array.prototype.splice()","splice()")}} aus dem Array entfernen:

```js
const cities = ["Manchester", "Liverpool", "Edinburgh", "Carlisle"];
const index = cities.indexOf("Liverpool");
if (index !== -1) {
  cities.splice(index, 1);
}
console.log(cities); // [ "Manchester", "Edinburgh", "Carlisle" ]
```

Bei diesem Aufruf von `splice()` gibt das erste Argument an, ab welcher Position Elemente entfernt werden sollen, und das zweite, wie viele Elemente entfernt werden sollen. Sie können also auch mehr als ein Element entfernen:

```js
const cities = ["Manchester", "Liverpool", "Edinburgh", "Carlisle"];
const index = cities.indexOf("Liverpool");
if (index !== -1) {
  cities.splice(index, 2);
}
console.log(cities); // [ "Manchester", "Carlisle" ]
```

## Auf jedes Element zugreifen

Häufig möchten Sie auf jedes Element eines Arrays zugreifen. Dazu können Sie die {{jsxref("Statements/for...of","for...of")}}-Anweisung verwenden:

```js
const birds = ["Parrot", "Falcon", "Owl"];

for (const bird of birds) {
  console.log(bird);
}
```

Manchmal möchten Sie jedes Element eines Arrays auf dieselbe Weise verändern und ein Array mit den veränderten Elementen erhalten. Dazu können Sie {{jsxref("Array.prototype.map()","map()")}} verwenden. Der folgende Code nimmt ein Array aus Zahlen und verdoppelt jede Zahl:

```js
function double(number) {
  return number * 2;
}
const numbers = [5, 2, 7, 6];
const doubled = numbers.map(double);
console.log(doubled); // [ 10, 4, 14, 12 ]
```

Wir übergeben `map()` eine Funktion. `map()` ruft diese Funktion einmal für jedes Element des Arrays auf und übergibt ihr dabei das jeweilige Element. Anschließend fügt es den Rückgabewert jedes Funktionsaufrufs einem neuen Array hinzu und gibt dieses Array schließlich zurück.

Manchmal möchten Sie ein neues Array erstellen, das nur die Elemente des ursprünglichen Arrays enthält, die eine bestimmte Bedingung erfüllen. Dafür können Sie {{jsxref("Array.prototype.filter()","filter()")}} verwenden. Der folgende Code nimmt ein Array aus Strings und gibt ein Array zurück, das nur die Strings mit mehr als 8 Zeichen enthält:

```js
function isLong(city) {
  return city.length > 8;
}
const cities = ["London", "Liverpool", "Totnes", "Edinburgh"];
const longer = cities.filter(isLong);
console.log(longer); // [ "Liverpool", "Edinburgh" ]
```

Wie bei `map()` übergeben wir der Methode `filter()` eine Funktion. `filter()` ruft diese Funktion für jedes Element des Arrays auf und übergibt ihr das jeweilige Element. Wenn die Funktion `true` zurückgibt, wird das Element einem neuen Array hinzugefügt. Schließlich gibt `filter()` das neue Array zurück.

## Zwischen Strings und Arrays umwandeln

Häufig liegen Rohdaten als ein einziger langer String vor. Vielleicht möchten Sie die nützlichen Bestandteile daraus in eine besser verwendbare Form bringen und sie beispielsweise in einer Datentabelle anzeigen. Dazu können wir die Methode {{jsxref("String.prototype.split()","split()")}} verwenden. In ihrer einfachsten Form nimmt sie einen Parameter entgegen – das Zeichen, an dem der String aufgeteilt werden soll – und gibt die Teilstrings zwischen den Trennzeichen als Elemente eines Arrays zurück.

> [!NOTE]
> Technisch gesehen ist dies eine String-Methode und keine Array-Methode. Wir behandeln sie dennoch hier, weil sie gut zum Thema passt.

1. Probieren wir aus, wie das funktioniert. Erstellen Sie zunächst einen String in Ihrer Konsole:

   ```js
   const data = "Manchester,London,Liverpool,Birmingham,Leeds,Carlisle";
   ```

2. Teilen wir ihn nun an jedem Komma auf:

   ```js
   const cities = data.split(",");
   cities;
   ```

3. Ermitteln Sie schließlich die Länge Ihres neuen Arrays und rufen Sie einige Elemente daraus ab:

   ```js
   cities.length;
   cities[0]; // the first item in the array
   cities[1]; // the second item in the array
   cities[cities.length - 1]; // the last item in the array
   ```

4. Mit der Methode {{jsxref("Array.prototype.join()","join()")}} können Sie auch den umgekehrten Weg gehen. Probieren Sie Folgendes aus:

   ```js
   const commaSeparated = cities.join(",");
   commaSeparated;
   ```

5. Eine weitere Möglichkeit, ein Array in einen String umzuwandeln, ist die Methode {{jsxref("Array.prototype.toString()","toString()")}}. `toString()` ist möglicherweise einfacher als `join()`, weil es keinen Parameter benötigt, bietet aber weniger Möglichkeiten. Bei `join()` können Sie unterschiedliche Trennzeichen angeben, während `toString()` immer ein Komma verwendet. (Probieren Sie Schritt 4 mit einem anderen Zeichen als einem Komma aus.)

   ```js
   const dogNames = ["Rocket", "Flash", "Bella", "Slugger"];
   dogNames.toString(); // Rocket,Flash,Bella,Slugger
   ```

## Die Produkte ausgeben

Jetzt sind Sie an der Reihe. In dieser Übung kehren Sie zu dem Beispiel von vorhin zurück: Produktnamen und Preise auf einer Rechnung ausgeben, die Preise addieren und den Gesamtbetrag unten ausgeben. Folgen Sie den Schritten, um die entsprechende Logik zu implementieren.

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Unter dem Kommentar `// Part 1` stehen mehrere Strings, die jeweils einen Produktnamen und einen Preis enthalten, getrennt durch einen Doppelpunkt. Entfernen Sie die Kommentare vor diesen Strings und machen Sie daraus ein Array namens `products`.
3. Beginnen Sie unter dem Kommentar `// Part 2` eine `for...of()`-Schleife, die jedes Element des Arrays `products` durchläuft.
4. Schreiben Sie unter dem Kommentar `// Part 3` eine Codezeile, die das aktuelle Array-Element (`name:price`) in zwei separate Bestandteile aufteilt: den Namen und den Preis. Wenn Sie nicht sicher sind, wie das geht, sehen Sie im Artikel [Nützliche String-Methoden](/de/docs/Learn_web_development/Core/Scripting/Useful_string_methods) nach oder, noch besser, im Abschnitt [Zwischen Strings und Arrays umwandeln](#zwischen_strings_und_arrays_umwandeln) dieses Artikels.
5. In dieser Codezeile müssen Sie außerdem den Preis von einem String in eine Zahl umwandeln. Falls Sie nicht mehr wissen, wie das geht, sehen Sie im [ersten Artikel über Strings](/de/docs/Learn_web_development/Core/Scripting/Strings#numbers_vs._strings) nach.
6. Am Anfang des Codes wird eine Variable namens `total` erstellt und auf `0` gesetzt. Fügen Sie innerhalb der Schleife (unter `// Part 4`) eine Zeile hinzu, die in jedem Schleifendurchlauf den Preis des aktuellen Produkts zu `total` addiert. So wird am Ende der richtige Gesamtbetrag auf der Rechnung ausgegeben. Dafür benötigen Sie möglicherweise einen [Zuweisungsoperator](/de/docs/Learn_web_development/Core/Scripting/Math#assignment_operators).
7. Ändern Sie die Zeile nach `// Part 5` so, dass die Variable `itemText` jeweils den Text „aktueller Produktname — $aktueller Produktpreis“ enthält, beispielsweise „Shoes — $23.99“. So werden für jedes Produkt die richtigen Angaben auf der Rechnung ausgegeben. Hierfür benötigen Sie nur eine einfache String-Verkettung, die Sie aus den bisherigen Lernmaterialien kennen sollten.
8. Fügen Sie schließlich unter dem Kommentar `// Part 6` eine `}` hinzu, um das Ende der `for...of()`-Schleife zu markieren.

Wenn Sie einen Fehler machen, können Sie Ihre Änderungen mit der Schaltfläche _Reset_ im MDN Playground zurücksetzen. Falls Sie nicht weiterkommen, können Sie sich die Lösung unter der Live-Ausgabe ansehen.

```html hidden live-sample___arrays-1
<h2>Live output</h2>

<div class="output">
  <ul></ul>

  <p></p>
</div>
```

```css hidden live-sample___arrays-1
.output {
  min-height: 100px;
}
```

```js live-sample___arrays-1
const list = document.querySelector(".output ul");
const totalBox = document.querySelector(".output p");
let total = 0;
list.textContent = "";
totalBox.textContent = "";
// Part 1
// "Underpants:6.99",
// "Socks:5.99",
// "T-shirt:14.99",
// "Trousers:31.99",
// "Shoes:23.99",

// Part 2

// Part 3

// Part 4

// Part 5
let itemText = 0;

const listItem = document.createElement("li");
listItem.textContent = itemText;
list.appendChild(listItem);

// Part 6

totalBox.textContent = `Total: $${total.toFixed(2)}`;
```

{{ EmbedLiveSample("arrays-1", "100%", 200) }}

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Ihr fertiger JavaScript-Code sollte so aussehen:

```js
const list = document.querySelector(".output ul");
const totalBox = document.querySelector(".output p");
let total = 0;
list.textContent = "";
totalBox.textContent = "";

const products = [
  "Underpants:6.99",
  "Socks:5.99",
  "T-shirt:14.99",
  "Trousers:31.99",
  "Shoes:23.99",
];

for (const product of products) {
  const subArray = product.split(":");
  const name = subArray[0];
  const price = Number(subArray[1]);
  total += price;
  const itemText = `${name} — $${price}`;

  const listItem = document.createElement("li");
  listItem.textContent = itemText;
  list.appendChild(listItem);
}

totalBox.textContent = `Total: $${total.toFixed(2)}`;
```

</details>

## Die letzten fünf Suchanfragen speichern

Machen wir mit einer weiteren Übung weiter.

Array-Methoden wie {{jsxref("Array.prototype.push()","push()")}} und {{jsxref("Array.prototype.pop()","pop()")}} sind nützlich, wenn Sie in einer Web-App eine Liste aktuell aktiver Elemente verwalten. In einer animierten Szene könnten Sie beispielsweise ein Array von Objekten haben, die die momentan angezeigten Hintergrundgrafiken darstellen. Aus Gründen der Performance oder Übersichtlichkeit möchten Sie vielleicht nur 50 davon gleichzeitig anzeigen. Wenn neue Objekte erstellt und dem Array hinzugefügt werden, können ältere daraus entfernt werden, um die gewünschte Anzahl beizubehalten.

In diesem Beispiel zeigen wir eine wesentlich einfachere Anwendung: eine fiktive Suchseite mit einem Suchfeld. Wenn Begriffe in das Suchfeld eingegeben werden, sollen die letzten fünf Suchbegriffe in der Liste erscheinen. Sobald die Anzahl der Begriffe fünf übersteigt, wird jedes Mal, wenn oben ein neuer Begriff hinzugefügt wird, der letzte Begriff entfernt. So werden immer die fünf zuletzt eingegebenen Begriffe angezeigt.

> [!NOTE]
> In einer echten Such-App könnten Sie wahrscheinlich auf frühere Suchbegriffe klicken, um zu den jeweiligen Suchanfragen zurückzukehren, und es würden tatsächliche Suchergebnisse angezeigt! Hier halten wir es zunächst einfach.

Um das Beispiel zu vervollständigen, gehen Sie wie folgt vor:

1. Klicken Sie im folgenden Codeblock auf **„Play“**, um das Beispiel im MDN Playground zu bearbeiten.
2. Fügen Sie unter dem Kommentar `// Part 1` eine Zeile hinzu, die den aktuell in das Suchfeld eingegebenen Wert am Anfang des Arrays einfügt. Sie können diesen Wert mit `searchInput.value` abrufen.
3. Fügen Sie unter dem Kommentar `// Part 2` eine Zeile hinzu, die den Wert am Ende des Arrays entfernt.

Wenn Sie einen Fehler machen, können Sie Ihre Änderungen mit der Schaltfläche _Reset_ im MDN Playground zurücksetzen. Falls Sie nicht weiterkommen, können Sie sich die Lösung unter der Live-Ausgabe ansehen.

```html hidden live-sample___arrays-2
<div class="output">
  <label for="search-box">Enter a search term: </label>
  <input id="search-box" type="search" />
  <button>Search</button>

  <ul></ul>
</div>
```

```css hidden live-sample___arrays-2
.output {
  margin: 1rem;
}
```

```js live-sample___arrays-2
const list = document.querySelector(".output ul");
const searchInput = document.querySelector(".output input");
const searchBtn = document.querySelector(".output button");

list.textContent = "";

const myHistory = [];
const MAX_HISTORY = 5;

searchBtn.addEventListener("click", () => {
  // we will only allow a term to be entered if the search input isn't empty
  if (searchInput.value !== "") {
    // Part 1

    // empty the list so that we don't display duplicate entries
    // the display is regenerated every time a search term is entered.
    list.textContent = "";

    // loop through the array, and display all the search terms in the list
    for (const itemText of myHistory) {
      const listItem = document.createElement("li");
      listItem.textContent = itemText;
      list.appendChild(listItem);
    }

    // If the array length is 5 or more, remove the oldest search term
    if (myHistory.length >= MAX_HISTORY) {
      // Part 2
    }

    // empty the search input and focus it, ready for the next term to be entered
    searchInput.value = "";
    searchInput.focus();
  }
});
```

{{ EmbedLiveSample("arrays-2", "100%", 200) }}

<details>
<summary>Klicken Sie hier, um die Lösung anzuzeigen</summary>

Ihr fertiger JavaScript-Code sollte so aussehen:

```js
const list = document.querySelector(".output ul");
const searchInput = document.querySelector(".output input");
const searchBtn = document.querySelector(".output button");

list.textContent = "";

const myHistory = [];
const MAX_HISTORY = 5;

searchBtn.addEventListener("click", () => {
  // we will only allow a term to be entered if the search input isn't empty
  if (searchInput.value !== "") {
    myHistory.unshift(searchInput.value);

    // empty the list so that we don't display duplicate entries
    // the display is regenerated every time a search term is entered.
    list.textContent = "";

    // loop through the array, and display all the search terms in the list
    for (const itemText of myHistory) {
      const listItem = document.createElement("li");
      listItem.textContent = itemText;
      list.appendChild(listItem);
    }

    // If the array length is 5 or more, remove the oldest search term
    if (myHistory.length >= MAX_HISTORY) {
      myHistory.pop();
    }

    // empty the search input and focus it, ready for the next term to be entered
    searchInput.value = "";
    searchInput.focus();
  }
});
```

</details>

## Zusammenfassung

Nach diesem Artikel werden Sie sicher zustimmen, dass Arrays ausgesprochen nützlich sind. In JavaScript werden sie Ihnen überall begegnen, häufig zusammen mit Schleifen, mit denen dieselbe Aktion für jedes Element eines Arrays ausgeführt wird. Später in diesem Modul erfahren Sie alles über Schleifen.

Im nächsten Artikel finden Sie einige Tests, mit denen Sie überprüfen können, wie gut Sie die Informationen über Arrays verstanden und behalten haben.

## Siehe auch

- {{jsxref("Array")}}
  - : Die Referenzseite zum `Array`-Objekt enthält ausführliche Informationen zu den hier besprochenen Funktionen und vielen weiteren Funktionen von `Array`.

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/Strings", "Learn_web_development/Core/Scripting/Test_your_skills/Arrays", "Learn_web_development/Core/Scripting")}}
