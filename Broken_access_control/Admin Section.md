# Admin Section

- **Catégorie** : Broken Access Control
- **Difficulté** : 3
- **Tags** : Access Control, Navigation, URL Manipulation

## Méthodologie

1. Connexion avec un compte administrateur
   - Technique : Authentification légitime
   - Outils : Navigateur

2. Navigation vers la section administration
   - Technique : Manipulation d'URL
   - Action : Ajouter `#/administration` dans l'URL
   - Observation clé : La route d'administration est accessible sans contrôle d'accès supplémentaire

## Vulnérabilité

- **Type** : Broken Access Control
- **Composant affecté** : Frontend - Routing
- **Sévérité** : Moyen
- **Cause** : Les routes d'administration ne sont pas correctement protégées, simple obscurité par URL

## Risques

- Accès non autorisé aux fonctionnalités d'administration
- Énumération des routes sensibles par manipulation d'URL
- Exposition d'interfaces privilégiées
- Impact métier : Compromission potentielle de l'administration du système

## Actions

- **Correction** : 
  - Implémenter des contrôles d'accès côté serveur (RBAC)
  - Vérifier les permissions pour chaque requête API d'administration
  - Ne pas se fier uniquement au routage frontend
  
- **Prévention** : 
  - Appliquer le principe du moindre privilège
  - Auditer régulièrement les routes et permissions
  - Implémenter une authentification multi-facteurs pour les comptes admin
  - Logger tous les accès aux sections sensibles

## Conclusion

- Compétences acquises : Compréhension des vulnérabilités de contrôle d'accès basées sur le routage frontend et importance des contrôles côté serveur.
