# Confidential Document

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 4
- **Tags** : Directory Traversal, Information Disclosure, Burp Suite

## Méthodologie

1. Interception d'une requête légitime
   - Page : About Us
   - Action : Cliquer sur un lien
   - Requête interceptée : `GET /ftp/legal.md HTTP/2`

2. Énumération du répertoire FTP
   - Technique : Directory Listing
   - Modification : `GET /ftp HTTP/2`
   - Outils : Burp Suite Repeater
   - Résultat : Code HTML de la page listant les fichiers

3. Découverte du fichier confidentiel
   - Fichier trouvé : `aquisitions.md`
   - Mention dans le listing

4. Accès au document confidentiel
   - Requête : `GET /ftp/aquisitions.md HTTP/2`
   - Résultat : Contenu du fichier sensible obtenu

## Vulnérabilité

- **Type** : Sensitive Data Exposure + Broken Access Control
- **Composant affecté** : FTP Directory - Confidential Files
- **Sévérité** : Critique
- **Cause** : 
  - Fichiers confidentiels stockés dans un répertoire accessible
  - Pas d'authentification pour accéder aux documents sensibles
  - Directory listing activé

## Risques

- Exposition de documents confidentiels d'entreprise
- Fuite d'informations stratégiques (acquisitions)
- Violation de confidentialité commerciale
- Avantage concurrentiel perdu
- Impact métier : Perte de secrets commerciaux, problèmes légaux, perte de valeur

## Actions

- **Correction** : 
  - Déplacer les fichiers confidentiels hors du webroot
  - Implémenter une authentification stricte
  - Désactiver le directory listing
  - Chiffrer les documents sensibles
  
- **Prévention** : 
  - Classification des données (public/confidentiel/secret)
  - Stockage sécurisé avec contrôles d'accès
  - Audits réguliers des fichiers exposés
  - DLP (Data Loss Prevention) tools
  - Formation sur la gestion des données sensibles

## Conclusion

- Compétences acquises : Exploitation de directory listing et d'accès non sécurisé pour accéder à des documents confidentiels, démontrant l'importance de la classification et protection des données.
