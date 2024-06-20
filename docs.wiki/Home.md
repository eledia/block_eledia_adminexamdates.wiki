
eLeDia Prüfungsterminbuchungstool

bestehend aus

Aktivität mod_elediachecklist
Block block_eledia_adminexamdates

Inhalt
1. Allgemeine Beschreibung
2. Die Funktionsweise aus Sicht der Rolle Trainer/in
3. Die Funktionsweise aus Sicht der Rolle Administrator/in
   3.1 Kalender – Prüfungstermine – Buchung 3.2 Prüfungstermin-Liste
   3.2.1 Termincheckliste
   3.2.2 Qualitätsmanagement
   3.2.3 Endabnahme
   3.2.4 Probleme
   3.2.5 E-Mail Funktionen
   3.3 unbestätigte Prüfungstermine
   3.4 Neuer Prüfungstermin
   3.5 Prüfungstermin-Statistik
   3.6 Report
4. Systemweite Plugin-Einstellungen
   4.1 Plugin mod_elediachecklist
   4.2 Block block_eledia_adminexamdatest
5. Plugin-Einstellungen auf Kursebene


-----------------------

1. Allgemeine Beschreibung
   
    Die Prüfungstermine werden mit dem Plugin "block_eledia_adminexamdates" verwaltet ("eLeDia E-Klausur Termin-Verwaltung"). Über die Weboberfläche von "block_eledia_adminexamdates" gelangt man dann zu den Checklisten des einzelnen Prüfungstermins.
   Es gibt insgesamt drei Checklist-Typen, die zu jedem Prüfungstermin erstellt werden können, und zwar den Typen: "Termincheckliste", "Qualitätsmanagement" und "Endabnahme".
   Die aktuellen Angaben aller drei Checklisten können jeweils in ein PDF-Dokument angezeigt (und gespeichert) werden.

2. Die Funktionsweise aus Sicht der Rolle Trainer/in
   ![](C:\git\other\eledia_adminexamdates_wiki_doku\images\image_2.png)
    Die Trainer/innen legen im Kurs den Block eLeDia E-Klausur Termin-Verwaltung über Block hinzufügen an, falls dies nicht schon durch die Systemadministration erfolgt ist.
   Bei einem Klick auf den Button Prüfungsterminplanung werden die Trainer/innen weitergeleitet zu den unbestätigten Prüfungsterminen.
   Um einen neuen Prüfungstermin zu buchen, wechseln die Trainer/innen in den Reiter Kalender-Prüfungstermine-Buchung.
   Hier haben die Trainer/innen nun die Möglichkeit ein Datum für die Prüfung über das DropDown Menü auszuwählen oder sie klicken direkt im Kalender auf den entsprechenden Kalendertag.
![](C:\git\other\eledia_adminexamdates_wiki_doku\images\image_3.png)
Wurde ein Kalendertag angeklickt, öffnet sich folgende Eingabemaske, die von den Trainer/innen auszufüllen ist.
Beachten Sie folgende Eingabehinweise:
Fachbereich: Auswahl des relevanten Fachbereichs
Klausurbezeichnung: „JJJJMMTT Fachbereich Prüfer:in/Dozent:in Freier text“
Klausur-Schreibzeit: Angabe in Minuten
Dozent:in/Prüfer:in: Auswahl aus Personen, die sich in globaler Gruppe Dozent/Klausurenverantwortliche befinden
Ansprechpartner:in: alle relevanten Ansprechpartner:innen sind hier zu hinterlegen




Nachdem alle notwendigen Daten für die Prüfungsterminbuchung eingegeben sind, muss der Termin gespeichert werden. Die Trainer/innen, die den Termin gebucht haben, finden diese durchgeführte Buchung im Reiter unbestätigten Prüfungstermine. Die unbestätigte Terminbuchung kann von dem/der Trainer/in bearbeitet oder storniert werden. Der Termin ist so lange in dem Reiter sichtbar bis dieser von der verantwortlichen Person bestätigt wurde.




