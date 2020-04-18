Plik nokdl_dkin.py jest pythonowym skryptem, który uruchamia węzeł o tej samej nazwie.\
Węzeł ten czyta z tematu /joint_states obrót stawów i na jego podstawie oblicza położenia poszczególnych stawów.\
Położenia te w postaci wiadomości typu PoseStamped zostają wysłane na tematy z których czyta Rviz.\
Na początku by operować na znanych z teori kinematyki narzędziach zdefiniowano kilka klas:\
```python
def Vec(x,y,z):
	return array([[x],[y],[z]])
```