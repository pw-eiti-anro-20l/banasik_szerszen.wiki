## JintControl
Plik _JintControl.srv_ definiuje typy danych używane w komunikacji z węzłem implementującym serwis _jint_control_srv_.
```
string mode
float64 theta1
float64 theta2
float64 theta3
float64 time
---
string message
```
Użytkownik wywołując obsługę musi wypełnić pola:\
**_mode_** - tryb interpolacji (do wyboru 'linear' - interpolacja liniowa, 'polynomial' interpolacja wielomianowa),\
**_thetai_** - żądane końcowe względne położenie kątowe i-tego ramienia,\
**_time_** - czas, w ciągu którego ma zostać wykonana interpolacja.\
\
W odpowiedzi serwis wysyła wiadomość typu _string_ zawierającą informację dotyczącą powodzenia wykonanej interpolacji.
## OintControl
Plik _OintControl.srv_ definiuje typy danych używane w komunikacji z węzłem implementującym serwis _oint_control_srv_.
```
string mode
float64 x
float64 y
float64 z
float64 roll
float64 pitch
float64 yaw
float64 time
---
string message
```
Użytkownik wywołując obsługę musi wypełnić pola:\
**_mode_** - tryb interpolacji (do wyboru 'linear' - interpolacja liniowa, 'polynomial' interpolacja wielomianowa),\
**_x_** - żądane końcowe położenie w osi X,\
**_y_** - żądane końcowe położenie w osi Y,\
**_z_** - żądane końcowe położenie w osi Z,\
**_roll_** - żądany końcowe położenie kątowe wokół bezwzględnej osi X,\
**_pitch_** - żądany końcowe położenie kątowe wokół bezwzględnej osi Y,\
**_yaw_** - żądany końcowe położenie kątowe wokół bezwzględnej osi Z,\
**_time_** - czas, w ciągu którego ma zostać wykonana interpolacja.\
\
W odpowiedzi serwis wysyła wiadomość typu _string_ zawierającą informację dotyczącą powodzenia wykonanej interpolacji.