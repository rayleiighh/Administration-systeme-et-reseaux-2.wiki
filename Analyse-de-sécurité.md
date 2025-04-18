# Analyse de sécurité - Groupe Mohamed Khasan & Rayane

## 0. Schéma réseau

---

## 1. Identifier les biens à protéger

### Biens physiques

- VPS hébergé chez OVH (accès distant uniquement, infrastructure mutualisée)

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
- Incident physique (ex : incendie, comme celui de Strasbourg en 2021)
- Accès root non sécurisé
- Accès physique au datacenter (théoriquement protégé par OVH)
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