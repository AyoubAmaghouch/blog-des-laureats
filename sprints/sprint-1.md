# Sprint 1 — Fiche d'engagement

## Niveau d'encadrement

**Découvrir (Imiter)**

## Sprint Goal

Permettre à un lecteur de lire un article publié complet du Blog des Lauréats, de la conception à l'affichage testé, en découpant la User Story prioritaire US-01 en tâches techniques publiées dans GitHub Issues.

## User Story du Sprint

### US-01 — Lire un article (Epic 1, 2 pts)

> En tant que lecteur, je veux lire un article publié complet afin de découvrir les conseils d'un lauréat.

Source : `scrum/product-backlog.md` (livrable du Sprint 0).

### Critères d'acceptation de US-01

- La page d'accueil affiche la liste des articles publiés.
- La page d'un article publié affiche son titre, son auteur, sa date et son contenu complet.
- Un article brouillon ou introuvable affiche une page d'erreur 404.

## Découpage en tâches techniques (Issues GitHub)

| Issue | Tâche technique | Codes de tâches | Estimation | Message de commit de fermeture |
| --- | --- | --- | --- | --- |
| [#8](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/8) ✅ | Planifier le Sprint 1 et publier les Issues | T.352.131 | 2 h | `docs(scrum): planifier sprint 1 et publier les issues US-01 (Closes #8)` |
| [#7](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/7) ✅ | Architecture MVC, couche Service et ADR-01 | T.312.111, T.312.112 | 2 h | `docs(architecture): documenter architecture MVC + Service et ADR-01 (Closes #7)` |
| [#1](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/1) | Modélisation UML : contexte, cas d'utilisation et classes statiques | T.311.212, T.311.213, T.311.214 | 4 h | `docs(uml): modeliser contexte, cas d'utilisation et classes statiques iteration 1 (Closes #1)` |
| [#2](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/2) | Base de données MySQL, modèle, Factory et Seeder | T.321.121, T.321.122, T.321.123 | 4 h | `feat(db): creer migration, modele Article, factory et seeder (Closes #2)` |
| [#3](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/3) | Service métier ArticleService | T.321.131 | 3 h | `feat(service): creer ArticleService pour lister et consulter les articles (Closes #3)` |
| [#4](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/4) | Contrôleurs, routes, vues Blade, page 404 et pagination | T.321.132 à T.321.136 | 6 h | `feat(web): ajouter HomeController, ArticleController, vues Blade, 404 et pagination (Closes #4)` |
| [#5](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/5) | Tests automatisés PHPUnit | T.331.121, T.331.122, T.331.123 | 4 h | `test(phpunit): ajouter tests unitaires et feature pour US-01 (Closes #5)` |
| [#6](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/6) | Contrôle DoD, Sprint Review 1, Refinement S2 et rétrospective | T.352.141, T.352.142, T.352.143 | 4 h | `docs(scrum): verifier DoD, animer review 1, raffiner sprint 2 et cloturer sprint 1 (Closes #6)` |

Chaque Issue mentionne US-01, son responsable (Ayoub Amaghouch), son estimation et son livrable attendu, et sera fermée automatiquement par le commit correspondant grâce à `Closes #<numéro>` dans le message de commit, pendant la réalisation du Sprint 1.

## Definition of Done (DoD) du Sprint 1

Une tâche est terminée lorsque :

- [ ] Le code ou le document est versionné sur la branche `sprint1` du dépôt `blog-des-laureats`.
- [ ] Les critères d'acceptation de l'Issue correspondante sont remplis.
- [ ] Les tests automatisés passent (`php artisan test` au vert, exécuté réellement) pour les tâches de code.
- [ ] L'Issue est fermée par son commit contenant `Closes #<numéro>`.

Le Sprint 1 est terminé lorsque :

- [ ] US-01 est démontrable de bout en bout : un lecteur lit un article publié complet.
- [ ] Les 8 Issues du Sprint 1 sont fermées par leurs commits.
- [ ] Le rapport DoD, le PV de Review 1 et la Rétrospective 1 sont rédigés dans le dépôt.
