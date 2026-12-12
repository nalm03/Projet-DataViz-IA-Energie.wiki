# Comprendre pourquoi certains modèles consomment davantage d'énergie pour une même tâche

## 1. Problématique et besoin

Aujourd’hui, il existe de nombreux modèles d’intelligence artificielle capables de réaliser les mêmes tâches. Pourtant, certains modèles consomment beaucoup plus d’énergie que d’autres.

Nous avons choisi ce sujet pour comprendre ces différences et voir si elles sont liées à la taille du modèle, à son architecture ou encore au matériel utilisé.

Notre objectif est de créer une visualisation interactive permettant de comparer les modèles et de mieux comprendre leur consommation énergétique.

## 2. Public cible et tâches

Notre visualisation s’adresse principalement aux étudiants en informatique et aux développeurs qui s’intéressent à la consommation énergétique de l’IA.

Nous souhaitons permettre à l’utilisateur de :

- Identifier les modèles qui consomment le plus ou le moins d’énergie pour une même tâche.
- Explorer les caractéristiques des modèles (nombre de paramètres, architecture) pour mieux comprendre les différences de consommation.
- Comparer la consommation énergétique d’un même modèle selon le matériel utilisé.

Ces trois tâches permettent de repérer les différences de consommation entre les modèles et d’explorer les facteurs qui pourraient les expliquer.

## 3. Sources de données choisies

### ML.ENERGY Benchmark

https://huggingface.co/datasets/ml-energy/benchmark-v3

Ce jeu de données contient des mesures de consommation énergétique de plusieurs modèles d’IA, ainsi que des informations sur le matériel utilisé et les conditions d’exécution.

Il permet notamment de comparer les résultats obtenus avec différents GPU. Cependant, toutes les configurations ne sont pas forcément disponibles pour chaque modèle et l’accès aux données doit être demandé.

### AI Energy Score

https://huggingface.co/spaces/AIEnergyScore/Leaderboard/tree/main/data/energy

Cette source contient des fichiers CSV avec des mesures de consommation énergétique pour différentes tâches, comme la génération de texte, la classification d’images ou le résumé de texte.

Les mesures sont principalement réalisées sur des GPU NVIDIA H100, ce qui limite les comparaisons entre différents types de matériel.

### Fusion des données et plan de secours

Nous prévoyons d’utiliser ML.ENERGY comme source principale, sans fusionner les deux jeux de données, car les conditions de mesure peuvent être différentes.

Si certaines données sont manquantes ou inexploitables, nous pourrons utiliser AI Energy Score comme source de secours et adapter nos visualisations.

## 4. Travaux connexes et inspirations

### ML.ENERGY Leaderboard

https://ml.energy/leaderboard/

Cette visualisation permet de comparer plusieurs modèles d’IA selon différents critères et propose des filtres pour explorer les données.

Son point fort est la quantité d’informations disponibles. Cependant, cela peut rendre la lecture difficile. Nous aimerions proposer une interface plus simple.

### CLEER Dashboard

https://cleerdash.sustainableaigroup.com/

Ce tableau de bord permet de comparer la consommation énergétique et les émissions de CO₂ de différents modèles d’IA.

Il est intéressant de pouvoir modifier les conditions d’utilisation. Cependant, une partie des résultats repose sur des estimations. Nous souhaitons davantage nous concentrer sur les mesures de consommation.

### How Hungry is AI?

https://app.powerbi.com/view?r=eyJrIjoiZjVmOTI0MmMtY2U2Mi00ZTE2LTk2MGYtY2ZjNDMzODZkMjlmIiwidCI6IjQyNmQyYThkLTljY2QtNDI1NS04OTNkLTA2ODZhMzJjMTY4ZCIsImMiOjF9

Ce tableau de bord permet de comparer différents modèles de langage à partir de plusieurs indicateurs environnementaux.

Nous aimerions aller plus loin dans la comparaison des modèles pour une même tâche et dans l’exploration des facteurs liés à leur consommation énergétique.

## 5. Organisation du groupe

### Moyens de communication

Nous utilisons Discord pour échanger sur le projet et organiser nos séances de travail, ainsi que GitHub pour partager le code, la documentation et suivre notre avancement.

### Sessions de travail prévues

| Date | Travail prévu |
| --- | --- |
| 14 décembre 2026 | Exploration des données et finalisation des maquettes. |
| 15 décembre 2026 | Séance banalisée et retours sur le projet. |
| 18 décembre 2026 | Prise en compte des retours et préparation des données. |
| 23 décembre 2026 | Développement des premières visualisations avec D3.js. |
| 4 janvier 2027 | Développement des interactions et intégration des graphiques. |
| 6 janvier 2027 | Séance banalisée et retours sur le projet. |
| 9 janvier 2027 | Corrections et tests du site. |
| 11 janvier 2027 | Préparation de la soutenance. |
| 12 janvier 2027 | Soutenance. |
| Du 13 au 23 janvier 2027 | Finalisation du projet et de la documentation. |
| 23 janvier 2027 à 23h59 | Rendu final. |

Les dates de travail hors cours pourront être adaptées selon nos disponibilités.

### Répartition des rôles

- Membre 1 : recherche, nettoyage et préparation des données.
- Membre 2 : conception et développement des visualisations.
- Membre 3 : développement des interactions et documentation.

Chaque membre participera à la conception et au développement du projet.

### Choix techniques

- Python et Pandas : préparation et nettoyage des données.
- CSV et JSON : stockage des données préparées.
- HTML, CSS et JavaScript : développement du site.
- D3.js : création des visualisations interactives.
- Git et GitHub : développement collaboratif et suivi du projet.
- GitHub Pages : publication du site.

## 6. Esquisses initiales

### 6.1. Brainstorming : les dix premières idées

