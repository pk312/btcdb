# BTC-Dashboard: gezielte Fehlerkorrektur

Stand: 30.12.2026 · BTC-BUGFIX-20261230-01

Dieses Paket gehört ausschließlich zum separat zugesandten BTC-Dashboard. Service Point wurde nicht geändert. Das Dashboard bleibt eine einzelne lokal aufrufbare HTML-Datei. Es wird kein Server benötigt. Die bisherigen externen Bibliotheken und Kursdienste bleiben wie im Original; eine komplett netzunabhängige Anwendung ist es dadurch nicht.

## Was korrigiert wurde

**1. Bestandsverlust nach neuer Wallet:** Die Wallet-Verwaltung verwendete die beim Laden gespeicherte Variable `items`. Eine Buchung schrieb neuere Bestände und Transaktionen nach `localStorage.allwallets`. Eine anschließende Wallet-Anlage schrieb die alte `items`-Kopie zurück. Der Fehler wurde mit dem Demoexport und den originalen Programmfunktionen reproduziert. Vor Anlage, Umbenennung, Account-Ergänzung und Account-Löschung liest die Wallet-Verwaltung jetzt den aktuellen Speicherstand. Bestehende Bestände, Transaktionen und IDs werden nicht neu berechnet oder migriert.

**2. Händler-/Wallet-Vorschläge:** Im Original gab es zweimal `myTraders` und fünfmal `myWallets`. Nur die erste gleichnamige Liste wurde befüllt; mehrere Felder verwiesen auf doppelte IDs. Die Listen sind jetzt einmalig und außerhalb versteckter Eingabebereiche vorhanden. Zusätzlich wurde eine lokale Vorschlagsanzeige eingebaut, damit die Auswahl nicht vom nativen datalist-Popup des Browsers abhängt. Klick ins Eingabefeld bzw. Pfeilbutton zeigt die Werte, Tippen filtert. Auswahl löst weiterhin die vorhandenen input-/change-Prüfungen aus. Die genaue Ursache dafür, warum das native Popup bei Pierre erst seit einigen Wochen fehlt, lässt sich ohne damaligen Browserstand nicht beweisen; eine Browseränderung wird hier nicht als nachgewiesene Ursache behauptet.

**3. Zugehörige Löschschutzfehler:** Der bisherige Löschschutz las `transactions`, während Buchungen unter `alltransactions` gespeichert werden. Beim Händler wurde außerdem `values[2]` statt `merchantId` geprüft. Beides ist korrigiert. Ein Wallet-Account mit Transaktionen als Quelle ODER Transferziel darf nicht gelöscht werden.

**4. Bestandsprüfung bei neuer Buchung:** Die verfügbare BTC-Menge wurde aus einem einmalig beim Start gelesenen Wallet-Snapshot geprüft. Die Prüfung liest jetzt den aktuellen Stand. Eine nicht gefundene Wallet liefert nicht mehr einen unbestimmten Vergleichswert.

**5. Enter bei bestehendem Vorschlag:** Enter auf einem bereits vorhandenen Händler/Walletnamen löst keine versehentliche doppelte Neuanlage mehr aus.

Änderungen sind im Quelltext mit `btc-bugfix-20261230-01` bis `-05` markiert. Sprachmaps, Kursberechnungen, Diagrammbibliotheken und Datenformat bleiben erhalten. Das Paket enthält keine neue Demo-/Ersatzdatenbank und keine privaten Daten.

## Sicher übernehmen

1. Im bisherigen Dashboard zuerst einen JSON-Export der aktuellen Daten erzeugen und aufbewahren. Zusätzlich die Original-HTML an einen sicheren anderen Ort kopieren. Die Originaldatei nicht nur öffnen und ihre sichtbaren Zahlen als Sicherung betrachten.
2. Zum ersten Vergleich eine separate Testkopie der korrigierten DB_BTC.html öffnen. Dort den mitgesendeten Demoexport über die vorhandene Importfunktion einlesen. **Nach dem Import die Seite neu laden**, damit auch die bestehenden, bislang nicht neu aufgebauten Programmteile den importierten Stand einlesen. Der Import ersetzt den bisherigen Browserspeicher dieses Dashboards; nicht versehentlich in einer laufenden Echtversion importieren.
3. Browser können localStorage bei file:-URLs abhängig von Pfad und Browser unterschiedlich behandeln. Wenn eine umbenannte/verschobene HTML keine Daten zeigt, beweist das keinen Datenverlust. Erst die Sicherung und den genauen Dateipfad prüfen.
4. Nach erfolgreicher Demo-Prüfung die korrigierte HTML am bisherigen Speicherort unter demselben Namen DB_BTC.html einsetzen und neu laden. Vorher die Originaldatei sichern. Ein Wechsel des Speicherformats ist nicht erforderlich. Keine Service-Point-Dateien austauschen.

Die aktuelle Korrekturfassung lässt sich über diese Browser-Konsolenabfrage identifizieren:

```text
document.querySelector('meta[name="btc-bugfix"]').content
```

Erwartet: `20261230-01`.

## Kurze Prüfung mit Demo-/Testdaten