Ist der Termin bestätigt, finden die Trainer/innen ihn im Reiter bestätigte Prüfungstermine. Die Trainer/innen sehen in dieser Ansicht den Bearbeitungsstand der Klausur sowie das Fälligkeitsdatum. Sobald die entsprechende Checkliste von der prüfungsverantwortlichen Person abgehakt ist, erscheint auch hier ein Haken.


Ändert sich die Anzahl der an der Klausur teilnehmenden Personen können Trainer/innen diese durch  Klick auf den Button „Bearbeiten“ in der Terminbuchung anpassen.

Fallen weitere Änderungswünsche an, können die Trainer/innen nach Klick auf den Button Änderungsanfrage diese verschriftlichen und an das verantwortliche Prüfungsteam versenden.

3. Die Funktionsweise aus Sicht der Rolle Administrator

    Das Prüfungsteam mit administrativen Rechten im Kurs öffnet die Blockleiste und klickt im Block eLeDia E-Klausur Termin-Verwaltung auf den Button Prüfungsterminplanung. Es öffnet sich die Prüfungsterminverwaltung.

3.1 Kalender – Prüfungstermine – Buchung
Im Reiter Kalender-Prüfungstermine-Buchung sind alle vergangenen und zukünftigen Prüfungsbuchungen kalendarisch dargestellt. Die Wochenansicht kann über die kleinen grünen Pfeilen vor und zurück bewegt werden. Über die Auswahl eines konkreten Datums kann der Kalender danach gefiltert werden. Ein gebuchter Prüfungstermin erscheint im Kalender als grüner Block, der sich über die gebuchte Prüfungszeit erstreckt und den jeweiligen Namen der Prüfung trägt.

Für detailliertere Informationen zu einem Prüfungstermin kann der Mauszeiger auf den Block im Kalender geführt oder auf den Block geklickt werden. Das Prüfungsteam kann darüber den Prüfungstermin bearbeiten oder stornieren.

Weiterhin ist es für das Prüfungsteam möglich einen neuen Prüfungstermin im Kalender zu erstellen indem in ein konkretes Datum im Kalender mit einem Doppelklick geklickt wird.
Das Prüfungsteam wird dann aufgefordert zu entscheiden, ob der zu erstellende Termin ein neuer Prüfungstermin sein soll oder, ob es sich um Sonderräume handelt.

Neuer Prüfungstermin
An dieser Stelle öffnet sich das bereits bekannte Formular zur Erstellung eines Prüfungstermins. Dieses muss entsprechend ausgefüllt und gespeichert werden, damit im Kalender ein neuer Prüfungstermin eingetragen wird.


Sonderräume buchen
Die Funktion Sonderräume buchen ermöglicht es dem Prüfungsteam Prüfungstermine für vorab definierte und hinterlegte Sonderräume zu erstellen. Es können ein oder mehrere Sonderräume für einen Termin ausgewählt werden. Weiterhin ist der Buchungsbeginn mit Datum und Uhrzeit festzulegen sowie die Buchungsdauer in Minuten, der Zeitraum in dem der oder die Sonderräume in Verwendung sein werden. Sind die Einstellungen hinterlegt, muss die Buchung gespeichert werden, damit sie im Kalender angezeigt wird.


3.2 Prüfungstermin-Liste
Der Reiter Prüfungstermin-Liste ist eine tabellarische Übersicht aller unbestätigten und bestätigten Prüfungstermine in einem  Semester. Diese sind chronologisch nach dem Kalendermonat sowie dem Prüfungsdatum geordnet. Weiterhin gibt die Liste Auskunft über die Bezeichnung der Klausur, die Prüfer:innen/Dozent:innen, Ansprechpartner:innen, den Prüfungsraum, die Betreuer:innen, die Prüflinge, sowie über den Status der Terminbuchung (rot=beantragt, grün=bestätigt).

