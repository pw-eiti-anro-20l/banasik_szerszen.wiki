Plik urdf korzysta z rozszerzenia .xacro by byc bardzej czytelnym i by moc odnoscic sie do zewnetrznych plikow tekstowych. \
`  <xacro:property name="baseRadius" value="0.5" />` \
`  <xacro:property name="baseLength" value="0.6" />` \
`  <xacro:property name="LinkRadius" value="0.2" />` \
`  <xacro:property name="ToolRadius" value="0.1" />` \
`  <xacro:property name="toolLength" value="1" />` \
Na poczatku pliku pojawiaja sie stale. Maja one tylko znaczenie estetyczne i odpowiadaja za wyglad modelu, nie za jego parametry. \
`  <xacro:property name="yaml_file" value="$(find zad2)/param.yaml" />` \
`  <xacro:property name="param" value="${load_yaml(yaml_file)}"/>` \
`  <xacro:property name="tetha1" value="${param['tetha1']}" />` \
Parametry w notacji dh sa zczytywane z pliku .yaml. Jako ze robot ma 3 stawy parametrow tych jest 12. \
Model robota dostosuje sie do dowolnych wartosci tych parametrow. \
`  <link name="base_link">` \
`...` \
`  </link>` \
Link podstawowy ma charakterystyczny model by podstawa manipulatora byla widoczna. \
`<link name="link0.5">` \
`...` \
`  </link>` \
Pomiedzy podstawowymi linkami tj base, 1 ,2 ,3 wprowadzono linki posrednie. Dzieki nim wizualny model pozostaje ciagly przy dowolnych kombinacjach parametrow dh. \
Wprowadzenie posrednich linkow naturalnie laczylo sie z wprowadzeniem posrednich stawow. \
Odpowiadaja one naturalnemu sposobowi rysowania robota na podstawie parametrow dh. \
`  <joint name="joint1.5" type="fixed">` \
`    <parent link="link1"/>` \
`    <child link="link1.5"/>` \
`    <axis xyz="1 0 0"/>` \
`    <origin xyz="${a1} 0 0" rpy="${alpha1} 0 0"/>` \
`  </joint>` \
By przejsc np. z linka1 do linka2 najpierw przesuwamy os linjka1 o a1 wzdluz x i obracamy wokol x o alpha1. \
`  <joint name="joint2" type="continuous">` \
`    <parent link="link1.5"/>` \
`    <child link="link2"/>` \
`    <axis xyz="0 0 1"/>` \
`    <origin xyz="0 0 ${d2}" rpy="0 0 ${tetha2}"/>` \
`  </joint>` \
Nastepnie przesuwamy wzdluz nowej osi z o d2 i obracamy wokol nowej osi z o tetha2. \
W przypadku modelu z ruchomymi stawami zgdodnie z konwencja parametry alfa traktujemy jako stale a teta jako zmienne zwiazane z obrotem stawu. \
`  <material name="blue">` \
`    <color rgba="0 0 1 1"/>` \
`  </material>` \
Calosc robota stworzona jest z niebieskiego materialu. Charakteryzuje sie on tylko kolorem. \
`  <material name="red">` \
`    <color rgba="1 0 0 1"/>` \
`  </material>` \
Koncowka robocza dla rozroznienia jest w kolorze czerwonym. \
Projekt zawiera 2 pliki urdf. Roznia sie one tym ze jeden z nich ma wszystkie stawy zablokowane a drugi ma 3 swtawy ruchome.
