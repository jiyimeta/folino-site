---
layout: policy
locale: de
kind: privacy
permalink: /privacy-policy/de/
---
# folino Datenschutzerklärung

Zuletzt aktualisiert: 30. Dezember 2026

Diese Datenschutzerklärung beschreibt, wie folino, die von Harmolo (nachfolgend „wir“ oder „uns“) bereitgestellte Noten-App, Informationen auf iPhone, iPad, Mac, Android und Windows verarbeitet. Für die anderen Apps von Harmolo gilt die [Datenschutzerklärung von Harmolo](https://harmolo.com/privacy-policy/de/).

folino funktioniert ohne Konto. Das Lesen, Abspielen und Bearbeiten von Partituren sowie das Hinzufügen von Anmerkungen erfordern keine Anmeldung, und Ihre Partituren verbleiben auf Ihrem Gerät, sofern Sie sich nicht anmelden oder den KI-Agenten verwenden. Die unten unter „Konto, Synchronisierung und geteilte Gruppen“ beschriebenen Vorgänge finden nur statt, wenn Sie sich für eine Anmeldung entscheiden.

## Informationen, die wir erfassen, und Verwendungszweck

1. **Absturz- und Diagnosedaten**
   folino erfasst Absturz- und Diagnoseinformationen – etwa Absturz-Stacktraces, ein kurzes Protokoll der Schritte vor einem Problem und standardmäßige Geräteangaben (Gerätemodell, Betriebssystemversion, App-Version) – über einen Absturzberichtsdienst (Firebase Crashlytics), um die Stabilität zu verbessern und Fehler zu beheben. Die Software des Dienstes kann zudem technische Diagnosesignale über ihren eigenen Betrieb senden. Sie können Absturzberichte unter „Settings → Privacy“ (Einstellungen → Datenschutz) deaktivieren. Diese Daten werden nicht mit Ihrer Identität verknüpft.

   Unter Windows sendet folino diese Absturz- und Diagnoseinformationen stattdessen an einen Absturzberichtsdienst (Sentry). Benutzernamen in Dateipfaden werden auf Ihrem Gerät aus den enthaltenen Meldungen und Protokollen entfernt, und der Dienst ist so eingestellt, dass er verbleibende Benutzernamen maskiert, bevor der Bericht gespeichert wird. Sie können Absturzberichte unter „Settings → Privacy“ (Einstellungen → Datenschutz) deaktivieren.

   Wenn Sie im Betriebssystem Ihres Geräts erlaubt haben, Absturzberichte mit App-Entwicklern zu teilen, können Apple oder Microsoft uns diese Berichte ebenfalls zur Verfügung stellen.

2. **Nutzungsdaten**
   folino erfasst Nutzungsdaten wie Bildschirmaufrufe, die verwendeten Funktionen und die Anzahl von Elementen über einen Analysedienst (Google Analytics for Firebase), um die Funktionalität zu verbessern. Der Analysedienst erfasst außerdem standardmäßige Kontextangaben – App- und Betriebssystemversion, Gerätemodell, Sprache, Beginn und Dauer der Sitzung – zusammen mit einer Kennung für die App-Installation und leitet aus der Netzwerkadresse einen ungefähren Standort (auf Stadtebene) ab. Es werden keine Namen, E-Mail-Adressen, Kontokennungen oder Inhalte (etwa Titel oder Dateien) an den Analysedienst gesendet, und diese Daten werden nicht mit Ihrer Identität verknüpft. Sie können die Nutzungsanalyse unter „Settings → Privacy“ (Einstellungen → Datenschutz) deaktivieren.

   Unter Windows sendet folino diese Nutzungsdaten direkt an Google Analytics. Dabei werden dieselben standardmäßigen Kontextangaben mit Ausnahme des Gerätemodells erfasst, und statt eines aus Ihrer Netzwerkadresse abgeleiteten ungefähren Standorts wird nur das Land Ihrer Windows-Regionseinstellung gesendet. Es wird dieselbe Art von zufälliger Kennung für die App-Installation verwendet, und Sie können die Nutzungsanalyse unter „Settings → Privacy“ (Einstellungen → Datenschutz) deaktivieren.
   {: #windows-analytics}

3. **Mikrofon** (Mac, Windows)
   Auf dem Mac und unter Windows verwendet die Tonhöhenleiste das Mikrofon, um die Tonhöhe Ihrer Stimme oder Ihres Instruments in Echtzeit anzuzeigen. Dieses Audio wird ausschließlich auf Ihrem Gerät verarbeitet. Es wird niemals aufgezeichnet, gespeichert oder an uns oder Dritte übermittelt.

4. **Konto, Synchronisierung und geteilte Gruppen** (nur, wenn Sie sich anmelden)
   Die Anmeldung ist optional; sie ermöglicht die Synchronisierung Ihrer Bibliothek zwischen Ihren Geräten und das Teilen mit einer Gruppe. Wenn Sie sich anmelden, erfassen wir Folgendes, und diese Daten werden mit Ihrem Konto verknüpft:

   - **Kontoinformationen.** Sie können sich mit Apple, mit Google oder über einen Anmeldelink anmelden, der an Ihre E-Mail-Adresse gesendet wird. Wir erhalten eine Kontokennung, Ihre E-Mail-Adresse (bei „E-Mail-Adresse verbergen“ von „Mit Apple anmelden“ eine Weiterleitungsadresse) und, sofern der Anmeldedienst einen Namen bereitstellt oder Sie einen eingeben, Ihren Namen. Wenn Sie einen Anmeldelink anfordern, wird Ihre E-Mail-Adresse an unseren Server gesendet, der den Link erstellt und die E-Mail über unseren E-Mail-Versanddienstleister versendet (die Seite, auf der Sie eine KI-App verbinden, sendet auf dieselbe Weise statt eines Links einen 6-stelligen Code); wir speichern Einweg-Hashes der Adresse und der Netzwerkadresse, von der die Anfrage kam, sowie die Zeitpunkte der Anfragen, ausschließlich um wiederholte Anfragen zu begrenzen, und löschen sie automatisch, sobald seit der letzten Anfrage ein Tag vergangen ist.
   - **Profil.** Der von Ihnen gewählte Anzeigename und, falls Sie eines hinzufügen, ein Profilfoto. Fotos werden vor dem Hochladen verkleinert und von Standort- und Kamera-Metadaten bereinigt. Ihr Profil wird den Mitgliedern der Gruppen angezeigt, denen Sie angehören, und andere angemeldete Nutzer von folino, die Ihre Kontokennung kennen, können es abrufen.
   - **Ihre Partituren und Anmerkungen.** Wenn die Synchronisierung aktiviert ist (Sie können sie jederzeit unter „Settings“ [Einstellungen] deaktivieren), werden die Partiturdateien in Ihrer Bibliothek, deren Angaben (etwa Titel, Komponist, Dateigröße und ob sie als Favoriten markiert sind), Ihre Anmerkungen, die von Ihnen an Partituren angehängten Audiodateien samt ihrer Ausrichtung auf die Zählzeiten sowie ein Verlauf der von Ihnen vorgenommenen Notenbearbeitungen (einschließlich des Geräts, auf dem sie vorgenommen wurden) in der Cloud gespeichert, damit Ihre anderen Geräte sie erhalten.
   - **Verbesserung der Partiturerkennung.** Wir können synchronisierte Partiturdateien (PDFs und das, was folino daraus gelesen hat) verwenden, um zu bewerten und zu verbessern, wie genau folino Partituren liest, einschließlich des Trainings von Modellen für maschinelles Lernen. Diese Nutzung bleibt bei uns intern, erfolgt getrennt von den Kontoinformationen, und die Daten werden nicht an Dritte weitergegeben. Wenn Sie möchten, dass wir dies beenden, wenden Sie sich an uns.
   - **Geteilte Gruppen.** Gruppen sind nur auf Einladung zugänglich. Was Sie einer Gruppe hinzufügen – Partituren und die daran angehängten Audiodateien, die Anmerkungen, die Sie als geteilt markieren, sowie Name und Bild der Gruppe –, ist für die Mitglieder der Gruppe sichtbar, zusammen mit Ihrem Anzeigenamen und Ihrem Profilfoto. Anmerkungen, die Sie als privat markieren, werden bei der Gruppe gespeichert, aber anderen Mitgliedern nicht angezeigt; der Administrator der Gruppe hat technischen Zugriff darauf, damit sie beim Löschen einer Gruppe entfernt werden können, und folino zeigt sie dem Administrator niemals an.
   - **Aktivität bei geteilten und synchronisierten Partituren.** Während Sie eine synchronisierte oder geteilte Partitur geöffnet haben, können Ihre anderen Geräte und die Mitglieder der betreffenden Gruppe sehen, dass Sie sie ansehen oder bearbeiten und wo sich Ihr Cursor befindet. Diese Informationen werden entfernt, wenn Sie die Partitur schließen oder offline gehen. Während Sie eine synchronisierte Partitur bearbeiten, wird eine kurzlebige Bearbeitungssperre mit Ihrem Anzeigenamen gespeichert, damit nicht zwei Personen gleichzeitig bearbeiten.
   - **Gerätekennung.** Eine zufällige Kennung, die für jede Installation der App erstellt wird, wird zusammen mit der oben genannten Aktivität, der Bearbeitungssperre und dem Bearbeitungsverlauf gespeichert, damit Ihre eigenen Geräte voneinander unterschieden werden können. Sie wird nicht für Werbung oder Tracking verwendet.
   - **Abonnements.** Der Kauf von folino plus oder folino pro ist optional und erfordert ein angemeldetes Konto; der Tarif gehört zu diesem Konto, und das Erstellen und Bearbeiten von Partituren bleibt kostenlos. Der Kauf wird vom App Store (iPhone, iPad, Mac), von Google Play (Android) oder vom Microsoft Store (Windows) abgewickelt; Zahlungskarten- oder Abrechnungsdaten erhalten wir nie. Um den Tarif anzuwenden, sendet die App die signierten Transaktionsinformationen des Stores an unseren Server, der sie beim Store überprüft und einen Abonnementdatensatz speichert (Store, Produkt – Tarif und Laufzeit –, Status des Abonnements, Kauf- und Ablaufdatum sowie die Transaktionskennung des Stores) zusammen mit einem Kauf-Token, das den Kauf mit Ihrem Konto verknüpft; nur der resultierende Tarif (zum Beispiel „plus“) wird in das Konto selbst geschrieben, und die App liest nur diesen. Der Store (Apple) benachrichtigt unseren Server über Verlängerungen, Kündigungen und Erstattungen, und unser Server fragt den Abonnementstatus außerdem regelmäßig beim Store ab, um den Datensatz aktuell zu halten. Diese Daten werden ausschließlich zur Bereitstellung Ihres Tarifs verwendet, nicht für Werbung oder Tracking.
   - **Meldungen und Feedback.** Wenn Sie ein Mitglied oder eine Gruppe melden oder Feedback senden, öffnet Ihre eigene E-Mail-App eine Nachricht an uns, die die zur Bearbeitung erforderlichen Kennungen (zum Beispiel die Gruppe, das Mitglied und Ihre Kontokennung) sowie Ihre App-Version, Betriebssystemversion und Ihr Gerätemodell enthält. Es wird nichts gesendet, sofern Sie diese E-Mail nicht senden.

   Wir verwenden diese Informationen ausschließlich zur Bereitstellung dieser Funktionen – Anmeldung, Synchronisierung, Teilen mit Ihren Gruppen, Anwendung eines Abonnementplans und Bearbeitung von Meldungen – sowie zur oben beschriebenen Verbesserung der Partiturerkennung. Die Daten werden bei unserem Cloud-Anbieter gespeichert und sind nicht Ende-zu-Ende-verschlüsselt, sodass sie für uns als Betreiber des Dienstes zugänglich sind; wir greifen nur darauf zu, wenn dies erforderlich ist, um den Dienst zu betreiben, die Partiturerkennung zu verbessern, auf eine Meldung zu reagieren oder gesetzliche Vorschriften einzuhalten.

5. **KI-Agent** (Mac, Windows, nur wenn Sie ihn einrichten)
   Das KI-Agent-Panel lässt Sie einen KI-Agenten, den Sie bereits nutzen – Claude Code von Anthropic oder Codex von OpenAI –, Ihre Partituren lesen und bearbeiten. Es tut nichts, bis Sie es einrichten, und bevor ein Agent zum ersten Mal verwendet wird, bittet folino Sie um Erlaubnis, ihm Ihre Daten zu senden. Wenn Sie ihn verwenden, werden Ihre Nachrichten, die Liste der Partituren in Ihrer Bibliothek, der Inhalt der Partitur, mit der das Panel arbeitet, und der anderen Partituren, die der Agent liest (einschließlich Gruppenpartituren), sowie die Seiten angehängter Dateien, die sich der Agent ansieht, vom Programm dieses Agenten unter Ihrem eigenen Konto an Anthropic oder OpenAI gesendet; es gelten die Bedingungen und die Datenschutzerklärung des jeweiligen Unternehmens. Nichts davon läuft über unsere Server, und wir erhalten es nicht. Sie können Ihre Erlaubnis unter „Settings → Agent“ (Einstellungen → Agent) widerrufen.

   Der Agent kann außerdem im Web suchen und Webseiten öffnen, um Ihnen zu antworten. Wonach er sucht, wird an Anthropic oder OpenAI gesendet. Wenn Claude Code eine Webseite öffnet, erhält die Website übliche Anfrageinformationen wie Ihre Netzwerkadresse, und der Inhalt der Seite wird an Anthropic gesendet.

   Ein KI-Agent, den Sie selbst mit folino verbinden, zum Beispiel über ein Terminal, liest die geöffnete Partitur. Andere Partituren in Ihrer Bibliothek liest er nur, solange „Allow reading other scores in the library“ unter „Settings → Agent“ (Einstellungen → Agent) aktiviert ist; standardmäßig ist es deaktiviert.

6. **Verbindung mit anderen KI-Apps** (nur, wenn Sie eine verbinden)
   Sie können KI-Apps wie Claude oder Muse mit Ihrem folino-Konto verbinden. Nach dem Verbinden erhält die KI-App die Liste Ihrer eigenen synchronisierten Partituren und liest den Inhalt dieser Partituren, soweit Ihre Anfragen dies erfordern. Wenn Sie die Bearbeitung erlauben, kann sie auch Partituren ändern und erstellen. Diese Daten werden über unseren Server an das Unternehmen übermittelt, das die KI-App anbietet; es gelten die Bedingungen und die Datenschutzerklärung dieses Unternehmens. Wenn Sie es erlauben, gilt dasselbe für die Partituren der Gruppen, denen Sie angehören. Partituren, die Sie mit einer Gruppe teilen, können ebenso an KI-Apps gesendet werden, die andere Mitglieder verbinden. Der Administrator einer Gruppe kann die Nutzung von KI-Apps für die Gruppe deaktivieren.

   Um die Verbindung aufrechtzuerhalten, speichern wir den Namen der KI-App, die ihr von Ihnen erteilten Berechtigungen, die Zeitpunkte der Verbindung und der letzten Nutzung, verschlüsselte Anmeldeinformationen sowie die Kennungen und die Anzahl der von ihr bearbeiteten Partituren. Eine Verbindung endet 90 Tage nach ihrer letzten Nutzung oder ein Jahr nach ihrer Herstellung; ihr Datensatz wird dann automatisch gelöscht. Die Kennungen und die Anzahl der bearbeiteten Partituren werden etwa einen Monat nach der letzten Bearbeitung automatisch gelöscht. Zum Beenden entfernen Sie die Verbindung zu folino in den Einstellungen der KI-App. Wenn Sie möchten, dass auch der Datensatz der Verbindung auf unserem Server sofort gelöscht wird, kontaktieren Sie uns unter der unten angegebenen E-Mail-Adresse.

folino zeigt keine Werbung an. Wir verkaufen keine personenbezogenen Daten und verwenden sie nicht für das Tracking über Apps oder Websites anderer Unternehmen hinweg.

## Dienstleister und Weitergabe personenbezogener Daten

Wir geben personenbezogene Daten nicht an Dritte weiter, außer wie in dieser Erklärung beschrieben oder wenn dies gesetzlich vorgeschrieben ist. Die folgenden Dienstleister verarbeiten Daten in unserem Auftrag:

- **Google (Firebase)** – Kontoanmeldung (Firebase Authentication), Cloud-Speicherung synchronisierter und geteilter Daten (Cloud Firestore, Cloud Storage, Realtime Database), Serverfunktionen, Integritätsprüfungen der App (Firebase App Check), Konfiguration, Absturzberichte (Firebase Crashlytics) und Nutzungsanalyse (Google Analytics for Firebase; unter Windows Google Analytics).
- **Sentry** – Absturzberichte unter Windows.
- **Cloudflare** – Cloud-Speicherung der an Partituren angehängten Audiodateien (Cloudflare R2).
- **Resend** – Zustellung von Anmelde-E-Mails.
- **Apple und Google** – wenn Sie „Mit Apple anmelden“ oder „Über Google anmelden“ wählen, wickelt dieser Dienst Ihre Anmeldung gemäß seiner eigenen Datenschutzerklärung ab. Wenn Sie ein Abonnement kaufen, wickelt außerdem der App Store bzw. Google Play die Zahlung nach den jeweils eigenen Bedingungen und der jeweils eigenen Datenschutzerklärung ab.
- **Microsoft** – wenn Sie unter Windows ein Abonnement kaufen, wickelt der Microsoft Store die Zahlung nach seinen eigenen Bedingungen und seiner eigenen Datenschutzerklärung ab.
- **GitHub** – folino lädt zusätzliche Instrumentenklänge sowie das Modell, mit dem es eine Aufnahme in Einzelspuren (Stems) trennt, von GitHub herunter; GitHub erhält dabei standardmäßige Anfrageinformationen wie Ihre Netzwerkadresse.

Inhalte, die Sie einer geteilten Gruppe hinzufügen, werden bestimmungsgemäß mit den Mitgliedern dieser Gruppe geteilt.

Wenn Sie den KI-Agenten verwenden, werden die oben unter „KI-Agent“ beschriebenen Daten unter Ihrem eigenen Konto an Anthropic oder OpenAI gesendet. Diese sind nicht unsere Dienstleister, und es gelten ihre eigenen Datenschutzerklärungen.

Wenn Sie eine andere KI-App verbinden, werden die oben unter „Verbindung mit anderen KI-Apps“ beschriebenen Daten auf Ihre Anfrage hin an das Unternehmen gesendet, das diese App anbietet. Dieses ist nicht unser Dienstleister, und es gilt seine eigene Datenschutzerklärung.

Ihre Daten können in anderen Ländern als Ihrem eigenen gespeichert und verarbeitet werden, darunter Japan, Singapur und die Vereinigten Staaten.

## Aufbewahrung und Löschung von Daten

- **Absturz- und Diagnosedaten** werden vom Absturzberichtsdienst für einen begrenzten Zeitraum aufbewahrt und anschließend gelöscht. Firebase Crashlytics bewahrt Absturzdaten 90 Tage lang auf, bevor mit deren Entfernung aus den Live- und Backup-Systemen begonnen wird. Unter Windows bewahrt Sentry Absturzdaten 30 Tage lang auf.
- **Nutzungsdaten** werden vom Analysedienst für den von uns festgelegten Aufbewahrungszeitraum aufbewahrt, höchstens 14 Monate.
- **Konto- und synchronisierte Daten** werden aufbewahrt, bis Sie Ihr Konto löschen. Der Verlauf der Notenbearbeitungen wird etwa 12 Monate nach der jeweiligen Bearbeitung automatisch gelöscht. Eine Partitur, die Sie nach „Recently Deleted“ (Zuletzt gelöscht) verschieben, wird von Ihren anderen Geräten entfernt, ihre Kopie auf dem Server wird jedoch aufbewahrt, bis Sie Ihr Konto löschen. Eine Audiodatei, die Sie von einer Partitur entfernen, wird etwa 30 Tage später vom Server gelöscht, und die Audiodateien einer Partitur, die Sie nach „Recently Deleted“ verschieben, werden etwa 30 Tage nach dem Verschieben gelöscht. Außerdem können wir Audiodateien oder andere Inhalte nach einer Meldung einer Rechtsverletzung entfernen, wie in den [folino-Nutzungsbedingungen](/terms/en/) beschrieben.
- **Löschen Ihres Kontos.** „Settings → Account → Delete Account…“ (Einstellungen → Konto → Konto löschen…) löscht Ihr Konto zusammen mit den dafür gespeicherten Partituren, Anmerkungen, dem Bearbeitungsverlauf, dem Profil und den Fotos und entfernt Sie aus Ihren Gruppen (eine Gruppe, deren letztes Mitglied Sie waren, wird gelöscht). Partituren, die Sie einer weiterhin bestehenden Gruppe hinzugefügt haben, bleiben für deren andere Mitglieder verfügbar, und Kopien, die bereits auf die Geräte anderer Mitglieder heruntergeladen wurden, können nicht zurückgeholt werden. Daten auf Ihrem eigenen Gerät werden durch das Löschen Ihres Kontos nicht gelöscht.
- **Die Deinstallation von folino unter Windows** entfernt, was folino in seinem eigenen Speicher auf diesem PC aufbewahrt, etwa Ihre Bibliothek und Ihre Einstellungen. Wenn Sie angemeldet sind, wird Ihre Anmeldung nur in der Windows-Anmeldeinformationsverwaltung auf diesem PC gespeichert und bleibt dort auch nach der Deinstallation erhalten; melden Sie sich vor der Deinstallation in folino ab, oder entfernen Sie sie in der Anmeldeinformationsverwaltung.
- **Abonnementdatensätze.** Das Löschen Ihres folino-Kontos kündigt Ihr Abonnement beim Store nicht; kündigen Sie es in den Abonnementeinstellungen des App Store, von Google Play bzw. des Microsoft-Kontos. Beim Löschen Ihres Kontos entfernen wir das Kauf-Token und die Verknüpfung des Datensatzes mit Ihrem Konto. Der Abonnementdatensatz selbst wird ohne die Verknüpfung mit Ihnen als Nachweis eines Store-Kaufs für Buchhaltung und Erstattungen aufbewahrt sowie damit „Käufe wiederherstellen“ (Restore Purchases) ein aktives Abonnement später einem neuen Konto wieder zuordnen kann.
- Sie können außerdem Auskunft über die mit Ihrer Nutzung von folino verbundenen Daten, deren Berichtigung oder deren Löschung beantragen, indem Sie uns unter der unten angegebenen E-Mail-Adresse kontaktieren.

## Änderungen dieser Erklärung

Wir können diese Datenschutzerklärung bei Bedarf aktualisieren. Änderungen treten in Kraft, sobald sie auf dieser Seite veröffentlicht werden.

## Kontakt

Anbieter: Harmolo
E-Mail: contact@harmolo.com
