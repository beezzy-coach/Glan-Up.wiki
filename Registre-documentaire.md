# 📚 Documentation Glan'Up (GED)

Point d'entrée unique de la documentation du projet. Toute la documentation vit dans ce wiki : chaque membre de l'équipe la met à jour directement, et l'historique de chaque page garde la trace de qui a modifié quoi.

## Registre des documents

| Réf. | Document | Type | Public | Version | Statut | Propriétaire |
|---|---|---|---|---|---|---|
| DOC-001 | [Cahier des charges](Cahier-des-charges) | Fonctionnel | Tous | 1.0 | Validé | Chef de projet |
| DOC-002 | [Spécification fonctionnelle détaillée](Specification-fonctionnelle) | Fonctionnel | Développeurs, recette | 0.1 | Brouillon | Chef de projet |
| DOC-003 | [Architecture technique](Architecture) | Technique | Développeurs | 1.0 | Validé | Référent technique |
| DOC-004 | [Maquettes (wireframes)](Maquettes) | Conception | Développeurs, design | 1.1 | Validé | Référent technique |
| DOC-005 | [Backlog](Backlog) | Pilotage | Équipe | vivant | En cours | Chef de projet |
| DOC-006 | [Guide de contribution](Contribuer) | Processus | Développeurs | 1.0 | Validé | Référent technique |
| DOC-007 | [Installation sous Windows](Installation-Windows) | Guide | Développeurs | 0.1 | Brouillon | Référent technique |
| DOC-008 | [Onboarding développeur](Onboarding-developpeur) | Guide | Nouveaux arrivants | 0.1 | Brouillon | Référent technique |
| DOC-009 | [Guide utilisateur : agriculteur](Guide-agriculteur) | Guide utilisateur | Agriculteurs | 0.1 | Brouillon | Chef de projet |
| DOC-010 | [Guide utilisateur : glaneur](Guide-glaneur) | Guide utilisateur | Glaneurs | 0.1 | Brouillon | Chef de projet |
| DOC-011 | [Suivi d'équipe et pilotage](Suivi-equipe) | Pilotage | Managers | 0.1 | Brouillon | Chef de projet |
| DOC-012 | [Plan de tests et recette](Plan-de-tests) | Qualité | Développeurs, recette | 0.1 | Brouillon | Référent technique |
| DOC-013 | [Conformité RGPD](RGPD) | Conformité | Chef de projet, DPO | 0.1 | Brouillon | Chef de projet |
| DOC-014 | [Journal des décisions](Journal-des-decisions) | Décisions | Développeurs | vivant | En cours | Référent technique |

## Qui lit quoi ?

| Je suis… | Je commence par… |
|---|---|
| Nouveau développeur | DOC-008, DOC-007, puis DOC-006 et le [backlog](Backlog) |
| Manager / chef de projet | DOC-001, DOC-011, DOC-005 |
| Testeur / recette | DOC-002 (cas d'usage), DOC-012 |
| Utilisateur final | DOC-009 ou DOC-010 |

## Règles de gestion documentaire

1. **Un document = une page du wiki**, ajoutée au menu latéral (`_Sidebar`) et à ce registre.
2. **En-tête obligatoire** : référence, version, statut, date, propriétaire.
3. **Statuts** : `Brouillon` → `En relecture` → `Validé` → `Obsolète`.
4. **Versionnage** : numéro `majeur.mineur` dans l'en-tête, historique complet conservé par le wiki (onglet des révisions de la page). Un changement de règle métier incrémente la version majeure.
5. **Modification directe dans le wiki**, avec un message de modification qui dit ce qui change et cite le ticket s'il y en a un. Le propriétaire du document est prévenu dans Discussions pour tout changement de règle métier.
6. **Nommage** : titre court et explicite (`Guide agriculteur`) ; vérifier qu'aucune page ne traite déjà du sujet.
7. **Référencement croisé** : une exigence est toujours citée par son identifiant (`F-xx`, `R-xx`, `UC-xx`, `GLAN-0xx`).
8. **Revue trimestrielle** : le propriétaire passe son document en revue et met à jour la colonne « Version » de ce registre.

## Modèle d'en-tête

```md
# Titre du document

| Réf. | Version | Statut | Date | Propriétaire |
|---|---|---|---|---|
| DOC-0xx | 0.1 | Brouillon | AAAA-MM-JJ | Nom |
```
