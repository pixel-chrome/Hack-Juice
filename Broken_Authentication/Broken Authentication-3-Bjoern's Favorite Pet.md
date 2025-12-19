# Bjoern's Favorite Pet

- **Catégorie** : Broken Authentication
- **Difficulté** : 3
- **Tags** : OSINT, Security Questions, Weak Authentication

## Méthodologie

1. Découverte de l'adresse email
   - Technique : OSINT / Énumération
   - Information trouvée : `bjoern.kimminich@gmail.com`
   - Source : compte admin(il a tout les mails)
2. Recherche OSINT sur Bjoern Kimminich
   - Technique : Open Source Intelligence
   - Outils : Recherche internet, vidéos publiques
   - Découverte : Vidéo où Bjoern mentionne son animal de compagnie

3. Identification de l'information
   - Résultat : Son chat s'appelle "Zaya"
   - Utilisation : Réponse à la question de sécurité pour reset de password

## Vulnérabilité

- **Type** : Broken Authentication - Weak Security Questions
- **Composant affecté** : Backend - Système de récupération de mot de passe
- **Sévérité** : Élevé
- **Cause** : 
  - Questions de sécurité basées sur des informations facilement découvrables
  - Informations personnelles disponibles publiquement (réseaux sociaux, vidéos)
  - Absence d'authentification alternative plus robuste

## Risques

- Compromission de comptes via ingénierie sociale
- Bypass du système de récupération de mot de passe
- Accès non autorisé aux comptes utilisateurs
- Facilité d'exploitation via OSINT
- Impact métier : Violation de comptes, perte de confiance, non-conformité

## Actions

- **Correction** : 
  - Remplacer les questions de sécurité par l'authentification multi-facteurs (MFA)
  - Utiliser des codes de récupération générés aléatoirement
  - Implémenter la vérification par email ou SMS
  - Abandonner les questions basées sur des informations personnelles
  
- **Prévention** : 
  - Éduquer les utilisateurs sur les risques OSINT
  - Implémenter une authentification forte (FIDO2, WebAuthn)
  - Ne jamais utiliser de données publiquement accessibles pour l'authentification
  - Auditer régulièrement les mécanismes d'authentification
  - Combiner plusieurs facteurs d'authentification

## Conclusion

- Compétences acquises : Exploitation de l'OSINT pour contourner les questions de sécurité faibles et compréhension des limites de l'authentification basée sur des connaissances personnelles.
