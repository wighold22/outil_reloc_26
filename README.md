# outil_reloc_26 — explorer et comparer des catalogues de sismicité

**outil_reloc_26** est une page web autonome (un seul fichier, `outil_reloc_26.html`) pour afficher, comparer et analyser des catalogues de séismes : carte, coupes à l'échelle 1:1, vue 3D, failles, stations, mécanismes au foyer, familles du template matching, statistiques et figures prêtes pour un article ou une présentation.

- **Rien à installer** : on ouvre `outil_reloc_26.html` dans un navigateur récent (Firefox, Chrome, Edge, Safari).
- **Vos données restent chez vous** : les fichiers sont lus par le navigateur, sur votre ordinateur. Rien n'est envoyé sur un serveur (sauf si vous interrogez vous-même un service web FDSN).
- **Tous les formats courants** : CSV et texte de toute forme, Excel, QuakeML, SeisComP, hypoDD, GrowClust, NonLinLoc, FMHex, shapefile, GeoJSON, KML, StationXML, services web FDSN… Ce qui n'est pas reconnu se règle colonne par colonne dans l'assistant d'import.

---

## Démarrer en 1 minute

1. Téléchargez `outil_reloc_26.html` (bouton « Download raw file » sur GitHub) et, pour essayer, le dossier [`exemples/`](exemples/).
2. Ouvrez `outil_reloc_26.html` dans votre navigateur (double-clic).
3. Cliquez sur **＋ Importer** (ou touche **I**), choisissez le type de données et les fichiers — ou glissez simplement les fichiers n'importe où sur la page.
4. Vérifiez le fichier lu dans l'assistant, puis **Ajouter**.

Les fichiers importés sont **gardés dans votre navigateur** : à la prochaine ouverture de la page, ils sont rechargés tout seuls (section *Importer des données*, à gauche).

> Une connexion internet est nécessaire pour les fonds de carte et pour les bibliothèques chargées à l'ouverture (Leaflet pour la carte ; lecture des fichiers Excel et export PDF chargés à la demande).

---

## Importer des données

### Les cinq types de données

| Type | Formats lus | Indispensable | Utile |
|---|---|---|---|
| ● **Séismes** | CSV / TXT (tout séparateur, décimale point ou virgule), Excel (`.xlsx`, `.xls`, `.ods`), QuakeML, SeisComP XML, hypoDD `.reloc`, catalogue GrowClust, NonLinLoc `.hyp`, texte FDSN, GeoJSON / KML de points | latitude, longitude, profondeur | date et heure, magnitude, identifiant, erreurs (erh, erz), RMS, cluster, classe de qualité |
| ◐ **Mécanismes au foyer** | FMHex (CSV, dont FMHex24), CSV / TXT, QuakeML avec mécanismes | latitude, longitude, azimut, pendage et glissement d'un plan nodal | 2e plan (sinon calculé), profondeur, magnitude, date, qualité (A à D), référence |
| ╱ **Failles** | Shapefile (`.shp` + `.dbf` + `.prj`, ou le tout en `.zip`), GeoJSON, KML, CSV avec une colonne WKT (SEFPAF, FACT…), CSV de segments (`lon1, lat1, lon2, lat2`) ou de points successifs (identifiant, lon, lat), texte GMT (segments séparés par `>`) | la géométrie | nom, système, cinématique, pendage, direction du pendage, tracé représentatif |
| ▲ **Stations** | StationXML, inventaire SeisComP, CSV / TXT, texte FDSN | code station, latitude, longitude | réseau, altitude |
| ≋ **Familles TM** (template matching) | détections au format SISMalp (année mois jour heure minute seconde … famille en 11e colonne), CSV / TXT | date de chaque détection et numéro de famille | corrélation, identifiant du séisme |

Les familles TM sont **rattachées aux séismes d'un catalogue déjà importé** : par identifiant s'il y en a un, sinon par le temps (une détection est rattachée au séisme le plus proche avec *t*<sub>séisme</sub> − *t*<sub>détection</sub> entre −3,5 et +1 s ; réglable). La couleur « famille TM » s'applique ensuite à tous les catalogues.

### L'assistant d'import, étape par étape

1. **Type de données** — reconnu d'après le contenu (badge *reconnu*) ; un clic suffit pour le changer.
2. **Lecture du fichier** — format, séparateur, ligne d'en-tête, décimale, lignes à sauter, feuille Excel : tout est détecté, tout se force à la main.
3. **Colonnes** — un aperçu du fichier, avec **au-dessus de chaque colonne** un menu pour dire ce qu'elle contient (latitude, profondeur, date…). Les colonnes reconnues sont déjà réglées ; les rôles indispensables manquants sont signalés en rouge. Pour les séismes, les colonnes sans rôle sont **gardées** (couleur et filtre « selon une colonne », fiche du séisme, export CSV) ; « ✕ ne pas garder » les écarte. Dessous, les **conventions** : projection des coordonnées, profondeur en km ou en m, positive vers le bas ou vers le haut (altitude), dates jour/mois ou mois/jour.
4. **Résultat** — ce qui sera ajouté (nombre, étendue, dates, magnitudes, conversions faites) et les lignes écartées, avec la raison. Puis **Ajouter**.

