# S17-03 — Product Feed Required-Field Audit

Free-light local, advisory et read-only. Ouvrir `index.html` directement dans un navigateur. Charger la convention et le CSV synthétiques, puis cliquer **Analyser localement**.

Le preview ne se connecte pas à Shopify, ne contacte aucun canal et ne promet pas l'approbation d'un feed. Les données restent dans le navigateur; ne collez pas de données privées.

## Création qualité

- CSV RFC4180 borné, convention JSON déclarative, rapport d'exceptions exportable.
- Aucun backend, API, OAuth, correction automatique, optimisation ou soumission.
- Limite visible : 100 lignes et une convention à la fois.
- Anti-indexation activée par défaut (`robots.txt` et balises `noindex`).
