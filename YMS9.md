# Was ist YMS?

Während der TSC Level den Inhalt und den Umfang der **Variablen** in der `config.h` und `config.mk` vereinheitlicht, geht es beim Thema `./YMS<nnnn>.<mmmm>` Verzeichnisname, gefolgt von einer Milestonenummer, gefolgt von einer Release-Nummer ohne das Arbeitsverzeichnis umzubenennen, um unstabile Zwischenstände gegenüber dem stabilen Vorgänger `<nnnn-1>`, also eine laufende Nummer des Arbeitsverzeichnisses bezogen auf die Funktionalität und die Dokumentation, was aber in einen Netzwerk am Ende des Tages fehlerfrei compiliert und dann gepuscht wird und jeden neuen Tag einheitlich per `pull` wieder ausgecheckt wird und besteht also meist nur kurze Zeit. Gleiche Milestonenummer und Push sichert auf allen Rechner einen gleichen Stand. Dieser Stand wird in den frühen Morgenstunden per cronjob und Samba auch bei Windows spätestens beim Hochfahren auf alle Rechner gespiegelt.

Das sichert ab, daß am Ende des Tages immer eine Version vorhanden ist, die erst einmal sauber compiliert, heißt nicht fertig und heißt nicht fehlerfrei, heißt nur compiliert sauber und die Außenwelt wird nicht mit commits beglückt, die nicht sauber compilieren.

Es sind also lokale Branches innerhalb einer Release mit gleicher Doku und gleiche Funktionalität, die halbwegs stabil arbeiten, aber über den Tag nicht für jeden sichtbar sind. 

Da verstecken sich kleine "hello_button_tb.cc" und "hello_callback_tb.cc", um neue Testbench-Features zu testen, die dann vor dem finalen commit eines Milestone entweder für alle eingebaut oder für alle entfernt werden, anschließend wird der Milestone erhöht und mit Jahreswechsel wieder auf 1 gesetzt, wobei 0 der Vorjahresstand wäre und alles andere befindet sich ja im Repository in der History. Dieses Jahr ging es nach zwei Jahren selbst verordneter Zwangspause wegen nervigen Tickets erst wieder im September los, was aber genug Zeit gab weiter am Entwurf zu arbeiten. Mehr als Testfunktionen für Teilaspekte waren in der Entwurfsphase erstmal nicht nötig. 

# Was ist YMS1-YMS8?

YMS1 bis YMS8 waren Übergangszustände der Entwurfsarbeiten von vor 2 Jahren, um jetzt von gtk auf gtkmm und von c auf c++ umzustellen. Das ist weitgehend abgeschlossen. Nun muss nur noch der Testcode von c auf c++ umgebaut werden, aber erst einmal nur, was im neuen Systen auch wieder gebraucht wird und das wird im jeweiligen Konstruktor verpackt. Deswegen konnte das erstmal auf der c-Ebene alles gelöscht werden.

# Was ist YMS9?

Mit YMS9 kommt die Datenbank-Schnittstelle und die PHP-Funktion zur Verwaltung von Balkonkraftwerken erstmals als Implementation hinzu. 

## Motivation für YMS9

Kinos und Clubs haben zu allererst mal Notlicht zu gewährleisten bevor irgend ein Gast den Raum betreten darf. Das ist das Erste, was ein Filmvorführer zu kontrollieren hat, anschließend kommt die USV für die EDV, Brandmeldeanlage und das Entrauchungssystem dran. Ich habe in meiner Lehrzeit als Filmvorführer mein Taschengeld aufgebessert.

Kinos und Clubs haben also massiven Akku-Strombedarf, also muss man zuweilen wissen wie viel Strom verbraten werden kann bevor die Fete zu teuer wird oder bei leeren Akkus ausfällt. 

Damit ist nicht der Fluchtwege-Akku gemeint, der in den Fluchtwegelampen verbaut ist, ABER diese Akkus werden über den Photovoltaik (PV) Akku in der Nacht auch geladen und tagsüber von der PV wieder geladen. Diese Akkus laufen selbst bei leeren PV-Akkus weitere 10h autark weiter und dann ist es eh wieder hell.

Hier in der Planung sind 30KWp Solar und 60KW Akku, davon je nach Sonnenstand 10-15KWp Warmwasser mit 20KW Speicher doppelt elektronisch überwacht mit Vorlauf nahe 90Grad im Inselbetrieb und der Rest im Hybridbetrieb, weil ab 25KW und 70% KWp ein sperriges, invasives Einspeisemanagement mit 5G-Funkhölle zum Tragen kommt, was keiner will, der gesund bleiben will und rechnen kann und der den Eigenverbrauch und damit den Nutzen der Anlage für einen selbst maximieren will. Es gibt da noch paar Sahnestücke obendrauf - dazu später.

**Grund:** Es macht ja keinen Sinn für 7ct Strom einzuspeisen, den der Netzbetreiber für 29ct-40ct weiterverkauft und dann selbst für 29ct-40ct Strom wieder zu kaufen, wenn vor Sonnenaufgang oder auch eine Stunde später wieder Warmwasser benötigt wird. 

Also muss ein übergroßer Warmwasserspeicher beschafft werden, der erst einmal maximal aufgeladen wird, auch die Schichtung hydraulisch komplett abgeschaltet wird um die maximale Temperatur zu erreichen damit am frühen Morgen mindestens noch 70Grad Vorlauf gesichert ist, weil per Zumischer kann es jederzeit kälter werden. bevor irgend ein Millwattchen eingespeist wird und dazu wird der Umrichter vom Netz solange abgetrennt bis der WW-Ladevorgang abgeschlossen ist und dann über mehrere Zwischenstände wieder am Netz hochgefahren, aber auch erst wieder um den Akku zu laden, wenn er noch nicht voll ist. 

Gleiches gilt für den Akku am Hybridumrichter. Erst den Akku vollständig laden und balancieren bevor ein Milliwatt eingespeist wird. Das heißt der Akku muss so groß sein, daß er die Ladeströme aus der PV auch 100% verarbeiten kann, wobei ein Bleigel-Akku ja nur zu 20% entladen werden soll, da sonst die Lebensdauer schnell absinkt. 

Das heißt aber auch es braucht dann nur etwa 20% der sonstigen Ladezeit, die ist aber nichtlinear, falls man nicht mit Konstantstrom laden kann, also statt 16h nur 3-4h und das ist mit der durchschnittlichen Sonnenscheindauer und 70% Leistungsminderung bei Bewölkung realistisch zu schaffen. Der Rest kann gern eingespeist werden, aber da kommt man nicht mehr über die kritischen Grenzen von 25KW oder 70% installierten PV-Leistung. Problem sauber gelöst. 

Das PV/WW-Management wird realisiert ab work9. Lichteffekte, Zugangskontrolle, Gutscheine usw ist alles später dran.