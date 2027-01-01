# Änderungen

Wichtige Programmänderungen – neueste zuerst. Pi und Stick haben dieselbe Versionsnummer
(Stick mit Zusatz „-esp32“). Das Update-Fenster zeigt die Einträge zwischen installierter und neuer Version.
Nach jedem Eintrag steht seine englische Fassung in einer eigenen Zeile: `<!-- en: … -->`.

## 0.60.2 (01.01.2027, Beta – nur PC, Raspberry Pi, DartStation)
- Behoben: In manchen WLANs wurde die Dartroom Matrix nach kurzer Zeit nicht mehr gefunden, und die Würfe kamen dort nicht an. DartBridge merkt sich jetzt ihre IP-Adresse.
<!-- en: Fixed: in some Wi-Fi networks the Dartroom Matrix could no longer be found after a short while, and throws did not reach it. DartBridge now remembers its IP address. -->

## 0.60.1 (01.01.2027, Beta – nur PC, Raspberry Pi, DartStation)
- **Ausgang „Dartroom Matrix“: Eine Matrix, die nicht antwortet, bremst die Würfe an deine Apps nicht mehr.** DartBridge schickt jetzt unabhängig von den anderen Ausgängen. Geht ein Dart unterwegs verloren, schickt DartBridge ihn noch einmal (dafür braucht die Matrix Firmware 0.9.3).
<!-- en: **Output “Dartroom Matrix”: a matrix that does not respond no longer slows down the throws sent to your apps.** DartBridge now sends independently of the other outputs. If a dart gets lost on the way, DartBridge sends it again (this needs firmware 0.9.3 on the matrix). -->
- Voreingestellt ist jetzt die richtige Adresse `dartmatrix.local`. Der Status zeigt, ob die Matrix wirklich antwortet und ob ihre Firmware neu genug ist.
<!-- en: The preset address is now the correct one, `dartmatrix.local`. The status shows whether the matrix really responds and whether its firmware is recent enough. -->
- Behoben: Beim Ausfüllen eines Felds unter „Ausgänge“ ging die Eingabe verloren, sobald sich ein Status änderte.
<!-- en: Fixed: while filling in a field under “Outputs”, the input was lost as soon as a status changed. -->

## 0.60.0 (01.01.2027, Beta – nur PC, Raspberry Pi, DartStation)
- **Neuer Ausgang „Dartroom Matrix“: die LED-Anzeige zeigt Punkte und Einblendungen auch ohne Autodarts-Spiel.** DartBridge schickt jeden Dart und das Ende der Aufnahme an die Matrix, die Matrix zählt dann selbst (301/501/701 oder Cricket, 1 bis 4 Spieler, einstellbar in der App der Matrix). Läuft ein Autodarts-Spiel im Browser, hat das Vorrang. Einschalten unter „Ausgänge“, dort die Adresse der Matrix eintragen.
<!-- en: **New output “Dartroom Matrix”: the LED display shows scores and animations even without an Autodarts game.** DartBridge sends every dart and the end of each turn to the matrix, which then keeps score itself (301/501/701 or Cricket, 1 to 4 players, set in the matrix app). A running Autodarts game in the browser takes priority. Turn it on under “Outputs” and enter the matrix address. -->
- Mit Bluetooth-Board als Quelle zählt DartBridge für die Matrix die ganze Aufnahme wie bei API-Simulation und dartcade: drei Darts, danach automatisch „Darts gezogen“.
<!-- en: With a Bluetooth board as the source, DartBridge counts the whole turn for the matrix as it does for the API simulation and dartcade: three darts, then “darts pulled” automatically. -->
- **Miss vom Board: nur noch beim Ziehen der Darts ignoriert.** Bisher wurde jede Miss-Meldung des Boards ignoriert, sobald DartBridge die Aufnahme zählt. Jetzt nur nach dem 3. Dart und bis 15 Sekunden nach dem automatischen Ende der Aufnahme, solange seitdem kein Treffer kam. Ein echter Fehlwurf als 1. bis 3. Dart zählt wieder, so ist die Aufnahme vollständig.
<!-- en: **Miss from the board: only ignored while the darts are being removed.** Until now every miss signal from the board was ignored as soon as DartBridge counted the turn. Now only after the 3rd dart and up to 15 seconds after the turn ended automatically, as long as no hit came since. A real miss as 1st to 3rd dart counts again, so the turn is complete. -->

## 0.59.0 (30.12.2026)
- **Gleiches Board an Quelle und Ausgang: DartBridge reicht jetzt alles 1:1 durch, in beide Richtungen.** Hast du zum Beispiel ein GRANBOARD 3s als Quelle und spielt DartBridge für die App auch ein GRANBOARD 3s, kommen die Befehle der App jetzt am echten Board an. Damit kann die App zum Beispiel das Licht am Board steuern. Bisher hat DartBridge die Befehle nur mitgeschrieben und nichts davon weitergegeben. Es gilt für alle Board-Modelle.
<!-- en: **Same board as source and output: DartBridge now passes everything through 1:1, in both directions.** If, for example, your source is a GRANBOARD 3s and DartBridge also plays a GRANBOARD 3s for the app, the app's commands now reach the real board. This lets the app control the board's lights, for example. Until now DartBridge only logged the commands and passed nothing on. It works for all board models. -->
- Anzeige, API-Simulation, dartcade, Tastatur und Webhook laufen dabei weiter. „Darts gezogen“ und angetippte Würfe gehen wie bisher zusätzlich an die App. Ist das echte Board nicht verbunden, antwortet DartBridge der App selbst.
<!-- en: The display, API simulation, dartcade, keyboard and webhook keep working. “Darts pulled” and throws you tap still go to the app as well. If the real board is not connected, DartBridge answers the app itself. -->
- Solange eine App verbunden ist, bestimmt sie über das Licht am Board, auch wenn „Beleuchtung am Board ausschalten“ an ist.
<!-- en: While an app is connected, it controls the board's lights, even if “Turn off the board's lights” is on. -->
- Abschalten kannst du das unter „Quelle“ mit „Gleiches Board: alles 1:1 durchreichen“. Darunter steht, ob es gerade läuft.
<!-- en: You can turn this off under “Source” with “Same board: pass everything through 1:1”. The line below shows whether it is currently active. -->

