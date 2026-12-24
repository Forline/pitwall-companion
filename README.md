# PitWall Companion

L'application Windows de [PitWall](https://pitwall-silk-eight.vercel.app) pour iRacing. Elle affiche tes HUD
au-dessus du jeu et enregistre tes tours et tes sessions sur ton compte PitWall.

**[Télécharger la dernière version](https://github.com/Forline/pitwall-companion/releases)** (Windows 64 bits)

![Tableau de bord de PitWall Companion](docs/tableau-de-bord.jpg)

## Les 8 HUD

| HUD | Ce qu'il montre |
|---|---|
| Classement | Positions par catégorie, iRating, safety rating, derniers et meilleurs tours, écarts |
| Relative | Voitures autour de toi, écarts, retardataires |
| Télémétrie | Vitesse, rapport, régime, gaz et frein, delta, secteurs |
| Carburant | Niveau, consommation par tour, litres à ajouter, arrêts estimés |
| Pneus | Températures, usure, pressions |
| Drapeau | Drapeau en cours et voiture de sécurité |
| Météo | Air, piste, humidité, vent, pluie |
| Radio d'équipe | Messages de ton équipage envoyés depuis le site |

Taille, opacité, couleur et informations affichées se règlent pour chaque HUD, avec un aperçu en direct.

![Réglages du HUD Carburant](docs/reglages.jpg)

## L'éditeur de layouts

Place tes HUD sur ton écran, enregistre plusieurs layouts et lance-les en un clic. Il gère les écrans
1080p, 1440p, ultralarges, 4K et triples.

![Éditeur de layouts](docs/editeur.jpg)

Les captures montrent la version 0.5.0 avec des données de démonstration.

## Installation

1. Télécharge `PitWall-Companion-Setup.exe` depuis la page
   [Releases](https://github.com/Forline/pitwall-companion/releases).
2. Lance-le. L'installeur n'est pas signé : si Windows SmartScreen s'affiche, clique sur
   « Informations complémentaires », puis « Exécuter quand même ».
3. Connecte-toi avec ton compte PitWall, ou crée-le dans l'application.
4. Dans iRacing, choisis l'affichage « fenêtré sans bordure » pour voir les HUD.

Sans iRacing, les HUD attendent une session et l'application montre les données de ton compte.

## Tes données

- Les tours, les sessions et les ratings iRacing sont enregistrés sur ton compte PitWall.
- Les résultats iRacing (`eventresult_….csv`) du dossier Téléchargements sont importés automatiquement. Ce réglage se
  change ou se coupe dans Paramètres, « Résultats iRacing ».
- Les données de course en direct servent à l'affichage et ne sont pas conservées.

## Versions et problèmes

- Les changements de chaque version sont dans le [journal des versions](CHANGELOG.md).
- Un bug ou une idée ? Ouvre une [issue](https://github.com/Forline/pitwall-companion/issues) en indiquant ta
  version, affichée en haut de la fenêtre.

Ce dépôt sert à distribuer l'application. Son code source n'est pas publié ici.

PitWall est un projet indépendant, sans lien avec iRacing.com Motorsport Simulations.
