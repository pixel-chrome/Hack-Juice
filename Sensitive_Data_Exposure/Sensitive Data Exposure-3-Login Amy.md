# Login Amy

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 3
- **Tags** : OSINT, Weak Password, Information Disclosure

## Méthodologie

1. Identification du compte cible
   - Email : `amy@juice-sh.op`
   - Personnage : Amy Wong (de Futurama)

2. Recherche OSINT sur Amy Wong
   - Personnage de Futurama
   - Information clé : Son petit-ami s'appelle **Kif**
   - Hypothèse : "Kif" probablement dans son mot de passe

3. Recherche d'indices supplémentaires
   - Document trouvé : "One Important Final Note"
   - Exemple de pattern découvert : `d0g........................`
   - Pattern : Leetspeak + suffixe

4. Construction du mot de passe
   - Base : `Kif` (son petit-ami)
   - Leetspeak : `K1f` (i → 1)
   - Pattern identifié : Suffixe long après le mot

5. Brute force léger
   - Tests de variations : majuscules, leetspeak
   - Mot de passe trouvé : `K1f.....................` (Kif en leetspeak + suffixe)

6. Connexion
   - Email : `amy@juice-sh.op`
   - Password : `K1f.....................`
   - Résultat : Connexion réussie

## Vulnérabilité

- **Type** : Weak Password + Information Disclosure
- **Composant affecté** : User Password Policy
- **Sévérité** : Moyen
- **Cause** : 
  - Mot de passe basé sur informations personnelles publiques
  - OSINT permet de deviner facilement
  - Pas de politique de complexité stricte
  - Pattern prévisible (leetspeak basique)

## Risques

- Compromission de compte via OSINT
- Mots de passe devinables à partir d'informations publiques
- Brute force facilité par patterns prévisibles
- Accès non autorisé aux comptes utilisateurs
- Impact métier : Violation de comptes, perte de confiance

## Actions

- **Correction** : 
  - **Politique de mot de passe strict** :
    - Longueur minimum (12+ caractères)
    - Complexité obligatoire
    - Interdire les mots du dictionnaire
    - Interdire les informations personnelles
  - Vérifier les mots de passe contre des bases de mots de passe courants
  - MFA (Multi-Factor Authentication) obligatoire
  
- **Prévention** : 
  - **MFA pour tous les comptes**
  - Validation contre Have I Been Pwned API
  - Interdire les patterns communs (leetspeak simple)
  - Rate limiting sur les tentatives de login
  - Account lockout après échecs répétés
  - Monitoring des tentatives de connexion suspectes
  - Éducation des utilisateurs sur les mots de passe forts
  - Générateur de mots de passe recommandé
  - Pas d'informations personnelles dans les mots de passe

## Conclusion

- Compétences acquises : OSINT pour découvrir des informations personnelles (Kif = petit-ami d'Amy Wong) et exploitation de patterns de mots de passe faibles (leetspeak basique) démontrant l'importance d'une politique de mots de passe stricte et de MFA.


