# Extra Language

- **Catégorie** : Broken Anti Automation
- **Difficulté** : 5
- **Tags** : Hidden Features, OSINT, Brute Force, Language Files

## Méthodologie

1. Changement de langue
   - Feature : Sélection de langue sur le site
   - Action : Changer la langue de l'interface

2. Interception avec Burp Suite
   - Outil : Burp Suite Proxy
   - Requête interceptée :
   ```
   GET /assets/i18n/lv_LV.json HTTP/2
   ```
   - Observation : Le paramètre variable est après `i18n/`

3. Recherche OSINT sur GitHub
   - Source : Repository GitHub de OWASP Juice Shop
   - Action : Chercher le répertoire `i18n`
   - Découverte : Multiples fichiers `.json` pour différentes langues

4. Brute force des langues
   - Outil : Burp Suite Intruder
   - Cible : `/assets/i18n/§LANG§.json`
   - Wordlist : Noms de fichiers trouvés sur GitHub
   - Action : Tester tous les codes de langue possibles

5. Identification de la langue cachée
   - Langue trouvée : **`tlh_AA`** (Klingon)
   - Code : `tlh_AA.json`

6. Validation
   - Action : Intercepter la requête de changement de langue
   - Modification : Remplacer le code langue par `tlh_AA`
   - Résultat : Langue Klingon activée, challenge validé

## Vulnérabilité

- **Type** : Broken Anti Automation + Information Disclosure
- **Composant affecté** : Language Selection - Hidden Features
- **Sévérité** : Faible
- **Cause** : 
  - Langue cachée accessible sans restriction
  - Pas de whitelist stricte côté serveur
  - Énumération possible des fichiers de langue
  - Exposition du code source sur GitHub

## Risques

- Découverte de fonctionnalités cachées
- Énumération de ressources serveur
- Information disclosure (structure du projet)
- Potentiel de découvrir d'autres easter eggs
- Impact métier : Faible, principalement ludique mais révèle manque de contrôle d'accès

## Actions

- **Correction** : 
  - Whitelist stricte des langues autorisées côté serveur
  - Validation du code langue avant de servir le fichier
  - Retourner 404 pour langues non-autorisées
  - Masquer les langues "easter egg" du répertoire public
  
- **Prévention** : 
  - **Whitelist côté serveur** pour toutes les ressources
  - Pas de directory listing sur `/assets/i18n/`
  - Rate limiting sur les tentatives de fichiers inexistants
  - Monitoring des patterns de brute force
  - Validation stricte des paramètres de langue
  - Séparer les easter eggs des fonctionnalités normales
  - Ne pas exposer la structure complète sur GitHub (ou assumer que c'est public)
  - WAF avec détection d'énumération

## Conclusion

- Compétences acquises : OSINT sur GitHub combiné au brute force via Burp Intruder pour découvrir une langue cachée (Klingon) et compréhension de l'importance d'une whitelist stricte côté serveur pour les ressources.