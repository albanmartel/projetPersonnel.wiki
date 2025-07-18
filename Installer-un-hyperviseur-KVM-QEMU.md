# Installer un hyperviseur QEMU/KVM

Je vais transformer mon poste de travail [Debian 12](https://www.debian.org/) en hyperviseur. 

Cela me permettra de disposer d'une machine virtuelle [Windows 11](https://adoption.microsoft.com/fr-fr/windows-11/) dédiée.

Mon objectif est de créer un master à partir d'une capture d'une image système. 

## Transformer Debian 12 en hyperviseur

L'hyperviseur utilisé est [Qemu](https://fr.wikipedia.org/wiki/QEMU)/[KVM](https://www.ovhcloud.com/fr/learn/what-is-kvm/). 
KVM est l'hyperviseur utilisé par la distribution [Proxmox](https://www.proxmox.com/en/).

Sur l'hôte Debian sont présents  : 
* **NetworkManager**, un logiciel graphique de configuration du réseau

* **[dnsmasq](https://www.linuxtricks.fr/wiki/dnsmasq-le-serveur-dns-et-dhcp-facile-sous-linux)**, un serveur local de dns, de dhcp. Je l'ai utilisé pour tester l'augmentation de la vitesse de navigation en diminuant le trafic DNS à l'aide d'un cache DNS local. Je n'en ai plus besoin. 

### Désinstallation de dnsmasq
 
    # Arrêt du service dnsmasq du systemd 
    sudo systemctl stop dnsmasq
    
    # Désactivation du service dnsmasq du systemd 
    sudo systemctl disable dnsmasq

    # Effacer le paquet debian de dnsmasq
    sudo apt autoremove dnsmasq -y

### Effacer la configuration de dnsmasq

    sudo rm -rf /etc/dnsmasq.conf
    sudo rm -rf /etc/dnsmasq.conf.bak

Quand j'ai utilisé dnsmasq comme proxy DNS. J'ai dû modifier le paramétrage de NetworkManager de façon qu'il puisse fonctionner avec dnsmasq.

A cette étape je modifie les paramètres de NetworkManager.conf. 

L'objectif est revenir à une résolution DNS traditionnelle dans Linux.
la résolution DNS doit à nouveau pouvoir se faire en passant par le traditionnel fichier _/etc/resolv.conf_.
 afin , j'ai du modifier le paramètre dns du fichier de configuration NetworkManager.conf.
J'ai utilisé le manuel officiel de [NetworkManager.conf](https://manpages.debian.org/bullseye/network-manager/NetworkManager.conf.5.en.html)

En l'état actuel, /etc/NetworkManager/NetworkManager.conf est comme ci-dessous :  

    [main]
    plugins=ifupdown,keyfile
    dns=dnsmasq

    [ifupdown]
    managed=false

Le paramètre à corriger est le suivant _dns=dnsmasq_. Je dois le modifier en _dns=none_, de façon à ce que la résolution DNS se fasse indépendamment de NetworkManager

### Reconfigurer NetworkManager

    # Dans un terminal je me position dans le dossier de paramètres de NetworkManager
    cd /etc/NetworkManager
    
    # Vérification de son contenu 
    ls -al

    # Copie de sauvegarde
    sudo cp NetworkManager.conf NetworkManager.conf.dnsmasq

    # Edition de /etc/NetworkManager/NetworkManager.conf
    sudo vim /etc/NetworkManager/NetworkManager.conf
    ### pour ceux qui préfèrent nano cela serait
    sudo nano /etc/NetworkManager/NetworkManager.conf

### A la fin NetworkManager.conf ressemble à ceci : 

    [main]
    plugins=ifupdown,keyfile
    dns=none
     
    [ifupdown]
    managed=false

### Installation des paquets Debian nécessaires

    sudo apt install -y qemu-system libvirt-daemon-system
    sudo apt install -y qemu-kvm libvirt-daemon bridge-utils virtinst
    sudo adduser $USER libvirt
    sudo adduser $USER kvm    
    sudo apt install -y qemu-guest-agent qemu-block-extra
    sudo apt install -y libguestfs-tools libosinfo-bin virt-manager


### Utilisation de virt-manager

**Virt-manager (Virtual Machine Manager)** est une application qui permet la gestion des machines virtuelle via libvirt. Avec son interface graphique simple, La création, la surveillance et la modification de machines virtuelles sont facilitées, via son interface graphique.

### Tutoriel Virt-Manager 
[Virt-manager : Un gestionnaire graphique de machine virtuelle](https://debian-facile.org/doc:autres:vm:virt-manager)

La librairie libvirsh permet d'administrer en ligne de commande les machines virtuelle : 

    # Lister les VM 
    sudo virsh list --all
    
    # Démarrer une machine virtuelle
    sudo virsh start vm_name
    
    # Arrêt d’une machine virtuelle
    sudo virsh shutdown vm_name
    
    # Obtenir des informations sur la machine virtuelle
    sudo virsh dominfo vm_name




