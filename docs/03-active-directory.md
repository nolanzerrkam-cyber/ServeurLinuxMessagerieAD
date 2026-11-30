# Installation de l'Active Directory Domain Services

Pour rappel, l’Active Directory (AD) sera notre annuaire : il contient les comptes des utilisateurs de notre serveur de messagerie, avec leurs attributs (nom, adresse e-mail) et leurs identifiants. Le serveur de messagerie l’interroge par le protocole LDAP, que nous détaillerons plus loin, pour authentifier les utilisateurs.

Le rôle central de l’AD donc permet une gestion unique des comptes : un utilisateur s’authentifie auprès du contrôleur de domaine, qui décide ensuite de ses accès. Dans un environnement à plusieurs contrôleurs de domaine, les données sont répliquées entre eux ; notre projet n’en compte qu’un (DC01).

Enfin le protocole LDAP (Lightweight Directory Access Protocol) va permettre l'authentification et la communication dans les services d'annuaire, et lorsque utilisée en toute sécurité. Il définit des opérations "bind" qui permet au client de se présenter et donc s'authentifier auprès de l'AD.

Commençons l'installation de l'AD. Pour commencer, cliquez sur **Gestionnaire de serveurs**, puis sur l' **interface du tableau de bord**, cliquez sur **Ajouter des rôles et des fonctionnalités.**

