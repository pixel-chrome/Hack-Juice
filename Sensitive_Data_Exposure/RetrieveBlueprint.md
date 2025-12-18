# Retrieve Blueprint

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 4
- **Tags** : Information Disclosure, HTML Manipulation, 3D Models

## Méthodologie

1. Navigation vers le produit 3D
   - Produit : JuiceShop Logo (3d-printed)
   - Page : Page de détails du produit

2. Inspection avec DevTools
   - Outil : Network tab
   - Observation lors du chargement de la page

3. Découverte du fichier blueprint
   - Fichier trouvé dans les requêtes réseau :
   - `fileForRetrieveBluePrintChallenge: "JuiceShop.stl"`
   - Type : Fichier STL (3D model pour impression 3D)

4. Manipulation HTML
   - Outil : Inspecteur d'éléments
   - Action : Modifier l'attribut src/href de l'image
   - Remplacement : Mettre `JuiceShop.stl` à la place de l'image de base

5. Téléchargement du blueprint
   - Résultat : Accès au fichier STL du modèle 3D

## Vulnérabilité

- **Type** : Sensitive Data Exposure + Security through Obscurity
- **Composant affecté** : Frontend - Asset References
- **Sévérité** : Moyen
- **Cause** : 
  - Fichiers sensibles référencés dans le code frontend
  - Pas de contrôle d'accès sur les fichiers STL
  - Sécurité basée sur l'obscurité (nom de fichier non évident)

## Risques

- Vol de propriété intellectuelle (blueprints 3D)
- Réplication non autorisée de produits
- Perte d'avantage concurrentiel
- Contrefaçon facilitée
- Impact métier : Perte de propriété intellectuelle, concurrence déloyale

## Actions

- **Correction** : 
  - Implémenter une authentification pour les fichiers sensibles
  - Ne pas référencer directement les blueprints dans le frontend
  - Utiliser des URLs signées avec expiration
  - Watermarking des modèles 3D
  
- **Prévention** : 
  - Protection de la propriété intellectuelle
  - DRM pour les fichiers sensibles
  - Contrôles d'accès sur tous les assets
  - Monitoring des téléchargements
  - Licences et CGU claires

## Conclusion

- Compétences acquises : Exploitation de références de fichiers exposées dans le code frontend pour accéder à des blueprints 3D et compréhension de l'importance de protéger la propriété intellectuelle.