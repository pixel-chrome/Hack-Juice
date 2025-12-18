# NoSQL Exfiltration

- **Catégorie** : Injection - NoSQL Injection
- **Difficulté** : 4
- **Tags** : NoSQL Injection, MongoDB, Logic Bypass, Order Tracking

## Méthodologie

1. Identification de la fonctionnalité vulnérable
   - Feature : Track Result / Order Tracking
   - Endpoint : Probablement `/track-order` ou similaire
   - Input : ID de commande

2. Test d'injection NoSQL
   - Payload : `' || true || '`
   - URL encodé : `%27%20%7c%7c%20%74%72%75%65%20%7c%7c%20%27`
   - Décodage :
     - `%27` = `'`
     - `%20` = espace
     - `%7c%7c` = `||` (OR logique)
     - `%74%72%75%65` = `true`

3. Exploitation
   - Mécanisme : Le payload transforme la requête pour qu'elle retourne toujours vrai
   - Requête probable :
     ```javascript
     db.orders.find({ orderId: '$input' })
     ```
     Devient :
     ```javascript
     db.orders.find({ orderId: '' || true || '' })
     ```
   - Résultat : **TOUTES les commandes sont retournées**

## Vulnérabilité

- **Type** : NoSQL Injection - Logic Bypass
- **Composant affecté** : Backend - Endpoint de tracking de commandes (MongoDB)
- **Sévérité** : Critique
- **Cause** : 
  - Concaténation directe de l'input dans la requête NoSQL
  - Absence de validation et sanitisation
  - Pas d'utilisation de requêtes paramétrées

## Risques

- Exfiltration de TOUTES les commandes du système
- Violation massive de données client
- Accès non autorisé aux informations de commande
- Exposition de données personnelles (adresses, achats)
- Non-conformité RGPD (accès non autorisé aux PII)
- Impact métier : Violation de données, amendes RGPD, perte de confiance, litiges

## Actions

- **Correction** : 
  - **URGENT** : Utiliser des méthodes sécurisées de requête MongoDB
  - Ne jamais concaténer l'input dans les requêtes
  - Valider strictement le format de l'orderId (ex: UUID, numeric)
  - Utiliser des bibliothèques comme mongoose avec validation
  - Vérifier l'ownership (l'utilisateur peut-il accéder à cette commande?)
  
- **Prévention** : 
  - Sanitiser tous les inputs avec des bibliothèques dédiées
  - Implémenter une autorisation stricte (RBAC)
  - Ne retourner que les commandes de l'utilisateur authentifié
  - Logger tous les accès aux commandes
  - Monitoring des requêtes anormales (trop de résultats)
  - Tests de sécurité NoSQL réguliers
  - Formation sur les risques NoSQL injection

## Conclusion

- Compétences acquises : Exploitation de NoSQL Injection pour contourner la logique métier et exfiltrer toutes les données, démontrant que NoSQL ne signifie pas "pas d'injection".