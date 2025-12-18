# Expired Coupon

- **Catégorie** : Improper Input Validation / Security Misconfiguration
- **Difficulté** : 4
- **Tags** : Client-Side Validation, Time Manipulation, Logic Bypass

## Méthodologie

1. Découverte du coupon
   - Technique : Source Code Analysis
   - Fichier : `main.js`
   - Action : Trouver le code du coupon et sa date d'expiration

2. Vérification de la logique d'expiration
   - Observation : La validation d'expiration se fait côté client (JavaScript)
   - Vulnérabilité : Le JavaScript utilise l'heure locale du PC

3. Manipulation de l'heure système
   - Technique : Time-based Attack
   - Action : Modifier l'heure de son PC pour la faire correspondre à la période de validité
   - Timing : Avant l'expiration du coupon

4. Application du coupon
   - Action : Entrer le coupon sur le site
   - Important : **Remettre immédiatement la bonne heure** sinon le site dysfonctionne

5. Finalisation du paiement
   - Utilisation : Compte admin avec carte déjà enregistrée
   - Résultat : Achat avec coupon expiré validé

## Vulnérabilité

- **Type** : Improper Input Validation + Client-Side Security
- **Composant affecté** : Frontend - Validation JavaScript
- **Sévérité** : Moyen
- **Cause** : 
  - Validation de date d'expiration côté client uniquement
  - Confiance dans l'heure système du client
  - Absence de validation serveur de l'expiration
  - Logique métier critique dans le frontend

## Risques

- Utilisation de coupons expirés
- Perte de revenus
- Contournement des promotions limitées dans le temps
- Abus du système de réductions
- Impact métier : Pertes financières, fraude promotionnelle

## Actions

- **Correction** : 
  - **CRITIQUE** : Valider TOUJOURS l'expiration côté serveur
  - Utiliser l'heure serveur (UTC) comme source de vérité
  - Ne jamais faire confiance au timestamp client
  - Vérifier la validité à chaque utilisation du coupon
  - Implémenter une table de coupons avec statut en base
  
- **Prévention** : 
  - Principe : Toute logique métier doit être serveur
  - Utiliser NTP pour synchronisation temps serveur
  - Logger toutes les utilisations de coupons
  - Monitorer les patterns d'utilisation anormaux
  - Implémenter des limites d'utilisation par coupon
  - Désactiver automatiquement les coupons expirés en base

## Conclusion

- Compétences acquises : Exploitation de la validation côté client et compréhension critique que toute logique métier doit être validée côté serveur avec une source de temps fiable.