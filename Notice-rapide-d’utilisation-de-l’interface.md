
Le fichier analyse_gui.py implémente une interface graphique destinée à l’analyse d’images astronomiques.
Les intitulés des boutons en français sont définis dans zone.py.
Ci-dessous, la fonction de chaque bouton (à l’exception de Analyser et Empiler).

1. Zone de configuration générale
Parcourir
Sélectionne le dossier d’entrée ou le fichier log selon le champ concerné.

Organiser fichiers
Lance la procédure organize_files qui applique toutes les actions différées (déplacement, suppression, etc.) sur les fichiers analysés.

Envoyer Référence
Envoie l’image de référence calculée au programme principal via send_reference_to_main.

2. Analyse SNR
Appliquer Rejet SNR
Applique les rejets SNR définis par le curseur ou la sélection actuelle, grâce à apply_pending_snr_actions_gui.

3. Détection de traînées et paramètres
Les champs numériques (Sigma, seuils Canny, etc.) sont accompagnés d’infobulles pour aider à la saisie.

La case à cocher permet d’activer ou désactiver la détection des traînées.

4. Actions sur images rejetées
Trois options radio :

Déplacer vers un dossier de rejet

Supprimer définitivement

Ne rien faire (tout garder)

5. Boutons principaux
Analyser les images
Démarre l’analyse dans un thread dédié (start_analysis).

Visualiser les résultats
Ouvre une fenêtre de visualisation détaillée via visualize_results.

Ouvrir le fichier log
Lance le fichier log dans l’application système par défaut.

Gérer Marqueurs
Ouvre une fenêtre permettant de supprimer les marqueurs .astro_analyzer_run_complete dans les dossiers analysés.

Appliquer Recommandations
Applique la liste d’images recommandées et marque les autres pour suppression ou déplacement via _apply_recommendations_gui.

Retour / Quitter
Ferme l’interface ou renvoie le contrôle à l’application appelante (return_or_quit).

6. Fenêtre de visualisation
Lorsqu’on clique sur Visualiser les résultats, une nouvelle fenêtre propose :

Exporter Liste Recommandée (.txt)
Sauvegarde la liste des images recommandées dans un fichier texte via export_recommended_list.

Exporter Toutes Conservées
Exporte la totalité des images conservées.

Appliquer Rejet Starcount

Filter FWHM

Filter Eccentricity

Appliquer Rejet SNR
Ces quatre boutons appliquent respectivement les filtres ou rejets définis par les curseurs de la fenêtre de visualisation.

Appliquer Recommandations
Même fonction que dans la fenêtre principale, accessible depuis la visualisation.

Fermer
Ferme la fenêtre de visualisation et libère les ressources liées.

En utilisant ces commandes, vous pouvez :

Configurer l’analyse de vos images.

Lancer l’étude SNR ou la détection de traînées.

Appliquer des filtres sur les résultats.

Gérer l’export ou la suppression des fichiers identifiés comme de faible qualité.
