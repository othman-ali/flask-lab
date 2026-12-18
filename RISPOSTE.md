# Risposte – Laboratorio 04.04

## 1. Perché Flask è un microframework? Quali pacchetti ho aggiunto?

Flask si definisce un microframework perché il nucleo è minimo: gestisce routing, richieste e risposte, ma non include database, autenticazione, validazione di form o altro. Le funzioni in più si aggiungono con estensioni e librerie scelte dallo sviluppatore.

Pacchetti aggiunti:
- **flask**: il framework web, che permette di definire le route (`@app.get(...)`) e di rispondere con JSON.
- **flask-cors**: aggiunge agli header delle risposte `Access-Control-Allow-Origin`, così il browser accetta richieste da un'altra origine (Angular su 4200).
- **pandas**: legge il file CSV in un DataFrame e lo converte in una lista di dizionari da restituire come JSON.

## 2. Che cosa succede quando Angular fa la GET a /api/profilo? Dove interviene CORS?

1. Il componente chiama `profiloService.getProfilo()`, che restituisce un Observable *freddo*: finché non c'è `subscribe()` non parte nessuna richiesta.
2. Con `subscribe()`, `HttpClient` prepara la GET verso `apiUrl + '/profilo'` e la passa al browser.
3. Il browser vede che l'origine della pagina (porta 4200) è diversa da quella dell'API (porta 5000) e invia la richiesta con l'header `Origin`.
4. Flask riceve la richiesta, esegue `profilo()` e risponde con il JSON.
5. **Qui interviene CORS**: il browser, prima di consegnare la risposta ad Angular, controlla se contiene `Access-Control-Allow-Origin` compatibile con la sua origine. Se manca, la risposta viene scartata e Angular riceve un errore con stato 0. Con `CORS(app)` l'header c'è e la risposta passa.
6. L'Observable emette il JSON, parte la callback `next`, che fa `this.profilo.set(dati)`.
7. Il signal notifica ad Angular che il template che legge `profilo()` va ridisegnato, e la pagina si aggiorna.

## 3. Perché con la proprietà semplice la pagina restava «In attesa»? Perché Ricarica funzionava? Perché i signal risolvono?

Angular è zoneless e i componenti sono OnPush: ridisegna un componente solo se qualcosa glielo segnala (un signal letto nel template, o un evento gestito nel template). La risposta HTTP non è né l'uno né l'altro, quindi `this.profilo = dati` cambia la proprietà ma Angular non lo sa e la pagina non si aggiorna, anche se la console mostra i dati.

Premendo **Ricarica** si genera un evento del template (il clic): Angular ridisegna il componente e trova il valore arrivato con la richiesta precedente. Per questo i dati compaiono «in ritardo di un clic».

Con un signal, `this.profilo.set(dati)` cambia il valore *e* avvisa Angular che tutto ciò che legge `profilo()` va ridisegnato. L'aggiornamento è quindi immediato, senza bisogno di clic.

## 4. Perché il browser segnalava un errore mentre Flask registrava 200?

Flask ha ricevuto la richiesta e ha risposto correttamente (200): dal suo punto di vista è andato tutto bene. È stato il **browser** a nascondere la risposta ad Angular, perché mancava l'header `Access-Control-Allow-Origin`.

Questo dimostra che la regola CORS è applicata **dal browser, non dal server**. Il server si limita a dichiarare, tramite header, quali origini accetta; chi controlla e blocca è il browser. Per questo `curl` (che non è un browser) funziona sempre, mentre la pagina Angular no.

## 5. Perché la porta 5000 deve essere Public mentre la 4200 può restare privata?

La pagina Angular sulla 4200 la apro io, con il browser in cui sono già loggato a GitHub, quindi l'accesso privato funziona. Il codice Angular però gira nel mio browser e fa la richiesta verso un'altra origine (la 5000); questa richiesta non porta con sé le credenziali di GitHub e verrebbe respinta se la porta fosse Private. La 5000 deve quindi essere Public. La 4200 serve solo a me e può restare privata.

## 6. Perché l'indirizzo sta in environment e non nel servizio? Perché qui i file possono andare su GitHub?

L'indirizzo dipende dall'ambiente (codespace, PC locale, produzione) e cambia se si crea un nuovo codespace. Scrivendolo in un solo posto lo si modifica una volta sola, senza toccare i servizi, e i servizi non contengono valori «cablati».

Qui i file di environment possono andare su GitHub perché contengono solo l'URL di un'API di esercizio con dati finti, che non è un segreto. Nel laboratorio 04.02 contenevano invece una chiave/credenziale privata, che non va mai pubblicata nel repository.

## 7. Che cosa restituisce df.to_dict(orient="records")? Perché è comodo per il frontend?

Restituisce una lista con un dizionario per ogni riga, per esempio `[{"citta": "Roma", "regione": "Lazio", "popolazione": 2748000}, ...]`. `jsonify` la converte direttamente in un array JSON di oggetti, che Angular riceve come `Citta[]`: si cicla con `@for` e si filtra con `filter()` senza ulteriori trasformazioni.

## 8. Perché cittaFiltrate è un computed e non un metodo che modifica il signal citta?

`cittaFiltrate` è un valore **derivato** da `citta` e `filtro`. Con un `computed` si ricalcola da solo ogni volta che uno dei due cambia e non si può modificare a mano. Se invece un metodo sovrascrivesse `citta` con le righe filtrate, i dati originali andrebbero persi: cancellando il filtro non si potrebbero più recuperare senza richiamare il server. Così `citta` contiene sempre tutte le righe e la tabella mostra solo il filtrato.

## 9. Contenuto di requirements.txt e comandi per ricreare l'ambiente

```
flask
flask-cors
pandas
```

Dopo aver clonato il repository:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # su Windows PowerShell: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
