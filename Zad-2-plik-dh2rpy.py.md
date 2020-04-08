# Informacje dla użytkownika:

Do poprawnego działania program potrzebuje podania lokalizacji pliku z parametrami DH. Przykładową zawartość pliku przedstawiono poniżej:
```
imax: 3
alpha: 0 -1.57 0
theta: 0 0 0
a: 0 0 2
d: 0 0 0
```
Możliwe jest podanie pliku docelowego, w którym zostaną zapisane parametry RPY, jako drugi argument wywołania np.:
```
$ python dh2rpy.py dh.yaml rpy.yaml
```
W przypadku wykorzystywania programu do generacji parametrów dla modelu z zadania 2, można skorzystać z pliku launch:
```
$ roslaunch zad2 dh2rpy.launch
```
Program domyślnie pobierze parametry DH z pliku _dh.txt_ i zapisze wynik w pliku _param.yaml_ .
# Kod źródłowy programu generującego plik yaml z parametrami modelu robota:

```python
#!/usr/bin/env python

import sys
import rospy
import PyKDL
import math

def dh2rpy( inputFileDirectory, outputFileDirectory ):
	inFile = open(inputFileDirectory, 'r')
	data = inFile.readlines()
	inFile.close()

	words = []
	for line in data:
		words += line.split()

	imax = int(words[ words.index('imax:') + 1 ])
	alpha = []
	theta = []
	a = []
	d = []

	alphaIdx = words.index('alpha:') + 1
	thetaIdx = words.index('theta:') + 1
	aIdx = words.index('a:') + 1
	dIdx = words.index('d:') + 1

	for i in range(alphaIdx, alphaIdx + imax):
		alpha.append(float(words[i]))

	for i in range(thetaIdx, thetaIdx + imax):
		theta.append(float(words[i]))

	for i in range(aIdx, aIdx + imax):
		a.append(float(words[i]))

	for i in range(dIdx, dIdx + imax):
		d.append(float(words[i]))


	roll = []
	pitch = []
	yaw = []

	for i in range(0, imax):
		rot = PyKDL.Rotation.RotX(0)
		rot.DoRotX(alpha[i])
		rot.DoRotZ(theta[i])
		rpy = rot.GetRPY()
		roll.append(rpy[0])
		pitch.append(rpy[1])
		yaw.append(rpy[2])

	x = []
	y = []
	z = []

	for i in range(0, imax):
		x.append(a[i])
		y.append(d[i] * math.sin(alpha[i]))
		z.append(d[i] * math.cos(alpha[i]))


	outFile = open(outputFileDirectory, 'w')
	outFile.write("imax: %d\n" % imax)

	for i in range(0, imax):
		outFile.write("roll%d: %.2f\n" % ((i+1), roll[i]))
		outFile.write("pitch%d: %.2f\n" % ((i+1), pitch[i]))
		outFile.write("yaw%d: %.2f\n" % ((i+1), yaw[i]))
		outFile.write("x%d: %.2f\n" % ((i+1), x[i]))
		outFile.write("y%d: %.2f\n" % ((i+1), y[i]))
		outFile.write("z%d: %.2f\n" % ((i+1), z[i]))

	outFile.close()


if __name__ == '__main__':

	if len(sys.argv) == 1:
		print 'ERROR: No input file provided!'

	else:
		inDir = sys.argv[1]
		outDir = 'rpy.txt'
		if len(sys.argv) > 2:
			outDir = sys.argv[2]
		try:	
			dh2rpy( inDir, outDir )
		except rospy.ROSInterruptException:
			pass
```

# Opis segmentów kodu:
Program rozpoczyna działanie od wczytania argumentów wywołania. W razie braku odpowiedniej ilości argumentów program kończy pracę. 
```python
if len(sys.argv) == 1:
	print 'ERROR: No input file provided!'

else:
	inDir = sys.argv[1]
	outDir = 'rpy.txt'
	if len(sys.argv) > 2:
		outDir = sys.argv[2]
	try:	
		dh2rpy( inDir, outDir )
```
Następnie program otwiera plik wejściowy i wczytuje jego zawartość do zmiennej. Dane dzielone są na pojedyncze słowa i zapisywane w liście.
```python
inFile = open(inputFileDirectory, 'r')
data = inFile.readlines()
inFile.close()

words = []
for line in data:
	words += line.split()
```
Po odczytaniu, następuje zapis danych liczbowych w postaci zmiennych z wykorzystaniem znacznika długości listy "_imax_".
Wynikiem zapisu są cztery listy z wartościami parametrów: "_alpha_", "_theta_", "_a_" i "_d_".
```python
imax = int(words[ words.index('imax:') + 1 ])

...

alphaIdx = words.index('alpha:') + 1
thetaIdx = words.index('theta:') + 1
aIdx = words.index('a:') + 1
dIdx = words.index('d:') + 1

for i in range(alphaIdx, alphaIdx + imax):
	alpha.append(float(words[i]))

for i in range(thetaIdx, thetaIdx + imax):
	theta.append(float(words[i]))

for i in range(aIdx, aIdx + imax):
	a.append(float(words[i]))

for i in range(dIdx, dIdx + imax):
	d.append(float(words[i]))

```
Uzyskane zmienne wykorzystywane są do obliczeń obrotów i przesunięć. Przeliczanie obrotów realizowane jest za pomocą biblioteki _PyKDL_, która implementuje działania na macierzy rotacji. Wyniki tych obliczeń zapisywane są na osobnych listach "_roll_", "_pitch_" oraz "_yaw_".
```python
for i in range(0, imax):
	rot = PyKDL.Rotation.RotX(0)
	rot.DoRotX(alpha[i])
	rot.DoRotZ(theta[i])
	rpy = rot.GetRPY()
	roll.append(rpy[0])
	pitch.append(rpy[1])
	yaw.append(rpy[2])
```
Przesunięcia przeliczane są za pomocą prostych wzorów trygonometrycznych. Wyniki zapisywane są na listach "_x_", "_y_" i "_z_".
```python
for i in range(0, imax):
	x.append(a[i])
	y.append(d[i] * math.sin(alpha[i]))
	z.append(d[i] * math.cos(alpha[i]))
```
Po zakończeniu wszystkich obliczeń program otwiera plik wynikowy i zapisuje w nim otrzymane wartości parametrów. Operacja ta kończy działanie programu.
```python
outFile = open(outputFileDirectory, 'w')
outFile.write("imax: %d\n" % imax)

for i in range(0, imax):
	outFile.write("roll%d: %.2f\n" % ((i+1), roll[i]))
	outFile.write("pitch%d: %.2f\n" % ((i+1), pitch[i]))
	outFile.write("yaw%d: %.2f\n" % ((i+1), yaw[i]))
	outFile.write("x%d: %.2f\n" % ((i+1), x[i]))
	outFile.write("y%d: %.2f\n" % ((i+1), y[i]))
	outFile.write("z%d: %.2f\n" % ((i+1), z[i]))

outFile.close()
```
Parametry zapisywane są pojedynczo - każdy z nich otrzymuje unikalną nazwę oraz wartość, co ułatwia używanie pliku wyjściowego przez pliki _xacro_. Przykładową zawartość pliku wynikowego przedstawiono poniżej:
```
imax: 3
roll1: 0.00
pitch1: -0.00
yaw1: 0.00
x1: 0.00
y1: 0.00
z1: 0.00
roll2: -1.57
pitch2: -0.00
yaw2: 0.00
x2: 0.00
y2: -0.00
z2: 0.00
roll3: 0.00
pitch3: -0.00
yaw3: 0.00
x3: 2.00
y3: 0.00
z3: 0.00
``` 