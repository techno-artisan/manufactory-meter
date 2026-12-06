# PROJ-6: Kosten pro Modell in Euro

**Status:** Planned
**Erstellt:** 2026-12-06

## Abhängigkeiten
- PROJ-1 (Import von API-Aufrufen aus OTLP-JSON-Dateien): liefert die gespeicherten Aufrufe mit Kosten in USD
- PROJ-2 (Liste der API-Aufrufe im Admin-Panel): Ziel des Sprungs von einer Modellzeile zu den Aufrufen; Anzeigeformate gelten hier genauso
- PROJ-3 (Daily Usage Overview): Filter, Standard-Zeitraum und Darstellung fehlender Kosten gelten hier genauso

## Begriffe
- **Aufruf:** ein gespeicherter API-Aufruf aus PROJ-1.
- **Deutsche Zeit:** Zeitzone Europe/Berlin, mit Sommer- und Winterzeit.
- **Aufruftag:** der Kalendertag in deutscher Zeit, an dem ein Aufruf stattfand.
- **Passender Aufruf:** ein Aufruf, der zu den gesetzten Filtern (Zeitraum, Modell) passt.
- **Modellzeile:** eine Zeile für genau ein Modell, berechnet aus seinen passenden Aufrufen.
- **Gesamtsumme:** Summe aller Modellzeilen.
- **Kurs-Modus:** wie USD in EUR umgerechnet wird, entweder „Fester Kurs“ oder „EZB-Tageskurs“.
- **Fester Kurs:** ein Kurs „1 USD = x EUR“, den der Betreiber in der Konfiguration setzt; gilt für alle Aufrufe.
- **EZB-Tageskurs:** der Referenzkurs der Europäischen Zentralbank für USD an einem Tag, lokal gespeichert.
- **Gültiger Tageskurs eines Aufrufs:** der EZB-Tageskurs seines Aufruftags; gibt es für diesen Tag keinen (Wochenende, Feiertag, noch nicht veröffentlicht), der neueste gespeicherte EZB-Tageskurs vor diesem Tag.
- **Umrechenbarer Aufruf:** ein Aufruf mit gespeicherten Kosten, für den im aktuellen Kurs-Modus ein Kurs vorliegt.

## User Stories
- Als Betreiber möchte ich die Kosten je Modell in Euro sehen, damit ich weiß, was jedes Modell in meiner Währung gekostet hat.
- Als Betreiber möchte ich USD und EUR nebeneinander sehen, damit ich den gespeicherten Original-Wert prüfen kann.
- Als Betreiber möchte ich zwischen festem Kurs und EZB-Tageskurs umschalten, damit ich eine schnelle Schätzung und eine genaue Umrechnung vergleichen kann.
- Als Betreiber möchte ich die EZB-Tageskurse per Befehl holen, damit die Seite selbst nie ins Internet muss.
- Als Betreiber möchte ich den Anteil jedes Modells an den Gesamtkosten sehen, damit ich den Kostentreiber sofort erkenne.
- Als Betreiber möchte ich Zeitraum und Modelle filtern, damit ich Wochen oder Monate vergleichen kann.
- Als Betreiber möchte ich von einem Modell zu seinen Aufrufen springen, damit ich auffällige Kosten genauer prüfen kann.

## Außerhalb des Umfangs
- Euro-Spalten in Tagesübersicht (PROJ-3), Sessions (PROJ-4), Liste (PROJ-2) oder CSV-Export (PROJ-5)
- Andere Währungen als EUR
- Andere Kursquellen als EZB und fester Kurs
- Kurse im Panel ansehen, eintragen oder ändern
- Festen Kurs im Panel ändern (nur in der Konfiguration)
- Kosten selbst berechnen (z. B. aus Token und Preisliste) für Aufrufe ohne Kosten
- Ersatzweise Umrechnung mit dem festen Kurs, wenn ein EZB-Kurs fehlt
- Diagramme und Grafiken
- Zeilen je Modell und Tag oder aufklappbare Unterzeilen
- Export (z. B. CSV)
- Budgets, Grenzwerte, Warnungen
- Fertige Zeiträume zum Anklicken und Uhrzeit im Zeitraum-Filter
- Einstellbare Zeitzone
- Automatische Aktualisierung, während die Seite offen ist
- Dashboard-Widget auf der Startseite des Panels
- Anlegen, Ändern oder Löschen von Aufrufen
- Rollen oder Rechte über die bestehende Zugangsregel des Panels hinaus

