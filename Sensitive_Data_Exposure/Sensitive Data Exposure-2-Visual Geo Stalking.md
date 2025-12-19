# Visual Geo Stalking

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 2
- **Tags** : OSINT, Visual Recognition, Photo Analysis

## Méthodologie

1. Analyse d'une photo postée
   - Observation : Photo contenant des informations visibles

2. Identification d'éléments dans la photo
   - Découverte : Nom d'une entreprise/boîte visible sur la photo
   - Note : "Y'a ecrit le nom de sa boite sur la photo ZEBIII"

3. Extraction de l'information
   - Nom de l'entreprise : **ITsec**

4. Utilisation de l'information
   - Contexte : Probablement pour une question de sécurité ou identification

## Vulnérabilité

- **Type** : Sensitive Data Exposure - Visual Information Leakage
- **Composant affecté** : User Content - Photo Uploads
- **Sévérité** : Moyen
- **Cause** : 
  - Informations sensibles visibles dans les photos
  - Pas de sensibilisation des utilisateurs
  - Absence de modération/avertissements

## Risques

- Exposition d'informations professionnelles
- Identification de l'employeur via photos
- Ciblage professionnel et harcèlement
- Ingénierie sociale facilitée
- Impact métier : Risques de sécurité, privacy violations

## Actions

- **Correction** : 
  - Éduquer les utilisateurs sur les risques visuels
  - Avertissements lors de l'upload de photos
  - OCR automatique pour détecter du texte sensible
  - Modération des contenus
  
- **Prévention** : 
  - Sensibilisation sur la sécurité des photos
  - Guidelines claires sur ce qui peut être partagé
  - Formation sur l'OSINT et les risques
  - Outils de floutage/anonymisation
  - Privacy by design

## Conclusion

- Compétences acquises : Analyse visuelle de photos pour extraire des informations sensibles et compréhension que les images peuvent révéler beaucoup d'informations contextuelles.