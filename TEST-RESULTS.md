# S17-03 — résultats de validation locale

- Golden path : convention synthétique → CSV synthétique → analyse → exceptions → export CSV.
- Cas attendus : colonne manquante, valeur vide, URL invalide, nombre négatif, valeur hors convention, longueur excessive, doublon et ligne conforme.
- Sécurité : traitement local/read-only, aucune API, aucun credential, aucune donnée privée.
