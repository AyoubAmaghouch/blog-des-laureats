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

- [ ] Un lecteur non connecté peut ouvrir la page d'un article publié.
- [ ] La page affiche le titre, l'auteur, la date de publication et le contenu intégral de l'article.
- [ ] Un article en brouillon, en attente, archivé ou inexistant retourne une erreur 404.
- [ ] L'affichage est lisible et responsive (mobile et desktop).
- [ ] Un test automatisé couvre la lecture d'un article publié et le cas 404, et `php artisan test` passe au vert.

## Découpage en tâches techniques (Issues GitHub)

| Axe | Issue | Tâche technique | Message de commit de fermeture |
| --- | --- | --- | --- |
| Conception | [#1](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/1) | Diagramme UML (cas d'utilisation, classes `Article`) et ADR-01 | `feat(conception): UML et ADR-01 pour US-01 Lire un article (Closes #1)` |
| Base de données | [#2](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/2) | Migration table `articles`, modèle Eloquent `Article`, données d'exemple | `feat(bdd): migration et modele Article pour US-01 (Closes #2)` |
| Back-end | [#3](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/3) | Route publique et contrôleur d'affichage d'un article publié, 404 sinon | `feat(backend): route et controleur affichage article US-01 (Closes #3)` |
| Front-end | [#4](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/4) | Vue Blade de lecture complète d'un article, responsive | `feat(frontend): vue Blade lecture article US-01 (Closes #4)` |
| Tests | [#5](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/5) | Test PHPUnit de lecture d'un article publié + cas 404 | `test: lecture article publie US-01 (Closes #5)` |
| Clôture | [#6](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/6) | Vérification DoD, PV de Review (`sprints/pv-review-1.md`), Rétrospective (`sprints/retrospective-1.md`) | `docs(sprint1): cloture DoD Review Retrospective US-01 (Closes #6)` |

Chaque Issue mentionne US-01 et sera fermée automatiquement par le commit correspondant grâce à `Closes #<numéro>` dans le message de commit, pendant la réalisation du Sprint 1.

## Definition of Done (DoD) du Sprint 1

Une tâche est terminée lorsque :

- [ ] Le code ou le document est versionné sur la branche `sprint1` du dépôt `blog-des-laureats`.
- [ ] Les critères d'acceptation de l'Issue correspondante sont remplis.
- [ ] Les tests automatisés passent (`php artisan test` au vert) pour les tâches de code.
- [ ] L'Issue est fermée par son commit contenant `Closes #<numéro>`.

Le Sprint 1 est terminé lorsque :

- [ ] US-01 est démontrable de bout en bout : un lecteur lit un article publié complet.
- [ ] Les 6 Issues du Sprint 1 sont fermées par leurs commits.
- [ ] Le PV de Review et la Rétrospective du Sprint 1 sont rédigés dans `sprints/`.
