# TP2 

Noms des auteurs : Ben Lhaj Rayane, El Mazani Mohamed Mokhtar  
Date de réalisation : 13/02/2025  

## 1. Les volumes Docker  

Les volumes Docker permettent de stocker des données persistantes indépendamment du cycle de vie des containers.  

Les principales commandes utilisées sont :  

- `docker volume create nom_du_volume` pour créer un volume.  
- `docker volume ls` pour lister les volumes existants.  
- `docker run -v nom_du_volume:/chemin/dans/le/container image` pour monter un volume dans un container.  
- `docker volume inspect nom_du_volume` pour afficher des informations détaillées sur un volume.  
- `docker volume rm nom_du_volume` pour supprimer un volume.  

Il existe deux types de stockage pour les volumes : les **volumes Docker** et les **bind mounts**.  

Les volumes Docker sont gérés par Docker lui-même et stockés dans `/var/lib/docker/volumes`. Ils sont adaptés pour la persistance des données indépendamment de l’hôte et offrent de meilleures performances.  

Les bind mounts permettent de monter un répertoire spécifique de l’hôte dans un container. Ils sont utiles pour le développement mais peuvent poser des problèmes de sécurité et de portabilité.  

## 2. Les réseaux Docker  

### 2.1. Réseau par défaut  

Chaque container possède une interface réseau et une adresse IP assignée. Ces informations peuvent être obtenues avec `docker inspect nom_du_container` ou directement depuis le container avec `ip addr`. Si la commande `ip addr` n'est pas disponible, installez le package `iproute2`.  

Les containers appartenant au réseau `bridge` par défaut peuvent se joindre via `ping`, mais uniquement en utilisant leurs adresses IP. Par défaut, Docker ne permet pas la résolution de noms entre containers sur ce réseau.  

Les containers ont généralement accès à Internet si le mode `bridge` est activé et que la passerelle NAT de Docker est bien configurée. Cette connectivité peut être testée avec `ping 8.8.8.8`.  

L'utilisation du réseau `bridge` par défaut a des avantages, notamment sa simplicité et son activation automatique. Cependant, il présente aussi des limitations, notamment l'absence de résolution DNS entre containers et un manque de contrôle sur les règles de communication.  

### 2.2. Réseaux définis par l'utilisateur  

Créer un réseau utilisateur permet d'améliorer l’isolation et la communication entre les containers. Le réseau `my-net` a été créé avec `docker network create my-net`. Son existence a été vérifiée via `docker network ls` et ses propriétés inspectées avec `docker network inspect my-net`.  

Un container ajouté sur `my-net` peut contacter les autres containers appartenant au même réseau via leur nom. Ce type de réseau permet la résolution DNS automatique, contrairement au réseau `bridge` par défaut.  

Les réseaux définis par l'utilisateur offrent plus de flexibilité et de sécurité, notamment en permettant l’isolement des services et la configuration fine des règles d'accès. Cependant, ils nécessitent une configuration explicite et une gestion plus fine des dépendances entre services.  

## 3. Docker-compose  

L'utilisation de Docker Compose permet d’automatiser la création et l’orchestration de plusieurs containers en définissant les services, réseaux et volumes dans un fichier `docker-compose.yaml`.  

La commande `docker-compose up -d` a été utilisée pour démarrer l’infrastructure et `docker-compose down` pour la stopper et supprimer les objets créés.  

Lors de l’exécution, il a été observé que tous les objets (containers, réseaux, volumes) ont été préfixés par le nom du projet défini dans `docker-compose.yaml`. La vérification des adresses IP et de la communication entre containers a confirmé le bon fonctionnement de l’infrastructure.  

## 4. Exercices récapitulatifs  

### 4.1. Mise en application simple  

L’infrastructure demandée a été mise en place à l’aide de `docker-compose.yaml`.  

Pour valider son bon fonctionnement, les commandes suivantes ont été utilisées :  

- `docker volume ls` pour vérifier la création des volumes.  
- `docker network ls` et `docker network inspect` pour analyser les réseaux.  
- `docker ps` pour afficher les containers actifs.  
- `docker exec -it containerA ping containerB` pour tester la communication réseau.  

Les screenshots des résultats obtenus ont été pris pour illustrer la mise en place correcte de l’infrastructure.  

### 4.2. Exemple du cours théorique  

L’infrastructure définie dans le fichier `docker-compose.yaml` du cours utilise à la fois des volumes et des bind mounts.  

Les données sont partagées via un **bind mount** pour le serveur web (`./src:/app`) et un **volume Docker** pour MySQL (`db-data`). L’utilisation d’un bind mount permet aux fichiers du projet de rester accessibles et modifiables directement sur l’hôte, tandis que le volume assure la persistance des données de la base de données.  

Chaque container a une spécificité :
- `web` exécute un serveur Nginx et expose le port 3000.  
- `db` exécute MySQL avec un volume pour la persistance et une variable d’environnement pour définir le mot de passe root.  

L’infrastructure a été validée en exécutant `docker-compose up -d`, puis en testant :
- `docker volume inspect db-data` pour vérifier la persistance des données.  
- `docker exec -it app-web-exemple-db-1 mysql -u root -p` suivi de `SHOW DATABASES;` pour voir les bases créées.  
- `curl localhost:3000` pour s’assurer que le serveur web fonctionne.  

Les screenshots des résultats obtenus ont été pris pour justifier les observations.  

### 4.3. Exemple du tutoriel Docker  

Le tutoriel Docker Compose met en place une application Python avec Flask et une base de données Redis pour la mise en cache.  

Les observations ont mis en évidence que les containers sont définis dans un fichier `docker-compose.yaml` et que leurs services sont lancés avec `docker-compose up -d`. L’application Flask communique avec Redis via le réseau Docker, et les données en cache sont accessibles en exécutant des requêtes dans le shell du container.  

L’apprentissage principal de cet exercice réside dans la mise en place d’une architecture orientée microservices avec un cache Redis pour améliorer les performances d’une application web.  

L’exécution de `docker-compose down` a permis de supprimer proprement l’ensemble de l’infrastructure.  

---
