# Distribuzione aziendale

AppIP si installa **per utente**, senza permessi di amministratore. Va quindi eseguita nel contesto dell'utente (script di logon, Intune "User context", ecc.), non come SYSTEM.

## Comandi
| Operazione | Comando | Exit code |
|---|---|---|
| Installazione / aggiornamento silenzioso | `AppIP-Setup-X.Y.Z.exe /silent` | 0 = ok, 3 = saltata (installata una versione più recente), 2 = errore |
| Forzare un downgrade | `AppIP-Setup-X.Y.Z.exe /silent /force` | 0 = ok |
| Disinstallazione silenziosa | `"%LOCALAPPDATA%\Programs\AppIP\Uninstall.exe" /uninstall /silent` | 0 = ok |

In modalità silenziosa:
- l'avvio con Windows viene attivato alla prima installazione e mantenuto com'è negli aggiornamenti;
- AppIP viene avviata al termine;
- non viene creato il collegamento sul desktop.

## Cosa viene scritto
| Elemento | Percorso |
|---|---|
| Programma | `%LOCALAPPDATA%\Programs\AppIP\AppIP.exe`, `Uninstall.exe` |
| Menu Start | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\AppIP.lnk` (AppUserModelID `AppIP.Widget`) |
| Avvio automatico | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\AppIP` |
| App installate | `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\AppIP` |
| Impostazioni | `%APPDATA%\AppIP\settings.txt` |

## Lingua
AppIP e l'installer seguono la lingua di Windows (italiano, inglese o un'altra lingua inclusa; altrimenti inglese). Per imporre una lingua scrivi `lang=it` o `lang=en` in `%APPDATA%\AppIP\settings.txt` prima dell'installazione: la usano sia l'installer sia l'app. Vedi [[Lingue e traduzioni|Lingue-e-traduzioni]].

## Rilevare la versione installata
```powershell
(Get-Item "$env:LOCALAPPDATA\Programs\AppIP\AppIP.exe").VersionInfo.FileVersion
# oppure
(Get-ItemProperty HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\AppIP).DisplayVersion
```

## Rete
- IP pubblico: HTTPS verso `api.ipify.org`, `icanhazip.com`, `checkip.amazonaws.com` (ogni 5 minuti e a ogni cambio di rete)
- Ping (solo se attivato dall'utente): ICMP verso il gateway, `1.1.1.1`, `8.8.8.8`

## Fissare l'icona sulla barra per tutti
Si può fare con un file di layout della barra delle applicazioni (criterio di gruppo / Intune), usando il collegamento del menu Start indicato sopra.
