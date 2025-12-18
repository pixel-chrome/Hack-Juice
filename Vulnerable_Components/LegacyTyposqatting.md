# Legacy Typosquatting

- **Catégorie** : Vulnerable Components
- **Difficulté** : 4
- **Tags** : Typosquatting, Supply Chain Attack, Legacy Dependencies, Path Traversal

## Méthodologie

1. Accès au serveur FTP
   - URL : Ajouter `/ftp` dans l'URL du site
   - Exploration : Fichiers disponibles

2. Path Traversal pour accéder au backup
   - Fichier cible : `package.json.bak`
   - Payload : `package.json.bak%2500.md`
   - Technique : Null byte injection (`%25` = `%`, `00` = null byte)

3. Analyse du fichier package.json.bak
   - Action : Rechercher les packages douteux/typosquattés
   - Identification : **`epilogue-js`**

4. Validation
   - Action : Envoyer `epilogue-js` en commentaire/réclamation
   - Résultat : Challenge validé

## Vulnérabilité

- **Type** : Vulnerable Components - Legacy Typosquatting + Path Traversal
- **Composants affectés** : 
  - FTP Server (Path Traversal)
  - Legacy Dependencies (epilogue-js)
- **Sévérité** : Critique
- **Cause** : 
  - FTP accessible publiquement
  - Path Traversal via null byte injection
  - Exposition de fichiers .bak sensibles
  - Package typosquatté dans les dépendances

## Risques

- **Exposition de configuration** via FTP
- Path Traversal pour accéder aux fichiers sensibles
- Supply Chain Attack via package typosquatté
- Information disclosure sur l'architecture
- Accès aux credentials potentiels dans les configs
- Impact métier : Compromission via composants malveillants, exposition de secrets

## Actions

- **Correction** : 
  - **URGENT** : Désactiver l'accès FTP public ou restreindre l'accès
  - Corriger le Path Traversal (validation stricte des chemins)
  - Supprimer les fichiers .bak du serveur FTP
  - Remplacer `epilogue-js` par le package légitime
  - Auditer toutes les dépendances
  
- **Prévention** : 
  - Ne JAMAIS exposer FTP publiquement
  - Validation stricte des paths (whitelist)
  - Pas de fichiers .bak/.old sur serveurs accessibles
  - Scanning de vulnérabilités des dépendances
  - Authentification forte sur FTP si nécessaire
  - Utiliser SFTP au lieu de FTP
  - Automated dependency updates
  - Code review des ajouts de packages

## Conclusion

- Compétences acquises : Exploitation combinée de Path Traversal via FTP et identification de typosquatting dans packages legacy, démontrant l'importance de sécuriser l'accès aux fichiers et de valider les dépendances.