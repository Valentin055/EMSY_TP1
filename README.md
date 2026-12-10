# EMSY_TP1

Q1: Qu'est-ce que cela signifie ?

NAT: Netwaork adress translation, permet à des adresses ip privé d'un réseau d'acceder à internet via une adresse ip public.

BRIDGE: permet d'interconnecter deux segments de réseaux distincts, est sur la couche 2 (OSI).

Q2: Quelle est la différence entre Bridge et NAT

NAT --> partage l'adresse IP de l'hôte.

BRIDGE --> connecter directment au reseau phisique.

Q3: Quelle(s) commande(s) utilisez pour obtenir ces informations (sur la machine Host –
Windows et sur la machine virtuelle – linux)

sur windows:

La commande est ip config

<img width="731" height="545" alt="image" src="https://github.com/user-attachments/assets/69c538aa-f81b-4c61-ae56-c6a855054171" />

<img width="656" height="242" alt="image" src="https://github.com/user-attachments/assets/74e7d636-e46e-4387-a33f-2b73a678238f" />

sur Linux:

La commande est ip address

<img width="834" height="224" alt="image" src="https://github.com/user-attachments/assets/7f6b4b72-e620-4228-bb57-4f218c3a1ba2" />

<img width="543" height="213" alt="image" src="https://github.com/user-attachments/assets/1629c8ff-8ef8-403b-8321-50f21f41b8e1" />


Q4: Qu'observez-vous ?

Sur le terminal windows on remarque l'adress IP du PC, de la VMnet1 et de la VMnet8 qui est la vm utilisée, l'adresse ip de la VMnet8 (192.168.220.1) est l'adresse de l'interface virtuelle côté windows.

Sur le terminal Linux on remarque l'adresse de loopback (127.0.0.1) permet de communiquer avec un système sans avoir besoin de carte reseau. L'adresse de la VMnet8 (192.168.220.128)

Quand on utilise la commande ping depuis windows, on remarque que l'adresse 192.168.220.128 renvoie les paquets envoyer par le pc, le terminal indique que 4 messages ont été envoyé et 4 ont été reçus (0 perdus).

Depuis le terminal de la VM, on remarque que l'adresse 10.228.158.140 renvoie les paquets envoyer par la VM, le terminal indique que 5 paquets ont été envoyé et 5 ont été reçus (0 perdus).

Q5: A quoi sert la commande "ping" ?
Par quel réseau transitent les paquets de requêtes/réponses des "ping" entre ces
2 machines ?
Quel est le protocole associé au la commande « ping » ?

La commande ping sert à tester la connexion réseau entre deux adresse ip (du même réseau ou non).

par le reseau public (internet).

ping est associer avec le protocol ICMP (Internet Control Message protocol)

Q6: Où se situe ce réseau ?

ce reseau est hébergé sur le PC windows via VMware (VMnet8).

<img width="1045" height="167" alt="image" src="https://github.com/user-attachments/assets/492d099c-9d5a-470f-9a28-6bf09006e8a6" />

On peut remarquer en rose les transactions de la commande ping effectuée depuis le terminal Windows.

Remarque/Question : A quoi devez-vous prêter attention lorsque vous effectuez une manipulation qui
nécessite des droits administrateurs sous linux ?

que l'action ne sois pas destructrice

Q7: Quelle est la différence entre le package « telnetd » et « telnet » ?

telnet est le nom du programme et du protocol.
telnetd est le serveur qui écoute les connexions entrantes.

Q8: Quel est le port lié à au service / application telnet

le port 23, c'est le port par defaut du service telnet.

Q9: A l’aide de Wireshark, pouvez-vous visualisez le nom de l’utilisateur (login) et le
mot de passe ? Justifiez votre réponse.

À l'aide de l'outil suivre -> flux TCP, on peut visualiser l'enssemble de la communication. sur l'image ci-dessous on remarque que la fenètre a recopier l'affichage du terminal de la VM.

<img width="955" height="355" alt="image" src="https://github.com/user-attachments/assets/84839d3b-ee52-4e84-9a89-7717772a3f07" />

Terminal sur windows:

<img width="763" height="320" alt="image" src="https://github.com/user-attachments/assets/e96ce86e-901d-44bd-925e-7c9876a48407" />



Q10: A l’aide de Wireshark, pouvez-vous visualisez le nom de l’utilisateur (login) et le
mot de passe ? Justifiez votre réponse.

Avec openssh la communication est cryptée comme on le vois sur l'image ci-dessous.

<img width="1265" height="946" alt="image" src="https://github.com/user-attachments/assets/67e40032-2e1d-4bed-a8c0-c7bc6a4ddc5d" />


Q11: Pouvez-vous ouvrir une session telnet avec l'utilisateur root ?

Q12: Pourquoi cela pourrait-il être dangereux ?

Q13: Quels sont l'utilité et les avantages/inconvénients de telnet ?

Q14: Quels sont l’utilité et les avantages/inconvénients de ssh?

Q15: En illustrant votre propos au moyen de captures Wireshark, expliquez pourquoi
telnet est bloqué par la plupart des firewalls et pourquoi SSH a quasiment
totalement remplacé telnet aujourd’hui.



