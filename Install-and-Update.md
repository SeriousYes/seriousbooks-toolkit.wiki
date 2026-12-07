# Install and Update

## Windows (easiest)

You do not need Git, and you do not need to type any commands.

1. Open the [latest release](https://github.com/SeriousYes/seriousbooks-toolkit/releases/latest) and download **SeriousBooks-Toolkit-0.15.0-windows-install.zip**, then unzip it. (Or download [Install-SeriousBooks.bat](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/master/install/windows/Install-SeriousBooks.bat) directly. If your browser shows the text of the file, use **Save As** and keep the `.bat` ending.)
2. Double-click **Install-SeriousBooks.bat**.
3. If Windows warns that the file came from the internet, click **More info**, then **Run anyway**. The installer is a short open-source script; you can open it in Notepad first to read it.
4. When it says **All set**, close the window. Double-click the new **SeriousBooks Toolkit** shortcut on your Desktop (or in the Start menu).

The program is installed in `C:\Users\YourName\seriousbooks`. A `_master` folder is created there for author details you reuse (your name, copyright, Also By list). Your books can live in the same folder.

### Update on Windows

When a new version is out, the app can show a small banner. It checks GitHub at most once a day, says nothing when you are offline, and can be turned off under [[About]].

To update, open the Start menu, find **SeriousBooks Toolkit**, and choose **Update SeriousBooks Toolkit**. If the toolkit is open, the updater closes it, updates, and opens it again. Your books and the `_master` folder are left alone.

### Uninstall on Windows

Choose **Uninstall SeriousBooks Toolkit** in the same Start menu folder. This removes the program and its shortcuts. It never deletes your books or the `_master` folder.

## Mac (double-click)

1. Download [Install-SeriousBooks.zip](https://github.com/SeriousYes/seriousbooks-toolkit/raw/master/install/mac/Install-SeriousBooks.zip), unzip it, and double-click **Install-SeriousBooks.command**.
2. The first time, macOS may say it is from an unidentified developer. **Right-click** (or Control-click) the file, choose **Open**, then **Open** again.
3. You need Python 3.10 or newer. If it is missing, the installer tells you how to get it.

To update, open **Update SeriousBooks Toolkit** in `~/Applications`, or run the installer again.

## Linux (or a Mac terminal)

```bash
curl -fsSL https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/master/install/mac-linux/install.sh -o install-seriousbooks.sh
chmod +x install-seriousbooks.sh
./install-seriousbooks.sh
```

You can read the script before running it. To update, run it again.

## pip (for people who use Python)

The toolkit is not on PyPI. Install it from the release file instead. You need Python 3.10 or newer.

```bash
pip install https://github.com/SeriousYes/seriousbooks-toolkit/releases/download/v0.15.0/seriousbooks_toolkit-0.15.0-py3-none-any.whl
seriousbooks gui
```

On Windows, if you would rather not use the installer:

```
mkdir %USERPROFILE%\seriousbooks
cd /d %USERPROFILE%\seriousbooks
python -m venv .venv
.venv\Scripts\python -m pip install https://github.com/SeriousYes/seriousbooks-toolkit/releases/download/v0.15.0/seriousbooks_toolkit-0.15.0-py3-none-any.whl
.venv\Scripts\seriousbooks gui
```

To update a pip install, run the same `pip install` command again with the newer version number in the file name.

The official EPUB validator, **epubcheck**, is optional. It needs Java 11 or newer plus `pip install epubcheck`.

Next: [[Getting Started]].
