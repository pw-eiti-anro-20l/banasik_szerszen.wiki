Plik nokdl_dkin.py jest pythonowym skryptem, który uruchamia węzeł o tej samej nazwie.\
Węzeł ten czyta z tematu /joint_states obrót stawów i na jego podstawie oblicza położenia poszczególnych stawów.\
Położenia te w postaci wiadomości typu PoseStamped zostają wysłane na tematy z których czyta Rviz.\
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
Klasa Rpy reprezentuje macierz obrotu w notacji roll pitch yaw.\
Jest ona wykorzystywana do opisu obrotu stawu względem stawu poprzedzającego.
```python
def T(rot, vec):
	t = append(rot,vec, axis=1)
	t = append(t, array([[0,0,0,1]]), axis=0)
	return t
```
Klasa T reprezentuje macierz przekształcenia jednorodnego, tworzoną na podstawie wektora przesunięcia\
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
Klasa Quat reprezentuje kwaternion opisujący obrót. Powstaje on na podstawie macierzy obrotu.\
\
Następnie definiowana jest metoda callback(). Jest ona wywoływana zawesze gdy na słuchanym temacie /joint_states\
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
Args to tablica zawierająca argumenty przekazywane do callback() z zewnątrz. W tym wypadku przekazywane są stałe,\
opisujące wzajemne położenie dwóch stawów, odczytane dalej w programie z serwera parametrów.\
Data to obiekt reprezentujący odebraną wiadomość. Program dalej będzie do niego sięgać.