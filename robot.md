# Konzept: Novotris-Spielbot

## 1. Ziel

Ein Bot soll Novotris im Browser über dieselben sichtbaren Bedienelemente spielen
wie ein menschlicher Spieler. Er soll das Spielfeld beobachten, daraus einen
Spielzug ableiten und diesen mit Tastatureingaben ausführen. Das Konzept ist
zunächst für lokale Entwicklung und ausdrücklich freigegebene Testumgebungen
gedacht.

Der Bot soll kein unsichtbarer Highscore-Generator sein. Er darf weder Spiel-
oder Benutzerzustände manipulieren noch Datenbank-Endpunkte direkt aufrufen.
Automatisierte Spiele dürfen nicht als menschliche Leistungen ausgegeben oder
ohne Freigabe in öffentliche Ranglisten eingetragen werden.

## 2. Bestehende Spieloberfläche

Die Spielseite stellt das Spielfeld in einem `canvas` dar. Level und Modus werden
vor Spielbeginn über Auswahlfelder gesetzt; das Spiel startet über die
Start-Schaltfläche oder die Taste `P`. Während eines laufenden Spiels gelten
folgende Tastatursteuerungen:

| Taste | Aktion |
|---|---|
| Pfeil links | Stein nach links bewegen |
| Pfeil rechts | Stein nach rechts bewegen |
| Pfeil oben | Stein drehen |
| Pfeil unten | Stein schneller absenken |
| Leertaste | Stein direkt fallen lassen |
| `P` | Starten, pausieren oder fortsetzen |

Beim Start und beim Spielende werden Spielinformationen an die bestehende
Serverlogik übermittelt. Ein Browser-Bot, der die normale Oberfläche verwendet,
kann daher auch Datenbank- und Ranglistenwirkungen auslösen. Die Wahl der
Test-URL allein ist keine ausreichende Sicherheitsgrenze; vor dem Test muss
bestätigt sein, dass Client und Server tatsächlich eine isolierte Testumgebung
verwenden.

## 3. Leitprinzipien und Grenzen

- **Bedienung wie ein User:** Eingaben erfolgen über Browser-Tastaturereignisse
  auf der Spielseite. Keine Aufrufe interner Spiel-Funktionen wie
  `stone_drop()` oder `stone_left()`.
- **Beobachtung statt Manipulation:** Der Bot leitet den Zustand aus der
  sichtbaren Darstellung ab. Kein Überschreiben von JavaScript-Variablen,
  Canvas-Daten, Spielstand oder Highscore.
- **Keine Datenbank-Abkürzungen:** Keine direkten Requests zum Anlegen,
  Aktualisieren oder Beenden eines Spiels.
- **Explizite Testfreigabe:** Standardmäßig nur lokale oder isolierte
  Testinstanzen verwenden. Öffentliche Ranglisten nur nach ausdrücklicher
  Betreiberfreigabe und mit transparent gekennzeichnetem Bot-Konto.
- **Kontrollierbarkeit:** Bot jederzeit pausierbar und beendbar; bei unklarem
  Zustand keine weiteren Spielzüge ausführen.
- **Begrenzte Nutzung:** Spielgeschwindigkeit, Zahl der Partien und Laufzeit
  konfigurierbar begrenzen, damit Tests den Dienst nicht unnötig belasten.

## 4. Vorgeschlagene Architektur

1. **Browser-Adapter**
   - Öffnet die freigegebene Novotris-Testseite.
   - Wartet auf vollständiges Laden und prüft, dass Spielfeld und Steuerelemente
     vorhanden sind.
   - Wählt Level und Modus über die sichtbaren Auswahlfelder und startet über
     die sichtbare Oberfläche.
   - Sendet einzelne Tastatureingaben mit kurzen, konfigurierbaren Pausen.

2. **Spielfeld-Beobachter**
   - Erfasst regelmäßig einen Screenshot des Spielfelds.
   - Erkennt Raster, belegte Zellen und den aktuell fallenden Stein durch
     Bildauswertung.
   - Nutzt zunächst keine private Laufzeitvariable des Spiels als
     Wahrheitsquelle. Unsichere Erkennungen werden als unbekannt behandelt.

3. **Zugplaner**
   - Bewertet erreichbare Positionen und Drehungen des aktuellen Steins.
   - Wählt eine Platzierung anhand einfacher Kriterien: möglichst viele volle
     Reihen, wenige Lücken, geringe Stapelhöhe und stabile Oberfläche.
   - Plant nur den jeweils aktuellen Stein. Vorschau des nächsten Steins oder
     eine weitergehende Strategie sind optionale spätere Erweiterungen.

4. **Eingabe-Steuerung**
   - Übersetzt die Zielposition in Links-/Rechts-, Dreh- und Fall-Eingaben.
   - Führt Aktionen schrittweise aus und prüft danach, ob der beobachtete Zustand
     zur erwarteten Bewegung passt.
   - Bricht den Zug ab oder pausiert das Spiel, falls die Beobachtung nicht
     mehr zuverlässig ist.

5. **Status- und Protokollmodul**
   - Unterscheidet mindestens: Seite lädt, bereit, läuft, pausiert, Spielende,
     Fehler.
   - Protokolliert lokal technische Kennzahlen (Erkennungsfehler,
     Eingabefehler, Dauer, erreichte Reihen) ohne Passwörter oder unnötige
     personenbezogene Daten.
   - Zeigt klar an, ob ein Test in einer lokalen, isolierten oder öffentlichen
     Umgebung stattfindet.

