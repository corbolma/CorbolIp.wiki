# Guida utente

## Il widget
Il widget resta **incollato al desktop**: sta sotto le finestre aperte, rimane visibile quando premi **Win+D** e non compare in Alt+Tab.

- **Spostarlo:** trascinalo col mouse; la posizione viene ricordata.
- **Copiare un valore:** clic sul nome macchina, IP, IP pubblico, gateway o DNS → compare *"copiato ✓"*.
- **Menu:** tasto destro sul widget.

### Le righe
| Riga | Contenuto |
|---|---|
| Titolo | nome macchina (clic per copiarlo) e dominio, se presente |
| **PUB** | IP pubblico, aggiornato ogni 5 minuti e quando cambia la rete |
| **PING** | latenza verso il router (**GW**) e Internet (**NET**); solo se il ping è attivo |
| **VPN** | IP e nome della VPN, solo se una VPN è attiva |
| **RETE** (in inglese **SPEED**) | velocità di download ↓ e upload ↑, con grafico degli ultimi 60 secondi |
| Schede | per ogni scheda: nome (e per il Wi-Fi: rete e segnale), **IP**, **GW**, **DNS** |

Colori del ping: **verde** sotto 60 ms, **giallo** fino a 150 ms, **rosso** oltre o in timeout.
Quando c'è una VPN attiva compaiono il badge arancione **VPN** e la barra laterale arancione.

## L'icona vicino all'orologio
- **Passaggio del mouse:** nome macchina, IP e IP pubblico
- **Clic:** notifica con IP, DNS e VPN
- **Doppio clic:** mostra/nasconde il widget
- **Tasto destro:** stesso menu del widget

Su Windows 11 l'icona può finire sotto la freccia **^**: trascinala sulla barra per tenerla sempre visibile.

## Il menu
| Voce | Cosa fa |
|---|---|
| *AppIP X.Y.Z* | versione in uso |
| Mostra widget | mostra o nasconde il widget |
| Aggiorna | rilegge subito tutte le informazioni |
| Copia tutto | copia negli appunti tutti i dati, MAC compresi |
| Schede di rete | scegli quali schede mostrare; *Nascondi schede virtuali* (Hyper-V, WSL, VMware, VirtualBox, Docker, Bluetooth) è attivo di default |
| Aspetto | tema automatico/scuro/chiaro, opacità, modalità compatta |
| Ping | disattivato (default) oppure ogni 2, 5, 10, 30, 60 secondi |
| Lingua / Language | automatica (come Windows), italiano, inglese o altre lingue disponibili: vedi [[Lingue e traduzioni|Lingue-e-traduzioni]] |
| Sempre in primo piano | il widget resta sopra a tutte le finestre |
| Avvia con Windows | avvio automatico all'accesso |
| Informazioni su AppIP | versione, autore, licenza MIT e link al progetto su GitHub |
| Esci | chiude AppIP |

## La barra delle applicazioni
Se hai fissato AppIP dal menu Start, il tasto destro sulla sua icona mostra (solo mentre è in esecuzione):
- **Mostra in primo piano**: porta il widget sopra le finestre finché non clicchi altrove
- **Sempre in primo piano (sì/no)**
- **Esci da AppIP**

Se le voci non ci sono, AppIP non è in esecuzione. Un clic sull'icona la avvia, oppure, se è già aperta, porta il widget in primo piano.

## Dove sono le impostazioni
`%APPDATA%\AppIP\settings.txt`. Cancellando il file AppIP riparte con le impostazioni predefinite.
