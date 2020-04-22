## Opis działania programu:
Program kdl_dkin nasłuchuje wiadomości typu JointState z tematu /_joint_states_, z których otrzymuje wiadomości o kątach obrotu stawów robota. Następnie korzystając z biblioteki PyKDL obliczane jest położenie ramienia. Wyniki obliczeń przekazywane są w postaci wiadomości PoseStamped na tematy /_kdl_rviz1_, /_kdl_rviz2_ oraz /_kdl_rviz3_. Tematy te odpowiadają położeniom kolejnych stawów. Położenia początkowe robota odczytywane są z serwera parametrów pod postacią zmiennych: _x_, _y_, _z_, _roll_, _pitch_, _yaw_.

## Pełen kod źródłowy:
```python
#!/usr/bin/env python

import rospy
import sys
from geometry_msgs.msg import PoseStamped
from sensor_msgs.msg import JointState
from PyKDL import Rotation, Vector, Frame

def callback(data, args):
	x = args[0]
	y = args[1]
	z = args[2]
	roll = args[3]
	pitch = args[4]
	yaw = args[5]

	rot1 = Rotation.RPY(roll[0], pitch[0], yaw[0])
	rot2 = Rotation.RPY(roll[1], pitch[1], yaw[1])
	rot3 = Rotation.RPY(roll[2], pitch[2], yaw[2])

	vec1 = Vector( x[0], y[0], z[0] )
	vec2 = Vector( x[1], y[1], z[1] )
	vec3 = Vector( x[2], y[2], z[2] )

	rot1.DoRotZ(data.position[0])
	rot2.DoRotZ(data.position[1])
	rot3.DoRotZ(data.position[2])

	T01 = Frame( rot1, vec1 )
	T12 = Frame( rot2, vec2 )
	T23 = Frame( rot3, vec3 )

	T02 = T01*T12
	T03 = T02*T23

	quat01 = T01.M.GetQuaternion()
	quat02 = T02.M.GetQuaternion()
	quat03 = T03.M.GetQuaternion()
	
	if quat01[3] == 0 or quat02[3] == 0 or quat03[3] == 0:
		rospy.logerr("quaternion calculation failed")
		return

	msg = PoseStamped()
	msg.header.stamp = data.header.stamp
	msg.header.frame_id = "/base_link"

	msg.pose.position.x = T01.p.x()
	msg.pose.position.y = T01.p.y()
	msg.pose.position.z = T01.p.z()

	msg.pose.orientation.x = quat01[0]
	msg.pose.orientation.y = quat01[1]
	msg.pose.orientation.z = quat01[2]
	msg.pose.orientation.w = quat01[3]

	pub1.publish(msg)

	msg.pose.position.x = T02.p.x()
	msg.pose.position.y = T02.p.y()
	msg.pose.position.z = T02.p.z()

	msg.pose.orientation.x = quat02[0]
	msg.pose.orientation.y = quat02[1]
	msg.pose.orientation.z = quat02[2]
	msg.pose.orientation.w = quat02[3]

	pub2.publish(msg)

	msg.pose.position.x = T03.p.x()
	msg.pose.position.y = T03.p.y()
	msg.pose.position.z = T03.p.z()

	msg.pose.orientation.x = quat03[0]
	msg.pose.orientation.y = quat03[1]
	msg.pose.orientation.z = quat03[2]
	msg.pose.orientation.w = quat03[3]

	pub3.publish(msg)

def kdl_dkin():
	
	global pub1
	global pub2
	global pub3

	pub1 = rospy.Publisher('kdl_rviz1', PoseStamped, queue_size = 1)
	pub2 = rospy.Publisher('kdl_rviz2', PoseStamped, queue_size = 1)
	pub3 = rospy.Publisher('kdl_rviz3', PoseStamped, queue_size = 1)

	rospy.init_node('KDL_DKIN', anonymous=True)

	x = []
	y = []
	z = []
	roll = []
	pitch = []
	yaw = []

	for i in range(1,4):
		if rospy.has_param('/x%d' % i ):
			x.append( rospy.get_param('/x%d' % i ))
		else:
			print >> sys.stderr, "Failed reading parameters!"
			sys.exit(1)

		if rospy.has_param('/y%d' % i ):
			y.append( rospy.get_param('/y%d' % i ))
		else:
			print >> sys.stderr, "Failed reading parameters!"
			sys.exit(1)

		if rospy.has_param('/z%d' % i ):
			z.append( rospy.get_param('/z%d' % i ))
		else:
			print >> sys.stderr, "Failed reading parameters!"
			sys.exit(1)

		if rospy.has_param('/roll%d' % i ):
			roll.append( rospy.get_param('/roll%d' % i ))
		else:
			print >> sys.stderr, "Failed reading parameters!"
			sys.exit(1)

		if rospy.has_param('/pitch%d' % i ):
			pitch.append( rospy.get_param('/pitch%d' % i ))
		else:
			print >> sys.stderr, "Failed reading parameters!"
			sys.exit(1)

		if rospy.has_param('/yaw%d' % i ):
			yaw.append( rospy.get_param('/yaw%d' % i ))
		else:
			print >> sys.stderr, "Failed reading parameters!"
			sys.exit(1)

	rospy.Subscriber('/joint_states', JointState, callback, (x, y, z, roll, pitch, yaw ))
	
	rospy.spin()
	

if __name__ == '__main__':
	try:
		kdl_dkin()
	except rospy.ROSInterruptException:
		pass
```
## Opis szczegółowy kodu:
### Funkcja _callback(data,args)_:
data - wiadomość odczytana z tematu /_joint_states_.\
args - argumenty dodatkowe przekazywane z funkcji kdl_dkin przekazujące informacje o stanie początkowym modelu.