## 0.58.3 (30.12.2026)
- **Board-Design: Eine offene Seite zeigt eigene Stile jetzt auch dann sofort an, wenn sie von einem anderen Gerät oder aus [DartDeck](https://github.com/hardy73/dartdeck) kommen und du vorher noch keine hattest.** Bisher erschienen sie erst nach dem Neuladen der Seite.
<!-- en: **Board design: an open page now shows your own styles right away, even if they come from another device or from [DartDeck](https://github.com/hardy73/dartdeck) and you had none before.** Until now they only appeared after reloading the page. -->

## 0.58.2 (30.12.2026)
- **Die Neuigkeiten gibt es jetzt auch ganz auf Englisch.** Bisher mischte die englische Oberfläche dort beide Sprachen. Übersetzt sind alle Einträge ab Version 0.54.0, ältere stehen vollständig auf Deutsch da.
<!-- en: **The list of changes is now fully available in English.** Until now the English interface mixed both languages there. All entries from version 0.54.0 on are translated, older ones appear completely in German. -->
- Links in den Neuigkeiten kannst du jetzt anklicken.
<!-- en: Links in the list of changes can now be clicked. -->

## 0.58.1 (29.12.2026)
- **Board-Design: Die Verbindungen zwischen Zahlen und Ring sitzen jetzt genau auf dem Strich der Ziffer.** Bisher lagen sie vor allem bei 1, 4 und 7 daneben, je nach Schrift auch bei anderen. Das gilt für alle Schriften, auch fett, kursiv und als Umriss, und auch für Dial und Stick.
<!-- en: **Board design: the lines between the numbers and the ring now sit exactly on the stroke of the digit.** Until now they were off, mainly at 1, 4 and 7, and with some fonts at other numbers too. This applies to all fonts, including bold, italic and outline, and also to the Dial and Stick. -->
- Hast du den Stil in Stylus installiert, aktualisiere ihn einmal im Feld 🎨, damit auch Autodarts die neuen Verbindungen zeigt.
<!-- en: If you have installed the style in Stylus, update it once in the 🎨 panel so that Autodarts shows the new lines too. -->

## 0.58.0 (29.12.2026)
- **PC mit Linux: Das Board gibt es jetzt auch für Android-Apps auf demselben Rechner, ganz ohne Bluetooth-Adapter.** Startest du eine Darts-App mit [DartDeck](https://github.com/hardy73/dartdeck), meldet sich DartBridge dort von selbst als passendes Board an. Danach gilt wieder deine normale Einstellung. Dein echter Bluetooth-Adapter bleibt dabei frei.
<!-- en: **PC with Linux: the board is now also available to Android apps on the same computer, with no Bluetooth adapter at all.** When you start a darts app with [DartDeck](https://github.com/hardy73/dartdeck), DartBridge announces itself there as the matching board. Afterwards your normal setting applies again. Your real Bluetooth adapter stays free. -->

## 0.57.3 (26.12.2026)
- **Die Anleitung öffnest du jetzt direkt in der Titelleiste** (Buchsymbol neben System). Der Knopf im System-Menü entfällt dafür.
<!-- en: **You now open the manual right from the title bar** (book icon next to System). The button in the System menu is gone. -->

## 0.57.2 (26.12.2026)
- Board-Designer im eigenen Fenster: Unter den Stilen steht jetzt, wie viele der 12 Plätze für eigene Stile belegt sind.
<!-- en: Board designer in its own window: below the styles you now see how many of the 12 slots for your own styles are in use. -->

## 0.57.1 (26.12.2026)
- **Board-Design: Neuer Knopf „Stil in Stylus aktualisieren“.** Er erscheint nach einer Änderung, wenn du den Stil in diesem Browser schon installiert hast.
<!-- en: **Board design: new button “Update style in Stylus”.** It appears after a change if you have already installed the style in this browser. -->
- **PC-Version: Änderungen live in Autodarts.** Läuft dein Browser auf demselben Rechner wie DartBridge, öffnet sich der Stil so, dass Stylus die „Echtzeitaktualisierung“ anbietet. Einmal anhaken und den Tab offen lassen. DartBridge zeigt an, wenn die Live-Verbindung steht.
<!-- en: **PC version: changes live in Autodarts.** If your browser runs on the same computer as DartBridge, the style opens in a way that lets Stylus offer “Live reload”. Tick it once and keep the tab open. DartBridge shows when the live connection is active. -->

## 0.57.0 (26.12.2026)
- **Eigene Board-Stile speichern:** Bis zu 12 eigene Stile stehen mit Vorschaubild oben im Feld 🎨. Du kannst sie umbenennen, kopieren und löschen. Auch die Vorlagen lassen sich löschen, bis auf Light und Dark, und mit einem Klick alle wiederherstellen.
<!-- en: **Save your own board styles:** up to 12 styles of your own appear with a preview at the top of the 🎨 panel. You can rename, copy and delete them. The templates can be deleted too, except Light and Dark, and all restored with one click. -->
- **Board-Designer im eigenen Fenster:** Der Knopf „Neues Fenster“ öffnet ihn mit großem Board. Änderungen erscheinen gleich auch auf der Hauptseite.
<!-- en: **Board designer in its own window:** the “New window” button opens it with a large board. Changes also appear on the main page right away. -->
- **Dial und Stick: „Stil installieren“ funktioniert jetzt.** Das Gerät hat den Stil für Stylus bisher mit „HTTP 400“ abgelehnt.
<!-- en: **Dial and Stick: “Install style” now works.** Until now the device rejected the style for Stylus with “HTTP 400”. -->

## 0.56.1 (26.12.2026)
- **Board-Design: Jeder Text hat jetzt seine eigene Schrift** mit fett, kursiv und Umriss, zum Aufklappen direkt beim Text. Die Schrift der Zahlen stellst du unter Zahlenring ein, ebenfalls mit fett, kursiv und Umriss.
<!-- en: **Board design: every text now has its own font** with bold, italic and outline, in a section you open right next to the text. You set the font of the numbers under Number ring, also with bold, italic and outline. -->
- **„Stil installieren“ klappt jetzt auch auf langsameren Geräten**, zum Beispiel am Handy. Bisher konnte dort die Meldung „Der Stil konnte nicht gespeichert werden“ erscheinen. Geht doch etwas schief, steht jetzt der Grund dabei.
<!-- en: **“Install style” now also works on slower devices**, for example on a phone. Until now the message “The style could not be saved” could appear there. If something does go wrong, the reason is now shown. -->

## 0.56.0 (26.12.2026)
- **Eigenes Board-Design:** Der Knopf 🎨 am Board hat jetzt neun Vorlagen (Light, Dark, Dark Gold, Ocean, Royal, Neon, Retro, Pink und Lime). Dazu kannst du die Farben der Felder einzeln ändern und den Zahlen eine andere Farbe geben als dem äußeren Ring.
<!-- en: **Your own board design:** the 🎨 button on the board now has nine templates (Light, Dark, Dark Gold, Ocean, Royal, Neon, Retro, Pink and Lime). You can also change the colors of the segments one by one and give the numbers a different color from the outer ring. -->
- **Eigene Texte und Logos auf dem Board:** Beide Plätze im schwarzen Ring zeigen wahlweise Text oder Logo, mit sechs Schriften, fett, kursiv oder als Umriss. Logos importierst du als PNG, JPG, WebP oder SVG und bearbeitest sie in einem kleinen Editor: Hintergrund entfernen, zuschneiden, radieren und drehen.
<!-- en: **Your own texts and logos on the board:** both places in the black ring show either text or a logo, with six fonts, bold, italic or as an outline. You import logos as PNG, JPG, WebP or SVG and edit them in a small editor: remove the background, crop, erase and rotate. -->
- **In Autodarts verwenden:** Dein Design gibt es auch als Stil für die Browser-Erweiterung Stylus. Der Link zur Erweiterung passt zu deinem Browser, und den Stil installierst du mit einem Klick. In Stylus sind alle Werte einstellbar.
<!-- en: **Use it in Autodarts:** your design is also available as a style for the Stylus browser extension. The link to the extension matches your browser, and you install the style with one click. All values can be adjusted in Stylus. -->
- Das Design gilt jetzt für alle Geräte statt nur für einen Browser. Dial und Stick übernehmen die Farben, aber keine Texte, Logos und Schriftarten.
<!-- en: The design now applies to all devices instead of just one browser. The Dial and Stick use the colors, but no texts, logos or fonts. -->
- Die Zahlen auf dem Board in der Weboberfläche haben jetzt in jedem Browser dieselbe Schrift.
<!-- en: The numbers on the board in the web interface now have the same font in every browser. -->

## 0.55.0 (26.12.2026)
- **Dial und Stick: Der Knopf ist jetzt frei belegbar.** Unter System → Knopf-Belegung stellst du ein, was Einfach-, Doppel- und Dreifachklick und Halten auf der Startseite machen, getrennt für Autodarts und Bluetooth-Board. Neu ab Werk: Doppelklick = Autodarts Reset bzw. Miss eintragen, Dreifachklick = Autodarts kalibrieren.
<!-- en: **Dial and Stick: you can now choose what the button does.** Under System → Button functions you set what a single, double and triple click and holding do on the start page, separately for Autodarts and Bluetooth board. New defaults: double click = Autodarts reset or add a miss, triple click = calibrate Autodarts. -->
- **Stick: Halten (0,6 s) meldet auf der Startseite jetzt „Darts gezogen“** bzw. den Spielerwechsel. Das Menü öffnest du wie bisher mit einem kurzen Druck.
<!-- en: **Stick: holding (0.6 s) on the start page now reports “Darts removed”** or the next player. You still open the menu with a short press. -->
- Weitere Aktionen zur Auswahl: Autodarts Start/Stop, Board neu verbinden, IP-Adresse anzeigen, Display aus/an, DartBridge aus/an. Beim Dial kann Drehen die Helligkeit ändern.
<!-- en: More actions to choose from: Autodarts start/stop, reconnect the board, show the IP address, display off/on, DartBridge off/on. On the Dial, turning can change the brightness. -->
- Kalibrieren per Knopf geht nur, wenn keine Darts mehr im Board stecken.
<!-- en: Calibrating with the button only works when there are no darts left in the board. -->
- Weil das Gerät auf einen möglichen zweiten Klick wartet, reagiert der Einfachklick etwa 0,3 Sekunden später. Wer das nicht möchte, stellt Doppel- und Dreifachklick auf „nichts“.
<!-- en: Because the device waits for a possible second click, a single click reacts about 0.3 seconds later. If you don't want that, set double and triple click to “nothing”. -->

## 0.54.12 (25.12.2026)
- **Dial: Beim Drücken siehst du jetzt, wann du loslassen kannst.** Die gewählte Statusanzeige (Ring, Zahlenring, Glow oder Zahlenring + Glow) läuft blau hoch und wird grün, sobald lange genug gedrückt ist. Im Menü läuft ein Ring am Rand hoch.
<!-- en: **Dial: when you press, you now see when you can let go.** The chosen status display (ring, number ring, glow or number ring + glow) fills up in blue and turns green once you have pressed long enough. In the menu, a ring fills up along the edge. -->

## 0.54.11 (25.12.2026)
- Weboberfläche: Bei der Auswahl steht jetzt klar dabei, welche Bluetooth-Boards noch nicht mit einem echten Board getestet sind.
<!-- en: Web interface: the selection now clearly shows which Bluetooth boards have not been tested with a real board yet. -->
- Paket aufgeräumt: interne Notizen und Entwickler-Werkzeuge entfernt.
<!-- en: Package cleaned up: internal notes and developer tools removed. -->

## 0.54.10 (25.12.2026)
- **Weboberfläche: Unter System gibt es jetzt „Anleitung öffnen“** – die komplette Anleitung im Internet, auf Deutsch oder Englisch.
<!-- en: **Web interface: System now has “Open manual”** – the complete manual on the internet, in German or English. -->
- Weboberfläche: fehlende englische Übersetzungen ergänzt.
<!-- en: Web interface: missing English translations added. -->
- Weboberfläche: Hinweis unter System, dass DartBridge ein unabhängiges Projekt ist und die Bedingungen der jeweiligen Apps weiter gelten.
<!-- en: Web interface: note under System that DartBridge is an independent project and that the terms of the respective apps still apply. -->

## 0.54.9 (24.12.2026)
- **Weboberfläche: Die fliegende Schrift ist jetzt auch bei „Glow“ und „Zahlenring + Glow“ zu sehen.** Sie lief dort bisher hinter dem Board.
<!-- en: **Web interface: the flying text is now also visible with “Glow” and “Number ring + glow”.** Until now it ran behind the board there. -->

## 0.54.8 (24.12.2026)
- **Weboberfläche: Die durchfliegende Schrift hat jetzt eine schwarze Kontur** wie auf dem Dial, dazu einen kräftigeren Schatten – auf der Hauptseite und in der Großanzeige.
<!-- en: **Web interface: the text flying through now has a black outline** like on the Dial, plus a stronger shadow – on the main page and in the big view. -->

## 0.54.7 (24.12.2026)
- **Weboberfläche: Treffer-Animationen kommen jetzt immer** – auch wenn die Live-Verbindung gerade fehlt, zum Beispiel nach einem Neustart des Dials oder wenn die Oberfläche in mehreren Fenstern offen ist. Bisher erschien der Treffer dann ohne Animation.
<!-- en: **Web interface: hit animations now always appear** – even if the live connection is missing, for example after a restart of the Dial or when the interface is open in several windows. Until now the hit appeared without an animation in that case. -->
- Weboberfläche: Nach einem Neustart des Geräts verbindet sich eine offene Seite sofort neu.
<!-- en: Web interface: after a restart of the device, an open page reconnects right away. -->
- Stick/Dial: drei statt zwei gleichzeitig offene Oberflächen mit Live-Verbindung.
<!-- en: Stick/Dial: three instead of two interfaces with a live connection can be open at the same time. -->

## 0.54.6 (24.12.2026)
- **Mac: Das nachgebildete Bluetooth-Board startet jetzt** (Fehler „Characteristics with cached values must be read-only“).
<!-- en: **Mac: the simulated Bluetooth board now starts** (error “Characteristics with cached values must be read-only”). -->
- Mac: „App verbunden“ wird angezeigt, und die Kennung des Boards wird beim Verbinden gesendet.
<!-- en: Mac: “App connected” is shown, and the identifier of the board is sent when connecting. -->
- Mac: Ist Bluetooth ausgeschaltet oder nicht erlaubt, steht das mit Lösung im Status. Sobald es bereit ist, startet DartBridge das Board von selbst.
<!-- en: Mac: if Bluetooth is switched off or not allowed, the status says so and gives the solution. As soon as it is ready, DartBridge starts the board by itself. -->
- Lizenz und Copyright: Rechteinhaber ist Dirk Hartmann.
<!-- en: License and copyright: the rights holder is Dirk Hartmann. -->

## 0.54.5 (23.12.2026)
- **DartBridge hat jetzt eine Lizenz:** kostenlos nutzbar, auch in Vereinen, Kneipen und Firmen; Weitergabe und Änderung sind nicht erlaubt. Sie steht mit den Lizenzen aller verwendeten Bibliotheken unter *System → Lizenzen*.
<!-- en: **DartBridge now has a license:** free to use, also in clubs, pubs and companies; redistribution and modification are not allowed. You find it together with the licenses of all libraries used under *System → Licenses*. -->
- **Stick/Dial: neue Schrift** für Zahlen und Titel auf dem Display (Space Grotesk, wie im DartBridge-Schriftzug).
<!-- en: **Stick/Dial: new font** for numbers and titles on the display (Space Grotesk, as in the DartBridge lettering). -->
- Für die LGPL-Bibliotheken der Firmware liegen Quelltexte und Objektdateien im Update-Repository (Ordner `lgpl`).
<!-- en: Source code and object files for the LGPL libraries of the firmware are in the update repository (folder `lgpl`). -->
- Das PC-Paket enthält den Quelltext der Firmware nicht mehr.
<!-- en: The PC package no longer contains the source code of the firmware. -->

## 0.54.4 (23.12.2026)
- **Die Board-Fotos sind entfernt**, weil DartBridge öffentlich verteilt wird und nicht für alle Fotos die Rechte vorliegen. Überall ist jetzt das gezeichnete DartBridge-Board zu sehen – in der Weboberfläche, auf Stick und Dial. Die Auswahl „Original/DartBridge“ entfällt. Alle Board-Modelle funktionieren wie bisher.
<!-- en: **The board photos have been removed**, because DartBridge is distributed publicly and the rights are not available for all photos. The drawn DartBridge board now appears everywhere – in the web interface, on the Stick and on the Dial. The “Original/DartBridge” choice is gone. All board models work as before. -->

## 0.54.3 (23.12.2026)
- **Bluetooth-Board, „Darts ziehen nach dem 3. Dart automatisch“: Die Miss-Meldung vom Board wird dabei ignoriert.** Der Sensor schlägt oft beim Ziehen der Darts an, das zählte dann als Wurf der nächsten Aufnahme. Der Hinweis dazu steht in der Weboberfläche (ersetzt den aus 0.54.2). „Miss“ in der Weboberfläche zählt weiterhin.
<!-- en: **Bluetooth board, “Remove darts automatically after the 3rd dart”: the miss message from the board is ignored during this.** The sensor often triggers when you pull the darts, which then counted as a throw of the next turn. The note about this is in the web interface (replaces the one from 0.54.2). “Miss” in the web interface still counts. -->

## 0.54.2 (23.12.2026)
- **Bluetooth-Board, „Darts ziehen nach dem 3. Dart automatisch“:** Hinweis in der Weboberfläche, dass der Miss-Sensor am Board ausgeschaltet sein muss – sonst zählt das Ziehen der Darts oft als Miss für die nächste Aufnahme.
<!-- en: **Bluetooth board, “Remove darts automatically after the 3rd dart”:** note in the web interface that the miss sensor on the board must be switched off – otherwise pulling the darts often counts as a miss for the next turn. -->
- Windows: neues Icon auch bei Setup und Verknüpfungen.
<!-- en: Windows: new icon for the setup and shortcuts as well. -->
- Linux: Auf Fedora wird Python 3.14 verwendet (mit 3.15 laufen die Bluetooth-Pakete noch nicht); Installationsskript auch auf Englisch.
<!-- en: Linux: Python 3.14 is used on Fedora (the Bluetooth packages do not run with 3.15 yet); the install script is now also in English. -->

## 0.54.1 (23.12.2026)
- **Die Pi-Version heißt jetzt „PC“** (Linux, Windows, Raspberry Pi) – auch im Update-Kanal (Ordner `pc/`). Installationen bis 0.54.0 auf Pi/PC finden diese Version nicht von selbst: einmal die ZIP unter *System → Update* einspielen oder neu installieren. Stick und Dial sind nicht betroffen.
<!-- en: **The Pi version is now called “PC”** (Linux, Windows, Raspberry Pi) – also in the update channel (folder `pc/`). Installations up to 0.54.0 on Pi/PC do not find this version by themselves: install the ZIP once under *System → Update* or reinstall. The Stick and Dial are not affected. -->
- `install-linux.sh` erkennt auch Fedora, Arch/Manjaro und openSUSE.
<!-- en: `install-linux.sh` also recognizes Fedora, Arch/Manjaro and openSUSE. -->

## 0.54.0 (23.12.2026)
- **Update-Kanäle Stable und Beta:** Im Update-Fenster wählt man den Kanal aus. Stable (Standard) bekommt nur freigegebene Versionen, Beta neue Versionen zum Testen. Gilt auch für die automatischen Updates auf Pi/PC.
<!-- en: **Update channels Stable and Beta:** you choose the channel in the update window. Stable (default) only gets released versions, Beta gets new versions for testing. This also applies to automatic updates on Pi/PC. -->

## 0.53.5 (23.12.2026)
- **Stick/Dial: Treffer vom Bluetooth-Board kommen wieder an.** Das Ausschalten der Beleuchtung (seit 0.53.3) hat den Empfang der Treffer abgeschaltet.
- **„Board suchen“ vergisst das bisherige Bluetooth-Board sofort** und sucht neu. Wird genau ein Board gefunden, übernimmt DartBridge es; bei mehreren wählt man es aus.
- Stick/Dial: Ein laufender Verbindungsversuch (bis 20 Sekunden) wird dabei gleich abgebrochen – auch beim Wechsel des Boards.

## 0.53.4 (23.12.2026)
- **Weboberfläche: Die aktuelle Aufnahme bleibt immer richtig.** Die Seite vergleicht sie alle 2 Sekunden mit DartBridge. Fehlt eine Live-Nachricht, holt sie den Stand nach und verbindet sich neu (Hinweis im Live-Log).
- **Bluetooth-Board mit dartcade/API-Simulation:** Darts, die vor dem Einschalten des Ausgangs geworfen wurden, zählen nicht mehr mit – sonst war die erste Aufnahme verschoben.
- Im Log steht jetzt, wann die Aufnahme automatisch beendet wurde und wann dartcade sie zurückgesetzt hat.
- Stick/Dial: Der Wurf-Verlauf merkt sich die letzten 60 Ereignisse (vorher 4).

## 0.53.3 (22.12.2026)
- **GranBoard: Die Beleuchtung am Board (Regenbogen) wird nach dem Verbinden ausgeschaltet.** Abschaltbar unter „Quelle“ mit „Beleuchtung am Board ausschalten“.

## 0.53.2 (22.12.2026)
- **Stick/Dial: Bluetooth-Board wird wieder verbunden, wenn man es in der Weboberfläche ausgewählt hat.** Die Art der Bluetooth-Adresse wurde dabei nicht mitgespeichert; manche Boards waren dann „nicht erreichbar“, obwohl die Suche sie fand. Schon falsch gespeicherte Boards korrigiert die nächste Suche von selbst.

## 0.53.1 (22.12.2026)
- **dartcade mit Autodarts: „Darts ziehen“ hängt nicht mehr.** dartcade schickt bei „Next player“ ein Reset an das Board. DartBridge gab es an Autodarts weiter, während die Darts noch steckten – danach blieb Autodarts beim Ziehen hängen. Jetzt vergisst DartBridge nur die Aufnahme, und Autodarts läuft normal weiter. Hängt Autodarts schon länger als 8 Sekunden in „Darts ziehen“, wird es weiterhin zurückgesetzt.
- dartcade: Im Log steht jetzt, warum eine Verbindung getrennt wurde.

## 0.53.0 (22.12.2026)
- **Bluetooth-Board als Quelle:** Ist die API-Simulation oder dartcade eingeschaltet, zählt DartBridge wieder die ganze Aufnahme (drei Darts, Summe).
- **Neu: Darts ziehen nach dem 3. Dart automatisch** – ein- und ausschaltbar, Wartezeit einstellbar (Standard 3 Sekunden). Gilt nur für API-Simulation und dartcade, nicht für Handy-Apps.
- Knopf **Darts gezogen** jetzt auch beim Bluetooth-Board als Quelle; er wirkt wie der Knopf am Board.
- **Dial:** kurz drücken = Darts gezogen, länger drücken öffnet das Menü. Drehen öffnet das Menü nicht mehr.
- „Darts gezogen“ bei Autodarts als Quelle: Würfe, die noch im Board stecken, werden nicht noch einmal gesendet.
- Hinweis bei der API-Simulation: Sie funktioniert nicht mit dem originalen autodarts.io.

## 0.52.1 (22.12.2026)
- Weboberfläche aufgeräumt: Die Karten „Passende Web-App“ (Arcade Darts, dartcade) erscheinen nur noch, wenn der jeweilige Ausgang eingeschaltet ist. Kleinerer Abstand zu „Einstellungen“.

## 0.52.0 (22.12.2026)
- **Neuer Ausgang „dartcade“** (Pi/PC, Stick, Dial): DartBridge meldet sich direkt als Board bei dartcade an – ohne die dartcade-bridge als zusätzliches Programm und mit jeder Quelle, z. B. einem Bluetooth-Board. Einschalten, Kopplungscode in dartcade unter Settings → Boards eingeben, fertig. Mit Link zu play.dartca.de.
- „Autodarts-API-Simulation“ heißt jetzt „API-Simulation (Autodarts kompatibel)“ und steht direkt unter dem Bluetooth-Board. Neu dort: Link zu Arcade Darts samt der Adresse, die man in dessen Settings einträgt.
- Bei beiden Web-Apps steht, mit welchen Browsern sie funktionieren.
- API-Simulation: Bull und Zusatzabfragen (`/api/version`, `/api/config`) wie beim echten Autodarts-Client.

## 0.51.0 (21.12.2026)
- **Neuer Ausgang „Autodarts-API-Simulation“** (Pi/PC, Stick, Dial): DartBridge gibt sich als Autodarts-Rechner aus – mit derselben lokalen API wie der Autodarts-Client (`/api/state`, WebSocket `/api/events`, `/api/start|stop|reset`). So bekommen eigene Software, Arcade Darts & Co. die Würfe jeder Quelle, z. B. eines Bluetooth-Boards. Standard-Port 3180; ist er belegt, nimmt DartBridge den nächsten freien. Ein fester Port lässt sich in den Einstellungen eintragen.
- DartBridge findet die eigene Simulation nicht als Autodarts und lehnt sie als Quelle ab.

## 0.50.4 (21.12.2026)
- Sprachauswahl als Auswahlfeld (🌐 Deutsch / English) statt Umschaltknopf – in der Titelleiste, auf der WLAN-Einrichtungsseite und der Notfall-Update-Seite.

## 0.50.3 (20.12.2026)
- Stick: heißt jetzt überall „stick“ – auch im Update-Kanal (übergangsweise zusätzlich unter dem alten Namen „wave“, damit Sticks mit 0.50.2 dieses Update finden) und als Gerätekennung.
- Der alte LILYGO T-Dongle-S3 ist komplett entfernt (Firmware-Code, Weboberfläche, Notfall-Seite).

## 0.50.2 (20.12.2026)
- Stick: interne Kennung jetzt auch „-stick“ (bisher „-wave“). Update bitte von 0.50.1 aus einspielen – ältere Oberflächen würden die neue Firmware als „für ein anderes Gerät“ ablehnen.

## 0.50.1 (20.12.2026)
- Stick: Protokoll, Titelleiste, System-Infos, Display und Notfall-Seite zeigen die Version jetzt als „…-stick“ statt „…-wave“. Intern bleibt die Kennung „-wave“, damit ältere Oberflächen das Update weiterhin als passend erkennen.

## 0.50.0 (20.12.2026)
- **English / Englisch:** Die komplette Weboberfläche gibt es jetzt auch auf Englisch – mit Umschalter (🌐 DE/EN) oben rechts in der Titelleiste. Die Sprache wird automatisch aus dem Browser erkannt (Deutsch bei deutscher Browsersprache, sonst Englisch); eine Umschaltung merkt sich der Browser. Auch die Meldungen im Live-Log, die WLAN-Einrichtungsseite, die Notfall-Update-Seite und die Suchseite sind übersetzt.
- **Displays von Stick und Dial** zeigen ihre Texte ebenfalls in der gewählten Sprache. Die Gerätesprache wird beim ersten Besuch der Weboberfläche aus dem Browser übernommen und mit dem Umschalter geändert.
- Die Änderungsliste im Update-Fenster bleibt deutsch.
- Notfall-Update-Seite: zeigt für den Stick die richtigen Dateinamen (dartbridge-stick-*.bin).

## 0.49.3 (19.12.2026)
- **Stick/Dial – Seite „WLAN ändern“:** neuer Knopf „Abbrechen – zurück zur Oberfläche“, wenn man doch nichts ändern will. Nach dem Speichern wartet die Seite den Neustart ab und springt dann von selbst zurück zur Oberfläche – bei geändertem Gerätenamen gleich unter der neuen Adresse (http://<name>.local).

## 0.49.2 (19.12.2026)
- **Stick/Dial – Gerätename wird wieder übernommen:** Der eingestellte Name ging beim Verbinden mit dem WLAN verloren (der Router sah „esp32s3-…“), weil der esp32-Core ihn nur vor dem Einschalten des WLANs annimmt. Jetzt wird er richtig gesetzt. Groß-/Sonderzeichen werden dabei vereinheitlicht (Kleinbuchstaben, Ziffern, Bindestrich).
- **WLAN ändern: Passwort bleibt erhalten.** Wer nur den Gerätenamen ändert und das Passwortfeld leer lässt, behält das bisherige Passwort (beim selben WLAN). Die Seite zeigt jetzt den aktuellen Gerätenamen und wählt das bisherige WLAN vor.

## 0.49.1 (19.12.2026)
- **Stick: USB-Stecker jetzt standardmäßig links.** Das Display ist ab Werk um 180° gedreht. Wer unter „System → Display drehen“ schon „gedreht“ eingestellt hatte, behält das. Der Schalter heißt jetzt „Display drehen – USB-Stecker rechts statt links“.
- Gehäuse Waveshare-Stick: DartBridge-Logo als Mehrfarb-Einlage im Deckel, in zwei Fassungen (einzeilig, oder zweizeilig „Dart / Bridge“ mit größerer Bildmarke), gelesen mit dem USB-Stecker links.

## 0.49.0 (19.12.2026)
- **Der Stick ist jetzt der Waveshare ESP32-S3-LCD-1.47.** Die Firmware für den LILYGO T-Dongle-S3 (ohne PSRAM) entfällt – mit PSRAM läuft DartBridge deutlich stabiler. Vorhandene T-Dongles laufen mit ihrer Version weiter, finden aber online kein Update mehr (und bekommen so nie eine falsche Firmware).
- Die Dateien des Sticks liegen jetzt in `esp32/firmware-stick` und heißen `dartbridge-stick-*.bin` (bisher `firmware-wave` / `dartbridge-wave-*.bin`). Bauen: `esp32/build.sh` (bisher `build.sh wave`).
- Online-Updates laufen für vorhandene Sticks ohne Änderung weiter. Beim Update über Dateien erkennt die Weboberfläche beide Namen.

## 0.48.5 (19.12.2026)
- **Browser-Tab zeigte noch das alte Symbol** – Browser speichern Tab-Symbole lange zwischen. Die Symbole haben jetzt eine neue Adresse, damit der Browser das neue Logo lädt.

## 0.48.4 (19.12.2026)
- **Titelleiste:** Schriftzug steht jetzt in jedem Browser mittig zum Logo (in Safari saß er zu hoch bzw. zu tief), Abstand zwischen Logo und Schriftzug etwas größer.

## 0.48.3 (19.12.2026)
- **Gezeichnetes Board: Aufdruck in der Logo-Schrift** – „DARTBRIDGE“, „LIGHT“ und „DARK“ stehen jetzt in Space Grotesk. Die Schrift steckt nur mit diesen Buchstaben in der Seite (1,9 KB, kein Internet, keine zusätzliche Anfrage – auch auf dem Stick). Die Zahlen und die Displays von Dial und Waveshare bleiben unverändert.

## 0.48.2 (19.12.2026)
- **Weboberfläche: Punkt neben dem Logo entfernt** – das Logo zeigt jetzt selbst, ob die Seite mit DartBridge verbunden ist: grün = verbunden, rot = Verbindung getrennt, grau = verbindet gerade. Abstand zwischen Logo und Schriftzug enger (wie im Logo-Entwurf).

## 0.48.1 (19.12.2026)
- **Schriftzug „DartBridge“ in der Logo-Schrift** (Space Grotesk SemiBold) in der Titelleiste – als Vektorgrafik eingebettet, braucht also keine Schriftdatei und kein Internet. Zusätzlich liegt er als `static/wordmark.svg` bei. Space Grotesk steht unter der SIL Open Font License 1.1.

## 0.48.0 (19.12.2026)
- **Neues Logo** – das Monogramm „D“: Balken und Bogen, die Lücke dazwischen ist die Brücke, in der Mitte das Bull. In der Titelleiste der Weboberfläche, als Browser-Symbol (Tab, auch als SVG) und als App-Icon auf dem Handy-Startbildschirm. Stick, Dial und Waveshare zeigen es beim Start.

## 0.47.11 (18.12.2026)
- **Pulsieren: Glow wieder wie in 0.47.9** – in 0.47.10 war versehentlich auch die Kurve des Glows geändert worden. Ring und Zahlenring behalten ihre neue Kurve (lange gedämpft, kurz hell).

## 0.47.10 (18.12.2026)
- **Pulsieren einheitlich** – Ring und Zahlenring wirkten „lange an, kurz aus“, der Glow dagegen „lange gedämpft, kurz ganz hell“. Jetzt pulsieren alle wie der Glow: lange gedämpft, kurz ganz hell – gleichzeitig. Weboberfläche, Dial und Waveshare (dort auch der Rand-Ring bzw. die Leiste).

## 0.47.9 (18.12.2026)
- **Weboberfläche: Radar am Ring gleichmäßig** – der Ring wird beim Radar jetzt wie der Zahlenring aus 72 Stücken gezeichnet (vorher ein gedrehter Farbverlauf, der in manchen Browsern in ungleiche Abschnitte zerfiel).
- **Pulsieren: Zahlenring und Glow gleichzeitig** – die Zahlen wirkten früher hell und später dunkel als der Glow. Beide folgen jetzt angepassten Kurven und wirken gleichzeitig hell und dunkel (Weboberfläche, Dial, Waveshare).

## 0.47.8 (18.12.2026)
- **Weboberfläche: Radar läuft auch über den Ring um die Zahlen** – der Außenring des Zahlenrings ist jetzt aus 72 Stücken gezeichnet und leuchtet mit dem Strahl mit (auf Dial/Waveshare war das schon so).
- **Pulsieren erreicht die volle Helligkeit** – im hellsten Moment so hell wie beim Blinken und bleibt dort etwa ein Drittel der Zeit (vorher nur ein kurzer Augenblick). Weboberfläche, Dial und Waveshare.

## 0.47.7 (18.12.2026)
- **Weboberfläche: Radar am Zahlenring repariert** – seit 0.47.4 blinkte beim Radar der äußere Kreis und der Schein des Zahlenrings zusätzlich im Blink-Takt, während die Zahlen rotierten. Beim Radar bleibt jetzt alles ruhig an, nur der Strahl läuft (Zahlen und Glow im selben Takt).

## 0.47.6 (18.12.2026)
- **Zahlenring leuchtet wieder aus der Ringfarbe auf** (Änderung aus 0.47.5 zurückgenommen): in der „aus“-Phase stehen die Zahlen in der normalen Ringfarbe. Damit Zahlen und Glow trotzdem im selben Takt wirken, pulsiert jetzt auch der Schein um die Zahlen mit (Weboberfläche). Dial/Waveshare: beim Pulsieren blendet die Statusfarbe weich über die Ringfarbe statt die Zahlen abzudunkeln.

## 0.47.5 (18.12.2026)
- **Zahlenring + Glow wirkten gegenläufig** – in der „aus“-Phase wechselten die Zahlen auf die helle Ringfarbe (weiß), während der Glow dunkel wurde. Jetzt werden die Zahlen in der „aus“-Phase abgedunkelt (gedämpfte Statusfarbe) – Glow und Zahlen werden gleichzeitig hell und dunkel. Gilt für Weboberfläche, Dial und Waveshare.

## 0.47.4 (18.12.2026)
- **Weboberfläche: Blinken und Pulsieren laufen synchron** – Ring/Glow und Zahlenring wechseln jetzt über einen gemeinsamen Takt gleichzeitig (vorher startete jede Animation für sich und lief versetzt).

## 0.47.3 (18.12.2026)
- **Weboberfläche: Radar bei „Zahlenring + Glow“ läuft synchron** – Glow (bzw. Ring) und Zahlenring folgen jetzt demselben Takt; vorher liefen die beiden Strahlen versetzt. (Dial und Waveshare liefen schon synchron.)

## 0.47.2 (18.12.2026)
- **Weboberfläche:** Ring und Glow auf der normalen Seite waren in manchen Browsern (z. B. Safari) eiförmig statt rund. Das Board ist jetzt selbst quadratisch und der Rand ringsum gleich breit – so bleibt alles in jedem Browser kreisrund.

## 0.47.1 (18.12.2026)
- **Weboberfläche: Statusanzeige auch auf der normalen Seite** – das Board in der Mitte zeigt den Status jetzt genauso wie die Großanzeige (Ring, Glow, Zahlenring, Blinkart). Die Einstellungen sind für beide Ansichten dieselben und lassen sich in beiden ändern: 🎨 auf der normalen Seite, ⚙ in der Großanzeige. Ring und Glow wachsen mit der Board-Größe mit, damit beide Ansichten gleich aussehen.

## 0.47.0 (18.12.2026)
- **Neu: Blinkart der Statusanzeige wählbar** – Blinken (wie bisher), **Pulsieren** (weich auf und ab) oder **Radar** (ein Lichtstrahl läuft im Uhrzeigersinn herum, mit Nachleuchten). Gilt für Ring, Glow und Zahlenring:
  - **Großanzeige:** ⚙ → Blinken.
  - **Dial und Waveshare:** System → Blinken. Auf dem Waveshare läuft der Radar-Punkt an der Leiste von oben nach unten.
  - Die Status-LED blinkt weiterhin wie gewohnt.

## 0.46.0 (18.12.2026)
- **Neu: Glow als Statusanzeige** – die Statusfarbe leuchtet wie eine indirekte Beleuchtung hinter dem Board und läuft nach außen weich aus (blinkt wie der Ring). Wählbar allein oder zusammen mit dem Zahlenring („Zahlenring + Glow“):
  - **Großanzeige** (⚙ → Statusanzeige); „Stärke“ regelt die Größe des Lichts.
  - **Dial und Waveshare** (System → Statusanzeige); das Board wird dafür etwas kleiner gezeichnet. Glow funktioniert auch mit den Original-Fotos der Bluetooth-Boards.

## 0.45.10 (17.12.2026)
- **Weboberfläche:** Das Design-Fenster (🎨) des Boards klappt nach rechts auf, sodass das Board frei bleibt. Auf schmalen Bildschirmen ohne Platz daneben öffnet es wie bisher über dem Board.

## 0.45.9 (17.12.2026)
- **Dial: Board größer, wenn der Zahlenring die Statusanzeige ist** – ohne Rand-Ring füllt das gezeichnete DartBridge-Board jetzt das ganze runde Display (Radius 119 statt 107 Pixel).
- **Weboberfläche:** Das gezeichnete Board nutzt den Platz bis knapp an den Rand (etwa 2 % größer).

## 0.45.8 (17.12.2026)
- **Board-Assistent: Felder von einem bekannten Board übernehmen** – passen die 15 angelernten Felder zu einem vorhandenen Profil (z. B. GRANBOARD), übernimmt ein Knopf die restlichen Felder samt Knopf-Code von dort. Bisher hieß es nur „kein Muster“: GranBoard-Codes folgen der Verkabelung im Board, nicht einer Rechenformel.
- **Profi-Mitschnitt:** Die nachgereichte Kennung beendet die Erkennung der Start-Befehle nicht mehr vorzeitig.

## 0.45.7 (17.12.2026)
- **Profi-Mitschnitt: Würfe kamen doppelt in der App an** – nachdem DartBridge die abgerissene Verbindung zum Board neu aufgebaut hatte, meldete Bluetooth jede Nachricht zusätzlich noch an die alte Verbindung. Jetzt zählt nur die aktuelle, und die alte wird sauber abgemeldet.

## 0.45.6 (17.12.2026)
- **Board-Assistent: Kennung** – schickt das Board beim Abonnieren keine Kennung, meldet DartBridge sich einmal ab und wieder an. Kommt immer noch keine, nimmt der Assistent die Kennung des Board-Modells, als das die Quelle dieses Board schon erkannt hat (z. B. GRANBOARD 132 → `GB8;102`). Im Live-Log steht, woher die Kennung stammt – oder dass keine kam.

## 0.45.5 (17.12.2026)
- **Board-Assistent: Quelle verbindet sich nicht mehr im Hintergrund** – nach der Suche hat sich die eingestellte Quelle (z. B. dasselbe GRANBOARD) wieder mit dem Board verbunden. Danach schickte das Board dem Assistenten keine Kennung mehr (falsche Board-Größe in der App). Jetzt ruht die Quelle, solange der Assistent offen ist, und startet beim Schließen wieder (spätestens nach 10 Minuten).
- **Board-Assistent:** Bekommt er die Kennung trotzdem nicht, übernimmt er die, die die Quelle zuletzt von genau diesem Board bekommen hat.
- **Profi-Mitschnitt:** Das echte Board erscheint im Live-Log nicht mehr als „Funkverbindung von GRANBOARD“ (es ist keine App).

## 0.45.4 (17.12.2026)
- **Profi-Mitschnitt: Kennung für die App** – verbindet sich die App, abonniert DartBridge die Kanäle des echten Boards neu, damit es seine Kennung (GRANBOARD 132: `GB8;102`) frisch schickt; schickt es nichts, reicht DartBridge die gemerkte Kennung nach. So erkennt die App die Board-Größe auch nach einem Neuverbinden.
- **Profi-Mitschnitt: Board-Verbindung bricht ab** – DartBridge verbindet sich jetzt selbst neu (bis zu 10 Versuche) und meldet das im Mitschnitt.

## 0.45.3 (17.12.2026)
- **Board-Assistent: Kennung des Boards ging verloren** – z. B. beim GRANBOARD 132 (`GB8;102`), an der die App die Board-Größe erkennt. Weil DartBridge vor dem Abonnieren erst alle lesbaren Kanäle ausliest, kam die Kennung zu spät und wurde als „Nachricht ohne Wurf“ abgelegt. Folge: Im Profi-Mitschnitt bekam die App keine Kennung (falsche Board-Größe in GranDarts), und gespeicherte Profile hatten keine. Jetzt misst DartBridge die Kennung ab dem Abonnieren selbst und gibt sie der App beim Verbinden weiter.
- **Board-Assistent:** Knopf heißt jetzt „Profi-Mitschnitt (optional)“ statt „Vorher: Profi-Mitschnitt“.

## 0.45.2 (17.12.2026)
- **Weboberfläche:** „Board einlernen“ heißt jetzt „Board anlernen“.

## 0.45.1 (17.12.2026)
- **Weboberfläche:** Abstand zwischen „Board suchen“ und „Neues Board anlernen“, wenn die Knöpfe untereinander stehen.

## 0.45.0 (17.12.2026)
- **Neu: Profi-Mitschnitt im Board-Assistenten (Pi/PC)** – für Boards, die nur mit ihrer eigenen App funktionieren. Nach dem Verbinden auf *🔬 Profi-Mitschnitt* tippen: DartBridge gibt sich als das Board aus, die App verbindet sich mit DartBridge, und DartBridge reicht alles zwischen App und echtem Board weiter. Der Dialog läuft live mit.
  - DartBridge merkt sich, was das Board auf Befehle der App antwortet (Anmeldung) und welche Befehle die App beim Verbinden schickt.
  - Als **Ausgang** beantwortet DartBridge die Befehle der App dann selbst wie das echte Board; als **Quelle** schickt DartBridge dem Board die Start-Befehle wie die App.
  - Antwortet das Board jedes Mal anders, weist der Assistent auf eine vermutlich verschlüsselte Anmeldung hin.
  - Während des Mitschnitts ruht das normale Bluetooth-Board und startet danach wieder.

## 0.44.1 (17.12.2026)
- **Board teilen jetzt ohne GitHub-Konto:** *Profil teilen* im Board-Assistenten schickt das Profil direkt über den DartBridge-Teilen-Dienst. Antwortet der Dienst nicht, geht es wie bisher über einen vorausgefüllten GitHub-Beitrag.

## 0.44.0 (16.12.2026)
- **Neu: Angelernte Boards mit der Community teilen** – nach dem Speichern im Board-Assistenten auf *Profil teilen* tippen (Hersteller, App und Kommentar optional). Das Profil landet im öffentlichen Repo **hardy73/dartbridge-boards**, wird automatisch geprüft und kommt nach der Freigabe mit einem Update für alle. Geteilt werden nur die Board-Daten – keine Adressen oder WLAN-Daten.

## 0.43.0 (16.12.2026)
- **Neu: Board-Assistent (Pi/PC)** – unbekannte Bluetooth-Dartboards direkt in der Weboberfläche anlernen: *Quelle → Bluetooth-Board → ✨ Neues Board anlernen*. DartBridge sucht alle Bluetooth-Geräte, verbindet sich, merkt sich Kennung und Ruhe-Nachrichten und fragt dann die Felder ab.
  - **Schnell:** 15 Felder drücken – DartBridge erkennt das Muster (auch mit Prüfsumme) und bestätigt es mit drei Stichproben. Passt kein Muster, werden die restlichen Felder einzeln abgefragt.
  - **Alle Felder:** 82 Felder einzeln.
  - Erkennt, wenn die Codes zu einem schon bekannten Board passen. Danach Testmodus (Feld leuchtet auf) und Speichern als Profil – direkt nutzbar als Quelle oder als Ausgang für die Apps.
  - Auf den Sticks folgt der Assistent später; dort ist der Knopf noch ausgeblendet.

## 0.42.9 (16.12.2026)
- **Stick (T-Dongle-S3): Logo in der Titelleiste fehlte manchmal** – der Stick ohne PSRAM liefert beim Seitenaufbau nur eine Datei gleichzeitig aus und meldete das Logo als „ausgelastet“; der erneute Versuch griff nicht, weil die Seite da noch nicht fertig geladen war. Das Logo (2,6 KB) steckt jetzt direkt in der Seite und braucht keine eigene Anfrage mehr.

## 0.42.8 (16.12.2026)
- **Weboberfläche:** Der Name des Bluetooth-Boards über dem Board (mittlerer Bereich) entfällt.

## 0.42.7 (16.12.2026)
- **Weboberfläche:** „Debug-Bericht öffnen“ wird beim Darüberfahren mit der Maus heller.

## 0.42.6 (16.12.2026)
- **Weboberfläche (Dial/Waveshare):** Auswahlfelder „Board auf dem Display“ und „Statusanzeige“ unter *System* schmaler – die Beschriftung passt in eine Zeile.
- **Weboberfläche (Waveshare):** Hinweis bei „Display drehen“ korrigiert – ohne Drehen sitzt der USB-Stecker rechts, gedreht links.

## 0.42.5 (16.12.2026)
- **Weboberfläche:** Link „Debug-Bericht öffnen“ (System) nicht mehr blau und unterstrichen, sondern fett in der normalen Textfarbe.

## 0.42.4 (16.12.2026)
- **Dial/Waveshare:** Auswahl *System → Board auf dem Display* zeigt nur noch „Original“ bzw. „DartBridge“.

## 0.42.3 (16.12.2026)
- **Weboberfläche:** Der Autodarts-Status zeigte seit 0.41.0 nur noch „h“ (bzw. einen einzelnen Buchstaben) – eine neue Funktion hatte versehentlich denselben Namen wie die Statusanzeige. Behoben.
- **Weboberfläche:** Hinweistext unter „Bluetooth-Board anzeigen als“ im 🎨-Menü entfernt.

## 0.42.2 (16.12.2026)
- **Weboberfläche:** „Bluetooth-Board anzeigen als“ heißt jetzt **Original** (Foto des Boards) oder **DartBridge** (das gezeichnete DartBridge-Board) – ebenso bei Dial und Waveshare unter *System → Board auf dem Display*.

## 0.42.1 (16.12.2026)
- **Gezeichnetes Board:** Aufdruck jetzt entlang des Kreises gebogen, durchgehend im Uhrzeigersinn. Die Designs heißen jetzt **Light** (hell) und **Dark** (dunkel) – auf dem Board steht zwischen den DARTBRIDGE-Schriftzügen „LIGHT“ bzw. „DARK“.

## 0.42.0 (16.12.2026)
- **Weboberfläche: DartBridge-Aufdruck auf dem gezeichneten Board** – wie bei einem echten Board steht „DARTBRIDGE“ fünfmal im schwarzen Ring zwischen Doppelring und Zahlen, dazwischen ein kleines Zielscheiben-Zeichen (Standard) bzw. „NOIR“ (Noir); unten aufrecht lesbar.

## 0.41.0 (16.12.2026)
- **Zahlenring als Statusanzeige:** statt des Rings um das Board kann der Zahlenring in der Statusfarbe leuchten (grün = bereit, gelb = Darts ziehen, blau blinkt = Quelle verbindet …; beim Blinken wechselt er zur normalen Ringfarbe). Weboberfläche: Großanzeige → ⚙ → „Statusanzeige: Ring um das Board / Zahlenring / aus“. Dial und Waveshare: *System → Statusanzeige* (gilt, wenn das gezeichnete Board zu sehen ist; der Rand-Ring bzw. die Leiste entfällt dann).
- **Bluetooth-Board als Foto oder gezeichnet:** In der Weboberfläche über 🎨 am Board („Bluetooth-Board anzeigen als: Foto / gezeichnet“, je Browser), auf Dial und Waveshare unter *System → Board auf dem Display*.

## 0.40.1 (16.12.2026)
- **Gezeichnetes Board (Weboberfläche, Dial, Waveshare):** Zahlenring näher am Rand, Zahlen dichter am Ring und etwas fetter; jede Ziffer hängt mit einem eigenen, schmaleren Steg am Ring (bei zweistelligen Zahlen also zwei Stege).

## 0.40.0 (16.12.2026)
- **Dial und Waveshare: neues gezeichnetes Board** – gleiches Design wie in der Weboberfläche (echte Maße, dünne Drähte, Zahlenring mit Außenring und Stegen, Zahlen gedreht wie beim echten Ring). Zu sehen, wenn das Ausgangsboard kein Foto hat (z. B. Ausgang aus).
- **Design überall gleich:** Standard (hell) ist voreingestellt. Wird in der Weboberfläche von Dial bzw. Waveshare über 🎨/⚙ „Noir“ oder eine Ringfarbe gewählt, übernimmt auch das Display des Geräts die Auswahl.

## 0.39.1 (16.12.2026)
- **Weboberfläche:** Zahlen im Zahlenring des gezeichneten Boards etwas kleiner.

## 0.39.0 (16.12.2026)
- **Weboberfläche: schöneres gezeichnetes Board** – echte Steeldart-Maße, dünne Drähte (Spinne) und ein Zahlenring im Stil eines OnePiece-Rings: dünner Außenring, die Zahlen hängen mit kleinen Stegen daran, oben/seitlich nach außen gerichtet, unten aufrecht lesbar.
- **Design wählbar:** „Standard“ (schwarz/Sisal, rote und grüne Ringe) oder „Noir“ (schwarz/anthrazit, grauer Zahlenring). Die Farbe des Zahlenrings ist frei wählbar (11 Farben oder eine eigene). Einstellung über 🎨 oben rechts am Board bzw. ⚙ in der Großanzeige – gilt für diesen Browser.

## 0.38.0 (16.12.2026)
- **Stick/Dial/Waveshare: Updates übers WLAN robust gegen Aussetzer** – die Dateien gehen jetzt in Stücken zu 32 KB an das Gerät. Bricht die Verbindung ab, wiederholt der Browser das Stück und macht genau an der Stelle weiter, die das Gerät bestätigt hat (bis zu 60 Aussetzer, das Gerät wartet bis zu 5 Minuten). Im Update-Modus läuft das WLAN außerdem ohne Stromsparen (stabiler, schneller). Wirkt ab dem übernächsten Update – das Update auf 0.38.0 selbst läuft noch auf dem alten Weg.
- **Notfall-Update-Seite im Programm:** Fehlt die Weboberfläche (z. B. nach einem abgebrochenen Update), zeigt das Gerät statt „Nicht gefunden“ eine eingebaute Update-Seite – neueste Version online laden oder Dateien vom Rechner wählen. Immer erreichbar unter `http://<Gerät>/notfall`. Ein USB-Kabel ist dafür nicht mehr nötig.

## 0.37.0 (16.12.2026)
- **Pi/PC: automatische Updates** – DartBridge sieht beim Start einmal auf GitHub nach, ob es eine neue Version gibt, lädt sie (mit Prüfung von Größe und Prüfsumme) und spielt sie ohne Nachfrage ein; danach startet es neu. Beim nächsten Öffnen zeigt die Weboberfläche „Neue Version installiert“ mit den Änderungen. Standardmäßig an, abschaltbar unter *System → Automatische Updates*. Klappt das Update nicht (z. B. kein Internet), läuft die bisherige Version einfach weiter.

## 0.36.1 (16.12.2026)
- **Stick/Dial: Werkseinstellungen in der Weboberfläche** – unter *System* löscht „⚠ Werkseinstellungen“ (mit doppelter Rückfrage) wirklich alles: Einstellungen, WLAN-Zugang samt Sicherung, Bluetooth-Kopplungen und zwischengespeicherte App-Icons – wie frisch aufgespielt. Danach startet das Gerät im Einrichtungsmodus mit eigenem WLAN „DartBridge-…“.

## 0.36.0 (16.12.2026)
- **Neues Gerät: Waveshare ESP32-S3-LCD-1.47** (USB-Stick mit 1,47"-Display, 8 MB PSRAM) – eigene Firmware in `esp32/firmware-wave`, auch im Online-Update. Grafische Oberfläche wie beim Dial, quer angeordnet: links das Board mit den Treffern, rechts Quelle, die drei Würfe mit Summe, Ausgang und IP; Wert fliegt durch, Summe, „Darts ziehen“. Menü als Karussell mit Board-Bildern.
- **Bedienung mit einem Knopf (BOOT):** kurz = weiter, lang = OK (Balken unten zeigt, wann „lang“ erreicht ist), „Zurück“ als eigener Eintrag. RST ist ein Hardware-Reset und lässt sich nicht als Taste nutzen.
- **Status:** RGB-LED plus Statusleiste am rechten Displayrand. Unter *System* lässt sich das Display um 180° drehen.
- **Gehäuse zum Drucken** für den Waveshare-Stick: `gehaeuse/waveshare-1.47/`.

## 0.35.4 (15.12.2026)
- **Großanzeige:** Knöpfe oben rechts mit mittig sitzenden Symbolen; Einstellungen haben jetzt das Zahnrad wie auf der Hauptseite.

## 0.35.3 (15.12.2026)
- **Großanzeige:** Würfe lassen sich jetzt auch hier per Antippen simulieren – einschaltbar unter dem Zahnrad („Würfe per Antippen simulieren“, Standard aus, damit an der Scheibe nichts versehentlich an die App geht). Eingeschaltet erscheinen zusätzlich die Knöpfe „Miss“ und „Darts gezogen“.

## 0.35.2 (15.12.2026)
- **Großanzeige mit Statusring:** um die Scheibe leuchtet der Statusring mit denselben Farben wie die LED am Stick bzw. der Ring am Dial (grün = bereit, gelb = Darts ziehen, gelb blinkt = wartet auf die App, blau blinkt = Quelle verbindet, blau = DartBridge aus, rot = Fehler). Über das Zahnrad oben rechts lässt er sich ein-/ausschalten und in der Stärke einstellen – gespeichert in diesem Browser (z. B. auf dem Tablet an der Scheibe).

## 0.35.1 (15.12.2026)
- **Großanzeige:** zeigt jetzt die gezeichnete Dartscheibe statt des Fotos (die Fotos haben nur 550–800 Pixel und werden bildschirmfüllend unscharf – die gezeichnete Scheibe ist in jeder Größe scharf) und die drei Würfe der Aufnahme mit Summe: im Querformat rechts neben dem Board, im Hochformat darunter.

## 0.35.0 (15.12.2026)
- **Weboberfläche (Pi/PC, Stick, Dial): Animationen wie auf dem Dial** – das getroffene Feld blinkt, der Wert fliegt durch (Triple rot, Double grün, Bull gelb), nach drei Darts die Summe „Aufnahme …“, dann bleibt „Darts ziehen“ stehen und fliegt beim Ziehen hinaus, die Markierungen schrumpfen weg. Gezeichnet wird im Browser – das Gerät schickt nur die Live-Meldungen wie bisher.
- **Großanzeige:** Knopf „⛶ Großanzeige“ unter dem Board zeigt nur Board und Animationen bildschirmfüllend, z. B. auf einem Tablet oder Fernseher neben der Scheibe. Direkt aufrufbar unter `…/#gross` (als Lesezeichen); schließen mit ✕ oder Esc. In der Großanzeige löst Antippen keinen Wurf aus.

## 0.34.1 (15.12.2026)
- **Weboberfläche:** Nach einem erfolgreichen Update lädt die Seite nach 3 s von selbst neu – so ist sofort die neue Weboberfläche aktiv und der Update-Hinweis verschwindet (wirkt ab dem nächsten Update, weil das Update von der bisherigen Seite aus läuft).

## 0.34.0 (15.12.2026)
- **DartBridge an/aus (Pi/PC, Stick, Dial):** Neuer Schalter oben rechts in der Titelleiste. Aus = nur die Weboberfläche läuft – keine Quelle (Autodarts / Bluetooth-Board), kein Bluetooth-Board-Ausgang, keine Tastatur, kein Webhook, keine Befehle und keine Überwachung für Autodarts. Die Titelleiste wird blau, ein Hinweis erklärt den Zustand. Die Einstellung bleibt auch nach einem Neustart erhalten.
- **Stick/Dial:** Deaktiviert leuchten LED bzw. Statusring durchgehend blau; das Display zeigt „DartBridge aus“. Ist der Bluetooth-Board-Ausgang eingeschaltet, startet das Gerät beim Umschalten einmal neu.

## 0.33.3 (15.12.2026)
- **Stick:** Icon im Browser-Tab fehlte: Tab-Icon und Manifest bekamen beim Seitenaufbau „ausgelastet“ (Speicherbremse), und der Browser fragt sie nicht noch einmal ab. Die winzigen Dateien sind jetzt von der Bremse ausgenommen.

## 0.33.2 (15.12.2026)
- **Weboberfläche:** Knopf „Neustart“ bei Autodarts entfernt (wurde nie gebraucht – Start/Stop, Reset und die automatische Überwachung decken das ab).

## 0.33.1 (15.12.2026)
- **Weboberfläche:** Ist online eine neue Version verfügbar, erscheint in der Titelleiste neben der Versionsnummer ein „⬆ Update …“-Knopf – ein Klick öffnet direkt das Update-Fenster.

## 0.33.0 (15.12.2026)
- **Online-Update (Stick, Dial, Pi/PC):** Neue Versionen erscheinen jetzt automatisch – der Update-Knopf im Menü „System“ zeigt „Neue Version … verfügbar“, im Update-Fenster lädt „Herunterladen und einspielen“ alles von GitHub (hardy73/dartbridge-updates) und spielt es ein. Der Browser lädt die Dateien, das Gerät selbst braucht dafür kein Internet. Datei/Ordner von Hand wählen geht weiterhin.

## 0.32.25 (15.12.2026)
- **Stick/Dial:** Status-LED bzw. Statusring: Ist der Bluetooth-Board-Ausgang ausgeschaltet, leuchtet die Anzeige grün, sobald die Quelle verbunden ist (vorher blau). Tastatur und Webhook haben keinen Einfluss auf die Anzeige.

## 0.32.24 (14.12.2026)
- **Stick/Dial:** Autodarts-Task bekommt 8 statt 6 KB Stack: In einer langen Partie blieben nur noch 608 Byte frei. Ein Überlauf dort kann das Gerät abstürzen oder einfrieren lassen – möglicherweise die Ursache des Dial-Hängers vom 13.12.

## 0.32.23 (13.12.2026)
- **Stick/Dial:** Hänger-Wächter: Bleibt die Hauptschleife länger als 15 s stehen (Display friert ein, Weboberfläche reagiert nicht), notiert ein eigener Task, an welcher Stelle sie steht und welcher Task die interne Sperre hält, und startet das Gerät neu. Die Notiz steht danach im Debug-Bericht unter „Meldungen vor dem letzten Neustart“.

## 0.32.22 (13.12.2026)
- **Stick/Dial:** Befehle der App werden im Bluetooth-Task nur noch entgegengenommen und in der Hauptschleife ausgewertet (Protokoll, Antworten, Live-Anzeige). Mit Board und App gleichzeitig verbunden blieben dem Bluetooth-Task sonst nur ~1,2 KB Stack – zu knapp für ein langes Spiel.

## 0.32.21 (13.12.2026)
- **Stick/Dial:** Mehr Stack für den Sende-Task (5 statt 4 KB; der Bluetooth-Task selbst ist in der Grundkonfiguration fest auf 5 KB): Mit Board und App gleichzeitig verbunden blieben im Spiel nur noch ~1,2 bzw. ~1,6 KB frei – zu knapp, ein Überlauf hätte mitten im Spiel einen Absturz bedeutet.

## 0.32.20 (13.12.2026)
- **Stick/Dial:** Selbsttest der Weboberfläche über 127.0.0.1: Die Testverbindung an die eigene WLAN-Adresse kam zeitweise nicht zustande, obwohl der Webserver einwandfrei lief (die neue Diagnose zeigte „Verbindung NEIN, lwIP ok“) – dadurch konnte der Stick unnötig neu starten.

## 0.32.19 (13.12.2026)
- **Stick/Dial:** Diagnose, wenn die Weboberfläche nicht mehr antwortet: Im Protokoll (und nach dem Neustart im Debug-Bericht) steht, ob die Verbindung zustande kam, ob die Anfrage den Webserver erreichte, ob der Netzwerk-Kern (lwIP) und die Webserver-Tasks noch laufen, dazu Speicher und offene Verbindungen.
- **Stick:** Protokoll im Speicher hält 28 statt 48 Meldungen (spart ~3,5 KB für die Weboberfläche).

## 0.32.18 (13.12.2026)
- **Stick/Dial:** Bluetooth-Suche: Geräte, die auf eine Scan-Antwort warten, werden nach 300 ms verworfen statt bis zum Ende der Suche (10 s) im Speicher gehalten – in Wohnungen mit vielen Bluetooth-Geräten fiel der Speicher sonst auf ~1 KB.
- **Stick:** WLAN mit 6 statt 10 Sendepuffern – eine einzelne Übertragung der Weboberfläche belegte sonst bis zu ~25 KB.

## 0.32.17 (13.12.2026)
- **Stick:** Weboberfläche hängt nicht mehr nach Speicherengpässen beim Laden: Ohne PSRAM läuft immer nur EINE große Übertragung gleichzeitig (Seite, Bilder, Status, Protokolle – jede kostet ~15–20 KB WLAN-/TCP-Puffer); weitere bekommen kurz „ausgelastet“, und die Seite wiederholt sie von selbst.
- **Stick/Dial:** Der Autodarts-Task (6 KB) wird erst angelegt, wenn Autodarts die Quelle ist – mit Bluetooth-Board als Quelle bleibt der Speicher frei.
- **Stick/Dial:** Antwortet die Weboberfläche trotzdem nicht mehr, startet das Gerät schneller neu (nach ~45 s statt ~90 s).

## 0.32.16 (13.12.2026)
- **Stick/Dial:** Gespeichertes WLAN beim Start nicht erreicht (schwaches Signal, Router startet noch): Der Stick wartet jetzt 30 statt 20 s, geht dann in den Einrichtungsmodus, versucht das gespeicherte WLAN aber jede Minute weiter (solange niemand mit dem Einrichtungs-WLAN verbunden ist) und startet von selbst normal neu, sobald es klappt. Vorher blieb er im Einrichtungsmodus, als wäre das WLAN gelöscht.

## 0.32.15 (13.12.2026)
- **Stick/Dial:** WLAN-Zugang geht bei Updates nicht mehr verloren:
  - Die Sicherung der Einstellungen im NVS konnte bei größeren Einstellungen still fehlschlagen (Textgrenze ~4000 Byte) – sie wird jetzt als Datenblock gespeichert.
  - WLAN-Name und -Passwort werden zusätzlich einzeln gesichert und beim Start zurückgeholt, falls sie fehlen.
  - Eine beschädigte Einstellungsdatei (z. B. nach abgebrochenem Update der Weboberfläche) wird nicht mehr durch die Standardwerte ersetzt, sondern aus der Sicherung wiederhergestellt.
  - Gelöscht wird der WLAN-Zugang nur noch ausdrücklich: Knopf 5 s halten oder Werkseinstellungen ohne „WLAN behalten“.

## 0.32.14 (13.12.2026)
- **Stick:** Update über die Weboberfläche blieb hängen (z. B. bei 15 % der Weboberfläche): Die seit 0.32.8 sparsamen WLAN-Puffer reichten beim Hochladen nicht, wenn das Flash-Schreiben bremst und das WLAN schwach ist. Im Update- und Suchmodus (ohne Bluetooth, genug Speicher) startet das WLAN jetzt wieder mit den vollen Puffern.

## 0.32.13 (13.12.2026)
- **Board-Bilder gerade ausgerichtet:** Die Fotos waren leicht verdreht (VDarts 2,5°, DartsBeat 2,1°, SDB 1°, die übrigen unter 0,5°) – die 20 stand nicht senkrecht. Die Bilder selbst sind jetzt gerade gedreht; die Trefferanzeige auf Weboberfläche und Dial passt weiterhin genau.

## 0.32.12 (13.12.2026)
- **Stick/Dial:** Board-Namen für die Bluetooth-Suche werden beim Start gezielt nur aus dem Namensfeld der Profile gelesen statt die ganzen Profile zu laden – das kostete kurz nach dem Start ~15 KB und traf mit den ersten Abfragen einer schon offenen Weboberfläche zusammen.

## 0.32.11 (13.12.2026)
- **Stick:** Bluetooth-Suche und Weboberfläche kommen sich nicht mehr in die Quere: Die Board-Namen werden schon beim Start geladen (nicht mehr zu Beginn jeder Suche), die Suche wartet, bis die Seite fertig geladen ist, und während der Suche liefert der Stick keine Dateien aus (die Seite lädt sie danach von selbst nach). Beides gleichzeitig hatte den Speicher geleert.

## 0.32.10 (13.12.2026)
- **Stick/Dial:** Bluetooth-Board-Suche: Die Namensprüfung las bisher für jedes Gerät in Reichweite die Profil-Dateien und wertete sie aus – im Bluetooth-Task, der dafür kaum Stack hat. Der Speicher fiel dabei bis auf ~130 Byte. Jetzt werden die Namensanfänge einmal vor der Suche geladen und im Rückruf nur noch verglichen.
- **Stick/Dial:** Suche und Verbindungsaufbau zum Bluetooth-Board belegen nur noch ~30–40 % der Funkzeit statt fast 100 % – WLAN und Weboberfläche bleiben dabei bedienbar.

## 0.32.9 (13.12.2026)
- **Stick/Dial:** Bluetooth-Board-Suche speicherschonend: Bisher hat die Suche 10 s lang alle Bluetooth-Geräte in Reichweite gesammelt (Handys, TVs, Uhren … – schnell 10–20 KB), was den Speicher bis auf wenige hundert Byte leerte und die Weboberfläche abstürzen ließ. Jetzt werden nur passende Dart-Boards (höchstens 8) kompakt gemerkt.

## 0.32.8 (13.12.2026)
- **Stick:** WLAN startet ohne PSRAM mit begrenzten Puffern (je 10 statt 32 Sende-/Empfangspuffer, keine gebündelten Sendepakete). Die Diagnose zeigte, dass jede Übertragung – Seite wie Statusabfrage – sonst rund 25–30 KB WLAN-Puffer belegte. Welche Einstellung aktiv ist, steht beim Start im Protokoll.
- **Stick/Dial:** Selbsttest der Weboberfläche korrigiert: Er hielt einen nur ausgelasteten Webserver für tot (seine Testverbindung wurde von der Speicherbremse abgewiesen) und startete das Gerät unnötig nach ~90 s neu. Jetzt wird der Test nie abgewiesen, gilt jede beantwortete Browser-Anfrage als Lebenszeichen, und erst nach 3 bzw. 6 Fehlversuchen (45 s / 90 s ohne jede Antwort) wird neu gestartet.
- **Weboberfläche:** Das Board-Bild beim Bluetooth-Eingang erscheint erst, wenn das Board verbunden und das Bild fertig geladen ist – kein Platzhalter, kein falsches Bild mehr.

## 0.32.7 (13.12.2026)
- **Stick:** Speicher beim Laden der Weboberfläche deutlich entlastet (die Diagnose zeigte: schon eine einzige Datei-Übertragung belegte rund 25 KB):
  - Dateien werden mit kleinem Lesepuffer (512 statt 4096 Byte) ausgeliefert und ohne PSRAM nur eine zur Zeit; Bilder lädt die Seite bei „ausgelastet“ von selbst nach.
  - Der Bluetooth-Eingang (Task und Empfangspuffer, ~8 KB) wird erst angelegt, wenn wirklich ein Bluetooth-Board die Quelle ist – mit Autodarts als Quelle bleibt der Speicher frei.

## 0.32.6 (13.12.2026)
- **Stick:** Absturz beim (Neu-)Laden der Weboberfläche behoben: Browser öffnen beim Laden bis zu 6 Verbindungen gleichzeitig, jede kostet Speicher, schon bevor die Anfrage gelesen ist. Ohne PSRAM nimmt DartBridge jetzt höchstens 4 Verbindungen gleichzeitig an und bei knappem Speicher gar keine neuen – der Browser versucht es dann erneut.
- **Stick/Dial:** Die Speicher-Diagnose zeigt zusätzlich die offenen und abgewiesenen Verbindungen.

## 0.32.5 (13.12.2026)
- **Stick/Dial:** Speicher-Diagnose: Fällt der freie Speicher auf einen neuen Tiefstand unter 8 KB, steht im Protokoll (und nach einem Neustart im Debug-Bericht), welche Anfragen, Live-Verbindungen und Hilfs-Tasks in dem Moment liefen.

## 0.32.4 (13.12.2026)
- **Stick:** Mehrfaches „Neu laden“ der Weboberfläche ließ den Speicher leerlaufen und den Webserver hängen:
  - Live-Verbindungen der Seite puffern höchstens 6 statt 32 Meldungen; alte Seiten nach „Neu laden“ werden bei knappem Speicher sofort getrennt.
  - Notbremse: Wird der Speicher fast leer, trennt DartBridge die Live-Verbindungen (die Seiten verbinden sich von selbst wieder).
  - Bei knappem Speicher wird nur noch 1 Datei gleichzeitig ausgeliefert; die Startseite zeigt dann „ausgelastet“ und lädt nach 2 s von selbst neu.
- **Stick/Dial:** Selbsttest alle 15 s: Antwortet die Weboberfläche nicht, wird zuerst nur der Webserver neu gestartet (Bluetooth und Autodarts laufen weiter), erst wenn das nicht hilft das ganze Gerät.

## 0.32.3 (13.12.2026)
- **Stick/Dial:** Autodarts-Rechner aus: DartBridge prüft erst mit einem kurzen, sparsamen Test, ob am Port 3180 etwas antwortet. Nur dann werden WebSocket und Abfrage aufgebaut; sonst wird nur alle 10 s der Port geprüft (nie, während die Weboberfläche lädt). Dadurch bleibt genug Speicher für die Weboberfläche.
- **Stick:** Weboberfläche lädt höchstens 2 Dateien gleichzeitig (vorher 3), damit der Speicher beim Seitenaufbau nicht mehr leerläuft.

## 0.32.2 (13.12.2026)
- **Stick:** Weboberfläche blieb hängen, wenn der Autodarts-Rechner beim Start aus war: Ist Autodarts nicht erreichbar, versucht DartBridge es nach drei Fehlversuchen nur noch alle 10 s und nie, während die Weboberfläche gerade lädt – so reicht der Speicher für beides.
- **Stick/Dial:** Selbsttest der Weboberfläche: Antwortet sie dreimal in Folge (je 30 s Abstand) nicht, startet das Gerät geordnet neu und vermerkt das im Protokoll.

## 0.32.1 (13.12.2026)
- **Stick:** Absturz behoben, wenn sich die App verbindet: Der Autodarts-Reset verschickt seine Meldungen jetzt aus dem Befehls-Task (genug Stack) statt aus der Hauptschleife; die Hauptschleife hat 8 statt 6 KB Stack.
- **Stick/Dial:** Speichernutzung richtet sich nach der Hardware: Mit PSRAM (wird bei jedem Start erkannt) kommen große Puffer dorthin und der Speicherschutz ist großzügiger, ohne PSRAM bleibt der Sparmodus.
- **Stick/Dial:** Neue Hardware-Übersicht im Menü „System“: Gerät, Display, Chip, Flash, PSRAM, Speichernutzung, RAM, Programm- und Dateisystem-Belegung, WLAN, MAC, Temperatur, Laufzeit.

## 0.32.0 (13.12.2026)
- **Stick:** Firmware heißt jetzt „stick“ statt „esp32“: Ordner `esp32/firmware-stick`, Dateien `dartbridge-stick-….bin`, Version mit Zusatz „-stick“.
- **Dial:** Dateien heißen `dartbridge-dial-….bin` (Ordner `esp32/firmware-dial`).
- **Alle:** Das Update-Fenster nimmt die neuen und die alten Dateinamen; „-esp32“ und „-stick“ gelten als dasselbe Gerät.

## 0.31.18 (13.12.2026)
- **Dial:** In den Schildern für Quelle und Ausgang hat der Text wieder Abstand zum Statuspunkt; „GRANBOARD 132“ steht vollständig darin.

## 0.31.17 (13.12.2026)
- **Dial:** Statusring-Breite einstellbar (Menü „System“, 2–14 px). Das Board wird bei breiterem Ring automatisch kleiner, der Abstand zum Ring bleibt gleich.
- **Dial:** Texte ragen nicht mehr in den Ring: Quelle/Ausgang, Menü und WLAN-Einrichtung richten sich nach dem Ring, zu lange Texte werden kleiner geschrieben oder gekürzt.
- **Dial:** Beim Firmware-Update gibt es keinen Statusring (der Balken zeigt den Fortschritt); Update-, Such- und Countdown-Anzeige passen in den Ring.

## 0.31.16 (13.12.2026)
- **Dial:** Der LED-Regler im Menü „System“ heißt beim Dial „Drehknopf-Empfindlichkeit“ und stellt ein, wie weit man pro Schritt drehen muss (100 % = sehr empfindlich). Der Statusring hat volle Farbe und folgt der Display-Helligkeit; der Schalter heißt „Statusring“.

## 0.31.15 (13.12.2026)
- **Dial:** Speicher ab 256 Byte kommt aus dem PSRAM (8 MB) – das interne RAM bleibt für WLAN, Bluetooth und Stacks frei. Die Weboberfläche meldet nach dem Start nicht mehr „ausgelastet“.

## 0.31.14 (12.12.2026)
- **Dial:** Mehr Stack für die Hauptschleife (die runde Oberfläche lädt Bilder und die Profilliste), Zeichenpuffer wieder im PSRAM – nur im Update-Modus im internen RAM. Behebt die Startschleife nach dem Verbinden mit Autodarts.
- **Stick/Dial:** Im abgesicherten Modus (mehrere Abstürze in Folge) bleibt auch Autodarts aus – das Gerät bleibt erreichbar, der Debug-Bericht zeigt den Absturz.

## 0.31.13 (12.12.2026)
- **Dial:** Update hängt nicht mehr beim Schreiben der Weboberfläche: Die Update-Anzeige liegt im internen Speicher statt im PSRAM, der Drehknopf-Interrupt greift während des Flash-Schreibens nicht mehr auf den Programmspeicher zu.

## 0.31.12 (12.12.2026)
- **Stick/Dial:** Debug-Bericht unter `http://<IP>/api/debug` (auch im Menü „System“): Version, Start-Grund, Speicher, Verbindungen, Tasks, der ungekürzte Absturz-Bericht, die Meldungen vor dem letzten Neustart und das Protokoll – als eine Textdatei.

## 0.31.11 (12.12.2026)
- **Stick/Dial:** Absturz behoben, wenn sich die App verbindet und Autodarts zurückgesetzt wird (lief im Bluetooth-Task mit zu wenig Speicher, jetzt in der Hauptschleife).

## 0.31.10 (12.12.2026)
- **Alle:** Verbindet sich die App, setzt DartBridge Autodarts einmal zurück und leert die eigene Aufnahme. So zählen App, Autodarts und DartBridge ab dem ersten Wurf gleich (vorher kam „Darts ziehen“ im ersten Spiel teils schon nach zwei Darts).
- **Dial:** Das Update-Fenster nennt den richtigen Ordner „esp32/firmware-dial“.

## 0.31.9 (12.12.2026)
- **Dial:** GRANBOARD 132 (Standardprofil) wird jetzt als Foto angezeigt – im Spielfeld und im Auswahlmenü.
- **Dial:** Menü deutlich flüssiger: Vorschaubilder werden einmal vorbereitet statt bei jedem Bild neu aus dem JPEG dekodiert, die Profilliste wird nicht mehr bei jedem Bild gelesen.

## 0.31.8 (12.12.2026)
- **Dial:** Meldungen, Suchseite, Update-Fenster und Display sagen jetzt „Dial“ statt „Stick“.

## 0.31.7 (12.12.2026)
- **Dial:** Neue runde Oberfläche: Spielfeld ist das Foto des Ausgangsboards (rund ausgeschnitten), Treffer als Markierungen 1–3, das getroffene Feld blinkt auf, der Wert fliegt durch – nach dem 3. Dart auch die Summe der Aufnahme.
- **Dial:** „Darts ziehen“ fliegt heran, bleibt stehen bis gezogen wird und fliegt dann weiter.
- **Dial:** Quelle und Ausgang per Grafik wählen (Karussell mit Board-Fotos). Quelle, Ausgang und IP-Adresse erscheinen nach dem Start und nach einer Änderung bis zum ersten Wurf.
- **Dial:** WLAN-Einrichtung mit QR-Code zum Abscannen.
- **Stick/Dial:** Statusring bzw. LED leuchtet beim Darts ziehen gelb – grün erst, wenn Autodarts wieder bereit für Würfe ist.

## 0.31.6 (12.12.2026)
- **Dial:** Neue Version für den OpenNextion Dial (ONX2424G013, rundes 1,28"-Display mit Drehknopf, 8 MB PSRAM). Dateien in `esp32/firmware-dial`.
- **Dial:** Bedienung: drehen = weiter/zurück, drücken = auswählen/OK, länger drücken = zurück, 5 s halten = WLAN zurücksetzen. Statt der LED zeigt ein Farbring am Displayrand den Status.
- **Alle:** Das Update-Fenster warnt, wenn die Firmware für ein anderes Gerät gedacht ist (Stick ↔ Dial).

## 0.31.5 (11.12.2026)
- **Pi/PC:** Die regelmäßige Abfrage der Weboberfläche (alle 2 s) liefert nur noch den kleinen Status statt jedes Mal ~7 KB.
- **Pi/PC:** Diese Abfragen erscheinen nicht mehr im System-Protokoll (journalctl) – wichtige Meldungen gehen nicht mehr unter.

## 0.31.4 (11.12.2026)
- **Stick:** Mehrfaches schnelles Neuladen der Webseite bringt den Stick nicht mehr zum Absturz: Gleichzeitige Anfragen werden je nach freiem Speicher begrenzt, überzählige bekommen kurz „ausgelastet“ und die Seite versucht es erneut.
- **Alle:** Kleines Logo für die Titelzeile – die Seite lädt dadurch weniger.

## 0.31.3 (11.12.2026)
- **Pi/PC:** Knopf „Autodarts-Manager“: Läuft Autodarts auf demselben Rechner (localhost), öffnet er die Adresse, unter der die Webseite aufgerufen wurde – so klappt es auch vom Handy aus.

## 0.31.2 (11.12.2026)
- **Alle:** Neuer Knopf „Autodarts-Manager“ bei der Quelle Autodarts – öffnet die Oberfläche des Autodarts-Rechners (Port 3180).

## 0.31.1 (11.12.2026)
- **Stick:** Web-Icons wieder in voller Auflösung (Logo, Handy-Startbildschirm, Browser-Tab).

## 0.31.0 (11.12.2026)
- **Pi/PC:** Update über die Weboberfläche mit einer Datei: einfach die DartBridge-ZIP wählen. Einstellungen, eigene Profile und App-Icons bleiben, das alte Programm wird vorher gesichert.
- **Alle:** Eine gemeinsame Versionsnummer für Pi und Stick.
- **Alle:** Das Update-Fenster zeigt die Änderungen gegenüber der installierten Version.
- **Alle:** Das Menü oben rechts heißt überall „System“.
- **Stick:** Eigener Update-Modus – Bluetooth und Autodarts sind während des Updates aus. Das Display zeigt Teil, Balken, Prozent und KB, die LED leuchtet orange (rot bei Fehler).
- **Stick:** Die Update-Anzeige auf dem Display flackert nicht mehr.
- **Stick:** Fehler behoben, durch den der Stick mitten im Update neu starten konnte.
- **Stick:** Die Weboberfläche wird nicht mehr im Browser zwischengespeichert – nach einem Update ist sofort die neue Seite da.

## 0.30 (09.12.2026)
- **Stick:** Erste Version für den LILYGO T-Dongle-S3: Display, Bedienung mit einem Knopf (kurz/lang), Status-LED, WLAN-Einrichtung mit Captive Portal.
- **Stick:** Autodarts-Suche auf Knopfdruck, Bluetooth-Board als Standard-Quelle.
- **Stick:** Firmware-Update über die Weboberfläche (Programm, Weboberfläche oder alles), Versionsanzeige „installiert → neu“.
- **Stick:** Absturzberichte, abgesicherter Modus nach wiederholten Abstürzen, viele Speicher-Verbesserungen.
- **Alle:** Helligkeit von Display und LED in der Weboberfläche einstellbar.
