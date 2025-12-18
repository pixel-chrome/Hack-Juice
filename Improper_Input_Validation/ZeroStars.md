# Zero Stars

- **Catégorie** : Improper Input Validation
- **Difficulté** : 3
- **Tags** : Input Validation, Range Validation, API Manipulation

## Méthodologie

1. Soumission d'une évaluation
   - Action : Accéder au système de notation/évaluation
   - Interface : Formulaire de review/rating

2. Interception de la requête
   - Technique : Man-in-the-middle
   - Outils : Burp Suite

3. Modification de la note
   - Technique : Integer Manipulation
   - Action : Mettre `0` comme note
   - Résultat : Note de 0 étoiles acceptée

## Vulnérabilité

- **Type** : Improper Input Validation - Missing Range Validation
- **Composant affecté** : API - Endpoint de notation/reviews
- **Sévérité** : Faible à Moyen
- **Cause** : 
  - Absence de validation des limites min/max
  - Validation côté client uniquement
  - Pas de contrôle de range côté serveur (ex: 1-5)

## Risques

- Pollution des données de notation
- Calculs de moyenne faussés
- Note de 0 alors que le minimum devrait être 1
- Affichage incorrect dans l'interface
- Manipulation des statistiques de produits
- Impact métier : Données analytiques erronées, expérience utilisateur dégradée

## Actions

- **Correction** : 
  - Implémenter une validation stricte de range (ex: 1 ≤ note ≤ 5)
  - Valider côté serveur avant insertion en base
  - Définir des contraintes CHECK en base de données
  - Rejeter les valeurs hors limites avec erreur explicite
  - Utiliser des enums ou types contraints
  
- **Prévention** : 
  - Double validation : client (UX) + serveur (sécurité)
  - Documentation claire des valeurs acceptables
  - Tests unitaires sur les edge cases (0, négatif, > max)
  - Utiliser des schémas de validation (Joi, Yup, Zod)
  - Code reviews pour vérifier les validations
  - Contraintes de base de données strictes

## Conclusion

- Compétences acquises : Exploitation du manque de validation de range et compréhension de l'importance de valider les limites min/max côté serveur.
