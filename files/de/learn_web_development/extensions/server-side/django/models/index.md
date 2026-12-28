---
title: "Django-Tutorial Teil 3: Modelle verwenden"
short-title: "3: Modelle"
slug: Learn_web_development/Extensions/Server-side/Django/Models
l10n:
  sourceCommit: 5ba5ad1d54b4df9e5acb084351cc1f99e09e1e47
---

{{PreviousMenuNext("Learn_web_development/Extensions/Server-side/Django/skeleton_website", "Learn_web_development/Extensions/Server-side/Django/Admin_site", "Learn_web_development/Extensions/Server-side/Django")}}

Dieser Artikel zeigt, wie Sie Modelle für die LocalLibrary-Website definieren. Er erklärt, was ein Modell ist, wie es deklariert wird und welche wichtigen Feldtypen es gibt. Außerdem stellt er kurz einige der wichtigsten Möglichkeiten vor, auf Modelldaten zuzugreifen.

<table>
  <tbody>
    <tr>
      <th scope="row">Voraussetzungen:</th>
      <td>
        <a href="/de/docs/Learn_web_development/Extensions/Server-side/Django/skeleton_website">Django-Tutorial Teil 2: Eine Grundstruktur für die Website erstellen</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Lernziel:</th>
      <td>
        <p>
          Sie können eigene Modelle entwerfen und erstellen und dafür geeignete Felder auswählen.
        </p>
      </td>
    </tr>
  </tbody>
</table>

## Überblick

Django-Webanwendungen greifen über Python-Objekte, sogenannte Modelle, auf Daten zu und verwalten sie darüber. Modelle definieren die _Struktur_ der gespeicherten Daten, einschließlich der Feld_typen_ und gegebenenfalls ihrer maximalen Länge, Standardwerte, Auswahlmöglichkeiten, Hilfetexte für die Dokumentation, Beschriftungen für Formulare usw. Die Definition eines Modells ist unabhängig von der zugrunde liegenden Datenbank — Sie können im Rahmen Ihrer Projekteinstellungen eine von mehreren Datenbanken auswählen. Sobald Sie sich für eine Datenbank entschieden haben, müssen Sie nicht mehr direkt mit ihr kommunizieren: Sie schreiben lediglich die Modellstruktur und den übrigen Code, und Django übernimmt die Arbeit der Datenbankkommunikation.

Dieses Tutorial zeigt, wie Sie die Modelle für die Beispielwebsite [LocalLibrary](/de/docs/Learn_web_development/Extensions/Server-side/Django/Tutorial_local_library_website) definieren und darauf zugreifen.

## Die LocalLibrary-Modelle entwerfen

Bevor Sie mit der Programmierung der Modelle beginnen, lohnt es sich, einige Minuten darüber nachzudenken, welche Daten gespeichert werden müssen und welche Beziehungen zwischen den verschiedenen Objekten bestehen.

Wir wissen, dass wir Informationen über Bücher speichern müssen (Titel, Zusammenfassung, Autor, Sprache, Kategorie, ISBN) und dass möglicherweise mehrere Exemplare verfügbar sind (jeweils mit einer global eindeutigen ID, einem Verfügbarkeitsstatus usw.). Eventuell müssen wir mehr Informationen über einen Autor als nur seinen Namen speichern; außerdem kann es mehrere Autoren mit gleichen oder ähnlichen Namen geben. Die Informationen sollen sich nach Buchtitel, Autor, Sprache und Kategorie sortieren lassen.

Beim Entwurf Ihrer Modelle ist es sinnvoll, für jedes „Objekt“ (eine Gruppe zusammengehöriger Informationen) ein eigenes Modell anzulegen. In diesem Fall sind Bücher, Buchexemplare und Autoren die naheliegenden Objekte.

Sie können auch Modelle verwenden, um Auswahlmöglichkeiten darzustellen (etwa die Einträge einer Dropdown-Liste), statt die Auswahlmöglichkeiten fest in die Website einzuprogrammieren. Das empfiehlt sich, wenn nicht alle Möglichkeiten von Anfang an bekannt sind oder sie sich ändern können. Naheliegende Kandidaten für solche Modelle sind hier das Buchgenre (etwa Science-Fiction oder französische Lyrik) und die Sprache (etwa Englisch, Französisch oder Japanisch).

Nachdem wir uns für unsere Modelle und Felder entschieden haben, müssen wir über die Beziehungen zwischen ihnen nachdenken. Mit Django können Sie Eins-zu-eins- (`OneToOneField`), Eins-zu-viele- (`ForeignKey`) und Viele-zu-viele-Beziehungen (`ManyToManyField`) definieren.

Das folgende UML-Assoziationsdiagramm zeigt vor diesem Hintergrund die Modelle, die wir in diesem Fall definieren werden (als Kästen).

![UML-Diagramm der LocalLibrary-Modelle mit festgelegter Kardinalität für Author innerhalb der Book-Klasse](local_library_model_uml.svg)

Wir haben Modelle für das Buch (die allgemeinen Angaben zum Buch), das Buchexemplar (den Status eines bestimmten physischen Exemplars im System) und den Autor erstellt. Wir haben uns außerdem für ein Modell für das Genre entschieden, damit Werte über die Administrationsoberfläche erstellt und ausgewählt werden können. Für `BookInstance:status` haben wir uns gegen ein eigenes Modell entschieden: Die Werte (`LoanStatus`) sind fest im Code hinterlegt, weil wir nicht erwarten, dass sie sich ändern. In jedem Kasten sehen Sie den Namen des Modells, die Namen und Typen seiner Felder sowie seine Methoden und deren Rückgabetypen.

