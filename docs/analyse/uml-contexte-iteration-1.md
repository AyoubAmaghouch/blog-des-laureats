# Diagramme de contexte — Itération 1 (Sprint 1)

- **Phase :** Analyse
- **Itération :** 1 (numéro d'itération = numéro de Sprint)
- **Sources :** `docs/analyse/personas.md` et `scrum/product-backlog.md` (Sprint 0)
- **User Story du Sprint 1 :** US-01 — Lire un article (Epic 1, 2 pts)

Le diagramme de contexte montre le Blog des Lauréats comme une **boîte noire** : on voit avec quels acteurs externes il échange, sans montrer son code interne.

## Acteurs externes

| Acteur | Persona | Échange avec le système |
| --- | --- | --- |
| Visiteur / Apprenant | Youssef, 21 ans, apprenant en Développement Web | Consulte les articles |
| Lauréat Auteur | Sara, 24 ans, lauréate en poste | Rédige et suit ses articles |
| Modérateur / Admin | Karim, 39 ans, formateur et modérateur | Modère les articles et catégories |

## Diagramme de contexte

```mermaid
usecase-beta
  actor Visiteur("Visiteur / Apprenant (Youssef)")
  actor Auteur("Lauréat Auteur (Sara)")
  actor Moderateur("Modérateur / Admin (Karim)")
  Blog[Blog des Lauréats]
  Visiteur -- Consulte les articles -- Blog
  Auteur -- Rédige et suit ses articles -- Blog
  Moderateur -- Modère les articles et catégories -- Blog
```

## Règle d'itération

- Créé au Sprint 1, ce diagramme porte le numéro **Itération 1**.
- S'il ne change pas au Sprint 2, aucune Itération 2 ne sera créée.
- Si un nouvel acteur externe arrive dans un sprint ultérieur, on créera directement l'itération de ce sprint en conservant celle-ci.
- Au Sprint 1 (US-01), seul l'échange du Visiteur est réalisé : lecture publique des articles publiés. Les échanges de l'Auteur et du Modérateur délimitent le système complet et seront réalisés dans les sprints suivants.
