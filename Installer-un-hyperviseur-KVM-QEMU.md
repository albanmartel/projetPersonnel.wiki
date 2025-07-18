# Installer un hyperviseur KVM/QEMU

Je vais transformer mon poste de travail [Debian 12](https://www.debian.org/) en hyperviseur. 

Cela me permettra de disposer d'une machine virtuelle [Windows 11](https://adoption.microsoft.com/fr-fr/windows-11/) dédiée.

Mon objectif est de créer un master à partir d'une capture d'une image système. 

## Transformer Debian 12 en hyperviseur

L'hyperviseur utilisé est [Qemu](https://fr.wikipedia.org/wiki/QEMU)/[KVM](https://www.ovhcloud.com/fr/learn/what-is-kvm/). 
KVM est l'hyperviseur utilisé par la distribution [Proxmox](https://www.proxmox.com/en/).

Sur l'hôte Debian sont présents  : 
* **NetworkManager**, un logiciel graphique de configuration du réseau

* **Dnsmasq**, un serveur local pouvant servir de serveur dns, de serveur dhcp

Première étape, je désinstalle dnsmasq.


### Installation des paquets Débian nécessaires



1. Paramétrer la résolution du nom

1. Démarrer l'application virt-manager

1. Création d'une VM avec un accès en pont réseau pour accéder au dossier de stockage réseau

1. Installation de Windows 11

1. Configurer un lecteur réseau pour accéder au dossier réseau de partage

1. Installer Windows ADK (Assessment Deployment Kit) et le module ADK en local 

1. Créer un support de dépannage WinPE

1. Généraliser le système sysprep

1. Capturer une image système

1. Personnaliser le fichier de réponse

1. Exporter l'image sur le dossier de partage

1. Déployer l'image 




