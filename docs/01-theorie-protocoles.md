# Théorie : SMTP, POP3, IMAP et ports

## SMTP : Simple Mail Transfer Protocol

Ce protocole est utilisée pour l'envoi de mails. Il est utilisé par les clients de messagerie et les serveurs de messageries, pour échanger des mails entre ordinateurs.

![FIGURE 1 : DESCRIPTION DE SMTP ET COMMENT FONCTIONNE T-IL](../images/p001_1.jpg)

*FIGURE 1 : DESCRIPTION DE SMTP ET COMMENT FONCTIONNE T-IL*

Ce protocole permet d'accéder à une boîte de mail qui est sur serveur de messagerie.

=> Il permet notamment d'effectuer les opérations de suppression de message et de téléchargements. Grâce à cela, nous pouvons aller voir nos mails, même quand nous sommes pas connecté, et cela est grâce au fait donc que POP3 télécharge les mails, mais a prendre en compte que par défaut, ceux-ci sont supprimées après le téléchargement des mails.

Cela signifie que tout information supprimé comme par exemple certains mails récupérés sur un autre ordinateur par exemple, voir même les flags des mails ne seront pas transmis au nouvel ordinateur.

![FIGURE 2 : DESCRIPTION DE POP3 ET SON FONCTIONNEMENT](../images/p002_1.jpg)

*FIGURE 2 : DESCRIPTION DE POP3 ET SON FONCTIONNEMENT*

L'IMAP permet d'accéder et de gérer nos messages sur un serveur de messagerie. On peut manipuler les dossiers, les supprimer et de rechercher très rapidement les messages.

De plus, IMAP se charge aussi de gérer les flags qui sont des états attachés à un mail sur le serveur (lu, répondu, important, etc...), pour ainsi transmettre cette information sur le serveur pour tous les clients. Il y a aussi les attributs qui sont les informations sur le mail (l'expéditeur, objet, date, taille). Le but de l'IMAP avec ces attributs est d'obtenir ces informations sans télécharger tout le message.

Vous l'aurez compris, IMAP est une alternative du protocole POP3, il permettra de régler le problème de suppression de mails et de flags en gardant toutes les données sur le serveur.

Pour finir : L'IMAP permet d'avoir plusieurs clients connectés au même serveur de messagerie.

![FIGURE 3 : DESCRIPTION DE IMAP ET SON FONCTIONNEMENT](../images/p003_1.jpg)

*FIGURE 3 : DESCRIPTION DE IMAP ET SON FONCTIONNEMENT*

## Les ports des différents protocoles

Maintenant nous allons définir les ports des différents protocoles que nous allons utiliser pour ce projet de serveur de messagerie.

Il faut savoir que notre serveur possède plusieurs ports, mais que dés qu'un port est utilisé il ne sera pas utilisable par un autre service.

Avec le pare-feu (utilisé avec la commande UFW sur le linux Ubuntu) nous devons ouvrir ces ports sinon les protocoles seront pas utilisable.

Pour ouvrir les ports aux protocoles, on utilise la commande sur le terminal :

```bash
sudo ufw allow 22/tcp
```

D'ailleurs, pour voir si nos ports sont actuellement en écoute ou pas, nous utilisons cette commande :

```bash
ss -tuln
```

![FIGURE 4 : RÉSULTAT DE LA COMMANDE ss -tuln](../images/p004_1.jpg)

*FIGURE 4 : RÉSULTAT DE LA COMMANDE ss -tuln*

De plus, les clients de mails vont demander le serveur et le port. Et ce port est important car cela détermine si la connexion est chiffrée !

Par exemple sur les ports 993 (IMAP) et 995 (POP3) la connexion est chiffrée par TLS dès son ouverture : on parle de TLS implicite. Mais attention sur les ports 143 (IMAP) et 110 (POP3) la connexion démarre en clair, mais peut être chiffrée ensuite avec la commande STARTTLS. Il faut donc vérifier que le serveur impose TLS car lui seul ne signifie pas le chiffrement.

STARTTLS, c'est une commande permettant de chiffrer une connexion en texte claire en connexion chiffrée TLS. Ce sera avec la connexion du client au serveur que la connexion sera envoyée, et si le serveur accepte, la négociation TLS démarre et les échanges qui suivront seront chiffrés. Donc contrairement au TLS implicite, ou la connexion est cryptée dés la connexion, ici le STARTTLS et donc le TLS explicite si utilisés ensemble permettent de cryptée après réponse d'acceptation du serveur, la connexion.

Pour rappel, le TLS est un protocole de sécurisation des échanges par réseau informatique, qui donc peut être par Internet.

Vous pouvez reconnaître la présence via le lien URL de vos pages, si celles-ci commencent par https://, c'est que celles-ci sont munies du protocole TLS !

Voici donc les ports pour les différents protocoles que nous allons utilisé :

| Protocole | RFC | Port TLS explicite (STARTTLS) | Port TLS implicite |
|---|---|---|---|
| SMTP | 5321 | 25 entre les serveurs, 587 pour l'envoi par un client | 465 |
| POP3 | 1939 | 110 | 995 |
| IMAP | 9051 | 143 | 993 |

Les numéros RFC sont les références par lesquelles je me suis documenté sur chaque protocole.

Pour le projet, le préférable serait d'utiliser les protocoles sécurisé, car rien ne circulera dans l'air et donc même pas le début, ce qui est nettement plus sécurisant et intéressant.

---

[02-windows-server →](02-windows-server.md)
