# Forged Feedback

- **Catégorie** : Broken Access Control
- **Difficulté** : 3
- **Tags** : IDOR, Mass Assignment, API Manipulation

## Méthodologie

1. Interception de la requête de feedback
   - Technique : Man-in-the-middle
   - Outils : Burp Suite (Repeater)
   - Action : Intercepter la requête POST de soumission de feedback

2. Modification du paramètre UserId
   - Technique : Mass Assignment / Parameter Pollution
   - Action : Ajouter `"UserId":2,` dans le corps de la requête
   - Observation clé : Le serveur accepte le paramètre UserId sans validation

3. Envoi de la requête modifiée
   - Résultat : Le feedback est créé au nom d'un autre utilisateur

## Vulnérabilité

- **Type** : Broken Access Control (IDOR + Mass Assignment)
- **Composant affecté** : API - Endpoint de feedback
- **Sévérité** : Élevé
- **Cause** : Le serveur accepte aveuglément le paramètre UserId sans vérifier l'identité de l'utilisateur authentifié

## Risques

- Usurpation d'identité lors de la soumission de feedbacks
- Manipulation de données au nom d'autres utilisateurs
- Pollution de la base de données avec des feedbacks frauduleux
- Atteinte à la réputation d'utilisateurs innocents
- Impact métier : Perte de confiance, données corrompues, problèmes légaux

## Actions

- **Correction** : 
  - Utiliser l'ID utilisateur de la session authentifiée (côté serveur)
  - Ne jamais faire confiance aux données envoyées par le client
  - Implémenter une validation stricte des paramètres
  - Bloquer les paramètres non autorisés (whitelist)
  
- **Prévention** : 
  - Appliquer le principe du moindre privilège
  - Valider l'autorisation pour chaque action
  - Utiliser des DTOs (Data Transfer Objects) avec des propriétés explicites
  - Auditer les logs pour détecter les tentatives de manipulation

## Conclusion

- Compétences acquises : Exploitation des vulnérabilités IDOR et Mass Assignment, et compréhension de l'importance de la validation côté serveur.
