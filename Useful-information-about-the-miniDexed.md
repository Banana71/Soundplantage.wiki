### - Die ersten 16 Noten nach einem Performancewechsel: 
_"Bei vielen Performances klingen die ersten 16 Noten härter und im Stereobild weniger offen, warum?"_

Durch den Parameter OSC Key Sync = "Off" wird bei einer neu gespielten Note nicht die Sinuswelle des Operators am Nulldurchgang gestartet. Der Operator schwingt quasi frei. Dies ermöglicht einen weiten und luftigen Sound. Bei einem Performancewechsel werden die Sinuswellen des Operatoren resetet und starten an ihrem Nullgang. Erst wenn alle Voices einmal ertönten (16 fache Polyfonie) ist der Funktion von OSC Key Sync="off" zu hören. 

Klang Beispiel 1:

### - Velocity curve:
_"Auf meinem miniDexed klingen die Performances sehr viel harscher oder härter als in den Demo Videos?"_

Nicht nur die Tastaturen der Masterkeyboard oder MIDI-Controller unterscheiden sich stark im Ansprechverhalten, sondern auch die Gewohnheiten und Vorlieben der Musiker sind unterschiedlich. 
Meine Performances habe ich mit Hilfe von einem Roland RD-300 programmiert. Das RD-300 hat eine eher softe Velocity Kurve, daher klingen die Sounds wenn sie mit einem anderen Masterkeyboard gespielt werden oft härter. Viele Keyboards haben die Möglichkeit die Velocity Kurve anzupassen. Schaut dazu in den entsprechenden Handbüchern nach, es lohnt sich. In dem Video kann man die Dynamic des miniDexed erahnen, vergleicht es bitte mit euerm Keyboard.
Außerdem könnt ihr die Velocity Werte von euerm Keyboard mit Hilfe von z.B. der PC-Software MIDI-OX überprüfen.

Video 1:

### - Sound Design with the miniDexed:
_"Wie kann ich am einfachsten eine Performance erstellen?"_

JA

### - minimal Setup 
_"Ich haben einen Raspberry PI und ein USB MIDI-Keyboard, wie kann ich den miniDexed einfach mal ausprobieren?"_

1. Lade dir die aktuellste Version von miniDexed auf https://github.com/probonopd/MiniDexed/releases herunter.
2. Entpacke das Zip-File und kopiere die Dateien auf eine FAT32 formatierten Micro SD-Karte.
3. Öffne die minidexed.ini und ändere folgende Zeilen:
