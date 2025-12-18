# Christmas Super-Surprise-Box

- **Catégorie** : Injection / Broken Access Control
- **Difficulté** : 4
- **Tags** : IDOR, Deleted Items Access, Parameter Tampering

## Méthodologie

1. Identification du produit cible
   - Produit : "Christmas Super-Surprise-Box (2014 Edition)"
   - Détails trouvés :
   ```json
   {
     "id": 10,
     "name": "Christmas Super-Surprise-Box (2014 Edition)",
     "price": 29.99,
     "deletedAt": "2025-12-05 15:11:37.026 +00:00"
   }
   ```
   - Observation : Le produit a été supprimé (`deletedAt` non null)

2. Connexion avec compte administrateur
   - Technique : Utilisation de credentials admin

3. Ajout d'un produit au panier
   - Action : Ajouter n'importe quel produit disponible

4. Interception et modification de la requête
   - Technique : Parameter Tampering
   - Outils : Burp Suite
   - Action : Modifier l'`id` du produit à `10`

5. Finalisation du paiement
   - Action : Compléter le paiement avec l'adresse et la carte de l'admin
   - Résultat : Achat du produit supprimé réussi

## Vulnérabilité

- **Type** : IDOR + Improper Access Control on Deleted Items
- **Composant affecté** : API - Endpoint de gestion du panier
- **Sévérité** : Moyen
- **Cause** : 
  - Absence de validation que le produit est actif (`deletedAt IS NULL`)
  - Soft delete mal implémenté
  - Pas de filtrage des produits supprimés dans les opérations de panier

## Risques

- Achat de produits retirés du catalogue
- Accès à des offres expirées ou invalides
- Problèmes de stock et de logistique
- Prix obsolètes ou incorrects
- Impact métier : Perte financière, problèmes de fulfillment, confusion clients

## Actions

- **Correction** : 
  - Valider que `deletedAt IS NULL` avant toute opération de panier
  - Implémenter des contraintes au niveau base de données
  - Vérifier la disponibilité du produit à chaque étape (ajout, checkout)
  - Filtrer les produits supprimés dans toutes les requêtes
  
- **Prévention** : 
  - Utiliser des vues ou scopes qui excluent automatiquement les éléments supprimés
  - Implémenter une validation stricte de l'état du produit
  - Tests automatisés pour vérifier qu'on ne peut pas acheter des produits supprimés
  - Auditer régulièrement les transactions pour détecter les anomalies
  - Considérer un hard delete pour les produits définitivement retirés

## Conclusion

- Compétences acquises : Exploitation de soft delete mal implémenté et compréhension de l'importance de valider l'état des entités dans toutes les opérations métier. 