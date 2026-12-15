---
title: Eigene Check-in-Regeln
---
# Eigene Check-in-Regeln

Dieser Artikel erklärt, wie Sie eigene Check-in-Regeln einrichten.
Sie können mit eigenen Check-in-Regeln die Gültigkeit von Tickets abhängig von Zeitpunkt, Anzahl bisheriger Einlässe, Art des Tickets, Station und weiteren Kriterien einschränken.
pretixSCAN wendet diese Regeln beim Scannen des Tickets an und gelangt automatisch zum richtigen Ergebnis.
Eine eigene Check-in-Regel gilt immer für eine bestimmte Check-in-Liste.

## Voraussetzungen

Dieser Artikel geht davon aus, dass Sie den Artikel über [Check-in-Listen](check-in-lists.de.md) gelesen und mindestens eine einfache Check-in-Liste eingerichtet haben.

## Allgemeine Verwendung

Wenn Sie für eine Check-in-Liste eigene Regeln definieren möchten, navigieren Sie zu :navpath:Ihre Veranstaltung → :fa3-check-square-o: Check-in:.
Klicken Sie neben der Check-in-Liste, die Sie bearbeiten möchten, den Button :btn-icon:fa3-wrench::.

Standardmäßig betrachtet die App pretixSCAN jedes Ticket auf der Check-in-Liste als gültig, sofern das Ticket bezahlt wurde und noch nicht gescannt wurde.
Die App erkennt ein Ticket auch dann als gültig, wenn es am Einlass und später am Ausgang gescannt wurde, sodass der Zutrittsstatus `abwesend` ist.
Das genaue Verhalten hängt von Ihren Einstellungen auf den Reitern :btn:Allgemein: und :btn:Erweitert: auf dieser Seite ab.

![Die Seite 'Check-in-Liste' zeigt auf dem Reiter 'Erweitert' ein Infofeld und einen Warnhinweis an. Es gibt Kontrollkästchen für optionale Einstellungen und ein leeres Feld namens 'Automatisch alle auschecken um'.](../../assets/screens/check-in/advanced.de.png "Erweiterte Optionen für die Standard-Check-in-Liste")

Wenn Sie zusätzliche Bedingungen definieren möchten, damit pretixSCAN ein Ticket als gültig erkennt, richten Sie eine eigene Check-in-Regel ein.
Dazu wechseln Sie zum Reiter :btn:Erweitert: und blättern nach unten bis zur Überschrift "Eigene Check-In-Regeln".
Auf dem Reiter :btn-icon:fa3-edit: Bearbeiten: können Sie Bedingungen einfügen und ändern.

