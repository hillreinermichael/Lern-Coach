## V1.063
- Tagesaufgaben zeigen den aktuellen Fortschritt direkt hinter dem Titel als Prozentwert.
- Fortschritt wird anhand der jeweiligen Ziele berechnet: Lernrunden, richtige Fragen in Folge, unterschiedliche Units, beantwortete Fragen und aktive Lernzeit. Erledigte Aufgaben zeigen 100 %.
- Prozentwerte erscheinen sowohl in der Tagesaufgaben-Ansicht als auch auf der Startseite.

## V1.062
- Fehler beim Öffnen der Bereiche Vokabeln und Grammatik behoben: Nach dem Entfernen der Zwischenüberschrift wurde noch auf das nicht mehr vorhandene Element „englishUnitHeading“ zugegriffen. Dieser veraltete Zugriff ist entfernt.
- Die Unit-Listen werden wieder korrekt gerendert.

## V1.061
- Die Zwischenüberschriften „Vokabel-Units“ und „Grammatik-Units“ entfernt. Die jeweiligen Unit-Karten erscheinen direkt unter der Hauptüberschrift.

## V1.060
- Neues Gehege-Bild aus `images/Gehege_details.png` als PNG-Hintergrund eingebunden; die bisherige SVG-Landschaft wird nicht mehr als Gehege-Hintergrund verwendet.
- Monster bleiben als separate anklickbare App-Elemente über dem Bild.

## V1.059
- Gehege-Hintergrund enger zugeschnitten: Der grüne Außenrand oberhalb und unterhalb des Zauns wird aus dem sichtbaren Bildbereich entfernt.
- Mobile Szene behält ihre zusätzliche Höhe, damit ausreichend Platz für weitere Monster bleibt.

## V1.058
- Mobile-Gehege angepasst: Die Landschaft wird auf Smartphones über die gesamte Gehegefläche skaliert und die Szene erhält mehr Höhe. Dadurch sollen die leeren grünen Bereiche ober- und unterhalb des Zauns entfallen.
- Desktop-Darstellung bleibt unverändert.

## V1.057
- Den zusätzlichen Zurück-Link „← Zurück zu den Units“ im Auswahlbildschirm für den Vokabel-Spielmodus entfernt. Es bleibt nur die Breadcrumb im oberen Navigationsbereich.

## V1.056
- Neues, längliches Pixelart-Gehege mit Wiese, geschwungenem Weg, Bäumen, Blumen, Feuerstelle, Wasserfall-Teich mit Brücke, Felsen, Kristallhöhle, Zaun und Eingangstor.
- Die freigeschalteten Monster werden weiterhin als anklickbare, animierte Figuren über der Landschaft dargestellt.
- Gehegefläche vergrößert, damit mehr Monster Platz finden.

## V1.055
- Nach dem Prüfen einer Vokabelantwort verschwindet der Button „Antwort prüfen“. Sichtbar bleiben Feedback/korrekte Antwort und der Button „Weiter“.

## V1.054
- Beim Zurücknavigieren aus einer Grammatikfrage über „English“ werden Quizfrage und Unit-Ansicht vollständig geschlossen. Angezeigt wird wieder die Auswahl Vokabeln/Grammatik.

## V1.053
- Die separate Breadcrumb „← Zurück zu den Grammatik-Units“ innerhalb einer laufenden Grammatik-Übung entfernt. Die durchgehende Breadcrumb oben bleibt die einzige Navigation.

## V1.052
- Bei jeder Vokabel- und Grammatik-Unit wird der XP-Bonus direkt hinter dem Unit-Namen angezeigt: Unit 1 = 100 %, Unit 2 = 110 %, Unit 3 = 120 % usw.

## V1.051
- Beim erneuten Öffnen des Fachs English wird der Bereich zuverlässig auf die Auswahl „Vokabeln / Grammatik“ zurückgesetzt.
- Vorherige Unteransicht, Breadcrumb und Quiz-Inhalte werden beim Wechsel zurück zu English bereinigt.

## V1.050
- Vokabelbereich vereinfacht: Der zusätzliche Infotext und der leere Infokasten unter „Vokabeln“ entfallen. Sichtbar bleiben Überschrift und Vokabel-Units.

## V1.049
- Grammatikbereich vereinfacht: Der zusätzliche Infotext und der dadurch leere Infokasten unter „Grammatik“ entfallen. Sichtbar bleiben Überschrift und die sechs Grammatik-Units.

## V1.048
- Breadcrumb bleibt am oberen Navigationsplatz direkt unter dem Seitenkopf und wird beim Öffnen von Vokabeln/Grammatik dort zur Kette „← Fächer ← English“ erweitert.
- Die Überschrift „English“ und der Hinweis „Wähle deinen Lernbereich.“ werden in der ausgewählten Kategorie ausgeblendet und bei Rückkehr zur Bereichsauswahl wieder angezeigt.
- Doppelte bzw. nach unten versetzte Breadcrumb entfernt.

