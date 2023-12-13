Auteurs: Oscar Misson et Gabrielle Cruz

### File Sharing

<details><summary>Ouvrir l'active directory pour les utilisateurs et ordinateurs et aller dans le folder groupes créé précédemment pour ajouter un nouveau groupe</summary>

<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/e5ddd9c1-77af-447b-95d1-1c13e894c15f)


![image](https://github.com/MissonO/Admin_reseau/assets/75579209/274fa47b-284f-45fc-aacf-b83a3169dbb2)


</details>

<details><summary>Créer un nouveau groupe nommé HR dans l'unité d'organisation Group</summary>

<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/996c26cb-d677-4506-bd5f-ac8db7aeb632)

</details>

<details><summary>Accéder aux paramètres du groupe en double cliquant dessus et aller dans l'onglet membres et ajouter un membre que vous avez précédemment créé et cliquer sur Apply</summary>

<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/2bbc17dc-4b55-4ee1-999e-e41a74cc3467)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/87449353-e9cc-4f00-a38c-8b215310af9b)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/f2aa0d5c-185e-4ff2-80d2-7d8437df8711)



</details>

<details><summary>Configurer un dossier partagé dans l'active directory qui puisse être modifié par les membres du groupe HR</summary>

<br>
<details><summary>Pour ce faire, ouvrez votre explorateur de fichiers et choisissez ou vous souhaitez créer ce dossier (Ici desktop). Faites clic droit 
New > Folder</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/d0356122-980d-429b-92b2-f1ec8b371faa)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/cb31b16f-0689-4471-885b-0d7900f78df3)

</details>
<details><summary>Faites clic droit sur votre dossier nouvellement créé et choississez Properties puis l'onglet Sharing et cliquez sur Share</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/f4d9527a-e189-4b45-8a8f-72169977a9d1)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/9c0fd0fc-7510-4f93-962f-8cfb0a5a1969)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/d77227d3-f353-46d6-b5c6-14d4dbc4f023)



</details>
<details><summary>Ajoutez le groupe HR et changez les permissions en Read/Write afin que les utilisateurs du groupe puissent modifier</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/5353c468-100b-4ee0-b31b-6c70ef2c0b12)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/e14feecb-f7eb-411f-8aa9-2a3836ace271)


</details>

<details><summary>Validez en cliquant sur Sharing, vous devriez avoir un message de confirmation. Vous pouvez cliquer sur Done</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/f1d2bc53-63b8-47c2-ad3a-19d8da0f7c3b)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/1d197944-a8a3-4a00-98a7-2f1139c2e3f3)

</details>
<details><summary>Allez dans l'onglet Security et vérifiez que votre groupe HR a bien les autorisations sur le dossier</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/01af6f4d-2015-403f-a58a-5d9183477c58)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/1efb00cc-0758-4ae3-9946-3bb77add456c)

</details>
</details>
<details><summary>Ouvrez le bloc note et créez les fichier creation.csv et suppression.csv. Enregistrez les dans votre dossier partagé</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/9d4f7e6b-be91-4d4b-9ecf-eada23b6fa7d)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/9368540d-be7b-446f-9569-81edf689e0b2)

* Faites Save As, notez le nom de votre fichier ainsi que l'extension et changez le type de fichier pour All Files

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/22a0eab5-f8f6-42b9-8383-82bf41df46d0)

</details>


<details><summary>Créer une GPO qui crée automatiquement un disque réseau U et qui est associé au dossier partagé aux membres du groupe HR</summary>
<br>

<details><summary>Ouvrez Group Policy Management</summary>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/cfa32b6d-73bc-4d25-91e4-bfae765b3ab0)

</details>

<details><summary>Faites un clic droit sur le dossier groupes et cliquez sur Create a GPO in this domain, and link it here... Et nommez votre GPO</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/d070ab98-36a1-4cb7-b34f-1cf9cc1fa54c)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/48f6ac45-be43-40ed-b6b3-e73ccab7882a)

</details>
<details><summary>Configurez votre GPO en faisant clic droit dessus et Edit</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/527901b3-3527-4bc7-8b01-ebe5f2155265)

