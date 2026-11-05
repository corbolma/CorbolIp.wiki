# Domande frequenti

### Windows dice "Windows ha protetto il PC"
È SmartScreen: compare perché l'installer **non è firmato digitalmente** (un certificato di firma ha un costo). Clicca **Ulteriori informazioni → Esegui comunque**.
Puoi verificare che il file sia quello originale confrontando l'hash SHA-256 riportato nelle note della [release](https://github.com/corbolma/AppIP/releases):
```powershell
Get-FileHash .\AppIP-Setup-X.Y.Z.exe -Algorithm SHA256
```

### Il widget è sparito
Probabilmente è stato nascosto. Fai **doppio clic** sull'icona "IP" vicino all'orologio, oppure riavvia AppIP dal menu Start: se è già aperta, il widget ricompare.

### Non trovo l'icona vicino all'orologio
Su Windows 11 le icone nuove finiscono sotto la freccia **^**. Trascinala sulla barra, oppure *Impostazioni → Personalizzazione → Barra delle applicazioni → Altre icone della barra delle applicazioni → AppIP*.

### Il tasto destro sull'icona fissata non mostra le voci di AppIP
- AppIP non è in esecuzione: le voci esistono solo mentre è aperta.
- Oppure l'icona è stata fissata trascinando l'exe: toglila dalla barra e rifissala da **Start → AppIP → tasto destro → Aggiungi alla barra delle applicazioni**.

### L'IP pubblico è "non disponibile"
AppIP lo chiede a `api.ipify.org`, `icanhazip.com` o `checkip.amazonaws.com`. Se un firewall o un proxy aziendale blocca questi siti, l'IP pubblico non può essere letto. AppIP riprova ogni minuto circa.

### Il Wi-Fi mostra "nome nascosto (attiva Posizione)"
Da Windows 11 24H2 il nome della rete Wi-Fi è considerato un dato di posizione. Attiva *Impostazioni → Privacy e sicurezza → Posizione* e consenti l'accesso alle app desktop.

### Il ping non c'è
È **disattivato di default** per non generare traffico. Attivalo dal menu **Ping**.

### Vedo schede di rete che non mi interessano
Tasto destro → **Schede di rete** e togli la spunta. Le schede virtuali sono già nascoste di default.

### AppIP è in inglese (o in italiano) ma voglio l'altra lingua
Di default segue la lingua di Windows. Tasto destro → **Lingua / Language** e scegli quella che preferisci. Vuoi un'altra lingua? Vedi [[Lingue e traduzioni|Lingue-e-traduzioni]].

### AppIP invia dati da qualche parte?
No. Le uniche connessioni sono la lettura dell'IP pubblico e, se attivato, il ping verso `1.1.1.1` / `8.8.8.8` e il router. Nessuna telemetria.
