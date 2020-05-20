## Informacje ogólne
Poniższy projekt ma na celu zastosowania zadania kinematyki odwrotnej do obliczenia kątów obrotu stawów robota, w celu osiągnięcia zadanych położeń końcówki robota. Wyniki pracy systemu są wizualizowane w programie _Rviz_.
## Uruchamianie
Po pobraniu wymaganych plików należy zainstalować pakiet korzystając z instrukcji:
```
$ catkin_make install
```
Następnie można przystąpić do uruchamiania poszczególnych elementów systemu. Węzły wymagane do pracy z systemem w tym projekcie, zawarte są w pliku _rviz.launch_, który można uruchomić komendą:
```
$ roslaunch zad5 rviz.launch
```
Pozostałe elementy możemy uruchamiać osobno, bądź skorzystać z przygotowanego pliku _sys.launch_ uruchamianego komendą:
```
$ roslaunch zad5 sys.launch
```
W przypadku osobnego uruchamiania elementów systemu należy skorzystać z poniższych komend:
* węzeł oint:
```
$ rosrun zad5 oint.py
```
* węzeł ikin:
```
$ rosrun zad5 ikin.py
```
Aby skorzystać z uruchomionego systemu, należy, w nowym terminalu, wyszukać dostępne serwisy komendą:
```
$ rosservice list
```
Po czym, jeśli znajduje się tam żądane serwisy (_/oint_control_srv_ i _/oint_cyclic_srv_), możemy rozpocząć interpolację ruchu korzystając z poniższych przykładowych komend:
* dla ruchu po linii prostej:
```
$ rosservice call /oint_control_srv -- linear 1.0 2.0 0.0 -1.0 -2.0 -3.0 5.0
```
* dla ruchu cyklicznego:
```
$ rosservice call /oint_cyclic_srv -- eliptic 1.5 1.5 1.0 5.0 2
```
Wartości w wywołaniu serwisu odpowiadają kolejnością zmiennym zdefiniowanych w plikach srv. W celu uzyskania dalszych informacji zachęcamy do zajrzenia na stronę przeznaczoną plikom srv (odnośnik do strony znajduje się [tutaj](https://https://github.com/pw-eiti-anro-20l/banasik_szerszen/wiki/Zad-5-pliki-srv)).
## Opis plików launch
### rviz.launch
Na początek definiowane są argumenty wywołania takie jak model robota, flaga gui oraz plik z konfiguracją _Rviz_.
```xml
<arg name="model" default="$(find zad5)/urdf/model.urdf.xacro"/>
<arg name="gui" default="true" />
<arg name="rvizconfig" default="$(find zad5)/rviz/display.rviz" />
```
Następnie argumenty model i gui przekształcane są w parametry uruchomienia węzłów systemu.
```xml
<param name="robot_description" command="$(find xacro)/xacro.py $(arg model)" />
<param name="use_gui" value="$(arg gui)"/>
```
Serwer parametrów uzupełniany jest o parametry modelu:
```xml
<rosparam file="$(find zad5)/param/param.yaml" />
```
Na koniec uruchamiane są węzły systemu. Wśród nich znajdują się _Rviz_ służący do wizualizacji robota, _robot_state_publisher_ liczący kinematykę prostą dla modelu robota oraz pojedyncze wywołanie publikacji zerowego położenia robota na temat _/joint_states_.
```xml
<node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" />
<node name="rviz" pkg="rviz" type="rviz" args="-d $(arg rvizconfig)" required="true" />
<node pkg="rostopic" type="rostopic" name="rostopic" args="pub joint_states sensor_msgs/JointState -- '[0, now, base_link]' '[joint1, joint2, joint3]' '[0.0,0.0,0.0]' '[]' '[]'"/>
```
### sys.launch
Plik sys.launch służy do jednoczesnego uruchomienia węzła obsługującego wywołania serwisów oraz węzła wykonującego odwrotne zadanie kinematyki.
```xml
<node name="oint" pkg="zad5" type="oint.py" />
<node name="ikin" pkg="zad5" type="ikin.py" />
```