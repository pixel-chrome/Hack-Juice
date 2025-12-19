# Forged Review

- **Catégorie** : Broken Access Control
- **Difficulté** : 3
- **Tags** : IDOR, API Manipulation, Mass Assignment

## Méthodologie

1. Interception de la requête de création de review
   - Technique : Man-in-the-middle
   - Outils : Burp Suite (Interceptor + Repeater)
   - Action : Intercepter la requête POST de soumission de review

2. Modification du paramètre utilisateur
   - Technique : Mass Assignment
   - Action : Changer le champ user dans la requête par l'ID d'un autre utilisateur
   - Observation clé : Le serveur ne valide pas que l'utilisateur est bien l'auteur légitime

3. Envoi de la requête forgée
   - Résultat : La review est créée au nom de l'utilisateur ciblé

## Vulnérabilité

- **Type** : Broken Access Control (IDOR + Mass Assignment)
- **Composant affecté** : API - Endpoint de reviewsYou successfully solved a challenge: Error Handling (Provoke an error that is neither very gracefully nor consistently handled.)
- **Sévérité** : Élevé
- **Cause** : Absence de validation de l'identité de l'utilisateur côté serveur, confiance aveugle dans les paramètres client

## Risques

- Usurpation d'identité lors de la publication de reviews
- Manipulation de l'opinion publique sur les produits
- Atteinte à la réputation d'utilisateurs innocents
- Pollution des données avec des reviews frauduleuses
- Impact métier : Perte de confiance, manipulation des notes produits, problèmes légaux

## Actions

- **Correction** : 
  - Récupérer l'ID utilisateur depuis le token de session côté serveur
  - Ne jamais accepter l'ID utilisateur depuis le client
  - Implémenter une validation d'autorisation stricte
  - Utiliser des DTOs avec propriétés en lecture seule
  
- **Prévention** : 
  - Appliquer une architecture Zero Trust
  - Valider systématiquement l'identité et les permissions
  - Logger toutes les tentatives suspectes
  - Implémenter un rate limiting sur les reviews

## Conclusion

- Compétences acquises : Exploitation des vulnérabilités IDOR(Insecure Direct Object Reference) dans les systèmes de reviews et compréhension des risques de Mass Assignment.
