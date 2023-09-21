# Willkommen - don't panic

I will write the code in english language, but I would like to write the documentation and the WIKI in german language. Today, there are a lot of modern ways to translate entire web pages with Google Translator in real time.

[In this respect, anyone can view this page on Google Translate in any other language.](https://github-com.translate.goog/Chartwalker/vipclub?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=de&_x_tr_pto=wapp)

Ich werde den Code in englischer Sprache verfassen, aber möchte die Doku und das WIKI in deutsch verfassen. 
Es gibt heute eine Menge moderne Möglichkeiten ganze Webseiten bei Google Translator in Echtzeit zu übersetzen.

[Insofern kann jeder diese Seite bei Google-Übersetzer in jeder anderen Sprache ansehen.](https://github-com.translate.goog/Chartwalker/vipclub?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=de&_x_tr_pto=wapp)


# Zielstellung

Der Großteil wird für private Anwender open source. 

Es wird aber auch Premium/Business-Module geben damit das Projekt finanziert werden kann. 

Zuerst die gute Nachricht - ich hasse Crippleware, also gibt es keine Crippleware, auch keine Zeitbeschränkungen, weil das nur die "Patch-Industrie" auf den Plan ruft, die neue Probleme schafft, also wird es in dem zugesicherten Grundumfang für den privaten Anwender funktionieren, wenn der private Anwender bereit ist die Software aktuell zu halten. Es wird angestrebt, daß die Updates automatisch erfolgen.

Altversionen werden lokal sicher auch ohne Updates weiter funktionieren, jedoch den FTP/Cloud/Datenbankzugriff gibt es nur für ein aktuelles System - das war die schlechte Nachricht, einfach aus Sicherheitsgründen und das ist doch dann schon wieder gut, also keine Panik - es wird passen, wenn es fertig ist.

## Quick-Log



***

* Das Projekt VipClub ist gerade im Aufbau, also bitte ich noch um etwas Geduld bis wenigstes 10% der endgültigen Funktionalität für die Version 0.2 realisiert sind und dann gibt es eine entsprechende MINOR-Version.

* Kompiliert wird die Software mit `source ./configure.sh` und dann `make`. Weitere Infos siehe akt. TSC Level 7 in der Sidebar.

* Bis es eine vorzeigbare, getestete GUI gibt, können schon durchaus noch 4 Wochen ins Land gehen, da ich wegen den nervigen "Tokens" mir Lust gründlich vergangen war überhaupt noch irgendwas in der opensource-Welt zu machen. Inzwischen ist der Wutanfall etwas abgeklungen, aber gut 2 Jahre Stillstand hat es verursacht - nicht mein Problem.

* Aus aktuellen Anlaß ist das Projekt VipCLub in der Timeline wieder mal vorgerückt und es werden zunächst die Änderungen an der 'configure.sh' eingebaut.

* Aktuell ist die Einbindung einer solaren Energieversorgung das vordringliche Thema für den Club und IoT eher später wichtig, aber die Bibliothek kann man ja schon mal machen und die Umstellung von C auf C++ war auch erforderlich, da in der Entwurfsphase die Notwendigkeit der Modularisierung klar erkennbar war und da hat C++ nun mal alle Trümpfe in einer Hand. 

Wenn ich mit C++ 1-2 Jahre weniger im Code suchen muss und damit eher fertig bin, dann sind in der Zeit die Rechner schon wieder, um ein ordentliches Stück schneller geworden, was vorher der Vorsprung von C  gegenüber C++ war und ich habe immer noch ein gut lesbares, modulares C++ Programm, also habe ich mich entschieden ALLES ohne Ausnahme in C++, BASH, PHP und MySQL zu realisieren. PHP macht die Benutzereingaben, bash die Installation und Konfiguration, MySQL die Ablage der Profile und C++ die Rechenarbeit und wenn es dann wirklich mal im C++ zu langsam geht, dann gib es C in den Memberfunktionen oder es wird dann eben von C was zeitkritisches statisch dazugelinkt oder es gibt getrennte Binaries über eine saubere Schnittstelle zu Programmteilen nur mit C-Funktionen.

* Aktuell wird mit UML entworfen und deswegen hier noch wenig Code zu sehen.

* Bei Anregungen und Wünschen sich einfach melden.

