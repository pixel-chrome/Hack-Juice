# Misplaced Signature File

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 4
- **Tags** : Null Byte Injection, File Access, Configuration Exposure

## Méthodologie

1. Accès au serveur FTP
   - URL : `/ftp`
   - Exploration des fichiers disponibles

2. Identification du fichier cible
   - Fichier : `suspicious_errors.yml`
   - Type : Configuration YAML (potentiellement sensible)
   - Restriction : Fichiers `.yml` non téléchargeables directement

3. Technique du Null Byte
   - Objectif : Contourner la restriction sur les `.yml`
   - Payload : `%2500.md`
   - URL modifiée : `suspicious_errors.yml%2500.md`

4. Mécanisme d'exploitation
   - `%25` = `%` (URL encoded)
   - `00` = Null byte (`\0`)
   - `.md` = Extension fake pour bypass
   - Le null byte termine la string, `.md` est ignoré
   - Le serveur sert le fichier `.yml`

5. Résultat
   - Téléchargement réussi de `suspicious_errors.yml`
   - Accès à un fichier de configuration
   - Challenge validé

## Vulnérabilité

- **Type** : Poison Null Byte + Sensitive Data Exposure
- **Composant affecté** : FTP Server - File Download + Configuration Files
- **Sévérité** : Élevé
- **CWE** : CWE-158 (Improper Neutralization of Null Byte) + CWE-552 (Files or Directories Accessible to External Parties)
- **Cause** : 
  - Fichiers de configuration accessibles publiquement
  - Validation d'extension bypassable via null byte
  - Pas de sanitization des caractères spéciaux
  - Fichiers sensibles dans le FTP public

## Risques

- **Exposition de fichiers de configuration**
- Information disclosure (structure interne, chemins, logique)
- Potentiel d'exposition de credentials ou secrets
- Reconnaissance pour attaques avancées
- Accès à la logique de gestion des erreurs
- Impact métier : Exposition de logique métier, facilitation d'attaques ciblées

## Actions

- **Correction** : 
  - **URGENT** : Supprimer tous les fichiers `.yml` du FTP public
  - Sanitiser les null bytes (`%00`, `\0`, `%2500`)
  - Validation stricte des extensions après décodage URL
  - Stocker les configs dans un emplacement sécurisé (hors web root)
  - Whitelist stricte des fichiers téléchargeables
  
- **Prévention** : 
  - **Jamais de fichiers de configuration dans répertoires publics**
  - Séparation stricte : configs serveur vs fichiers publics
  - Input sanitization systématique (null bytes)
  - Validation multi-couches :
    1. Sanitization
    2. Décodage URL complet
    3. Vérification extension réelle
    4. Whitelist stricte
  - Configuration serveur pour bloquer accès aux `.yml`, `.yaml`, `.json`, `.xml`, etc.
  - Monitoring des accès aux fichiers sensibles
  - Audits réguliers des répertoires publics
  - WAF avec détection de null byte injection
  - Tests de pénétration réguliers

## Conclusion

- Compétences acquises : Exploitation de Poison Null Byte pour accéder à un fichier de configuration (`suspicious_errors.yml`) et compréhension critique que les fichiers de configuration ne doivent JAMAIS être accessibles publiquement.