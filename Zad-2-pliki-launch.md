Pakiet zawiera 2 pliki launch\
Pierwszy o nazwie display.launch odpowiada za wyswietlenie modelu robota z zablokowanymi stawami.\
Drugi - control.launch uruchamia model robota z 3 ruchomymi stawami, kontrolowanymi przez joint-state-publisher.\
Oba launche maja bardzo podobna budowe.\
`  <arg name="model" default="$(find zad2)/urdf/model.urdf.xacro"/>`\
`  <arg name="gui" default="true" />`\
`  <arg name="rvizconfig" default="$(find zad2)/rviz/display.rviz" />`\
na poczatku definiowane sa argumenty.\
Argument model to plik .xacro opisujacy model robota do rviza\
Flaga gui ustawiona na true oznacza ze wyswietli sie interfejs graficzny joint-state-publishera.\
Pozwala on na wygodne obracanie stawami.\
Argument rvizconfig to zapisana konfiguracja programu rviz.\
Dzieki temu argumentowi model robota pojawi sie od razu w programie, bez potrzeby recznego dodawania.\
