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

Nous avons choisi ces trois tâches pour permettre à l’utilisateur de repérer les différences de consommation entre les modèles, puis de chercher ce qui pourrait les expliquer.

## 3. Sources de données choisies

### ML.ENERGY Benchmark

https://huggingface.co/datasets/ml-energy/benchmark-v3

Ce jeu de données contient des mesures de consommation énergétique de plusieurs modèles d’IA, ainsi que des informations sur le matériel utilisé et les conditions d’exécution.

Cette source nous intéresse car elle correspond directement à notre sujet et permet notamment de comparer les résultats obtenus avec différents GPU.

Cependant, toutes les configurations ne sont pas forcément disponibles pour chaque modèle. Il est également nécessaire de demander l’accès aux données sur Hugging Face.

### AI Energy Score

https://huggingface.co/spaces/AIEnergyScore/Leaderboard/tree/main/data/energy

Cette source contient des fichiers CSV avec des mesures de consommation énergétique pour différentes tâches, comme la génération de texte, la classification d’images ou le résumé de texte.

Elle permet de comparer plusieurs modèles réalisant une même tâche. Cependant, les mesures sont principalement réalisées sur des GPU NVIDIA H100, ce qui limite les comparaisons entre différents types de matériel.

### Fusion des données et plan de secours

Nous prévoyons d’utiliser ML.ENERGY comme source principale. Nous ne prévoyons pas de fusionner les deux jeux de données, car les conditions de mesure peuvent être différentes.

Si certaines données sont manquantes ou inexploitables, nous pourrons utiliser AI Energy Score comme source de secours et adapter nos visualisations aux données disponibles.

## 4. Travaux connexes et inspirations

### ML.ENERGY Leaderboard

https://ml.energy/leaderboard/

Cette visualisation permet de comparer plusieurs modèles d’IA selon différents critères. Elle propose également des filtres pour explorer les données.

Son point fort est la quantité d’informations disponibles sur les modèles et leurs conditions d’exécution.

Cependant, elle contient beaucoup d’informations, ce qui peut rendre la lecture difficile. Nous aimerions proposer une interface plus simple pour comprendre les différences de consommation entre les modèles.

### CLEER Dashboard

https://cleerdash.sustainableaigroup.com/

Ce tableau de bord permet de comparer la consommation énergétique et les émissions de CO₂ de différents modèles d’IA.

Nous trouvons intéressant de pouvoir modifier les conditions d’utilisation et observer les différences entre les modèles.

Cependant, une partie des résultats repose sur des estimations. Nous souhaitons davantage nous concentrer sur les mesures de consommation et les caractéristiques techniques des modèles.

### How Hungry is AI?

https://app.powerbi.com/view?r=eyJrIjoiZjVmOTI0MmMtY2U2Mi00ZTE2LTk2MGYtY2ZjNDMzODZkMjlmIiwidCI6IjQyNmQyYThkLTljY2QtNDI1NS04OTNkLTA2ODZhMzJjMTY4ZCIsImMiOjF9

Ce tableau de bord présente des données sur l’impact environnemental de différents modèles de langage.

Son point fort est de présenter plusieurs indicateurs environnementaux et de permettre la comparaison entre différents modèles.

Dans notre projet, nous souhaitons davantage mettre en évidence les facteurs qui peuvent expliquer les différences de consommation énergétique pour une même tâche.

## 5. Organisation du groupe

### Moyens de communication

Nous utilisons Discord pour échanger sur le projet, partager nos idées et organiser nos séances de travail.

Nous utilisons également GitHub pour partager le code, la documentation et suivre l’avancement du projet.

### Sessions de travail prévues

| Date | Travail prévu |
| --- | --- |
| 14 décembre 2026 | Exploration des données et finalisation des maquettes. |
| 15 décembre 2026 | Séance banalisée et retours sur le projet. |
| 18 décembre 2026 | Prise en compte des retours et préparation des données. |
| 23 décembre 2026 | Développement des premières visualisations avec D3.js. |
| 4 janvier 2027 | Développement des interactions et intégration des visualisations. |
| 6 janvier 2027 | Séance banalisée et retours sur l’avancement du projet. |
| 9 janvier 2027 | Corrections, améliorations et tests du site. |
| 11 janvier 2027 | Préparation et répétition de la soutenance. |
| 12 janvier 2027 | Soutenance du projet. |
| Du 13 au 23 janvier 2027 | Finalisation du projet et de la documentation. |
| 23 janvier 2027 à 23h59 | Rendu final du projet. |

Les dates de travail hors cours sont prévisionnelles et pourront être adaptées selon nos disponibilités.

### Répartition des rôles

- Membre 1 : recherche, nettoyage et préparation des données.
- Membre 2 : conception et développement des visualisations.
- Membre 3 : développement des interactions et documentation.

Chaque membre participera également à la conception et au développement du projet.

### Choix techniques

Nous prévoyons d’utiliser les outils suivants :

- Python et Pandas pour le nettoyage et la préparation des données.
- CSV et JSON pour le stockage des données préparées.
- HTML, CSS et JavaScript pour le développement du site.
- D3.js pour la création des visualisations interactives.
- Git et GitHub pour le développement collaboratif et le suivi du projet.
- GitHub Pages pour la publication du site.