## Spalten der Modellübersicht

| Spalte | Inhalt |
|--------|--------|
| Modell | Modellname |
| Aufrufe | Anzahl der passenden Aufrufe |
| Input-Token | Summe |
| Output-Token | Summe |
| Cache-Lese-Token | Summe |
| Cache-Schreib-Token | Summe |
| Kosten (USD) | Summe der bekannten Kosten, ggf. mit Hinweis auf fehlende Kosten |
| Kosten (EUR) | Summe der umgerechneten Kosten, ggf. mit Hinweis auf fehlende Kosten und fehlende Kurse |
| Anteil | Anteil der bekannten USD-Kosten des Modells an den bekannten USD-Kosten der Gesamtsumme |

## Anzeigeformate
- Anzahl und Token als ganze Zahl mit deutschem Tausenderpunkt, z. B. `12.345`.
- Kosten (USD) mit genau 4 Nachkommastellen und Komma, z. B. `0,0123 $`.
- Kosten (EUR) mit genau 4 Nachkommastellen und Komma, z. B. `0,0123 €`.
- Anteil mit genau 1 Nachkommastelle, z. B. `12,3 %`.
- Kurs im Kurs-Hinweis mit genau 4 Nachkommastellen, z. B. `1 USD = 0,9259 EUR`.
- Datum im Format `TT.MM.JJJJ`.
- Fehlende Kosten wie in PROJ-3: Summe der bekannten Kosten, bei n fehlenden Kosten (1 ≤ n < Anzahl) dahinter `(n ohne Kosten)`; fehlen alle, steht `–`. Gespeicherte Kosten von 0 zählen als bekannt.
- Kosten (EUR) zählen nur umrechenbare Aufrufe. Hinter der Summe stehen, soweit vorhanden, `n ohne Kosten` und `m ohne Kurs` in einer Klammer, z. B. `1,2345 € (2 ohne Kosten, 1 ohne Kurs)`. Ein Aufruf ohne Kosten zählt nur als „ohne Kosten“, nie zusätzlich als „ohne Kurs“. Ist kein Aufruf der Zeile umrechenbar, steht `–`.
- Euro-Werte werden aus den ungerundeten USD-Werten berechnet und erst bei der Anzeige gerundet.

## Kurs-Hinweis über der Tabelle
- Fester Kurs gesetzt: `Fester Kurs: 1 USD = 0,9259 EUR` (Wert aus der Konfiguration).
- Fester Kurs fehlt oder ist ungültig: `Kein Wechselkurs gesetzt`.
- EZB-Tageskurs, Kurse gespeichert: `EZB-Tageskurs je Aufruftag, Stand: TT.MM.JJJJ` (Tag des neuesten gespeicherten EZB-Kurses).
- EZB-Tageskurs, keine Kurse gespeichert: `Keine EZB-Kurse gespeichert` mit dem Befehl `php artisan rates:fetch` als Hinweis.

## Akzeptanzkriterien

