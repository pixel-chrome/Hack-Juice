# Reflected XSS

- **Catégorie** : XSS (Cross-Site Scripting)
- **Difficulté** : 2
- **Tags** : Reflected XSS, Order Tracking, URL Parameter

## Méthodologie

1. Prérequis
   - Action : Effectuer un achat sur le site
   - Résultat : Obtention d'un Order ID

2. Accès à la page de tracking
   - URL : Page de suivi de commande
   - Paramètre : `id=<order_id>`

3. Test de payload XSS
   - Paramètre vulnérable : `id` dans l'URL
   - Payload : `<iframe src="javascript:alert(`xss`)">`

4. Construction de l'URL malveillante
   - URL de base : `/track-order/`
   - Modification :
   ```
   /track-order?id=<iframe src="javascript:alert(`xss`)">
   ```
   OU
   ```
   /track-order/<iframe src="javascript:alert(`xss`)">
   ```

5. Déclenchement
   - Action : Accéder à l'URL avec le payload
   - Résultat : Alert JavaScript avec "xss"

## Vulnérabilité

- **Type** : Reflected XSS (Non-Persistent)
- **Composant affecté** : Order Tracking - ID Parameter
- **Sévérité** : Moyen à Élevé
- **Cause** : 
  - Paramètre ID réfléchi dans la page sans sanitization
  - Pas de validation du format d'Order ID
  - Pas d'encoding HTML avant affichage
  - Exécution directe du code injecté

## Risques

- Exécution de JavaScript arbitraire dans le navigateur de la victime
- Vol de cookies/sessions via lien malveillant
- Phishing contextuel (faux messages de commande)
- Redirection vers sites malveillants
- Ingénierie sociale facilitée (contexte de tracking de commande)
- Impact métier : Vol de sessions, phishing ciblé, compromission de comptes clients

## Actions

- **Correction** : 
  - **Valider strictement** le format d'Order ID (UUID, numérique, etc.)
  - Encoder/échapper l'ID avant affichage dans la page
  - Whitelist de caractères autorisés (alphanumériques uniquement)
  - Retourner erreur 404 si format invalide
  - Ne pas réfléchir l'input brut dans la réponse
  
- **Prévention** : 
  - **Content Security Policy (CSP)** strict
    - Bloquer `javascript:` URIs
    - Interdire inline scripts
  - HTTPOnly flag sur les cookies de session
  - Output encoding systématique dans templates
  - Framework avec auto-escaping
  - Tests automatisés XSS sur tous les paramètres
  - WAF avec détection XSS
  - User education (ne pas cliquer sur liens suspects)
  - Logging des tentatives XSS

## Conclusion

- Compétences acquises : Exploitation Reflected XSS via paramètre d'Order ID et compréhension de l'importance de valider strictement les formats attendus et d'encoder toutes les sorties utilisateur.