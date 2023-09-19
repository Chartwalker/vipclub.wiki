# Was ist work?

Während der TSC Level den Inhalt und den Umfang der Variablen in der config.h und config.mk vereinheitlich, geht es beim Thema `./work` gefolgt von einer Milestonenummer unstabiler Zwischenstände gegenüber dem stabilen Vorgänger, also eine laufende Nummer des Arbeitsverzeichnisses, die aber in einen Netzwerk am Ende des Tages fehlerfrei commitet und gepuscht werden und jeden neuen Tag einheitlich per pull wieder ausgecheckt werden und bestehen also meist nur kurze Zeit. Das sichert ab, daß am Ende des Tages immer eine Version vorhanden ist, die erst einmal sauber compiliert, heißt nicht fertig und heißt nicht fehlerfrei, heißt nur compiliert sauber.

Es sind also lokale Branches innerhalb einer Release, die halbwegs stabil arbeiten, aber nicht für jeden sichtbar sind. 

Da verstecken sich kleine "hello_button_tb.cc" und "hello_callback_tb.cc", um neue Testbench-Features zu testen, die dann vor dem finalen commit eines Milestone entweder für alle eingebaut oder für alle entfernt werden, anschließend wird der Milestone erhöht und mit Jahreswechsel auf 1 gesetzt, wobei 0 der Vorjahresstand wäre und alles andere befindet sich ja im Repository in der History. Dieses Jahr ging es nach zwei Jahren selbst verordneter Zwangspause wegen nervigen Tickets erst wieder im September los, was aber genug Zeit weiter am Entwurf zu arbeiten.

Mehr als Testfunktionen für Teilaspekte waren in der Entwurfsphase erstmal nicht nötig. 

# Was ist work9?

Mit work9 kommt die Datenbank-Schnittstelle und die PHP-Funktion zur Verwaltung von Balkonkraftwerken erstmals hinzu. 

## Motivation

Clubs haben zu aller erst Notlicht und damit Akku-Strombedarf, also muss man zuweilen wissen wie viel Strom verbraten werden kann bevor die Fete zu teuer wird oder bei leeren Akkus ausfällt. Damit ist nicht der Fluchtwege-Akku gemeint, der in den Fluchtwegelampen verbaut ist, ABER diese Akkus werden über den Photovoltaik (PV) Akku in der Nacht geladen und tagsüber von der PV geladen. Diese laufen bis zu 10h autark und dann ist es eh wieder hell.

Hier in der Planung sind 30KWp, davon je nach Sonnenstand 10-15KWp Warmwasser im Inselbetrieb und der Rest im Hybridbetrieb, weil ab 25KW und 70% KWp ein Einspeisemanagement zum Tragen kommt, was keiner, der rechnen kann wirklich haben will und der den Eigenverbrauch und damit den Nutzen der Anlage für einen selbst maximieren will. 

**Grund:** Es macht ja keinen Sinn für 7ct Strom einzuspeisen, den der Netzbetreiber für 29ct-40ct weiterverkauft und dann selbst für 29ct-40ct Strom wieder zu kaufen, wenn vor Sonnenaufgang oder auch eine Stunde später wieder Warmwasser benötigt wird. Also muss ein übergroßer Warmwasserspeicher beschafft werden, der erst einmal maximal aufgeladen wird, auch die Schichtung hydraulisch komplett abgeschaltet wird, bevor irgend ein Millwattchen eingespeist wird und dazu wird der Umrichter vom Netz solange abgetrennt bis der Ladevorgang abgeschlossen ist und dann über mehrere Zwischenstände wieder am Netz hochgefahren, aber auch erst wieder um den Akku zu laden, wenn er noch nicht voll ist. 

Gleiches gilt für den Akku am Hybridumrichter. Erst den Akku vollständig laden und balancieren bevor ein Milliwatt eingespeist wird. Das heißt der Akku muss so groß sein, daß er die Ladeströme aus der PV auch 100% verarbeiten kann, wobei ein Bleigel-Akku ja nur zu 20% entladen werden soll, da sonst die Lebensdauer schnell absinkt. 

Das heißt aber auch es braucht dann nur etwa 20% der sonstigen Ladezeit, die ist aber nichtlinear, falls man nicht mit Konstantstrom laden kann, also statt 16h nur 3-4h und das ist mit der durchschnittlichen Sonnenscheindauer und 70% Leistungsminderung bei Bewölkung realistisch zu schaffen. Der Rest kann gern eingespeist werden, aber da kommt man nicht mehr über die kritischen Grenzen von 25KW oder 70% installierten PV-Leistung. Problem sauber gelöst. 

Das PV/WW-Management wird realisiert ab work9. Lichteffekte, Zugangskontrolle, Gutscheine usw ist alles später dran.