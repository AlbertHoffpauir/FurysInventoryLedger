![Fury's Inventory Toolset](docs/images/banner.png)

# Fury's Inventory Toolset

Früher Fury's Inventory Ledger. Der Ordner in AddOns heißt weiterhin `FurysInventoryLedger`.

[English](README.md) | **Deutsch** | [Français](README.fr.md) | [Español](README.es.md) | [Русский](README.ru.md) | [日本語](README.jp.md) | [简体中文](README.zh.md)

**Website:** Anleitungen, Videos und Neuigkeiten. [toolset.furyous.me](https://toolset.furyous.me/addons/inventory.html) (Englisch)

*Maschinelle Übersetzung des englischen README. Bei Abweichungen gilt das englische Original. Das Addon zeigt seine Texte in der Sprache deines Spielclients.*

**KI-Hinweis:** Der Code dieses Addons wurde mit Hilfe von KI geschrieben, nach meinen Entwürfen und Vorgaben. Ich teste jede Version im Spiel mit meinen eigenen Charakteren, bevor sie erscheint, und pflege es selbst.

<!-- md-only -->
**Jeder Gegenstand, den du besitzt, in einer Liste.**
<!-- /md-only -->

Hast du dich je gefragt, wo dieser eine Gegenstand geblieben ist, oder wie viele du von etwas wirklich hast? Das Addon führt eine Liste von jedem Gegenstand, den du besitzt: auf jedem Charakter, in der Bank, im Handwerksbeutel, in deinem Hauslager, im Einrichtungsspeicher und bei den Möbeln, die in deinen Häusern platziert sind. Es merkt sich auch dein Gold und jede andere Art von Geld. Sieh dir alles auf einer Übersichtsseite an, finde jeden Gegenstand in Sekunden, oder nimm die Liste mit nach Excel.

**Video-Anleitung:** Sieh in meinem Video, wie alles funktioniert. [Auf YouTube ansehen](https://youtube.com/live/t_zxZSmJ8zw) (Englisch).

## Was du brauchst

Du brauchst drei kleine Bibliotheken. Sie sind kostenlos, und das Addon lädt nicht ohne sie. Suche in Minion nach jeder einzelnen und installiere sie.

- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html) (Version 43 oder neuer). Sie erstellt die Einstellungsseite.
- [LibFury](https://www.esoui.com/downloads/info5161-LibFury.html) (2026.12.29.08 oder neuer). Sie enthält das Aussehen, die Pop-ups und die Einstellungsfenster, die alle Fury-Addons teilen.
- [LibAsync](https://www.esoui.com/downloads/info2125-LibAsync.html) (3.1.6 oder neuer), von votan, Sharlikran und Dack. Sie verteilt die Arbeit des Addons, damit dein Spiel flüssig bleibt.

**Nur für den Marktwert (optional):** ein Preis-Addon. Tamriel Trade Centre funktioniert allein. Oder nutze LibPrice mit Tamriel Trade Centre, Master Merchant oder Arkadius' Trade Tools.

Das Addon ist für Tastatur und Maus gemacht. Es ist nicht für den Gamepad-Modus gebaut oder getestet.

## Deine ersten fünf Minuten

1. Installiere das Addon und die drei Bibliotheken, dann starte das Spiel.
2. Logge dich mit einem deiner Charaktere ein.
3. Gib `/fledger` im Chat ein und drücke Enter. Die Zusammenfassung öffnet sich.
4. Beim ersten Mal öffnet sich auch die Anleitung **Hier starten**. Folge ihr. Sie dauert etwa zwei Minuten.
5. Logge dich einmal mit jedem deiner anderen Charaktere ein. Öffne jede Lagertruhe und den Einrichtungsspeicher einmal. Betritt jedes Haus, das dir gehört, einmal.

Das ist alles. Ab jetzt hält sich die Liste beim Spielen von selbst auf dem neuesten Stand.

## Die Anleitung „Hier starten“

Hier starten ist eine kurze Anleitung mit den echten Schaltern des Addons. Was du in der Anleitung einstellst, ist wirklich eingestellt. Sie hat 6 Schritte und dauert etwa 2 Minuten.

- Sie öffnet sich von selbst, wenn du die Zusammenfassung zum ersten Mal öffnest.
- **Zurück**, **Weiter** und **Überspringen** sind unten. **Überspringen** schließt die Anleitung für immer, das X nur für jetzt. Klicke einen Punkt an, um zu einem Schritt zu springen.
- Nichts schaltet sich von selbst ein. Die Zeile im Gegenstands-Tooltip ist als guter erster Versuch mit **(empfohlen)** markiert, bleibt aber aus, bis du sie anklickst.
- Der letzte Schritt zeigt, was an und was aus ist.
- Der erste und der letzte Schritt haben einen Knopf für das Einführungsvideo.
- Noch einmal? Klicke **Hier starten** in der Titelleiste der Zusammenfassung, oder gib `/fledger start` ein.

Die 6 Schritte:

1. **Willkommen bei Fury's Inventory Toolset**: Eine Liste von allem, was du besitzt: jeder Charakter, die Bank, der Handwerksbeutel und deine Häuser.
2. **Öffnen und füllen**: Die Zusammenfassung ist das Hauptfenster. Eine Liste namens Noch einzulesen sagt dir, was fehlt.
3. **Finde alles, was du besitzt**: Suchst du einen Gegenstand? Inventory Toolset weiß, wo er ist.
4. **Das Inventarfenster**: Ein zweites Fenster listet jeden Gegenstand auf jedem Account. Es kann neben deinem Inventar oder der Bank stehen.
5. **Extras: Wert und Kopie**: Sieh, was alles wert ist. Kopiere deine Liste in eine Tabelle.
6. **Alles bereit**: Gut gemacht. Das hast du eingeschaltet.

## So öffnest du alles

- **Zusammenfassung:** gib `/fledger` ein und drücke Enter.
- **Inventarfenster:** gib `/fledger window` ein, oder schalte es neben dem Inventar oder der Bank ein (siehe unten).
- **Tasten:** drücke Esc, klicke **Steuerung**, dann **Fury's Addons**. Unter **Fury's Inventory Toolset** kannst du eine Taste festlegen, um die Zusammenfassung, das Kopierfenster und das Inventarfenster zu öffnen oder zu schließen. Am Anfang ist keinem davon eine Taste zugewiesen.

## Was es auflistet

- **Jeder Charakter:** sein Inventar, die Ausrüstung, die er trägt, die Ausrüstung seines Gefährten und sein Geld (Gold, Allianzpunkte, Tel'Var-Steine, Schriebscheine).
- **Dein ganzer Account:** die Bank, der Handwerksbeutel, Geld in der Bank und Geld, das der Account teilt, wie Transmutationskristalle und Unerschrockenen-Schlüssel.
- **Hauslager:** jede Lagertruhe, mit ihrem Namen oder Spitznamen, und der **Einrichtungsspeicher**.
- **Platzierte Möbel:** pro Haus gezählt, für Häuser, die dir gehören.

Derselbe Gegenstand am selben Ort wird zusammengezählt. Gestohlene Exemplare bekommen eine eigene Zeile.

## Wann es einliest

- Beim Einloggen, und kurz nachdem sich etwas in deinem Inventar, deiner Bank oder deinem Handwerksbeutel ändert.
- Hauslager und Einrichtungsspeicher: wenn du sie öffnest und schließt.
- Platzierte Möbel: wenn du ein Haus betrittst, das dir gehört, und nachdem du dort Möbel platzierst oder aufnimmst.
- Deine anderen Charaktere werden nur aktualisiert, wenn du dich mit ihnen einloggst.
- Etwas verpasst? Die Liste **Noch einzulesen** in der Zusammenfassung sagt dir, was fehlt und wie du es hinzufügst. Sie verschwindet, wenn nichts mehr übrig ist.

## Die Zusammenfassung

Gib `/fledger` ein. Sie ist eine lange Seite. Scrolle nach unten, um alles zu sehen.

- **Account (oben links):** erscheint, wenn auf diesem PC mehr als ein Account eingelesen wurde. Wähle **Alle Accounts**, um alle zusammenzuzählen, oder einen Account mit Namen. Die Seite merkt sich deine Wahl. Am Anfang zeigt sie den Account, auf dem du eingeloggt bist. Ein anderer Account zeigt, was er hatte, als du ihn zuletzt gespielt hast. Im Tarnmodus fehlen die Accounts, die du versteckst, in der Liste und in den Summen.
- **Suchfeld (oben rechts):** gib einen Teil eines Gegenstands- oder Setnamens ein. Die Seite zeigt jeden Treffer, wie viele du besitzt und wo, auf jedem Charakter und Account. Leere das Feld, um zurückzugehen. Im Chat macht `/fledger find dreugh wax` dasselbe.
- **Kacheln:** Gegenstände insgesamt, verschiedene Gegenstände, Stapel, Gold, was es bei einem Händler bringt (Händlerwert) und eingelesene Charaktere. Kleine Zahlen zeigen die Änderung seit gestern.
- **Währungen:** jede Art von Geld auf deinen Charakteren und in der Bank, mit der Summe und wie sehr sie sich heute und in den letzten 7 Tagen geändert hat. Geld, das der ganze Account teilt, zählt als Bank.
- **Gold im Zeitverlauf:** ein Balken für jeden gespeicherten Tag, bis zu 120 Tage.
- **Wo es ist:** Gegenstände, Stapel und Wert für jeden Ort: Charaktere, Gefährten, Bank, Handwerksbeutel, Hauslager, Einrichtungsspeicher und platzierte Möbel.
- **Freier Platz:** belegte und freie Plätze in der Bank, in jeder Lagertruhe und im Einrichtungsspeicher. Fast voll wird in Bernstein gezeigt, voll in Rosa. Die freien Inventarplätze jedes Charakters stehen in der Liste Charaktere.
- **Nach Gegenstandsart** und **Nach Qualität:** wie viele du von jedem besitzt.
- **Am häufigsten:** deine 25 häufigsten Gegenstände, und wo du sie aufbewahrst.
- **Geteilte Stapel:** derselbe Gegenstand an mehr als einem Ort, und wie viele an jedem. Praktisch zum Aufräumen.
- **Ausrüstung nach Set:** deine Sets nach Anzahl der Teile, und wer sie hat.
- **Charaktere:** was jeder bei sich hat und trägt, sein Gold und wann er zuletzt eingelesen wurde. Noch nicht eingelesene Charaktere werden auch aufgeführt.

Grüne Zahlen sind gestiegen. Rosa Zahlen sind gesunken. Gold wird in Gold mit dem Münzsymbol gezeigt.

**Zu den Änderungsspalten:** Das Addon speichert deine Summen einmal am Tag (wenn du dich ausloggst, neu lädst, die Zone wechselst oder die Zusammenfassung öffnest). Die Änderungszahlen beginnen also an deinem zweiten Tag. Gibt es keine gespeicherte Summe von genau gestern oder vor 7 Tagen, zeigt die Überschrift das Datum, mit dem verglichen wird. Gespeicherte Summen werden 120 Tage aufbewahrt.

## Gegenstands-Tooltips

Schalte **Meinen Besitz in Gegenstands-Tooltips zeigen** ein (Inventory Toolset-Einstellungen > Inventar-Tooltips, oder in der Anleitung Hier starten). Fahre dann mit der Maus über einen beliebigen Gegenstand. Du siehst eine Zeile wie „Du besitzt 412: Bank 200, Handwerksbeutel 212“. Sie zählt jeden Charakter und Account, den das Addon eingelesen hat.

Schalte auch **Eine Zeile pro Ort** ein, dann bekommt jeder Ort eine eigene Zeile mit einem kleinen Symbol (Inventar, getragen, Bank, Handwerksbeutel, Haus) und seinem Account. Bis zu 10 Orte.

## Das Inventarfenster

Eine Liste von jedem Gegenstand, den du auf jedem Account besitzt, mit Filtern. Es kann neben dem Inventar, der Bank, der Gildenbank und dem Hauslager stehen. Jedes davon ist am Anfang aus: Schalte sie unter Inventory Toolset-Einstellungen > Inventarfenster ein. Oder öffne es einzeln mit `/fledger window` oder einer Taste.

So nutzt du es:

1. Wähle oben einen **Account** und einen **Ort** (Inventar, getragen, Gefährte, Bank, Handwerksbeutel, Hauslager, Einrichtungsspeicher, platziert).
2. Klicke einen **Art-Knopf**, wie die Inventar-Reiter des Spiels. Ein Klick wählt eine Art. Strg+Klick fügt eine hinzu oder entfernt sie.
3. Grenze es mit **Slot**, **Gewicht**, **Qualität** und **Eigenschaft** ein. Jede Liste nimmt mehrere Angaben. Angaben in einer Liste bedeuten „eines davon“. Listen zusammen bedeuten „alle davon“. Kopf + Schultern, Schwer, Legendär zeigt also nur goldene schwere Helme und Schultern.
4. Tippe ins **Suchfeld**, um nach Namen zu suchen, oder nur nach Setnamen.
5. Die Zeile **Zeigt:** sagt, was gefiltert ist. **Leeren** setzt alles zurück.

Mehr:

- Fahre mit der Maus über eine Zeile, um den Gegenstand zu sehen. Doppelklicke, um ihn im Chat zu verlinken. Rechtsklicke, um ihn zu verlinken, nur diesen Gegenstand zu zeigen oder sein ganzes Set zu zeigen.
- Fahre mit der Maus über die Münze oder klicke sie, um jede Art von Geld auf allen Accounts und Gold pro Account zu sehen. Hake Accounts im Account-Filter an, um nur diese zu zählen. Fahre über das Inventar für Inventar- und Bankplatz.
- Ziehe den Titel, um das Fenster zu verschieben. Ziehe einen Rand oder eine Ecke, um die Größe zu ändern. Neben dem Inventar und einzeln merkt sich jedes seine eigene Stelle. **Position und Größe zurücksetzen** in den Einstellungen stellt es zurück.

**Gildenbanken (optional):** Schalte Inventory Toolset-Einstellungen > Inventarfenster > **Gildenbanken einlesen** ein. Öffne dann die Bank jeder Gilde einmal. Gildenbanken erscheinen in der Liste Ort. Sie werden getrennt von deinem Besitz gehalten: Gegenstands-Tooltips führen jede Gildenbank in einer eigenen Zeile auf, und die Zusammenfassung, das Suchfeld und die Excel-Datei lassen sie weg.

## Marktwert (optional)

Was deine Gegenstände bei anderen Spielern bringen würden. Schalte es unter Inventory Toolset-Einstellungen > Marktwert ein, und wähle unter **Preise von**, woher die Preise kommen. Nur die Preis-Addons, die du eingeschaltet hast, werden aufgeführt.

- **Zusammenfassung:** eine Kachel Marktwert neben Händlerwert, und eine Spalte Marktwert in Wo es ist, Nach Gegenstandsart und Nach Qualität. Die Zeile Handwerksbeutel sagt dir, was deine Handwerksmaterialien wert sind.
- **Inventarfenster:** eine Spalte Wert, nach der du sortieren kannst, und der Gesamtwert dessen, was die Filter zeigen. Ein zweiter Schalter im selben Feld blendet die Spalte aus.
- **Welcher Preis:** der Verkaufsdurchschnitt von Tamriel Trade Centre, oder dessen Preisvorschlag bei Gegenständen ohne aktuelle Verkäufe. Master Merchant und Arkadius' Trade Tools liefern ihren durchschnittlichen Verkaufspreis.
- **Was zählt:** nur Gegenstände, die nicht gebunden und nicht gestohlen sind. Gegenstände aus Gildenbanken zählen nie.
- **Kein Preis:** Gegenstände ohne Preis zeigen „kein Preis“ und werden aus den Summen herausgelassen. Die Zusammenfassung und das Fenster sagen, wie viele.
- **Alte Preise:** Wenn die Preise von Tamriel Trade Centre älter als 2 Tage sind, sagen dir das die Zusammenfassung und das Fenster. Starte den TTC Client, um sie zu aktualisieren.
- **Schonend für dein Spiel:** Preise werden nur nachgeschlagen, während die Zusammenfassung oder das Fenster offen ist, ein paar auf einmal, nie im Kampf, an einer Handwerksstation oder direkt nachdem Gegenstände bewegt wurden.

## Nach Excel bringen

**Der schnelle Weg (im Spiel):**

1. Klicke **Export / Kopieren** in der Zusammenfassung, oder gib `/fledger copy` ein. Das Kopierfenster öffnet sich.
2. Grenze es mit **Liste** auf diesen Account, einen Charakter oder eine Art von Ort ein, und mit **Art** auf eine Gegenstandsart, wenn du willst.
3. Klicke **Alles auswählen**, drücke Strg+C und füge dann in Excel ein.

Große Listen werden in Seiten aufgeteilt. Füge jede Seite unter der letzten ein. Das Kopierfenster lässt die Spalte Item Link weg, damit die Seiten klein bleiben. Spalten werden durch Tabs getrennt (auf dem Bildschirm als |-Zeichen gezeigt). In den Einstellungen kannst du stattdessen Kommas wählen.

**Die vollständige Datei (Windows):**

1. Klicke im Spiel **Excel-Datei vorbereiten** in der Zusammenfassung oder in den Einstellungen, oder gib `/fledger export` ein. Es erstellt die Liste und fragt, bevor es die Oberfläche neu lädt, denn das Spiel speichert nur beim Neuladen oder wenn du dich ausloggst.
2. Hole dir einmal [Fury's Tools](https://toolset.furyous.me/windows-tools/), ein kostenloses Windows-Programm für alle Addons von Fury: Klicke **Fury's Tools holen** in den Einstellungen, oder gib `/fledger tools` ein. Das Spiel fragt, bevor es deinen Browser öffnet. Starte es und schalte **Inventory Toolset** ein. Es ist ein eigener Download, weil ESOUI-Addon-Zips nur Addon-Dateien enthalten dürfen.
3. Klicke bei Inventory Toolset auf **Export to Excel**. Es schreibt `ESO Inventory <date time>.csv` auf deinen Desktop und öffnet die Datei.

Mache Schritt 1 jedes Mal, wenn du eine frische Datei willst. Die Liste bleibt nur einen Tag in der gespeicherten Datei, damit die Datei klein bleibt.

Für diese Datei liest Fury's Tools nur die eigene gespeicherte Datei des Addons und schreibt eine CSV-Datei auf deinen Desktop. Die Dateien des Spiels rührt es nicht an. [Der Quellcode](https://github.com/AlbertHoffpauir/FurysAddonTestBench/tree/main/FurysTools) ist auf GitHub.

**Spalten:** Account, Character, Location, Container, Item, Qty, Quality, Item Type, Sub Type, Equip Slot, Armor/Weapon, Trait, Set, Style, Level, CP, Bound, Stolen, Crafted, Vendor Value (each), Vendor Value (total), Item ID, Scanned, Item Link.

## Einstellungen

Öffne sie mit dem Zahnrad in der Zusammenfassung oder im Kopierfenster, unter Einstellungen > Erweiterungen > Fury's Inventory Toolset oder mit `/fledger settings`. Jede Funktion hat ihr eigenes Feld. Klicke auf ein Feld, um es zu öffnen.

- **Kopierfenster:** Tab oder Komma zwischen den Spalten, und ein Knopf, um es zu öffnen.
- **Inventar-Tooltips:** die Zeile „Du besitzt“ und eine Zeile pro Ort.
- **Inventarfenster:** neben Inventar, Bank, Gildenbank und Hauslager, Gildenbanken einlesen, es öffnen und Position und Größe zurücksetzen.
- **Marktwert:** einschalten, wählen, woher die Preise kommen, und die Spalte Wert.
- **Einlesen:** diesen Charakter und dein Lager sofort neu einlesen.
- **Windows-Tools:** die Excel-Datei vorbereiten und die Tools holen.
- **Chatnachrichten:** wie viele Chatzeilen Fury-Addons ausgeben: Alle, Nur Wichtiges oder Keine.
- **Design:** Fury-Design (Marineblau und Violett) oder ESO-Design (das Aussehen des Spiels). Es gilt für alle Fury-Addons zugleich und zeigt sich nach einem Neuladen.
- **Command-Center-Kacheln:** nur mit installiertem Fury's Command Center. Ab wie wenigen freien Plätzen der Platz als knapp gilt, und welche Materialien vorrätig bleiben sollen.

## Befehle

Die alten Namen (`/ledger`, `/ledgersettings`) funktionieren weiterhin.

- `/fledger`, `/finv` die Zusammenfassung öffnen
- `/fledger start` die Anleitung Hier starten
- `/fledger guide` so funktioniert das Addon, auf einer Seite
- `/fledger window` das Inventarfenster (auch `/fledger inv`)
- `/fledger find <words>` wo ein Gegenstand oder Set ist, auf jedem Charakter und Account
- `/fledger copy` das Kopierfenster
- `/fledger export` die vollständige Excel-Datei vorbereiten (fragt vor dem Neuladen)
- `/fledger scan` alles einlesen, was gerade eingelesen werden kann
- `/fledger chars` bisher eingelesene Charaktere und die, die noch fehlen
- `/fledger forget <name>` einen gelöschten Charakter entfernen
- `/fledger sep tab` oder `comma` was im Kopierfenster zwischen den Spalten steht
- `/fledger settings` die Einstellungsseite
- `/fledger tools` die Downloadseite von Fury's Tools

## Fragen

**Ein Gegenstand fehlt.** Sieh unter **Noch einzulesen** in der Zusammenfassung nach. Das Addon kann nur Orte auflisten, die es gesehen hat. Logge dich mit diesem Charakter ein, oder öffne diese Lagertruhe einmal.

**Ich habe einen Charakter gelöscht, aber er wird noch aufgeführt.** Gib `/fledger forget` und seinen Namen ein.

**Erscheinen meine anderen Accounts?** Ja. Jeder Account, der auf diesem PC spielt, speichert in dieselbe Datei. Jeder erscheint, nachdem er sich einmal mit eingeschaltetem Addon eingeloggt hat. NA und EU werden getrennt gehalten.

**Spielst du mit zwei Spielfenstern gleichzeitig?** Jedes Fenster schreibt seine eigene Kopie der gespeicherten Datei, wenn es sich ausloggt oder neu lädt, also gewinnt das, das zuletzt speichert. Lass ein Fenster sich ausloggen, bevor sich das andere einloggt.

**Funktioniert es in meiner Sprache?** Ja. Gegenstandsnamen, Qualitäten und Arten kommen vom Spiel in deiner Sprache. Die Spaltenüberschriften sind auf Englisch.

## Optional: Fury's Command Center

Wenn [Fury's Command Center](https://www.esoui.com/downloads/info5131.html) installiert ist, fügt dieses Addon der Command-Center-Leiste Kacheln und seinem Fenster eine Karte hinzu: wenig Platz in Inventar oder Bank, knapp werdende Materialien, Gold auf allen Charakteren und bald endende Angebote im Gildenladen. Stelle sie unter Inventory Toolset-Einstellungen > Command-Center-Kacheln ein: ab wie wenigen freien Plätzen der Platz als knapp gilt, und welche Materialien vorrätig bleiben sollen.

## Gespeicherte Daten

`SavedVariables\FurysInventoryLedger.lua`. Eine Datei für deinen ganzen PC, getrennt nach Account und Megaserver. Nichts verlässt deinen PC.

## Mehr von Fury

- [Fury's Account Sync](https://www.esoui.com/downloads/info5106.html): Bringe deine anderen Konten auf diesem PC auf den Stand deines Hauptkontos: Einstellungen, Tastenbelegung, Addon-Einstellungen und Builds.
- [Fury's Addon Test Bench](https://www.esoui.com/downloads/info5329-FurysAddonTestBench.html) (Alpha): für Addon-Autoren und Neugierige: welches Addon Fehler wirft und welches Zeit kostet.
- [Fury's Armory Toolset](https://www.esoui.com/downloads/info5236-FurysArmory.html): mehr Builds, als die Waffenkammer Plätze hat: unbegrenzt viele Variationen von Fähigkeiten, Leisten, Attributen, Ausrüstung und Championpunkten, geladen mit einer Schritt-für-Schritt-Checkliste.
- [Fury's Character Toolset](https://www.esoui.com/downloads/info5078.html): jeder Charakter auf einer Tafel: Fertigkeitslinien, Handwerk, Forschung, tägliche Schriebe, Geldbeutel und Ausrüstung.
- [Fury's Command Center](https://www.esoui.com/downloads/info5131.html): eine kleine Leiste mit Live-Zahlen aus all deinen Fury-Addons (Bewerbungen, Bankalarme, Schriebe, Taschenplatz und mehr) und ein Fenster mit einer Karte für jedes.
- [Fury's DPS Toolset](https://www.esoui.com/downloads/info5271-FurysDPSToolset.html) (Beta): für Schadensausteiler: eine Rotationsleiste, die deine nächste Fähigkeit zeigt, eine Wiedergabe deiner Rotation nach jedem Kampf und zwei Blätter, die sagen, was zuerst zu verbessern ist.
- [Fury's Guild Toolset](https://www.esoui.com/downloads/info5063.html): ein Werkzeugkasten für Offiziere: Bankalarme, Mitglieder- und Inaktivitätsberichte, Wochensummen des Händlers, Verlosungen, Event-Anmeldungen und Anwerbung.
- [Fury's Healer Toolset](https://www.esoui.com/downloads/info5265.html) (Beta): für Heiler: Gruppenbuffs auf einen Blick, Alarme für das, was die Gruppe braucht, und eine Auswertung jedes Kampfes und jedes Todes.
- [Fury's Quality of Life](https://www.esoui.com/downloads/info5115.html): ein Addon voller kleiner Helfer: Arbeiten, die dir abgenommen werden, Alarme zur rechten Zeit, weniger Pop-ups, eigene Leisten und Fenster und ein Chat mit Gedächtnis.
- [Fury's Tank Toolset](https://www.esoui.com/downloads/info5134-FurysTankTools.html): für Tanks: eine Warnung, wenn dein Ziel nicht verspottet ist, eine Spottliste mit Timern, eine Anzeige, deine Schadensminderung gegenüber den Obergrenzen und eine vollständige Auswertung jedes gespeicherten Kampfes.

Alle kostenlos auf ESOUI und in Minion.

<!-- md-only -->
## Downloads

- Das Addon: [ESOUI](https://www.esoui.com/downloads/info5099.html) oder Minion.
- Der Excel-Export: [Fury's Tools](https://toolset.furyous.me/windows-tools/), ein kostenloses Windows-Programm für alle Fury-Addons.

## Lizenz

Lizenz: kostenlos zu nutzen und zu teilen für nichtkommerzielle Zwecke unter der [PolyForm Noncommercial License 1.0.0](LICENSE). Der Verkauf oder jede andere kommerzielle Nutzung braucht eine eigene Lizenz von mir: Eröffne hier auf GitHub ein Issue oder schicke mir auf ESOUI eine private Nachricht.

## Disclaimer

This Add-on is not created by, affiliated with or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.
