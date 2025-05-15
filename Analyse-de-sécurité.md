# Analyse de sécurité - 2TM1-7 

Charge de travail : 

**Correction du schéma** :  El Mazani Mohamed Mokhtar 

**Correction de l'analyse** : Ben Lhaj Rayane et Aktamirov Khasan

Note après la correction de Madame Van den Schrieck : L'IA n'a plus été utilisée du tout pour l'entièreté du texte après la correction mais simplement pour quelques parties (Point 4 et 5) pour la mise en forme et la documentation a propos de certains principes. Nous avons corrigé le contenu mentionné par celle-ci sur tlca dans notre analyse par rapport au cours.

## 0. Schéma réseau
![image](https://github.com/user-attachments/assets/47e978ff-7866-465c-b00f-a0935ab39732)


Ce schéma montre un VPS qui utilise Docker pour héberger plusieurs services ( serveur DNS, mail, web, PHP et MariaDB ) . Chaque service tourne dans un conteneur séparé, ce qui permet une bonne isolation. Les conteneurs sont connectés à différents réseaux Docker : par exemple, le web et PHP sont dans un réseau DMZ, et MariaDB est isolée dans un réseau privé accessible uniquement par PHP. Le trafic venant d’Internet passe par un pare-feu, puis est redirigé vers le bon service via le Docker Engine. Cette organisation permet de sécuriser les services et assurer que les services peuvent communiquer entre eux quand c’est nécessaire.


---

## 1. Identifier les biens à protéger

### Biens physiques

- VPS hébergé chez OVH 

### Biens logiques

- Contenus de la base de données (non sensibles mais intègres)
- Mailbox des utilisateurs (`user1`, `user2`) – données personnelles
- Fichiers de configuration sensibles (certificats, mots de passe)

### Services critiques

- DNS interne (pour la résolution du domaine)
- Serveur Web (accès aux services web internes)
- Serveur mail (Postfix, Dovecot, DKIM, SpamAssassin)

---

## 2. Lister les vulnérabilités et menaces pesant sur ces biens

**Remarque :** Tous les services peuvent être exposés à des attaques par déni de service (DDoS), des erreurs de configuration ou des failles si les mises à jour ne sont pas régulières.

### 2.1. VPS (hébergé chez OVH)

Le VPS est le "socle" de tous les services. Il possède la sécurité physique d’OVH, mais est vulnérable à beaucoup de niveaux. Par exemple, une mauvaise configuration de SSH peut permettre un accès root si les clés publiques ne sont pas bien déployées. En plus, le manque de redondance de type matérielle expose les services à des coupures trop longues en cas de panne de disque ou de RAM. Il n'y a pas de réplication actuellement mise en place.

### 2.2. Base de données

La base de données `MariaDB` fonctionne dans un conteneur Docker isolé, mais il reste quelques mauvaises pratiques. Par exemple, le compte `root` est encore utilisé par défaut, donc ça augmente le risque d’escalade en cas de hack ou connexion pas autorisée. Le port 3306 n’est pas exposé vers l’extérieur, mais une mauvaise manipulation du fichier `docker-compose.yml` pourrait le rendre public par erreur donc il faut faire attention en manipulant le `docker-compose.yml`. Pour finir, les identifiants sont stockés dans un fichier `.env` non versionné, mais il n'est pas chiffré, il n'y a donc que les permissions UNIX qui empêchent son accès.

### 2.3. Mailbox

Les boîtes mail (user1@, user2@) sont hébergées au niveau local et sont accessibles via IMAP/SMTP. Même si STARTTLS est activé, les comptes sont protégés uniquement par mot de passe, sans second facteur d'authentification. Si un mot de passe faible fuit, un attaquant pourrait consulter l’intégralité des messages. Il n'y a pas non plus de filtrage d’adresse IP côté Dovecot, ce qui autorise des connexions depuis n’importe où.

### 2.4. Service Mail (docker-mailserver)

L’intégration depuis `docker-mailserver` facilite la configuration, mais a besoin d'une attention particulière. Des erreurs dans le fichier `mailserver.env` pourraient désactiver des protections critiques (ex : STARTTLS). Le serveur est configuré pour refuser la connexion sans authentification, mais des tests sont encore nécessaires pour valider qu’il n’est pas vu comme “open relay” depuis l’extérieur. En plus, la configuration DNS (SPF, DKIM, DMARC) est sensible ,une erreur dans les enregistrements peut faire en sorte qu'aucun des e-mail ne soit envoyé.

### 2.5. DNS 

Un serveur `BIND` est utilisé pour gérer les résolutions d'adresses. Or, si le transfert de zone (AXFR) n’est pas en mode restreint, un attaquant pourrait obtenir toute la configuration DNS. Pour l’instant, ce transfert est autorisé uniquement pour `127.0.0.1`. Par contre, `DNSSEC` n’est pas activé, ce qui rend le système vulnérable à des attaques de `cache poisoning`. Même si ce risque est faible dans un contexte comme le nôtre, il ne peut pas être ignoré.

### 2.6. Web

Le reverse proxy NGINX contrôle l’accès aux différents services, y compris l’interface `webmail`. Même si Let’s Encrypt est utilisé pour sécuriser les connexions HTTPS, certaines pages n'ont aucune authentification (ex: l’interface d’administration n’est protégée que par un simple fichier `.htpasswd`). En plus, aucun pare-feu "applicatif"(WAF) n’est déployé, ce qui rend le système sensible à d’éventuelles failles dans le code PHP ou dans la configuration NGINX elle-même.

---

## 3. Évaluer les risques

### 3.0 Risques généraux

- **Attaque DDoS** : Probabilité faible, mais impact modéré si ça dure. On n’a que 3 services, donc l’exposition est limitée, mais sans protection, ça reste vulnérable.
- **Logiciels non mis à jour** : Risque élevé à cause de failles connues. Les images Docker (docker-mailserver, nginx, mariadb) ne se mettent pas toujours à jour automatiquement. Sans veille, elles peuvent facilement être exploitées.

### 3.1 VPS

| Menace                      | Probabilité | Impact | Risque | Contre-mesure                                           |
| --------------------------- | ----------- | ------ | ------ | ------------------------------------------------------- |
| Panne matérielle            | Moyenne     | Élevé  | Élevé  | Sauvegardes automatiques hors site (rsync/cron)         |
| Accès physique non autorisé | Faible      | Élevé  | Moyen  | Sécurité physique assurée par OVH                       |
| Défaillance réseau          | Moyenne     | Élevé  | Élevé  | Monitoring avec alertes + redémarrage automatique       |
| Mauvaise config SSH         | Moyenne     | Élevé  | Élevé  | Port SSH non standard, clés uniquement, Fail2Ban activé |

### 3.2 Base de données (MariaDB)

| Menace                        | Probabilité | Impact | Risque | Contre-mesure                                    |
| ----------------------------- | ----------- | ------ | ------ | ------------------------------------------------ |
| Port 3306 exposé              | Moyenne     | Élevé  | Élevé  |  Port non publié, accès seulement en interne |
| Utilisation du root           | Élevée      | Élevé  | Élevé  | Création d’un compte avec droits restreints|
| Identifiants stockés | Moyenne     | Élevé  | Élevé  | Fichier `.env` protégé par permissions UNIX         |
| Volumes non chiffrés          | Moyenne     | Moyen  | Moyen  | Ajout futur du chiffrement des volumes Docker    |

### 3.3 Mailbox

| Menace                 | Probabilité | Impact | Risque | Contre-mesure                          |
| ---------------------- | ----------- | ------ | ------ | -------------------------------------- |
| Mots de passe faibles  | Élevée      | Élevé  | Élevé  | Politique de mot de passe renforcée    |
| Accès IMAP non chiffré | Faible      | Élevé  | Moyen  | STARTTLS obligatoire activé            |
| Spam / phishing        | Moyenne     | Moyen  | Moyen  | SpamAssassin activé, en test via GTUBE |

### 3.4 Service mail

| Menace                        | Probabilité | Impact | Risque | Contre-mesure                                           |
| ----------------------------- | ----------- | ------ | ------ | ------------------------------------------------------- |
| Open Relay (SMTP)             | Moyenne     | Élevé  | Élevé  | Auth SMTP obligatoire, pas de relay externe autorisé    |
| SPF/DKIM/DMARC mal configurés | Élevée      | Élevé  | Élevé  | Testés via mail-tester et mxtoolbox, validés            |
| TLS désactivé                 | Moyenne     | Élevé  | Élevé  | Forçage de TLS dans Dovecot/Postfix                     |
| Mauvais filtrage antispam     | Moyenne     | Moyen  | Moyen  | SpamAssassin fonctionnel, scores visibles dans en-têtes |

### 3.5 DNS

| Menace                | Probabilité | Impact | Risque | Contre-mesure                               |
| --------------------- | ----------- | ------ | ------ | ------------------------------------------- |
| AXFR sans restriction | Moyenne     | Moyen  | Moyen  | Autorisé uniquement depuis localhost        |
| DNSSEC absent         | Élevée      | Moyen  | Élevé  | les réponses DNS sont surveillées via dig + dnssec pour éviter les incohérences |
| Tunneling DNS         | Faible      | Moyen  | Faible | Aucun accès sortant direct autorisé depuis le conteneur DNS + l'usage de ufw sur le VPS bloque le trafic DNS en sortie |
| Spoofing DNS          | Moyenne     | Moyen  | Moyen  | BIND à jour + config minimaliste contrôlée  |

### 3.6 Web

| Menace                 | Probabilité | Impact | Risque | Contre-mesure                            |
| ---------------------- | ----------- | ------ | ------ | ---------------------------------------- |
| Accès admin non filtré | Moyenne     | Élevé  | Élevé  | Auth basique + whitelisting IP possible  |
| Certificats autosignés | Faible      | Moyen  | Faible | Let’s Encrypt utilisé, certifs valides   |
| Failles PHP            | Moyenne     | Élevé  | Élevé  | Isolation via conteneur dédié + logs     |
| Manque de supervision  | Élevée      | Moyen  | Élevé  | Ajout prévu de Netdata ou fail2ban nginx |

---
## 4. Les Contre-mesures déployées : 
- **Le reverse-proxy** : Un reverse proxy NGINX est utilisé pour exposer les services Web (port 80/443) et l’interface webmail du conteneur `docker-mailserver`. Il redirige les requêtes qui entrent vers les bons conteneurs par des `réseaux Docker (DMZ)`. La configuration est présente ici [web/nginx](https://github.com/rayleiighh/Administration-systeme-et-reseaux-2/blob/main/web/nginx/nginx..conf).
- Le **chiffrement des communications** : Tous les flux Web (HTTP/HTTPS) sont sécurisés par TLS avec Let’s Encrypt (certificats valides et renouvelables automatiquement). Côté mail, STARTTLS est activé pour sécuriser les connexions SMTP et IMAP (configuration `docker-mailserver` dans `mailserver.env` qui n'est pas importé sur github car c'est un `.env`).
- **Validation des envois mail : DKIM / SPF / DMARC** : Ces trois outils d’authentification ont été configurés dans les DNS et validés via des sites de mail-testing comme `dkimvalidator.com` et `MXToolbox`, pour éviter tout risque de spam ou de rejet par les serveurs distants.
- Le **filtrage antispam** : `SpamAssassin` est activé dans `docker-mailserver`. Nous l'avons testé avec un mail GTUBE envoyé à l’utilisateur local, qui déclenchait le filtrage (score antispam visible dans les en-têtes du mail).
- La **protection contre les intrusions** : Le pare-feu Fail2ban est actif sur le VPS. Il surveille les journaux SSH (auth.log) et les logs SMTP via des règles personnalisées. Par exemple, plusieurs essais de connexion invalide déclenchent un bannissement temporaire.
- La **politique de mots de passe** : Tous les comptes utilisateurs sont créés avec des mots de passe forts. Nous avons appliqué une expiration des mots de passe via `passwd -e`, qui force l’utilisateur à le changer au premier login.
- Le **renforcement SSH** : L'accès SSH au VPS se fait par un port non standard (ex. 49499) pour assurer une sécurité en plus, avec authentification par clé publique. Le login par mot de passe est désactivé dans `sshd_config` pour être sur qu'une clé est nécessaire ce qui va limiter le risque d’attaque par force brute.

## 5. Risques résiduels et plan de gestion d’incident
### 5.1 Objectifs de restauration
**RPO (Recovery Point Objective)** : 24 heures — Cette valeur a été choisie car les services de Woodytoys ne génèrent pas de données critiques en temps réel. Une sauvegarde quotidienne suffit à garantir que les éventuelles pertes de données (emails ou entrées en base) soient acceptables, sans impact majeur pour les utilisateurs internes.
**RTO (Recovery Time Objective)** : 48 heures — Comme le service n'est pas à haute disponibilité (pas de clients externes actifs), un redémarrage sous 48h est suffisant. Ce délai permet aussi de prendre le temps d’identifier la cause de l’incident et d’assurer une restauration propre.

### 5.2 Détection des incidents
- La **journalisation centralisée** : tous les logs des services (nginx, postfix, dovecot, docker) sont accessibles par SSH dans /var/log ou dans les conteneurs. Ca permet un suivi précis des activités et des tentatives d’accès.
- La **surveillance avancée** : possibilité d’activer `auditd` ou d’intégrer un outil de monitoring comme `Netdata` pour une détection en temps réel. `Auditd` n’est pas forcément utile sur tous les services (ex. DNS ou PHP) par contre.

**Auditd** : outil qui permet de surveiller les appels système et les modifications critiques (ex : accès aux fichiers sensibles, exécution de commandes suspectes). Nous avons étudié sa documentation, mais ne l'avons pas encore déployé par manque de temps. Nous espérons avoir le temps de pouvoir nous y plonger.

**Netdata** : outil de supervision en temps réel, facile à intégrer sur un VPS. Il offre des tableaux de bord sur la charge système, les connexions réseau et les processus. Ce type de solution est vraiment utile pour détecter un comportement bizarre/suspect (ex : pic de trafic, CPU anormalement élevé etc.).

### 5.3 Réaction en cas d’incident
L'**isolation** : arrêt du ou des conteneurs impactés pour éviter une propagation ou une aggravation de l’incident (commande `docker stop` ou `docker-compose down`).

L'**analyse post-mortem** : Consultation des logs `/var/log/` et des logs de conteneurs (`docker logs`) pour trouver la cause. On peut aussi faire une capture réseau avec `tcpdump` pour vérifier une attaque en cours. Pour finir on peut également vérifier les fichiers de configuration, image Docker, historique GitHub en cas de connexion suspect.

La **redeploiement** : réutilisation des fichiers `docker-compose.yml` et `.env` sauvegardés pour relancer le service avec les bonnes configurations, après suppression ou audit de l’ancien conteneur.

### 5.4 Processus de récupération
- Les **sauvegardes** : les volumes Docker qui ont les données critiques (base de données, mails, configurations nginx/postfix) sont archivés chaque jour sous forme de fichiers `.tar.gz`. Ces sauvegardes sont actuellement stockées sur le VPS lui-même, mais cette solution n'est pas optimale. En cas de panne disque ou problème système, elles seraient perdues. On peut par contre faire une sauvegarde distante avec `rsync` vers un serveur externe ou cloud qui pourrait être une bonne idée d'amélioration.
- Le **redéploiement** : avec les fichiers de configuration et les sauvegardes, un redéploiement complet peut être effectué `en moins de 10-15 minutes` grâce à `docker-compose`, une fois que l’hôte est réinstallé.

## 6. Amélioration continue
- Les **mises à jour régulières** : pull mensuel des images Docker et scan de vulnérabilités.
- L'**evolution du proxy inverse** : intégration future d’un reverse proxy enrichi (contrôle de chemin, authentification avancée, etc.).
- Le **CI/CD sécurisé** : automatisation des rebuilds via GitHub Actions pour garantir l’intégrité des images.
- La **supervision centralisée** : déploiement envisagé de Netdata ou Prometheus avec AlertManager pour une surveillance unifiée.








