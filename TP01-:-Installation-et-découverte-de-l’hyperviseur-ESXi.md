# Ressources à télécharger

Avant de commencer il faut télécharger ces différents fichiers ISO, ils se trouvent dans le disque prof (K:) 3T > Administration des réseaux (Pratique)

- ISO de l'hyperviseur ESXI 7
- ISO de centos 7 


# Installation de l'hyperviseur ESXI

<details>
<summary>1. Ouvrir VMware ou tout autre outil de virtualisation</summary>
<br>

Si vous n'avez aucun outil de virtualisation d'installé, vous pouvez télécharger [VMware Workstation](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html) et vous créer un compte avec vos informations personnelles.
</details>

<details>
<summary>2. Créer la machine virtuelle de l'hyperviseur à partir de l'iso récupéré</summary>
<br>

<details>
<summary>2.1 Cliquez sur "Create a New Virtual Machine"</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/37a0f1b7-e5e6-45b6-b75f-6a969b7999cc)

</details>

<details>
<summary>2.2 Cliquez sur "Next" pour la première étape puis sélectionnez le fichier iso de l'hyperviseur ESXI 7 et cliquez sur "next"</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/79f4652b-ef32-4359-ae78-fa4356876ca3)

</details>
<details>
<summary>2.3 Nommez et choisissez l'emplacement de votre hyperviseur</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/e7f5fd53-bf48-4591-a836-1e924b8bcf0a)

</details>
2.4 Sélectionnez la taille de votre hyperviseur [2 core virtualized, 4Go Memory, 142Go Hard disk thin]  
<br>  
<br>

_(Si la machine ne se lance pas, vérifier que l'hyperV est bien désactivé avec l'invite de commande en mode admin bcdedit /enum {current}. Si l'hyperviseur est en mode auto, utiliser bcdedit /set hypervisorlaunchtype off pour désactiver l'hyper v.)_

</details>

3. Lancez l'hyperviseur

<details>
<summary>4. Configurez l'adressage ip de l'hyperviseur via la touche F2</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/67c33791-fada-4bb6-a7e1-27499fcf6e26)

</details>

# Installation des machines virtuelles Centos 