Funkcja rozpoczyna pracę od utworzenia macierzy rotacji i wektorów położeń początkowych.
```python
rot1 = Rotation.RPY(roll[0], pitch[0], yaw[0])
rot2 = Rotation.RPY(roll[1], pitch[1], yaw[1])
rot3 = Rotation.RPY(roll[2], pitch[2], yaw[2])

vec1 = Vector( x[0], y[0], z[0] )
vec2 = Vector( x[1], y[1], z[1] )
vec3 = Vector( x[2], y[2], z[2] )
```
Natępnie macierze rotacji poddawane są obrotom o kąt theta wokół osi Z.
```python
rot1.DoRotZ(data.position[0])
rot2.DoRotZ(data.position[1])
rot3.DoRotZ(data.position[2])
```
Korzystając z wyznaczonych macierzy i wektorów, program oblicza macierze przekształcenia jednorodnego z układu zerowego do układu każdego stawu.
```python
T01 = Frame( rot1, vec1 )
T12 = Frame( rot2, vec2 )
T23 = Frame( rot3, vec3 )

T02 = T01*T12
T03 = T02*T23
```
Uzyskane macierze przekształcane są na kwaterniony kompatybilne z wiadomościami typu PoseStamped.
```python
quat01 = T01.M.GetQuaternion()
quat02 = T02.M.GetQuaternion()
quat03 = T03.M.GetQuaternion()
```
Wprowadzono zabezpieczenie, które zgłasza błąd w razie otrzymania kwaternionu o współczynniku _w = 0_. Dodatkowo taki błąd powoduje zaniechanie publikowania wiadomości.
```python
if quat01[3] == 0 or quat02[3] == 0 or quat03[3] == 0:
	rospy.logerr("quaternion calculation failed")
	return
```
Jeżeli nie wystąpiły żadne błędy, wiadomości są publikowane na odpowiadających tematach. Przykładowy schemat tworzenia i publikowania wiadomości znajduje się poniżej:
```python
msg = PoseStamped()
msg.header.stamp = data.header.stamp
msg.header.frame_id = "/base_link"

msg.pose.position.x = T01.p.x()
msg.pose.position.y = T01.p.y()
msg.pose.position.z = T01.p.z()

msg.pose.orientation.x = quat01[0]
msg.pose.orientation.y = quat01[1]
msg.pose.orientation.z = quat01[2]
msg.pose.orientation.w = quat01[3]

pub1.publish(msg)
```
### Funkcja kdl_dkin():
Funkcja rozpoczyna pracę od zdefiniowania i inicjacji globalnych zmiennych _pub_ służących do publikowania wiadomości. Zmienne te są wykorzystywane w funkcji _callback_. Globalna definicja pozwala uniknąć wielokrotnego ustawiania i przekazywania obiektów klasy _rospy.Publisher_.
```python
global pub1
global pub2
global pub3

pub1 = rospy.Publisher('kdl_rviz1', PoseStamped, queue_size = 1)
pub2 = rospy.Publisher('kdl_rviz2', PoseStamped, queue_size = 1)
pub3 = rospy.Publisher('kdl_rviz3', PoseStamped, queue_size = 1)
```
Następnie program zostaje zainicjowany jako _node_ systemu ROS
```python
rospy.init_node('KDL_DKIN', anonymous=True)
```
i przystępuje do odczytywania położeń początkowych modelu robota z serwera parametrów. W razie niepowodzenia praca programu jest zatrzymywana, a na ekranie pojawi się komunikat błędu (Jeśli program ma takie uprawnienia. W przeciwnym wypadku wiadomość jest przekierowana do _logerr_).
```python
for i in range(1,4):
	if rospy.has_param('/x%d' % i ):
		x.append( rospy.get_param('/x%d' % i ))
	else:
		print >> sys.stderr, "Failed reading parameters!"
		sys.exit(1)

	if rospy.has_param('/y%d' % i ):
		y.append( rospy.get_param('/y%d' % i ))
	else:
		print >> sys.stderr, "Failed reading parameters!"
		sys.exit(1)

	...
```
Program następnie inicjuje obiekt klasy _rospy.Subscriber_.
```python
rospy.Subscriber('/joint_states', JointState, callback, (x, y, z, roll, pitch, yaw ))
```
Funkcja kończy się wywołaniem
```python
rospy.spin()
```
które powstrzymuje program przed zamknięciem.