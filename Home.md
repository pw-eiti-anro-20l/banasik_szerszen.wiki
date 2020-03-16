Welcome to the banasik_szerszen wiki!\
schemat i opis struktury systemu wraz z użytymi mechanizmami komunikacji:\
Równolegle pracują dwa nody:\
-turtlesim_node\
-turtle_custom_teleop1\
Komunikują się one przez topic turtle1/cmd_vel\
turtle_custom_teleop1 sprawdza na serwerze parametrów na jakie klawisze powinien reagować i w reakcji na nie wysyła odpowiednią wiadomość typu geometry_msgs.msg.Twist na topic turtle1/cmd_vel.\
 turtlesim_node odczytuje wiadomości z tego topicu i odpowiednio powoduje żółwiem.\
 Domyślnie sterowanie jest przypisane pod wsad, ale można je zmienić modyfikując parametry turtle1/keybindigs.