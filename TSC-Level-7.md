## Quick-Log

* **18.09.2023 - Level 7** 
* KURZFASSUNG: ab TSC Level 7 gibt es nur noch C++ und gtkmm-4.0 und PHP mit MySQL, kein KDE Neon, kein direkter deb-Support kein Python. deb Pakete werden aus ARCH-Paketen erzeugt und die haben feste Mindestanforderungen an die Bibliotheken und Tools, insbesondere die Entwicklerpakete, also wenn man auch eine tagesaktuelle Doku haben will.
* Letzte Woche habe ich den KDE Neon Rechner rausgekickt, weil das Ugrade auf gtkmm-4.0 überhaupt nicht funktioniert hat. Der Rechner läuft jetzt auf Majaro Linux in der ARCH-Welt, ist soweit mit allen Tools und neuesten Bibliotheken bestückt, läuft sehr stabil und von dem aus schreibe ich gerade. Das ist nach einigen Neustarts wegen vielen Updates zeitaufwändig und etwas hakelig, aber dann, wenn es erstmal alles installiert ist ein ganz anderes arbeiten - sehr flüssig, reicht zwar auch nicht an OpenSuSE ran, aber immer noch besser als alle Debian-Systeme mit ihrer nie zufriedenstellenden "Abhängigkeitsreligion" und davon haben sich die ARCH-Linux freigemacht und immer die neuestens Bibliotheken drin und schleppen den alten Mist garnicht erst mit. Das setzt zwar jetzt die Entwickler und Paketbauer mächtig unter Druck, aber so ist nun mal das Leben, es ist ein Fluß, also auch die Programmierleben ein Fluß und wer will schon alte Software mit ihren Macken pflegen - eben! 

* Warum ist das so ein Problem?  Nun bei alten Bibliotheken gibt es  viele "geisterhafte Fehler", die man aufwändig suchen muss, die Fehler passieren, aber deren Herkunft bleibt über Jahre unklar (Speicherlecks?), es fühlt sich an als spukt es im System, aber es ist nicht provozierbar, nur der Fehler schaut eben mal kurz vorbei und ist dann wieder weg, wie aktuell im Opera-Browser sehr schön zu beobachten ist. Wo auf einmal im privaten Modus das GeoClue anspringt und keiner sagen kann warum? Hä?

* **10.09.2023 - Level 3** 
* Es gab einige Grundsatzentscheidungen in der Level 3. Den Support für Glade habe ich entfernt. Es läuft einfach nicht wirklich rund und wenn Glade erst einmal gründlich durch einander geraten ist, dann ist es schwer da Fehler zu finden. Der ursprünlich geplane Support für Python fällt aus, weil die Art der Fehlerbehandlung und die Performance nicht passt. Dafür gibt es nun einen Support für den Raspberry Nano und diverse WLAN-Cntroller für DMX als dezentrale Mess- und Überwachungseinheit ohne viel Verdrahterei.

* Es ist leider amtlich das Cygwin in der bekannten Form nicht mehr unter Windows7 laufen wird, also alles mit Windows10 gebaut werden muss, aber weiter in der Hoffnung auf Windows7 lauffähig zu sein. Cygwin ist essentiell für Windowsnutzer und bleibt weiter wichtig, also war die Aufgabe die zwei verbleibenden Entwicklungsrechner mit Windows10 mit neuer Cygwin-Installation zu versehen, dann je einen Rechner mit KDE Neon und einen Rechner mit Opensuse auszustatten und alles das neue Level3 vom TSC-Tool zu aktualisieren, wie es bei volarodeo bereits angefangen wurde.

* Aktuell wird noch viel mit UML entworfen, was nicht online passiert und wieder mal unter Windows 10 nicht starten will, also wieder mal ein Linuxsystem aushelfen muss. Es wird entworfen und noch wenig implementiert, denn 80% ist Entwurfsarbeit und 20% coden, aber der Code kommt die nächsten Wochen noch hier an.

