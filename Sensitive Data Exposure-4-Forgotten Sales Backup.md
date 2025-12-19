# Forgotten Sales Backup

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 4
- **Tags** : Null Byte Injection, File Access, Backup Exposure

## Méthodologie

1. Accès au serveur FTP
   - URL : `/ftp`
   - Exploration des fichiers disponibles

2. Identification du fichier cible
   - Fichier : `coupon_2013.md.bak`
   - Type : Backup de coupons (données sensibles)
   - Restriction : Fichiers `.bak` non téléchargeables

3. Technique du Null Byte
   - Objectif : Contourner la restriction sur les `.bak`
   - Payload : `%2500.md`
   - URL modifiée : `coupon_2013.md.bak%2500.md`

4. Mécanisme d'exploitation
   - `%25` = `%` (URL encoded)
   - `00` = Null byte (`\0`)
   - `.md` = Extension fake pour bypass
   - Le null byte termine la string, `.md` est ignoré
   - Le serveur sert le fichier `.bak`

5. Résultat
   - Téléchargement réussi de `coupon_2013.md.bak`
   - Accès à des codes de coupons anciens/sensibles
   - Challenge validé

## Vulnérabilité

- **Type** : Poison Null Byte + Sensitive Data Exposure
- **Composant affecté** : FTP Server - File Download + Backup Files
- **Sévérité** : Élevé
- **CWE** : CWE-158 (Improper Neutralization of Null Byte) + CWE-530 (Exposure of Backup File)
- **Cause** : 
  - Fichiers de backup accessibles publiquement
  - Validation d'extension bypassable via null byte
  - Pas de sanitization des caractères spéciaux
  - Fichiers sensibles non supprimés du serveur

## Risques

- **Exposition de codes de coupons** (potentiellement valides)
- Fraude commerciale via anciens coupons
- Information disclosure sur la structure des coupons
- Perte de revenus si coupons réutilisables
- Accès à d'autres backups sensibles
- Impact métier : Fraude, perte de revenus, exposition de logique métier

## Actions

- **Correction** : 
  - **URGENT** : Supprimer tous les fichiers `.bak` du FTP public
  - Sanitiser les null bytes (`%00`, `\0`, `%2500`)
  - Validation stricte des extensions après décodage URL
  - Stocker les backups dans un emplacement sécurisé (hors web root)
  - Whitelist stricte des fichiers téléchargeables
  
- **Prévention** : 
  - **Jamais de backups dans les répertoires publics**
  - Stockage backups : serveur séparé, accès restreint
  - Input sanitization systématique (null bytes)
  - Validation multi-couches :
    1. Sanitization
    2. Décodage URL complet
    3. Vérification extension réelle
    4. Whitelist
  - Rotation et suppression automatique des vieux backups
  - Chiffrement des backups sensibles
  - Monitoring des accès aux fichiers sensibles
  - Tests de sécurité réguliers sur FTP

## Conclusion

- Compétences acquises : Exploitation de Poison Null Byte pour accéder à un backup sensible (`coupon_2013.md.bak`) et compréhension critique que les fichiers de backup ne doivent JAMAIS être dans des répertoires publics.