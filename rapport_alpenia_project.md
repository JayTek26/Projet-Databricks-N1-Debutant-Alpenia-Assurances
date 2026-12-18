# Rapport écrit — Alpenia Lakehouse (Niveau 1)

## 1. Mise en place de l’environnement et organisation des données

Le notebook `01_setup` prépare l’environnement dans Unity Catalog. Il crée le catalogue `alpenia_dev`, le schéma `bronze` ainsi que le volume `landing` destiné à recevoir les fichiers sources. Le chemin utilisé dans les notebooks est `/Volumes/alpenia_dev/bronze/landing`.

Le notebook supprime d’abord, si elles existent, les six tables `brz_` afin de repartir d’un état propre, puis crée les objets nécessaires. Les tables sont ensuite enregistrées dans le schéma `alpenia_dev.bronze` à partir des DataFrames lus dans le volume.

Les six tables utilisées sont :
- `brz_contracts` : contrats ;
- `brz_clients` : clients ;
- `brz_pricing` : tarification ;
- `brz_claims` : sinistres ;
- `brz_web_events` : événements web ;
- `brz_expertises` : expertises.

Les appels à `saveAsTable()` ne précisent pas de clause `LOCATION` : dans ce notebook, les tables sont donc créées comme tables managées par Unity Catalog. Une table managée est gérée par le catalogue, y compris pour le stockage de ses données. À l’inverse, une table externe référence un emplacement de stockage défini explicitement ; sa suppression dans le catalogue ne supprime normalement pas les fichiers de cet emplacement.

## 2. Lecture des fichiers et ingestion dans les tables Bronze

Le notebook `02_ingestion` lit les fichiers présents dans le volume `landing`, avec un format et des options adaptés à chaque source :

| Source | Format et options de lecture | Nombre de lignes |
|---|---|---:|
| `contracts` | CSV, en-tête présent, séparateur `;` | 4 000 |
| `clients` | CSV, en-tête présent | 3 000 |
| `pricing` | CSV, en-tête présent | 6 |
| `claims` | Parquet | 24 000 |
| `web_events` | JSON | 90 000 |
| `expertises` | JSON multiligne (`multiLine = true`) | 450 |

Les schémas affichés après lecture montrent que les colonnes des fichiers CSV sont initialement interprétées comme des chaînes de caractères. Les autres sources conservent des types issus de leur format : par exemple, `claims` contient déjà des horodatages et des montants numériques ; `web_events` contient un champ `quote` imbriqué ; `expertises` contient un tableau `items_replaced`.

Les six DataFrames sont écrits au format Delta dans les tables `alpenia_dev.bronze.brz_*`. Le mode utilisé est `overwrite`, avec l’option `overwriteSchema = true`. Le contrôle effectué à la fin du notebook compare le nombre de lignes attendu au nombre réellement enregistré. Les six contrôles sont conformes : 4 000 contrats, 3 000 clients, 6 lignes de tarification, 24 000 sinistres, 90 000 événements web et 450 expertises.

Le mode `overwrite` remplace le contenu de la table à chaque exécution. Il permet donc ici de relancer l’ingestion sans empiler les mêmes lignes : les volumes restent identiques. En revanche, il ne convient pas tel quel à une ingestion quotidienne qui doit conserver les données précédentes, puisqu’il écraserait le contenu existant. Dans ce cas, il faudrait envisager une ingestion incrémentale (`append`) avec une stratégie de déduplication ou de mise à jour (`MERGE`), ou utiliser Auto Loader pour suivre les fichiers déjà traités.

## 3. Pourquoi Delta plutôt qu’un simple fichier Parquet ?

Les tables Bronze sont enregistrées au format Delta. Delta s’appuie sur des fichiers Parquet et ajoute un journal de transactions qui permet notamment de suivre les versions successives d’une table.

Les notebooks illustrent plusieurs avantages de Delta :
- les écritures sont transactionnelles : une opération d’écriture remplace la table de manière cohérente ;
- l’historique des opérations est consultable avec `DESCRIBE HISTORY` ;
- les anciennes versions peuvent être interrogées avec `VERSION AS OF`, tant que les fichiers nécessaires sont encore disponibles ;
- une table peut être restaurée à une version antérieure avec `RESTORE TABLE`.

