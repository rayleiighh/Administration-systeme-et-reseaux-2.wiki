# Voici nos Resource Records (RR) pour le TP4 :

`m1-7       IN NS    ns.m1-7.ephec-ti.be.`

`ns.m1-7    IN A     54.36.182.211`

# TP4 : Mise en place et sécurisation du DNS public

**Auteurs :** Rayane, Mohamed, Khassan  
**Date de réalisation :** 27/02/25  

## 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

### 1.1. Préparation

#### Mise en place de l'environnement de travail

**Organisation du VPS**  
Nous avons organisé notre VPS en créant un répertoire `tp4/` contenant les fichiers de configuration Bind ainsi que le Dockerfile et le fichier `docker-compose.yml`. La structure est la suivante :  
```
/home/user/tp4/
|-- configFile/
|   |-- named.conf
|   |-- m1-7.zone
|-- Dockerfile
|-- docker-compose.yml
```

**Repository GitHub et Wiki**  
Nous avons mis en place un repository GitHub contenant nos fichiers de configuration et une documentation sur le wiki expliquant les étapes d'installation et les tests réalisés.

**Méthode de configuration**  
Nous avons opté pour une gestion des configurations avec Docker afin d'assurer une portabilité et une uniformité de notre serveur DNS sur différents environnements.  

### 1.2. Mise en place du serveur autoritaire

#### 1.2.1 Premier test du container
Nous avons d'abord testé un container Bind vierge pour observer son comportement par défaut. Nous avons noté que la résolution de noms était déjà fonctionnelle en mode récursif, mais notre objectif était d'en faire un serveur autoritaire pour notre domaine.

#### 1.2.2. Configuration du mode autoritaire

- **Instructions appliquées :**
  - Activation du mode `authoritative-only`
  - Désactivation de la récursion (`recursion no;`)
  - Configuration des zones directes et inverses

- **Pourquoi interdire la récursion ?**
  - Pour éviter que notre serveur DNS soit utilisé comme un relai par des tiers, ce qui pourrait mener à des attaques de type amplification DNS.

- **Zone inverse :**  
  Nous n'avons pas configuré de zone inverse car notre sous-domaine n'a pas besoin d'une résolution inverse sur notre serveur DNS.

#### 1.2.3. Construction d'une image Docker

Nous avons créé un Dockerfile avec la configuration suivante :
```Dockerfile
FROM ubuntu/bind9
COPY configFile/named.conf /etc/bind/named.conf
COPY configFile/m1-7.zone /etc/bind/zone/m1-7.zone
RUN apt-get update
CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```
**Validation :** Nous avons testé l'image en vérifiant que Bind était bien démarré et que notre domaine résolvait correctement.

#### 1.3. Délégation de la zone

- **Records à transmettre :**
  - `NS` pointant vers `ns.m1-7.ephec-ti.be.`
  - `A` résolvant `ns.m1-7.ephec-ti.be.` vers notre VPS

- **Validation via dig :**
```sh
dig @8.8.8.8 www.m1-7.ephec-ti.be
```
Nous avons observé que la résolution fonctionnait bien après la délégation.

### 2. Sécurisation DNSSEC

#### 2.1. Génération des clés et signature de la zone

Nous avons ajouté les lignes suivantes à notre fichier `named.conf` :
```
inline-signing yes;
dnssec-policy default;
```
**Changements observés :**
- Un fichier `m1-7.zone.signed` a été généré avec des signatures DNSSEC.

#### 2.2. Validation du record DS
Nous avons généré un record DS et l'avons transmis à la zone parente.

#### 2.3. Test de validation
Nous avons utilisé des outils comme `dig +dnssec` et `dnssec-analyzer.verisignlabs.com` pour vérifier que notre signature était bien prise en compte.

---

# TP5 : Configuration du service web public

## 1. Configuration de base d'un serveur web

Nous avons déployé un serveur **nginx** avec **Virtual Hosting** pour différencier `www.m1-7.ephec-ti.be` et `blog.m1-7.ephec-ti.be`.

Notre `nginx.conf` :
```nginx
server {
    listen 80;
    server_name www.m1-7.ephec-ti.be;
    index index.html;
    root /var/www/html;
}

server {
    listen 80;
    server_name blog.m1-7.ephec-ti.be;
    index index.html;
    root /var/www/html/blog;
}
```

**Validation :**
Nous avons testé avec `curl` et `dig` et confirmé que les deux sites répondaient.

## 2. Site web dynamique

Nous avons ajouté **MariaDB** et **PHP-FPM** pour gérer un catalogue de produits.

**Dockerfile pour PHP-FPM :**
```Dockerfile
FROM php:8.3-fpm
RUN docker-php-ext-install mysqli
```

**Configuration du Virtual Host nginx avec PHP :**
```nginx
location ~* \.php$ {
    fastcgi_pass php:9000;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

**Validation :**
Nous avons testé avec `products.php` pour afficher les produits depuis la base de données.

## 3. Docker Compose

Nous avons utilisé **Docker Compose** pour gérer l'ensemble :
```yaml
services:
  web:
    build: .
    ports:
      - "80:80"
    depends_on:
      - php
  php:
    image: php:8.3-fpm
    volumes:
      - ./config/www:/var/www/html
  mariadb:
    image: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: mypass
```
**COMMENTAIRE** : L'erreur sur dnssec (site) est normale car nous n'avons pas accès a la zone parent 


