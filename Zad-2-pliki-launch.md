Pakiet zawiera trzy pliki launch\
Pierwszy o nazwie display.launch odpowiada za wyświetlenie modelu robota z zablokowanymi stawami.\
Drugi - control.launch uruchamia model robota z 3 ruchomymi stawami, kontrolowanymi przez joint-state-publisher.\
Trzeci - dh2rpy.launch odpowiada za proste uruchomienie programu do przeliczania parametrów DH.
Dwa pierwsze launche mają bardzo podobną budowę.
```xml
  <arg name="model" default="$(find zad2)/urdf/model.urdf.xacro"/>
  <arg name="gui" default="true" />
  <arg name="rvizconfig" default="$(find zad2)/rviz/display.rviz" />
```
Na początku definiowane są argumenty.\
Argument _model_ to plik .xacro opisujący model robota do rviza\
Flaga _gui_ ustawiona na true oznacza, że wyświetli się interfejs graficzny joint-state-publisher.\
Pozwala on na wygodne obracanie stawami.\
Argument _rvizconfig_ to zapisana konfiguracja programu rviz.\
Dzięki temu argumentowi model robota pojawi się od razu w programie, bez potrzeby ręcznego dodawania.
```xml
  <param name="robot_description" command="$(find xacro)/xacro.py $(arg model)" />
```
Plik .xacro jest przetwarzany na parametr zrozumiały dla rviza.
```xml
  <param name="use_gui" value="$(arg gui)"/>
```
Tworzony jest parametr dla joint-state-publishera.
```xml
  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher" />
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher" />
  <node name="rviz" pkg="rviz" type="rviz" args="-d $(arg rvizconfig)" required="true" />
```
Uruchamiane są 3 nody, których współpracę najlepiej opisuje graf.\
\
![rosgraph](https://user-images.githubusercontent.com/48260452/78871012-5543e100-7a47-11ea-869c-b985ab5b7267.png)\
Rviz posture robota odczytuje z topicu tf. Na tym topicu pisze robot_state_publisher.\
Sa tam wiadomosci opisujace dokladnie wszelkie parametry robota.\
Aktualizowane sa one na podstawie opisu stanow stawow w topicu Joint_states.\
Joint state publisher pisze do topicu Joint_states.\
\
Trzeci plik launch tworzy argumenty wywołania programu _dh2rpy.py_, które domyślnie wskazują na lokalizację pakietu o nazwie "_zad2_". Argumenty te można nadpisać podczas uruchamiania.
```xml
<arg name="infile" default="$(find zad2)/dh.txt"/>
<arg name="outfile" default="$(find zad2)/param.yaml"/>
```
Następnie, korzystając z powyższych argumentów, uruchamiany jest program _dh2rpy.py_.
```xml
<node name="dh2rpy" pkg="zad2" type="dh2rpy.py" required="true" output="screen" args="$(arg infile) $(arg outfile)"/>
```
Proces zamyka się automatycznie po zakończeniu pracy.