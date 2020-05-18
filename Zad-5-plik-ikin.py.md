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
```
Dla skrócenia zapisu tworzone są zmienne odpowiadające 3 współrzędnym zadanej pozycji. Pzy geometrii manipulatora wygodniejszy jest opis w układzie biegunowym, więc obliczany jest promień.
```
	if r < 1.3 or r > 3:
		rospy.logerr("Point exceeded workpace")
		return
```
Założono w ramach ograniczenia że staw z końcówką roboczą nie może zgiąc się bardziej niż do $\frac{3$\pi}{4}$. Poza tym manipulator może maksymalnie się wydłużyć do sumy długości ramienia i narzędzia.\
	$\sum_{x = a}^{b} f(x)$
\
Te ograniczenia przestrzeni roboczej można łatwo zapisać w układzie biegunowym. Przy wyjściu poza przestrzeń roboczą wypisywany jest błąd i nie jest publikowane żadne położenie stawów, więc ramię stoi w miejscu.\
\
Nie blokuje się tutaj sięgnięcia manipulatora "pod podłogę" ponieważ nie jest oczywiste jak miałby być on zastosowany.