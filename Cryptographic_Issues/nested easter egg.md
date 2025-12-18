# Nested Easter Egg

- **Catégorie** : Cryptographic Issues / Security through Obscurity
- **Difficulté** : 3
- **Tags** : Multi-layer Decryption, Base64, ROT13, File Access

## Méthodologie

1. Accès au répertoire FTP
   - Technique : File Enumeration
   - Action : Naviguer vers `/ftp`

2. Manipulation de l'extension de fichier
   - Fichier cible : `eastere.gg`
   - Action : Changer l'extension en `.md` dans l'URL

3. Première couche de déchiffrement - Base64
   - Texte encodé trouvé : `L2d1ci9xcmlmL25lci9mYi9zaGFhbC9ndXJsL3V2cS9uYS9ybmZncmUvcnR0L2p2Z3V2YS9ndXIvcm5mZ3JlL3J0dA==`
   - Résultat décodé : `/gur/qrif/ner/fb/shaal/gurl/uvq/na/rnfgre/rtt/jvguva/gur/rnfgre/rtt`

4. Deuxième couche de déchiffrement - ROT13 (César)
   - Observation : Le texte semble encore chiffré
   - Technique : Chiffrement de César avec 13 rotations
   - Résultat final : `/the/devs/are/so/funny/they/hid/an/easter/egg/within/the/easter/egg`

## Vulnérabilité

- **Type** : Security through Obscurity + Broken Access Control
- **Composant affecté** : Backend - Stockage et accès aux fichiers
- **Sévérité** : Faible à Moyen
- **Cause** : 
  - Sécurité basée uniquement sur l'obscurité (multi-couches de chiffrement faible)
  - Fichiers sensibles accessibles sans authentification
  - Extensions de fichiers non standard exposées

## Risques

- Exposition d'informations cachées via énumération
- Fausse confiance dans le chiffrement multi-couches faible
- Révélation de la structure interne du système
- Potentiel pour cacher d'autres informations sensibles
- Impact métier : Divulgation d'informations, apprentissage de la structure interne

## Actions

- **Correction** : 
  - Implémenter une authentification pour l'accès aux fichiers sensibles
  - Ne pas se reposer sur l'obscurité comme mesure de sécurité
  - Utiliser un chiffrement fort si nécessaire (AES-256)
  - Restreindre l'accès au répertoire FTP
  
- **Prévention** : 
  - Principe : "Security through obscurity is not security"
  - Auditer régulièrement les fichiers exposés
  - Implémenter des contrôles d'accès appropriés (ACL)
  - Utiliser des algorithmes cryptographiques reconnus
  - Segmenter les données publiques et privées
  - Désactiver le listing de répertoires

## Conclusion

- Compétences acquises : Maîtrise du déchiffrement multi-couches (Base64 + ROT13) et compréhension que la sécurité par obscurité n'est pas une vraie sécurité.