Das Diagramm zeigt auch die Beziehungen zwischen den Modellen und ihre _Kardinalitäten_. Die Zahlen im Diagramm geben an, wie viele Instanzen eines Modells in einer Beziehung mindestens und höchstens vorkommen können. Die Verbindungslinie zwischen den Kästen zeigt beispielsweise, dass Book und Genre miteinander in Beziehung stehen. Die Zahlen nahe dem Genre-Modell zeigen, dass ein Buch mindestens ein Genre haben muss, aber beliebig viele haben kann. Die Zahlen am anderen Ende der Linie neben dem Book-Modell zeigen, dass einem Genre kein, ein oder mehrere Bücher zugeordnet sein können.

> [!NOTE]
> Der nächste Abschnitt bietet eine kurze Einführung in die Definition und Verwendung von Modellen. Überlegen Sie beim Lesen, wie wir die einzelnen Modelle aus dem obigen Diagramm erstellen werden.

## Einführung in Modelle

Dieser Abschnitt gibt einen kurzen Überblick darüber, wie ein Modell definiert wird, und stellt einige der wichtigsten Felder und Feldargumente vor.

### Modelldefinition

Modelle werden normalerweise in der Datei **models.py** einer Anwendung definiert. Sie sind Unterklassen von `django.db.models.Model` und können Felder, Methoden und Metadaten enthalten. Der folgende Codeausschnitt zeigt ein „typisches“ Modell namens `MyModelName`:

```python
from django.db import models
from django.urls import reverse

class MyModelName(models.Model):
    """A typical class defining a model, derived from the Model class."""

    # Fields
    my_field_name = models.CharField(max_length=20, help_text='Enter field documentation')
    # …

    # Metadata
    class Meta:
        ordering = ['-my_field_name']

    # Methods
    def get_absolute_url(self):
        """Returns the URL to access a particular instance of MyModelName."""
        return reverse('model-detail-view', args=[str(self.id)])

    def __str__(self):
        """String for representing the MyModelName object (in Admin site etc.)."""
        return self.my_field_name
```

In den folgenden Abschnitten betrachten wir die einzelnen Bestandteile des Modells genauer:

#### Felder

Ein Modell kann beliebig viele Felder beliebiger Typen haben. Jedes Feld entspricht einer Datenspalte, die wir in einer unserer Datenbanktabellen speichern möchten. Jeder Datenbankeintrag (jede Zeile) enthält für jedes Feld einen Wert. Sehen wir uns das folgende Beispiel an:

```python
my_field_name = models.CharField(max_length=20, help_text='Enter field documentation')
```

Unser Beispiel hat ein einzelnes Feld namens `my_field_name` vom Typ `models.CharField`. Das bedeutet, dass dieses Feld Zeichenfolgen aus alphanumerischen Zeichen enthält. Feldtypen werden mithilfe bestimmter Klassen festgelegt. Diese bestimmen, welcher Datentyp zum Speichern der Daten in der Datenbank verwendet wird und nach welchen Kriterien Werte aus einem HTML-Formular validiert werden (also was als gültiger Wert gilt). Feldtypen können außerdem Argumente entgegennehmen, die genauer festlegen, wie ein Feld gespeichert oder verwendet wird. In diesem Fall übergeben wir unserem Feld zwei Argumente:

- `max_length=20` — Gibt an, dass ein Wert in diesem Feld höchstens 20 Zeichen lang sein darf.
- `help_text='Enter field documentation'` — Ein hilfreicher Text, der in einem Formular angezeigt werden kann, damit Benutzer verstehen, wofür das Feld verwendet wird.

Über den Feldnamen wird in Abfragen und Templates auf das Feld verwiesen.
Felder haben außerdem eine Beschriftung, die mit dem Argument `verbose_name` festgelegt wird (dessen Standardwert `None` ist).
Wenn `verbose_name` nicht gesetzt ist, wird die Beschriftung aus dem Feldnamen gebildet: Unterstriche werden durch Leerzeichen ersetzt und der erste Buchstabe wird großgeschrieben. Beispielsweise hätte das Feld `my_field_name` in Formularen standardmäßig die Beschriftung _My field name_.

Die Reihenfolge, in der Felder deklariert werden, beeinflusst ihre standardmäßige Reihenfolge, wenn ein Modell in einem Formular dargestellt wird (etwa auf der Administrationswebsite). Diese Reihenfolge kann jedoch überschrieben werden.

##### Häufig verwendete Feldargumente

Die folgenden Argumente können bei vielen oder den meisten Feldtypen verwendet werden:

