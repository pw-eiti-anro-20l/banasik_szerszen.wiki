## Opis działania programu
Program _oint_ implementuje serwisy _OintControl_ i _OintCyclic_ i obsługuje wywołania _oint_control_srv_ oraz _oint_cyclic_srv_. Na podstawie przekazanych danych i stanu aktualnego wykonuje interpolację ruchu punktu, publikując współrzędne na temacie /_oint_rviz_pose_ oraz trajektorię ruchu na temacie /_oint_rviz_path_.
## Pełen kod źródłowy
```python
#!/usr/bin/env python

from time import sleep
from sys import stderr
from zad5.srv import OintControl, OintControlResponse
from zad5.srv import OintCyclic, OintCyclicResponse
from geometry_msgs.msg import PoseStamped
from nav_msgs.msg import Path
from PyKDL import Rotation
from math import sin, cos, atan2, sqrt
import rospy
import copy



class Point2D:
	def __init__(self, new_x, new_y):
		self.x = new_x
		self.y = new_y


def linear_interpolation(t, x0, x1, time_period):
	return x0 + (x1-x0)*t/time_period



def polynomial_interpolation(t, x0, x1, time_period):
	a = -2*(x1-x0)/(time_period**3)
	b = 3*(x1-x0)/(time_period**2)

	return x0 + b*(t**2) + a*(t**3)



def oint_control(req):
	global pose_now
	global pub_pose
	global pub_path

	if req.mode == 'linear':
		fun = linear_interpolation
	elif req.mode == 'polynomial':
		fun = polynomial_interpolation
	else:
		print >> stderr, "Received undefined type of interpolation: %s" % req.mode.capitalize()
		return "Undefined interpolation: %s. Service interrupted! " % req.mode.capitalize()


	if not req.time > 0.0:
		print >> stderr, "Received invalid time value: %s" % req.time
		return "Passed invalid time value: %s. Expected positive float64. Service interrupted!" % req.time

	msg = PoseStamped()
	msg.header.frame_id = 'base_link'

	path = Path()
	path.header.frame_id = 'base_link'

	t = 0
	rate = rospy.Rate(20)
	while t < req.time:

		msg.header.stamp = rospy.get_rostime()

		msg.pose.position.x = fun( t, pose_now[0], req.x, req.time )
		msg.pose.position.y = fun( t, pose_now[1], req.y, req.time )
		msg.pose.position.z = fun( t, pose_now[2], req.z, req.time )

		roll  = fun( t, pose_now[3], req.roll , req.time )
		pitch = fun( t, pose_now[4], req.pitch, req.time )
		yaw   = fun( t, pose_now[5], req.yaw  , req.time )

		rot = Rotation.RPY(roll,pitch,yaw)
		quat = rot.GetQuaternion()

		msg.pose.orientation.x = quat[0]
		msg.pose.orientation.y = quat[1]
		msg.pose.orientation.z = quat[2]
		msg.pose.orientation.w = quat[3]

		pub_pose.publish(msg)

		path.header.stamp = msg.header.stamp
		path.poses.append(copy.deepcopy(msg))

		pub_path.publish(path)

		if req.time - t < 0.05:
			t = req.time
		else:
			t += 0.05
		rate.sleep()

	msg.header.stamp = rospy.get_rostime()

	msg.pose.position.x = fun( t, pose_now[0], req.x, req.time )
	msg.pose.position.y = fun( t, pose_now[1], req.y, req.time )
	msg.pose.position.z = fun( t, pose_now[2], req.z, req.time )

	roll  = fun( t, pose_now[3], req.roll , req.time )
	pitch = fun( t, pose_now[4], req.pitch, req.time )
	yaw   = fun( t, pose_now[5], req.yaw  , req.time )

	rot = Rotation.RPY(roll,pitch,yaw)
	quat = rot.GetQuaternion()

	msg.pose.orientation.x = quat[0]
	msg.pose.orientation.y = quat[1]
	msg.pose.orientation.z = quat[2]
	msg.pose.orientation.w = quat[3]

	pub_pose.publish(msg)

	path.header.stamp = msg.header.stamp
	path.poses.append(copy.deepcopy(msg))

	pub_path.publish(path)

	pose_now[0] = msg.pose.position.x
	pose_now[1] = msg.pose.position.y
	pose_now[2] = msg.pose.position.z
	pose_now[3] = roll
	pose_now[4] = pitch
	pose_now[5] = yaw

	return "%s interpolation completed" % req.mode.capitalize()



def oint_control_handle(req):
	global lock

	while lock == True:
		sleep(1)
	lock = True

	msg = oint_control(req)

	lock = False

	return msg



def move_to_elipse(a, b, z):
	global pose_now

	t_start = atan2( pose_now[1] * a, pose_now[0] * b )

	x = a * cos(t_start)
	y = b * sin(t_start)

	req = OintControl()

	req.mode = 'linear'
	req.x = x
	req.y = y
	req.z = z
	req.roll = pose_now[3]
	req.pitch = pose_now[4]
	req.yaw = pose_now[5]
	req.time = 3.0

	oint_control(req)

	return t_start



def eliptic_cycle(a, b, t_start, t, time_period):
	x = a*cos(t_start + 6.28*(t/time_period))
	y = b*sin(t_start + 6.28*(t/time_period))
	return [x,y]


def distance(point):
	global pose_now

	x_now = pose_now[0]
	y_now = pose_now[1]

	return sqrt( (point.x-x_now)**2 + (point.y-y_now)**2 )



def oint_cyclic(req):
	global pose_now
	global pub_pose
	global pub_path

	if not req.cycle_time > 0.0:
		print >> stderr, "Received invalid cycle time value: %s" % req.cycle_time
		return "Passed invalid cycle time value: %s. Expected positive float64. Service interrupted!" % req.cycle_time


	if req.mode == 'eliptic':
		msg = PoseStamped()
		msg.header.frame_id = 'base_link'

		path = Path()
		path.header.frame_id = 'base_link'

		t_start = move_to_elipse(req.a, req.b, req.z)

		rate = rospy.Rate(20)

		i = 0
		while i < req.cycle_count:
			t = 0
			while t < req.cycle_time:

				msg.header.stamp = rospy.get_rostime()

				position = eliptic_cycle(req.a, req.b, t_start, t, req.cycle_time)

				msg.pose.position.x = position[0]
				msg.pose.position.y = position[1]
				msg.pose.position.z = req.z

				rot = Rotation.RPY(pose_now[3],pose_now[4],pose_now[5])
				quat = rot.GetQuaternion()

				msg.pose.orientation.x = quat[0]
				msg.pose.orientation.y = quat[1]
				msg.pose.orientation.z = quat[2]
				msg.pose.orientation.w = quat[3]

				pub_pose.publish(msg)

				path.header.stamp = msg.header.stamp
				path.poses.append(copy.deepcopy(msg))

				pub_path.publish(path)

				if req.cycle_time - t < 0.05:
					t = req.cycle_time
				else:
					t += 0.05
				rate.sleep()

			msg.header.stamp = rospy.get_rostime()

			position = eliptic_cycle(req.a, req.b, t_start, t, req.cycle_time)

			msg.pose.position.x = position[0]
			msg.pose.position.y = position[1]
			msg.pose.position.z = req.z

			rot = Rotation.RPY(pose_now[3],pose_now[4],pose_now[5])
			quat = rot.GetQuaternion()

			msg.pose.orientation.x = quat[0]
			msg.pose.orientation.y = quat[1]
			msg.pose.orientation.z = quat[2]
			msg.pose.orientation.w = quat[3]

			pose_now[0] = msg.pose.position.x
			pose_now[1] = msg.pose.position.y
			pose_now[2] = msg.pose.position.z

			pub_pose.publish(msg)

			path.header.stamp = msg.header.stamp
			path.poses.append(copy.deepcopy(msg))

			pub_path.publish(path)

			i = i+1


	elif req.mode == 'rectangular':
		msg = PoseStamped()
		msg.header.frame_id = 'base_link'

		path = Path()
		path.header.frame_id = 'base_link' 

		vertex = [Point2D(req.a/2,req.b/2),Point2D(-req.a/2,req.b/2),Point2D(-req.a/2,-req.b/2),Point2D(req.a/2,-req.b/2),]

		distances = []
		for point in vertex:
			distances.append(distance(point))

		k_start = distances.index(min(distances))

		time_A = req.cycle_time*(req.a/(2*req.a+2*req.b))
		time_B = req.cycle_time*(req.b/(2*req.a+2*req.b))

		rate = rospy.Rate(20)

		request = OintControl()
		request.mode = 'linear'
		request.x = vertex[k_start].x
		request.y = vertex[k_start].y
		request.z = req.z
		request.roll = pose_now[3]
		request.pitch = pose_now[4]
		request.yaw = pose_now[5]
		request.time = 3

		oint_control(request)

		k = (k_start+1)%4

		i = 0
		while i < req.cycle_count:
			request = OintControl()
			request.mode = 'linear'
			request.x = vertex[k].x
			request.y = vertex[k].y
			request.z = req.z
			request.roll = pose_now[3]
			request.pitch = pose_now[4]
			request.yaw = pose_now[5]
			
			if k % 2 == 0:
				request.time = time_B
			else:
				request.time = time_A

			oint_control(request)

			if k == k_start:
				i = i+1

			k = (k+1)%4



	else:
		print >> stderr, "Received undefined type of cycle: %s" % req.mode.capitalize()
		return "Undefined cycle: %s. Service interrupted! " % req.mode.capitalize()

	return "%s cycle completed" % req.mode.capitalize()



def oint_cyclic_handle(req):
	global lock

	while lock == True:
		sleep(1)
	lock = True

	msg = oint_cyclic(req)

	lock = False

	return msg



def oint():
	global lock
	global pose_now
	global pub_pose
	global pub_path

	lock = True
	pose_now = [3.0] + [0.0]*5
	pub_pose = rospy.Publisher('/oint_rviz_pose', PoseStamped, queue_size = 1)
	pub_path = rospy.Publisher('/oint_rviz_path', Path, queue_size = 10)
	rospy.init_node('oint')
	s1 = rospy.Service('oint_control_srv', OintControl, oint_control_handle)
	s2 = rospy.Service('oint_cyclic_srv', OintCyclic, oint_cyclic_handle)
	print "Ready to interpolate."
	lock = False

	rospy.spin()

if __name__ == "__main__":
	oint()
```
## Opis szczegółowy kodu
### Klasa Point2D
x - współrzędna na osi OX
y - współrzędna na osi OY

