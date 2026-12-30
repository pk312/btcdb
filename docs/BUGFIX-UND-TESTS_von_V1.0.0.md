# BTC-Dashboard: Erste gezielte Fehlerkorrektur

Stand: 30.12.2026 · BTC-BUGFIX-20261230-01

Das Dashboard bleibt eine einzelne lokal aufrufbare HTML-Datei. Es wird kein Server benötigt. Die bisherigen externen Bibliotheken und Kursdienste bleiben wie im Original; eine komplett netzunabhängige Anwendung ist es dadurch nicht.

## Was korrigiert wurde

**1. Bestandsverlust nach neuer Wallet:** Die Wallet-Verwaltung verwendete die beim Laden gespeicherte Variable `items`. Eine Buchung schrieb neuere Bestände und Transaktionen nach `localStorage.allwallets`. Eine anschließende Wallet-Anlage schrieb die alte `items`-Kopie zurück. Der Fehler wurde mit dem Demoexport und den originalen Programmfunktionen reproduziert. Vor Anlage, Umbenennung, Account-Ergänzung und Account-Löschung liest die Wallet-Verwaltung jetzt den aktuellen Speicherstand. Bestehende Bestände, Transaktionen und IDs werden nicht neu berechnet oder migriert.

**2. Händler-/Wallet-Vorschläge:** Im Original gab es zweimal `myTraders` und fünfmal `myWallets`. Nur die erste gleichnamige Liste wurde befüllt; mehrere Felder verwiesen auf doppelte IDs. Die Listen sind jetzt einmalig und außerhalb versteckter Eingabebereiche vorhanden. Zusätzlich wurde eine lokale Vorschlagsanzeige eingebaut, damit die Auswahl nicht vom nativen datalist-Popup des Browsers abhängt. Klick ins Eingabefeld bzw. Pfeilbutton zeigt die Werte, Tippen filtert. Auswahl löst weiterhin die vorhandenen input-/change-Prüfungen aus. Die genaue Ursache dafür, warum das native Popup seit einigen Wochen fehlt, lässt sich ohne damaligen Browserstand nicht beweisen; eine Browseränderung wird hier nicht als nachgewiesene Ursache behauptet.

**3. Zugehörige Löschschutzfehler:** Der bisherige Löschschutz las `transactions`, während Buchungen unter `alltransactions` gespeichert werden. Beim Händler wurde außerdem `values\[2]` statt `merchantId` geprüft. Beides ist korrigiert. Ein Wallet-Account mit Transaktionen als Quelle ODER Transferziel darf nicht gelöscht werden.

**4. Bestandsprüfung bei neuer Buchung:** Die verfügbare BTC-Menge wurde aus einem einmalig beim Start gelesenen Wallet-Snapshot geprüft. Die Prüfung liest jetzt den aktuellen Stand. Eine nicht gefundene Wallet liefert nicht mehr einen unbestimmten Vergleichswert.

**5. Enter bei bestehendem Vorschlag:** Enter auf einem bereits vorhandenen Händler/Walletnamen löst keine versehentliche doppelte Neuanlage mehr aus.

Änderungen sind im Quelltext mit `btc-bugfix-20261230-01` bis `-05` markiert. Sprachmaps, Kursberechnungen, Diagrammbibliotheken und Datenformat bleiben erhalten. Das Paket enthält keine neue Demo-/Ersatzdatenbank und keine privaten Daten.

## Sicher übernehmen

1. Im bisherigen Dashboard zuerst einen JSON-Export der aktuellen Daten erzeugen und aufbewahren. Zusätzlich die Original-HTML an einen sicheren anderen Ort kopieren. Die Originaldatei nicht nur öffnen und ihre sichtbaren Zahlen als Sicherung betrachten.
2. Zum ersten Vergleich eine separate Testkopie der korrigierten DB\_BTC.html öffnen. Dort den mitgesendeten Demoexport über die vorhandene Importfunktion einlesen. **Nach dem Import die Seite neu laden**, damit auch die bestehenden, bislang nicht neu aufgebauten Programmteile den importierten Stand einlesen. Der Import ersetzt den bisherigen Browserspeicher dieses Dashboards; nicht versehentlich in einer laufenden Echtversion importieren.
3. Browser können localStorage bei file:-URLs abhängig von Pfad und Browser unterschiedlich behandeln. Wenn eine umbenannte/verschobene HTML keine Daten zeigt, beweist das keinen Datenverlust. Erst die Sicherung und den genauen Dateipfad prüfen.
4. Nach erfolgreicher Demo-Prüfung die korrigierte HTML am bisherigen Speicherort unter demselben Namen DB\_BTC.html einsetzen und neu laden. Vorher die Originaldatei sichern. Ein Wechsel des Speicherformats ist nicht erforderlich. 

