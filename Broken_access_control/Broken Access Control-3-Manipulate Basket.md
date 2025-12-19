# Manipulate Basket

- **Catégorie** : Broken Access Control
- **Difficulté** : 3
- **Tags** : IDOR(Insecure Direct Object Reference), Parameter Pollution, API Manipulation

## Méthodologie

1. Ajout d'un élément au panier
   - Technique : Utilisation normale de l'application
   - Outils : Navigateur
   - Action : Ajouter un produit au panier

2. Interception de la requête
   - Technique : Man-in-the-middle
   - Outils : Burp Suite
   - Action : Capturer la requête POST d'ajout au panier

3. Tentative de modification du BasketId (échec)
   - Observation : Modifier simplement le BasketId ne fonctionne pas

4. Exploitation par duplication de paramètre
   - Technique : HTTP Parameter Pollution
   - Action : Ajouter un second paramètre `BasketId` avec une valeur différente
   - Payload :
   ```json
   "ProductId" : 25,
   "BasketId" : "1",
   "quantity" : 1,
   "BasketId" : "5"
   ```
   - Résultat : Le produit est ajouté au panier d'un autre utilisateur

## Vulnérabilité

- **Type** : Broken Access Control + HTTP Parameter Pollution
- **Composant affecté** : API - Endpoint de gestion du panier
- **Sévérité** : Élevé
- **Cause** : Le serveur traite mal les paramètres dupliqués et ne valide pas l'ownership du panier

## Risques

- Manipulation du panier d'autres utilisateurs
- Ajout de produits non désirés dans les paniers de victimes
- Potentiel pour des attaques de fraude commerciale
- Pollution des données de commande
- Impact métier : Perte de confiance clients, transactions frauduleuses, problèmes de conformité

## Actions

- **Correction** : 
  - Rejeter les requêtes avec paramètres dupliqués
  - Valider que le BasketId appartient à l'utilisateur authentifié
  - Utiliser l'ID du panier depuis la session serveur
  - Implémenter une validation stricte des inputs
  
- **Prévention** : 
  - Normaliser les paramètres HTTP avant traitement
  - Appliquer le principe de Zero Trust
  - Auditer les accès aux paniers
  - Implémenter des contrôles d'intégrité

## Conclusion

- Compétences acquises : Exploitation de HTTP Parameter Pollution et compréhension des vulnérabilités IDOR dans les systèmes e-commerce.