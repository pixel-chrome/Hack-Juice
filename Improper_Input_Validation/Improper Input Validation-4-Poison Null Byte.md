# Poison Null Byte

- **Catégorie** : Improper Input Validation
- **Difficulté** : 4
- **Tags** : Null Byte Injection, Path Traversal, File Access Bypass

## Méthodologie

1. Accès au serveur FTP
   - URL : `/ftp`
   - Observation : Certains fichiers sont téléchargeables, d'autres non

2. Analyse des restrictions
   - Fichiers `.md` : Téléchargement autorisé
   - Fichiers `.bak` : Téléchargement bloqué
   - Mécanisme : Vérification de l'extension de fichier

3. Technique du Null Byte
   - Objectif : Contourner la restriction sur les `.bak`
   - Payload : `%2500.md`
   - Décomposition :
     - `%25` = `%` (URL encoded)
     - `00` = Null byte (`\0`)
     - `.md` = Extension fake

4. Exploitation
   - Fichier cible : `package.json.bak`
   - URL malveillante : `package.json.bak%2500.md`
   - Mécanisme : 
     - Le serveur voit `.md` et autorise
     - Le null byte (`%00`) termine la string
     - Le `.md` est ignoré après le null byte
     - Le fichier `.bak` est servi

5. Résultat
   - Téléchargement réussi de fichiers `.bak` normalement bloqués
   - Accès à des fichiers sensibles (configurations, backups)
   - Challenge validé

## Vulnérabilité

- **Type** : Poison Null Byte + Improper Input Validation
- **Composant affecté** : FTP File Download - Extension Validation
- **Sévérité** : Élevé
- **CWE** : CWE-158 (Improper Neutralization of Null Byte)
- **Cause** : 
  - Validation d'extension basée sur string non sécurisée
  - Null byte termine la string prématurément
  - Pas de sanitization des caractères spéciaux
  - Validation insuffisante côté serveur

## Risques

- **Accès à des fichiers sensibles** (.bak, .old, configs)
- Exposition de credentials dans les backups
- Information disclosure (structure du projet)
- Téléchargement de fichiers de configuration
- Potentiel d'escalade vers d'autres vulnérabilités
- Impact métier : Breach de données sensibles, exposition de secrets, compromission

## Actions

- **Correction** : 
  - **URGENT** : Sanitiser tous les inputs pour supprimer null bytes
  - Utiliser des fonctions de parsing de path sécurisées
  - Validation stricte de l'extension réelle du fichier
  - Whitelist des extensions autorisées
  - Rejeter toute requête contenant `%00`, `\0`, ou `%2500`
  - Vérifier l'extension après décodage URL complet
  
- **Prévention** : 
  - **Input sanitization** : supprimer `\0`, `%00`, `%2500`
  - Utiliser des bibliothèques de path sécurisées
  - Validation multi-couches :
    1. Sanitization des null bytes
    2. Décodage URL complet
    3. Vérification de l'extension réelle
    4. Whitelist stricte
  - Ne jamais faire confiance aux inputs utilisateur
  - Pas de fichiers sensibles dans FTP public
  - WAF avec détection de null byte injection
  - Tests de sécurité automatisés
  - Logging des tentatives suspectes

## Conclusion

- Compétences acquises : Exploitation de Poison Null Byte (`%2500.md`) pour bypass de validation d'extension et compréhension critique que les null bytes peuvent terminer prématurément les strings et doivent être sanitisés systématiquement.