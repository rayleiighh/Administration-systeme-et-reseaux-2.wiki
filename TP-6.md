# TP6 : Sécurisation du service web public

Noms des auteurs : Rayane, Mohamed, Khassan  
Date de réalisation : 26/03/2025  

---

# 2. Sécurisation serveur

Nous avons mis en place plusieurs mesures de sécurisation pour notre serveur :  
- **Mise à jour régulière** des logiciels et des dépendances pour assurer la correction des failles de sécurité.
- **Suppression des services inutiles** pour réduire la surface d’attaque.
- **Restriction des ports ouverts** : seuls les ports **80 (HTTP)** et **443 (HTTPS)** sont exposés.
- **Utilisation d’images Docker officielles et stables** au lieu de `latest` pour éviter les risques liés aux mises à jour automatiques.
- **Isolation des services** :
  - `nginx` est accessible de l’extérieur uniquement sur les ports 80 et 443.
  - `php` et `mariadb` sont dans des sous-réseaux Docker (`dmz_net` et `db_net`) pour empêcher tout accès direct.
  
**Validation :**
- `docker ps` montre que seuls `nginx`, `php` et `mariadb` tournent.
- `netstat -nltpu` confirme que seuls les ports nécessaires sont à l'écoute.
- `docker network inspect dmz_net` et `docker network inspect db_net` montrent que les services sont bien isolés.

---

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

### **Modifications effectuées :**
- Mise en place de **deux réseaux Docker distincts** :
  - `dmz_net` pour `nginx` et `php`
  - `db_net` pour `php` et `mariadb`
- **Aucune connexion directe entre `nginx` et `mariadb`**.

### **Procédure de validation**
- **Test de connectivité** :
  - `docker exec -it php ping mariadb` doit fonctionner.
  - `docker exec -it web ping mariadb` doit échouer.

## 3.2. Configuration d'un utilisateur non privilégié

### **Modifications effectuées :**
- Création de l’utilisateur `wt-user` pour restreindre les permissions.
  ```sql
  CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
  GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
  ```
- Configuration de `MariaDB` pour empêcher les connexions depuis l’extérieur (`disable-skip-name-resolve=1`).

### **Validation :**
- `docker exec -it php mysql -u wt-user -pwt-pwd -h mariadb -e "SHOW DATABASES;"` doit fonctionner.
- `docker exec -it php mysql -u wt-user -pwt-pwd -h mariadb -e "DROP DATABASE woodytoys;"` doit échouer.

## 3.3. Backup de la DB

### **Procédure de backup :**
- `docker exec mariadb mariadb-dump --all-databases -uroot -p"mypass" > backup.sql`

### **Validation :**
- Vérifier que `backup.sql` est bien créé et contient les données exportées.

## 3.4. Logs de la DB
- `docker logs mariadb` permet d'afficher les logs d'accès et d'erreurs de MariaDB.

---

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### **4.1.1. Génération du certificat auto-signé avec OpenSSL**
```bash
sudo openssl req -nodes -newkey rsa:4096 -keyout nginx-selfsigned.key -out nginx-selfsigned.csr
sudo openssl x509 -signkey nginx-selfsigned.key -in nginx-selfsigned.csr -req -days 365 -out nginx-selfsigned.crt
```

### **4.1.2. Configuration de Nginx en HTTPS**
- Ajout des fichiers auto-signés dans la config Nginx :
  ```nginx
  ssl_certificate /etc/nginx/nginx-selfsigned.crt;
  ssl_certificate_key /etc/nginx/nginx-selfsigned.key;
  ```

## 4.2. Obtention d'un certificat Let's Encrypt

- Installation et obtention du certificat :
  ```bash
  docker exec -it web certbot --nginx -d www.m1-7.ephec-ti.be -d blog.m1-7.ephec-ti.be
  ```
- **Validation** :
  - `docker exec -it web ls -l /etc/letsencrypt/live/`
  - `certbot renew --dry-run` pour tester le renouvellement
  
## 4.3. Obtention manuelle d'un certificat pour le domaine (Wildcard)
- Obtention d'un certificat wildcard via challenge DNS :
  ```bash
  certbot certonly --manual --preferred-challenges=dns --email r.benlhaj@students.ephec.be --agree-tos -d *.m1-7.ephec-ti.be
  ```
- **Validation** : Ajout d’un record TXT `_acme-challenge.m1-7.ephec-ti.be` dans la zone DNS et test avec `dig TXT _acme-challenge.m1-7.ephec-ti.be`

---

**CONCLUSION :**
Nous avons réussi à **sécuriser notre infrastructure web** en appliquant les meilleures pratiques de **hardening, protection des données et chiffrement HTTPS**. Le site `www.m1-7.ephec-ti.be` ainsi que `blog.m1-7.ephec-ti.be` sont accessibles en HTTPS avec un certificat **Let's Encrypt valide**.


