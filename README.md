# Elenco dei fornitori

Chi riceve i dati di Plancia, cosa riceve e dove. È la pagina che apre «Elenco dei fornitori» in «I tuoi dati».
Plancia Dev, la versione di prova, usa solo dati finti.

| Chi | Cosa riceve | Dove |
|---|---|---|
| Supabase (database, accessi, file e funzioni del server) | l'elenco dei membri, gli account e le loro sessioni; le segnalazioni di «Segnala un problema» e le loro schermate; i tuoi blocchi, i tuoi impegni, i corsi e le lezioni dell'Agenda del Poli con il suo link cifrato, il piano di ogni giorno, le sovrapposizioni che hai deciso di tenere e il registro delle modifiche (30 giorni, mai i testi) | Unione europea (Francoforte) |
| PowerSync (sincronizzazione) | le copie delle tabelle che arrivano sui dispositivi (oggi l'elenco dei membri, i tuoi blocchi, i tuoi impegni, i corsi e le lezioni dell'Agenda, mai il suo link, il piano di ogni giorno e le sovrapposizioni che hai deciso di tenere) e le modifiche che i dispositivi mandano | Unione europea |
| Politecnico di Milano (la tua Agenda) | nessun dato di Plancia: il server legge la tua Agenda con il link che hai incollato, due volte al giorno e quando tocchi «Aggiorna» | Italia |
| Google, accesso con Google | quando entri: nome, link alla foto ed email del tuo account Google | Google |
| Google, Firebase Crashlytics (solo Android) | i rapporti di crash: tipo di errore e codici, versione dell'app e modello del telefono, mai testi; si spengono con «Invia i rapporti di crash» | fuori dall'UE, 90 giorni |
| Cloudflare (pagine web e un controllo giornaliero del server) | le richieste delle pagine web (indirizzo IP e browser); nessun dato di Plancia | rete mondiale |
| Cloudflare R2 (backup) | ogni notte una copia cifrata del database e dei file nuovi, illeggibile senza la chiave che Ferdinando tiene offline; 30 giorni, la prima copia di ogni mese 12 mesi | Unione europea |
| GitHub Actions (la copia notturna e i rilasci) | database e file in chiaro per i minuti della copia, prima della cifratura | USA |
| GitHub, segnalazioni | il testo di una segnalazione, versione, schermata e codici di errore, un codice al posto del tuo nome; mai la schermata | USA |
| GitHub, questo repository pubblico | solo l'app, il suo indice e le note «Cosa cambia», nessun dato personale; come per ogni download, GitHub vede l'indirizzo IP del telefono | USA |
| Google, Firebase Cloud Messaging (non ancora usato) | le notifiche | fuori dall'UE |
| Google, Gemini a pagamento (non ancora usato) | il contenuto di una richiesta all'AI; non usa i tuoi dati per addestrarsi | anche fuori dall'UE |
| GitHub Actions, analisi del Vault (non ancora usato) | i contenuti del Vault da analizzare | USA |
