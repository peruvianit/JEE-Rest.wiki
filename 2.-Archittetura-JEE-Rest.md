**1. Archittetura**<br>
L'archittetura JEE è articolata secondo lo schema riportato in figura:<br>
![](https://github.com/peruvianit/JEE-Rest/blob/master/Wiki/media/images/Archittetura_JEE%20Rest.jpg?raw=true)**1.1 Componente Dati**<br>
La componente dati sara implementata attraverso il DBMS relazione Oracle 11g.

**1.2 Componente Server**<br>
La componente server svolge prevalentemente le seguenti cose:<br>
● Si occupa di colloquiare con la base dati fornendo lo strato software di modellizzazione dei dati secondo lo standard JPA.<br>
● Espone le API (RESTful webservice) di comunicazione con la componente client.<br>
● Espone i servizi SOAP di comunicazione con i sistemi esterni.<br>
● Si occupa del colloquio con l'Autenticazione.<br>

Realizzata con architettura JEE (Java Enterprise edition) secondo lo standard ejb 3.2 <br>
I webservice (sia SOAP che REST) sono implementati secondo gli standard JAX­-RS e JAX-­WS<br>
L’application Server è JBOSS EAP 6+ installato su sistema operativo Linux.
