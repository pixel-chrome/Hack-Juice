# Login MC Safe Search

- **Catégorie** : Sensitive Data Exposure / Broken Authentication
- **Difficulté** : 2
- **Tags** : OSINT, Weak Passwords, Password Guessing

## Méthodologie

1. Identification de l'utilisateur cible
   - Email : Trouvé via énumération ou recherche
   - Username : MC Safe Search ou similaire

2. Recherche OSINT
   - Action : Rechercher le mot de passe sur internet
   - Note : "Faut chercher sur le net son mot de passe ZEBI"

3. Découverte du mot de passe
   - Mot de passe trouvé : **Mr. N00dles**
   - Source : Probablement public ou dans une vidéo/interview

4. Connexion réussie
   - Utilisation du mot de passe découvert

## Vulnérabilité

- **Type** : Sensitive Data Exposure + Weak Password
- **Composant affecté** : Authentication - User Passwords
- **Sévérité** : Élevé
- **Cause** : 
  - Mot de passe public ou facilement découvrable
  - Utilisation d'informations personnelles publiques
  - Pas de validation de force de mot de passe

## Risques

- Compromission de compte via OSINT
- Mots de passe prévisibles ou publics
- Accès non autorisé aux comptes
- Impact métier : Violation de comptes, perte de confiance

## Actions

- **Correction** : 
  - Forcer des mots de passe forts et uniques
  - Implémenter une politique de complexité stricte
  - Scanner les mots de passe contre les bases de données de fuites (Have I Been Pwned)
  - Forcer MFA pour tous les utilisateurs
  
- **Prévention** : 
  - Éducation des utilisateurs sur les mots de passe forts
  - Gestionnaires de mots de passe recommandés
  - Détection de mots de passe compromis à l'inscription
  - Rotation régulière des mots de passe
  - MFA obligatoire

## Conclusion

- Compétences acquises : Exploitation de mots de passe publiquement disponibles via OSINT et compréhension de l'importance d'utiliser des mots de passe uniques et non liés à des informations publiques.