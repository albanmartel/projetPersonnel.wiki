# Les 12 étapes pour optimiser et préparer la généralisation d'un système windows.

### 1. Le contexte

Dans un premier temps, je me suis inspiré du script [Tiny11Builder](https://github.com/ntdevlabs/tiny11builder). J'ai cherché à comprendre et appliquer l'enlèvement des bloatwares de windows 11 sur une machine virtuelle. (Tiny builder le fait sur une image pas sur un système en production). Cela fonctionne par contre au bout d'un certain temps, ces logiciels réapparaissent. La solution que j'ai trouvée c'est de généraliser avec un fichier unattend.xml. Des clefs registres incluses dans le fichier XML permettent d'empêcher la réinstallation des bloatwares.

### 2. A quel moment sommes-nous ?

Nous sommes à la fin de l'optimisation du système Windows 11 que l'on prépare pour la capture.

Les boatwares sont effacés

Le fichier de généralisation [auto_unattend.xml](https://github.com/albanmartel/projetPersonnel/blob/main/auto_unattend.xml) est créé comme indiqué ci-dessus. _J'ai créé des utilisateurs par défaut avec un mot de passe générique "Azerty1234?". Je suis conscient que ce n'est pas à faire en production. Oublier de changer les mots de passe en post-installation, c'est un risque supplémentaire de sécurité._

### 3. Les prérequis 

 - Les mises à jour doivent être terminées. C'est un point bloquant et vérifié: impossible de le surmonter tant que ce n'était pas fait. 

 - Être connecté à internet (contrainte liée à l'utilisation de DISM)

 - Être Administrateur

 - Avoir le droit d'exécuter des scripts PowerShell

### 4. Guide PowerShell pour afficher et éventuellement exécuter l'optimisation

Le Script PowerShell fourni [ Start-ImageCleanupGuide.ps1 ](https://github.com/albanmartel/projetPersonnel/blob/main/Start-ImageCleanupGuide.ps1) vous guidera à exécuter l'optimisation. (Le choix est laissé à l'utilisateur d'exécuter ou pas l'optimisation).

### 5. Détails des étapes 

1. Vérifier et corriger les erreurs du système de fichiers _C: est considéré comme le disque système (la situation la plus courante_) 

       chkdsk C: /f

2. Vérifier l'intégrité des fichiers système et les réparer si nécessaire.

       sfc /scannow

3. Analyse l'état de l'image Windows pour détecter d'éventuels problèmes.

       dism /online /cleanup-image /scanhealth

4. Vérifie si des erreurs ont été signalées sur l'image Windows.

       dism /online /cleanup-image /checkhealth

5. Répare l'image Windows en la restaurant à partir de sources saines.

       dism /online /cleanup-image /restorehealth

6. Nettoie les anciennes versions de composants et libère de l'espace disque.

       dism /online /cleanup-image /startcomponentcleanup
        
7. Supprime toutes les versions de composants obsolètes pour réduire la taille de l'image. _Cette opération rend la désinstallation des mises à jour impossible._

       dism /online /cleanup-image /startcomponentcleanup /resetbase

8. Vide le cache de résolution DNS.

       ipconfig /flushdns

9. Réenregistre les informations DNS de l'ordinateur.

       ipconfig /registerdns

10. Désactive l'environnement de récupération de Windows (WinRE) et place le fichier winre.wim à un emplacement standard pour la généralisation.

        reagentc /disable


11. Généralise le système pour supprimer les informations uniques, prépare l'OOBE, puis éteint le PC pour la capture. Exécuter cette commande 

        C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown

12. Même commande que la précédente, mais utilise un fichier de réponses [auto_unattend.xml](https://github.com/albanmartel/projetPersonnel/blob/main/auto_unattend.xml) pour des configurations supplémentaires (par exemple, pour la fonction CopyProfile).

        C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:C:\auto_unattend.xml

## Conclusion

Ce processus a été déterminant dans la création du master. Au passage tiny11builder et la généralisation m'ont permis d'avoir un système Windows 11 optimisé sur un ordinateur portable ancien. Au passage le Windows 11 familial standard tournait mais subissait une forte baisse de performance au bout d'une semaine au point qu'il fallait réinstaller. 

Windows 11 est un bon produit, il est encore meilleur quand il a été optimisé et masterisé.