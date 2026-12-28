# Partner vs Prospect (classificazione e angolo di mappatura)

Due tipi di target, due mappature. Il TIPO si decide in Fase 0 (intuizione + conferma) e
cambia l'angolo delle wave, la lettura "Per Corley" della scheda e la destinazione su Drive.

## Classificazione (segnali)

| Segnale | Indica |
|---|---|
| Vende servizi IT/cloud/consulenza/system integration (offerta sovrapponibile a Corley) | PARTNER (è un competitor: la mappatura serve a capire se conviene allearsi) |
| Il brief parla di partnership, co-selling, alleanza, subappalto, white label | PARTNER |
| Richiesta arrivata in ottica alleanze (es. da Sales Director) | PARTNER |
| Azienda di prodotto/verticale (manifattura, ISV, retail, PA...) con un need | PROSPECT |
| Referral AWS con caso d'uso, lead da evento, richiesta di preventivo | PROSPECT |
| Ambiguo (es. software house che potrebbe essere cliente E canale) | chiedi — e dillo nella domanda ("possiamo mappare entrambe le letture") |

In caso di dubbio la domanda si fa SEMPRE (AskUserQuestion, ipotesi come prima opzione).
Nota: controlla lo storico in ENTRAMBE le dir Drive — un'azienda può cambiare ruolo nel
tempo (cliente che diventa canale, partner che diventa cliente).

## Angolo PARTNER (cosa cambia rispetto al prospect)

Domanda guida: **"conviene allearsi, e a che condizioni?"** — non "è un buon lead?".

- **Wave A (azienda & finanza)**: uguale nella sostanza, ma pesa di più: dimensione e
  copertura territoriale/verticale, salute finanziaria (un partner fragile è un rischio di
  filiera), assetti societari (gruppi, M&A in corso: un partner comprato da un competitor
  cambia campo).
  Le voci PRODOTTO E RICAVI, CLIENTI e PROCESSI si compilano anche per il partner: sono
  la base della mappa overlap/complementarità (cosa vende e a chi).
- **Wave B (tecnologia)**: diventa **analisi dell'OFFERTA e della practice**: che servizi
  vendono davvero, che partnership cloud hanno (tier AWS? competency? o Azure/GCP-first?),
  certificazioni, casi studio, verticali presidiati. Output chiave: la **mappa
  overlap/complementarità** con l'offerta Corley — dove ci pestiamo i piedi (competizione
  diretta) e dove ci completiamo (loro forti dove Corley non arriva e viceversa).
- **Wave C (persone)**: il target non è il buyer ma chi decide le alleanze: titolari/CEO,
  alliance/partnership manager, responsabili commerciali. Fascia "decide" = chi firma un
  accordo di partnership.
- **Scheda, sezione "Per Corley"** (sostituisce ICP fit/Pain/Leve):
  - **PARTNER FIT** (alto/medio/basso) [Stima]: complementarità di offerta e territorio,
    non-conflittualità sui clienti target, forza relativa su AWS.
  - **OVERLAP**: dove siamo competitor diretti (e su quali deal tipo) — è il costo/rischio
    dell'alleanza.
  - **MODELLI DI COLLABORAZIONE plausibili**: co-selling, subappalto reciproco, referral,
    white label, ATI su gare — con il perché dalla ricerca.
  - **RISCHI**: conflitto sui clienti, dipendenza, asimmetria di dimensione, partnership
    concorrenti già attive (es. legami stretti con altri SI o con vendor rivali).
- **Priorità**: ordina la coda alleanze (fit, momento, aggancio disponibile), non il funnel
  vendita.
- **Lead crossref (Fase 1)**: vale comunque — un partner può essere nei lead Drive come ex
  prospect o contatto evento; segnalalo.

## Destinazione Drive

- PROSPECT → `PROSPECT/{Azienda}/` (folder id `1P5yIeO9rBPxnWnR1NuzLTyrVaf2F3AWF`)
- PARTNER → `PARTNER/{Azienda}/` (folder id `18n2VN6buD54jVLhAhTpaKXtjesyZV6Oa`)
- Radice Sales di riferimento: `16a888Ko242nEDMKVBz_b7gyC7pGMMM-X`. Cartelle con nome
  leggibile dell'azienda (convenzione dei colleghi), non slug.

Nel datastore CSV il tipo si registra nel campo `angolo` (prefisso "PARTNER — " o
"PROSPECT — ").
