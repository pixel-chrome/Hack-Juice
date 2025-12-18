# Forgotten Developer Backup

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 4
- **Tags** : Poison Null Byte, File Access, Backup Files

## Méthodologie

1. Tentative de téléchargement d'un fichier backup
   - URL : `https://ctf.juice.cyber.epitest.eu/#/`
   - Fichier cible : `package-lock.json.bak`
   - Type : Backup potentiellement oublié par un développeur

2. Problème : Extension .bak bloquée
   - Observation : Type de fichier non autorisé

3. Exploitation du Poison Null Byte
   - Technique : Null Byte Injection
   - Tentative 1 : Ajouter `%00.md` pour tronquer l'extension
   - Problème : Erreur 400 (Bad Request) - problème d'encodage

4. Double encodage URL
   - Solution : Convertir `%00` en URL-encoded
   - `%00` → `%25%30%30`
   - URL finale : `...package-lock.json.bak%2500.md`
   - Alternative : `%2500.pdf` fonctionne aussi

5. Résultat : Fichier téléchargé avec succès

## Vulnérabilité

- **Type** : Sensitive Data Exposure + Improper Input Validation
- **Composant affecté** : File Download - Extension Validation
- **Sévérité** : Élevé
- **Cause** : 
  - Fichiers de backup exposés publiquement
  - Validation d'extension bypassable via Poison Null Byte
  - Mauvais nettoyage des fichiers de développement

## Risques

- Exposition de fichiers de configuration et dépendances
- Fuite d'informations sur la stack technique
- Révélation de versions de packages (vulnérabilités connues)
- Accès à du code ou configuration sensible
- Impact métier : Facilitation d'attaques ciblées, exposition de vulnérabilités

## Actions

- **Correction** : 
  - Supprimer tous les fichiers .bak du serveur de production
  - Valider les extensions côté serveur (pas de null byte)
  - Sanitiser les inputs (supprimer les null bytes)
  - Utiliser un .gitignore approprié
  
- **Prévention** : 
  - Auditer régulièrement les fichiers en production
  - Automatiser le nettoyage des fichiers de dev/backup
  - CI/CD checks pour détecter les fichiers sensibles
  - Formation sur les bonnes pratiques de déploiement
  - Ne jamais committer de fichiers .bak

## Conclusion

- Compétences acquises : Exploitation de Poison Null Byte pour bypasser la validation d'extensions et accéder à des fichiers backup, démontrant l'importance du nettoyage rigoureux des environnements de production.