1. Une fois l'étape [Installation de l'hyperviseur ESXI](https://github.com/MissonO/Admin_reseau/wiki/TP01-%3A-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-ESXi/_edit#installation-de-lhyperviseur-esxi) réalisée, ouvrir son navigateur à l'adresse IP indiquée sur l'hyperviseur et entrer ses identifiants

<details>
<summary>2. Créer dans datastore 1, un nouveau repository pour une des vm centos (ici "centos7") et y télécharger l'iso de la vm centos.</summary>
<br>

![location of datastore browser](https://cdn.discordapp.com/attachments/1158289247606947932/1158290222904254536/image.png?ex=651bb555&is=651a63d5&hm=c8d90221ad7cacc03f38ae8586cc70d61523f06ea3ab8b73924d742abaaa00e9&)

![ISO in new directory](https://cdn.discordapp.com/attachments/1158289247606947932/1158290897742598184/image.png?ex=651bb5f6&is=651a6476&hm=b0cc9a02e717170bd7e3e71c323c2dabacbcb51370aba6a2f310bf423e4f82dd&)
</details>

3. Dans l'onglet "Machines virtuelles", cliquer sur "créer/enregistrer une machine virtuelle" et dans l'étape 1, sélectionner "Créer une machine virtuelle"

4. Dans l'étape 2, choisir un nom (ici "centos Server") et sélectionner : 
    * Comptabilité : Machine virtuelle ESXI 7.0 U2
    * Famille de systèmes d'exploitation invités : Linux
    * Version du SE invité : centOS 7 (64 bits)
<details>
<summary>Puis cliquer sur "suivant"</summary>
<br>

![step1](https://cdn.discordapp.com/attachments/913185675073970249/1155889274307219486/image.png)
</details>

<details>
<summary>5. Sélectionner le datastore 1 pour le stockage
</summary>
<br>

![choose storage](https://cdn.discordapp.com/attachments/913185675073970249/1155889305751912448/image.png)
</details>

<details>
<summary>6. Personnaliser les paramètres > Lecteur de CD/DVD 1 > Fichier ISO banque de données, sélectionner le fichier Centos récupéré précédemment </summary>
<br>

![ISO check](https://cdn.discordapp.com/attachments/1158289247606947932/1158293938449436733/image.png?ex=651bb8ca&is=651a674a&hm=f0008ff6bb8c7c48c0bbdec59134e7d8ef5d3d17b7403d97b56a71846fbaffd7&)
</details>

7. Vérifiez les paramètres puis cliquer sur "terminer"

8. Lancez la machine virtuelle

<details>
<summary>9. Configurez les différents paramètres  et la "destination de l'installation" comme sur l'exemple puis cliquez sur "démarrer l'installation"</summary>
<br>

![installation config](https://cdn.discordapp.com/attachments/913185675073970249/1155890885020631150/image.png)
</details>

<details>
<summary>10. Créez un utilisateur avec vos identifiants choisis et cliquez sur "reboot".</summary>
<br>

![user creation](https://media.discordapp.net/attachments/913185675073970249/1155891320162877500/image.png?width=1177&height=662)
</details>

11. Une fois la machine virtuelle rebootée, connectez vous avec vos identifiants

12. Recommencez [l'installation de Centos](https://github.com/MissonO/Admin_reseau/wiki/TP01-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-ESXi#installation-des-machines-virtuelles-centos) afin de créer une machine virtuelle client (Centos client)

13. Recommencez [l'installation de Centos](https://github.com/MissonO/Admin_reseau/wiki/TP01-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-ESXi#installation-des-machines-virtuelles-centos) afin de créer une machine virtuelle bridge (Centos bridge)

# Configuration de vSwitch et installation de troisième VM

<details>
<summary>1. Dans l'onglet "Networking", clic droit sur "Networking" puis sur "Add port group" et créez en un avec l'id 0</summary>
<br>

![add port group](https://media.discordapp.net/attachments/913185675073970249/1156939054416404540/image.png?ex=6516caf5&is=65157975&hm=968499a4b4883f34bd088ef77f0cfdf15fe472dd003134b6a531a4c9e48bd0d2&=&width=1177&height=662)
![config PG](https://media.discordapp.net/attachments/913185675073970249/1156939127816728697/image.png?ex=651b6846&is=651a16c6&hm=71f5a400ed0c81c2d9065b0df2fa276035dc616a2390ea11bf0b89003942c6d8&=&width=1177&height=662)
</details>

<details>
<summary>2. Dans les paramètres d'un VM (server ou client), changez le "Network adapter 1" par le port groupe créé.</summary>
<br>

![link to PG](https://cdn.discordapp.com/attachments/1155896485267906643/1160896513992568923/image.png?ex=65365421&is=6523df21&hm=b053a9a044357862e2dcb20da199e3fe44218d837995464f32dfe49c63787280&)


![image](https://github.com/MissonO/Admin_reseau/assets/75579209/530c8ce8-1d3f-4f3b-87b2-cd5e9d7e152f)

</details>

3. Crée un deuxième port group. avec un id différent.

3. Dans les paramètres de l'autre VM, changez le "Network adapter" par le port group créé lors de l'étape précédente.

4. Créez une 3eme VM qui s'appelle "VM Bridge" qui se trouve dans le port group natif.

5. Testez la connexion entre le VM Client et le VM Server par le VM Bridge.

### SI LES ADRESSES IP NE SONT PAS PRÉSENTS DANS CHAQUE VM OU SI LA CONNEXION NE MARCHE PAS:

<details>
<summary>6. Pour chaque VM, il faut configurer manuellement son adresse IP:</summary>
<br>

En créant ou modifiant le fichier de configuration `/etc/sysconfig/network-scripts/ifcfg-[adapter]`

![fichier exemple](https://cdn.discordapp.com/attachments/1155896485267906643/1160889813449322496/image.png?ex=65364de3&is=6523d8e3&hm=592072f11f2a101c17f0f77e83d6a23f6c0e9d84c86eabc8c124585d0054e071&)
</details>

7. Entrez dans chaque machine (client, bridge et server) et écrivez la commande `systemctl restart network` pour sauvegarder les modifications.

8. Repasse sur étape 5.

### Configuration finale (exemple)

<details>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/04145aa4-ac74-4246-a5de-adae0743a788)

</details>

# Ressources utiles

* [How to Configure CentOS Network Settings](https://phoenixnap.com/kb/configure-centos-network-settings)
* [Adding VLAN Interface in CentOS/Fedora/RHEL](https://woshub.com/add-vlan-interface-centos-fedora-rhel/)
* [Deploy VLANs with VMWare](https://support.us.ovhcloud.com/hc/en-us/articles/360002411530-How-to-Deploy-VLANs-with-VMware-ESXi-6-5)