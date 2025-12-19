# Premium Paywall

- **Catégorie** : Cryptographic Issues
- **Difficulté** : 6
- **Tags** : Encryption Key Exposure, AES Decryption, Hidden Content

## Méthodologie

1. Découverte des clés de chiffrement
   - URL : `/encryptionkeys`
   - Action : Accéder à cette URL cachée
   - Découverte : Fichiers de clés disponibles, dont **`premium.key`**

2. Récupération de la clé
   - Fichier : `premium.key`
   - Contenu : Clé de chiffrement exposée
   - Clé décodée : `1337133713371337.EA99A61D92D2955B1E9285B55BF2AD42`

3. Recherche du contenu chiffré
   - Localisation : Code source HTML
   - Contenu chiffré trouvé :
   ```html
   IvLuRfBJYlmStf9XfL6ckJFngyd9LfV1JaaN/KRTPQPidTuJ7FR+D/nkWJUF+0xUF07CeCeqYfxq+OJVVa0gNbqgYkUNvn//UbE7e95C+6e+7GtdpqJ8mqm4WcPvUGIUxmGLTTAC2+G9UuFCD1DUjg==
   ```

4. Déchiffrement
   - Outil : Convertisseur en ligne (AES decryption)
   - Clé utilisée : `1337133713371337.EA99A61D92D2955B1E9285B55BF2AD42`
   - Données : encodé en Base64

5. Contenu déchiffré
   - URL révélée :
   ```
   this/page/is/hidden/behind/an/incredibly/high/paywall/that/could/only/be/unlocked/by/sending/1btc/to/us
   ```

6. Accès au contenu premium
   - URL complète : `/{contenu-déchiffré}`
   - Résultat : Accès au contenu payant sans paiement
   - Challenge validé

## Vulnérabilité

- **Type** : Cryptographic Issues - Key Exposure + Insecure Encryption
- **Composants affectés** : 
  - `/encryptionkeys` endpoint (exposition de clés)
  - Premium content protection (chiffrement client-side)
- **Sévérité** : Critique
- **CWE** : CWE-321 (Use of Hard-coded Cryptographic Key) + CWE-311 (Missing Encryption)
- **Cause** : 
  - Clés de chiffrement exposées publiquement
  - Chiffrement côté client (réversible)
  - Contenu "protégé" présent dans le HTML
  - Pas de vérification côté serveur du paiement

## Risques

- **Bypass complet du paywall**
- Accès gratuit au contenu premium
- Perte de revenus
- Exposition de toutes les données "protégées" par ce système
- Réutilisation des clés pour déchiffrer d'autres contenus
- Impact métier : Perte de revenus critiques, modèle économique compromis

## Actions

- **Correction** : 
  - **CRITIQUE** : Ne JAMAIS exposer les clés de chiffrement
  - Supprimer `/encryptionkeys` immédiatement
  - Implémenter un vrai système d'authentification/autorisation côté serveur
  - Ne pas inclure le contenu premium dans le HTML
  - Vérifier le statut de paiement côté serveur avant de servir le contenu
  - Sessions utilisateur avec vérification des droits d'accès
  
- **Prévention** : 
  - **Autorisation côté serveur** pour tout contenu payant
  - Ne JAMAIS faire de "security by obscurity" côté client
  - Pas de chiffrement client-side pour la protection d'accès
  - Architecture serveur :
    - Vérification du paiement en base de données
    - Session utilisateur authentifiée
    - Content gating côté backend
  - Rotation des clés de chiffrement si utilisées
  - Audit de sécurité sur tous les endpoints
  - Ne jamais inclure de contenu sensible dans le code client
  - Tests de pénétration réguliers

## Conclusion

- Compétences acquises : Exploitation d'exposition de clés de chiffrement (`/encryptionkeys`) pour déchiffrer du contenu premium et compréhension critique que la sécurité côté client n'existe pas - toute protection d'accès doit être côté serveur.