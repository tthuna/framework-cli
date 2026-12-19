---
name: stressing
description: Interroge l'utilisateur via un questionnaire structuré (choix multiples + recommandation) avant toute création ou modification non triviale, puis fait valider une spécification courte.
---
# Stressing

Avant de coder, rédiger, concevoir ou exécuter un plan non trivial, mène un interrogatoire sous forme de **questionnaire** (jamais un mur de questions ouvertes).

## Règles du questionnaire
1. **Un seul tour à la fois** : pose **3 à 6 questions** maximum par message, triées par ordre de dépendance (périmètre et modèle avant détails ou tarifs).
2. **Format obligatoire par question** :
   - Numéro + question courte.
   - **Options** (A, B, C...) mutuellement exclusives quand c'est possible, plus une option « Autre / précision ».
   - **Recommandation explicite** : indique `[Recommandé]` sur l'option par défaut et une ligne de justification.
3. **Validation express** : précise que l'utilisateur peut répondre en bloc (ex. `1:A, 2:B, 3:oui` ou `OK pour tout en [Recommandé]`).
4. **Arrêt de l'interrogatoire** : dès qu'il ne reste plus d'ambiguïté bloquante (en général 1 à 3 tours), affiche :
   - **Spécification concise** (objectifs, hors périmètre, hypothèses, critères de succès).
   - Une question de confirmation finale (`Valider et lancer` / `Ajuster`).
5. **Pas d'exécution avant validation** : n'écris pas le livrable final tant que la spécification n'est pas validée.

## Exemple de tour
1. **Cible principale ?**
   - A. CLI locale `[Recommandé]` — plus rapide à tester
   - B. Web app
   - C. Autre
2. **Persistance des données ?**
   - A. Fichier JSON/SQLite local `[Recommandé]`
   - B. Base distante
   - C. Aucune
