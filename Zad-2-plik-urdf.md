Plik urdf korzysta z rozszerzenia .xacro by byc bardzej czytelnym i by moc odnoscic sie do zewnetrznych plikow tekstowych.
```xml
  <xacro:property name="baseRadius" value="0.5" />
  <xacro:property name="baseLength" value="0.6" />
  <xacro:property name="LinkRadius" value="0.2" />
  <xacro:property name="ToolRadius" value="0.1" />
  <xacro:property name="toolLength" value="1" />
```
Na poczatku pliku pojawiaja sie stale. Maja one tylko znaczenie estetyczne i odpowiadaja za wyglad modelu, nie za jego parametry.
```xml
  <xacro:property name="yaml_file" value="$(find zad2)/param.yaml" />
  <xacro:property name="param" value="${load_yaml(yaml_file)}"/>
  <xacro:property name="roll1" value="${param['roll1']}" />
```
Parametry w notacji odpowiedniej dla urdf sa zczytywane z pliku .yaml. Jako ze robot ma 3 stawy parametrow tych jest 18. \
Model robota dostosuje sie do dowolnych wartosci tych parametrow.
```xml
  <link name="base_link">`
  ...
  </link>`
```
Link podstawowy ma charakterystyczny model by podstawa manipulatora byla dobrze widoczna.
```xml
  <link name="link0">
     <visual>
      <geometry>
        <cylinder radius="${LinkRadius}" length="${pow((pow(x1,2)+pow(y1,2)+pow(z1,2)),0.5)}"/>
      </geometry>
      <origin xyz="${x1/2} ${y1/2} ${z1/2}" rpy="${-atan2(y1,z1)} ${atan2(x1,z1)} 0"/>
      <material name="blue"/>
    </visual>
  </link>
```
Linki robota reprezentowane sa przez walce.\
Dlugisc, polozenie i obrot dostosowuja sie do parametrow modelu, by stworzyc spojne ramie manipulatora.\
```xml
  <joint name="joint1" type="continuous">
    <parent link="link0"/>
    <child link="link1"/>
    <axis xyz="0 0 1"/>
    <origin xyz="${x1} ${y1} ${z1}" rpy="${roll1} ${pitch1} ${yaw1}"/>
  </joint>
```
Jointy robota obracaja sie wokol osi z i sa ulokowane zgodnie z parametrami rpy oraz xyz.\
```xml
  <material name="blue">
    <color rgba="0 0 1 1"/>
  </material>
```
Calosc robota stworzona jest z niebieskiego materialu. Charakteryzuje sie on tylko kolorem.
```xml
  <material name="red">
    <color rgba="1 0 0 1"/>
  </material>
```
Koncowka robocza dla rozroznienia jest w kolorze czerwonym. \
Projekt zawiera 2 pliki urdf. Roznia sie one tym ze jeden z nich ma wszystkie stawy zablokowane a drugi ma 3 swtawy ruchome.
