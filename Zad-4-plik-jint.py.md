## Opis działania programu
Program jint implementuje serwis _JintControl_ i obsługuje wywołania jint_control_srv. Na podstawie przekazanych danych, wykonuje interpolację ruchu robota do zadanego położenia, publikując wyniki swoich operacji na temacie _/joint_states_. Interpolacja dokonywana jest dla kątów obrotu ramion robota.
## Pełen kod źródłowy
```python
#!/usr/bin/env python

from time import sleep
from sys import stderr
from zad4.srv import JintControl, JintControlResponse
from sensor_msgs.msg import JointState
import rospy

def cut_theta(theta):
    out = [0.0]*3
    
    if theta[0] > 3.14:
        out[0] = 3.14
        print >> stderr, "Theta 1 exceeded upper bounds. Value reduced to 3.14."
    elif theta[0] < -3.14:
        out[0] = -3.14
        print >> stderr, "Theta 1 exceeded lower bounds. Value increased to -3.14."
    else:
        out[0] = theta[0]

    if theta[1] > 0:
        out[1] = 0
        print >> stderr, "Theta 2 exceeded upper bounds. Value reduced to 0."
    elif theta[1] < -3.14:
        out[1] = -3.14
        print >> stderr, "Theta 2 exceeded lower bounds. Value increased to -3.14."
    else:
        out[1] = theta[1]

    if theta[2] > 2.35:
        out[2] = 2.35
        print >> stderr, "Theta 3 exceeded upper bounds. Value reduced to 2.35."
    elif theta[2] < -2.35:
        out[2] = -2.35
        print >> stderr, "Theta 3 exceeded lower bounds. Value increased to -2.35."
    else:
        out[2] = theta[2]

    return out

def linear_interpolation(t, x0, x1, time_period):
    return x0 + (x1-x0)*t/time_period

def polynomial_interpolation(t, x0, x1, time_period):
    a = -2*(x1-x0)/(time_period**3)
    b = 3*(x1-x0)/(time_period**2)

    return x0 + b*(t**2) + a*(t**3)

def handle(req):
    global lock
    global theta_now
    global pub

    while lock == True:
        sleep(1)
    lock = True

    if req.mode == 'linear':
        fun = linear_interpolation
    elif req.mode == 'polynomial':
        fun = polynomial_interpolation
    else:
        print >> stderr, "Received undefined type of interpolation: %s" % req.mode.capitalize()
        lock = False
        return "Undefined interpolation: %s. Service interrupted! " % req.mode.capitalize()

    theta_trg = cut_theta([req.theta1, req.theta2, req.theta3])

    if not req.time > 0.0:
        print >> stderr, "Received invalid time value: %s" % req.time
        lock = False
        return "Passed invalid time value: %s. Expected positive float64. Service interrupted!" % req.time

    msg = JointState()

    msg.name = ['joint1', 'joint2', 'joint3']

    t = 0
    rate = rospy.Rate(20)
    while t < req.time:

        msg.header.stamp = rospy.get_rostime()
        theta = [0.0]*3

        theta[0] = fun(t, theta_now[0], theta_trg[0], req.time)
        theta[1] = fun(t, theta_now[1], theta_trg[1], req.time)
        theta[2] = fun(t, theta_now[2], theta_trg[2], req.time)

        msg.position = theta

        pub.publish(msg)

        if req.time - t < 0.05:
            t = req.time
        else:
            t += 0.05
        rate.sleep()

    msg.header.stamp = rospy.get_rostime()
    theta = [0.0]*3

    theta[0] = fun(t, theta_now[0], theta_trg[0], req.time)
    theta[1] = fun(t, theta_now[1], theta_trg[1], req.time)
    theta[2] = fun(t, theta_now[2], theta_trg[2], req.time)

    msg.position = theta

    pub.publish(msg)

    theta_now = theta

    lock = False
    return "%s interpolation completed" % req.mode.capitalize()

def jint():
    global lock
    global theta_now
    global pub

    lock = False
    theta_now = [0.0]*3
    pub = rospy.Publisher('/joint_states', JointState, queue_size = 1)
    rospy.init_node('jint')
    s = rospy.Service('jint_control_srv', JintControl, handle)
    print "Ready to interpolate."

    sleep(1)
    msg = JointState()
    msg.header.stamp = rospy.get_rostime()
    msg.name = ['joint1', 'joint2', 'joint3']
    msg.position = [0.0]*3
    pub.publish(msg)

    rospy.spin()

if __name__ == "__main__":
    jint()
```
## Opis szczegółowy kodu
### Funkcja _cut_theta(theta)_
theta - tablica żądanych końcowych położeń kątowych ramion robota.

