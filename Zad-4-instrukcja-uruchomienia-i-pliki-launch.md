## Informacje ogólne
Poniższy projekt ma na celu zastosowania interpolacji do "upłynniania" ruchu modelu robota w programie _Rviz_ oraz prezentowania interpolacji przekształceń układu współrzędnych.
## Uruchamianie
Po pobraniu wymaganych plików należy zainstalować pakiet korzystając z instrukcji:
```
$ catkin_make install
```
Następnie można przystąpić do uruchamiania poszczególnych elementów systemu. Węzły wymagane do pracy z systemem w tym projekcie, zawarte są w pliku _rviz.launch_, który można uruchomić komendą:
```
$ roslaunch zad4 rviz.launch
```
Następnie pozostałe elementy możemy uruchamiać osobno, bądź skorzystać z przygotowanego pliku _joint.launch_ uruchamianego komendą:
```
$ roslaunch zad4 joint.launch
```
W przypadku osobnego uruchamiania elementów systemu należy skorzystać z poniższych komend:\
* węzeł jint:
```
$ rosrun zad4 jint.py
```
* węzeł oint:
```
$ rosrun zad4 oint.py
```
Aby skorzystać z uruchomionego systemu, należy, w nowym terminalu, wyszukać dostępne serwisy komendą:
```
$ rosservice list
```
Po czym, jeśli znajduje się tam żądany serwis (_/jint_control_srv_ i/lub _/oint_control_srv_), możemy rozpocząć interpolację ruchu korzystając z poniższych przykładowych komend:
* dla jint:
```
$ rosservice call /jint_control_srv -- linear 1.0 -1.0 1.0 5.0
```
* dla oint:
```
$ rosservice call /oint_control_srv -- polynomial 1.0 2.0 0.0 -1.0 -2.0 -3.0 5.0
```
Wartości w wywołaniu serwisu odpowiadają kolejnością zmiennym zdefiniowanych w plikach srv. W celu uzyskania dalszych informacji zachęcamy do zajrzenia na stronę przeznaczoną plikom srv (odnośnik do strony znajduje się [tutaj](https://github.com/pw-eiti-anro-20l/banasik_szerszen/wiki/Zad-4-pliki-srv)). 
## Opis plików launch
### rviz.launch
Na początek definiowane są argumenty wywołania takie jak model robota, flaga gui oraz plik z konfiguracją _Rviz_.
```xml
<arg name="model" default="$(find zad4)/urdf/model.urdf.xacro"/>
<arg name="gui" default="true" />
<arg name="rvizconfig" default="$(find zad4)/rviz/display.rviz" />
```
Następnie argumenty model i gui przekształcane są w parametry uruchomienia węzłów systemu.
```xml
<param name="robot_description" command="$(find xacro)/xacro.py $(arg model)" />
<param name="use_gui" value="$(arg gui)"/>
```
Na koniec uruchamiane są węzły systemu. Wśród nich znajdują się _Rviz_ służący do wizualizacji robota, _robot_state_publisher_ liczący kinematykę prostą dla modelu robota oraz pojedyncze wywołanie publikacji zerowego położenia robota na temat _/joint_states_.
```xml
<node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" />
<node name="rviz" pkg="rviz" type="rviz" args="-d $(arg rvizconfig)" required="true" />
<node pkg="rostopic" type="rostopic" name="rostopic" args="pub joint_states sensor_msgs/JointState -- '[0, now, base_link]' '[joint1, joint2, joint3]' '[0.0,0.0,0.0]' '[]' '[]'"/>
```
### joint.launch
Plik joint.launch służy do jednoczesnego uruchomienia dwóch węzłów obsługujących wywołania serwisów zdefiniowanych w projekcie.
```xml
<node name="oint" pkg="zad4" type="oint.py" />
<node name="jint" pkg="zad4" type="jint.py" />
```