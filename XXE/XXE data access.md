# XXE Data Access

- **Catégorie** : XXE (XML External Entity)
- **Difficulté** : 3
- **Tags** : XXE, File Upload, File Disclosure

## Méthodologie

1. Création du fichier XML malveillant
   - Nom : `exploit.xml` (ou autre)
   - Contenu :
   ```xml
   <?xml version="1.0"?>
   <!DOCTYPE xxe [
   <!ELEMENT xxe ANY >
   <!ENTITY xxe SYSTEM "file:///etc/passwd" >
   ]>
   <xxe>&xxe;</xxe>
   ```

2. Upload du fichier
   - Localisation : Page "Customer Complaints"
   - Feature : File upload pour réclamations
   - Action : Uploader le fichier XML malveillant

3. Récupération de la réponse
   - Outil : Web Inspector (DevTools)
   - Onglet : Network
   - Requête : File upload
   - Localisation : Response tab

4. Analyse de la réponse
   - Contenu : Fichier `/etc/passwd` ou message d'erreur révélateur
   - Données exposées : Liste des utilisateurs système

5. Résultat
   - Succès : Lecture du fichier système
   - Challenge validé

## Vulnérabilité

- **Type** : XML External Entity (XXE) Injection via File Upload
- **Composant affecté** : Customer Complaints - File Upload
- **Sévérité** : Critique
- **CWE** : CWE-611
- **Cause** : 
  - Parser XML avec entités externes activées
  - Traitement de fichiers XML uploadés sans validation
  - Pas de désactivation des DTD externes
  - Réponse contenant les données sensibles

## Risques

- **Lecture de fichiers arbitraires** sur le serveur
- Exposition de `/etc/passwd`, configuration files, secrets
- Server-Side Request Forgery (SSRF)
- Déni de service (Billion Laughs Attack)
- Reconnaissance système complète
- Potentiel d'escalade vers RCE
- Impact métier : Breach massive, exposition de credentials, compromission serveur

## Actions

- **Correction** : 
  - **CRITIQUE** : Désactiver DTD et entités externes dans le parser XML
  - Configuration sécurisée :
    ```javascript
    // libxmljs
    libxml.parseXml(xml, { noent: false, dtdload: false, dtdvalid: false })
    ```
  - Validation stricte du contenu XML uploadé
  - Whitelist des formats de fichiers autorisés
  - Scanner le contenu avant processing
  
- **Prévention** : 
  - **Préférer d'autres formats** (JSON, CSV) pour uploads
  - Si XML nécessaire :
    - Désactiver complètement les DTD
    - Désactiver entités externes (ENTITY)
    - Désactiver XInclude
    - Parser avec mode sécurisé par défaut
  - Validation de schéma XML (XSD) stricte
  - Sandboxing du processing de fichiers
  - Principe du moindre privilège
  - Ne pas retourner le contenu parsé dans les erreurs
  - WAF avec détection XXE
  - Tests automatisés de sécurité sur uploads
  - Logging et monitoring des patterns XXE

## Conclusion

- Compétences acquises : Exploitation XXE via file upload pour lecture de fichiers système (/etc/passwd) et compréhension critique des risques de traiter des fichiers XML non validés avec parsers non sécurisés.
