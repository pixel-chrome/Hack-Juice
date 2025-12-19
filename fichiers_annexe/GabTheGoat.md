- API Documentation Exposure = exposition publique de la documentation technique de l'API du site;
    exemple : ici dans l'url '/api-docs' on découvre via swagger les endpoints disponibles, les paramtères attendus, le format de données

- EndPoints = une url spécifique d'une API permettant d'accéder à une ressource ou d'effectuer une action;
    exemple : GET  /api/products  -> Récupérer la liste des produits

- API = Application Programming Interface = ensemble de règles qui permettent à 2 programmes de communiquer entre eux;
    exemple : [Votre App] --demande--> [API Météo] --cherche--> [Base de données]
            puis
              [Votre App] <--répond--- [API Météo] <--renvoie-- [Base de données]

- Swagger = outil de documentation d'API qui génère automatiquement une interface web interactive pour explorer et tester une API.
    exemple : `'visiter cet url'` = https://ctf.juice.cyber.epitest.eu/api-docs/#/Order/createCustomerOrder

- Magic bytes = validation du contenu réel du fichier
    exemple : `'en pseudo code'` = validation de l'extension du fichier -> lire le fichier et vérifier qu'il commence par '%PDF' par exemple
            (cette chaine de caratère correspond à l'entete d'un PDF)

- Désérialisation = Transformer des données texte/bytes en objets/code exécutable;
    exemple : "orderLinesData": [
    {"productId": 12, "quantity": 10, "price": 5.99},
    {"productId": 13, "quantity": 2, "price": 3.50}
    ] -> élément de base transformé en code exécutable mais pas malveillant mais si on le remplace par un code malveillant dans le but de faire crasher le site par exemple:
    "orderLinesData": "/((a+)+)b/.test('aaaaaaaaaaaaaaaaaaaaaaaaaaaaa')" alors le code est directement transformé en code 
    exécutable comme pour l'autre mais celui ci va faire crash le site

- eval() = fonction qui transforme du texte en code exécutable

- WAF = Web Application Firewall -> c'est un bouclier intélligent placé avant une application web qui analyse et filtre toutes les requetes HTTP/HTTPS
    exemple : c'est l'équivalent d'un videur de boite de nuit:
            Internet → WAF → Serveur Web → Application
                        ↑
                Filtre les attaques

- 