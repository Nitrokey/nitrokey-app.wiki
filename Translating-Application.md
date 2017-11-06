# Translating Application

## MacOS
With [Brew.sh](https://brew.sh/):
5. Download and extract Nitrokey App: [link](https://github.com/Nitrokey/nitrokey-app/archive/master.zip)
1. Open terminal
2. Paste this into the terminal (see main page for detailed instructions): 
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
3. Install Qt (will download 300MB):
```
brew install qt
```
4. Run Linguist - a translation support tool for Qt:
```
/usr/local/Cellar/qt/5.9.2/libexec/Linguist.app/Contents/MacOS/Linguist
```
6. Open translation file for given language - eg. `nitrokey_en.ts`