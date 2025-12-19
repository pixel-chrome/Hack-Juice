# Login Bender

- **Catégorie** : Injection
- **Difficulté** : 3
- **Tags** : SQL Injection, Authentication Bypass

## Méthodologie

1. Reconnaissance de la cible

   - Technique : OSINT sur le site
   - Objectif : Identifier l'email de Bender dans les commentaires du site
   - Résultat : `bender@juice-sh.op`

2. Exploitation de la vulnérabilité SQL Injection

   - Payload : `bender@juice-sh.op'--`
   - Mot de passe : N'importe quelle valeur (ex: `test123`)
   - Observation : Le `--` transforme le reste de la requête SQL en commentaire
   - Résultat : Bypass de la vérification du mot de passe

3. Mécanisme de l'attaque
   - Requête SQL normale :
   ```sql
   SELECT * FROM users WHERE email='bender@juice-sh.op' AND password='hash_du_mdp'
   ```
   - Requête SQL modifiée avec injection :
   ```sql
   SELECT * FROM users WHERE email='bender@juice-sh.op'--' AND password='hash_du_mdp'
   ```
   - Tout après `--` est commenté et ignoré
   - La vérification du mot de passe est complètement sautée
   - Connexion réussie sans connaître le mot de passe !

## Vulnérabilité

- **Type** : SQL Injection (Authentication Bypass)
- **Composant affecté** : Backend - Système d'authentification
- **Sévérité** : Élevé
- **Cause** :
  - Absence de requêtes préparées (prepared statements)
  - Concaténation directe des entrées utilisateur dans la requête SQL
  - Validation insuffisante des données d'entrée
  - Pas d'échappement des caractères spéciaux SQL

## Risques

- Accès non autorisé au compte utilisateur (usurpation d'identité)
- Exposition des données personnelles de Bender
- Possibilité d'effectuer des actions au nom de l'utilisateur compromis
- Potentiel d'escalade vers d'autres attaques SQL plus complexes
- Impact métier : Perte de confiance, non-conformité RGPD, réputation endommagée

## Actions

- **Correction** :
  - Utiliser des requêtes préparées (prepared statements) avec paramètres bindés
  - Exemple sécurisé :
  ```javascript
  const query = "SELECT * FROM users WHERE email = ? AND password = ?";
  db.query(query, [email, hashedPassword]);
  ```
  - Échapper tous les caractères spéciaux SQL
  - Implémenter une validation stricte du format d'email
- **Prévention** :
  - Utiliser un ORM (Object-Relational Mapping) qui gère automatiquement l'échappement
  - Implémenter une authentification multi-facteurs (MFA)
  - Logging et monitoring des tentatives de connexion suspectes
  - Rate limiting sur les endpoints d'authentification
  - WAF (Web Application Firewall) avec règles anti-injection
  - Tests de sécurité réguliers (pentests, audits de code)

## Conclusion

- Compétences acquises : Exploitation d'une SQL Injection via commentaire SQL (`--`) pour contourner l'authentification, démontrant l'importance critique des requêtes préparées pour toute interaction avec une base de données.
