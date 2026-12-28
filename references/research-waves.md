# Wave di ricerca (Fase 2, fan-out parallelo per azienda)

## Come si lanciano le wave

Usa il tool Task per il dispatch di sub-agent in parallelo, uno o più per azienda. Se il dispatch di sub-agent non è disponibile nell'ambiente, esegui le wave in sequenza nello stesso contesto. In entrambi i casi gli agent (o le wave eseguite in sequenza) scrivono solo in `raw/{slug}/wave-X.md`. **Regola generale per le run su azienda già coperta**: una run di tier superiore su un'azienda già mappata scrive i grezzi nella directory del proprio tier — `raw-deep/{slug}/` per il Deep, `raw-strategica/{slug}/` per la Strategica (anche quando parte da un Deep) — e non sovrascrive MAI i grezzi delle run precedenti: sono l'audit trail. Non scrivono i deliverable finali: la separazione tra grezzo e sintesi è un vincolo. Ogni wave applica `research-principles.md` e `honesty-protocol.md`.

**Liste lunghe: lavora a lotti.** Oltre le ~8 aziende non lanciare tutto insieme: dividi la lista in lotti di 5-8 aziende (in tier Strategica: lotti di 2-3, ha una wave in più e round più profondi) e completa il ciclo Fasi 2-3-4 (ricerca, sintesi, verifica con append delle righe al CSV) per ogni lotto prima di passare al successivo. A fine lotto aggiorna `PROGRESS.md` con le aziende completate. Tre ragioni: il numero di agent concorrenti resta gestibile (3 wave x 8 aziende = 24 agent è il tetto pratico), una run interrotta riprende dal primo lotto incompleto invece di rifare tutto (le aziende completate sono già nel datastore), e gli errori si vedono al primo lotto invece che a fine lista. Il rendering (Fase 5) avviene una volta sola, a lista completa, leggendo il CSV.

Nei path, `{slug}` è l'`id` del datastore (`data-store.md`: kebab-case, senza forma societaria, es. `kedrion-biopharma`). Un'azienda è "già coperta in un tier inferiore" se `company-mapping-db.csv` contiene una riga con lo stesso `id` in un tier più basso di quello richiesto (Standard < Deep < Strategica), oppure se esiste già una directory di grezzi (`raw/{slug}/` o `raw-deep/{slug}/`) da una run precedente.

Un round di ricerca è un ciclo di query, fetch e valutazione dei risultati: si formulano le query, si recuperano le fonti, si valuta cosa è stato trovato e cosa manca, e si decide se serve un altro ciclo. I numeri indicati nello scaling (2-3 Standard, 4-6 Deep) si riferiscono a questi cicli per wave.

## Wave A — Azienda & finanza

Obiettivo: capire cosa fa davvero l'azienda, il modello di business, la dimensione, i dipendenti, ricavi e utile aggiornati e datati, il gruppo di appartenenza, i round di investimento e lo stato di salute finanziaria. Fonti: visure e bilanci (Tier 1 per le private), comunicati e relazioni FY (per le quotate).

Cattura sempre, in ogni tier, i **fatti di business** che alimentano le voci PRODOTTO E RICAVI, CLIENTI e PROCESSI della scheda:

- **Prodotto e ricavi**: cosa vende, linee di offerta, modello di prezzo (licenza, canone, a consumo, a commessa, listino), cosa dichiara di voler lanciare. Dove guardare: sito e pagine prodotto, listini pubblici, bilancio e nota integrativa (ripartizione dei ricavi per linea o area), comunicati.
- **Clienti**: a chi vende (segmenti, nomi pubblici), canali (diretto, rete vendita, distributori, e-commerce, marketplace), partner che lo portano sul mercato. Dove guardare: pagine clienti e referenze, case study pubblici (suoi e dei suoi fornitori), nota integrativa (concentrazione dei ricavi, quota estero), pagine partner.
- **Processi**: i processi che reggono il business (produzione, logistica, vendita, assistenza) e i segnali che siano manuali, datati o in mano a poche persone. Dove guardare: annunci di lavoro (mansioni e strumenti richiesti), relazione sulla gestione, interviste e case study, pagine su stabilimenti e sedi.

Un processo dedotto da un annuncio di lavoro è `[Ipotesi]`, non `[Dato]`. Quello che non si trova si dichiara come gap, con come verificarlo. Nel grezzo vanno solo fatti: niente domande o stimoli per la call.

Cattura anche i **trigger di timing** ("perché ora"): operazioni M&A, round recenti, nomine di nuovi C-level, espansioni, scadenze o cambi di contratto. E i **segnali di dimensione del deal**: numero dipendenti, fatturato, scala dell'IT, che servono alla sintesi per stimare la banda di deal.

## Wave B — Tecnologia & AWS

Obiettivo: maturità cloud, stack tecnologico, iniziative AI pubbliche (anche da piano industriale), legame con AWS (case study, partnership, job posting su competenze cloud), livello di utilizzo AWS. Identifica l'**incumbent** (il fornitore o il cloud concorrente già in casa, es. OCI, Azure, un system integrator): è parte della fotografia tecnologica e il sales ne ha bisogno per leggere il contesto. Le claim tecniche vanno verificate su fonte primaria (documentazione, repository, demo).

## Wave C — Persone

Obiettivo: organigramma (vedi `people-mapping.md`), classificazione decisore/influencer/utente, contatti prioritari. Parte dall'output lead della Fase 1: i contatti già noti si arricchiscono. In Deep aggiunge il layer personale (percorso, temi, stile, canale).

## Wave D — Procurement & canale d'ingresso (solo Strategica)

Obiettivo: portale/albo fornitori (esistenza, procedura di accreditamento, link),
processo acquisti, eventi e fiere dove l'azienda è presente. Regole e output attesi in
`analisi-strategica.md`. Grezzi in `raw/{slug}/wave-D.md`.

## Scaling Standard vs Deep vs Strategica

- Standard: Wave A (inclusi i fatti di business: prodotto e ricavi, clienti, processi) + Wave B + organigramma essenziale (Wave C) con contatto prioritario. 2-3 round di ricerca per wave.
- Deep: aggiunge il layer personale completo dei contatti chiave, lo studio del prodotto alla fonte e una triangolazione più aggressiva. 4-6 round per wave.
- Strategica: come il Deep, più la Wave D, la Wave C estesa ai tre gruppi di figure e la Wave B estesa ai case multi-cloud (vedi `analisi-strategica.md`). Il costo extra si paga scegliendola per poche aziende alla volta.
- L'override dell'utente vince sempre.

## Template di prompt agente (per wave, per azienda)

"Sei un ricercatore. Azienda: {nome}. Angolo: {angolo}. Esegui {Wave X} secondo le regole in {skill-dir}/references/research-principles.md e {skill-dir}/references/honesty-protocol.md (per la Wave C leggi anche {skill-dir}/references/people-mapping.md; per la Wave D, e per le Wave B/C in tier Strategica, leggi anche {skill-dir}/references/analisi-strategica.md). Scrivi i risultati grezzi in {path-grezzi}/wave-X.md con label `[Dato]`/`[Stima]`/`[Ipotesi]`, date e fonti. Dichiara i gap con come verificarli."

Chi lancia gli agent risolve i segnaposto PRIMA del dispatch: `{skill-dir}` è il path assoluto della directory della skill e `{path-grezzi}` è il path assoluto di `raw/{slug}` (o `raw-deep/{slug}`, regola sopra). I sub-agent girano nella directory di lavoro: un path relativo `references/...` per loro non esiste, e senza le regole procederebbero senza label né protocollo di onestà.