Klasa przechowuje informacje o współrzędnych dwuwymiarowego punktu.
```python
class Point2D:
	def __init__(self, new_x, new_y):
		self.x = new_x
		self.y = new_y
```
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
### Funkcja _oint_control(req)_
req - obiekt typu OintControl, zawierający informacje dotyczące interpolacji.

Funkcja korzysta z globalnych zmiennych aby uniknąć ich ponownych inicjalizacji.
```python
global pose_now
global pub_pose
global pub_path
```
Następnie program rozpoznaje i wybiera odpowiedni tryb linearyzacji. W razie wpisania niezdefiniowanego trybu, program zatrzymuje proces obsługi i zwraca wiadomość o błędzie.
```python
if req.mode == 'linear':
	fun = linear_interpolation
elif req.mode == 'polynomial':
	fun = polynomial_interpolation
else:
	print >> stderr, "Received undefined type of interpolation: %s" % req.mode.capitalize()
	return "Undefined interpolation: %s. Service interrupted! " % req.mode.capitalize()
```
Dodatkowo sprawdzana jest poprawność wprowadzonego czasu interpolacji. Podobnie, wprowadzenie niewłaściwej wartości kończy interpolację komunikatem błędu.
```python
if not req.time > 0.0:
	print >> stderr, "Received invalid time value: %s" % req.time
	return "Passed invalid time value: %s. Expected positive float64. Service interrupted!" % req.time
```
Jeżeli proces pomyślnie dotarł do tego punktu, to interpolacja zostanie wykonana. Generowana zostaje wiadomości typu PoseStamped oraz Path, a następnie zostają uzupełniane ich pola.
```python
msg = PoseStamped()
msg.header.frame_id = 'base_link'

path = Path()
path.header.frame_id = 'base_link'
```
Kontrolę nad czasem sprawuje mechanizm rospy.Rate wywołujący z odpowiednią częstotliwością przejścia przez pętlę programu.
```python
t = 0
rate = rospy.Rate(20)
while t < req.time:

    ...

    rate.sleep()
```
Ponieważ znana jest częstotliwość przejść pętli, możemy zastąpić sprawdzanie dokładnego czasu, dla którego liczymy interpolację, prostym zwiększaniem wartości zmiennej t o odwrotność częstotliwości. Aby ostatecznie wylądować w żądanym położeniu, ostatnie przejście pętli wyrównuje wartość zmiennej t do wartości podanej przy wywołaniu.
```python
if req.time - t < 0.05:
    t = req.time
else:
    t += 0.05
rate.sleep()
```
Wewnątrz pętli znajdują się obliczenia i dalsze uzupełnianie pól publikowanej wiadomości. Na koniec wiadomość zostaje publikowana. Dodatkowo każda wiadomość typu PoseStamped jest kopiowana funkcją _deepcopy_ i umieszczana w tablicy, w wiadomości typu Path.
```python
msg.header.stamp = rospy.get_rostime()

msg.pose.position.x = fun( t, pose_now[0], req.x, req.time )
msg.pose.position.y = fun( t, pose_now[1], req.y, req.time )
msg.pose.position.z = fun( t, pose_now[2], req.z, req.time )

roll  = fun( t, pose_now[3], req.roll , req.time )
pitch = fun( t, pose_now[4], req.pitch, req.time )
yaw   = fun( t, pose_now[5], req.yaw  , req.time )

rot = Rotation.RPY(roll,pitch,yaw)
quat = rot.GetQuaternion()

msg.pose.orientation.x = quat[0]
msg.pose.orientation.y = quat[1]
msg.pose.orientation.z = quat[2]
msg.pose.orientation.w = quat[3]

pub_pose.publish(msg)

path.header.stamp = msg.header.stamp
path.poses.append(copy.deepcopy(msg))

pub_path.publish(path)
```
Po wyjściu z pętli należy ostatni raz opublikować wiadomość, co jest konsekwencją mechanizmu gwarantującego zatrzymanie się w odpowiedniej chwili czasu.\
Na koniec wyniki obliczeń dla krańca interpolacji zapisywane są w globalnej tablicy, aby mogły zostać wykorzystane przez kolejne wątki.
```python
pose_now[0] = msg.pose.position.x
pose_now[1] = msg.pose.position.y
pose_now[2] = msg.pose.position.z
pose_now[3] = roll
pose_now[4] = pitch
pose_now[5] = yaw
```
Program kończy zwrócenie wiadomości o udanym wykonaniu interpolacji.
```python
return "%s interpolation completed" % req.mode.capitalize()
```
### Funkcja _oint_control_handle(req)_
req - obiekt typu OintControl, zawierający informacje dotyczące interpolacji.

