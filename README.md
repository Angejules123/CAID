# CAID — Moteur de recherche sémantique et de recommandation B2B panafricain

> Moteur de *retrieval* hybride multilingue construit sur un référentiel de plus de
> **61 000 entreprises africaines**, réparties sur **54 pays** et **19 secteurs**.
> Projet de fin d'études — Master 2 Science des Données, Faculté des Sciences de Monastir
> (février – juillet 2026).

**NDCG@10 : 0,315 → 0,531** · **Recall@10 : 0,475 → 0,730** · **AUC-ROC : 0,954**

---

## ℹ️ À propos de ce dépôt

Ce dépôt est la **vitrine publique** du projet : architecture, méthodologie, protocole
d'évaluation et résultats. Le code applicatif complet et le corpus restent dans un dépôt
privé, pour des raisons de confidentialité des données d'entreprises et de sécurité des
accès (bases managées, clés d'API).

**Recruteurs, chercheurs :** je donne volontiers accès au dépôt privé sur demande, ou je
peux présenter le système en visioconférence — code, jeux de données d'évaluation et
résultats à l'appui. Contact en bas de page.

---

## Le problème

L'AfCFTA crée un marché continental de plus d'un milliard de personnes, mais trouver un
partenaire commercial fiable en Afrique reste difficile. Les annuaires d'entreprises
existants souffrent de trois limites :

1. **La recherche est lexicale.** Chercher « transformation de cacao » ne remonte pas une
   entreprise décrite comme « broyage de fèves et production de beurre végétal ».
2. **Le multilinguisme est ignoré.** Une requête en français ne trouve pas une fiche
   rédigée en anglais, en portugais ou en arabe — sur un continent où ces quatre langues
   coexistent.
3. **La pertinence se limite à la similarité textuelle.** Ni les relations entre acteurs,
   ni la fiabilité de l'entreprise n'entrent dans le classement.

CAID répond à ces trois points par un moteur de retrieval hybride.

---

## Architecture

```
                          ┌──────────────────────┐
        Requête  ────────▶│   API  (FastAPI)     │
     (multilingue)        └──────────┬───────────┘
                                     │
                          ┌──────────▼───────────┐
                          │   Cache  (Redis)     │  hit ─▶ réponse
                          └──────────┬───────────┘
                                     │ miss
              ┌──────────────────────┼──────────────────────┐
              │                      │                      │
   ┌──────────▼─────────┐ ┌──────────▼─────────┐ ┌──────────▼─────────┐
   │  Recherche         │ │  Embeddings de     │ │  Signaux métier    │
   │  vectorielle       │ │  graphe            │ │  · score KYC       │
   │  MongoDB Atlas     │ │  Neo4j             │ │  · historique      │
   │  Vector Search     │ │  (Cypher)          │ │                    │
   └──────────┬─────────┘ └──────────┬─────────┘ └──────────┬─────────┘
              │  40 %                │  30 %                │  20 % + 10 %
              └──────────────────────┼──────────────────────┘
                                     │
                          ┌──────────▼───────────┐
                          │  Scoring pondéré     │
                          │  → classement final  │
                          └──────────────────────┘
```

L'ensemble est déployé en **microservices Docker**, avec suivi d'expériences **MLflow**
et versioning des données **DVC**.

### Le scoring pondéré

| Composante | Poids | Rôle |
|---|---|---|
| Similarité sémantique | 40 % | Proximité de sens entre la requête et la fiche entreprise |
| Embeddings de graphe | 30 % | Proximité relationnelle (secteur, chaîne de valeur, partenaires) |
| Score de confiance KYC | 20 % | Fiabilité vérifiée de l'entreprise |
| Historique | 10 % | Signaux d'usage antérieurs |

Ces poids ont été fixés empiriquement, par comparaison des configurations sur le jeu de
validation. La composante graphe est celle qui a apporté le gain le plus net sur les
requêtes ambiguës — là où la seule similarité textuelle échoue.

---

## Le modèle

**Modèle de base :** `paraphrase-multilingual-MiniLM-L12-v2` — bi-encodeur de 12 couches
Transformer, 384 dimensions, ~118 M de paramètres, obtenu par distillation multilingue.

**Pourquoi un bi-encodeur plutôt qu'un cross-encodeur ?** Le bi-encodeur permet de
pré-calculer les représentations des 61 000 entreprises et de ne coder que la requête à
l'exécution. C'est ce qui rend la recherche vectorielle possible à cette échelle avec des
temps de réponse acceptables. Un cross-encodeur serait plus précis mais imposerait de
scorer chaque paire à la volée — inutilisable ici.

**Fine-tuning :** corpus construit de **122 635 paires** d'entreprises, avec exemples
positifs et négatifs, sur objectif de similarité sémantique.

---

## Protocole d'évaluation

L'évaluation est menée sur un **jeu de test indépendant**, disjoint des données
d'entraînement et de validation.

### Résultats — retrieval

| Métrique | Modèle de base | Après fine-tuning | Gain |
|---|---|---|---|
| NDCG@10 | 0,315 | **0,531** | +68,6 % |
| Recall@10 | 0,475 | **0,730** | +53,7 % |

### Résultats — recommandation

| Métrique | Valeur |
|---|---|
| AUC-ROC | **0,954** |

### Reproductibilité

Chaque expérience est tracée dans MLflow (hyperparamètres, métriques, artefacts) et chaque
version du corpus est figée avec DVC. La documentation technique du dépôt privé permet de
**rejouer l'évaluation à l'identique**, ce qui me paraît aussi important que les chiffres
eux-mêmes : un résultat qu'on ne peut pas reproduire n'est pas un résultat.

---

## Stack technique

| Domaine | Technologies |
|---|---|
| Modèles & NLP | PyTorch, HuggingFace Transformers, Sentence-Transformers |
| Recherche vectorielle | MongoDB Atlas Vector Search |
| Graphe | Neo4j (Cypher, embeddings de graphe) |
| Cache | Redis |
| API & services | FastAPI, microservices |
| MLOps | MLflow, DVC, Docker |
| Qualité | tests automatisés, documentation technique et fonctionnelle |

---

## Ce que j'en retire

**La qualité d'un système de type RAG se joue d'abord sur le retrieval.** On peut brancher
le meilleur modèle de génération du monde derrière un retrieval médiocre, le résultat
restera médiocre. C'est pourquoi l'essentiel de mon travail a porté sur cette brique.

**Le graphe apporte ce que le texte seul ne peut pas dire.** Deux entreprises peuvent avoir
des descriptions très éloignées et être hautement pertinentes l'une pour l'autre — un
producteur de cacao et un fabricant d'emballages alimentaires, par exemple. Les relations
capturent cette proximité que la sémantique manque.

**On n'améliore que ce qu'on mesure.** Le passage de 0,315 à 0,531 en NDCG@10 ne vient pas
d'une idée géniale mais d'une série de changements évalués un par un, dont plusieurs ont
été abandonnés parce que les chiffres ne suivaient pas.

---

## Contexte

Ce travail s'inscrit dans le cadre de l'**AfCFTA** (Zone de libre-échange continentale
africaine) et de la question de l'intégration économique panafricaine : rendre les
entreprises du continent mutuellement visibles est une condition pratique de cette
intégration.

Une section de ce travail est en cours de préparation en vue d'une soumission à un
workshop **AfricaNLP**.

---

## Contact

**Ange-Jules TIA** — Data Scientist & Ingénieur IA
📧 tangejules@gmail.com · 📱 (+216) 51 831 884
🔗 [LinkedIn](https://www.linkedin.com/in/ange-jules-tia-1a7b4a220) · [GitHub](https://github.com/Angejules123)

*Accès au dépôt privé, démonstration ou discussion technique : n'hésitez pas à me
contacter.*
