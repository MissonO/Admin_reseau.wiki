## Accès à l'ESXi

<details>
<summary>1. Se connecter au vpn openVPN avec ses identifiants</summary>
<br>
Template
</details>

<details>
<summary>2. Aller sur la page [https://hyp04.lssystem.be](https://hyp04.lssystem.be), se connecter avec ses identifiants en choisissant le realm "labo"</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/d03355de-bef5-432c-b064-61dfafb0c1c9)
</details>

<details>
<summary>3. Démarrer la machine 4401 et accéder à la console via le bouton "console"</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/6fa68e3a-2bdf-4cd9-af11-5af00a289f76)

</details>

<details>
<summary>4. Se connecter avec le login "root" et le password donné dans la console</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/9c0d7fe7-a7bb-421a-88e7-9a4c1584eddc)
</details>

<details>
<summary>6. Accéder à la configuration avec la touche F2, accéder à "Configure Managment Network" et changer la configuration ip avec les infos données </summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/892837ee-b426-418d-aa0e-d2a07dfde82e)
</details>

<details>
<summary>7. Se connecter à l'adresse ip de la vm sur un navigateur (172.31.204.40) et entrer les logins d'authentification pour arriver sur la page de gestion</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/d3fa8175-6790-47d6-a7ba-e7e19bf0c6cc)
</details>


## Modifier hostname et iqn

<details>
<summary>1. Aller dans l'onglet "Gérer" de l'hôte, puis dans "Service" et démarrer le TSM-SSH</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/4525c8bd-5140-46c2-8fbc-3a7177142204)

</details>

<details>
<summary>2. Etablissez une connection SSH à votre hote ESX.</summary>
<br>
Template
</details>

<details>
<summary>3. Changez le nom d’hote au moyen de la commande suivante*:</summary>
<br>

`esxcli system hostname set --host=[hostname]`
</details>

<details>
<summary>4. Changez le nom iqn de votre esx au moyen de la commande suivante*:</summary>
<br>

`esxcli iscsi adapter set -A vmhba64 -n iqn.1998-01.com.vmware:
[hostname]:1013172761:64`
</details>

<details>
<summary>5. Stoppez le service TSH SSH</summary>
<br>
Template
</details>

Pour toute instance de `*` dans les instructions, il faut remplacez [hostname] par le nom de votre esx.

## Configuration réseau de l’ESXi

<details>
<summary>1. Dans la configuration réseau de l’ESXi, remplacez l'ID du port group VMs par l'ID de VLAN attribué.</summary>
<br>

