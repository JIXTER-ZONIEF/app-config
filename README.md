# app-config

Manifestes publics de version pour les apps JIXTER. Source de vérité de la **gate de mise à jour forcée au démarrage** (cf doctrine CLAUDE.md / Obsidian `Référence/Doctrine - Mise à jour forcée au démarrage`).

Chaque app lit `https://raw.githubusercontent.com/JIXTER-ZONIEF/app-config/main/<app>.json` au boot et compare son `buildNumber` (`package_info_plus`) à `minSupportedBuild`. Si `buildNumber < minSupportedBuild`, l'app affiche un écran non-dismissible « Mise à jour requise ».

## Champs

| Champ | Type | Rôle |
|-------|------|------|
| `minSupportedBuild` | int | Seuil de blocage. En dessous = bloqué. **Mettre à 1 = inerte** (personne bloqué). |
| `latestBuild` | int | Dernier build publié (info). |
| `androidStoreUrl` / `iosStoreUrl` | string\|null | Liens store (bouton de l'écran de blocage). |
| `forceUpdate` | bool | Kill-switch : force la MAJ même au-dessus du seuil tant que `buildNumber < latestBuild`. **⚠️ iOS : voir garde-fou ops#765 ci-dessous avant de remettre à `true`.** |
| `message` | {fr,en,es,zh…} | Message affiché (fallback intégré côté app). **Une clé par langue réellement livrée par l'app** (cf garde-fou ci-dessous). |
| `livre.url` | string (facultatif) | Lien court du livre d'entraînement papier ouvert par l'entrée « Le livre d'entraînement » (ops#3982). Https sur le domaine de l'app seulement (jixter.fr pour Prise en charge), sinon l'app garde son lien embarqué. Changer d'édition = repointer ce lien, sans nouvelle version. |

## Pour forcer une montée de version

Relever `minSupportedBuild` au `buildNumber` minimal acceptable, commit + push. Effet en quelques minutes (cache CDN GitHub ~5 min). **Fail-open** : si le manifeste est injoignable, l'app ne bloque pas.

## ⚠️ Garde-fou `message` : une clé par langue livrée (ops#934)

`message` doit porter **une clé par langue que l'app livre réellement** (ses `.arb` / `assets/translations` / `supportedLocales`). Le client ne réclame que la langue dans laquelle l'app s'affiche, et `UpdateGateService` retombe sur `en` si la clé manque : une langue livrée sans clé ici, c'est l'**unique écran non-dismissible de l'app affiché en anglais** à un utilisateur qui ne le lit pas, et un blocage explicable devient une app qui ne démarre plus.

Vécu (ops#934) : les 4 apps qui livrent le chinois (`slivr`, `trace`, `dailypull`, `harmonikeys`) n'avaient que `fr/en/es`, alors que `zh-Hans` est annoncé publiquement sur l'App Store (ops#907/#927).

Contrôle automatique : `~/.claude/scripts/check-update-gate-floors.py` (cron 6 h) compare les langues livrées par chaque app à ses clés `message` et alerte sur tout manque.

## ⚠️ Garde-fou `forceUpdate` (ops#765)

**Ne jamais remettre `forceUpdate: true` sur une app dont le build iOS en prod ne porte pas l'exemption iOS du code (`shouldBlock(..., isIOS: true)`).**

Raison : `latestBuild` est bumpé par le workflow **Android** sur un manifeste **partagé** par les deux plateformes. iOS étant structurellement en retard (deploy-ios n'atteint les users qu'après un submit manuel via `submit-ios-for-review.yml`), `forceUpdate: true` forçait iOS vers un build indisponible → écran de blocage non-dismissible → app inutilisable (6 apps brickées ~4 j, ops#765).

Le fix code (exemption iOS dans `UpdateGateService.shouldBlock`) est sur `develop` pour les 10 apps. Avant de ré-armer `forceUpdate: true` sur une app :
1. vérifier que l'exemption iOS est **sur `master`** de cette app **et** servie en prod iOS (build soumis + READY_FOR_SALE) ;
2. sinon, laisser `forceUpdate: false` et s'appuyer uniquement sur `minSupportedBuild` (plancher dur, précis, sans risque de brick) pour forcer une montée.

Le nudge `forceUpdate`/`latestBuild` n'a de valeur que côté **Android** (iOS ne reçoit pas le dernier build de façon garantie). En pratique, `minSupportedBuild` suffit pour forcer une montée de version.

## `saisons.json` : saisons visuelles (ops#2953)

Pilote sans release les saisons visuelles de toutes les surfaces (apps et sites) : couper, décaler ou forcer une saison par surface. Le calendrier est compilé dans chaque surface ; ce manifeste est lu en **fail-open** (absent, illisible ou `schema` inconnu : le calendrier compilé fait foi) et ne choisit que parmi des visuels déjà livrés. Format, noms de surface et exemples : dépôt `JIXTER-ZONIEF/jixter-saisons`, README.

Vide (`"surfaces": {}`), il laisse toutes les surfaces sur le calendrier compilé.
