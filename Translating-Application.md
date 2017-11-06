# Translating Application

## MacOS
### With [Brew.sh](https://brew.sh/)
1. Download and extract Nitrokey App: [link](https://github.com/Nitrokey/nitrokey-app/archive/master.zip)
1. Open terminal
2. Paste this into the terminal (see main page for detailed instructions): 
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
3. Install Qt (will download 300MB):
```
brew install qt
```
Make a note of the downloaded version, e.g. here it is 5.9.2:
```
Summary
/usr/local/Cellar/qt/5.9.2: 9,021 files, 279.6MB
```
4. Run Linguist - a translation support tool for Qt from the directory mentioned earlier (note the path may be different due to other version number of Qt framework):
```
/usr/local/Cellar/qt/5.9.2/libexec/Linguist.app/Contents/MacOS/Linguist
```
## Translation
With Linguist application:
1. Open translation file (`*.ts`) in Nitrokey App direcitory for given language - eg. `i18n/nitrokey_en.ts`
2. Translate the strings and mark them as finished
3. Send the changed `*.ts` files in compressed archive to `support@nitrokey.com` or make a pull request to Github.

Detailed manual for Linguist (and the translation process as a whole) is available at Qt Framework's [site](http://doc.qt.io/qt-5/qtlinguist-index.html).