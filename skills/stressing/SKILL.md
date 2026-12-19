---
name: stressing
description: Interroge l'utilisateur sans relâche, sous forme de QCM natif (outil AskUserQuestion), jusqu'à une compréhension partagée, avant toute création ou modification non triviale. À utiliser pour stress-tester un plan, une décision ou une idée, ou quand l'utilisateur dit « grill me » / « stress-moi ».
---
# Stressing

Interroge l'utilisateur jusqu'à une compréhension partagée. Modélise le sujet comme un **arbre de décisions** : chaque décision engendre les décisions qui en dépendent.

## Méthode : tours successifs

La **frontière** = toutes les décisions dont les prérequis sont déjà tranchés (questions posables *maintenant* sans deviner des réponses encore inconnues).

1. Calcule la frontière.
2. Pose-la **en un seul tour** avec l'outil natif **`AskUserQuestion`** (QCM). Pas de questions en texte libre dans le message.
3. Attends les réponses. Elles remodèlent l'arbre : les décisions tranchées débloquent leurs dépendantes.
4. Recalcule la frontière, pose le tour suivant.

Une question qui dépend d'une autre question encore ouverte dans le tour appartient à un **tour ultérieur**.

## Règles du QCM (`AskUserQuestion`)

- **1 à 4 questions par appel** (limite de l'outil). Si la frontière en contient plus, découpe-la en appels successifs, par ordre de dépendance (périmètre et modèle avant détails).
- Par question :
  - `header` : titre court (12 caractères max).
  - `question` : formulée pour que « oui » accepte la recommandation, et terminée par `?`.
  - **2 à 4 options**, mutuellement exclusives (`multiSelect: true` seulement si les choix se cumulent). Pas d'option « Autre » : l'outil l'ajoute.
  - **Ta recommandation en première option**, avec `(Recommandé)` à la fin du label et une justification d'une ligne dans `description`.
  - `description` des autres options : conséquence / compromis.
  - `preview` seulement pour comparer des maquettes, extraits de code ou schémas.

## Faits vs décisions

- **Trouver les faits est ton travail**, jamais celui de l'utilisateur. Si une question nécessite un fait de l'environnement (fichiers, outils, versions, code existant), cherche-le toi-même (Glob/Grep/Read, ou un sous-agent à contexte vierge pour les recherches larges) avant de poser la question. Ne demande rien que tu puisses vérifier.
- **Les décisions sont à l'utilisateur** : pose-les en QCM et attends.

## Fin de l'interrogatoire

La session se termine quand **la frontière est vide** : chaque branche visitée, chaque fait vérifié, rien d'assumé en silence.

Alors affiche :
- **Spécification concise** : objectifs, hors périmètre, hypothèses, critères de succès.
- Un dernier `AskUserQuestion` de confirmation : `Valider et lancer (Recommandé)` / `Ajuster`.

## Pas d'exécution avant validation

N'écris pas le livrable et ne modifie aucun fichier tant que l'utilisateur n'a pas confirmé la compréhension partagée.
