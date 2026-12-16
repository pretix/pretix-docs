# Teams

Sie müssen Ihre Events mit pretix nicht allein managen.

pretix erlaubt Ihnen, Kolleg*innen einzuladen und dafür unterschiedliche Teams mit unterschiedlichen Berechtigungen anzulegen.
Dieser Artikel erklärt, wie Sie die "Teams"-Einstellungen nutzen, [Teams anlegen](#ein-neues-team-anlegen), [Team-Einladungen verschicken](#eine-person-ins-team-einladen), eine solche [Einladung selbst annehmen](#eine-einladung-annehmen) und wie Sie die [Zwei-Faktor-Authentifizierung einschalten](#zwei-faktor-authentifizierung-gemas-der-anforderung-einrichten).

## Voraussetzungen

Um Teams anzulegen und die Berechtigungen zu verwalten, benötigen Sie in Ihrem Veranstalterkonto für "Teams" die Berechtigung "Lesen und ändern".
Wenn Sie keinen Zugriff auf ein Veranstalterkonto haben, suchen Sie wahrscheinlich den Abschnitt, in dem erklärt wird, wie Sie eine [Team-Einladung annehmen](#eine-einladung-annehmen).

## Anleitung

![Seite mit dem Titel "Teams", die ein Team "Administratoren" zeigt sowie Buttons zum Erstellen, Ändern und zur Anzeige von Teams.](../assets/screens/teams/teams.de.png "Teams Screenshot")

Navigieren Sie zu :navpath:Ihr Veranstalter →  :fa3-users: Teams:.
Diese Seite zeigt Ihnen sämtliche Teams Ihres Veranstalterkontos.
Wenn Sie an dieser Stelle in Ihrem Veranstalterkonto noch keine Änderungen vorgenommen haben, wird hier nur ein Team mit dem Namen "Administratoren" gelistet.
Dieses Team hat sämtliche Berechtigungen und enthält nur Ihr Benutzer*innenkonto.
Sie können die Mitglieder eines Teams und die API-Tokens ansehen, indem Sie den Button :btn-icon:fa3-list:: rechts neben dem Teamnamen klicken.
Die Berechtigungen und Einstellungen für ein Team können Sie einsehen und ändern, indem Sie den Button :btn-icon:fa3-edit:: anklicken.

## Ein neues Team anlegen

![Seite mit dem Titel "Neues Team erstellen", die ein Eingabefeld für den Namen, die Option für 2FA und mehrere Radiobuttons zur Berechtigungsvergabe anzeigt.](../assets/screens/teams/create-team.de.png "Neues Team erstellen Screenshot")

Um ein neues Team anzulegen, navigieren Sie zu :navpath:Ihr Veranstalter → :fa3-users: Teams: und klicken den Button :btn-icon:fa3-plus: Neues Team erstellen:. 

Sie können den Namen und die Berechtigungen für das Team frei wählen.
Das neue Team können Sie beispielsweise "Mitarbeiter*innen" nennen, um es vom Administratoren-Team zu unterscheiden.
Sie können im Abschnitt "Veranstalter-Berechtigungen" dem neuen Team sämtliche Veranstalter-Berechtigungen einräumen, indem Sie die Checkbox "Alle Veranstalter-Berechtigungen" auswählen.
Wenn Sie dem Team nur einen Teil dieser Berechtigungen einräumen möchten, wählen Sie die Checkbox nicht aus und in der folgenden Box die gewünschten Berechtigungen aus:
Sie können beispielsweise "Veranstaltungen" auf "Zugang zu existierenden Veranstaltungen und neue Veranstaltungen erstellen", "Wertgutscheine" auf "Lesen und ändern" und "Kunden" auf "Lesen und ändern" setzen.

Die Option "Alle Veranstalter-Berechtigungen" bezieht sich auf sämtliche Einstellungen im Veranstalterkonto selbst, für die auf dieser Seite keine Optionen explizit aufgeführt sind.
Wenn die URL der Einstellungs-Seite Ihres Veranstalterkontos '/control/organizer/' enthält, dann wird die Berechtigung für die Optionen auf dieser Seite über die vorher genannte Option vergeben.
Dies bezieht sich nur auf die Einstellungen, die nicht explizit auf dieser Seite unter "Veranstalter-Berechtigungen" auswählbar sind.

Im Abschnitt "Veranstaltungs-Berechtigungen" können Sie dem Team Zugriff auf alle aktuellen und zukünftig erstellten Veranstaltungen geben.
Alternativ können Sie den Zugriff auf bestimmte, schon bestehende Veranstaltungen einschränken, indem Sie diese entsprechend auswählen.
Wenn Sie die Option "Alle Veranstaltungs-Berechtigungen" auswählen, erhält das Team sämtliche Berechtigungen für die Events, die es verwalten darf.
Wählen Sie diese Option nicht, können Sie einzeln bestimmen, welche Veranstaltungs-Einstellungen das Team jeweils nur lesen oder auch ändern darf.

Wenn die URL der Einstellungs-Seite Ihrer Veranstaltung /control/event/ enthält, dann wird die Berechtigung für die Optionen auf dieser Seite über die vorher genannte Option vergeben.
Dies bezieht sich nur auf die Einstellungen, die nicht explizit auf dieser Seite unter "Veranstaltungs-Berechtigungen" auswählbar sind.
Oder Sie wählen beispielsweise die folgenden individuellen Berechtigungen aus: "Allgemeine Einstellungen" auf "Lesen und ändern", "Produkte, Kontingente und Fragen" auf "Lesen und ändern", "Bestellungen" auf "Alle lesen" und "Gutscheine" auf "Lesen und ändern" setzen.

Wenn Sie unterschiedliche Berechtigungen für andere Veranstaltungen vergeben möchten, dann legen Sie ein neues Team an. 
Wählen Sie die passenden Berechtigungen aus und schränken Sie das Team auf die gewünschten Veranstaltungen ein. 

Der Namen und die genauen Berechtigungen, die Sie vergeben, hängen von Ihren individuellen Anforderungen ab.
Sie können diese auch später noch jederzeit verändern.
Sie können aber zukünftige Probleme und Verwirrung vermeiden, indem Sie Ihre Auswahl hier festlegen, bevor Sie Kolleg*innen in das Team einladen.
Klicken Sie den Button :btn:Speichern:, um das neu angelegte Team zu speichern.
Das leitet Sie auf eine Seite mit einer Übersicht der Team-Mitglieder weiter. 

!!! Note
  Wenn ein Team-Mitglied keine Berechtigung für einen Bereich des Systems hat, kann es eventuell trotzdem Daten dieses Bereichs einsehen, wenn dieser mit anderen Bereichen in pretix verknüpft ist.
  Beispielsweise kann ein Team-Mitglied mit Berechtigung zum Zugriff auf die Bestellungen auch den Wertgutschein einsehen, der mit einer Bestellung angelegt oder zur Bezahlung einer Bestellung verwendet wurde.

## Eine Person ins Team einladen

![Seite mit dem Titel "Team: Staff", die drei Mitglieder auflistet; neben zwei Mitgliedern wird ein E-Mail-Icon neben der Mail-Adresse angezeigt](../assets/screens/teams/team-invite.de.png "Team: Staff Screenshot")

Navigieren Sie zu :navpath:Ihr Veranstalter → :fa3-users: Teams: und wählen Sie das Team aus, für das Sie eine Einladung verschicken möchten.
Sie können eine Person einladen, indem Sie die E-Mail-Adresse der Person in das Eingabefeld unterhalb der Mitgliederliste des Teams eingeben und rechts neben dem Eingabefeld den Button "Hinzufügen" klicken.
Wenn die eingeladene Person bereits über ein pretix-Benutzerkonto verfügt und dieser die gleiche E-Mail-Adresse verwendet, wird die Person sofort dem Team hinzugefügt.
In diesem Fall wird die Person nicht vom System benachrichtigt, weshalb Sie die Person darüber informieren sollten.
Die Person wird entweder mit einem grauen oder grünen Schildsymbol :fa3-shield: rechts neben der E-Mail-Adresse aufgelistet, abhängig davon, ob diese die Zwei-Faktor-Authentifizierung aktiviert hat oder nicht.

Wenn die eingeladene Person noch kein pretix-Benutzerkonto hat, erhält sie eine E-Mail mit einer Einladung, einen Account anzulegen.
In diesem Fall erscheint rechts in der Mitglieder-Liste neben der E-Mail-Adresse ein :fa3-envelope-o: Symbol mit dem Status "eingeladen, Antwort ausstehend" und ein :btn-icon:fa3-rotate-right::-Button, um die Einladung erneut per E-Mail zu verschicken.

!!! Note
  Auf dieser Seite können Sie auch einen API-Token anlegen, der Zugriff auf die pretix-API erlaubt. 
  Der API-Token erhält die gleichen Berechtigungen, die für die Mitglieder des Teams gelten. 
  Weitere Informationen zu API-Tokens finden Sie in unserer [API-Dokumentation](https://docs.pretix.eu/en/latest/api/tokenauth.html).

## Eine Einladung annehmen

![E-Mail "Sie wurden eingeladen...", mit dem Veranstalternamen "Tutorial Ltd." und dem Team "Staff" und einem Link, um die Einladung anzunehmen.](../assets/screens/teams/account-invitation.de.png "pretix Einladung Screenshot")

Wenn Sie zum Team eingeladen wurden und noch kein pretix-Benutzerkonto haben, erhalten Sie eine E-Mail wie oben auf dem Screenshot zu sehen.
Wenn Sie den Link in der E-Mail klicken, werden Sie zu einem Dialogfenster weitergeleitet, in dem Sie ein Passwort angeben und den Button :btn:Registrieren: klicken können, um ein Konto anzulegen.
Sie werden daraufhin zum Dashboard weitergeleitet, das folgende Nachricht anzeigt: "Willkommen zu pretix! Sie sind nun Mitglied vom Team "Mitarbeiter*innen".
Damit haben Sie Zugriff auf das Veranstalterkonto und die Veranstaltungen, so wie die Berechtigungen im Team "Mitarbeiter*innen" es vorsehen.

![Seite mit dem Titel "Team-Einladung annehmen" mit Eingabefeld für die E-Mail-Adresse und Passwort und Buttons zur Registrierung bzw. für den Login.](../assets/screens/teams/accept-invitation.de.png "pretix Einladung annehmen Screenshot")

Wenn Sie zu einem Team eingeladen wurden und bereits ein pretix-Benutzerkonto haben, können Sie sich in pretix einloggen und haben Zugriff auf das Veranstalterkonto und die Veranstaltungen, so wie die Berechtigungen im Team "Mitarbeiter*innen" es vorsehen.

## Zwei-Faktor-Authentifizierung erfordern

Sie können alle Mitglieder eines Teams dazu verpflichten, die Zwei-Faktor-Authentifizierung zu verwenden.
Dazu bearbeiten Sie ein Team oder legen Sie ein neues an.
Aktivieren Sie das Kontrollkästchen "Alle Mitglieder dieses Teams müssen Zwei-Faktor-Authentifizierung nutzen" und klicken Sie den Button :btn:Speichern:. 
Es kann ein paar Minuten dauern, bis diese Einstellung wirksam wird.

Wenn ein Team-Mitglied, das noch keine Zwei-Faktor-Authentifizierung verwendet, sich das nächste Mal in pretix einloggt, wird es auf die Seite "Zwei-Faktor-Authentifizierung" weitergeleitet.
Das Mitglied kann diese Seite erst verlassen, wenn es 2FA aktiviert hat (und, falls notwendig, ein Gerät hinzugefügt hat) oder das betreffende Team verlässt.

Wenn Sie mehr über die erhöhte Sicherheit erfahren möchten, welche die Zwei-Faktor-Authentifizierung mit sich bringt, und wie Sie diese für Ihr Benutzerkonto einschalten, lesen Sie unseren Artikel zur [Zwei-Faktor-Authentifizierung](https://docs.pretix.eu/de/guides/two-factor-authentication/).

## Zwei-Faktor-Authentifizierung gemäß der Anforderung einrichten

Wenn pretix Sie direkt nach dem Login zur Seite "Zwei-Faktor-Authentifizierung" weiterleitet und Sie keine andere Seite in pretix öffnen können, hat die Person, welche die Teams in Ihrem Veranstalterkonto verwaltet, die Option zur Verwendung der Zwei-Faktor-Authentifizierung verpflichtend für Ihr Benutzerkonto eingeschaltet.
Um zu erfahren, wie Sie die Zwei-Faktor-Authentifizierung richtig einrichten, lesen Sie unseren Artikel zur [Zwei-Faktor-Authentifizierung](https://docs.pretix.eu/de/guides/two-factor-authentication/).
