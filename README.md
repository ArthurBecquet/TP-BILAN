# README

# TP-BILAN : WordPress et Zabbix avec Docker

## Présentation

Ce projet consiste à installer **WordPress** (un site web) et **Zabbix** (un outil de supervision) à l’aide de **Docker**, sur une VM Debian 

Un script installe Docker et Docker Compose, puis un fichier `docker-compose.yml` décrit les deux applications et leurs bases de données. Le projet est ensuite envoyé sur GitHub, les deux outils sont accessibles depuis un navigateur

## Sommaire

1. Script d’installation de Docker
2. Fichier docker-compose.yml
3. Envoi du projet sur GitHub
4. Résultat

## 1. Script d’installation de Docker

Dans un premier temps, on crée un script appelé `install_docker.sh`. Il utilise le script officiel de Docker : c’est donc le paquet du site officiel, dans sa dernière version, qui est installé. Il affiche ensuite les versions installées.

Contenu du script install_docker.sh

[Contenu du script install_docker.sh](https://github.com/user-attachments/assets/ac402a6b-1e38-468b-9193-c2a08e4c4802)

Contenu du script install_docker.sh

Il ne faut pas oublier de le rendre exécutable

[](https://github.com/user-attachments/assets/86f2909e-6db6-469a-8fc6-fe0b4efe2668)

À la suite de l’installation, on retrouve bien les versions de Docker et de Docker Compose souhaitées

[](https://github.com/user-attachments/assets/623ffd51-6ede-4d5a-97a8-28203fec993c)

## 2. Fichier docker-compose.yml

Le fichier décrit les services. WordPress a sa base de données MariaDB, avec un volume pour conserver les données. Le service WordPress est relié à sa base et utilise le port 8080.

docker-compose.yml, partie WordPress

[](https://github.com/user-attachments/assets/f68de21d-d288-46de-bdcf-30d4f4cb2a0c)

Zabbix fonctionne de la même façon : une base MySQL, le serveur Zabbix et l’interface web, accessible sur le port 8081.

[](https://github.com/user-attachments/assets/e96fe56b-f9e9-4909-b2d1-90f8919645a9)

Cette commande vérifie le fichier : elle doit renvoyer la configuration et non une erreur.

[](https://github.com/user-attachments/assets/cd27278d-cb54-40e6-b28d-11c9a1035f28)

## 3. Envoi du projet sur GitHub

### 3.1 Création du dépôt local

On commence par créer le dépôt local avec `git init`, puis `git add .` ajoute tous les fichiers du dossier. `git commit` enregistre cette version avec un message, et `git branch -M main` nomme la branche principale « main ».

[](https://github.com/user-attachments/assets/366b6c34-f48c-4892-a4b8-61522d28ff5c)

[](https://github.com/user-attachments/assets/08786ae0-d107-4b20-8ec1-55f0d716272d)

[](https://github.com/user-attachments/assets/e1ad8b89-d617-46b3-9089-67746a5e67b9)

### 3.2 Clé SSH

On génère ensuite une clé SSH, que l’on lie au GitHub. `ssh-keygen` crée la paire de clés, et `cat` sur le fichier `.pub` affiche la clé publique, qui est à copier dans les paramètres SSH de GitHub.

[](https://github.com/user-attachments/assets/5d037234-eae7-4b0c-a2d5-95c6176d0997)

[](https://github.com/user-attachments/assets/6edea933-afc7-4338-a4a2-f3eb594c398e)

### 3.3 Envoi du projet

`git remote add origin` relie le dépôt local au dépôt GitHub, et `git push -u origin main` envoie le projet sur la branche « main » en la liant à la branche distante.

[](https://github.com/user-attachments/assets/2f77c82c-36c2-436b-81c4-0bcbe7f8e5e6)

[](https://github.com/user-attachments/assets/ea95cc4f-4a7f-4d62-910b-1ada6d4b5116)

[](https://github.com/user-attachments/assets/f1c167dc-554d-4c71-ba28-5c1c19355735)

## 4. Résultat

Désormais, les deux outils sont accessibles depuis une page web : WordPress d’abord, puis Zabbix.

[WordPress](https://github.com/user-attachments/assets/c168e1ef-660f-46d8-97c0-a9465d646d59)

[Zabbix](https://github.com/user-attachments/assets/c3cfef4a-97bd-4eb4-9091-f032e5d7d145)