### Seite und Inhalt
- [ ] AK-1: Angenommen ein angemeldeter Admin, wenn er im Menü „Modellübersicht“ öffnet, dann sieht er eine Seite mit Titel „Modellübersicht“, einen Kurs-Hinweis, einen Umschalter für den Kurs-Modus und eine Tabelle mit den 9 Spalten aus „Spalten der Modellübersicht“.
- [ ] AK-2: Angenommen im Zeitraum 2 Aufrufe von Modell A (Input-Token 100 und 200, Kosten 0.01 und 0.02 USD) und 1 Aufruf von Modell B, wenn der Admin die Seite ansieht, dann gibt es genau eine Modellzeile für A mit Aufrufe `2`, Input-Token `300` und Kosten (USD) `0,0300 $` und genau eine Modellzeile für B; entsprechend für alle vier Token-Spalten.
- [ ] AK-3: Angenommen Modellzeilen für A und B, wenn die Seite angezeigt wird, dann steht unter der Tabelle eine Gesamtsumme, deren Aufrufe, vier Token-Werte, Kosten (USD) und Kosten (EUR) die Summe der Modellzeilen A und B sind, mit zusammengezählten Hinweisen „ohne Kosten“ und „ohne Kurs“.
- [ ] AK-4: Angenommen Modell A mit bekannten Kosten 0.75 USD und Modell B mit bekannten Kosten 0.25 USD, wenn die Seite angezeigt wird, dann zeigt A Anteil `75,0 %`, B `25,0 %` und die Gesamtsumme `100,0 %`.
- [ ] AK-5: Angenommen ein Modell, dessen Aufrufe alle keine Kosten haben, wenn die Seite angezeigt wird, dann steht in seinen Spalten Kosten (USD), Kosten (EUR) und Anteil jeweils `–`.
- [ ] AK-6: Angenommen alle passenden Aufrufe haben bekannte Kosten von 0, wenn die Seite angezeigt wird, dann zeigt jede Modellzeile Kosten `0,0000 $` und `0,0000 €` und in der Spalte Anteil `–`, auch in der Gesamtsumme.
- [ ] AK-7: Angenommen eine Modellzeile mit 12345 Input-Token, 1234567 Cache-Lese-Token und Kosten 0.01234567 USD, wenn die Seite angezeigt wird, dann steht dort `12.345`, `1.234.567` und `0,0123 $`.
- [ ] AK-8: Angenommen ein Modell mit 3 Aufrufen, davon 2 mit Kosten 0.01 und 0.02 USD und 1 ohne Kosten, und fester Kurs 0.9 ist aktiv, wenn die Seite angezeigt wird, dann steht in Kosten (USD) `0,0300 $ (1 ohne Kosten)` und in Kosten (EUR) `0,0270 € (1 ohne Kosten)`.

### Sortierung
- [ ] AK-9: Angenommen Modelle mit bekannten Kosten 0.10, 0.30 und 0.20 USD und ein Modell ganz ohne Kosten, wenn die Seite frisch geöffnet ist, dann stehen die Modelle in der Reihenfolge 0.30, 0.20, 0.10 und das Modell ohne Kosten zuletzt; bei gleichen Kosten alphabetisch nach Modellname.
- [ ] AK-10: Angenommen mehrere Modellzeilen, wenn der Admin auf den Kopf einer der 9 Spalten klickt, dann ist die Tabelle nach dieser Spalte sortiert; ein zweiter Klick kehrt die Reihenfolge um. Zeilen mit `–` stehen in beiden Richtungen am Ende.
- [ ] AK-11: Angenommen eine beliebige Sortierung, wenn die Seite angezeigt wird, dann steht die Gesamtsumme immer unter allen Modellzeilen.

### Filter
- [ ] AK-12: Angenommen heute ist der 06.12.2026 (deutsche Zeit), wenn der Admin die Seite zum ersten Mal öffnet, dann ist der Zeitraum auf „von“ 07.11.2026 und „bis“ 06.12.2026 gesetzt (30 Tage inklusive heute), und ältere Aufrufe fehlen in Tabelle und Summen.
- [ ] AK-13: Angenommen Aufrufe am 20., 21. und 22.11.2026, wenn der Admin „von“ 21.11.2026 und „bis“ 21.11.2026 setzt, dann zählen nur Aufrufe vom 21.11.2026; Aufrufe um 00:00:00 und 23:59:59 dieses Tages zählen mit.
- [ ] AK-14: Angenommen Aufrufe am 20., 21. und 22.11.2026, wenn der Admin nur „von“ 21.11.2026 setzt und „bis“ leert, dann zählen die Aufrufe vom 21. und 22.11.2026; setzt er nur „bis“ 21.11.2026 und leert „von“, zählen die vom 20. und 21.11.2026.
- [ ] AK-15: Angenommen ein Aufruf mit gespeichertem Zeitpunkt 2026-11-21 23:30 UTC, wenn der Zeitraum „von“ und „bis“ 22.11.2026 ist, dann zählt er mit, weil er in deutscher Zeit am 22.11.2026 um 00:30 stattfand.
- [ ] AK-16: Angenommen gespeicherte Aufrufe der Modelle A, B und C, wenn der Admin den Modell-Filter öffnet, dann stehen genau A, B und C zur Auswahl; wählt er A und B, zeigt die Tabelle nur A und B, und Gesamtsumme und Anteile beziehen sich nur auf A und B.
- [ ] AK-17: Angenommen der Admin hat Filter, Sortierung oder Kurs-Modus geändert und ist zur Liste gesprungen, wenn er zur Modellübersicht zurückkehrt, dann sind seine Einstellungen noch gesetzt.

