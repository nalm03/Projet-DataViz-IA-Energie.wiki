# Comprendre pourquoi certains modèles consomment davantage d'énergie pour une même tâche

## 1. Brainstorming et choix de la problématique

### 1.1. Questions de brainstorming

Nous avons commencé par proposer dix questions autour de l'impact énergétique et environnemental de l'intelligence artificielle afin d'explorer plusieurs pistes pour notre projet.

<p align="center">
  <img width="220" alt="Les 10 questions de brainstorming" src="https://github.com/user-attachments/assets/4abdfa7b-af19-46f9-be1f-975d504b1ec3" />
  <br>
  <sub>Brainstorming initial : les 10 questions proposées</sub>
</p>

### 1.2. Choix de la problématique

Après un vote, nous avons retenu la première question :

**Comment pourrait-on permettre aux utilisateurs de comprendre pourquoi certains modèles d'IA consomment davantage d'énergie que d'autres pour effectuer une même tâche ?**

## 2. Problématique et besoin

Aujourd'hui, plusieurs modèles d'IA peuvent réaliser une même tâche, mais leur consommation énergétique peut être très différente.

Nous souhaitons donc créer une visualisation interactive pour comparer ces consommations et voir si les différences sont liées à la taille des modèles, à leur architecture ou au matériel utilisé.

## 3. Public cible et tâches

Notre visualisation s'adresse principalement aux étudiants en informatique et aux développeurs qui s'intéressent à la consommation énergétique de l'IA.

Nous souhaitons permettre à l'utilisateur de :

- Identifier les modèles qui consomment le plus ou le moins d'énergie pour une même tâche.
- Explorer les caractéristiques des modèles (nombre de paramètres, architecture) pour mieux comprendre les différences de consommation.
- Comparer la consommation énergétique d'un même modèle selon le matériel utilisé.

## 4. Sources de données choisies

### ML.ENERGY Benchmark

https://huggingface.co/datasets/ml-energy/benchmark-v3

Ce jeu de données contient des mesures de consommation énergétique de plusieurs modèles d'IA, ainsi que des informations sur le matériel utilisé et les conditions d'exécution.

Il permet notamment de comparer différents GPU. Cependant, toutes les configurations ne sont pas forcément disponibles pour chaque modèle et l'accès aux données doit être demandé.

### AI Energy Score

https://huggingface.co/spaces/AIEnergyScore/Leaderboard/tree/main/data/energy

Cette source propose des fichiers CSV contenant des mesures de consommation énergétique pour différentes tâches, comme la génération de texte, la classification d'images ou le résumé de texte.

Les mesures sont principalement réalisées sur des GPU NVIDIA H100, ce qui limite les comparaisons entre différents matériels.

### Fusion des données et plan de secours

Nous prévoyons d'utiliser ML.ENERGY comme source principale.

Nous préférons ne pas mélanger directement les deux jeux de données, car les mesures n'ont pas forcément été réalisées dans les mêmes conditions.

Si certaines données de ML.ENERGY sont manquantes ou difficiles à exploiter, nous pourrons utiliser AI Energy Score comme source de secours et adapter nos visualisations.

## 5. Travaux connexes et inspirations

### ML.ENERGY Leaderboard

https://ml.energy/leaderboard/

Ce site permet de comparer plusieurs modèles d'IA selon différents critères. Il propose également des filtres pour explorer les données.

Nous trouvons intéressant d'avoir autant d'informations disponibles, mais cela peut aussi rendre la lecture difficile. Nous aimerions donc proposer une interface plus simple.

### CLEER Dashboard

https://cleerdash.sustainableaigroup.com/

Ce tableau de bord permet de comparer la consommation énergétique et les émissions de CO₂ de différents modèles d'IA.

Nous trouvons intéressant de pouvoir modifier les conditions d'utilisation. Cependant, une partie des résultats repose sur des estimations. De notre côté, nous souhaitons surtout travailler avec des mesures de consommation énergétique.

### How Hungry is AI?

https://app.powerbi.com/view?r=eyJrIjoiZjVmOTI0MmMtY2U2Mi00ZTE2LTk2MGYtY2ZjNDMzODZkMjlmIiwidCI6IjQyNmQyYThkLTljY2QtNDI1NS04OTNkLTA2ODZhMzJjMTY4ZCIsImMiOjF9

Ce tableau de bord permet de comparer différents modèles de langage à partir de plusieurs indicateurs environnementaux.

