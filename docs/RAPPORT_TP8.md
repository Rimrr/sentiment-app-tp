# Rapport du TP 8

Binôme : KHALD Hiba, ROUROU Rim

Mesures du 26 décembre 2026, sur un portable i5-1135G7 avec 12 Go de RAM, dans le conteneur `tp8-kfp` (KFP 2.18.3).

## T1 : sortie du pipeline au seuil 0,80

```
train : 217 avis, test : 73 avis
ngram_max = 1 : F1 macro = 0.8445
ngram_max = 2 : F1 macro = 0.8368
ngram_max = 3 : F1 macro = 0.7693
Meilleur F1 : 0.8445
Modèle promu (F1 = 0.8445)
Durée : 123.7 s (seuil 0.8, cache inactif)
```

Cette durée n'est pas représentative : des téléchargements et d'autres programmes occupaient la machine. Le même travail a pris 13,4 s au premier lancement du T4.

Le modèle promu est le fichier `champion`, dans `local_outputs/sentiment-app-<date>/promouvoir/`.

## T2 : graphe du pipeline

```mermaid
flowchart TD
    P[preparer] -->|train, test| E1[entrainer n=1]
    P --> E2[entrainer n=2]
    P --> E3[entrainer n=3]
    E1 -->|F1, modèle| C[choisir]
    E2 --> C
    E3 --> C
    C --> D{F1 >= seuil ?}
    D -->|oui| M[promouvoir]
    D -->|non| R["signaler_refus (ajouté au T5)"]
```

`pipeline.yaml` contient 4 lignes `image:` et 1 ligne `condition:` au T2, puis 5 et 2 après le T5. Au T4, un quatrième essai (n=4) s'ajoute.

## T3 : sortie au seuil 0,85, et pourquoi ce silence est gênant

```
Meilleur F1 : 0.8445
Skipping conditional task condition-3 (condition evaluated to False)
Pipeline 'sentiment-app' finished with status SUCCESS
Durée : 35.3 s (seuil 0.85, cache inactif)
```

`promouvoir` n'a pas été exécuté, mais le pipeline finit en `SUCCESS`. Ce statut dit seulement que les étapes prévues se sont déroulées. Une équipe qui ne regarde que lui croirait qu'un nouveau modèle est en service, alors que l'ancien l'est toujours.

## T4 : durées

| Lancement (avec `--cache`) | Durée | Étapes exécutées |
|---|---|---|
| Premier | 13,4 s | Toutes |
| Deuxième, rien n'a changé | 0,1 s | Aucune : tout vient du cache |
| Troisième, `ngram_max = 4` ajouté | 5,5 s | Le nouvel essai (F1 = 0,7564), puis `choisir` et `promouvoir` |

Au troisième lancement, `preparer` et les trois premiers essais gardent les mêmes entrées : le cache les reprend. `choisir` reçoit une liste de quatre scores au lieu de trois, donc il est réexécuté, puis `promouvoir` aussi.

## T5 : `signaler_refus`

```python
@dsl.component(base_image=IMAGE)
def signaler_refus(f1: float, seuil: float):
    """Rend le refus visible : sans cette étape, rien ne le distingue d'une promotion."""
    print(f"Refus : F1 = {f1:.4f}, sous le seuil {seuil}")
```

```python
    with dsl.Else():
        signaler_refus(f1=choix.outputs["Output"], seuil=seuil)
```

| Seuil | Message | Durée |
|---|---|---|
| 0,85 | `Refus : F1 = 0.8445, sous le seuil 0.85` | 16,0 s |
| 0,80 | `Modèle promu (F1 = 0.8445)` | 17,6 s |

Les deux messages n'apparaissent jamais ensemble : `dsl.If` et `dsl.Else` s'excluent.

## Réponses aux questions 1 à 5

À compléter : l'énoncé `TP8_enonce.md`, qui contient les questions, n'est pas dans le dépôt.

## Interface Kubeflow (partie facultative, T6 à T10)

| Contrôle | État |
|---|---|
| T7 : image `tp8-kfp:cluster`, `pipeline_cluster.py`, compilation | Fait : 5 lignes `image: tp8-kfp:cluster` |
| T6, T8, T9 : interface, exécutions à 0,80 et à 0,85 | **Non faits** |

Kubeflow n'a pas été installé. La machine a 12 Go de RAM pour 16 Go conseillés : avec Docker et Kubernetes démarrés, le fichier d'échange de Windows a atteint 26,7 Go et il ne restait que 0,3 Go sur le disque.