1. Händler, Quellwallet und ggf. Zielwallet in der Buchungsmaske anklicken. Die Vorschläge erscheinen. Tippen filtert. Über ▾ lassen sich wieder alle Vorschläge anzeigen. Eine Wahl übernimmt den Namen und löst die bestehenden Prüfungen aus.
2. Vorhandenen Händler bzw. Wallet auswählen und Enter drücken: keine doppelte Neuanlage. Neue Namen können weiterhin eingegeben und über die vorhandenen Speichern-/Neuanlagefunktionen angelegt werden.
3. Bekannte Testwallet und deren Bestand notieren. Eine fiktive Kaufbuchung auf diese Wallet vornehmen. Den neuen Bestand notieren.
4. Danach eine weitere Wallet anlegen. Der zuvor gebuchte Bestand und die Transaktion müssen unverändert erhalten bleiben. Neu laden und nochmals vergleichen. Die neue Wallet beginnt mit leerem Account/Bestand.
5. Dasselbe stichprobenartig für Account hinzufügen und Umbenennen nach einer Buchung prüfen. Vorhandene Bestände/Transaktionen dürfen dabei nicht zurückspringen.
6. Einen Händler mit Buchungen löschen versuchen: Ablehnung. Einen als Transferziel benutzten Wallet-Account löschen versuchen: ebenfalls Ablehnung. Nur im Demo testen.
7. Vorschlagsliste per Pfeil hoch/runter, Pos1/Ende, Enter/Leertaste bedienen; Escape schließt und setzt Fokus ins Feld zurück. Außenklick/Tab schließt. Bei langen Listen scrollen. Auch in den Such-/Bearbeitungsfeldern, hell/dunkel und schmalem Fenster prüfen.
8. Eine neue Buchung nach vorheriger Buchung muss die aktuelle verfügbare Menge berücksichtigen. Normale Kurs-/Diagrammanzeige kurz ansehen. Unerwartete Konsolenfehler mit zugehöriger Aktion melden.

## Was die Korrektur nicht rückwirkend repariert

Hat die Originalversion bereits neuere Wallet-Bestände überschrieben, stellt dieser Patch diese Daten nicht automatisch wieder her. Im globalen Transaktionsbestand können noch Informationen vorhanden sein, während die eingebetteten Wallet-Daten fehlen. Vor einer Reparatur müssen beide Bestände und Sicherungen verglichen werden. Bitte keine Bestände allein anhand einer vermuteten Formel überschreiben.

## Weitere wichtige Funde, noch nicht freigegebene Bereiche

Die zwei gemeldeten Fehler sind oben gezielt korrigiert. Bei der Sichtung sind weitere eigenständige Risiken aufgefallen:

- `deleteTransaction` entfernt Datensätze, korrigiert aber `balanceBTC` nicht passend zur gelöschten Buchung. Diesen Ablauf mit echten Daten vorerst nicht verwenden; dafür ist eine eigene, getestete Korrektur erforderlich.
- Bei Transfers legt die Originalfunktion zusätzliche lokale Transaktionskopien mit neuen IDs an. Der globale Demoexport hat 32 Transaktionen, die Accounts enthalten zusammen 36 Einträge. Die Zahlen sind daher nicht ohne Weiteres austauschbar. Die Kopien werden durch diesen Patch weder entfernt noch neu interpretiert.
- Die Verlustbuchung (Typ 5) verändert und erweitert ihre Transaktionsliste erst nach dem bereits erfolgten Speichern der globalen Liste. Eine zusätzliche Konsistenzprüfung von Verlust-, Transfer-, Bearbeitungs- und Löschvorgängen steht aus. Diese Bereiche sind durch diesen Patch nicht als vollständig geprüft anzusehen.
- Händler werden in Transaktionen über Namen (`merchantId` enthält im jetzigen Format tatsächlich Text) referenziert. Eine spätere Händlerumbenennung benötigt eine abgestimmte Referenzbehandlung.
- Es gibt weitere doppelte UI-IDs und einen globalen Import, der `localStorage.clear()` verwendet. Eine komplette Bereinigung und umfassende Speicher-/Fehlerbehandlung ist nicht Teil dieses kleinen Patches.

Diese Funde sind keine rückwirkende Änderung deiner Daten. Sie sind für eine nachfolgende gezielte Fehlerkorrektur dokumentiert; eine vollständige Reorganisation ist dafür nicht zwingend nötig.

## Prüfung durch Alex

- Originalfehler mit originaler `saveTransaction`-/`saveNewWallet`-Funktion und geliefertem Demoexport nachgewiesen.
- Korrigierte Wallet-Anlage, Account-Anlage und Umbenennung erhalten alle zuvor bestätigten Bestände und eingebetteten Transaktionen.
- Händler-/Wallet-Referenzschutz, Transferzielschutz sowie Vorschläge/Filter/Auswahl/Ereignisse/Tastatur in einem isolierten DOM-Testmodell geprüft.
- Alle 67 Inline-Scripts der korrigierten Datei auf JavaScript-Syntax geprüft. Die Sprachmaps wurden nicht bearbeitet.
- Kein echter Kursabruf und keine tatsächliche Browser-/Gerätebedienung als hier durchgeführt behauptet. Deshalb die kurze lokale Sicht-/Bedienprüfung oben.

Optional liegt TEST-REGRESSIONEN.cjs bei. Es verwendet künstlichen Browserspeicher und führt keinen Kursabruf durch. Aus dem Paketordner kann es mit installiertem Node und den beiden Originaldateien ausgeführt werden:

```bat
node TEST-REGRESSIONEN.cjs "PFAD\zur\Originalversion\DB_BTC.html" "PFAD\zum\_BTC-DB_DEMO_2026-10-30_09-31-16.json"
```

Der Test ist auf genau den gelieferten Demoexport abgestimmt und verändert die Quelldateien nicht. Die Meldung REPRODUZIERT beschreibt den erwarteten Nachweis in der Originalversion; anschließend muss OK für die Korrektur folgen.
