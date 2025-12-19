# Allowlist Bypass

- **Catégorie** : Unvalidated Redirects
- **Difficulté** : 4
- **Tags** : Open Redirect, Whitelist Bypass, URL Manipulation

## Méthodologie

1. Recherche dans le code source
   - Fichier : `main.js`
   - Action : Chercher des patterns de redirect non testés
   - Découverte : `/redirect?to=http://shop.spreadshirt.com/juiceshop`

2. Test du redirect légitime
   - URL : Coller le path dans l'URL
   - Résultat : Redirection vers la boutique de vêtements (légitime)

3. Tentative de bypass de la whitelist
   - Technique : Nested URL / Parameter Pollution
   - Payload : Ajouter une requête Google après le redirect
   - URL construite :
   ```
   /redirect?to=http://google.com/?test=http://shop.spreadshirt.com/juiceshop
   ```

4. Résultat
   - Redirection vers : Page d'accueil de Google
   - Bypass réussi : Le système valide la présence de l'URL whitelistée mais redirige vers Google

## Vulnérabilité

- **Type** : Unvalidated Redirect - Allowlist Bypass
- **Composant affecté** : Redirect Handler
- **Sévérité** : Moyen
- **Cause** : 
  - Validation de whitelist insuffisante
  - Recherche de substring au lieu de validation exacte
  - Pas de parsing/validation de l'URL complète

## Risques

- Redirection vers des sites malveillants
- Phishing via URL de confiance
- Exploitation de la réputation du domaine
- Distribution de malware
- Impact métier : Réputation endommagée, utilisateurs compromis, phishing

## Actions

- **Correction** : 
  - Parser l'URL complètement (scheme, host, path)
  - Valider que le hostname est exactement dans la whitelist
  - Utiliser une regex stricte ou URL parsing library
  - Rejeter les URLs avec paramètres suspects
  
- **Prévention** : 
  - Whitelist basée sur le domaine complet uniquement
  - Ne jamais faire de recherche de substring
  - Utiliser des redirect tokens au lieu d'URLs directes
  - Logger et monitorer les redirects
  - Tests de sécurité sur les validations de whitelist

## Conclusion

- Compétences acquises : Bypass de whitelist via nested URLs et compréhension de l'importance d'une validation stricte basée sur le parsing complet de l'URL.
