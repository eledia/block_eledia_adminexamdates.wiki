# Installation und Konfiguration

## Installation der Plugins für die E-Klausur Terminverwaltung auf dem Buchungssystem

Um die beiden Plugins auf dem Moodle Termin-Buchungssystem zu installieren, kopieren Sie den Ordner mit dem Plugincode „eledia_adminexamdates“ auf dem Moodle-Server nach „moodle/blocks/“, sowie „elediachecklist“ nach „moodle/mod/“
Anschließend müssen Sie auf http://your-moodle/admin (Website-Administration -> Benachrichtigungen) gehen, um den Installationsvorgang auszulösen.
Alternativ dazu können Sie auch die beiden als ZIP-Datei gepackten Plugincode-Ordner „eledia_adminexamdates“  und „elediachecklist“ auf http://your-moodle/admin (Website-Administration -> Plugins → Plugin installieren) hochladen und auf diese Weise installieren.

## Einen Terminverwaltungkurs anlegen auf dem Buchungssystem
Nach der Installation der beiden Plugins auf dem Buchungsystem müssen weitere Einstellungen in den Plugins und auf dem Prüfungssystem vorgenommen werden.
Bitte erstellen Sie danach in einem Kurs auf dem Buchungsystems eine Instanz vom Block eLeDia E-Klausur Terminverwaltung, sowie eine Instanz der Aktivität eLeDia  E-Klausur Termincheckliste, sowie eine Instanz der Aktivität Datenbank für Problemfälle (verborgen). Wählen Sie die Instanz in den Plugin-Einstallungen aus.
__
![Buchungskurs](https://github.com/eledia/block_eledia_adminexamdates/wiki/images/booking_course.png)
![Instanz Checkliste](https://github.com/eledia/block_eledia_adminexamdates/wiki/images/instance_checklist.png)

Tragen Sie in den Plugin-Einstellungn die E-Mail Adresse des Prüfungsteams und die Nutzer-Ids der Verantwortlichen durch Komma getrennt ein:

![E-mail Konfiguration](https://github.com/eledia/block_eledia_adminexamdates/wiki/images/email_conf.png)

Nach der Bestätigung eines Klausurtermins wird für diese Klausur per Webservice auf dem Prüfungssystem ein Kurs in einer Kurskategorie der Prüfungsumgebung angelegt. Wenn die entsprechende Kurskategorie für das Semester fehlt wird diese automatisch erstellt.