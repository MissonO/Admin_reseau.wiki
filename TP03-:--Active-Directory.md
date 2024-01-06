# Gestion de l'AD avec la console ADUC

<details>
<summary>1. Ouvrez la console `Active Directory Users and Computers` par l'onglet `Tools`.</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/a9871b4c-f353-46c0-8d9a-722a827bc005)

</details>

<details>
<summary>2. Créez trois nouvelle Organizational Units qui fonctionnent comme: users, groups, et computers.</summary>
<br>

Les `Organizational Units` servent commes répertoires d'objets, en possedant une structure hiérarchique. Une OU peut contenir soit des objets, soit des autres OUs.

### Icon qui permet la création d'une OU
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/d5647e5b-fec5-4cf9-8402-be41a1687203)

### Exemple d'un pop-up de création d'une OU (exemple pour les Users)
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/8c261538-b45b-4721-8878-0bc6b80765e3)

Nous utilisons cette convention de nommage car le root de DC contient déjà un conteneur Users - un conteneur est un structure non-hiérarchique - qui n'est pas très pratique. Cette convention est utilisé également pour les OUs groupes et ordinateurs.

</details>

<details>
<summary>3. Créez un nouveau user.</summary>
<br>

### Icon pour créer un nouveau user
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/a383fee8-a1a2-4476-a31a-49f01ea79c89)

### Exemple avec Gabrielle comme nouveau user
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/c2cc389a-f8f4-45a5-84a9-73dae0dceb5e)

### Page pour mot de passe
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/a814c384-c16a-4eb4-8732-6d5d121c1376)

La première option `user password change at next log-on` est automatiquement activée, et nous allons le laisser pour la création d'user. Ceci peut être activé au futur en cas de problème de sécurité pour cet user. Pour permettre l'user à connecter à son compte, il faut donner le mot de passe initial mis dans ce console. 

Pour les autres options:
* Si le `cannot change password` est activé, l'user ne peut pas changer son PW.
* Si `no expiration` est activé, il n'y aucun limite d'expiration pour le PW d'user, qui peut poser des problèmes de sécurité.
* Si `account disabled` est activé, l'user ne peut pas connecter avec son compte.

### Troisième page

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/a12ac566-46d4-41f8-a421-a60ef2d9ab63)

Cette erreur apparaît si le mot de passe n'est pas assez fort:
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/d257efb9-e997-472c-94ac-ce66cc9e010b)

</details>

<details>
<summary>4. Créez un nouveau groupe.</summary>
<br>

### Icon pour créer un nouveau groupe
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/6d6dfe2a-5845-47f4-b8e2-830fab604a05)

### Premier console
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/13a5d6bd-54cb-4191-850b-add8798b705f)

Nous avons utilisé `3TL1-6_Students` comme nom du group pour refléter notre group en Admin 3.

Nous pouvons utiliser le type de groupe `Universal`, mais la convention de dénomination du groupe suggère un groupe spécifique d'étudiants et non pas tous les étudiants de la classe Admin-3, nous pouvons donc le simplifier à une échelle `Global` ou `Domain Local`. 
L'un ou l'autre fonctionne dans ce cas.

J'ai choisi d'utiliser le type de groupe Global, car tous les membres de 3TL1-6 auront des permissions similaires et la nature des exercices nécessitera une certaine fréquence de mises à jour régulières.

Quant au type de groupe, `Security` sera utilisé pour simplifier la gestion de l'accès des utilisateurs.

</details>

<details>
<summary>5. Ajoutez l'user créé dans le group créé.</summary>
<br>

### Console pour ajouter l'user
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/7ae5f447-1502-4b92-8a20-9e09d32ce3a2)

Il faut mettre le nom du groupe dans le textbox de `object names` pour chercher le group.

### Affiche de group créé qui a réussi à ajouter l'user créé
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/9c07e96d-89a2-419e-8509-688ea84b5799)

</details>

### Retourne vers le poste client Windows

