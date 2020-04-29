W celu przetstowania systemu najpierw uruchomiono rviz.launch a potem joint.launch.\
\
![graf](https://user-images.githubusercontent.com/48260452/80626406-ae070800-8a4e-11ea-8e99-8774541e38be.png)
\
Zostały stworzone węzły zgodnie z oczekiwaniami. Jint publikuje położenia stawów interpretowane przez robot_state_publishera, który pisze na temacie czytanym przez rviz. Oint pisze bezpośrednio do innego tematu 
czytanego przez rviz.\
\
Następnie wywołano jint_control_service w trybie liniowej interpolacji z argumentami pozycji {-3, -2, 1} w czasie 5.\
Orientację stawów w czasie przedstawia poniższy wykres.\
\
![liniowy](https://user-images.githubusercontent.com/48260452/80620697-9b88d080-8a46-11ea-8012-27141cc8af9f.png)
\
Jak widać dokonano prawidłowej interpolacji liniowej w zadanym czasie.
![liniowy2](https://user-images.githubusercontent.com/48260452/80620722-a5123880-8a46-11ea-9efc-602b738c417c.png)
![nieliniowy1](https://user-images.githubusercontent.com/48260452/80620748-ad6a7380-8a46-11ea-9e93-e8f34bb9fc2a.png)
![nieliniowyTeta2-5](https://user-images.githubusercontent.com/48260452/80620750-af343700-8a46-11ea-819f-f52eb557e787.png)
![ointLin](https://user-images.githubusercontent.com/48260452/80626430-b6f7d980-8a4e-11ea-800e-ae7678b61120.png)
![oinNielinpng](https://user-images.githubusercontent.com/48260452/80626444-be1ee780-8a4e-11ea-9d29-df05e5d7f41c.png)
