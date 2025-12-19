# Login Bjoern

- **Catégorie** : Broken Authentication
- **Difficulté** : 4
- **Tags** : Code Analysis, Password Algorithm, Base64, Reverse Engineering

## Méthodologie

1. Analyse du code source
   - Fichier : `main.js`
   - Action : Rechercher "authLogin"
   - Découverte : Algorithme de mot de passe

2. Code trouvé
   ```javascript
   password: btoa(e.email.split('').reverse().join(''))
   ```

3. Compréhension de l'algorithme
   - **Étape 1** : Prendre l'email de l'utilisateur
   - **Étape 2** : `split('')` - Séparer en caractères
   - **Étape 3** : `reverse()` - Inverser l'ordre des caractères
   - **Étape 4** : `join('')` - Rejoindre en string
   - **Étape 5** : `btoa()` - Encoder en Base64

4. Application pour Bjoern
   - Email : `bjoern.kimminich@gmail.com`
   - Après reverse : `moc.liamg@hcinimmik.nreojb`
   - Après Base64 : `bW9jLmxpYW1nQGhjaW5pbW1pay5ucmVvamI=`

5. Connexion
   - Email : `bjoern.kimminich@gmail.com`
   - Password : `bW9jLmxpYW1nQGhjaW5pbW1pay5ucmVvamI=`
   - Résultat : Connexion réussie

## Vulnérabilité

- **Type** : Broken Authentication - Predictable Password Algorithm
- **Composant affecté** : Authentication System
- **Sévérité** : Critique
- **CWE** : CWE-798 (Use of Hard-coded Credentials) + CWE-916 (Use of Password Hash With Insufficient Computational Effort)
- **Cause** : 
  - Algorithme de mot de passe prévisible
  - Code client-side exposé dans `main.js`
  - Mot de passe dérivé de l'email (information publique)
  - Aucun salage, algorithme trivial

## Risques

- **Compromission de tous les comptes** dont l'email est connu
- Takeover d'administrateur (Bjoern)
- Escalade de privilèges
- Accès à toutes les données du système
- Impact métier : Breach complète, compromission totale de la plateforme

## Actions

- **Correction** : 
  - **CRITIQUE** : Implémenter un système d'authentification sécurisé
  - Utiliser bcrypt/Argon2 pour hasher les mots de passe
  - JAMAIS dériver le mot de passe d'informations publiques
  - Authentification côté serveur uniquement
  - Ne JAMAIS exposer la logique d'authentification côté client
  
- **Prévention** : 
  - **Hashing sécurisé** : bcrypt, Argon2, PBKDF2
  - Salt unique par utilisateur
  - Politique de mot de passe forte
  - MFA (Multi-Factor Authentication)
  - Rate limiting sur les tentatives de login
  - Account lockout après échecs répétés
  - Pas de logique sensible côté client
  - Code reviews de sécurité
  - Tests de pénétration réguliers
  - Ne jamais exposer d'algorithmes dans le JS client

## Conclusion

- Compétences acquises : Reverse engineering d'algorithme de mot de passe exposé côté client (email reversed + Base64) et compréhension critique que TOUTE logique d'authentification doit être côté serveur avec hashing cryptographique fort.