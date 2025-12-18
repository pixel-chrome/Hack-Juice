# Payback Time

- **Catégorie** : Improper Input Validation / Business Logic
- **Difficulté** : 4
- **Tags** : Negative Quantity, Price Manipulation, Logic Bypass

## Méthodologie

1. Ajout d'un produit au panier
   - Produit : Vélo
   - Action : Ajouter le produit normalement

2. Interception des requêtes
   - Technique : Man-in-the-middle
   - Outils : Burp Suite
   - Action : Laisser passer les 2 premiers GET

3. Identification de la requête POST
   - Observation : Requête POST d'ajout au panier apparaît

4. Modification de la quantité en négatif
   - Technique : Integer Manipulation
   - Modification : Changer `quantity` à `-100`
   - Résultat : Quantité négative acceptée

5. Finalisation du paiement
   - Action : Arrêter l'interception
   - Action : Compléter le processus de paiement
   - Résultat : **Le site paie l'utilisateur** au lieu de l'inverse !

## Vulnérabilité

- **Type** : Improper Input Validation + Business Logic Flaw
- **Composant affecté** : API - Endpoint de gestion du panier + Calcul de prix
- **Sévérité** : Critique
- **Cause** : 
  - Absence de validation des quantités (min/max)
  - Acceptation de valeurs négatives
  - Logique de calcul de prix non sécurisée
  - Pas de contrôle d'intégrité métier

## Risques

- **Perte financière directe massive**
- L'utilisateur se fait payer par le site
- Exploitation pour générer de l'argent illimité
- Faillite potentielle si exploité à grande échelle
- Impact métier : Pertes financières catastrophiques, fraude, banqueroute

## Actions

- **Correction** : 
  - **URGENT** : Valider que quantity > 0 et < MAX_ALLOWED
  - Implémenter des contraintes strictes (min: 1, max: stock disponible)
  - Valider le montant total côté serveur avant paiement
  - Rejeter toute transaction avec montant négatif
  - Ajouter des contrôles d'intégrité métier
  
- **Prévention** : 
  - Définir des règles métier strictes et les enforcer
  - Tests de validation exhaustifs (edge cases, valeurs négatives)
  - Monitoring des transactions anormales
  - Alertes sur les montants négatifs
  - Code reviews avec focus sur la logique métier
  - Limites de commande par utilisateur/période
  - Audits de sécurité réguliers

## Conclusion

- Compétences acquises : Exploitation de failles de logique métier via manipulation de quantités négatives, démontrant l'importance critique de la validation des contraintes métier.
