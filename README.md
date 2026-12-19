# Vento — planificateur vélo

Application web (PWA) pour préparer ses sorties à vélo : **vent**, **pistes cyclables**, **vélo-taf**, dénivelé, points d'intérêt et **entraînement** (Strava). Elle s'installe sur Android comme une vraie application et exporte les trajets en **GPX** (Garmin, Huawei…).

## Installer sur Android

1. Ouvre l'adresse de l'application dans **Chrome** : `https://<ton-compte>.github.io/<nom-du-depot>/`
2. Menu ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil »).
3. L'icône **Vento** apparaît comme une application ; elle s'ouvre en plein écran.

## Fonctions

- **Départ / arrivée** (adresse, point sur la carte, 🏠 maison, 🏢 travail) et point intermédiaire par simple clic ; on peut **tirer le tracé** pour le dévier.
- **Retour / Rétablir** illimités (Ctrl+Z / Ctrl+Y).
- **Itinéraire le plus sûr** (BRouter, profil « très peu de trafic ») avec **score de sécurité** : part de piste cyclable, bande cyclable, rue calme, route à fort trafic.
- **Cartes** : vectorielles modernes (OpenFreeMap : moderne, clair épuré, sombre), CyclOSM, relief avec courbes de niveau, satellite. Choix via le bouton des couches en haut à droite de la carte.
- **Carte des pistes cyclables** : fond atténué + aménagements cyclables OpenStreetMap en couleur.
- **Vélo, course à pied ou marche** : un sélecteur en haut de l'onglet Trajet change l'activité. Routage piéton (chemins et sentiers, randonnée, rues) et durée calculée à partir de ton **allure** (ajustée à la pente et au vent) pour la course et la marche ; export GPX typé.
- **Importer et modifier un GPX** : bouton « Importer un GPX », glisser-déposer sur PC, ou **Partager → Vento** depuis une autre application Android. La trace est conservée telle quelle ; tu la déformes en la tirant, ou tu la **recales sur les routes** (score de sécurité). Les points d'intérêt du fichier sont repris.
- **Mes points d'intérêt** : appui long sur la carte (clic droit sur PC) pour ajouter un repère (fontaine, ravito, vue, danger…) ; ils se modifient, se déplacent, sont enregistrés avec le parcours et exportés dans le GPX.
- **Envoi vers VeloIndoor** (ton appli reliée au home trainer) : bouton « 🚴 VeloIndoor » sur chaque séance (étapes en watts) et sur l'export d'un parcours (profil d'altitude). Sur Android le lien ouvre l'application installée, sinon la version web ; la séance est aussi copiée dans le presse-papiers (« Importer depuis Vento » dans VeloIndoor).
- **Retour de VeloIndoor** : à la fin d'une sortie, VeloIndoor ouvre Vento avec toutes les données (puissance, cadence, FC, vitesse). Vento l'analyse (courbe de puissance, NP, kJ) et l'ajoute à ton entraînement, puis l'envoie automatiquement sur Strava (virtuelle, trainer) si tu as autorisé l'envoi (bouton « Autoriser l'envoi vers Strava », une seule fois) ; sinon elle reste en attente, avec un export TCX de secours.
- **Séances pour ROUVY** (page Entraînement) : chaque séance du plan se télécharge en **ERG** (watts exacts, format recommandé), **ZWO** ou **MRC** (% du FTP), trois formats que ROUVY importe (portail Riders → Workouts → Import from file). Les parcours exportés en GPX s'importent aussi dans ROUVY (Routes → Import from file, 200 km / 10 Mo max).
- **Flèches de vent animées** sur la carte (bouton 💨) : le sens des flèches suit le vent, elles défilent d'autant plus vite et changent de couleur (bleu → vert → jaune → rouge) que le vent est fort ; le vent affiché correspond à l'heure de départ choisie.
- **Revêtement** (bouton « 🛤️ Revêtement » de la carte Parcours) : tracé coloré et répartition enrobé / pavés / gravier compacté / terre / sentier, d'après OpenStreetMap (estimé d'après le type de voie quand le revêtement n'est pas renseigné).
- **État du terrain** : pluie des 3 jours précédant le départ (mesurée + prévue, Open-Meteo) → sec / humide / gras / très boueux sur les portions non revêtues. Avec le profil Gravel, les passages glissants sont évités automatiquement quand il a plu. C'est une estimation, pas une observation.
- **Difficulté** (facile / intermédiaire / difficile) selon ta durée estimée (puissance ou allure), le dénivelé, la pente des côtes, la part de chemins et l'état du terrain.
- **Options d'itinéraire** : éviter escaliers et bacs, préférer bords de rivière ou forêts, contourner les villes ; profil **⚡ VAE** (peu de détours pour éviter les côtes).
- **Vent** par tronçon à l'heure de passage, meilleur créneau de départ, comparaison du sens de parcours.
- **Vélo-taf** : enregistre maison et travail, compare chaque jour le vent et la durée aller / retour.
- **Temps estimé** à partir de ta puissance (profil Strava), côtes détectées, météo.
- **Points d'intérêt** : eau, boulangeries, cafés, vélo, **prises gratuites pour recharger un vélo électrique ou un téléphone** (bornes vélo, prises FR/Schuko, bornes de recharge de téléphone, uniquement si « gratuit » dans OpenStreetMap), gares… (Overpass).
- **Export / import GPX**, sauvegarde locale des parcours ; sur Android, fenêtre d'envoi vers Garmin Connect.
- **Interface téléphone** : carte plein écran, panneau coulissant à onglets (Trajet, Parcours, Vent, Vélo-taf, POI, Moi) et barre d'actions en bas (Retour, Rétablir, Boucle, Pistes, GPX).
- **Synchronisation téléphone ↔ PC** (onglet « Moi ») : maison, travail, vélo-taf, parcours sauvegardés et profil, chiffrés (AES-256) dans le navigateur puis déposés dans un **Gist secret** de ton GitHub (jeton avec la seule permission `gist` + phrase secrète). Le Client ID / Secret de ton application Strava sont synchronisés (chiffrés) pour une connexion en un clic sur chaque appareil ; les jetons de connexion restent sur chaque appareil.
- **Entraînement** (`training.html`) : FTP, courbe de puissance, forme/fatigue, zones, côtes, conseils et plan de la semaine.