* Es hat sich auch nicht bewährt mit allzu viel Tricks und Funktionen das TSC-Script zu kürzen, sondern oben wird alles einmal für das Zielsystem gesetzt und dann nach unten hin nur noch verknüpft und ausgegeben. Das geht sehr schnell ist sehr gut zu debuggen und bei allen neuen Projekte wird auf dem aktuellen Level aufgebaut. 

* Das heißt die Makefiles sind alle nur für das aktuelle Verzeichnis zuständig, rufen aber die darunter liegenden Ebenen  per .PHONY Targets auf. Folgende .PHONY Targets gibt es ab Level 3. Es wird erst später versucht auch die Makefile automatisch zu generieren, aber ob das durchgängig gelingt ist fraglich, weil doch nicht viel gleich ist und mergen mit Makefile.in entsprechend fehleranfällig. Das lasse ich mal lieber sein. PHONY's die noch nicht fertig sind geben kein Echo, aber auch keine Fehlermeldung. Problem ist oft bei doc, daß auf manchen System kein dot oder webdot bzw Latex installiert ist und dann die Doku nicht optimal aussieht. Ich empfehle unter Windows XAMMP zu installieren und die Online-Doku zu nutzen - das erspart viel Installationsstress. Den Tomcat besser ausgeschaltet lassen und die Erweiterung gd in der php.ini im XAMPP einschalten, sonst sieht man keine oder nur sehr wenige Grafiken. Das ist auch neu im Level 3.

> * **all** - baut einfach alles in einem Durchlauf für den aktuellen Host, Tests werden in Log-files geschrieben. (Standard)
> * **clean** - räumt auf
> * **docs** - erstellt mit Doxygen und Scripten eine Dokumentation
> * **clis** - compiliert die Konsolenanwendungen
> * **guis** - compiliert die graphischen Benutzeroberflächen
> * **cgis** - compiliert und überträgt die Serverdateien in ein Uploadverzeichnis und aktualisiert die Datenbanken. Den Rest erledigt Ansible.
> * **distclean** - räumt auf zum Paketbau
> * **distrib** - baut alle Pakete (u.U. sehr zeitaufwendig)
> * **libs** - baut alle Bibliotheken und kopiert diese in das Wurzelverzeichnis der Bibliotheken ./lib (ohne s) bezogen auf die Projek-Root.
> * **includes** - kopiert alle Header-Files relativ zum Binry an die spätere Position - hier ./include (ohne s) bezogen auf die Projek-Root.
> * **tests** - baut die Testbenches und die Debugversionen. Testbenches werden bei clean und distclean gelöscht und nicht jedesmal neu gebaut und haben ein _tb nach dem Namen, analog die _dbg für die Debugversionen - früher war es ein Präfix - hat sich aber nicht wirklich bewährt - man sucht dann wieder erst mal - so steht alles zusammen, was zusammen gehört.

* Die TSC-Levelnummer wird dann auch in die config.h und config.mk übernommen damit eine spätere Anwendung selbst prüfen kann nicht mit veralteten configure.sh scripts gebaut oder modifiziert worden zu sein und das ist wichtig weil der Pfad der Quellen und Binaries bei allen gleichen leveln auch gleich ist und aus Stabilitätsgründen hart einkompliert wird. Die Quellen befinden sich alle unter src und bei make wird das header-file relativ zum Binary genau so angeordnet wie es später im installierten System auch wäre. Auf diese Weise wird ein altes Problem gefixt, daß der Paketbau und Test stark abhängig vom Bildhost war. Damit brauchen wir zum Paketbau keine Virtualisierung wie docker und co und unter Cygwin fühlt sich alles wie unter Linux an. "Die Illusion einer Ordnung soll nicht grundlos zerstört werden" - sagt die DIN-VDE - der beste Satz in der ganzen Normensammlung, fast wie bei Goethe. :-)