## V1.047
- Breadcrumb im Englisch-Bereich als durchgehende Navigationskette umgesetzt: „← Fächer ← English“.
- Die Breadcrumb bleibt eine einzige Zeile; „Fächer“ führt zur Fachauswahl, „English“ zurück zur Auswahl von Vokabeln und Grammatik.

## V1.046
- Englisch-Navigation korrigiert: Innerhalb von Vokabeln oder Grammatik führt die Breadcrumb „← English“ zurück zur Auswahl beider Bereiche.
- Die Breadcrumb „← Fächer“ wird in der Bereichsansicht ausgeblendet und erscheint wieder auf der English-Auswahlseite; dadurch ist immer nur eine Breadcrumb sichtbar.

## V1.045
- Vokabel-Units wieder sichtbar: Die Unit-Erkennung hatte eine falsch maskierte Ziffern-RegEx.
- Doppelte Breadcrumb-Navigation im Englisch-Bereich entfernt; es bleibt nur „← Fächer“.
- Nach dem Laden der Vokabeldatei wird die Liste bei geöffnetem Vokabelbereich aktualisiert.

## V1.044
- JavaScript-Syntaxfehler durch doppelt maskierte Anführungszeichen in der Vokabel-Unit-Auswahl behoben. Dadurch wird das Hauptskript wieder vollständig geladen.
- Fortschrittsbalken im Quiz korrigiert.
- Der lokale Speicher-Schlüssel bleibt unverändert; vorhandene Lern- und Leveldaten werden nicht absichtlich zurückgesetzt.

## V1.043
- JavaScript-Syntaxfehler in der Grammatik-Auswertung behoben, der das Laden der gesamten App verhindert hat.
- Lokaler Speicher-Schlüssel und bestehende Fortschrittsdaten bleiben unverändert.

## V1.042
- Englischen Lernbereich in Vokabeln und Grammatik getrennt: Die bisherigen Units 1–6 bleiben vollständig im Vokabelbereich.
- Grammatikbereich mit sechs Units auf Basis der bereitgestellten Buchseiten ergänzt.
- Jede Grammatik-Unit enthält zehn Multiple-Choice-Fragen mit Auswahlfeld, direkter Rückmeldung, XP-Vergabe und Notenauswertung.

## V1.041
- Englisch in die Bereiche „Vokabeln“ und „Grammatik“ aufgeteilt.
- Die bisherigen Units sind unter „Grammatik“ einsortiert; der Vokabelbereich ist für separate Inhalte vorbereitet.

## V1.040
- Im Zufallsmodus werden für richtige und teilweise richtige Antworten 200 % der bisherigen Basis-XP vergeben.

## V1.039
- Monster-Sprites und ihre Darstellung wieder auf 64 × 64 Pixel zurückgestellt.

## V1.038
- Monster-Sprites auf ein 128 × 128 Pixel großes SVG-Raster erweitert und die Darstellung im Gehege sowie in der Detailansicht vergrößert.

## V1.037
- XP für richtige und teilweise richtige Antworten steigen pro Unit um 10 Prozentpunkte gegenüber der vorherigen Unit; Unit 1 bleibt bei den bisherigen XP-Werten.
- Zufallsmodus und tägliche Aufgaben behalten ihre bisherigen XP-Werte.

## V1.036
- Tagesziele werden täglich zufällig aus einem Pool von elf Aufgaben ausgewählt; es erscheinen immer drei Ziele.
- Überschneidende Aufgaben werden bei der Auswahl ausgeschlossen.
- Fortschritt für Lernrunden, Spielmodi, Antwortserien, Units, Fragenanzahl und aktive Lernzeit wird automatisch erfasst.
- Die Monsterbelohnung wird nach Abschluss der drei ausgewählten Tagesziele vergeben.

## V1.035
- Monster-Sprites auf ein 64 × 64 Pixel großes Raster umgestellt.
- Zusätzliche Pixel-Details wie Lichtpunkte, Körperzeichnung und typbezogene Akzente ergänzt.
- Darstellung im Gehege und in der Detailansicht entsprechend vergrößert.

## V1.034
- Pokédex-artige Monsterbeschreibungen ergänzt: Beim Anklicken zeigt jedes Monster in höchstens zwei Sätzen, was es auszeichnet und was es gern macht.
- Beschreibungen werden passend zu Monstertyp und Gestalt erzeugt.

## V1.033
- Steigerung der XP-Anforderung pro Level von 100 auf 50 XP reduziert: Level 1→2 benötigt 100 XP, 2→3 benötigt 150 XP, 3→4 benötigt 200 XP usw.
- Monsterbelohnung bei jedem erreichten 10. Level bleibt bestehen.

