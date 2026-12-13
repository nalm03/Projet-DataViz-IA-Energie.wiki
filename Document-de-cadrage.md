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

| Source | Données disponibles | Limites |
|---|---|---|
| [ML.ENERGY Benchmark](https://huggingface.co/datasets/ml-energy/benchmark-v3) | Consommation énergétique, puissance GPU, débit, caractéristiques des modèles et conditions d'exécution. | Accès soumis à acceptation des conditions. Toutes les configurations ne sont pas disponibles. |
| [Language–Energy Divide](https://huggingface.co/datasets/MichiganNLP/language-energy-divide) | Consommation énergétique des modèles selon la langue des prompts, nombre de tokens et temps d'exécution. | Données centrées sur les modèles de langage et certaines configurations matérielles. |
| [SweetSpot](https://doi.org/10.5281/zenodo.18714475) | Consommation énergétique, débit, latence, nombre de tokens et caractéristiques des modèles. | Nombre limité de modèles (13 LLM) et mesures réalisées sur GPU H100. |
| [ELF](https://datasetcatalog.nlm.nih.gov/dataset?q=0003346687) | Puissance GPU, débit, latence et configurations matérielles pour différentes charges de travail. | Principalement consacré à l'influence des réglages GPU. L'énergie doit être calculée à partir des mesures disponibles. |

### Choix des données

Nous avons retenu quatre sources de données qui permettent d'étudier différents facteurs pouvant influencer la consommation énergétique des modèles d'IA : leurs caractéristiques techniques, le matériel utilisé, les conditions d'exécution et la langue des prompts.

Nous prévoyons de privilégier ML.ENERGY pour nos visualisations, car cette source contient plusieurs des indicateurs dont nous avons besoin. Les autres jeux de données pourront être utilisés selon leur pertinence et les données disponibles.

Nous veillerons à ne pas comparer directement des mesures issues de protocoles expérimentaux différents.

## 5. Travaux connexes et inspirations

| Visualisation | Description | Points intéressants | Limites |
|---|---|---|---|
| [ML.ENERGY Leaderboard](https://ml.energy/leaderboard/) | Comparaison de plusieurs modèles d'IA selon différents critères. | Nombreuses informations et filtres disponibles. | L'interface peut être difficile à lire avec toutes les informations affichées. |
| [CLEER Dashboard](https://cleerdash.sustainableaigroup.com/) | Comparaison de la consommation énergétique et des émissions de CO₂ des modèles d'IA. | Possibilité de modifier les conditions d'utilisation. | Une partie des résultats repose sur des estimations. |
| [How Hungry is AI?](https://app.powerbi.com/view?r=eyJrIjoiZjVmOTI0MmMtY2U2Mi00ZTE2LTk2MGYtY2ZjNDMzODZkMjlmIiwidCI6IjQyNmQyYThkLTljY2QtNDI1NS04OTNkLTA2ODZhMzJjMTY4ZCIsImMiOjF9) | Comparaison de modèles de langage selon plusieurs indicateurs environnementaux. | Plusieurs indicateurs réunis dans un même tableau de bord. | Nous souhaitons davantage nous concentrer sur les différences de consommation pour une même tâche. |

## 6. Organisation du groupe

### Moyens de communication

Nous utilisons Discord pour échanger et organiser notre travail, ainsi que GitHub pour partager le code, la documentation et suivre l'avancement du projet.

### Sessions de travail prévues

| Période | Travail prévu |
|---|---|
| 14 au 18 décembre 2026 | Exploration des données, finalisation des maquettes et prise en compte des premiers retours. |
| 19 au 31 décembre 2026 | Préparation des données et développement des premières visualisations avec D3.js. |
| 1er au 8 janvier 2027 | Développement des interactions, intégration des graphiques et ajustements après les retours du 6 janvier. |
| 9 au 12 janvier 2027 | Tests, corrections et préparation de la soutenance du 12 janvier. |
| 13 au 23 janvier 2027 | Finalisation du projet, de la documentation et rendu final le 23 janvier. |


### Répartition des rôles

| Membre | Responsabilités principales |
|---|---|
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

Nous avons réalisé dix premières esquisses pour explorer différentes façons de représenter la consommation énergétique des modèles d'IA.


*Cliquez sur les esquisses pour les afficher en taille réelle.*

<table>
<tr>
<td align="center" width="33%">
<a href="https://github.com/user-attachments/assets/ae87eeeb-7e9f-41a7-9ec9-0e400c24cc38">
<img width="180" alt="Heatmap" src="https://github.com/user-attachments/assets/ae87eeeb-7e9f-41a7-9ec9-0e400c24cc38" />
</a><br>
<sub>1. Heatmap : consommation selon les tâches</sub>
</td>

<td align="center" width="33%">
<a href="https://github.com/user-attachments/assets/5a9729fe-a560-4804-ba40-c9d25470158c">
<img width="180" alt="Courbe" src="https://github.com/user-attachments/assets/5a9729fe-a560-4804-ba40-c9d25470158c" />
</a><br>
<sub>2. Consommation selon le nombre de tokens</sub>
</td>

<td align="center" width="33%">
<a href="https://github.com/user-attachments/assets/43926d5f-f40b-4533-aed4-c5d6e8114d01">
<img width="180" alt="Diagramme circulaire" src="https://github.com/user-attachments/assets/43926d5f-f40b-4533-aed4-c5d6e8114d01" />
</a><br>
<sub>3. Répartition de la consommation énergétique</sub>
</td>
</tr>

<tr>
<td align="center">
<a href="https://github.com/user-attachments/assets/0adca53c-48fe-4dcf-b453-c8f351397252">
<img width="180" alt="Sankey" src="https://github.com/user-attachments/assets/0adca53c-48fe-4dcf-b453-c8f351397252" />
</a><br>
<sub>4. Répartition de l'énergie entre les composants</sub>
</td>

<td align="center">
<a href="https://github.com/user-attachments/assets/f7703ac1-3566-42b9-a76f-e320ca095121">
<img width="180" alt="Diagramme en barres" src="https://github.com/user-attachments/assets/f7703ac1-3566-42b9-a76f-e320ca095121" />
</a><br>
<sub>5. Comparaison des modèles pour une même tâche</sub>
</td>

<td align="center">
<a href="https://github.com/user-attachments/assets/9d98bf34-a4e8-4137-9a97-cab8864f991f">
<img width="180" alt="Radar" src="https://github.com/user-attachments/assets/9d98bf34-a4e8-4137-9a97-cab8864f991f" />
</a><br>
<sub>6. Comparaison des caractéristiques des modèles</sub>
</td>
</tr>

<tr>
<td align="center">
<a href="https://github.com/user-attachments/assets/bb9c38bc-eafd-4b59-8fae-9eff48e494f7">
<img width="180" alt="Nuage de points" src="https://github.com/user-attachments/assets/bb9c38bc-eafd-4b59-8fae-9eff48e494f7" />
</a><br>
<sub>7. Performance et consommation énergétique</sub>
</td>

<td align="center">
<a href="https://github.com/user-attachments/assets/10f39059-fdb3-49e8-a24d-8d26abded819">
<img width="180" alt="Budget énergétique" src="https://github.com/user-attachments/assets/10f39059-fdb3-49e8-a24d-8d26abded819" />
</a><br>
<sub>8. Nombre de sessions pour un même budget énergétique</sub>
</td>

<td align="center">
<a href="https://github.com/user-attachments/assets/52f788cf-2601-4141-a5d0-4c50d3e4432a">
<img width="180" alt="Incertitude" src="https://github.com/user-attachments/assets/52f788cf-2601-4141-a5d0-4c50d3e4432a" />
</a><br>
<sub>9. Diagramme en barres avec plages d'incertitude</sub>
</td>
</tr>

<tr>
<td colspan="3" align="center">
<a href="https://github.com/user-attachments/assets/490bce97-de21-4273-a202-b1fc597e9f25">
<img width="180" alt="Comparaison GPU" src="https://github.com/user-attachments/assets/490bce97-de21-4273-a202-b1fc597e9f25" />
</a><br>
<sub>10. Comparaison selon le GPU utilisé</sub>
</td>
</tr>
</table>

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

Chaque barre représente un modèle. En passant la souris dessus, une infobulle affiche des informations comme la consommation énergétique, le GPU utilisé et le nombre de paramètres.

Nous avons choisi cette variante car elle permet d'avoir plus de détails sans surcharger le graphique.

#### 2. Nuage de points : Variante 2, taille des points selon le nombre de paramètres

Ce graphique permet d'étudier le lien entre la consommation énergétique et les caractéristiques des modèles.

L'axe vertical représente la consommation énergétique et la taille des points varie selon le nombre de paramètres. Dans notre esquisse, l'axe horizontal représente la performance.

#### 3. Heatmap : Variante 1, intensité des couleurs

Cette visualisation permet de comparer plusieurs caractéristiques des modèles dans un même tableau.

Chaque ligne correspond à un modèle et chaque colonne à un indicateur : consommation énergétique, puissance GPU, nombre de paramètres et débit.

Les valeurs sont représentées par différentes intensités de couleur, avec une échelle adaptée à chaque indicateur.

#### Maquettes numériques

Nous avons commencé à réaliser une première maquette numérique avec les trois graphiques sélectionnés, en utilisant HTML, CSS et JavaScript.

Elle nous permet de tester l'organisation des graphiques et certaines interactions avant le développement final avec D3.js.

Les valeurs utilisées dans la maquette devront être vérifiées et adaptées aux données réellement disponibles.

[Lien vers notre maquette](https://nalm03.github.io/Projet-DataViz-IA-Energie/maquette/)

### 7.5. Approche de conception envisagée

Nous souhaitons regrouper les trois visualisations dans une même interface.

Chaque graphique aura un objectif différent :

- **Le diagramme en barres** permettra de comparer la consommation énergétique de plusieurs modèles pour une même tâche.
- **Le nuage de points** permettra d'explorer les relations entre la consommation énergétique, la taille des modèles et leurs performances, ou leur débit selon les données disponibles.
- **La heatmap** permettra de comparer plusieurs indicateurs techniques et énergétiques dans un même tableau.

Nous aimerions également ajouter des filtres pour sélectionner les tâches, les modèles et les GPU, et relier les trois graphiques pour faciliter les comparaisons.