</details>
<details><summary>Naviguez jusque Drive Maps (User Configuration > Preferences > Windows Settings > Drive Maps)</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/c41a6501-f81e-4589-9f10-93c1753bb083)

</details>
<details><summary>Faites clic droit sur Drive Maps et New > Mapped Drive</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/5cba2554-9c75-4981-b3c1-c2233b82ddae)

</details>
<details><summary>Indiquez l'emplacement de votre dossier partagé et choisissez :U pour votre disque</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/114ffa59-e7a3-4282-b0fc-ce412505f358)

</details>

<details><summary>Allez ensuite dans l'onglet Common et cochez Run in logged-on user's security context (user policy option) et Item-level targeting et cliquez sur targeting. Faites New item et choisissez Security Group et indiquez le nom de votre groupe sélectionné. Puis appliquez ces paramètres.</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/5718a7b1-3bf4-47f5-940b-fc8fde0da677)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/2d4221ab-8407-4662-8322-a23df249b830)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/ae985eac-922e-4404-9aa0-17d508875f82)

</details>
<details><summary>Pour appliquez ces paramètres, allez dans votre console et faites gpupdate /force</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/92408eae-b1f2-4f56-812c-c3b764618337)

</details>
<details><summary>Vous pouvez vérifier que l'update a fonctionné en ouvrant l'event viewer de votre machine et naviguez jusque Windows Logs > System et cherchez un event avec Group Policy</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/51a00458-a9bd-4303-9de4-a0a82d3bab56)

</details>
<details><summary>Ensuite allez sur votre client et connectez vous avec l'utilisateur de HR et vérifiez que vous avez un disque U</summary>
<br>

</details>
</details>


### Exécution automatique du script

<details><summary>Vérifier que les scripts fonctionnent</summary>

<br>

</details>

<details><summary>Configurer l'active directory pour que les scripts soient lancés automatiquement</summary>

<br>
<details><summary>Ouvrez le Task Scheduler et cliquez sur Create Task</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/2b3e6c15-d14e-4dd4-8fe6-3a8764fba423)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/cb7773e5-8dca-4ac6-8ba2-a45635ec7733)

</details>
<details><summary>Configurez votre tâche</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/7320b79a-aad9-4af0-b2c7-d40e4b31ac05)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/51ea2f22-dd33-4801-9029-cff685dcfef8)

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/c20b6f60-98a4-459a-9440-70188b80b74c)

On peut lancer la tâche par rapport aux certains actions fait par la machine ou l'utilisateur, par exemple lors de connexion ou demarrage du serveur, etc. Dans ce cas, nous allons lancer la tâche dans un horaire spécifique.

![image](https://github.com/MissonO/Admin_reseau/assets/47248597/6bbd8c46-64ec-4af9-867d-228ce73c1ca7)

Pour que la tâche puisse lancer le script pour créer des users, il faut lancer le script crée la TP précedente dans le programme Powershell.

* Le script de la tâche est trouvable [ici](https://github.com/MissonO/Admin_reseau/blob/main/createAndSupp.ps1) et appelle ces deux scripts [createNewUserCsv.ps1](https://github.com/MissonO/Admin_reseau/blob/main/createNewUserCsv.ps1) et [deactivateUserCsv.ps1](https://github.com/MissonO/Admin_reseau/blob/main/deactivateUserCsv.ps1)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/4f1b21d6-7f18-4e5a-b8df-2fafcb3e92f3)

</details>

</details>

## Bibliographie 

* [How to Map Network Drives With Group Policy](https://activedirectorypro.com/map-network-drives-with-group-policy/)
* [How to Set Up Windows Serfver for File Sharing](https://www.nakivo.com/blog/create-file-share-windows-server/)
* GPO policy not showing in GPresult /r. (s. d.). The Spiceworks Community. https://community.spiceworks.com/topic/2267993-gpo-policy-not-showing-in-gpresult-r
* Using WhatIf in PowerShell to test scripts. (2016, 8 février). Pluralsight. https://www.pluralsight.com/blog/software-development/test-powershell-with-whatif
