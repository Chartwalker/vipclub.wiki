# Willkommen - don't panic

ich werde den Code in englischer Sprache verfassen, aber möchte die Doku und das WIKI in deutsch verfassen. 

Es gibt heute eine Menge moderne Möglichkeiten ganze Webseiten bei Google Translator in Echtzeit zu übersetzen.

Insofern kann jeder diese Seite bei Google-Übersetzer` [Insofern kann jeder diese Seite bei Google-Übersetzer Übersetzung in englische Sprache in deutsch oder auch jeder anderen Sprache ansehen.](https://github-com.translate.goog/Chartwalker/vipclub?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=de&_x_tr_pto=wapp)
in deutsch oder auch jeder anderen Sprache ansehen.
## Quick-Log

* VipClub ist gerade im Aufbau, also bitte ich noch um etwas Geduld bis wenigstes 10% der endgültigen Funktionalität für die Version 0.2 realisiert sind und dann gibt es eine entsprechende MINOR-Version.

* Kompiliert wird die Software mit `source ./configure.sh` und dann `make`.

Autoconf und anderer Krampf, der einem schnell über den Kopf wächst, wird hier nicht eingebaut. Das Script `./configure.sh` liest Systemvariablen und vordefinierte Anfangzustände aus und erzeugt günstige Startwerte, optimale Parameter und alle default Werte, da dann die Anwendung später überschreiben kann, aber erstmal alles wohldefiniert startet.

Die Bezeichner sind von links (abstrakt und allgemein) nach rechts (konkret und detailiert) geordnet und kommentiert. Auf diese Weise ergibt sich bei alphabetischer Sortierung auch eine sachliche Ordnung. 

Die `./configure.sh` baut auch zwei Files und zwar ein `./src/config.mk` welches in alle Makefiles und ein `./src/config.h` was in alle Toplevel-Headerfiles eingebunden wird und die Plattformabhängigkeiten behandelt, die glib nicht ohne etwas Hilfe selbst klären kann, also falls überhaupt mal Probleme auftreten sollte. Die Header-Files werden durch das Makefile in das spätere include-Verzeichnis kopiert.

Außerdem wird nebenbei das `spec-File` für die yast/rpm-Welt und das `snapcraft.yaml` für die snap/deb-Welt erzeugt. 

Sollte es notwendig werden irgend etwas plattformabhängiges anzupassen, dann nur in der `./configure.sh` und dies bewirkt die Änderungen an allen Stellem im Quelltextbaum und wenn nicht passieren sollte, dann ist es meine Aufgabe die Quellen so anzupassen, daß die `./configure.sh` diese Unterschiede genau nur dort behandelt, wo es wirklich notwendig ist und nicht global. Die fertige Anwendung steht dann wieder im `./install` Ordner und kann dann mit tar und gzip gepackt werden

* Am 11.08.23 habe ich das `./configure.sh` im Projekt Volarodeo erheblich erweitert und werde dies hier auch und in die anderen Projekte später ebenso einbauen.

* Bis es eine vorzeigbare, getestete GUI gibt können schon durchaus noch 4 Wochen ins Land gehen, da ich wegen den nervigen "Tokens" mir Lust gründlich vergangen war überhaupt irgendwas in der opensource-Welt zu machen. Inzwischen ist der Wutanfall abgeklungen, aber gut 2 Jahre Stillstand hat es verursacht - nicht mein Problem.

* Aus aktuellen Anlaß ist das Projekt VipCLub ind er Timeline wieder vorgerückt und es werden zunächst die Änderungen an der 'configure.sh' eingebaut.

* Aktuell ist die Einbindung einer solaren Energieversorgung das vordringliche Thema und IoT eher nachrangig.

* Bei Anregungen und Wünschen sich einfach melden.

