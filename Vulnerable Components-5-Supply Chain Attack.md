# Supply Chain Attack

- **Catégorie** : Vulnerable Components
- **Difficulté** : 5
- **Tags** : Supply Chain Attack, Malicious Package, CVE-2018-3721

## Méthodologie

1. Recherche du package vulnérable
   - Source : `package.json.bak`
   - Action : Identifier les packages suspects

2. Recherche OSINT sur les supply chain attacks
   - Mots-clés : "supply chain attack npm"
   - Découverte : Package `eslint-scope` version 3.7.2 compromis

3. Recherche de documentation
   - Plateforme : GitHub
   - Issue trouvée : https://github.com/eslint/eslint-scope/issues/39
   - Incident : Juillet 2018 - Compte npm compromis

4. Contexte de l'attaque réelle
   - Package : **`eslint-scope`**
   - Version malveillante : `3.7.2`
   - CVE : CVE-2018-3721
   - Impact : Vol de tokens npm des développeurs

5. Validation
   - Action : Copier le lien GitHub et l'envoyer en réclamation
   - Résultat : Challenge validé

## Vulnérabilité

- **Type** : Supply Chain Attack - Compromised Package
- **Composant affecté** : eslint-scope v3.7.2
- **Sévérité** : Critique
- **CVE** : CVE-2018-3721
- **Cause** : 
  - Compte npm du mainteneur compromis
  - Injection de code malveillant (credential stealer)
  - Publication sur registre npm officiel

## Risques

- **Vol massif de tokens npm** de tous les développeurs utilisant le package
- Propagation automatique via `npm install`
- Compromission de milliers de projets downstream
- Backdoor potentiel dans applications en production
- Attaque de la chaîne CI/CD
- Impact écosystème : Des centaines de projets affectés
- Impact métier : Breach à échelle massive, compromission secrets, perte de confiance

## Actions

- **Correction** : 
  - **URGENT** : Révoquer TOUS les tokens npm sur machines ayant installé 3.7.2
  - Downgrade vers 3.7.1 ou upgrade vers ≥3.7.3
  - Audit complet des systèmes compromis
  - Scanner pour exfiltration de données
  - Rotation de tous les secrets potentiellement exposés
  
- **Prévention** : 
  - **2FA obligatoire** pour tous les comptes npm de mainteneurs
  - Monitoring des nouvelles versions avant installation
  - Lock files stricts (package-lock.json, yarn.lock)
  - Outils de scanning : Snyk, npm audit, Socket.dev
  - Software Bill of Materials (SBOM)
  - Registres privés/mirrors pour packages critiques
  - Vérification des signatures et checksums
  - CI/CD avec validation automatique des dépendances
  - Alertes sur changements de mainteneurs
  - Ne jamais exposer package.json.bak

## Conclusion

- Compétences acquises : Analyse d'une supply chain attack réelle majeure (eslint-scope CVE-2018-3721) via OSINT et compréhension critique de l'importance de la sécurité des comptes mainteneurs et de la validation des dépendances.