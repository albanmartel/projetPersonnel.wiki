# Les 12 étapes pour optimiser et préparer la généralisation d'un système windows.

### 1. Le contexte

Dans un premier temps, j'ai cherché à comprendre et appliquer l'enlèvement des bloatware de windows 11.
Cela fonctionne par contre au bout d'un certain temps, ces logiciels réapparaissent. La généralisation du système fonctionne à l'aide d'un fichier unattend.xml obtenu à partir du site [unattend-generator](https://schneegans.de/windows/unattend-generator/) fonctionne bien et permet de ne plus les réinstaller sans que cela soit voulu (Un fichier d'exemple [auto_unattend.xml](https://github.com/albanmartel/projetPersonnel/blob/main/auto_unattend.xml) est fourni sur dans le projet).

### 2. A quel moment sommes-nous ?

Nous sommes à la fin de l'optimisation du système windows 11 que l'on prépare pour la capture.

Les boatware sont effacés

Le fichier de généralisation [auto_unattend.xml](https://github.com/albanmartel/projetPersonnel/blob/main/auto_unattend.xml) est créé comme indiqué au dessus. _J'ai créé des utilisateurs par défaut avec un mot de passe générique "Azerty1234?". Je suis conscient que je ce n'est pas à faire en production. Modifier les mots de passes en post installation, c'est rapide mais cela introduit le risque que par oubli ce ne soit pas fait._

### 3. Les prérequis 

 - Les mises à jour doivent être terminées. C'est un point bloquant et vérifié: impossible de le surmonté tant que ce n'était pas fait. 

 - Être connecté à internet (contrainte liée à l'utilisation de DISM)

 - Être Administrateur

 - Avoir le droit d'exécuter des scripts powershell

### 4. Guide powershell pour afficher et éventuellement exécuter l'optimisation

Le Script powershell fourni [ Start-ImageCleanupGuide.ps1 ](https://github.com/albanmartel/projetPersonnel/blob/main/Start-ImageCleanupGuide.ps1) vous guidera à exécuter l'optimisation. (Le choix est laissé à l'utilisateur d'exécuter ou pas l'optimisation).

### 5. Détails des étapes 

1. Vérifier et corriger les erreurs du système de fichiers _C: est considéré comme le disque système (la situation la plus courante_) 

       chkdsk C: /f

2. Vérifier l'intégrité des fichiers système et les réparer si nécessaire."

       sfc /scannow

3. Analyse l'état de l'image Windows pour détecter d'éventuels problèmes.

       dism /online /cleanup-image /scanhealth

4. Vérifie si des erreurs ont été signalées sur l'image Windows.

       dism /online /cleanup-image /checkhealth

5. Répare l'image Windows en la restaurant à partir de sources saines.

       dism /online /cleanup-image /restorehealth

06 Nettoie les anciennes versions de composants et libère de l'espace disque.

       dism /online /cleanup-image /startcomponentcleanup
        
7. Supprime toutes les versions de composants obsolètes pour réduire la taille de l'image. _Cette opération rend la désinstallation des mises à jour impossible._

       dism /online /cleanup-image /startcomponentcleanup /resetbase

8. Vide le cache de résolution DNS."

       ipconfig /flushdns

9. Réenregistre les informations DNS de l'ordinateur."

       ipconfig /registerdns

10. Désactive l'environnement de récupération de Windows (WinRE) et place le fichier winre.wim à un emplacement standard pour la généralisation."
    
       reagentc /disable


11. Généralise le système pour supprimer les informations uniques, prépare l'OOBE, puis éteint le PC pour la capture. Exécuter cette commande 

       C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown

12. Même commande que la précédente, mais utilise un fichier de réponses [auto_unattend.xml](https://github.com/albanmartel/projetPersonnel/blob/main/auto_unattend.xml) pour des configurations supplémentaires (par exemple, pour la fonction CopyProfile).

       C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:C:\auto_unattend.xml