Funkcja służy opakowaniu właściwej funkcji interpolującej w kontrolę wątków, blokującą jednoczesną obsługę wielu wywołań serwisu.\
W tym celu wprowadzona została globalny zamek.
```python
global lock
```
Następnie program sprawdza czy zamek jest otwarty. Jeśli tak, to kontynuuje pracę, a w przeciwnym wypadku czeka na jego otwarcie. Po przejściu przez ten segment programu zamyka zamek i wywołuje funkcję interpolacji. Po zakończeniu obliczeń otwiera zamek i kończy pracę.
```python
while lock == True:
	sleep(1)
lock = True

msg = oint_control(req)

lock = False

return msg
```
### Funkcja _move_to_elipse(a, b, z)_
a - półoś elipsy w osi OX,\
b - półoś elipsy w osi OY,\
z - wysokość na jakiej położona jest elipsa.

Funkcja oblicza najbliższy punkt zadanej elipsy położony najbliżej obecnego położenia interpolowanego punktu, zapisanego w zmiennej globalnej.
```python
global pose_now

t_start = atan2( pose_now[1] * a, pose_now[0] * b )

x = a * cos(t_start)
y = b * sin(t_start)
```
Następnie wywołuje funkcję interpolacji aby przesunąć punkt na elipsę. W tym celu tworzony jest obiekt typu OintControl.
```python
req = OintControl()

req.mode = 'linear'
req.x = x
req.y = y
req.z = z
req.roll = pose_now[3]
req.pitch = pose_now[4]
req.yaw = pose_now[5]
req.time = 3.0

oint_control(req)
```
Następnie funkcja zwraca początkowe położenie punktu w postaci wartości parametru _t_.
```python
return t_start
```
### Funkcja _eliptic_cycle(a, b, t_start, t, time_period)
a - półoś elipsy w osi OX,\
b - półoś elipsy w osi OY,\
t_start - początkowa wartość parametru _t_,\
t - obecna chwila czasu,\
time_period - okres jednego obiegu punktu po elipsie.

