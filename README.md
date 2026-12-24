# Elenco dei fornitori

Chi riceve i dati di Plancia, cosa riceve e dove. È la pagina che apre «Elenco dei fornitori» in «I tuoi dati».
Plancia Dev, la versione di prova, usa solo dati finti.

| Chi | Cosa riceve | Dove |
|---|---|---|
| Supabase (database, accessi, file e funzioni del server) | l'elenco dei membri, gli account e le loro sessioni; le segnalazioni di «Segnala un problema» e le loro schermate; i tuoi blocchi e i minuti studiati, i tuoi impegni, i corsi e le lezioni dell'Agenda del Poli con il suo link cifrato, titolo, orari e codici degli eventi Google e nome e codice dei tuoi calendari, il piano di ogni giorno, le sovrapposizioni che hai deciso di tenere, l'ora di sveglia, l'ultimo check-in, l'ultimo check-out e quale dispositivo suona, e il registro delle modifiche (30 giorni, mai i testi) | Unione europea (Francoforte) |
| PowerSync (sincronizzazione) | le copie delle tabelle che arrivano sui dispositivi (oggi l'elenco dei membri, i tuoi blocchi e i minuti studiati, i tuoi impegni, i corsi e le lezioni dell'Agenda, mai il suo link, titolo, orari e codici degli eventi Google e nome e codice dei tuoi calendari, il piano di ogni giorno, le sovrapposizioni che hai deciso di tenere, l'ora di sveglia, l'ultimo check-in, l'ultimo check-out e quale dispositivo suona) e le modifiche che i dispositivi mandano | Unione europea |
| Politecnico di Milano (la tua Agenda) | nessun dato di Plancia: il server legge la tua Agenda con il link che hai incollato, due volte al giorno e quando tocchi «Aggiorna» | Italia |
| Google, accesso con Google | quando entri: nome, link alla foto ed email del tuo account Google | Google |
| Google Calendar | nessun dato di Plancia: il tuo telefono o il tuo browser legge i calendari che scegli, con il permesso che dai tu | Google |
| Google, Firebase Crashlytics (solo Android) | i rapporti di crash: tipo di errore e codici, versione dell'app e modello del telefono, mai testi; si spengono con «Invia i rapporti di crash» | fuori dall'UE, 90 giorni |
| Cloudflare (pagine web e un controllo giornaliero del server) | le richieste delle pagine web (indirizzo IP e browser); nessun dato di Plancia | rete mondiale |
| Cloudflare R2 (backup) | ogni notte una copia cifrata del database e dei file nuovi, illeggibile senza la chiave che Ferdinando tiene offline; 30 giorni, la prima copia di ogni mese 12 mesi | Unione europea |
| GitHub Actions (la copia notturna e i rilasci) | database e file in chiaro per i minuti della copia, prima della cifratura | USA |
| GitHub, segnalazioni | il testo di una segnalazione, versione, schermata e codici di errore, un codice al posto del tuo nome; mai la schermata | USA |
| GitHub, questo repository pubblico | solo l'app, il suo indice e le note «Cosa cambia», nessun dato personale; come per ogni download, GitHub vede l'indirizzo IP del telefono | USA |
| Google, Firebase Cloud Messaging (non ancora usato) | le notifiche | fuori dall'UE |
| Google, Gemini a pagamento (non ancora usato) | il contenuto di una richiesta all'AI; non usa i tuoi dati per addestrarsi | anche fuori dall'UE |
| GitHub Actions, analisi del Vault (non ancora usato) | i contenuti del Vault da analizzare | USA |

## Google Calendar: cosa fa Plancia con i tuoi dati

Vale solo se tocchi «Collega Google Calendar». Plancia chiede due permessi di sola lettura: l'elenco dei tuoi calendari e i
loro eventi. In Google non cambia niente.

- **Cosa salva:** titolo, orari e codice degli eventi dei calendari che accendi. Di tutti i tuoi calendari, anche spenti o
  condivisi con te, nome e codice: il codice può essere l'indirizzo email di chi lo condivide. Mai descrizione, luogo o
  invitati.
- **A cosa serve:** solo a mostrarti gli eventi nel Calendario di Plancia e a mettere lo studio intorno.
- **Dove sta:** sul server di Plancia, nell'Unione europea, e sui tuoi dispositivi. Nel Team li vedi solo tu. Il permesso
  di Google resta sul tuo dispositivo e non arriva mai al server.
- **Chi altro li tratta:** solo i fornitori della tabella qui sopra che tengono il database, la sincronizzazione e i backup.
  Non sono venduti, non servono per la pubblicità e non addestrano modelli di intelligenza artificiale.
- **Chi può leggerli:** nessuna persona, tranne per un problema che segnali tu e con il tuo permesso, per la sicurezza o se
  lo chiede la legge.
- **Come li togli:** in Plancia, Impostazioni › Google. Se spegni un calendario, spariscono subito i suoi eventi; nome e
  codice restano nell'elenco, per poterlo riaccendere. Con «Scollega» sparisce subito tutto, eventi, nomi e codici: resta
  solo l'ora in cui hai scollegato. Un evento cancellato in Google, o finito da più di 7 giorni, sparisce alla lettura
  dopo. Nei backup cifrati restano fino a 12 mesi. Il permesso si toglie anche dal tuo account Google: fallo lì se hai dato
  il consenso e poi non hai scelto i calendari.

L'uso e il trasferimento a qualsiasi altra app delle informazioni ricevute dalle API di Google rispettano la
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), compresi i
requisiti di uso limitato (Limited Use). Se questo uso cambia, Plancia te lo dice e ti chiede di nuovo il permesso.
