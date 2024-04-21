## - miniDexed minimal Setup 
_"Ich haben einen Raspberry PI (2, 3, 3A, 4) und ein USB MIDI-Keyboard, wie kann ich den miniDexed einfach mal ausprobieren?"_

1. Lade dir die aktuellste Version von miniDexed auf https://github.com/probonopd/MiniDexed/releases herunter.
2. Entpacke das Zip-File und kopiere die Dateien auf eine FAT32 formatierten Micro SD-Karte.
3. öffne die Datei "miniDexed Performances.pdf"
4. Ändere in der minidexed.ini die folgenden 2 Zeilen:

```
#MIDI
PerformanceSelectChannel=1
# HD44780 LCD
LCDEnabled=0
```
4. Stecke die Micro SD-Karte in den Raspberry Pi
5. Verbinde den Audio Out des Raspberry Pi mit eine Eingang in deinem Mischpult (mit einem Kopfhörer direkt im RPi wird es sehr laut)
6. Verbinde dein USB MIDI Keyboard mit den Raspberry Pi (USB-A), wähle den MIDI Kanal 1.
7. Der Raspberry braucht jetzt Strom.
8. Mit dem Program Change Befehl an deinem MIDI Keyboard kannst du die unterschiedlichen Klänge aufrufen.

Achtung ! Das weit verbreitete Arturia Keystep 37 kann leider kein Program Change Befehl senden 😢 Hier kann man nur die default performance.ini im Root Verzeichnis hören. Man kann aber jede ini-Datei aus dem Performance Verzeichnis in performance.ini umbenennen und in das Root Verzeichnis kopieren. So hat man die Möglichkeit einen einzigen Sound nach einem Kaltstart zu hören. 🙈   


## - Hilfe, ich komme mit meinem miniDexed nicht mehr weiter....
_"Ich habe mir einen miniDexed gebaut aber xy funktioniert nicht, was mache ich falsch?"_

1. Stelle die Frage im Forum unter Diskussionen. 
2. Beschreibe ausführlich dein Setup (Welchen RPI, DAC, Display,...).
3. Beschreibe was nicht funktioniert.
4. Eine große Hilfe ist eine Kopie von deiner minidexed.ini. Kopiere die minidexed.ini auf deinen Rechner und benenne sie in minidexed.ini.txt um und ziehe die Datei auf deinem Browser (die Seite auf der du gerade die Frage im Forum stellst)
Beispiel: [minidexed.ini.txt](https://github.com/Banana71/Soundplantage/files/15041011/minidexed.ini.txt)
5. Fotos, mache Fotos die sich auf deine Frage beziehen (Raspberry Pi, Lötverbindungen, DAC, Display, Encoder, Platine,...) und ziehe sie in das Textfeld. 


## - Die ersten 16 Noten nach einem Performancewechsel: 
_"Bei vielen Performances klingen die ersten 16 Noten härter und im Stereobild weniger offen, warum?"_

Durch den Parameter OSC Key Sync = "Off" wird bei einer neu gespielten Note nicht die Sinuswelle des Operators am Nulldurchgang gestartet. Der Operator schwingt quasi frei. Dies ermöglicht einen weiten und luftigen Sound. Bei einem Performancewechsel werden die Sinuswellen des Operatoren resetet und starten an ihrem Nullgang. Erst wenn alle Voices einmal ertönten (16 fache Polyfonie) ist der Funktion von OSC Key Sync="off" zu hören. 

Klang Beispiel 1:


## - Velocity curve:
_"Auf meinem miniDexed klingen die Performances sehr viel harscher oder härter als in den Demo Videos?"_

Nicht nur die Tastaturen der Masterkeyboard oder MIDI-Controller unterscheiden sich stark im Ansprechverhalten, sondern auch die Gewohnheiten und Vorlieben der Musiker sind unterschiedlich. 
Meine Performances habe ich mit Hilfe von einem Roland RD-300 programmiert. Das RD-300 hat eine eher softe Velocity Kurve, daher klingen die Sounds wenn sie mit einem anderen Masterkeyboard gespielt werden oft härter. Viele Keyboards haben die Möglichkeit die Velocity Kurve anzupassen. Schaut dazu in den entsprechenden Handbüchern nach, es lohnt sich. In dem Video kann man die Dynamic des miniDexed erahnen, vergleicht es bitte mit euerm Keyboard.
Außerdem könnt ihr die Velocity Werte von euerm Keyboard mit Hilfe von z.B. der PC-Software MIDI-OX überprüfen.

Video 1:


## - Quiet Drum-Kits
_"Warum sind die Drum-Kits so leise?_

Fast alle Drum-Sounds die ich vom DX7 kenne sind etwas drucklos und blass.
Für den extra Punch habe ich die Hüllkurven der Drumsounds mit einer scharfen Attack programmiert und sie klingen auf einen niedrigeren Level aus. Da hilft nur etwas mehr Gain am Eingang vom Mischpult. (Die Tendenz geht ganz klar zu einem Zweit oder Dritt miniDexed im Setup, so kann man einen immer für DrumSounds reservieren)   


## - Sound Design with the miniDexed:
_"Wie kann ich am einfachsten eine Performance erstellen?"_

Mit der Hilfe von Dexed als Editor... Fortsetzung folgt!  ⏳ 


## - LFO Speed in BPM
_"Kann man die LFO Speed Werte in BPM umrechnen?"_

Nein, aber ich habe die ungefähren Werte ermittelt und in einer Tabelle geschrieben:

Tabelle 1:
LFO-Speed | 12 | 13 | 24 | 25 | 30
-- | -- | -- | -- | -- | --
BPM | 116 | 127,7 | 118 | 124 | 149





