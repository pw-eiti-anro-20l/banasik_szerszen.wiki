## Informacje ogólne
Poniższy projekt ma na celu zastosowanie prostego zadania kinematyki do obliczenia położeń stawów manipulatora względem układu współrzędnych podstawy i wykorzystaniu tych położeń do wizualizacji robota w programie _Rviz_ w środowisku ROS.  
## Instrukcja uruchomienia
Po pobraniu wymaganych plików z repozytorium i umieszczeniu ich w katalogu roboczym ROS, należy uruchomić podstawowy segment systemu poprzez uruchomienie rviz.launch. 
```
$ roslaunch zad3 rviz.launch
```
Wynikiem powinno być otwarcie dwóch okien: Rviz oraz joint_state_publisher. W oknie Rviz powinien być widoczny niedziałający model robota. W zakładce "Displays" znajdują się trzy modele wizualizacji: _RobotModel_, _kdl_dkin_ oraz _nokdl_dkin_. Domyślnie wszystkie są włączone. Widoczność modeli można kontrolować za pomocą przycisków znajdujących się na prawo od nazwy.

Aby "ożywić" model robota można:
1. Wykorzystać plik pub.launch do uruchomienia wszystkich programów publikujących położenie robota.
```
$ roslaunch zad3 pub.launch
```
2. Włączać programy osobno, pamiętając aby wcześniej uaktualnić serwer parametrów. Wszystkie przydatne komendy zapisano poniżej:

_uaktualnienie serwera parametrów:_
```
$ roscd zad3
$ rosparam load param/param.yaml
```
_uruchomienie kdl_dkin_
```
$ rosrun zad3 kdl_dkin.py
```
_uruchomienie nokdl_dkin_
```
$ rosrun zad3 nokdl_dkin.py
```
_uruchomienie modelu robota_
```
$ rosrun robot_state_publisher robot_state_publisher
```
## Opis plików launch
### Plik rviz.launch
Plik rviz.launch służy do szybkiego uruchomienia aplikacji _Rviz_ z właściwymi ustawieniami oraz programu _Joint state publisher_.

Jako argumenty wczytane zostają plik .xacro reprezentujący model robota, oraz plik ustawień display.rviz. Dodatkowo flaga _gui_ zostaje ustawiona na wartość _true_.
```xml
<arg name="model" default="$(find zad3)/urdf/model.urdf.xacro"/>
<arg name="gui" default="true" />
<arg name="rvizconfig" default="$(find zad3)/rviz/display.rviz" />
```
Następnie opis robota tłumaczony jest na parametr zrozumiały przez aplikację _Rviz_. Argument _use_gui_ odpowiada za wyświetlanie interfejsu graficznego programu _Joint state publisher_.
```xml
<param name="robot_description" command="$(find xacro)/xacro.py $(arg model)" />
<param name="use_gui" value="$(arg gui)"/>
```
Na koniec włączane są program _Joint state publisher_ oraz _Rviz_. Aplikacja _Rviz_ otrzymuje status _required=true_ co oznacza, że zamknięcie tej aplikacji spowoduje zakończenie działania programów ujętych w pliku rviz.launch.
```xml
<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher" />
<node name="rviz" pkg="rviz" type="rviz" args="-d $(arg rvizconfig)" required="true" />
```

### Plik pub.launch
Plik pub.lauch odpowiada za jednoczesne uruchomienie trzech programów publikujących położenia stawów robota używane przy wyświetlaniu jego modelu w programie _Rviz_.

Początkowo serwer parametrów zostaje uaktualniony o parametry zawarte w pilku _param.yaml_.
```xml
<rosparam file="$(find zad3)/param/param.yaml" />
```
Następnie włączane są programy _robot_state_publisher_, _kdl_dkin_ oraz _nokdl_dkin_ publikujące wiadomości o położeniach poszczególnych stawów robota.
```xml
<node name="kdl_dkin" pkg="zad3" type="kdl_dkin.py" />
<node name="nokdl_dkin" pkg="zad3" type="nokdl_dkin.py" />
<node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher" />
```