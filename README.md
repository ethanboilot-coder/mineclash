# MineClash

Jeu de construction de village en 3D jouable dans le navigateur, qui mélange Minecraft, Clash of Clans et SimCity.

## Jouer

**▶ Jouer en ligne : https://ethanboilot-coder.github.io/mineclash/**

### Installer le jeu (raccourci)

- **Ordinateur (Chrome, Edge, Opera)** : ouvre le lien ci-dessus, puis clique sur « Raccourci sur le bureau » dans le jeu, ou sur l'icône d'installation dans la barre d'adresse.
- **Android** : menu ⋮ du navigateur → « Installer l'application » ou « Ajouter à l'écran d'accueil ».
- **iPhone / iPad** : dans Safari, bouton Partager → « Sur l'écran d'accueil ».

Une fois installé, le jeu s'ouvre en plein écran et fonctionne hors ligne.

### Sauvegardes

La partie est enregistrée automatiquement toutes les 10 secondes. Dans **Menu → Sauvegardes** : 3 emplacements, téléchargement de la sauvegarde dans un fichier, et un code à copier pour continuer la partie sur un autre appareil. **Ctrl+S** sauvegarde tout de suite.

Ou ouvre `index.html` dans un navigateur récent (Chrome, Edge, Firefox, Safari). Il n'y a rien à installer : le jeu tient en un seul fichier et charge Three.js depuis un CDN.

## Le jeu

- **Monde plat et infini** généré autour de la caméra, avec plaines, forêts, lacs, désert, toundra et plateaux rocheux.
- **Plus de 30 bâtiments**, rangés en 5 catégories :
  - Habitat : Maison, Maisons en rangée, Puits et fontaine, Taverne, Église
  - Nourriture : Ferme, Boulangerie, Moulin à vent, Boucherie, Élevage (avec des vaches, moutons et cochons qui se promènent), Port de pêche, Jardin et verger
  - Artisanat : Scierie, Carrière, Mine d'or, Forge, Marché (échanges de ressources), Entrepôt
  - Services : École, Dispensaire, Caserne de pompiers, Bibliothèque
  - Décor : Routes pavées, Place du village, Parc, Lampadaires, Bancs, Massifs de fleurs, Statues, Clôtures
