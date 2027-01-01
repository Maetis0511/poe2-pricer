# poe2-pricer

Prix total des items sélectionnés à l'écran dans Path of Exile 2, d'après poe.ninja.

## Installation

1. Télécharger [poe2-pricer-setup.exe](https://github.com/Maetis0511/poe2-pricer/releases/latest/download/poe2-pricer-setup.exe) et le lancer.
2. Windows peut afficher « Windows a protégé votre ordinateur » : le programme n'est pas signé
   (un certificat est payant). « Informations complémentaires », puis « Exécuter quand même ».
3. Une icône apparaît près de l'horloge, parfois derrière la flèche ^.

Pas besoin des droits administrateur. Les mises à jour s'installent seules, jamais pendant que le
jeu est au premier plan. Désinstallation : Paramètres de Windows, Applications, « poe2-pricer ».

## Utilisation

1. Lancer poe2-pricer (bureau ou menu Démarrer).
2. Dans le jeu (fenêtré sans bordure), appuyer sur **Ctrl + Maj + X**.
3. Tracer un rectangle sur les items. Échap ou clic droit pour fermer.

Clic sur l'icône près de l'horloge : raccourci, ligue, lancement avec Windows, mises à jour, quitter.

Cadre vert : item reconnu. Cadre orange : à vérifier, ou à choisir dans la liste
(Ancient Runes à icône identique). Équipement non unique, maps et cases vides ne sont pas pricés.

Uniques : reconnus à leur image, dans l'inventaire et les onglets normaux du coffre. Le prix est celui
de poe.ninja, sans tenir compte des stats ni de la corruption de ton exemplaire. Une flèche ▾ après le
nom : il existe une version Runeforged ou Runemastered, clic sur la ligne pour changer.

## Page des runes d'expédition

Quand la page « Runeshape Combinations » est ouverte, la valeur de chaque récompense s'affiche
à droite du livre, sans raccourci. Cadre doré : la plus chère. Orange avec « ? » : lecture à vérifier.
Se désactive par un clic sur l'icône près de l'horloge.

## Compteur de hiveblood

Barre affichée à côté de l'or quand l'inventaire est ouvert.

- Genesis Tree ouvert : le vrai total est lu, dépenses comprises.
- Fin de breach : le `+719 Hiveblood` au-dessus du personnage est ajouté, sans dépasser 100 000.
- Orange avec « ? » : un gain n'a pas pu être lu. Ouvrir le Genesis Tree recale le compteur.
- Saisie à la main : clic sur l'icône près de l'horloge, puis « Hiveblood ».

La barre ne s'affiche pas : mettre le jeu en « Fenêtré sans bordure » (Options, Graphismes).

Un seul total est gardé, quels que soient la ligue et le personnage.

## Limites

- Page des runes : jeu en anglais, et langue anglaise ou latine installée dans Windows (lecture de texte de Windows).
- Testé en 1920×1080 et 2560×1440. Les lectures incertaines sont en orange « à vérifier ».
- Onglets « quad » et quelques items non carrés (Starlit Ore, Head of the King) non gérés.
- Uniques portés par le personnage non gérés.
- L'outil lit l'écran seulement : aucune lecture mémoire, aucune touche ni clic envoyés au jeu.

## Crédits

Prix : poe.ninja. Projet de fan, sans lien avec Grinding Gear Games.