Ces fonctionnalités sont utiles pour contrôler les modifications et récupérer des données après une mauvaise mise à jour.

## 4. Typage et enrichissement des tables

Le notebook `03_transformations` reprend les six tables Bronze et convertit les colonnes vers des types adaptés à leur usage. La fonction `replace_delta_table()` met en cache le DataFrame, déclenche son calcul, puis réécrit la table Delta en `overwrite` avec `overwriteSchema = true`. Le cache est ensuite libéré.

Les transformations réalisées sont les suivantes :

- **Contrats (`brz_contracts`)** : `start_date` devient une date au format `dd/MM/yyyy` et `annual_premium_eur` devient un nombre `double`.
- **Clients (`brz_clients`)** : `signup_date` devient une date et `birth_year` un entier.
- **Tarification (`brz_pricing`)** : `base_premium_eur` est converti en `decimal(7,2)`, `rate_per_1k_eur` en `decimal(5,2)` et `valid_from` en date.
- **Sinistres (`brz_claims`)** : les dates de déclaration et de règlement sont converties en horodatages ; les montants deviennent des `double`. Une colonne `settlement_days` est calculée à partir de l’écart entre `settled_ts` et `declared_ts`, exprimé en jours et arrondi à une décimale.
- **Événements web (`brz_web_events`)** : `event_ts` devient un horodatage. Le champ imbriqué `quote` est aplati en deux colonnes, `quote_product` et `quote_premium_eur`, puis le champ d’origine est supprimé.
- **Expertises (`brz_expertises`)** : `opened_at` et `closed_at` deviennent des horodatages. `items_count` indique le nombre d’éléments remplacés et `is_open` indique si `closed_at` est nul.

Ces transformations rendent les données plus faciles à analyser en SQL et ajoutent des informations dérivées utiles, sans modifier les fichiers sources déposés dans le volume.

## 5. Contrôles de qualité après transformation

Le notebook `03_transformations` vérifie le schéma et le nombre de lignes après les conversions. Les nombres de lignes restent identiques à ceux de l’ingestion :

| Table | Nombre attendu | Nombre obtenu | Résultat |
|---|---:|---:|---|
| `brz_contracts` | 4 000 | 4 000 | Conforme |
| `brz_clients` | 3 000 | 3 000 | Conforme |
| `brz_pricing` | 6 | 6 | Conforme |
| `brz_claims` | 24 000 | 24 000 | Conforme |
| `brz_web_events` | 90 000 | 90 000 | Conforme |
| `brz_expertises` | 450 | 450 | Conforme |

Le contrôle des valeurs NULL ne relève aucun NULL dans les cinq premières tables. Dans `brz_expertises`, 52 valeurs NULL sont présentes dans `closed_at`. Elles sont attendues : elles correspondent aux expertises qui ne sont pas encore clôturées. Aucune autre colonne ne présente de NULL dans le résultat affiché.

Le contrôle confirme donc que les conversions n’ont pas fait perdre de lignes et qu’aucun NULL inattendu n’a été détecté dans les résultats du notebook.

## 6. Exploration SQL et principaux constats métier

Le notebook `04_exploration` utilise les tables Bronze transformées pour répondre à cinq questions métier.

### Q1 — Contrats actifs par ville et par produit

L’analyse compte 3 390 contrats actifs sur un total de 4 000. Le produit auto domine dans les trois villes : Bruxelles compte 632 contrats auto actifs, Paris 630 et Luxembourg 608. Pour l’habitation, Luxembourg arrive en tête avec 535 contrats, tandis que Bruxelles en compte 474.

### Q2 — Nombre et montants des sinistres par ville

Les 24 000 sinistres sont rattachés à un contrat. Leur répartition est de 8 062 sinistres à Bruxelles, 8 046 à Paris et 7 892 à Luxembourg. Luxembourg présente le montant total réglé le plus élevé, environ 14,63 M€, avec un montant moyen d’environ 1 815 €. Paris suit avec environ 14,33 M€, puis Bruxelles avec environ 14,24 M€. L’écart entre les villes reste inférieur à 3 %.

