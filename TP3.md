# TP3 : Sécurisation des VPS

Noms des auteurs :  Mohamed Mokhtar, 
Rayane et Khassan

Date de réalisation : 20/02/25
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

- Mettre à jour le système d'exploitation :
    `sudo apt update && sudo apt -y upgrade`
- Modifier le port d'écoute SSH par défaut.  
    `sudo nano /etc/ssh/sshd_config` et puis Changer #Port 22 → Port 2222
- Créer un utilisateur avec des droits restreints
    `sudo adduser adminuser`
- Désactiver l'accès SSH de l'utilisateur ```root````

    `sudo nano /etc/ssh/sshd_config` et puis Modifier PermitRootLogin yes → PermitRootLogin no
- Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

    `sudo ufw enable` -> `sudo ufw allow <ssh port>/tcp` et finalement pour vérifier `sudo ufw status verbose`
- Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

    `sudo apt install fail2ban -y` 
    - Ensuite, il faut config le fichier `jail.conf`
        ```
        [sshd]
        enabled = true
        port = <ssh port>
        maxretry = 3
        bantime = 600 
        ```
    - Redémarrage de Fail2ban
        `sudo systemctl restart fail2ban`
    - Vérification du statut 
        `sudo fail2ban-client status sshd`


## 2. Mise en place de l'authentification SSH par clé
Indiquez si cette étape est mise en place, et documentez vos commandes.

1. Génération d’une clé SSH
    ``
    `ssh-keygen`
2. Ajout de la clé publique sur le VPS
    `ssh-copy-id -p <ssh port> adminuser@IP_VPS` ou bien `ssh -i C:\Users\Username\.ssh/KeyFileName user@IP_ADDRESS`
3. Désactivation de l’authentification par mot de passe
    Aller dur le fichier de config avec la commande : `sudo nano /etc/ssh/sshd_config`
    Modification de 
        `PasswordAuthentication no` et  `PubkeyAuthentication yes`
4. Redémarrage de ssh 
        `sudo systemctl restart ssh`




## 3.  Prise en main du VPS

* Installer nginx -> `docker pull nginx`
* Déployer le site -> `docker run -p 80:80 --name MonSite nginx`
* Se connecter avec l'ip sur un navigateur Indiquez sur quel VPS un site web a été déployé -> Mohamed VPS : `http://54.36.182.211/`