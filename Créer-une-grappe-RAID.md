# Création d'une grappe RAID
Le préalable, nous sommes : 
1. sur [l'interface de création d'une grappe raid.](Interface-d'administration-du-Raid)
1. L'action « **Créer un array RAID** »  a été enclenchée.

![Screenshot 2025-04-14 at 15-23-32 Freebox OS](https://github.com/user-attachments/assets/4d93a088-9407-4e3e-963b-aea11006f8b2)

_Capture d'écran de la création d'un RAID sur une FreeDelta_

**Attention** 

1. Par défaut le RAID choisi est « **Basique** ». C'est juste de l’accès disque, ce n’est pas un RAID.

1. Le nom **Freebox**, par défaut est à personnalisé pour être un peu plus significatif pour vous.

1. Seuls 3 disques sont visibles dans le navigateur. Alors qu'il y en a bien 4 dans la machine. 

**Ce bogue peut induire en erreur : il est faux de penser qu'un raid de 4 disques est impossible.**

**Actions**

1. Contourner le bogue précédent en Élargissant la popup vers le bas. L'action permet de rendre visible le 4 ème disque. 
1. Personnaliser le nom du RAID
1. Sélectionner le RAID correct. RAID 5 parce que la perte de volume est moindre et il y a une certaine fiabilité.

![Screenshot 2025-04-14 at 15-28-40 Freebox OS](https://github.com/user-attachments/assets/082eef65-1d36-452f-803e-f05d6ba119f6)

_Capture d'écran de la création correcte d'un RAID dans une Freebox Delta_

En cliquant sur suivant, nous obtenons cette popup :

![Screenshot 2025-04-14 at 15-32-02 Freebox OS](https://github.com/user-attachments/assets/aece0ed7-2ffa-4a7b-a10d-d840246811cf)

_Capture d'écran de la création d'un RAID en cours_

Puis la suivante : 

![Screenshot 2025-04-14 at 15-34-15 Freebox OS](https://github.com/user-attachments/assets/81eb6ae2-ac32-4efc-94af-99f1ae5096a9)

_Capture d'écran de la création d'un RAID terminée_
 
4. Je clique sur Ok. L'interface de la grappe RAID a changée : 

![Screenshot 2025-04-14 at 15-39-43 Freebox OS](https://github.com/user-attachments/assets/e3ca0ae0-ab2d-4b85-9dff-d486774a0cf2)

_Capture d'écran de l'interface Array RAID_

Les 4 disques sont bien présents dans la grappe du Raid. 

**La création du RAID est terminée**