# Installation de Dovecot

Dovecot est un serveur IMAP et POP3 open source. On utilisera Dovecot pour un serveur de stockage de courrier.

Les courriers seront envoyé au serveur avec un MDA (Mail Delivery Agent) et qui sera stocké et mis à disposition avec un email. On peut utiliser Dovecot comme serveur proxy aussi.

Faites un sudo apt update + sudo apt install -y dovecot-impad dovecot-pop3d dovecot-ldap.

Nous allons configurer Dovecot pour qu'il joue son rôle de MDA, commençant par le stockage.

## Configurer le stockage

Pour cela nous allons utiliser Maildir.

Premièrement nous allons définir l'emplacement de stockage des boîtes mail au format Maildir. Cela signifie qu'on a un dossier par user et un fichier par mail.

Le %d est le domaine de l'adresse et %n la partie avant le arobase.

On va lier aussi le uid et gid du groupe vmail.

![Capture d'écran](../images/p096_1.jpg)

![Capture d'écran](../images/p096_2.jpg)

![Capture d'écran](../images/p096_3.jpg)

### Configurer l'authentification et la résolution LDAP vers DC01 avec Dovecot

Il y a deux facons d'introduire l'authentification LDAP sur notre serveur :

- Soit on fait par la méthode "Password lookups" : l'avantage est que il est beaucoup plus rapide, car Dovecot peut envoyer plusieurs requêtes LDAP asynchronement du serveur.
- Soit on fait par la méthode "Authentication binds" : l'avantage est que le serveur LDAP va vérifier le mot de passe, donc Dovecot n'aura pas besoin dans quel format de stockage le mot de passe est utilisé. Il supporte les authentification qui sont pas en texte. De plus, passer par cette méthode permet donc de faire authentifier directement notre utilisateur via bind LDAP sur DC01.

La meilleure solution serait alors de prendre **"Authentication binds"** car c'est une méthode plus rapide, et qui permet d'accepter des mot de passe haché, ce qui est plus intéressant. L'authentification se fait toujours sur une connexion chiffrée donc les mot de passes ne seront jamais affichées en clair.

Nous allons devoir alors passer dans le fichier de configuration ldap de dovecot pour pouvoir autoriser cette méthode.

Faites la commande :

```bash
sudo nano /etc/dovecot/dovecot-ldap.conf.ext
```

Une fenêtre va s'ouvrir, avec tout en commentaire. Ce qu'on va devoir faire, c'est décommenter certaines parties et pas tout pour permettre la méthode authentication bind de fonctionner.

N'oubliez pas de désactiver l'authentification locale de linux en allant sur le fichier /etc/dovecot/conf.d/10-auth.conf. Mettez en commentaire auth-system.conf.ext et décommentez auth-ldap.conf.ext.

```bash
sudo nano /etc/dovecot/conf.d/10-auth.conf
```

![Capture d'écran](../images/p098_1.jpg)

![Capture d'écran](../images/p098_2.jpg)

Maintenant, Dovecot a besoin d'un domaine name à utiliser dans le bind.

Il y a deux facon de configurer cela :

- Soit par Lookup : c'est très similaire à la méthode Password Lookup, donc nous allons pas l'utiliser
- Soit par Template : c'est parfait car cette méthode nécessite que tous les emails se termine par le même domaine. Vu que tous nos utilisateurs ont `@mymail.tech`, cela est la méthode à prendre pour notre projet.

Quand nous configurons á la méthode Template, nous devons définir `auth_bind_userdn` dans le même fichier de configuration.

Pour retrouver plus vite le paramètre, faites un ctrl + W et mettez le nom du paramètre. Cela fait comme un ctrl + f sur Windows. Je dis sa car tous les paramètres sont commentées, donc il faut retrouver les différents attributs.

![Capture d'écran](../images/p099_1.jpg)

![Capture d'écran](../images/p099_2.jpg)

Le hosts seront les adresses du serveur DC01. On ajoute le port 389 qui est le port LDAP pour faire le bind.

![Capture d'écran](../images/p099_3.jpg)

Le DN est donc le Distinguished Name. Pour faire le binding, il faut donc qu'on donne la permission de de connecter avec le compte svc-ldap (qui est notre compte de service pour rappel) avec son mot de passe (dnpass)

Nous devons utiliser cela quand nous faisons un binding, sinon on ne pourra pas trouver nos utilisateurs dans l'Active Directory.

![Capture d'écran](../images/p100_1.jpg)

L'attribut auth_bind_userdn va stocker l'adresse de utilisateur complète stockée dans le champ adresse de messagerie. Laissez la ldap_version sur 3

![Capture d'écran](../images/p100_2.jpg)

Scope, c'est la méthode de recherche LDAP : laissez sur subtree; Base va être le DN du dossier contenant nos utilisateurs (PAS USERS ! C'EST COMPTESMAIL)

![Capture d'écran](../images/p101_1.jpg)

user_attrs permet de faire le lien de binding entre les attribut de l'AD et les attributs interne que nous avons implémenté pour les mails virtuels.

Dovecot va utilisé user_attrs a besoin pour ranger nos mails dans la boite de l'utilisateur.

user_filter va filtrer les objets qu'on va obtenir :

- objectClass = person : On veut uniquement des person (Des users)

Pour voir les object class, faites un double clic sur l'un de vos utilisateur et allez dans éditeur d'attributs et cherchez pour objectClass. Vous pourrez trouver aussi mail, le Distinguished name et le UserPrincipalName par exemple ! (PS : vous devez activer le mode fonctionnalité avancées dans "Affichage")

![Capture d'écran](../images/p102_1.jpg)

- UserPrincipalName = %u : c'est l'identifiant complet saisi lors de la connexion. Par exemple ici, c'est donc max.verstappen@mymail.tech

Pass_filter sera utilisé pour l'authentification, et donc ce sera vérifié dans l'AD que le compte correspond bien aux critères voulu;

Quand tout sa est fait, faites **CTRL + O , ENTRÉE , CTRL + X**, et entrez cette commande pour rentrer dans le fichier de configuration pour configurer l'authentification :

```bash
sudo nano /etc/dovecot/conf.d/auth-ldap.conf.ext
```

![Capture d'écran](../images/p103_1.jpg)

Le passdb va permettre de vérifier le mot de passe dans le fichier /etc/dovecot/dovecot-ldap.conf.ext. On le met en ldap et donc dans les argument on met le chemin d'accès vers le fichier.

Le Userdb lui va permettre d'attribuer la boîte mail a son utilisateur avec les default_fields. %d va être la partie domaine (mymail.tech) et %n la partie de utilisateur (max.verstappen)

Comme sa on rentre dans le domaine mymail.tech avec l'utilisateur max.verstappen !

Attention de bien mettre le driver en LDAP des deux côtés : un mélange de static et LDAP n'est pas possible et aucune erreur ne va vous le préciser. Soyez donc attentif sur ce sujet.

Maintenant que tout est configuré, nous pouvons tester si l'authentification fonctionne.

Nous allons utiliser le module `doveadm` pour faire de nombreux tests sur Dovecot

Faisons un test d'authentification avec la commande : une avec une vraie adresse d'un utilisateur dans notre annuaire Active Directory

```bash
sudo doveadm user sergio.perez@mymail.com
sudo doveadm user test max.verstappen@mymail.com
```

![Capture d'écran](../images/p104_1.jpg)

On peut aussi faire un test d'authentification : je vais utiliser l'email de Verstappen, et je vais mettre un mot de passe incorrect pour le premier et un mot de passe correct pour le second test.

![Capture d'écran](../images/p104_2.jpg)

Si vous ne l'avez pas remarqué, en réalité la commande `doveadm user` va tester le **userdb** et le `doveadm auth test` va tester le **passdb**

## Relier Dovecot à Postfix

Il faudrait donc maintenant faire en sorte de pouvoir lire des mails à tel adresse mail pour pouvoir ensuite les lire dans un fichier.

On pourra lire, écrire et déposer des mails sur une boîte mail qu'on souhaîte.

Pour cela, nous allons utiliser **LMTP**: c'est la méthode recommandée pour la plupart des serveurs de messagerie, car elle est beaucoup plus rapide que l'autre méthode, la **LDA**.

Pour sa, nous devons installer d'abord le module LMTP de dovecot. **Oubliez pas de** faire un sudo apt update avant chaque installation.

![Capture d'écran](../images/p105_1.jpg)

Puis, nous allons devoir configurer le socket LMTP à Postfix.

Il faut savoir que vu que Postfix est exposé à Internet, puisque c'est lui qui recoit les trafic venant de n'importe qui, il va tourné avant tout en chroot : cela signifie que postfix est enfermé dans un sous-dossier. C'est une fonction de sécurité, car cela permet que à Postfix que ce dossier chroot est donc la racine de tout le disque dur.

Il y a un fichier de configuration justement dans les fichiers.

Pour l'ouvrir, effectuez cette commande

```bash
sudo nano /etc/dovecot/conf.d/10-master.conf
```

![Capture d'écran](../images/p106_1.jpg)

![Capture d'écran](../images/p106_2.jpg)

![Capture d'écran](../images/p107_1.jpg)

Pour rendre les recherches plus simple et plus fiables, nous allons faire en sorte d'éviter les variations de casse avec les emails. (Max.verstappen, max.Verstappen par exemple).

Pour cela, nous devons aller dans le fichier de configuration /etc/dovecot/conf.d/10-auth.conf, puis se rendre sur le paramètre `auth_username_format` pour donc formatter nos emails en minuscule entièrement.

![Capture d'écran](../images/p107_2.jpg)

`%Lu` signifie que nous allons mettre en lowercase (d'où le L) le nom d'utilisateur (max.verstappen ici par exemple)

Maintenant que tout est bon, nous allons redémarrer Dovecot pour que le socket se crée.

```bash
sudo systemctl restart dovecot
```

Il faut absolument vérifier que le socket soit créé dans le fichier que nous avions mis dans 10-master.conf. Faisons un `ls -l` avec le chemin menant vers le spool du dovecot-lmtp.

```bash
sudo ls -l /var/spool/postfix/private/dovecot-lmtp
```

Si vous avez ceci qui s'affiche :

![Capture d'écran](../images/p108_1.jpg)

Maintenant, il faut faire la configuration côté Postfix. Nous avions déclaré le socket LMTP dans master.conf, il faut maintenant relier Postfix à ce socket.

Pour cela, on va aller dans le fichier principal de configuration ou se trouve les paramètres pour changer le moyen de livraison car pour le moment, nous sommes toujours en virtual mais nous devons maintenant passer par ldap qui va remettre les mails sur la boîte mail du destinataire.

Allons sur le fichier main.cf, avec la commande :

```bash
sudo nano /etc/postfix/main.cf
```

et changez la ligne `virtual_transport` sur :

![Capture d'écran](../images/p109_1.jpg)

Faites CTRL+O, ENTREE, CTRL+X.

Avec la configuration, il est possible que dans mydestination, mymail.tech soit encore la. Vérifiez bien qu'il ne soit pas présent, et que virtual_mailbox_domains soit bien sur mymail.tech.

Nous allons essayer d'envoyer maintenant un mail vers max.verstappen@mymail.tech.

Faites cette commande :

```bash
printf "Sujet: Test\n\nBonjour Max, comment vas-tu\n" | sendmail max.verstappen@mymail.tech
```

Pour voir si le mail a bien été reçu, nous allons voir ce qu'il y a dans la boite de Verstappen avec la commande :

```bash
sudo ls -la /var/mail/vmail/mymail.tech/max.verstappen/new/
```

![Capture d'écran](../images/p109_2.jpg)

```bash
sudo cat /var/mail/vmail/mymail.tech/max.verstappen/new/'179...W=591'
```

et vous aurez ceci !

![Capture d'écran](../images/p110_1.jpg)

Nous allons en même temps essayer de voir ce que sa fait avec un utilisateur inexistant pour être sûr :

```bash
printf "Subject: Test rejet\n\nTest\n" | sendmail sergio.perez@mymail.tech
```

Allons après dans les logs pour voir si le mail s'est envoyé :

```bash
sudo tail -n 15 /var/log/mail.log
```

![Capture d'écran](../images/p110_2.jpg)

Cela est parce que nous avons pas renseigné notre `virtual_mailbox_maps` dans le fichier main.cf.

Nous allons créer un fichier de mapping pour pouvoir configurer nos identifiants AD.

Je vous conseille de faire cette commande :

![Capture d'écran](../images/p110_3.jpg)

qui vous donnera tous les champs que vous avez besoin.

![Capture d'écran](../images/p111_1.jpg)

Nous allons donc créer le fichier avec une simple commande nano

```bash
sudo nano /etc/postfix/ldap-virtual-mailbox.cf
```

et mettez ces informations

![Capture d'écran](../images/p111_2.jpg)

Surtout, n'oubliez pas de mettre des permissions sur ce fichier pour éviter tout risque.

```bash
sudo chown root:postfix /etc/postfix/ldap-virtual-mailbox.cf && sudo chmod 640 /etc/postfix/ldap-virtual-mailbox.cf
```

Mettez le lien vers votre fichier de mapping dans le fichier main.cf

![Capture d'écran](../images/p112_1.jpg)

---

[← 05-postfix](05-postfix.md) | [07-sasl-et-tls →](07-sasl-et-tls.md)
