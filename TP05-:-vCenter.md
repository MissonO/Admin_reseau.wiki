### Configuration du deuxième hote 

<details><summary>Dans la console proxmox, trouver la seconde machine attribuée </summary>

<br>

</details>

<details><summary>Changer l'ip de management et changer le nom de l'hôte</summary>

<br>

</details>
<details><summary>Se connecter sur l'esx </summary>

<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/d7c441b0-2885-4358-96a3-6b7ceeb3a5b6)

</details>

<details><summary>Créez un vSwitch VMs ayant comme uplink vmnic3 </summary>

<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/8cd22d5f-423f-4e8b-bde3-bc07bd967c1e)
</details>

<details><summary>Créez un vSwitch SAN ayant comme uplink vmnic2</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/8b5e8305-39d4-40df-badf-982a827cdc35)
</details>


<details><summary>Créez un vSwitch vMotion ayant comme uplink vmnic1</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/d7f2cf85-f25b-47b2-9b7b-c02dc810d8f6)
</details>
<details><summary>Supprimez le Port Group VM Network</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/0c87f4c4-6d5d-4887-8b57-a7d414332371)
</details>
<details><summary>Creéz un port group VMs sur le vSwitch VMs en lui attribuant le VLAN ID adhoc</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/b04c3ed6-bbd3-4509-b660-c2390db922e8)
</details>
<details><summary>Creéz un port group SAN sur le vSwitch SAN</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/dcf0b29f-276b-4f54-b22d-8e1ffba9e25b)
</details>
<details><summary>Creéz un port group vMotion sur le vSwitch vMotion</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/147d58ed-3273-4d82-8563-1c04d87685bb)
</details>
<details><summary>Creéz un VMKernel dans le port group SAN avec l’IP ad-hoc</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/f5ed0bdf-3b25-44ab-b19f-43de84320cdb)
</details>
<details><summary>Créez un adaptateur de stockage iSCSI</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/96f44951-7bcc-45ed-9025-163c0a4c26ab)

    * Activez l’authentification CHAP
    * Liez le VMKernel attaché au port group SAN
    * Introduisez l’IP ad-hoc dan le champ ‘dynamic discovery’

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/9c7e498a-064a-467f-837c-62cf2ee6da4b)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/e6753709-35b5-4620-bc5a-dd8c63b37874)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/ce7bccbc-481a-4da0-9d5c-dc946cf256db)

</details>

* Connectez vous sur la console vCenter1 avec vos identifiants labo
<details><summary>Créez un cluster dans le Datacenter ‘Labo’ et ajoutez-y vos ESX</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/4d534ea2-0311-49c3-8c9d-ab606d0ed449)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/bc6878c7-c9d4-4b74-ba8d-0ff5b9654637)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/3618d42b-7c7c-4974-92a4-b96e87443979)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/58434a4a-04b0-4565-a398-445f2dd875ad)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/b0d004f4-754d-4027-94be-8b8c092b4b95)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/fe4cf52e-9e12-48ab-8bd8-247820d55f9b)

</details>
<details><summary>Activez le vMotion sur le vmKernel ‘Management Network’</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/cd38c84e-d63f-4515-8233-3d6ea18cfa15)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/634f069b-3d66-46d1-9137-a42cb078d71a)

</details>
<details><summary>Validez que vous pouvez migrer vos VM d’un hote à l’autre</summary>
<br>

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/f3255049-e7e0-4371-958e-adfdbab6ddf0)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/11e54f1b-edfa-47a6-81c4-47c6581c1c6b)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/f4427ba5-96b0-4bae-a9c0-11618ae4de87)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/a3b573b9-735d-4f8f-bfb8-8a7a8a252a25)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/61be653f-d420-4114-a20f-53315d9da74f)

![image](https://github.com/MissonO/Admin_reseau/assets/75579209/b4d4f0ec-15ab-422f-b069-af4e757daa59)

</details>

