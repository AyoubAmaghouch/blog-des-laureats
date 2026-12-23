# Diagramme de classes statique — Itération 1 (Sprint 1)

- **Phase :** Conception
- **User Story :** US-01 — Lire un article (Epic 1, 2 pts)
- **Architecture :** MVC + Couche Service (voir `docs/architecture/adr-01-consultation-article.md`)

## Diagramme de classes

```mermaid
classDiagram
    class Article {
        +id
        +titre
        +contenu
        +image
        +statut
        +date_publication
        +created_at
        +updated_at
    }
    class User {
        +id
        +name
        +email
    }
    class ArticleService {
        +listerArticlesPublies()
        +consulterArticlePublie(id)
    }
    class HomeController {
        +index()
    }
    class ArticleController {
        +show(id)
    }
    User "1" --> "*" Article : auteur
    ArticleService --> Article : lit les articles publiés
    HomeController --> ArticleService : délègue
    ArticleController --> ArticleService : délègue
```

## Notes de conception

- `Article.statut` distingue notamment les articles **publiés** des brouillons : seul un article publié est accessible au public, les autres cas renvoient une erreur 404.
- `Article.image` est nullable.
- Les contrôleurs sont **minces** : ils délèguent les règles métier à `ArticleService`, qui encapsule les requêtes sur le modèle `Article` (sans couche Repository, selon ADR-01).
- Ce diagramme est statique et limité au périmètre confirmé du Sprint 1 ; il évoluera dans l'itération du sprint où de nouvelles classes ou relations apparaîtront.
