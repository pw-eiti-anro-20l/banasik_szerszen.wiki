Plik nokdl_dkin.py jest pythonowym skryptem, który uruchamia węzeł o tej samej nazwie.
Węzeł ten czyta z tematu /joint_states obrót stawów i na jego podstawie oblicza położenia poszczególnych stawów.
Położenia te w postaci wiadomości typu PoseStamped zostają wysłane na tematy z których czyta Rviz.\
\
Na początku by operować na znanych z teori kinematyki narzędziach zdefiniowano kilka klas:
```python
def Vec(x,y,z):
	return array([[x],[y],[z]])
```
Klasa Vec reprezentuje wektor położenia stawu w układzie współrzędnych poprzedzającego stawu.
```python
def Rpy(roll, pitch, yaw):
	return array([[cos(yaw)*cos(pitch),
                       -sin(yaw)*cos(roll)+cos(yaw)*sin(pitch)*sin(roll),
                       sin(yaw)*sin(roll)+cos(yaw)*sin(pitch)*cos(roll)],
		      [sin(yaw)*cos(pitch),
                       cos(yaw)*cos(roll)+sin(yaw)*sin(pitch)*sin(roll),
                       -cos(yaw)*sin(roll)+sin(yaw)*sin(pitch)*cos(roll)],
		      [-sin(pitch),
                       cos(pitch)*sin(roll),
                       cos(pitch)*cos(roll)]])
```
Klasa Rpy reprezentuje macierz obrotu w notacji roll pitch yaw.
Jest ona wykorzystywana do opisu obrotu stawu względem stawu poprzedzającego.
```python
def T(rot, vec):
	t = append(rot,vec, axis=1)
	t = append(t, array([[0,0,0,1]]), axis=0)
	return t
```
Klasa T reprezentuje macierz przekształcenia jednorodnego, tworzoną na podstawie wektora przesunięcia
oraz macierzy obrotu.
```python
def Quat(rot):
	w = sqrt(1+rot[0,0]+rot[1,1]+rot[2,2])/2

	if w == 0:
		return [0, 0, 0, 0]

	x = (rot[2,1]-rot[1,2])/(4*w)
	y = (rot[0,2]-rot[2,0])/(4*w)
	z = (rot[1,0]-rot[0,1])/(4*w)
	return [x, y, z, w]
```
Klasa Quat reprezentuje kwaternion opisujący obrót. Powstaje on na podstawie macierzy obrotu.
\
Następnie definiowana jest metoda callback(). Jest ona wywoływana zawesze gdy na słuchanym temacie /joint_states
pojawi się nowa wiadamość.
```python
def callback(data, args):
	x = args[0]
	y = args[1]
	z = args[2]
	roll = args[3]
	pitch = args[4]
	yaw = args[5]
```
Args to tablica zawierająca argumenty przekazywane do callback() z zewnątrz. W tym wypadku przekazywane są stałe,
opisujące wzajemne położenie dwóch stawów, odczytane dalej w programie z serwera parametrów.
Data to obiekt reprezentujący odebraną wiadomość. Program dalej będzie do niego sięgać.
```python
	rot1 = Rpy(roll[0], pitch[0], yaw[0])
	rot2 = Rpy(roll[1], pitch[1], yaw[1])
	rot3 = Rpy(roll[2], pitch[2], yaw[2])

	vec1 = Vec(x[0],y[0],z[0])
	vec2 = Vec(x[1],y[1],z[1])
	vec3 = Vec(x[2],y[2],z[2])
```
Na podstawie stałych opisujących model tworzone są znane z kinematyki wektory przesunięcia i macierze obrotu.
```python
	rotZ1 = Rpy(0,0,data.position[0])
	rotZ2 = Rpy(0,0,data.position[1])
	rotZ3 = Rpy(0,0,data.position[2])
```
Powyższe macierze obrotu reprezentują obrót w stawie. Zostają one stworzone na podstawie danych z wiadomości odczytanej z tematu /joint_states.
```python
	rot1 = dot(rot1, rotZ1)
	rot2 = dot(rot2, rotZ2)
	rot3 = dot(rot3, rotZ3)
```
Ostateczny wzajemny obrót dwóch stawów powstaje przez pomnożenie przez siebie dwóch macierzy obrotu, przypomnijmy:\
-rot1 reprezentuje początkową orientację stawu\
-rotZ1 reprezentuje zmianę orientacji przez obrót w stawie\
```python
	T01 = T(rot1, vec1)
	T12 = T(rot2, vec2)
	T23 = T(rot3, vec3)
```
Na podstawie obrotu i położenia powstają macierze przekształcenia jednorodnego.
```python
	T02 = dot(T01, T12)
	T03 = dot(T02, T23)
```
Kolejne macierze przekształcenia jednorodnego powstają zgodnie z teorią kinematyki, przez mnożenie przekształceń.
```python
	quat01 = Quat(T01)
	quat02 = Quat(T02)
	quat03 = Quat(T03)

	if quat01[3] == 0 or quat02[3] == 0 or quat03[3] == 0:
		rospy.logerr("quaternion calculation failed")
		return
```
Ponieważ wiadomość PostStamped wymaga opisu obrotu przez kwaternion, na podstawie macierzy przekształcenia jednorodnego tworzymy kwaterniony. Jest to możliwe ponieważ elementy w lewym górnym rogu tych macierzy są macierzami obrotu.\
\
Od razu sprawdzane jest czy dany obrót można opisać kwaternionem. Jeśli nie to element w o indeksie 3 będzie równy 0. W takiej sytuacji położenia stawów nie są publikowane i wypisywana jest odpowiednia wiadomość o błędzie.
```python
msg = PoseStamped()
	msg.header.stamp = data.header.stamp
	msg.header.frame_id = "/base_link"

	msg.pose.position.x = T01[0,3]
	msg.pose.position.y = T01[1,3]
	msg.pose.position.z = T01[2,3]

	msg.pose.orientation.x = quat01[0]
	msg.pose.orientation.y = quat01[1]
	msg.pose.orientation.z = quat01[2]
	msg.pose.orientation.w = quat01[3]

	pub1.publish(msg)
```
Później tworzone są wiadomości typu PoseStamped na podstawie obliczonych wcześniej macierzy przekształcenia jednorodnego i kwaternionów. Niezbędne jest podanie frame_id, które definiuje ustalony układ współrzędnych - w naszym modelu base_link.
Stamp oznaczający czas ustawia się na czas odebranej wiadomości.\
\
Przez 3 publishery publikowane są 3 wiadomości na 3 osobne tematy. Każda określa położenie jednego z 3 stawów.
```python
def nokdl_dkin():
	
	global pub1
	global pub2
	global pub3

	pub1 = rospy.Publisher('nokdl_rviz1', PoseStamped, queue_size = 1)
	pub2 = rospy.Publisher('nokdl_rviz2', PoseStamped, queue_size = 1)
	pub3 = rospy.Publisher('nokdl_rviz3', PoseStamped, queue_size = 1)

	rospy.init_node('NOKDL_DKIN', anonymous=True)
```
Poniżej znajudje się definicja głównego obiektu, związanego z węzłem o tej samej nazwie. Przy inicjalizacji obiektu tworzone są 3 publishery. Muszą one być zmiennymi globalnymi by były widoczne w callback(). Każdy publisher związany jest ze swoim tematem na który publikuje położenie swojego stawu.
```python
	x = []
```
```python
	for i in range(1,4):
		if rospy.has_param('/x%d' % i ):
			x.append( rospy.get_param('/x%d' % i ))
		else:
			print >> sys.stderr, "Failed reading parameters!"
			sys.exit(1)
``` 
Przy tworzeniu głównego obiektu, z serwera patrametrów, wczytywane są stałe określające geometrę manipulatora. Każda z sześcu stałych wczytywana jest w ten sam sposób.\
\
Na przykład tablica x reprezentuje położenia x dla każdego stawu. Ma więc 3 elementy dla robota o 3 stawach. Prametry x1, x2, x3 są więc ładowane do niej w pętli.\
\
Sprawdzane jest czy parametry istnieją i jeśli nie wypisywany jest błąd i program się zamyka.
```python
	rospy.Subscriber('/joint_states', JointState, callback, (x, y, z, roll, pitch, yaw ))
	
	rospy.spin()
```
Główny węzeł słucha tematu /joint_states przez Subscribera. Ostatnim argumentem konstruktora Subscribera jest tablica argumentów przekazywanych do metody callback(). Składa się ona z wczytanych parametrów.\
\
By program pozostawał włączony dopóki nie zostanie ręcznie zkillowany wywoływana jest funkcja rospy.spin().
```python
if __name__ == '__main__':
	try:
		nokdl_dkin()
	except rospy.ROSInterruptException:
		pass
```
Na końcu znajduje się standarowa inicjalizacja głównego obiektu z zabrzpieczeniem przed błędami.