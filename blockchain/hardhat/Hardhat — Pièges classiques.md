#blockchain #hardhat #pièges #erreurs #debugging

## 🪤 Piège 1 — Ne tester que le chemin heureux

```typescript
it("transfère des tokens", async () => {
  await token.write.transfer([other.account.address, 100n]);
  // ❌ aucun test ne vérifie qu'un transfert invalide échoue bien
});
```

Un `require` jamais testé en situation d'échec peut cesser de fonctionner après un refactor sans que la suite de tests ne le détecte — voir [[Hardhat 01 — Compiler & tester sur chaîne locale]].

---

## 🪤 Piège 2 — Redéployer tout un graphe de contrats à chaque `it`

```typescript
it("test A", async () => {
  const token = await viem.deployContract("Token", [1_000_000n]);   // ❌ redéployé à chaque test
});
it("test B", async () => {
  const token = await viem.deployContract("Token", [1_000_000n]);   // ❌ idem
});
```

Sans `loadFixture`, chaque test repaye le coût (en temps d'exécution) du déploiement complet — négligeable sur un contrat seul, mais significatif sur un graphe de plusieurs contrats dépendants.

---

## 🪤 Piège 3 — Lancer un déploiement Ignition sans vérifier les paramètres du réseau cible

```bash
npx hardhat ignition deploy ignition/modules/Token.ts --network mainnet --parameters ignition/parameters.json
# ❌ parameters.json contient encore des valeurs de test (cap arbitraire, adresse de test)
```

Contrairement à un déploiement sur Hardhat Network ou un testnet, une erreur de paramétrage sur mainnet déploie avec de l'ETH réel et sans recours — voir [[Hardhat 02 — Hardhat Ignition, déploiement paramétré]].

---

## 🪤 Piège 4 — Committer un `.env` contenant une clé privée

```bash
git add .
git commit -m "setup"
# ❌ .env absent de .gitignore, clé privée désormais dans l'historique git
```

> [!warning] Symptôme
> La clé reste exposée dans l'historique même après suppression ultérieure du fichier — la seule remédiation fiable est de considérer la clé compromise, voir [[Hardhat 03 — Keystore chiffré & gestion des secrets]].

---

## 🪤 Piège 5 — Vérifier un contrat avec des réglages de compilation différents du déploiement

```typescript
// au déploiement : solidity: "0.8.28", optimizer activé, 200 runs
// à la vérification : solidity: "0.8.28", optimizer désactivé
// ❌ bytecode recompilé différent → vérification rejetée, alors que le code source est identique
```

Garder `hardhat.config.ts` comme unique source de vérité pour les réglages de compilation évite cette classe d'échec, voir [[Hardhat 04 — Vérification sur Etherscan]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Seul le chemin heureux est testé | Toujours tester aussi les `require`/`revert` attendus |
| Redéploiement répété sans fixture | Utiliser `loadFixture` pour les graphes de contrats coûteux à déployer |
| Paramètres de test envoyés sur mainnet | Toujours relire `parameters.json` avant un déploiement sur un réseau réel |
| `.env` committé par erreur | `.env` dans `.gitignore` avant le premier commit, pas après |
| Réglages de compilation incohérents entre déploiement et vérification | Une seule configuration de compilation, utilisée partout |