### Fester Kurs
- [ ] AK-18: Angenommen in der Konfiguration ist der feste Kurs 0.9259 gesetzt und der Kurs-Modus „Fester Kurs“ aktiv, wenn die Seite angezeigt wird, dann steht über der Tabelle `Fester Kurs: 1 USD = 0,9259 EUR`, und eine Modellzeile mit Kosten 1.00 USD zeigt `0,9259 €`.
- [ ] AK-19: Angenommen kein fester Kurs in der Konfiguration, oder der Wert ist keine Zahl, 0 oder negativ, wenn der Kurs-Modus „Fester Kurs“ aktiv ist, dann steht über der Tabelle `Kein Wechselkurs gesetzt`, die Spalte Kosten (EUR) zeigt in allen Zeilen `–`, und alle übrigen Spalten werden normal angezeigt.

### EZB-Tageskurs
- [ ] AK-20: Angenommen gespeicherte EZB-Kurse 1 EUR = 1.0000 USD für den 20.11.2026 und 1 EUR = 1.2500 USD für den 21.11.2026, und Modell A hat je einen Aufruf am 20. und 21.11.2026 mit Kosten 1.00 USD, wenn der Kurs-Modus „EZB-Tageskurs“ aktiv ist, dann zeigt A Kosten (EUR) `1,8000 €` (1,00 € + 0,80 €).
- [ ] AK-21: Angenommen ein gespeicherter EZB-Kurs für Freitag, 20.11.2026, und keiner für Samstag, 21.11.2026, wenn ein Aufruf vom 21.11.2026 umgerechnet wird, dann gilt der Kurs vom 20.11.2026.
- [ ] AK-22: Angenommen ein Aufruf am 2026-11-20 um 23:30 UTC (deutsche Zeit 21.11.2026 00:30) und gespeicherte EZB-Kurse für den 20. und 21.11.2026, wenn umgerechnet wird, dann gilt der Kurs vom 21.11.2026.
- [ ] AK-23: Angenommen ein Modell mit 3 Aufrufen mit Kosten, davon 1 vor dem ältesten gespeicherten EZB-Kurs, wenn der Kurs-Modus „EZB-Tageskurs“ aktiv ist, dann zeigt Kosten (EUR) die Summe der 2 umrechenbaren Aufrufe mit `(1 ohne Kurs)`.
- [ ] AK-24: Angenommen ein Modell mit 4 Aufrufen: 1 ohne Kosten, 1 ohne gültigen Tageskurs, 2 umrechenbar, wenn der Kurs-Modus „EZB-Tageskurs“ aktiv ist, dann zeigt Kosten (EUR) die Summe der 2 umrechenbaren Aufrufe mit `(1 ohne Kosten, 1 ohne Kurs)`.
- [ ] AK-25: Angenommen gespeicherte EZB-Kurse bis zum 04.12.2026, wenn der Kurs-Modus „EZB-Tageskurs“ aktiv ist, dann steht über der Tabelle `EZB-Tageskurs je Aufruftag, Stand: 04.12.2026`.
- [ ] AK-26: Angenommen keine EZB-Kurse gespeichert, wenn der Kurs-Modus „EZB-Tageskurs“ aktiv ist, dann steht über der Tabelle `Keine EZB-Kurse gespeichert` mit dem Befehl `php artisan rates:fetch`, die Spalte Kosten (EUR) zeigt `–`, und alle übrigen Spalten werden normal angezeigt.
- [ ] AK-27: Angenommen die Seite ist im Modus „EZB-Tageskurs“ geöffnet, wenn sie angezeigt wird, dann stellt sie keine Verbindung nach außen her.

