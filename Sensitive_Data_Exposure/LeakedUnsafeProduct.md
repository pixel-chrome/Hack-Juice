# Leaked Unsafe Product

- **Catégorie** : Sensitive Data Exposure / Injection
- **Difficulté** : 4
- **Tags** : SQL Injection, Deleted Items, Product Safety

## Méthodologie

1. Utilisation de l'injection SQL
   - Rappel de la requête pour tous les produits :
   ```
   GET /rest/products/search?q=banana'))UNION SELECT * FROM Products--
   ```

2. Identification du produit dangereux supprimé
   - Produit ID : 11
   - Nom : "Rippertuer Special Juice"
   - Status : `deletedAt` non null (produit supprimé)
   - Informations extraites :
   ```json
   {
     "id": 11,
     "name": "Rippertuer Special Juice",
     "description": {
       "warning": "This item has been made unavailable because of lack of safety standards.",
       "note": "This product is unsafe! We plan to remove it from the stock!"
     },
     "deletedAt": "2025-12-09 09:07:58.188 +00:00"
   }
   ```

3. Recherche des ingrédients dangereux
   - Recherche internet sur les ingrédients
   - Ingrédients identifiés comme dangereux :
     - **Hueteroneel**
     - **Eurogium Edule**

4. Note : CAPTCHA difficile à résoudre

## Vulnérabilité

- **Type** : Sensitive Data Exposure + SQL Injection
- **Composant affecté** : Product Database - Deleted Items
- **Sévérité** : Moyen
- **Cause** : 
  - Produits supprimés toujours accessibles via SQL Injection
  - Informations de sécurité exposées dans la base
  - Soft delete permet l'accès aux données "supprimées"

## Risques

- Exposition d'informations sur produits dangereux
- Révélation de problèmes de sécurité produits
- Potentiel scandale sanitaire si divulgué
- Atteinte à la réputation
- Impact métier : Problèmes légaux, amendes sanitaires, perte de confiance

## Actions

- **Correction** : 
  - Corriger la vulnérabilité SQL Injection (Prepared Statements)
  - Hard delete pour les produits retirés pour raisons de sécurité
  - Chiffrer les notes internes dans la base
  - Séparer les données publiques des notes internes
  
- **Prévention** : 
  - Ne pas stocker d'informations sensibles dans les champs accessibles
  - Utiliser une table séparée pour les notes internes
  - Contrôles qualité et sécurité stricts
  - Documentation et traçabilité des retraits de produits

## Conclusion

- Compétences acquises : Exploitation de SQL Injection pour accéder aux produits supprimés et leurs informations de sécurité, démontrant l'importance du hard delete pour les données sensibles.