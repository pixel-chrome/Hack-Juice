# GDPR Data Erasure

- **Catégorie** : Broken Authentication / Improper Input Validation
- **Difficulté** : 3
- **Tags** : SQL Injection, Logic Bypass, GDPR

## Méthodologie

1. Compréhension du système de suppression de comptes
   - Observation : Les comptes supprimés ont l'attribut `deletedAt` (soft delete)
   - Hypothèse : Ces comptes ne devraient plus être accessibles

2. Exploitation via SQL Injection
   - Technique : SQL Injection avec condition OR
   - Endpoint : Page de login
   - Payload : `caca'OR DeletedAt IS NOT NULL--`
   - Résultat : Connexion à un compte marqué comme supprimé

## Vulnérabilité

- **Type** : Broken Authentication + SQL Injection + GDPR Non-Compliance
- **Composant affecté** : Backend - Système d'authentification et gestion de données
- **Sévérité** : Critique
- **Cause** : 
  - SQL Injection non corrigée
  - Soft delete au lieu de hard delete pour les données RGPD
  - Comptes "supprimés" toujours authentifiables
  - Non-respect du droit à l'effacement (RGPD Art. 17)

## Risques

- Accès à des comptes censés être supprimés
- Violation du RGPD (droit à l'oubli)
- Exposition de données personnelles devant être effacées
- Responsabilité légale et amendes CNIL/GDPR (jusqu'à 20M€ ou 4% CA)
- Perte totale de confiance des utilisateurs
- Impact métier : Sanctions réglementaires, atteinte à la réputation, litiges

## Actions

- **Correction** : 
  - Corriger immédiatement la vulnérabilité SQL Injection
  - Implémenter un hard delete pour les demandes RGPD
  - Vérifier que les comptes supprimés ne peuvent pas s'authentifier
  - Auditer toutes les données marquées comme supprimées
  - Mettre en place une vraie procédure d'effacement RGPD
  
- **Prévention** : 
  - Utiliser des requêtes préparées (Prepared Statements)
  - Distinguer soft delete (archive) et hard delete (RGPD)
  - Implémenter un processus de purge automatique
  - Documenter et tracer toutes les suppressions RGPD
  - Former les équipes sur les obligations RGPD
  - Réaliser des audits de conformité réguliers

## Conclusion

- Compétences acquises : Exploitation de SQL Injection pour accéder à des comptes supprimés et compréhension des implications RGPD liées à la mauvaise gestion de l'effacement des données.