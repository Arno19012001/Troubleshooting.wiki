 # Identification du problème : 

L'erreur "Temporary failure in name resolution" indique un problème de résolution DNS, ce qui signifie que notre système ne parvient pas à traduire le nom de domaine www.google.com en une adresse IP. On peut également voir que la connectivité Internet fonctionne car le ping 8.8.8.8 fonctionne. On peut donc conclure que la résolution DNS est défaillante.


![Capture d'écran 2024-11-29 151407](https://github.com/user-attachments/assets/0e501cbe-bf69-4429-a79a-203b6ff9416a)

# Collecte des symptômes : 

## Wireshark

Capture lancée entre le switch et la direction

![Capture d'écran 2024-11-29 154308](https://github.com/user-attachments/assets/efcffabb-4af7-4ed7-88c0-58d3c63234f4)

On peut y voir que la requête DNS pour www.google.com a été refusé

## Affichage du fichier de configuration du résolveur

Utilisation de la commande : cat /etc/bind/named.conf pour afficher le contenu du fichier

![Capture d'écran 2024-11-29 153129](https://github.com/user-attachments/assets/c262fed4-56a1-486b-bc10-3ca085e2704e)

Le client n'est pas autorisé à utiliser la récursion car il n'est pas dans la plage 192.168.1.0, il ne pourra donc pas résoudre  les noms de domaine.

# Description du problème : 

L'erreur se trouve dans le paramètre allow-recursion. Le serveur DNS refuse les requêtes provenant du client car l’adresse IP du client n’est pas incluse dans la directive "allow-recursion". Il autorise les requêtes pour les clients du réseau 192.168.1.0/24 au lieu 192.168.0.0/24 dans lequel se trouve le client.

# Proposition de solution : 

Il faut modifier dans la configuration du fichier /etc/bind/named.conf le paramètre "allow-recursion" et y mettre la bonne valeur : 192.168.0.0/24 et ensuite redémarrer le processus named.

![Capture d'écran 2024-11-29 161903](https://github.com/user-attachments/assets/0a6a7f71-3e98-40a1-afa5-55f0e862dad2)

Redémarrage : 

![Capture d'écran 2024-11-29 162335](https://github.com/user-attachments/assets/2a0c5ec1-b85b-4c73-804f-ee4b3ebf5023)

Désormais les ping vers www.google.com et www.woodytoys.lab fonctionnent et le problème est donc résolu.

![Capture d'écran 2024-11-29 162637](https://github.com/user-attachments/assets/69013343-073e-4cb0-83c9-ff22038be874)








