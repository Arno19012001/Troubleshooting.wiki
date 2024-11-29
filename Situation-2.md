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




