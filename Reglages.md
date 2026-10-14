# Réglages

Les tailles sont en pixels de l'image finale.

## Onglet Texte

| Réglage | Par défaut | Effet |
| --- | --- | --- |
| Texte | CREALITY | Texte principal |
| Police | Arial Black (Windows) | Polices installées, ou fichier .ttf / .otf via **•••** |
| Taille | 0 (auto) | 0 = le texte remplit la largeur maximale |
| Espacement des lettres | 0 | Négatif = lettres resserrées |
| Décalage vertical | 0 | Monte (négatif) ou descend (positif) tout le bloc de texte |
| Largeur max. (auto) | 88 % | Largeur occupée par le texte en taille automatique |
| Couleur finale du texte | #F6F6FF | Couleur à la dernière image |
| Couleur du contour | #9AA6D0 | Couleur du tracé (style contour) |
| Couleur de départ du remplissage | #5A658B | Couleur au début du fondu |

## Onglet 2e ligne

<img src="https://raw.githubusercontent.com/naedioba/Boot_Logo_Generator_3D_Printer/main/docs/deux_lignes.png" width="400" alt="2 lignes">

| Réglage | Par défaut | Effet |
| --- | --- | --- |
| Ajouter une 2e ligne | Décoché | Affiche un second texte sous le premier |
| Texte | ENDER-3 V3 SE | Texte de la 2e ligne |
| Police | Même que la ligne 1 | Ou toute autre police |
| Taille | 0 (auto) | 0 = 45 % de la 1re ligne |
| Espacement des lettres | 1 | Comme pour la ligne 1 |
| Écart entre les lignes | 4 | Espace vertical entre les lignes |
| Couleur finale de la 2e ligne | #8FD3E8 | Couleur propre à la 2e ligne |

En taille automatique, les deux lignes sont dimensionnées et centrées ensemble.

## Onglet Animation

| Réglage | Par défaut | Effet |
| --- | --- | --- |
| Style | Contour tracé puis remplissage | Voir [Styles d'animation](Styles-animation) |
| Nombre d'images | 39 | Doit égaler celui de l'original |
| Images fixes à la fin | 0 | Garde le logo final affiché plus longtemps |
| Variante du tracé (graine) | 7 | Change l'ordre de tracé des contours |

## Onglet Fond

![Fonds](https://raw.githubusercontent.com/naedioba/Boot_Logo_Generator_3D_Printer/main/docs/fonds.png)

*De gauche à droite : nappe de points, couleur unie, dégradé, image (fond d'origine).*

| Type | Réglages utilisés |
| --- | --- |
| Nappe de points ondulée | Couleur 1 = fond, couleur 2 = points |
| Couleur unie | Couleur 1 |
| Dégradé vertical | Couleur 1 en haut, couleur 2 en bas |
| Image | Fichier choisi via **•••**, recadré aux dimensions des images |

## Onglet Export

| Réglage | Par défaut | Effet |
| --- | --- | --- |
| Dimensions (L × H) | 200 × 89 | Taille des images générées |
| N° de la 1re image | 2386 | Puis +1 pour chaque image |
| Modèle de nom | `{id}_{w}x{h}.png` | `{id}` numéro, `{w}` largeur, `{h}` hauteur, `{i}` index (0…), `{n}` rang (1…) |
| Simuler les couleurs 16 bits (RGB565) | Coché | Montre les couleurs que l'écran peut réellement afficher |
