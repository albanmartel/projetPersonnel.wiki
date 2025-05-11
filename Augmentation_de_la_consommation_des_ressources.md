# Augmentation de la consommation des ressources des systèmes Windows au fils du temps

Nous faisons tous à un moment où un autre le constat suivant : 

la consommation de ressources des les systèmes d'exploitations informatiques a augmenté au fil du temps. 

Comparons Windows 11, Windows 10, Windows XP sur le plan des exigences matérielles minimales requises :

***
**Windows 11**

**Processeur** :  1 gigahertz (GHz) ou plus, avec au moins 2 cœurs sur un processeur 64 bits compatible

**RAM** : 4 gigaoctets (Go)

**Stockage** : > ou = à 64 Go


***
**Windows 10**

**Processeur** :  1 gigahertz (GHz) ou plus, avec un processeur 64 bits compatible

**RAM** : 2 gigaoctets (Go)

**Stockage** : > ou = à 32 Go

***
**Windows XP**

**Processeur** :  1 gigahertz (GHz) ou plus, avec un processeur 64 bits compatible

**RAM** : 128 Mégaoctets (Mo) 300 ou plus

**Stockage** : > ou = à 2 Go

***
Nous observons une consommation de ressources **2 fois plus importante sur windows 11 par rapport à windows 10**. 

## Quel impact a le changement de système d'exploitation pour les utilisateurs ?

1. Changer le matériel non supporté par le nouveau système d'exploitation windows.
1. Recycler le matériel remplacé.
1. Installer le système d'exploitation.  

## Est-il possible de disposé d'un système Windows allégé ?

Oui, en masterisation une image officielle de Windows 11.

Voici des outils pour construire une image ISO allégée Windows 11
1. Le script Power-Shell [Tiny11Builder](https://github.com/ntdevlabs/tiny11builder) purge des logiciels optionnels de Windows 11. 
1. Le script Power-Shell [UnattendedWinstall](https://github.com/memstechtips/UnattendedWinstall) permet d'inclure un fichier de réponses automatiques (autounattend.xml) dans une ISO pour éviter de réinstaller les logiciels optionnels et automatiser l’installation de Windows 11. 

_Sources des caractéristiques minimales :_ 

_[Windows 11 64 bits](https://www.microsoft.com/fr-fr/windows/windows-11-specifications)_, 
_[Windows 10 64 bits](https://www.microsoft.com/fr-fr/windows/windows-10-specifications)_, 
_[windows XP 64 bits](https://www.lojiciels.com/quelle-est-la-configuration-minimale-requise-pour-windows-xp/)_

_Notes:_ 

1. _L'ensemble des caractéristiques nécessaires aux systèmes d'exploitations windows ne seront pas reprises dans cette page._
1. _Entre Windows XP et Windows 11, environ 20 ans se sont écoulés._
1. _Au cours du temps des fichiers résidus s'accumulent sur le disque dur. Après quelques années, remasteriser le poste de travail permet de  retrouver des performances._ 