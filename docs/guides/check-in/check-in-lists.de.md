---
title: Check-in-Listen
---
# Check-in-Listen

Dieser Artikel erklärt, wie Sie Check-in-Listen erstellen, konfigurieren und verwenden.
Mit Check-in-Listen erfassen Sie, wer an Ihrer Veranstaltung teilnimmt.
In den meisten Fällen benötigen Sie bei der Veranstaltung für jeden separaten Bereich mit eigenem Eingang eine eigene Check-in-Liste.
Falls ein Veranstaltungsort mehrere Eingänge hat, reicht eine gemeinsame Check-in-Liste für alle Eingänge.
Wenn Sie separate Eingänge für unterschiedliche Produkte haben, beispielsweise eine beschleunigte Abfertigung für VIP-Tickets, benötigen Sie für jeden Eingang eine eigene Check-in-Liste.

Jede Check-in-Liste funktioniert unabhängig von den anderen.
Standardmäßig ist ein Ticket auf jeder Check-in-Liste, auf der es aufgeführt ist, einmal gültig.
Wenn Ihre Veranstaltung Teile mit exklusiverem Zugang hat, benötigt jeder dieser Teile eine eigene Check-in-Liste.

Wir empfehlen, für den Check-in die App [pretixSCAN](https://pretix.eu/about/de/scan) zu nutzen, die auf speziellen Geräten läuft.
Das ist mit Abstand die bequemste Vorgehensweise.
Sie haben auch die Möglichkeit, die Teilnehmenden über das Backend manuell einzuchecken, oder Sie können die Listen ausdrucken und die Ankommenden einzeln von Hand auf Papier abhaken.

## Voraussetzungen

Check-in-Listen gelten auf Veranstaltungsebene, Sie müssen also zuerst eine Veranstaltung anlegen.

## Allgemeine Verwendung

Dieser Abschnitt erläutert, wie Sie Check-in-Listen einrichten und konfigurieren.

Wenn Sie eine Veranstaltung erstellen, wird automatisch auch eine Standard-Check-in-Liste mit dem Namen "Default" angelegt.
Diese Check-in-Liste enthält alle Ihre Produkte.
Wenn die Veranstaltung nicht mehr als einen Bereich hat und es keine separaten Merch-Verkaufsstände, keine separaten Sitzungen, keinen beschleunigten Einlass und keine VIP-Tickets gibt, ist diese Liste ausreichend.
Sie müssen daran nichts ändern.

Wenn zu Ihrer Veranstaltung jedoch eine dieser aufgeführten Besonderheiten gehört, müssen Sie die Standard-Check-in-Liste konfigurieren und weitere Check-in-Listen anlegen.

Wenn Sie die Standardliste anzeigen oder ändern oder neue Listen erstellen möchten, navigieren Sie zu :navpath:Ihre Veranstaltung → :fa3-check-square-o: Check-in:.
Sie gelangen zur Seite "Check-in-Listen".

![Die Seite 'Check-in-Listen' enthält einen Erklärtext und Buttons zum Erstellen neuer Listen, zum Anzeigen verbundener Geräte und zum Zurücksetzen des Check-ins. Die Liste der Check-in-Listen enthält nur den Eintrag 'Default' sowie Buttons zum Anzeigen, Klonen, Simulieren, Bearbeiten und Löschen des Eintrags.](../../assets/screens/check-in/check-in-lists.de.png "Seite Check-in-Listen")

Die folgenden Abschnitte führen Sie durch die Konfiguration von Check-in-Listen sowohl für unkomplizierte Anwendungsfälle als auch für komplexere Situationen.
Nehmen Sie beispielsweise an, dass Sie die folgenden vier Produkttypen verkaufen:

 - Einfache Zutrittstickets
 - Tickets für beschleunigten Einlass
 - Merchandise-Artikel, die Ihr Personal an einem speziellen Verkaufsstand ausgibt
 - Registrierungen für exklusive Workshops
 - Wertgutscheine

Die folgenden Abschnitte erläutern, wie Sie Check-in-Listen für diese unterschiedlichen Zwecke einrichten.

### Eine Check-in-Liste konfigurieren

Um eine Check-in-Liste zu konfigurieren, klicken Sie den Button :btn-icon:fa3-wrench:: daneben.

Wenn Sie auch Teilnehmenden, die ihre Bestellung noch nicht bezahlt haben, den Check-in zur Veranstaltung ermöglichen möchten, markieren Sie das Kontrollkästchen "Bestellungen mit ausstehender Zahlung mit einschließen".
Der Check-in von Teilnehmenden, die noch nicht bezahlt haben, ändert nichts am Zahlungsstatus ihrer Bestellung.

Das nächste Kontrollkästchen, "Alle Produkte (auch neu erstellte)", ist standardmäßig markiert.
Wenn alle Ihre Produkte Zutrittsprodukte sind und es bei der Veranstaltung keine separaten Bereiche mit eigenem Eingang gibt, müssen Sie das nicht ändern.
Anderenfalls entfernen Sie die Markierung aus dem Kontrollkästchen und wählen Sie in der Liste "Auf Produkte beschränken" die Produkte, die Sie in die Check-in-Liste aufnehmen möchten.

Wenn Sie beispielsweise eine Situation wie unter [Allgemeine Verwendung](#allgemeine-verwendung) umsetzen möchten, markieren Sie die Kontrollkästchen neben den Standard-Zutrittstickets und lassen alle anderen Kontrollkästchen leer.
Diese Liste können Sie dann am Haupteingang der Veranstaltung verwenden.

![Die Seite 'Check-in-Liste' zeigt auf dem Reiter 'Allgemein' den Namen 'Default' sowie Kontrollkästchen zur Einbeziehung von Bestellungen mit offener Zahlung, von allen Produkten oder nur von ausgewählten Produkten. Das Standard-Ticket und das ermäßigte Ticket sind gewählt, alle anderen Einträge nicht.](../../assets/screens/check-in/default.de.png "Check-in-Liste bearbeiten: Standard")

Wenn Sie fertig sind, klicken Sie den Button :btn:Speichern:.

### Eine neue Check-in-Liste erstellen

Um eine neue Check-in-Liste zu erstellen, navigieren Sie zurück zu :navpath:Ihre Veranstaltung → :fa3-check-square-o: Check-in:.
Klicken Sie den Button :btn-icon:fa3-plus: Neue Check-in-Liste erstellen:.
Geben Sie einen Namen für die neue Check-in-Liste ein und markieren Sie die Kontrollkästchen neben den Tickets, die auf der Liste enthalten sein sollen.

Wenn Sie beispielsweise für den beschleunigten Einlass eine Situation wie unter [Allgemeine Verwendung](#allgemeine-verwendung) umsetzen möchten, geben Sie der Liste einen Namen wie "Fast lane".
Entfernen Sie die Markierung aus dem Kontrollkästchen, "Alle Produkte (auch neu erstellte)".
Markieren Sie unter "Auf Produkte beschränken" die Kontrollkästchen neben den Tickets für den beschleunigten Einlass.
Diese Liste können Sie dann an dem Eingang zur Veranstaltung verwenden, der dem beschleunigten Check-in vorbehalten ist.

![Die Seite 'Check-in-Liste' zeigt auf dem Reiter 'Allgemein' den Namen 'Fast lane' sowie Kontrollkästchen zur Einbeziehung von Bestellungen mit offener Zahlung, von allen Produkten oder nur von ausgewählten Produkten. In der Liste ist "Fast-Lane-Ticket" markiert, alle anderen Einträge nicht.](../../assets/screens/check-in/fast-lane.de.png "Check-in-Liste bearbeiten: Fast lane")

Klicken Sie den Button :btn:Speichern:.

Ein Merchandise-Verkaufsstand ist auf den ersten Blick ein ganz anderer Fall als eine Check-in-Liste, aber auch hier sind Check-in-Listen nützlich, um den Überblick darüber zu behalten, wer welche Artikel vorbestellt und schon abgeholt hat.

Wenn Sie für Ihren Merch-Verkaufsstand eine Check-in-Liste erstellen möchten, erstellen Sie die Liste, wie oben beschrieben, geben ihr einen Namen wie etwa "Merch" und schränken die enthaltenen Produkte auf Merchandise ein.

![Die Seite 'Check-in-Liste' zeigt auf dem Reiter 'Allgemein' den Namen 'Merch table' sowie Kontrollkästchen zur Einbeziehung von Bestellungen mit offener Zahlung, von allen Produkten oder nur von ausgewählten Produkten. In der Liste ist das Produkt "Sticker" markiert, alle anderen Einträge nicht.](../../assets/screens/check-in/merch-table.de.png "Check-in-Liste bearbeiten: Merchandise")

Wenn im Rahmen der Veranstaltung zusätzlich anmeldepflichtige Sitzungen wie Workshops stattfinden, erstellen Sie für jeden Workshop eine eigene Check-in-Liste.
Geben Sie diesen Listen aussagekräftige Namen und beschränken Sie sie auf Produkte zur Workshop-Anmeldung.

![Die Seite 'Check-in-Liste' zeigt auf dem Reiter 'Allgemein' den Namen 'Workshop' sowie Kontrollkästchen zur Einbeziehung von Bestellungen mit offener Zahlung, von allen Produkten oder nur von ausgewählten Produkten. In der Liste ist das Produkt "Workshop-Anmeldung" markiert, alle anderen Einträge nicht.](../../assets/screens/check-in/workshop.de.png "Check-in-Liste bearbeiten: Workshop")

Und zum Schluss: Da Wertgutscheine nur für Käufe relevant sind und nicht für den Zutritt zu einer Veranstaltung, setzen Sie **keine** Wertgutscheine auf Ihre Check-in-Listen.

## Anwendungsfälle

Dieser Abschnitt erläutert, wie Sie bei Ihrer Veranstaltung den Check-in mit Check-in-Listen managen.

### Check-in mit pretixSCAN

Das bequemste und leistungsstärkste Verfahren für den Check-in von Teilnehmenden ist die App [pretixSCAN](../pretixscan/index.de.md).
Besorgen Sie ein Gerät mit Scanmodul oder Kamera, installieren Sie darauf pretixSCAN, verbinden Sie die App mit Ihrem Veranstalterkonto und stellen Sie das Gerät am Eingang zur Veranstaltung bereit.

Weitere Informationen über pretixSCAN und die Arbeit damit finden Sie im Artikel über [pretixSCAN](../pretixscan/index.de.md).

### Manueller Check-in über das Backend

!!! Note
    Dieses Verfahren ist langsam und nur praktikabel, wenn es nur wenige Teilnehmende gibt.
    Wir empfehlen stattdessen die Nutzung von pretixSCAN.

Wenn Sie den Check-in manuell mit dem pretix-Backend durchführen möchten, stellen Sie einen Computer am Check-in auf.
Sie benötigen auf diesem Computer eine stabile Internetverbindung und Zugriff auf das pretix-Backend.
Sorgen Sie mit geeigneten Sicherheitsmaßnahmen dafür, dass nur befugtes Personal den Computer verwenden kann.

Öffnen Sie auf dem Computer das pretix-Backend und navigieren Sie zu :navpath:Ihre Veranstaltung → :fa3-check-square-o: Check-in → Check-in-Listen:.
Wählen Sie aus der Liste die Check-in-Liste, für die Sie Check-ins erfassen möchten.
Auf der folgenden Seite werden alle ausgegebenen Tickets angezeigt.

Erfragen Sie von den Teilnehmenden den Namen, die E-Mail-Adresse, den Ticket-Code oder die Bestellnummer.
Suchen Sie den dazugehörigen Eintrag mit der Funktion "Teilnehmer suchen" oder indem Sie die Liste durchblättern.
Markieren Sie das Kontrollkästchen neben dem Eintrag und klicken Sie den Button :btn-icon:fa3-sign-in: Ausgewählte Teilnehmer einchecken (#):.
Sie können auch mehrere Teilnehmende wählen und in einem Durchgang einchecken.

### Check-in mit gedruckten Listen

!!! Note
    Dieses Verfahren ist langsam und nur praktikabel, wenn es nur wenige Teilnehmende gibt.
    Wir empfehlen stattdessen die Nutzung von pretixSCAN.

Wenn Sie eine Check-in-Liste ausdrucken möchten, navigieren Sie zu :navpath:Ihre Veranstaltung → :fa3-check-square-o: Check-in → Check-in-Listen:.
Wählen Sie aus der Liste die Check-in-Liste, die Sie drucken möchten.
Klicken Sie auf der nächsten Seite den Button :btn-icon:fa3-download: PDF:.

Alternativ navigieren Sie zu :navpath:Ihre Veranstaltung → :fa3-shopping-cart: Bestellungen → Export: und klicken dann :btn:Check-in-Liste (PDF):.

Bei beiden Vorgehensweisen gelangen Sie zu der Seite "Datenexport – Check-in-Liste (PDF)".
Wählen Sie bei "Check-in-Liste" die Liste aus, die Sie exportieren möchten.
Sie können mit den Einstellungen auf dieser Seite die exportierten Daten nach bestimmten Parametern filtern und sortieren.
Wenn Sie die exportierte Liste für den manuellen Check-in nutzen möchten, möchten Sie die Namen zu den Tickets sicherlich alphabetisch sortieren.
Wählen Sie bei "Check-in-Status" die Option `Alle Teilnehmer\*innen`.
Wählen Sie für "Sortieren nach" eine der Optionen für die Namen der Teilnehmenden.

Wählen Sie bei "Fragen anzeigen" alle Fragen, die für den Check-in relevant sind.
Wenn Sie alles wie gewünscht gewählt haben, klicken Sie den Button :btn-icon:fa3-download: Exportieren:.
Nun lädt Ihr Browser die Liste als PDF-Datei herunter oder öffnet sie in einem neuen Reiter.
Die Liste enthält folgende Spalten:

 - Eine Spalte mit einem doppelten Ausrufezeichen `!!` für Produkte, die eine besondere Behandlung benötigen.
 Bei Produkten, für die die Einstellung "Benötigt besondere Behandlung" nicht aktiviert wurde, ist diese Spalte leer.
 - Ein Feld zum Abhaken der Tickets.
 Bei Tickets, die bereits über pretixSCAN oder das Backend eingecheckt wurden, bevor Sie die Liste exportiert haben, ist dieses Feld bereits angekreuzt.
 - Die Spalte "bezahlt" ist bei allen Bestellungen markiert, die bezahlt wurden.
 - Die Spalte "Bestellung" enthält die Bestellnummer.
 - Die Spalte "Name" enthält den Namen der teilnehmenden Person.
 - Die Spalte "Produkt (Preis)" enthält den Namen des Produkts und seinen Preis in Klammern.
 - Optionale Spalten für die Fragen, die Sie in den Export aufgenommen haben.

Drucken Sie die exportierte Liste aus, legen Sie sie am Check-in bereit und haken Sie die Teilnehmenden bei ihrer Ankunft von Hand ab.

Wenn Sie den Check-in schneller durchführen möchten, empfehlen wir Ihnen, [pretixSCAN](https://pretix.eu/about/de/scan) zu nutzen.