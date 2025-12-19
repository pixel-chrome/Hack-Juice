# Product Tampering

- **Catégorie** : Broken Access Control
- **Difficulté** : 3
- **Tags** : IDOR, API Manipulation, Unauthorized Modification

## Méthodologie

1. Énumération de l'API produits
   - Technique : API Discovery
   - Outils : Navigateur, DevTools
   - Action : Identifier l'endpoint `GET /api/products`

2. Modification de la méthode HTTP
   - Technique : HTTP Method Tampering
   - Action : Transformer la requête GET en PUT
   - Endpoint ciblé : `PUT /api/products/9/ HTTP/2`

3. Injection de HTML malveillant dans la description
   - Technique : HTML Injection
   - Payload :
   ```json
   {
     "description":"<a href=\"https://owasp.slack.com\" target=\"_blank\">More...</a>"
   }
   ```
   - Résultat : La description du produit est modifiée avec du HTML arbitraire

## Vulnérabilité

- **Type** : Broken Access Control + Insufficient Authorization
- **Composant affecté** : API - Endpoint de modification de produits
- **Sévérité** : Critique
- **Cause** : Absence de contrôle d'accès sur les opérations de modification, acceptation de méthodes HTTP non autorisées

## Risques

- Modification non autorisée des informations produits
- Injection de liens malveillants (phishing, malware)
- Défacement du catalogue produits
- Atteinte à l'intégrité des données
- Potentiel XSS si le HTML n'est pas échappé à l'affichage
- Impact métier : Perte de confiance, réputation endommagée, pertes financières

## Actions

- **Correction** : 
  - Implémenter une authentification et autorisation strictes (RBAC)
  - Restreindre les méthodes HTTP autorisées par endpoint
  - Valider et sanitiser tous les inputs
  - Séparer les endpoints lecture/écriture avec permissions différentes
  
- **Prévention** : 
  - Appliquer le principe du moindre privilège
  - Utiliser une whitelist des méthodes HTTP autorisées
  - Échapper systématiquement le HTML à l'affichage
  - Logger toutes les modifications de produits
  - Implémenter un système de validation/approbation des modifications

## Conclusion

- Compétences acquises : Exploitation des contrôles d'accès insuffisants sur les APIs REST et compréhension des risques d'injection HTML.