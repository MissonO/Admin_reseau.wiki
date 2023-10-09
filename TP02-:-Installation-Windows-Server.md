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