## V1.032
- Level benötigen ab sofort schrittweise mehr XP: Level 1→2 kostet 200 XP, 2→3 kostet 300 XP, 3→4 kostet 400 XP usw.
- XP-Fortschritt und Rest-XP bis zum nächsten Level an die steigenden Anforderungen angepasst.
- Bei Erreichen jedes 10. Levels (10, 20, 30 usw.) wird ein neues zufälliges Monster freigeschaltet.
- Level-Monster werden separat protokolliert und nicht doppelt vergeben.

## V1.031
- Tagesaufgabe „Tages-Zufallsmodus spielen“ entfernt.
- Der Zufallsmodus bleibt als Lernmodus verfügbar.
- Monster werden weiterhin nach Abschluss aller verbleibenden drei Tagesziele freigeschaltet.

## V1.030
- Tagesziele werden beim Wechsel des Kalendertags automatisch auf den neuen Tagesstand umgestellt; erledigte Ziele früherer Tage bleiben gespeichert.
- Tagesstatus wird auch beim Zurückkehren in die geöffnete App aktualisiert.
- Monsterbelohnung bleibt an das Erreichen aller vier Tagesziele gebunden und wird pro Tag nur einmal vergeben.

# Lern Coach – Versionshistorie

## V1.029
- Versionsangabe im Footer ist nicht mehr verlinkt.


## V1.028
- Den Hinweisdialog „Lern Coach ist noch im Aufbau“ beim Öffnen der App entfernt.


## V1.027
- Korrektur der Tagesaufgabe „Eine fehlerfreie Runde schaffen“: Teilweise richtige Antworten verhindern den Abschluss nicht. Eine Runde gilt als fehlerfrei, wenn keine Antwort vollständig falsch war und mindestens eine Antwort richtig oder teilweise richtig war.


## V1.026
- Insgesamt 151 unterschiedliche Monster im Gehege ergänzt.
- Ein zufälliges, noch nicht freigeschaltetes Monster gibt es erst, wenn alle vier Tagesaufgaben erledigt sind.
- Pro Kalendertag ist maximal ein Monster freischaltbar; bereits gesammelte Monster werden nicht erneut vergeben.
- Das Gehege bleibt leer, bis das erste Monster freigeschaltet wurde.


## V1.025
- Fehler beim Öffnen des Geheges behoben: Ein Verweis auf ein nicht vorhandenes Startseiten-Element wurde entfernt.
- Das Gehege ist jetzt auch ohne freigeschaltete Monster anklickbar und zeigt einen sichtbaren Leerzustand.


## V1.024
- „Gehege“ als fünften Menüpunkt in die untere Navigation aufgenommen.
- Den zusätzlichen Gehege-Kasten von der Startseite entfernt.
- Navigation auf fünf gleich breite Menüpunkte angepasst.


## V1.023
- Gemeinsames Gehege als neuer Bereich ergänzt.
- Monster werden durch abgeschlossene Tagesaufgaben freigeschaltet und lokal gespeichert.
- Pixelartige Monster bewegen sich im Gehege; Anklicken öffnet ihre Detailansicht.


## V1.022
- Zufallsmodus bei der Unit-Auswahl ergänzt: zehn zufällige Vokabeln aus allen verfügbaren Units.
- Tägliche Aufgabe „Tages-Zufallsmodus spielen“ ergänzt; sie wird nach Abschluss einer Runde im Zufallsmodus abgehakt.


## V1.021
- Nach Auswahl einer Unit wird die Unit-Liste ausgeblendet, damit während der Spielmodus-Auswahl und der Fragerunde keine andere Unit ausgewählt werden kann.
- Über „Zurück zu den Units“ wird die Unit-Liste wieder eingeblendet.


## V1.020
- Automatisches Scrollen zur Überschrift „Spielmodus wählen“ nach Unit-Auswahl korrigiert und direkt auf die Überschrift ausgerichtet.


## V1.019
- Nach Abgabe einer Antwort wird automatisch zum eingeblendeten „Weiter“-Button gescrollt und dieser fokussiert.


## V1.018
- Nach Auswahl einer Unit wird die Spielmodus-Auswahl auf dem Handy automatisch ins sichtbare Fenster gescrollt und fokussiert.


## V1.017
- Beim Öffnen der App erscheint ein Hinweis, dass sich Lern Coach noch im Aufbau befindet.
- Hinweis informiert darüber, dass Fragen und Antworten noch nicht vollständig geprüft wurden.


## V1.016
- Nach jeder Lernrunde wird eine Schulnote anhand der erreichten Punkte berechnet (1 bis 6).
- Richtige Antworten zählen 1 Punkt, teilweise richtige Antworten 0,5 Punkte.
- Die letzten Lernrunden mit Note und Prozentwert werden in der Statistik gespeichert.


