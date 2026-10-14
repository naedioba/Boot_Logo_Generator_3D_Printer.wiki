# Dépannage et FAQ

| Problème | Solution |
| --- | --- |
| « Windows a protégé votre ordinateur » | **Informations complémentaires → Exécuter quand même** (exe non signé) |
| Une police n'apparaît pas dans la liste | Choisissez son fichier .ttf / .otf avec **•••** |
| Le texte touche les bords | Diminuez **Largeur max.** ou fixez une taille plus petite |
| « Aucune image au format 1234_200x89.png » | Le dossier ne contient pas d'images nommées ainsi : vérifiez le dossier, ou réglez l'onglet Export à la main (voir [Autres imprimantes](Autres-imprimantes)) |
| L'aperçu ne se met pas à jour | Un champ contient une valeur invalide (couleur incomplète…) |
| Animation trop courte ou trop longue | Gardez le nombre d'images d'origine ; jouez sur **Images fixes à la fin** |
| Le bouton Manuel n'ouvre rien | Installez un lecteur PDF, ou ouvrez les manuels depuis le dossier `manuels/` du dépôt |

## Questions fréquentes

**Puis-je utiliser mon propre fond ?** Oui : onglet **Fond → Image**, puis choisissez le fichier. Il est recadré automatiquement.

**Les couleurs de l'écran sont différentes de l'aperçu ?** Laissez **Simuler les couleurs 16 bits (RGB565)** coché : l'aperçu montre alors les couleurs que l'écran peut afficher.

**L'outil modifie-t-il mon imprimante ?** Non. Il produit seulement des images ; c'est vous qui les réinsérez dans le firmware d'écran.

**Comment signaler un bug ?** Ouvrez une [issue](https://github.com/naedioba/Boot_Logo_Generator_3D_Printer/issues) en précisant l'imprimante, la version et une capture.
