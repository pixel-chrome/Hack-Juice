# Memory Bomb (Billion Laughs Attack)

- **Catégorie** : Insecure Deserialization
- **Difficulté** : 5
- **Tags** : YAML Bomb, Billion Laughs, DoS, Resource Exhaustion

## Méthodologie

1. Identification du point d'entrée vulnérable
   - Feature : Customer Complaints (upload de fichiers)
   - Formats acceptés : PDF, XML, ZIP, YAML

2. Choix de l'attaque YAML Bomb
   - Technique : Billion Laughs Attack (expansion exponentielle)
   - Déguisement : Fichier .PDF (pour tromper les défenses)

3. Upload via Burp Suite
   - Action : Upload d'un fichier .pdf
   - Interception : Modifier le contenu dans Burp Suite
   - Note : Upload direct de YAML n'a pas fonctionné

4. Payload YAML Bomb
   ```yaml
   a: &a [_,_,_,_,_,_,_,_,_,_,_,_,_,_,_]
   b: &b [*a,*a,*a,*a,*a,*a,*a,*a,*a,*a]
   c: &c [*b,*b,*b,*b,*b,*b,*b,*b,*b,*b]
   d: &d [*c,*c,*c,*c,*c,*c,*c,*c,*c,*c]
   e: &e [*d,*d,*d,*d,*d,*d,*d,*d,*d,*d]
   f: &f [*e,*e,*e,*e,*e,*e,*e,*e,*e,*e]
   g: &g [*f,*f,*f,*f,*f,*f,*f,*f,*f,*f]
   h: &h [*g,*g,*g,*g,*g,*g,*g,*g,*g,*g]
   i: &i [*h,*h,*h,*h,*h,*h,*h,*h,*h,*h]
   ```

5. Mécanisme de l'attaque
   - `a` contient 15 éléments
   - `b` contient 10×a = 150 éléments
   - Expansion exponentielle jusqu'à `i`
   - Résultat final : ~1.5 milliards d'éléments
   - Le parser YAML doit les charger en mémoire
   - RAM insuffisante → Timeout/Crash du serveur

## Vulnérabilité

- **Type** : Insecure Deserialization + Resource Exhaustion
- **Composant affecté** : Backend - Parser YAML
- **Sévérité** : Critique
- **Cause** : 
  - Parser YAML sans limitation de profondeur/expansion
  - Absence de protection contre les entity expansion attacks
  - Validation de type de fichier insuffisante (bypass via spoofing)

## Risques

- **Denial of Service (DoS) complet**
- Crash du serveur par épuisement mémoire
- Indisponibilité du service
- Potentiel pour attaque distribuée (DDoS)
- Impact métier : Perte de service, perte de revenus, réputation endommagée

## Actions

- **Correction** : 
  - **URGENT** : Désactiver le parsing YAML ou utiliser un parser safe
  - Limiter la profondeur d'expansion (max depth pour ne pas avoir d'expression a +1.5M d'éléments)
  - Limiter la taille maximale après expansion
  - Valider le contenu réel des fichiers (magic bytes)
  - Timeout strict sur le parsing
  - Isolation du parsing (containers, sandboxing)
  
- **Prévention** : 
  - Éviter YAML pour les uploads utilisateurs (préférer JSON)
  - Implémenter des quotas de ressources (memory limits)
  - Monitoring des ressources serveur
  - Rate limiting strict sur les uploads
  - WAF avec détection de patterns d'attaque
  - Tests de charge et de résilience réguliers
  - Alertes sur utilisation anormale de ressources

## Conclusion

- Compétences acquises : Exploitation d'une YAML Bomb (Billion Laughs Attack) pour DoS via expansion exponentielle, démontrant les risques critiques des parsers non sécurisés.