Nous aimerions aller plus loin dans la comparaison des modèles pour une même tâche, tout en permettant d'explorer leurs caractéristiques techniques.

## 6. Organisation du groupe

### Moyens de communication

Nous utilisons Discord pour échanger et organiser notre travail, ainsi que GitHub pour partager le code, la documentation et suivre l'avancement du projet.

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

| Membre | Responsabilités principales |
| --- | --- |
| Siyaman MOHAMED | Préparation et structuration des données, développement des visualisations liées aux caractéristiques techniques des modèles. |
| Doaa SAMADI | Développement des visualisations liées à la comparaison énergétique des modèles selon les tâches, coordination de la documentation. |
| Nina ALLAM | Conception de l'interface graphique, développement des visualisations liées à l'influence du matériel et des configurations d'exécution. |

Les rôles ne sont pas exclusifs : chaque membre participe à la conception, au développement D3.js, au traitement des données et aux tests.

### Choix techniques

Nous prévoyons d'utiliser les outils suivants :

- **Python et Pandas** : préparation et nettoyage des données.
- **CSV et JSON** : stockage des données préparées.
- **HTML, CSS et JavaScript** : développement du site.
- **D3.js** : création des visualisations interactives.
- **Git et GitHub** : travail collaboratif et suivi du projet.
- **GitHub Pages** : publication du site.

## 7. Esquisses et conception

### 7.1. Brainstorming : les dix premières idées

Nous avons ensuite réalisé dix esquisses pour explorer différentes façons de représenter la consommation énergétique des modèles d'IA.

Les idées proposées étaient :

- Heatmap : consommation des modèles selon les tâches.
- Courbe : consommation selon le nombre de tokens générés.
- Diagramme circulaire : répartition de la consommation énergétique.
- Diagramme de Sankey : répartition de l'énergie entre les composants.
- Diagramme en barres : comparaison des modèles pour une même tâche.
- Diagramme radar : comparaison des caractéristiques des modèles.
- Nuage de points : performance et consommation énergétique.
- Diagramme en barres : nombre de sessions pour un même budget énergétique.
- Diagramme en barres avec plages d'incertitude.
- Diagramme en barres groupées : comparaison selon le GPU utilisé.

Les valeurs utilisées dans ces premières esquisses sont données à titre d'exemple.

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

### 7.2. Identification des données

Pour chaque esquisse, nous avons réfléchi aux données dont nous aurions besoin et à celles que nous pourrions récupérer ou calculer.

Les principales données identifiées sont :

- Le modèle et la tâche réalisée.
- La consommation énergétique.
- Le type et le nombre de GPU.
- Le nombre de paramètres totaux et actifs.
- L'architecture du modèle.
- La puissance moyenne et le temps d'exécution.
- Le nombre de tokens générés.
- Les scores de performance.

Nous devons encore vérifier quelles données sont réellement disponibles dans les jeux de données choisis.

Nous pourrons également calculer certains indicateurs, comme les écarts de consommation entre les modèles ou la consommation par token, si les données le permettent.

### 7.3. Cibler : Crazy 8s

Parmi nos dix premières idées, nous avons retenu trois types de graphiques : le diagramme en barres, le nuage de points et la heatmap.

Chaque membre du groupe a ensuite réalisé huit variantes d'un graphique, soit 24 esquisses au total.

#### Diagramme en barres

| Esquisses | Variantes explorées |
| :---: | --- |
| <img width="220" alt="Crazy 8s - Diagramme en barres" src="https://github.com/user-attachments/assets/9adbad3f-a14c-4f2e-a497-2c97291723fc" /> | **1.** Menu déroulant pour choisir la tâche.<br>**2.** Sélection des modèles.<br>**3.** Curseur de consommation maximale.<br>**4.** Barres groupées par GPU.<br>**5.** Plusieurs panneaux selon les tâches.<br>**6.** Infobulles détaillées.<br>**7.** Indicateur de performance.<br>**8.** Comparaison avec un modèle de référence. |

**Variante retenue : n°6, infobulles détaillées.**

#### Nuage de points

| Esquisses | Variantes explorées |
| :---: | --- |
| <img width="220" alt="Crazy 8s - Nuage de points" src="https://github.com/user-attachments/assets/663fa6dd-8169-4282-9e19-2260dfcab369" /> | **1.** Nuage de points avec étiquettes.<br>**2.** Taille des points selon le nombre de paramètres.<br>**3.** Différenciation des points selon le GPU.<br>**4.** Plusieurs panneaux selon les tâches.<br>**5.** Ajout d'une frontière de Pareto.<br>**6.** Regroupement par famille de modèles.<br>**7.** Séparation en zones selon la performance et l'énergie.<br>**8.** Comparaison avec un modèle de référence. |

