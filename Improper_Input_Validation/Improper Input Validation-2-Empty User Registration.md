# Empty User Registration

- **Catégorie** : Improper Input Validation
- **Difficulté** : 2
- **Tags** : Input Validation, Required Fields Bypass, API Manipulation

## Méthodologie

1. Envoi d'une demande de création de compte
   - Action : Soumettre le formulaire d'inscription

2. Interception de la requête
   - Technique : Man-in-the-middle
   - Outils : Burp Suite

3. Suppression des champs obligatoires
   - Technique : Parameter Removal
   - Action : Enlever les champs `email` et `password`
   - Résultat : Compte créé sans email ni mot de passe

## Vulnérabilité

- **Type** : Improper Input Validation - Missing Required Fields Validation
- **Composant affecté** : API - Endpoint d'inscription
- **Sévérité** : Moyen
- **Cause** : 
  - Validation côté client uniquement
  - Absence de validation des champs requis côté serveur
  - Pas de contrôle d'intégrité des données

## Risques

- Création de comptes invalides/corrompus
- Pollution de la base de données
- Comptes inauthentifiables (pas de credentials)
- Problèmes d'intégrité référentielle
- Exploitation potentielle pour DoS de la base de données
- Impact métier : Données corrompues, problèmes de maintenance, bugs applicatifs

## Actions

- **Correction** : 
  - Implémenter une validation stricte côté serveur
  - Définir des contraintes NOT NULL dans la base de données
  - Valider la présence et le format de tous les champs requis
  - Utiliser des schemas de validation (Joi, Yup, etc.)
  - Retourner des erreurs explicites pour les champs manquants
  
- **Prévention** : 
  - Ne JAMAIS faire confiance à la validation côté client
  - Double validation : client (UX) + serveur (sécurité)
  - Utiliser des ORM avec validation intégrée
  - Tests unitaires sur les validations
  - Contraintes de base de données strictes
  - Documentation API claire des champs requis

## Conclusion

- Compétences acquises : Exploitation du manque de validation serveur et compréhension de l'importance de la validation complète des inputs côté backend.