### Q3 — Délai moyen de règlement par nature de sinistre

Les délais moyens observés sont proches, compris entre 49,8 et 51,1 jours selon la nature du sinistre. Les catastrophes naturelles présentent le délai le plus long, mais l’écart maximal n’est que de 1,3 jour. Dans cette analyse, la nature du sinistre ne semble donc pas expliquer à elle seule les délais de règlement.

### Q4 — Clients ayant abandonné le plus de devis

La requête identifie les dix clients ayant le plus grand nombre d’événements `quote_abandoned`. CL-001297 arrive en tête avec 17 abandons, suivi de CL-000207 avec 15. CL-002019 et CL-000096 en comptent 14 chacun. Six clients sont ensuite à égalité avec 13 abandons. Ces résultats peuvent servir à identifier des clients à cibler dans une action de relance commerciale.

### Q5 — Coût des expertises et expertises encore ouvertes

Les 450 expertises représentent un coût total d’environ 190 199 €. Parmi elles, 52 sont encore ouvertes. L’incendie est le poste le plus coûteux, avec environ 36 163 € pour 80 expertises. Les catastrophes naturelles comptent le plus grand nombre d’expertises ouvertes, soit 12.

## 7. Métadonnées, historique Delta et restauration

Le notebook `04_exploration` utilise `DESCRIBE DETAIL` pour consulter les métadonnées de `brz_contracts` et `DESCRIBE HISTORY` pour examiner ses versions. L’historique présenté dans le notebook distingue notamment :
- **version 0** : écriture initiale réalisée par `02_ingestion`, avec les 4 000 lignes ;
- **version 1** : réécriture effectuée par `03_transformations`, notamment pour convertir `start_date` en type `DATE`.

Une nouvelle exécution de `02_ingestion` en `overwrite` ajoute une nouvelle version à l’historique, même si le nombre de lignes de la table reste inchangé. L’historique permet ainsi de retracer les opérations successives et de comprendre à quel moment une table a été modifiée.

Le notebook `Bonus` illustre ce mécanisme sur `brz_pricing`. Une mise à jour SQL double temporairement `base_premium_eur` pour les lignes de Paris. Le notebook consulte ensuite une version antérieure avec `VERSION AS OF`, puis utilise `RESTORE TABLE ... TO VERSION AS OF 4` pour restaurer la table à la version 4. Cet exercice montre comment revenir à un état antérieur après une modification erronée.

Le notebook Bonus exécute également `OPTIMIZE` sur `brz_web_events` et `VACUUM` sur `brz_pricing`. `OPTIMIZE` vise à réorganiser les fichiers de données pour améliorer les performances de lecture. `VACUUM` supprime les fichiers devenus inutiles lorsqu’ils dépassent la durée de rétention applicable. Dans l’exercice, la lecture de la version 1 reste possible après le `VACUUM` standard, car les fichiers concernés sont encore dans la période de rétention par défaut (7 jours). Une version peut donc rester visible dans `DESCRIBE HISTORY` sans que ses données soient nécessairement encore accessibles si les fichiers correspondants ont été supprimés.

## 8. Conclusion

Ce travail met en place un premier Lakehouse avec Unity Catalog, un volume de dépôt `landing` et six tables Bronze au format Delta. Les fichiers de différentes sources sont ingérés, contrôlés, typés et enrichis dans les notebooks successifs. Les contrôles confirment la conservation des volumes et l’absence de NULL inattendus, à l’exception des 52 valeurs de `closed_at` attendues pour les expertises ouvertes.

Enfin, les requêtes SQL permettent d’exploiter les données sous un angle métier, tandis que les fonctionnalités Delta (`DESCRIBE HISTORY`, time travel, `RESTORE`, `OPTIMIZE` et `VACUUM`) apportent des moyens de suivi, d’optimisation et de récupération.

---

*Éléments de preuve issus des notebooks : contrôles de comptage de `02_ingestion` et `03_transformations`, contrôle des NULL de `03_transformations`, requêtes et interprétations de `04_exploration`, ainsi que les manipulations d’historique et de maintenance du notebook `Bonus`.*
