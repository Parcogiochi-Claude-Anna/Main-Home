# Main-Home — porta d'ingresso di Claude S.Anna

Home che elenca gli spazi dell'ambiente.
Sito: https://parcogiochi-claude-anna.github.io/Main-Home/
Scrivono solo gli admin (Mariotov, ImVector).

## Come funziona `index.html`
- Elenca da sola i repository con sito attivo (Pages) il cui nome inizia con `sviluppo` o `produzione`, maiuscole o minuscole.
- Il titolo di ogni spazio è nel suo `index.html`: `<meta name="spazio" content="...">`.
- Qui non vanno caricati progetti.

## Aggiungere uno spazio (admin)
1. Nuovo repository pubblico con README: `sviluppo-nome`.
2. Copiare `index.html` da un altro spazio e impostare il titolo.
3. Settings → Pages: `main`, `/ (root)`, Save.
4. Settings → Collaborators and teams: dare **Write** alla persona.
5. Scrivere il README dello spazio.

Il permesso di base dell'organizzazione deve restare **Read**.

## Se qualcosa non va
- Fermo su "Carico gli spazi…": probabile errore nel codice; vedere l'ultimo commit.
- "Non riesco a leggere gli spazi": riprovare più tardi (GitHub limita le letture anonime a 60 l'ora).
- Uno spazio manca: controllare nome e Pages.

## Regole sul codice (anche per modelli AI)
Solo HTML, CSS e JavaScript senza compilazione. Commenti chiari; funzioni nuove importanti con data, autore, cosa e perché. Niente password o dati personali.
