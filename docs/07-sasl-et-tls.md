# Envoi authentifié (SMTP SASL) pour que les utilisateurs sachent envoyer des mails

Maintenant, il faut qu'on fasse en sorte que l'utilisateur puisse envoyer des mails uniquement lorsqu'il est authentifié.

Pour sa nous allons devoir configurer le SASL (Simple Mail Security Layer) entre Postfix et Dovecot. Nous allons devoir aller dans le fichier de configuration `master.conf` de dovecot, pour configurer le listener SASL.

Ouvrez le fichier `/etc/dovecot/conf.d/10-master.conf` avec un `sudo nano` et allez dans la partie `service auth`

![Capture d'écran](../images/p113_1.jpg)

Le mode va permettre de donner les droits d'écriture et de lecture seulement pour postfix (user et group = postfix)

![Capture d'écran](../images/p113_2.jpg)

Maintenant que le socket est créé, nous devons établir le mécanisme d'authentification. Par défaut, nous avons le mécanisme SASL sur "plain".

- PLAIN : Le client va envoyer ces identifiants en un seul bloc
- LOGIN : Le serveur demande l'authentifiant, le client répond et puis le serveur demande le mot de passe et le client répond.

Nous allons mettre "plain login"

Allez dans `/etc/dovecot/conf.d/10-auth.conf` et cherchez `auth_mechanisms`, et mettez comme nouvelle valeur => `plain login`

Mettre login en plus va faire en sorte que si un client refuse le mécanisme `plain`, on pourra aller sur le mécanisme `login`

![Capture d'écran](../images/p114_1.jpg)

Petit oubli de ma part : n'oubliez pas de mettre ceci dans notre main.cf de postfix :

![Capture d'écran](../images/p114_2.jpg)

Pour voir si le changement a été effectué, faites cette commande :

```bash
(echo "EHLO localhost"; sleep 2; echo "QUIT") | nc localhost 25
```

Vous devez avoir `250-AUTH PLAIN LOGIN` qui s'affiche :

![Capture d'écran](../images/p114_3.jpg)

Pour tester si l'authentification marche, nous allons passer par telnet et ouvrir une session telnet.

Connectez-vous avec le compte de Verstappen avec cette commande :

![Capture d'écran](../images/p115_1.jpg)

![Capture d'écran](../images/p115_2.jpg)

Si on est connecté on peut faire un mail :

![Capture d'écran](../images/p115_3.jpg)

![Capture d'écran](../images/p116_1.jpg)

## Chiffrement TLS (STARTTLS / IMAPS)

Le chiffrement va permettre de ne pas afficher en clair sur le réseau et de chiffrer donc les échanges. En effet nous devons activer le TLS : pour cela, nous allons aller dans le fichier `/etc/postfix/main.cf` et changer un paramètre par rapport au TLS : le paramètre `smtpd_tls_auth_only` permet d'activer le cryptage TLS.

![Capture d'écran](../images/p116_2.jpg)

![Capture d'écran](../images/p117_1.jpg)

![Capture d'écran](../images/p117_2.jpg)

![Capture d'écran](../images/p118_1.jpg)

```text
EHLO mymail.tech
AUTH PLAIN <chaine mdp base64>
MAIL FROM:<max.verstappen@mymail.tech>
RCPT TO:<max.verstappen@mymail.tech>
DATA
Subject : Test 587
Bonjour Max !
.
QUIT
```

![Capture d'écran](../images/p119_1.jpg)

```bash
sudo tail -n 20 /var/log/mail.log
```

![Capture d'écran](../images/p119_2.jpg)

```bash
sudo doveadm search -u max.verstappen@mymail.tech mailbox INBOX ALL
```

![Capture d'écran](../images/p119_3.jpg)

```bash
sudo doveadm fetch -u max.verstappen@mymail.tech "hdr.subject text" mailbox INBOX ALL
```

![Capture d'écran](../images/p120_1.jpg)

![Capture d'écran](../images/p120_2.jpg)

Filtez seulement les packets de protocole SMTP (587)

![Capture d'écran](../images/p121_1.jpg)

Cliquez sur n'importe quel paquet TCP v1.3 et ouvrez l'onglet Transport Layer Security. Cela prouve que les identifiants des utilisateurs **sont cryptées avec** TLS.

![Capture d'écran](../images/p121_2.jpg)

Pour voir que le contenu des mails est aussi crypté, nous allons faire un CTRL + F sur Wireshark pour vérifier si l'un des paquets contient un mot du mail que nous avons envoyé pour le test.

J'ai envoyé ce mail pour tester cela :

![Capture d'écran](../images/p122_1.jpg)

![Capture d'écran](../images/p123_1.jpg)

La barre de recherche est **rouge, signifiant que aucune occurrence de notre sujet de mail n'a été trouvé, prouvant que les mails ont bien été crypté par le protocole TLS**

---

[← 06-dovecot](06-dovecot.md) | [08-client-thunderbird →](08-client-thunderbird.md)
