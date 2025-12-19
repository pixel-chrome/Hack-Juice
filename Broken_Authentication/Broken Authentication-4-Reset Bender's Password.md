# Reset Bender's Password

- **Catégorie** : Broken Authentication
- **Difficulté** : 4
- **Tags** : OSINT, Security Questions, Brute Force

## Méthodologie

1. Recherche OSINT sur le personnage Bender
   - Technique : Open Source Intelligence
   - Source : Recherche sur la série Futurama
   - Découverte : Premier job de Bender = "Stop'n'Drop"

2. Génération de variantes de l'information
   - Technique : Fuzzing de formats
   - Variantes testées :
     - `stopndrop`
     - `StopNDrop`
     - `StopnDrop`
     - `Stop'n'Drop` ✓ (valide)
     - Et autres combinaisons

3. Test des variantes
   - Technique : Manual Fuzzing
   - Outils : Burp Suite Repeater (pour accélérer les tests)
   - Résultat : Réponse valide = `Stop'n'Drop`

## Vulnérabilité

- **Type** : Broken Authentication - Weak Security Questions
- **Composant affecté** : Backend - Système de récupération de mot de passe
- **Sévérité** : Élevé
- **Cause** : 
  - Questions de sécurité basées sur des informations publiques
  - Réponses facilement découvrables via OSINT
  - Pas de rate limiting sur les tentatives
  - Nombre limité de variantes possibles

## Risques

- Compromission de comptes via OSINT et brute force
- Bypass du système de récupération de mot de passe
- Accès non autorisé aux comptes utilisateurs
- Facilité d'exploitation pour des personnages publics/fictifs
- Impact métier : Violation de comptes, perte de confiance, responsabilité légale

## Actions

- **Correction** : 
  - Abandonner les questions de sécurité traditionnelles
  - Implémenter l'authentification multi-facteurs (MFA)
  - Utiliser des codes de récupération à usage unique
  - Vérification par email ou SMS avec lien à durée limitée
  - Ajouter un rate limiting strict
  
- **Prévention** : 
  - Ne jamais utiliser d'informations facilement découvrables
  - Implémenter CAPTCHA après N tentatives
  - Logger et alerter sur les tentatives de récupération
  - Notifier l'utilisateur de toute tentative de reset
  - Utiliser des méthodes d'authentification modernes (WebAuthn, FIDO2)
  - Éduquer les utilisateurs sur les bonnes pratiques

## Conclusion

- Compétences acquises : Exploitation de questions de sécurité faibles via OSINT et fuzzing, démontrant la fragilité des mécanismes d'authentification basés sur des connaissances publiques.
