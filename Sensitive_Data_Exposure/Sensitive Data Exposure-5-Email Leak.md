# Email Leak

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 5
- **Tags** : JSONP, Information Disclosure, API Exposure

## Méthodologie

1. Chercher les éléments sur /rest/user/whoami

2. J'ai testé d'ajouter `?callback=test` pour voir ce que ça donner
   - `typoff hTEST`
   (interessant)
3. Brute force pour finalement trouver `callback=anyname`

4. Accès à l'endpoint JSONP
   - URL : `https://ctf.juice.cyber.epitest.eu/rest/user/whoami?callback=anyname`
   - Technique : JSONP callback
   - Résultat : Informations utilisateur exposées via JSONP

## Vulnérabilité

- **Type** : Sensitive Data Exposure + JSONP Vulnerability
- **Composant affecté** : API - User Info Endpoint
- **Sévérité** : Moyen
- **Cause** : 
  - Endpoint JSONP exposant des informations utilisateur
  - Pas de restriction sur le callback JSONP
  - Données sensibles accessibles sans authentification appropriée

## Risques

- Exposition d'emails et informations utilisateurs
- Exploitation JSONP pour cross-domain data theft
- Énumération d'utilisateurs
- Facilite les attaques de phishing
- Impact métier : Violation de données, non-conformité RGPD

## Actions

- **Correction** : 
  - Désactiver JSONP (utiliser CORS à la place)
  - Implémenter une authentification stricte
  - Valider et limiter les callbacks JSONP si nécessaire
  - Minimiser les données exposées
  
- **Prévention** : 
  - Utiliser CORS moderne plutôt que JSONP
  - Validation des origins autorisées
  - Rate limiting sur les endpoints d'information
  - Auditer les APIs pour les fuites de données

## Conclusion

- Compétences acquises : Exploitation de JSONP pour l'exfiltration d'informations utilisateur et compréhension des risques liés aux anciens mécanismes cross-domain.