<details>
<summary>6. Configurez-lui le serveur AD comme serveur DNS.</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/5bcffc73-5d0e-46e5-bd0e-ec21191ef1b2)
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/f630eaab-967d-456a-830a-85bf4153f68c)
![image](https://github.com/MissonO/Admin_reseau/assets/47248597/106dc489-7711-4b2e-a4b2-b21a756e823c)

</details>

<details>
<summary>7. Ajouter ce serveur dans l'OU `computers` dans le console ADUC du serveur.</summary>
<br>
Ouvrez le menu DHCP du Server Manager et faites clic droit sur le serveur affiché et ouvrez DHCP Manager.

Dans le manager, cliquez sur WindowsServer>Ipv4>More Actions>New Scope
![image](https://github.com/MissonO/Admin_reseau/assets/75579209/c07b44a7-02f4-4571-94be-e72216316a6c)

Cliquez sur Next puis donnez un nom et une description à votre dhcp pool et donnez lui le range d'adressage : 

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/f937f742-7748-4cd3-b6e2-25d9036803c4)

Cliquez sur Next jusqu'à la fin du Wizard d'installation et puis Finish


</details>

<details>
<summary>8. Vérifiez que le compte admin du domaine peut se connecter au poste client. </summary>
<br>

</details>

# Gestion de domaine

<details><summary>Dans votre serveur, ouvrez le Group Policy Management</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/5b4921e1-2e73-4cde-9824-cd529ca4d44e)

</details>
<details><summary>Naviguez jusqu'à vos OU créés précédemment et faites clic droit et "Create a GPO in this domain and link it here"</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/ca7319eb-ea15-472a-976e-bbf6de00bebf)

</details>
<details><summary>Nommez votre GPO puis cliquez sur edit et configurez le ntp client</summary>
<br>
Allez dans Computer Configuration > Polities > Administrative Templates > System > Windows Time Services > Time Providers > Configure Windows NTP Client

</details>
<details><summary>Puis vous pouvez lier cette GPO aux autres OU créés en faisant un clic droit link an existing GPO</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/d62fd79b-e2da-4f64-94dc-54ae039b7930)


</details>
<details><summary>Pour activer une politique de mots de passe, éditez votre GPO et allez dans Policies > Windows Settings > Security Settings > Account Policies > Password Policy et activez les politiques de votre choix</summary>
<br>

Par exemple, choisissez une longueur minimale de mot de passe et une vérification de complexité

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/20167174-31c9-4dd5-a13d-171c7368529e)

</details>
<details><summary>Activez le remote desktop sur votre serveur</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/e6b4fde0-2fd5-4fe8-acc1-f514d2c770a9)


</details>
<details><summary>Retournez dans le Local Group Policy Edit</summary>
<br>
computer Configuration > Administrative Template > Windows component > Remote Desktop Services > Remote Destop Session Host > Connections > Allow users to connect remotely by using Remote Desktop Services et Actuvez le.

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/f7642259-58c6-48a2-9917-1ab3a0013f5c)
</details>


# Scripting

# Bibliographie

* Taryntaylor. (2023, 11 avril). & # 8220 ; User must change password at next Logon& # 8221 ; feature in Active Directory. Specops Software. https://specopssoft.com/blog/user-must-change-password-at-next-logon-feature-in-active-directory/
* Group scope in active Directory. (2022, 19 octobre). https://blog.netwrix.com/2022/10/19/group-scope-in-active-directory/
* What are active directory groups ? - IT Glossary | SolarWinds. (s. d.). https://www.solarwinds.com/resources/it-glossary/active-directory-groups
* Harrington, D. (2023, 12 juin). Group Policy Objects (GPOs) : How They Work & Configuration Steps. Varonis. https://www.varonis.com/blog/group-policy-objects
* How to configure NTP Server in Active Directory, step by step - Renan Rodrigues. (2018, 15 mai). Renan Rodrigues. https://www.renanrodrigues.com/post/how-to-configure-ntp-server-in-active-directory-step-by-step
* Xelu. (2023, 31 mai). Windows Time Service Tools and Settings. Microsoft Learn. https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings?tabs=config

# Template

<details>
<summary>Template</summary>
<br>

</details>