- **5 styles de village** au choix (Européen classique, Méditerranée, Nordique, Orient, Fantastique), modifiables à tout moment.
- **100 niveaux par bâtiment** (dont 50 styles Légendaires), limités par le niveau de l'Hôtel de ville (50 niveaux), avec un style différent à chaque niveau, de la Hutte au style Céleste, en passant par les styles Normand, Cyclades, Norvège, Cathédrale, Pagode et Byzantin.
- **Économie** : or, bois, pierre et nourriture. Les habitants paient l'impôt, travaillent dans les bâtiments de production et ont besoin de nourriture et de bonheur.
- **Habitants avec une maison et un métier** : ils vont travailler le jour, sortent le soir (taverne, église, marché, place…) et rentrent dormir la nuit, en suivant les routes.
- **Réseau de routes** : un bâtiment relié à l'Hôtel de ville par une route produit 20 % de plus. Les routes et les clôtures se tracent en glissant la souris.
- **Tableau de bord** : population, emplois, bilan de nourriture et d'or par minute, détail du bonheur et conseils.
- **Déplacer les bâtiments** et **nom du village** modifiable.
- **Vie du village** : fumée des cheminées, lampadaires et fenêtres allumés la nuit, habitants plus rapides sur les routes.
- **Cycle jour-nuit**, habitants qui se promènent puis rentrent chez eux le soir.
- **Rotation des bâtiments** animée, avec une flèche qui indique la façade.
- Objectifs avec récompenses et sauvegarde automatique dans le navigateur.
- **Saisons et météo** : printemps, été, automne (récoltes +25 %) et hiver (champs à 60 %), avec pluie, orages, neige et arcs-en-ciel. La pluie arrose les champs (+20 %).
- **Événements** : fêtes au village, caravanes marchandes qui proposent des échanges, incendies à éteindre (ou éteints par la caserne), récoltes exceptionnelles et trésors.
- **Habitants nommés** : clique sur un habitant pour voir son nom, son métier, son logement et son humeur, et le suivre avec la caméra.
- **Production en chaîne** : moulin près des fermes, boulangerie près du moulin, boucherie près de l'élevage… jusqu'à +50 %.
- **Besoins des quartiers** : eau, commerces, loisirs, culte, école et santé près des maisons (+10 % d'habitants chacun et plus de bonheur).
- **5 merveilles** (3×3 cases) à débloquer l'une après l'autre (HDV 10, 20, 30, 40 et 50, toutes les améliorations du palier terminées) : Grand phare, Tour de l'horloge, Cathédrale, Colisée et Château royal.
- **Nouveaux bâtiments** : Manoir, Auberge, Rucher, Vignoble, Menuiserie, Tuilerie, Banque, Thermes, Théâtre et Université.
- **Territoire** à agrandir depuis l'Hôtel de ville, et **ressources rares** au loin : chênes millénaires, filons d'or et cristaux.
- **26 succès** récompensés, visibles dans le tableau de bord, avec le journal du village.
- **Pillards en option** (Menu → Options), avec tours d'archers et remparts.
- **Nourriture** : les habitants mangent (davantage dans les beaux logements), chaque naissance en coûte, plusieurs bâtiments en demandent pour leur construction, les banquets (Taverne, Place) donnent +15 % de bonheur, et un village bien nourri (réserves à plus de 50 %) produit +10 % et grandit plus vite.
- **Compte** (e-mail et mot de passe) pour retrouver sa partie sur tous ses appareils, et **liste des bâtiments** pour voir et lancer les améliorations.
- **Armée et campagne** : Caserne, Feu de camp et Armurerie ; 7 troupes (soldat, archère, géant, sapeur, cavalier, mage, dragon) ; 600 villages ennemis de plus en plus défendus à attaquer en temps réel pour gagner jusqu'à 3 étoiles.
- **Défenses** : tours d'archers, canons, mortiers, tours de mage, balistes et remparts contre les pillards.
- **Mode Aventure** : chaque merveille ouvre une région ; le héros part en expédition, gagne de l'expérience et rapporte des reliques qui renforcent le village.
- **Familles et générations** (enfants à l'école, adultes au travail, anciens à la retraite), **chevaux, oiseaux, poissons et chats**.
- **Routes et chemins** au style au choix (pavés, terre, gravier, dalles, briques, marbre), **ponts**, **canaux**, fontaines, arches, haies, parterres et statues dorées.
- **Copier un bâtiment** à son niveau, **score du village** et classement (avec les comptes).
- **Sons et musique** générés par le jeu (désactivables), **mode photo** et bouton **Annuler** (Ctrl+Z).

## Commandes

| Action | Souris / clavier | Tactile |
|---|---|---|
| Déplacer la caméra | glisser, ZQSD ou flèches | glisser un doigt |
| Tourner la caméra | clic droit + glisser, A / E | deux doigts |
| Zoomer | molette, + / − | pincer |
| Récolter, sélectionner | clic sur un bâtiment, un arbre ou un rocher | toucher |
| Tourner un bâtiment | R | bouton « Tourner » |
| Améliorer | U | bouton « Améliorer » |
| Tracer des routes | glisser avec la route sélectionnée | glisser |
| Annuler | Échap | bouton « Annuler » |

## Technique

- Un seul fichier `index.html` (HTML, CSS et JavaScript).
- Rendu 3D avec [Three.js](https://threejs.org/) r128.
- Textures et icônes générées par le code, sans aucune image externe.

## Mises à jour

À chaque nouvelle version, le numéro dans `version.json` augmente (en même temps que `GAME_VERSION` dans `index.html`). Les joueurs, y compris ceux qui ont installé le raccourci, voient alors un écran « Nouvelle version » et doivent mettre à jour pour continuer. Leur partie est conservée.

## Version 31
- Combat : Tour des sorts (Soin, Foudre, Rage), pièges (bombes, ressorts) chez l'ennemi et chez toi, 3 héros, boss de la semaine, rediffusions des 5 dernières attaques.
- Les pillards saccagent les bâtiments sur leur passage.
- Village : fêtes de Noël, Halloween et des moissons, métiers visibles, marché aux prix variables, crues et sécheresses.
- Confort : mini-carte, plans de quartier, graphiques dans le tableau de bord, notifications.
- Avec les comptes (Firebase) : attaques d'autres joueurs et clans.

## Version 32
- Les villages ennemis de l'aventure sont entourés d'un paysage (forêts, lac, chemins, collines, montagnes, campement) qui suit la saison de ton village : fleurs au printemps, citrouilles et feuilles qui tombent en automne, neige et bonhommes de neige en hiver.

## Version 33
- Les remparts posés côte à côte se relient automatiquement (angles, croisements en T ou en +), dans ton village comme chez l'ennemi.
- Les enceintes des villages ennemis sont maintenant fermées ; un rempart détruit sépare proprement ses voisins.

## Version 34
- Quand on s'éloigne du village, une flèche au bord de l'écran (et sur la mini-carte) montre sa direction et sa distance ; un clic ramène la caméra au village.

## Version 35
- Mini-carte : une flèche jaune avec la distance indique la direction du village quand on s'en éloigne ; la toucher ramène au village.
- Liste des bâtiments : nouvel onglet « Réparables » (bâtiments endommagés ou en feu), et les améliorations qui demandent un Hôtel de ville plus haut ne sont plus affichées.

## Version 36
- Bouton « Tout réparer » dans l'onglet Réparables : répare tous les bâtiments endommagés et éteint les incendies d'un coup.

## Version 37
- Les remparts se construisent aussi sur l'eau : fondations de pierre moussue avec arches, toujours reliés aux remparts voisins.

## Version 38
- Les décorations ne bloquent plus la construction : un bâtiment posé sur une case décorée les cache dessous ; elles réapparaissent quand il est déplacé ou démoli.
- Déplacer un rempart raccorde correctement ses voisins.

## Version 39
- Raids plus espacés : environ toutes les 8 à 11 minutes (au lieu de 5 à 7), premier raid après 6 minutes.

## Version 40
- Raids plus espacés : 13 à 18 minutes entre deux raids, 10 minutes avant le premier.

## Version 41
- Routes jointives : la bordure ne reste que sur les côtés sans route voisine.
- Habitants : caractère, goûts, rêve, souvenirs ; demandes (« ! ») à exaucer près de chez eux.
- Visiteurs : marchand ambulant, barde, espion. Quêtes du jour avec coffres.
- Collection d'objets rares et Musée ; Prestige après le Château royal (bonus permanents, style « Royaume du prestige »).
- Rivière, Écluse, Moulin à eau, Port marchand avec navire ; canaux et rivières raccordés.
- Ballon et Défense aérienne ; chefs de Morgrath tous les 50 villages avec scènes ; équipement des troupes selon le niveau.
- Photo de nuit et feux d'artifice, file d'attente d'améliorations, journal d'absence, sons d'ambiance selon l'endroit.

## Version 42
- Correction : le livret de quêtes restait ouvert une seconde puis affichait les succès du tableau de bord.

## Version 43
- Brouillard sur le monde et Guilde des explorateurs : les explorateurs dévoilent la carte et trouvent coffres, objets rares et bâtiments abandonnés à restaurer (tour de guet, vieux moulin, chapelle, manoir, temple).
- Expéditions en bateau depuis le Port marchand (3 destinations).
- Aventure : carte de la vallée de Morgrath par régions, défis du jour.
- Jardins : allées, pelouses et bassins à dessiner, bordures raccordées.
- Monument du maire à ton nom, qui évolue avec le score du village.
- Les troupes formées se reposent autour du Feu de camp.

## Version 44
- Raids : la force des pillards dépend du niveau de l'Hôtel de ville (plus du nombre de raids passés).
- Un raid ne peut voler plus de 25 % des ressources présentes au début du raid.
- L'armée formée et les héros sortent défendre le village ; ceux qui tombent sont blessés.
- Nouvel Hôpital (Armée) : soigne troupes et héros blessés depuis l'onglet Réparables (« Tout réparer » soigne aussi).
- Bouclier de 30 minutes après un raid perdu.

## Version 45
- Mode aménagement (menu) : le temps s'arrête, « Tout ranger » vide la carte, et chaque bâtiment, route et décoration se repose gratuitement depuis la réserve. Annuler remet tout comme avant ; Terminer replace automatiquement ce qui reste en réserve.

## Version 46
- Aménager le village : menu de 3 configurations (nouvelle, modifier, appliquer, supprimer). Une nouvelle configuration part de la carte vide avec tous les bâtiments dans la barre du bas.
- La caméra ne tourne plus toute seule pendant l'aménagement.

## Version 47
- Absence : le village continue de tourner jusqu'à 7 jours (améliorations en chaîne, file d'attente, formation, expéditions, production à moitié) ; journal récapitulatif au retour.

## Version 48
- Fluidité : brouillard en une seule couche, troupes du feu de camp allégées (sans ombres), ombres recalculées moins souvent, mini-carte mise en cache, recherche des explorateurs optimisée.
- Option « Mode performance » (activée automatiquement si le jeu reste trop lent).

## Versions 49 et 50
- Compte par e-mail et mot de passe (Menu → Compte) : la partie suit le joueur sur tous ses appareils ; en cas de parties différentes, le jeu demande laquelle garder.
- Classement, clans et villages des autres joueurs activés pour les joueurs connectés.
- `firestore.rules` : copie des règles de sécurité de la base Firebase, qui sont à publier dans la console Firebase.

## Version 51
- Comptes : un village tout neuf ne remplace plus un village avancé, l'enregistrement se fait dès la connexion, et le village remplacé reste dans les sauvegardes. Le prestige et la collection suivent aussi le compte.
