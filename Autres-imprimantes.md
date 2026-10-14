# Autres imprimantes

L'outil convient à toute imprimante dont l'animation de démarrage est **une suite d'images**. Les réglages par défaut correspondent à l'Ender-3 V3 SE, mais tout est modifiable.

## Démarche

1. Sauvegardez le firmware d'écran d'origine de votre imprimante.
2. Extrayez les images de l'animation de démarrage avec l'outil adapté à cet écran.
3. Notez **le nombre d'images, leurs dimensions et leur nommage**.
4. Si les fichiers sont nommés comme `1234_200x89.png`, utilisez **Analyser un dossier** : tout est repris automatiquement.
5. Sinon, réglez à la main dans l'onglet **Export** : dimensions, numéro de la 1re image et **modèle de nom** ; puis le **nombre d'images** dans l'onglet **Animation**.
6. Générez les images, réinsérez-les et flashez l'écran.

## Exemples de modèles de nom

| Nommage d'origine | Modèle à saisir |
| --- | --- |
| `2386_200x89.png` | `{id}_{w}x{h}.png` |
| `boot_01.png`, `boot_02.png`… | `boot_{n:02d}.png` |
| `frame0.png`, `frame1.png`… | `frame{i}.png` |

> ⚠ La règle d'or reste la même : **même nombre d'images, mêmes dimensions, mêmes noms** que l'original.

Vous avez réussi sur une autre imprimante ? Partagez le modèle et les réglages dans une [issue](https://github.com/naedioba/Boot_Logo_Generator_3D_Printer/issues) pour compléter cette page.