Funkcja ma na celu obcięcie wartości wprowadzonych przez użytkownika w wypadku, gdy przekraczają one nominalne kąty obrotu ramion robota. W przypadku przekroczenia limitu, wartość kąta jest ustawiana na graniczną oraz generowana jest informacja o przekroczeniu wartości.
```python
if theta[0] > 3.14:
    out[0] = 3.14
    print >> stderr, "Theta 1 exceeded upper bounds. Value reduced to 3.14."
elif theta[0] < -3.14:
    out[0] = -3.14
    print >> stderr, "Theta 1 exceeded lower bounds. Value increased to -3.14."
else:
    out[0] = theta[0]
```
Jeżeli wartość jest poprawna, to zostanie zwrócona przez funkcję w tablicy _out_.
### Funkcja _linear_interpolation(t, x0, x1, time_period)_
t - obecny czas, dla którego zachodzi interpolacja,\
x0 - położenie początkowe ruchu robota,\
x1 - położenie końcowe ruchu robota,\
time_period - okres czasu, w którym zachodzi interpolacja.

Funkcja wykonuje interpolację liniową i zwraca wartość interpolowanej zmiennej dla danej chwili w czasie.
```python
return x0 + (x1-x0)*t/time_period
```
### Funkcja _polynomial_interpolation(t, x0, x1, time_period)_
t - obecny czas, dla którego zachodzi interpolacja,\
x0 - położenie początkowe ruchu robota,\
x1 - położenie końcowe ruchu robota,\
time_period - okres czasu, w którym zachodzi interpolacja.

Funkcja wykonuje interpolację wielomianem i zwraca wartość interpolowanej zmiennej dla danej chwili w czasie.
```python
a = -2*(x1-x0)/(time_period**3)
b = 3*(x1-x0)/(time_period**2)

return x0 + b*(t**2) + a*(t**3)
```
### Funkcja _handle(req)_
req - obiekt typu JintControl, zawierający informacje dotyczące interpolacji.

