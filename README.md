# \# Serveur de messagerie Linux intégré à Active Directory

# 

# Tutoriel pas à pas : monter un serveur de messagerie complet sous Ubuntu (Postfix + Dovecot) dont les comptes utilisateurs viennent d'un annuaire Active Directory hébergé sur Windows Server 2022, le tout dans trois machines virtuelles VirtualBox. Les mails sont lus et envoyés avec Thunderbird.

# 

# Le projet a été réalisé dans le cadre d'un cours d'administration système Linux.

# 

# \## Architecture

# 

# ```mermaid

# flowchart LR

# &#x20;   C\["client1<br/>Ubuntu<br/>192.168.1.20<br/>Thunderbird"] -- "SMTP 587 / IMAP 143, 993" --> S\["serveur1<br/>Ubuntu<br/>192.168.1.10<br/>Postfix + Dovecot"]

# &#x20;   S -- "LDAP 389" --> D\["DC01<br/>Windows Server 2022<br/>192.168.1.30<br/>AD DS + DNS"]

# &#x20;   C -- "DNS" --> D

# ```

# 

# | Machine | Système | Rôle | Adresse IP | RAM |

# | :--- | :--- | :--- | :--- | :--- |

# | DC01 | Windows Server 2022 (Desktop Experience) | Contrôleur de domaine, DNS, annuaire AD | 192.168.1.30 | 3 Go |

# | serveur1 | Ubuntu 22.04 | Serveur de messagerie (Postfix, Dovecot) | 192.168.1.10 | 2 Go |

# | client1 | Ubuntu 22.04 | Client de test (Thunderbird) | 192.168.1.20 | 2 Go |

# 

# \* \*\*Domaine :\*\* `mymail.tech`

# \* \*\*Réseau interne VirtualBox :\*\* `lan1` (les serveurs Linux gardent aussi une carte NAT)

# \* \*\*Comptes de test :\*\* `max.verstappen@mymail.tech` et `charles.leclerc@mymail.tech`, rangés dans l'unité d'organisation `ComptesMail`

# \* \*\*Compte de service LDAP :\*\* `svc-ldap`

# 

# \## Ports utilisés

# 

# | Protocole | Port TLS explicite (STARTTLS) | Port TLS implicite |

# | :--- | :--- | :--- |

# | SMTP | 25 (entre serveurs), 587 (envoi par un client) | 465 |

# | POP3 | 110 | 995 |

# | IMAP | 143 | 993 |

# 

# \## Prérequis

# 

# \* VirtualBox

# \* ISO de Windows Server 2022 et d'Ubuntu 22.04

# \* Un PC avec 8 Go de RAM (le labo a été fait avec cette quantité, en n'allumant pas les trois machines en même temps)

# \* 50 Go de disque pour la VM Windows Server

# 

# \## Parcours

# 

# | Étape | Contenu |

# | :--- | :--- |

# | 1. Théorie | SMTP, POP3, IMAP, ports, TLS implicite et explicite |

# | 2. Windows Server | Installation de la VM, nom, IP fixe, fuseau horaire |

# | 3. Active Directory | Rôle AD DS, promotion en contrôleur de domaine, utilisateurs |

# | 4. DNS et LDAP | Vérifications côté Ubuntu, enregistrements A et MX, OU, compte de service, `ldapsearch` |

# | 5. Postfix | Installation, table LDAP, compte `vmail`, boîtes virtuelles |

# | 6. Dovecot | Maildir, authentification LDAP, LMTP, liaison avec Postfix |

# | 7. SASL et TLS | Envoi authentifié, chiffrement, vérification avec Wireshark |

# | 8. Thunderbird | Test DNS, configuration du client, envoi et réception |

# | Sources | Documentation et références utilisées |

# 

# \## Identifiants

# 

# Les mots de passe du labo ont été remplacés par des marqueurs du type `<MOT\\\_DE\\\_PASSE\\\_ADMIN>`. Choisissez les vôtres. Ce montage est un labo pédagogique en réseau interne : ne le reproduisez pas tel quel en production.

# 

# \## Licence

# 

# MIT



