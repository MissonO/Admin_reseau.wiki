Ressources à télécharger : 

Se trouvent dans le disque prof (K:) 3T - Administration des réseaux (Pratique)

- ISO de l'hyperviseur ESXI 7
- ISO de centos 7 


# Installation de l'hyperviseur ESXI

<details>
<summary>1. Ouvrir VMware</summary>
<br>
![Capture d’écran 2023-10-08 183045](https://github.com/MissonO/Admin_reseau/assets/75579209/09513bd1-ad0f-49fb-8eb1-a0c5cad3ac71)


</details>


# Installation des machines virtuelles Centos : 

1. Ouvrir sur son navigateur l'adresse IP affichée sur la vm ESXI, la page de connexion s'ouvre alors et il faut entrer ses identifiants créés lors de l'installation de ESXI.

<details>
<summary>2. Créer dans datastore 1, un nouveau repository pour une des vm centos (ici "centos7") et y télécharger l'iso de la vm centos.</summary>
<br>

![location of datastore browser](https://cdn.discordapp.com/attachments/1158289247606947932/1158290222904254536/image.png?ex=651bb555&is=651a63d5&hm=c8d90221ad7cacc03f38ae8586cc70d61523f06ea3ab8b73924d742abaaa00e9&)

![ISO in new directory](https://cdn.discordapp.com/attachments/1158289247606947932/1158290897742598184/image.png?ex=651bb5f6&is=651a6476&hm=b0cc9a02e717170bd7e3e71c323c2dabacbcb51370aba6a2f310bf423e4f82dd&)
</details>

3. Dans l'onglet "Machines virtuelles", cliquer sur "créer/enregistrer une machine virtuelle" et dans l'étape 1, sélectionner "Créer une machine virtuelle"

<details>
<summary>4. Dans l'étape 2, choisir un nom (ici "centosServer") et sélectionner : 
    * Comptabilité : Machine virtuelle ESXI 7.0 U2
    * Famille de systèmes d'exploitation invités : Linux
    * Version du SE invité : centOS 7 (64 bits)
   Puis cliquer sur "suivant"</summary>
<br>

![step1](https://cdn.discordapp.com/attachments/913185675073970249/1155889274307219486/image.png)
</details>

<details>
<summary>5. Dans la sélection du stockage, choisir "datastore 1" et cliquer sur "suivant"
</summary>
<br>

![choose storage](https://cdn.discordapp.com/attachments/913185675073970249/1155889305751912448/image.png)
</details>

<details>
<summary>6. Pour l'étape 4 "Personnaliser les paramètres", sélectionner les paramètres voulus et changer "Lecteur CD/DVD 1" en indiquant "Fichier ISO banque de données" et choisir dans ses répertoires le fichier ISO de centOS que vous avez téléchargé.</summary>
<br>

![ISO check](https://cdn.discordapp.com/attachments/1158289247606947932/1158293938449436733/image.png?ex=651bb8ca&is=651a674a&hm=f0008ff6bb8c7c48c0bbdec59134e7d8ef5d3d17b7403d97b56a71846fbaffd7&)
</details>

7. Dans l'étape finale, cliquer sur "terminer"

8. Une fois fini, cliquez sur la machine virtuelle qui s'affiche dans la liste de vm affichées à droite de la page. Vous lancez la machine virtuelle et après installation, cette page devrait s'ouvrir. 

<details>
<summary>9. Configurez la "destination de l'installation" puis cliquez sur "démarrer l'installation"</summary>
<br>

![installation config](https://cdn.discordapp.com/attachments/913185675073970249/1155890885020631150/image.png)
</details>

<details>
<summary>10. Vous arriverez sur la page de création de mot de passe et d'utilisateur, configurez chaque avec vos données et cliquez sur "reboot".</summary>
<br>

![user creation](https://media.discordapp.net/attachments/913185675073970249/1155891320162877500/image.png?width=1177&height=662)
</details>

11. Une fois relancée, la vm devrait afficher une page de connexion, vous pourrez alors vous y connecter avec vos identifiants créez.

12. Refaire ces étapes une seconde fois pour installer la machine client.

# Configuration de vSwitch et installation de troisième VM

<details>
<summary>1. Dans l'onglet "Networking", cliquez sur "vSwitch0".</summary>
<br>

![vswitch location](https://media.discordapp.net/attachments/913185675073970249/1156936997575864380/image.png?ex=6516c90b&is=6515778b&hm=db56d5ab37d5eaab644bec2761d7d6e599964cfde99b82da7a00ab6e4659fe65&=&width=1177&height=662)
</details>

<details>
<summary>Add port group</summary>
<br>

![add port group](https://media.discordapp.net/attachments/913185675073970249/1156939054416404540/image.png?ex=6516caf5&is=65157975&hm=968499a4b4883f34bd088ef77f0cfdf15fe472dd003134b6a531a4c9e48bd0d2&=&width=1177&height=662)
![config PG](https://media.discordapp.net/attachments/913185675073970249/1156939127816728697/image.png?ex=651b6846&is=651a16c6&hm=71f5a400ed0c81c2d9065b0df2fa276035dc616a2390ea11bf0b89003942c6d8&=&width=1177&height=662)
</details>

<details>
<summary>Move VM to created port group</summary>
<br>

![link to PG](https://cdn.discordapp.com/attachments/913185675073970249/1156943601415225414/image.png?ex=6516cf31&is=65157db1&hm=5a296df26ce549dcc75520267f93b38dd87433ecc43588072f151c72dd88d0d3&)
</details>

4. Créez une 3eme VM qui s'appelle "VM Bridge" qui se trouve dans le port group natif.

5. Testez la connexion entre le VM Client et le VM Server par le VM Bridge.

### Ressources 

* [How to Configure CentOS Network Settings](https://phoenixnap.com/kb/configure-centos-network-settings)
* [Adding VLAN Interface in CentOS/Fedora/RHEL](https://woshub.com/add-vlan-interface-centos-fedora-rhel/)

### Template

<details>
<summary>Template</summary>
<br>
Template
</details>