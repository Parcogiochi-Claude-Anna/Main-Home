# Convenzioni comuni del Parcogiochi

Valgono per tutti gli ambienti. Una regola comune si cambia solo qui.

## 1. Scheda dell'ambiente: i `meta`
Stanno nell'`index.html` **principale del repository** (non in quello dei progetti), subito sotto la riga `viewport`:

```html
<!doctype html>
<html lang="it">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="spazio" content="Sviluppo Nome">
<meta name="descrizione" content="A cosa serve l'ambiente, in una frase">
<meta name="versione" content="v1.0">
<meta name="proprietario" content="Soprannome">
<title>Claude S.Anna</title>
```

| meta | Cosa fa nella Home | Se manca |
|---|---|---|
| `spazio` | nome dell'ambiente | nome ricavato dal repository |
| `descrizione` | testo sotto il nome | non compare |
| `versione` | medaglietta accanto al nome | non compare |
| `proprietario` | soprannome tra parentesi in Info Team (solo ambienti personali) | solo username |

Versione: parte da v1.0 e cambia solo per modifiche importanti.

## 2. Progetti
```
autore-nomeprogetto/      minuscole e trattini
  index.html              la pagina (obbligatorio)
  info.json               la scheda (obbligatorio)
```

```json
{
  "titolo": "Nome del progetto",
  "autore": "Soprannome",
  "data": "24/12/2026",
  "versione": "1.0",
  "stato": "in prova",
  "descrizione": "Cosa fa, in breve",
  "modifica": "Cosa è cambiato l'ultima volta"
}
```
- `data`: giorno dell'ultima modifica (GG/MM/AAAA). La Home usa la data del commit; questa serve all'elenco dell'ambiente e da riserva.
- `autore`: chi ha creato il progetto.
- `modifica`: aggiornalo a ogni cambiamento.

## 3. Cosa calcola la Home da sola
- **Ultimi 3 progetti:** dalla data dell'ultimo commit di ogni cartella.
- **Stato:** 🟡 In uso (push nelle ultime 24 ore), 🟢 Attivo (ultimo push negli ultimi 14 giorni), ⚪ Inattivo (nessun push da 14+ giorni).
- **Info Team:** Admin = chi ha fatto commit in Main-Home; Collaboratori = chi ha fatto commit negli ambienti. Se il soprannome in `proprietario` non è uno username, viene abbinato a chi ha più commit in quell'ambiente.

## 4. Regole per chi scrive il codice (anche modelli AI)
- Solo HTML, CSS e JavaScript, senza installazioni né compilazione.
- Percorsi relativi; niente database.
- Prima il telefono, leggibile su PC, tema chiaro e scuro.
- Dati salvati nel browser con prefisso `autore-nomeprogetto:`.
- Codice leggibile a mano; le funzioni nuove importanti hanno un commento con data, autore, cosa e perché.
- Niente password, chiavi o dati personali: tutto è pubblico.
- Consegna sempre `index.html` e `info.json` completi, indicando la cartella.
- Non toccare cartelle di altri progetti.

## 5. Pubblicare
Messaggio di commit: `nomeprogetto: cosa è cambiato`. In Produzione si passa solo con l'ok di un admin.
