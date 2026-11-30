# Validation client et DNS avec test complet : Thunderbird, enregistrement DNS

Premièrement, nous allons tester notre DNS : car en conditions réelles, un compte utilisateur ne connaît ni l'adresse IP du serveur, ni les ports. Il a besoin donc du **DNS** pour pouvoir d'abord trouver le serveur avec un client mail, qui sera **Thunderbird**. Il permettra d'automatiser l'envoi et la réception de nos mails.

Donc d'abord :

- Vérifiez dans votre domaine DNS, dans le DNS Manager dans Windows Server que vos rôles A et MX sont bien installés.
- Si vous voulez autorisez et bloquer certaines adresses ip , je vous conseille de vous documenter sur les enregistrements TXT.

![Capture d'écran](../images/p124_1.jpg)

Nous allons utiliser la commande **dig**. pour voir si nos enregistrements DNS fonctionnent ou pas.

![Capture d'écran](../images/p124_2.jpg)

Avec sa, la partie DNS est validée. On peut passer a la configuration de Thunderbird. Pour cela, nous allons passer sur notre linux client.

Installons Thunderbird, avec une commande apt install. Thunderbird est installé par défaut sur Ubuntu. Faites la commande tout de même : cela va pas réinstaller Thunderbird si vous l'avez déjà.

```bash
sudo apt update && sudo apt install -y thunderbird
```

Après sa, faisons un test bug pour vérifier que le DNS est fonctionnel.

```bash
dig @192.168.1.30 +short A serveur1.mymail.tech
ping serveur1.mymail.tech
```

![Capture d'écran](../images/p125_1.jpg)

![Capture d'écran](../images/p125_2.jpg)

Faites les commandes :

```bash
sudo resolvectl dns enp0s8 192.168.1.30
sudo resolvectl domain enp0s8 mymail.tech
```

et puis, refaites la commande `resolvectl status` pour voir les configurations de nos cartes réseaux : vous remarquerez que enp0s8 possède maintenant les configurations adaptées.

![Capture d'écran](../images/p125_3.jpg)

![Capture d'écran](../images/p125_4.jpg)

Cliquez sur le bouton tout en bas à gauche, et mettez dans la barre de recherche "Thunderbird"

![Capture d'écran](../images/p126_1.jpg)

![Capture d'écran](../images/p126_2.jpg)

![Capture d'écran](../images/p127_1.jpg)

Entrez les données correctement dans les champs correspondants :

![Capture d'écran](../images/p127_2.jpg)

Petit oublie de ma part : Thunderbird va vous mettre que l'email n'est pas trouvable : le pare-feu du serveur linux écoute pas sur les ports qu'on a besoin, il faut faire la commande sur serveur1 :

```bash
sudo ufw allow 25,143,587,993/tcp
```

![Capture d'écran](../images/p128_1.jpg)

Voici le avant et l'après pour le client linux par rapport à l'ouverture des ports nécessaires :

![Capture d'écran](../images/p128_2.jpg)

Cliquez sur **Advanced config**:

![Capture d'écran](../images/p129_1.jpg)

Cliquez maintenant sur **Confirm Security Exception.**

![Capture d'écran](../images/p129_2.jpg)

Maintenant, allez sur l'onglet indiquant max.verstappen@mymail.tech, tout en haut et puis sélectionnez **Inbox**

![Capture d'écran](../images/p130_1.jpg)

Nous avons tous les mails que nous avions envoyé depuis le début de notre projet !

Testons si l'envoi de mail fonctionne correctement.

Cliquez sur + New Message, mettez dans To max.verstappen@mymail.tech et ajoutez dans le sujet et dans le texte ce que vous voulez.

![Capture d'écran](../images/p131_1.jpg)

![Capture d'écran](../images/p131_2.jpg)

![Capture d'écran](../images/p132_1.jpg)

![Capture d'écran](../images/p132_2.jpg)

![Capture d'écran](../images/p133_1.jpg)

![Capture d'écran](../images/p133_2.jpg)

Cliquez sur + New Message, mettez dans To `charles.leclerc@mymail.tech` et mettez dans le sujet et dans le texte ce que vous voulez.

![Capture d'écran](../images/p134_1.jpg)

![Capture d'écran](../images/p134_2.jpg)

![Capture d'écran](../images/p135_1.jpg)

![Capture d'écran](../images/p135_2.jpg)

![Capture d'écran](../images/p136_1.jpg)

![Capture d'écran](../images/p136_2.jpg)

![Capture d'écran](../images/p137_1.jpg)

---

[← 07-sasl-et-tls](07-sasl-et-tls.md) | [Sources →](SOURCES.md)
