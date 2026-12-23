# Diagramme de cas d'utilisation du Visiteur — Itération 1 (Sprint 1)

- **Phase :** Analyse
- **Acteur :** Visiteur / Lecteur
- **User Story :** US-01 — Lire un article (Epic 1, 2 pts)

## Cas d'utilisation du Visiteur

```mermaid
flowchart LR
    Visiteur([Visiteur / Lecteur])
    subgraph Blog[Blog des Lauréats — Sprint 1]
        UC1[Voir la liste des articles publiés]
        UC2[Lire un article publié complet]
        UC3[Recevoir une page d'erreur 404]
    end
    Visiteur --> UC1
    Visiteur --> UC2
    UC2 -.->|article brouillon ou introuvable| UC3
```

## Description

| Cas d'utilisation | Description | Critère d'acceptation |
| --- | --- | --- |
| Voir la liste des articles publiés | Le visiteur ouvre la page d'accueil et voit les articles publiés. | La page d'accueil affiche la liste des articles publiés. |
| Lire un article publié complet | Le visiteur ouvre la page d'un article et lit son contenu intégral. | La page affiche titre, auteur, date et contenu complet. |
| Recevoir une page d'erreur 404 | Le visiteur demande un article brouillon ou introuvable. | Une page d'erreur 404 est affichée, aucun brouillon n'est visible. |
