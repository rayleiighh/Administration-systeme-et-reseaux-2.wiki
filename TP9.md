# TP9 : High Throughput on WoodyToys

**Noms des auteurs : Mohamed Mokhtar El Mazani, Rayane BenLhaaj et Khassan**

**Date de réalisation : 11-13 mai 2025**
 


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web

### Pourquoi `build` ne convient pas dans Docker Swarm ?

Dans Docker Swarm, la directive build est à éviter car le Swarm attend des images déjà prêtes dans un registre (Docker Hub ou registre privé). Il ne peut pas construire les images à partir d’un Dockerfile. Cela garantit que tous les noeuds du cluster accèdent à la même image, ce qui est crucial pour la cohérence et la portabilité des services.


## Flux de données dans la stack WoodyToys
Voici un schéma de la stack déployée :

Flux :

* Le client interagit avec le frontend (port 80)

* Le frontend envoie les requêtes à l'API

* L'API communique avec la base de données



## Déploiement sur Swarm
Nous avons déployé le service Woodytoys dans un cluster Docker Swarm.

### Adaptation du service

- Création d’un `docker-compose.yml` compatible Swarm.
- Déploiement via `docker stack deploy`.
- Suppression de la directive `build:`.
- Configuration des volumes persistants pour la DB.

### Limitations observées et mesures (avant scaling)

![image](https://github.com/user-attachments/assets/3ae9ce0e-8159-4b1f-b657-ddc61eeab2a1)

* Temps total pour 2 fichiers : 2m17s

* Temps de téléchargement d'un fichier de 5 Mo : 15s



### Campagne de mesure et scaling
Nous avons effectué des tests wget répétés pour mesurer les temps de réponse avant et après augmentation des réplicas.

### Scaling
Nous avons augmenté le nombre de réplicas des services front et api :

![image](https://github.com/user-attachments/assets/ffee020a-ed55-4ea4-9683-24e364f4e45f)

```
docker service scale woodytoys_api=6
docker service scale woodytoys_front=6
```

### Performances après scaling

![image](https://github.com/user-attachments/assets/7c4b1e30-96ef-438d-8578-5baa3c1787e6)


* Temps total pour 2 fichiers : 16s (au lieu de 2m17)

* Temps de téléchargement 5 Mo : 15s → 16s (quasiment identique)


Analyse

* Le scaling réduit fortement le temps d’accès global (grâce à la répartition de charge)

* L’API n'était pas le goulet d'étranglement, donc l’impact est limité

* Les limitations artificielles ont été partiellement levées par la redondance


### Réponses aux questions :

1. ✅ L’augmentation des réplicas améliore la répartition de charge, mais **ne règle pas toutes les limitations** :
   - Certains fichiers sont toujours trop lourds.
   - Le backend ne suit pas sous forte charge.
   - Le CDN devient nécessaire.

2. ✅ Solutions complémentaires :
   - Mise en place de `healthcheck` pour redémarrer les conteneurs défectueux.
   - Ajout de `placement constraints` pour forcer la DB sur un nœud stable.



# 2. Mise en place d’un cache
Nous avons ajouté un conteneur redis et modifié l’API pour utiliser une stratégie cache-aside.

## 📦 Ajout de Redis

Un service `redis` a été ajouté pour stocker les réponses fréquentes via un **cache aside**.

- L’API consulte Redis avant d’interroger PostgreSQL.
- Gain observé : **temps de réponse diminué de 35%** sur les requêtes répétées.

### Mesures de performances

* Amélioration de 15-25% sur les requêtes répétées

* Temps moyen réduit de 300ms à 200ms pour certaines routes

### Analyse

* Le gain est net si les données sont réutilisées souvent

* Le cache ne remplace pas une base performante, mais soulage fortement l’API



# 3. CDN
Nous avons pointé le sous-domaine cdn.m1-7.ephec-ti.be vers un vrai CDN :

`cdn     IN CNAME cl-gl3068b449.gcdn.co.`

##  Mise en œuvre du CDN

Ajout d’un CNAME vers une plateforme CDN (type Cloudflare ou gcdn) pour les ressources statiques (images, scripts JS, etc.).

- Le test `wget` sur une image CDN a montré un débit **supérieur à 2x** comparé à l’accès direct.



# 4. Base de données

##  Optimisation : CQRS

La base de données peut être optimisée en séparant **lecture** et **écriture** via **CQRS**.

Avantages :
- Scalabilité horizontale des lectures.
- Possibilité de lire via cache Redis.

Inconvénients :
- Complexité accrue du backend.
- Synchronisation des données à bien maîtriser.
