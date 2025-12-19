# Multiple Likes

- **Catégorie** : Broken Anti-Automation
- **Difficulté** : 6
- **Tags** : Race Condition, Concurrency, Rate Limiting Bypass

## Méthodologie

1. Interception de la requête POST de modification de review
   - Technique : Man-in-the-middle
   - Outils : Burp Suite
   - Action : Capturer la requête de like

2. Exploitation via Turbo Intruder
   - Technique : Race Condition Attack
   - Outils : Burp Suite + Extension Turbo Intruder
   - Avantage : Plus rapide que l'Intruder de base, script personnalisable

3. Script d'attaque par race condition
   ```python
   def queueRequests(target, wordlists):
       engine = RequestEngine(endpoint=target.endpoint,
                             concurrentConnections=50,
                             engine=Engine.THREADED)
       
       for i in range(50):
           engine.queue(target.req)

   def handleResponse(req, interesting):
       table.add(req)
   ```

4. Principe de l'exploitation
   - Envoi de 50 requêtes identiques simultanément
   - Observation clé : Le backend vérifie l'ID utilisateur de manière asynchrone
   - Résultat : Le compteur de likes augmente avant que la vérification ne bloque les requêtes (erreur 403)

## Vulnérabilité

- **Type** : Race Condition + Broken Anti-Automation
- **Composant affecté** : Backend - Endpoint de likes + Logic de validation
- **Sévérité** : Moyen
- **Cause** : 
  - Absence de protection contre les race conditions
  - Validation asynchrone non atomique
  - Pas de rate limiting efficace
  - Système non conçu pour gérer des workloads concurrents élevés

## Risques

- Manipulation artificielle des compteurs de likes
- Fausse popularité de produits ou reviews
- Distorsion des recommandations et classements
- Surcharge du serveur avec des requêtes concurrentes
- Impact métier : Perte de confiance, données analytiques erronées, manipulation marketing

## Actions

- **Correction** : 
  - Implémenter des transactions atomiques (ACID)
  - Utiliser des locks/mutex sur les opérations critiques
  - Ajouter un rate limiting strict (par IP et par utilisateur)
  - Implémenter un système de déduplication des requêtes
  - Utiliser un cache distribué avec TTL pour tracker les actions
  
- **Prévention** : 
  - Concevoir l'architecture pour gérer la concurrence
  - Utiliser des patterns comme idempotency keys
  - Implémenter un CAPTCHA ou challenge-response
  - Logger et alerter sur les comportements anormaux
  - Tests de charge et de race conditions

## Conclusion

- Compétences acquises : Exploitation des race conditions via Turbo Intruder et compréhension des vulnérabilités de concurrence dans les systèmes web non atomiques. 