Damit in der Tabelle die Prüfungstermine eines Semester angezeigt werden, ist dieses aus der DropDown Liste links oberhalb der Tabelle auszuwählen. Zudem können die Prüfungstermine nach einem ein konkretes Zeitfenster gefiltert werden. Es werden dann in der Tabelle nur die Prüfungstermine angezeigt, die in dem Zeitraum von MMJJJJ bis MMJJJJ lagen bzw. liegen. Diese Übersicht der Prüfungstermine kann vom Prüfungsteam als Excel oder PDF Datei heruntergeladen werden. Die Button hierfür befinden sich rechts oberhalb der Tabelle.

Über die Prüfungstermin-Liste gelangt das Prüfungsteam auch zu den jeweiligen Checklisten der Prüfungstermine. Der Button Checkliste befindet sich in der letzten Spalte eines Tabelleneintrags.

Nach Klick auf Checkliste öffnet sich für den jeweiligen Prüfungstermin die Termincheckliste, die Liste des Qualitätsmanagement, die Checkliste für die Endabnahme. Unter dem Reiter Probleme befindet sich ein Link zur Problemdatenbank.


3.2.1 Termincheckliste

Die Termincheckliste beinhaltet einzelne durchzuführende Tätigkeiten rund um den jeweiligen Prüfungstermin, dessen Terminvorgaben von den Mitarbeitern eingehalten und erledigt werden sollten. Die Einträge der Liste sind chronologisch sortiert (nach der Spalte "Days related to exam"), so daß die Liste von "oben nach unten" abgearbeitet werden kann. Sobald ein Punkt erledigt ist, wird vor diesem ein Häkchen gesetzt. Die Checkliste kann über den grünen Button Export PDF als PDF exportiert werden.


3.2.2 Qualitätsmanagement

Das Qualitätsmanagement enthält verschiedenen Checkpunkte mit Unterpunkten zu durchzuführenden Tätigkeiten, die vor, während sowie nach der Klausur von den Mitarbeiter:innen erledigt werden sollten, um eine reibungslosen Ablauf der Klausur zu garantieren und diesen Prozess zu standardisieren. Diese Liste kann ebenfalls von „oben nach unten“ abgearbeitet werden. Ist ein Punkt erledigt, ist ein Häkchen zu setzen. Die Checkliste kann über den grünen Button Export PDF als PDF exportiert werden.

3.2.3 Endabnahme

Die Endabnahme enthält Checkpunkte zur Durchführung einer Testklausur mit Dummy. Die Checkliste beinhaltet Punkte, die bei der Durchführung der Testklausur von den Mitarbeiter:innen überprüft und beachtet werden sollten. Auch hier können die Checkpunkte von „oben nach unten“ abgearbeitet und abgehakt werden.


3.2.4 Probleme
Unter Probleme findet sich die Verlinkung zu der Datenbank für Problemfälle. Sollten Probleme bezüglich eines Prüfungstermins auftreten, können diese von dem Prüfungsteam in dieser Datenbank gesammelt und deren Lösung nachgehalten werden.
In Abhängigkeit von einem konkreten Klausurnamen, der automatisch übernommen wird, wenn im Reiter Probleme auf den Link zur Problemdatenbank geklickt wird, ist das Formular zur Problemschilderung auszufüllen. Notwendige Anhänge können hochgeladen werden. Sofern ein Problem gelöst ist, ist ein Häkchen bei Problem behoben zu setzen.



