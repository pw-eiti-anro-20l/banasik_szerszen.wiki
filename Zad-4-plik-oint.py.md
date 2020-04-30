Jest to węzeł związany z usługą interpolującą ruch i obrót układu współrzędnych.\
Na początku zdefiniowane są funkcje interpolujące.
```python
def linear_interpolation(t, x0, x1, time_period):
    return x0 + (x1-x0)*t/time_period

def polynomial_interpolation(t, x0, x1, time_period):
    a = -2*(x1-x0)/(time_period**3)
    b = 3*(x1-x0)/(time_period**2)

    return x0 + b*(t**2) + a*(t**3)
```
Obliczają one wartość pojedynczej zmiennej w danej chwili czasowej (t) na podstawie wartości początkowej (x0) i końcowej (x1) oraz czasu ruchu (time_period). Interpolacja liniowa korzysta ze znanego wzoru.\
Interpolacja wielomianowa stosuje wielomian 3 stopnia o współczynnikach dobranych w taki sposób by:\
-przebieg prędkości był ciągły tj. równy 0 na początku i końcu,\
-wartość położenia na początku i konću ruchu była zgodna z podaną.
```python
def handle(req):
    global lock
    global pose_now
    global pub
```
Funkcja handle jest wywoływana gdy wywoływana jest usługa oint_control_service.\
Każde wywołanie usługi korzysta z tego samego zestawu zmiennych globalnych. Każda zostanie później opisana osobno.\
Argument req reprezentuje argumenty wywołania usługi. Jest strukturą zdefiniowaną w pliku OintControl.srv w folderze srv.
```python
    while lock == True:
        sleep(1)
    lock = True
```
Zmienna globalna lock służy do blokowania usługi, gdy jest w trakcie wykonywania. Uniemożliwa to wywołanie jednocześnie wielu usług interpolujących, które pisałyby do tego samego tematu.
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
Sprawdzany jest tryb interpolacji i referencja na odpowiednią funkcję zostanie wykorzystana w dalszej części programu.\
Jeśli podano nieprawidłowy tryb interpoloacji usługa nie wykona ruchu, tylko wypisze komunikat o błędzie. Zamek zostaje w tym przypadku zwolniony by umożliwić dalsze wywołania usługi.
```python
    if not req.time > 0.0:
        print >> stderr, "Received invalid time value: %s" % req.time
        lock = False
        return "Passed invalid time value: %s. Expected positive float64. Service interrupted!" % req.time
```
Podobny mechanizm zabezpiecza podanie nieprawidłowego tj. niedodatniego czasu ruchu.
```python
    msg = PoseStamped()
    msg.header.frame_id = 'base_link'
```
Stworzona zostaje jedna wiadomość, która później będzie tylko modyfikowana przed wysłaniem.\
Ponieważ w usłudze podajemy posturę bezwzględną układu, za każdym razem układem odniesienia będzie base_link, czyli nieruchomy człon podstawowy robota.
```python
    t = 0
    rate = rospy.Rate(20)
    while t < req.time:

...

        if req.time - t < 0.05:
            t = req.time
        else:
            t += 0.05
        rate.sleep()

```
Zmienna t reprezentuje chwilę ruchu. Zaczyna się ona od 0 i kończy na podanym czasie ruchu.\
Pętla przechodzi z częstotliwością 20Hz.\
Konstrukcja warunkowa na końcu pętli zabezpiecza przed nieprawidłowym działaniem, jeśli podano czas niebędący wielokrotnością 0.05 sekundy.
```python
        msg.header.stamp = rospy.get_rostime()
```
Czas wiadomości ustawiany jest w standardowy sposób.
```python
        msg.pose.position.x = fun( t, pose_now[0], req.x, req.time )
        msg.pose.position.y = fun( t, pose_now[1], req.y, req.time )
        msg.pose.position.z = fun( t, pose_now[2], req.z, req.time )
```
Położenie x,y,z układu obliczany jest przez funkcję interpolującą, która została wcześniej wybrana.\
Zmienna globalna pose_now reprezentuje posturę układu przed rozpoczęciem ruchu i służy za wartość początkową dla funkcji interpolujących.
```python
        roll  = fun( t, pose_now[3], req.roll , req.time )
        pitch = fun( t, pose_now[4], req.pitch, req.time )
        yaw   = fun( t, pose_now[5], req.yaw  , req.time )
```
Usługa jako argument przyjmuje orientację układu w notacji roll, pitch, yaw.\
Funkcja interpolująca oblicza pośrednie wartości kątów w tej notacji.\
Interpolowany jest kąt, nie wartości składowych kwaternionu.
```python
        rot = Rotation.RPY(roll,pitch,yaw)
        quat = rot.GetQuaternion()
```
By na podstawie kątów rpy stworzyć kwaternion należy, korzystając z biblioteki PyKDL, stworzyć macierz rotacji i na jej podstawie kwaternion.
```python
        msg.pose.orientation.x = quat[0]
        msg.pose.orientation.y = quat[1]
        msg.pose.orientation.z = quat[2]
        msg.pose.orientation.w = quat[3]
```
Kwaternion jest obliczany ponieważ wiadomość typu PoseStamped w ten sposób wyraża orientację.
```python
        pub.publish(msg)
```
Zmienna pub jest globalną zmienną typu Publisher. Jest ona tworzona raz przy tworzeniu węzła związanego z usługą. Wszystkie wywołania usługi publikują za jej pomocą.\
Wiadomość jest publikowana na końcu pętli. Jest to cały czas ta sama wiadomość, której składowe są tylko modyfikowane.\ Przy wybranym sposobie sterowania pętlą jej zawartość musi być powtórzona jeden raz po zakończeniu, stąd powtózenie kodu.
```python
    pose_now[0] = msg.pose.position.x
    pose_now[1] = msg.pose.position.y
    pose_now[2] = msg.pose.position.z
    pose_now[3] = roll
    pose_now[4] = pitch
    pose_now[5] = yaw
```
Po zakończeniu ruchu uaktualniona zostaje postura początkowa układu, która zostanie wykorzystana do przyszłych interpolacji.
```python
    lock = False
    return "%s interpolation completed" % req.mode.capitalize()
```
Na koniec funkcji handle zwolniony zostaje zamek, by umożliwić kolejne jej wywołania. Wypisany zostaje też komunikat o udanej interpolacji.
```python
def jint():
    global lock
    global pose_now
    global pub
```
Dalej znajduje się definicja funkcji inicjalizującej węzeł związany z usługą, który wykorzystuje powyżej opisane funkcje.\
Przy inicjalizacji obiektu tworzone są 3 opisane wcześniej zmienne globalne.\
```python
    lock = False
    pose_now = [0.0]*6
    pub = rospy.Publisher('/oint_rviz', PoseStamped, queue_size = 1)
```
Na początku wywołania usługi są odblokowane a postura początkowa jest zgodna z posturą układu tj. wszystkie składowe równe 0.\
Zmienna pub zostaje zainicjalizowna jako Publisher publikujący wiadomości typu PoseStamped na temacie /oint_rviz bez możliwości kolejkowania.
```python
    rospy.init_node('oint')
    s = rospy.Service('oint_control_srv', OintControl, handle)
    print "Ready to interpolate."

    rospy.spin()
```
Stworzony zostaje sam węzeł oint.\
 Zainicjalizowana zostaje usługa o nazwie oint_control_srv wywołująca funkcję handle ze strukturą OintControl, opisaną w srv/OintControl.srv, jako argumentem.\
Wypisany zostaje komunikat o gotowości usługi i program zostaje powstrzymany przed natychmiastowym wyłączeniem się.
```python
if __name__ == "__main__":
    jint()
```
Standardowa metoda rozpoczęcia programu od funkcji jint().