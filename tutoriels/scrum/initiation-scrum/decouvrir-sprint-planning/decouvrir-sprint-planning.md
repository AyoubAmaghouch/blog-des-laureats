# Planifier, découper et piloter un Sprint de développement

## Projet : Gestion de Véhicules V2

### 1. Sprint Goal

**Sprint Goal :** Permettre à l'utilisateur d'ajouter un véhicule et de consulter la liste des véhicules enregistrés.

Ce Sprint vise à réaliser les fonctionnalités essentielles du projet afin de permettre l'enregistrement et la consultation des véhicules.

---

### 2. Sprint Backlog

| User Story | Story Points |
|---|---:|
| US01 – Ajouter un véhicule | 5 |
| US02 – Consulter les véhicules | 2 |
| **Total** | **7 SP** |

---

### 3. Découpage en micro-tâches techniques

#### US01 – Ajouter un véhicule

| Tâche | Estimation |
|---|---:|
| Créer le formulaire d'ajout | 2h |
| Valider les données | 1h |
| Développer le traitement PHP | 3h |
| Enregistrer les données en base | 2h |
| **Total** | **8h** |

#### US02 – Consulter les véhicules

| Tâche | Estimation |
|---|---:|
| Créer l'interface de la liste | 2h |
| Récupérer les véhicules depuis la base | 2h |
| Afficher les données | 2h |
| **Total** | **6h** |

---

### 4. Tableau Kanban

Le tableau Kanban permet de visualiser l'avancement des tâches.

| À faire | En cours | À tester | Terminé |
|---|---|---|---|
| Validation | Traitement PHP | Formulaire | Interface liste |
| Enregistrement DB | | | |

**WIP Limit :** Maximum 2 tâches simultanément dans la colonne « En cours ».

---

### 5. Daily Scrum

Le Daily Scrum est une réunion quotidienne de 15 minutes maximum permettant de suivre l'avancement du Sprint et d'identifier les obstacles.

Les 3 questions :

- Qu'ai-je fait hier ?
- Que vais-je faire aujourd'hui ?
- Quels sont les obstacles rencontrés ?

**Exemple de blocage :** La connexion à MySQL ne fonctionne pas. L'équipe identifie le problème et organise une aide technique après le Daily Scrum.

---

### 6. Conclusion

La planification d'un Sprint permet de définir un objectif clair, de sélectionner les User Stories, de les découper en tâches courtes et de suivre leur avancement avec Kanban.

Le Sprint Goal donne une direction, le Sprint Backlog organise le travail, et le Daily Scrum facilite la coordination et la résolution des obstacles.