Die folgenden Schritte können zum Erstellen einer eigenen Check-in-Regel notwendig sein:

 - [einfache Bedingungen](#eine-einfache-bedingung-definieren) definieren
 - [UND- und ODER-Blöcke](#bedingungen-mit-und--und-oder-blocken-organisieren) definieren
 - [produktspezifische Bedingungen](#bedingungen-fur-bestimmte-produkte-oder-produktvarianten-festlegen) festlegen
 - [mehrere Eintritte](#mehrere-eintritte-zulassen) zulassen
 - [Regeln visualisieren](#regeln-visualisieren)
 - [Toleranzen bei Datum und Uhrzeit](#toleranzen-bei-datum-und-uhrzeit) festlegen

Die folgenden Abschnitte erklären alle Schritte ausführlich.
Anleitungen, wie Sie bestimmte Check-in-Situationen im Editor für eigene Check-in-Regeln abbilden, finden Sie im Abschnitt [Anwendungsfälle](#anwendungsfalle).

### Eine einfache Bedingung definieren

Klicken Sie den Button :btn-icon:fa3-plus-circle: Bedingung hinzufügen:.
Ein Dropdown-Menü mit verschiedenen Arten von Bedingungen wird angezeigt.

Alle Bedingungen **außer** `Alle der folgenden Bedingungen (UND)` und `Mindestens eine der folgenden Bedingungen (ODER)` sind einfache Bedingungen.
Je nachdem, was für Ihren Anwendungsfall erforderlich ist, benötigen Sie für Ihre eigene Check-in-Regel unter Umständen nur eine dieser einfachen Bedingungen.
Wenn Sie mehr als eine Bedingung definieren müssen, müssen Sie diese Bedingungen mittels [UND- und ODER-Bedingungen](custom.de.md#bedingungen-mit-und--und-oder-blocken-organisieren) organisieren.

Wählen Sie aus dem Dropdown-Menü eine Bedingung, beispielsweise `Aktueller Tag der Woche (1 = Montag, 7 = Sonntag)`.
Auf der Seite wird nun ein weiteres Dropdown-Menü eingeblendet, das die mathematischen Symbole für "gleich", "größer als", "kleiner gleich" usw. enthält.
Wählen Sie ein Symbol aus, zum Beispiel `<` (kleiner als).
Jetzt wird ein weiteres Feld angezeigt, in das Sie eine Zahl eingeben können.
Geben Sie eine Zahl ein, zum Beispiel `6`.
Klicken Sie den Button :btn:Speichern:.

Mit der in diesem Beispiel erstellten Bedingung erkennt pretixSCAN ein Ticket nur als gültig, wenn der aktuelle Wochentag kleiner als 6 ist, in anderen Worten: von Montag bis Freitag.
An Samstagen und Sonntagen weist pretixSCAN gescannte Tickets zurück.

Sie löschen eine einfache Bedingung, indem Sie den Button :btn-icon:fa3-trash:: klicken.
Sie duplizieren eine Bedingung, indem Sie den Button :btn-icon:fa3-copy:: klicken.

### Bedingungen mit UND- und ODER-Blöcken organisieren

Die meisten Möglichkeiten bieten die Bedingungen `Alle der folgenden Bedingungen (UND)` und `Mindestens eine der folgenden Bedingungen (ODER)`.
Das Besondere daran ist, dass Sie damit einzelne Bedingungen zu einer komplexen Logikkette für den Check-in zusammenfügen können.
Indem Sie eine dieser beiden Bedingungen einfügen, erstellen Sie einen UND- oder einen ODER-Block, in den Sie weitere Bedingungen einfügen können.

Wenn Sie `Alle der folgenden Bedingungen (UND)` aus dem Dropdown-Menü wählen und Bedingungen in den neuen UND-Block eintragen, müssen alle diese Bedingungen erfüllt sein, damit pretixSCAN ein Ticket als gültig erkennt.

Wenn Sie `Mindestens eine der folgenden Bedingungen (ODER)` aus dem Dropdown-Menü wählen und Bedingungen in den neuen ODER-Block eintragen, muss mindestens eine dieser Bedingungen erfüllt sein, damit pretixSCAN ein Ticket als gültig erkennt.
Auch wenn mehrere oder sogar alle Bedingungen im ODER-Block erfüllt sind, erkennt pretixSCAN ein Ticket als gültig.

!!! Note
    Die Funktionsweise des ODER-Blocks mag auf den ersten Blick nicht unbedingt logisch erscheinen.
    Die Bedingung `Mindestens eine der folgenden Bedingungen (ODER)` ist ein [inklusives Oder](https://de.wikipedia.org/wiki/Disjunktion).
    Das ist etwas anderes als das [exklusive Oder](https://de.wikipedia.org/wiki/Kontravalenz), das auch als XOR ("entweder das eine oder das andere") bezeichnet wird.
    Für eigene Check-in-Regeln steht das "exklusive Oder" nicht als Bedingung zur Verfügung, weil es nur sehr begrenzten Nutzen hätte.

Sie können eine vorhandene Bedingung in einen UND- oder ODER-Block einfügen, indem Sie neben der Bedingung :btn:OR: oder :btn:AND: klicken.
Wenn Sie mit dem Mauszeiger auf die verschachtelten Blöcke zeigen, werden UND-Klammern rot, ODER-Klammern grün und die übrigen Bedingungen violett angezeigt.

Sie können einen UND- oder ODER-Block entfernen, **ohne** gleichzeitig die darin enthaltenen Bedingungen zu entfernen, indem Sie daneben den Button :btn-icon:fa3-cut:: "Ausschneiden" klicken.
Sie löschen einen Block **zusammen mit den darin enthaltenen Regeln**, indem Sie den Button :btn-icon:fa3-trash:: "Löschen" klicken.
Sie duplizieren einen Block zusammen mit den darin enthaltenen Regeln, indem Sie den Button :btn-icon:fa3-copy:: "Duplizieren" klicken.

### Bedingungen für bestimmte Produkte oder Produktvarianten festlegen

Wenn Sie eine eigene Check-in-Regel mit der Bedingung `Produkt` oder `Varianten` einrichten, müssten Sie in dieser Regel alle Produkte bzw. Produktvarianten erfassen, die auf der Check-in-Liste vertreten sind.
Ihre Check-in-Liste muss entweder Bedingungen enthalten, die **alle** Produkte und Produktvarianten abdecken, oder die Bedingungen `Produkt` und `Varianten` **gar nicht** verwenden.

Ein Beispiel: Sie haben eine Check-in-Liste namens "Default", die die Produkte "Standard-Ticket" und "Ermäßigtes Ticket" enthält.
Sie richten eine eigene Check-in-Regel ein mit der Bedingung `Produkt` `ist eines von` `Standard-Ticket`.
Auf der Seite wird nun das folgende Infofeld angezeigt:

> Ihre Regeln filtern immer nach Produkt oder Variation, jedoch sind die folgenden Produkte oder Variationen nicht in einer Ihrer Regeln enthalten, sodass Kunden mit diesen Tickets keinen Eintritt erhalten werden:
>
> - Ermäßigtes Ticket.
>
> Bitte überprüfen Sie, ob dies beabsichtigt war.

Wenn für alle Produkte dieselben Bedingungen gelten sollen, fügen Sie der bereits definierten Bedingung alle verbleibenden Produkte hinzu.
Klicken Sie das Feld, in dem bereits ein Produkt aufgeführt ist, und wählen Sie aus dem Dropdown-Menü alle Produkte, die Teil dieser Check-in-Liste sind.

Wenn für die übrigen Produkte andere Bedingungen gelten sollen, setzen Sie einen ODER-Block auf die oberste Ebene.
Fügen Sie in diesem ODER-Block einen UND-Block ein.
Definieren Sie in diesem UND-Block die folgende Bedingung: `Produkt` `ist eines von` und wählen Sie dann alle verbleibenden Produkte auf der Check-in-Liste.
Fügen Sie am Block-Ende eine einfache Bedingung Ihrer Wahl ein.

Sobald die eigene Check-in-Regel alle Produkte auf der Check-in-Liste mindestens einmal nennt, wird das Infofeld wieder ausgeblendet.

### Mehrere Eintritte zulassen

Standardmäßig erkennt pretixSCAN ein Ticket nur **einmal** als gültig, sofern es seit dem letzten Check-in nicht wieder ausgecheckt wurde.
Wenn Sie über eigene Check-in-Regeln festlegen, dass Tickets mehrmals genutzt werden können, müssen Sie weiter oben auf dieser Seite auch das Kontrollkästchen "Mehrere Eintritte pro Ticket erlauben" ankreuzen.

!!! Note
    Die Einstellung "Mehrere Eintritte pro Ticket erlauben" gilt für alle Zutrittsprodukte auf Ihrer Check-in-Liste.
    Wenn Sie diese Einstellung aktivieren, den Zutritt für einige der Tickets jedoch begrenzen möchten, müssen Sie für jedes Ticket auf der Liste eine Regel erstellen.

Ein Beispiel: Sie möchten für Ihr Produkt "Saisonticket" unbegrenzt viele Eintritte zulassen, für alle anderen Ticket-Arten aber nur einen einzigen Einlass.

Erstellen Sie einen ODER-Block.
Erstellen Sie in diesem ODER-Block einen UND-Block.
Fügen Sie in dem UND-Block eine Bedingung ein.
Wählen Sie `Produkt`, dann `ist eines von` und dann `Saisonticket`.

Erstellen Sie in dem ODER-Block einen weiteren UND-Block.
Fügen Sie in dem neuen UND-Block eine Bedingung ein.
Wählen Sie `Produkt`, dann `ist eines von` und dann alle Produkte außer dem Saisonticket.
Fügen Sie eine weitere Bedingung ein und wählen Sie `Anzahl bisheriger Eintritte`, dann `=` und geben Sie dann `0` ein.

Mit dieser Regel werden Teilnehmende mit Saisonticket eingelassen.
Teilnehmende mit einer anderen Art Ticket erhalten nur Zutritt, wenn sie zuvor noch nicht eingelassen wurden.

Wenn Sie die Zahl der möglichen Zutritte für ein Saisonticket auf eine bestimmte Zahl beschränken möchten, gehen Sie so vor, wie oben beschrieben.
Fügen Sie dann in dem Block mit der Bedingung `Produkt` `ist eines von` `Saisonticket` eine weitere Bedingung ein.
Wählen Sie für die neue Bedingung `Anzahl bisheriger Eintritte` und dann `<`.
Geben Sie die Höchstzahl der erlaubten Zutritte ein, zum Beispiel `10`.

Diese Regel ermöglicht für jedes Saisonticket bis zu zehn Zutritte und genau einen Zutritt für alle anderen Arten von Tickets.

### Toleranzen bei Datum und Uhrzeit

Über die Bedingung `Aktueller Zeitpunkt` können Sie Toleranzen festlegen.
Dieser Abschnitt erläutert, wie Toleranzen funktionieren.

Eine Toleranz gilt immer in der entgegengesetzten Richtung der von Ihnen festgelegten Beschränkung.
Entscheidend dafür ist Ihre Wahl im zweiten Dropdown-Menü: `ist vor` oder `ist nach`.
Ein Beispiel: Sie wählen `Aktueller Zeitpunkt`, dann `ist nach`, dann `Veranstaltungsbeginn` und legen eine Toleranz von `10` fest.
Damit werden Teilnehmende bis zu zehn Minuten **vor** Veranstaltungsbeginn eingelassen.

Noch ein Beispiel: Sie wählen `Aktueller Zeitpunkt`, dann `ist vor`, dann `Veranstaltungsbeginn` und legen eine Toleranz von `10` fest.
Damit werden Teilnehmende bis zu zehn Minuten **nach** Veranstaltungsbeginn eingelassen.

Wenn Sie als Toleranz `0` eingeben, erkennt pretixSCAN ein Ticket nur in exakt dem von Ihnen festgelegten Zeitfenster als gültig.

### Regeln visualisieren

Eine grafische Darstellung der Regeln kann helfen, die logischen Schritte einer Regel besser zu verstehen.
Damit können Sie die möglichen Bedingungspfade, die ein Ticket durchlaufen kann, leichter nachvollziehen.

Nachdem Sie Ihre Check-in-Regel eingerichtet haben, wechseln Sie zum Reiter :btn-icon:fa3-eye: Visualisieren:.
Auf diesem Reiter wird Ihre eigene Check-in-Regel als Flowchart dargestellt.
Ein ODER-Block wird als Verzweigung dargestellt.
UND-Blöcke sind auf demselben Pfad hintereinander angeordnet.
Alle Pfade enden bei einem grünen :fa3-check-circle: Häkchen, das für eine erfolgreiche Überprüfung steht.

![Die Seite 'Check-in-Liste' zeigt auf dem Reiter 'Visualisieren' eine grafische Darstellung der eigenen Regel. Der Pfad beginnt links und verzweigt sich in zwei Pfade. Beide Pfade enthalten jeweils zwei Felder und enden bei einem grünen Häkchen. In den Feldern im oberen Pfad steht 'Produkt Saisonticket' und 'Anzahl bisheriger Eintritte < 10'. In den Feldern im unteren Pfad steht 'Produkt Standard-Ticket, Ermäßigtes Ticket' und 'Anzahl bisheriger Eintritte = 0'.](../../assets/screens/check-in/multiple-visualization.de.png "Visualisierung einer eigenen Check-in-Regel")

Wenn Sie eine bildschirmfüllende Darstellung der Visualisierung wünschen, zeigen Sie mit der Maus auf das Flowchart und klicken Sie oben rechts den Button :fa3-window-maximize: "Maximieren".

Sie können keine Änderungen an der Visualisierung vornehmen.
Wenn Sie Ihre Regel noch einmal ändern möchten, klicken Sie den Button :btn-icon:fa3-edit: Bearbeiten:.

## Anwendungsfälle

Dieser Abschnitt erläutert den Einsatz eigener Check-in-Regeln in der Praxis.

### Unbegrenzt viele Zutritte an einem einzelnen Tag zulassen

Dieser Abschnitt erläutert, wie Sie eine eigene Check-in-Regel einrichten, die pro Ticket eine bestimmte Anzahl Zutritte zulässt.
Dazu markieren Sie das Kontrollkästchen "Mehrere Eintritte pro Ticket erlauben".

Erstellen Sie einen UND-Block und fügen Sie darin eine Bedingung ein.
Wählen Sie `Produkt`, dann `ist eines von` und wählen Sie dann die betreffenden Produkte.
Fügen Sie darunter einen ODER-Block ein.
Fügen Sie in diesem ODER-Block eine Bedingung ein und wählen Sie `Anzahl bisheriger Eintritte`, dann `=` und dann `0`.
Fügen Sie in diesem ODER-Block eine weitere Bedingung ein und wählen Sie `Anzahl bisheriger Eintritte seit Mitternacht`, dann `≥` und dann `1`.

![Eine eigene Check-in-Regel, die den Zutritt erlaubt, wenn 'Produkt' 'ist eines von' 'Fast-Lane-Ticket' UND 'Anzahl bisheriger Eintritte' '=' '0' oder 'Anzahl bisheriger Eintritte seit Mitternacht' '≥' '1'.](../../assets/screens/check-in/single-day.de.png "Eigene Check-in-Regel für unbegrenzt viele Zutritte an einem einzelnen Tag")

Mit einer Regel wie in dem Screenshot erkennt pretixSCAN ein Produkt als gültig, wenn es zum ersten Mal verwendet wird oder wenn es bereits am selben Tag verwendet wurde.
Damit erhält der\*die Inhaber\*in des Tickets an einem selbst gewählten Kalendertag unbegrenzt oft Zutritt.

### Zutritte an einer bestimmten Anzahl Tagen zulassen

Dieser Abschnitt erläutert, wie Sie eine eigene Check-in-Regel einrichten, die den Zutritt an einer bestimmten Anzahl Tagen zulässt.
Dazu markieren Sie das Kontrollkästchen "Mehrere Eintritte pro Ticket erlauben".

Erstellen Sie einen UND-Block und fügen Sie darin eine Bedingung ein.
Wählen Sie `Produkt`, dann `ist eines von` und wählen Sie dann die betreffenden Produkte.
Fügen Sie darunter einen ODER-Block ein.

Fügen Sie im ODER-Block eine Bedingung ein, wählen Sie `Anzahl an Tagen mit vorherigem Eintritt`, dann `<` und wählen Sie die Anzahl Tage, an denen der Zutritt möglich sein soll.
Wenn Sie beispielsweise den Zutritt an zwei beliebigen Tagen zulassen möchten, wählen Sie `2`.
Fügen Sie in diesem ODER-Block eine weitere Bedingung ein und wählen Sie `Anzahl bisheriger Eintritte seit Mitternacht`, dann `≥` und dann `1`.

![Eine eigene Check-in-Regel, die den Zutritt erlaubt, wenn 'Produkt' 'ist eines von' 'Standard-Ticket' oder 'Ermäßigtes Ticket' UND 'Anzahl an Tagen mit vorherigem Eintritt' '<' '2' oder 'Anzahl bisheriger Eintritte seit Mitternacht' '≥' '1'.](../../assets/screens/check-in/two-days.de.png "Eigene Check-in-Regel für unbegrenzt viele Zutritte an einer bestimmten Anzahl Tagen")

Mit dieser Regel erhalten Ticket-Inhaber\*innen beliebig oft Zutritt, jedoch nur an zwei Tagen der Veranstaltung.

### Eine Mindestdauer zwischen Zutritten festlegen

Dieser Abschnitt erläutert, wie Sie eine eigene Check-in-Regel einrichten, die unbegrenzt viele Zutritte zulässt, sofern zwischen den Zutritten eine bestimmte Zeit vergangen ist.
Dazu markieren Sie das Kontrollkästchen "Mehrere Eintritte pro Ticket erlauben".

Erstellen Sie einen UND-Block und fügen Sie darin eine Bedingung ein.
Wählen Sie `Produkt`, dann `ist eines von` und wählen Sie dann die betreffenden Produkte.
Fügen Sie darunter einen ODER-Block ein.
Fügen Sie in diesem ODER-Block eine Bedingung ein und wählen Sie `Anzahl bisheriger Eintritte`, dann `=` und dann `0`.
Fügen Sie im ODER-Block eine weitere Bedingung ein, wählen Sie `Minuten seit vorherigem Eintritt (-1 bei erstem Zutritt)` und dann `>`.

Geben Sie als Mindestabstand die Anzahl Minuten ein, die zwischen zwei Zutritten vergangen sein muss.
Ein Beispiel: Wenn Sie einen erneuten Zutritt erst nach mindestens zwei Stunden erlauben möchten, geben Sie `120` ein.

![Eine eigene Check-in-Regel, die den Zutritt erlaubt, wenn 'Produkt' 'ist eines von' 'Standard-Ticket' oder 'Ermäßigtes Ticket' UND 'Anzahl bisheriger Eintritte' '=' '0' oder 'Minuten seit vorherigem Eintritt (-1 bei erstem Zutritt)' '>' '120'.](../../assets/screens/check-in/minimum.de.png "Eigene Check-in-Regel für unbegrenzt viele Zutritte, sofern dazwischen mindestens 120 Minuten liegen")

Mit dieser Regel erhalten Ticket-Inhaber\*innen beliebig oft Zutritt, jedoch nur, wenn seit dem letzten Scan des Tickets mindestens 120 Minuten vergangen sind.

### Zutritte innerhalb eines bestimmten Zeitraums zulassen

Dieser Abschnitt erläutert, wie Sie eine eigene Check-in-Regel einrichten, die innerhalb eines begrenzten Zeitraums nach dem ersten Zutritt weitere Zutritte zulässt.
Dazu markieren Sie das Kontrollkästchen "Mehrere Eintritte pro Ticket erlauben".

Erstellen Sie einen ODER-Block und fügen Sie darin eine Bedingung ein.
Wählen Sie `Produkt`, dann `ist eines von` und wählen Sie dann die betreffenden Produkte.
Fügen Sie eine weitere Bedingung ein, wählen Sie `Minuten seit vorherigem Eintritt (-1 bei erstem Zutritt)` und dann `≤`.

Geben Sie die Anzahl Minuten ein, innerhalb derer nach der ersten Validierung des Tickets ein weiterer Zutritt möglich sein soll.
Ein Beispiel: Wenn Sie Zutritte innerhalb von zwei Stunden erlauben möchten, geben Sie `120` ein.

![Eine eigene Check-in-Regel, die den Zutritt erlaubt, wenn 'Produkt' 'ist eines von' 'Standard-Ticket' oder 'Ermäßigtes Ticket' UND 'Anzahl bisheriger Eintritte' '=' '0' oder 'Minuten seit vorherigem Eintritt (-1 bei erstem Zutritt)' '≤' '120'.](../../assets/screens/check-in/time-span.de.png "Eigene Check-in-Regel für unbegrenzt viele Zutritte innerhalb eines Zeitraums von 120 Minuten")

Mit dieser Regel erhalten Ticket-Inhaber\*innen innerhalb von 120 Minuten nach dem ersten erfolgreichen Scan des Tickets beliebig oft Zutritt.

### Unbegrenzt viele Zutritte nur vor Veranstaltungsbeginn zulassen

Dieser Abschnitt erläutert, wie Sie eine eigene Check-in-Regel einrichten, die unbegrenzt viele Zutritte **vor** dem Beginn der Veranstaltung zulässt, während der laufenden Veranstaltung aber nur eine begrenzte Zahl von Zutritten.
Dies kann der Fall sein, wenn Sie Teilnehmenden die Möglichkeit geben möchten, den Veranstaltungsort schon zu betreten, während die Veranstaltung noch aufgebaut wird.
Dazu markieren Sie das Kontrollkästchen "Mehrere Eintritte pro Ticket erlauben".

Erstellen Sie einen ODER-Block und fügen Sie darin eine Bedingung ein.
Wählen Sie `Aktueller Zeitpunkt`, dann `ist vor`, dann `Veranstaltungsbeginn` und geben Sie als Toleranz `0` ein.
Erstellen Sie darunter einen UND-Block und fügen Sie darin eine neue Bedingung ein.
Wählen Sie `Aktueller Zeitpunkt`, dann `ist nach`, dann `Veranstaltungsbeginn` und geben Sie als Toleranz `0` ein.
Fügen Sie in dem UND-Block eine weitere Bedingung ein.
Wählen Sie `Anzahl bisheriger Eintritte seit`, dann `Veranstaltungsbeginn`, dann `=` und geben Sie als Toleranz `0` ein.

![Eine eigene Check-in-Regel, die den Zutritt erlaubt, wenn 'Aktueller Zeitpunkt' 'ist vor' 'Veranstaltungsbeginn' ODER 'Aktueller Zeitpunkt' 'ist nach' 'Veranstaltungsbeginn' UND 'Anzahl bisheriger Eintritte seit' 'Veranstaltungsbeginn' '=' '0'.](../../assets/screens/check-in/before.de.png "Eigene Check-in-Regel für unbegrenzt viele Zutritte vor Veranstaltungsbeginn")

Mit dieser Regel ist der Zutritt zur Veranstaltung vor Beginn beliebig oft möglich, nach Beginn aber nur noch einmal.