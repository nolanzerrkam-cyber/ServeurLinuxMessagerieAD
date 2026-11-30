# Installation de PostFix

Pour le serveur SMTP, nous allons installer **Postfix** qui est le service de transfert de courriel par défaut d'Ubuntu.

Faisons :

```bash
sudo apt install postfix postfix-ldap
```

Postfix-ldap est un module pour qu'on gère le LDAP.

Un wizard s'ouvre :

![Capture d'écran](../images/p091_1.jpg)

Appuyez sur Entrée pour confirmer.

![Capture d'écran](../images/p091_2.jpg)

![Capture d'écran](../images/p091_3.jpg)

Une fois que nous sommes sur le terminal, nous allons vérifier avec cette commande :

```bash
postconf myorigin
```

qui va nous afficher le chemin pour l'origine des mails !

![Capture d'écran](../images/p092_1.jpg)

La carte LDAP de PostFix va nous permettre de interroger notre AD et vérifier si le destinataire du mail existe bel et bien, évitant ainsi que le serveur accepte deqs mails destinées a des users inexistants dans le AD.

Pour cela, nous allons créer le fichier qui va stocker les instructions nécéssaire permettant a Postfix de rechercher les users dans l'AD

```bash
sudo nano /etc/postfix/ldap-config.cf
```

![Capture d'écran](../images/p092_2.jpg)

Maintenant, on va rentrer ces paramètres :

- server_host : l'adresse du DC01, en utilisant ldap:// permettant de faire appel au protocole LDAP
- version pour la version de LDAP qu'on utilise pour communiquer avec le serveur
- bind = yes donc car nous avons créé le compte dans Users svc-ldap et donc ce compte va permettre a Postfix de s'authentifier auprès de l'AD et de pouvoir avoir les informations des users
- bind_dn qui est le UPN de l'utilisateur, donc svc-ldap@mymail.tech
- bind_password qui est le password LDAP : `<MOT_DE_PASSE_SVC_LDAP>`
- search_base qui sera notre chemin vers le fichier d'utilisateurs ComptesMail qu'on a créé auparavant : ou=ComptesMail,dc=mymail,dc=tech
- query_filter permet de filtrer la table LDAP : nous ici nous voulons juste avoir les mails qui sont recherchés et donc l'input sera l'email recherché. Nous allons donc utilisé %s signifiant qu'on reprend les données de l'input (attention il ne faut pas utiliser de guillemets)
- result_attribute va être l'attribut que Postfix va lire pour être transformé en adresse mail. Vu que nous avons configurer l'adresse de messagerie dans notre DC pour chaque compte utilisateur il suffit de reprendre le mail venant de ce champ (qui est donc mail)

Donnant alors a notre fichier cette définition :

![Capture d'écran](../images/p093_1.jpg)

Faites CTRL + O , puis entrée pour sauvegarder le fichier puis CTRL + X pour quitter.

Maintenant, il ne faut surtout pas que les autres personnes aient accès à notre fichier de configuration !

Nous allons réutiliser les commandes `chmod + chown` pour gérer les droits.

Nous allons utiliser `chown` pour préciser que le fichier appartient uniquement au root et le groupe Postfix. Root sera le propriétaire, et postfix sera le groupe propriétaire du fichier. Si Postfix n'est pas défini comme groupe propriétaire, il ne sera pas lire la configuration et donc il y'aura forcément des erreurs.

C'est pour sa que nous allons utiliser comme valeur dans la commande 640 car le propriétaire aura la lecture et écriture mais le groupe aura seulement la lecture ! Les autres ne doivent pas lire le mot de passe, donc on met 0.

![Capture d'écran](../images/p093_2.jpg)

![Capture d'écran](../images/p093_3.jpg)

## Ajout du compte vmail

Oubli de ma part, j'ai oublié d'ajouter le compte linux vmail faisant office de propriétaire des fichiers de boîtes mails sur le disque.

C'est très important d'ajouter cela car pour le moment, nous avons tous nos mails sur l'AD mais pas sur notre serveur linux. Leurs donner des comptes sur le linux ne servirait pas a grand chose, sachant que nous aurons alors deux bases d'utilisateurs. De plus, un utilisateur qui consulte sa boîte mail n'a pas besoin de compte linux.

Pour cela, nous allons créer des mails virtuels, permettant ainsi

![Capture d'écran](../images/p094_1.jpg)

Donc on ajoute le groupe vmail (le 5000 c'est le GID : on le met à 5000 pour éviter toute collisions de GID) Puis on ajoute l'utilisateur vmail dans le groupe qu'on rattache avec `-g`, on fixe le UID à 5000 avec `-u` et nous donnons le nom de vmail à l'utilisateur. Puis nous créons un fichier pour le vmail avec `-d` (/var/mail/vmail), `-m` pour créer le fichier et on va bloquer les connexion avec `-s` en le mettant dans le fichier /usr/sbin/nologin. Nous allons créer mymail.tech avec mkdir Et enfin, nous allons attribuer le propriétaire et le groupe propriétaire à vmail, et avec tous les accès pour le groupe et l'administrateur. Les autres ont aucun droit.

Avec cela nous devons maintenant ajouter les paramètres permettant a Postfix de déposer les mails virtuels dans /var/mail/vmail, dans main.cf.

Ajoutons donc les paramètres virtuels :

![Capture d'écran](../images/p094_2.jpg)

Il faut savoir que dans Postfix, un domaine ne peut pas appartenir à deux classes de livraison différentes en même temps : `mydestination` correspond à la livraison locale classique (via le transport local, vers des comptes système Linux), tandis que `virtual_mailbox_domains` correspond aux boîtes virtuelles (gérées via virtual / vmail).

Pensez donc bien à enlever mymail.tech de mydestination pour éviter tout conflit.

Il suffit de faire un check et de reload Postfix pour voir si il y a des erreurs et l'installation de postfix sera terminée (pour le moment, il restera quelques ajouts avec Dovecot)

```bash
sudo postfix check && sudo systemctl reload postfix
```

---

[← 04-dns-et-ldap](04-dns-et-ldap.md) | [06-dovecot →](06-dovecot.md)