In der Listenansicht der Datenbank werden alle eingetragenen Probleme tabellarisch dargestellt. Über die Funktion Einträge pro Seite kann die Anzahl der anzuzeigenden Einträge auf einer Seite angepasst werden. Über die Suchzeile kann mittels Schlagwörtern nach einem bestimmten Eintrag in der Datenbank gesucht werden. Es ist möglich die Einträge der Datenbank nach einer Spalte auf- oder absteigend zu sortieren. Die erweitere Suche öffnet eine detaillierte Suchmaske, die das Filtern nach einem konkreten Eintrag mittels mehrerer Merkmale ermöglicht.
Die erste Spalte der Tabelle ermöglicht es einen oder mehrere Tabelleneinträge auszuwählen und diese mittels des Buttons Auswahl löschen aus der Datenbank zu entfernen.
Enthalten Datenbankeinträge Dateien so können diese in der Spalte Dateien angeklickt und damit heruntergeladen werden.
In der letzten Tabellenspalte eines jeden Eintrags führt das Einstellungsrad zur Bearbeitung der Inhalte des Eintrags. Ein Klick auf die Lupe öffnet die Einzelansicht des Datenbankeintrags. Um einen Eintrag aus der Datenbank zu entfernen, kann auf das Tonnen Symbol geklickt werden.


3.2.5 E-Mail Funktionen
Sofern aus der Prüfungstermin-Liste eine Prüfung ausgewählt und deren Checkliste geöffnet wurde, besteht nur unter dem Reiter Termincheckliste die Möglichkeit die Checkliste per E-Mail zu versenden oder ebenfalls per E-Mail an die Klausurvor- und Klausurnachbereitung zu erinnern.



In der Termincheckliste befinden sich auf der linken grau unterlegten Spalte drei Button für die benannten E-Mail-Funktionen:
• Sende Checklisten
• Erinnerung Klausurvorbereitung
• Erinnerung Klausurnachbereitung


Nach dem Klick auf einen der Button besteht die Möglichkeit eine optionale E-mail Adresse einzugeben an welche die Checkliste oder Erinnerung gesendet werden soll.  Bleibt die Zeile leer, erhalten nur die Klausurverantwortlichen sowie die Dozenten die E-Mail nach dem Klick auf „send“.



3.3 unbestätigte Prüfungstermine
Im Reiter unbestätigte Prüfungstermine laufen alle Terminanfragen und Änderungsanfragen ein, die ein Aktion des Prüfungsteams erfordern.
Button Bearbeiten
Der Button Bearbeiten ermöglicht es dem Prüfungsteam die Daten des gebuchten Prüfungstermins zu verändern. Sofern die Prüfung nicht dem Standard „Reguläre Prüfung“ entspricht kann die Prüfungskategorie „Semesterbegleitender Test“ ausgewählt werden. Weicht auch der benötigte Prüfungsraum vom Standard ab, können ein anderer oder mehrere andere Räume ausgewählt werden. Die weiteren Eingabefelder entsprechen dem Terminbuchungsformular.


Button Stornieren
Stornieren dient dazu einen gebuchten Prüfungstermin abzusagen und diesen aus dem Kalender zu löschen. Bevor die Stornierung durchgeführt wird, muss das Prüfungsteam diesem aktiv zustimmen.


Button Bestätigen
Mit Bestätigen stimmt das Prüfungsteam dem gebuchten Prüfungstermin zu. Der Termin ist dann im Reiter bestätigte Prüfungstermine der Trainer/innen sichtbar.
Button Teiltermine
Teiltermine ermöglicht dem Prüfungsteam in Abhängigkeit von dem  gebuchten Prüfungstermin weiteren Untertermine je nach Prüfungsraum zu erstellen. Sollten Prüfungstermin und Prüfungszeit von der ursprünglichen Terminanfrage abweichen, kann das Prüfungsteam diese für den Teiltermin neu auswählen. In der Kategorie Prüfungsräume sind Häkchen bei den Räumen zu setzen für die der Teiltermin erstellt werden soll. Je ausgewählten Raum öffnet sich nachfolgend eine Eingabemaske. Hier kann optional die Anzahl der Teilnehmenden im Raum angegeben sowie die Namen der Betreuer:innen und der Klausuraufsicht ausgewählt werden. Zum Abschluss müssen die Einstellungen für den  Teiltermin gespeichert werden.



