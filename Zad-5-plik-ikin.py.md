Jest to skrypt związany z węzłem o tej samej nazwie. Jego zadaniem jest obliczanie kątów obrotu 3 stawów manipulatora na podstawie kątów przed ruchem i docelowego położenia końcówki roboczej.\
\
Najpierw zostanie omówiona funkcja inicjująca węzeł:
\
```python
def ikin():
	global theta_now
	global pub

	theta_now = [0.0]*3
	pub = rospy.Publisher('/joint_states', JointState, queue_size = 1)
	rospy.init_node('ikin')
```
\
Program korzysta z 2 zmiennych globalnych. Zmienna theta_now symbolizuje kąty stawów przed ruchem. Zmienna pub to publisher który będzie wykorzystany przy publikowaniu obliczonych kątów.\
\
```python

```