- [help_text](https://docs.djangoproject.com/en/6.1/ref/models/fields/#help-text): Stellt wie oben beschrieben einen Hilfetext für HTML-Formulare bereit, etwa auf der Administrationswebsite.
- [verbose_name](https://docs.djangoproject.com/en/6.1/ref/models/fields/#verbose-name): Ein für Menschen lesbarer Feldname, der in Feldbeschriftungen verwendet wird. Wenn er nicht angegeben wird, leitet Django den Standardnamen aus dem Feldnamen ab.
- [default](https://docs.djangoproject.com/en/6.1/ref/models/fields/#default): Der Standardwert des Feldes. Dies kann ein Wert oder ein aufrufbares Objekt sein. Im letzteren Fall wird das Objekt jedes Mal aufgerufen, wenn ein neuer Datensatz erstellt wird.
- [null](https://docs.djangoproject.com/en/6.1/ref/models/fields/#null): Wenn `True`, speichert Django leere Werte bei geeigneten Feldern als `NULL` in der Datenbank (ein `CharField` speichert stattdessen eine leere Zeichenfolge). Der Standardwert ist `False`.
- [blank](https://docs.djangoproject.com/en/6.1/ref/models/fields/#blank): Wenn `True`, darf das Feld in Formularen leer bleiben. Der Standardwert ist `False`. In diesem Fall verlangt Djangos Formularvalidierung die Eingabe eines Wertes. Dies wird häufig zusammen mit `null=True` verwendet, damit die Datenbank erlaubte leere Werte auch angemessen darstellen kann.
- [choices](https://docs.djangoproject.com/en/6.1/ref/models/fields/#choices): Eine Gruppe von Auswahlmöglichkeiten für dieses Feld. Wird dieses Argument angegeben, ist das zugehörige Standard-Formular-Widget anstelle eines Textfelds ein Auswahlfeld mit diesen Möglichkeiten.
- [unique](https://docs.djangoproject.com/en/6.1/ref/models/fields/#unique):
  Wenn `True`, muss der Feldwert in der Datenbank eindeutig sein.
  Damit lässt sich verhindern, dass Felder, deren Werte nicht identisch sein dürfen, doppelt vorkommen.
  Der Standardwert ist `False`.
- [primary_key](https://docs.djangoproject.com/en/6.1/ref/models/fields/#primary-key):
  Wenn `True`, wird das betreffende Feld zum Primärschlüssel des Modells. Ein Primärschlüssel ist eine besondere Datenbankspalte, mit der sich jeder Datensatz einer Tabelle eindeutig identifizieren lässt.
  Wenn kein Feld als Primärschlüssel festgelegt wird, fügt Django automatisch ein entsprechendes Feld hinzu.
  Der Typ automatisch erstellter Primärschlüsselfelder kann für jede App in [`AppConfig.default_auto_field`](https://docs.djangoproject.com/en/6.1/ref/applications/#django.apps.AppConfig.default_auto_field) oder global über die Einstellung [`DEFAULT_AUTO_FIELD`](https://docs.djangoproject.com/en/6.1/ref/settings/#std-setting-DEFAULT_AUTO_FIELD) festgelegt werden.

  > [!NOTE]
  > Der Primärschlüsseltyp ist [BigAutoField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#bigautofield). Dies ist seit Django 6.0 der Standardwert der Einstellung `DEFAULT_AUTO_FIELD`.
  > Deshalb wird er in der Datei **/catalog/apps.py** der LocalLibrary nicht ausdrücklich festgelegt:
  >
  > ```python
  > class CatalogConfig(AppConfig):
  >     name = 'catalog'
  > ```

Es gibt viele weitere Optionen. Die [vollständige Liste der Feldoptionen](https://docs.djangoproject.com/en/6.1/ref/models/fields/#field-options) finden Sie in der Django-Dokumentation.

##### Häufig verwendete Feldtypen

Die folgende Liste beschreibt einige der am häufigsten verwendeten Feldtypen.

- [CharField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#django.db.models.CharField) wird für kurze bis mittellange Zeichenfolgen mit festgelegter Maximallänge verwendet. Sie müssen `max_length` für die zu speichernden Daten angeben.
- [TextField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#django.db.models.TextField) wird für lange Zeichenfolgen beliebiger Länge verwendet. Sie können `max_length` für das Feld angeben; dieser Wert wird jedoch nur bei der Darstellung in Formularen berücksichtigt und nicht auf Datenbankebene erzwungen.
- [IntegerField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#django.db.models.IntegerField) speichert ganzzahlige Werte und validiert Formulareingaben als ganze Zahlen.
- [DateField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#datefield) und [DateTimeField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#datetimefield) speichern beziehungsweise repräsentieren Datums- und Datums-/Zeitangaben (als Python-Objekte vom Typ `datetime.date` beziehungsweise `datetime.datetime`). Für diese Felder können Sie zusätzlich die einander ausschließenden Parameter `auto_now=True` (setzt das Feld bei jedem Speichern des Modells auf das aktuelle Datum), `auto_now_add` (setzt das Datum nur bei der erstmaligen Erstellung des Modells) und `default` (legt ein Standarddatum fest, das Benutzer überschreiben können) angeben.
- [EmailField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#emailfield) wird verwendet, um E-Mail-Adressen zu speichern und zu validieren.
- [FileField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#filefield) und [ImageField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#imagefield) werden zum Hochladen von Dateien beziehungsweise Bildern verwendet. `ImageField` prüft zusätzlich, ob die hochgeladene Datei ein Bild ist. Mit Parametern lässt sich festlegen, wie und wo die hochgeladenen Dateien gespeichert werden.
- [AutoField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#autofield) ist ein spezieller Typ von `IntegerField`, dessen Wert automatisch erhöht wird. Wenn Sie keinen Primärschlüssel ausdrücklich festlegen, wird Ihrem Modell automatisch einer dieses Typs hinzugefügt.
- [ForeignKey](https://docs.djangoproject.com/en/6.1/ref/models/fields/#foreignkey) wird verwendet, um eine Eins-zu-viele-Beziehung zu einem anderen Datenbankmodell festzulegen (beispielsweise hat ein Auto einen Hersteller, aber ein Hersteller kann viele Autos bauen). Die „Eins“-Seite der Beziehung ist das Modell, das den „Schlüssel“ enthält; Modelle mit einem „Fremdschlüssel“, der auf diesen „Schlüssel“ verweist, stehen auf der „Viele“-Seite.
- [ManyToManyField](https://docs.djangoproject.com/en/6.1/ref/models/fields/#manytomanyfield) wird verwendet, um eine Viele-zu-viele-Beziehung festzulegen (beispielsweise kann ein Buch mehreren Genres angehören und jedes Genre mehrere Bücher enthalten). In unserer Bibliotheksanwendung verwenden wir solche Felder ganz ähnlich wie `ForeignKeys`. Sie können aber auch auf komplexere Weise eingesetzt werden, um Beziehungen zwischen Gruppen zu beschreiben. Sie verfügen über den Parameter `on_delete`, der festlegt, was beim Löschen des zugehörigen Datensatzes geschieht (beispielsweise würde `models.SET_NULL` den Wert auf `NULL` setzen).

Es gibt viele weitere Feldtypen, darunter Felder für unterschiedliche Zahlenarten (große und kleine ganze Zahlen sowie Gleitkommazahlen), boolesche Werte, URLs, Slugs, eindeutige IDs und weitere zeitbezogene Informationen (Zeitspannen, Uhrzeiten usw.). Die [vollständige Liste](https://docs.djangoproject.com/en/6.1/ref/models/fields/#field-types) finden Sie in der Django-Dokumentation.

#### Metadaten

Sie können Metadaten auf Modellebene deklarieren, indem Sie wie gezeigt `class Meta` definieren.

```python
class Meta:
    ordering = ['-my_field_name']
```

Eine besonders nützliche Funktion dieser Metadaten ist die Steuerung der _standardmäßigen Sortierung_ der Datensätze, die bei einer Abfrage des Modelltyps zurückgegeben werden. Dazu geben Sie dem Attribut `ordering` eine Liste von Feldnamen in der gewünschten Sortierreihenfolge, wie oben gezeigt. Die Sortierung hängt vom Feldtyp ab: Zeichenfelder werden alphabetisch, Datumsfelder chronologisch sortiert. Wie oben gezeigt, können Sie einem Feldnamen ein Minuszeichen (-) voranstellen, um die Sortierreihenfolge umzukehren.

Wenn wir Bücher beispielsweise standardmäßig folgendermaßen sortieren:

```python
ordering = ['title', '-publish_date']
```

werden sie zunächst alphabetisch nach Titel von A bis Z sortiert und innerhalb jedes Titels anschließend nach Veröffentlichungsdatum, vom neuesten zum ältesten.

Ein weiteres häufig verwendetes Attribut ist `verbose_name`. Es legt einen ausführlichen Namen für die Klasse im Singular und Plural fest:

```python
verbose_name = 'BetterName'
```

Mit Klassenmetadaten können Sie neue „Zugriffsberechtigungen“ für das Modell erstellen und anwenden (Standardberechtigungen werden automatisch angewendet), die Sortierung anhand eines anderen Feldes ermöglichen, [Constraints](https://docs.djangoproject.com/en/6.1/ref/models/constraints/) für mögliche Werte gespeicherter Daten definieren oder die Klasse als „abstrakt“ deklarieren. Eine abstrakte Klasse ist eine Basisklasse, für die sich keine Datensätze erstellen lassen; stattdessen werden andere Modelle von ihr abgeleitet.

Viele der anderen Metadatenoptionen steuern, welche Datenbank für das Modell verwendet werden muss und wie die Daten gespeichert werden. Sie sind vor allem dann nützlich, wenn Sie ein Modell einer bestehenden Datenbank zuordnen müssen.

Die vollständige Liste der Metadatenoptionen finden Sie unter [Optionen für Modellmetadaten](https://docs.djangoproject.com/en/6.1/ref/models/options/) (Django-Dokumentation).

#### Methoden

Ein Modell kann auch Methoden enthalten.

**Sie sollten in jedem Modell zumindest die Python-Standardmethode `__str__()` definieren, die für jedes Objekt eine für Menschen lesbare Zeichenfolge zurückgibt.** Diese Zeichenfolge repräsentiert einzelne Datensätze auf der Administrationswebsite und überall sonst, wo auf eine Modellinstanz verwiesen werden muss. Häufig gibt die Methode den Wert eines Titel- oder Namensfeldes des Modells zurück.

```python
def __str__(self):
    return self.my_field_name
```

Eine weitere häufig verwendete Methode in Django-Modellen ist `get_absolute_url()`. Sie gibt eine URL zurück, unter der ein einzelner Modelldatensatz auf der Website angezeigt wird. Wenn Sie diese Methode definieren, fügt Django auf den Bearbeitungsseiten für Modelldatensätze in der Administrationsoberfläche automatisch eine Schaltfläche „View on Site“ hinzu. Ein typisches Muster für `get_absolute_url()` sieht so aus:

```python
def get_absolute_url(self):
    """Returns the URL to access a particular instance of the model."""
    return reverse('model-detail-view', args=[str(self.id)])
```

> [!NOTE]
> Wenn Sie URLs wie `/my-application/my-model-name/2` verwenden möchten, um einzelne Datensätze Ihres Modells anzuzeigen (wobei „2“ die `id` eines bestimmten Datensatzes ist), müssen Sie eine URL-Zuordnung erstellen. Diese übergibt die Anfrage und die ID an eine „Modelldetailansicht“, die den Datensatz anzeigt. Die obige Funktion `reverse()` kann Ihre URL-Zuordnung (im Beispiel mit dem Namen _'model-detail-view'_) umkehren, um eine URL im richtigen Format zu erstellen.
>
> Damit das funktioniert, müssen Sie außerdem noch die URL-Zuordnung, die Ansicht und das Template schreiben.

Sie können beliebige weitere Methoden definieren und aus Ihrem Code oder Ihren Templates aufrufen, sofern sie keine Parameter entgegennehmen.

### Modelle verwalten

Sobald Sie Ihre Modellklassen definiert haben, können Sie damit Datensätze erstellen, aktualisieren oder löschen sowie Abfragen ausführen, um alle Datensätze oder bestimmte Teilmengen abzurufen. Wie das geht, zeigen wir später im Tutorial, wenn wir unsere Ansichten definieren. Hier zunächst eine kurze Zusammenfassung.

#### Datensätze erstellen und ändern

Um einen Datensatz zu erstellen, können Sie eine Instanz des Modells definieren und anschließend `save()` aufrufen.

```python
# Create a new record using the model's constructor.
record = MyModelName(my_field_name="Instance #1")

# Save the object into the database.
record.save()
```

> [!NOTE]
> Wenn Sie kein Feld als `primary_key` deklariert haben, erhält der neue Datensatz automatisch einen Primärschlüssel mit dem Feldnamen `id`. Wenn Sie dieses Feld nach dem Speichern des obigen Datensatzes abfragen, hat es den Wert 1.

Auf die Felder des neuen Datensatzes können Sie mit der Punktsyntax zugreifen und ihre Werte ändern. Um geänderte Werte in der Datenbank zu speichern, müssen Sie `save()` aufrufen.

```python
# Access model field values using Python attributes.
print(record.id) # should return 1 for the first record.
print(record.my_field_name) # should print 'Instance #1'

# Change record by modifying the fields, then calling save().
record.my_field_name = "New Instance Name"
record.save()
```

#### Nach Datensätzen suchen

Über das von der Basisklasse bereitgestellte Attribut `objects` eines Modells können Sie nach Datensätzen suchen, die bestimmte Kriterien erfüllen.

> [!NOTE]
> Es kann etwas verwirrend sein, die Suche nach Datensätzen anhand „abstrakter“ Modell- und Feldnamen zu erklären. Im Folgenden verwenden wir daher ein `Book`-Modell mit den Feldern `title` und `genre`. Das Genre ist ebenfalls ein Modell und besitzt ein einzelnes Feld namens `name`.

Mit `objects.all()` können wir alle Datensätze eines Modells als `QuerySet` abrufen. Ein `QuerySet` ist ein iterierbares Objekt: Es enthält mehrere Objekte, die wir nacheinander durchlaufen können.

```python
all_books = Book.objects.all()
```

Mit Djangos Methode `filter()` können wir das zurückgegebene `QuerySet` so filtern, dass ein bestimmtes **Text-** oder **Zahlenfeld** bestimmte Kriterien erfüllt. Um beispielsweise nach Büchern zu suchen, deren Titel „wild“ enthält, und sie anschließend zu zählen, könnten wir Folgendes tun:

```python
wild_books = Book.objects.filter(title__contains='wild')
number_wild_books = wild_books.count()
```

Das Feld, mit dem verglichen wird, und die Art des Vergleichs werden im Namen des Filterparameters im Format `field_name__match_type` angegeben. Beachten Sie den _doppelten Unterstrich_ zwischen `title` und `contains`. Im obigen Beispiel filtern wir `title` mit einem Vergleich, der zwischen Groß- und Kleinschreibung unterscheidet. Es gibt viele weitere Vergleichsarten: `icontains` (ohne Unterscheidung zwischen Groß- und Kleinschreibung), `iexact` (exakte Übereinstimmung ohne Unterscheidung zwischen Groß- und Kleinschreibung), `exact` (exakte Übereinstimmung mit Unterscheidung zwischen Groß- und Kleinschreibung) sowie `in`, `gt` (größer als), `startswith` usw. Die [vollständige Liste finden Sie hier](https://docs.djangoproject.com/en/6.1/ref/models/querysets/#field-lookups).

Manchmal müssen Sie nach einem Feld filtern, das eine Eins-zu-viele-Beziehung zu einem anderen Modell definiert, etwa einem `ForeignKey`. In diesem Fall können Sie mit weiteren doppelten Unterstrichen auf Felder des zugehörigen Modells zugreifen.
Um beispielsweise nach Büchern zu filtern, deren Genre einem bestimmten Muster entspricht, greifen Sie wie folgt über das Feld `genre` auf `name` zu:

```python
# Will match on: Fiction, Science fiction, non-fiction etc.
books_containing_genre = Book.objects.filter(genre__name__icontains='fiction')
```

> [!NOTE]
> Mit doppelten Unterstrichen (`__`) können Sie beliebig viele Ebenen von Beziehungen (`ForeignKey`/`ManyToManyField`) durchlaufen.
> Bei einem `Book`, dessen unterschiedliche Typen über eine weitere Beziehung zu einem „Einband“ definiert sind, könnte ein Parametername beispielsweise so aussehen: `type__cover__name__exact='hard'`.

Mit Abfragen lässt sich noch viel mehr tun: Sie können beispielsweise von zugehörigen Modellen aus in umgekehrter Richtung suchen, Filter verketten oder eine kleinere Auswahl an Werten zurückgeben. Weitere Informationen finden Sie unter [Abfragen erstellen](https://docs.djangoproject.com/en/6.1/topics/db/queries/) (Django-Dokumentation).

## Die LocalLibrary-Modelle definieren

In diesem Abschnitt beginnen wir mit der Definition der Modelle für die Bibliothek. Öffnen Sie `models.py` (im Verzeichnis /catalog/). Der vorbereitete Code am Anfang der Datei importiert das Modul _models_. Dieses enthält die Modellbasisklasse `models.Model`, von der unsere Modelle erben werden.

```python
from django.db import models

# Create your models here.
```

### Genre-Modell

Kopieren Sie den unten gezeigten Code für das Modell `Genre` und fügen Sie ihn am Ende Ihrer Datei `models.py` ein. Dieses Modell speichert Informationen über die Buchkategorie — beispielsweise, ob es sich um Belletristik oder Sachliteratur, einen Liebesroman oder Militärgeschichte handelt.
Wie oben erwähnt, haben wir für das Genre ein Modell statt eines Freitextfeldes oder einer fest definierten Auswahlliste gewählt. So können die möglichen Werte über die Datenbank verwaltet werden, statt fest im Code hinterlegt zu sein.

```python
from django.urls import reverse # Used in get_absolute_url() to get URL for specified ID

from django.db.models import UniqueConstraint # Constrains fields to unique values
from django.db.models.functions import Lower # Returns lower cased value of field

class Genre(models.Model):
    """Model representing a book genre."""
    name = models.CharField(
        max_length=200,
        unique=True,
        help_text="Enter a book genre (e.g. Science Fiction, French Poetry etc.)"
    )

    def __str__(self):
        """String for representing the Model object."""
        return self.name

    def get_absolute_url(self):
        """Returns the url to access a particular genre instance."""
        return reverse('genre-detail', args=[str(self.id)])

    class Meta:
        ordering = ['name']
        constraints = [
            UniqueConstraint(
                Lower('name'),
                name='genre_name_case_insensitive_unique',
                violation_error_message = "Genre already exists (case-insensitive match)"
            ),
        ]
```

Das Modell enthält ein einzelnes `CharField`-Feld (`name`), das das Genre beschreibt. Es ist auf 200 Zeichen begrenzt und enthält einen `help_text`.
Wir haben dieses Feld als eindeutig festgelegt (`unique=True`), weil es für jedes Genre nur einen Datensatz geben soll.

Nach dem Feld deklarieren wir die Methode `__str__()`. Sie gibt den Namen des Genres zurück, das ein bestimmter Datensatz definiert. Ein `verbose_name` wurde nicht festgelegt; deshalb lautet die Feldbeschriftung in Formularen `Name`.
Anschließend deklarieren wir die Methode `get_absolute_url()`. Sie gibt eine URL zurück, über die auf die Detailansicht eines Datensatzes dieses Modells zugegriffen werden kann. Damit dies funktioniert, müssen wir eine URL-Zuordnung namens `genre-detail` sowie eine zugehörige Ansicht und ein Template definieren.

Mit `unique=True` für das obige Feld verhindern wir, dass Genres mit _exakt_ demselben Namen erstellt werden. Varianten wie „fantasy“, „Fantasy“ oder sogar „FaNtAsY“ sind damit jedoch weiterhin möglich.
Im letzten Teil der Modelldefinition verwenden wir die Option [`constraints`](https://docs.djangoproject.com/en/6.1/ref/models/options/#constraints) in den [Metadaten](#metadaten) des Modells. Damit legen wir fest, dass der Wert des Feldes `name` in Kleinschreibung innerhalb der Datenbank eindeutig sein muss. Ist dies nicht der Fall, wird die Zeichenfolge `violation_error_message` angezeigt.
Außerdem legen wir `ordering` so fest, dass Genres standardmäßig alphabetisch nach ihrem Namen aufgelistet werden.
Hier müssen wir nichts Weiteres tun. Sie können für ein oder mehrere Felder jedoch mehrere Constraints definieren.
Weitere Informationen finden Sie in der [Referenz zu Constraints](https://docs.djangoproject.com/en/6.1/ref/models/constraints/), unter anderem zu [`UniqueConstraint()`](https://docs.djangoproject.com/en/6.1/ref/models/constraints/#uniqueconstraint) und [`Lower()`](https://docs.djangoproject.com/en/6.1/ref/models/database-functions/#lower).

### Book-Modell

Kopieren Sie das folgende Modell `Book` und fügen Sie es ebenfalls am Ende Ihrer Datei ein. Das Modell `Book` repräsentiert allgemeine Informationen über ein verfügbares Buch, nicht jedoch ein bestimmtes physisches „Exemplar“, das ausgeliehen werden kann.

Das Modell verwendet `CharField` für den Buchtitel (`title`) und die ISBN (`isbn`).
Beachten Sie bei `isbn`, dass der erste unbenannte Parameter die Beschriftung ausdrücklich auf „ISBN“ setzt. Andernfalls würde standardmäßig „Isbn“ verwendet. Außerdem setzen wir den Parameter `unique` auf `True`, damit jedes Buch eine eindeutige ISBN hat. Der Parameter sorgt dafür, dass der Feldwert innerhalb einer Tabelle global eindeutig ist.
Anders als bei `isbn` und dem Genrenamen ist `title` nicht als eindeutig festgelegt, da verschiedene Bücher denselben Titel haben können.
Für `summary` verwendet das Modell `TextField`, weil dieser Text recht lang sein kann.

```python
class Book(models.Model):
    """Model representing a book (but not a specific copy of a book)."""
    title = models.CharField(max_length=200)
    author = models.ForeignKey('Author', on_delete=models.RESTRICT, null=True)
    # Foreign Key used because book can only have one author, but authors can have multiple books.
    # Author as a string rather than object because it hasn't been declared yet in file.

    summary = models.TextField(
        max_length=1000, help_text="Enter a brief description of the book")
    isbn = models.CharField('ISBN', max_length=13,
                            unique=True,
                            help_text='13 Character <a href="https://www.isbn-international.org/content/what-isbn/10'
                                      '">ISBN number</a>')

    # ManyToManyField used because genre can contain many books. Books can cover many genres.
    # Genre class has already been defined so we can specify the object above.
    genre = models.ManyToManyField(
        Genre, help_text="Select a genre for this book")

    class Meta:
        ordering = ['title', 'author']

    def __str__(self):
        """String for representing the Model object."""
        return self.title

    def get_absolute_url(self):
        """Returns the URL to access a detail record for this book."""
        return reverse('book-detail', args=[str(self.id)])
```

Das Genre ist ein `ManyToManyField`, sodass ein Buch mehrere Genres haben kann und einem Genre mehrere Bücher zugeordnet sein können. Der Autor wird als `ForeignKey` deklariert. Damit hat jedes Buch nur einen Autor, während ein Autor mehrere Bücher haben kann. In der Praxis kann ein Buch mehrere Autoren haben, in dieser Implementierung jedoch nicht!

`class Meta` legt fest, dass Bücher standardmäßig zunächst nach Titel und dann nach Autor sortiert werden.
Bei der Sortierung nach einem `ForeignKey`-Feld wie `author` wird die Standardsortierung des zugehörigen Modells verwendet. Wenn wir das [Author-Modell](#author-modell) definieren, werden wir für dieses eine Sortierung nach Nachname und dann Vorname festlegen.

Bei beiden Feldtypen wird die zugehörige Modellklasse als erster unbenannter Parameter angegeben: entweder direkt als Modellklasse oder als Zeichenfolge mit dem Namen des zugehörigen Modells. Wenn die zugehörige Klasse in dieser Datei an der betreffenden Stelle noch nicht definiert wurde, müssen Sie ihren Namen als Zeichenfolge angeben! Weitere wichtige Parameter des Feldes `author` sind `null=True`, wodurch die Datenbank den Wert `Null` speichern kann, wenn kein Autor ausgewählt wurde, und `on_delete=models.RESTRICT`. Letzteres verhindert, dass ein Autor gelöscht wird, solange ein Buch auf ihn verweist.

> [!WARNING]
> Standardmäßig gilt `on_delete=models.CASCADE`. Wenn der Autor gelöscht würde, würde damit auch dieses Buch gelöscht! Wir verwenden hier `RESTRICT`. Alternativ könnten wir mit `PROTECT` verhindern, dass ein Autor gelöscht wird, solange ein Buch ihn verwendet, oder mit `SET_NULL` den Autor des Buches beim Löschen des zugehörigen Datensatzes auf `Null` setzen.

Das Modell definiert außerdem `__str__()`, um einen `Book`-Datensatz durch den Wert seines Feldes `title` darzustellen. Die letzte Methode, `get_absolute_url()`, gibt eine URL zurück, über die auf die Detailansicht eines Datensatzes dieses Modells zugegriffen werden kann. Dafür müssen wir eine URL-Zuordnung namens `book-detail` sowie eine zugehörige Ansicht und ein Template definieren.

### BookInstance-Modell

Kopieren Sie als Nächstes das unten gezeigte Modell `BookInstance` unter die anderen Modelle. `BookInstance` repräsentiert ein bestimmtes Exemplar eines Buches, das jemand ausleihen kann. Es enthält unter anderem Informationen darüber, ob das Exemplar verfügbar ist oder wann es voraussichtlich zurückgegeben wird, Angaben zur Ausgabe oder Version sowie eine eindeutige ID für das Buch in der Bibliothek.

Einige der Felder und Methoden werden Ihnen inzwischen vertraut sein. Das Modell verwendet:

- `ForeignKey`, um das zugehörige `Book` zu identifizieren. Jedes Buch kann viele Exemplare haben, aber ein Exemplar kann nur einem `Book` zugeordnet sein. Für den Fremdschlüssel ist `on_delete=models.RESTRICT` festgelegt. Dadurch kann ein `Book` nicht gelöscht werden, solange eine `BookInstance` darauf verweist.
- `CharField`, um die Ausgabe des Buches zu beschreiben.

```python
import uuid # Required for unique book instances

class BookInstance(models.Model):

    """Model representing a specific copy of a book (i.e. that can be borrowed from the library)."""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4,
                          help_text="Unique ID for this particular book across whole library")
    book = models.ForeignKey('Book', on_delete=models.RESTRICT, null=True)
    imprint = models.CharField(max_length=200)
    due_back = models.DateField(null=True, blank=True)

    class LoanStatus(models.TextChoices):
        MAINTENANCE = 'm', 'Maintenance'
        ON_LOAN = 'o', 'On loan'
        AVAILABLE = 'a', 'Available'
        RESERVED = 'r', 'Reserved'

    status = models.CharField(
        max_length=1,
        choices=LoanStatus,
        blank=True,
        default=LoanStatus.MAINTENANCE,
        help_text='Book availability',
    )

    class Meta:
        ordering = ['due_back']

    def __str__(self):
        """String for representing the Model object."""
        return f'{self.id} ({self.book.title})'
```

Außerdem deklarieren wir einige neue Feldtypen:

- `UUIDField` wird für das Feld `id` verwendet und legt es als `primary_key` dieses Modells fest.
  Dieser Feldtyp weist jeder Instanz einen global eindeutigen Wert zu — also jedem Buchexemplar in der Bibliothek.
- `DateField` wird für das Datum `due_back` verwendet, an dem das Buch nach einer Ausleihe oder Wartung voraussichtlich wieder verfügbar sein wird. Dieser Wert darf `blank` oder `null` sein, was nötig ist, wenn das Buch verfügbar ist. Die Modellmetadaten (`Class Meta`) verwenden dieses Feld, um Datensätze beim Abrufen durch eine Abfrage zu sortieren.
- `status` ist ein `CharField`, das eine Auswahlliste definiert.
  Die Auswahlmöglichkeiten definieren wir mithilfe einer [`TextChoices`](https://docs.djangoproject.com/en/6.1/ref/models/fields/#enumeration-types)-Klasse (`LoanStatus`). Jedes benannte Mitglied (beispielsweise `MAINTENANCE`) verbindet den tatsächlich gespeicherten Wert (`'m'`) mit der für Benutzer lesbaren Beschriftung (`'Maintenance'`).
  So kann der übrige Code über den Namen `BookInstance.LoanStatus.MAINTENANCE` auf den Wert verweisen, statt die Zeichenfolge `'m'` zu verwenden. Das macht den Code leichter lesbar und weniger fehleranfällig.
  Als Standardstatus haben wir `LoanStatus.MAINTENANCE` festgelegt, da Bücher zunächst als nicht verfügbar angelegt werden, bevor sie in die Regale gestellt werden.

Die Methode `__str__()` stellt das Objekt `BookInstance` durch eine Kombination aus seiner eindeutigen ID und dem Titel des zugehörigen `Book` dar.

> [!NOTE]
> Ein kurzer Hinweis zu Python:
>
> - Seit Python 3.6 können Sie die Syntax zur Interpolation von Zeichenfolgen verwenden, auch f-Strings genannt: `f'{self.id} ({self.book.title})'`.
> - In älteren Versionen dieses Tutorials haben wir eine Syntax mit [formatierten Zeichenfolgen](https://peps.python.org/pep-3101/) verwendet. Auch sie ist eine gültige Methode, um Zeichenfolgen in Python zu formatieren (beispielsweise `'{0} ({1})'.format(self.id,self.book.title)`).

### Author-Modell

Kopieren Sie das unten gezeigte Modell `Author` unter den vorhandenen Code in **models.py**.

```python
class Author(models.Model):
    """Model representing an author."""
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)
    date_of_birth = models.DateField(null=True, blank=True)
    date_of_death = models.DateField('Died', null=True, blank=True)

    class Meta:
        ordering = ['last_name', 'first_name']

    def get_absolute_url(self):
        """Returns the URL to access a particular author instance."""
        return reverse('author-detail', args=[str(self.id)])

    def __str__(self):
        """String for representing the Model object."""
        return f'{self.last_name}, {self.first_name}'
```

Alle Felder und Methoden sollten Ihnen inzwischen bekannt sein. Das Modell definiert einen Autor mit Vorname, Nachname sowie Geburts- und Sterbedatum (beide Datumsangaben sind optional). Es legt fest, dass `__str__()` den Namen standardmäßig in der Reihenfolge _Nachname_, _Vorname_ zurückgibt. Die Methode `get_absolute_url()` kehrt die URL-Zuordnung `author-detail` um, um die URL für die Anzeige eines einzelnen Autors zu erhalten.

## Datenbankmigrationen erneut ausführen

Alle Modelle sind nun erstellt. Führen Sie Ihre Datenbankmigrationen erneut aus, um die Modelle Ihrer Datenbank hinzuzufügen.

```bash
python3 manage.py makemigrations
python3 manage.py migrate
```

## Sprachmodell — Herausforderung

Stellen Sie sich vor, eine Person aus der Umgebung spendet der Bibliothek mehrere neue Bücher, die in einer anderen Sprache geschrieben sind, etwa auf Persisch. Die Herausforderung besteht darin, zu überlegen, wie diese Bücher auf unserer Bibliothekswebsite am besten dargestellt werden, und die Modelle entsprechend zu ergänzen.

Einige Fragen, die Sie berücksichtigen sollten:

- Soll „Sprache“ einem `Book`, einer `BookInstance` oder einem anderen Objekt zugeordnet werden?
- Sollen die verschiedenen Sprachen durch ein Modell, ein Freitextfeld oder eine fest im Code hinterlegte Auswahlliste dargestellt werden?

Fügen Sie das Feld hinzu, sobald Sie sich entschieden haben. [Auf GitHub können Sie nachsehen, wie wir es in unserem Projekt gelöst haben](https://github.com/mdn/django-locallibrary-tutorial/blob/main/catalog/models.py).

Denken Sie daran, nach einer Änderung an Ihrem Modell die Datenbankmigrationen erneut auszuführen, um die Änderungen zu übernehmen.

```bash
python3 manage.py makemigrations
python3 manage.py migrate
```

## Zusammenfassung

In diesem Artikel haben wir gelernt, wie Modelle definiert werden, und dieses Wissen genutzt, um geeignete Modelle für die _LocalLibrary_-Website zu entwerfen und zu implementieren.

An dieser Stelle unterbrechen wir die Erstellung der Website kurz und sehen uns die _Django-Administrationswebsite_ an. Dort können wir einige Daten zur Bibliothek hinzufügen, die wir anschließend mit unseren noch zu erstellenden Ansichten und Templates anzeigen können.

## Siehe auch

- [Ihre erste Django-App schreiben, Teil 2](https://docs.djangoproject.com/en/6.1/intro/tutorial02/) (Django-Dokumentation)
- [Abfragen erstellen](https://docs.djangoproject.com/en/6.1/topics/db/queries/) (Django-Dokumentation)
- [QuerySet-API-Referenz](https://docs.djangoproject.com/en/6.1/ref/models/querysets/) (Django-Dokumentation)

{{PreviousMenuNext("Learn_web_development/Extensions/Server-side/Django/skeleton_website", "Learn_web_development/Extensions/Server-side/Django/Admin_site", "Learn_web_development/Extensions/Server-side/Django")}}
