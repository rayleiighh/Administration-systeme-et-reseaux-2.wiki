# TP6 : Sécurisation du service web public

Noms des auteurs :  Rayane, Mohamed, Khassan  
Date de réalisation : 26/03/2025  

# 2. Sécurisation serveur

Nous avons appliqué plusieurs mesures de sécurisation sur notre serveur :  
- Mise à jour de toutes les dépendances et logiciels pour appliquer les derniers patchs de sécurité.  
- Suppression des services et packages inutiles.  
- Contrôle des ports ouverts avec `netstat`, `nmap` et `docker ps` (seul le port 80 et 443 sont accessibles).  
- Installation de Certbot pour gérer les certificats SSL avec Let's Encrypt.  

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Nous avons créé deux réseaux Docker : `dmz_net` (web) et `db_net` (DB).  
- Le conteneur `php` est connecté aux deux réseaux, mais `nginx` et `mariadb` sont isolés sur leur propre sous-réseau.  
- Validation : ping entre `php` et `mariadb`, et absence de connectivité directe entre `nginx` et `mariadb`.  

## 3.2. Configuration d'un utilisateur non privilégié

- Nous avons créé un utilisateur `wt-user` avec un accès restreint :  
  ```sql
  CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
  GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
  ```
- L'utilisateur ne peut exécuter que des requêtes `SELECT`.  
- Validation : test des privilèges en tentant des requêtes `INSERT` ou `DELETE`, qui sont refusées.  

## 3.3. Backup de la DB

- Ajout d'un volume Docker pour persister les données MariaDB.  
- Test du dump de la base avec :  
  ```bash
  docker exec mariadb mariadb-dump --all-databases -u root -p"mypass" > backup.sql
  ```
- Automatisation possible via un `cron job`.  

## 3.4. Logs de la DB

- Accès aux logs via :  
  ```bash
  docker logs mariadb | tail -n 20
  ```

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

- Certificat généré et testé sur le site.

> **Problème :** Le navigateur affiche un avertissement car le certificat n'est pas signé par une autorité reconnue.

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost `www`

- Modification de la configuration pour inclure HTTPS avec Let's Encrypt.  
- Validation par accès en `https://www.m1-7.ephec-ti.be` et test du certificat SSL.  

## 4.2. Obtention d'un certificat Let's Encrypt pour le site `www`

- Obtention et installation d'un certificat SSL avec Certbot :  
  ```bash
  docker exec -it web certbot --nginx -d www.m1-7.ephec-ti.be
  ```
- Validation : examen des logs Let's Encrypt et vérification du certificat.  
- Correction du Virtual Host `blog.m1-7.ephec-ti.be`, qui redirigeait initialement vers `www`.  

## 4.3. Obtention manuelle d'un certificat pour le domaine

- Obtention d'un certificat wildcard `*.m1-7.ephec-ti.be` avec le challenge DNS.  
- Validation : test du certificat wildcard et du bon fonctionnement sur `www` et `blog`.  


