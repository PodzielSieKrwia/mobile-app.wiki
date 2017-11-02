# Windows
1. Instalujemy Chocolatey

Odpalamy cmd.exe z uprawnieniami admina i odpalamy poniższą instrukcję:

`@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"`

2. Odpalamy skrypt instalujący wszystkie niezbędne narzędzia

```
choco install jdk8 android-sdk intellijidea-community -y
```
Dodatkowo dla osób bez GITa 
```choco install git.install -y```

Android SDK niestety instaluje tylko narzędzia, a nie same SDK. Te trzeba samemu dociągnąć uruchamiając Android SDK Manager. Można się do niego dostać przez Start->Uruchom->android

Teraz pozostaje tylko ściągnąć repozytorium z GITa i możemy działać :)

# Mac