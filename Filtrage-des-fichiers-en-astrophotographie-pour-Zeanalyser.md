## Filtrage des fichiers en astrophotographie pour Zeanalyser

Ce guide a pour objectif d'expliquer l'intérêt et les bonnes pratiques de filtrage des fichiers bruts en astrophotographie avant le processus de *stacking*, spécifiquement dans le cadre du projet **Zeanalyser**.

### Table des matières

1. [[Contexte et objectif](https://chatgpt.com/c/6871aa49-6a04-800f-9823-f8051cedbe63#contexte-et-objectif)](#contexte-et-objectif)
2. [[Pourquoi filtrer ?](https://chatgpt.com/c/6871aa49-6a04-800f-9823-f8051cedbe63#pourquoi-filtrer)](#pourquoi-filtrer)
3. [[Filtrage par indice de pollution lumineuse (Bortle)](https://chatgpt.com/c/6871aa49-6a04-800f-9823-f8051cedbe63#filtrage-par-indice-de-pollution-lumineuse-bortle)](#filtrage-par-indice-de-pollution-lumineuse-bortle)

   * 3.1. Définition de l'échelle de Bortle
   * 3.2. Avantages du tri par Bortle
   * 3.3. Mise en œuvre dans Zeanalyser
4. [[Filtrage par type de filtre optique](https://chatgpt.com/c/6871aa49-6a04-800f-9823-f8051cedbe63#filtrage-par-type-de-filtre-optique)](#filtrage-par-type-de-filtre-optique)

   * 4.1. Types de filtres courants
   * 4.2. Avantages du tri par filtre
   * 4.3. Mise en œuvre dans Zeanalyser
5. [[Filtrage par lieu de prise de vue](https://chatgpt.com/c/6871aa49-6a04-800f-9823-f8051cedbe63#filtrage-par-lieu-de-prise-de-vue)](#filtrage-par-lieu-de-prise-de-vue)

   * 5.1. Impact du site
   * 5.2. Avantages du tri par site
   * 5.3. Mise en œuvre dans Zeanalyser
6. [[Intégration dans Zeanalyser](https://chatgpt.com/c/6871aa49-6a04-800f-9823-f8051cedbe63#int%C3%A9gration-dans-zeanalyser)](#intégration-dans-zeanalyser)
7. [[Conclusion](https://chatgpt.com/c/6871aa49-6a04-800f-9823-f8051cedbe63#conclusion)](#conclusion)

---

## Contexte et objectif

Zeanalyser est une plateforme dédiée à l'analyse et au traitement automatisé d'images astrophotographiques. Le **stacking** (empilement) d'images permet d'améliorer le rapport signal sur bruit et de révéler des détails faibles. Pour garantir la qualité du résultat, il est impératif de pré-filtrer les images selon des critères métadonnées pertinents.

## Pourquoi filtrer ?

* **Homogénéité des données** : éviter de mélanger des images prises dans des conditions très variées.
* **Qualité du calibrage** : adapter flats, darks et offsets aux caractéristiques du jeu de fichiers.
* **Efficacité du traitement** : réduire les artefacts et optimiser les performances de Zeanalyser.

## Filtrage par indice de pollution lumineuse (Bortle)

### 3.1. Définition de l'échelle de Bortle

L'échelle de Bortle classe la pollution lumineuse en 9 niveaux (1 = ciel le plus pur, 9 = ciel urbain). Elle indique la visibilité des objets du ciel profond et l'intensité du fond de ciel.

### 3.2. Avantages du tri par Bortle

* **Uniformité du fond de ciel** : garantit un niveau de bruit constant.
* **Réduction des artefacts** : facilite l'ajustement des corrections photométriques.
* **Optimisation des temps de pose** : choisir la durée de pose adaptée à la pollution.

### 3.3. Mise en œuvre dans Zeanalyser

1. **En-têtes FITS** : inclure un champ `BORTLE` via scripts EXIF/FITS.
2. **Filtres de session** : configurer un filtre sur la métadonnée `BORTLE` dans l'interface.
3. **Rapports de qualité** : générer un résumé du nombre d'images par niveau Bortle avant stacking.

## Filtrage par type de filtre optique

### 4.1. Types de filtres courants

* **LRGB** : filtre passe-bas (Luminance) et canaux Rouge, Vert, Bleu.
* **Bandes étroites** : Hα, O III, S II, etc., isolant des longueurs d’onde spécifiques.

### 4.2. Avantages du tri par filtre

* **Cohérence spectrale** : empiler chaque canal séparément.
* **Calibration adaptée** : associer les bons flats et darks à chaque type.
* **Contrôle des artefacts** : éviter les mélanges de signaux incohérents.

### 4.3. Mise en œuvre dans Zeanalyser

1. **Convention de nommage** : suffixer les fichiers (`_Ha`, `_OIII`, `_R`, `_G`, `_B`).
2. **Filtres automatiques** : définir des règles dans le profil de projet pour chaque type.
3. **Statistiques par filtre** : afficher le nombre de frames et la qualité moyenne (FWHM, score).

## Filtrage par lieu de prise de vue

### 5.1. Impact du site

* **Seeing** : stabilité de l’atmosphère.
* **Pollution locale** : éclairage urbain ou industriel.
* **Horizon et obstacles** : arbres, bâtiments, relief.

### 5.2. Avantages du tri par site

* **Paramètres homogènes** : seeing et transparence similaires.
* **Calibrages locaux** : flats/darks créés sur place.
* **Réduction de la flexion** : même configuration matériel.

### 5.3. Mise en œuvre dans Zeanalyser

1. **Dossiers par site** : organiser les imports selon l’emplacement.
2. **Méta GPS** : extraire les coordonnées depuis les FITS.
3. **Filtrage** : utiliser le champ `SITE` pour regrouper et analyser.

## Intégration dans Zeanalyser

* **Profils de sessions** : préconfigurer des jeux de règles (Bortle, filtre, site).
* **Lignes de commande** : automatiser le filtrage avant lancement du stacking.
* **Rapports** : synthèse PDF/HTML détaillant le tri et la qualité des images.

## Conclusion

Le filtrage par indice Bortle, type de filtre optique et lieu de prise de vue constitue la première étape critique du flux de travail Zeanalyser. Il assure la cohérence des données, facilite le calibrage et maximise la qualité finale des images astrophotographiques.