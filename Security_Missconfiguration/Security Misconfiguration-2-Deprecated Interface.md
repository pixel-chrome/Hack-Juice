# Deprecated Interface

- **Catégorie** : Security Misconfiguration
- **Difficulté** : 2
- **Tags** : XML Upload, Deprecated Features, File Upload

## Méthodologie

1. Identification de la fonctionnalité
   - Feature : Customer Complaints
   - Formats acceptés : Multiples (PDF, XML, etc.)

2. Upload d'un fichier XML
   - Action : Envoyer un fichier .xml dans l'onglet 'complain'
   - Résultat : Fichier accepté (interface XML toujours active)

## Vulnérabilité

- **Type** : Security Misconfiguration - Deprecated Feature Enabled
- **Composant affecté** : Backend - Upload handler
- **Sévérité** : Moyen
- **Cause** : 
  - Interface XML obsolète toujours activée
  - Manque de maintenance/nettoyage du code
  - Format potentiellement dangereux (XXE) non désactivé

## Risques

- Exposition à des vulnérabilités XXE (XML External Entity)
- Utilisation de code legacy non maintenu
- Surface d'attaque élargie inutilement
- Potentiel pour d'autres exploits XML
- Impact métier : Vulnérabilités connues, maintenance difficile

## Actions

- **Correction** : 
  - Désactiver le support XML si non nécessaire
  - Si nécessaire : utiliser un parser XML sécurisé
  - Désactiver les entités externes (DTD)
  - Valider strictement les fichiers XML
  
- **Prévention** : 
  - Auditer et désactiver les fonctionnalités obsolètes
  - Maintenir un inventaire des features actives
  - Préférer JSON au XML quand possible
  - Documentation claire des formats supportés
  - Tests de régression pour vérifier les désactivations

## Conclusion

- Compétences acquises : Identification de fonctionnalités obsolètes toujours actives et compréhension des risques liés au manque de maintenance et de désactivation des features dangereuses.