### Umschalter
- [ ] AK-28: Angenommen in der Konfiguration ist als Standard-Modus „EZB-Tageskurs“ gesetzt, wenn der Admin die Seite zum ersten Mal öffnet, dann ist „EZB-Tageskurs“ aktiv; ist kein oder ein unbekannter Standard-Modus gesetzt, ist „Fester Kurs“ aktiv.
- [ ] AK-29: Angenommen „Fester Kurs“ ist aktiv, wenn der Admin auf „EZB-Tageskurs“ umschaltet, dann ändern sich Kurs-Hinweis und Kosten (EUR) in Zeilen und Gesamtsumme entsprechend, während Aufrufe, Token, Kosten (USD) und Anteil gleich bleiben.

### Sprung zur Liste
- [ ] AK-30: Angenommen eine Modellzeile für Modell A und Zeitraum „von“ 21.11.2026 „bis“ 22.11.2026, wenn der Admin darauf klickt, dann öffnet sich die Liste „API-Aufrufe“ aus PROJ-2 mit Modell-Filter genau A und demselben Zeitraum, und sie zeigt genau die Aufrufe, die in der Modellzeile gezählt sind; ein leeres „von“ oder „bis“ bleibt dort leer.

### Leere Zustände
- [ ] AK-31: Angenommen keine gespeicherten Aufrufe, wenn der Admin die Seite öffnet, dann sieht er den Hinweis „Noch keine API-Aufrufe“ und den Befehl `php artisan tokens:import` als Hinweis zum Einlesen.
- [ ] AK-32: Angenommen gespeicherte Aufrufe, aber keiner passt zu den Filtern, wenn die Seite angezeigt wird, dann sieht der Admin den Hinweis „Keine Aufrufe für diese Filter“ und kann die Filter zurücksetzen; danach gilt wieder der Standard-Zeitraum aus AK-12.

### Befehl `rates:fetch` und automatischer Lauf
- [ ] AK-33: Angenommen der älteste gespeicherte Aufruf ist vom 01.10.2026 und es sind keine EZB-Kurse gespeichert, wenn der Betreiber `php artisan rates:fetch` ausführt, dann sind danach alle von der EZB veröffentlichten USD-Kurse vom 01.10.2026 bis heute gespeichert, der Befehl meldet „Gespeichert: n Kurse“ und endet mit Exit-Code 0.
- [ ] AK-34: Angenommen alle Kurse bis gestern sind schon gespeichert, wenn der Befehl erneut läuft, dann speichert er nur fehlende Tage, ändert keinen gespeicherten Kurs und legt keinen Tag doppelt an.
- [ ] AK-35: Angenommen keine gespeicherten Aufrufe, wenn der Befehl läuft, dann speichert er den neuesten veröffentlichten EZB-Kurs und endet mit Exit-Code 0.
- [ ] AK-36: Angenommen die EZB ist nicht erreichbar, antwortet mit Fehler oder liefert unlesbare Daten, wenn der Befehl läuft, dann bricht er mit einer Fehlermeldung ab, die den Grund nennt, endet mit Exit-Code ungleich 0, und die gespeicherten Kurse sind unverändert.
- [ ] AK-37: Angenommen die Umgebung ist `production`, wenn der Befehl ausgeführt wird, dann läuft er ohne Rückfrage wie in jeder anderen Umgebung.
- [ ] AK-38: Angenommen ein Lauf des Befehls, wenn er fertig ist, dann sind die gespeicherten Aufrufe unverändert.
- [ ] AK-39: Angenommen die Aufgabenplanung des Projekts läuft, wenn es 17:00 Uhr deutsche Zeit ist, dann startet `rates:fetch` automatisch, genau einmal pro Tag, ohne dass der Betreiber etwas tut.
- [ ] AK-40: Angenommen der automatische Lauf scheitert (z. B. EZB nicht erreichbar), wenn er endet, dann steht der Fehler mit Grund im Log der Anwendung, die gespeicherten Kurse sind unverändert, und der nächste automatische Lauf holt die fehlenden Tage nach.

