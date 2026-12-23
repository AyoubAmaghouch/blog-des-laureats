# Diagramme de contexte — Itération 1 (Sprint 1)

- **Phase :** Analyse
- **User Story :** US-01 — Lire un article (Epic 1, 2 pts)
- **Règle d'itération :** numéro d'itération = numéro de Sprint. Ce diagramme évoluera uniquement si un nouvel acteur ou système externe apparaît dans un sprint ultérieur.

## Acteurs

| Acteur | Rôle au Sprint 1 |
| --- | --- |
| **Visiteur / Lecteur** | Consulte la liste des articles publiés et lit un article complet, sans authentification. |
| **Auteur (Lauréat)** | Auteur des articles publiés consultés. Au Sprint 1, il n'intervient pas dans la consultation publique (lecture seule). |

## Diagramme de contexte

```mermaid
flowchart LR
    Visiteur([Visiteur / Lecteur]) -->|consulte les articles publiés| Blog[Blog des Lauréats]
    Blog -->|affiche liste et article complet| Visiteur
    Auteur([Auteur / Lauréat]) -.->|a rédigé les articles publiés| Blog
    Blog --> BDD[(Base de données MySQL)]
```

## Périmètre de l'Itération 1

- Lecture publique uniquement : aucun acteur, champ ou cas d'usage non confirmé n'est ajouté.
- Les acteurs et fonctions des sprints suivants (authentification, rédaction, modération) seront ajoutés dans l'itération correspondant à leur sprint, si le diagramme change.
