# TP-BILAN : WordPress et Zabbix avec Docker

## Présentation

Ce projet consiste à installer **WordPress** (un site web) et **Zabbix** (un outil de supervision) à l'aide de **Docker**, sur une VM Debian hébergée sur Proxmox.

Un script installe Docker et Docker Compose, puis un fichier `docker-compose.yml` décrit les deux applications et leurs bases de données. Le projet est ensuite envoyé sur GitHub, et les deux outils sont accessibles depuis un navigateur.

## Sommaire

1. Script d'installation de Docker
2. Fichier docker-compose.yml
3. Envoi du projet sur GitHub
4. Résultat

## 1. Script d'installation de Docker

Dans un premier temps, on crée un script appelé `install_docker.sh` pour installer Docker et Docker Compose. Il utilise le script officiel de Docker : c'est donc le paquet du site officiel, dans sa dernière version, qui est installé. Il affiche ensuite les versions installées.

![Contenu du script install_docker.sh](images/01-script-install-docker.png)

Il ne faut pas oublier de le rendre exécutable.

![Rendre le script exécutable](images/02-chmod-script.png)

À la suite de l'installation, on retrouve bien les versions de Docker et de Docker Compose souhaitées.

![Versions de Docker et Docker Compose](images/03-versions-docker.png)

## 2. Fichier docker-compose.yml

Le fichier décrit les services. WordPress a sa base de données MariaDB, avec un volume pour conserver les données. Le service WordPress est relié à sa base et utilise le port 8080.

![docker-compose.yml, partie WordPress](images/04-compose-wordpress.png)

Zabbix fonctionne de la même façon : une base MySQL, le serveur Zabbix et l'interface web, accessible sur le port 8081.

![docker-compose.yml, partie Zabbix](images/05-compose-zabbix.png)

Cette commande vérifie le fichier : elle doit renvoyer la configuration et non une erreur.

![Vérification du fichier yml](images/06-compose-config.png)

Enfin pour que les images choisie soient prisent en compte, il faut aller les récupérer avec la commande suivante (-d permet de les démarrer)

<img width="172" height="15" alt="image" src="https://github.com/user-attachments/assets/f58ef2af-f58e-43b4-8848-e568f3fea991" />

Si l'on souhaite vérifier la configuration, on peut utiliser docker ps

<img width="1282" height="207" alt="image" src="https://github.com/user-attachments/assets/2c6f468a-72d6-4e5a-8b7e-929206d26b1b" />

## 3. Envoi du projet sur GitHub

### 3.1 Création du dépôt local

On commence par créer le dépôt local avec `git init`, puis `git add .` ajoute tous les fichiers du dossier. `git commit` enregistre cette version avec un message, et `git branch -M main` nomme la branche principale « main ».

![git init](images/07-git-init.png)
![git add et git commit](images/08-git-add-commit.png)
![git branch](images/09-git-branch.png)

### 3.2 Clé SSH

On génère ensuite une clé SSH, que l'on lie au GitHub. `ssh-keygen` crée la paire de clés, et `cat` sur le fichier `.pub` affiche la clé publique, qui est à copier dans les paramètres SSH de GitHub.

![Génération de la clé SSH](images/10-ssh-keygen.png)
![Affichage de la clé publique](images/11-cle-publique.png)

### 3.3 Envoi du projet

`git remote add origin` relie le dépôt local au dépôt GitHub, et `git push -u origin main` envoie le projet sur la branche « main » en la liant à la branche distante.

![Ajout du dépôt distant](images/12-git-remote-add.png)
![git push](images/13-git-push.png)
![Résultat de l'envoi](images/14-resultat-push.png)

## 4. Résultat

Désormais, les deux outils sont accessibles depuis une page web : WordPress d'abord, puis Zabbix.

<img width="1312" height="1066" alt="image" src="https://github.com/user-attachments/assets/de2f9847-ab96-46e2-b666-1153a256cea1" />

<img width="987" height="680" alt="image" src="https://github.com/user-attachments/assets/8e825800-afd1-45a7-a3f0-b24e79be6ec5" />

