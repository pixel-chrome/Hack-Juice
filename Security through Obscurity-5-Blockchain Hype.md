# Blockchain Hype

- **Catégorie** : Security through Obscurity
- **Difficulté** : 5
- **Tags** : Code Obfuscation, JavaScript Analysis, Hidden Routes, OSINT

## Méthodologie

1. Investigation dans le code source de l'application

   - Technique : Code Analysis / OSINT
   - Outils : DevTools (F12) → Onglet Sources
   - Action : Recherche dans le fichier `main.js` (code minifié/obfusqué) avec les mots-clés `ico`, `token`, `bitcoin`, `altcoin`

2. Analyse des fonctions obfusquées

   - Observation clé : Le code contient des fonctions avec des noms générés aléatoirement (ex: `Vu()`, `Hu()`, `Ca()`)
   - Technique : Pattern Recognition
   - Constat : Ces fonctions cachent la vraie route de la page Token Sale via des transformations de caractères

3. Désobfuscation de l'URL cachée
   - Technique : JavaScript Reverse Engineering
   - Action : Analyse du code obfusqué qui génère dynamiquement l'URL

Le chemin est caché dans du code obfusqué qui génère dynamiquement l'URL :

```javascript
"" +
  (function () {
    for (var l = [], n = 0; n < arguments.length; n++) l[n] = arguments[n];
    var e = Array.prototype.slice.call(l),
      t = e.shift();
    return e
      .reverse()
      .map(function (l, n) {
        return String.fromCharCode(l - t - 45 - n);
      })
      .join("");
  })(25, 184, 174, 179, 182, 186) +
  (36669).toString(36).toLowerCase() +
  (function () {
    for (var l = [], n = 0; n < arguments.length; n++) l[n] = arguments[n];
    var e = Array.prototype.slice.call(arguments),
      t = e.shift();
    return e
      .reverse()
      .map(function (l, n) {
        return String.fromCharCode(l - t - 24 - n);
      })
      .join("");
  })(13, 144, 87, 152, 139, 144, 83, 138) +
  (10).toString(36).toLowerCase();
```

**Ce code génère :** `/tokensale-ico-ea`

4. Accès à la page cachée
   - URL finale : `http://localhost:3000/#/tokensale-ico-ea`
   - Résultat : Découverte de la page Token Sale avant son annonce officielle

## Vulnérabilité

- **Type** : Security through Obscurity + Information Disclosure
- **Composant affecté** : Frontend - JavaScript obfusqué
- **Sévérité** : Moyen
- **Cause** :
  - Obfuscation du code comme seule mesure de sécurité
  - Routes sensibles stockées dans le code client
  - Absence de contrôle d'accès côté serveur
  - Le code utilise plusieurs techniques d'obfuscation :
    1. **Conversion de nombres en caractères** : Les fonctions prennent des codes ASCII et les transforment en lettres
    2. **Conversion de base** : `36669..toString(36)` convertit un nombre en base 36 pour obtenir `-ico`
    3. **Concaténation** : Les 3 parties assemblées donnent le chemin complet

## Risques

- Découverte de fonctionnalités non annoncées ou en développement
- Accès anticipé à des routes sensibles (ICO, ventes privées)
- Contournement de la logique d'accès temporel
- Impact métier : Fuite d'information stratégique, accès prématuré à des fonctionnalités financières

## Actions

- **Correction** :
  - Implémenter une vraie protection côté serveur avec authentification/autorisation
  - Ne pas compter uniquement sur l'obfuscation pour la sécurité
  - Utiliser des contrôles d'accès basés sur le temps côté backend
  - Gérer les annonces de fonctionnalités via des feature flags serveur
- **Prévention** :
  - Principe : "Security through Obscurity is not Security"
  - Le code côté client peut toujours être analysé et désobfusqué
  - Implémenter des contrôles d'accès appropriés côté serveur
  - Ne jamais stocker de routes sensibles uniquement dans le code client
  - Utiliser des systèmes de gestion de releases appropriés

## Conclusion

- Compétences acquises : Analyse et désobfuscation de code JavaScript pour découvrir des routes cachées, démontrant que l'obfuscation n'est pas une vraie sécurité et que tout code client peut être reverse-engineered.
