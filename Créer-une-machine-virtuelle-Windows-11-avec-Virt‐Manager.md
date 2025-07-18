# Créer une machine virtuelle Windows 11 avec Virt-Manager

<img width="369" height="213" alt="Interface classique de Virt-Manager 0" src="https://github.com/user-attachments/assets/cb3641b6-2485-4d48-89f5-f3f1b8c5f3bb" />

## Créer une nouvelle connexion

<img width="1683" height="473" alt="Ajouter une connexion" src="https://github.com/user-attachments/assets/19d0fcb8-397e-4827-85e2-d3b20b80b649" />

_Ajouter une nouvelle connexion_ puis sur _connecter_.

## Créer une nouvelle machine virtuelle

<img width="1677" height="577" alt="Créer une nouvelle machine virtuelle" src="https://github.com/user-attachments/assets/ad660606-b04c-490f-9d59-eb243053a115" />

_Ajouter nouvelle machine virtuelle_ puis sur _Forward_.

### Ajouter un média d'installation

<img width="1391" height="567" alt="Localiser un média d'installation partie 1" src="https://github.com/user-attachments/assets/0a951394-2a45-4467-9fda-8102cfbfe007" />

_Parcourir_ puis _Parcourir en local_

<img width="1311" height="882" alt="Sélection du répertoire où se situe l'iso" src="https://github.com/user-attachments/assets/5ab24461-737f-4c24-9628-b526e4e1dc7a" />

Une fois l'iso d'installation du système Windows 11 valider avec _Ouvrir_ puis _Forward_


### Définir RAM et CPU

<img width="520" height="559" alt="Définir RAM et CPU" src="https://github.com/user-attachments/assets/d15991a1-c1a2-4c65-9f33-25f98e44e5ba" />

Cette popup permet de définit la quantité de RAM et le nombre de CPU alloués à la VM, Validez le choix avec _Forward_

### Définir La taille du disque et son emplacement

<img width="1429" height="585" alt="Définir La taille du disque et son emplacement" src="https://github.com/user-attachments/assets/f00898a4-97a0-4901-9978-a09a6f925391" />

A Gauche, je définis la taille du disque de la VM dans le terminal à droite, je regarde sur quel disque je peux stocker l'image qcow2 de la VM.

     df -h

Finalement, j'ai assez d'espace dans le disque dédié aux données de l'utilisateur _/home_.

<img width="1312" height="1010" alt="Choix de l'emplacement de l'image du disque dur de la VM" src="https://github.com/user-attachments/assets/85364e01-be3e-4fbc-81ee-c97a36b3a263" />

Je définis un nouveau pool nommé _répertoire-local_ où seront créer les disques durs de mes futures machines virtuelles.

<img width="575" height="441" alt="Créer un nouveau pool de VM dans le répertoire utilisateur" src="https://github.com/user-attachments/assets/bfadec6a-2967-4572-9404-70f71a270818" />

<img width="1377" height="552" alt="Créer un nouveau pool de VM dans le répertoire utilisateur et un nouveau volume" src="https://github.com/user-attachments/assets/9b71fecf-3450-411a-9806-f0e77b961c3a" />

Voici un exemple de création d'un nouveau pool de VM (_répertoire-local_) puis création  d'un nouveau volume.

<img width="586" height="576" alt="Popup de création d'un nouveau volume" src="https://github.com/user-attachments/assets/5de9d5d3-f17d-4d28-87b5-205f627d9791" />

Choisir le nom de la VM et sa capacité.

<img width="953" height="543" alt="Finaliser la création de la VM et donner permission d'écriture et de lecture du nouveau pool" src="https://github.com/user-attachments/assets/93799e2c-f179-49d5-be32-e8653536c6e6" />

Finaliser la création de la VM et donner permission d'écriture et de lecture du nouveau pool

<img width="1926" height="1079" alt="Installation de Windows 11" src="https://github.com/user-attachments/assets/9f1593cc-8876-46d2-866d-3bfa9a4d6391" />

Début d'installation de Windows 11



