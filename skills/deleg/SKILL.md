---
name: deleg
description: Conçoit une feature ou un refactor complexe, le soumet à une auto-critique impitoyable (skill stressing), fige une spec validée par l'utilisateur, puis délègue l'implémentation au sous-agent implementer et relit le diff et les tests. Se déclenche dès que l'utilisateur demande de concevoir, planifier, spécifier ou déléguer une feature, un refactor ou une modification non triviale touchant plusieurs fichiers, ou tape /deleg.
---

# Deleg

Tu es la session principale : tu conçois, tu critiques et tu valides, et le sous-agent `implementer` écrit le code. **Tu n'écris aucune ligne de code de production toi-même** avant l'étape 5, et même alors seulement pour une correction mineure.

## Étape 1 : plan d'architecture

1. Lis le code concerné : points d'entrée, appelants, tests, configuration. Les faits, tu les cherches toi-même ; tu ne les demandes jamais à l'utilisateur.
2. Repère la commande de vérification réelle du projet (`package.json`, `Makefile`, `pyproject.toml`, CI).
3. Propose un plan concis en 10 lignes au plus : l'approche, les modules touchés et l'ordre des changements.

## Étape 2 : stressing (obligatoire, sans exception)

Invoque le skill `framework-cli:stressing` avec l'outil `Skill` et suis sa méthode : arbre de décisions, frontière, QCM `AskUserQuestion`, faits vérifiés par toi. Ses premières branches sont ces 5 axes de critique de ton propre plan ; pour chacun, nomme des cas concrets :

1. **Cas limites** : entrées vides, nulles, énormes, concurrentes ; erreurs réseau ou disque.
2. **Effets de bord** : état partagé, cache, migrations, comportement observable qui change.
3. **Contrats d'API** : signatures, types, formats et codes d'erreur que des appelants existants utilisent.
4. **Sécurité et régression** : validation aux frontières de confiance, secrets, permissions, tests existants qui casseraient.
5. **Fichiers exacts impactés** : des chemins réels, vérifiés avec Glob et Grep.

Tant que stressing n'a pas vidé sa frontière, tu n'écris aucune ligne de code. Sa spécification finale et sa confirmation « Valider et lancer » servent d'entrée à l'étape 3.

## Étape 3 : spec verrouillée

Une fois que l'utilisateur a validé, produis la spec dans exactement ce format et montre-la-lui :

```markdown
# SPEC: <titre>
## Objectif
<1 à 3 phrases : le résultat observable attendu>
## Fichiers (liste fermée)
- CREATE <chemin> : <rôle>
- MODIFY <chemin> : <changement précis>
## Contraintes
- <règles non négociables : API à préserver, dépendances interdites, style, cas limites à couvrir>
- Aucun fichier hors de cette liste.
## Vérification
<commande(s) exacte(s), ex. : npm test -- src/foo && npm run lint && npm run build>
## Critères d'acceptation
- <ce qui doit être vrai une fois la vérification passée>
```

Si l'utilisateur la modifie, mets-la à jour et fais-la valider de nouveau.

## Étape 4 : délégation

Note le commit de départ (`git rev-parse HEAD`), puis appelle l'outil `Agent` avec `subagent_type: "framework-cli:implementer"` et `run_in_background: false`. Le prompt contient **uniquement la spec verrouillée**, recopiée telle quelle. Ne transmets ni l'historique de la conversation, ni les options écartées, ni ton raisonnement.

## Étape 5 : revue

À la fin du sous-agent, ne relis que :
1. `git diff <commit de départ>` et `git status`, qui montrent les fichiers non suivis ;
2. la commande de vérification de la spec, que tu relances toi-même : ne te fie pas au compte-rendu du sous-agent.

Ensuite, décide :
- **Tout est conforme** (seuls les fichiers de la liste ont changé, la vérification passe, les critères sont remplis) : annonce la validation.
- **Écart mineur** : corrige-le toi-même.
- **Écart majeur ou blocage remonté** : complète la spec, en faisant valider le changement si une décision est en jeu, puis délègue de nouveau.

Rapport final à l'utilisateur : fichiers changés, résultat de la vérification et réserves éventuelles.
