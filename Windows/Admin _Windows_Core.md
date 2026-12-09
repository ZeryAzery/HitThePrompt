#  __ADMINISTRATRION EN POWERSHELL__


* __Powershell n'a pas de sensiblité à la casse c'est juste visuel__

* __Sur serveur Core "Ctrl+Alt+Suprr" permet d'ouvrir le gestionnaire des tâches puis d'avoir la fenêtre "executer".__

* **Certaines des commandes nécessitent Powershell 7 ou supérieur**

---

<br>
<br>

# SOMMAIRE <a id="sommaire"></a>

| | |
|--|--|
| [🔰 COMMANDES DE BASE](#commandes-de-base) | [🔑 LICENSING MANAGEMENT TOOL](#licensing-management-tool) |
| [🍴 POINT DE RESTAURATION](#point-de-restauration) | [📇 CRÉER SON PROFIL POWERSHELL](#powershell-profil) |
| [📶 CONFIGURATION RÉSEAU](#configuration-reseau) | [📶 WIFI](#wifi) |
| [👩‍💻 WINGET](#winget) | [📅 MISES À JOUR](#mises-a-jour) |
| [🏃‍♀️ GESTION DES PROCESSUS](#gestion-des-processus) | [🌐 GESTION DES PROCESSUS TCP](#gestion-des-processus-tcp) |
| [💿 GESTION DU STOCKAGE](#gestion-du-stockage) | [📂 GESTION DES OBJETS](#gestion-des-objets) |
| [➡️ SORTIE DE COMMANDE DANS UN FICHIER](#sortie-de-commande-dans-un-fichier) | [🔪 HASHAGE](#hashage) |
| [🔍 RECHERCHER DES OBJETS & CHAINES DE TEXTES](#rechercher-des-objets-&-chaines-de-textes) | [🔍 RECHERCHER UN PROGRAMME](#rechercher-un-programme) |
| [💾 COMPRESSION, SAUVEGARDE ET COPIE](#compression,-sauvegarde-et-copie) | [↔️ SMB](#smb) |
| [⬇️ GESTION CONTENU HTTP/HTTPS](#telechargement-http-https) | [🧱 PARE-FEU](#pare-feu) |
| [🛡️ DEFENDER & EVENT](#defender) | [🎏 GESTION DE L'OBSERVATEUR D'ÉVÈNEMENTS](#event) |
| [🔢 WINRM](#winrm) | [🔢 SSH](#ssh) |
| [🏠 CONTROLEUR DE DOMAINE](#controleur-de-domaine) | [🚋 VPN](#vpn) |
| [🔢 GÉNÉRER DES CLÉES CRYPTOGRAPHIQUES](#crypto) | [✅ VARIABLE D'ENVIRONNEMENT DU PATH](#path) |
| [🐈‍ INSTALLER GITHUB](#github) | [🐍 INSTALLER PYTHON](#python) |
| [🐧 INSTALLER WSL](#wsl) | [🐋 INSTALLER DOCKER](#docker) |
| [🥊 SANDBOX](#sandbox) | [🟩 DIVERS](#divers) |





<br>

---

<br>




# 🔰 COMMANDES DE BASE  <a id="commandes-de-base"></a>
 

### Sur serveur core permet d'ouvrir le menu de config du serveur
```powershell
sconfig
```


### Afficher les paramètres d'une commande
```powershell
New-NetIPAddress -[Ctrl+Espace]
```

### Misc basics:
```powershell
# Renommer la machine et redémarrer
Rename-Computer -NewName "SRV-W19-CORE-1" -Restart

# Se déplacer à la racine ou dans le répertoire utilisateur (Alias: `sl` ou `cd`)	:		
Set-Location \
Set-Location ~

# Afficher l’emplacement actuel (Alias: `pwd` ou `gl`) :
Get-Location

# Afficher les infos réseaux (Alias: `gip` ou `ipconfig`)
Get-NetIPConfiguration

# Afficher le contenu de C:\  (alternative: `gci C:`  `dir C:`  `ls C:`)
Get-ChildItem -Path "C:\"  

# Redémarrer la machine (eq: `shutdown /r /t 0`)
Restart-Computer   

# Éteindre la machine (eq: `shutdown /s /t 0`)
Stop-Computer 	  

# Renommer/bouger un fichier (Alias: `rni` et `mi`)
Rename-Item
Move-Item			
```

### Installer un éditeur de texte 
- Edit est un éditeur de texte equivalent a nano
- Voir comment [installer Winget](#winget)
```bat
winget install Microsoft.Edit
```
Puis utiliser la commande `Edit` dans le terminal 


### Redémarrer directement dans le BIOS/UEFI
```bat
shutdown /r /fw /t 0
```
⚠️ Fonctionne si PC est en UEFI (pas BIOS legacy) et si le firmware le supporte.



### Afficher domaine, manufacturer, model, nom machine, utilisateur, mémoire physique
```powershell
Get-WmiObject Win32_ComputerSystem
```
```powershell
Get-CimInstance Win32_ComputerSystem | fl
```

### Infos motherboard
```bat
wmic baseboard get product,manufacturer,version,serialnumber
```


### Afficher informations BIOS
```powershell
Get-CimInstance -ClassName Win32_BIOS
```


### Afficher les infos de la machine
```powershell
Get-computerInfo 
```	


### Afficher le nombre de coeurs et de threads de la machine
```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```


### Affichera juste le nom de la machine
```powershell
Get-computerInfo | Select CsName
```
```bat
hostname
```	


### Réinitialiser son mot de passe
```bat
net user Administrateur *
net user  /domain administrateur *
```



### Addon VBox, monter iso puis (Semble inutile sur un serveur core) :	
```powershell
Set-Location D:\ 	
VBoxWidowsAdditions-amd64.exe 
```



### Élément graphique sur serveur core 2025
```powershell
Add-WindowsCapability -Online -Name ServerCore.AppCompatibility
virtmgmt.msc
```


### Aide dans powershell
Télécharger les fichiers d'aide
```powershell
Update-Help 
```

Afficher l'aide pour `Get-Process`
```powershell
Get-Help Get-Process
```

Afficher les aides dans une fenêtre :
```powershell
Get-Help Unlock-BitLocker -ShowWindow
```

Outils Windows Legacy Get-Help ne fonctionnera pas utiliser /?
```bat
icacls /?
```

```powershell
man Get-Item
```

### Trouver une commande (Alias: `gcm`):
```powershell
Get-Command *hash*
```

### Afficher la version de Powershell
```powershell
$PSVersionTable
```

### Installer PowerShell core 7.5.4
```bat
winget install --id Microsoft.PowerShell --source winget
```


### Installer VsCode et accepeter les les contrats de licence
```powershell
winget install Microsoft.VisualStudioCode --accept-package-agreements --accept-source-agreements
```


<br>

⬆️ [Retour au sommaire](#sommaire)







<br>

---

<br>




# 🔑 __LICENSING MANAGEMENT TOOL__  <a id="licensing-management-tool"></a>

| Commande                | ...                                                      |
|-------------------------|---------------------------------------------------------------|
| `slmgr.vbs -rearm`      | Allonger la période d'essai Windows                           |
| `slmgr /xpr`            | Affiche si Windows est activé de façon permanente ou non      |
| `slmgr /ipk <clé>`      | Installe une clé de produit Windows                           |
| `slmgr /ato`            | Active Windows avec la clé installée                          |
| `slmgr /dlv`            | Affiche les détails de licence et d'activation                |
| `slmgr /dli`            | Affiche un résumé de l'état de la licence                     |
| `slmgr /upk`            | Supprime la clé de produit actuelle                           |


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>






# 🍴 __POINT DE RESTAURATION__  <a id="point-de-restauration"></a>


__Autoriser un point de restauration à 0 minute (au lieu de 24h de base et où `-Value 0` = 0 minutes)__
```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SystemRestore" -Name "SystemRestorePointCreationFrequency" -Value 0 -PropertyType DWord -Force
```


__Création d'un point de restauration__
```powershell
Enable-ComputerRestore -Drive "C:\"
Checkpoint-Computer -Description "Avant Debloat" -RestorePointType "MODIFY_SETTINGS"
```


<br>

⬆️ [Retour au sommaire](#sommaire)




<br>

---

<br>





# 📇 __CRÉÉR SON PROFIL POWERSHELL__ <a id="powershell-profil"></a>


Le profil powershell consiste à créer un fichier .ps1 dont les scripts et commandes s'exécuteront à l'ouverture du terminal. Il permet d'y ajouter des alias, de personnaliser les couleurs du texte, de pouvoir appeler des fonctions rapidement et beaucoup d'autres chose permettant la personnalisation de votre environnement. (C'est un peu l'équivalent du .bashrc sur Linux)

Il faudra prêter attention à la politique d'exécution des scripts pour éviter les erreurs dans le terminal.

### Afficher le chemin du fichier 
```powershell
$PROFILE
```

> [!NOTE] 
> Bien que la variable $PROFILE existe le fichier doit être créé car il n'est pas présent nativement sur le système. <br>
> Il est possible de créer plusieurs fichiers de profils (utilisateur en cours, tous les utilisateurs... Utiliser la commande `$PROFILE | Select-Object *` pour voir les chemins ).


### Créer le fichier profil
```powershell
New-Item -ItemType File -Path $PROFILE -Force
```

### Ouvrir le fichier
```powershell
notepad $PROFILE
```

### Ajouter un alias (exemple)
Ouvrir le fichier puis enregistrer
```powershell
Set-Alias ll Get-ChildItem
```

### Afficher les paramètres d'une commande
Pour afficher les paramètres d'une commande, il est possible d'utiliser `[Ctrl+Espace]` après avoir fait un `-` <br>
Il est possible de mettre cette fonction sur le bouton TAB et de l'enregistrer dans le fichier du prolfil <br>

```powershell
Set-PSReadLineKeyHandler -Key Tab -Function MenuComplete
```
La fonction d'autocomplétion permet désormais d'afficher les choix disponible

### Recharger le fichier pour que les modificatons soient prises en compte
```powershell
. $PROFILE
```

### Exemple de profil powershell
```powershell
# Fonction
function hst {
    $Word = Read-Host "Quel mot cherchez vous ?"
    Get-Content "$env:APPDATA\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt" | Select-String $Word
}

# KeyHandler
Set-PSReadLineKeyHandler -Key Tab -Function MenuComplete

# Alias
Set-Alias ll Get-ChildItem
Set-Alias cc Clear-Host
Set-Alias -Name nano -Value Edit
Set-Alias -Name cat -Value Get-Content
```






<br>

⬆️ [Retour au sommaire](#sommaire)




<br>

---

<br>






# 📶 __CONFIGURATION RÉSEAU__  <a id="configuration-reseau"></a>


### Configuration IP 
```powershell
Get-NetIPConfiguration
```
Avec l'alias et la configuration détaillée
```powershell
gip -Detailed
```

<br>

### Définir un profil réseau privé ou public
Identifier votre réseau et son profil
```powershell
Get-NetConnectionProfile
```

Définir profil réseau sur "privé"
```powershell
Set-NetConnectionProfile -NetworkCategory Private
```
Ou en précisant le SSID du réseau
```powershell
Set-NetConnectionProfile -Name "Livebox-EF48" -NetworkCategory Private
```

<br>

### Ping une machine en continu

```powershell
Test-Connection 192.168.1.1 -Repeat
```
version bat
```bat
ping /t 192.168.1.1
```

### Pinguer certaines machines
```powershell
1, 2, 17 | % {Test-Connection 192.168.1.$_ -Count 2}  | select Destination, Status | ft
```

### Choix de la carte réseau pour un ping 
Où IP source = carte réseau souhaitée
```powershell
Test-Connection -ComputerName 192.168.51.253 -Source 192.168.51.245
```
version bat (`-S` = Source)
```bat
ping -S 192.168.51.245 192.168.51.253
```

<br>

### Tester l'écoute d'un port sur un intervalle de machines (Scan TCP)
```powershell
17..25 | % { Test-NetConnection 192.168.1.$_ -Port 445 } | ? TcpTestSucceeded | Select ComputerName
```


<br>

### Afficher les cartes réseau
```powershell
Get-NetAdapter
```


### Afficher le GUID de la carte réseau
```powershell
Get-NetAdapter | Select Name, InterfaceDescription, InterfaceGuid
```


### Afficher les cartes réseau up
```powershell
Get-NetAdapter | Where-Object { $_.Status -eq "Up" }
```

### Plus d'infos sur une carte réseau
```powershell
get-netadapter "Ethernet" | fl
```
```powershell
get-netadapter "Ethernet" | fl *
```


### Statistiques réseau à partir d'une carte réseau
```powershell
Get-NetAdapterStatistics
```
```powershell
get-netadapterstatistics  | fl
```

<br>

### Afficher n° carte réseau (ifIndex)
```powershell
Get-NetIPInterface 
```


### Afficher ipv4 et interfaces	
```powershell	
Get-NetIPAddress -AddressFamily IPv4 | select IPAddress, InterfaceAlias	
```

<br>

### IP statique et Gateway
4 est le num de la carte réseau	
```powershell
New-NetIPaddress -InterfaceIndex 4 -IPAddress 192.0.100.1 -PrefixLength 24 -DefaultGateway 10.0.0.254
```


### Configurer le DNS
```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("8.8.8.8","8.8.4.4")
```


### Supprimer une adresse DNS 
```powershell
Get-DnsClientServerAddress -InterfaceIndex 6 | Set-DnsClientServerAddress -ResetServerAddresses
```


### Vérifier l’accès au réseau
```powershell
Test-Connection -ComputerName google.com
```


### Retirer une adresse IP
```powershell
Remove-NetIPAddress -InterfaceIndex 4 -IPAddress 192.168.0.2 -PrefixLengh 24
```
```powershell
Remove-NetIPAddress -IPAddress 192.168.100.1 -Confirm:$false
```


### Retirer la passerelle			
```powershell
Remove-NetRoute -InterfaceAlias "Ethernet" -NextHop "192.168.0.254"
```

### Activer ou Désactiver une carte réseau
```powershell
Enable-NetAdapter -name "Ethernet"
```
```powershell
Disable-NetAdapter -Name "Ethernet" -Confirm:$false
```
`-Confirm:$false` permet d'éviter la validation


### Désactiver/Réactiver une carte réseau
Pratique quand on travaille à distance
```powershell
Restart-NetAdapter -Name nom_carte_réseau
```
ou directement avec le nom :
```powershell
Restart-NetAdapter "Ethernet"
```

<br>

### Désactiver l'IPv6
```powershell
Disable-NetAdapterBindin -InterfaceAlias "ethernet" -ComponentID ms_tcpip6
```


### Désactiver l'IPv6 partout
```powershell
Get-NetAdapter | ForEach-Object { Disable-NetAdapterBinding -Name $_.Name -ComponentID ms_tcpip6 }
```


### Tester l'écoute d'un port
```powershell		
Test-NetConnection -ComputerName localhost -Port 389
```


### Afficher la table de routage IPv4 de la carte Ethernet
```powershell		
Get-NetRoute -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

### Afficher le cahe ARP IPv4 de la carte Ethernet
```powershell		
Get-NetNeighbor -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

### Afficher le cache ARP de toutes les cartes réseau
```bat
arp -a
```

### Vider le cache ARP
```bat
arp -d
```


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>






# 📶  WIFI <a id="wifi"></a>

### Afficher les détails de la carte WiFi
```bat
netsh wlan show interfaces
```


### Afficher les détails driver de la carte WiFi
```bat
netsh wlan show drivers
```


### Afficher password WiFi
```bat
# Afficher les profiles ssid connus de la carte wifi
netsh wlan show profile

# Afficher les détails d'un profil ssid connu
netsh wlan show profile <SSID_Name>

# Afficher le Contenu de la clé d'un SSID
netsh wlan show profile <SSID_Name> key=clear
```


### Afficher tous les SSID détectés par une carte Wi-Fi
```bat
netsh wlan show networks
```
Plus de détails sur les SSID détectés
```bat
netsh wlan show networks mode=bssid
```


### URI de la page Localisation
```
start ms-settings:privacy-location
```
"Services de localisation" et "Permettre aux app d'accéder à la localisation" doivent être activé pour afficher tous les SSID. 

### Service de localisation et service de capteur (géoloc avancée)
Ces services doivent être activés pour faire apparaître les SSID inconnus de la carte WiFi.
```powershell
Get-Service lfsvc, SensorService
Start-Service lfsvc, SensorService
# Set-Service lfsvc -StartupType Automatic
# Set-Service SensorService -StartupType Automatic
```


<br>

⬆️ [Retour au sommaire](#sommaire)






---

<br>

---






# 👩‍💻 __WINGET__ <a id="winget"></a>







### Vérifier si WinGet est disponible
```powershell
winget --version
```

<details>
<summary>Cliquer ici si besoin d'insatller Winget</summary>

### Installer Winget
```powershell
# Download the latest App Installer (which includes WinGet)
Invoke-WebRequest -Uri "https://aka.ms/getwinget" -OutFile "$env:TEMP\WinGet.msixbundle" -UseBasicParsing

# Install the package
Add-AppxPackage -Path "$env:TEMP\WinGet.msixbundle"

# Optional: Clean up the downloaded file
Remove-Item "$env:TEMP\WinGet.msixbundle"   
```

</details>


### Vérifier le nom d'un paquet
```powershell
winget search vscode
```
```powershell
winget search "Visual Studio Code"
```

### Installer VsCode en arrière plan 
```powershell
winget install Microsoft.VisualStudioCode --accept-package-agreements --accept-source-agreements
```

###  Vérifier si un paquet est  bien installé 
```powershell
winget list "Visual Studio Code"
```

### Lister l'ensemble des applis installées
```powershell
winget list 
```

### Désinstaller un paquet
```powershell
winget uninstall "Visual Studio Code"
```

### Désinstaller un paquet silencieusement 
```powershell
winget uninstall "Visual Studio Code" -h --disable-interactivity
```
Certains logiciels afficheront quand même une fenêtre de désinstallation (ex: firefox)

<br>


### Afficher les logiciels avec maj dispo
```powershell
winget list --upgrade-available
```

### Afficher toutes les versions disponible pour un paquet
```powershell
winget show -q Mozilla.Firefox.ESR.fr --versions
```

### Installer une version précise 
```powershell
winget install --id Mozilla.Firefox.ESR.fr -v 140.10.0 -h -e
```
`-h` →  Silencieux (hidden) <br>
`-e` → S'assurer que ce paquet soit explicitement pris en compte. (exact)

<br>

### Choix du scope d'installation
- Pour toute la machine
```powershell
winget install --id 7zip.7zip --scope machine
```
- Pour l'utilisateur en cours
```powershell
winget install --id 7zip.7zip --scope user
```


### Mettre à jour un logiciel avec une version précise
```powershell
winget upgrade --id Greenshot.Greenshot --version 1.3.323
```

### Mettre à jour tous les logiciels de la machine (si dispo dans les dépots)
```powershell
winget upgrade --all --accept-package-agreements --include-unknown --disable-interactivity --accept-source-agreements --force
```

<br>

### Réinstaller les logiciels d'une machine sur une autre machine

1) Exporter une liste des logiciels
Le fichier apparaîtra dans le dossier en cours
```powershell
winget export -o <nom_fichier>.json
```


2)  Réinstaller les logiciels sur une autre machine
```powershell
winget import -o <nom_fichier>.json
```
Les logiciels réinstallés seront mis à jour automatiquement (sauf précision de la version)

> [!NOTE]
> Seuls les logiciels présents dans les dépots auxquels winget a accès (Winget & MSStore) seront réinstallés


<br>

### Exemple d'un script simple pour préparer une machine
```powershell
winget install --id Microsoft.VisualStudioCode -e -h --scope "machine" --source winget
winget install --id Git.Git -e -h --scope "machine" --source winget
winget install --id Python.Python.3.13 -e -h --scope "machine"
winget install --id Microsoft.WindowsTerminal -e -h --scope "machine"
winget install --id Docker.DockerDesktop -e -h --scope "machine"
winget install --id Microsoft.Edit -e -h --scope "machine"
```
> [!NOTE]
> L'application "Microsoft.WindowsTerminal" fonctionne sur Windows 10 et 11 et permet d'utiliser le terminal de votre choix avec une version plus moderne et de pouvoir utiliser plusieurs onglets consoles, comme un terminal WSL, Powershell 7...


<br>

> [!TIP]
> - `Winget-AutoUpdate`(dispo sur github) permet une automatisation des mises à jour en intégrant une white liste et une black liste pour choisir les applis à mettre à jour ou non.
> - `UniGetUI` (WingetUI) permet aussi une automatisation des mises à jour en profitant d'une interface graphique.
> - `Winget DSC` (Desired State Configuration) permet une automatisation de la configuration logicielle de Windows en utilisant Powershell (altervative à Ansible pour une approche locale) :
>   - Applications à installer (paquets MSI)
>   - Modification du registre
>   - lancement de scripts
>   - Configuration des services
>   - Installation ou désinstallations de fonctionnalités
>   - Démarrages ou arrêts de processus
>   - Gestion de l'environnement Windows...


<br>

⬆️ [Retour au sommaire](#sommaire)







---

<br>

---








# 📅 __MISES À JOUR__   <a id="mises-a-jour"></a>


###  Installer le module maj
```powershell
Install-Module PSWindowsUpdate
```


### Importer le module de maj
```powershell
Import-Module PSWindowsUpdate
```


### Installer les mises à jour
```powershell
Get-WindowsUpdate -AcceptAll -Install -AutoReboot								 	
Install-WindowsUpdate -AcceptAll 
```

### Afficher les maj présentes
```bat
wmic qfe get Caption,Description,HotFixID,InstalledOn
```

### Vérifier la présence de mises à jours (cmd)
```bat
wmic qfe list | findstr KB4012213
```


### Vérifier la présence de mises à jours (powershell)

```powershell
$kbs= @("KB5066835", "KB5065789")

  foreach ($kb in $kbs) { 
  $hotfix = (Get-HotFix).hotfixid

    if ($hotfix -contains $kb) {
      Write-Host  "Found : $kb" -ForegroundColor Green }
    else { Write-Host  "Not found : $kb" -ForegroundColor Red }
     }
```
```bat
wmic qfe get Caption,Description,HotFixID,InstalledOn | findstr /C:"KB2393802"
```


### Désinstaller une mise à jour problématique
```powershell
wusa /uninstall /kb:5066835
```

### Désinstaller un package et vérifier les résidus
```powershell
Uninstall-WindowsFeature -Name WDS
Get-WindowsFeature | Where-Object {$_.Name -like 'WDS*'}
Uninstall-WindowsFeature -Name WDS-AdminPack
```


<br>

⬆️ [Retour au sommaire](#sommaire)




<br>

---

<br>






# 🏃‍♀️ __GESTION DES PROCESSUS__  <a id="gestion-des-processus"></a>


### Afficher les processus en cours 
```powershell
Get-Process
```


### Chercher avec wildcard
```powershell
Get-Process *green*
```
- Sortie de la commande :
```txt
    NPM(K)    PM(M)      WS(M)     CPU(s)      Id  SI ProcessName
    ------    -----      -----     ------      --  -- -----------
        37    44,00      47,62       0,59    2496   1 Greenshot
```
- Explication de la sortie :

    | NPM(K) | PM(M) | WS(M) | CPU(s) | Id | SI | ProcessName |
    | ------ | ----- | ----- | ------ | -- | -- | ----------- |
    | Nonpaged Memory (KB) | Private Memory (MB) | Working Set (MB) | CPU Time (s) | Process ID | Session ID | Process Name |
    | Mémoire non paginable | Mémoire privée (Mo) | Mémoire physique utilisée (Mo) | Temps processeur cumulé (secondes) | Identifiant du processus (PID) | Identifiant de session | Nom du processus |

> [!NOTE]
> - L'expression « non pageable » (ou verrouillée / pinned) signifie que cette mémoire doit impérativement rester en permanence dans la mémoire physique (RAM) et ne peut en aucun cas être écrite sur le disque.
> - La mémoire paginée (ou pool paginé) désigne une zone de mémoire virtuelle du noyau d'un système d'exploitation qui peut être déplacée (permutée ou paged out) vers le fichier d'échange.


<br>


### Affiche le process ID du terminal Powershell en cours
```powershell
$PID
```


### Afficher les modules d'un processus (dll)
```powershell
(Get-Process -name Greenshot).Modules
```


### stopper un processus
```powershell
Stop-Process Greenshot
```
```powershell
Get-Process | Where-Object { $_.Name -like '*Greenshot*' } | Stop-Process
```
```powershell
Get-Process GreenShot | Stop-Process -Confirm
```
```powershell
Get-Process GreenShot | Stop-Process -Force
```


### Arréter un processus avec son Id
```powershell
Stop-Process -Id 2960
```



### Retourner $True, $False ou $Null 
```powershell
[bool](Get-Process -Name Greenshot)
```
```powershell
(Get-Process -Name "notepad" -ErrorAction SilentlyContinue) -ne $null
```


### Start a PowerShell background job
```powershell
Start-Job
```


### Exécuter un programme qui est absent du PATH
```powershell
& "C:\Program Files\7-Zip\7z.exe" a -tzip "Site-Malveillant.zip" "Site-Malveillant"       
```


<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>





# 🌐 __GESTION DES PROCESSUS TCP__  <a id="gestion-des-processus-tcp"></a>

Microsoft a volontairement séparé le réseau des process, pour avoir le nom des process TCP il faut utiliser `Get-Process` aussi

### Obtenir les process TCP avec le nom du programme
```powershell
Get-NetTCPConnection | 
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess, @{Name="ProcessName";Expression={ (Get-Process -Id $_.OwningProcess).Name }} | 
ft
```


### Vérifier le chemin d'un binaire 
```powershell
(Get-Process -Id <PID>).Path
```

### Exemple pour obtenir l'IPv4 en sortie
```powershell
Get-NetIPAddress -AddressFamily IPv4 |
? { $_.IPAddress -like "192.168*" } |
Select -ExpandProperty IPAddress
```


### Sortie des process TCP "Established" de "Ethernet 4" en IPv4
```powershell
$ipv4addr = Get-NetIPAddress -AddressFamily IPv4 | ? { $_.InterfaceAlias -eq "Ethernet 4" } | Select -ExpandProperty IPAddress

Get-NetTCPConnection | 
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess, @{Name="ProcessName";Expression={ (Get-Process -Id $_.OwningProcess).Name }} | 
    Where-Object { $_.State -eq "Established" -and $_.LocalAddress -eq "$ipv4addr" } | 
    ft
```

<br>

## NETSTAT

Afficher les connexions réseaux active en rapport avec les programmes
```bat
netstat -nbf 
```

Afficher les connexions réseaux active sur un port
```bat
netstat -nbf | find <port>
```

Afficher les connexions réseaux active établies
```bat
netstat -ano | findstr "ESTABLISHED"
```

Trouver le chemin d'exécution d'un processus avec son Id
```bat
wmic process where processid=13128 get executablepath
```



### Sinon utiliser process explorer et/ou TCP view de la suite Sysinternals 

Afin d'avoir une meilleur vue sur tous les process et d'approfondir en détails :
[Télécharger Sysinternals ici](https://learn.microsoft.com/fr-fr/sysinternals/downloads/)



<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>





# 💿 __GESTION DU STOCKAGE__ <a id="gestion-du-stockage"></a>


### Afficher les disques 
Pratique sur domaine pour afficher d'où proviennent les lecteurs réseaux
```powershell
Get-PSDrive -PSProvider FileSystem
```


### Affichier les disques durs
```powershell
Get-Disk
```


### Afficher les disques, partitions et volumes
```powershell
Get-Disk | Get-Partition | Get-Volume
```


### Afficher le BusType
```powershell
Get-Disk | Select-Object Number, BusType, FriendlyName
```


### Afficher les disques avec espace utilisé, espace total, espace libre
```powershell
Get-CimInstance -ClassName Win32_LogicalDisk | Select-Object Name, 
    @{Name="UsedSpace"; Expression={(($_.Size - $_.FreeSpace) / 1GB).ToString("F2")}}, 
    @{Name="TotalSize"; Expression={($_.Size / 1GB).ToString("F2")}},
    @{Name="FreeSpace"; Expression={($_.FreeSpace / 1GB).ToString("F2")}}
```

### Afficher toutes les infos dispo sur un disque
```powershell
Get-Disk -Number 0 | Select-Object *
```


### Afficher les infos des disques qui ne sont pas des USB
```powershell
Get-Disk | select Number, FriendlyName, SerialNumber ,Size, PartitionStyle, BusType | ? BusType -ne 'USB' | ft
```


### Afficher le n° de disque qui n'est pas un USB
Peu être utile pour un fichier de démarrage (autounnatend.xml)
```powershell
(Get-Disk | Where-Object BusType -ne 'USB' | Sort-Object Number | Select-Object -First 1).Number
```

<br>

### Afficher les volumes
```powershell
Get-Volume | Select-Object DriveLetter, FileSystemLabel, FileSystem
```


### Afficher les partitions
```powershell
Get-Partition | Select-Object DiskNumber, PartitionNumber, DriveLetter, Size
```

<br>

### Gestion des disques avec Diskpart

Diskpart est l'outils de partitionnement des disques de Windows en CLI.

```bat
# Ouvrir diskpart (dans un terminal)
diskpart

# Lister les diques 
lis dis

# Sélectionner un disque
sel dis

# Lister les volumes
lis vol

# Sélectionner un volume
sel vol

# Assigner une à un volume
ass letter D

# créer une partition primaire de 40Go (exprimé en Mo)
crea par prim size=40000
```

Le formatage ne s'effectue pas dans Diskpart
```bat
# Formater un disque au format NTFS 
exit
format G: /FS:ntfs
```


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>






# 📂 __GESTION DES OBJETS__   <a id="gestion-des-objets"></a>

> [!NOTE]
> * La plupart du temps les commande batch fonctionnent en Powershell 
> * Il peut être utile de les connaitre car elles sont souvent plus simple
> * Il arrive que certaines options peuvent ne pas être reconnues par Powershell


###  Création de dossiers avec cmd
```batch
md COMPTABILITE, INFORMATIQUE, RH, PRODUCTION
```


### Supression de dossiers (/s suprimme tout son contenu)
```bat
rd /s	
```
`/q` Mode silencieux, pas de confirmation demandée

```bat
rmdir /s /q "C:\Users\ccarpentier"
```


### Créer un fichier texte  (Alias `ni`):
```powershell
New-Item -Path C:\Administrateur\Users\fichiertest -ItemType File
```



### Créer un dossier avec ses fichiers personnalisés
```powershell
md TEST
$fichiers = ("Toto", "Coco", "Momo", "Dodo", "Popo")
$fichiers | % { ni TEST\$_.txt }
```


### Insérer du texte ligne par ligne dans un fichier (Here-String)
```powershell
Set-Content .\Toto.txt @"
Salut Toto !
Ligne 1
Ligne 2
"@
```


### Créer un fichier ou écrase ancien
```powershell
Set-Content -Path C:\Administrateur\Users\fichiertest -Value "Texte du fichier"
```



### Créer un fichier txt
```bat
echo null > .\Compta\toto.txt
```


### Renommer un fichier avec move
```bat
mv ".\Ananlyser le contenu d'un executable.doc" ".\Analyser executable.doc"
```




### Renommer un dossier :
```powershell
Rename-Item -Path "C:\DATAS\DIRECTION" -NewName "D_DIRECTION"
```


### Supprimer un fichier/Dossier (Alias: `ri` ⚠️ pas confondre avec Rename-Item...)
```powershell	
Remove-Item COMPTABILITE, INFORMATIQUE, RH, PRODUCTION
```


### Comparer des objects
```powershell
Compare-Object -ReferenceObject "blabla" -DifferenceObject "blablabla"
```


### Créer un lien entre deux fichiers ou dossiers (cmd)
```bat
mklink /J "C:\Users\stoto\OneDrive - CYBER MANAGEMENT\Bureau\USB" "E:\"
```
* Cré un dossier 'USB' sur le bureau et ne sera accessible que si 'E:\' est joignable
* mklink va créer le dossier "USB" mais la destination doit déjà exister


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>







# ➡️ __SORTIE DE COMMANDE DANS UN FICHIER__  <a id="sortie-de-commande-dans-un-fichier"></a>


### Insérer du texte en créant un fichier 
```batch
echo "salut je créé un fichier avec ça écrit dedans" > .\Compta\toto.txt
```


### Rajouter du texte dans un fichier existant 
```batch
echo "salut ligne 2" >> .\Compta\toto.txt
```


### Ajouter du texte à un fichier existant
```powershell
Add-Content -Path C:\Administrateur\Users\fichiertest -Value "Ajoute Texte au fichier"
```


### Ajouter du texte avec here-string
```powershell
$txtmomo =@"
Salut Momo !
Ligne 1
Ligne 2
"@
$txtmomo | Out-File .\Momo.txt
```


### Ajouter le texte sans écraser
```powershell
$nvtxtmomo | Out-File .\Momo.txt -Append
```
```bat
$nvtxtmomo >> .\Momo.txt
```


### Rediriger le résultat d'une commande dans un fichier .csv existant 
```bat
<commande> > C:\Users\admtoto\Desktop\User_OfficeE1.csv
```


### Rediriger le résultat d'une commande dans un fichier .csv non existant (Le dossier de destination doit quand même exister)
```powershell
<commande> | Export-Csv -Path  "C:\Users\admtoto\Desktop\lastlogon_active_users.csv" -NoTypeInformation -Encoding UTF8 -Delimiter ';'
```

* `-NoTypeInformation` évite la ligne #TYPE ... en haut du CSV.
* `-Delimiter` ';' permet (dans la version française d'Excel) d'avoir le résultat dans des colonnes 

### Rediriger le résultat d'une commande dans un fichier .csv non existant avec un chemin UNC
```powershell
<commande> | Export-Csv "\\192.168.64.60\C$\Users\toto\OneDrive - NEOPIX STUDIO\Desktop\LastLogonActiveUsers.csv" -NoTypeInformation -Encoding UTF8
```


<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>







# 🔪 __HASHAGE__  <a id="hashage"></a>


### Récupérer le hash d'un fichier (sha256 par défault)
```powershell				
Get-FileHash .\Fichier\
```



### Choisir l'algorithme
```powershell			
Get-FileHash -Algorithm sha512 Chemin\fichier
```



### Vérifier la différence entre deux hash
```powershell
$h1 = (Get-FileHash 'C:\Users\Toto\Desktop\debian13.iso').hash
$h2 = (Get-FileHash 'C:\Users\Toto\Download\debian13.iso').hash
$h1 -eq $h2
```


<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>






# 🔍 RECHERCHER DES OBJETS & CHAINES DE TEXTES <a id="rechercher-des-objets-&-chaines-de-textes"></a>


##  Rechercher des fichiers et des dossiers  


### Rechercher un fichier
```powershell
Get-ChildItem -Path "F:\Users\Toto\Desktop\Compta-2024" -File -Recurse -Force | Where-Object { $_.Name -like "*NomDuFichier*" }
```


### Rechercher un dossier
```powershell
Get-ChildItem -Path C:\ -Directory -Recurse -Force -ErrorAction SilentlyContinue | Where-Object { $_.Name -like "*NomDuDossier*" }
```
```powershell
Get-ChildItem -Path F:\Users\toto\ -Directory -Recurse -Force  -Name "*save*"
```


### Rechercher les fichiers en fonction de l'extension 
```powershell
Get-ChildItem -Path E:\ -Filter *.md -Recurse -Force
```

- `-Filter *.md` → cherche les fichiers finissant par `.md`
- `-Recurse` → descend dans tous les sous-dossiers
- `-Force` → fichiers cachés, fichiers système, certains dossiers protégés (ne fera pas apparaître les fichiers corrompues ou illisibles)
- `-ErrorAction` → évite que la recherche s’arrête si un dossier est refusé

<br>

__→  Valeurs courantes de `-ErrorAction`__
| Valeur            | Comportement |
|-------------------|--------------|
| Continue          | Affiche l’erreur et continue (par défaut) |
| SilentlyContinue  | Ignore l’erreur sans rien afficher |
| Stop              | Transforme l’erreur en erreur bloquante |
| Ignore            | Ignore totalement l’erreur (rarement utile) |
| Inquire           | Demande quoi faire à chaque erreur |




### Chercher sur plusieurs extensions
```powershell
gci C:\Users\ -Recurse -Include *.pst, *.ost -ErrorAction SilentlyContinue
```



### Afficher uniquement le chemin complet
```powershell
Get-ChildItem -Path E:\ -Filter *.md -Recurse | Select-Object -ExpandProperty FullName
```



<br>



##  Rechercher dans un fichier


`Get-Content` et `Select-String`

### Afficher le contenu d'un fichier (Alias: gc) 	
```powershell
Get-Content "C:\chemin\nom_fichier"
```

### Rechercher les 10 dernières lignes d'un fichier
```powershell
Get-Content C:\Users\User_name\Desktop\rockyou.txt | Select-Object -Last 10
```


### Rechercher un mot, une expression dans fichier
```powershell
Select-String -Path "C:\chemin\vers\rockyou.txt" -Pattern "mot_à_rechercher"
```


### Chercher uniquement les mots commençant par "pass" 
```powershell
Select-String -Path "C:\chemin\vers\rockyou.txt" -Pattern "^pass"
```


### Recherche sensible à la casse
```powershell
Select-String -Path "C:\chemin\vers\rockyou.txt" -Pattern "Password" -CaseSensitive
```

### Tous les mots contenant "pass" sans afficher le n° de ligne (précédé ou suivit d'un caractère qui ne sera pas une lettre avec regex \b)
```powershell
Select-String -Path "C:\chemin\vers\rockyou.txt" -Pattern "\bpass\b" | ForEach-Object { $_.Line }
```


<br>



##  Rechercher un fichier et son contenu



`Get-ChildItem` et `Select-String` combinés

### Rechercher une expression dans un fichier 
```powershell
Get-ChildItem -Path "C:\Users\toto" -Recurse -Filter *.txt -ErrorAction SilentlyContinue | Select-String "proxmox"
```
```powershell
Get-ChildItem -Path "C:\Users\toto\" -Recurse -Filter *.txt -ErrorAction SilentlyContinue | Select-String "proxmox" | select Path, Line, LineNumber | fl
```
```powershell
Get-ChildItem -Path "C:\Users\toto\" -Recurse -Filter *.txt -ErrorAction SilentlyContinue | Select-String "proxmox" | select Path, LineNumber | ft
```
Le `-Filter` Windows filtre les fichiers directement au niveau du système, donc plus rapide et plus efficace



### Éviter les erreurs de permissions durant la recherche
```powershell
Get-ChildItem C:\ -Recurse -File -Force -ErrorAction SilentlyContinue |
Select-String "cl_resend" -ErrorAction SilentlyContinue |
Select Path, Line, LineNumber |
Format-List
```


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>








### Formats de fichiers que Powershell peut utiliser:

| 📂 Format	| 📜 Supporté nativement ?	| 🔧 Méthode à utiliser |
| ----- | :---: | ----- |
| TXT	|	✅ Oui	| Get-Content ou Select-String |
| CSV	|	✅ Oui |	Import-Csv |
| JSON | ✅ Oui | ConvertFrom-Json |
| XML	|	✅ Oui	|	Select-Xml |
| DOC, DOCX	| ❌ Non	| COM Object ou OpenXML |
| PDF | ❌ Non	|	PDFtoText ou une librairie externe |
| XLS, XLSX | ❌ Non | COM Object ou Import-Excel |




<br>

---

<br>





 # 🔍 __RECHERCHER UN PROGRAMME__ <a id="rechercher-un-programme"></a>


### Afficher le chemin d'un exécutable
```powershell
(Get-Process -Name *greensh*).path
```
```powershell
Get-Command python | Select-Object Source
```


### Autre exemple l'invite de commande
```powershell
(Get-Command conhost).source
```


### Afficher le chemin du Powershell en cours
```powershell
$PSHOME
```
```powershell
(Get-Process -Id $PID).Path
```
```powershell
(Get-Command pwsh.exe).Source
```

### Pour les programmes natifs
```powershell
where.exe ping
```


<br>

⬆️ [Retour au sommaire](#sommaire)







<br>

---

<br>





# 💾 __COMPRESSION, SAUVEGARDE ET COPIE__  <a id="compression,-sauvegarde-et-copie"></a>



### Compress-Archive (zip)
```powershell
$date = Get-Date -Format "Le_dd-MM-yyyy_à_HH'h'mm"; Compress-Archive -Path \\PC-01\E$\RD -DestinationPath "E:\srcipt_save\saveRD_$date.zip" -Force
```



### Compresser le dossier complet
```powershell
Compress-Archive -Path "G:\Succession" -DestinationPath "G:\Succession.zip"
```


### Copier un fichier
```powershell
Copy-Item .\README.md -Destination 'C:\Users\toto\OneDrive - CYBER MANAGEMENT\Bureau\'
```


### Copier/Télécharger un fichier d'un serveur distant (si partage SMB et droits ok sur utilisateur admtoto )
```powershell
Copy-Item \\192.168.10.125\C$\PARTAGES\Cles_Bitlocker\PC-485\"Clé de récupération BitLocker.txt" -Destination C:\Users\admtoto\Desktop\ -Recurse -Force
```


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>




# ↔️ __SMB__  <a id="smb"></a>



### Afficher les partages SMB
```powershell
Get-SmbShare
```


### Vérifier si la connexion SMB fonctionne (avec utilisateur en cours)
```bat
net use \\192.168.10.125\C$\PARTAGES\Cles_Bitlocker
```
```powershell
Test-Path \\192.168.10.125\C$\PARTAGES\Cles_Bitlocker
```


### Afficher le contenu d'un fichier partagé sur le réseau 
```powershell
gc \\192.168.10.125\C$\PARTAGES\Cles_Bitlocker\PC-485\"Clé de récupération BitLocker.txt"
```


### Partager un répertoire
```powershell
New-SmbShare -Name "Partage_DATAS" -Path "C:\DATAS" -FullAccess "Utilisateurs du domaine" 
```


### Supprimer un partage
```powershell
Remove-SmbShare -Name "Partage_DATAS"
```
```bat
net use \\192.168.10.125\PARTAGES /delete
```

### Voir les droits SMB d’un partage
```powershell
Get-SmbShareAccess -Name PARTAGES
```


### Monter un lecteur réseau 
ne pas mettre `/persistent:yes` si c'est juste temporaire 
```powershell
net use Z: \\192.168.10.125\C$\PARTAGES\Cles_Bitlocker /user:DOMAIN\Administrateur /persistent:yes
```
```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root \\192.168.10.125\C$\PARTAGES\Cles_Bitlocker -Persist
```

### Supprimmer lecteur réseau
```powershell
net use Z: /delete
```
```powershell
Remove-PSDrive Z
```

### Voir si le chiffrement SMB est activé
```powershell
Get-SmbShare | Select Name, EncryptData
```


### Voir qui est connecté aux partages
```powershell
Get-SmbSession
```


### connexions ouvertes vers les partages
```powershell
Get-SmbConnection
```


Fermer une session SMB
```powershell
Close-SmbSession -SessionId 3
```


Voir les erreurs SMB récentes (logs)
```powershell
Get-WinEvent -LogName Microsoft-Windows-SMBServer/Operational -MaxEvents 30
```


### Retrieves the SMB connections and shows whether signing is enforce
```powershell
Get-WmiObject -Class Win32_ServerConnection
```


<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>






# ⬇️ __GESTION CONTENU HTTP/HTTPS__  <a id="telechargement-http-https"></a>



### Télécharger un fichier (Invoke-WebRequest)
```powershell
iwr https://example.com/hosts.txt -OutFile C:\Temp\hosts.txt -SkipCertificateCheck
```
* `-SkipCertificateCheck` → Utile pour les certificats auto-signés (eq -k curl)
* Alias `-OutFile` = `-o`
* Contrairement à curl, -OutFile attend toujours un nom de fichier dans sa sortie.


### Afficher sans télécharger (Invoke-RestMethod)
```powershell
irm https://get.activated.win
```

### Télécharger avec Invoke-RestMethod
irm est surtout utile pour API / JSON, pas pour de gros fichiers.
```powershell
irm https://example.com/hosts.txt -o C:\Temp\hosts.txt
```


### Télécharger avec BitsTransfer
* BITS = Background Intelligent Transfer Service 
* Reprise automatique si le transfert est interrompu et reprend là où il s’est arrêté.
* Pratique pour gros fichiers ou connexions instables.

```powershell
Start-BitsTransfer -Source https://cdimage.kali.org/kali-2025.4/kali-linux-2025.4-installer-amd64.iso -Destination "F:\Users\Toto\Documents\Images ISO\Linux\"
```

Télécharger plusiseurs fichiers
```powershell
Start-BitsTransfer -Source "https://example.com/file1.txt","https://example.com/file2.txt" -Destination "C:\Temp\"
```

Permet aussi de copier des fichiers d'un partage SMB
```powershell
Start-BitsTransfer -Source \\server\share\file.txt -Destination C:\Temp\file.txt
```


<br>

⬆️ [Retour au sommaire](#sommaire)




<br>

---

<br>






# 🧱 __PARE-FEU__  <a id="pare-feu"></a>


### Disable all Firewall profiles (Requires Admin privileges)
```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
```
```bat
netsh advfirewall set allprofiles state off
```

### Désactiver la découverte réseau
```bat
netsh advfirewall firewall set rule group="Network Discovery" new enable=No
```

### Activer la découverte réseau
```bat
netsh advfirewall firewall set rule group="Network Discovery" new enable=Yes
```

### Afficher les règles de pare-feu
```powershell
Get-NetFirewallRule
```

### Rechercher une règle
```powershell
Get-NetFirewallRule | ? {$_.Displayname -like "Transfert*"}
```

### Supprimer une règle
```powershell
Remove-NetFirewallRule -DisplayName "TransfertTemp"
```



### Règles ICMP IN/OUT
```powershell		
New-NetFirewallRule -DisplayName "Autoriser ICMPv4-In" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
New-NetFirewallRule -DisplayName "Autoriser ICMPv4-Out" -Protocol ICMPv4 -IcmpType 8 -Direction Outbound -Action Allow
```


### Ouvrir port 22 dans pare-feu
```powershell
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```


<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>






# 🛡️ __DEFENDER & EVENT__   <a id="defender"></a>


### Désactiver Defender, ajouter une exclusion pour "C:\Windows\Temp", exclut les extension .exe et .ps1
```powershell		
Set-MpPreference -DisableRealtimeMonitoring $true -DisableBehaviorMonitoring $true -DisableIntrusionPreventionSystem $true -DisableIOAVProtection $true -DisableScriptScanning $true -DisablePrivacyMode $true -DisableBlockAtFirstSeen $true -ExclusionExtension "ps1", "exe";Add-MpPreference -ExclusionPath "C:\Windows\Temp"
```

<br>

| Set-MpPreference | Action |
|---------------------|--------|
| -DisableRealtimeMonitoring $true | Désactive la protection en temps réel |
| -DisableBehaviorMonitoring $true | Désactive la surveillance comportementale |
| -DisableIOAVProtection $true | Désactive l’analyse des fichiers téléchargés ou des pièces jointes |
| -DisableBlockAtFirstSeen $true | Désactive la détection cloud lors de la première apparition |
| -DisableEmailScanning $true | Désactive l’analyse des fichiers .pst et autres formats de messagerie |
| -DisableScriptScanning $true | Désactive l’analyse des scripts lors des scans antimalware |
| -ExclusionExtension "ps1", "exe" | Exclut les fichiers selon leur extension |


<br>

### Make exclusion for a certain folder
```powershell
Add-MpPreference -ExclusionPath "C:\Windows\Temp"
```

### Exclude files by extension
```powershell
Set-MpPreference -ExclusionExtension "ps1", "exe"
```

### Exclure une adresse IP
```powershell
Set-MpPreference -ExclusionIpAddress
```


### Réactiver Defender et retirer les exclusions
```shell
Set-MpPreference `
  -DisableRealtimeMonitoring $false `
  -DisableBehaviorMonitoring $false `
  -DisableIntrusionPreventionSystem $false `
  -DisableIOAVProtection $false `
  -DisableScriptScanning $false `
  -DisablePrivacyMode $false `
  -DisableBlockAtFirstSeen $false

Remove-MpPreference -ExclusionExtension "ps1","exe"
Remove-MpPreference -ExclusionPath "C:\Windows\Temp"
```



### Analyser un dossier précis
```powershell
Start-MpScan -ScanType CustomScan -ScanPath "C:\Users\Toto\Downloads\LePornoDouteuxDeToto.mkv" -verbose
```
→ Si aucune sortie, Defender n'a rien trouvé.


### Menaces détectées
```powershell
Get-MpThreat
```

### Information sur une menace détectée avec `Get-MpThreat`
Le ThreatID reçu dans la commande précédente n'est pas une valeur de Get-WinEvent il faut aller chercher la valeur du ThreatID (ici 246173 ) dans `Message` pour obtenir les infos sur cette détection.
```powershell 
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" | ? { $_.Message -match "246173" } | fl
```

### Historique des scans Defender
```powershell
Get-MpThreatDetection
```


### Afficher les 25 derniers Logs
```powershell
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" | Select -First 25
```



### Afficher les logs avec le RecordID unique de l'event
```powershell
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" |
Where-Object { $_.Id -in 1006,1116,1007,1117,1008,1118,1119,1015,1120,1127 } |
Select-Object TimeCreated, Id, RecordId, Message, LogName
```



### Analyser un event en particulier
```powershell
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" | Where-Object { $_.RecordID -eq 8169 } | fl
```



### Voir les logs en direct dans un fichier
Équivalent "tail -f"
```powershell
gc "C:\Chemin\fichier" -Wait
```


<br>



__Liste non exhaustive d'ID évènements Defender__

| ID événement | Description |
|-------------|-------------|
| 1006 | Programme malveillant détecté |
| 1116 | Programme malveillant détecté |
| 1007 | Action de protection système |
| 1117 | Action de protection système |
| 1008 | Échec de la protection système |
| 1118 | Échec de la protection système |
| 1119 | Échec de la protection système |
| 1015 | Comportement suspect |
| 1120 | Hash malveillant |
| 5007 | Modification de la configuration Defender |
| 1127 | Refus d’un processus non approuvé d’accéder à la mémoire |
| 5001 | Protection en temps réel désactivée |
| 5010 | Analyse de programme malveillant désactivée |
| 5012 | Analyse des virus désactivée |


<br>

Plus d'infos sur les ID des events sur le [site de microsoft ici](https://learn.microsoft.com/fr-fr/defender-endpoint/troubleshoot-microsoft-defender-antivirus)


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>






# 🎏 __GESTION DE L'OBSERVATEUR D'ÉVÈNEMENTS__ <a id="event"></a>

###  Construire une requête avec `Get-WinEvent` et un HasTable (paramètre `-FilterHashtable`)
Exemple :
```powershell
@{
    LogName = 'System'
    StartTime = ...
    EndTime = ...
    Level = ...
    ProviderName = ...
    ID = ...
}
```


**LogName** = où l'événement est enregistré

**ProviderName** = qui a généré l'événement


### Afficher les providers de system 
```powershell
Get-WinEvent -LogName System | Select-Object -ExpandProperty ProviderName -Unique
```

### Filtrage des niveaux de criticités


| **Icône**                              | **Niveau**        | **Level** |
| -------------------------------------- | ----------------- | --------: |
| ❌ **Cercle rouge avec croix blanche** | **Critique**      |     **1** |
| 🔴 **Cercle rouge avec !**             | **Erreur**        |     **2** |
| ⚠️ **Triangle jaune avec !**           | **Avertissement** |     **3** |
| ℹ️ **Cercle bleu avec i**              | **Information**   |     **4** |
| ⚪ **Cercle blanc avec coche**         | **Verbose**       |     **5** |


<br>


### Voir tous les journaux disponibles
```powershell
Get-WinEvent -ListLog *
```
### Rechercher un journal particulier
```powershell
Get-WinEvent -ListLog * | Where-Object LogName -like "*NTLM*"
```


### Afficher les logs systèmes des 10 dernières minutes
```powershell
Get-WinEvent -FilterHashtable @{LogName='system';StartTime=(Get-Date).AddMinutes(-10)}
```


### Filtrer les logs systèmes de niveau critique
```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Level = 1
}
```

### Filtrer les logs systèmes des 10 dernières minutes level 1, 2 et 3
```powershell
Get-WinEvent -FilterHashtable @{LogName = 'System';Level = 1,2,3;StartTime=(Get-Date).AddMinutes(-10)} | fl
```

### Filtrer les logs de redémarrages inattendus d'un jour précis
```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    StartTime = (Get-Date).AddDays(-12)
    EndTime = (Get-Date).AddDays(-11)
    Level = 1
    ID = 41
}
```

### Afficher les erreurs DNS des 2 derniers jours
```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Microsoft-Windows-DNS-Client'
    StartTime = (Get-Date).AddDays(-2)
}
```

<br>

### Afficher les informations sur le journal lui-même 
(taille maximale, mode de rétention, nombre d'événements, emplacement...)
```powershell
Get-WinEvent -ListLog "Microsoft-Windows-NTLM/Operational"
```

* LogMode = Circular → les anciens événements sont écrasés automatiquement
* MaximumSize ≈ 1 Mo → très petit
* RecordCount ≈ 2000 → garde seulement ~2000 events récents

<br>

### Augmenter la taille de stockage des logs
Exemple pour 256 Mo de logs NTLM (valeurs en octets)
```bat
wevtutil sl "Microsoft-Windows-NTLM/Operational" /ms:268435456
```
Exemple pour 1 Go de log 'Sécurité'
```bat
wevtutil sl Security /ms:1073741824
```

<br>

> [!IMPORTANT]  
> Pour augmenter la durée de rétention des journaux il faut augmenter la valeur de stockage par défaut. <br>

> Voici les recommandations à appliquer pour les 4 principaux journaux de Windows Server :
    > - Application : 33554432 (32 768 Ko)
    > - Système : 33554432 (32 768 Ko)
    > - Sécurité : 201326592 (196 608 Ko)
    > - Installation : 33554432 (32 768 Ko)


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>





# 🔢 __WINRM__  <a id="winrm"></a>

* Compte admin
* Ports 5985 / 5986 autorisés
* Pare-feu Windows autorisé pour WinRM



### Activer la règler de parefeu
```powershell
Enable-NetFirewallRule -Name "WINRM-HTTP-In-TCP"
```


### Installer puis vérifier que WinRM est actif
```powershell
Enable-PSRemoting -Force
Get-Service winrm
```


### tester psremoting sur une machine
```powershell
Test-WsMan LENTBK14-1822
```



### Utilisation de WinRM pour des connexions distante
```powershell
Enter-PSSession -ComputerName PC01-W10 -Credential nom_domaine\compte_admin
```


### Ouvrir (en admin) fenêtre GUI pour autoriser un compte en PSRemoting
```powershell
Set-PSSessionConfiguration -Name Microsoft.PowerShell -ShowSecurityDescriptorUI
```


<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>




# 🔢 __SSH__   <a id="ssh"></a>

	
### Vérifier si le service est actif
```powershell		
Get-Process ssh-agent  
Get-Service ssh-agent
```


### Installer OpenSSH Server (faire les màj avant) 			
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```


### Démarrer/redémarrer le service SSH
```powershell
Start-Service ssh-agent
Restart-Service ssh-agent
```


### Configurer démarrage auto SSH
```powershell
Set-Service ssh-agent -StartupType 'Automatic'
```


### Ouvrir port 22 dans pare-feu
```powershell
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```


### Voir sur quel port SSH écoute	
Une connexion doit déjà être établie...		
```powershell
Get-NetTCPConnection | Where-Object {$_.OwningProcess -eq (Get-Process -Name sshd-agent).Id}
```


### Afficher le port configuré dans sshd_config	
```powershell
Get-Content "$env:ProgramData\ssh\sshd_config" | Select-String "^Port"
```


### Afficher la règle, port local et protocole 	
```powershell
Get-NetFirewallRule -Name *ssh* | Get-NetFirewallPortFilter | Format-Table Name, LocalPort, Protocol
```


### Choix de l'interface pour SSH (`-b` IP Interface src)
```bat
ssh -b 192.168.51.245 admin@192.168.51.253
```

### Forcer SSH à utiliser SHA1 (n'est plus sécurisé aujourd'hui)
Sur certains vieux switchs on peut se connecter de cette façon...
```bat
ssh -b 192.168.64.60 -oKexAlgorithms=+diffie-hellman-group14-sha1 admin@192.168.51.254
```


### Créer une clé rsa
```powershell
ssh-keygen.exe -t rsa -b 4096
```

### Transférer un fichier avec SCP vers une machine Linux

Inutile de préciser le port source et inutile de préciser le port dest si port 22 (SSH actif sur machine Linux évidemment)
```shell
scp C:\Users\Administrateur\Desktop\domusers.txt -P <dest_port> toto@10.0.0.51:/home/toto/Bureau/
```


<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>




# 🏠 __CONTROLEUR DE DOMAINE__    <a id="controleur-de-domaine"></a>


### Installer les fonctionnalités
```powershell
# Synchroniser les DC
repadmin /syncall

# Installer le rôle AD DS
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Importer le module AD DS
Import-Module ADDSDeployment

# Exemple pour WDS
Install-WindowsFeature -Name WDS -IncludeManagementTools
```

### Promouvoir le serveur en contrôleur de domaine
```powershell
# Ajouter domaine nouvelle forêt
Install-ADDSForest -DomainName "<domain.tld>" -DomainNetbiosName "<domain>" -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "<Admin_Pswd>" -Force) -InstallDNS	

# Joindre le domaine
Add-Computer -DomainName CYBER-MANAGEMENT
# ou
Add-Computer -DomainName "<domain.tld>" -Credential (Get-Credential) -Restart

# Promouvoir en controleur de domaine (idem pour le réplicat)
Install-ADDSDomainController -DomainName "<domain.tld>" -InstallDNS -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "<Admin_Pswd>" -Force) 
# ou 
Install-ADDSDomainController -DomainName "<domain.tld>" -InstallDns -Credential (Get-Credential "<domain.tld\administrateur>")

# Installer tous les outils RSAT:	
Get-WindowsCapability -Name RSAT* -Online | Add-WindowsCapability -Online
```

### Quick replication troubleshooting
```powershell
# Résoudre nom d'hôte
Resolve-DnsName <domain.tld>
nslookup <domain.tld>

# Vérifier la dispo du service AD
nltest /dsgetdc:<domain.tld>

# Tester le port LDAP
Test-NetConnection <hostname> -Port 389
```

### Gets the DFS Replication state for a member
```powershell
Get-DfsrState -ComputerName "SRV02" | Format-Table FileName,UpdateState,Inbound,Source* -Auto -Wrap
```



### 👮 Créer un nouvel utilisateur admin du domaine  
```powershell
# Créer un nouvel utilisateur  		
New-ADUser -Name "Adminname" -GivenName "Admin" -Surname "name" -SamAccountName "Adminname" -UserPrincipalName "Adminname@domainname.fr" -AccountPassword (ConvertTo-SecureString "*******" -AsPlainText -Force) -Enabled $true

# Rechercher des groupes : 	
Get-ADGroup -Filter 'Name -like "*admin*"'
Get-ADGroup -Filter 'Name -like "*stratégie*"'

# Ajouter l'utilisateur "admtoto" aux groupes admin souhaités
$groupes = @(
    "Administrateurs",
    "Administrateurs du schéma",
    "Administrateurs de l’entreprise",
    "Admins du domaine",
    "Propriétaires créateurs de la stratégie de groupe"
)

foreach ($groupe in $groupes) {
    Add-ADGroupMember -Identity $groupe -Members "adminname" -ErrorAction SilentlyContinue
}
```


### Afficher le chemin LDAP d'un utilisateur
```powershell
(Get-ADUser -Identity j.dupont).DistinguishedName
# ou
Get-ADUser -Identity <user_name> | Select-Object DistinguishedName
```


### Dernière authentification d'un PC ou utilisateur
```powershell
Get-ADComputer -Identity LENTBK15-2336 -Properties LastLogonDate
```
```powershell
Get-ADUser -Identity R.PETIT -Properties LastLogonDate
```


### Renommer un PC du domaine  
Fonctionne depuis n'importe quelle machine du domaine...
```powershell
Rename-Computer -ComputerName "DESKTOP-SQ5RDA2" -NewName "LENV15-2130" -DomainCredential (Get-Credential) -Restart
```


### Vérifier la relation DC & FSMO
```bat
Netdom query fsmo
``` 

### Basculer les rôles FSMO 
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity <SRV-Name> OperationMasterRole 0,1,2,3,4
```
- 0 : Schema Master 
- 1 : Domain Naming Master 
- 2 : RID Master 
- 3 : PDC Emulator 
- 4 : Infrastructure Master 


### Lister les partages réseaux accessibles
Permet aussi de confirmer la connection au domaine
```bat
net view \\$env:USERDNSDOMAIN
```


### Extraire une liste de tous les sAMAccountName (Login name)
```powershell
Get-ADUser -Filter * | Select-Object -ExpandProperty SamAccountName | Out-File -Encoding UTF8 C:\Users\Administrateur\domusers.txt
```
`Out-File -Encoding UTF8` : éviter les problèmes de caractères ou d’outils qui lisent mal l’ANSI/Unicode



### Informations Password Policy
```powershell
Get-ADDefaultDomainPasswordPolicy
```


### Changer le mot de passe
```powershell
Set-ADAccountPassword EDDIE_ROACH -Reset -NewPassword (ConvertTo-SecureString "NouveauMotDePasse123!" -AsPlainText -Force)
```


### Forcer le changement au prochain login
```powershell
Set-ADUser EDDIE_ROACH -ChangePasswordAtLogon $true
```


### Vérifier quand le pswd à été changé
```powershell
Get-ADUser EDDIE_ROACH -Properties PasswordLastSet | Select PasswordLastSet
```



### Lister les comptes (Ordinateurs et Utilisateurs) qui ne nécéssitent pas de pré-authetification Kerberos
```powershell
Get-ADObject -LDAPFilter "(userAccountControl:1.2.840.113556.1.4.803:=4194304)"
```


### Lister les comptes qui ont la pré-authentication Kerberos désactivée
Commande équivalente à la précédente mais d'une autre façon (juste user ici)
```powershell
Get-ADUser -Filter * -Properties userAccountControl |
Where-Object { $_.userAccountControl -band 0x400000 } |
Select-Object Name, SamAccountName
```

* Le bit `0x400000` = `DONT_REQUIRE_PREAUTH` 
* `-band` vérifie le bit dans userAccountControl


### Synchroniser les DC
```bat
repadmin /syncall
```


## Administrer des PCs ou serveur du domaine à distance
La commande `Invoke-Commande` necéssite que WinRM soit actif sur les machines

### Afficher les processus d'une machine distante
Permet de ne pas déranger l'utilisateur et d'éviter un bureau à distance
```powershell
Invoke-Commande -ComputerName LENTBK-2056 -ScriptBlock { Get-process | ? { $_.ProcessName -eq "chrome" } }
```

### Exécuter un script sur une machine distante
Le `-FilePath` doit être accessible depuis la machine qui exécute la commande (pas nécessairement par la machine visée)
```powershell
Invoke-Commande -ComputerName LENTBK-2056 -FilePath "C:\Script\Remove_Inactive_AD_User_Dir.ps1"
```

### Exécuter une commande sur plusieurs machines disatantes
```powershell
$ComputerList = @(
    SRV-PRINT,
    SRV-RDS,
    SRV-APPS,
)
```
```powershell
Invoke-Commande -ComputerName $ComputerList -ScriptBlock "Test-Connection -Count 2 192.168.100.1"
```

### Consulter l'espace disque sur les machines d'une OU
On récupère la liste des machines contenues dans l'OU
```powershell
$ADComputersList = (Get-ADComputer -Filter * -SearchBase "OU=PC,OU=Servers,DC=Homesecure,DC=local").DNSHostName
```
Puis récupérer l'espace utilisé (espace total - l'espace libre)
```powershell
Invoke-Command -ComputerName $ComputersListAD -ScriptBlock {
    Get-CimInstance -ClassName Win32_LogicalDisk | Select-Object Name, 
        @{Name="UsedSpace"; Expression={(($_.Size - $_.FreeSpace) / 1GB).ToString("F2")}}, 
        @{Name="TotalSize"; Expression={($_.Size / 1GB).ToString("F2")}},
        @{Name="FreeSpace"; Expression={($_.FreeSpace / 1GB).ToString("F2")}}
}
```
- `/ 1GB` → convertit les octets en gigaoctets (constante PowerShell correspondant à 1 × 1024³ octets).
- `.ToString('F2')` → définit le nombre de chiffres après la virgule. (F0, F1, F2...)



<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>






# 🚋 __VPN__ <a id="vpn"></a>


### Exemple VPN L2TP-PSK
```powershell
Add-VpnConnection -Name "VPN-Entreprise" -ServerAddress "<Nom.connexion.com>" -TunnelType L2tp -L2tpPsk "<key_here!>" -AuthenticationMethod Pap, MSChapv2 -EncryptionLevel Optional -Force
```
* `-RememberCredential -Name "VPN-Entreprise"`
* `-DnsSuffix 10.10.10.10` Si besoin préciser adresse IP
* `-EncryptionLevel Required`
* `Pap` needs to be enable with L2TP


### Afficher toutes les connexions VPN présentes :
```powershell
Get-VpnConnection
```


### Afficher une connexion spécifique :
```powershell
Get-VpnConnection -Name "VPN-Entreprise" | fl *
```


### Vérifier si elle est en profil utilisateur ou machine (important si déployée en GPO) :
```powershell
Get-VpnConnection -AllUserConnection
Get-VpnConnection -Name "VPN-Entreprise" -AllUserConnection
```


### Supprimer la connexion VPN (profil utilisateur) :
```powershell
Remove-VpnConnection -Name "VPN-Entreprise" -Force
```


### Supprimer si elle a été créée en mode machine (AllUserConnection) :
```powershell
Remove-VpnConnection -Name "VPN-Entreprise" -AllUserConnection -Force
```
Si la suppression échoue, vérifier d’abord si elle existe en mode utilisateur ou machine avec les commandes ci-dessus.



### Connecter l'utilisateur
```bat
rasdial "VPN-ABJ-TEST" user password
```
ou en pwsh
```powershell
Connect-VpnConnection -Name "VPN-Entreprise"
```


<br>

⬆️ [Retour au sommaire](#sommaire)





<br>

---

<br>






# 🔢 __GÉNÉRER DES CLÉES CRYPTOGRAPHIQUES__ <a id="crypto"></a>

<br>

## __CHIFFREMENT ASYMETRIQUE__

| Objet            | Contenu                                                |
| ---------------- | ------------------------------------------------------ |
| `private.pem`    | Clé privée RSA                                         |
| `public.pem`     | Clé publique RSA                                       |
| `certificat.cer` | Certificat X.509 (clé publique + identité + signature) |
| `certificat.pfx` | Certificat + clé privée                                |
| `certificat.pem` | Certificat X.509 au format PEM                         |


<br>


### Générer une paire de clés publique et privée
* RSA 2048 bits avec .NET dans le dossier actuel
```bat
$rsa = [System.Security.Cryptography.RSA]::Create(2048)
[IO.File]::WriteAllText("$PWD\private.pem",$rsa.ExportRSAPrivateKeyPem())
[IO.File]::WriteAllText("$PWD\public.pem",$rsa.ExportSubjectPublicKeyInfoPem())
```

<br>

### Générer et exporter un certificat avec sa clé privée associée

Clé privée + certificat X.509 auto-signé
```powershell
$cert = New-SelfSignedCertificate -DnsName "MonServeur" -CertStoreLocation "Cert:\CurrentUser\My"
```

Exporter la partie publique du certificat vers un fichier
```powershell
Export-Certificate -Cert $cert -FilePath "$PWD\certificat.cer"
```

Pour un serveur web, il faut généralement aussi la clé privée (export.pfx)
```powershell
$passwd = ConvertTo-SecureString "MotDePasseToto123!" -AsPlainText -Force
Export-PfxCertificate -Cert $cert -FilePath "$PWD\certificat.pfx" -Password $passwd
```
Le fichier .pfx contient : certificat, la clé publique + la clé privée

<br>

__Résumé :__

| Commande                    | Contenu                      | Fichier créé     |
| --------------------------- | ---------------------------- | ---------------- |
| `New-SelfSignedCertificate` | Certificat + clé privée      | Aucun fichier    |
| `Export-Certificate`        | Certificat public uniquement | `certificat.cer` |
| `Export-PfxCertificate`     | Certificat + clé privée      | `certificat.pfx` |



---

<br>



## __CHIFFREMENT SYMETRIQUE__

### Générer une clé AES-256 et l'exporter en B64 dans un fichier 
```powershell
$aeskey = [byte[]]::new(32)
[System.Security.Cryptography.RandomNumberGenerator]::Fill($aeskey)

[IO.File]::WriteAllText("$PWD\AESKey.txt", [Convert]::ToBase64String($aeskey))
```
Ici, 32 octets = 256 bits.

### Chiffrer un texte avec AES-GCM

> ![NOTE]
> * AES-GCM utilise un `nonce` (aussi appelé IV dans les API) et un `tag d'authentification` généré lors du chiffrement.
> * Il est préférable de privilégier AES-GCM plutôt que AES-CGC qui est sans authentification.


Exemple avec un fichier Message.txt
```powershell
ni -ItemType File "Message.txt"
"Le message à chiffrer" | Out-File .\Message.txt
```
Chiffrer le message dans le fichier
```powershell
$key = [Convert]::FromBase64String((Get-Content "$PWD\AESKey.txt" -Raw))
$nonce = [byte[]]::new(12)
[System.Security.Cryptography.RandomNumberGenerator]::Fill($nonce)

$plaintext = [IO.File]::ReadAllBytes("$PWD\Message.txt")
$ciphertext = [byte[]]::new($plaintext.Length)
$tag = [byte[]]::new(16)

$aes = [System.Security.Cryptography.AesGcm]::new($key, 16)
$aes.Encrypt($nonce, $plaintext, $ciphertext, $tag)

[IO.File]::WriteAllBytes("$PWD\Message.enc", $ciphertext)
[IO.File]::WriteAllText("$PWD\Message.nonce", [Convert]::ToBase64String($nonce))
[IO.File]::WriteAllText("$PWD\Message.tag", [Convert]::ToBase64String($tag))

$aes.Dispose()
```
Pour déchiffrer, il faudra récupérer les quatre éléments et utiliser Decrypt() avec le même nonce et le même tag. <br>
Il est possible de mettre le tag, le nounce et le message ensemble dans un même fichier.

<br>

Ce qu'il faut conserver:

| Élément | Taille | Secret ? | Rôle |
| :--- | :--- | :--- | :--- |
| **Clé AES** | 32 octets | Oui | Permet de chiffrer et déchiffrer les données (clé AES-256). |
| **Nonce** | 12 octets | Non | Nombre unique utilisé une seule fois pour garantir que le même fichier chiffré deux fois produise des résultats différents. |
| **Tag** | 16 octets | Non | Code d'authentification qui garantit que le fichier n'a pas été modifié ou altéré (intégrité). |
| **Fichier chiffré** | Variable | Non, mais à protéger selon le contexte | Le contenu original du fichier rendu illisible sans la clé et le nonce. |


<br>

⬆️ [Retour au sommaire](#sommaire)







<br>

---

<br>







#  ✅ __VARIABLE D'ENVIRONNEMENT DU PATH__ <a id="path"></a>


Afin d'appeler les programmes depuis n'importe où sur la machine il faut ajouter le dossier du programme dans le PATH utilisateur ou système (si utile pour tous les utilisateurs)

<br>

### Ajouter un ou plusieurs dossiers au PATH utilisateur 
Ici les deux dossiers nécéssaires au fonctionnement de Python
```powershell
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path","User") + ";$env:LOCALAPPDATA\Programs\Python\Python313;$env:LOCALAPPDATA\Programs\Python\Python313\Scripts",
    "User"
)
```


### Ajouter un dossier au PATH système 
Nécessite une console PowerShell lancée en tant qu'administrateur pour modifier le PATH system
```powershell
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path","Machine") + ";C:\Outils",
    "Machine"
)
```


### Vérifier ce qui se trouve dans le Path (system + user)
```powershell
$env:Path -split ';'
```


### Afficher seulement le PATH machine
```powershell
[Environment]::GetEnvironmentVariable("Path","Machine") -split ';'
```


### Afficher seulement le PATH utilisateur
```powershell
[Environment]::GetEnvironmentVariable("Path","User") -split ';'
```


### Recharger le PATH dans le terminal pour qu'il prenne en compte les modifs 
```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" +
            [System.Environment]::GetEnvironmentVariable("Path","User")
```


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>





# 🐈‍ __INSTALLER GITHUB__  <a id="github"></a>


### Installer GitHub
```powershell
winget install --id Git.Git -e
```


### Ajouter Git au PATH 
```powershell
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path","User") + ";C:\Program Files\Git\cmd",
    "User"
)
```
Rouvrir le terminal pour que le processus hérite du nouveau PATH



### S'authetifier sur GitHub
```powershell
git config --global user.name "GitHub-UserName"
git config --global user.email "ton.adresse@mail.com"
```


### Cloner un dépot
Le dossier cible sera créé (exemple : $HOME\Desktop\Nom_Dossier)
```powershell
git clone https://github.com/ZeryAzery/HitThePrompt.git .\Chemin_Dossier
```


### Pull les modifications
Ne **jamais** re-cloner un dépot et toujours faire pull en 1er
```powershell
git pull
```

<br>

* Clone → une seule fois par machine

* Pull → récupérer les modifs

* Commit + Push → synchroniser les modifs

<br>

**Toujours faire `git pull` avant de commencer à coder.**<br>
Si oubli de pull, rien ne sera écrasé mais ce message apparaît pour rappeler le pull manquant : <br>
`! [rejected] main -> main (fetch first)`



### Script pour Push les modifications
```powershell
sl "C:\Users\t.petit\OneDrive - CYBER MANAGEMENT\Documents\HitThePrompt"
git pull
git add .
git commit -m "$(Get-Date -Format 'dd/MM/yyyy')"
git push
```

### Éditer infos du compte GiHub (s'ouvre avec vi)
```powershell
git config --global --edit
```
**Commandes vi :** <br>
`i` → mode insertion <br>
`Esc` → retour en mode normal <br>
`x` → supprimer un caractère <br>
`dd` → supprime une ligne <br>
`:wq` → sauvegarder et quitter



<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>






# 🐍 __INSTALLER PYTHON__ <a id="python"></a>


### Vérifier si Python est installé
```powershell
py --version
```

### Installer Python avec Winget
Vérifier que Winget est dispo
```powershell
winget --version
```
Vérifier la dernière version disponible de Python
```powershell
winget search --id Python.Python --versionswinget install Python.Python.3.14
```
Installer Python
```powershell
winget install Python.Python.3.14
```
```powershell
py --version
```
Vérifier que pip soit présent
```powershell
pip --version
```
Mettre à jour pip
```powershell
py -m pip install --upgrade pip
```


### Ajouter les dossier nécéssaires de Python au PATH user
Attention à ajuster votre version sur les deux dossiers.
```powershell
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path","User") + ";$env:LOCALAPPDATA\Programs\Python\Python313;$env:LOCALAPPDATA\Programs\Python\Python313\Scripts",
    "User"
)
```
Voici les chemins sans la variable :
```
C:\Users\Administrateur\AppData\Local\Programs\Python\Python313
C:\Users\Administrateur\AppData\Local\Programs\Python\Python313\Scripts
```


### Lancer un scipt Python depuis powershell
```powershell
py test.py
```

### Désinstaller Python 
```powershell
winget uninstall --id Python.Python.3.14
```


<br>

⬆️ [Retour au sommaire](#sommaire)








<br>

---

<br>





# 🐧 __INSTALLER WSL__ <a id="wsl"></a>




### Afficher les distributions disponibles à l'installation :
```powershell
wsl --list --online
```
```powershell
wsl -l -o
```

### Afficher les distributions déjà installées :
```powershell
wsl --list --verbose
```
```powershell
wsl -l -v
```


### Installer une distribution WSL précise :
```powershell
wsl --install -d <Distribution>
```
Exemple avec Debian :
```powershell
wsl --install -d Debian
```


### Lancer une distribution précise :
```powershell
wsl -d <Distribution>
```


### Supprimer complètement une distribution WSL
```powershell
wsl --unregister <Distribution>
```
Exemple :
```powershell
wsl --unregister Ubuntu
```

> `wsl --unregister` supprime définitivement la distribution ainsi que toutes ses données, fichiers et configurations.

### Commandes utiles

Arrêter toutes les distributions WSL :
```powershell
wsl --shutdown
```


Afficher la version de WSL :
```powershell
wsl --version
```

Mettre WSL à jour :
```powershell
wsl --update
```


Afficher le chemin d'installation des distros WSL
```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss\*" |
Select-Object DistributionName, BasePath
```



<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>







# 🐋 __INSTALLER DOCKER DESKTOP__ <a id="docker"></a>



Docker Desktop → fournit Docker Engine + Docker Compose + intégration WSL 2.
activer Docker dans Debian

### Intégrer WSL dans Docker Desktop :

`Settings → Resources → WSL Integration` puis choisir la distro à intégrer. <br>
Puis vérifier dans la distro WSL avec : `docker --version` et `docker compose version`



### Installer WSL
```powershell
wsl --install
```
```powershell
wsl --update
```
###  Redémarrer Windows pour finir l'installation
```powershell
Restart-Computer
```

### Installer Docker Desktop
```powershell
winget install --id Docker.DockerDesktop -e
```
Le `-e` signifie `--exact` et permet de demander explicitement le nom d'un packet


### Vérifier l'installation
```powershell
docker --version
docker run hello-world
```


<br>

⬆️ [Retour au sommaire](#sommaire)






<br>

---

<br>






# 🥊 __SANDBOX__ <a id="sandbox"></a>


La SandBox offre un environnement léger et éphémère, une fois fermée tout est supprimé sans laisser de trace sur le système.

__La SandBox permet par exemple :__ 
- Ouvrir des fichiers suspects dans un environnement temporaire isolé.
- Tester des scripts
- Tester un logiciel avant de l'installer sur son système

__Prérequis :__
- Windows Sandbox est disponible sur Windows 10 (à aprtir de la version 1903) et 11 Pro/Enterprise (pas Home)
- Architecture x64
- 4 Go de RAM (8 Go recommandé)
- 2 coeurs minimum
- 1 Go de stockage minimum
- Activer dans le BIOS/UEFI Intel-VT ou AMD-V

__Détails techniques :__
- La sandbox repose sur une technologie de conteneurisation Windows, (différent des machines virtuelles)
- Utilise les processus `WindowsSandbox.exe` (~ 160 Mo RAM) et `VmmemWindowsSandbox` (1 à 1,5 Go RAM), exécuté avec un compte système isolé.
- Le compte sur l'environnement Bac à sable est nommé `WDAGUtilityAccount`.


Il possible de redémarrer de la SandBox sans perdre les données. (Ne fonctionne pas sur Windows 10) <br>

<br>

## Installation (PowerShell administrateur)
- Sur powershell 7 utiliser l'outils natif DISM (ou importer le module)
```bat
dism /online /enable-feature /featurename:Containers-DisposableClientVM /all
```

- Sur powershell 5 (Si powershell 7 importer le module DISM avant)
```powershell
# Import-Module DISM -UseWindowsPowerShell
Enable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM" -All -Online
```

#### Puis redémarre Windows :
```powershell
Restart-Computer
```

#### Après redémarrage lancer la Sandbox avec :
```powershell
Start-Process "WindowsSandbox.exe"
```

#### Vérifier que la fonctionnalité est installée
```powershell
Get-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM"
```
On doit obtenir : __State : Enabled__

<br>

## Personnaliser Windows Sandbox avec des fichiers .WSB

Un fichier `.wsb` permet de lancer une SandBox avec des paramètres personnalisés. <br>
Par exemple il est possible de monter un dossier précis d'un disque externe et de le mettre en lecture seule.

| Fonction | Configuration |
|---|---|
| Désactiver le réseau | `<Networking>Disable</Networking>` |
| Monter un dossier local | `<MappedFolders>`<br>`<MappedFolder>`<br>`<HostFolder>C:\SANDBOX</HostFolder>`<br>`<ReadOnly>true</ReadOnly>`<br>`</MappedFolder>`<br>`</MappedFolders>` |
| Exécuter une commande au démarrage | `<LogonCommand><Command>...</Command></LogonCommand>` |
| Désactiver le GPU virtualisé | `<VGpu>Disable</VGpu>` |
| Activer le mode client protégé (isolation renforcée) | `<ProtectedClient>Enable</ProtectedClient>` |
| Activer la redirection des imprimantes de l'hôte vers la sandbox | `<PrinterRedirection>Enable</PrinterRedirection>` |
| Spécifier la quantité de RAM disponible pour la sandbox (en MB) | `<MemoryInMB>4096</MemoryInMB>` |

<br>

## Monter le dossier d'un disque externe en lecture seule

⚠️ Il est conseillé de ne pas donner un accès complet en écriture si certains fichiers sont suspects.

Exemple, si le disque externe est E: et que des fichiers suspects sont dans : <br>
E:\FichiersSuspects

Créer un fichier .wsb :
```powershell
@"
<Configuration>
    <Networking>Enable</Networking>
    <MappedFolders>
        <MappedFolder>
            <HostFolder>E:\FichiersSuspects</HostFolder>
            <SandboxFolder>C:\Suspects</SandboxFolder>
            <ReadOnly>true</ReadOnly>
        </MappedFolder>
    </MappedFolders>
</Configuration>
"@ | Set-Content "$env:USERPROFILE\Desktop\Sandbox-Suspects.wsb"
```
```powershell
Start-Process "$env:USERPROFILE\Desktop\Sandbox-Suspects.wsb"
```

#### Dans la Sandbox, on retrouve alors :
```
C:\Suspects
```
avec les fichiers du disque externe.

__Important :__ `ReadOnly=true` est à privilégier pour cet usage. Le fichier suspect peut être exécuté depuis la Sandbox sans que la Sandbox ait besoin d'avoir un accès en écriture sur le disque externe.


<br>

## Lancer une SandBox avec des logiciels personnalisés (Winget)

Afin de personnaliser la Sandbox il est possible de lancer un script Powershell au démarrage de la SandBox à l'aide du fichier .wsb <br>
On créé un dossier sur le système hôte contenant le script et les packages nécessaires à Winget. <br>
Le dossier créé sera accessible depuis la SandBox grâce au fichier .wsb et le script utilisera les packages pour installer Winget.

#### Télécharger les modules nécessaires Winget dans C:\SANDBOX
Créer un dossier sur l'hôte qu'on mappera sur la Sandbox
```bat
md "C:\SANDBOX"
```
Placer les packages pour Winget (Testé sur un Windows 10)
```powershell
Invoke-WebRequest "https://aka.ms/windowsappsdk/1.8/1.8.260101001/windowsappruntimeinstall-x64.exe" -OutFile "C:\SANDBOX\WindowsAppRuntimeInstall-x64.exe"
Invoke-WebRequest "https://aka.ms/Microsoft.VCLibs.x64.14.00.Desktop.appx" -OutFile "C:\SANDBOX\Microsoft.VCLibs.140.00.UWPDesktop_14.0.33728.0_x64.appx"
Invoke-WebRequest "https://github.com/microsoft/microsoft-ui-xaml/releases/download/v2.8.6/Microsoft.UI.Xaml.2.8.x64.appx" -OutFile "C:\SANDBOX\Microsoft.UI.Xaml.2.8.x64.appx"
Invoke-WebRequest "https://github.com/microsoft/winget-cli/releases/latest/download/Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle" -OutFile "C:\SANDBOX\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle"
```

#### Fichier .wsb (2 mappages de dossiers en lecture seule avec exécution d'un script et choix d'allocation mémoire)
```powershell
sl C:\SANDBOX
ni WingetPerso.wsb
```
```xml
<Configuration>
  <Networking>Enable</Networking>

  <MappedFolders>

    <MappedFolder>
      <HostFolder>I:\Users\Moldu\Downloads</HostFolder>
      <SandboxFolder>C:\Users\WDAGUtilityAccount\Desktop\Dossier-Suspect</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>

    <MappedFolder>
      <HostFolder>C:\SANDBOX</HostFolder>
      <SandboxFolder>C:\Users\WDAGUtilityAccount\Desktop\SANDBOX</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>

  </MappedFolders>

  <LogonCommand>
    <Command>powershell.exe -ExecutionPolicy Bypass -File C:\Users\WDAGUtilityAccount\Desktop\SANDBOX\WinGet-Sandbox.ps1</Command>
  </LogonCommand>

  <MemoryInMB>4096</MemoryInMB>
</Configuration>
```

#### Script qui installerra Winget et les logiciels choisis
La transcription de la console Powershell permet de générer un fichier de log. Dans cet exemple Winget installera le logiciel photo de Windows et VLC.
```powershell
Start-Transcript "C:\Users\WDAGUtilityAccount\Desktop\WinGet.log"

$path = "C:\Users\WDAGUtilityAccount\Desktop\SANDBOX"

Add-Type -AssemblyName PresentationFramework
[System.Windows.MessageBox]::Show("Winget et ses logiciels sont entrain de s'installer. Patientez un peu")

# Installation des dépendances
Add-AppxPackage -Path "$path\Microsoft.VCLibs.140.00_14.0.33519.0_x64.appx"
Add-AppxPackage -Path "$path\Microsoft.VCLibs.140.00.UWPDesktop_14.0.33728.0_x64.appx"
Add-AppxPackage -Path "$path\Microsoft.UI.Xaml.2.8.x64.appx"
Add-AppxPackage -Path "$path\Microsoft.WindowsAppRuntime.1.8_8000.616.304.0_x64.appx"

# Installation de WinGet
Add-AppxPackage -Path "$path\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle"

# Installation de Packages Winget personnalisés
winget install --id 9WZDNCRFJBH4 --silent --disable-interactivity --accept-source-agreements --accept-package-agreements --force
winget install --id VideoLAN.VLC --silent --disable-interactivity --accept-source-agreements --accept-package-agreements --force

Stop-Transcript
```

Pour plus de détails consulter la [page microsoft](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file)


<br>

⬆️ [Retour au sommaire](#sommaire)







<br>

---

<br>







# 🟩 __DIVERS__  <a id="divers"></a>


### Vérouiller l'écran d'une session
```powershell
rundll32.exe user32.dll,LockWorkStation; exit
```


<br>


### Ouvrir un nouveau terminal pour exécuter "en tant que"
```bat
runas /user:DOMAINE\MonCompteAD "cmd.exe"
```


<br>


### Vérifier le niveau des privilèges de l'utilisateur en cours
```bat
whoami /all
```
```bat
whoami /priv
```

<br>


### Générer un mot de passe ou une chaîne de caractère aléatoire

```powershell
Add-Type -AssemblyName System.Web
[System.Web.Security.Membership]::GeneratePassword(16, 4)
```
* `16` : longueur totale du mot de passe.
* `4` : nombre de caractères non alphanumériques (ex : !, @, #, etc.).



<br>



### Enregistrer ce qui se passe dans la console
Cette commande peut être pratique pour générer un fichier de log quand on exécute des scripts.
```powershell
Start-Transcript "C:\Users\Administrateur\Desktop\fichier.log"
<commands>
Stop-Transcript
```

<br>


### Exercices Powershell avec PSKoans
```powershell
Install-Module -Name PSKoans
Get-Command -Module PSKoans
```



<br>

⬆️ [Retour au sommaire](#sommaire)