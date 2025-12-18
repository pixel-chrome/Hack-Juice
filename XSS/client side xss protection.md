# Client Side XSS Protection

- **Catégorie** : XSS (Cross-Site Scripting)
- **Difficulté** : 3
- **Tags** : Stored XSS, Client-Side Filtering Bypass, Email Field

## Méthodologie

1. Création d'un compte utilisateur
   - Action : Créer un compte avec des informations valides
   - Champ ciblé : Email

2. Interception avec Burp Suite
   - Outil : Burp Suite Proxy/Repeater
   - Requête : Création de compte (registration)
   - Action : Intercepter la requête d'enregistrement

3. Modification du payload dans Repeater
   - Champ : Email
   - Payload original : `user@example.com`
   - Payload malveillant : `<iframe src="javascript:alert(`xss`)">`
   - Action : Remplacer l'email par le payload XSS dans le Repeater

4. Bypass de la protection client-side
   - Protection : Validation JavaScript côté navigateur
   - Bypass : Modification directe de la requête HTTP via proxy

5. Résultat
   - Stockage : Le payload XSS est stocké dans la base de données
   - Déclenchement : Quand la liste des emails est affichée (panel admin)
   - Effet : Alerte JavaScript avec le texte "xss"

## Vulnérabilité

- **Type** : Stored XSS + Client-Side Protection Bypass
- **Composant affecté** : User Registration - Email Field
- **Sévérité** : Critique
- **Cause** : 
  - Validation de sécurité uniquement côté client
  - Pas de validation/sanitization côté serveur
  - Stockage du payload sans filtrage
  - Affichage des emails sans encoding HTML

## Risques

- **Stored XSS** : Persistant dans la base de données
- Exécution automatique quand admin consulte les utilisateurs
- Vol de session administrateur
- Escalade de privilèges potentielle
- Compromission du panel d'administration
- Distribution du payload à tous les utilisateurs consultant la liste
- Impact métier : Compromission admin, takeover complet, vol de données massif

## Actions

- **Correction** : 
  - **CRITIQUE** : Validation/sanitization côté SERVEUR obligatoire
  - Validation stricte du format email (regex + RFC compliance)
  - Encoder/échapper TOUS les emails avant affichage
  - Utiliser bibliothèques de validation (validator.js)
  - Ne JAMAIS faire confiance aux validations client-side
  
- **Prévention** : 
  - **Defense in depth** : client ET serveur
  - Content Security Policy (CSP) strict
  - HTTPOnly + Secure flags sur cookies admin
  - Output encoding systématique dans les templates
  - Input validation whitelist côté serveur
  - Sanitization avec DOMPurify ou équivalent
  - Tests automatisés XSS sur tous les champs
  - Monitoring des patterns XSS dans les inputs
  - Code review avec focus sécurité

## Conclusion

- Compétences acquises : Bypass de protections client-side via proxy d'interception pour Stored XSS et compréhension critique que la sécurité client-side seule n'offre AUCUNE protection réelle.
