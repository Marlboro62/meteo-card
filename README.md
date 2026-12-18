<p>
  ☕ <strong>Si cette carte vous est utile, vous pouvez soutenir le projet :</strong>
</p>

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>




# Carte Météo

[![Release](https://img.shields.io/github/v/release/Marlboro62/meteo-card)](https://github.com/Marlboro62/meteo-card/releases)
[![Marketplace Default](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Licence](https://img.shields.io/github/license/Marlboro62/meteo-card)](LICENSE)
[![Home Assistant 2024.4+](https://img.shields.io/badge/Home%20Assistant-2024.4%2B-41BDF5.svg)](https://www.home-assistant.io/)

[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/meteo-card/release.yml?branch=main&label=CI)](https://github.com/Marlboro62/meteo-card/actions/workflows/release.yml)
[![Activité des commits](https://img.shields.io/github/commit-activity/y/Marlboro62/meteo-card)](https://github.com/Marlboro62/meteo-card/commits/main)
[![Forum HACF](https://img.shields.io/badge/forum-HACF-green.svg)](https://forum.hacf.fr/t/84944)

<img src="images/icon.png" alt="Icône Carte Météo" width="128" align="right">

Cartes Lovelace pour Home Assistant, **en français**, toutes dans un seul fichier :

| Carte | Type | Ce qu'elle affiche |
| --- | --- | --- |
| **Météo** | `custom:meteo-card` | La météo du jour, une ou plusieurs villes en onglets : conditions, ressenti, vent, humidité, pression, détails et **vigilance Météo-France**, **prévisions par heure et par jour**, saison, lune et zodiaque |
| **Vent et ciel** | `custom:meteo-ciel-card` | **Baromètre**, **boussole du vent**, températures de vos capteurs, **pluie du jour**, **indice UV** et carte **Windy** |
| **Soleil et lune** | `custom:meteo-astro-card` | **Course du soleil** (boussole, aube, lever, midi, coucher, crépuscule, durée du jour), **lune** (lever, coucher, éclairement, fenêtre des phases), cycles, **étoiles filantes**, **activité solaire et aurores** (indice Kp, éruptions) et **pollens** |
| **Air, pollens et eau** | `custom:meteo-air-card` | **Qualité de l'air** et polluants (Atmo France), **pollens** avec niveau et concentration, **vigilance sécheresse** (VigiEau) |
| **Bolides** | `custom:meteo-bolides-card` | **Carte du monde interactive** des bolides (grosses météorites) détectés par la NASA : zoom, bulle au clic, filtres par période et énergie, le plus récent, le plus proche et le plus puissant |
| **EcoWatt** | `custom:meteo-ecowatt-card` | **Risque de coupures d'électricité** : signal EcoWatt de RTE aujourd'hui, demain et après-demain, **heure par heure** (cases cliquables), avec la France à la couleur du jour choisi (MyElectricalData, app Linky TIC ou RTE EcoWatt) |
| **Canada** | `custom:meteo-canada-card` | **Environnement Canada** : **alertes** (avertissements, veilles, avis, bulletins) avec leur couleur et leur heure de fin, **refroidissement éolien** et **humidex** avec le risque, **cote air santé (CAS)**, **indice UV**, détails et prévision du jour |
| **Crues et rivières** | `custom:meteo-crues-card` | **Hauteur et débit des rivières** proches avec leur **tendance sur 24 h** (courbe, hausse ou baisse), **vigilance crues** du département et **carte interactive** des stations (sans intégration grâce à Hub'Eau, ou avec les intégrations Vigicrues ou Hub'Eau) |
| **Feux de forêt** | `custom:meteo-feux-card` | **Feux détectés par satellite** autour de chez vous (NASA FIRMS) : boussole et **carte interactive**, distance et direction, intensité, ville la plus proche, **fumée vers vous ou non**, prochain passage d'un satellite |
| **Montagne** | `custom:meteo-montagne-card` | **Stations de ski et sommets** en onglets : température **au pied et au sommet**, **isotherme 0 °C**, **neige fraîche** (24 h passées, 72 h à venir), **neige au sol**, prévisions, et **risque d'avalanche** du bulletin Météo-France (avec [ha-serac](https://github.com/atacamalabs/ha-serac)) |
| **Marine** | `custom:meteo-marine-card` | **Zones en mer** en onglets : vent en **nœuds et force Beaufort**, rafales, **mer du vent et houle**, visibilité, **pression et tendance**, courant, prévisions heure par heure et **avis dès force 7** |
| **Plage** | `custom:meteo-plage-card` | **Plages** en onglets : température de l'air et **de l'eau**, **indice UV**, vent, **vagues et houle**, **marée** (courbe, pleines et basses mers), prévisions des prochains jours |
| **Séismes** | `custom:meteo-seismes-card` | **Séismes autour de chez vous** sur une boussole (direction, distance, magnitude), en liste et sur une **carte interactive**, et les plus forts **dans le monde** (EMSC et USGS, sans intégration) |
| **Éclairs** | `custom:meteo-eclairs-card` | **Direction et distance** du dernier éclair sur une boussole, **compteur** d'éclairs et total du mois (Blitzortung) |

Elles fonctionnent avec **toute entité météo** (Météo-France, Met.no, OpenWeatherMap…) et trouvent leurs entités toutes seules. Le soleil et la lune sont **calculés d'après les coordonnées de Home Assistant** : aucun capteur ni image à fournir. Les **icônes météo animées** sont celles de la carte Météo-France de HACF (amCharts).

*Basées sur les idées et la vue météo partagées par [@WarC0zes](https://forum.hacf.fr/u/warc0zes/summary) sur le forum HACF : merci à lui !*

Elles ont le même style que la [Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new) et les [Cartes Linky Énergie](https://github.com/Marlboro62/linky-energie-cards), mais elles sont **indépendantes**.

🎮 **[Essayer la démo en ligne](https://marlboro62.github.io/meteo-card/docs/demo.html)** : les vraies cartes avec des données simulées, sans installer Home Assistant.

| Météo, deux villes en onglets | Vent et ciel | Soleil et lune |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-sombre.png" alt="Météo" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-ciel.png" alt="Vent et ciel" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-astro.png" alt="Soleil et lune" width="300"> |

| Air, pollens et eau | Éclairs | Phases de la lune (clic sur la lune) |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-air.png" alt="Air, pollens et eau" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-eclairs.png" alt="Éclairs" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-phases.png" alt="Phases de la lune" width="300"> |

| Version claire | Téléphone |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-clair.png" alt="Clair" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-telephone.png" alt="Téléphone" width="300"> |

| Soleil et lune avec les photos de la lune | Phases de la lune avec les photos de la lune et de la Terre |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-astro-photos.png" alt="Soleil et lune avec photos" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-phases-photos.png" alt="Phases avec photos" width="300"> |

| Mode WarC0zes (`layout: warc0zes`, `halo: true`) | Bolides (carte interactive) | Séismes |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-warc0zes.png" alt="Mode WarC0zes" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-bolides.png" alt="Bolides" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-seismes.png" alt="Séismes" width="300"> |

| Crues et rivières (démo, crue fictive) | Crues et rivières, mesures réelles (noms et lieux remplacés, carte floutée) | EcoWatt (démo, journée tendue fictive) |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-crues.png" alt="Crues et rivières" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-crues-reelle.png" alt="Crues et rivières, mesures réelles" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-ecowatt.png" alt="EcoWatt" width="300"> |

| Feux de forêt | Carte interactive des feux (fond flouté) | Carte interactive des séismes |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-feux.png" alt="Feux de forêt" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-feux-carte.png" alt="Carte interactive des feux" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/meteo-card/main/images/meteo-seismes-carte.png" alt="Carte interactive des séismes" width="300"> |

*Aperçus avec des villes et des données fictives, sauf la carte interactive des feux et les mesures réelles des rivières : captures réelles, noms remplacés et fond de carte flouté pour qu'aucun lieu ne soit lisible.*

## Remplacer une vue météo « à rallonge »

Une vue météo classique empile une quinzaine de cartes du Marketplace : stack-in-card, tabbed-card, card-mod, meteofrance-weather-card, compass-card, tempometer-gauge-card, rain-gauge-card, uv-index-card, sun-card, button-card, bar-card, auto-entities, popup-card…

Ces cartes font la même chose avec **une seule ressource**, sans CSS à maintenir ni image de phases de lune à positionner à la main. La vue complète est prête dans [`exemples/vue-meteo.yaml`](https://github.com/Marlboro62/meteo-card/blob/main/exemples/vue-meteo.yaml).

## Nouveautés de la 3.21.1

- **Pluie dans l'heure** : avec plusieurs villes en onglets, chaque onglet prend le capteur de sa ville (`rain_hour`, ou `none` pour masquer la barre). Merci à @davidclaverie pour le signalement.
- **Lever et coucher du soleil** de chaque ville Météo-France, sans avoir à indiquer de coordonnées. Merci à @jfvole-gif pour le signalement et les tests.

## Nouveautés de la 3.21.0

- **Lever et coucher du soleil par ville** : dans `entities`, chaque ville peut avoir sa **zone** de Home Assistant (`zone: zone.dubai`), ou sa `latitude`, sa `longitude` et son `elevation` (altitude, facultative). La case Soleil, les heures de lever et de coucher, les icônes de nuit des prévisions et la carte **Soleil et lune** ouverte au clic sont alors calculées pour la ville de l'onglet. Sans coordonnées, la carte prend celles de l'entité météo quand elle en porte ; une ville **Météo-France** trouve seule les siennes (nom de la ville cherché dans le géocodage gratuit d'Open-Meteo, dans le département de la vigilance quand il est connu) ; pour les autres intégrations, position de Home Assistant. Merci à @jco49620 pour l'idée et à @jfvole-gif pour le signalement.

## Nouveautés de la 3.19.0

- **Carte interactive repliable** sur les cartes Crues et rivières, Séismes, Feux de forêt et Bolides : le bouton « Carte » sous la liste la cache ou la montre, et chaque carte s'en souvient. Masquée, la carte n'est pas chargée. Option `map_hidden: true` pour la masquer au premier affichage.

## Nouveautés de la 3.18.0

- **Carte Canada : horloge numérique** dans l'en-tête, à droite du titre (heures, minutes, secondes et date), à l'heure du Canada. Le fuseau se choisit avec `timezone` (Est par défaut) et l'horloge se masque avec `show_clock: false`.
- **Carte Canada : tout à l'heure du Canada** : l'heure d'observation, les prévisions par heure et par jour et les dates des alertes suivent le même fuseau que l'horloge, et non plus l'heure du navigateur.
- **Carte Canada : maximum et minimum du jour** en couleur, l'un sous l'autre, comme la carte Météo.

## Nouveautés de la 3.15.0

- **Nouvelle carte Canada** (`custom:meteo-canada-card`) pour l'intégration **Environnement Canada** : alertes météo, refroidissement éolien l'hiver et humidex l'été avec le niveau de risque, cote air santé, indice UV, détails et prévision du jour. Voir [Carte Canada](#carte-canada).
- **Sécurité** : MapLibre GL, qui dessine les fonds de carte des cartes Séismes, Feux de forêt, Crues et Bolides, passe en version 6.15.0. Cette version corrige une faille critique (GHSA-jrc7-96c5-q579).

## Nouveautés de la 3.14.0

- **Soleil et lune en un clic** : dans la carte Météo, un clic sur la tuile **Soleil** ou **Lever · coucher** ouvre la carte **Soleil et lune** dans une fenêtre, et un clic sur la tuile **Lune** ouvre la fenêtre des **phases de la lune**. Merci à MichelJ pour l'idée et à @JourMic pour les tests.
- **Changement de comportement** : ces tuiles ouvraient jusqu'ici la fiche de Home Assistant (« plus d'infos »). Pour la retrouver : `sky_tap: more-info`, aussi dans l'éditeur visuel.
- **Option `astro`** : les réglages de la carte Soleil et lune ouverte au clic (par exemple `show_pollens: false`).

## Nouveautés de la 3.13.3

- **Prochain lever et prochain coucher du soleil**, comme `sun.sun` : une fois le lever passé, la carte affiche celui du lendemain, avec « demain » dans le libellé. Les heures calculées (sans `sun.sun`) sont celles de Home Assistant à la seconde près, réfraction et altitude comprises. Merci à @JourMic pour les tests.

## Nouveautés de la 3.13.2

- **Images des entités** : quand un capteur soleil, saison, lune ou zodiaque a une image (`entity_picture`, PNG, JPG ou SVG animé), elle remplace l'icône de sa case. Option `entity_pictures: false` pour garder les icônes. Merci à @WarC0zes pour l'idée.
- **Option `sun`** : le capteur de la case Soleil, pour son image et son « plus d'infos » (`sun.sun` par défaut).
- **Cases Lune et Saison cliquables** avec un capteur personnalisé, même quand son état est en français (« Gibbeuse décroissante », « Automne »…).
- **Lever et coucher du soleil** identiques à ceux de `sun.sun` : la carte reprend ses heures du jour, sinon les calcule comme Home Assistant, altitude comprise. Jusqu'ici, l'écart pouvait atteindre 3 minutes.

## Nouveautés de la 3.13.1

- Les icônes météo animées (amCharts) sont livrées avec la carte dans `dist/icons` : plus aucun fichier chargé depuis un CDN, et elles s'affichent même sans accès à Internet.

## Nouveautés de la 3.13.0

**Nouvelle carte**

- **Carte Marine** (`custom:meteo-marine-card`) : zones en mer en onglets, vent en nœuds avec la force Beaufort et les rafales, mer du vent et houle, visibilité, pression avec sa tendance sur 3 h, courant, prévisions toutes les 3 heures et avis quand la force 7 est prévue dans les 24 h. Open-Meteo (prévisions et API marine), sans clé ni intégration. Voir [Carte Marine](#carte-marine).

**Corrections**

- Onglets à la ligne quand ils ne tiennent pas sur une rangée : toutes les villes, stations, plages et zones restent visibles (avant, les derniers étaient cachés hors de la carte). Concerne toutes les cartes à onglets.

## Nouveautés de la 3.12.0

**Nouvelle carte**

- **Carte Plage** (`custom:meteo-plage-card`) : plages en onglets, température de l'air et de l'eau, indice UV, vent, vagues et houle avec l'état de la mer, marée (courbe sur 24 h, pleines et basses mers, indicatives), prévisions des prochains jours. Open-Meteo (prévisions et API marine), sans clé ni intégration. Voir [Carte Plage](#carte-plage).

**Corrections**

- Libellé et couleur de l'indice UV d'après la valeur affichée (un 2,9 affiché « 3 » est « Modéré »).
- Pleines et basses mers lisibles sur une ligne, heure et jour compris.

## Nouveautés de la 3.11.0

**Nouvelle carte**

- **Carte Montagne** (`custom:meteo-montagne-card`) : stations de ski et sommets en onglets, température au pied et au sommet, isotherme 0 °C, neige tombée sur 24 h et attendue sur 72 h, neige au sol, prévisions par jour au sommet. Prévisions Open-Meteo (modèles Météo-France AROME et ARPEGE, ECMWF), sans clé ni intégration. Risque d'avalanche du bulletin Météo-France en option, avec l'intégration ha-serac. Voir [Carte Montagne](#carte-montagne).

**Corrections**

- Si Open-Meteo est indisponible, la carte réessaie au bout de 2 minutes, garde les dernières prévisions et affiche la raison.
- « Nuit claire » et la lune la nuit, au lieu de « ensoleillé ».

## Nouveautés de la 3.10.0

**Améliorations**

- Les cartes interactives (Séismes, Feux de forêt, Crues et rivières, Bolides) n'utilisent plus de CDN : Leaflet, MapLibre GL et leurs styles sont livrés avec la carte (`dist/meteo-card-maps.js`). Ce fichier n'est chargé qu'à l'affichage d'une carte : les tableaux de bord sans carte interactive ne le téléchargent pas.
- Installation par la recherche de HACS (dépôt personnalisé en repli). L'option `leaflet_path` disparaît, elle ne sert plus.

**Corrections**

- Sécurité : les couleurs, icônes et textes venus des capteurs ou de la configuration sont filtrés ou échappés avant d'être affichés. Une valeur avec des guillemets ou du code ne peut plus s'exécuter dans le tableau de bord.
- Les liens vers les fiches de séismes n'acceptent que des adresses `http(s)`.
- Le cadre des cartes interactives garde sa taille quand Home Assistant construit la carte avant de l'afficher (carte vide en 3.10.0-beta.1).

## Installation

### Avec le Marketplace (recommandé)

1. Dans le **Marketplace** de Home Assistant (HACS avant la 2026.11), cherchez **Carte Météo** et installez-la.
2. Rechargez la page (Ctrl+F5).

Les cartes apparaissent ensuite dans la liste des cartes, chacune avec son éditeur visuel.

Si la carte n'apparaît pas encore dans la recherche du Marketplace, ajoutez le dépôt à la main : menu **⋮** → **Dépôts personnalisés**, adresse `https://github.com/Marlboro62/meteo-card`, type **Tableau de bord** (Dashboard), puis cherchez **Carte Météo**.

### Manuellement

1. Téléchargez les fichiers du dossier [`dist`](https://github.com/Marlboro62/meteo-card/tree/main/dist) : `meteo-card.js`, `meteo-card-maps.js` et `meteo-card-maps-worker.js` (les bibliothèques des cartes interactives), avec le dossier `icons`. Copiez-les ensemble dans `/config/www/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter une ressource** :
   - URL : `/local/meteo-card.js`
   - Type : **Module JavaScript**
3. Rechargez la page (Ctrl+F5).

Les cartes interactives (Séismes, Feux de forêt, Crues et rivières, Bolides) utilisent [Leaflet](https://leafletjs.com/) et [MapLibre GL JS](https://maplibre.org/), livrés avec la carte dans `meteo-card-maps.js` : aucun script n'est chargé depuis un CDN, et ce fichier n'est chargé qu'à l'affichage d'une carte. Les icônes météo animées sont livrées aussi (`dist/icons`). Seuls les fonds de carte (OpenStreetMap, OpenFreeMap) viennent d'Internet.

## Photos de la lune et de la Terre (facultatif)

Par défaut, la lune et la Terre sont dessinées par la carte. Pour afficher de vraies photos, comme sur les aperçus ci-dessus :

1. Téléchargez les deux images (clic droit → Enregistrer sous) :
   - [`lune.svg`](https://raw.githubusercontent.com/Marlboro62/meteo-card/main/photos/lune.svg) : pleine lune, assombrie par la carte selon la phase du jour ;
   - [`terre.svg`](https://raw.githubusercontent.com/Marlboro62/meteo-card/main/photos/terre.svg) : la Terre, au centre de la fenêtre des phases.
2. Copiez-les dans `/config/www/images/` (par exemple avec l'add-on **File editor** ou **Samba**).
3. Dans l'éditeur des cartes, renseignez :

```yaml
type: custom:meteo-astro-card
moon_image: /local/images/lune.svg
earth_image: /local/images/terre.svg
```

L'option `moon_image` fonctionne aussi dans la carte Météo et la carte Canada (tuile Lune), et `earth_image` dans leur fenêtre des phases. Vous pouvez utiliser vos propres photos (PNG, JPG ou SVG) : une pleine lune et une Terre bien centrées, sur fond transparent ou noir. Les photos peuvent aussi être déposées dans **Mon média** (`/media/local/lune.svg`) : la carte demande alors à Home Assistant une adresse signée, et n'essaie de charger l'image qu'une fois son adresse complète. Les crédits des photos fournies sont dans la section [Licence](#licence).

## Intégrations Home Assistant à installer

Les cartes affichent les données d'intégrations Home Assistant : installez celles des cartes que vous utilisez. Chaque partie sans capteur est simplement masquée.

| Intégration | Où la trouver | Pour quelle carte | Ce qu'elle fournit |
| --- | --- | --- | --- |
| **Météo-France** | Intégration officielle : **Paramètres › Appareils et services › Ajouter une intégration** | Météo, Vent et ciel | Prévisions, vigilance du département, pluie dans l'heure, nuages, UV (toute autre entité `weather` fonctionne aussi, sans vigilance ni pluie dans l'heure) |
| **Environnement Canada** | Intégration officielle : **Paramètres › Appareils et services › Ajouter une intégration** | Météo | Météo et **alertes** du lieu (avertissements, veilles, avis, bulletins) |
| **Atmo France** | Marketplace : [sebcaps/atmofrance](https://github.com/sebcaps/atmofrance) | Air, pollens et eau ; Soleil et lune (pollens) | Qualité de l'air (indice Atmo et polluants) et **pollens par plante** (remplace l'intégration Pollens, archivée) ; demande un compte gratuit, à créer sur [admindata.atmo-france.org/inscription-api](https://admindata.atmo-france.org/inscription-api) |
| **VigiEau** | Marketplace : [kamaradclimber/vigieau](https://github.com/kamaradclimber/vigieau) | Air, pollens et eau | Vigilance sécheresse par type d'eau et usages autorisés ou interdits |
| **Blitzortung.org Lightning Detector** | Marketplace : [mrk-its/homeassistant-blitzortung](https://github.com/mrk-its/homeassistant-blitzortung) | Éclairs | Compteur, distance et direction des éclairs autour de chez vous |
| **Pollens** ou **Pollen Information** | Marketplace : [chris60600/pollens-home-assistant](https://github.com/chris60600/pollens-home-assistant) (**archivée** : le RNSA ne fournit plus ses données), ou Pollen Information | Soleil et lune | Risque d'allergie et niveau par plante. Pour les pollens en France, préférez **Atmo France**, lue aussi par la carte Soleil et lune |
| **REST** (intégration officielle, en YAML) | Fichier `packages/…yaml`, voir la carte Bolides | Bolides | Liste des bolides de l'API Fireball de la NASA, publique et sans clé |
| **NOAA Space Weather** (facultatif) | Marketplace : [tcarwash/home-assistant_noaa-space-weather](https://github.com/tcarwash/home-assistant_noaa-space-weather) | Soleil et lune | Indice Kp, flux solaire, taches solaires, probabilité d'éruption (sans elle, la carte lit directement les données publiques de la NOAA) |
| **Aurora** (facultatif) | Intégration officielle : **Paramètres › Appareils et services › Ajouter une intégration** | Soleil et lune | Probabilité d'aurore à votre position (modèle OVATION de la NOAA) |
| **RTE EcoWatt** ou **MyElectricalData** (export Home Assistant) | Marketplace : [kamaradclimber/rte-ecowatt](https://github.com/kamaradclimber/rte-ecowatt), niveau par jour (compte RTE gratuit) ; ou client MyElectricalData : capteurs `ecowatt_j0` à `ecowatt_j2`, heure par heure | EcoWatt | Signal EcoWatt de RTE pour aujourd'hui, demain et après-demain |
| **Vigicrues** (facultatif) | Marketplace : [julcollas/hass-vigicrues](https://github.com/julcollas/hass-vigicrues) | Crues et rivières | Hauteur et débit des stations que vous choisissez (sans elle, la carte lit directement Hub'Eau, le service public des données sur l'eau) |
| **Hub'Eau** (facultatif) | Marketplace : [benlepa0/hubeau-ha](https://github.com/benlepa0/hubeau-ha) | Crues et rivières | Hauteur et débit des stations que vous choisissez, y compris celles absentes de Vigicrues, avec leur historique dans Home Assistant |
| **NASA FIRMS Wildfire Monitor** | Marketplace : [bangboomben/ha-nasa-firms](https://github.com/bangboomben/ha-nasa-firms), avec une clé gratuite de la NASA ([MAP_KEY](https://firms.modaps.eosdis.nasa.gov/api/map_key/)) | Feux de forêt | Feux détectés par les satellites VIIRS et MODIS dans le rayon choisi, avec leur intensité, la ville la plus proche, le vent et la direction de la fumée |
| **USGS Earthquake Hazards Program** ou **GDACS** (facultatif) | Intégrations officielles | Séismes | Séismes autour de chez vous (sans elles, la carte lit directement les flux publics de l'EMSC et de l'USGS) |
| **Compteur de services publics** (`utility_meter`) | Intégration officielle : **Paramètres › Appareils et services › Entrées** | Éclairs (facultatif) | Total des éclairs du mois, à partir du compteur Blitzortung |

Le soleil, la lune, les étoiles filantes et la carte **Windy** n'ont besoin d'aucune intégration : ils utilisent les coordonnées de Home Assistant. L'activité solaire et les séismes non plus : sans intégration, le navigateur lit les données publiques de la NOAA, de l'EMSC et de l'USGS.

## Carte Météo

```yaml
type: custom:meteo-card
```

- **Icônes météo** animées ou statiques (jeu amCharts de la carte Météo-France), avec les variantes de nuit d'après l'heure de chaque prévision.
- **En-tête** : icône du temps, ville, conditions en français et une **pastille de vigilance** (vert, jaune, orange, rouge).
- **Maintenant** : température en grand, minimale et maximale du jour.
- **Ressenti, vent, humidité, pression** : le vent avec sa direction (N, NE, E…), une flèche et les rafales. Sans ressenti fourni, la carte le calcule.
- **Détails Météo-France** : nuages, risque de pluie, de gel, de neige, indice UV et heure de la prochaine pluie, lus dans les capteurs Météo-France de la ville.
- **Pluie dans l'heure** (Météo-France) : une barre par tranche de 5 à 10 minutes, « Pas de pluie dans l'heure » ou « Pluie faible à 17:30 ». Une tranche sans valeur (« Pas de valeur ») est hachurée en gris.
- **Vigilance Météo-France** : chaque phénomène actif avec son icône et sa couleur.
- **Alertes Environnement Canada** (Canada) : une ligne par alerte en cours, avec son type (avertissement, veille, avis, bulletin), son titre et son heure de fin, et une pastille « Alertes » dans l'en-tête. Voir [Alertes Environnement Canada](#alertes-environnement-canada).
- **Prévisions** par heure, par jour ou jour et nuit, **l'une sous l'autre** si vous le souhaitez, avec les **mêmes lignes pour les heures et les jours** : température, minimale, pluie en mm (0 mm compris), risque de pluie, humidité, vent, **rafales en rouge** et direction. Seules les lignes que votre intégration fournit sont affichées.
- **Soleil, saison, lune, zodiaque** : soleil au-dessus ou sous l'horizon, heures de lever et de coucher, saison, phase de lune et signe.
- **Plusieurs villes** : des onglets en haut de la carte ; la carte retient l'onglet choisi. Avec ses coordonnées, chaque ville a ses propres heures de lever et de coucher du soleil.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `entity` | Entité météo (`weather.…`) | Météo-France, sinon la première trouvée |
| `entities` | Plusieurs villes en onglets : `weather.…`, ou `{ entity, name, alert, ec_alerts, rain_rate, rain_hour, zone, latitude, longitude, elevation }`. `zone` (une zone de Home Assistant), ou `latitude` et `longitude` : lieu du soleil de la ville (lever, coucher, Soleil et lune) ; `elevation` : son altitude en mètres, facultative | — |
| `title` | Titre (une seule ville) | `Météo` |
| `icon` | Icône à côté du titre | `mdi:weather-partly-cloudy` |
| `alert` | Capteur de vigilance Météo-France (`sensor.…_weather_alert`) | détecté |
| `ec_alerts` | Capteurs d'alertes Environnement Canada (liste), aussi par ville dans `entities` ; `"-"` pour ne pas les afficher | détectés |
| `ec_entry` | Identifiant de l'entrée Environnement Canada, si la carte ne le retrouve pas seule | détecté |
| `forecasts` | Liste parmi `hourly`, `daily`, `twice_daily`, affichées l'une sous l'autre | `[daily]` |
| `now_tap` | Clic sur la grande icône et la température : `more-info` ouvre la fenêtre météo de Home Assistant, `forecast` ouvre une **fenêtre des prévisions** propre à la carte (mêmes réglages d'affichage, rien à installer). Pratique avec `show_forecast: false` pour gagner de la place | `more-info` |
| `popup_forecasts` | Prévisions de cette fenêtre, parmi `hourly`, `daily`, `twice_daily` | celles de `forecasts` |
| `hours` | Nombre d'heures des prévisions par heure | `8` |
| `days` | Nombre de jours | `5` |
| `forecast_details` | `full` (toutes les lignes, alignées) ou `compact` (seulement les valeurs utiles) | `full` |
| `hourly_wind`, `hourly_gust`, `hourly_precipitation`, `hourly_humidity`, `hourly_direction` | Prévisions par heure : afficher le vent, les rafales, les précipitations (mm et risque de pluie), l'humidité, la girouette (direction du vent) | `true` |
| `daily_wind`, `daily_gust`, `daily_precipitation`, `daily_humidity`, `daily_direction` | Les mêmes lignes pour les prévisions par jour (et jour et nuit) | `true`, sauf `daily_humidity` : `false` |
| `layout` | Présentation : `classic` (classique) ou `warc0zes` (mode WarC0zes : en-tête sur une ligne avec la température, textes plus grands, mêmes couleurs que le thème choisi) | `classic` |
| `halo` | Halo coloré, avec les deux présentations : bordures et reflets bleus, ou de la couleur principale du thème avec `theme: ha` | `false` |
| `icons` | `animated`, `static` (amCharts), `drawn`, `drawn_static` (dessinées par la carte) ou `mdi` | `animated` |
| `icons_path` | Autre dossier d'icônes amCharts (ex. `/local/meteo-icons/`) | icônes livrées avec la carte |
| `moon_image` | Photo d'une **pleine lune** (PNG, JPG ou SVG, ex. `/local/images/lune.png`) : la carte l'assombrit selon la phase du jour, à la place de la lune dessinée (voir [Licence](#licence) pour la photo utilisée en exemple) | — |
| `season`, `moon`, `zodiac` | Capteurs de saison, phase de lune, zodiaque (états en anglais ou en français). Un clic ouvre leur « plus d'infos » | détectés, sinon calculés |
| `sun` | Capteur de la case Soleil, pour son image et son « plus d'infos » (le lever et le coucher restent calculés) | `sun.sun` |
| `sky_tap` | Clic sur les cases Soleil, Lever · coucher et Lune : `popup` ouvre la carte **Soleil et lune** (soleil) ou la fenêtre des **phases de la lune** (lune), `more-info` ouvre la fiche de l'entité | `popup` |
| `astro` | Réglages de la carte Soleil et lune ouverte au clic (mêmes options que `custom:meteo-astro-card`, ex. `show_pollens: false`) | thème, lune, saison et images de la carte Météo |
| `entity_pictures` | Afficher l'image des capteurs soleil, saison, lune et zodiaque (attribut `entity_picture`, PNG, JPG ou SVG animé) à la place des icônes. `moon_image` reste prioritaire pour la lune | `true` |
| `rain_hour` | Capteur Météo-France de la **pluie dans l'heure** (`sensor.<ville>_next_rain`), trouvé seul pour chaque ville (même appareil ou même nom que l'entité météo). Une ville sans ce capteur (ville étrangère, autre intégration) n'affiche pas la barre. Aussi par ville dans `entities` (`rain_entity` est accepté), `none` pour ne pas l'afficher | détecté |
| `rain_rate` | Capteur d'**intensité de pluie** d'une station météo (mm/h) : ajoute « Intensité 1,2 mm/h » aux détails. Pour une autre ville, mettez `rain_rate` dans sa ligne de `entities` | — |
| `show_stats`, `show_details`, `show_rain_hour`, `show_alert`, `show_forecast`, `show_sky` | Afficher chaque partie | `true` |
| `show_alert_badge` | Afficher la **pastille de vigilance** dans l'en-tête. `false` la masque et garde le bloc de vigilance détaillé plus bas (`show_alert: false` masque les deux) | `true` |
| `stats_entities` | Un clic sur les tuiles **Vent**, **Humidité** et **Pression** ouvre leur capteur (historique dans Home Assistant), trouvé sur le même appareil que l'entité météo. Avec Météo-France, ces capteurs existent mais peuvent être désactivés : activez-les dans l'appareil de la ville | `false` |
| `feels_like_entity` | Capteur de **ressenti** à afficher à la place du ressenti calculé (par exemple un indice de l'intégration [Thermal Comfort](https://github.com/dolezsa/thermal_comfort)) ; un clic sur la tuile ouvre ce capteur | — |
| `theme` | `v2` (bleu nuit MyElectricalData), `auto` (clair ou sombre selon HA), `ha` (thème Home Assistant : icônes, sélections, boussoles et flèches du vent prennent la `primary-color` du thème ; la pluie et le froid restent bleus) | `v2` |
| `text_size` | Taille du texte et de toute la carte, en % (80 à 160) | `100` |

Trois villes, chacune avec ses heures de lever et de coucher du soleil :

```yaml
type: custom:meteo-card
entities:
  - entity: weather.ville_a
    name: Ville A
  - entity: weather.ville_b
    name: Ville B
    latitude: 43.6646
    longitude: 7.1481
  - entity: weather.ville_c
    name: Ville C
    latitude: 44.8297
    longitude: 4.5822
    elevation: 420
  - entity: weather.ville_d
    name: Ville D
    zone: zone.ville_d
```

La première ville sans coordonnées prend celles de Home Assistant. La quatrième prend celles de sa zone, créée dans Paramètres › Zones.

### Alertes Environnement Canada

L'intégration **Environnement Canada** crée 5 capteurs par lieu (par exemple, en français, `sensor.ville_alertes`, `_veilles`, `_avis`, `_bulletins` et `_terminaisons`). Leur état est le nombre d'alertes en cours, leurs attributs le titre et l'heure de chacune.

- **Détection** : la carte prend les capteurs du même lieu que l'entité météo de la ville. Pour la première ville, s'il n'y a pas de vigilance Météo-France, elle prend ceux du premier lieu trouvé. Vous pouvez aussi les indiquer avec `ec_alerts`.
- **Couleur** : quand une alerte apparaît, la carte appelle une fois l'action `environment_canada.get_alerts` pour connaître sa **couleur réelle** (jaune, orange, rouge) et son **heure de fin**. Si l'action n'est pas disponible, la couleur vient du type : avertissement en orange, veille et avis en jaune, bulletin en bleu (information).
- Les **terminaisons** (alertes levées) ne sont pas affichées. Sans alerte, la carte indique « Aucune alerte en cours ».

```yaml
type: custom:meteo-card
entity: weather.ville                 # entité de l'intégration Environnement Canada
ec_alerts:                            # facultatif : détectés
  - sensor.ville_alertes
  - sensor.ville_veilles
  - sensor.ville_avis
  - sensor.ville_bulletins
```

> L'ancienne option `forecast_type` (une seule prévision) reste acceptée. Avec plusieurs villes, la vigilance détectée va à la première ; indiquez `alert` pour les autres.
>
> Les icônes amCharts ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) sont livrées avec la carte, dans `dist/icons` : rien n'est chargé depuis un CDN et elles s'affichent hors ligne. `icons_path` permet d'utiliser un autre jeu d'icônes portant les mêmes noms.

## Carte Vent et ciel

```yaml
type: custom:meteo-ciel-card
temperatures:
  - name: Salon
    entity: sensor.salon_temperature
    humidity: sensor.salon_humidity
windy: true
```

- **Baromètre** de 960 à 1060 hPa avec ses zones : tempête, pluie, variable, beau temps, très sec.
- **Boussole du vent** : flèche tournée vers le centre (le vent vient de là), vitesse, direction et rafales ; une image peut remplir le cadran (par exemple une vue du dessus de votre maison).
- **Températures** : autant de capteurs que vous voulez (intérieur, extérieur, avant, arrière…), avec leur humidité et une flèche de tendance.
- **Pluie du jour** : une goutte qui se remplit jusqu'à `rain_max`.
- **Indice UV** sur une échelle colorée, avec le risque (faible à extrême).
- **Carte Windy** (facultative) centrée sur les coordonnées de Home Assistant : vent, pluie, température, nuages, radar ou pression, avec un onglet **Prévisions** (tableau heure par heure de Windy).

| Option | Rôle | Défaut |
| --- | --- | --- |
| `entity` | Entité météo | Météo-France, sinon la première trouvée |
| `title` | Titre | `Vent et ciel` |
| `pressure`, `wind_speed`, `wind_bearing`, `rain`, `uv` | Capteurs à utiliser à la place de ceux détectés | capteurs Météo-France, sinon entité météo |
| `temperatures` | Liste de `{ name, entity, humidity, icon }` | — |
| `compass_image` | Image au centre de la boussole (ex. `/local/images/maison.png`) | — |
| `pressure_min`, `pressure_max` | Échelle du baromètre (hPa) | `960`, `1060` |
| `rain_max` | Pluie du jour pour une goutte pleine (mm) | `30` |
| `windy` | Afficher la carte Windy | `false` |
| `windy_overlay` | `wind`, `rain`, `temp`, `clouds`, `radar`, `pressure` | `wind` |
| `windy_zoom` | Zoom de la carte Windy | `8` |
| `latitude`, `longitude` | Centre de la carte Windy | coordonnées de Home Assistant |
| `show_barometer`, `show_wind`, `show_temperatures`, `show_rain`, `show_uv` | Afficher chaque partie | `true` |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Soleil et lune

```yaml
type: custom:meteo-astro-card
```

- **Soleil** : boussole avec la position du soleil et de la lune, direction (OSO…), élévation et indice UV, **courbe de la journée** avec la position actuelle, aube, lever, midi solaire, coucher, crépuscule, durée du jour (et son évolution depuis la veille).
- **Lune** : phase dessinée, lever, coucher, éclairement, azimut et élévation.
- **Cycles** : lune, soleil (au-dessus ou sous l'horizon), saison et zodiaque.
- **Phases de la lune** : un clic sur la lune ouvre une fenêtre avec les huit phases autour de la Terre, la phase du jour entourée, l'âge de la lune et les dates de la prochaine pleine lune et de la prochaine nouvelle lune.
- **Étoiles filantes** : prochaine grande pluie (Perséides, Géminides, Quadrantides…) avec la nuit du pic, le nombre d'étoiles filantes attendu par heure chez vous, la meilleure heure (radiant le plus haut), la gêne de la lune ce soir-là, et les pluies en cours. Calculé d'après les coordonnées de Home Assistant, sans intégration.
- **Activité solaire** : **indice Kp** du moment sur une échelle de 0 à 9 (calme, agité, tempête G1 à G5), **prévision sur 3 jours** avec le Kp le plus fort et son heure, probabilité d'**éruption solaire** de classe M et X, flux et taches solaires avec l'intégration NOAA Space Weather, et chances de voir une **aurore depuis chez vous** : probabilité de l'intégration Aurora si elle est installée, sinon le Kp nécessaire à votre latitude (environ 7 dans le nord de la France, 8 à 9 dans le sud). Données de la NOAA, lues toutes les 15 minutes.
- **Pollens** : indice ou niveau du département, barre de risque et une tuile par plante en circulation. La carte lit **Atmo France** en priorité : indice pollens de 1 à 6, et pour chaque plante son niveau et sa concentration (µg/m³), du jour seulement. Sinon elle lit les intégrations [Pollens](https://github.com/chris60600/pollens-home-assistant) (archivée : le RNSA ne fournit plus ses données) ou Pollen Information, ou vos propres capteurs. Les plantes à « très faible » (Atmo France) ou « nul » sont masquées, sauf avec `show_all_pollens`.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Soleil et lune` |
| `moon`, `season`, `zodiac` | Capteurs de phase de lune, saison, zodiaque | détectés, sinon calculés |
| `pollen_source` | Source des pollens : `auto` (Atmo France si elle est installée, sinon Pollens ou Pollen Information), `atmo_france`, ou `pollens` (Pollens ou Pollen Information) | `auto` |
| `pollens` | Capteur principal : `sensor.pollens_xx` (Pollens) ou `sensor.polleninformation_…_allergy_risk` (Pollen Information) | détecté |
| `pollen_entities` | Liste de capteurs de pollens à afficher à la place | — |
| `show_all_pollens` | Afficher aussi les pollens à « nul » (« très faible » avec Atmo France) | `false` |
| `moon_image` | Photo d'une **pleine lune** (PNG, JPG ou SVG, ex. `/local/images/lune.png`) : la carte l'assombrit selon la phase du jour, à la place de la lune dessinée (voir [Licence](#licence) pour la photo utilisée en exemple) | — |
| `earth_image` | Photo de la Terre au centre de la fenêtre des phases (ex. `/local/images/terre.png`), à la place de la Terre dessinée (voir [Licence](#licence)) | — |
| `compass_image` | Image au centre de la boussole | — |
| `latitude`, `longitude`, `elevation` | Lieu des calculs et son altitude en mètres (`elevation` : celle de Home Assistant pour le domicile, sinon 0) | coordonnées de Home Assistant |
| `kp_entity`, `aurora_entity` | Capteurs d'indice Kp et de probabilité d'aurore à utiliser à la place de ceux détectés | détectés |
| `show_sun`, `show_moon`, `show_cycles`, `show_meteors`, `show_space`, `show_pollens` | Afficher chaque partie | `true` |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

Les heures et positions du soleil et de la lune sont calculées dans le navigateur (formules de [SunCalc](https://github.com/mourner/suncalc)), à la minute près.

## Carte Air, pollens et eau

```yaml
type: custom:meteo-air-card
```

- **Qualité de l'air** : indice Atmo (1 à 6, couleurs officielles) et une tuile par polluant : NO₂, SO₂, O₃, PM10, PM2,5.
- **Pollens** : indice pollens et une tuile par plante (ambroisie, armoise, aulne, bouleau, graminées, olivier) avec son niveau et sa concentration en µg/m³.
- **Eau** : vigilance sécheresse, de « Pas de restriction » à « Crise », avec la zone et une barre à 5 niveaux.

Les capteurs des intégrations **Atmo France** et **VigiEau** sont trouvés tout seuls ; chaque partie sans capteur est masquée. Seules les valeurs du jour sont affichées (les capteurs Atmo France du lendemain, « …-J+1 », sont ignorés). VigiEau : un niveau par type d'eau (eau potable, eaux souterraines, eaux superficielles) et un badge par usage interdit : **rouge** pour une interdiction, **orange** pour une interdiction partielle (sauf exception, sur plage horaire, réduction de prélèvement…), avec le détail. Un clic sur un badge ouvre la fiche de l'usage, avec le texte complet de la restriction. Une interdiction sur plage horaire reste affichée en dehors de ses heures. **Attention** : l'intégration VigiEau désactive par défaut la plupart des usages (12 sur 17). Pour les voir tous, activez leurs entités dans **Paramètres › Appareils et services › VigiEau › Entités** (filtre « Désactivées »).

**Icônes** : chaque icône se choisit dans l'éditeur (volet « Icônes ») ou en YAML avec les options `icon_…` ci-dessous. Sans option, la carte prend l'icône changée dans les paramètres de l'entité (**Paramètres › Appareils et services › Entités ›** le capteur **› ⚙ › Icône**), sinon la sienne. Dans `pollens`, `icon` fixe aussi l'icône d'une plante.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Air, pollens et eau` |
| `air` | Qualité de l'air globale (`sensor.qualite_globale_…`) | détectée |
| `pollutants` | Liste des capteurs de polluants | détectés |
| `pollen` | Qualité globale des pollens (`sensor.qualite_globale_pollen_…`) | détectée |
| `pollens` | Liste de `{ name, level, concentration, icon }` | détectés |
| `water` | Vigilance sécheresse (VigiEau), un capteur ou une liste | détectée |
| `show_air`, `show_pollens`, `show_water` | Afficher chaque partie | `true` |
| `show_all_pollens` | Afficher aussi les pollens à « très faible » | `true` |
| `icon_air`, `icon_pollen`, `icon_water` | Icône de l'indice Atmo, de l'indice pollens, de la vigilance sécheresse | icône de l'entité ou de la carte |
| `icon_no2`, `icon_so2`, `icon_o3`, `icon_pm10`, `icon_pm25` | Icône de chaque polluant | icône de l'entité ou `mdi:molecule` |
| `icon_ambroisie`, `icon_armoise`, `icon_aulne`, `icon_bouleau`, `icon_graminees`, `icon_olivier` | Icône de chaque plante | icône de l'entité ou de la carte |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Éclairs

```yaml
type: custom:meteo-eclairs-card
month_counter: sensor.eclairs_du_mois   # facultatif, détecté s'il existe
```

- **Boussole** : l'éclair est placé dans la direction du dernier impact, plus près du centre quand il est proche ; distance au centre, direction (OSO…) et heure.
- **Jauge** : nombre d'éclairs détectés, et le total du mois si vous indiquez un compteur.

Les capteurs de l'intégration **Blitzortung** sont trouvés tout seuls, en anglais (`…_lightning_counter`, `…_lightning_distance`, `…_lightning_azimuth`) comme en français (`…_compteur_de_foudre`, `…_distance_de_foudre`, `…_azimut_de_foudre`).

Pour le total du mois, créez un compteur **Paramètres › Appareils et services › Entrées › Compteur de services publics** (source : le compteur de foudre, cycle mensuel) : un compteur nommé par exemple « Éclairs du mois » est détecté tout seul.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Éclairs` |
| `counter`, `distance`, `azimuth` | Capteurs à utiliser à la place de ceux détectés | Blitzortung |
| `month_counter` | Éclairs du mois (compteur `utility_meter`) | détecté |
| `counter_max` | Maximum de la jauge | `100` |
| `distance_max` | Distance (km) qui place l'éclair au bord de la boussole | `100` |
| `compass_image` | Image au centre de la boussole | — |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte EcoWatt

```yaml
type: custom:meteo-ecowatt-card
```

Le signal **EcoWatt** de RTE prévient des tensions sur le réseau électrique et des **coupures possibles** (délestages) : c'est un signal national, le même pour toute la France. Enedis ne publie pas les coupures en cours ; EcoWatt est la seule alerte disponible à l'avance.

- **Carte de France** à la couleur du jour choisi : vert pas d'alerte, orange système tendu, rouge coupures possibles.
- **Aujourd'hui, demain, après-demain** : le niveau du jour et une **frise de 24 heures** (avec MyElectricalData), l'heure en cours entourée. Un clic sur un jour le choisit ; un clic sur une heure affiche son signal (« Demain, 13 h – 14 h : coupures possibles »).
- **Heures de production décarbonée** (vert foncé) : les meilleurs moments pour lancer les gros appareils.
- **Message de RTE** quand il y en a un.

Les capteurs `sensor.myelectricaldata_ecowatt_j0`, `_j1` et `_j2` de l'export Home Assistant de MyElectricalData sont trouvés tout seuls, comme le capteur `sensor.linky_tic_ecowatt_aujourd_hui` de l'app Linky TIC (aujourd'hui, demain et après-demain heure par heure, lus dans son attribut `jours`) ; l'intégration RTE EcoWatt (Marketplace) donne le niveau par jour, sans la frise horaire.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `EcoWatt` |
| `entities` | Capteurs d'aujourd'hui, demain et après-demain, dans cet ordre | détectés |
| `show_map` | Carte de France à la couleur du jour choisi | `true` |
| `show_home` | Votre maison sur la carte de France | `false` |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Canada

```yaml
type: custom:meteo-canada-card
```

Pour l'intégration officielle **Environnement Canada** (**Paramètres › Appareils et services › Ajouter une intégration › Environnement Canada**). Choisissez le **français** à l'ajout : les conditions, les alertes et la prévision arrivent alors en français. Tous les capteurs sont trouvés tout seuls.

- **En-tête** : température, condition actuelle, maximum, minimum et probabilité de précipitations.
- **Alertes météo** : une ligne par alerte en cours (avertissement, veille, avis, bulletin), avec sa **couleur réelle** (jaune, orange, rouge), depuis quand et jusqu'à quand. Les alertes levées sont rappelées en vert. Sans alerte : « Aucune alerte en vigueur ». Comme dans la carte Météo, la couleur et l'heure de fin viennent de l'action `environment_canada.get_alerts` (voir [Alertes Environnement Canada](#alertes-environnement-canada)).
- **Prochaines heures** et **Prévisions** : les prévisions par heure (8 heures par défaut, jusqu'à 24) et par jour (7 jours) d'Environnement Canada, présentées comme dans la carte Météo : icône, température, minimum et maximum, probabilité de précipitations.
- **Ressenti** : le **refroidissement éolien** l'hiver, avec le risque et le temps avant les engelures (échelle d'Environnement Canada : modéré dès −10, élevé dès −28, très élevé dès −40, grave dès −48, extrêmement grave dès −55), et l'**humidex** l'été (inconfort dès 30, grand inconfort dès 40, danger dès 46). Environnement Canada ne les publie que quand ils ont un sens : entre les saisons, leur état est « inconnu » et la section n'apparaît pas.
- **Air et soleil** : la **cote air santé** (1 à 10+, risque faible, modéré, élevé ou très élevé, aux couleurs officielles) et l'**indice UV** (faible à extrême).
- **Détails** : vent et rafales, pression et tendance, humidité, point de rosée, visibilité, normales de saison.
- **Soleil et lune** : la rangée de la carte Météo, avec le soleil (au-dessus ou sous l'horizon), l'heure du lever et du coucher, la saison, la phase de la lune et le signe du zodiaque. Un clic sur le soleil ouvre la fenêtre Soleil et lune, un clic sur la lune les phases de la lune. Saison, lune et zodiaque viennent des mêmes capteurs que la carte Météo (intégrations Saison, Lune et Zodiaque), sinon la saison et la lune sont calculées d'après la date.
- **Prévision** : le résumé du jour en texte, en dernier.

Un clic sur une ligne ouvre la fiche du capteur. Avec plusieurs lieux configurés, choisissez-en un avec `weather`.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Météo canadienne` |
| `weather` | Lieu : l'entité météo Environnement Canada de ce lieu | le premier lieu |
| `show_alerts` | Alertes météo | `true` |
| `show_hourly` | Prévisions par heure | `true` |
| `hours` | Nombre d'heures affichées (1 à 24) | `8` |
| `show_daily` | Prévisions par jour | `true` |
| `days` | Nombre de jours affichés (1 à 7) | `7` |
| `icons` | Icônes météo du temps actuel et des prévisions : `animated` (amCharts animées), `static`, `drawn`, `drawn_static` ou `mdi` | `animated` |
| `show_feel` | Refroidissement éolien et humidex | `true` |
| `show_air` | Cote air santé et indice UV | `true` |
| `show_details` | Détails (vent, pression, humidité…) | `true` |
| `show_summary` | Prévision du jour en texte | `true` |
| `show_sky` | Soleil (lever, coucher), saison, lune et zodiaque | `true` |
| `show_clock` | Horloge numérique dans l'en-tête, à droite du titre (heures, minutes, secondes et date) | `true` |
| `timezone` | Fuseau de l'horloge, de l'heure d'observation, des prévisions et des alertes : `America/St_Johns`, `America/Halifax`, `America/Toronto`, `America/Winnipeg`, `America/Regina`, `America/Edmonton`, `America/Vancouver`, `America/Whitehorse`, ou `local` (heure de Home Assistant) | `America/Toronto` |
| `moon_image` | Photo d'une **pleine lune** pour la tuile Lune et la fenêtre des phases (ex. `/local/images/lune.svg`), assombrie selon la phase du jour : voir [Photos de la lune et de la Terre](#photos-de-la-lune-et-de-la-terre-facultatif) | — |
| `earth_image` | Photo de la Terre au centre de la fenêtre des phases (ex. `/local/images/terre.svg`) | — |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

Pour les prévisions par heure et par jour, ajoutez la carte **Météo** avec la même entité météo (`custom:meteo-card`).

## Carte Crues et rivières

```yaml
type: custom:meteo-crues-card
radius: 25          # stations à moins de 25 km de chez vous
```

**Rien à installer** : la carte trouve les stations de mesure autour de chez vous et lit leurs mesures sur **Hub'Eau** (service public des données sur l'eau, sans clé), toutes les 30 minutes. Avec l'intégration **Vigicrues** ou **Hub'Eau** ([hubeau-ha](https://github.com/benlepa0/hubeau-ha), Marketplace), elle affiche plutôt les stations que vous y avez choisies, avec leur historique dans Home Assistant. Les deux intégrations peuvent être utilisées ensemble.

- **Vigilance crues** du département (Météo-France, alimentée par Vigicrues) et **pluie-inondation**, si l'intégration Météo-France est installée.
- **Stations de mesure** : la rivière et le lieu, la distance et la direction, la **hauteur d'eau** avec une **courbe des dernières 24 h** et sa variation (« +62 cm en 24 h »), et le **débit**. Couleur de la tendance : rouge en forte hausse (50 cm ou plus en 24 h), orange en hausse, vert stable, bleu en baisse.
- **Carte interactive** : les stations à la couleur de leur tendance, votre maison et le plein écran. Un clic sur une station ouvre sa bulle (hauteur, variation, débit, heure de la mesure, lien vers la fiche de la station sur HydroPortail) ; un clic sur une station de la liste centre la carte dessus.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Crues et rivières` |
| `radius` | Stations à moins de (km) | `25` |
| `stations` | Stations à suivre, par leur code de station Hub'Eau ou Vigicrues (ex. `F700000103, Y084000101`) | les plus proches |
| `max_items` | Nombre de stations affichées | `6` |
| `direct` | Sans intégration, lire Hub'Eau depuis le navigateur | `true` |
| `show_stations` | Liste « Stations de mesure » affichée au départ ; le bouton « Stations », à côté du bouton « Carte », la montre ou la cache, et la carte s'en souvient | `true` |
| `show_map`, `map_height`, `tiles_url` | Carte interactive : affichage, hauteur (px), autre fond | `true`, `300`, OpenFreeMap |
| `map_hidden` | Carte masquée au départ ; le bouton « Carte » sous la liste la montre ou la cache, et la carte s'en souvient | `false` |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Feux de forêt

```yaml
type: custom:meteo-feux-card
```

Cette carte a besoin de l'intégration **NASA FIRMS Wildfire Monitor** et d'une **clé de la NASA, gratuite et obligatoire** (la carte ne peut pas lire les feux sans elle). L'intégration crée une entité par feu ; la carte les trouve toute seule.

**Installation**

1. **Clé gratuite (MAP_KEY)** : sur [firms.modaps.eosdis.nasa.gov/api/map_key](https://firms.modaps.eosdis.nasa.gov/api/map_key/), cliquez sur **Get MAP_KEY** et saisissez votre adresse e-mail. La clé (32 caractères) arrive par e-mail en quelques minutes. Elle est personnelle : ne la publiez pas ; l'intégration la garde cachée.
2. **Intégration** : dans le Marketplace, cherchez **NASA FIRMS Wildfire Monitor** ([bangboomben/ha-nasa-firms](https://github.com/bangboomben/ha-nasa-firms)), installez-la, puis redémarrez Home Assistant.
3. **Configuration** : **Paramètres › Appareils et services › Ajouter une intégration › NASA FIRMS**. Collez la clé, placez le point sur votre maison et choisissez le rayon (500 km au plus).
4. **Satellites et filtres** (bouton **Configurer** de l'intégration) :

| Réglage | Conseil |
| --- | --- |
| VIIRS · NOAA-20 (JPSS-1) | **Coché** |
| VIIRS · NOAA-21 (JPSS-2) | **Coché** |
| VIIRS · Suomi NPP | **Décoché** : ce satellite cesse d'envoyer ses données le 2 novembre 2026 (annonce de la NASA) |
| MODIS · Terra/Aqua | **Coché** |
| Detection window | **Last 24 hours** pour les feux en cours (7 jours pour en voir davantage) |
| Minimum confidence | **Nominal** : écarte la plupart des fausses détections (« Any » garde aussi les douteuses) |
| Minimum fire radiative power | **0** : la carte affiche déjà l'intensité de chaque feu |
| Fires with a wind reading | **3** : vent et direction de la fumée pour les 3 feux les plus proches |
| Hide learned persistent heat sources | **Activé** : masque les usines et torchères qui chauffent tous les jours (après deux mois d'apprentissage) |

> Le nom de l'intégration contient les coordonnées de votre maison (« FIRMS latitude/longitude ») : renommez-la avant de publier une capture.

5. Ajoutez la carte « Carte Météo : feux de forêt », ou en YAML `type: custom:meteo-feux-card`.

**Ce qu'elle affiche**

- **Boussole** : chaque feu à sa direction, plus loin du centre quand il est loin, plus gros et plus rouge quand il est intense ; au centre, la distance et la direction du plus proche.
- **Vent au feu le plus proche** : la fumée est-elle poussée vers vous, de côté, ou s'éloigne-t-elle ? Avec la vitesse du vent.
- **Le plus intense** : sa puissance radiative (MW) et son intensité (faible, modéré, fort, extrême).
- **Prochain passage** d'un satellite au-dessus de chez vous : la prochaine occasion de voir un nouveau feu.
- **Carte interactive** : les feux sur un fond OpenFreeMap (villes, routes et noms, clair ou sombre selon le thème), à leur couleur d'intensité, avec un trait qui montre où part la fumée, votre maison et un bouton plein écran. Un clic sur un feu ouvre sa bulle (lieu, intensité, distance, heure, confiance, satellites, fumée) ; un clic sur un feu de la liste centre la carte dessus.
- **Feux détectés** : la ville la plus proche du feu, la distance et la direction depuis chez vous, depuis quand, la confiance de la détection, le nombre de satellites et la fumée.

Un point chaud n'est pas toujours un feu de forêt : une usine, une torchère ou un brûlage agricole sont détectés aussi. L'intégration permet de les ignorer (zones à ignorer, sources de chaleur apprises).

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Feux de forêt` |
| `radius` | Distance (km) qui place un feu au bord de la boussole | automatique |
| `max_items` | Nombre de feux listés | `6` |
| `show_fires` | Liste « Feux détectés » affichée au départ ; le bouton « Feux », à côté du bouton « Carte », la montre ou la cache, et la carte s'en souvient | `true` |
| `show_map` | Carte interactive des feux | `true` |
| `map_hidden` | Carte masquée au départ ; le bouton « Carte » sous la liste la montre ou la cache, et la carte s'en souvient | `false` |
| `map_height` | Hauteur de la carte (px) | `300` |
| `tiles_url` | Autre fond de carte (modèle d'URL `{z}/{x}/{y}`) | OpenFreeMap |
| `compass_image` | Image au centre de la boussole | — |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Séismes

```yaml
type: custom:meteo-seismes-card
radius: 1000          # km autour de chez vous
```

- **Boussole** : chaque séisme proche est placé dans sa direction, plus loin du centre quand il est loin et plus gros quand il est fort ; au centre, la magnitude du dernier et depuis quand.
- **Le plus proche, le plus fort, dans le monde** : trois tuiles avec la distance et la magnitude.
- **Autour de chez vous** : les derniers séismes du rayon choisi, avec la magnitude en couleur (vert sous 3, jaune, orange, rouge, violet à partir de 6), le lieu, la distance et la direction, depuis quand et la profondeur. Un clic ouvre la fiche du séisme sur le site de l'EMSC ou de l'USGS.
- **Dans le monde** : les séismes de magnitude 6 et plus de la période.
- **Carte interactive** : tous les séismes de la période sur un fond OpenFreeMap (villes, routes et noms, clair ou sombre selon le thème), à la couleur et à la taille de leur magnitude (cerclés de blanc s'ils datent de moins de 24 h), avec votre maison, le rayon surveillé et un bouton plein écran. Un clic sur un séisme ouvre sa bulle (magnitude, lieu, distance, heure, profondeur, lien vers sa fiche EMSC ou USGS) ; un clic sur un séisme de la liste centre la carte dessus. En dézoomant, on voit aussi les forts séismes du monde.

**Sans intégration**, la carte lit dans le navigateur les flux publics de l'**EMSC** (Centre sismologique euro-méditerranéen, les petits séismes d'Europe) et de l'**USGS** (le monde, magnitude 2,5 et plus), toutes les 10 minutes. **Avec les intégrations** USGS Earthquake Hazards Program ou GDACS, elle affiche leurs entités `geo_location` à la place.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Séismes` |
| `radius` | Rayon autour de chez vous (km) | `1000` |
| `min_magnitude` | Magnitude minimale autour de chez vous | `2` |
| `world_magnitude` | Magnitude minimale dans le monde | `6` |
| `days` | Période (jours) | `7` |
| `max_items` | Nombre de séismes listés | `6` |
| `direct` | Sans intégration, lire les flux EMSC et USGS depuis le navigateur | `true` |
| `show_near` | Liste « Autour de chez vous » affichée au départ ; le bouton « Autour », à côté du bouton « Carte », la montre ou la cache, et la carte s'en souvient | `true` |
| `show_world` | Liste « Dans le monde » affichée au départ ; le bouton « Monde » la montre ou la cache, et la carte s'en souvient | `true` |
| `show_map` | Carte interactive des séismes | `true` |
| `map_hidden` | Carte masquée au départ ; le bouton « Carte » sous la liste la montre ou la cache, et la carte s'en souvient | `false` |
| `map_height` | Hauteur de la carte (px) | `300` |
| `tiles_url` | Autre fond de carte (modèle d'URL `{z}/{x}/{y}`) | OpenFreeMap |
| `latitude`, `longitude` | Lieu de référence | coordonnées de Home Assistant |
| `compass_image` | Image au centre de la boussole | — |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Bolides

```yaml
type: custom:meteo-bolides-card
```

- **Carte du monde interactive** (Leaflet, fonds vectoriels officiels d'OpenStreetMap, comme Home Assistant depuis que CARTO exige une clé ; style sombre ou clair selon le thème) : zoom, déplacement, plein écran, un cercle par bolide dont la taille suit l'énergie d'impact et la couleur l'ancienneté (rouge : moins de 30 jours, orange : moins de 6 mois, gris : plus ancien), votre maison en bleu.
- **Au clic sur un bolide** : date et heure, vitesse, altitude, énergie rayonnée, énergie d'impact et distance depuis chez vous.
- **Tuiles** : le dernier bolide, le plus proche et le plus puissant de la sélection (un clic centre la carte dessus).
- **Filtres** : période (30 jours, 1 an, 5 ans, tout) et énergie minimale (tous, 1 kt, 10 kt).

Les données viennent de l'[API Fireball du CNEOS (NASA JPL)](https://ssd-api.jpl.nasa.gov/doc/fireball.html), publique et sans clé : il s'agit des **gros bolides** détectés par des capteurs gouvernementaux (quelques dizaines par an dans le monde), publiés avec quelques jours à quelques semaines de délai. Ce n'est ni une alerte en temps réel, ni la liste des étoiles filantes ordinaires.

Ajoutez ce capteur dans un fichier de paquet, par exemple `/config/packages/meteo_bolides.yaml` (les paquets doivent être activés dans `configuration.yaml` : `homeassistant: packages: !include_dir_named packages`), puis redémarrez Home Assistant :

```yaml
rest:
  - resource: https://ssd-api.jpl.nasa.gov/fireball.api?req-loc=true
    scan_interval: 43200
    timeout: 30
    sensor:
      - name: "Bolides NASA"
        unique_id: meteo_bolides_nasa
        icon: mdi:meteor
        value_template: "{{ value_json.count | int(0) }}"
        json_attributes:
          - fields
          - data
          - signature
```

La carte trouve ce capteur toute seule. Sans lui, elle essaie d'appeler l'API directement depuis le navigateur, ce qui ne fonctionne que si la NASA l'autorise.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title` | Titre | `Bolides` |
| `entity` | Capteur de l'API Fireball | détecté |
| `period` | Période affichée au départ : `30`, `365`, `1825`, `all` | `all` |
| `min_energy` | Énergie d'impact minimale au départ (kt) : `0`, `1`, `10` | `0` |
| `show_home` | Votre maison sur la carte | `true` |
| `map_height` | Hauteur de la carte (px) | `320` |
| `map_hidden` | Carte masquée au départ ; le bouton « Carte » sous les filtres la montre ou la cache, et la carte s'en souvient | `false` |
| `tiles_url` | Autre fond de carte en images (modèle d'URL Leaflet `…/{z}/{x}/{y}.png`) | fonds vectoriels OpenStreetMap |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Marine

```yaml
type: custom:meteo-marine-card
zones:
  - name: Ma zone
    latitude: 47.0
    longitude: -3.0
```

- **Une zone par onglet** : un point en mer, au large de votre port ou sur votre route.
- **Vent** : vitesse moyenne en **nœuds**, direction, **force Beaufort** avec son nom (jolie brise, grand frais…), rafales et leur force.
- **Mer** : hauteur des vagues et état de la mer (échelle de Douglas), **mer du vent**, **houle** (hauteur, direction, période).
- **Visibilité**, **pression** au niveau de la mer et sa **tendance sur 3 h**, **courant** (vitesse et direction).
- **Heure par heure**, toutes les 3 heures : force, vent et rafales, mer et houle.
- **Avis** en tête de carte dès que la **force 7** (grand frais) est prévue dans les 24 heures, en vent moyen ou en rafales.

**Rien à installer** : la carte lit [Open-Meteo](https://open-meteo.com/) depuis le navigateur, gratuit et sans clé (vent : Météo-France et ECMWF ; mer : API marine, modèle MFWAM de Météo-France et modèles de vagues), toutes les 30 minutes.

> **Prévisions indicatives.** Cette carte ne remplace pas les bulletins officiels : avant de sortir en mer, consultez le **bulletin météo marine (BMS)** de Météo-France, les bulletins **VHF** des CROSS et l'affichage de votre capitainerie.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `zones` | Zones suivies : `name`, `latitude`, `longitude` | — |
| `title` | Titre | `Météo marine` |
| `hours` | Heures de prévision dans le tableau (6 à 48, par pas de 3) | `24` |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Plage

```yaml
type: custom:meteo-plage-card
beaches:
  - name: Ma plage
    latitude: 47.27
    longitude: -2.39
```

- **Une plage par onglet**.
- **Maintenant** : température de l'air (et ressentie), **de l'eau**, **indice UV** (le maximum du jour la nuit), vent et rafales.
- **Mer** : hauteur, période et direction des **vagues**, état de la mer (échelle de Douglas), **houle**.
- **Marée** : courbe des 24 prochaines heures et prochaines **pleines et basses mers**, avec la hauteur par rapport au niveau moyen. Là où la marée est faible (Méditerranée), la carte l'indique au lieu de tracer la courbe.
- **Prochains jours** : conditions, températures, eau, vagues maximales et UV.

**Rien à installer** : la carte lit [Open-Meteo](https://open-meteo.com/) depuis le navigateur, gratuit et sans clé (météo : Météo-France et ECMWF ; mer : API marine, modèle MFWAM de Météo-France et modèles de vagues), toutes les 30 minutes. La marée est calculée par un modèle au large, à environ 8 km : les heures sont **indicatives**, à ne pas utiliser pour la navigation ni la pêche à pied (consultez l'annuaire des marées du SHOM).

| Option | Rôle | Défaut |
| --- | --- | --- |
| `beaches` | Plages suivies : `name`, `latitude`, `longitude` | — |
| `title` | Titre | `Plage` |
| `days` | Nombre de jours de prévision (1 à 7) | `5` |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Carte Montagne

```yaml
type: custom:meteo-montagne-card
stations:
  - name: Ma station
    latitude: 45.30
    longitude: 6.58
    bottom: 1300   # altitude du bas (m)
    top: 2700      # altitude du sommet (m)
    avalanche: sensor.serac_maison_mon_massif_avalanche_risk_today   # facultatif
```

- **Une station par onglet** : station de ski, col ou sommet, avec son altitude du bas et/ou du sommet.
- **Températures au pied et au sommet**, vent et rafales, **isotherme 0 °C** (maintenant, et le plus bas et le plus haut des 24 prochaines heures).
- **Neige** : tombée ces dernières 24 h, attendue sur 72 h, et hauteur au sol au sommet et au pied.
- **Prochains jours** au sommet : conditions, températures (et maximum au pied), neige fraîche, isotherme 0 °C et rafales.
- **Risque d'avalanche** (facultatif) : risque du jour et du lendemain sur l'échelle européenne de 1 à 5, au-dessus et au-dessous de l'altitude limite, déclenchements provoqués et départs spontanés, date du bulletin. Un clic ouvre le capteur.

**Rien à installer pour les prévisions** : la carte lit [Open-Meteo](https://open-meteo.com/) depuis le navigateur (gratuit, sans clé, modèles Météo-France AROME et ARPEGE puis ECMWF), à l'altitude de chaque station, toutes les 30 minutes. La hauteur de neige au sol est **estimée par le modèle**, ce n'est pas une mesure de station.

**Risque d'avalanche** : installez l'intégration [ha-serac](https://github.com/atacamalabs/ha-serac) (Marketplace), qui lit le bulletin d'estimation du risque d'avalanche (BERA) de Météo-France par massif ; elle demande un jeton gratuit du [portail des API de Météo-France](https://portail-api.meteofrance.fr/). Dans la carte, choisissez pour la station l'un des capteurs du massif (par exemple `…_avalanche_risk_today`) : la carte retrouve les autres. Avec une seule station et un seul massif, elle le trouve toute seule.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `stations` | Stations suivies : `name`, `latitude`, `longitude`, `bottom` et `top` (altitudes en m, au moins une conseillée), `avalanche` (capteur ha-serac du massif, facultatif) | — |
| `title` | Titre | `Montagne` |
| `days` | Nombre de jours de prévision (1 à 7) | `5` |
| `theme` | Couleurs de la carte | `v2` |
| `text_size` | Taille du texte, en % (80 à 160) | `100` |

## Support

Questions et problèmes : uniquement via les [issues GitHub](https://github.com/Marlboro62/meteo-card/issues).

**Demandes de nouvelles fonctions et d'options** : elles sont les bienvenues, mais la carte doit rester simple pour tous ses utilisateurs. Une nouvelle option n'est ajoutée que si elle sert à plusieurs personnes : soutenez les demandes qui vous intéressent avec un 👍 sur l'issue, plutôt qu'un commentaire « moi aussi ». Les corrections de bugs passent en priorité, et les nouveautés attendent que les pré-versions en cours soient validées.

## Voir aussi

- [Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new) · [Cartes Linky Énergie](https://github.com/Marlboro62/linky-energie-cards) · [Carte Prix Carburant](https://github.com/Marlboro62/prix-carburant-card)

## Licence

AGPL-3.0 (versions publiées avant le 12/12/2026 : MIT). Inspirée des cartes « [Dashboard météo all inclusive V2](https://forum.hacf.fr/t/dashboard-meteo-all-inclusive-v2-maj-02-08-23/25804) » ([@WarC0zes](https://forum.hacf.fr/u/warc0zes/summary)). Calculs du soleil et de la lune d'après SunCalc (Vladimir Agafonkin, licence BSD-2).

Icônes météo animées et statiques : [amCharts](https://www.amcharts.com/free-animated-svg-weather-icons/), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), dans la version de la [carte Météo-France de HACF](https://github.com/hacf-fr/lovelace-meteofrance-weather-card) (MIT).

Carte Bolides : bibliothèques [Leaflet](https://leafletjs.com/) (licence BSD-2) et [MapLibre GL](https://maplibre.org/) (licence BSD-3), fonds vectoriels Shortbread © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, données de bolides du [CNEOS, NASA JPL](https://cneos.jpl.nasa.gov/fireballs/).

Photo de lune pour l'option `moon_image` : la pleine lune de la photo « [Séquence d'éclipse lunaire sur fond de ciel sombre](https://www.pexels.com/fr-fr/photo/sequence-d-eclipse-lunaire-sur-fond-de-ciel-sombre-39361563/) » de **Julia Iarmolenko**, sur Pexels ([licence Pexels](https://www.pexels.com/fr-fr/license/)). Un grand merci à Julia Iarmolenko pour cette image !

Photo de la Terre pour l'option `earth_image` : « [Terre](https://www.pexels.com/fr-fr/photo/terre-30596274/) » de **Zelch Csaba**, sur Pexels ([licence Pexels](https://www.pexels.com/fr-fr/license/)). Un grand merci à Zelch Csaba pour cette image !

Ces deux photos, recadrées et détourées, sont fournies dans le dossier [`photos/`](https://github.com/Marlboro62/meteo-card/blob/main/photos/) sous la [licence Pexels](https://www.pexels.com/fr-fr/license/) (et non sous la licence AGPL-3.0 du code) : elles peuvent être utilisées et modifiées librement, mais pas revendues telles quelles.

## Nom du projet et forks

Ce dépôt est la seule source officielle de **Carte Météo** (releases, Marketplace, support),
maintenu par [Marlboro62](https://github.com/Marlboro62).

La licence AGPL-3.0 autorise à copier, modifier et redistribuer le code, à condition de rester sous AGPL-3.0, de publier le code source de la version modifiée (y compris pour un service accessible par le réseau) et de conserver les mentions de copyright. Si vous publiez une version modifiée :

- gardez les mentions de copyright du fichier [`LICENSE`](https://github.com/Marlboro62/meteo-card/blob/main/LICENSE) (© Marlboro62) ;
- **donnez-lui un autre nom** et d'autres types de carte (`custom:meteo-card` et `custom:meteo-…-card` sont ceux de ce dépôt) :
  Home Assistant ne peut pas charger deux cartes du même type, et personne ne doit confondre les deux versions dans le Marketplace ;
- ne la présentez pas comme la version officielle et n'orientez pas vers ce dépôt les demandes
  de support qui concernent votre version.

Une correction ou une idée ? Les **pull requests** et les **issues** sont les bienvenues ici :
elles profitent à tous les utilisateurs.

Les licences des éléments tiers (SunCalc, icônes météo, photos) sont rappelées dans [NOTICE.md](NOTICE.md).

