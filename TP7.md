# TP7 : Sécurisation du service mail

Noms des auteurs : Mohamed Mokhtar El Mazani, Khasan Aktamirov, Rayane Ben Lhaj  
Date de réalisation : 06/04/2025

# Introduction

Dans ce TP, notre objectif était de rendre notre serveur mail fonctionnel et sécurisé, en mettant en place les mécanismes de base comme SPF, DKIM, DMARC, ainsi que les protocoles TLS et les filtres anti-spam.

Nous avons rencontré plusieurs difficultés, notamment lors de la configuration de DKIM (droits sur les fichiers, erreurs de signature), ce qui nous a permis de mieux comprendre l'importance de chaque élément de la chaîne de confiance dans un service mail.

# Environnement de travail et organisation

- DNS : sur un conteneur Docker `dns` basé sur `bind9`  
- Mailserver : conteneur Docker `mailserver` via Docker Compose avec `docker-mailserver`  
- Le tout est déployé sur un VPS Debian 12

# 1.  Mise en place du service mail

## Etapes principales :

- Configuration de `docker-compose.yml` :

```yaml
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    hostname: mail.m1-7.ephec-ti.be
    domainname: m1-7.ephec-ti.be
    env_file: mailserver.env
    ports:
      - "25:25"
      - "143:143"
      - "465:465"
      - "587:587"
      - "993:993"
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    restart: always
```

- Fichier `mailserver.env` :

```
ENABLE_SPAMASSASSIN=1
SPAMASSASSIN_SPAM_TO_INBOX=1
MOVE_SPAM_TO_JUNK=1
SA_TAG=2.0
SA_TAG2=6.31
SA_KILL=10.0
```

- Utilisation du script `setup.sh` fourni par docker-mailserver pour ajouter les utilisateurs.

## Tests de validation :

- Envoi/réception de mails avec Thunderbird
- Analyse via `mail.log` pour traquer erreurs DKIM, TLS, etc.
- Utilisation de MXToolbox et DKIM Validator

## Résultat MXToolbox (initial) :

Quelques erreurs sur SPF, DKIM, DMARC. Tous résolus à la fin du TP.

### Réponses aux questions

1. Les utilisateurs sont gérés via `postfix` et créés avec la commande `setup.sh` de docker-mailserver
2. Format de mailbox : `Maildir`

# 2. Sécurisation du service mail

![image](https://github.com/user-attachments/assets/fd31457a-8f6c-4d9d-8034-93002f84daab)

## 2.1. Analyse du chiffrement TLS

- Ports ouverts pour le chiffrement :
  - 465 (SMTPS) : TLS implicite
  - 587 (Submission) : STARTTLS explicite
  - 993 (IMAPS) : TLS implicite
  - 143 (IMAP) : STARTTLS

- Capture Wireshark :
  - Envoi via 587 avec STARTTLS (démarrage en clair puis négociation TLS)
  - Réception via 993 (TLS direct)

### Bonus
- Configuration automatique de certificats TLS via Let’s Encrypt (monté dans le conteneur)

## 2.2. Authentification du domaine

### 2.2.1. Alignement MX-PTR-A

- MXToolbox validé : tous les enregistrements sont correctement alignés
- Exemple dans `/etc/bind/zone/m1-7.zone` :

```txt
@ IN MX 10 mail.m1-7.ephec-ti.be.
mail IN A 54.36.182.211
```

### 2.2.2. SPF

- Ajout dans le fichier DNS :
```txt
@ IN TXT "v=spf1 mx -all"
```

- Test d’envoi vers Gmail : SPF = pass

### 2.2.3. DKIM

- Génération via : `opendkim-genkey`
- Déploiement :
  - `mail.private` et `mail.txt` copiés dans `./docker-data/dms/config/opendkim/keys/...`
  - Ajout dans zone DNS :

```txt
mail._domainkey IN TXT (
"v=DKIM1; h=sha256; k=rsa; "
"p=MIIBIjANBgkqhki...IDAQAB")
```

- DKIM Validator : `result = pass`

### 2.2.4. DMARC

- Ajout dans DNS :
```txt
_dmarc IN TXT "v=DMARC1; p=quarantine; rua=mailto:admin@m1-7.ephec-ti.be"
```

- MXToolbox : validé
- Score SpamAssassin (test GTUBE) : `999.799`
- Amélioration : on pourrait affiner les seuils dans `mailserver.env`

## 2.3. Filtrage du spam

- Activation :
```env
ENABLE_SPAMASSASSIN=1
SPAMASSASSIN_SPAM_TO_INBOX=1
MOVE_SPAM_TO_JUNK=1
```

- Test OK avec :
  - Mail valide : pas de spam
  - Mail avec contenu GTUBE : marqué `X-Spam-Flag: YES` + score > 999

### Bonus

#### Chiffrement de bout en bout (OpenPGP)

Thunderbird a été configuré avec une clé OpenPGP associée à `user1@m1-7.ephec-ti.be`.

- Clé ID : `0x2D811B2EF30C5642`
- Expiration : 09/04/2028
- Chiffrement et signature disponibles dans Thunderbird

![image](https://github.com/user-attachments/assets/6ca99090-663d-49d6-a2ca-1285df7ed022)


# 3. Serveur mail secondaire (bonus)

Non réalisé pour ce TP.

---