Die aktuelle Korrekturfassung lässt sich über diese Browser-Konsolenabfrage identifizieren:

```text
document.querySelector('meta\[name="btc-bugfix"]').content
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

* `deleteTransaction` entfernt Datensätze, korrigiert aber `balanceBTC` nicht passend zur gelöschten Buchung. Diesen Ablauf mit echten Daten vorerst nicht verwenden; dafür ist eine eigene, getestete Korrektur erforderlich.
* Bei Transfers legt die Originalfunktion zusätzliche lokale Transaktionskopien mit neuen IDs an. Der globale Demoexport hat 32 Transaktionen, die Accounts enthalten zusammen 36 Einträge. Die Zahlen sind daher nicht ohne Weiteres austauschbar. Die Kopien werden durch diesen Patch weder entfernt noch neu interpretiert.
* Die Verlustbuchung (Typ 5) verändert und erweitert ihre Transaktionsliste erst nach dem bereits erfolgten Speichern der globalen Liste. Eine zusätzliche Konsistenzprüfung von Verlust-, Transfer-, Bearbeitungs- und Löschvorgängen steht aus. Diese Bereiche sind durch diesen Patch nicht als vollständig geprüft anzusehen.
* Händler werden in Transaktionen über Namen (`merchantId` enthält im jetzigen Format tatsächlich Text) referenziert. Eine spätere Händlerumbenennung benötigt eine abgestimmte Referenzbehandlung.
* Es gibt weitere doppelte UI-IDs und einen globalen Import, der `localStorage.clear()` verwendet. Eine komplette Bereinigung und umfassende Speicher-/Fehlerbehandlung ist nicht Teil dieses kleinen Patches.

Diese Funde sind keine rückwirkende Änderung der Daten. Sie sind für eine nachfolgende gezielte Fehlerkorrektur dokumentiert; eine vollständige Reorganisation ist dafür nicht zwingend nötig.

## Prüfung

* Originalfehler mit originaler `saveTransaction`-/`saveNewWallet`-Funktion und geliefertem Demoexport nachgewiesen.
* Korrigierte Wallet-Anlage, Account-Anlage und Umbenennung erhalten alle zuvor bestätigten Bestände und eingebetteten Transaktionen.
* Händler-/Wallet-Referenzschutz, Transferzielschutz sowie Vorschläge/Filter/Auswahl/Ereignisse/Tastatur in einem isolierten DOM-Testmodell geprüft.
* Alle 67 Inline-Scripts der korrigierten Datei auf JavaScript-Syntax geprüft. Die Sprachmaps wurden nicht bearbeitet.
* Kein echter Kursabruf und keine tatsächliche Browser-/Gerätebedienung als hier durchgeführt behauptet. Deshalb die kurze lokale Sicht-/Bedienprüfung oben.



Optional liegt TEST-REGRESSIONEN.cjs bei. Es verwendet künstlichen Browserspeicher und führt keinen Kursabruf durch. Aus dem Paketordner kann es mit installiertem Node und den beiden Originaldateien ausgeführt werden:

```bat
node TEST-REGRESSIONEN.cjs "PFAD\\zur\\Originalversion\\DB\_BTC.html" "PFAD\\zum\\\_BTC-DB\_DEMO\_2026-10-30\_09-31-16.json"
```

Der Test ist auf genau den gelieferten Demoexport abgestimmt und verändert die Quelldateien nicht. Die Meldung REPRODUZIERT beschreibt den erwarteten Nachweis in der Originalversion; anschließend muss OK für die Korrektur folgen.



\---



# BTC-Dashboard · zweite Fehlerkorrektur

Stand: 30.12.2026 · Kennung `20261230-02`

Die neue DB\_BTC.html enthält auch die erste Fehlerkorrektur. Es genügt, diese eine HTML-Datei auszutauschen. Service Point ist davon unabhängig und wurde nicht geändert. Das Dashboard bleibt lokal ohne Server nutzbar; seine bisherigen externen Bibliotheken und Kursdienste bleiben bestehen. Es wurden keine neuen Online-Abhängigkeiten eingeführt.

## Korrekturen

1. **Transaktion löschen:** Kauf/Empfang werden vom Bestand abgezogen; Verkauf/Versand/Verlust werden zurückgebucht. Beim Transfer werden Quelle und Ziel gemeinsam korrigiert. Erst nach erfolgreicher Speicherung verschwindet der Eintrag. Würde dadurch ein Account negativ, wird die Aktion ohne Teiländerung abgewiesen. Das kann bei bereits ausgegebenen Eingängen berechtigt sein: abhängige Buchungen zuerst prüfen.
2. **Transfer und Bearbeitung:** Genau ein globaler Datensatz, je eine verknüpfte Darstellung in Quell- und Zielaccount, mit gleicher Transaktions-ID. Änderungen berechnen die gemeinsame Differenz zwischen alter und neuer Buchung. Wallet-/Account-/Typwechsel korrigieren die betroffenen Bestände. Eine reine Kommentaränderung funktioniert auch nach Ausgabe der ursprünglich empfangenen BTC. Die BTC-Mengen werden intern für diese Bestandsänderungen in ganzzahligen Satoshis geprüft; das bisherige JSON-Format bleibt bestehen. BTC-Gebühren werden nicht nochmals zusätzlich von einer bereits angegebenen Sendemenge abgezogen.
3. **Verlust:** Eine neue Verlustbuchung setzt wie bisher die betroffene Wallet mit ihren positiven Accountbeständen auf null. Jetzt wird pro betroffenem Account eine eigene, global gespeicherte Verlustbuchung mit tatsächlicher Verlustmenge erzeugt. Kein ungespeicherter Untereintrag und kein leerer Elterndatensatz. Bearbeiten eines bestehenden Verlustes erhält dessen Menge; Löschen einer Zeile stellt genau den Verlust dieses Accounts wieder her. Bei mehreren Accounts sind es entsprechend mehrere Zeilen.
4. **Händler umbenennen:** Referenzierte Händlernamen werden gemeinsam mit dem Händler in globalen Buchungen und eingebetteten Account-Einträgen aktualisiert. Im bestehenden Datenformat enthält `merchantId` weiterhin den Namen. Eine spätere Umstellung auf echte Händler-IDs gehört zur Reorganisation.
5. **UI-/Importfehler und Speicherung:** Weitere doppelte HTML-IDs wurden aufgelöst, darunter Empfängerbuttons, Suchbutton und Zusammenfassungsbereich. Der Suchbutton verwendet die tatsächlichen Transaktionsfelder; der Verlustfilter hat den richtigen Typ. Ein Import prüft die Kerndaten und bekannte JSON-Einstellungen, übernimmt bekannte Dashboard-Schlüssel und ruft anschließend die Seite neu auf. Er verwendet kein `localStorage.clear()` und lässt fremde Speicherschlüssel stehen. Die korrigierten Buchungs-, Händler- und Wallet-Schreibvorgänge verwenden ein gemeinsames Wiederherstellungsprotokoll. Bei Schreibfehlern wird der vorige Stand zurückgesetzt; nach einer Unterbrechung erfolgt die Wiederherstellung vor dem Einlesen der Anwendung. Bei nicht möglicher Wiederherstellung werden weitere solche Schreibaktionen gesperrt.

**Pfeilbutton:** Er sitzt jetzt in einer eigenen, höhenneutralen Hülle. Seine Höhe und Position richten sich nach dem tatsächlichen Eingabefeld. Er soll dadurch das folgende Iconlabel nicht mehr vergrößern. Im dunklen Theme ist der Pfeil ausdrücklich hell eingefärbt. Vorschlagslisten, Tastaturbedienung und Filter aus Paket 01 bleiben enthalten.

Neue Fehlerhinweise sind auf Deutsch und Englisch hinterlegt. Andere vorhandene Anwendungssprachen nutzen für diese neuen Hinweise Englisch; die bisherigen Übersetzungen bleiben erhalten.

## Übernehmen

1. Aktuellen JSON-Export und bisherige HTML separat sichern. Nur ein Dashboard-Tab geöffnet lassen, während Daten geändert oder importiert werden. Das lokale Speicherprotokoll ist keine Datenbank mit tabübergreifenden Transaktionen.
2. Zuerst mit einer Testkopie und Demo-/Testdaten prüfen. Ein Import ersetzt die bekannten Dashboard-Daten dieser Kopie; er lädt danach automatisch neu.
3. Nach erfolgreicher Prüfung die neue DB\_BTC.html am bisherigen Dateipfad unter gleichem Namen einsetzen und neu laden. Bei file:-Adressen kann localStorage vom Dateipfad und Browser abhängen. Eine verschobene Kopie ohne sichtbare Daten bedeutet daher nicht automatisch Datenverlust. Sicherung und Dateipfad prüfen.
4. Kennung in der Browserkonsole: `document.querySelector('meta\\\[name="btc-bugfix"]').content` → `20261230-02`.

Keine eigenen Quellcodeänderungen sind nötig.

## Gezielte lokale Nachprüfung mit Testdaten

1. Händler/Wallet anklicken und über den Pfeil öffnen. Hell/dunkel und kleine Fenster prüfen: Pfeil so hoch wie Eingabe, Iconlabel nicht aufgezogen, dunkles Theme mit hellem Pfeil. Auswahl, Tippen, Escape und Tastatur kurz prüfen.
2. Ausgangsbestand notieren. Kauf mit bekannter BTC-Menge speichern und danach löschen: Ausgangsbestand wiederhergestellt. Dasselbe für Verkauf, Empfang und Versand mit ausreichendem Testbestand. Ein anschließendes Anlegen einer Wallet darf bestätigte Buchungen weiterhin nicht überschreiben.
3. Transfer zwischen zwei Testaccounts: Quelle um Sendemenge reduziert, Ziel um Empfangsmenge erhöht. Globale Liste hat eine neue Zeile. Mengen/Ziel beim Bearbeiten ändern und kontrollieren. Danach löschen: beide Ausgangsbestände wiederhergestellt. Kein zusätzlicher Kloneintrag.
4. Verlust ausschließlich in einer entbehrlichen Testwallet mit bekanntem Bestand, bei Bedarf zwei Accounts: eine Verlustzeile je positivem Account, Wallet danach null. Kommentar bearbeiten: Menge bleibt. Eine Zeile löschen: nur entsprechender Account wiederhergestellt. Nach Reload gleicher Stand.
5. Händler mit Testbuchungen umbenennen: Buchungen zeigen neuen Namen. Die Referenzsperre beim Löschen eines benutzten Händlers bzw. Walletaccounts bleibt erhalten. Auch ein Account mit eigenem positivem Bestand oder eingebetteter Historie darf nicht einfach gelöscht werden.
6. Gesicherten Demoexport in Testkopie importieren: automatischer Reload, importierte Händler/Wallets und Buchungen sichtbar, anschließend neue Buchung/Walletanlage möglich. Suche nach Typ/Datum/Wallet/Text kurz prüfen. Zahlenfilter vergleichen Fiatbetrag bzw. gemeldeten BTC-Kurs exakt; Textfilter suchen Teiltexte, Walletfilter umfasst Quelle und Ziel. Keine künstlichen Speicherbeschädigungen oder Quota-Tests im Browser nötig.
7. Konsole auf unerwartete Fehler prüfen und bei Erfolg HTML plus aktuellen JSON-Export sichern.

## Vorhandene historische Daten

Die neue Fassung berechnet **nicht den gesamten Bestand aus der Historie neu**. Alte Walletbestände können schon durch die ursprüngliche Anwendung überschrieben worden sein; unvollständige historische Daten lassen sich nicht sicher erraten.

Bei der nächsten erfolgreich gespeicherten Buchungsänderung werden eindeutig erkennbare alte Transferkopien anhand ihrer gesamten Daten den globalen Buchungen zugeordnet und durch die verknüpften Accountdarstellungen ersetzt. Unbekannte lokale Einträge bleiben erhalten. Im gelieferten Demoexport bleiben 32 globale Buchungen; die 36 eingebetteten Einträge ergeben nach dieser Bereinigung 34 erwartete Accountdarstellungen. Die beiden zusätzlichen gegenüber der globalen Zahl sind die Zielseiten der zwei Transfers. Die vorhandenen BTC-Bestände bleiben bis auf die ausdrücklich vorgenommene Buchungsänderung erhalten; alte Gleitkommareste werden bei betroffenen Accounts auf Satoshis normalisiert.

Eine alte Verlustbuchung mit leerem globalem Verlustbetrag und nicht eindeutig verknüpften lokalen Verlustzeilen wird beim Bearbeiten/Löschen ausdrücklich zur Datenprüfung zurückgewiesen. Es erfolgt keine geratene Rückbuchung. Bereits früher falsch gelöschte Buchungen werden durch diesen Patch nicht wiederhergestellt.

## Durchgeführte automatische Prüfungen

* Alle sechs Buchungsarten, Löschen, Mengen-/Wallet-/Typwechsel, reine Textänderung trotz ausgegebener Eingänge, Transferdarstellungen, Mehraccount-Verlust und Negativschutz.
* Händlerreferenzen, Importvalidierung, Erhalt fremder Speicherschlüssel, Schreibfehler an den betroffenen Schlüsseln, Rücksetzung sowie Wiederherstellung nach unterbrochener oder gescheiterter Rücksetzung.
* Gelieferter Demoexport: globale IDs/Anzahl, Bestände auf Satoshi-Ebene und erwartete Accountdarstellungen nach Transferbereinigung.
* Ursprünglichen Walletüberschreibfehler erneut nachgewiesen; korrigierte Wallet-/Accountanlage und Umbenennung erhalten bestätigte Daten.
* Tatsächliche UI-Funktionen für Buchen/Bearbeiten/Löschen/Import in einem isolierten DOM-Modell ausgeführt; Vorschläge, Ereignisse, Tastatur und Speicherfehler geprüft.
* 64 nicht leere Inline-Scripts der fertigen HTML syntaktisch geprüft; keine doppelten statischen UI-IDs.

Es wurden keine echten Kursabrufe, Live-Transaktionen oder manuellen Geräte-/Browserprüfungen durchgeführt. Die optische Sichtprüfung des Buttons bleibt lokal erforderlich. Dies ist eine gezielte Fehlerkorrektur, keine vollständige Reorganisation oder Prüfung sämtlicher Diagramm-/Auswertungsfunktionen.

## Optionale Tests mit Node

Die Testdateien bleiben außerhalb der Anwendung; zum Betrieb genügt DB\_BTC.html. Beide Tests lesen Dateien, verwenden künstlichen Browserspeicher und führen keinen Kursabruf durch. Den gelieferten Demoexport und die gesicherte Original-HTML als Pfade angeben:

```bat
node TEST-BUCHUNGEN.cjs "PFAD\\\\zum\\\\\\\_BTC-DB\\\_DEMO\\\_2026-10-30\\\_09-31-16.json"
node TEST-UI.cjs "PFAD\\\\zur\\\\Originalversion\\\\DB\\\_BTC.html" "PFAD\\\\zum\\\\\\\_BTC-DB\\\_DEMO\\\_2026-10-30\\\_09-31-16.json"
```

`REPRODUZIERT` beim UI-Test ist der erwartete Nachweis am Original. Ein erwarteter simulierter Speicherfehler wird als `\\\[btc-fix] STORAGE\\\_WRITE\\\_FAILED` ausgegeben. Abschließend müssen die OK-Meldungen ohne AssertionError folgen.



