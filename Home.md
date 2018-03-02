# Documentation de l'API du projet BDD 

## L'arborescence du projet

1. /api
1. /node_modules
1. /.env
1. /app.js
1. /config.js
1. /decollages.json
1. /package-lock.json
1. /package.json

Les deux fichiers **package-lock.json** et **package.json** correspondent aux dépendances du projet.
Nous avons convertit le fichier de la base de données en **xml** en format **json**, ce fichier est le **decollages.json**.
Le fichier **app.js** c'est le fichier qui contient notre serveur node avec express et le fichier **.env** contient toutes les variables d'environnement. Le fichier **config.js** est le fichier de configuration de nos deux bases de données en **MySQL et NoSQL**.

### /api
Ce dossier contient toutes nos routes et nos models de base de données.
1. /models : Contient notre model meteo pour la base de données NoSQL
1. /routes : Contient les routes pour gérer la météo sur les différents sites et les sites de vols :
* /sites : gère le CRUD des sites de vols
* /meteo : gère l'enregistrement de la météo des sites et vérifie si l'on peut voler 

# Le code du projet 
## app.js
Dans ce ficher, on retrouve notre serveur node avec express: 
* `app.use(bodyParser.json());`
* `app.use('/api', require('./api'));`

* `app.listen(process.env.PORT, function() {`
*   `console.log('Le serveur répond sur le port: '+ process.env.PORT);`
* `});`
Ceux sont les quelques lignes qui permettent de faire tourner le serveur en utilisant bodyParser qui permet de parser le json.

Dans notre fichier app.js on retrouve une route : **host/mysql/init**
`app.get('/mysql/init', function(req,res){/*script d'ajout des données*/}`
Cette route permet de remplir la base de données en récupérant les données du fichier json et en les ajoutants à notre base de données mysql.

## config.js
Dans ce fichier on retrouve la configuration des connections aux deux bdd en utilisant des variables d’environnement grâce à la dépendance **'dotenv'** et le fichier **.env**.