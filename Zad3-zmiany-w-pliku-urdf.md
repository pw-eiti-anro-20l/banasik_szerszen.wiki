Model manipulatora w zadaniu 2 miał stawy typu continuous. Oznaczało to że mogły się one kręcić\
w pełnym zakresie od -180 do 180 stopni.
Na potrzeby zadania 3 zostały one zastąpione przez stawy typu revolute.
```xml
  <joint name="joint1" type="revolute">
    <parent link="link0"/>
    <child link="link1"/>
    <axis xyz="0 0 1"/>
    <limit effort="1000.0" lower="${-3.14-theta1}" upper="${3.14-theta1}" velocity="0.5"/>
    <origin xyz="${x1} ${y1} ${z1}" rpy="${roll1} ${pitch1} ${yaw1}"/>
  </joint>
```
Różnią się one od continuous jedną linijką:
```xml
   <limit effort="1000.0" lower="${-3.14-theta1}" upper="${3.14-theta1}" velocity="0.5"/>
```
Współczynniki effort i velocity związane są z dynamiką robota i w przyjętym podejścu,\
gdzie zadajemy położenia stawów nie są one istotne. Trzeba jednak przypisać im jakąś wartość.\
Stałe lower i upper oznaczają maksymalny górny i dolny kąt obrotu stawu. By model działał\
poprawnie dla dowolnego początkowego położenia stawu ograniczenia te są związane ze stałymi\
tetha z opisu w notacji dh.\
\
Pierwszy staw zachował możliwość obrotu w pełnym stopniu:
```xml
<limit effort="1000.0" lower="${-3.14-theta1}" upper="${3.14-theta1}" velocity="0.5"/>
```
Zasadę ilustruje rysunek:
![joint1](https://user-images.githubusercontent.com/48260452/79632978-e9f2c100-8162-11ea-9add-bbc9bb8af4fe.png)
Drugi staw obraca się w zakresie od 0 do 180 stopni:
```xml
<limit effort="1000.0" lower="${-3.14-theta2}" upper="${-theta2}" velocity="0.5"/>
```
![joint2](https://user-images.githubusercontent.com/48260452/79633097-8fa63000-8163-11ea-846e-73abed981134.png)
Trzeci staw obraca się od -135 do 135 stopni:
```xml
<limit effort="1000.0" lower="${-2.35-theta3}" upper="${2.35-theta3}" velocity="0.5"/>
```
![joint3](https://user-images.githubusercontent.com/48260452/79633111-ae0c2b80-8163-11ea-89b0-8d64c5f5ffd1.png)