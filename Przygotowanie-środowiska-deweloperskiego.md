# Windows
## 1. Instalujemy Chocolatey

Odpalamy cmd.exe z ****uprawnieniami admina**** i odpalamy poniższą instrukcję:

`@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"`

## 2. Odpalamy skrypt instalujący wszystkie niezbędne narzędzia

```
choco install -y jdk8 python2 android-sdk chocolatey-core.extension dotnet4.5.2 nodejs.install visualstudiocode
```
Dodatkowo dla osób bez GITa 
```choco install git.install -y```

## 3. Ściągamy odpowiednie Android SDK
Android SDK niestety instaluje tylko narzędzia, a nie same SDK. Te trzeba samemu dociągnąć uruchamiając Android SDK Manager. Można się do niego dostać przez Start->Uruchom->android

Dla naszego projektu ściągamy SDK w wersji Android 6.0 (API 23)
* Android SDK
* Intel x86 Atom_64 System Image
* Google APIs Intel x86 Atom_64 System Image
* Google APIs

## 4. Native Script
```
    npm install -g nativescript

```

Teraz pozostaje tylko ściągnąć repozytorium z GITa i odpalamy bedac w katalogu projektu komendy:

```
    npm install

    tns run android

```
# Mac

Follow instractions:
[Native Script](https://docs.nativescript.org/start/quick-setup)