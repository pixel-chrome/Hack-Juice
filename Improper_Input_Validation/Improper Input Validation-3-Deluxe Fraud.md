# Deluxe Fraud

- **Catégorie** : Improper Input Validation
- **Difficulté** : 3
- **Tags** : Payment Bypass, Mass Assignment, API Manipulation

## Méthodologie

1. Accès à l'inscription Deluxe
   - Feature : Membership Deluxe
   - Action : Commencer le processus d'inscription

2. Interception avec Burp Suite
   - Outil : Burp Suite Proxy
   - Action : Intercepter la requête d'adhésion finale
   - Requête : Soumission du paiement

3. Analyse de la requête
   - Paramètre identifié : `"paymentMode":"Wallet"`
   - Observation : Le mode de paiement est envoyé par le client

4. Modification du payload
   - Paramètre original : `"paymentMode":"Wallet"`
   - Paramètre modifié : `"paymentMode":"none"`
   - Action : Modifier dans Burp et envoyer

5. Résultat
   - Adhésion Deluxe validée sans paiement
   - Challenge réussi

## Vulnérabilité

- **Type** : Improper Input Validation + Mass Assignment
- **Composant affecté** : Membership Payment System
- **Sévérité** : Critique
- **CWE** : CWE-915 (Improperly Controlled Modification of Dynamically-Determined Object Attributes)
- **Cause** : 
  - Validation côté client uniquement
  - Paramètre `paymentMode` contrôlé par l'utilisateur
  - Pas de vérification de paiement côté serveur
  - Acceptation de valeur "none" invalide

## Risques

- **Bypass complet du système de paiement**
- Accès gratuit aux fonctionnalités premium
- Perte de revenus
- Fraude financière à grande échelle
- Compromission du modèle économique
- Impact métier : Perte de revenus critiques, fraude massive, faillite potentielle

## Actions

- **Correction** : 
  - **CRITIQUE** : Validation de paiement côté SERVEUR uniquement
  - Ne JAMAIS faire confiance aux paramètres client
  - Vérifier le statut de paiement avec le provider (Stripe, PayPal, etc.)
  - Whitelist stricte des `paymentMode` autorisés
  - Rejeter toute valeur invalide comme "none"
  - Workflow de paiement sécurisé :
    1. Génération de session de paiement côté serveur
    2. Redirection vers provider de paiement
    3. Callback/webhook de confirmation
    4. Activation de l'adhésion APRÈS confirmation
  
- **Prévention** : 
  - **Architecture de paiement sécurisée**
  - Utiliser des providers de paiement reconnus (Stripe, PayPal)
  - Webhooks pour confirmation de paiement
  - Pas de paramètres de paiement dans les requêtes client
  - Double vérification : transaction ID + montant + statut
  - Logging de toutes les tentatives de paiement
  - Monitoring des patterns de fraude
  - Tests de sécurité sur tous les flux de paiement
  - Code review strict sur le code de paiement

## Conclusion

- Compétences acquises : Bypass de système de paiement via manipulation du paramètre `paymentMode` (Wallet → none) et compréhension critique que TOUTE logique de paiement doit être côté serveur avec vérification externe.