3.4 Neuer Prüfungstermin
Im Reiter Neuer Prüfungstermin kann analog zur Beschreibung unter 3.1 Kalender – Prüfungstermine – Buchung ein Neuer Prüfungstermin erstellt oder Sonderräume gebucht werden.
3.5 Prüfungstermin-Statistik
Im Reiter Prüfungstermin-Statistik hat das Prüfungsteam die Möglichkeit Statistiken anhand der Prüfungskategorien reguläre Prüfung und/oder Semesterbegleitender Test je nach Fachbereich/en zu erstellen. Der Betrachtungszeitraum kann das Semester sein oder ein konkretes Datum.



3.6 Report
Hinter dem Reiter Report verbirgt sich ein tabellarischer Bericht der alle durchgeführten Checklistenpunkte je Prüfungstermin auflistet. Diese können nach dem Namen der Prüfung „Exam name“ oder nach dem Datum geordnet werden. Es kann ein Zeitraum eingegeben werden für den alle relevanten Einträge angezeigt werden sollen. Weiterhin gibt es eine Suchzeile für die Schlagwortsuche. Bei einem Klick auf die Bezeichnung öffnet sich die zum Prüfungstermin dazugehörige Checkliste.


4. Systemweite Plugin-Einstellungen

4.1 Plugin mod_elediachecklist
Über die Website-Administration → Plugins → Plugin Übersicht→ zusätzliche Plugins können die systemweiten Einstellungen des Plugins "mod_elediachecklist" vorgenommen werden.


Es besteht die Möglichkeit den Inhalt zur Erinnerung an die Klausurvorbereitung anzupassen. Dazu können mehrere Punkte aus der Termincheckliste markiert oder abgewählt werden. Um mehrere Punkte zu markieren, halten Sie die Strg-Taste gedrückt.

Auch der Inhalt der Erinnerung an die Klausurnachbereitung ist im Rahmen der Punkte der Termincheckliste veränderbar. Wie oben beschrieben, können mehrere Punkte markiert oder abgewählt werden.
Weiterhin können Änderungen bezüglich der Datenbank für Problemfälle vorgenommen werden.
Sofern Änderungen in den Einstellungen vorgenommen werden, ist es wichtig diese auch zu speichern, damit Sie in Moodle übernommen werden.
4.2 Block block_eledia_adminexamdatest
Über die Website-Administration → Plugins → Blöcke → eLeDia E-Klausur Termin-Verwaltung  können die systemweiten Einstellungen des Blocks "block_eledia_adminexamdatest" vorgenommen werden.
Bereits nach der Installation des Plugins wird vom Systemadministrator die URL des Prüfungssystems sowie der API Token eingetragen und soll dann nicht mehr verändert werden.
Im Feld Konfiguration der Prüfungsräume werden alle Prüfungsräume angelegt, die im Block Prüfungsterminverwaltung zur Durchführung der Prüfungen zur Verfügung stehen sollen. Die Eingabelogik ist wie fogt:
Raum-ID| Name|max. Teinehmerzahl/Raumkapazität|Raumfarbe
Beispiel: PR1|Prüfungsraum 1|100|#E91E63
pro Raum erfolgt die Eingabe in einer neuen Zeile


Weiterhin kann ausgewählt werden, für welche Fachbereiche Prüfungsterminanfragen zugelassen werden sollen. Die Trainer/innen und das Prüfungsteam können bei der Prüfungsterminplanung nur auf die, an dieser Stelle ausgewählten Fachbereiche zugreifen.






Außerdem können Zeitfenster definiert werden für den frühesten Beginn und das späteste Ende einer Prüfung. Auch die Kalenderansicht dazu wird hier angepasst. Pausenzeiten in Minuten werden definiert sowie ein zeitlicher Abstand zwischen zwei Prüfungsblöcken.


