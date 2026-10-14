# Installing

## Windows version (recommended)

1. Open the [Releases](https://github.com/naedioba/Boot_Logo_Generator_3D_Printer/releases) page and download `Generateur_Logo_Demarrage.exe`.
2. Double-click the file. No installation is needed; the first launch takes a few seconds.
3. If Windows shows “Windows protected your PC”, click **More info → Run anyway**. This message appears because the exe is not digitally signed.

## From source (Windows, macOS, Linux)

Python 3.9 or later is required.

```bash
git clone https://github.com/naedioba/Boot_Logo_Generator_3D_Printer.git
cd Boot_Logo_Generator_3D_Printer
pip install -r requirements.txt
python generateur_logo_demarrage.py
```

## Building the exe yourself

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name Generateur_Logo_Demarrage --icon icone.ico --add-data "icone.ico;." --add-data "manuels;manuels" generateur_logo_demarrage.py
```

The exe is created in the `dist/` folder.

➡ Next: [[Getting started|Getting-started]]
