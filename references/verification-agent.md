# Verification agent (Fase 4, sub-agent self-check)

Lancia un sub-agent (tool Task) che rilegge i contenuti sintetizzati (le righe CSV preparate e i testi delle schede) prima del rendering. Se non puoi lanciare un sub-agent, esegui questa checklist nello stesso contesto. Il report `verification-report.md` va scritto nella directory dei grezzi della run (`raw/`, `raw-deep/` o `raw-strategica/`, vedi `research-waves.md`) in ogni caso, anche nel fallback senza sub-agent: è l'evidenza che la Fase 4 è avvenuta.

## Check universali

- [ ] Ogni numero ha label `[Dato]`/`[Stima]`/`[Ipotesi]` e data (in Strategica è ammessa anche `[Da chiedere ad AWS]` nel blocco RELAZIONE AWS).
- [ ] Nessuna contraddizione interna tra sezioni o file.
- [ ] Confidenza coerente con l'evidenza (una sola fonte Tier 3 non regge un'alta confidenza).
- [ ] Gap dichiarati ovunque servano.
- [ ] Dati stale (oltre 12-18 mesi) flaggati.
- [ ] Nessuna falsa corroborazione (stessa fonte contata due volte).

## Check specifici company-mapping

- [ ] Stato lead (`CALDA`/`FREDDA`/`NON VERIFICATO`, con lista di provenienza citata per nome, evento, anno, note) presente e coerente con la Fase 1.
- [ ] Nessun materiale di ingaggio nel dossier (mosse, ganci, bozze di apertura, mittenti interni prescritti, sequenze di contatto): il dossier è la fotografia, l'ingaggio lo decide il sales. Nessuna scadenza né riferimento temporale relativo (il dossier non deve invecchiare; le date assolute sui fatti sono ok). Il dossier non chiama mai "CRM" le liste lead.
- [ ] Voci PRODOTTO E RICAVI, CLIENTI e PROCESSI presenti e compilate in ogni scheda: fatti con label oppure gap dichiarato (con "come verificarlo" in GAP & RISCHI), mai vuote. Test del lettore: dalla sola scheda si risponde a "come fa i soldi, chi sono i suoi clienti, quali processi reggono il business". Dentro le tre voci nessuna domanda, stimolo o aggancio all'offerta Corley.
- [ ] Persone classificate decisore/influencer/utente.
- [ ] (Deep) il layer personale viene da fonti pubbliche e passa il creepy test.
- [ ] (Strategica) blocchi PROCUREMENT & CANALE e RELAZIONE AWS presenti; portale fornitori con entità titolare dichiarata; nel blocco RELAZIONE AWS solo `[Dato]` web o `[Da chiedere ad AWS]` (mai `[Stima]`) e la lista di domande per il referente; nessuna informazione dal canale interno AWS (risposte del referente, giudizi su persone AWS) dentro il dossier.
- [ ] Lista fonti cliccabile in ogni scheda.

## Esito

- Problemi critici (almeno uno): fermati, presentali all'utente, chiedi se correggere o procedere.
- Solo warning: correggili (o riportali in una riga di sintesi) e procedi.
- **A verifica superata** (con le eventuali correzioni applicate): appendi le righe preparate al datastore `company-mapping-db.csv` (vedi `data-store.md`) e passa alla Fase 5.
