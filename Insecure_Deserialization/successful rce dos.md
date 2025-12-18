# Successful RCE DoS (ReDoS)

- **Catégorie** : Insecure Deserialization / Denial of Service
- **Difficulté** : 5
- **Tags** : ReDoS, Regular Expression DoS, Code Injection, Complexity Attack

## Méthodologie

1. Utilisation de la même faille que "Blocked RCE DoS"
   - Endpoint : API d'orders via `/api-docs`
   - Champ vulnérable : `orderLinesData`

2. Construction d'un payload ReDoS
   - Au lieu d'une boucle infinie (protégée), utiliser une regex catastrophique
   - Payload :
   ```javascript
   "orderLinesData": "/((a+)+)b/.test('aaaaaaaaaaaaaaaaaaaaaaaaaaaaa')"
   ```

3. Principe de l'attaque
   - Regex : `/((a+)+)b/`
   - String testée : 29 caractères 'a' (sans 'b' final)
   - Le moteur regex doit tester **toutes les combinaisons possibles** :
     - `(aaaaaaaaaaaaaaaaaaaaaaaaaaaa)(a)`
     - `(aaaaaaaaaaaaaaaaaaaaaaaaaa)(aa)`
     - `(aaaaaaaaaaaaaaaaaaaaaaaaaa)(a)(a)`
     - etc.
   - Complexité : **2^29 = 536 millions de combinaisons**

4. Résultat
   - Le serveur "plante" (timeout/crash)
   - Flag obtenu !

## Vulnérabilité

- **Type** : Insecure Deserialization + ReDoS (Regular Expression Denial of Service)
- **Composant affecté** : Backend - Moteur d'exécution JavaScript + Regex Engine
- **Sévérité** : Critique
- **Cause** : 
  - Exécution de code désérialisé non sanitisé
  - Absence de timeout sur l'exécution regex
  - Regex avec backtracking catastrophique
  - Pas de validation du type de données

## Risques

- **Denial of Service complet**
- Blocage du thread d'exécution
- Consommation CPU à 100%
- Indisponibilité du service
- Potentiel pour DDoS distribué
- Impact métier : Perte de service, perte de revenus, réputation endommagée

## Actions

- **Correction** : 
  - **CRITIQUE** : Ne JAMAIS exécuter/évaluer de code désérialisé
  - Valider strictement que `orderLinesData` est un array d'objets
  - Utiliser JSON Schema validation
  - Timeout strict sur toute exécution de code
  - Analyser les regex pour détecter le backtracking catastrophique
  - Utiliser des regex engines avec protection ReDoS (RE2)
  
- **Prévention** : 
  - Ne jamais utiliser `eval()` ou équivalent
  - Validation stricte des types de données
  - Linting des regex (safe-regex, rxxr2)
  - Timeout global sur les opérations
  - Sandboxing des exécutions
  - Monitoring CPU/temps d'exécution
  - Rate limiting agressif
  - WAF avec détection de patterns ReDoS

## Conclusion

- Compétences acquises : Exploitation de ReDoS (Regular Expression Denial of Service) via injection de regex catastrophique, démontrant les dangers de l'exécution de code non validé et du backtracking exponentiel.
