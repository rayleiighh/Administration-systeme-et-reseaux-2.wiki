
Noms des auteurs :  Ben Lhaj Rayane, El Mazani Mohamed Mokhtar

Date de réalisation : 06/02/2025


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

**Le Shell m'a répondu qu'il ne trouvait pas l'image 'hello-world' au niveau local et a 'installé' la dernière version de l'image 'hello-world' localement. L'image 'hello-world' existe pour tester que l'on ai bien installé et configuré docker apparemment.**

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? **cf937672c45f**
2. Quel est son nom ? **hello-world**
3. Quel est son état ? **Exited (0) il y a 5 minutes**
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  **focused_meninsky et elle vient de Docker Hub**
5. Quelle commande le container a-t-il exécuté? **/hello**
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? **Oui.**

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 

**Le nom du repository est le nom de l'image, il y a la version installée, ici c'est 'latest' donc la dernière. On peut également observer l'identifiant de l'image, quand l'image a été créée et sa taille '20.4kB'**

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique. 

**c'est la même**

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

**C'est docker rmi suivi du nom**

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 

**Cette option permet de garder l'entrée standard ouverte et t alloue un terminal pseudo-TTY (TTY) au conteneur qui permet d'avoir un terminal interactif**

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 

**bash**

3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
![image](https://github.com/user-attachments/assets/c0a59b61-4952-4238-85b5-debff4b447d6)


4. Avec quel utilisateur êtes-vous loggé? 
![image](https://github.com/user-attachments/assets/6778687b-9642-4f05-9bd4-d51022a4d579)


5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 
**Oui il y a accès**
![image](https://github.com/user-attachments/assets/454227bb-d57a-48f8-967c-00321c43b507)

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

![image](https://github.com/user-attachments/assets/fd520d09-1222-41f4-9998-7a17a5eeb270)

2.  Votre container a-t'il des **ports** ouverts?  
Aucun port n'est ouvert 
![image](https://github.com/user-attachments/assets/1f29cde7-e7a3-4924-9516-6910e5b352d4)



### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 

Nginx est a l'écoute sur le port 80, soit http.

![image](https://github.com/user-attachments/assets/90e37a41-21ac-4669-9284-b8999936443c)

Après avoir tapé la seconde commande, il y a eu l'apparition d'une ip : 

![image](https://github.com/user-attachments/assets/be68098f-b558-4754-942a-027f05c3fb1e)


## 3. Construire des images

### 3.1. Figer un container 

Pour figer un container, il faut utiliser la commande suivante :`docker container commit <nom-du-container> <nom-image>`

### 3.2. Créer une image sur base d'un Dockerfile

1. Créer un dossier avec la commande suivante :`mkdir mon-nginx-dockerfile`


2. À l'intérieur de ce dossier, créer le fichier `Dockerfile` avec la commande :`bash nano Dockerfile`

3. Ajouter le contenu suivant dans le fichier `Dockerfile` :

   ```dockerfile
   # Utilise l’image officielle nginx comme base
   FROM nginx:latest

   # Mise à jour des paquets
   RUN apt update
   RUN apt install -y nano net-tools

   # Copie de la page personnalisée dans le container
   COPY index.html /usr/share/nginx/html/index.html
   ```

4. Toujours dans le même dossier, créer le fichier `index.html` avec :`touch index.html`

   Ou bien directement avec : `nano index.html`

   Ensuite, ajouter le contenu *HTML* suivant dans le fichier :

   ```html
   <!DOCTYPE html>
   <html lang="fr">
   <head>
       <meta charset="UTF-8">
       <title>Page personnalisée avec Dockerfile</title>
   </head>
   <body>
       <h1>Mon serveur web généré avec un Dockerfile</h1>
   </body>
   </html>
   ```

5. Tout en restant dans le même répertoire que le `Dockerfile`, exécuter la commande suivante pour construire l'image : `docker build -t mon-nginx-dockerfile .`


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python