## 6. Esquisses initiales

### 6.1. Brainstorming : les dix premières idées

Lors de notre phase de brainstorming, nous avons imaginé dix pistes de visualisation pour répondre à notre problématique :

- Une heatmap pour comparer la consommation énergétique des modèles selon les tâches.
- Une courbe pour observer la consommation selon le nombre de tokens générés.
- Un diagramme circulaire pour représenter la répartition de la consommation énergétique.
- Un diagramme de Sankey pour représenter la répartition de l’énergie entre les composants.
- Un diagramme en barres pour comparer la consommation des modèles pour une même tâche.
- Un diagramme radar pour comparer plusieurs caractéristiques des modèles.
- Un nuage de points pour comparer la performance et la consommation énergétique.
- Un diagramme en barres pour comparer le nombre de sessions réalisables avec un même budget énergétique.
- Un graphique avec des plages d’incertitude autour des estimations de consommation.
- Un diagramme en barres groupées pour comparer la consommation selon le GPU utilisé.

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

Pour chaque esquisse, nous avons identifié les données disponibles, celles que nous aimerions avoir et celles que nous pourrions calculer ou simuler.

Les principales données qui nous intéressent sont :

- Le nom du modèle.
- La tâche réalisée.
- La consommation énergétique.
- Le type et le nombre de GPU utilisés.
- Le nombre de paramètres totaux et actifs.
- L’architecture du modèle.
- La puissance moyenne.
- Le temps d’exécution.
- Le nombre de tokens générés.
- Les scores de performance.

Nous devons encore vérifier la disponibilité de certaines de ces informations dans notre jeu de données.

Nous pourrons également calculer des indicateurs, comme les écarts de consommation entre les modèles ou la consommation par token, lorsque les données nécessaires sont disponibles.

### 6.3. Cibler : Crazy 8s

Parmi nos dix premières idées, nous avons choisi d’approfondir le diagramme en barres, car il permet de comparer facilement la consommation énergétique de plusieurs modèles pour une même tâche.

Nous avons ensuite imaginé différentes variantes de ce graphique :

- Variante 1 : menu déroulant pour choisir la tâche.
- Variante 2 : sélection des modèles à afficher.
- Variante 3 : curseur de consommation maximale.
- Variante 4 : diagramme en barres groupées par GPU.
- Variante 5 : plusieurs panneaux selon les tâches.
- Variante 6 : infobulles détaillées.
- Variante 7 : indicateur de performance.
- Variante 8 : comparaison avec un modèle de référence.

<p align="center">
  <img width="550" alt="Crazy 8s : huit variantes du diagramme en barres" src="https://github.com/user-attachments/assets/9adbad3f-a14c-4f2e-a497-2c97291723fc" />
</p>

### 6.4. Raffiner : sélection des trois meilleures variantes

Parmi les huit variantes présentées, nous avons retenu les variantes 4, 6 et 7.

#### Variante 4 : Diagramme en barres groupées par GPU

Ce graphique permet de comparer la consommation énergétique d’un même modèle selon le GPU utilisé. Chaque couleur représente un type de GPU.

L’utilisateur peut choisir une tâche et observer les différences de consommation selon le matériel utilisé.

#### Variante 6 : Diagramme en barres avec infobulles détaillées

Ce graphique permet de comparer la consommation énergétique de plusieurs modèles pour une même tâche.

En survolant une barre, l’utilisateur peut consulter différentes informations sur le modèle : son architecture, son nombre de paramètres totaux et actifs, le GPU utilisé, la puissance moyenne et la durée d’exécution équivalente.

Les infobulles permettent d’afficher ces informations sans surcharger le graphique.

#### Variante 7 : Diagramme en barres avec indicateur de performance

Ce graphique combine des barres représentant la consommation énergétique et une courbe représentant le taux de réussite des modèles.

L’objectif est de voir si les modèles qui consomment davantage d’énergie obtiennent aussi de meilleurs résultats.

La réalisation de cette visualisation avec des données réelles dépendra de la disponibilité de scores de performance comparables.

#### Maquettes numériques

Nous avons réalisé une version plus détaillée et interactive de ces trois variantes en HTML, CSS et JavaScript.

Les trois maquettes sont regroupées dans un même fichier HTML. Elles permettent de tester la sélection des tâches, les infobulles et les comparaisons entre les modèles. Les variantes 4 et 7 proposent également un mode d’affichage adapté aux personnes daltoniennes.

Pour le moment, les maquettes utilisent des données fictives. Elles seront ensuite adaptées aux données réelles disponibles.

### 6.5. Approche de conception envisagée

Nous souhaitons partir de ces trois maquettes pour développer notre visualisation finale avec D3.js.

Nous aimerions regrouper les différents graphiques dans une même interface et proposer des filtres par tâche, modèle, architecture et GPU.

Nous envisageons aussi de relier les graphiques entre eux. Par exemple, la sélection d’un modèle dans un graphique pourrait le mettre en évidence dans les autres.

Pour comparer les modèles, nous essaierons de garder des conditions d’exécution comparables et une unité commune, comme l’énergie consommée par le GPU pour une requête.