# Installazione

## Requisiti
- Windows 10 o Windows 11
- .NET Framework 4.x (già incluso in Windows)
- **Non servono permessi di amministratore**

## Installare
1. Scarica `AppIP-Setup-X.Y.Z.exe` dalla pagina [Releases](https://github.com/corbolma/AppIP/releases/latest).
2. Avvialo. Se Windows mostra *"Windows ha protetto il PC"*, clicca **Ulteriori informazioni → Esegui comunque** (vedi [[Domande frequenti|Domande-frequenti]]).
3. Scegli le opzioni:
   - **Avvia AppIP all'accensione del PC** (consigliato)
   - **Crea un collegamento sul desktop**
   - **Avvia AppIP al termine**
4. Clicca **Installa**.

AppIP viene installata in `%LOCALAPPDATA%\Programs\AppIP` e compare nel menu Start.

## Fissarla alla barra delle applicazioni
Windows non permette agli installer di farlo in automatico:

1. Apri **Start** e cerca **AppIP**
2. Tasto destro → **Aggiungi alla barra delle applicazioni**

> Fissala **dal menu Start**, non trascinando l'exe da Esplora file: solo così il tasto destro sull'icona mostra le voci *Mostra in primo piano*, *Sempre in primo piano* ed *Esci*.

## Aggiornare
Scarica il nuovo installer e avvialo. Il pulsante indica cosa succederà:

| Pulsante | Significato |
|---|---|
| **Installa** | AppIP non è installata |
| **Aggiorna** | è installata una versione più vecchia |
| **Reinstalla** | è già installata la stessa versione |
| **Installa comunque** | è installata una versione **più recente**: attenzione, tornerai indietro |

L'installer chiude AppIP se è aperta, sostituisce i file e **mantiene le impostazioni**.

## Disinstallare
**Impostazioni → App → App installate → AppIP → Disinstalla**.

Vengono rimossi programma, collegamenti, avvio automatico e impostazioni.
