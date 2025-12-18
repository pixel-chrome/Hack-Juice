# Admin Registration

- **Catégorie** : Improper Input Validation / Broken Access Control
- **Difficulté** : 3
- **Tags** : Mass Assignment, Privilege Escalation, API Manipulation

## Méthodologie

1. Tentative d'inscription normale
   - Action : Remplir le formulaire d'inscription
   - Données : Email, mot de passe, etc.

2. Interception de la requête d'inscription
   - Technique : Man-in-the-middle
   - Outils : Burp Suite

3. Ajout du paramètre privilégié
   - Technique : Mass Assignment
   - Modification : Ajouter `"role": "admin"` dans le corps de la requête
   - Résultat : Compte créé avec des privilèges administrateur

## Vulnérabilité

- **Type** : Mass Assignment + Improper Input Validation
- **Composant affecté** : API - Endpoint d'inscription
- **Sévérité** : Critique
- **Cause** : 
  - Le serveur accepte le paramètre `role` sans validation
  - Pas de whitelist des champs autorisés
  - Confiance aveugle dans les données client

## Risques

- Escalade de privilèges instantanée
- Création de comptes administrateurs non autorisés
- Compromission totale du système
- Bypass complet des contrôles d'accès
- Impact métier : Prise de contrôle totale, violation de données, responsabilité légale

## Actions

- **Correction** : 
  - Implémenter une whitelist stricte des champs acceptés
  - Définir le rôle côté serveur (par défaut "user")
  - Ne JAMAIS accepter le paramètre `role` depuis le client
  - Valider et sanitiser tous les inputs
  - Utiliser des DTOs avec propriétés en lecture seule
  
- **Prévention** : 
  - Appliquer le principe du moindre privilège
  - Architecture Zero Trust
  - Logger toutes les créations de comptes admin
  - Alerter sur les tentatives suspectes
  - Tests de sécurité réguliers (SAST/DAST)
  - Code reviews systématiques

## Conclusion

- Compétences acquises : Exploitation de Mass Assignment pour l'escalade de privilèges et compréhension critique de l'importance de la validation stricte des paramètres côté serveur.



