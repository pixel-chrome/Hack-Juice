# Bully Chatbot

- **Catégorie** : Miscellaneous
- **Difficulté** : 3
- **Tags** : Chatbot Abuse, Rate Limiting, Spam

## Méthodologie

1. Identification de la fonctionnalité chatbot
   - Feature : Chat/Support bot

2. Spam de coupons
   - Technique : Envoi massif de codes de coupon
   - Objectif : Tester les limites du chatbot et du rate limiting

## Vulnérabilité

- **Type** : Broken Anti-Automation / Insufficient Rate Limiting
- **Composant affecté** : Chatbot - Interface de chat
- **Sévérité** : Faible
- **Cause** : 
  - Absence de rate limiting sur les messages du chat
  - Pas de détection de spam
  - Validation insuffisante des inputs répétitifs

## Risques

- Abus du système de chat
- Spam de messages
  - Surcharge du système de chat
- Pollution des logs
- Impact métier : Dégradation de l'expérience utilisateur, ressources gaspillées

## Actions

- **Correction** : 
  - Implémenter un rate limiting strict (X messages/minute)
  - Détecter et bloquer les messages répétitifs
  - CAPTCHA après N messages rapides
  - Timeout temporaire pour spam
  
- **Prévention** : 
  - Monitoring des patterns de chat anormaux
  - Blacklist automatique de contenu spam
  - Limitation du nombre de messages identiques
  - Éducation des utilisateurs (règles de conduite)

## Conclusion

- Compétences acquises : Test des limites d'un chatbot et compréhension de l'importance du rate limiting et de la détection de spam.
