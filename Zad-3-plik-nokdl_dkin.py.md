Plik nokdl_dkin.py jest pythonowym skryptem, który uruchamia węzeł o tej samej nazwie.\
Węzeł ten czyta z tematu /joint_states obrót stawów i na jego podstawie oblicza położenia poszczególnych stawów.\
Położenia te w postaci wiadomości typu PoseStamped zostają wysłane na tematy z których czyta Rviz.\
Na początku by operować na znanych z teori kinematyki narzędziach zdefiniowano kilka klas:
```python
def Vec(x,y,z):
	return array([[x],[y],[z]])
```
Klasa wektor reprezentuje położenie stawu w układzie współrzędnych poprzedzającego stawu.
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