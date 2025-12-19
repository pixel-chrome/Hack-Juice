# Reset Jim's Password

- **Catégorie** : Broken Authentication
- **Difficulté** : 3
- **Tags** : OSINT, Security Questions, Weak Authentication

## Méthodologie

1. Tentative de récupération de mot de passe
   - Action : Accéder à la fonctionnalité de reset password
   - Observation : Question de sécurité à répondre

2. Réponse par déduction/intuition
   - Technique : OSINT + Brute Force avec plusieurs noms(George Samuel Kirk)
   - Réponse trouvée : `Samuel`
   - Résultat : Récupération du mot de passe réussie

## Vulnérabilité

- **Type** : Broken Authentication - Weak Security Questions
- **Composant affecté** : Backend - Système de récupération de mot de passe
- **Sévérité** : Élevé
- **Cause** : 
  - Questions de sécurité facilement devinables
  - Réponses prévisibles ou découvrables
  - Absence de rate limiting
  - Pas de mécanisme anti-brute force

## Risques

- Compromission de comptes par simple déduction
- Facilité d'exploitation via ingénierie sociale ou OSINT
- Bypass du système d'authentification
- Accès non autorisé aux données utilisateurs
- Impact métier : Violation de comptes, perte de confiance, responsabilité légale

## Actions

- **Correction** : 
  - Abandonner les questions de sécurité comme unique facteur
  - Implémenter l'authentification multi-facteurs (MFA)
  - Utiliser des codes de récupération à usage unique
  - Envoyer un lien de réinitialisation temporaire par email
  - Ajouter un CAPTCHA et rate limiting
  
- **Prévention** : 
  - Ne jamais se fier uniquement aux questions de sécurité
  - Implémenter une authentification forte
  - Logger et alerter sur les tentatives de reset
  - Notifier l'utilisateur de toute activité suspecte
  - Utiliser des méthodes modernes (WebAuthn, passkeys)
  - Limiter strictement le nombre de tentatives

## Conclusion

- Compétences acquises : Compréhension de la faiblesse des questions de sécurité traditionnelles et de l'importance d'implémenter des mécanismes d'authentification robustes.

