# Easter Egg

- **Catégorie** : Broken Access Control / Security through Obscurity
- **Difficulté** : 3
- **Tags** : File Access, Cryptography, Base64, ROT13

## Méthodologie

1. Accès au répertoire FTP
   - Technique : Énumération de fichiers
   - Outils : Navigateur, URL manipulation
   - Action : Naviguer vers `/ftp`

2. Manipulation de l'extension de fichier
   - Action : Changer l'extension de `eastere.gg` en `.md`
   - Observation clé : Le serveur expose des fichiers avec des extensions non standard

3. Décodage Base64
   - Texte encodé trouvé : `L2d1ci9xcmlmL25lci9mYi9zaGFhbC9ndXJsL3V2cS9uYS9ybmZncmUvcnR0L2p2Z3V2YS9ndXIvcm5mZ3JlL3J0dA==`
   - Résultat décodé : `/gur/qrif/ner/fb/shaal/gurl/uvq/na/rnfgre/rtt/jvguva/gur/rnfgre/rtt`

4. Déchiffrement ROT13 (César avec 13 rotations)
   - Résultat final : `/the/devs/are/so/funny/they/hid/an/easter/egg/within/the/easter/egg`

## Vulnérabilité

- **Type** : Broken Access Control + Security through Obscurity
- **Composant affecté** : Backend - Stockage de fichiers
- **Sévérité** : Faible
- **Cause** : Fichiers sensibles accessibles publiquement, sécurité basée uniquement sur l'obscurité

## Risques

- Exposition de fichiers et répertoires non sécurisés
- Fuite d'informations par énumération de fichiers
- Révélation de la structure interne du serveur
- Impact métier : Potentielle divulgation d'informations sensibles

## Actions

- **Correction** : 
  - Restreindre l'accès au répertoire FTP avec authentification
  - Implémenter une liste blanche des extensions autorisées
  - Désactiver le listing de répertoires
  
- **Prévention** : 
  - Ne jamais compter sur l'obscurité comme mesure de sécurité
  - Auditer régulièrement les fichiers exposés publiquement
  - Utiliser des contrôles d'accès appropriés (ACL)
  - Segmenter les données sensibles des données publiques

## Conclusion

- Compétences acquises : Maîtrise du déchiffrement multi-couches (Base64 + ROT13) et compréhension des risques liés à l'exposition de fichiers non protégés.
