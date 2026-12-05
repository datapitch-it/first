# Regole per la sezione tools/ di datapitch.it

Ogni tool pubblicato su datapitch.it/tools ha una pagina in italiano e un repo suo sull'account GitHub `datapitch-it`. Regole decise il 5 dicembre 2026, alla pubblicazione del primo tool.

## Pubblico e privato (regola dell'utente, 5 dicembre 2026)

- Il repo del tool su `datapitch-it` è privato: contiene sorgente, prove, script e file intermedi. Non si linka dalle pagine pubbliche.
- Tutto ciò che deve vedere o scaricare il pubblico sta in questo repo, nella cartella del tool: la pagina, le copie dei dati che servono alla pagina, il pacchetto da installare (per un MCP: il `.tgz` di `npm pack`, installabile con `npx -y https://datapitch.it/tools/<slug>/<pacchetto>.tgz`).
- Se il tool ha una ricerca o una mappa, la pagina la offre direttamente, senza chiedere di installare niente. Il sito è statico: i dati che il browser non può leggere dalla fonte (per esempio per mancanza di CORS) si copiano nella cartella del tool e la pagina dice a che data valgono.
- I file intermedi (prove, esportazioni, storici) restano nella cartella di lavoro del tool, non qui.

## Struttura

- `tools/index.html`: elenco dei tool, letto da `tools.json` con JavaScript. Non si modifica per aggiungere un tool: basta la voce in `tools.json`.
- `tools/tools.json`: un oggetto per tool con i campi `slug`, `titolo`, `descrizione` (una riga), `tipo` (uno o più fra `MCP locale`, `MCP remoto`, `pagina web`; più valori in un array), `repo`, `repo_privato` (se `true` l'elenco non mostra il link), `data_pubblicazione` (AAAA-MM-GG). Niente percorsi locali né altri dati di lavoro: il file è pubblico. La cartella di provenienza del tool si annota solo negli appunti di lavoro locali, non nel README (che finisce anche nel pacchetto pubblico).
- `tools/<slug>/index.html`: pagina del tool. Slug in minuscole con trattini.
- «Tools» non va nel menu del sito.

## Stile delle pagine

- head, header e footer copiati da `website/index.html`, con CSS e JS da `/assets/`. I percorsi sono assoluti (`/assets/...`); i link del menu che in home sono ancore (`#about`) diventano `/#about`; `./` e `index.html` diventano `/`.
- Body con classi `starter-page-page tools-page`; `.tools-page .main { padding-top: 140px; }` evita che la testata fissa (alta 140 px per il logo SVG) copra il titolo.
- Struttura delle pagine interne del modello FlexStart: `<main class="main">`, blocco `page-title` con briciole (Home › Tools › nome del tool), poi `<section class="section">`.
- Gli script specifici della home (mappa dei partner, portfolio, PDF.js) non vanno copiati.
- Se cambiano head, header o footer della home, le pagine di tools/ vanno rigenerate.

## Contenuti della pagina di un tool

- Cosa fa, l'eventuale mappa o ricerca, gli strumenti, l'installazione con i comandi da copiare, le domande di esempio, le fonti, i limiti, la privacy e la licenza. Il link al repo solo se il repo è pubblico.
- Solo fatti presenti nel README o nel codice del tool. Niente chiavi API, percorsi locali o dati personali.
- Testi secondo `~/.claude/antislop/REGOLE.md`.

## Procedura di pubblicazione

1. Leggere README, `scheda.md` (se c'è) e codice del tool; elencare all'utente i blocchi alla pubblicazione (licenze, condizioni d'uso delle fonti, dubbi aperti) e fermarsi a chiedere se ce ne sono.
2. Proporre slug e nome del repo privato su `datapitch-it`; non creare il repo, dare i comandi (`gh repo create ... --private`).
3. Creare o aggiornare `tools/<slug>/index.html`, i file pubblici del tool (dati, pacchetto) e la voce in `tools.json`. Per una nuova versione del pacchetto: nuovo nome del `.tgz`, comandi aggiornati nella pagina, vecchio file tolto.
4. Lanciare `~/.claude/controlla-link/controlla-link.sh` sulla pagina del tool e su `tools/index.html`, poi provare le pagine in locale con `python3 -m http.server` dalla cartella `website`.
5. Mostrare all'utente l'esito dei link, `git status` e `git diff` di website e i comandi per il commit. Commit e push li fa l'utente, sia per il sito sia per il repo del tool.
