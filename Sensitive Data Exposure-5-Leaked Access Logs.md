# Leaked Access Logs

- **Catégorie** : Sensitive Data Exposure
- **Difficulté** : 5
- **Tags** : Password in Logs, URL Parameters, OSINT, Pastebin

## Méthodologie

1. Recherche OSINT
   - Mots-clés : "Less verbose access logs using expressjs/morgan"
   - Résultat : Pastebin trouvé
   - URL : `https://pastebin.com/4U1V1UjU`

2. Analyse du Pastebin
   - Action : Chercher "password" dans le contenu
   - Découverte : Log de requête contenant un mot de passe en clair

3. Extraction des credentials
   - Log trouvé :
   ```
   161.194.17.103 - - [27/Jan/2019:11:18:35 +0000] "GET /rest/user/change-password?current=0Y8rMnww$*9VFYE%C2%A759-!Fg1L6t&6lB&new=sjss22%@%E2%82%AC55jaJasj!.k&repeat=sjss22%@%E2%82%AC55jaJasj!.k8 HTTP/1.1" 401 39
   ```
   - Mot de passe encodé : `0Y8rMnww$*9VFYE%C2%A759-!Fg1L6t&6lB`

4. Décodage URL
   - Outil : ChatGPT / URL decoder
   - Résultat décodé : `0Y8rMnww$*9VFYE§59-!Fg1L6t&6lB`

5. Brute force des emails
   - Source : Liste d'emails de l'onglet admin
   - Résultat : Email correspondant = `J12934@juice-sh.op`

## Vulnérabilité

- **Type** : Sensitive Data Exposure - Password in Logs + URL Parameters
- **Composant affecté** : Logging System + Password Change Endpoint
- **Sévérité** : Critique
- **Cause** : 
  - Mot de passe passé en paramètre GET (dans l'URL)
  - Logs non sanitizés (passwords inclus)
  - Logs exposés publiquement (Pastebin)
  - Mauvaise configuration du logging

## Risques

- **Exposition massive de credentials**
- Mots de passe en clair dans les logs
- Logs accessibles publiquement (Pastebin)
- Compromission de comptes utilisateurs
- Impact métier : Violation de données, amendes RGPD, perte de confiance

## Actions

- **Correction** : 
  - **URGENT** : Utiliser POST au lieu de GET pour les passwords
  - Sanitiser tous les logs (masquer passwords, tokens)
  - Ne JAMAIS logger de credentials
  - Supprimer le Pastebin et tous les logs exposés
  - Forcer un reset de tous les mots de passe
  
- **Prévention** : 
  - Ne JAMAIS passer de passwords en URL/GET
  - Toujours utiliser POST/PUT avec body
  - Implémenter un log sanitizer automatique
  - Auditer régulièrement les logs pour les fuites
  - Ne pas partager de logs publiquement
  - Formation sur les bonnes pratiques de logging

## Conclusion

- Compétences acquises : Exploitation de logs exposés contenant des credentials et compréhension critique que les mots de passe ne doivent JAMAIS être en paramètres URL ni loggés.