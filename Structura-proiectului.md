Proiectul a fost realizat pe baza principiilor OOP, fiind alcatuit din urmatoarele clase: 
* Client
* Packets
* OS_Information
* GUI
Structura proiectului are la baza clasele Client si GUI, acestea utilizand restul claselor in diverse scopuri.

# Client
Realizeaza toate operatiile elementare ale unui client MQTT(Connect, Publish, Subscribe, Unsubscribe, PingReq, Disconnect). Aceste operatii utilizeaza structuri de pachete descrise in clasa Packets. Pe langa operatiile efective de trimis si primit pachete, clasa Client comunica cu interfata cu scopul de a putea vizualiza date precum topicurile la care acesta s-a abonat si mesajele de la acestea. De asemenea aici s-a implementat si mecanismul Keep Alive ce presupune trimiterea unui PingReq catre server in cazul in care serverul nu a receptionat niciun pachet de la client intr-un interval specificat de KeepAlive (ex: 60s) 

# GUI
In aceasta clasa se regasesc toate elementele interfetei si operatiile de comunicare cu clasa client. Pentru realizarea interfetei s-a utilizat modulul tkinter.

Primul frame afisat la o prima rulare a aplicatiei este cel de login care realizeaza conexiunea dintre Client si Server.
![](https://user-images.githubusercontent.com/92849369/149315688-330bc663-5614-4cfd-8ee1-75829d2dd6d5.png)

Odata ce conectarea s-a realizat cu succes aplicatia afiseaza un frame cu 2 paneluri ce corespund operatiilor de publish si subscribe/unsubscribe

## Panelul Publisher
![](https://user-images.githubusercontent.com/92849369/149316956-76fd397b-1ed0-4cad-ad4b-e15737b94cc3.png)

Contine un combobox pentru a putea selecta topicul la care clientul doreste sa publice un mesaj. De asemenea mai jos pe langa butonul de Publish exista si 3 RadioButtons utilizate pentru a selecta tipul de QoS(0, 1, 2) prin care dorim sa transmitem pachetul de Publish.

## Panelul Subscriber
![](https://user-images.githubusercontent.com/92849369/149316960-77299c03-19c2-4c74-8f07-68191684c064.png)

Asemanator panelului de Publisher, interfata contine un combobox utilizat de data aceasta ca selectie pentru operatiile de subscribe si unsubscribe. Sub acestea au fost plasate 2 TextBox-uri. In primul sunt scrise topicurile la care clientul curent s-a abonat iar in cel de-al doilea mesajele primite de la topicurile corespunzatoare.

# Packets
Scopul clasei Packets este de a compune pachetele necesare operatiilor din clasa Client, la nivelul acesteia realizandu-se parsari diferite pentru fiecare pachet. Pachetele sunt de urmatoarele tipuri: Connect, Publish, Subscribe, Unsubscribe, Disconnect, PingReq.
Fiecare pachet este format din Fixed Header, Variable Header si Payload. Cele mai semnificative pachete sunt cele de Connect si Publish.
Pachetul Connect are in componenta Payload-ului mecanismul LastWill, dar si datele de logare ale clientului, iar in zona Variable Header-ului se seteaza KeepAlive-ul necesar pentru operatia de PingReq.

Pachetul Publish contine mesajul care urmeaza sa fie primit de clientii abonati la topicul aferent, dar si nivelurile QoS ale acelui mesaj. In functie de lungimea pachetului codificare difera prin numarul de bytes necesari. In cazul in care lungimea este mai mare de 127 si mai mica decat 16383 trebuie adaugat un byte in plus pentru reprezentarea acesteia.