**Variante retenue : n°2, taille des points selon le nombre de paramètres.**

#### Heatmap

| Esquisses | Variantes explorées |
| :---: | --- |
| <img width="220" alt="Crazy 8s - Heatmap" src="https://github.com/user-attachments/assets/8b74ede7-8138-48a0-a2a1-f37a41e2fa6d" /> | **1.** Intensité des couleurs selon les valeurs.<br>**2.** Taille des cercles selon la consommation.<br>**3.** Barres intégrées aux cellules.<br>**4.** Heatmap avec diagrammes en barres récapitulatifs.<br>**5.** Heatmap divisée selon les GPU.<br>**6.** Comparaison des écarts énergétiques.<br>**7.** Heatmap avec regroupement des modèles par architecture.<br>**8.** Heatmap selon la durée de génération et d'autres caractéristiques. |

**Variante retenue : n°1, intensité des couleurs selon les valeurs.**

### 7.4. Raffiner : les trois variantes retenues

Après avoir comparé nos 24 esquisses, nous avons choisi une variante pour chacun des trois graphiques.

#### 1. Diagramme en barres : Variante 6, infobulles détaillées

Ce graphique permet de comparer la consommation énergétique de plusieurs modèles d'IA pour une même tâche.

Chaque barre représente un modèle et sa consommation énergétique.

En passant la souris sur une barre, une infobulle affiche des informations supplémentaires, comme le nom du modèle, le GPU utilisé, le nombre de paramètres et les conditions d'exécution.

Nous avons choisi cette variante car elle est simple à comprendre et permet d'avoir plus de détails sans surcharger le graphique.

#### 2. Nuage de points : Variante 2, taille des points selon le nombre de paramètres

Ce graphique permet de voir s'il existe une relation entre la consommation énergétique et les caractéristiques des modèles.

Dans notre esquisse, l'axe horizontal représente la performance et l'axe vertical représente la consommation énergétique.

La taille des points varie selon le nombre de paramètres de chaque modèle.

Nous avons choisi cette variante pour voir si les modèles les plus grands ont tendance à consommer davantage d'énergie, tout en tenant compte de leurs performances.

Cependant, les données que nous avons actuellement ne contiennent pas de score de performance directement comparable entre les modèles.

Dans notre première maquette numérique, nous utilisons donc provisoirement le débit à la place de la performance sur l'axe horizontal.

#### 3. Heatmap : Variante 1, intensité des couleurs

Cette visualisation permet de comparer plusieurs caractéristiques des modèles d'IA dans un même tableau.

Chaque ligne correspond à un modèle et chaque colonne à un indicateur :

- Consommation énergétique.
- Puissance GPU.
- Nombre de paramètres.
- Débit.

Les valeurs sont affichées dans les cellules et représentées par différentes intensités de couleur.

Comme les indicateurs n'ont pas les mêmes unités, nous prévoyons d'utiliser une échelle de couleurs adaptée à chaque colonne.

Nous avons choisi cette variante car elle permet de comparer rapidement plusieurs caractéristiques des modèles dans un seul graphique.

#### Maquettes numériques

Nous avons commencé à réaliser une première maquette numérique avec les trois graphiques sélectionnés, en utilisant HTML, CSS et JavaScript.

Cette maquette nous permet de voir comment organiser les graphiques sur le site et de tester certaines interactions avant de passer au développement final avec D3.js.

Les valeurs utilisées dans les maquettes devront être vérifiées et adaptées aux données réellement disponibles.

[Lien vers notre maquette](https://nalm03.github.io/Projet-DataViz-IA-Energie/maquette/)

### 7.5. Approche de conception envisagée

Nous souhaitons regrouper les trois visualisations dans une même interface.

Chaque graphique aura un objectif différent :

- **Le diagramme en barres** permettra de comparer directement la consommation énergétique de plusieurs modèles pour une même tâche.
- **Le nuage de points** permettra d'explorer les relations entre la consommation énergétique, la taille des modèles et leurs performances, ou leur débit selon les données disponibles.
- **La heatmap** permettra de comparer plusieurs indicateurs techniques et énergétiques dans un même tableau.

Nous aimerions également ajouter des filtres pour sélectionner les tâches, les modèles et les GPU.

Nous aimerions que les trois graphiques soient liés entre eux pour faciliter la comparaison des modèles.