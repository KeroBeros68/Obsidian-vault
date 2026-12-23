#blockchain #hardhat #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Artifact** | Résultat de compilation d'un contrat (bytecode + ABI), généré dans `artifacts/` par `npx hardhat compile`. |
| **`configVariable`** | Référence, dans `hardhat.config.ts`, à une valeur stockée dans le keystore chiffré ou l'environnement — la valeur réelle n'apparaît jamais dans le fichier. |
| **Future (Ignition)** | Étape d'un module Ignition représentant un déploiement ou un appel non encore résolu — ses dépendances sont déduites de son usage dans d'autres futures. |
| **Hardhat Ignition** | Système de déploiement déclaratif de Hardhat, capable de reprendre un déploiement interrompu sans répéter les étapes déjà confirmées on-chain. |
| **Hardhat Network** | Blockchain locale éphémère démarrée automatiquement par `npx hardhat test`, pré-financée en ETH de test, détruite après exécution. |
| **Keystore (Hardhat)** | Trousseau de secrets chiffré sur disque, protégé par mot de passe — alternative à un `.env` en clair pour les clés privées et clés d'API. |
| **`loadFixture`** | Fonction utilitaire restaurant un instantané d'état de contrats déployés entre chaque test, pour éviter de redéployer à chaque `it`. |
| **Module Ignition** | Fichier déclarant un graphe de déploiement (`m.contract(...)`, paramètres, dépendances), indépendant du réseau cible. |
| **Vérification (Etherscan)** | Soumission du code source et des réglages de compilation d'un contrat déployé, pour que l'explorateur recompile et confirme la correspondance avec le bytecode on-chain. |
