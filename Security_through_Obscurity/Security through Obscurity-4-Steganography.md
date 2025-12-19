# Steganography

- **Catégorie** : Security through Obscurity
- **Difficulté** : 4
- **Tags** : Steganography, Image Analysis, Hidden Data, OSINT

## Méthodologie

1. Identification de l'anomalie dans le carrousel d'images
   - Observation : Toutes les images sont en .jpg sauf une
   - Image suspecte : `5.png`
   - Action : Télécharger l'image via son chemin direct dans l'URL

2. Analyse stéganographique
   - Outil : OpenStego (logiciel de stéganographie)
   - Technique : Extraction de données cachées dans l'image PNG
   - Action : Ouvrir `5.png` dans OpenStego
   - Résultat : Découverte d'une image cachée de Pickle Rick après son combat contre les rats

3. Exploitation de l'indice
   - Information obtenue : Référence à la phrase culte de Rick and Morty
   - Payload : `I'm Pickle Rick!`
   - Point d'entrée : Formulaire de feedback
   - Résultat : Flag obtenu !

## Vulnérabilité

- **Type** : Security through Obscurity + Information Disclosure
- **Composant affecté** : Frontend - Carousel d'images + Système de feedback
- **Sévérité** : Moyen
- **Cause** : 
  - Données sensibles cachées via stéganographie (sécurité par l'obscurité)
  - Format d'image incohérent (PNG parmi des JPG)
  - Pas de protection sur l'accès direct aux images
  - Easter egg exploitable pour valider un challenge

## Risques

- Révélation d'informations cachées via analyse stéganographique
- Fuite d'indices/secrets dans des médias apparemment anodins
- Facilite la reconnaissance pour d'autres attaques
- Impact métier : Exposition d'informations non destinées au public, easter eggs exploitables

## Actions

- **Correction** : 
  - Ne pas utiliser la stéganographie pour cacher des informations sensibles
  - Uniformiser les formats d'images (soit tout en JPG, soit tout en PNG)
  - Implémenter une authentification pour les easter eggs
  - Séparer les données sensibles des médias publics
  
- **Prévention** : 
  - Scanner les médias uploadés pour détecter la stéganographie
  - Utiliser un chiffrement fort plutôt que l'obscurité
  - Ne jamais se reposer uniquement sur "security through obscurity"
  - Audits réguliers des ressources statiques
  - Monitoring des téléchargements d'images suspectes
  - Utiliser des Content Security Policies (CSP) strictes

## Conclusion

- Compétences acquises : Détection et exploitation de stéganographie dans des images web, démontrant que la "sécurité par l'obscurité" n'est jamais une protection suffisante et que les données cachées peuvent être extraites avec les bons outils.
