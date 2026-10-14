# Installation

## Version Windows (recommandée)

1. Ouvrez la page [Releases](https://github.com/naedioba/Boot_Logo_Generator_3D_Printer/releases) et téléchargez `Generateur_Logo_Demarrage.exe`.
2. Double-cliquez sur le fichier. Aucune installation n'est nécessaire ; le premier lancement prend quelques secondes.
3. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur **Informations complémentaires → Exécuter quand même**. Ce message apparaît parce que l'exe n'est pas signé numériquement.

## Depuis le code source (Windows, macOS, Linux)

Python 3.9 ou plus récent est requis.

```bash
git clone https://github.com/naedioba/Boot_Logo_Generator_3D_Printer.git
cd Boot_Logo_Generator_3D_Printer
pip install -r requirements.txt
python generateur_logo_demarrage.py
```

## Compiler l'exe soi-même

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name Generateur_Logo_Demarrage --icon icone.ico --add-data "icone.ico;." --add-data "manuels;manuels" generateur_logo_demarrage.py
```

L'exe est créé dans le dossier `dist/`.

➡ Suite : [[Prise en main|Prise-en-main]]
