Plik urdf korzysta z rozszerzenia .xacro by byc bardzej czytelnym i by moc odnoscic sie do zewnetrznych plikow tekstowych. \
`  <xacro:property name="baseRadius" value="0.5" />` \
`  <xacro:property name="baseLength" value="0.6" />` \
`  <xacro:property name="LinkRadius" value="0.2" />` \
`  <xacro:property name="ToolRadius" value="0.1" />` \
`  <xacro:property name="toolLength" value="1" />` \
Na poczatku pliku pojawiaja sie stale. Maja one tylko znaczenie estetyczne i odpowiadaja za wyglad modelu, nie za jego parametry. \
`  <xacro:property name="yaml_file" value="$(find zad2)/param.yaml" />` \
`  <xacro:property name="param" value="${load_yaml(yaml_file)}"/>` \
`  <xacro:property name="teta1" value="${param['teta1']}" />` \
Parametry w notacji dh sa zczytywane z pliku .yaml. Jako ze robot ma 3 stawy parametrow tych jest 12. \
Model robota dostosuje sie do dowolnych wartosci tych parametrow. \
`  <link name="base_link">` \
`    <visual>` \
`      <geometry>` \
`        <cylinder radius="${baseRadius}" length="${baseLength}"/>` \
`      </geometry>` \
`      <material name="blue"/>` \
`    </visual>` \
`  </link>` \
Link podstawowy ma charakterystyczny model by podstawa manipulatora byla widoczna. \
