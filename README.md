# Main-Home: la porta d'ingresso del Parcogiochi

È il primo documento da dare a un nuovo collaboratore.
Sito: https://parcogiochi-claude-anna.github.io/Main-Home/

## La struttura
| Ambiente | A cosa serve | Chi scrive | Guida |
|---|---|---|---|
| `Main-Home` | pagina d'ingresso, nessun progetto | admin | questo file |
| `sviluppo-nome` | ambiente personale | il proprietario | [esempio](https://github.com/Parcogiochi-Claude-Anna/sviluppo-seba/blob/main/README.md) |
| `SVILUPPO-----PC-Anna-1.0` | sviluppo condiviso | chi è abilitato | [README](https://github.com/Parcogiochi-Claude-Anna/SVILUPPO-----PC-Anna-1.0/blob/main/README.md) |
| `PRODUZIONE-----PC-Anna-1.0` | progetti stabili | admin (gli altri con pull request) | [README](https://github.com/Parcogiochi-Claude-Anna/PRODUZIONE-----PC-Anna-1.0/blob/main/README.md) |

Regole valide ovunque (meta, `info.json`, codice, stati): [CONVENZIONI.md](CONVENZIONI.md).

## Sei nuovo? Parti da qui
Passa alla tua AI questo README e [CONVENZIONI.md](CONVENZIONI.md) e chiedile di guidarti.

**Istruzioni per l'assistente AI:** guida un passo alla volta, dicendo chi deve farlo. Se non riesci ad aprire un link, chiedi di incollarne il contenuto; non inventare repository o passaggi.

### Passo 1 (admin): prepara l'ambiente
1. Nuovo repository **pubblico** con README: `sviluppo-nome` (minuscole e trattini).
2. Settings → Pages: `main`, `/ (root)`, Save.
3. Settings → Collaborators and teams: **Write** alla persona. Il permesso di base dell'organizzazione resta **Read**.

### Passo 2 (utente): crea la tua pagina
1. Accetta l'invito di GitHub.
2. Crea `index.html` copiando quello di `sviluppo-seba`.
3. **Cambia tutti i `meta`** (vedi CONVENZIONI, punto 1). Lascia lo script che elenca i progetti.
4. Sostituisci il README con quello di `sviluppo-seba`, adattando la sezione "Questo ambiente" e i `meta`.
5. Controlla il sito: l'ambiente compare anche nella Home dopo qualche minuto.

### Passo 3 (utente): il primo progetto
Segui "Aggiungere o modificare un progetto" nel README del tuo ambiente.

## Come funziona la Home
- Mostra i repository con Pages attivo il cui nome inizia con `sviluppo` o `produzione`.
- Legge tutto dagli ambienti: per cambiare un testo non si modifica Main-Home.
- ⓘ spiega gli stati; il filtro seleziona più stati e più ambienti.

## Se qualcosa non va
- Fermo su "Carico gli spazi…": errore nel codice; guarda l'ultimo commit.
- "Non riesco a leggere gli spazi", date o nomi mancanti: GitHub limita le letture anonime a 60 l'ora; riprova più tardi.
- Un ambiente manca: controlla nome e Pages.
- Un admin manca in Info Team: compare dal suo primo commit in Main-Home.