Funkcja wyznacza położenie (x,y) punktu dla podanych parametrów ruchu, dla danej chwili czasu.
```python
x = a*cos(t_start + 6.28*(t/time_period))
y = b*sin(t_start + 6.28*(t/time_period))
return [x,y]
```
### Funkcja _distance(point)_
point - punkt do którego mierzona jest odległość, jako obiekt typu Point2D

Funkcja oblicza odległość między obecnym położeniem interpolowanego punktu, a danym punktem.
```python
global pose_now

x_now = pose_now[0]
y_now = pose_now[1]

return sqrt( (point.x-x_now)**2 + (point.y-y_now)**2 )
```
### Funkcja _oint_cyclic(req)_
req - obiekt typu OintCyclic, zawierający informacje dotyczące interpolacji.

Funkcja korzysta z globalnych zmiennych aby unikać ich ponownych inicjalizacji.
```python
global pose_now
global pub_pose
global pub_path
```
Następnie sprawdzana jest poprawność wprowadzonego okresu wykonania cykli. W razie wprowadzenie niewłaściwej wartości, generowany jest komunikat błędu, a interpolacja jest przerywana.
```python
if not req.cycle_time > 0.0:
	print >> stderr, "Received invalid cycle time value: %s" % req.cycle_time
	return "Passed invalid cycle time value: %s. Expected positive float64. Service interrupted!" % req.cycle_time
```
Następnie program wybiera odpowiedni tryb pracy. Jeśli podany rodzaj cyklu jest nierozpoznany, to generowany jest komunikat błędu, a interpolacja jest przerywana.
```python
if req.mode == 'eliptic':
	...
elif req.mode == 'rectangular':
	...
else:
	print >> stderr, "Received undefined type of cycle: %s" % req.mode.capitalize()
	return "Undefined cycle: %s. Service interrupted! " % req.mode.capitalize()
```
Jeżeli wybrano cykl eliptyczny, to funkcja wykonuje kroki analogiczne, jak funkcja _oint_control_. Jedyne różnice polegają na:
* rozpoczęciu pracy od przesunięcia punktu do położenia początkowego:
```python
t_start = move_to_elipse(req.a, req.b, req.z)
```
* wielokrotnym wykonywaniu przejścia przez pętlę interpolacji:
```python
i = 0
while i < req.cycle_count:
	...
	i = i+1
```
* wykorzystaniu innych funkcji obliczających położenia punktu:
```python
msg.header.stamp = rospy.get_rostime()

position = eliptic_cycle(req.a, req.b, t_start, t, req.cycle_time)

msg.pose.position.x = position[0]
msg.pose.position.y = position[1]
msg.pose.position.z = req.z

rot = Rotation.RPY(pose_now[3],pose_now[4],pose_now[5])
quat = rot.GetQuaternion()

msg.pose.orientation.x = quat[0]
msg.pose.orientation.y = quat[1]
msg.pose.orientation.z = quat[2]
msg.pose.orientation.w = quat[3]

pub_pose.publish(msg)

path.header.stamp = msg.header.stamp
path.poses.append(copy.deepcopy(msg))

pub_path.publish(path)
```
Jeżeli wybrano tryb prostokątny, to funkcja wykorzystuje funkcję interpolacji oint_control_.Na początku tworzona jest tablica wierzchołków.
```python
vertex = [Point2D(req.a/2,req.b/2),Point2D(-req.a/2,req.b/2),Point2D(-req.a/2,-req.b/2),Point2D(req.a/2,-req.b/2),]
```
Następnie tworzymy pochodną tablicę odległości, którą wykorzystujemy do wyznaczenia wierzchołka startowego.
```python
distances = []
for point in vertex:
	distances.append(distance(point))

k_start = distances.index(min(distances))
```
Ostatnim krokiem przed rozpoczęciem interpolacji jest obliczenie czasów przejścia pomiędzy wierzchołkami.
```python
time_A = req.cycle_time*(req.a/(2*req.a+2*req.b))
time_B = req.cycle_time*(req.b/(2*req.a+2*req.b))
```
Początkowo interpolujemy ruch punktu do wierzchołka startowego.
```python
request = OintControl()
request.mode = 'linear'
request.x = vertex[k_start].x
request.y = vertex[k_start].y
request.z = req.z
request.roll = pose_now[3]
request.pitch = pose_now[4]
request.yaw = pose_now[5]
request.time = 3

oint_control(request)
```
Następnie w pętli wykonyjemy ruchy do poszczególnych wierzchołków kwadratu, do wykonania zadanej liczby okrążeń. Uzupełniając pola obiektu wywołania wybieramy odpowiednie czasy przejścia, w zależności od parametru _k_.
```python
k = (k_start+1)%4

i = 0
while i < req.cycle_count:
	request = OintControl()
	request.mode = 'linear'
	request.x = vertex[k].x
	request.y = vertex[k].y
	request.z = req.z
	request.roll = pose_now[3]
	request.pitch = pose_now[4]
	request.yaw = pose_now[5]
	
	if k % 2 == 0:
		request.time = time_B
	else:
		request.time = time_A

	oint_control(request)

	if k == k_start:
		i = i+1

	k = (k+1)%4
```
Funkcja kończy pracę wysyłając komunikat prawidłowego ukończenia interpolacji.
```python
return "%s cycle completed" % req.mode.capitalize()
```
### Funkcja _oint_cyclic_handle(req)_
req - obiekt typu OintCyclic, zawierający informacje dotyczące interpolacji.

