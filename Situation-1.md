 # Identification du problème : 

L'erreur "Temporary failure in name resolution" indique un problème de résolution DNS, ce qui signifie que notre système ne parvient pas à traduire le nom de domaine www.google.com en une adresse IP. On peut également voir que la connectivité Internet fonctionne car le ping 8.8.8.8 fonctionne. On peut donc conclure que la résolution DNS est défaillante.


![Capture d'écran 2024-11-29 151407](https://github.com/user-attachments/assets/0e501cbe-bf69-4429-a79a-203b6ff9416a)

# Collecte des symptômes

## Wireshark

Capture lancée entre le switch et la direction

![Capture d'écran 2024-11-29 154308](https://github.com/user-attachments/assets/efcffabb-4af7-4ed7-88c0-58d3c63234f4)

On peut y voir que la requête DNS pour www.google.com a été refusé


