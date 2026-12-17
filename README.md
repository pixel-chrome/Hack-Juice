# Hack-Juice — Write-ups OWASP Juice Shop

Documentation de la résolution de **77 challenges** d'[OWASP Juice Shop](https://owasp-juice.shop/), une application web volontairement vulnérable utilisée pour s'entraîner à la sécurité offensive.

Projet réalisé en équipe dans le cadre du module **B-SEC-100** à Epitech (Bachelor, spécialisation cybersécurité).

> **Avertissement** : tout ce qui est décrit ici a été réalisé sur une instance Juice Shop locale, déployée à des fins pédagogiques. Ne reproduisez ces techniques que sur des systèmes dont vous avez l'autorisation explicite de tester la sécurité.

## Contenu

Chaque challenge a sa propre fiche, nommée selon la convention `Catégorie-Difficulté-Nom.md`. La difficulté suit l'échelle de Juice Shop, de 1 à 6 étoiles.

| Catégorie | Fiches |
|---|---|
| Sensitive Data Exposure | 17 |
| Injection | 10 |
| Improper Input Validation | 9 |
| Broken Authentication | 7 |
| Broken Access Control | 6 |
| Vulnerable Components | 5 |
| Cryptographic Issues | 4 |
| Broken Anti Automation | 4 |
| XSS | 3 |
| Security through Obscurity | 3 |
| Insecure Deserialization | 3 |
| Security Misconfiguration | 2 |
| Miscellaneous | 2 |
| XXE | 1 |
| Unvalidated Redirects | 1 |
| **Total** | **77** |

Répartition par difficulté : 5 challenges à 1★, 10 à 2★, 20 à 3★, 25 à 4★, 12 à 5★ et 5 à 6★.

### Structure d'une fiche

Chaque fiche suit le même modèle :

1. **En-tête** : catégorie, difficulté, tags.
2. **Méthodologie** : étapes de résolution, outils, payloads utilisés.
3. **Vulnérabilité** : type, composant affecté, sévérité, cause racine.
4. **Risques** : impact potentiel en conditions réelles.
5. **Remédiation** : correctifs recommandés.

### Exemples à lire en premier

- [Login Admin](Injection-2-Login%20Admin.md) : contournement d'authentification par injection SQL.
- [Score Board](Miscellaneous-1-Score%20Board.md) : analyse du code source frontend pour trouver une route cachée.
- [Successful RCE DoS](Insecure%20Deserialization-6-Successful%20RCE%20DoS.md) : déni de service par expression régulière (ReDoS) via une désérialisation non sécurisée.

## Fichiers annexes

Le dossier [`fichiers_annexe/`](fichiers_annexe/) rassemble les ressources utilisées pendant les challenges : payloads XML (XXE, bombe XML), script de chiffrement Python, captures d'écran, listes de mots de passe dans `wordlists/` et fichiers récupérés sur l'instance (sauvegardes, base KeePass du challenge, etc.).

## Outils

- **Burp Suite** (Proxy, Repeater, Intruder) : interception et rejeu des requêtes.
- **DevTools du navigateur** : analyse du code frontend et des requêtes réseau.
- **Python** : scripts de génération de wordlists et de chiffrement.
- **Wordlists** : `rockyou.txt` et listes personnalisées pour le brute force.

## Reproduire l'environnement

```bash
docker run -d -p 3000:3000 bkimminich/juice-shop
```

L'application est ensuite accessible sur <http://localhost:3000>.

## Ce que ce projet m'a appris

- Identifier et exploiter les principales classes de vulnérabilités du **OWASP Top 10** (injections, authentification, contrôle d'accès, exposition de données, composants vulnérables, XXE, désérialisation).
- Documenter chaque faille de façon exploitable par un tiers : méthode, cause, impact, correctif.
- Raisonner à la fois en attaquant et en défenseur, en associant à chaque exploit sa remédiation.
