# Login Amy

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 3
- **Tags** : Information Disclosure, Credential Exposure, OSINT

## Méthodologie

1. Connexion avec le compte admin
   - Accès aux informations privilégiées

2. Découverte des credentials
   - Email trouvé : `amy@juice-sh.op`
   - Mot de passe : `K1f.....................` (partiellement révélé)

## Vulnérabilité

- **Type** : Sensitive Data Exposure
- **Composant affecté** : Admin Panel - User Information Display
- **Sévérité** : Élevé
- **Cause** : 
  - Exposition des credentials d'autres utilisateurs
  - Accès admin permet de voir les mots de passe
  - Stockage ou affichage de mots de passe en clair

## Risques

- Compromission de comptes utilisateurs
- Violation de confidentialité
- Accès non autorisé aux comptes
- Non-conformité RGPD
- Impact métier : Violation de données, perte de confiance, amendes

## Actions

- **Correction** : 
  - Ne JAMAIS stocker les mots de passe en clair
  - Ne JAMAIS afficher les mots de passe (même partiellement)
  - Utiliser bcrypt/Argon2 pour le hashing
  - Même les admins ne doivent pas voir les mots de passe
  
- **Prévention** : 
  - One-way hashing obligatoire
  - Audits de sécurité réguliers
  - Formation sur les bonnes pratiques de stockage de credentials
  - Implémentation de password reset uniquement

## Conclusion

- Compétences acquises : Compréhension critique que les mots de passe ne doivent JAMAIS être stockés ou affichés en clair, même pour les administrateurs.


