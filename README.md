# GTM — Galaxy Training Manager

Application métier de gestion et de pilotage des activités de formation, conçue et développée en autonomie dans le cadre de mon stage chez **Galaxy Solutions**.

GTM associe développement web, gestion d’une base de données relationnelle, indicateurs de Business Intelligence et analyse statistique exploratoire.

**Étude de cas :** [voir le projet sur le portfolio](https://godwin-elie-portfolio.vercel.app/projets/gtm)  
**Dépôt GitHub :** [Godwin-08/GTM](https://github.com/Godwin-08/GTM)

## Besoin métier

Galaxy Solutions organise des formations professionnelles pour des entreprises. Le suivi des formations, des sessions, des clients, des participants, des formateurs et des inscriptions nécessite une vision commune des données.

GTM centralise ces informations dans une application web. Elle permet de gérer les opérations de formation, de suivre l’activité à l’aide d’un tableau de bord et d’explorer les profils clients avec une ACP.

## Fonctionnalités principales

- Gérer les formations, les domaines, les sessions, les clients, les participants et les formateurs.
- Enregistrer les inscriptions et suivre leur statut : confirmée, liste d’attente ou annulée.
- Importer des participants depuis un fichier CSV ou XLSX.
- Appliquer des filtres combinés aux listes et au tableau de bord.
- Gérer les accès selon trois rôles : Administrateur, Gestionnaire et Formateur.
- Suivre les indicateurs de l’activité et les points d’attention.
- Exporter des données en CSV et Excel, ainsi que des documents en PDF.
- Explorer les profils d’activité avec une analyse en composantes principales.

## Architecture et gestion des données

L’application suit une architecture modulaire en couches :

```text
Interface Jinja2, HTML, Tailwind CSS et JavaScript
                         ↓
                 Routes et API Flask
                         ↓
                 Services métier
                         ↓
             Modèles SQLAlchemy
                         ↓
                    MySQL
```

La base de données relationnelle organise les entités métier autour des formations, des sessions, des clients et des inscriptions. Les relations et contraintes d’intégrité sont définies dans `database/schema_galaxy_solutions.sql`.

Les services applicatifs séparent notamment les règles métier, les permissions, les statistiques, les alertes, les imports et les exports.

## Tableau de bord et indicateurs

Le tableau de bord général présente six indicateurs clés :

1. Sessions actives
2. Clients actifs
3. Participants distincts ayant une inscription confirmée
4. Taux moyen de remplissage
5. Nombre de formations au catalogue ou dispensées selon le périmètre
6. Formateurs mobilisés

Il comprend cinq graphiques interactifs :

- activité par domaine ;
- activité par client ;
- activité par formateur ;
- évolution des inscriptions ;
- taux de remplissage.

Les filtres combinables portent sur l’année, le domaine, le client et le formateur. Ils sont appliqués côté serveur.

### Points d’attention

Le système signale notamment :

- les sessions dont le remplissage est inférieur à **40 % à J-7** ;
- les clients inactifs depuis au moins **six mois** ;
- une progression de **5 % de l’activité sur trois mois**.

## Analyse statistique : ACP

Le module d’ACP propose une analyse exploratoire et descriptive des profils clients. Elle porte sur une matrice de **30 clients × 12 formations**, construite à partir de **484 inscriptions confirmées**.

| Axe | Variance expliquée |
|---|---:|
| F1 | 18,5 % |
| F2 | 15,8 % |

L’interprétation du plan factoriel s’appuie sur les **cos²**, qui renseignent sur la qualité de représentation, et sur les **contributions**, qui indiquent le poids des éléments dans la construction des axes. L’ACP aide à explorer les profils ; elle ne constitue pas un modèle prédictif.

## Captures d’écran

### Tableau de bord GTM

![Tableau de bord GTM](https://godwin-elie-portfolio.vercel.app/_next/image?q=75&url=%2Fimages%2Fprojects%2Fgtm-dashboard-demo.png&w=3840)

### Modèle relationnel GTM

![Modèle relationnel GTM](https://godwin-elie-portfolio.vercel.app/_next/image?q=75&url=%2Fimages%2Fprojects%2Fgtm-mld.png&w=3840)

### Analyse ACP

![Analyse ACP](screens/gtm_acp_desktop.png)

![Graphique ACP en deux dimensions](screens/gtm_acp_graphique_2d.png)

![Diagramme de classes](screens/diagramme_classes.png)

## Technologies utilisées

### Application et base de données

- Python 3.11+
- Flask
- Flask-Login
- Flask-SQLAlchemy et SQLAlchemy
- Flask-Migrate et Alembic
- MySQL 8.0 et PyMySQL

### Interface et visualisation

- HTML5
- Jinja2
- Tailwind CSS
- Alpine.js
- JavaScript
- Chart.js

### Analyse et exports

- Pandas et NumPy pour les calculs et l’ACP
- openpyxl pour les fichiers Excel
- ReportLab pour les documents PDF

### Tests et exécution

- pytest et `unittest`
- Docker
- Gunicorn

## Installation et exécution locale

### Prérequis

- Python 3.11 ou supérieur
- MySQL 8.0 ou supérieur
- Git

### Installation

```bash
git clone https://github.com/Godwin-08/GTM.git
cd GTM

python -m venv venv
```

Activez l’environnement virtuel.

Sous Windows PowerShell :

```powershell
.\venv\Scripts\Activate.ps1
```

Sous Linux ou macOS :

```bash
source venv/bin/activate
```

Installez les dépendances :

```bash
pip install -r requirements.txt
```

Copiez le modèle de configuration, puis renseignez les paramètres de connexion à MySQL dans `.env`.

Sous Windows PowerShell :

```powershell
Copy-Item .env.example .env
```

Sous Linux ou macOS :

```bash
cp .env.example .env
```

Initialisez la base de données et, si nécessaire, chargez les données de démonstration :

```bash
python init_db.py --seed
```

> L’option `--seed` réinitialise le schéma avant le chargement des données. Utilisez-la uniquement sur une base de développement dont les données peuvent être remplacées.

Lancez l’application :

```bash
python run.py
```

## Structure du dépôt

```text
.
├── app/
│   ├── blueprints/       # Rendu des pages web
│   ├── models/           # Modèles SQLAlchemy
│   ├── routes/           # Routes et API Flask
│   ├── services/         # Règles métier, statistiques et exports
│   ├── templates/        # Pages Jinja2
│   └── utils/
├── database/
│   ├── schema_galaxy_solutions.sql
│   └── seed_demo_data.sql
├── public/
│   └── static/           # CSS, JavaScript, icônes et bibliothèques locales
├── screens/              # Captures d’écran et diagrammes
├── scripts/              # Scripts utilitaires et de migration
├── tests/                # Tests automatisés
├── .env.example
├── requirements.txt
├── init_db.py
├── run.py
└── wsgi.py
```

## Tests

Le projet comprend **166 tests automatisés**. La dernière exécution documentée indique que les 166 tests ont réussi. Ils couvrent notamment l’authentification, les permissions, les règles métier, les statistiques, les exports, les imports et l’ACP.

Cette mention reprend une exécution documentée ; les tests n’ont pas été réexécutés pour la rédaction de ce README.

Pour lancer la suite dans un environnement où pytest est installé :

```bash
pytest
```

## Limites et perspectives

Le projet utilise un **jeu de démonstration déterministe** afin de respecter la confidentialité des données. Les résultats produits dans cet environnement illustrent le fonctionnement de l’application et ne doivent pas être interprétés comme des données réelles d’activité de Galaxy Solutions.

L’ACP a une vocation exploratoire et descriptive ; elle ne prédit pas les comportements futurs.

Deux pistes d’évolution sont identifiées :

- ajouter une pagination côté serveur pour les catalogues dépassant 10 000 entrées ;
- mettre en place des tests de bout en bout automatisés avec Playwright.
