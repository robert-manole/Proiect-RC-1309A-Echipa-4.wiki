Proiectul a fost realizat pe baza principiilor OOP, fiind alcatuit din urmatoarele clase: 
* Client
* Packets
* OS_Information
* GUI
Structura proiectului are la baza clasele Client si GUI, acestea utilizand restul claselor in diverse scopuri.

# Client
Realizeaza toate operatiile elementare ale unui client MQTT(Connect, Publish, Subscribe, Unsubscribe, PingReq, Disconnect). Aceste operatii utilizeaza structuri de pachete descrise in clasa Packets. Pe langa operatiile efective de trimis si primit pachete, clasa Client comunica cu interfata cu scopul de a putea vizualiza date precum topicurile la care acesta s-a abonat si mesajele de la acestea. De asemenea aici s-a implementat si mecanismul Keep Alive ce presupune trimiterea unui PingReq catre server in cazul in care serverul nu a receptionat niciun pachet de la client intr-un interval specificat de KeepAlive (ex: 60s) 

# GUI
In aceasta clasa se regasesc toate elementele interfetei si operatiile de comunicare cu clasa client. 
![](https://user-images.githubusercontent.com/92849369/149315688-330bc663-5614-4cfd-8ee1-75829d2dd6d5.png)

# Packets
