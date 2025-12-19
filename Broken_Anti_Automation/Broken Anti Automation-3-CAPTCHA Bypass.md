# CAPTCHA Bypass

- **Catégorie** : Broken Anti Automation
- **Difficulté** : 3
- **Tags** : CAPTCHA Bypass, Race Condition, Rate Limiting

## Méthodologie

1. Accès à la fonctionnalité de feedback
   - Feature : Customer Feedback
   - Protection : CAPTCHA activé

2. Soumission légitime initiale
   - Action : Remplir le formulaire de feedback
   - CAPTCHA : Résoudre le CAPTCHA correctement
   - Préparation : Préparer à envoyer la demande

3. Interception avec Burp Suite
   - Outil : Burp Suite Proxy
   - Action : Intercepter la requête de soumission du feedback
   - Résultat : Requête capturée avec le CAPTCHA valide

4. Utilisation du Repeater
   - Outil : Burp Suite Repeater
   - Action : Envoyer la requête au Repeater
   - Exploit : Cliquer rapidement et de manière répétée sur "Send"

5. Résultat
   - Le CAPTCHA valide initial est réutilisé pour plusieurs soumissions
   - Bypass du système anti-automation
   - Challenge validé

## Vulnérabilité

- **Type** : CAPTCHA Bypass via Replay Attack
- **Composant affecté** : Customer Feedback - CAPTCHA Validation
- **Sévérité** : Moyen
- **CWE** : CWE-799 (Improper Control of Interaction Frequency)
- **Cause** : 
  - Token CAPTCHA réutilisable
  - Pas de One-Time-Use enforcement
  - Absence de rate limiting côté serveur
  - Pas d'invalidation du token après usage

## Risques

- Spam massif de feedback
- Contournement des protections anti-bot
- Déni de service via flood de requêtes
- Pollution de la base de données
- Coût de traitement des feedbacks malveillants
- Impact métier : Surcharge système, données polluées, coûts opérationnels

## Actions

- **Correction** : 
  - **CRITIQUE** : Invalider le token CAPTCHA après une seule utilisation
  - Générer un nouveau token pour chaque soumission
  - Implémenter un système de session pour les tokens
  - Rate limiting côté serveur (indépendant du CAPTCHA)
  - Expiration rapide des tokens CAPTCHA
  
- **Prévention** : 
  - **One-Time-Use tokens** obligatoire pour CAPTCHA
  - Rate limiting par IP/session
  - CAPTCHA moderne (reCAPTCHA v3, hCaptcha)
  - Monitoring des patterns de soumission anormaux
  - Throttling progressif (délai croissant)
  - Honeypot fields
  - CSRF tokens en complément
  - Logging et alertes sur usage suspect
  - WAF avec détection de patterns répétitifs

## Conclusion

- Compétences acquises : Bypass de CAPTCHA via replay attack avec Burp Repeater et compréhension critique que les tokens CAPTCHA doivent être à usage unique et invalidés après soumission.