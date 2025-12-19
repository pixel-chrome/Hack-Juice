# Forged Coupon

- **Catégorie** : Cryptographic Issues
- **Difficulté** : 6
- **Tags** : Weak Cryptography, Information Disclosure, Z85/ASCII85

## Méthodologie

1. Découverte du fichier de coupons
   - Technique : File Enumeration
   - Fichier trouvé : `coupons_2013.md.bak` (dans fichiers oubliés)
   - Accès : Manipulation d'URL avec `%25%30%30.md` ou `%2500.md`

2. Analyse d'un coupon exemple
   - Coupon chiffré : `mNYS#gC7sn`
   - Observation : Format non standard

3. Identification de l'algorithme de chiffrement
   - Source : Fichier `package.json.bak`
   - Information trouvée : Mention de "z85"
   - Algorithme : ASCII85 (Z85 variant)

4. Déchiffrement du coupon
   - Résultat décodé : `FEB13-10`
   - Pattern identifié : `[MOIS][ANNÉE]-[POURCENTAGE]`

5. Forgery de coupons personnalisés
   - Construction : `DEC25-99` (Décembre 2025, 99% de réduction)
   - Chiffrement Z85 : `l}6D#h7Z*G`
   - Résultat : Coupon valide avec réduction arbitraire

## Vulnérabilité

- **Type** : Cryptographic Issues + Insecure Design
- **Composant affecté** : Backend - Système de validation de coupons
- **Sévérité** : Critique
- **Cause** : 
  - Algorithme de chiffrement faible et déterministe
  - Pas d'authentification cryptographique (HMAC/signature)
  - Pattern prévisible et facilement forgeable
  - Exposition des fichiers de configuration et archives

## Risques

- Génération de coupons de réduction arbitraires
- Perte financière directe (99% de réduction)
- Abus du système de promotion
  - Partage massif de coupons frauduleux
- Impact métier : Pertes financières majeures, fraude à grande échelle

## Actions

- **Correction** : 
  - Utiliser des codes aléatoires cryptographiquement sécurisés
  - Implémenter une signature HMAC avec clé secrète
  - Stocker les coupons en base de données avec validation côté serveur
  - Ne jamais exposer les fichiers de configuration ou archives
  - Invalider tous les anciens coupons prédictibles
  
- **Prévention** : 
  - Ne jamais utiliser de chiffrement déterministe pour les tokens
  - Implémenter une validation stricte côté serveur
  - Logger toutes les utilisations de coupons
  - Limiter l'utilisation par utilisateur/IP
  - Monitorer les patterns d'utilisation anormaux
  - Réaliser des audits de sécurité réguliers

## Conclusion

- Compétences acquises : Reverse engineering de systèmes cryptographiques faibles et compréhension des risques liés à l'utilisation d'algorithmes déterministes pour la génération de tokens sensibles.