* Somit ist für die Zukunft auch abgesichert, daß alles was open-source ist und bleibt mit voll funktionsfähigen headerfile ausgestattet ist, die eine open source Erweiterung ermöglicht gegen alle plugins sauber zu kompilieren, die Teile, die nicht open source sind, aber in Binärform der Allgemeinheit zur Verfügung stehen sollen und diese Plugins wiederum in drei Varianten community-stable, community-devel für Privatanwender und Studenten ohne Support, jedoch mit allen sinnvoll nutzbaren Basisfunktionalitäten, denn ich mag ja auch keine verkrüppelten Anwendungen, also mute ich das auch niemand zu, denn ihr wisst "Karma is a bitch".

* Die Basisfunktionalität soll für den Privatanwender (B2C) ohne Leidensdruck und ohne Zeitbeschränkungen voll nutzbar sein. Ich will aber nicht, daß gewerbliche Anwender die Software als ihre Assets verkaufen und wir dann als Community den ständigen Aufwand und den Ärger auf unserer Seite haben. Unsere Lebenszeit ist beschränkt und es muss einen Energieausgleich geben. Die Community-Versionen haben nun mal das Potential schnell in der Funktionalität zu wachsen und die um ein Vielfaches aufwändigeren Funktionalitäten, die nur gewerbliche Nutzer brauchen würde 10% weitere Funtionälität haben, aber 90% unserer Zeit in Anspruch nehmen, wie zum Beispiel alles was Lagerhaltung, Wartungsintervalle, "self-care" und "shop-systeme" betrifft. Das braucht der Privatanwender alles nicht, macht aber ernormen Aufwand und das geht nicht gratis.

* Also braucht es später die stable-premium für gewerbliche Anwender mit Support und erweiterter Funktionalität für B2B im ISO9000-Context.

* Ergo musste die Makefile-Hierarchie und die Lage der gui-Quellen auch nachgezogen werden, weil sich das bewährt hatte, weil es einfach nur noch zwei Befehle braucht, um alles neu zu bauen und das kann dann auch noch ein cron-job erledigen.

Autoconf und anderer Krampf, der einem schnell über den Kopf wächst, wird hier nicht eingebaut. Das Script `./configure.sh` liest Systemvariablen und vordefinierte Anfangzustände aus und erzeugt günstige Startwerte, optimale Parameter und alle default Werte, da dann die Anwendung später überschreiben kann, aber erstmal alles wohldefiniert startet.

Die Bezeichner sind von links (abstrakt und allgemein) nach rechts (konkret und detailiert) geordnet und kommentiert. Auf diese Weise ergibt sich bei alphabetischer Sortierung auch eine sachliche Ordnung. 

Die `./configure.sh` baut auch zwei Files und zwar ein `./src/config.mk` welches in alle Makefiles und ein `./src/config.h` was in alle Toplevel-Headerfiles eingebunden wird und die Plattformabhängigkeiten behandelt, die glib nicht ohne etwas Hilfe selbst klären kann, also falls überhaupt mal Probleme auftreten sollte. Die Header-Files werden durch das Makefile in das spätere include-Verzeichnis kopiert.

Außerdem wird nebenbei das `spec-File` für die yast/rpm-Welt und das `snapcraft.yaml` für die snap/deb-Welt erzeugt. 

Sollte es notwendig werden irgend etwas plattformabhängiges anzupassen, dann nur in der `./configure.sh` und dies bewirkt die Änderungen an allen Stellem im Quelltextbaum und wenn nicht passieren sollte, dann ist es meine Aufgabe die Quellen so anzupassen, daß die `./configure.sh` diese Unterschiede genau nur dort behandelt, wo es wirklich notwendig ist und nicht global. Die fertige Anwendung steht dann wieder im `./install` Ordner und kann dann mit tar und gzip gepackt werden

* **11.08.23** Ich habe das `./configure.sh` im Projekt erheblich erweitert und werde dies auch in die anderen Projekte später ebenso einbauen.