**⬇ convertir au format standard** enregistre le fichier traduit (colonnes nommées, profondeur en km, dates ISO en UTC, coordonnées en WGS84) : pratique pour le réutiliser ou le partager.

Dans la liste *Fichiers importés* (panneau de gauche), chaque fichier se recentre (⌖), se modifie (✎ : type, lecture, colonnes), se convertit (⬇) ou se retire (✕).

### Autres sources

- **Service web FDSN** (🌐) : séismes ou stations dans la vue de la carte, un rectangle ou sans limite, sur une période, au-dessus d'une magnitude. Services proposés : BCSF-Rénass (France), EMSC, USGS, INGV, GFZ GEOFON, ISC pour les séismes ; EPOS-France (Résif), EarthScope (IRIS), INGV, GFZ pour les stations ; ou toute autre adresse FDSN. Si un service refuse de répondre à la page (protection du navigateur), un lien permet d'enregistrer le résultat puis de le glisser sur la page.
- **Coller un tableau** (📋) : copié d'un tableur, d'un article ou d'un fichier texte.

### Ce qui est reconnu tout seul

- **Noms de colonnes** en français ou en anglais, avec ou sans unités ni accents : `lat`, `latitude`, `Lat_WGS84`, `prof`, `depth_km`, `Profondeur (m)`, `altitude`, `Ml`, `mag`, `evid`, `Numéro`, `strike1`, `pendage`, `Fault_name`, `réseau`…
- **Coordonnées** : degrés WGS84 ; Lambert-93, Lambert CC42 à CC50 et Lambert II étendu reconnus d'après les valeurs (ou le fichier `.prj` d'un shapefile) et convertis en WGS84. Pour l'UTM (zones 28 à 38 N) ou le Web Mercator, la zone ne se devine pas : l'assistant le signale et on la choisit dans les conventions (le `.prj` d'un shapefile suffit). (Lambert II : sans changement de datum, écart possible d'une centaine de mètres.)
- **Dates** (toujours en UTC) : ISO `2024-03-01T12:00:03.5`, `2024-03-01 12:00:03`, `01/03/2024 12:00:03` (ou mois/jour/année au choix), date et heure dans deux colonnes, colonnes année / mois / jour / heure / minute / seconde, `20240301120003`, année décimale, dates Excel, secondes depuis 1970.
- **Profondeurs** : en km ou en m (d'après le nom de la colonne ou les valeurs), positives vers le bas ou altitudes négatives.
- **Formats sans en-tête** : hypoDD `.reloc` (erreurs EX, EY, EZ converties en km), GrowClust (les séismes non relocalisés, nbranch = 1, sont écartés), détections TM au format SISMalp.

### Formats standard (pour préparer ses fichiers directement)

Séismes (CSV) :
```
evid,time,latitude,longitude,depth_km,mag,erh_km,erz_km,rms_s,cluster,classe
ev0001,2024-03-01T12:00:03.50,44.5123,6.7012,5.2,1.3,0.4,0.8,0.12,3,A
```
Mécanismes au foyer (modèle FMHex) :
```
n,date,lat0,lon0,depth0,mw0,mi0,strike1,dip1,rake1,strike2,dip2,rake2,q,reference,city
```
Stations :
```
network,station,latitude,longitude,elevation_m
```
Familles TM :
```
time,famille
2024-03-01T12:00:04.75,17
```
Failles : GeoJSON (`LineString` ou `MultiLineString`) avec les propriétés `Fault_name`, `ID`, `Fault_System`, `Source`, `Kinematics`, `Strike`, `Dip`, `DipDir`, `Length`, `Trace_rep` (modèle SEFPAF (Mobray et al. 2026)).

---

## Même séisme dans plusieurs catalogues

Pour comparer des catalogues séisme par séisme (écarts de localisation, « mêmes séismes », filtre « communs »), outil_reloc_26 reconnaît le même séisme d'un catalogue à l'autre : **même identifiant**, sinon **temps origine à ±2 s et moins de 15 km d'écart**. Ces seuils se règlent dans *Importer des données › même séisme dans plusieurs catalogues*.

---

## Ce que la page sait faire

- **Carte** : fonds IGN (plan, photos, estompage), OpenTopoMap, Esri (topographie, satellite, ombrage, gris) et surcouches (relief, pentes, géologie) ; légende, nord, échelle ; couleur des séismes par catalogue, profondeur, temps, magnitude, cluster, famille TM, classe de qualité ou n'importe quelle colonne ; taille selon la magnitude ; erreurs ; recherche d'un lieu ou d'un événement.
- **Filtres** : période (aussi à la souris sur la frise du temps), profondeur, magnitude, classe de qualité, erreurs, séismes communs aux catalogues, règles sur n'importe quelle colonne.
- **Coupes** à l'échelle 1:1 : A-B (touche **C**), brisée, perpendiculaire à une faille, en série, éclatée par catalogue. La coupe **remplit tout le panneau** en restant à l'échelle (au-delà de A et B, en gris, le prolongement) ; zoom à la molette ; topographie, failles coupées avec leur pendage, mécanismes au foyer, stations, histogramme de profondeur, dessins et polygones (CSV des séismes du polygone).
- **3D** : bloc orientable, gamme de profondeur réglable, plan ajusté, coupe A-B, annotations.
- **Tranches**, **analyses** (magnitudes, valeur b, densité, taux), **comparaison** de catalogues (écarts, mêmes séismes, structures), **groupes** (familles TM, DBSCAN, migration), **mécanismes** (diagramme de Kaverina), **animation** (vidéo ou GIF).
- **Stations** : couleur par réseau, taille, noms (couleur et taille de la police réglables).
- **Failles** : une couleur pour toutes ou une par faille, épaisseur, noms, pendage réglable faille par faille pour les coupes.
- **Figures** : PNG haute résolution, SVG (à retoucher dans Inkscape ou Illustrator), planche multi-figures (PNG, SVG, PDF), **tout exporter** en un zip ; vues et styles enregistrés, exportables en JSON.

Raccourcis : **I** importer · **C** coupe A-B · **Z** zone · **M** mesure · **L** lieu · **E** événement · **F** carte ↔ figures · **1…8** groupes de figures · **R** chercher un réglage · **T** thème clair ou sombre · **Ctrl+Z / Ctrl+Y** annuler / refaire · **?** aide.

---

## Mémoire du navigateur

- Les fichiers importés (leur contenu et vos réglages de lecture) sont gardés dans la base locale du navigateur (IndexedDB) ; les réglages de la page (styles, vues, filtres) dans son stockage local. Rien ne quitte votre ordinateur.
- C'est propre **à un navigateur sur un ordinateur** : pour retrouver une analyse ailleurs, réimportez les fichiers (et exportez vos vues et styles en JSON).
- La case *les garder dans ce navigateur* (section *Importer des données*) désactive cette mémoire ; effacer les données de navigation du navigateur l'efface aussi.
- En navigation privée, les fichiers restent le temps de la séance seulement.

---

## Exemples

Le dossier [`exemples/`](exemples/) contient un jeu de données **synthétique** (inventé : un essaim sur une faille normale fictive dans les Pyrénées centrales) dans tous les formats :

| Fichier | Contenu |
|---|---|
| `seismes_catalogue.csv` | 600 séismes, format standard |
| `seismes_relocalises.reloc` | les mêmes séismes relocalisés (hypoDD) : retrouvés dans le catalogue par le temps |
| `seismes_fdsn.txt` | les plus forts, au format texte des services web FDSN |
| `seismes_format_libre.txt` | un fichier « fait main » à traduire : Lambert-93, point-virgule, décimale virgule, date et heure séparées, altitude en mètres |
| `seismes_excel.xlsx` | classeur Excel à deux feuilles |
| `seismes_quakeml.xml` | QuakeML, dont 8 séismes avec un mécanisme au foyer |
| `mecanismes_fmhex.csv` | mécanismes au modèle FMHex (plusieurs solutions publiées pour certains séismes) |
| `mecanismes_simple.txt` | un seul plan nodal par ligne (le second est calculé) |
| `failles.geojson`, `failles_wkt.csv`, `failles_lambert93.zip`, `failles_gmt.txt` | les mêmes failles en GeoJSON, en CSV avec WKT (modèle SEFPAF), en shapefile Lambert-93 et en texte GMT |
| `stations.csv`, `stations_stationxml.xml` | 12 stations de deux réseaux |
| `familles_tm.txt` | détections du template matching au format SISMalp (14 familles) |

---

## Limites connues

- Il faut une connexion internet pour ouvrir la page (bibliothèque de carte) et pour les fonds de carte.
- Tout est en mémoire dans le navigateur : quelques centaines de milliers de séismes restent fluides sur un ordinateur récent ; au-delà, filtrez ou découpez vos catalogues.
- GeoPackage et KMZ ne sont pas lus directement : exportez-les en GeoJSON ou en shapefile (QGIS), ou dézippez le KMZ.

## Licence

À compléter (par exemple MIT ou CeCILL-B) avant de rendre le dépôt trop publique ????

---

*In English, briefly:* outil_reloc_26 is a single, self-contained HTML page to map, cross-section (true 1:1 scale), view in 3D and compare earthquake catalogues, with faults, stations, focal mechanisms and template-matching families. Open `outil_reloc_26.html` in a browser, click **＋ Importer** (or drop files on the page): CSV/TXT, Excel, QuakeML, SeisComP XML, hypoDD, GrowClust, NonLinLoc, FMHex, shapefile, GeoJSON, KML, StationXML and FDSN web services are recognised, and any other table can be mapped column by column. Files stay in your browser (IndexedDB); nothing is uploaded. The interface is in French.
