# datahub-sample

Exemple de metadata-as-code [DataHub](https://datahubproject.io/) décrivant un **Entrepôt de Données de Santé (EDS) virtuel** (données fictives inspirées de l'AP-HP, pas le véritable système de production) : data products, datasets, domaines, glossaire métier, tags et propriétés structurées de conformité **HealthDCAT-AP / EHDS**.

Toutes les métadonnées sont déclarées en YAML, au format lu par le connecteur d'ingestion [`aphp/datahub-yaml-source`](https://github.com/aphp/datahub-yaml-source) — un bloc par entité DataHub (`kind: DATASET`, `kind: DATA_PRODUCT`, `kind: GLOSSARY_TERM`, ...), séparés par `---`.

## Structure du dépôt

Chaque répertoire correspond à une couche du pipeline de données et contient un unique fichier `assets.yml` :

| Répertoire | Contenu |
| --- | --- |
| `setup/` | Référentiel partagé : plateformes de données, tags, glossaire, propriétés structurées HealthDCAT-AP, domaines |
| `raw-layer/` | Copies brutes des données sources (PostgreSQL `ehr`) : patient, actes, diagnostics, biologie, PMSI, prescriptions... |
| `transform-layer/` | Copies techniques des données brutes dans l'entrepôt DuckDB |
| `semantic-layer/` | Modèle sémantique aligné FHIR R4 (ressources `Patient`, `Encounter`, `Condition`, ...) |
| `sharing-layer/` | Pipelines Airflow (`DATA_FLOW`/`DATA_JOB`) exportant les données vers S3 au format NDJSON pour le partage externe |
| `quality-layer/` | Assertions de qualité de données (fraîcheur, complétude...) |
| `observability-layer/` | Profils de datasets (statistiques par colonne, volumétrie) |
| `dataproduct-layer/` | Data Products exposés aux utilisateurs finaux (Cohort360, Pilote, Datalab), avec leur documentation et leurs métadonnées HealthDCAT-AP |

## Valider les métadonnées

La recette [`recipe-validate.toml`](./recipe-validate.toml) contrôle la cohérence du dépôt sans rien envoyer à DataHub :

```bash
pip install "datahub-yaml-source>=1.0.0"
datahub ingest -c recipe-validate.toml
```

La commande échoue si un document cite un dataset, une colonne, un tag ou un terme non déclaré, si une clé YAML est dupliquée ou si un champ n'est pas reconnu. Une clé dupliquée ou un champ non reconnu l'arrête à la première erreur ; les références et colonnes en défaut sont listées ensemble. Le workflow [`validate.yml`](./.github/workflows/validate.yml) la lance sur chaque pull request et sur `main`.

Pour importer ces métadonnées, `path` peut désigner la racine du dépôt à partir de la version 0.12.0 du connecteur. Une version antérieure lit aussi les fichiers YAML de `.github/` : listez plutôt les répertoires de couche dans `path`.

## Glossaire et modèle de domaine

Le vocabulaire métier (concepts patient, séjour, PMSI, codifications...) et les décisions de modélisation sont documentés dans [`GLOSSARY.md`](./GLOSSARY.md). À consulter avant d'ajouter ou de renommer un terme de glossaire, pour éviter de recréer un doublon.

## Conformité HealthDCAT-AP

Les propriétés structurées `healthdcatap.*` déclarées dans `setup/assets.yml` sont les définitions canoniques de [`dh-healthdcat`](https://github.com/davidouagne/datahub-healthdcat-ap-exporter) (`dh-healthdcat properties`), alignées sur **HealthDCAT-AP Release 8** : base légale RGPD, catégorie de données de santé, éditeur, droits d'accès, couverture temporelle/géographique, etc. Elles s'appliquent aux `DATA_PRODUCT` et, pour certaines (URL d'accès et de téléchargement, format et statut de distribution), aux `DATASET`.

L'export HealthDCAT-AP de ces métadonnées demande `dh-healthdcat` 0.8.0 ou plus, avec une URI de base déclarée dans le profil (`base_uri`) ou par `--base-uri` : voir les guides de migration [0.3.0](https://github.com/davidouagne/datahub-healthdcat-ap-exporter/blob/main/docs/migration-0.3.0.md) et [0.6.0](https://github.com/davidouagne/datahub-healthdcat-ap-exporter/blob/main/docs/migration-0.6.0.md). Une instance DataHub chargée avec les anciennes définitions est à recréer : DataHub refuse de retirer une valeur autorisée ou un type d'entité d'une propriété existante.

## Contribution

Les contributions sont les bienvenues via issues et pull requests sur [github.com/aphp/datahub-sample](https://github.com/aphp/datahub-sample). Voir [`CONTRIBUTING.md`](./CONTRIBUTING.md) pour le guide complet.

## Licence

Apache-2.0 — voir [LICENSE](LICENSE). Développé par David Ouagne.
