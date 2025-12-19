# Reset Bjoern's Password

- **Catégorie** : Broken Authentication
- **Difficulté** : 4
- **Tags** : OSINT, Security Question Bypass, Password Reset

## Méthodologie

1. Accès à la fonctionnalité de reset
   - Feature : Password Reset
   - Compte cible : Bjoern Kimminich

2. Recherche OSINT sur Bjoern Kimminich
   - Objectif : Trouver la réponse à la question de sécurité
   - Question probable : Lieu de naissance ou code postal
   - Action : Recherches Google, LinkedIn, réseaux sociaux

3. Première tentative
   - Code postal trouvé : **25436**
   - Tentative : Échec
   - Observation : Format potentiellement différent

4. Recherche approfondie
   - Découverte : Code postal allemand peut s'écrire différemment
   - Format alternatif trouvé : **West-2082**
   - Source : Site de référence ou documentation locale

5. Validation
   - Réponse : `West-2082`
   - Résultat : Reset de mot de passe réussi
   - Challenge validé

## Vulnérabilité

- **Type** : Broken Authentication - Weak Security Question
- **Composant affecté** : Password Reset - Security Question
- **Sévérité** : Élevé
- **CWE** : CWE-640 (Weak Password Recovery Mechanism)
- **Cause** : 
  - Question de sécurité basée sur information publique
  - OSINT permet de trouver la réponse facilement
  - Pas de protection contre le brute force
  - Information personnelle accessible en ligne

## Risques

- Takeover de compte administrateur/utilisateur privilégié
- Reset de mot de passe non autorisé
- OSINT rend les questions de sécurité obsolètes
- Accès à des données sensibles
- Compromission complète du compte
- Impact métier : Vol de compte, accès non autorisé, breach de données

## Actions

- **Correction** : 
  - **ABANDONNER** les questions de sécurité traditionnelles
  - Implémenter MFA (Multi-Factor Authentication)
  - Utiliser email/SMS pour validation de reset
  - Tokens de reset à usage unique et limités dans le temps
  - Notifications de sécurité sur toute tentative de reset
  
- **Prévention** : 
  - **MFA obligatoire** pour tous les comptes
  - Méthodes de récupération modernes :
    - Email de vérification avec token
    - SMS/Authenticator app
    - Codes de backup sécurisés
  - Rate limiting sur les tentatives de reset
  - Logging et monitoring des resets suspects
  - Ne JAMAIS utiliser d'informations OSINT-ables
  - Account lockout après plusieurs échecs
  - Délai progressif entre les tentatives

## Conclusion

- Compétences acquises : OSINT pour trouver des informations personnelles publiques (code postal allemand avec format alternatif) et compréhension critique que les questions de sécurité basées sur informations publiques sont obsolètes à l'ère d'internet.