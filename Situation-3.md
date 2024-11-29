# Identification du problème : 

Je ping d'abord www.google.com : Cela fonctionne correctement. Le ping retourne des réponses, indiquant que la résolution DNS et la communication réseau avec Google fonctionnent. Je ping ensuite www.woodytoys.lab : Le message d'erreur "Name or service not known" apparaît. Cela signifie que notre système n'a pas pu résoudre le nom de domaine www.woodytoys.lab en une adresse IP.

![Capture d'écran 2024-11-29 181439](https://github.com/user-attachments/assets/8d5129f6-4efd-4ba8-bc89-ea460d029775)

# Collecte des symptômes : 

## Essais de la commande dig (-x) sur la machine direction

Il y a une erreur en directe comme en inverse.

![Capture d'écran 2024-11-29 182010](https://github.com/user-attachments/assets/d4aca117-d912-4692-b1de-a34ec27098f6)

![Capture d'écran 2024-11-29 182121](https://github.com/user-attachments/assets/ee6360c7-4471-445b-ae85-dcae94d37509)

## netstat -nltpu

J'utilise la commande "netstat -nltpu" pour pouvoir identifier les ports à l'écoute.

### Le resolver

On peut voir que le résolveur est à l'écoute sur des ports en UDP comme en TCP sur ses interfaces.

![Capture d'écran 2024-11-29 182653](https://github.com/user-attachments/assets/e645deed-07cf-44dc-85ba-5c3eb9c8e028)

### Le soa

De même pour le soa.

![Capture d'écran 2024-11-29 182947](https://github.com/user-attachments/assets/ce00f784-2779-42a7-b7c1-543cea5ae7b8)

## Fichiers de configuration

J'utilise la commande "cat /etc/bind/named.conf" pour pouvoir afficher la configuration du résolveur et du soa.

### Le resolver

On peut voir qu'il manque les zones internes dans le fichier de configuration.

![Capture d'écran 2024-11-29 183412](https://github.com/user-attachments/assets/f68729d1-908e-4ad0-9738-0836fc90ee78)

### Le soa 

Le fichier est correctement configuré.

![Capture d'écran 2024-11-29 183619](https://github.com/user-attachments/assets/52f7481c-1a84-4e0f-aa11-0a17a3bfef25)

# Description du problème : 

L'erreur se trouve dans le fichier de configuration du résolveur. En effet, il manque les zones internes directe et inverse. Il faut donc les configurer.

# Proposition de solution : 

Il faut ajouter la configuration des deux zones dans le fichier named.conf sans oublier de sauvegarder et de relancer le processus après.

![Capture d'écran 2024-11-29 185133](https://github.com/user-attachments/assets/3a65663e-4ce1-4d0c-8be5-57504fe1dfdb)

Après toutes ces modifications je retente sur la direction un dig en inverse et en directe. Et ensuite un ping classique. Tout fonctionne, le problème est résolu.

![Capture d'écran 2024-11-29 185600](https://github.com/user-attachments/assets/fcc4e549-67ba-487e-b5e8-20a2736b471c)

![Capture d'écran 2024-11-29 185623](https://github.com/user-attachments/assets/6c1c06c8-5e41-40cc-aaf5-9b8a9e41e6d4)


![Capture d'écran 2024-11-29 185651](https://github.com/user-attachments/assets/b0c353cd-2898-4213-b441-55e3782625a1)




















