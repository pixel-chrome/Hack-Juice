# Access Log

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 3
- **Tags** : Log Exposure, Directory Traversal, Information Disclosure

## Méthodologie

1. Énumération de chemins
   - Hypothèse : Logs accessibles via URL
   - Path testé : `/support/logs`

2. Accès aux logs
   - Action : Remplacer l'URL par `/support/logs`
   - Action : Cliquer sur le lien/fichier logs
   - Résultat : Accès aux fichiers de logs

## Vulnérabilité

- **Type** : Sensitive Data Exposure + Security Misconfiguration
- **Composant affecté** : Backend - Log Files
- **Sévérité** : Élevé
- **Cause** : 
  - Logs accessibles publiquement sans authentification
  - Pas de contrôle d'accès sur les répertoires sensibles
  - Exposition de chemins prévisibles

## Risques

- Exposition d'informations système
- Révélation d'erreurs et stack traces
- Fuite de données utilisateurs dans les logs
- Facilite la reconnaissance pour d'autres attaques
- Impact métier : Violation de confidentialité, facilitation d'attaques

## Actions

- **Correction** : 
  - Restreindre l'accès aux logs (authentification admin requise)
  - Ne pas exposer les logs via HTTP
  - Utiliser des outils de log management sécurisés
  - Désactiver le listing de répertoires
  
- **Prévention** : 
  - Principe du moindre privilège
  - Logs stockés hors webroot
  - Rotation et archivage sécurisé
  - Sanitiser les logs (pas de PII)
  - Monitoring des accès aux fichiers sensibles

## Conclusion

- Compétences acquises : Énumération de répertoires sensibles et compréhension de l'importance de sécuriser l'accès aux fichiers de logs.