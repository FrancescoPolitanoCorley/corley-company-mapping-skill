# Corley Company Mapping Skill

Skill per [Claude Code](https://claude.com/claude-code) (e agenti compatibili con il formato skill) che trasforma un elenco di aziende, o una singola azienda, in un **dossier di mappatura azionabile** per il team sales/marketing di Corley: business, dati finanziari aggiornati, maturità tecnologica e iniziative AI, legame con AWS, organigramma con contatti, stato nelle liste lead Corley su Drive (calda/fredda), priorità del lead e la lettura dalle nostre angolazioni (AWS, innovazione tecnologica). Output: un file **HTML** dossier, il **PDF** corrispondente e un **DOCX editabile** (si apre in Word; caricato su Drive diventa un Google Doc).

È pensata per qualificare lead, preparare call e personalizzare l'outreach (ABM), con onestà delle fonti integrata: ogni numero è etichettato e datato, i dati mancanti sono dichiarati, niente viene inventato.

---

## Cosa produce

Per ogni azienda, una scheda con:

- **Priorità** (Alta/Media/Bassa), per ordinare la coda di lavoro, con il perché quando diverge dal fit (es. alta per timing, non per dimensione). Il valore economico del lead non viene stimato: lo dimensiona il sales in offerta.
- **Perché ora**: il trigger di timing, senza riferimenti relativi al presente (il dossier non deve invecchiare). Alla domanda "chi contatto per primo?" risponde l'organigramma (contatto ★ e percorso).
- Anagrafica, **finanza datata**, salute, gruppo/round.
- **Prodotto e ricavi, clienti, processi**: come l'azienda fa i soldi, a chi vende e quali processi reggono il suo business (e dove risultano manuali, datati o in mano a poche persone). Solo fatti con label: gli stimoli per la call si preparano a parte.
- **Tecnologia & AI**, incumbent attuale, **legame con AWS**.
- **Organigramma a fasce** Decide / Influenza / Usa con solo le persone rilevanti per la decisione: contatto consigliato (★), nodi "fantasma" per decisori non raggiungibili, riga "percorso" (chi contattare per primo, dove arrivare); contractor e figure di contorno in una riga sotto. Email e telefono per i contatti presenti nei fogli lead; link LinkedIn solo se verificato.
- Rail **"Per Corley"**: ICP fit, pain, leve — la fotografia del cliente dalle nostre angolazioni. Niente materiale di ingaggio (bozze email, mosse, ganci): l'approccio lo decide il sales. Restano stile, temi e canale dei contatti, per calibrare tono e linguaggio.
- **Link rapidi** in testa alla card (sito, LinkedIn azienda, GitHub/docs, bilanci) e fonti linkate accanto ai dati che sostengono.
- Gap & rischi (con "come verificarlo") e fonti cliccabili.

A livello di lista: tabella riepilogativa ordinata per priorità (coda di lavoro), schede raggruppate per settore, e in chiusura solo la legenda.

---

## Installazione

La skill è questo repository: il file `SKILL.md` ha il frontmatter (`name`, `description` con i trigger) e il flusso; la cartella `references/` contiene i dettagli caricati on-demand.

### Per Claude Code (umano)

Clona il repository e copia la skill in una delle directory che Claude Code legge (la cartella installata deve chiamarsi `corley-company-mapping`, come il `name` nel frontmatter):

```bash
git clone git@github.com:FrancescoPolitanoCorley/corley-company-mapping-skill.git

# A livello utente (disponibile in tutte le sessioni)
mkdir -p ~/.claude/skills
cp -R corley-company-mapping-skill ~/.claude/skills/corley-company-mapping
rm -rf ~/.claude/skills/corley-company-mapping/.git

# oppure a livello progetto
mkdir -p .claude/skills
cp -R corley-company-mapping-skill .claude/skills/corley-company-mapping
rm -rf .claude/skills/corley-company-mapping/.git
```

Riavvia/riapri la sessione. La skill si attiva da sola quando il messaggio contiene i trigger (vedi sotto), oppure invocala esplicitamente.

### Per un agente AI

Leggi `SKILL.md` e segui il flusso a 6 fasi, aprendo i file in `references/` quando il flusso lo indica (progressive disclosure). Il template di rendering canonico è `references/report-template.html`.

### Requisiti dell'ambiente

> **Prerequisito obbligatorio: accesso alle liste lead su Google Drive.** La Fase 1 (cross-reference) legge i file lead Corley che vivono su Google Drive. L'accesso può avvenire in due modi, in quest'ordine: **mount locale** (Google Drive Desktop o un export dei file) cercato via shell, oppure **connettore Google Drive (MCP)** quando non c'è nessun mount (es. ambiente cloud). Serve almeno uno dei due: senza, la Fase 1 non parte (niente stato CALDA/FREDDA né contatti dalle liste, dossier basato solo sul web). Se lavori in un ambiente senza filesystem condiviso con Drive, installa e autorizza il connettore **prima** di usare la skill.

- **Accesso alle liste lead**: mount locale di Google Drive **oppure** connettore Google Drive (MCP). Almeno uno dei due, vedi sopra. Senza nessuno dei due la skill prosegue con le sole fonti web e marca lo stato lead "NON VERIFICATO" (non "fredda": l'assenza non è stata verificata).
- **WebSearch / WebFetch** per la ricerca.
- Per il DOCX editabile: **pandoc** (se manca, la skill consegna HTML+PDF e lo segnala).
- Per la consegna su Drive come **Google Doc nativo** (opzionale): CLI **gws** con OAuth Corley (`~/.config/gws-corley`, la stessa delle altre skill del deal engine).
- Per il PDF: un **browser Chromium-based** (Chrome, Chromium, Edge, Brave, Vivaldi, Opera) e accesso alla shell. La skill usa il **browser predefinito di sistema** se è Chromium, altrimenti ripiega su un Chromium installato; rileva tutto da sola su macOS/Linux/Windows, senza percorsi da configurare. Se il predefinito è Safari o Firefox (che non stampano via questa pipeline) e non c'è alcun Chromium, consegna comunque l'HTML e segnala che il PDF va generato a parte.

---

## Come si usa

Frase tipo: *"mappa queste aziende: …"*, *"qualifica questi lead"*, *"prepara la call su {azienda}"*, *"company mapping di {azienda}"*.

**Consiglio operativo: lancia la skill sempre nella stessa directory di progetto.** Il datastore `company-mapping-db.csv` vive lì ed è la memoria delle scansioni: all'avvio la skill lo controlla per prima cosa e, per le aziende già mappate, chiede se rigenerare il dossier dallo storico (pochi secondi, zero ricerca) o rifare la ricerca da capo. Directory diverse = memorie diverse, e si perde il beneficio.

**Input:** un elenco di aziende o una singola azienda. Opzionale: l'angolo (default: lead per consulenza AWS). Come prima azione la skill pone una **domanda a risposta multipla Standard/Deep/Strategica** con le implicazioni di costo e profondità (saltata se il tier è già nella richiesta; senza risposta procede in Standard).

**Output:** nella directory di lavoro, HTML + PDF + DOCX editabile (e su richiesta il Google Doc nativo su Drive via gws). Naming: singola azienda `{id}.html/.pdf/.docx` (slug dell'azienda, es. `kedrion-biopharma.html`), lista `company-mapping-{data}.*`; un nome indicato dall'utente vince sulla convenzione.

---

## Standard vs Deep vs Strategica

| | Standard (default) | Deep | Strategica |
|---|---|---|---|
| Copertura | Azienda & finanza, business del prospect (prodotto e ricavi, clienti, processi), tecnologia & AWS, organigramma essenziale | + layer personale completo dei contatti chiave (percorso, temi, stile, canale), studio del prodotto alla fonte, triangolazione aggressiva | + Wave D procurement & canale d'ingresso (portale fornitori, acquisti, eventi), organigramma a tre gruppi (IT/Innovation, Procurement, Core business), relazione AWS con domande per il referente di reparto, case multi-cloud |
| Round di ricerca per wave | 2-3 | 4-6 | 4-6 + Wave D |
| Quando | sgrezzare liste lunghe, qualificare | preparare a fondo un singolo account per una call | account enterprise da lavorare con un percorso di ingaggio strutturato |

> **Costo del Deep.** Il tier Deep consuma circa **3 volte il tempo e i token** del tier Standard, a parità di azienda. Riferimento misurato: una run Deep su una azienda ha richiesto ~9 minuti e ~150k token di output; lo Standard si attesta intorno a un terzo. Usa Deep sull'account che vale la call, Standard per sgrezzare il resto. La Strategica costa più del Deep: va scelta per poche aziende alla volta.

Standard e Deep sono l'**analisi commerciale** (gestione sales); la Strategica è l'**analisi strategica** (marketing + commerciale + operativa su account grandi). Dettagli in `references/analisi-strategica.md`. L'utente può sempre forzare il tier.

---

## Come funziona (flusso a 6 fasi)

0. **Intake & angolo** — prima azione: domanda a risposta multipla Standard/Deep/Strategica (implicazioni esplicite); poi lista o singola azienda, angolo default Corley con override, crea/riprende `PROGRESS.md`.
1. **Cross-reference lead Drive** (sempre, prima del web) — cerca nei file lead Corley (shell sul mount locale di Drive se c'è, altrimenti tool Drive con query mirate), fuzzy match sul nome azienda, classifica calda/fredda, estrae lista di provenienza, evento, anno, note, livello AWS, status, account manager, email e telefono. Nel dossier la fonte si cita col nome del file (es. "lead AWS Summit 2026"), mai come "CRM".
2. **Ricerca web in wave** (fan-out parallelo di sub-agent) — A azienda & finanza (+ trigger di timing, segnali di dimensione), B tecnologia & AWS (+ incumbent; in Strategica anche case multi-cloud), C persone (organigramma; in Deep layer personale; in Strategica tre gruppi di figure), D procurement & canale d'ingresso (solo Strategica). I grezzi vanno nella directory del tier (`raw/`, `raw-deep/`, `raw-strategica/`). Su liste lunghe si lavora a lotti di 5-8 aziende (Fasi 2-4 per lotto, PROGRESS aggiornato per lotto): una run interrotta riprende dal primo lotto incompleto.
3. **Sintesi** — connette i segnali, calcola priorità e ICP fit, deriva pain e leve, applica le label, riconcilia i conflitti, dichiara i gap, prepara la riga del datastore. Niente materiale di ingaggio: il dossier è la fotografia.
4. **Verifica** — un controllo rilegge i contenuti (claim senza fonte, contraddizioni, dati stale, gap non dichiarati) prima del rendering; a verifica superata le righe vengono scritte nel datastore CSV.
5. **Output** — HTML dossier + PDF (Chrome headless) + DOCX editabile (pandoc, formato ripensato per il documento di testo).

### Onestà delle fonti (regola non negoziabile)

Ogni affermazione porta una label: `[Dato]` (verificato), `[Stima]` (calcolato con assunzione dichiarata; include priorità e ICP fit), `[Ipotesi]` (da confermare). Mai inventare: un gap dichiarato con "come verificarlo" è sempre preferibile a un valore tirato a indovinare. Vale per dati finanziari, email, telefono e URL LinkedIn. Solo fonti pubbliche; su ogni informazione personale citata si applica il "creepy test".

---

## Persistenza: il datastore CSV

La skill non butta via quello che ricava. Ogni azienda sintetizzata viene salvata in un unico file CSV locale, `company-mapping-db.csv`, nella directory di lavoro. È la **memoria** della skill: l'HTML e il PDF sono viste su quei dati.

- **Una riga per azienda** (per run): campi piatti (anagrafica, finanza, prodotto e ricavi, clienti, processi, priorità, perché ora, pain/leve, note, gap; in Strategica anche `procurement` e `relazione_aws`) più due colonne JSON, `contatti_json` (l'organigramma: persone, fascia decide/influenza/usa, email, telefono, LinkedIn) e `fonti_json`. I testi conservano le label `[Dato]`/`[Stima]`/`[Ipotesi]`, così le card si ricostruiscono identiche.
- **Crea o append, dopo la verifica**: se il file non c'è viene creato con l'intestazione, altrimenti si appende; la scrittura avviene solo a verifica superata, così il registro non conserva righe sbagliate. È un registro storico: le righe vecchie non si toccano (audit trail). Su una stessa azienda mappata più volte, in rigenerazione vince la riga più recente (a parità di data, l'ultima appesa).
- **Locale, non versionato**: è in `.gitignore` perché contiene dati su persone e aziende. Resta sulla macchina, non finisce su git.
- **Rigenerare senza ricerca**: per ricreare, ri-stilizzare o ri-esportare dossier di aziende già mappate, la skill legge il CSV e renderizza HTML/PDF **senza rifare la ricerca**. Legge pochi KB per azienda invece di rilanciare wave da centinaia di migliaia di token: è la via economica per iterare sulla resa o ricomporre i report. Dettaglio in `references/data-store.md`.

## Struttura

```
corley-company-mapping/
├── SKILL.md                      # driver: flusso 6 fasi, tier, progressive disclosure
├── ACCEPTANCE.md                 # criteri di qualità
├── README.md
└── references/
    ├── research-principles.md    # source tier, recency, triangolazione
    ├── honesty-protocol.md       # label, no-invenzione, GDPR, creepy test
    ├── lead-crossref.md          # scansione liste lead su Drive, fuzzy match, email/telefono
    ├── research-waves.md         # Wave A/B/C/D, scaling Standard/Deep/Strategica, trigger, incumbent
    ├── analisi-strategica.md     # tier Strategica: Wave D procurement, tre gruppi figure, relazione AWS (+ TODO Odoo)
    ├── people-mapping.md         # organigramma a fasce, layer personale, LinkedIn
    ├── synthesis.md              # priorità, perché ora, pain/leve, append al CSV
    ├── verification-agent.md     # self-check pre-output
    ├── scheda-template.md        # contratto di stile + generazione PDF
    ├── data-store.md             # datastore CSV: schema, append, rigenerazione senza ricerca
    └── report-template.html      # template canonico di rendering (azienda di esempio)
```

Gli output delle run (HTML/PDF dei dossier reali, grezzi, `PROGRESS.md`) e il datastore `company-mapping-db.csv` restano nella directory di lavoro e non fanno parte di questo repository.

---

## Configurazione specifica Corley

Il cross-reference dei lead punta a una cartella Google Drive interna di Corley (liste lead da eventi, export, dossier). L'ID della cartella è in `references/lead-crossref.md`: cambiandolo si adatta la skill a un altro archivio. Tono e posizionamento seguono le convenzioni Corley (partner tecnico, non vendor; i numeri parlano da soli).
