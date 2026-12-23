# ADR-01 — Architecture MVC + Couche Service pour la consultation d'un article

- **Statut :** Accepté
- **Sprint :** Sprint 1
- **User Story concernée :** US-01 — Lire un article (Epic 1, 2 pts)
- **Issue liée :** [#1 — Conception UML et ADR-01](https://github.com/AyoubAmaghouch/blog-des-laureats/issues/1)

## Contexte

En Sprint 1, la User Story US-01 demande d'afficher la page d'un article publié complet du Blog des Lauréats.

Dans une architecture MVC classique, le Contrôleur parle directement au Modèle. Pour US-01, il devrait alors porter lui-même toutes les règles métier :

- ne montrer que les articles publiés ;
- bloquer l'accès à un article en brouillon, en attente ou archivé (erreur 404) ;
- calculer le temps de lecture de l'article.

Mettre les requêtes et ces calculs dans le Contrôleur le rend trop lourd : il mélange la réception de la demande HTTP, les règles métier et la préparation de l'affichage. Le code devient difficile à lire, à faire évoluer et à tester.

## Décision

Nous adoptons l'architecture **MVC + Couche Service** :

- nous gardons les 3 rôles MVC (Modèle, Vue, Contrôleur) ;
- nous ajoutons une **couche Service** entre le Contrôleur et le Modèle pour y placer toutes les règles métier ;
- le Contrôleur reste un **contrôleur mince** (*thin controller*) : il reçoit la demande, appelle le Service et renvoie la Vue.

```mermaid
flowchart LR
    U[Utilisateur / Navigateur] --> C[Contrôleur<br/>Présentation]
    C --> S[Couche Service<br/>Logique métier]
    S --> M[Modèle<br/>Accès aux données]
    M --> B[(Base de données)]
    C --> V[Vue<br/>Affichage HTML]
    V --> U
```

### Responsabilité de chaque couche

| Couche | Responsabilité |
| --- | --- |
| **Contrôleur** (Présentation) | Recevoir la demande HTTP (ex. l'URL de la page d'un article), appeler le Service, puis renvoyer la Vue avec les données préparées. Aucune règle métier. |
| **Couche Service** (Logique métier) | Appliquer les règles métier de US-01 : ne retourner que les articles publiés, refuser l'accès à un brouillon, calculer le temps de lecture. |
| **Modèle** (Accès aux données) | Lire et écrire les données des articles dans la base de données. |
| **Vue** (Affichage HTML) | Afficher l'article complet à l'utilisateur : titre, auteur, date de publication et contenu, en HTML lisible et responsive. |

## Conséquences

### Avantages

- **Responsabilités claires :** chaque couche a un rôle précis, le code est facile à lire et à faire évoluer.
- **Contrôleur mince :** le Contrôleur ne contient plus de règles métier, il se contente de coordonner la demande et la réponse.
- **Code facile à tester :** les règles métier du Service peuvent être testées indépendamment de l'affichage HTML et de la demande HTTP.
- **Réutilisation :** le même Service peut servir à la page d'accueil et à la page d'un article.

### Limites

- **Un fichier Service en plus** pour les cas simples : pour une consultation très basique, la couche supplémentaire peut sembler disproportionnée.
- **Discipline nécessaire :** il faut veiller à ne pas remettre de règles métier dans le Contrôleur au fil des sprints, sinon l'architecture perd son intérêt.
