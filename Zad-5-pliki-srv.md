Zadanie to zawiera plik OintControl.srv, który został opisany w wiki do zadania 4.\
Nowy plik OintCyclic.srv definiuje strunkturę związaną z usługą poruszania manipulatora po elipsie lub prostokącie.
```
string mode
float64 a
float64 b
float64 z
float64 cycle_time
int8 cycle_count
---
string message
```
Struktura zawiera następujące pola:\
**_mode_** - tryb, powinien być 'rectangular' lub 'eliptic'\
**_a_** - szerokość prostokąta lub wielka półoś elipsy\
**_b_** - wysokość prostokąta lub mała półoś elipsy\
**_z_** - poziom na jakim będzie rysowany kształt\
**_cycle_time_** - czas pojedynczego cyklu\
**_cycle_count_** - liczba cykli\
\
Wywyołanie tej usługi powoduje ciągłe przesunięcie manipulatora na zadaną trajektorię i wykonanie zadanej liczby obrotów.