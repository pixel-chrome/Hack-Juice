# Reset Morty's Password

- **Catégorie** : Broken Anti-Automation / Broken Authentication
- **Difficulté** : 4
- **Tags** : Brute Force, Leet Speak, OSINT, Password Cracking

## Méthodologie

1. Recherche OSINT sur le personnage Morty
   - Technique : Open Source Intelligence
   - Outils : Recherche web
   - Découverte : L'animal de compagnie de Morty est "Snowball" ou "Snuffles"

2. Génération de variations leet speak
   - Technique : Substitution de caractères (leet speak)
   - Action : Créer toutes les combinaisons possibles en remplaçant :
     - Lettres par des chiffres (o→0, a→4, l→1, etc.)
     - Variations majuscules/minuscules
     - Combinaisons des deux
     Et ça grâce à un fichier python : wordlist.py

3. Brute force avec wordlist personnalisée
   - Technique : Password Spraying
   - Outils : Script de génération + outil de brute force
   - Résultat : Mot de passe trouvé : `5N0wb41L`
   - Note : Processus très long dû au nombre de combinaisons

## Vulnérabilité

- **Type** : Broken Anti-Automation + Weak Password Policy
- **Composant affecté** : Backend - Authentification / Reset Password
- **Sévérité** : Élevé
- **Cause** : 
  - Absence de rate limiting sur les tentatives de reset
  - Pas de CAPTCHA ou challenge anti-bot
  - Mot de passe prévisible basé sur des informations publiques
  - Politique de mot de passe insuffisante

## Risques

- Compromission de comptes utilisateurs par brute force
- Accès non autorisé aux données personnelles
- Usurpation d'identité
- Énumération d'utilisateurs via le système de reset
- Impact métier : Violation de données, perte de confiance, problèmes de conformité RGPD

## Actions

- **Correction** : 
  - Implémenter un rate limiting strict (par IP et par compte)
  - Ajouter un CAPTCHA après N tentatives échouées
  - Implémenter un délai exponentiel (exponential backoff)
  - Bloquer temporairement après X tentatives
  - Ne pas révéler si un email existe ou non
  
- **Prévention** : 
  - Forcer des mots de passe forts (longueur, complexité)
  - Interdire les mots du dictionnaire et variations communes
  - Implémenter l'authentification multi-facteurs (MFA)
  - Éduquer les utilisateurs sur les bonnes pratiques
  - Utiliser des solutions anti-bot (reCAPTCHA, hCaptcha)
  - Logger et alerter sur les tentatives de brute force

## Conclusion

- Compétences acquises : Maîtrise du brute forcing avec variations leet speak et compréhension de l'importance des mécanismes anti-automation.