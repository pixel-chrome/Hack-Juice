# Frontend Typosquatting

- **Catégorie** : Vulnerable Components
- **Difficulté** : 4
- **Tags** : Typosquatting, Supply Chain Attack, NPM Security

## Méthodologie

1. Recherche des dépendances frontend
   - URL : `https://ctf.juice.cyber.epitest.eu/3rdpartylicenses.txt`
   - Action : Accéder à la liste des licences tierces

2. Analyse des dépendances
   - Action : Chercher des packages suspects
   - Observation : Comparaison avec les noms légitimes

3. Identification du package typosquatté
   - Package légitime : `ngx-cookie` (correct)
   - Package typosquatté trouvé : **`ngy-cookie`** (malveillant)
   - Différence : `ngx` → `ngy` (typo)

4. Validation
   - Action : Soumettre `ngy-cookie` comme réponse
   - Résultat : Challenge validé

## Vulnérabilité

- **Type** : Vulnerable Components - Typosquatting
- **Composant affecté** : Frontend Dependencies - NPM Packages
- **Sévérité** : Critique
- **Cause** : 
  - Installation d'un package typosquatté (faute de frappe)
  - Absence de vérification des dépendances
  - Pas de scanning de sécurité des packages

## Risques

- **Supply Chain Attack**
- Exécution de code malveillant dans l'application
- Vol de données utilisateurs
- Injection de backdoors
- Compromission complète de l'application frontend
- Impact métier : Breach massive, malware distribution, perte totale de confiance

## Actions

- **Correction** : 
  - **URGENT** : Remplacer `ngy-cookie` par `ngx-cookie`
  - Auditer toutes les dépendances installées
  - Vérifier les checksums et signatures
  - Scanner avec `npm audit` ou `snyk`
  
- **Prévention** : 
  - Utiliser `npm audit` / `yarn audit` systématiquement
  - Lock files (package-lock.json) sous contrôle de version
  - Code review des ajouts de dépendances
  - Utiliser des outils comme Snyk, Dependabot
  - Vérifier les noms de packages avant installation
  - Maintenir les dépendances à jour
  - Utiliser des registries privés pour les packages critiques

## Conclusion

- Compétences acquises : Identification de typosquatting dans les dépendances et compréhension critique des risques de supply chain attacks via packages NPM malveillants.