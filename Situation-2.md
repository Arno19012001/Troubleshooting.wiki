 # Identification du problème

Je ping d'abord www.google.com : Cela fonctionne correctement. Le ping retourne des réponses, indiquant que la résolution DNS et la communication réseau avec Google fonctionnent.
Je ping ensuite www.woodytoys.lab : Le message d'erreur "Name or service not known" apparaît. Cela signifie que notre système n'a pas pu résoudre le nom de domaine www.woodytoys.lab en une adresse IP.

![Capture d'écran 2024-11-29 164205](https://github.com/user-attachments/assets/69c3b441-1319-4085-927b-1d4a90bf5557)

# Collecte des symptômes : 

## Essais de la commande dig (-x) sur la machine direction

La commande en inverse comme en directe échoue.

![Capture d'écran 2024-11-29 165621](https://github.com/user-attachments/assets/1b6c3bab-7451-4ff7-b8f1-b6f5ef70eaf8)

![Capture d'écran 2024-11-29 165710](https://github.com/user-attachments/assets/ea78e9e6-aa12-4f20-b2e9-0165a6f61541)

## Wireshark

Je lance une capture wireshark entre le switch et le soa pour essayer d'identifier un problème.

Je commence à faire un ping sur le résolveur vers le soa. Il fonctionne. J'effectue ensuite un dig @192.168.0.3 www.woodytoys.lab la requête échoue.

![Capture d'écran 2024-11-29 170648](https://github.com/user-attachments/assets/4b59913a-00ad-45ae-8c0b-55f90a6ec1de)

En regardant la capture wireshark j'ai pu voir que le port était "unreachable" (53)

![Capture d'écran 2024-11-29 170603](https://github.com/user-attachments/assets/1902a86a-8210-4c41-ada3-5666f2ee730d)

## netstat -nltpu

J'utilise la commande "netstat -nltpu" pour pouvoir identifier les ports à l'écoute.

### Le resolver

On peut voir que le résolveur est à l'écoute sur des ports en UDP comme 
 en TCP sur ses interfaces.

![Capture d'écran 2024-11-29 172348](https://github.com/user-attachments/assets/2a54d3e8-0411-4e41-aaa2-36ea18af3987)

### Le soa

On peut voir que le soa est à l'écoute des ports en UDP comme TCP. Cependant il n'écoute pas sur le port 53 de son interface 192.163.0.3 !!!

![Capture d'écran 2024-11-29 172716](https://github.com/user-attachments/assets/4cd444fb-6482-4f83-a196-7e1e86afd20e)

## Fichiers de configuration

J'utilise la commande "cat /etc/bind/named.conf" pour pouvoir afficher la configuration du résolveur et du soa.

### Le resolver

La configuration est correcte dans l'ensemble mais il manque l'option "forward only" pour les zones interne et externe

![Capture d'écran 2024-11-29 173311](https://github.com/user-attachments/assets/3e7fb49b-94e1-46c6-a962-f5b52e84349f)

### Le soa

Il semblerait que le paramètre "listen-on" soit mal configuré. Dans le cas actuel le soa écoute seulement sur son adresse de bouclage : 127.0.0.1

![Capture d'écran 2024-11-29 173418](https://github.com/user-attachments/assets/ead09dd2-39a6-495b-831c-e52ea5f22294)

# Description du problème : 

Le problème vient du fait que le soa n'écoute pas sur l'adresse 192.168.0.3 alors que c'est sur cette adresse que le résolveur lui envoie les requêtes DNS interne.

Une autre erreur est qu'il manque le paramètre "forward only" dans le fichier de configuration du résolveur pour les zones interne et externe.

# Proposition de solution

Il faut modifier le fichier de configuration du soa (/etc/bind/named.conf) en donnant la valeur {any;} au paramètre "listen-on".

![Capture d'écran 2024-11-29 174721](https://github.com/user-attachments/assets/23ae5f48-16bc-4b7f-8bb6-01f7d2c420f8)

Il faut pas oublier de sauvegarder le fichier et de relancer le processus une fois la configuration modifiée.

Je fais un netstat -nltpu pour vérifier que le soa écoute maintenant à la bonne adresse.

![Capture d'écran 2024-11-29 175143](https://github.com/user-attachments/assets/f83fff42-0794-4ec4-94ce-5efc9656ab89)

Pour le deuxième problème, je rajoute le paramètre "forward only" aux deux zones du fichier de configuration du résolveur et de ne pas pas oublier de sauvegarder le fichier et de relancer le processus une fois la configuration modifiée.

![Capture d'écran 2024-11-29 175600](https://github.com/user-attachments/assets/3648d998-c4d4-4928-a3e9-61a4eb743718)

Après toutes ces modifications je retente sur la direction un dig en inverse et en directe. Et ensuite un ping classique. Tout fonctionne, le problème est résolu.

![Capture d'écran 2024-11-29 175947](https://github.com/user-attachments/assets/105c3b4d-c3de-485b-b1e0-cfc641e125a4)

![Capture d'écran 2024-11-29 180025](https://github.com/user-attachments/assets/13898621-179b-482d-9488-455c2dd8c165)

![Capture d'écran 2024-11-29 180101](https://github.com/user-attachments/assets/d191462a-4257-425a-82c6-7a02a5ce678a)



 







 





