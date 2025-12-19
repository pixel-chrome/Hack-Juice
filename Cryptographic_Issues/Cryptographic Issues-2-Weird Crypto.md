# Weird Crypto

- **Catégorie** : Cryptographic Issues
- **Difficulté** : 2
- **Tags** : JWT, Weak Hashing, MD5, Information Disclosure

## Méthodologie

1. Récupération du JWT
   - Technique : Session Analysis
   - Token récupéré :
   ```
   eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJzdGF0dXMiOiJzdWNjZXNzIiwiZGF0YSI6eyJpZCI6MSwidXNlcm5hbWUiOiIiLCJlbWFpbCI6ImFkbWluQGp1aWNlLXNoLm9wIiwicGFzc3dvcmQiOiIwMTkyMDIzYTdiYmQ3MzI1MDUxNmYwNjlkZjE4YjUwMCIsInJvbGUiOiJhZG1pbiIsImRlbHV4ZVRva2VuIjoiIiwibGFzdExvZ2luSXAiOiIxMC4yNDAuMTAzLjkiLCJwcm9maWxlSW1hZ2UiOiJhc3NldHMvcHVibGljL2ltYWdlcy91cGxvYWRzL2RlZmF1bHRBZG1pbi5wbmciLCJ0b3RwU2VjcmV0IjoiIiwiaXNBY3RpdmUiOnRydWUsImNyZWF0ZWRBdCI6IjIwMjUtMTItMTEgMTE6NTc6MzcuMzg2ICswMDowMCIsInVwZGF0ZWRBdCI6IjIwMjUtMTItMTEgMTI6MDM6NTguNDg0ICswMDowMCIsImRlbGV0ZWRBdCI6bnVsbH0sImlhdCI6MTc2NTQ2NzU5OH0.CijChnQzOUOYz8PdvFkFCcrQa5M79Wgww408P8S1SQnvyyplSoQ0LxTCh_vPIs7m0LhjRUHKMgptSG7YofI3e-8jDVrUvNI0GyWFd8P5VrAC0kdpAKQrdFlS0IJQMVb9Zn4PfnGALAOiX_lI4CHHy7pqNzIVeK8WwX2rOROE9aI
   ```

2. Décodage du JWT
   - Technique : Base64 decode du payload
   - Outils : jwt.io ou décodeur base64
   - Informations exposées dans le payload :
     - `"email":"admin@juice-sh.op"`
     - `"password":"0192023a7bbd73250516f069df18b500"`
     - `"role":"admin"`
     - Et autres données sensibles

3. Identification de l'algorithme de hash
   - Hash trouvé : `0192023a7bbd73250516f069df18b500`
   - Format : 32 caractères hexadécimaux
   - Algorithme identifié : **MD5** (en cherchant sur internet)

4. Exploitation
   - Action : Déchiffrement du hash MD5 (rainbow tables, cracking)
   - Utilisation : Authentification avec le mot de passe cracké

## Vulnérabilité

- **Type** : Cryptographic Issues - Multiple Vulnerabilities
- **Composant affecté** : Backend - Authentification et JWT
- **Sévérité** : Critique
- **Cause** : 
  - **MD5 pour hasher les mots de passe** (obsolète et cassé depuis 2004)
  - **Exposition du hash dans le JWT** (violation de principe)
  - **Divulgation d'informations sensibles dans le JWT**
  - Absence de salage visible

## Risques

- Cracking facile des mots de passe (MD5 via rainbow tables)
- Exposition complète des données utilisateur dans le token
- Compromission de tous les comptes (admin inclus)
- Usurpation d'identité via replay d'informations
- Impact métier : Violation massive de données, perte totale de confiance, responsabilité légale

## Actions

- **Correction** : 
  - **URGENT** : Migrer vers bcrypt, Argon2 ou PBKDF2 pour les mots de passe
  - Ne JAMAIS inclure de hash de mot de passe dans un JWT
  - Minimiser les données dans le JWT (principe du moindre privilège)
  - Implémenter un salt unique par utilisateur
  - Invalider tous les tokens existants
  - Forcer un reset de tous les mots de passe
  
- **Prévention** : 
  - Utiliser des algorithmes de hashing modernes (Argon2id recommandé)
  - Ne jamais utiliser MD5 ou SHA1 pour les mots de passe
  - JWT doit contenir uniquement : userID, rôle, timestamps
  - Implémenter une rotation régulière des secrets JWT
  - Audits de sécurité réguliers du code crypto
  - Formation des développeurs sur la cryptographie

## Conclusion

- Compétences acquises : Analyse de JWT, identification de hashing faible (MD5) et compréhension critique de l'importance d'utiliser des algorithmes cryptographiques modernes et de ne jamais exposer de secrets.