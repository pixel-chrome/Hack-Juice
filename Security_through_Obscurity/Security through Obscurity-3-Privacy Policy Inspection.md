# Privacy Policy Inspection

- **Catégorie** : Security through Obscurity
- **Difficulté** : 3
- **Tags** : Information Disclosure, CSS Classes, Hidden Content

## Méthodologie

1. Navigation vers la page Privacy & Security
   - Action : Accéder à la politique de confidentialité

2. Analyse avec Web Inspector
   - Outils : DevTools / Web Inspector
   - Recherche : Éléments avec la classe CSS `.hot`

3. Identification des mots "brillants"
   - Observation : Certains mots ont une mise en forme spéciale (classe `.hot`)
   - Action : Collecter tous ces mots

4. Construction de l'URL
   - Technique : Path Construction
   - Action : Remplacer les espaces par des `/`
   - Résultat : URL cachée construite à partir des mots mis en évidence

## Vulnérabilité

- **Type** : Security through Obscurity + Information Disclosure
- **Composant affecté** : Frontend - UI/Content
- **Sévérité** : Faible
- **Cause** : 
  - Indices cachés dans les classes CSS
  - Sécurité basée sur l'obscurité
  - Easter egg ou route cachée dans le contenu

## Risques

- Découverte de routes ou contenus cachés
- Révélation d'informations par analyse du DOM
- Facilite l'énumération de l'application
- Impact métier : Minime (probablement intentionnel)

## Actions

- **Correction** : 
  - Si le contenu doit être privé : implémenter une vraie protection
  - Ne pas utiliser des indices visuels pour cacher des informations sensibles
  - Éviter la sécurité par obscurité
  
- **Prévention** : 
  - Principe : Ne jamais compter sur l'obscurité comme sécurité
  - Implémenter des contrôles d'accès appropriés
  - Minimiser les métadonnées dans le HTML/CSS
  - Auditer le code client pour les fuites d'information

## Conclusion

- Compétences acquises : Analyse du DOM et des classes CSS pour découvrir des contenus cachés, démontrant que les indices visuels peuvent révéler des informations.
