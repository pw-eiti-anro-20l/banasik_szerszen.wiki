Najpierw sprawdzono poprawność najprostszego zadania ruchu po prostej:\
\
![prosta](https://user-images.githubusercontent.com/48260452/82283973-2733b400-9998-11ea-9b53-8f1a224c157a.png)\
\
![prosta2](https://user-images.githubusercontent.com/48260452/82283975-2733b400-9998-11ea-8e16-c8a9787de719.png)\
\
Nie pojawiają się skoki kątów stawów. Pozycja końcowa jest zgodna z zadaną. Końcówka modelu robota i zadane położenie oznaczone przez oś pokrywają się.\
Następnie spróbowano przerzucić ramię przez położenie pionowe:\
\
![przezSrodek](https://user-images.githubusercontent.com/48260452/82283979-2864e100-9998-11ea-80ed-7af2b86190b9.png)\
\
![PrzezSrodek](https://user-images.githubusercontent.com/48260452/82283980-2864e100-9998-11ea-90af-7feea714f41d.png)\
\
Ruch odbył się bez skoków ani drgań. Pozycja końcowa jest zgodna z zadaną.\
Następnie sprawdzono jak program radzi sobie z pełnym obrotem ramienia:\
\
![przezTyl](https://user-images.githubusercontent.com/48260452/82283981-28fd7780-9998-11ea-9a0e-ee772ac577d2.png)\
\
![przezTyl2](https://user-images.githubusercontent.com/48260452/82283982-29960e00-9998-11ea-8248-8adf12025f01.png)\
\
Staw pierwszy skacze o 6.28 co równa się cyklowi obrotu, czyli ruch jest ciągły.\
Następnie spróbowano postawić ramię do pionu:\
\
![doPionu](https://user-images.githubusercontent.com/48260452/82283968-24d15a00-9998-11ea-8afd-4d4cd19db6c5.png)\
\
Stanięcie w pionie nie spowodowało żadnych drgań stawów. Ruch wciąż jest płynny.\
Sprawdzono działanie zabezpieczeń związanych z wychodzeniem poza zasięg ramienia:\
\
![zakresWew](https://user-images.githubusercontent.com/48260452/82283985-2a2ea480-9998-11ea-8d47-35a347e330c8.png)\
\
![pozaZakres](https://user-images.githubusercontent.com/48260452/82283972-269b1d80-9998-11ea-819d-79835fde1163.png)\
\
Zarówno przy zbyt małej jak i zbyt dużej odległości położenia zadanego program przestaje obliczać kolejne położenia co oznacza zatrzymanie robota na granicy zasięgu. Komunikat o błędzie jest prawidłowo logowany.\
Następnie spróbowano dokonać ruchu po elipsie:\
\
![elipsa](https://user-images.githubusercontent.com/48260452/82283970-2569f080-9998-11ea-94bc-3fb33f71a4fc.png)\
\
![elipsa2](https://user-images.githubusercontent.com/48260452/82283971-26028700-9998-11ea-938f-1a9c6594b2a4.png)\
\
Pojedynczy obrót został wykonany prawidłowo. Parametry elipsy zgadzają się z zadanymi\
Ramię prawidłowo znajduje najbliższy punkt elipsy i porusza się do niego przed rozpoczęciem cykli, i w nim też kończy.\
Zadano ruch po prostokącie:\
\
![prostokat](https://user-images.githubusercontent.com/48260452/82283977-27cc4a80-9998-11ea-8258-eddf4f11ff22.png)\
\
Ruch po prostokącie został wykonany prawidłowo. Parametry prostokąta zgadzają się z zadanymi.\
Ramię prawidłowo znajudje najbliższy wirzchołek prostokąta i porusz się do niego.\
Następnie spróbowano dokonać 3 obrotów:\
\
![wiele obrotow](https://user-images.githubusercontent.com/48260452/82283984-29960e00-9998-11ea-8a40-5fbfe90d1f3e.png)\
\
Wykonane zostały dokładnie 3 obroty. Przebiegi kątów stawów są ciągłe.