## 5. Spielstrategie für den Prototyp

Für den ersten Prototyp ist keine menschenähnliche Spielstärke erforderlich.
Ein nachvollziehbarer Greedy-Planer reicht:

1. Das aktuelle Raster und die Form des fallenden Steins erkennen.
2. Für jede mögliche Drehung und horizontale Position eine simulierte Ablage
   bewerten.
3. Die beste Ablage nach einer gewichteten Bewertung auswählen:
   - volle Reihen positiv,
   - neu entstandene Lücken stark negativ,
   - hohe Stapel und große Höhenunterschiede negativ.
4. Die nötigen Tasteneingaben ausführen und die Ablage visuell bestätigen.
5. Bei Game Over pausieren beziehungsweise beenden und das Ergebnis lediglich
   für den Test protokollieren.

Die Simulation dient ausschließlich der Zugplanung. Der tatsächliche Spielzug
wird weiterhin durch die sichtbare Spieloberfläche ausgeführt.

## 6. Fehlerfälle und Schutzmaßnahmen

- **Canvas oder Spielfeld nicht erkannt:** Nicht starten; verständliche Meldung
  ausgeben.
- **Eingabe ohne erwartete Wirkung:** Kurz erneut beobachten; bei wiederholter
  Abweichung pausieren statt Eingaben endlos zu wiederholen.
- **Seite oder Netzwerkfehler:** Keine weiteren Aktionen; Fehler protokollieren
  und Browserzustand erhalten.
- **Unerwartete Umgebung:** Vor Spielbeginn URL und Testfreigabe prüfen; bei
  Produktivumgebung standardmäßig abbrechen.
- **Login oder Registrierung:** Nicht automatisiert anlegen, umgehen oder
  Zugangsdaten speichern. Tests mit Konten nur nach Freigabe und mit eigens
  vorgesehenem Testkonto.
- **Ranglistenwirkung:** Vor dem ersten automatisierten Spiel verifizieren,
  dass Testdaten nicht in der öffentlichen Rangliste erscheinen.

## 7. Umsetzung in Phasen

### Phase 1 – Manuelle Machbarkeit

- Freigegebene Testinstanz und isolierte Datenbank bestätigen.
- Browsersteuerung anhand der vorhandenen Oberfläche erproben.
- Sicherstellen, dass Start, Tastatureingaben, Pause und Game Over zuverlässig
  erkannt werden.

### Phase 2 – Beobachtung

- Screenshots des Canvas erfassen.
- Raster und Steine erkennen und die Erkennung anhand manuell dokumentierter
  Spielzustände prüfen.
- Noch keine autonomen Eingaben ausführen.

### Phase 3 – Geschlossener Spielzug

- Einfache Zugbewertung implementieren.
- Pro Testpartie nur einen Spielzug ausführen, anschließend pausieren und die
  beobachtete Ablage mit der erwarteten vergleichen.
- Fehlerfälle und Abbruchmechanismus prüfen.

### Phase 4 – Testpartien

- Vollständige Partien ausschließlich in der freigegebenen Testumgebung spielen.
- Laufzeit und Partienzahl begrenzen.
- Ergebnisse auswerten: Erkennungsgenauigkeit, Eingabegenauigkeit,
  Spielstabilität und unerwünschte Seiteneffekte.

### Phase 5 – Optionale Weiterentwicklung

- Vorschau des nächsten Steins in die Planung einbeziehen.
- Reproduzierbare Tests mit gespeicherten anonymisierten Screenshots ergänzen.
- Nur nach separater Freigabe über Nutzung außerhalb der Testumgebung
  entscheiden.

## 8. Abnahmekriterien für den ersten Prototyp

- Der Bot startet nur auf einer ausdrücklich freigegebenen Testseite.
- Er steuert das Spiel ausschließlich über sichtbare Browser-Eingaben.
- Er verändert weder Spielvariablen noch Netzwerk- oder Datenbankdaten direkt.
- Ein nicht eindeutig erkannter Zustand führt zu Pause oder Abbruch.
- Eine Testpartie lässt sich jederzeit manuell stoppen.
- Es entstehen keine Einträge in öffentlichen Ranglisten.
- Die wichtigsten Ergebnisse und Fehler sind lokal nachvollziehbar
  protokolliert.

## 9. Offene Entscheidungen vor der Implementierung

1. Für die Browser-Automatisierung wird Playwright verwendet. Die Eignung wird
   in Phase 1 anhand von Browsersteuerung, Tastatureingaben und Screenshots
   geprüft.
2. Die Testinstallation befindet sich unter
   https://novotris.bplaced.net/test. Vor dem Bot-Betrieb muss serverseitig
   bestätigt werden, dass sie eine isolierte Testdatenbank verwendet.
3. Soll der Bot ohne Benutzerkonto testen oder ist ein dediziertes Testkonto
   erforderlich?
4. Der Bot wird nur für Browser auf Desktop-Computern entwickelt.
5. Die Verzögerung pro virtuellem Tastendruck ist konfigurierbar und nach oben
   begrenzt. Als Startwert gelten 300 ms pro Tastendruck.
