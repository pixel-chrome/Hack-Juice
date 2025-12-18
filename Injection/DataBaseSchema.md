# Database Schema

- **Catégorie** : Injection - SQL Injection
- **Difficulté** : 4
- **Tags** : SQL Injection, UNION-based, Information Disclosure, Schema Extraction

## Méthodologie

1. Identification d'un point d'injection
   - Endpoint : `/rest/products/search?q=`
   - Action : Effectuer une recherche normale (ex: "banana")

2. Test d'injection SQL
   - Payload initial : `'))`
   - Objectif : Sortir de la requête SQL et détecter une vulnérabilité
   - Observation : Erreur ou comportement différent confirmant l'injection

3. Détermination du nombre de colonnes
   - Technique : Brute force avec UNION SELECT
   - Payloads testés : `UNION SELECT 1,2,3...` jusqu'à trouver le bon nombre
   - Résultat : 9 colonnes nécessaires

4. Extraction du schéma de la base de données
   - Technique : UNION-based SQL Injection
   - Payload final :
   ```
   banana'))UNION SELECT sql,2,3,4,5,6,7,8,9 FROM sqlite_master--
   ```
   - URL encodée :
   ```
   GET /rest/products/search?q=banana'))UNION%20SELECT%20sql,2,3,4,5,6,7,8,9%20FROM%20sqlite_master--
   ```
   - Note : `%20` = espace URL-encodé
   - Résultat : Récupération de tout le schéma de la base SQLite

## Vulnérabilité

- **Type** : SQL Injection (UNION-based)
- **Composant affecté** : API - Endpoint de recherche de produits
- **Sévérité** : Critique
- **Cause** : 
  - Absence de requêtes préparées (Prepared Statements)
  - Concaténation directe de l'input utilisateur dans la requête SQL
  - Pas de validation ou sanitisation des paramètres

## Risques

- Extraction complète du schéma de la base de données
- Révélation de la structure des tables
- Facilite d'autres attaques (exfiltration de données)
- Compréhension totale de l'architecture de données
- Impact métier : Violation de confidentialité, facilitation d'attaques avancées, perte d'IP

## Actions

- **Correction** : 
  - **URGENT** : Utiliser des Prepared Statements/Parameterized Queries
  - Implémenter un ORM sécurisé (Sequelize, TypeORM, etc.)
  - Ne JAMAIS concaténer l'input utilisateur dans les requêtes SQL
  - Valider et sanitiser tous les inputs
  - Principe du moindre privilège pour les comptes DB
  
- **Prévention** : 
  - Code reviews systématiques
  - SAST/DAST tools (SQLMap, Burp Scanner)
  - Tests de sécurité réguliers
  - Formation des développeurs sur OWASP Top 10
  - WAF (Web Application Firewall) configuré
  - Monitoring des requêtes suspectes
  - Limiter les erreurs SQL exposées au client

## Conclusion

- Compétences acquises : Maîtrise de l'exploitation UNION-based SQL Injection pour extraire le schéma complet d'une base de données, démontrant la criticité de l'utilisation de requêtes préparées.

