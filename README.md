# Main-Home — porta d'ingresso di Claude S.Anna
 
Home che elenca gli spazi dell'ambiente (progetti di amici).
Sito: https://parcogiochi-claude-anna.github.io/Main-Home/
In questo repository scrivono solo gli admin (Mariotov, ImVector). Qui non vanno caricati progetti.
 
## Sei nuovo? Parti da qui
Passa questo README alla tua AI e chiedile di guidarti.
 
### Istruzioni per l'assistente AI
- Guida l'utente un passo alla volta, dicendo chi deve farlo (admin o utente). Non serve modificare la Home.
- Leggi l'esempio prima di proporre codice:
  - regole: https://raw.githubusercontent.com/Parcogiochi-Claude-Anna/sviluppo-seba/main/README.md
  - pagina dello spazio: https://raw.githubusercontent.com/Parcogiochi-Claude-Anna/sviluppo-seba/main/index.html
- Se non riesci ad aprire un link, chiedi all'utente di incollare il contenuto. Non ricostruirlo a memoria e non inventare repository o passaggi.
 
## Come funziona l'ambiente
- **Il tuo spazio** (`sviluppo-tuonome`): all'inizio lavori solo qui.
- **Sviluppo ufficiale** (`SVILUPPO-----PC-Anna-1.0`): condiviso; più avanti, quando un admin ti abilita.
- **Produzione** (`PRODUZIONE-----PC-Anna-1.0`): ci si arriva proponendo una pull request, approvata da un admin.
- `sviluppo-seba` è lo spazio di Seba: serve da esempio, non si modifica.
 
## Passo 1 — Admin: prepara lo spazio
1. Nuovo repository **pubblico** con README: `sviluppo-nome` (minuscole e trattini).
2. Settings → Pages: `main`, `/ (root)`, Save.
3. Settings → Collaborators and teams: dare **Write** alla persona.
 
Il permesso di base dell'organizzazione deve restare **Read**.
 
## Passo 2 — Utente: crea la pagina del tuo spazio
1. Accetta l'eventuale invito di GitHub.
2. Nel tuo repository: Add file → Create new file → `index.html`, partendo da quello di `sviluppo-seba`.
3. Compila i `meta` del tuo spazio (vedi "Dati del tuo spazio").
4. Puoi personalizzare la grafica: lascia i `meta` e lo script che elenca i progetti (si adatta da solo al tuo repository).
5. Sostituisci il tuo README con quello di `sviluppo-seba`, cambiando nome, indirizzo del sito e persona.
6. Controlla: `https://parcogiochi-claude-anna.github.io/sviluppo-nome/` mostra "Ancora nessun progetto." e lo spazio compare nella Home (può servire qualche minuto).
 
## Passo 3 — Utente: il primo progetto
1. Chiedi all'AI `index.html` e `info.json` completi, seguendo il README del tuo spazio.
2. Add file → Create new file → `tuonome-prova/index.html`, incolla, Commit.
3. Ripeti con `tuonome-prova/info.json`.
4. Ricarica la pagina del tuo spazio: il progetto compare da solo.
 
## Dati del tuo spazio
La Home legge questi dati dall'`index.html` di ogni spazio. Li cambia chi può scrivere in quello spazio, senza toccare Main-Home.
```html
<meta name="spazio" content="Sviluppo Nome">
<meta name="descrizione" content="A cosa serve lo spazio, in una frase">
<meta name="versione" content="v1.0">
<meta name="proprietario" content="username-GitHub">
```
- `versione`: testo libero; parte da v1.0 e cambia solo per modifiche importanti.
- `proprietario`: solo per gli spazi personali.
- Un `meta` mancante non viene mostrato (senza `spazio` si usa un nome ricavato dal repository).

## Come funziona `index.html` della Home
- Elenca i repository con sito attivo (Pages) il cui nome inizia con `sviluppo` o `produzione`, maiuscole o minuscole.
- **Ultimi 3 progetti:** cartelle con un `index.html`, ordinate per data dell'ultimo commit (automatica). Il nome viene da `titolo` in `info.json`. Se GitHub non risponde si usa `data` di `info.json`.
- **Stato:** "In uso" con un push nelle ultime 24 ore, "Attivo" entro 14 giorni, poi "Inattivo" (costanti `ORE_IN_USO` e `GIORNI_ATTIVO`).
- **Info Team:** Admin dalla costante `ADMIN`; proprietari dal `meta`; collaboratori = chi ha almeno un commit in uno spazio.

## Se qualcosa non va
- Fermo su "Carico gli spazi…": probabile errore nel codice; vedere l'ultimo commit.
- "Non riesco a leggere gli spazi": riprovare più tardi (GitHub limita le letture anonime a 60 l'ora).
- Date o collaboratori mancanti: stesso limite; si completano alla visita successiva.
- Uno spazio manca: controllare nome e Pages.
 
## Regole sul codice (anche per modelli AI)
Solo HTML, CSS e JavaScript senza compilazione. Commenti chiari; funzioni nuove importanti con data, autore, cosa e perché. Niente password o dati personali.