Nous avons réalisé dix premières esquisses pour explorer différentes façons de répondre à notre problématique :

- Heatmap : consommation des modèles selon les tâches.
- Courbe : consommation selon le nombre de tokens générés.
- Diagramme circulaire : répartition de la consommation énergétique.
- Diagramme de Sankey : répartition de l’énergie entre les composants.
- Diagramme en barres : comparaison des modèles pour une même tâche.
- Diagramme radar : comparaison des caractéristiques des modèles.
- Nuage de points : performance et consommation énergétique.
- Diagramme en barres : nombre de sessions pour un même budget énergétique.
- Diagramme en barres avec plages d’incertitude.
- Diagramme en barres groupées : comparaison selon le GPU utilisé.

Les valeurs présentes dans les esquisses sont données à titre d’exemple.

<p align="center">
  <img width="220" height="240" alt="Heatmap" src="https://github.com/user-attachments/assets/ae87eeeb-7e9f-41a7-9ec9-0e400c24cc38" />
  <img width="220" height="240" alt="Courbe énergie et tokens" src="https://github.com/user-attachments/assets/5a9729fe-a560-4804-ba40-c9d25470158c" />
  <img width="220" height="240" alt="Diagramme circulaire" src="https://github.com/user-attachments/assets/43926d5f-f40b-4533-aed4-c5d6e8114d01" />
</p>

<p align="center">
  <img width="220" height="240" alt="Diagramme de Sankey" src="https://github.com/user-attachments/assets/0adca53c-48fe-4dcf-b453-c8f351397252" />
  <img width="220" height="240" alt="Comparaison des modèles" src="https://github.com/user-attachments/assets/f7703ac1-3566-42b9-a76f-e320ca095121" />
  <img width="220" height="240" alt="Diagramme radar" src="https://github.com/user-attachments/assets/9d98bf34-a4e8-4137-9a97-cab8864f991f" />
</p>

<p align="center">
  <img width="220" height="240" alt="Performance et énergie" src="https://github.com/user-attachments/assets/bb9c38bc-eafd-4b59-8fae-9eff48e494f7" />
  <img width="220" height="240" alt="Budget énergétique" src="https://github.com/user-attachments/assets/10f39059-fdb3-49e8-a24d-8d26abded819" />
  <img width="220" height="240" alt="Plages d'incertitude" src="https://github.com/user-attachments/assets/52f788cf-2601-4141-a5d0-4c50d3e4432a" />
</p>

<p align="center">
  <img width="220" height="240" alt="Barres groupées par GPU" src="https://github.com/user-attachments/assets/490bce97-de21-4273-a202-b1fc597e9f25" />
</p>

### 6.2. Identification des données

Pour chaque esquisse, nous avons réfléchi aux données disponibles, aux données souhaitées et à celles que nous pourrions calculer ou simuler.

Les principales données identifiées sont :

- Le modèle et la tâche réalisée.
- La consommation énergétique.
- Le type et le nombre de GPU.
- Le nombre de paramètres totaux et actifs.
- L’architecture du modèle.
- La puissance moyenne et le temps d’exécution.
- Le nombre de tokens générés.
- Les scores de performance.

Nous devons encore vérifier la disponibilité de certaines de ces informations. Nous pourrons aussi calculer les écarts de consommation entre les modèles et la consommation par token si les données le permettent.

### 6.3. Cibler : Crazy 8s

Parmi les dix premières idées, nous avons choisi d’approfondir le diagramme en barres, car il permet de comparer facilement la consommation énergétique des modèles pour une même tâche.

Nous avons exploré les huit variantes suivantes :

1. Menu déroulant pour choisir la tâche.
2. Sélection des modèles.
3. Curseur de consommation maximale.
4. Barres groupées par GPU.
5. Plusieurs panneaux selon les tâches.
6. Infobulles détaillées.
7. Indicateur de performance.
8. Comparaison avec un modèle de référence.

<p align="center">
  <img width="550" alt="Crazy 8s" src="https://github.com/user-attachments/assets/9adbad3f-a14c-4f2e-a497-2c97291723fc" />
</p>

### 6.4. Raffiner : les trois variantes retenues

Nous avons retenu les variantes 4, 6 et 7, car elles permettent d’explorer différents aspects de notre problématique.

#### Variante 4 : Barres groupées par GPU

Ce graphique permet de comparer la consommation énergétique d’un même modèle selon le GPU utilisé et d’étudier l’influence du matériel.

#### Variante 6 : Infobulles détaillées

En survolant une barre, l’utilisateur peut consulter les caractéristiques du modèle, comme son architecture, son nombre de paramètres, le GPU utilisé, la puissance moyenne et la durée d’exécution équivalente.

#### Variante 7 : Indicateur de performance

Ce graphique combine des barres représentant la consommation énergétique et une courbe représentant le taux de réussite. Il permet de voir si les modèles les plus énergivores obtiennent aussi de meilleurs résultats, à condition de disposer de scores de performance comparables.

#### Maquettes numériques

Nous avons réalisé une version interactive de ces trois variantes en HTML, CSS et JavaScript. Les variantes 4 et 7 proposent également un mode d’affichage adapté aux personnes daltoniennes.

Les trois maquettes sont regroupées dans un fichier HTML et utilisent actuellement des données fictives pour tester les graphiques et les interactions.

### 6.5. Approche de conception envisagée

Nous souhaitons partir de ces trois maquettes pour développer notre visualisation finale avec D3.js.

Nous envisageons de regrouper les graphiques dans une même interface, avec des filtres par tâche, modèle, architecture et GPU. Nous aimerions également relier les graphiques entre eux pour faciliter la comparaison des modèles.

Nous adapterons nos visualisations en fonction des données disponibles et des retours du professeur et des autres groupes.