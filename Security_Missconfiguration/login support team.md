# Login Support Team

- **Catégorie** : Security Misconfiguration / Sensitive Data Exposure
- **Difficulté** : 5
- **Tags** : KeePass, Password Cracking, File Exposure, John The Ripper

## Méthodologie

1. Découverte du fichier KeePass
   - Localisation : Répertoire FTP
   - Fichier : `.kdbx` (KeePass Password Safe database)
   - Type : Base de données chiffrée de stockage de mots de passe

2. Téléchargement du fichier
   - Méthode normale : Téléchargement direct
   - Alternative : Utilisation de Poison Null Byte (`%2500.md`) si nécessaire

3. Préparation pour le cracking
   - Outils requis :
     - **KeePass2** (Windows)
     - **KeePassXC** (portage Linux de KeePass Password Safe)
     - **John The Ripper** (outil de cracking)

4. Conversion du fichier
   - Action : Convertir le fichier .kdbx en format texte lisible par John
   - Outil : keepass2john (utilitaire de conversion)

5. Cracking du mot de passe maître
   - Technique : Brute force / Dictionary attack
   - Outil : John The Ripper
   - Cible : Hash du master password
   - Note : Nécessite la clé maîtresse qui a permis le hashage

## Vulnérabilité

- **Type** : Security Misconfiguration + Sensitive Data Exposure
- **Composant affecté** : FTP - Stockage de fichiers
- **Sévérité** : Critique
- **Cause** : 
  - Base de données de mots de passe exposée publiquement
  - Fichiers sensibles accessibles sans authentification
  - Mauvaise configuration du FTP
  - Mot de passe maître potentiellement faible

## Risques

- **Exposition de la base de données de mots de passe de support**
- Accès à tous les credentials du support team
- Compromission des comptes privilégiés
- Accès non autorisé aux systèmes internes
- Impact métier : Violation massive, compromission totale du support, responsabilité légale

## Actions

- **Correction** : 
  - **URGENT** : Retirer immédiatement le fichier .kdbx du FTP
  - Restreindre l'accès au FTP (authentification forte)
  - Changer tous les mots de passe du support team
  - Utiliser un gestionnaire de mots de passe centralisé sécurisé
  - Auditer tous les accès récents
  
- **Prévention** : 
  - Ne JAMAIS stocker de fichiers de credentials sur des serveurs accessibles
  - Utiliser des solutions d'entreprise (Vault, 1Password Teams)
  - Chiffrement supplémentaire pour les fichiers sensibles
  - Audits réguliers des fichiers exposés
  - Principe du moindre privilège
  - Rotation régulière des mots de passe
  - MFA obligatoire pour les comptes support

## Conclusion

- Compétences acquises : Extraction et cracking d'une base KeePass exposée, démontrant la criticité de ne jamais exposer de fichiers de credentials et l'importance d'utiliser des master passwords forts. 
