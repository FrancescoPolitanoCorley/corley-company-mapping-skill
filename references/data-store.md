# Datastore CSV (memoria delle mappature)

La skill non deve perdere quello che ricava: ogni azienda sintetizzata viene salvata in un unico file CSV locale. Così l'HTML e il PDF si possono **rigenerare leggendo il CSV**, senza rifare la ricerca (che costa molti token e minuti). Il CSV è la fonte dati; HTML/PDF sono viste.

## Il file

- Nome: `company-mapping-db.csv` nella directory di lavoro.
- **Locale, non versionato** (è in `.gitignore`): contiene dati su persone e aziende, resta sulla macchina.
- **Se non esiste, crealo** con la riga di intestazione; **se esiste, vai in append** (una riga per azienda sintetizzata nella run). È un registro storico: non riscrivere né cancellare le righe vecchie (audit trail, come per il file domande nei deal).

## Una riga = una azienda (in una data run)

Colonne (in quest'ordine):

```
id,data_aggiornamento,angolo,tier,azienda,alias,settore,sede,dimensione,dipendenti,ricavi,ricavi_anno,ricavi_label,utile_perdita,utile_label,situazione_finanziaria,salute,gruppo_round,tech_ai,incumbent,legame_aws,lead_stato,lead_evento,lead_anno,lead_lista,lead_status,lead_account_manager,perche_ora,icp_fit,priorita,pain,leve,note,gap_rischi,contatti_json,fonti_json,procurement,relazione_aws,prodotto_ricavi,clienti,processi
```

`procurement` e `relazione_aws` sono i blocchi del tier Strategica: restano vuote nelle
run Standard e Deep. Le ultime tre (`prodotto_ricavi`, `clienti`, `processi`) sono le voci
di business della scheda (PRODOTTO E RICAVI, CLIENTI, PROCESSI): si compilano in ogni tier.

Compatibilità: i CSV creati prima della v1.4.0 possono avere colonne rimosse (`deal_stimato`, `contro_leva`, `mossa`, `bozza_apertura`) e le colonne `crm_*` al posto di `lead_*` (senza `lead_lista`). Se il file esistente ha la vecchia intestazione, mantieni LA SUA intestazione (campi rimossi vuoti, `crm_*` = i corrispondenti `lead_*`); in rigenerazione le colonne legacy si leggono con la stessa mappatura.

**Colonne del tier Strategica**: `procurement` e `relazione_aws`, in coda all'intestazione canonica (sopra). Se il file esistente non le ha, mantieni la sua intestazione e riversa i due blocchi nel campo `note` con prefisso `PROCUREMENT:` / `RELAZIONE AWS:`; **in rigenerazione**, se `tier=Strategica` e i blocchi stanno in `note` con quei prefissi, estraili e rendili nelle loro sezioni della scheda, non dentro il callout note. `tier` vale `Strategica`. Le risposte del referente AWS non entrano mai nel CSV (vedi `analisi-strategica.md`: nota locale).

**Colonne di business**: `prodotto_ricavi`, `clienti` e `processi`, in coda all'intestazione canonica (sopra), con le label inline come gli altri campi testuali. Se il file esistente non le ha, mantieni la sua intestazione e riversa le tre voci nel campo `note` con prefisso `PRODOTTO E RICAVI:` / `CLIENTI:` / `PROCESSI:`; **in rigenerazione**, se stanno in `note` con quei prefissi, estraile e rendile nelle loro righe della scheda, non dentro il callout note. Una riga scritta prima che le voci esistessero non le ha né in colonna né in `note`: in rigenerazione le tre righe della scheda si rendono come gap ("non rilevato in questa mappatura: serve un aggiornamento della ricerca"), mai omesse e mai riempite a memoria.

- `id`: slug stabile dell'azienda (kebab-case, senza forma societaria: "Kedrion Biopharma" → `kedrion-biopharma`). Le run successive sulla stessa azienda riusano lo stesso `id`.
- `data_aggiornamento`: data della run (YYYY-MM-DD).
- I campi testuali (`ricavi`, `prodotto_ricavi`, `clienti`, `processi`, `pain`, `leve`, `note`, ...) **mantengono le label inline** `[Dato]`/`[Stima]`/`[Ipotesi]` così la card si ricostruisce identica.
- `priorita` (Alta/Media/Bassa), `icp_fit`: i giudizi, già con `[Stima]`.
- `lead_stato`: `CALDA`/`FREDDA`/`NON VERIFICATO`. `lead_lista`: nome breve del file lead di provenienza (es. "lead AWS Summit 2026"). `perche_ora`: il trigger di timing.
- `contatti_json`: array JSON, un oggetto per persona dell'organigramma:
  `{"nome","fascia":"decide|influenza|usa","ruolo","star":bool,"ghost":bool,"email","telefono","linkedin","fonte_lead","note"}`
- `fonti_json`: array JSON `[{"label","url"}, ...]`.

Queste due colonne JSON gestiscono la cardinalità variabile (più contatti, più fonti) restando dentro un solo CSV.

## Come scrivere (in modo sicuro)

I campi contengono virgole, virgolette e a volte newline: **non concatenare le righe a mano**, romperesti il CSV. Usa uno strumento che faccia il quoting RFC4180:

- macOS/Linux: il modulo `csv` di Python (`csv.writer`, scrive header se il file non esiste, poi append in `'a'`).
- Windows (PowerShell): `Export-Csv -Append -NoTypeInformation -Encoding UTF8` (oppure `Import-Csv`/`Export-Csv` per leggere e riscrivere).

Esempio (Python, append-safe):

```python
import csv, os, json
COLS = ["id","data_aggiornamento","angolo","tier","azienda","alias","settore","sede","dimensione","dipendenti","ricavi","ricavi_anno","ricavi_label","utile_perdita","utile_label","situazione_finanziaria","salute","gruppo_round","tech_ai","incumbent","legame_aws","lead_stato","lead_evento","lead_anno","lead_lista","lead_status","lead_account_manager","perche_ora","icp_fit","priorita","pain","leve","note","gap_rischi","contatti_json","fonti_json","procurement","relazione_aws","prodotto_ricavi","clienti","processi"]
# row = dict con i campi della scheda; "contatti" e "fonti" sono liste Python (vengono serializzate qui)
row = {"id": "kedrion-biopharma", "data_aggiornamento": "2026-06-09", "contatti": [], "fonti": []}  # esempio
path = "company-mapping-db.csv"
new = not os.path.exists(path)
with open(path, "a", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=COLS)
    if new: w.writeheader()
    row["contatti_json"] = json.dumps(row.pop("contatti", []), ensure_ascii=False)
    row["fonti_json"] = json.dumps(row.pop("fonti", []), ensure_ascii=False)
    w.writerow({k: row.get(k, "") for k in COLS})
```

## Check all'avvio (Fase 0)

Il datastore si controlla in Fase 0, DOPO il check sul Drive di reparto (che è la fonte condivisa e vince come primo passo, vedi SKILL.md): se il file esiste e contiene un `id` richiesto, l'azienda è già stata scansionata in locale. In quel caso si chiede all'utente se rigenerare il dossier dal CSV (sotto), rifare la ricerca da capo o — se il tier richiesto è superiore a quello della riga — fare l'upgrade incrementale (solo i moduli mancanti); non si riparte mai da zero in silenzio su un'azienda già in memoria.

## Rigenerare HTML/PDF senza ricerca (il punto del datastore)

Quando l'utente chiede di **ricreare, ri-stilizzare o ri-esportare** un dossier di aziende già mappate (o di metterne alcune già note in un nuovo report), NON rifare le Fasi 1-4 (lead Drive, ricerca, sintesi e verifica sono già consolidate nel CSV): leggi il CSV e renderizza.

1. Carica `company-mapping-db.csv`. Per ogni `id` tieni **solo la riga più recente** (`data_aggiornamento` massima; a parità di data vince l'ultima riga in ordine di file, cioè l'append più recente): le run vecchie restano nel file come storico ma non si renderizzano.
2. Filtra alle aziende richieste (se l'utente ne indica un sottoinsieme).
3. Per ogni riga: ricostruisci la card secondo `scheda-template.md` (i campi testuali hanno già le label; `contatti_json`/`fonti_json` si de-serializzano in organigramma e fonti).
4. Genera HTML + PDF come in Fase 5.

Questo legge pochi KB per azienda invece di rilanciare wave di ricerca da centinaia di migliaia di token: è la via economica per iterare sulla resa o rimescolare i dossier.

## Quando scrivere

La Fase 3 (sintesi) **prepara** la riga; l'**append avviene dopo la Fase 4**, a verifica superata e con le eventuali correzioni applicate, prima o insieme al rendering di Fase 5. Così il registro append-only non conserva mai una riga sbagliata come "più recente". Ogni azienda mappata finisce sempre nel datastore, anche quando l'output richiesto è un singolo HTML.
