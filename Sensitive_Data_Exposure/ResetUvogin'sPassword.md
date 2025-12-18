# Reset Uvogin's Password

- **Catégorie** : Sensitive Data Exposure / Broken Authentication
- **Difficulté** : 4
- **Tags** : OSINT, Social Media, Security Questions

## Méthodologie

1. Découverte de l'email
   - Source : Compte admin
   - Email trouvé : `uvogin@juice-sh.op`

2. Recherche OSINT sur "Uvogin"
   - Plateforme : Twitter
   - Action : Rechercher le nom d'utilisateur

3. Analyse du compte Twitter
   - Observation : Tweets de l'utilisateur
   - Découverte : L'utilisateur a parlé d'un film

4. Identification du film
   - Film mentionné : **Silence of the Lambs**
   - Utilisation : Réponse à la question de sécurité

5. Reset du mot de passe
   - Question : Probablement "Quel est votre film préféré ?"
   - Réponse : Silence of the Lambs
   - Résultat : Mot de passe réinitialisé avec succès

## Vulnérabilité

- **Type** : Broken Authentication - Weak Security Questions + OSINT
- **Composant affecté** : Password Reset - Security Questions
- **Sévérité** : Élevé
- **Cause** : 
  - Questions de sécurité basées sur des informations publiques
  - Données personnelles disponibles sur les réseaux sociaux
  - Pas d'authentification alternative plus robuste

## Risques

- Compromission de comptes via OSINT social media
- Questions de sécurité facilement répondables
- Accès non autorisé aux comptes
- Ingénierie sociale facilitée
- Impact métier : Violation de comptes, perte de confiance

## Actions

- **Correction** : 
  - Abandonner les questions de sécurité traditionnelles
  - Implémenter l'authentification multi-facteurs (MFA)
  - Utiliser des codes de récupération à usage unique
  - Vérification par email/SMS avec liens temporaires
  
- **Prévention** : 
  - Ne jamais utiliser d'informations publiquement disponibles
  - MFA obligatoire pour tous les utilisateurs
  - Éducation sur les risques OSINT et social media
  - Utiliser des méthodes d'authentification modernes
  - Monitoring des tentatives de reset suspectes

## Conclusion

- Compétences acquises : Exploitation de l'OSINT via réseaux sociaux pour répondre aux questions de sécurité et compréhension que les informations publiques ne doivent jamais servir d'authentification.