### Zugang und Leistung
- [ ] AK-41: Angenommen ein angemeldeter Admin, wenn er die Seite ansieht, dann gibt es keine Schaltflächen zum Anlegen, Ändern oder Löschen.
- [ ] AK-42: Angenommen 100.000 gespeicherte Aufrufe über 365 Tage und EZB-Kurse für alle diese Tage auf einem normalen Entwicklerrechner, wenn der Admin die Seite lädt, einen Filter setzt, sortiert oder den Kurs-Modus umschaltet, dann ist die Seite jeweils nach höchstens 2 Sekunden angezeigt.
- [ ] AK-43: Angenommen ein nicht angemeldeter Besucher, wenn er die Seite aufruft, dann wird er zur Anmeldeseite geleitet und sieht keine Zahlen.
- [ ] AK-44: Angenommen die Umgebung ist `production`, wenn ein angemeldeter Benutzer die Seite aufruft, dann wird der Zugang verweigert (bestehende Regel des Panels).

## Edge Cases
- EC-1: „bis“ liegt vor „von“: keine Modellzeilen, Hinweis aus AK-32; kein Absturz.
- EC-2: Tag der Zeitumstellung (z. B. 25.10.2026, 25 Stunden lang): jeder Aufruf dieses deutschen Kalendertags nutzt den Tageskurs dieses Tags; keiner fehlt, keiner zählt doppelt.
- EC-3: Aufruf von heute, aber der heutige EZB-Kurs ist noch nicht veröffentlicht oder geholt: es gilt der neueste frühere gespeicherte Kurs (Regel „gültiger Tageskurs“).
- EC-4: Gespeicherte EZB-Kurse sind veraltet (z. B. Stand vor 10 Tagen): alle späteren Aufrufe nutzen den letzten gespeicherten Kurs; der Stand im Kurs-Hinweis macht das sichtbar.
- EC-5: Fester Kurs mit Dezimalkomma oder Leerzeichen in der Konfiguration (z. B. `0,92`): gilt als ungültig, Verhalten wie AK-19.
- EC-6: Viele kleine Kosten (z. B. 10.000 × 0.00001234 USD) über viele Tage mit verschiedenen Kursen: USD- und EUR-Summe sind auf 4 Nachkommastellen genau, ohne Rundungsfehler durch Aufsummieren gerundeter Werte.
- EC-7: Sehr große Summen (z. B. mehrere Milliarden Token): korrekt, kein Überlauf, keine wissenschaftliche Schreibweise.
- EC-8: Sehr langer Modellname: vollständig lesbar.
- EC-9: Anteile, die gerundet nicht 100,0 % ergeben (z. B. drei Modelle mit je einem Drittel): jede Zeile wird für sich gerundet (`33,3 %`), die Gesamtsumme zeigt `100,0 %`.
- EC-10: `rates:fetch` läuft, während die Seite offen ist: neue Kurse wirken erst nach Neuladen, Filtern, Sortieren oder Umschalten; kein Fehler.
- EC-11: `rates:fetch` bricht mitten im Speichern ab (z. B. Strg+C): kein halb gespeicherter Kurs; bereits vorher gespeicherte Kurse sind unverändert.
- EC-12: Die EZB korrigiert nachträglich einen bereits gespeicherten Kurs: der gespeicherte Kurs bleibt unverändert (AK-34).

