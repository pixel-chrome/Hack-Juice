# Bjoern's Favorite Pet (Email Discovery)

- **Catégorie** : Sensitive Data Exposure / OSINT
- **Difficulté** : 3
- **Tags** : OSINT, Information Disclosure, Enumeration

## Méthodologie

1. Découverte de l'adresse email
   - Technique : OSINT / Énumération
   - Information trouvée : `bjoern.kimminich@gmail.com`
   - Source : Recherche publique ou analyse du site

## Vulnérabilité

- **Type** : Sensitive Data Exposure
- **Composant affecté** : Frontend - Affichage d'informations
- **Sévérité** : Faible
- **Cause** : Exposition publique d'adresses email d'utilisateurs

## Risques

- Exposition d'informations personnelles (PII)
- Facilitation d'attaques de phishing ciblées
- Énumération d'utilisateurs du système
- Possibilité de spam ou harcèlement
- Impact métier : Non-conformité RGPD, perte de confiance

## Actions

- **Correction** : 
  - Masquer ou obfusquer les adresses email affichées
  - Utiliser des identifiants anonymes publiquement
  - Implémenter un système de messagerie interne
  - Donner le contrôle aux utilisateurs sur la visibilité de leurs données
  
- **Prévention** : 
  - Appliquer le principe de minimisation des données (RGPD)
  - Auditer toutes les données exposées publiquement
  - Implémenter des contrôles de confidentialité granulaires
  - Éduquer les utilisateurs sur la protection de leurs informations

## Conclusion

- Compétences acquises : Compréhension de l'importance de la protection des données personnelles et des risques d'exposition d'informations sensibles.