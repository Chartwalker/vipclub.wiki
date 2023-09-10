# Willkommen - don't panic

ich werde den Code in englischer Sprache verfassen, aber möchte die Doku und das WIKI in deutsch verfassen. 

Es gibt heute eine Menge moderne Möglichkeiten ganze Webseiten bei Google Translator in Echtzeit zu übersetzen.

[Insofern kann jeder diese Seite bei Google-Übersetzer in deutsch oder auch jeder anderen Sprache ansehen.](https://github-com.translate.goog/Chartwalker/vipclub?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=de&_x_tr_pto=wapp)

## Quick-Log

* **10.09.2023** Es ist leider amtlich das Cygwin in der bekannten Form nicht mehr unter Windows7 laufen wird, also alles mit Windows10 gebaut werden muss, aber weiter in der Hoffnung auf Windows7 lauffähig zu sein. Cygwin ist essentiell für Windowsnutzer und bleibt weiter wichtig, also war die Aufgabe die zwei verbleibenden Entwicklungsrechner mit Windows10 mit neuer Cygwin-Installation zu versehen, dann je einen Rechner mit KDE Neon und einen Rechner mit Opensuse auszustatten und alles das neue Level3 vom TSC-Tool zu aktualisieren, wie es bei volarodeo bereits angefangen wurde.

* Aktuell wird noch viel mit UML entworfen, was nicht online passiert und wieder mal unter Windows 10 nicht starten will, also wieder mal ein Linuxsystem aushelfen muss. Es wird entworfen und noch wenig implementiert, denn 80% ist Entwurfsarbeit und 20% coden, aber der Code kommt die nächsten Wochen noch hier an.

* Es hat sich auch nicht bewährt mit allzu viel Tricks und Funktionen das TSC-Script zu kürzen, sondern oben wird alles einmal für das Zielsystem gesetzt und dann nach unten hin nur noch verknüpft und ausgegeben. Das geht sehr schnell ist sehr gut zu debuggen und bei allen neuen Projekte wird auf dem aktuellen Level aufgebaut. 

* Das heißt die Makefiles sind alle nur für das aktuelle Verzeichnis zuständig, rufen aber die darunter liegenden Ebenen  per .PHONY Targets auf. Folgende .PHONY Targets gibt es ab Level 3. Es wird erst später versucht auch die Makefile automatisch zu generieren, aber ob das durchgängig gelingt ist fraglich, weil doch nicht viel gleich ist und mergen mit Makefile.in entsprechend fehleranfällig. Das lasse ich mal lieber sein.

> * **all** - baut einfach alles in einem Durchlauf für den aktuellen Host, Tests werden in Log-files geschrieben. (Standard)
> * clean - räumt auf
> * **cli** - compiliert die Konsolenanwendungen
> * **gui** - compiliert die graphischen Benutzeroberflächen
> * **cgi** - compiliert und überträgt die Serverdateien in ein Uploadverzeichnis und aktualisiert die Datenbanken. Den Rest erledigt Ansible.
> * **distclean** - räumt auf zum Paketbau
> * **distrib** - baut alle Pakete (u.U. sehr zeitaufwendig)
> * **libs** - baut alle Bibliotheken und kopiert diese in das Wurzelverzeichnis der Bibliotheken ./lib (ohne s) bezogen auf die Projek-Root.
> * **includes** - kopiert alle Header-Files relativ zum Binry an die spätere Position - hier ./include (ohne s) bezogen auf die Projek-Root.
> * **test** - baut die Testbenches und die Debugversionen. Testbenches werden bei clean und distclean gelöscht und nicht jedesmal neu gebaut und haben ein _tb nach dem Namen, analog die _dbg für die Debugversionen - früher war es ein Präfix - hat sich aber nicht wirklich bewährt - man sucht dann wieder erst mal - so steht alles zusammen, was zusammen gehört.

* Die TSC-Levelnummer wird dann auch in die config.h und config.mk übernommen damit eine spätere Anwendung selbst prüfen kann nicht mit veralteten configure.sh scripts gebaut oder modifiziert worden zu sein und das ist wichtig weil der Pfad der Quellen und Binaries bei allen gleichen leveln auch gleich ist und aus Stabilitätsgründen hart einkompliert wird. Die Quellen befinden sich alle unter src und bei make wird das header-file relativ zum Binary genau so angeordnet wie es später im installierten System auch wäre. Auf diese Weise wird ein altes Problem gefixt, daß der Paketbau und Test stark abhängig vom Bildhost war. Damit brauchen wir zum Paketbau keine Virtualisierung wie docker und co und unter Cygwin fühlt sich alles wie unter Linux an. "Die Illusion einer Ordnung soll nicht grundlos zerstört werden" - sagt die DIN-VDE - der beste Satz in der ganzen Normensammlung, fast wie bei Goethe. :-)

* Somit ist für die Zukunft auch abgesichert, daß alles was open-source ist und bleibt mit voll funktionsfähigen headerfile ausgestattet ist, die eine open source Erweiterung ermöglicht gegen alle plugins sauber zu kompilieren, die Teile, die nicht open source sind, aber in Binärform der Allgemeinheit zur Verfügung stehen sollen und diese Plugins wiederum in drei Varianten community-stable, community-devel für Privatanwender und Studenten ohne Support, jedoch mit allen sinnvoll nutzbaren Basisfunktionalitäten, denn ich mag ja auch keine verkrüppelten Anwendungen, also mute ich das auch niemand zu, denn ihr wisst "Karma is a bitch".

* Die Basisfunktionalität soll für den Privatanwender (B2C) ohne Leidensdruck und ohne Zeitbeschränkungen voll nutzbar sein. Ich will aber nicht, daß gewerbliche Anwender die Software als ihre Assets verkaufen und wir dann als Community den ständigen Aufwand und den Ärger auf unserer Seite haben. Unsere Lebenszeit ist beschränkt und es muss einen Energieausgleich geben. Die Community-Versionen haben nun mal das Potential schnell in der Funktionalität zu wachsen und die um ein Vielfaches aufwändigeren Funktionalitäten, die nur gewerbliche Nutzer brauchen würde 10% weitere Funtionälität haben, aber 90% unserer Zeit in Anspruch nehmen, wie zum Beispiel alles was Lagerhaltung, Wartungsintervalle, "self-care" und "shop-systeme" betrifft. Das braucht der Privatanwender alles nicht, macht aber ernormen Aufwand und das geht nicht gratis.

* Also braucht es später die stable-premium für gewerbliche Anwender mit Support und erweiterter Funktionalität für B2B im ISO9000-Context.

* Ergo musste die Makefile-Hierarchie und die Lage der gui-Quellen auch nachgezogen werden, weil sich das bewährt hatte, weil es einfach nur noch zwei Befehle braucht, um alles neu zu bauen und das kann dann auch noch ein cron-job erledigen.

***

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