## Données et vie privée

Tout est calculé **dans ton navigateur**. Parcours, maison, travail et profil sont enregistrés dans le stockage local de ton appareil, jamais dans ce dépôt. Services externes utilisés : OpenStreetMap / CyclOSM (cartes), BRouter (itinéraires), Open-Meteo (vent, altitude), Overpass (POI et pistes), Nominatim (adresses), Strava (optionnel).

## Connexion Strava (optionnelle, page Entraînement)

1. Crée une application sur <https://www.strava.com/settings/api> ; mets comme **Authorization Callback Domain** : `<ton-compte>.github.io`.
2. Ouvre `training.html`, colle ton Client ID et ton Client Secret (ils restent dans ton navigateur, **ne les mets jamais dans le code**), puis « Se connecter à Strava ».
3. Sans cela, tu peux saisir à la main FTP, poids et FC max.

## Lancer en local sur PC

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1
```
puis ouvre <http://localhost:8765/>.

## Publier / mettre à jour (GitHub Pages)

Dépôt public → **Settings → Pages → Deploy from a branch → `main` / `(root)`**. Chaque `git push` met le site à jour en une minute environ.

Les estimations (durée, vent, FTP, conseils) sont des repères : reste prudent sur la route.

## Coach (page Entraînement) et planificateur
- **Séance du jour** : choisie selon ta fraîcheur, la veille, la dernière séance intense et la dernière sortie longue ; boutons VeloIndoor, Garmin (.fit), ROUVY, ZWO, MRC.
- **Suivi du FTP** : suggestion quand un nouveau meilleur 20 min dépasse ton FTP saisi, historique du FTP automatique.
- **Bilan prévu / réalisé** : après une séance envoyée à VeloIndoor, Vento compare watts tenus et cibles et ajuste de ±2–3 % les prochaines séances.
- **Progression** : meilleurs efforts 1/5/20/60 min sur 30 jours et FTP estimé par mois.
- **Export FIT Garmin** : séance guidée (cibles de puissance) à copier dans `Garmin/NewFiles` ou à importer dans Garmin Connect. Non testé sur un appareil réel.
- **Boucle intelligente** (planificateur) : 4 boucles testées, dénivelé mesuré, choix selon ta forme du jour et départ vent de face.
- **Meilleur créneau** : pénalise pluie, froid/chaleur et rafales, pas seulement le vent.
- **Secours** : MET Norway pour le vent, altitude fournie par BRouter (aucun quota), puis Open-Elevation si besoin.
- **Sauvegarde** : fichier JSON complet (sans identifiants Strava) + rappel ; bilans et FTP aussi synchronisés par le Gist chiffré.
- **Sections dépliables** (ordinateur) : un clic sur le titre d'une carte l'ouvre ou la ferme (Vélo-taf, Cycliste, Points d'intérêt, Export, Synchro… fermés par défaut) ; ton choix est mémorisé. Page Entraînement : séance du jour en haut, cartes secondaires repliées. Sur téléphone : onglets en bas, et **balayage latéral** sur le panneau pour passer à l'onglet suivant ou précédent.
- **Satellite détaillé** : fond « Satellite + rues + pistes » (image Esri, orthophoto IGN ≈ 20 cm en France, noms de rues et POI OpenFreeMap, pistes cyclables et voies vertes en vert épais ; les bandes cyclables sur chaussée ne figurent pas dans ces données). Le fond « Satellite » classique utilise aussi l'IGN en France.
- **Vue 3D** (bouton « Voir le parcours en 3D », carte Parcours) : relief (AWS Terrain Tiles), bâtiments en volume, parcours coloré selon le vent, curseur d'exagération du relief, mode Satellite / Plan, bouton « Survol » qui suit le parcours. Demande WebGL.
