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

