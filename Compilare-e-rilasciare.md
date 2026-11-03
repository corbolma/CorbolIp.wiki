# Compilare e rilasciare

Non serve Visual Studio né l'SDK .NET: si usa il compilatore C# di .NET Framework 4.x incluso in Windows (`csc.exe`). Il codice è quindi in **C# 5** (niente `$"..."`, `?.`, `=>` nei membri, `nameof`).

## File
| File | Contenuto |
|---|---|
| `AppIP.cs` | l'app (widget, tray, raccolta dati, Jump List) |
| `Setup.cs` | l'installer, che contiene `AppIP.exe` come risorsa |
| `Version.cs` | versione condivisa da app e installer |
| `make-icon.ps1` | genera `appip.ico` e `icon-preview.png` |
| `build.bat` | compila `AppIP.exe` |
| `build-installer.bat` | compila app + installer in `dist\AppIP-Setup-X.Y.Z.exe` |
| `bump-version.ps1` | aggiorna la versione in `Version.cs` |

## Compilare
```bat
build.bat
build-installer.bat
```
Chiudi AppIP prima di compilare (`AppIP.exe /exit`), altrimenti l'exe è bloccato.

## Nuova versione
```bat
build-installer.bat patch     :: 1.0.1 -> 1.0.2
build-installer.bat minor     :: 1.0.1 -> 1.1.0
build-installer.bat 2.0.0     :: versione esplicita
```

## Pubblicare una release
```bat
git commit -am "AppIP 1.0.2: ..."
git tag v1.0.2
git push --follow-tags
gh release create v1.0.2 dist\AppIP-Setup-1.0.2.exe --title "AppIP 1.0.2" --notes "..."
```

## Comandi dell'app
| Argomento | Effetto |
|---|---|
| *(nessuno)* / `/front` | avvia, o porta in primo piano il widget se già aperta |
| `/topmost` | attiva/disattiva *Sempre in primo piano* |
| `/exit` | chiude l'istanza aperta |
| `/demo [light] [vpn] [compact]` | finestra con dati fittizi per gli screenshot; non legge né salva impostazioni e non disturba l'istanza normale |
