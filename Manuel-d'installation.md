# Manuel d'installation

- Récupération du projet : `git clone https://github.com/ematthewephec/ProjetIntegration.git`

## React
- Installation des packages :  `npm i`
- Build react :  `npm run build`
- Lancer le programme :  `npm run client`

## Node js 
- Installation des packages :  `npm i`
- Lancer le programme (normal) : `npm start`
- Lancer le programme (Nodemon) : `npm run watch`

## Création de la base de donnée

- Récupération de l'image MariaDB : `docker pull mariadb`
- Run le conteneur: `docker run --detach --name mariaDB --env MARIADB_USER=exampleUser --env MARIADB_PASSWORD=secret --env MARIADB_ROOT_PASSWORD=secret  mariadb:latest`
- Entré dans le conteneur : `docker exec -ti mariadb bash`
- Entré dans la console MariaDB : `mysql -u root -p [secret]`
- Créer la base base de donnée : `CREATE DATABASE checkpc;`
- Génération des tables à l'aide du script : `all.db`
