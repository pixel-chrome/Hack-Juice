# Meta Geo Stalking

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 2
- **Tags** : EXIF Data, Metadata, OSINT, Geolocation

## Méthodologie

1. Identification de la cible
   - Utilisateur : John
   - Observation : A posté une image

2. Récupération de l'image
   - Action : Télécharger l'image postée par John

3. Analyse des métadonnées EXIF
   - Technique : EXIF Data Extraction
   - Outils : Analyseur de métadonnées en ligne / ExifTool
   - Données trouvées : Coordonnées GPS

4. Géolocalisation
   - Outils : ChatGPT / Google Maps / Services de géolocalisation
   - Coordonnées → Lieu identifié
   - Résultat : **Daniel Boone National Forest**

5. Utilisation pour le reset password
   - Question de sécurité : Probablement liée au lieu
   - Réponse : Daniel Boone National Forest
   - Résultat : Mot de passe de John réinitialisé

## Vulnérabilité

- **Type** : Sensitive Data Exposure - EXIF Metadata Leakage
- **Composant affecté** : Image Upload - Metadata Preservation
- **Sévérité** : Élevé
- **Cause** : 
  - Métadonnées EXIF non supprimées lors de l'upload
  - Géolocalisation GPS dans les photos
  - Questions de sécurité basées sur des informations découvrables

## Risques

- Géolocalisation des utilisateurs via leurs photos
- Stalking et harcèlement
- Violation de la vie privée
- Compromission de comptes via OSINT
- Impact métier : Risques de sécurité physique, problèmes légaux, perte de confiance

## Actions

- **Correction** : 
  - Supprimer automatiquement toutes les métadonnées EXIF
  - Ré-encoder les images lors de l'upload
  - Ne pas utiliser de questions de sécurité basées sur des lieux
  - Informer les utilisateurs des risques EXIF
  
- **Prévention** : 
  - Utiliser des bibliothèques de traitement d'images (ImageMagick, PIL)
  - Strip metadata systématiquement
  - Éduquer les utilisateurs sur les métadonnées
  - Implémenter MFA au lieu de questions de sécurité
  - Privacy by design

## Conclusion

- Compétences acquises : Extraction et exploitation de métadonnées EXIF pour la géolocalisation et compréhension des risques de privacy liés aux données EXIF dans les images.