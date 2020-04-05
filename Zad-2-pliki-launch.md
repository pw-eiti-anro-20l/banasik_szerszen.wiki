Pakiet zawiera 2 pliki launch\
Pierwszy o nazwie display.launch odpowiada za wyswietlenie modelu robota z zablokowanymi stawami.\
Drugi - control.launch uruchamia model robota z 3 ruchomymi stawami, kontrolowanymi przez joint-state-publisher.\
Oba launche maja bardzo podobna budowe.\
`  <arg name="model" default="$(find zad2)/urdf/model.urdf.xacro"/>`\
`  <arg name="gui" default="true" />`\
`  <arg name="rvizconfig" default="$(find zad2)/rviz/display.rviz" />`\
na poczatku definiowane sa argumenty.\
model to plik 