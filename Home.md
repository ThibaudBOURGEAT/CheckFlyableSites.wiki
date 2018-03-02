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

## /api/models/meteo.js
Ce fichier créer notre model pour la meteo d'un site qui sera enregistrée dans notre **bdd NoSQL**.

## /api/routes/meteo/meteo.js
* Ici il y a plusieurs éléments très important.
* Dans un premier temps on y retrouve la fonction : `getWheatherData()`, cette fonction va permettre d'enregistrer toutes les météos pour chaque site.
* Dans cette fonction on appelle une autre fonction : `checkIsFlyable()`, qui va vérifier si le site de vole praticable. Cette donnée qui vérifie si le site est praticable est sauvegardée dans la météo du site.
* Il y a une route **/api/getFlyable/longitude_du_site/latitude_du_site** qui va récupérer les données météo les plus récentes du site de vole et dire si oui ou non le site est praticable.
* Pour automatiser la sauvegarde des données météo des sites de voles on utilise la fonction `setInterval(getWeatherData,timer, 'meteo'); `, cette fonction est propre à Node et elle nous permet dans le cas présent de lancer avec un intervalle de 2 heures la fonction `getWeatherData()` grâce au temps défini dans la variable `timer`.

## /api/routes/sites/sites.js
* Ici on retrouve le CRUD pour les sites de vole.
* La route **/api/sites/getSite/id_du_site** méthode **GET** renvoie le site qui correspond à l'**id**.
* La route **/api/sites/getAllSites** méthode **GET** renvoie tous les sites de vols.
* La route **/api/sites/createSite** méthode **POST** permet de créer d'ajouter un nouveau site de vol à la bdd. Le format de la requête post pour cette route doit être de cette forme là : `{
	"name": "test",
	"zipcode": 69390,
	"lat": 6,
	"lon": 9,
	"pratiques": {
               "pratique": [
                  {
                     "_value": "delta"
                  },
                  {
                     "_value": "parapente"
                  }
               ]
            },
            "orientations": {
               "orientation": [
                  {
                     "_value": "E"
                  }
               ]
            }
}`
* La route **/api/sites/deleteSite** méthode **DELETE** permet de supprimer le site spécifié.
* La route **/api/sites/updateSite** méthode **PUT** permet de mettre à jour les données d'un site spécifié. 

## Tout les index.js 
Les index.js sont les fichiers qui vont gérer les routes entre les fichiers de l'api grâce à la dépendance express.
