# HTTP-Header XSS

- **Catégorie** : XSS (Cross-Site Scripting)
- **Difficulté** : 4
- **Tags** : Reflected XSS, HTTP Headers, True-Client-IP

## Méthodologie

1. Reconnaissance de la fonctionnalité
   - Email : Admin email
   - Feature découverte : `privacy-security/last-login-ip`
   - Observation : Affichage de l'IP de dernière connexion

2. Analyse du mécanisme
   - Action : Logout
   - Requête identifiée : `saveLoginIp`
   - Réponse : Renvoie l'utilisateur avec son IP

3. Identification du header vulnérable
   - Header : `True-Client-IP`
   - Utilisation : Stockage de l'IP du client
   - Vulnérabilité : Affiché sans sanitization

4. Injection XSS via header
   - Outil : Burp Suite Proxy/Repeater
   - Action : Intercepter la requête de logout
   - Modification du header :
   ```
   True-Client-IP: <iframe src="javascript:alert(`xss`)">
   ```

5. Déclenchement
   - Localisation : Page `privacy-security/last-login-ip`
   - Résultat : Exécution du JavaScript avec alert "xss"

## Vulnérabilité

- **Type** : Reflected/Stored XSS via HTTP Header
- **Composant affecté** : Login IP Tracking - True-Client-IP Header
- **Sévérité** : Élevé
- **Cause** : 
  - Header `True-Client-IP` affiché sans encoding
  - Confiance dans les headers HTTP client
  - Pas de validation du format IP
  - Stockage et affichage sans sanitization

## Risques

- Exécution de JavaScript arbitraire
- Vol de session admin (si admin consulte sa privacy-security)
- Self-XSS devenant persistent
- Manipulation de l'affichage des données de sécurité
- Faux sentiment de sécurité (données privacy corrompues)
- Impact métier : Compromission admin, manipulation de logs, vol de sessions

## Actions

- **Correction** : 
  - **URGENT** : Valider strictement que True-Client-IP est une IP valide
  - Regex de validation IP (IPv4/IPv6)
  - Encoder/échapper le header avant affichage
  - Utiliser des bibliothèques de validation IP
  - Ne JAMAIS afficher les headers bruts
  
- **Prévention** : 
  - **Validation stricte** de TOUS les headers affichés
  - Content Security Policy (CSP) strict
  - HTTPOnly + Secure sur cookies de session
  - Output encoding systématique
  - Whitelist des headers à afficher
  - Sanitization spécifique pour les IPs
  - Utiliser `X-Forwarded-For` avec validation côté serveur
  - Logging et monitoring des headers suspects
  - Tests XSS automatisés sur tous les headers

## Conclusion

- Compétences acquises : Exploitation XSS via header HTTP custom (True-Client-IP) et compréhension que TOUS les headers HTTP doivent être validés et encodés, même ceux qui "devraient" contenir des IPs.