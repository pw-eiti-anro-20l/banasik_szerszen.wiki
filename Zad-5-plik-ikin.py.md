Jest to skrypt związany z węzłem o tej samej nazwie. Jego zadaniem jest obliczanie kątów obrotu 3 stawów manipulatora na podstawie kątów przed ruchem i docelowego położenia końcówki roboczej.\
\
Najpierw zostanie omówiona funkcja inicjująca węzeł:
```python
def ikin():
	global theta_now
	global pub

	theta_now = [0.0]*3
	pub = rospy.Publisher('/joint_states', JointState, queue_size = 1)
	rospy.init_node('ikin')
```
Program korzysta z 2 zmiennych globalnych. Zmienna theta_now symbolizuje kąty stawów przed ruchem. Przy tworzeniu węzła zakłada się zerowe kąty początkowe. Zmienna pub to publisher który będzie wykorzystany przy publikowaniu obliczonych kątów.
```python
	if rospy.has_param('tool_length'):
		tool_length = rospy.get_param('tool_length')
	else:
		print >> sys.stderr, "Failed reading parameters!"
		sys.exit(1)

	if rospy.has_param('/x3' ):
		a2 = rospy.get_param('x3')
	else:
		print >> sys.stderr, "Failed reading parameters!"
		sys.exit(1)
```
Długości ramienia oraz końcówki manipulatora są wczytywane z serwera paremtrów. Sprawdzane jest czy parametry istnieją. Długość ramienia manipulatora w notacji xyzrpy przyjętej w poprzednich zadaniach to x3.
```python
	rospy.Subscriber('/oint_rviz_pose', PoseStamped, callback, (tool_length, a2) )
	print "Ready for inverse kinematics task!"

	rospy.spin()
```
Węzeł słucha tematu z którego bierze zadane położenie końcówki. Gotowość inicjalizacji węzła sygnalizuje komunikat na terminalu. Polecenie spin() sprawia że program działa aż do ręcznego zabicia.\
\
Zawsze gdy na słuchanym temacie pojawi się wiadomość wywoływana jest funkcja callback()
```python
def callback(data, args):
	global theta_now
	global pub

	tl = args[0]
	a2 = args[1]
```
Funkcja callback() wykorzystuje wcześniej opisane zmienne globalne i wczytane parametry manipulatora.
```python
        x = data.pose.position.x
	y = data.pose.position.y
	z = data.pose.position.z
	r2 = x**2 + y**2 + z**2
	r = sqrt(r2)
        ...
        beta = abs(atan2( z,sqrt(x**2 + y**2 ) ))
```
Dla skrócenia zapisu tworzone są zmienne odpowiadające 3 współrzędnym zadanej pozycji. Przy geometrii manipulatora wygodny jest opis w układzie sferycznym, więc obliczany jest promień oraz beta odpowiadające szerokości geograficznej.
![image](https://user-images.githubusercontent.com/48260452/82226132-675a4e80-9926-11ea-950f-52e029ec100c.png)
Nazwa została zmieniona z theta na beta, by uniknąć konfliktu oznaczeń.
```
	if r < sqrt(a2**2 + tl**2 - 1.41*a2*tl) or r > a2+tl:
		rospy.logerr("Point exceeded workpace")
		return
```
Założono w ramach ograniczenia że staw z końcówką roboczą nie może zgiąc się bardziej niż do 3/4 pi. Poza tym manipulator może maksymalnie się wydłużyć do sumy długości ramienia i narzędzia.\
Nie blokuje się tutaj sięgnięcia manipulatora "pod podłogę", ponieważ nie jest oczywiste jak miałby być on zastosowany.
Wszystkie te ograniczenia można sprowadzić do prostego warunku na promień. Wartość minimalna jest obliczana z twierdzenia cosinusów.\
Przy wyjściu poza przestrzeń roboczą wypisywany jest błąd i nie jest publikowane żadne położenie stawów, więc ramię stoi w miejscu.

```python
	theta1_list = []
	theta2_list = []
	theta3_list = []
```
Ponieważ w kinematyce odwrotnej pojawia się wiele rozwiązań, dla każdego z 3 stawów zostanie stworzona lista kątów umożliwiających osiągnięcie zadanego położenia.
```python
	theta1_list += [atan2(y,x)]
	theta1_list += [atan2(y,x) + 3.14]
```
W prypadku pierwszego kąta istnieją dwa rozwiązania: Pierwsze jest trywialne. Drugie jest skierowane w przeciwną stronę niż położenie docelowe i zakłada obrót drugiego stawu większy niż 90 stopni.
![image](https://user-images.githubusercontent.com/48260452/82227903-aee1da00-9928-11ea-9271-d3c26b714005.png)
```python
	theta2_list += [abs(acos( (r2 + a2**2 - tl**2)/(2*a2*r) )) - beta]
	theta2_list += [-abs(acos( (r2 + a2**2 - tl**2)/(2*a2*r) )) - beta]
	theta2_list += [-abs(acos( (r2 + a2**2 - tl**2)/(2*a2*r) )) + beta - 3.14]
	theta2_list += [abs(acos( (r2 + a2**2 - tl**2)/(2*a2*r) )) + beta - 3.14]
```
Dla drugiego kąta istnieją 4 rozwiązania. Dwa pierwsze dotyczą kąta obrotu mniejszego niż 90 stopni. Pierwsze rozwiązanie można zobrazować jako "chwyt od dołu", drugie jako "chwyt od góry". Rozwiązanie trzecie i czwatre są analogiczne z tym że zakładają ruch powyżej kąta 90 stopni.\
Wartości kątów zostały obliczone z twierdzenia cosinusów. Wartość kąta jest definiowana przez promień we współrzędnych sferycznych.\
![image](https://user-images.githubusercontent.com/48260452/82246763-9633ed00-9945-11ea-84c4-7117ff2f609e.png)
```python
	theta3_list += [acos( (r2 - a2**2 - tl**2)/(2*a2*tl) )]
	theta3_list += [-acos( (r2 - a2**2 - tl**2)/(2*a2*tl) )]
```
Dla trzeciego kąta istnieją 2 rozwiązana związane z tym czy drugi staw wymusza łapanie "od góry" czy "dołu". Wartość kąta jest definiowana przez promień we współrzędnych sferycznych.
```python
	if abs(theta1_list[0] - theta_now[0]) > 6:
		theta1 = theta1_list[0]
		flag1 = True
	elif abs(theta1_list[1] - theta_now[0]) > 6:
		theta1 = theta1_list[1]
		flag1 = False
```
Pierwsze dwa warunki logiczne zabezpieczają przed błędem przy przejściu przez ujemną część osi x, gdzie wymuszamy skok z kąta 3.14 do -3.14, który nie jest możliwe przy poniższych warunkach.
```python
	elif abs(theta1_list[0] - theta_now[0]) < abs(theta1_list[1] - theta_now[0]):
		theta1 = theta1_list[0]
		flag1 = True
	else:
		theta1 = theta1_list[1]
		flag1 = False
```
Sprawdzane jest które z 2 rozwiązań jest bliżej obecnej pozycji i to jest wybierane.\
Flaga 1 sygnalizuje czy staw 2 powinien wykorzystywać zestaw kątów powyżej 90 stopni.
```python
	if flag1:
		if abs(theta2_list[0] - theta_now[1] + 0.01) < abs(theta2_list[1] - theta_now[1]):
			theta2 = theta2_list[0]
			flag2 = True
		else:
			theta2 = theta2_list[1]
			flag2 = False

	else:
		if abs(theta2_list[2] - theta_now[1]) < abs(theta2_list[3] - theta_now[1]):
			theta2 = theta2_list[2]
			flag2 = False
		else:
			theta2 = theta2_list[3]
			flag2 = True
```
Wybierany jest kąt bliższy obecnej orientacji stawu. Flaga 2 informuje trzeci staw jak się ustawić.
```python
	if flag2:
		theta3 = theta3_list[1]
	else:
		theta3 = theta3_list[0]
```
```python
	if abs(x) < 0.01 and abs(y) < 0.01:
		theta1 = theta_now[0]
		theta2 = theta_now[1]
		theta3 = theta_now[2]
```
Wprowadzono zabezpieczenie przed gwałtownymi ruchami jakie występowały przy położeniach bliskich pionowi.
```python
	theta_now = [theta1, theta2, theta3]
```
Położenie początkowe jest aktualizowane do przyszłego zadania.
```python
	msg = JointState()
	msg.name = ['joint1', 'joint2', 'joint3']
	msg.header.stamp = rospy.get_rostime()
	msg.position = theta_now
	pub.publish(msg)
```
Wiadomość z nowymi kątami stawów jest publikowana.