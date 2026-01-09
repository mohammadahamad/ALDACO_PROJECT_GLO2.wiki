# Guide developpeur et maintenance

## Architecture du projet

```
ALDACO_PROJECT_GLO2/
|-- caporalCli.js          # Point d'entree CLI (declaration des commandes)
|-- src/
|   |-- exam.js            # Create/test/compare des examens
|   |-- search.js          # Recherche de questions
|   `-- vcard.js           # Generation de vCard
|-- res/                   # Donnees et fichiers generes
|-- spec/                  # Tests Jasmine
|-- package.json           # Scripts et dependances
`-- README.md
```

## Mise en place

```bash
npm install
```

Verification rapide:
```bash
node caporalCli.js readme
```

## Tests

Tests unitaires:
```bash
npm test
```

Notes:
- `createExam` et `compareExam` utilisent des interactions terminal (readline). Les tests de ces parties sont manuels.
- Les fichiers generes (PNG, VCF, GIFT, CSV) ne doivent pas etre commits par defaut.

## Organisation du code

- `caporalCli.js` declare les commandes et mappe vers les fonctions dans `src/`.
- `src/exam.js` gere la creation d'examen, la simulation et les statistiques/graphes.
- `src/search.js` charge la banque de questions et filtre selon les criteres.
- `src/vcard.js` construit les fichiers VCF.

Flux simplifie:
- createExam -> selection des questions -> generation GIFT + profil CSV
- compareExam -> lecture CSV -> rendu PNG (vega/vega-lite + canvas)

## Pistes d'evolution (moyen terme)

- Ajouter un mode non-interactif pour `compareExam` (options CLI pour la difference relative).
- Centraliser la gestion des erreurs et harmoniser les messages.
- Ajouter des tests unitaires pour les chemins non interactifs.
- Normaliser l'encodage des fichiers (UTF-8) et nettoyer les caracteres speciaux.
- Etendre la documentation utilisateur avec des exemples de jeux de donnees.

