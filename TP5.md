# TP5 : Configuration du service web public

## Mise en place de l'environnement de travail

Dans le cadre de ce TP, nous avons configuré un service web public en utilisant un serveur **VPS**. Voici l'organisation de notre infrastructure :
- **VPS1** : Utilisé pour le service **DNS**.
- **VPS2** : Héberge le service **Web** avec **Nginx**, **PHP-FPM**, et **MariaDB**.

Nous avons organisé nos fichiers de configuration comme suit :
- **Sur GitHub** : Nous avons un repository contenant les fichiers **Dockerfile**, **docker-compose.yml**, et les configurations pour **Nginx**.
- **Sur le VPS Web** : Nous avons structuré notre projet avec un dossier `/web/` contenant :
  - Un dossier `config/` avec le fichier `nginx.conf` et les fichiers HTML.
  - Un dossier `www/` qui contient les fichiers du site web (statiques et dynamiques).

---

## 1. Configuration de base d'un serveur web

Nous avons mis en place un serveur **Nginx** pour héberger un site web statique.

### Configuration de base

Nous avons utilisé **Docker** pour lancer un conteneur **Nginx** avec la configuration suivante :

**Fichier `nginx.conf` :**
```nginx
http {
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status ' "$request" $body_bytes_sent"';
    access_log /dev/stdout log_per_virtualhost;

    server {
        listen 80;
        server_name www.m1-7.ephec-ti.be;
        index index.html;
        root /var/www/html/www;
    }

    server {
        listen 80;
        server_name blog.m1-7.ephec-ti.be;
        index index.html;
        root /var/www/html/blog;
    }
}
```

### Virtual Hosting

Nous avons configuré **deux virtual hosts** :
1. **[www.m1-7.ephec-ti.be](http://www.m1-7.ephec-ti.be/)** pour le site principal.
2. **blog.m1-7.ephec-ti.be** pour un blog hébergé sur le même serveur.

### Configuration des logs

Nous avons défini un format de logs personnalisés qui affiche le **Virtual Host concerné** dans les logs d'accès.

**Validation :**
- Nous avons testé la disponibilité des sites avec `curl` et **dig**.
- Nos tests ont confirmé que chaque site est accessible avec le bon contenu.

---

## 2. Site Web Dynamique

### Mise en place de la base de données

Nous avons installé et lancé un conteneur **MariaDB** avec la configuration suivante :
```sh
docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass --rm -d mariadb
```
Nous avons ensuite créé une base de données **WoodyToys** et inséré quelques données de test.

### Connexion de PHP à MariaDB

Nous avons ajouté un second conteneur pour **PHP-FPM**, configuré pour exécuter les scripts PHP.

**Fichier `products.php` :**
```php
<?php
$dbname = 'woodytoys';
$dbuser = 'root';
$dbpass = 'mypass';
$dbhost = 'mariadbtest';
$connect = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);

if (!$connect) {
    die("Échec de la connexion : " . mysqli_connect_error());
}

$result = mysqli_query($connect, "SELECT * FROM products");
while ($row = mysqli_fetch_array($result)) {
    echo "Produit : " . $row[1] . " - Prix : " . $row[2] . "<br>";
}
?>
```

Nous avons testé le bon fonctionnement avec `curl` et en accédant directement à `products.php` depuis un navigateur.

### Déploiement avec Docker Compose

Pour simplifier le déploiement, nous avons utilisé **Docker Compose** avec le fichier suivant :

```yaml
version: "3.8"
services:
  web:
    build: .
    container_name: web
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./config/www:/var/www/html
    depends_on:
      - php
    networks:
      - webnet

  php:
    image: php:8.3-fpm
    container_name: php
    restart: unless-stopped
    volumes:
      - ./config/www:/var/www/html
    networks:
      - webnet

  mariadb:
    image: mariadb
    container_name: mariadbtest
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: mypass
    networks:
      - webnet

networks:
  webnet:
    driver: bridge
```

### Validation du déploiement

Nous avons testé :
- **L'accessibilité des pages** (statique et dynamique).
- **La connexion entre PHP et MariaDB** (en s'assurant que la base de données est bien accessible depuis PHP).
- **L'affichage des produits** sur la page web dynamique.

---

## Conclusion

À la fin de ce TP, nous avons :
- Mis en place un serveur **Nginx** avec **Virtual Hosting**.
- Configuré un **site statique et dynamique**.
- Déployé **MariaDB** et connecté la base de données à PHP.
- Automatisé le déploiement avec **Docker Compose**.

