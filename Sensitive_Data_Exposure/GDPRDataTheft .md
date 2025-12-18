# GDPR Data Theft

- **Catégorie** : Sensitive Data Exposure / Broken Access Control
- **Difficulté** : 4
- **Tags** : IDOR, GDPR, Data Exfiltration, Email Obfuscation Bypass

## Méthodologie

1. Observation du système de paiement
   - Action : Demander les données de paiement en JSON
   - Observation : L'email est affiché correctement

2. Découverte de l'obfuscation client-side
   - Dans la requête : Les voyelles sont remplacées par des astérisques
   - Exemple : `caca@gmail.com` → affichage obfusqué dans l'UI
   - Réalité : Le vrai email est dans la réponse JSON

3. Exploitation via création de compte similaire
   - Technique : Email Similarity Attack
   - Email original : `caca@gmail.com`
   - Email créé : `coca@gmail.com` (variante proche)
   - Résultat : Récupération des informations de paiement du premier utilisateur

## Vulnérabilité

- **Type** : IDOR + Broken Access Control + Weak Email Validation
- **Composant affecté** : Payment API - Data Retrieval
- **Sévérité** : Critique
- **Cause** : 
  - Obfuscation côté client uniquement (cosmétique)
  - Validation d'unicité d'email insuffisante
  - Pas de vérification d'ownership des données de paiement
  - Confusion entre emails similaires

## Risques

- **Vol de données de paiement GDPR**
- Accès aux informations bancaires d'autres utilisateurs
- Violation massive du RGPD (données financières)
- Usurpation d'identité
- Fraude financière
- Impact métier : Amendes RGPD catastrophiques, litiges, faillite de confiance

## Actions

- **Correction** : 
  - Valider l'ownership strict des données de paiement
  - Implémenter une vérification d'email unique côté serveur
  - Normaliser les emails avant comparaison
  - Ne jamais faire confiance à l'obfuscation client
  - Chiffrer les données de paiement au repos
  
- **Prévention** : 
  - Principe Zero Trust
  - Validation stricte de l'identité pour les données sensibles
  - Audits RGPD réguliers
  - Tests de sécurité sur les flux de paiement
  - Tokenization des données de paiement
  - Conformité PCI-DSS

## Conclusion

- Compétences acquises : Exploitation de la faiblesse de validation d'email et d'obfuscation côté client pour voler des données de paiement, démontrant la criticité de la protection des données RGPD.