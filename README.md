# LockViewScene

## Introduction

LockViewScene est une reprise du module [Foundry VTT](https://foundryvtt.com/) **Lock View**, créé à l'origine par Material Foundry. Ce fork a été mis à jour pour être compatible avec **Foundry VTT v14**, et inclut une **traduction française**. Il donne au MJ (ou à un joueur désigné) les moyens de contrôler l'affichage de Foundry pour les joueurs. Fonctionnalités principales :

* <b>Mise à l'échelle automatique</b> : adapte la vue pour remplir l'écran ou pour que la grille corresponde à des dimensions physiques.
* <b>Verrous</b> : verrouillage du pan & zoom pour empêcher les joueurs de déplacer/zoomer leur vue, ou forcer leur vue à rester dans une zone définie.
* <b>Vue initiale forcée</b> : garantit qu'une scène se charge sur une position et une échelle de vue spécifiques.
* <b>Viewbox</b> : permet au MJ de voir la vue de chaque joueur, représentée par des rectangles dessinés sur le canvas.
* <b>Pan & zoom des vues joueurs</b> : déplace la vue d'un joueur vers un point précis, ou la décale d'un nombre de cases de grille.
* <b>Clonage de vue</b> : applique votre vue actuelle aux joueurs.

## Pourquoi ce fork ?

Le module original, [Lock View](https://github.com/MaterialFoundry/LockView), n'était plus mis à jour pour les versions récentes de Foundry. LockViewScene reprend l'intégralité de son code et de ses fonctionnalités, avec :

* Les correctifs nécessaires à la compatibilité **Foundry VTT v14**.
* Une **traduction française** complète (interface et paramètres).

L'identifiant technique du module a changé de `lockview` à `lockviewscene` pour ce fork ; une migration automatique reprend les réglages de scène existants depuis les anciennes versions au premier chargement.

## Compatibilité du module
Lorsque le verrou de zoom ou de pan est activé, ce module désactive toute possibilité de zoomer ou de déplacer la vue, quel que soit le module ou la fonctionnalité à l'origine de la demande. LockViewScene utilise [libWrapper](https://foundryvtt.com/packages/lib-wrapper), ce qui permet de prévenir/corriger d'éventuelles incompatibilités.

## Compatibilité Foundry
Ce module a été testé avec Foundry VTT v14.

## Retours et suggestions
Pour un problème ou une suggestion concernant ce fork (LockViewScene), ouvrez une [issue sur ce dépôt](https://github.com/wirgeen/LockViewScene/issues).

## Crédits
**Module original** : Material Foundry (materialfoundry sur Discord) — [Lock View](https://github.com/MaterialFoundry/LockView)<br>
**Fork / mise à jour v14 / traduction FR** : wirgeen

Si vous appréciez le module original, pensez à soutenir Material Foundry sur [Patreon](https://www.patreon.com/materialfoundry) ou [Ko-fi](https://ko-fi.com/materialfoundry).
