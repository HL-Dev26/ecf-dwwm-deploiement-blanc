# MICRO API (readonly)

- Version : 1.3.17
- Auteur : Marcel Dubizou, Katniss Everdeen, Ludovic Humery


# Liste des fonctionabilités

Affiche du texte : affichage de chaine de caractère

## Stack Technique

* **Frontend : Json
* **Backend : PHP:8.4 et apache 2.4

## Environnement d'exécution

- PHP : version 8.4-apache
- Système d’exploitation : Windows, macOS ou Linux
- Port réseau : accès au port 80
- Navigateur web : récent

## Installation & Démarrage

### Option 1 : Via Docker 

Ce projet est entièrement conteneurisé. Assurez-vous d'avoir Docker installé sur votre machine.

1. Clonez ce dépot : `git clone https://github.com/HL-Dev26/ecf-dwwm-deploiement-blanc.git`
2. Se placer à la racine du projet et lancer votre terminal
3. Créer l'image du contener :  
        docker build -t nom_de_votre_image .
4. Pour lancer le container :
        docker run -p 80:80 --name nom_de_votre_container nom_de_votre_image

- L'application sera accessible à l'adresse suivante : `http://localhost:[80]`

### Option 2 : Installation manuelle

1. A la racine du projet dans le terminal lancer `cd src` pour étre dans le bon répertoire
2. Toujours dans le terminal taper `php -S localhost:80`
3. L'application sera accessible à l'adresse suivante : `http://localhost:[80]`

## Erreurs d'installation et/ou d'exécution possibles

- Erreur de port possible avec le port 80

- Si un fichier n'existe pas, Erreur 500
- Si Aucune donnée n'est rentrée , Erreur 404