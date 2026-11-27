# LINMA1691 – Devoir 4 : Modélisation et analyse d'une application à l'aide des graphes
 
> Projet du cours **LINMA1691 – Théorie des graphes** (UCLouvain).
> Groupe : _[Nom du groupe]_ – _[Prénom Nom (NOMA)]_, _[Prénom Nom (NOMA)]_, _[Prénom Nom (NOMA)]_
 
---
 
## 1. Objectif du devoir
 
Modéliser une situation concrète ou fictive à l'aide d'un graphe, appliquer un algorithme de théorie des graphes, puis interpréter les résultats en lien avec l'application choisie.
 
## 2. Notre sujet
 
- **Application choisie :** _[ex. réseau de personnages de la série X]_
- **Question étudiée :** _[ex. Quels sont les personnages centraux ? Quels groupes sociaux peut-on identifier ?]_
- **Algorithme(s) utilisé(s) :** _[ex. spectral clustering, PageRank, betweenness centrality, Dijkstra…]_
## 3. Construction du graphe
 
| Élément | Description |
|---|---|
| Nœuds | _[ce qu'ils représentent]_ |
| Arêtes | _[ce qu'elles représentent]_ |
| Orienté ? | _[oui / non]_ |
| Pondéré ? | _[oui / non, et par quoi]_ |
| Nombre de nœuds | _[N]_ |
| Nombre d'arêtes | _[M]_ |
| Source des données | _[lien / jeu de données créé / données artificielles + justification]_ |
 
## 4. Structure du dépôt
 
```
.
├── README.md
├── data/                # Données brutes et traitées
├── notebooks/           # Notebooks Python (construction du graphe, analyse)
├── src/                 # Scripts réutilisables (si besoin)
├── figures/             # Visualisations exportées (PNG/PDF)
├── report/              # Rapport (LaTeX/Word) et PDF final
├── presentation/        # Présentation de 3 minutes
└── requirements.txt
```
 
## 5. Installation et exécution
 
```bash
# Cloner le dépôt
git clone <url-du-depot>
cd <nom-du-depot>
 
# (Optionnel) créer un environnement virtuel
python -m venv venv
source venv/bin/activate        # Windows : venv\Scripts\activate
 
# Installer les dépendances
pip install -r requirements.txt
 
# Lancer les notebooks
jupyter notebook
```
 
Exemple de `requirements.txt` :
 
```
networkx
numpy
scipy
pandas
matplotlib
scikit-learn
jupyter
```
 
Ordre d'exécution conseillé :
1. `notebooks/01_construction_graphe.ipynb` : préparation des données et construction du graphe
2. `notebooks/02_analyse.ipynb` : application de l'algorithme et visualisations
## 6. Résultats principaux
 
_[Résumé en 3 à 5 lignes : ce que l'algorithme révèle sur la situation étudiée.]_
 
![Visualisation du graphe](figures/graphe.png)
 
## 7. Organisation du travail
 
| Tâche | Responsable | Statut |
|---|---|---|
| Choix du sujet | _[…]_ | ⬜ |
| Collecte / préparation des données | _[…]_ | ⬜ |
| Construction du graphe | _[…]_ | ⬜ |
| Application de l'algorithme | _[…]_ | ⬜ |
| Visualisations | _[…]_ | ⬜ |
| Rédaction du rapport | _[…]_ | ⬜ |
| Préparation de la présentation | _[…]_ | ⬜ |
 
## 8. Échéances
 
| Livrable | Format | Deadline |
|---|---|---|
| **Rapport** (≈ 3 pages, max. 5) | PDF sur Moodle | **Mercredi 9 décembre, 23h59** |
| **Présentation** (3 minutes) | PDF / PPTX / PPT sur Moodle | **Dimanche 13 décembre, 23h59** |
 
## 9. Consignes à respecter (rappel)
 
- Graphe d'**au moins ~15 nœuds** avec assez d'arêtes pour une vraie analyse.
- Expliquer clairement la construction : nœuds, arêtes, orienté/non orienté, pondéré ou non, et pourquoi ces choix.
- Décrire l'algorithme et justifier qu'il est adapté au problème.
- **Interpréter** les résultats (pas seulement les présenter).
- Au moins **une visualisation** du graphe.
- Présentation : contexte très bref, puis focus sur l'analyse et les réponses à la question.
## 10. Références
 
- Moodle du cours : notebooks `data_preparation.ipynb` et `detection_communautes_spectral.ipynb`
- [NetworkX](https://networkx.org/documentation/stable/)
- [Project Gutenberg](https://gutenberg.org/) (textes de livres)
- [The Script Savant](https://thescriptsavant.com/movies.html) (scénarios de films)
- Contact pour les questions : valentin.debassompierre@uclouvain.be
 
