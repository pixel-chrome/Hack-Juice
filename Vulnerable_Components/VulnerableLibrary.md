# Vulnerable Library

- **Catégorie** : Vulnerable Components
- **Difficulté** : 4
- **Tags** : CVE, Multiple Vulnerable Packages, Security Audit

## Méthodologie

1. Recherche de bibliothèques vulnérables
   - Source : `package.json.bak`
   - Action : Identifier toutes les versions suspectes/obsolètes

2. Analyse des dépendances vulnérables
   - Scan des versions avec CVE connus
   - Comparaison avec bases de données de vulnérabilités

3. Liste des packages vulnérables identifiés
   ```
   "marsdb": "~0.6"
   "express-jwt": "0.1.3"
   "js-yaml": "3.10"
   "sequelize": "~4"
   "sanitize-html": "1.4.2"
   ```

4. Principales vulnérabilités
   - **sanitize-html 1.4.2** : CVE-2017-16016 (XSS Bypass)
   - **js-yaml 3.10** : CVE-2017-18214 (Code Execution)
   - **express-jwt 0.1.3** : Multiple CVE (Authentication Bypass)
   - **sequelize ~4** : CVE-2019-10748 (SQL Injection)
   - **marsdb ~0.6** : Obsolète, non maintenu

5. Validation
   - Action : Envoyer la liste complète aux développeurs via réclamation
   - Résultat : Challenge validé

## Vulnérabilité

- **Type** : Multiple Vulnerable Libraries with Known CVEs
- **Composants affectés** : 5+ packages critiques
- **Sévérité** : Critique
- **CVE majeurs** : 
  - CVE-2017-16016 (sanitize-html - XSS)
  - CVE-2017-18214 (js-yaml - RCE)
  - CVE-2019-10748 (sequelize - SQLi)
- **Cause** : 
  - Dépendances extrêmement obsolètes
  - Absence de maintenance
  - Multiples vulnérabilités critiques non patchées

## Risques

- **Cross-Site Scripting (XSS)** via sanitize-html
- **Remote Code Execution (RCE)** via js-yaml
- **SQL Injection** via sequelize
- **Authentication Bypass** via express-jwt
- Compromission complète de l'application
- Impact métier : Breach totale, RCE, vol de base de données, perte complète de sécurité

## Actions

- **Correction** : 
  - **CRITIQUE URGENT** : Mettre à jour TOUTES ces bibliothèques
    - sanitize-html : ≥2.x (dernière stable)
    - js-yaml : ≥4.x (safe load par défaut)
    - express-jwt : ≥6.x minimum
    - sequelize : ≥6.x
    - marsdb : Remplacer par alternative maintenue
  - Audit complet de sécurité post-update
  - Scanner les données pour compromission
  
- **Prévention** : 
  - **Automated dependency scanning** dans CI/CD obligatoire
  - `npm audit` / `yarn audit` en pre-commit hooks
  - Outils : Snyk, Dependabot, Renovate, OWASP Dependency-Check
  - Politique de mise à jour mensuelle minimum
  - Monitoring des CVE pour toutes les dépendances
  - Bloquer les builds avec vulnérabilités critiques
  - Code review des updates de dépendances
  - Ne JAMAIS exposer package.json.bak
  - Documentation des raisons d'utiliser versions spécifiques

## Conclusion

- Compétences acquises : Audit de sécurité de dépendances multiples avec identification de CVE critiques (XSS, RCE, SQLi) et compréhension de l'importance vitale de maintenir les bibliothèques à jour.