# Kill Chatbot

- **Catégorie** : Vulnerable Components
- **Difficulté** : 5
- **Tags** : Code Injection, Chatbot Exploit, Prototype Pollution

## Méthodologie

1. Interaction avec le chatbot
   - Feature : Chat/Support bot

2. Injection de code malveillant
   - Payload :
   ```javascript
   test"); processQuery = function() { throw new Error(); }; users.addUser("x", "y
   ```

3. Mécanisme de l'attaque
   - Fermeture prématurée de la string : `test")`
   - Redéfinition de la fonction : `processQuery = function() { throw new Error(); };`
   - Ajout d'utilisateur pour compléter la syntaxe : `users.addUser("x", "y`

4. Résultat
   - Le chatbot plante/crash
   - Fonction `processQuery` compromise

## Vulnérabilité

- **Type** : Code Injection + Insecure Deserialization
- **Composant affecté** : Chatbot - Query Processing
- **Sévérité** : Critique
- **Cause** : 
  - Exécution de code utilisateur non sanitisé
  - Utilisation d'eval() ou équivalent
  - Pas de validation des inputs chatbot
  - Possibilité de redéfinir des fonctions

## Risques

- Crash du chatbot (DoS)
- Injection de code arbitraire
- Manipulation de la logique du chatbot
- Potentiel RCE selon l'environnement
- Impact métier : Indisponibilité du service, exploitation pour attaques avancées

## Actions

- **Correction** : 
  - **CRITIQUE** : Ne JAMAIS utiliser eval() sur les inputs utilisateur
  - Sanitiser tous les inputs du chatbot
  - Utiliser un parser sécurisé pour les commandes
  - Sandboxing de l'exécution du chatbot
  - Valider strictement les formats de requêtes
  
- **Prévention** : 
  - Architecture sécurisée pour les chatbots (NLU/NLP frameworks)
  - Isolation des processus
  - Rate limiting et monitoring
  - Tests de sécurité sur les inputs
  - Code reviews avec focus sur l'injection
  - Utiliser des frameworks chatbot sécurisés

## Conclusion

- Compétences acquises : Exploitation d'injection de code dans un chatbot pour crash/compromission et compréhension critique des dangers de l'exécution de code non sanitisé.