## Technische Anforderungen
- Die Seite greift nur lesend auf Aufrufe und Kurse zu und stellt keine Verbindung nach außen her.
- Nur der Befehl `rates:fetch` greift auf das Internet zu, und nur auf die öffentliche Kursquelle der EZB.
- Der automatische Lauf setzt voraus, dass die Aufgabenplanung des Projekts auf dem Rechner eingerichtet ist (Betriebsaufgabe des Betreibers, nicht Teil dieses Features); die Einrichtung ist in der Doku beschrieben.
- Tests stellen keine echte Verbindung zur EZB her; Kursdaten in Tests sind erfunden oder lokal hinterlegt.
- Testdaten sind erfunden: E-Mail-Adressen nur unter der Domain `example.test`, IDs zufällig erzeugt, keine Zeile und kein Wert aus echten Daten. Das gilt für Tests, Seeder, Factories und Beispiele in der Doku.

## Offene Fragen
- Keine

## Product Decisions
- Eigene Seite „Modellübersicht“ mit einer Zeile je Modell; bestehende Seiten bleiben ohne Euro: klarer Überblick je Modell ohne Umbau von PROJ-2 bis PROJ-5 (2026-12-06)
- Zwei Kurs-Modi, fester Kurs und EZB-Tageskurs, per Umschalter auf der Seite; Standard-Modus und fester Kurs kommen aus der Konfiguration: schnelle Schätzung und genaue Umrechnung lassen sich vergleichen (2026-12-06)
- EZB-Kurse holt ein eigener Befehl `rates:fetch` und speichert sie lokal; die Seite geht nie ins Internet: Seite bleibt schnell und unabhängig von der EZB, wie die bisherige Regel „kein Netzwerkzugriff“ (2026-12-06)
- Gültiger Tageskurs = Kurs des deutschen Aufruftags, sonst der neueste frühere: übliche Praxis; Wochenenden und Feiertage brauchen keine Sonderregel (2026-12-06)
- Fehlender EZB-Kurs ergibt „(n ohne Kurs)“, kein Ersatz durch den festen Kurs: nichts wird geschätzt, beide Modi bleiben sauber getrennt (2026-12-06)
- Kein gültiger fester Kurs: EUR `–` und Hinweis „Kein Wechselkurs gesetzt“, kein Standardwert: Seite bleibt nutzbar, ein veralteter Kurs täuscht nichts vor (2026-12-06)
- USD und EUR nebeneinander: der gespeicherte Original-Wert bleibt prüfbar (2026-12-06)
- Spalten wie Tagesübersicht plus Kosten (EUR) und Anteil: Anteil zeigt den Kostentreiber direkt (2026-12-06)
- Anteil aus bekannten USD-Kosten, unabhängig vom Kurs-Modus: bleibt beim Umschalten stabil; in EUR unterscheidet er sich nur durch Kursschwankungen (2026-12-06)
- Standard-Sortierung teuerstes Modell oben (nach USD), per Klick umsortierbar; `–` immer am Ende: Kostentreiber sofort sichtbar (2026-12-06)
- Euro mit 4 Nachkommastellen wie USD: kleine Beträge bleiben sichtbar, einheitliches Bild (2026-12-06)
- Kurs-Hinweis über der Tabelle, im EZB-Modus mit Stand des neuesten Kurses: Umrechnung nachvollziehbar, veraltete Kurse fallen auf (2026-12-06)
- Filter, Standard-Zeitraum, fehlende Kosten, Sprung zur Liste und leere Zustände wie PROJ-3: einheitliches Verhalten im Panel (2026-12-06)
- Alle Modelle auf einer Seite, kein Blättern: es gibt nur wenige Modelle (2026-12-06)
- `rates:fetch` ändert gespeicherte Kurse nie: frühere Auswertungen bleiben reproduzierbar (2026-12-06)
- Ein Spec für Seite und Befehl: der EZB-Modus der Seite ist ohne den Befehl nicht nutzbar (2026-12-06)
- Höchstens 2 Sekunden bei 100.000 Aufrufen: gleiche Mengen-Anforderung wie PROJ-3 (2026-12-06)
- Spec vom Betreiber freigegeben (2026-12-06)
- `rates:fetch` läuft automatisch täglich um 17:00 Uhr deutsche Zeit über die Aufgabenplanung des Projekts und bleibt von Hand startbar: Kurse bleiben ohne Handarbeit aktuell; 17:00 Uhr, weil die EZB ihre Kurse gegen 16:00 Uhr veröffentlicht (2026-12-06)
