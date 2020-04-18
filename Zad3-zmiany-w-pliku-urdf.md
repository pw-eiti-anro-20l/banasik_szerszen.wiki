Model manipulatora w zadaniu 2 miał stawy typu continuous. Oznaczało to że mogły się one kręcić\
w pełnym zakresie od -180 do 180 stopni.
Na potrzeby zadania 3 zostały one zastąpione przez stawy typu revolute.\
```xml
  <joint name="joint1" type="revolute">\
    <parent link="link0"/>\
    <child link="link1"/>\
    <axis xyz="0 0 1"/>\
    <limit effort="1000.0" lower="${-3.14-theta1}" upper="${3.14-theta1}" velocity="0.5"/>\
    <origin xyz="${x1} ${y1} ${z1}" rpy="${roll1} ${pitch1} ${yaw1}"/>\
  </joint>\
```
