# NoSQL Manipulation

- **Catégorie** : Injection - NoSQL Injection
- **Difficulté** : 4
- **Tags** : NoSQL Injection, MongoDB, Mass Update, $ne Operator

## Méthodologie

1. Identification de la fonctionnalité vulnérable
   - Feature : Modification de commentaires
   - Action : Modifier un commentaire individuel

2. Interception de la requête de modification
   - Technique : Man-in-the-middle
   - Outils : Burp Suite
   - Requête normale : Modification d'un commentaire spécifique par ID

3. Injection NoSQL avec opérateur $ne
   - Technique : MongoDB Query Operator Injection
   - Payload :
   ```json
   {
     "id": {
       "$ne": -1
     },
     "message": "azeazeaaeeaze",
     "author": "bender@juice-sh.op"
   }
   ```
   - Signification de `"$ne": -1` : "Sélectionne tous les éléments n'ayant PAS -1 comme id"
   - Résultat : **TOUS les commentaires sont modifiés**

## Vulnérabilité

- **Type** : NoSQL Injection - Mass Assignment via Operator Injection
- **Composant affecté** : Backend - Endpoint de modification de commentaires (MongoDB)
- **Sévérité** : Critique
- **Cause** : 
  - Acceptation d'objets JSON complexes sans validation
  - Pas de filtrage des opérateurs MongoDB ($ne, $gt, $regex, etc.)
  - Absence de validation du type de l'ID (devrait être simple, pas un objet)

## Risques

- Modification massive de tous les commentaires en une seule requête
- Défacement du site
- Pollution de la base de données
- Usurpation d'identité (changement d'auteur)
- Perte d'intégrité des données
- Impact métier : Perte de données, réputation endommagée, chaos dans l'application

## Actions

- **Correction** : 
  - **URGENT** : Valider que l'ID est un type primitif (string/number), pas un objet
  - Blacklister ou whitelister les champs acceptés
  - Bloquer les opérateurs MongoDB dans les inputs ($ne, $gt, $lt, etc.)
  - Utiliser des bibliothèques de sanitisation (mongo-sanitize)
  - Vérifier l'ownership (l'utilisateur peut-il modifier CE commentaire?)
  
- **Prévention** : 
  - Ne jamais passer directement les objets client à MongoDB
  - Valider et typer strictement les inputs
  - Utiliser des DTOs avec propriétés explicites
  - Implémenter une autorisation granulaire (un user = ses commentaires)
  - Logger toutes les modifications de masse
  - Monitoring des updates affectant >N documents
  - Tests de sécurité NoSQL réguliers
  - Utiliser un ORM comme mongoose avec validation stricte

## Conclusion

- Compétences acquises : Exploitation de NoSQL Injection via opérateurs MongoDB ($ne) pour effectuer des modifications massives, démontrant l'importance de la validation des types et du filtrage des opérateurs.