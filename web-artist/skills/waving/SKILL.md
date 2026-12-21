---
name: waving
description: Rend chaque élément visuel d'un front-end fluide, sans aucun changement d'état instantané. Un changement d'apparence passe par un fondu, un changement de position ou de taille par une courbe cubique (easeOutCubic), une valeur continue est interpolée. À utiliser dès qu'on crée, modifie, revoit ou audite une interface (web, React, Vue, Svelte, Electron, Tauri, composants, CSS), même si l'utilisateur ne parle pas d'animation.
---

# Waving

Dans une interface, rien ne change d'un coup. Chaque changement d'état d'un élément visible est animé. Tu choisis l'animation d'après **ce qui change**, pas d'après le composant.

## Les trois règles

| Ce qui change | Animation | Exemple |
|---|---|---|
| **Apparence** : couleur, opacité, ombre, contenu, icône remplacée par une autre | **Fondu** (fondu enchaîné si un élément en remplace un autre) | L'icône pause se fond en icône lecture |
| **Géométrie** : position, taille, ordre, ouverture ou fermeture | **easeOutCubic** | Un panneau qui s'ouvre, une liste qui se réordonne |
| **Valeur continue** : progression, volume, compteur | **Interpolation** en easeOutCubic entre deux mises à jour | La barre de lecture qui avance |

Quand un changement mêle les deux types, chaque propriété garde sa règle : un élément qui entre glisse en cubique et apparaît en fondu, en même temps.

## Jetons

Déclare-les une seule fois, puis réutilise-les partout. Aucune durée ni courbe écrite en dur dans un composant.

```css
:root {
  --ease-cubic: cubic-bezier(0.33, 1, 0.68, 1); /* easeOutCubic */
  --ease-fade: ease;
  --dur-fast: 150ms;  /* fondus, hover, focus, press */
  --dur-move: 250ms;  /* déplacements, changements de taille */
  --dur-large: 400ms; /* grands panneaux, modales, changements de page */
}
```

## Mise en œuvre

**Fondu enchaîné d'icônes** (play/pause, menu/fermer, cocher) : les deux icônes restent dans le DOM, superposées dans la même cellule de grille. Seule l'opacité change. N'échange jamais le nœud.

```css
.toggle { display: grid; }
.toggle > * { grid-area: 1 / 1; transition: opacity var(--dur-fast) var(--ease-fade); }
.toggle[data-state="playing"] .icon-play,
.toggle[data-state="paused"]  .icon-pause { opacity: 0; }
```

**Déplacements** : anime `transform` (`translate`, `scale`), jamais `top`, `left`, `width` ou `height` directement, pour rester à 60 fps.
- Pour un élément dont le layout change (réordonnancement, insertion), utilise la technique FLIP : mesure la position avant, applique le changement, puis inverse l'écart avec un `transform` et anime jusqu'à `transform: none`.
- Pour un accordéon ou une hauteur automatique, anime `grid-template-rows: 0fr → 1fr`, ou `interpolate-size: allow-keywords` là où il est supporté.

**Valeurs continues** : la valeur affichée rattrape la valeur réelle avec une transition de durée `--dur-move`. Si la mise à jour arrive en continu (lecture audio), anime `transform: scaleX()` d'un tick au suivant en `linear` sur l'intervalle du tick, pour que la barre avance sans saccades. **Exception** : pendant un drag ou un scrub, l'élément suit le pointeur sans transition ; l'animation reprend au relâchement.

**Entrée et sortie** : un élément qui apparaît ou disparaît (modale, toast, menu, item de liste) s'anime dans les deux sens. Retarde le démontage jusqu'à la fin de la sortie (`transitionend`, `AnimatePresence`, `@starting-style` + `transition-behavior: allow-discrete` pour `display`).

**Interruptions** : une animation interrompue repart de l'état où elle se trouve, jamais de son début. Les transitions CSS le font d'elles-mêmes ; avec des keyframes ou du JS, vérifie-le.

## Réduction des mouvements

Sous `prefers-reduced-motion: reduce`, chaque déplacement devient un fondu de même durée et les fondus restent tels quels. Rien ne devient instantané.

```css
@media (prefers-reduced-motion: reduce) {
  /* le transform saute, l'opacité porte la transition : l'élément se fond à sa nouvelle place */
  .moves { transition-property: opacity; }
}
```

## Checklist avant de dire « terminé »

Pour **chaque** composant que tu as créé ou modifié, parcours chacun des états qu'il possède et vérifie qu'aucun ne change d'un coup :

- [ ] hover, focus-visible, active/press
- [ ] disabled ↔ enabled
- [ ] loading → contenu (fondu, pas de saut)
- [ ] ouvert ↔ fermé, déplié ↔ replié
- [ ] entrée et sortie du DOM
- [ ] sélection, onglet actif (l'indicateur glisse en cubique)
- [ ] icônes qui s'échangent (fondu enchaîné)
- [ ] valeurs continues (interpolées, sauf pendant un drag)
- [ ] durées et courbes tirées des jetons, aucune valeur en dur
- [ ] `prefers-reduced-motion` : déplacements remplacés par des fondus

Un état non animé est un bug : corrige-le avant de rendre la main.

## Équivalents en JS

- **Web Animations API** : `el.animate(keyframes, { duration: 250, easing: 'cubic-bezier(0.33, 1, 0.68, 1)' })`
- **Framer Motion** : `transition={{ duration: 0.25, ease: [0.33, 1, 0.68, 1] }}` ; `layout` pour FLIP ; `AnimatePresence` pour les sorties
- **Svelte** : `transition:fade={{ duration: 150 }}`, `animate:flip={{ duration: 250, easing: cubicOut }}`
