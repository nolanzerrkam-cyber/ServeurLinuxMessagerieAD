# Installation de Windows Server 2022

Je vais installer Windows Server 2022 via les eServices de l'ecampus, car nous avons besoin d'un Windows Server pour savoir héberger un annuaire Active Directory, qui sera réécrit en "AD"

L'AD, c'est un annuaire qui permet de stocker des données d'annuaires et les mets a disposition des utilisateurs. Ces données vont être souvent sous forme d'objets, qui peuvent être des comptes utilisateurs, des groupes, des ordinateurs, des imprimantes, et plus.

Nous allons donc stocker nos utilisateurs et leurs données (nom d'utilisateur, mot de passe, adresse email, etc...) dans notre AD. Utiliser l'AD est très utile, notamment pour une gestion centralisée des utilisateurs, groupes et ordinateurs, avec une ouverture de de session **unique**. Cela permet que si par exemple, un administrateur désactive un compte, l'accès au compte sera **bloqué** en même temps que le reste.

Pour cela, nous installons donc Windows Server sur Oracle VirtualBox. Je vais prendre la version Desktop, pour avoir une installation plus claire et plus efficace.

Pour créer cette Virtual Machine, nous allons cliquer sur le bouton "New" qui est l'icone en bleu tout en haut. Une fenêtre de configuration va s'ouvrir.

![FIGURE 5 : Création d'une Virtual Machine Windows Server 2022, via Oracle VirtualBox](../images/p006_1.jpg)

*FIGURE 5 : Création d'une Virtual Machine Windows Server 2022, via Oracle VirtualBox*

Nous allons donner comme nom à notre machine "Windows Server 2022" et bien mettre l'iso de Windows Server 2022. Nous allons décocher "Proceed with Unattended Installation" car nous voulons installer nous même notre serveur donc, il est bien plus préférable de décocher cette case.

![FIGURE 6 : Configuration de la Virtual Machine](../images/p006_2.jpg)

*FIGURE 6 : Configuration de la Virtual Machine*

Pour la RAM, j'ai décidé de mettre

- 2 Go pour le client et le serveur Ubuntu : car j'ai peu de mémoire dans mon ordinateur portable (8 Go) donc je dois économiser au plus cette mémoire.
- 3 Go pour le Windows Server pour avoir un peu de marge.

Je garde donc 3 Go pour Windows et VirtualBox ce qui devrait faire l'affaire. Attention que je vais éviter donc d'allumer les 3 machines virtuelles : ce serait impossible pour moi de réellement travailler dans ces conditions et donc je vais préférer utiliser client1 qu'en cas de tests.

Ce seront les seules configurations que nous allons faire pour le moment. Lançons Windows Server 2022.

Dés que l'on allume Windows Server 2022, nous avons cette fenêtre qui s'ouvre

![FIGURE 7 : Écran de début d'installation de Windows Server 2022](../images/p007_1.jpg)

*FIGURE 7 : Écran de début d'installation de Windows Server 2022*

![FIGURE 7bis : Figure 7 mais en plus grand](../images/p008_1.jpg)

*FIGURE 7bis : Figure 7 mais en plus grand*

Ceci est le "wizard" de Windows. Nous allons mettre

- Langue à Installer : Français (France)
- Format horaire et monétaire : Français (Belgique)
- Clavier ou méthode d'entrée : Français (Belgique)

![FIGURE 8 : Wizard complété avec les bonnes informations](../images/p009_1.jpg)

*FIGURE 8 : Wizard complété avec les bonnes informations*

C'est très important d'indiquer ces informations, car pour le fuseau horaire, si même nos machines virtuelles sont décalées de 5 minutes, donc signifiant que nos horloges ne sont pas synchronisées, cela va faire échouer notre projet de messagerie, car pour des raisons de sécurités, des "replay attacks" peuvent se produire. Le clavier ou méthode d'accès est tout aussi important : il ne faut pas que lorsqu'on écrit notre mot de passe pour la machine que cette dernière soit par exemple en QWERTY au lieu d'être en AZERTY Belge, car cela pourrait nous faire perdre beaucoup de temps à tout réinstaller !

Quand toutes les informations sont rentrées correctement, nous pouvons passer à la suite. On clique sur "Installer Maintenant".

Le wizard nous demandera une clé d'accès, que j'obtiens via le portail Azure. Après cela, nous allons avoir cette fenêtre :

![FIGURE 9 : Selection de la version graphique de Windows Server 2022](../images/p010_1.jpg)

*FIGURE 9 : Selection de la version graphique de Windows Server 2022*

Il faut impérativement donc choisir la verison expérience de bureau, ou Desktop experience en Anglais. Cela rendra les installations beaucoup plus simple. Bien sûr, il est possible de réaliser toutes les actions sur une version complétement en mode ligne de code, mais il est préférable pour éviter les erreurs de se mettre en version graphique.

Cochez la case pour accepter les termes du contrat :

![FIGURE 10 : Contrat à accepter pour continuer la configuration](../images/p011_1.jpg)

*FIGURE 10 : Contrat à accepter pour continuer la configuration*

Ensuite nous voulons prendre la version Personnalisé de l'installation de l'OS Windows Server.

![FIGURE 11 : Choix du type d'installation](../images/p012_1.jpg)

*FIGURE 11 : Choix du type d'installation*

Avec l'espace de 50 Go de stockage mis pendant la configuration, nous aurons donc qu'un seul espace de stockage disponible, qui sera celui-ci :

![FIGURE 12 : Espace de stockage](../images/p013_1.jpg)

*FIGURE 12 : Espace de stockage*

On clique sur suivant et maintenant l'installation démarre. Cela prend environ une demi-heure.

La machine va redémarrer quand l'installation est réussie et va afficher cette interface.

![FIGURE 13 : Setup du mot de passe pour Administrateur](../images/p014_1.jpg)

*FIGURE 13 : Setup du mot de passe pour Administrateur*

Nous allons mettre comme mot de passe `<MOT_DE_PASSE_ADMIN>`.

Après cela, on fait un Ctrl+Alt+Delete et nous avons accès à la page de authentification pour le compte Administrateur.

![FIGURE 14 : Page d'authentification Administrateur](../images/p015_1.jpg)

*FIGURE 14 : Page d'authentification Administrateur*

On remets donc `<MOT_DE_PASSE_ADMIN>` et notre Windows va enfin démarrer.

![FIGURE 15 : Écran d'accueil Windows Server 2022](../images/p016_1.jpg)

*FIGURE 15 : Écran d'accueil Windows Server 2022*

## Configuration du serveur avant d'héberger l'Active Directory

Avant de promouvoir notre serveur en Active Directory, il va falloir faire ces 4 choses :

### 1. Changer le nom du serveur en DC01

Il est important de mettre un nom plus adéquat à notre machine avant la promotion car celle-ci sera beaucoup plus difficile après la promotion du serveur en Active Directory.

De plus, nous allons utiliser le nom pour le DNS et pour l'AD pour savoir le retrouver dans le réseau, nous allons donc donner un nom simple à notre machine pour pouvoir s'y retrouver très facilement.

Donnons le nom à notre serveur de DC01. Nous donnions ces noms quand nous étions à Technofutur l'année dernière, donc je pars de la même base.

Allons dans **LE GESTIONNAIRE DE SERVEUR**, puis sur **SERVEUR LOCAL**.

![FIGURE 16 : Location dans le menu démarrez de Gestionnaire de serveurs](../images/p017_1.jpg)

*FIGURE 16 : Location dans le menu démarrez de Gestionnaire de serveurs*

![FIGURE 17 : Interface Serveur local dans Gestionnaire de serveurs](../images/p018_1.jpg)

*FIGURE 17 : Interface Serveur local dans Gestionnaire de serveurs*

![FIGURE 18 : Click sur le nom de la VM qui va ouvrir une fenêtre](../images/p019_1.jpg)

*FIGURE 18 : Click sur le nom de la VM qui va ouvrir une fenêtre*

Une fenêtre va s'ouvrir. Ce qui faut faire maintenant, c'est **cliquer sur le** button modifier. Juste à côté du bouton, cela explique que cela nous permet de renommer ce ordinateur, ce que nous voulons.

![FIGURE 19 : Interface propriétés système](../images/p020_1.jpg)

*FIGURE 19 : Interface propriétés système*

Une nouvelle fenêtre s'ouvre, et maintenant changeons le nom pour **DC01** (Contrôleur de domaine numéro 1), puis cliquons sur OK.

![FIGURE 20 : Changement du nom d'utilisateur en "DC01"](../images/p021_1.jpg)

*FIGURE 20 : Changement du nom d'utilisateur en "DC01"*

Il ne faut donc rien toucher d'autre attention. Juste changez le nom, et puis ne touchez plus rien. Cela sera a changer après une certaine progression dans l'installation de notre serveur.

Windows, pour confirmer la mise à jour du nom, va redémarrer Windows Server. Cliquez sur Ok.

![FIGURE 21 : Notification de redémarrage nécéssaire](../images/p022_1.jpg)

*FIGURE 21 : Notification de redémarrage nécéssaire*

![FIGURE 22 : Proposition de redémarrage du Windows Server 2022](../images/p023_1.jpg)

*FIGURE 22 : Proposition de redémarrage du Windows Server 2022*

Une fois la machine redémarré, on remet notre mot de passe et retournons dans GESTIONNAIRE DE SERVEURS => SERVEUR LOCAL et regardez si "nom de serveur" est bien changé.

![FIGURE 23 : Nouveau nom affiché dans l'interface](../images/p024_1.jpg)

*FIGURE 23 : Nouveau nom affiché dans l'interface*

Votre serveur a maintenant un nouveau nom ! Ce sera parfait pour la suite.

### 2. Attribuer une adresse IP fixe

Nous allons mettre l'adresse **192.168.1.30**, car notre serveur Ubuntu est en **192.168.1.10** et le client est en **192.168.1.20**. Comme sa, ils seront tous sur le même réseau.

Faites un clic droit sur l'icône représentant la connexion Ethernet en bas à droite de l'écran.

![FIGURE 24 : Click droit sur l'Ethernet](../images/p025_1.jpg)

*FIGURE 24 : Click droit sur l'Ethernet*

Cela va proposer deux options, soit "Résoudre les problèmes" ou alors **"Ouvrir les paramètres réseau et Internet.** Choisissez Ouvrir les paramètres réseau.

![FIGURE 25 : Ouverture des paramètres réseau et internet pour accèder aux cartes réseaux](../images/p026_1.jpg)

*FIGURE 25 : Ouverture des paramètres réseau et internet pour accèder aux cartes réseaux*

Une fenêtre Paramètre s'ouvre, et maintenant allez dans la rubrique **Paramètres** réseau avancés et cliquez sur Modifier les options d'adaptateur. C'est la que nous allons changer l'adresse IP de notre carte réseau.

![FIGURE 26 : Paramètres internet, clique sur Modifier les options d'adaptateur](../images/p027_1.jpg)

*FIGURE 26 : Paramètres internet, clique sur Modifier les options d'adaptateur*

Cela va ouvrir donc une fenêtre avec la totalité des cartes réseau utilisé pour notre machine. Pour le moment, nous avons que la carte Ethernet car nous avons pas créé de nouvelle carte.

![FIGURE 27 : Affichage des cartes réseaux disponibles sur la machine virtuelle](../images/p028_1.jpg)

*FIGURE 27 : Affichage des cartes réseaux disponibles sur la machine virtuelle*

Faites un clic droit et cliquez sur Propriétés.

![FIGURE 28 : Clique sur les propriétés de la carte réseau](../images/p029_1.jpg)

*FIGURE 28 : Clique sur les propriétés de la carte réseau*

Une liste de propriétés s'affiche, mais ce qui nous intéresse, c'est la propriété **"Protocole Internet Version 4"**. Faites un double clic sur la propriété en question.

Cliquez sur Utiliser l'adresse IP suivante, et mettez ces informations dans les champs :

- Adresse IP : 192.168.1.30
- Masque : 255.255.255.0
- Passerelle : rien toucher
- Serveur DNS préféré : 127.0.0.1

![FIGURE 29 : Interface de configuration IPV4](../images/p030_1.jpg)

*FIGURE 29 : Interface de configuration IPV4*

- Pour rappel

Une adresse IP, tel quelle soit, permet à notre ordinateur peu importe sa position à trouver les données ou le contenu qui sont situés pour permettre la récupération. Il existe deux version : la IPV4 et la IPV6. Ce qui change, c'est la quantité d'adresse ip qu'elles peuvent accueillir, et donc leurs nombre d'octets (4 pour IPV4 et logiquement 16 pour IPV6) Un masque de sous-réseau, c'est une série de 32 chiffres binaires (32 bits) qui va permettre de diviser une adresse ip en deux parties : la partie hôte et la partie adresse de réseau. Cela permet de déterminer donc quelle partie est le réseau et quelle partie est l'hôte. La passerelle par défaut va permettre de sortir nos données de notre réseau local. Elle va correspondre à l'adresse du routeur sur notre sous-réseau local. On en a pas besoin car nos machines sont dans le même réseau et que nous allons pas sortir de celui-ci. Finalement, Domain Name System plus connu sous l'acronyme "DNS", va permettre à nos utilisateurs de pouvoir se connecter à n'importe quel page web avec des noms de domaines, au lieu de adresses IP. En faite, il TRADUIT les nom de domaine adresse IP.

J'ai mis comme DNS 127.0.0.1 car c'est une adresse de bouclage, ce qui signifie qu'elle sera désigner pour mon propre ordinateur. Le trafic envoyé sur la machine ne la quittera jamais.

Une fois que toutes les infos ont été correctement mises, nous pouvons cliquer sur OK. Nous avons changé l'adresse IP physique de notre machine.

### 3. Vérifier le fuseau horaire et le mettre sur Bruxelles

Comme dit précédemment, le fuseau horaire est important pour bien synchroniser nos machines et donc éviter d'avoir des problèmes de sécurité.

Pour cela, allons dans **Gestionnaire de serveur, puis sur Serveur Local.**

Dans le cadre Propriétés, vérifier la propriété Fuseau horaire qu'elle soit bien sur **Bruxelles.**

Normalement, c'est mis déjà sur Bruxelles avec la configuration de Windows Server que nous avions fait au tout début. Mais si ce n'est pas le cas pour vous, cliquez sur votre fuseau horaire, et sur la nouvelle fenêtre, cliquez sur Changer de fuseau horaire, et puis cherchez pour ce fuseau horaire :

![FIGURE 30 : Changement de fuseau horaire](../images/p031_1.jpg)

*FIGURE 30 : Changement de fuseau horaire*

![FIGURE 31 : Sélection de fuseau horaire](../images/p032_1.jpg)

*FIGURE 31 : Sélection de fuseau horaire*

### 4. Mettre à jour si besoin

Vu que Microsoft nous conseille fortement d'avoir notre Windows Server mis à jour, nous allons vérifier si des mises à jours doivent être faites.

Pour cela, on clique sur le **bouton démarrer, puis dans paramètres, puis dans** mise à jour et sécurité et enfin sur Windows Update.

![FIGURE 32 : Clique sur le monu démarrer](../images/p033_1.jpg)

*FIGURE 32 : Clique sur le monu démarrer*

![FIGURE 33 : Clique sur Paramètres sur le menu démarrer](../images/p034_1.jpg)

*FIGURE 33 : Clique sur Paramètres sur le menu démarrer*

![FIGURE 34 : Interface de Windows Update](../images/p035_1.jpg)

*FIGURE 34 : Interface de Windows Update*

Cliquez sur **INSTALLER MAINTENANT** uniquement si vous avez des mises à jour disponibles.

Ou encore plus simple, cliquez sur le bouton **Démarrer** et si vous avez des mises à jour, un bouton **Mettre à jour et arrêter devrait apparaître. Cliquez dessus.**

![FIGURE 35 : Facon plus facile de faire les mises à jour](../images/p036_1.jpg)

*FIGURE 35 : Facon plus facile de faire les mises à jour*

---

[← 01-theorie-protocoles](01-theorie-protocoles.md) | [03-active-directory →](03-active-directory.md)
