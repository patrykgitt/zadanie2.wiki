# Pliki źródłowe
* src/zamiana.cpp

Konwersja wartosci DH do urdf.

* urdf/static.urdf

Model statyczny.
* urdf/dynamic.urdf

Model dynamiczny.
* rviz/my_robot.rviz

Plik konfiguracyjny rviz (do wizualizacji)
* launch/static.launch

Wizualizacja modelu statycznego.
* launch/dynamic.launch

Wizualizacja modelu dynamicznego.
# Diagram robota w urdf
![](http://i65.tinypic.com/oi7vc.jpg)
# Komunikacja
* Dynamiczny

![](http://i65.tinypic.com/2rfzyir.jpg)
* Statyczny

![](http://i66.tinypic.com/nmcl89.png)
# Uruchamianie
Model robota statycznego-należy użyć komendy 

> roslaunch zadanie2 static.launch 

Model robota ruchomego należy użyć komendy 

> roslaunch zadanie2 dynamic.launch 

Aby zamienić dh na urdf (RPY)
w katalogu catkin_ws (po zbudowaniu całego pakietu poleceniem catkin_make) wpisujemy polecenie:
> ./devel/lib/zadanie2/convert 