# Guide utilisateur

## Prerequis

- Node.js (version LTS conseillee)
- npm

## Setup (PowerShell)

1. Ouvrir PowerShell et aller dans le dossier du projet:
   ```bash
   cd <Path>\<To>\ALDACO_PROJECT_GLO2
   ```

2. Installer les dependances:
   ```bash
   npm install
   ```

3. Verifier que la CLI fonctionne:
   ```bash
   node caporalCli.js readme
   ```

## Lancer le programme

Les commandes suivantes couvrent les principales fonctions du logiciel.

### readme

Affiche le README.

```bash
node caporalCli.js readme
```

### searchQuestion

Recherche une question par mot-cle, ID ou type. L'option `--all` affiche tous les details.

```bash
node caporalCli.js searchQuestion "photosynthese" --all
node caporalCli.js searchQuestion "non" "EM U5 p34 Gra1.1"
node caporalCli.js searchQuestion "non" "EM U5 p34 Gra1.1" "vrai-faux"
```

### createExam

Cree un examen a partir d'une liste d'IDs (entre 15 et 20, uniques).

```bash
node caporalCli.js createExam "TestExam" "ID1,ID2,ID3,..." "Auteur"
```

Fichiers generes:
- Examen: `res/examCreated/<NomExam>.gift`
- Profil: `res/profiles/<NomExam>.csv`

### testExam

Simule un examen et calcule une note.

```bash
node caporalCli.js testExam "./res/SujetB_data/EM-U4-p32_33-Review.gift" "answer[EM-U4-p32_33-Review].txt"
```

### createVcard

Cree une vCard pour un enseignant.

```bash
node caporalCli.js createVcard "Nom Prenom" "email@example.com" "UTT" "0612345678"
```

Fichier genere:
- `res/vcard/<Nom_Prenom>.vcf`

### compareExam

Statistiques pour 1 examen ou comparaison entre plusieurs examens.

```bash
node caporalCli.js compareExam test1.csv
node caporalCli.js compareExam test1.csv test2.csv
```

Notes:
- 1 fichier: affiche des statistiques simples et genere `res/stats/stat_*.png`
- plusieurs fichiers: genere `res/stats/comparison_*.png` et propose une difference relative

## Fichiers d'entree utiles

- Banques d'examens GIFT: `res/SujetB_data/*.gift`
- Reponses etudiants: `res/userAnswer/*.txt`