Wichtig ist auch die Auswahl der globalen Gruppe der Prüfer:innen, deren Mitglieder dann im Prüfungsterminformular zur Auswahl als Prüfer:in/Dozent:in stehen. Wer nicht dieser globalen Gruppe zugewiesen ist, steht nicht als Prüfer:in /Dozent:in zur Verfügung.

Für die farbliche Darstellung von unbestätigten und nicht verfügbaren Terminen in der Kalenderansicht können in den Feldern Rahmenfarbe 1 und 1 Farbcodes eingegeben werden.



Damit in der Kalenderansicht auch Feiertage bzw. Tage an denen keine Prüfungen stattfinden sollen, als solche für die Trainer/innen sichtbar sind, können diese unter Konfiguration der Feiertage eingetragen werden. Die Eingabe erfolgt nach folgender Logik:
TT.MM.JJJJ|Name des Feiertags
01.01.2022|Neujahr
pro Feiertag erfolgt die Eingabe in einer neuen Zeile


Wichtig für die korrekte Funktionsweise des Blocks ist, die Auswahl einer Instanz der Aktivität eLeDia Checklist, die als Checkliste verlinkt ist.

Alle Änderungen, die in den Einstellungen des Blocks vorgenommen werden, müssen gespeichert werden, damit sie im System umgesetzt werden.


5. Plugin-Einstellungen auf Kursebene
   Bei der Nutzung der Prüfungsterminverwaltung ist es wichtig, dass es im Moodle System nur ein Kurs mit dem Namen Prüfungsterminplanung angelegt wird.

In diesen Kurs werden alle User, die Prüfungstermine buchen dürfen in der Rolle Trainer/in eingeschrieben. Alle User, die zum Prüfungsteam gehören und die Prüfungsterminbuchungen verwalten, müssen die Rolle Administrator/in bzw. die Rolle Trainer/in mit erweiterten Rollenrechten zugewiesen bekommen.
Um die Aktivitäten und den Block anzulegen ist zunächst der Bearbeitungsmodus im Kurs zu aktivieren. Über Aktivität oder Material hinzufügen, öffnet sich das Menü in welchem die Aktivität eLeDia Checklist auszuwählen ist. Nachfolgen öffnet sich die Einstellungsmaske für diese Aktivität.

Für die Aktivität muss ein Name vergeben werden, wie zum Beispiel Checklisten Prüfungsterminverwaltung. Die anzulegende Aktivität kann im Texteditor beschrieben werden. Diese Beschreibung kann beim setzen des Häkchens im Kurs angezeigt werden. Wird kein Haken gesetzt, ist die Beschreibung erst beim Öffnen der Aktivität Checkliste sichtbar.




Folgend können weitere Einstellungen vorgenommen werden:

Wir die Prüfungsterminverwaltung von Usern mit administrativen Rechten und Rollen durchgeführt, können die Standard Einstellungen der Aktivität übernommen werden.
Die Kategorien weitere Einstellungen, Voraussetzungen, Aktivitätsabschluss und Tags können übersprungen werden. Wichtig ist es die Einstellungen der Aktivität Checkliste zu speichern und dann in den Kurs zurückzukehren.
Neben der Aktivität Checkliste ist auch noch die Datenbank für Problemfälle im Kurs Prüfungsterminplanung anzulegen. Die Anlage erfolgt analog zur Aktivität Checkliste.

Auch hier muss ein Name vergeben werden, in diesem Fall Datenbank für Problemfälle.
Folgende Einstellungen für die Einträge sind vorzunehmen. Alle weiteren Kategorien können übersprungen werden. Speichern am Ende der Einstellungsoptionen nicht vergessen.

Im Kurs „Kurs für Prüfungsterminplanung“ zeigt sich nun folgende Ansicht, der angelegten Aktivitäten.



Im letzten Schritt ist in der Blockleiste des Kurses der Block eLeDia E-Klausur Termin-Verwaltung  mit folgender Konfiguration hinzuzufügen.

