# NoSQL Dos

- **Catégorie** : Injection
- **Difficulté** : 4
- **Tags** : NoSQL Injection, DoS, MongoDB Sleep

## Méthodologie

1. Identification de l'endpoint vulnérable
   - Feature : Like sur un produit
   - URL : `PUT /rest/products/1/reviews`
   - Paramètre : Product ID dans l'URL

2. Interception avec Burp Suite
   - Outil : Burp Suite Proxy/Repeater
   - Action : Like un produit
   - Requête interceptée : GET/POST vers `/rest/products/1/reviews`

3. Analyse de la vulnérabilité
   - Type : NoSQL Injection permettant l'exécution de fonctions
   - Objectif : Provoquer un Denial of Service

4. Construction du payload
   - Fonction MongoDB : `sleep(100)`
   - Effet : Fait patienter le serveur pendant 100 secondes

5. Injection du payload via Burp
   - URL originale : `/rest/products/1/reviews`
   - Modification dans Burp : Remplacer `1` par `sleep(100)`
   - URL modifiée : `/rest/products/sleep(100)/reviews`
   - Action : Envoyer la requête modifiée

6. Résultat
   - Le serveur exécute `sleep(100)`
   - Délai de réponse : 100 milisecondes
   - Challenge validé : DoS réussi

## Vulnérabilité

- **Type** : NoSQL Injection - Denial of Service
- **Composant affecté** : Product Reviews API - ID Parameter
- **Sévérité** : Élevé
- **CWE** : CWE-943 (NoSQL Injection)
- **Cause** : 
  - Paramètre ID utilisé directement dans une requête NoSQL
  - Pas de validation du type de données (numérique attendu)
  - Exécution de fonctions JavaScript dans MongoDB
  - Pas de sanitization des inputs

## Risques

- **Denial of Service** (DoS) facilement exploitable
- Blocage des ressources serveur
- Indisponibilité du service pour les utilisateurs légitimes
- Épuisement des threads/connections
- Attaque amplifiable (multiples requêtes parallèles)
- Impact métier : Indisponibilité du site, perte de revenus, dégradation de service

## Actions

- **Correction** : 
  - **URGENT** : Valider strictement que l'ID est numérique
  - Utiliser un parser de type (parseInt, Number)
  - Rejeter toute entrée non-numérique avec erreur 400
  - Utiliser des requêtes paramétrées/préparées
  - Désactiver l'exécution de JavaScript dans MongoDB si possible
  
- **Prévention** : 
  - **Input validation stricte** : whitelist de caractères (0-9 uniquement)
  - Type checking côté serveur
  - Rate limiting sur les endpoints API
  - Timeout sur les requêtes database
  - Monitoring des temps de réponse anormaux
  - WAF avec détection de patterns NoSQL Injection
  - Principe du moindre privilège pour l'utilisateur DB
  - Désactiver `$where` et autres opérateurs dangereux
  - Tests automatisés de sécurité NoSQL

## Conclusion

- Compétences acquises : Exploitation de NoSQL Injection pour DoS via fonction sleep() dans MongoDB et compréhension critique de l'importance de la validation de type pour les paramètres d'API.