Funkcja korzysta z globalnych zmiennych aby unikać ich ponownych inicjalizacji.
```python
global lock
global theta_now
global pub
```
Ponieważ każde wywołanie obsługi przez serwis otwiera nowy wątek, co grozi nakładaniem się interpolacji, zastosowano mechanizm zamka. Należy zwrócić uwagę na to, że to zabezpieczenie nie zwalnia użytkownika z dbania o to aby nie wywoływać wielokrotnie obsługi _jint_control_srv_ bowiem kolejność wykonywania kolejki wywołań jest niezdefiniowana.
```python
while lock == True:
    sleep(1)
lock = True
```
Następnie program rozpoznaje i wybiera odpowiedni tryb linearyzacji. W razie wpisania niezdefiniowanego trybu, program zatrzymuje proces obsługi i zwraca wiadomość o błędzie.
```python
if req.mode == 'linear':
    fun = linear_interpolation
elif req.mode == 'polynomial':
    fun = polynomial_interpolation
else:
    print >> stderr, "Received undefined type of interpolation: %s" % req.mode.capitalize()
    lock = False
    return "Undefined interpolation: %s. Service interrupted! " % req.mode.capitalize()
```
Następnym krokiem jest odczytanie wartości żądanych położeń końcowych, które są "obcinane" w razie przekroczenia ograniczeń robota.
```python
theta_trg = cut_theta([req.theta1, req.theta2, req.theta3])
```
Ostatecznie sprawdzony zostaje podany czas interpolacji. W razie podania niedodatniej wartości, następuje zakończenie procesu obsługi i wygenerowanie odpowiedniej wiadomości z informacją dla użytkownika.
```python
if not req.time > 0.0:
    print >> stderr, "Received invalid time value: %s" % req.time
    lock = False
    return "Passed invalid time value: %s. Expected positive float64. Service interrupted!" % req.time
```
Jeżeli proces pomyślnie dotarł do tego punktu, to interpolacja zostanie wykonana, a na teamat _/joint_state_ zaczną trafiać wiadomości do dalszego przetwarzania przez system. Generowana zostaje wiadomość typu _JointState_, a następnie zostają uzupełniane jej pola.
```python
msg = JointState()
msg.name = ['joint1', 'joint2', 'joint3']
```
Kontrolę nad czasem sprawuje mechanizm _rospy.Rate_ wywołujący z odpowiednią częstotliwością przejścia przez pętlę programu.
```python
t = 0
rate = rospy.Rate(20)
while t < req.time:

    ...

    rate.sleep()
```
Ponieważ znana jest częstotliwość przejść pętli, możemy zastąpić sprawdzanie dokładnego czasu, dla którego liczymy interpolację, prostym zwiększaniem wartości zmiennej _t_ o odwrotność częstotliwości. Aby ostatecznie wylądować w żądanym położeniu, ostatnie przejście pętli wyrównuje wartość zmiennej _t_ do wartości podanej przy wywołaniu.
```python
if req.time - t < 0.05:
    t = req.time
else:
    t += 0.05
rate.sleep()
```
Wewnątrz pętli znajdują się obliczenia i dalsze uzupełnianie pól publikowanej wiadomości. Na koniec wiadomość zostaje publikowana.
```python
msg.header.stamp = rospy.get_rostime()
theta = [0.0]*3

theta[0] = fun(t, theta_now[0], theta_trg[0], req.time)
theta[1] = fun(t, theta_now[1], theta_trg[1], req.time)
theta[2] = fun(t, theta_now[2], theta_trg[2], req.time)

msg.position = theta

pub.publish(msg)
```
Po wyjściu z pętli należy ostatni raz opublikować wiadomość, co jest konsekwencją mechanizmu gwarantującego zatrzymanie się w odpowiedniej chwili czasu.
```python
msg.header.stamp = rospy.get_rostime()
theta = [0.0]*3

theta[0] = fun(t, theta_now[0], theta_trg[0], req.time)
theta[1] = fun(t, theta_now[1], theta_trg[1], req.time)
theta[2] = fun(t, theta_now[2], theta_trg[2], req.time)

msg.position = theta

pub.publish(msg)
```
Na koniec wyniki obliczeń dla krańca interpolacji zapisywane są w globalnej tablicy, aby mogły zostać wykorzystane przez kolejne wątki.
```python
theta_now = theta
```
Należy zauważyć że w każdym punkcie kończącym wykonywanie funkcji otwierany jest zamek, co umożliwia rozpoczęcie pracy przez kolejny wątek.
```python
lock = False
```
### Funkcja _jint()_
Funkcja wykonuje wszystkie operacje umożliwiające rozpoczęcie obsługi serwisu _jint_control_srv_. Na początek następuje definicja i inicjalizacja zmiennych globalnych.
```python
global lock
global theta_now
global pub

lock = False
theta_now = [0.0]*3
pub = rospy.Publisher('/joint_states', JointState, queue_size = 1)
```
Następnie następuje inicjalizacja węzła _jint_.
```python
rospy.init_node('jint')
```
Na koniec utworzony zostaje serwis _jint_control_srv_, co zostaje ogłoszone odpowiednią informacją. Funkcję kończy wywołanie funkcji _spin_ zapobiegającej przed zamknięciem węzła.
```python
s = rospy.Service('jint_control_srv', JintControl, handle)
print "Ready to interpolate."

rospy.spin()
```