Funkcja służy opakowaniu właściwej funkcji interpolującej w kontrolę wątków, blokującą jednoczesną obsługę wielu wywołań serwisu.\
W tym celu wprowadzona została globalny zamek.
```python
global lock
```
Następnie program sprawdza czy zamek jest otwarty. Jeśli tak, to kontynuuje pracę, a w przeciwnym wypadku czeka na jego otwarcie. Po przejściu przez ten segment programu zamyka zamek i wywołuje funkcję interpolacji. Po zakończeniu obliczeń otwiera zamek i kończy pracę.
```python
while lock == True:
	sleep(1)
lock = True

msg = oint_cyclic(req)

lock = False

return msg
```
### Funkcja _oint()_
Funkcja wykonuje wszystkie operacje umożliwiające rozpoczęcie obsługi serwisów oint_control_srv oraz oint__cyclic_srv. Na początek następuje definicja i inicjalizacja zmiennych globalnych.
```python
global lock
global pose_now
global pub_pose
global pub_path

lock = True
pose_now = [3.0] + [0.0]*5
pub_pose = rospy.Publisher('/oint_rviz_pose', PoseStamped, queue_size = 1)
pub_path = rospy.Publisher('/oint_rviz_path', Path, queue_size = 10)
```
Następnie następuje inicjalizacja węzła _oint_.
```python
rospy.init_node('oint')
```
Na koniec utworzone są serwisy _oint_control_srv_ i _oint_cyclic_srv_, co jest sygnalizowane komunikatem gotowości i odblokowaniem zamka. Funkcja jest powstrzymywana przed zakończeniem pracy funkcją _spin()_.
```python
s1 = rospy.Service('oint_control_srv', OintControl, oint_control_handle)
s2 = rospy.Service('oint_cyclic_srv', OintCyclic, oint_cyclic_handle)
print "Ready to interpolate."
lock = False

rospy.spin()
```