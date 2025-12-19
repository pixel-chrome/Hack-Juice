# Upload Size

- **Catégorie** : Improper Input Validation
- **Difficulté** : 3
- **Tags** : File Upload, Size Validation Bypass, Client-Side Bypass

## Méthodologie

1. Upload d'un fichier valide
   - Fichier : PDF de taille acceptable
   - Action : Upload normal du fichier

2. Interception de la requête
   - Technique : Man-in-the-middle
   - Outils : Burp Suite
   - Observation : Le fichier est encodé en Base64

3. Remplacement par un fichier plus volumineux
   - Technique : Content Substitution
   - Action : Remplacer le contenu Base64 par celui d'un PDF plus grand (également en Base64)
   - Résultat : Fichier volumineux accepté malgré les restrictions

## Vulnérabilité

- **Type** : Improper Input Validation - Client-Side Size Check Only
- **Composant affecté** : Backend - Endpoint d'upload de fichiers
- **Sévérité** : Moyen
- **Cause** : 
  - Validation de taille côté client uniquement
  - Absence de vérification de taille côté serveur
  - Pas de limite stricte enforced backend

## Risques

- Upload de fichiers volumineux dépassant les limites
- Saturation de l'espace de stockage (DoS)
- Surcharge des ressources serveur
- Coûts de stockage excessifs
- Potentiel pour attaques par épuisement de ressources
- Impact métier : Coûts d'infrastructure, dégradation de performance, DoS

## Actions

- **Correction** : 
  - Implémenter une validation stricte de taille côté serveur
  - Définir une limite maximale en bytes (ex: 5MB)
  - Rejeter les fichiers dépassant la limite avant traitement
  - Valider la taille réelle, pas celle déclarée
  - Utiliser des middlewares de limitation (multer, busboy, etc.)
  
- **Prévention** : 
  - Double validation : client (UX) + serveur (sécurité)
  - Quotas de stockage par utilisateur
  - Monitoring de l'utilisation du stockage
  - Alertes sur les uploads inhabituels
  - Compression automatique si applicable
  - Scanning antivirus des fichiers uploadés
  - Rate limiting sur les endpoints d'upload

## Conclusion

- Compétences acquises : Bypass de validation de taille côté client et compréhension de l'importance des contrôles de ressources côté serveur.
