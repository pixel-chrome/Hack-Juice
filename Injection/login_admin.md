# Login Admin

- **Catégorie** : Injection - SQL Injection
- **Difficulté** : 3
- **Tags** : SQL Injection, Authentication Bypass, Comment Injection

## Méthodologie

1. Identification du compte cible
   - Email : `admin@juice-sh.op`
   - Objectif : Se connecter sans connaître le mot de passe

2. Exploitation via SQL Injection
   - Technique : SQL Comment Injection
   - Payload : `admin@juice-sh.op'--`
   - Mécanisme : 
     - Le `'` ferme la chaîne de l'email
     - Le `--` commente le reste de la requête SQL (notamment la vérification du mot de passe)
   - Résultat : Connexion réussie en tant qu'admin sans mot de passe

## Vulnérabilité

- **Type** : SQL Injection - Authentication Bypass
- **Composant affecté** : Backend - Endpoint de login
- **Sévérité** : Critique
- **Cause** : 
  - Absence de requêtes préparées (Prepared Statements)
  - Concaténation directe de l'input utilisateur dans la requête SQL
  - Requête SQL vulnérable probable :
    ```sql
    SELECT * FROM Users WHERE email = '$email' AND password = '$password'
    ```
    Devient :
    ```sql
    SELECT * FROM Users WHERE email = 'admin@juice-sh.op'--' AND password = '...'
    ```

## Risques

- Bypass complet de l'authentification
- Accès admin sans credentials
- Compromission totale du système
- Escalade de privilèges immédiate
- Accès à toutes les fonctionnalités administratives
- Impact métier : Prise de contrôle totale, violation de données, responsabilité légale

## Actions

- **Correction** : 
  - **URGENT** : Utiliser des Prepared Statements/Parameterized Queries
  - Ne JAMAIS concaténer l'input utilisateur dans les requêtes SQL
  - Implémenter un ORM sécurisé (Sequelize, Prisma, TypeORM)
  - Valider et sanitiser tous les inputs
  - Implémenter un rate limiting strict sur le login
  
- **Prévention** : 
  - Authentification multi-facteurs (MFA) obligatoire pour les admins
  - WAF avec règles anti-SQL injection
  - Monitoring et alertes sur les tentatives de login admin
  - Tests de sécurité automatisés (SQLMap, Burp Scanner)
  - Formation des développeurs sur OWASP Top 10
  - Code reviews systématiques
  - Logger toutes les tentatives d'injection

## Conclusion

- Compétences acquises : Exploitation classique de SQL Injection pour bypass d'authentification via comment injection, démontrant l'importance critique des requêtes préparées.
