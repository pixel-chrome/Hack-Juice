# NFT Takeover

- **Catégorie** : Sensitive Data Exposure / Cryptography
- **Difficulté** : 5
- **Tags** : Blockchain, Mnemonic Phrase, BIP39, Private Key

## Méthodologie

1. Découverte de l'indice
   - Page : About Us
   - Observation : Un développeur parle de NFT

2. Navigation vers la page NFT
   - URL : Ajouter `/juicy-nft` ou similaire à l'URL

3. Récupération de la phrase mnémonique
   - Phrase trouvée : `purpose betray marriage blame crunch monitor spin slide donate sport lift clutch`
   - Type : Seed phrase BIP39 (12 mots)

4. Décodage de la phrase mnémonique
   - Outil : https://iancoleman.io/bip39/
   - Action : Entrer la phrase de 12 mots

5. Extraction de la clé privée
   - Résultat : Clé privée générée depuis la seed phrase
   - Action : Copier la clé privée

6. Utilisation de la clé
   - Action : Rentrer la clé privée sur le site/wallet
   - Résultat : Accès au wallet NFT

## Vulnérabilité

- **Type** : Sensitive Data Exposure - Seed Phrase Leak
- **Composant affecté** : Frontend - Public Information
- **Sévérité** : Critique
- **Cause** : 
  - Phrase mnémonique exposée publiquement
  - Informations sensibles dans du contenu accessible
  - Manque de compréhension de la criticité des seed phrases

## Risques

- **Vol complet du wallet crypto/NFT**
- Accès permanent aux fonds (seed = contrôle total)
- Perte financière directe
- Impossibilité de récupération
- Impact métier : Perte de crypto-actifs, responsabilité légale, perte de confiance

## Actions

- **Correction** : 
  - **URGENT** : Transférer tous les actifs vers un nouveau wallet
  - Ne JAMAIS exposer de seed phrases
  - Supprimer immédiatement la phrase du site
  - Invalider le wallet compromis
  
- **Prévention** : 
  - Formation sur la sécurité blockchain
  - Ne jamais partager ou stocker des seed phrases en ligne
  - Utiliser hardware wallets pour les actifs importants
  - Multi-signature wallets pour les actifs d'entreprise
  - Audits de sécurité du contenu exposé
  - Principe : Seed phrase = contrôle total à vie

## Conclusion

- Compétences acquises : Exploitation d'une seed phrase BIP39 exposée pour prendre contrôle d'un wallet et compréhension critique que les seed phrases doivent être protégées comme des clés absolues.
