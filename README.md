# MineClash

Jeu de construction de village en 3D jouable dans le navigateur, qui mélange Minecraft, Clash of Clans et SimCity.

## Jouer

Ouvre `index.html` dans un navigateur récent (Chrome, Edge, Firefox, Safari). Il n'y a rien à installer : le jeu tient en un seul fichier et charge Three.js depuis un CDN.

Pour le publier en ligne avec GitHub Pages : **Settings → Pages → Branch : `main` / dossier racine**. Le jeu sera ensuite accessible à l'adresse `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

## Le jeu

- **Monde plat et infini** généré autour de la caméra, avec plaines, forêts, lacs, désert, toundra et plateaux rocheux.
- **9 bâtiments** : Hôtel de ville, Maison, Ferme, Scierie, Carrière, Mine d'or, Entrepôt, Parc, Tour d'archers.
- **50 niveaux par bâtiment**, avec un style différent à chaque niveau, de la Hutte au style Céleste, en passant par les styles Normand, Cyclades, Norvège, Cathédrale, Pagode et Byzantin.
- **Économie** : or, bois, pierre et nourriture. Les habitants paient l'impôt, travaillent dans les bâtiments de production et ont besoin de nourriture et de bonheur.
- **Raids de pillards** repoussés par les tours et l'Hôtel de ville.
- **Cycle jour-nuit**, habitants qui se promènent puis rentrent chez eux le soir.
- **Rotation des bâtiments** animée, avec une flèche qui indique la façade.
- Objectifs avec récompenses et sauvegarde automatique dans le navigateur.

## Commandes

| Action | Souris / clavier | Tactile |
|---|---|---|
| Déplacer la caméra | glisser, ZQSD ou flèches | glisser un doigt |
| Tourner la caméra | clic droit + glisser, A / E | deux doigts |
| Zoomer | molette, + / − | pincer |
| Récolter, sélectionner | clic sur un bâtiment, un arbre ou un rocher | toucher |
| Tourner un bâtiment | R | bouton « Tourner » |
| Améliorer | U | bouton « Améliorer » |
| Annuler | Échap | bouton « Annuler » |

## Technique

- Un seul fichier `index.html` (HTML, CSS et JavaScript).
- Rendu 3D avec [Three.js](https://threejs.org/) r128.
- Textures et icônes générées par le code, sans aucune image externe.
