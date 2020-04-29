Jest to węzeł związany z usługą interpolującą ruch i obrót układu współrzędnych.\
Na początku zdefiniowane są funkcje interpolujące.\
```python
def linear_interpolation(t, x0, x1, time_period):
    return x0 + (x1-x0)*t/time_period

def polynomial_interpolation(t, x0, x1, time_period):
    a = -2*(x1-x0)/(time_period**3)
    b = 3*(x1-x0)/(time_period**2)

    return x0 + b*(t**2) + a*(t**3)
```
Obliczają one wartość pojedynczej zmiennej w danej chwili czasowej na podstawie wartości początkowej i końcowej oraz czasu ruchu. Interpolacja liniowa korzysta ze znanego wzoru. Interpolacja wielomianowa stosuje wielomian 3 stopnia o współczynnikach dobranych w taki sposób by:\
-przebieg prędkości był ciągły tj. równy 0 na początku i końcu,\
-wartość położenia na początku i konću ruchu była zgodna z podaną.