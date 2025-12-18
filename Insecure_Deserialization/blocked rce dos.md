# Blocked RCE DoS

- **Catégorie** : Insecure Deserialization / Denial of Service
- **Difficulté** : 4
- **Tags** : Code Injection, DoS, API Documentation Exposure, Infinite Loop

## Méthodologie

1. Découverte de la documentation API
   - URL : `/api-docs`
   - Observation : Exposition du schéma API (probablement Swagger/OpenAPI)
   - Information : Structure des orders et possibilité de placer des orders customisés

2. Construction d'un payload malveillant
   - Objectif : Tenter une injection de code JavaScript
   - Payload : Boucle infinie
   ```javascript
   "orderLinesData": "(function dos() { while(true); })()"
   ```
   - Au lieu de :
   ```json
   "orderLinesData": [
     {"productId": 12, "quantity": 10000, ...},
     {"productId": 13, "quantity": 2000, ...}
   ]
   ```

3. Résultat
   - Message d'erreur reçu : `"Infinite loop detected - reached max iterations"`
   - Observation : Le site est protégé contre ce type d'attaque
   - Résultat : Flag obtenu malgré l'échec de l'attaque !

## Vulnérabilité

- **Type** : Insecure Deserialization + Information Disclosure
- **Composant affecté** : API - Endpoint d'orders + Documentation API exposée
- **Sévérité** : Élevé
- **Cause** : 
  - Exposition publique de la documentation API
  - Désérialisation de code JavaScript (même si protégée)
  - Révélation des mécanismes de défense

## Risques

- Exposition de la structure interne de l'API
- Tentatives de code injection facilitées
- Révélation des protections en place
- Facilite la reconnaissance pour d'autres attaques
- Impact métier : Facilitation d'attaques, surface d'attaque élargie

## Actions

- **Correction** : 
  - Restreindre l'accès à `/api-docs` (authentification requise)
  - Valider strictement les types de données (schema validation)
  - Ne pas exécuter de code désérialisé
  - Utiliser JSON uniquement, pas d'évaluation de code
  
- **Prévention** : 
  - Limiter l'exposition de la documentation API
  - Implémenter une validation stricte des schemas (JSON Schema)
  - Ne jamais évaluer (eval()) les données utilisateur
  - Les protections actuelles (max iterations) sont bonnes
  - Logging et alertes sur les tentatives d'injection
  - Rate limiting sur les endpoints sensibles

## Conclusion

- Compétences acquises : Exploitation de documentation API exposée pour tenter une injection de code et compréhension de l'importance de sécuriser l'accès à la documentation technique.