![FIGURE 36 : Ajout d'un role](../images/p037_1.jpg)

*FIGURE 36 : Ajout d'un role*

![FIGURE 37 : Choix d'installation](../images/p038_1.jpg)

*FIGURE 37 : Choix d'installation*

![FIGURE 38 : Choix destination disque dur virtuel](../images/p039_1.jpg)

*FIGURE 38 : Choix destination disque dur virtuel*

![FIGURE 39 : Liste des rôles à installer, sélection de SERVICE AD DS](../images/p040_1.jpg)

*FIGURE 39 : Liste des rôles à installer, sélection de SERVICE AD DS*

![FIGURE 40 : Liste des rôles, confirmation des installations de fonctionnalités](../images/p041_1.jpg)

*FIGURE 40 : Liste des rôles, confirmation des installations de fonctionnalités*

Cliquez sur suivant.

Vous remarquerez que les fonctionnalités nécéssaire pour le bon fonctionnement de l'active directory sont déjà cochées. Cliquez sur suivant.

![FIGURE 41 : Liste des fonctionnalités](../images/p042_1.jpg)

*FIGURE 41 : Liste des fonctionnalités*

![FIGURE 42 : Menu de résumé et installation des rôles](../images/p043_1.jpg)

*FIGURE 42 : Menu de résumé et installation des rôles*

![FIGURE 43 : Promotion du serveur en DC (Domain Controller)](../images/p044_1.jpg)

*FIGURE 43 : Promotion du serveur en DC (Domain Controller)*

![Capture d'écran](../images/p045_1.jpg)

Changer le mode d’attachement de NAT en Réseau interne permet à nos machines de communiquer entre elles.

Pour notre Windows Server 2022, le projet repose sur nos 3 machines virtuelles, donc un réseau interne suffit.

En dehors de ce projet, un réseau interne seul ne conviendrait pas à une application qui doit être joignable depuis Internet ou y accéder : il faudrait ajouter une sortie contrôlée (NAT, routeur, pare-feu)

Le NAT permet d’accéder à Internet (traduction des adresses privées pour sortir), mais DC01 n’en a pas besoin, donc le mieux est de le laisser en Réseau interne. Les serveurs Linux gardent une carte NAT et une carte Réseau interne pour communiquer avec WS 2022.

Notre réseau interne s’appellera lan1, et il doit être identique sur toutes les cartes en Réseau interne, sinon il n’y a pas de communication.

Quand tout cela est fait, nous allons maintenant ping les autres vm pour voir si nos machines sont interconnectées.

![Capture d'écran](../images/p046_1.jpg)

L'adresse 192.168.1.10 est notre serveur, et 192.168.1.20 est notre client.

et bien évidemment, cela marche dans l'autre sens

![Capture d'écran](../images/p046_2.jpg)

![Capture d'écran](../images/p047_1.jpg)

Maintenant que toutes nos machines se ping sans aucun problème, nous allons faire avant la promotion de notre machine virtuelle WS 2022 un **instantané, qui** est une sorte de backup pour éviter tout problème qui pourrait brutalement arriver.

![Capture d'écran](../images/p047_2.jpg)

Cliquez sur Prendre pour créer une nouvelle image.

![Capture d'écran](../images/p048_1.jpg)

Je vais donner un nom à ce instantané pour m'y retrouver si des grosses erreurs apparaissent.

![Capture d'écran](../images/p048_2.jpg)

Commencons donc l'installation de notre DC maintenant que tout sa est fait.

![Capture d'écran](../images/p049_1.jpg)

![FIGURE 44 : Définition d'une nouvelle forêt + nom de domaine racine.](../images/p050_1.jpg)

*FIGURE 44 : Définition d'une nouvelle forêt + nom de domaine racine.*

Le Catalogue Global doit rester coché, car c'est une copie en partie des objets de l'AD, avec les attributs les plus importants. Vu que nous avons qu'un seul DC, il faut le laisser car la recherche d'objet ou l'appartenance à certains groupe peuvent échouer.

Les niveaux fonctionnels, c'est les fonctionnalités AD DS disponibles ainsi que les versions minimales de Windows Server utilisable. On peut augementer le niveau, mais pas l'abaisser. Il faut le laisser sur 2016 sur le niveau du domaine et de la forêt car c'est le plus récent.

Les mot de passe DSRM sont la uniquement pour protéger le démarrage du mode sans échec de l'AD. Il faudra le retenir, il est très important.

![Capture d'écran](../images/p051_1.jpg)

![Capture d'écran](../images/p052_1.jpg)

Vu que mymail.tech est notre domaine racine, nous allons passer au suivant. Ne faites pas attention aux avertissements.

![Capture d'écran](../images/p053_1.jpg)

Le nom NETBIOS (acronyme pour Network Basic Input/Output System) est une couche dans le modèle OSI (couche session) qui va permettre que les applications de nos serveurs vont pouvoir communiquer entre elles avec un LAN (Local Area Network).

De nos jours, donner un nom NETBIOS à un domaine sert à la rétrocompatibilité avec les anciens clients. Comme précisé avant, c'est plus moderne d'utiliser le DNS de nos jours. Mais il faut tout de même préciser ce paramètre.

Cliquez sur suivant si vous avez bien votre nom de domaine uniquement.

Puis laissez les chemins d'accès par défaut, et vous arrivez sur cette page

![Capture d'écran](../images/p054_1.jpg)

qui est un résumé des configurations que vous avez fait. Cliquez sur suivant quand vous êtes sûr de vos installations.

Une vérification va être effectuée pour voir si tout est bon pour installer le domain controller. Vous allez certainement avoir des avertissements, mais ceux-ci sont inutiles pour le moment, il faut juste qu'une icone verte soit présente pour confirmer que l'installation peut se dérouler sans problème. Cliquez sur Installer si tout est bon et que vous avez pas d'erreurs.

![Capture d'écran](../images/p055_1.jpg)

![Capture d'écran](../images/p056_1.jpg)

Cela prend un peu de temps pour redémarrer la VM.

Si votre serveur est bien devenu un domain controller, vous aurez le nom NETBIOS\administrateur comme ceci qui s'affiche

![Capture d'écran](../images/p057_1.jpg)

Puis effectuez cette commande :

```bash
dcdiag /test:dns /v /s:LeNomDeVotreDC /DnsBasic /f:dcdiagreport.txt
```

Cela va permettre de tester si le DNS est bien fonctionnel après la transformation en DC.

Puis, faites

```bash
notepad.exe dcdiagreport.txt
```

pour ouvrir le fichier contenant le rapport de vérification DNS.

![Capture d'écran](../images/p058_1.jpg)

![Capture d'écran](../images/p058_2.jpg)

![Capture d'écran](../images/p059_1.jpg)

L'erreur qu'on a tout au fond du fichier n'est pas important pour le moment. La connexion au service d'annuaire sur le serveur MYMAIL se fait avec le nom NETBIOS, cette commande vérifie un domaine controller et non un NETBIOS. Donc pas important !

## Ajouter des utilisateurs dans notre AD

Pour que notre système de messagerie fonctionne, il faut bien évidemment au moins deux users.

Nous allons créer deux users : Verstappen et Leclerc pour commencer. Nous avons pas besoin de plus pour voir que notre système fonctionne.

Pour cela, cliquez sur le logo Windows, puis sur le fichier " **Outils d'administration Windows** " et tout en bas, cliquez sur **Utilisateurs et** ordinateurs Active Directory

![Capture d'écran](../images/p060_1.jpg)

![Capture d'écran](../images/p061_1.jpg)

![Capture d'écran](../images/p062_1.jpg)

![Capture d'écran](../images/p063_1.jpg)

![Capture d'écran](../images/p064_1.jpg)

Nous avons désactiver le changement de mot de passe lors de l'ouverture de la prochaine session car il est déjà correct.

![Capture d'écran](../images/p065_1.jpg)

![Capture d'écran](../images/p066_1.jpg)

N'oubliez pas de mettre l'adresse de messagerie, en faisant un double-clic sur l'utilisateur, et puis sur l'onglet général complétez le champ Adresse de messagerie.

![Capture d'écran](../images/p067_1.jpg)

![Capture d'écran](../images/p067_2.jpg)

![Capture d'écran](../images/p068_1.jpg)

---

[← 02-windows-server](02-windows-server.md) | [04-dns-et-ldap →](04-dns-et-ldap.md)
