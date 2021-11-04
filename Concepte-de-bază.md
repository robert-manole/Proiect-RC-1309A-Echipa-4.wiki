La baza MQTT se află brokerul MQTT și clienții MQTT. Brokerul este responsabil pentru trimiterea mesajelor între expeditor și destinatarii de drept. Un client MQTT publică un mesaj către un broker, iar alți clienți se pot abona la broker pentru a primi mesaje. Fiecare mesaj MQTT include un topic. Un client publică un mesaj pentru un anumit topic, iar clienții MQTT se abonează la topicurile pe care doresc să le primească. Brokerul MQTT folosește topicurile și lista de abonați pentru a trimite mesaje către clienții corespunzători.

Un broker MQTT este capabil să rețină într-un buffer mesajele care nu pot fi trimise clienților MQTT care nu sunt conectați. Acest lucru devine foarte util pentru situațiile în care conexiunile la rețea sunt instabile. Pentru a sprijini transmiterea sigură a mesajelor, protocolul acceptă 3 tipuri diferite de mesaje de QoS(Quality of Service): 0 - cel mult o dată, 1 - cel puțin o dată și 2 - exact o dată.