![vlan ID](https://cdn.discordapp.com/attachments/1160935712858853418/1171104481186955274/image.png?ex=655b770a&is=6549020a&hm=84a0b08c1f395ce58556c06705f0e37f59bf97e2c67e11380d07ddf8e56da2b2&)
</details>

<details>
<summary>2. Dans l’onglet “VMkernel NICs”, configurez le VMKernel attaché au PortGroupe
SAN avec l’adresse IP de la colonne “ESX1 SAN IP”(</summary>
<br>

![nics](https://cdn.discordapp.com/attachments/1160935712858853418/1171104757922930728/image.png?ex=655b774c&is=6549024c&hm=ced376d10aea66164b6f64b0148d513dac4a699b7fba7f117608f8d586fa4426&)

![vmk2 settings](https://cdn.discordapp.com/attachments/1160935712858853418/1171105001867841678/image.png?ex=655b7786&is=65490286&hm=eae1ce723b125e7fb902942abeff18b603c335041bde45b63fd85a6b00ff8af2&)
</details>

## Configuration du stockage distant
Pour pouvoir créer des VMs, il faut configurer un datastore pour stockers les fichiers de configuration et les fichiers de disques des machines. Dans ce cas, nous utilisons un SAN distant qu'on peut accèder via le protocole iSCSI.

<details>
<summary>1. Trouvez l'adaptateur iSCSI dans l'onglet `Adaptateurs` dans le menu `Stockage` d'ESXi.</summary>
<br>

![location](https://cdn.discordapp.com/attachments/1160935712858853418/1171105433247817780/image.png?ex=655b77ed&is=654902ed&hm=c1a5e21a27dcccdfc11629b7657beda103f4c174063c4f66053b3a478178aab2&)
</details>

<details>
<summary>2. Changez `CHAP authentication` pour utiliser CHAP.</summary>
<br>

Login Details
> Login: ID du groupe
Password: `superIscsiSecret`

![chap](https://cdn.discordapp.com/attachments/1160935712858853418/1171105705625927790/image.png?ex=655b782e&is=6549032e&hm=524d1861a2552ace6fe73922db630e991b0e815dfd978ea4b26bafb57bc0d3c1&)
</details>

<details>
<summary>3. Changez le `dynamic target` de l'adaptateur pour pointer sur l'adresse IP de TrueNAS.</summary>
<br>

![dynamic target](https://cdn.discordapp.com/attachments/1160935712858853418/1171115526261579836/image.png?ex=655b8153&is=65490c53&hm=bf511d122ce0d7edd9cf2e357556218957c42ab0fafc1e377ce6581106597cdd&)
</details>

<details>
<summary>4. Créez un nouveau datastore sur l'espace de stockage du TrueNAS.</summary>
<br>

![select storage](https://cdn.discordapp.com/attachments/1160935712858853418/1171114163343478784/image.png?ex=655b800e&is=65490b0e&hm=a4378fd63278918f270e54c9e0bdbef8387c514a83ae5885c925a6fa11265e97&)

![image](https://cdn.discordapp.com/attachments/1160935712858853418/1171114396848750612/image.png?ex=655b8046&is=65490b46&hm=324270c1bd7a2e22ab1277081444f3c34bf99eb586089758b0dbb01ad1433670&)

![image](https://cdn.discordapp.com/attachments/1160935712858853418/1171114396848750612/image.png?ex=655b8046&is=65490b46&hm=324270c1bd7a2e22ab1277081444f3c34bf99eb586089758b0dbb01ad1433670&)

</details>

## Installation et Configuration d'un Windows Server

### Installation de VM Windows Server

<details>
<summary>1. Creez un nouveau VM avec ces attributs:</summary>
<br>

* 2 coeurs
* 2 Go de RAM
* 50 Go de diques

sur base de cet ISO: `SERVER_EVAL_x64FRE_en-us.iso`

Dans notre cas, nous utilisons le Windows Server 2022.

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/58d71afb-5539-47ba-a874-09a77555cd08)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/37df1acb-6d7a-4b3d-9a68-a3710ecc4b0c)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/030e5173-5fcb-4718-834d-93f6eec51c4d)

</details>

<details>
<summary>2. Configurez le server avec l'option `Desktop Experience`.</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/36b4a82b-0814-48af-a371-48da6b8bafbc)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/b9d30e8d-44b6-4e94-bc88-79a1a4b56062)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/680f6fd3-af69-49ea-aa96-9cf95d4ba40e)

</details>

<details>
<summary>3. Configurez le server et installez les outils décrites: </summary>
<br>

<details>
<summary>3a. VMWare Tools </summary>
<br>

</details>

<details>
<summary>3b. Changez le nom de serveur avec une convention cohérente.</summary>
<br>

</details>

<details>
<summary>3c. Configurez le bon fuseau horaire. </summary>
<br>

</details>

<details>
<summary>3d. Configurez l'adressage IP statique.</summary>
<br>

</details>

<details>
<summary>3e. Configurez les rôles et "features" accompagnants du serveur.</summary>
<br>

</details>

<details>
<summary>3f. Promouvoir le serveur en tant que Domain Controller. </summary>
<br>

</details>

3g. Redémarrez le serveur.

<details>
<summary>3h. Vérifiez l'installation par les commandes `dcdiag` et `dcdiag /test:DNS` dans l'invite de commandes. </summary>
<br>

</details>

</details>

## Installation des autres VMs

### VM Windows (Client)

Il faut suivre les instructions de VM Windows Server pour installer et configurer le poste client.

### VM Linux (Monitoring)

<details>
<summary>1. Créez un nouveau VM Ubuntu Linux sur le datastore SAN.</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/1333c037-80ad-4c45-9b0c-e77c39135968)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/3927797c-f9ae-43de-811b-c17cf85b7e05)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/c8a31d8b-fb92-4ad3-a421-6601122711a5)

</details>

<details>
<summary>2. Passez sur le console du VM Linux et configurez le réseau et le profil.</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/54e42b96-d4d2-4b37-b359-9d8d2073be6e)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/9aea9783-74c0-4fe7-9f05-d84de95edd80)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/f91ef83c-c45b-492b-980f-4e8d1ffc9797)

</details>

## Questions

1. Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?
> Une Organisational Unit (OU), en français "Unité d'Organisation", est une unité de conteneur dans un annuaire Active Directory (AD). Elle sert à organiser et hiérarchiser les objets (tels que les utilisateurs, ordinateurs, groupes et autres ressources) au sein d'un domaine AD. Les OUs permettent de regrouper les objets en fonction de leur rôle, département, emplacement géographique ou toute autre logique organisationnelle. Elles facilitent l'application de politiques et de paramètres spécifiques à des groupes d'objets similaires.
2. Qu’est-ce qu’une GPO? A quoi ça sert?
> Une GPO (Group Policy Object) est un objet de stratégie de groupe qui permet d'administrer et de configurer les paramètres de sécurité et de configuration pour les utilisateurs et les ordinateurs dans un environnement Windows. Les GPOs sont utilisées pour définir des règles et des paramètres qui régissent le comportement et les fonctionnalités du système d'exploitation, comme les restrictions d'accès, les paramètres de sécurité, les paramètres de bureau, etc. Elles simplifient et centralisent la gestion des configurations dans un réseau d'entreprise.
3. Dans les User Groups, quelle est la différence entre un Security Group et un
Distribution group? Quels sont les scopes possible d’un Security Group et à quoi
correspond chaque scope? 
> Security Group (Groupe de Sécurité) : Il s'agit d'un groupe d'utilisateurs, d'ordinateurs ou d'autres groupes qui est utilisé pour régir les droits d'accès et les autorisations sur les ressources du réseau. Un Security Group est utilisé pour attribuer des autorisations spécifiques à des utilisateurs ou à d'autres objets.

Les scopes possibles d'un Security Group sont :

Local : Il est utilisé pour accorder des autorisations à des ressources situées sur un seul ordinateur.
Global : Il est utilisé pour attribuer des autorisations sur toutes les ressources dans le même domaine AD.
Universal : Il est utilisé pour attribuer des autorisations sur des ressources situées dans différents domaines AD.
Distribution Group (Groupe de Distribution) : Il est principalement utilisé pour envoyer des messages à un groupe de destinataires sans attribuer de droits d'accès. Il ne peut pas être utilisé pour définir des autorisations sur des ressources.

Ces deux types de groupes permettent d'organiser les utilisateurs et les ordinateurs de manière logique et de faciliter la gestion des autorisations et des communications au sein de l'infrastructure informatique.
