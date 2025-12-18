# Upload Type

- **Catégorie** : Improper Input Validation
- **Difficulté** : 3
- **Tags** : File Upload, MIME Type Bypass, File Type Validation

## Méthodologie

1. Upload d'un fichier PDF valide
   - Action : Upload initial d'un PDF acceptable

2. Interception de la requête
   - Technique : Man-in-the-middle
   - Outils : Burp Suite
   - Observation : Fichier encodé en Base64

3. Remplacement du contenu et des métadonnées
   - Technique : Content & Metadata Manipulation
   - Actions :
     - Remplacer le contenu Base64 du PDF par celui d'une image JPG (en Base64)
     - Modifier le nom de fichier (extension `.jpg`)
     - Modifier le type MIME : `type: jpg` ou `image/jpeg`
   - Résultat : Image uploadée alors que seuls les PDFs sont censés être acceptés

## Vulnérabilité

- **Type** : Improper Input Validation - Insufficient File Type Validation
- **Composant affecté** : Backend - Endpoint d'upload de fichiers
- **Sévérité** : Moyen à Élevé
- **Cause** : 
  - Validation basée uniquement sur l'extension ou MIME type déclaré
  - Pas de vérification du contenu réel (magic bytes)
  - Confiance dans les métadonnées fournies par le client

## Risques

- Upload de types de fichiers non autorisés
- Potentiel upload de scripts malveillants (.php, .jsp, .exe)
- Exécution de code si combiné avec d'autres vulnérabilités
- Bypass des contrôles de sécurité
- Stockage de malware sur le serveur
- Impact métier : Compromission serveur, distribution de malware, responsabilité légale

## Actions

- **Correction** : 
  - Valider le contenu réel du fichier (magic bytes/file signature)
  - Utiliser des bibliothèques de détection de type (libmagic, file-type)
  - Ne PAS faire confiance au MIME type ou extension client
  - Whitelist stricte des types autorisés
  - Re-encoder/convertir les fichiers côté serveur
  - Stocker les uploads hors du webroot
  
- **Prévention** : 
  - Validation multi-couches (extension + MIME + magic bytes)
  - Renommer les fichiers avec noms aléatoires
  - Désactiver l'exécution dans le répertoire d'upload
  - Scanning antivirus automatique
  - Permissions strictes sur les fichiers uploadés
  - Servir les fichiers depuis un domaine séparé (CDN)
  - Logger tous les uploads suspects

## Conclusion

- Compétences acquises : Bypass de validation de type de fichier et compréhension de l'importance de valider le contenu réel des fichiers, pas seulement leurs métadonnées.