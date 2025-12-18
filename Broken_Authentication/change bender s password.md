# Change Bender's Password

- **Catégorie** : Broken Authentication / Injection
- **Difficulté** : 4
- **Tags** : SQL Injection, Authentication Bypass, Password Change

## Méthodologie

1. Connexion au compte de Bender via SQL Injection
   - Technique : SQL Injection (Authentication Bypass)
   - Payload : `bender@juice-sh.op'--`
   - Résultat : Connexion réussie sans mot de passe

2. Navigation vers la fonctionnalité de changement de mot de passe
   - Action : Accéder à la page de modification de mot de passe

3. Interception et manipulation de la requête
   - Technique : Request Tampering
   - Outils : Burp Suite (Interceptor + Repeater)
   - Action : Intercepter la requête de changement de mot de passe

4. Bypass de la validation du mot de passe actuel
   - Technique : Parameter Manipulation
   - Action : Supprimer le champ `currentPassword`
   - Nouveau mot de passe : `slurmCl4ssic` (dans les champs `new` et `repeat`)
   - Résultat : Mot de passe modifié sans connaître l'ancien

## Vulnérabilité

- **Type** : Broken Authentication + Improper Input Validation
- **Composant affecté** : Backend - Endpoint de changement de mot de passe
- **Sévérité** : Critique
- **Cause** : 
  - Absence de validation du mot de passe actuel côté serveur
  - Confiance aveugle dans les paramètres client
  - Validation insuffisante des champs requis

## Risques

- Modification de mot de passe sans authentification du mot de passe actuel
- Prise de contrôle totale de comptes utilisateurs
- Escalade de privilèges après injection SQL
- Compromission complète du système d'authentification
- Impact métier : Violation massive de comptes, perte totale de confiance, responsabilité légale

## Actions

- **Correction** : 
  - Toujours valider le mot de passe actuel côté serveur
  - Rendre le champ `currentPassword` obligatoire et non-contournable
  - Implémenter une validation stricte des paramètres requis
  - Corriger les vulnérabilités SQL Injection
  - Invalider toutes les sessions après changement de mot de passe
  
- **Prévention** : 
  - Ne jamais faire confiance aux données client
  - Utiliser des paramètres préparés (Prepared Statements)
  - Implémenter une architecture Zero Trust
  - Ajouter l'authentification multi-facteurs
  - Logger et alerter sur les changements de mot de passe
  - Envoyer une notification email lors de tout changement

## Conclusion

- Compétences acquises : Exploitation combinée de SQL Injection et bypass de validation pour la prise de contrôle de comptes, démontrant l'importance critique de la validation côté serveur. 
