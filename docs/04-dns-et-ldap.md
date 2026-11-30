# Quelques vérifications sur le serveur ubuntu

## 1. Vérifier la connectivité entre le serveur et DC01

![Capture d'écran](../images/p068_2.jpg)

![Capture d'écran](../images/p069_1.jpg)

## 2. Contrôler que le pointe bien sur DC01

Nous devons bien voir que enp0s8 va utiliser notre adresse de Windows Server `192.168.1.30` comme serveur DNS.

Nous allons utiliser d'abord la commande resolvectl status pour vérifier les paramètres DNS qui sont actuellement en marche. Cela signifie qu'on va savoir si 192.168.1.30 est réellement considéré comme serveur DNS du côté de notre serveur ubuntu.

![Capture d'écran](../images/p069_2.jpg)

![Capture d'écran](../images/p070_1.jpg)

Comme vous pouvez le voir, j'ai fais la commande avec des adresses IP et des nom de réseau. Je n'ai pas l'adresse 192.168.1.30 qui ressort, signifiant que mon serveur Ubuntu ne prend pas mon Windows Server comme Serveur DNS.

Allons vérifier dans netplan ce qui ce passe :

![Capture d'écran](../images/p070_2.jpg)

Nous allons la rajouter, pour cela il faut accéder au fichier network manager, puis avec nano pouvoir le modifier pour rajouter notre serveur dns.

```bash
sudo nano /etc/netplan/01-network-manager-all.yaml
```

et vous accéderez à cette page :

![Capture d'écran](../images/p071_1.jpg)

Pour cela, on ajoute dans le fichier de configuration `nameservers`. Il va indiquer à Ubuntu les noms de domaine à traduire en adresse IP. Si y'a pas de nameservers de configuré, il ne sera pas possible d'avoir le DNS configuré correctement.

Ajoutez les paramètres manquants de cette facon, respectez bien les espaces et surtout ne faites pas de tabulation.

![Capture d'écran](../images/p071_2.jpg)

```bash
sudo netplan apply
```

![Capture d'écran](../images/p072_1.jpg)

Nous allons utiliser la commande `chmod` permettant d'appliquer uniquement le read and write mais rien d'autres pour les autres étant pas en mode root.

```bash
sudo chmod 600 01-network-manager-all.yaml
```

Le nombre 600 signifie que cela s'applique seulement au propriétaire. Les autres, donc les groupes et les utilisateurs, n'auront aucun droit. Le 4 signifie lecture et le 2 écriture.

![Capture d'écran](../images/p072_2.jpg)

![Capture d'écran](../images/p072_3.jpg)

*Ceci est la preuve qu'on n'a plus aucun warning de sécurité*

Maintenant que notre serveur DNS est ajouté dans le netplan, retestons la commande resolvectl status esp0s8 pour voir si tout est bon.

![Capture d'écran](../images/p073_1.jpg)

![Capture d'écran](../images/p073_2.jpg)

```bash
nslookup -type=srv _ldap._tcp.dc._msdcs.mymail.tech
```

![Capture d'écran](../images/p073_3.jpg)

Nous avons maintenant validé la partie synchronisation DNS.

## 3. Vérifier la synchronisation de l'heure

Sur ma machine Windows Server :

![Capture d'écran](../images/p074_1.jpg)

![Capture d'écran](../images/p074_2.jpg)

Vérifions le fuseau horaire des deux côtés :

![Capture d'écran](../images/p075_1.jpg)

Le Windows Server est bien configuré :

![Capture d'écran](../images/p075_2.jpg)

De même pour le Ubuntu. Mais le problème viendrait du serveur Windows Server, car mon ordinateur affiche la même heure que l'heure sur Ubuntu.

Je vais devoir utiliser la commande time sur Windows Server, car vu que nous avons changer la carte réseau en réseau interne, je ne peux plus rafraîchir le time. Je l'ai changé manuellement. Y'avait deux minutes de retard :

![Capture d'écran](../images/p076_1.jpg)

## Ajouter le serveur Ubuntu sur le domaine mymail.tech

Le problème maintenant est que notre serveur Ubuntu n'est pas dans notre domaine :

![Capture d'écran](../images/p076_2.jpg)

Nous allons devoir faire des enregistrements dans notre AD, plus précisément deux : un enregistrement A et un enregistrement MX.

Un enregistrement A associe un nom à une adresse IPv4. Un enregistrement MX indique quel serveur reçoit le courrier d'un domaine : il contient un nom (pas une IP) et une priorité, le plus petit nombre étant essayé en premier. Pour envoyer un mail à `max.verstappen@mymail.tech`, un serveur interroge le MX de `mymail.tech`, puis l'enregistrement A du serveur obtenu, et se connecte à cette adresse.

Vu que serveur1 ne fait pas partie du domaine, il ne s'enregistre pas dans le DNS. Nous allons alors faire dans DC01, un enregistrement A et MX.

Pour cela va dans **gestionnaire de serveur, puis dans outils puis cliquez sur** DNS.

![Capture d'écran](../images/p077_1.jpg)

![Capture d'écran](../images/p078_1.jpg)

![Capture d'écran](../images/p079_1.jpg)

![Capture d'écran](../images/p080_1.jpg)

Il va donc indiquer donc à quel serveur destinataire le email doit aller.

![Capture d'écran](../images/p081_1.jpg)

Ajoutez le FQDN du serveur1 (juste serveur1 + .mymail.tech) Ne touchez pas à la priorité. C'est à toucher lorsqu'on à plusieurs serveurs mail à classer

![Capture d'écran](../images/p082_1.jpg)

Voici le résultat que nous devons avoir :

![Capture d'écran](../images/p083_1.jpg)

Un hôte donc serveur 1 avec comme donnée 192.168.1.10 + en dessous le serveur de messagerie.

Retournons sur le serveur1, et retestons la commande qui avait échouée :

![Capture d'écran](../images/p083_2.jpg)

![Capture d'écran](../images/p084_1.jpg)

Nous pouvons constater que maintenant serveur1.mymail.tech renvoie l'adresse mail du serveur, comparé à avant, ou c'était écris NXDOMAIN.

Maintenant toujours avec nslookup on va tester si le MX est correct :

![Capture d'écran](../images/p084_2.jpg)

Mail Exchanger montre en réalité la priorité, et donc notre serveur qui reçoit le courrier.

## Création d'une Organisitional Unit pour y stocker les utilisateurs

Nous allons créer une OU pour que nos utilisateurs soient organisées et pour simplifier la recherche.

Faites Windows + R, et mettez **dsa.msc** (c'est un raccourci pour aller sur Utilisateurs et ordinateurs Active Directory), **faites un clic droit sur** mymail.tech et cliquez sur nouveau, puis Unité d'organisation.

![Capture d'écran](../images/p085_1.jpg)

![Capture d'écran](../images/p086_1.jpg)

Faites un **clic droit sur les users, déplacer et puis cliquez sur l'OU et** confirmer.

![Capture d'écran](../images/p087_1.jpg)

Nous allons faire un utilisateur permettant que notre serveur effectue un bind et donc soit lié avec notre AD

Allez dans Users, et créez un nouvel utilisateur.

![Capture d'écran](../images/p088_1.jpg)

Le mot de passe sera `<MOT_DE_PASSE_SVC_LDAP>`, et puis cocher **Le mot de passe n'expire jamais** et **décocher que l'utilisateur doit changer son mot de passe à la** prochaine ouverture de session.

![Capture d'écran](../images/p089_1.jpg)

Maintenant nous devons interroger l'AD de DC01 en LDAP. Pour sa, on va installer ldap-utils.

![Capture d'écran](../images/p089_2.jpg)

Avec l'intégration de ldapsearch on va pouvoir envoyer une requête depuis Ubuntu pour lire ce qu'il y a dans l'annuaire de DC01.

```bash
ldapsearch -x -H ldap://192.168.1.30 -D "svc-ldap@mymail.tech" -W -b "ou=ComptesMail,dc=mymail,dc=tech" "(objectClass=user)" cn sAMAccountName mail
```

Donc ici :

- le H c'est pour définir l'adresse de DC01
- le D c'est pour définir le compte avec le quel on se connecte (donc le compte qu'on a fait)
- le b pour désigner l'ou avec nos utilisateurs, avec le Distinguished Name La suite, c'est pour afficher les attributs qu'on veut voir à l'écran.

Quand vous appuyez sur entrée, ils demanderont le mot de passe LDAP, oubliez pas que c'est le mot de passe `<MOT_DE_PASSE_SVC_LDAP>`.

On a ce résultat :

![Capture d'écran](../images/p090_1.jpg)

Nous pouvons bien voir nos deux utilisateurs, confirmant donc que le bind LDAP a marché !

---

[← 03-active-directory](03-active-directory.md) | [05-postfix →](05-postfix.md)
