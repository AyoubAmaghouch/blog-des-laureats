# Diagramme de cas d'utilisation du Sprint 1 — Itération 1

- **Phase :** Analyse
- **Sprint :** Sprint 1
- **User Story :** US-01 — Lire un article (Epic 1, 2 pts)

## Cas d'utilisation par acteur au Sprint 1

```mermaid
flowchart LR
    Visiteur([Visiteur / Lecteur])
    Auteur([Auteur / Lauréat])
    subgraph Sprint1[Sprint 1 — US-01]
        UC1[Voir la liste des articles publiés]
        UC2[Lire un article publié complet]
        UC3[Page d'erreur 404 si brouillon ou introuvable]
    end
    Visiteur --> UC1
    Visiteur --> UC2
    UC2 -.-> UC3
    Auteur -.->|aucune action au Sprint 1 : lecture publique uniquement| Sprint1
```

## Règles du Sprint 1

- Seuls les articles **publiés** sont visibles par le visiteur.
- Un article en brouillon, en attente, archivé ou introuvable renvoie une erreur **404**.
- Aucune authentification n'est requise pour lire un article publié.
- Les cas d'utilisation des autres acteurs (connexion, rédaction, modération) appartiennent aux sprints suivants et seront modélisés dans leur itération.