## V1.015
- Teilpunkte bei ähnlich geschriebenen Antworten ergänzt (mindestens 65 % Schreibähnlichkeit, ab vier Zeichen).
- Bisherige Erkennung von passenden Wortanfängen bleibt erhalten.


## V1.014
- Fehler bei den anklickbaren Antwortoptionen im Vier-Antworten-Quiz behoben.
- Fortschrittsanzeige im Quiz korrigiert.


## V1.013
- Boss-Modus ergänzt: 20 Fragen und drei Leben.
- Vier-Antworten-Quiz ergänzt: vier Übersetzungsmöglichkeiten pro Frage.
- Beide Modi sind nach Auswahl einer Unit separat startbar.


## V1.012
- Vokabeln für Unit 5 und Unit 6 anhand der hochgeladenen Buchseiten ergänzt.
- Einheiten-Auswahl auf Unit 1 bis Unit 6 erweitert.

## V1.011
- App-Name auf „Lern Coach“ geändert, einschließlich PWA-Installationsname und Seitentitel.

## V1.010
- Nach Auswahl einer Unit erscheint zuerst die Auswahl des Spielmodus.
- Normale Abfrage, Fehlerjagd und Herzsystem sind separat startbar.
- Normale Abfragen laufen ohne Fehlerjagd-Wiederholung und ohne Herzverlust.
- Fehlerjagd und Herzsystem aktivieren ausschließlich ihre jeweils ausgewählte Zusatzmechanik.

## V1.009
- Herzsystem in die Quiz-Engine integriert: drei Fehler-Herzen pro Runde; bei null Herzen endet die Runde.
- Fehlerjagd ergänzt: nach der normalen Abfrage werden ausschließlich falsch oder teilweise beantwortete Vokabeln einmal wiederholt.
- Spielmechaniken sind Teil der gemeinsamen Quiz-Engine und damit fachübergreifend nutzbar.

## V1.008
- Automatische Versionsprüfung beim Aufruf und bei erneuter Rückkehr zur App ergänzt.
- Neue veröffentlichte Versionen werden erkannt und können direkt aktualisiert werden.
- Versionsprüfung umgeht Browser- und Service-Worker-Cache.

## V1.007
- Alternative Übersetzungen in Klammern werden einzeln als gültige Antworten erkannt (z. B. „he is“ bei „he's (= he is)“).

## V1.006
- Teilweise richtige Antworten werden mit 5 XP bewertet.
- Antworten, die eine gültige Übersetzung sinnvoll beginnen, gelten als teilweise richtig.
- Bei jeder Antwort wird die vollständige Musterlösung angezeigt.

## V1.005
- Versionsanzeige unten im Format „5. Klasse (V1.005 by Mike)“ angepasst.
- Versionsnummer V1. auf die Versionshistorie des U11-Coach verlinkt.

## V1.004
- English zeigt nach Auswahl nur noch die Units 1 bis 4.
- Beim Start einer Unit werden bis zu 10 zufällige Vokabeln aus der gesamten Unit abgefragt.
- Die Übersetzungsrichtung (Englisch oder Deutsch) wird für jede Frage zufällig bestimmt.
- Versionsanzeige im Footer auf V1.004 aktualisiert.

## V1.003
- Vokabelbestand für Unit 3 und Unit 4 anhand der bereitgestellten Buchseiten ergänzt.
- Lernbereich auf Unit 1 bis Unit 4 aktualisiert.
- PWA-Service-Worker-Cache auf V1.003 aktualisiert.


## V1.002
- Versionsnummerierung auf das fortlaufende Format V1.002, V1.003, V1.004 usw. umgestellt.
- Bestehenden Funktionsumfang und Vokabelbestand aus dem bisherigen V1.1-Stand übernommen.
- PWA-Service-Worker-Cache auf V1.002 aktualisiert.

## V1.1
- Vokabeln aus den Fotos zu Unit 1 und Unit 2 eingepflegt.
- Lektionen nach sichtbaren Buchüberschriften gegliedert.
- Vokabellisten mit Englisch- und Deutsch-Spalte ergänzt.
- Abfragemodus Deutsch → Englisch und Englisch → Deutsch integriert.
- Zufällige Runden mit bis zu zehn Vokabeln.
- Richtige Antworten geben 10 XP; Lernstatistik und Abzeichen werden aktualisiert.
- PWA-Cache für die Vokabeldatei erweitert.

## V1.0
- Grundgerüst der mobilen LernCoach-PWA erstellt.
- Fachauswahl, XP-/Levelsystem, tägliche Aufgaben, Lernserie, Abzeichen und Statistik.
- Lokale Speicherung und PWA-Grundstruktur.
