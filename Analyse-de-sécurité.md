# Analyse de sécurité - 2TM1-7 

## 0. Schéma réseau
![image](https://github.com/user-attachments/assets/9ce0c2df-39dc-4723-a0ad-9981409284c2)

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

- Panne matérielle (disque, RAM, etc.)
- Incident physique (ex : incendie)
- Accès root non sécurisé
- Accès physique au datacenter (NORMALEMENT protégé par OVH)
- Configuration SSH faible

### 2.2. Base de données

- Port exposé accidentellement via Docker
- Pas d'authentification forte (utilisation de `root` par défaut)
- Variables sensibles stockées en clair dans le `docker-compose` ou `.env`
- Volumes persistants non chiffrés

### 2.3. Mailbox

- Vol de mails si volumes accessibles
- Boîtes non protégées par des mots de passe forts
- Aucune MFA sur les comptes utilisateurs
- Risque de spam ou de phishing reçu par les utilisateurs

### 2.4. Service Mail (docker-mailserver)

- Mauvais alignement DNS (SPF, DKIM, DMARC)
- TLS mal configuré (pas de STARTTLS ou certificat autosigné rejeté)
- Absence de filtre antispam (SpamAssassin mal configuré)
- Serveur potentiellement open relay (avant validation stricte)

### 2.5. DNS interne

- Zone transférable sans restriction (AXFR ouvert)
- DNSSEC non activé (pas de validation des signatures)
- Possibilité de tunneling DNS
- Risque de spoofing/cache poisoning

### 2.6. Web (serveur interne)

- Failles applicatives (pas d'authentification, pas de filtrage IP)
- Pas de TLS ou certificat autosigné non valide
- Aucun WAF ou outil de filtrage
- Logs insuffisants ou non monitorés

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
| DNSSEC absent         | Élevée      | Moyen  | Élevé  | Pas activé (limites bind config par défaut) |
| Tunneling DNS         | Faible      | Moyen  | Faible | Port 53 surveillé uniquement en usage local |
| Spoofing DNS          | Moyenne     | Moyen  | Moyen  | BIND à jour + config minimaliste contrôlée  |

### 3.6 Web

| Menace                 | Probabilité | Impact | Risque | Contre-mesure                            |
| ---------------------- | ----------- | ------ | ------ | ---------------------------------------- |
| Accès admin non filtré | Moyenne     | Élevé  | Élevé  | Auth basique + whitelisting IP possible  |
| Certificats autosignés | Faible      | Moyen  | Faible | Let’s Encrypt utilisé, certifs valides   |
| Failles PHP            | Moyenne     | Élevé  | Élevé  | Isolation via conteneur dédié + logs     |
| Manque de supervision  | Élevée      | Moyen  | Élevé  | Ajout prévu de Netdata ou fail2ban nginx |

---

