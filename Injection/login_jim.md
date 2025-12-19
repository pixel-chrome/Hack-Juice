# Login Jim

- **Catégorie** : Injection
- **Difficulté** : 3
- **Tags** : SQL Injection, Authentication Bypass, Comment Injection

## Méthodologie

1. Reconnaissance : Identifier l'email de Jim (`jim@juice-sh.op`) dans les commentaires du site
2. Exploitation : Payload `jim@juice-sh.op'--` + mot de passe aléatoire
3. Résultat : Le `--` commente la vérification du mot de passe → Connexion réussie

## Vulnérabilité

- **Type** : SQL Injection (Authentication Bypass)
- **Composant affecté** : Backend - Authentification
- **Sévérité** : Élevé
- **Cause** : Absence de requêtes préparées, concaténation directe dans la requête SQL

## Risques

- Accès non autorisé au compte de Jim
- Exposition de données personnelles
- Impact métier : Non-conformité RGPD, perte de confiance

## Actions

- **Correction** : Utiliser des requêtes préparées (prepared statements)
- **Prévention** : ORM, validation stricte, MFA, rate limiting, WAF

## Conclusion

- Compétences acquises : Exploitation identique au challenge Bender, démontrant que la même vulnérabilité SQL Injection affecte plusieurs comptes utilisateurs.
