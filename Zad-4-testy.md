W celu przetstowania systemu najpierw uruchomiono rviz.launch a potem joint.launch.\
\
![graf](https://user-images.githubusercontent.com/48260452/80626406-ae070800-8a4e-11ea-8e99-8774541e38be.png)
\
Zostały stworzone węzły i tematy zgodnie z oczekiwaniami. Węzeł jint publikuje położenia stawów na temacie Joint_states. Węzeł robot_state_publisher czyta z tego tematu i pisze na temacie tf czytanym przez rviz. Węzeł oint pisze bezpośrednio do tematu oint_rviz czytanego przez rviz.\
\
Następnie wywołano jint_control_service w trybie liniowej interpolacji z argumentami pozycji {-3, -2, 1} w czasie 5.
Orientację stawów w czasie przedstawia poniższy wykres.\
\
![liniowy](https://user-images.githubusercontent.com/48260452/80620697-9b88d080-8a46-11ea-8012-27141cc8af9f.png)
\
Jak widać dokonano prawidłowej interpolacji liniowej w zadanym czasie.\
\
Następnie powtórzono wywołanie z zerowym położeniem stawów.\
\
![liniowy2](https://user-images.githubusercontent.com/48260452/80620722-a5123880-8a46-11ea-9efc-602b738c417c.png)
\
Po raz kolejny otrzymano przewidywany przebieg.\
\
Następnie wywołano service w trybie interpolacji wielomianowej z argumentami {1.5, -3, -1.5}\
\
![nieliniowy1](https://user-images.githubusercontent.com/48260452/80620748-ad6a7380-8a46-11ea-9e93-e8f34bb9fc2a.png)
\
Widoczne jest że przebieg jest nielinowy. Można ocenić że nachylenie przebiegów położenia, będące proporcjonalne do prędkości, spełnia założenia ciągłości. Na początku jest zerowe i rośnie. W połowie ruchu osiąga maksimum a potem znów opada do 0.\
\
Przetestowano funkcjonalność ograniczania ruchu w stawach. Jako argumenty podano {1.5, -5, -1.5}.\
Drugi staw może się maksymalnie obrócić do -3.14.\
\
![nieliniowyTeta2-5](https://user-images.githubusercontent.com/48260452/80620750-af343700-8a46-11ea-819f-f52eb557e787.png)
\
Mechanizm ucinania zadziałał. Argument został zmieniony na granicę zakresu i został wykonany płynny ruch, podobny do tego z poprzedniego przypadku. Mechanizm ten działa dla każdego z 3 stawów. Gdy dojdzie do ucięcia wypisana zostaje stosowna wiadomość.\
\
Następnie przetestowano oint_control_service.\
Kod tej usługi jest w większości dzielony z kodem jint_control_service, więc jeśli poprzedni działał, ten również powinien.\
Wywołano interpolację w trybie liniowym i wielomianowym dla argumentów położenia{2 1 3}\
\
![ointLin](https://user-images.githubusercontent.com/48260452/80626430-b6f7d980-8a4e-11ea-800e-ae7678b61120.png)
![oinNielinpng](https://user-images.githubusercontent.com/48260452/80626444-be1ee780-8a4e-11ea-9d29-df05e5d7f41c.png)
\
Interpolacja położenia działa zgodnie z założeniami, podobnie jak dla jint.\
\
Następnie do obu usług podawano jako argument zerowy lub ujemny czas ruchu. Za każdym razem wypisywany był tylko komunikat błednego argumentu i nie wykonywano żadnego ruchu. Zabezpieczenie zadziałało zgodnie z założeniem.\
\
Do obu usług próbowano podać jako tryb interpolacji losowe ciągi znaków. Podobnie jak przy nieprawidłowym czasie wypisywany był tylko stosowny komunikat.\
\
Śledzenie na wykresie interpolacji orientacji w podobny sposób, jak położenia w powyższych przypadkach, nie jest możliwe. Ponżiej zamieszczono wyniki interpolacji liniowej a pod spodem wielomianowej.\
\
![lin](https://user-images.githubusercontent.com/48260452/80682126-3a064780-8ac2-11ea-99b6-eee5117c91b8.png)
![poly](https://user-images.githubusercontent.com/48260452/80682123-396db100-8ac2-11ea-80f7-cdfe84a7db17.png)
\
Powodem takiego kształtu wykresów jest to że interpolowany jest kąt obrotu, co prowadzi do ruchu zgodnego z założeniami.\
Jednak na podstawie chwilowego kąta tworzony jest kwaternion i to on wysyłany jest w wiadomości.\
Trajektorie 4 wartości kwaternionu niewiele mówią o przebiegu zmian orientacji.\
Potwierdzono jedynie, że orientacja końcowa jest zgodna z zadaną i w przypadku interpolacji wielomianowej przebiegi mają ciągłą pochodną. Organoleptycznie oceniono, że obrót odbywa się wokół jednej osi.