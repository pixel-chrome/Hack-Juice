# Score Board

- **Catégorie** : Miscellaneous / Security through Obscurity
- **Difficulté** : 3
- **Tags** : Information Disclosure, Source Code Analysis, Hidden Routes

## Méthodologie

1. Analyse du code source frontend
   - Outils : Web Inspector / DevTools
   - Fichier : `main.js`

2. Recherche de routes cachées
   - Action : Rechercher dans le code JavaScript
   - Découverte : Route `/score-board` trouvée dans `main.js`

3. Accès à la route
   - Action : Ajouter `/score-board` à l'URL
   - Résultat : Accès au tableau de scores des challenges

## Vulnérabilité

- **Type** : Security through Obscurity + Information Disclosure
- **Composant affecté** : Frontend - Routing
- **Sévérité** : Faible
- **Cause** : 
  - Route "cachée" mais présente dans le code source
  - Sécurité basée sur l'obscurité
  - Pas de véritable protection d'accès

## Risques

- Découverte de fonctionnalités cachées
- Révélation de la structure de l'application
- Énumération des challenges disponibles
- Impact métier : Minime (intentionnel dans ce CTF)

## Actions

- **Correction** : 
  - Si la route doit être privée : authentification requise
  - Si elle doit être publique : la rendre accessible normalement
  - Ne pas compter sur l'obscurité comme sécurité
  
- **Prévention** : 
  - Principe : "Security through obscurity is not security"
  - Implémenter des contrôles d'accès appropriés
  - Minimiser les informations dans le code frontend
  - Auditer les routes exposées vs intentionnelles

## Conclusion

- Compétences acquises : Analyse de code source frontend pour découvrir des routes cachées et compréhension que cacher des fonctionnalités dans le code client n'est pas une mesure de sécurité.
