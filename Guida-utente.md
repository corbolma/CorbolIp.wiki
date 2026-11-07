# Guida utente

## Il widget
Il widget resta **incollato al desktop**: sta sotto le finestre aperte, rimane visibile quando premi **Win+D** e non compare in Alt+Tab.

- **Spostarlo:** trascinalo col mouse; la posizione viene ricordata.
- **Copiare un valore:** clic sul nome macchina o su qualsiasi valore (IP, IPv6, IP pubblico, gateway, DNS, MAC, Wi-Fi) → compare *"copiato ✓"*.
- **Menu:** tasto destro sul widget.

### Le righe
| Riga | Contenuto |
|---|---|
| Titolo | nome macchina (clic per copiarlo) e dominio, se presente |
| **PUB** | IP pubblico, aggiornato ogni 5 minuti e quando cambia la rete |
| **PUB6** | IP pubblico IPv6; solo con *Dettagli da mostrare → IPv6* |
| **PING** | latenza verso il router (**GW**) e Internet (**NET**); solo se il ping è attivo |
| **VPN** | IP e nome della VPN, solo se una VPN è attiva |
| **RETE** (in inglese **SPEED**) | velocità di download ↓ e upload ↑, con grafico degli ultimi 60 secondi |
| Schede | per ogni scheda: nome (e per il Wi-Fi: rete e segnale), **IP**, **IPv6**, **GW**, **DNS**, **MAC**, **Wi-Fi** (vedi sotto) |

### Dettagli delle schede
Dal menu **Dettagli da mostrare** scegli quali righe vedere:

| Dettaglio | Cosa mostra | Default |
|---|---|---|
| IPv6 | indirizzo IPv6 della scheda (globale, quello stabile e non quelli temporanei) e la riga **PUB6**; il widget si allarga | spento |
| Indirizzo MAC | riga **MAC** | acceso |
| DHCP o statico | a destra dell'IP: *DHCP · 7h* (tempo alla scadenza del lease) oppure *statico* | acceso |
| Dettagli Wi-Fi | riga **Wi-Fi**: banda (2.4 / 5 / 6 GHz), canale, standard (Wi-Fi 4/5/6/6E/7) e velocità del collegamento | acceso |

*Copia tutto* include sempre tutti i dettagli, anche quelli nascosti: IPv6 e DNS IPv6, server DHCP e data di scadenza del lease, potenza del segnale Wi-Fi in dBm.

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
| *Aggiorna ad AppIP X.Y.Z...* | compare solo quando c'è una nuova versione |
| Copia tutto | copia negli appunti tutti i dati, MAC compresi |
| Test velocità... | apre la finestra del test di velocità della linea (vedi sotto) |
| Schede di rete | scegli quali schede mostrare; *Nascondi schede virtuali* (Hyper-V, WSL, VMware, VirtualBox, Docker, Bluetooth) è attivo di default |
| Dettagli da mostrare | IPv6, indirizzo MAC, DHCP o statico, dettagli Wi-Fi (vedi sopra) |
| Aspetto | tema automatico/scuro/chiaro, opacità, modalità compatta |
| Ping | disattivato (default) oppure ogni 2, 5, 10, 30, 60 secondi |
| Lingua / Language | automatica (come Windows), italiano, inglese o altre lingue disponibili: vedi [[Lingue e traduzioni|Lingue-e-traduzioni]] |
| Sempre in primo piano | il widget resta sopra a tutte le finestre |
| Avvia con Windows | avvio automatico all'accesso |
| Aggiornamenti | *Controlla ora*, oppure *Controlla automaticamente* una volta al giorno (spento di default). Vedi [[Domande frequenti|Domande-frequenti]] |
| Informazioni su AppIP | versione, autore, licenza MIT e link al progetto su GitHub |
| Esci | chiude AppIP |

## Test velocità
Dal menu **Test velocità...** si apre una finestra che misura la connessione a Internet (ADSL, fibra, 4G...). Il test parte solo quando premi **Avvia** e dura circa 20 secondi; **Interrompi** lo ferma.

| Valore | Cosa misura |
|---|---|
| **Latenza** | tempo di andata e ritorno verso il server, in ms (mediana di 10 misure). Sotto c'è il **jitter**, cioè quanto varia la latenza da una misura all'altra, e il metodo usato: **ICMP** (ping) oppure **HTTP** se la rete blocca il ping |
| **Download** | velocità di ricezione in Mbit/s, con 6 connessioni in parallelo per 10 secondi |
| **Upload** | velocità di invio in Mbit/s, con 4 connessioni in parallelo per 10 secondi |

**Copia risultato** copia una riga pronta da incollare in una mail o in un ticket, ad esempio:
*Test velocità 07/11/2026 17:14 - Download 373 Mbit/s · Upload 437 Mbit/s · Latenza 87 ms (jitter 38,1 ms, ICMP) - speed.cloudflare.com (MXP)*.
La sigla tra parentesi è il centro dati che ha risposto (MXP = Milano).

### Server
Di default il test usa `speed.cloudflare.com`. Nel campo **Server** puoi scrivere:
- l'indirizzo base di un server compatibile con le API di Cloudflare (`/__down`, `/__up`), ad esempio `https://speed.example.com`: test completo;
- l'indirizzo di un **file** da scaricare, ad esempio su un server aziendale (`https://server/test.bin`): solo latenza e download. Il file deve essere abbastanza grande da non finire prima di 10 secondi (con una linea veloce servono centinaia di MB).

Il server scelto viene ricordato; **Predefinito** torna a Cloudflare.

### Da sapere
- Il test usa tutta la banda disponibile: durante la misura le altre attività di rete rallentano, e altri download in corso abbassano il risultato.
- Con il Wi-Fi il risultato dipende anche dal segnale: per misurare la linea usa il cavo, se puoi.
- Se la latenza è più alta del previsto, può dipendere dal percorso IPv6, che su alcune linee è più lento di IPv4.

## La barra delle applicazioni
Se hai fissato AppIP dal menu Start, il tasto destro sulla sua icona mostra (solo mentre è in esecuzione):
- **Mostra in primo piano**: porta il widget sopra le finestre finché non clicchi altrove
- **Sempre in primo piano (sì/no)**
- **Esci da AppIP**

Se le voci non ci sono, AppIP non è in esecuzione. Un clic sull'icona la avvia, oppure, se è già aperta, porta il widget in primo piano.

## Dove sono le impostazioni
`%APPDATA%\AppIP\settings.txt`. Cancellando il file AppIP riparte con le impostazioni predefinite.
