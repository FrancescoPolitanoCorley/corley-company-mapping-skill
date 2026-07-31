# Analisi strategica (terzo tier)

Requisiti raccolti dal team marketing (call di raccolta requisiti, lug 2026). L'analisi
strategica serve quando l'azienda non si lavora in demand generation classica ma con un
percorso di ingaggio strutturato e multi-canale: eventi, accreditamento come fornitore,
più interlocutori in parallelo. Target tipico: aziende grandi (fatturati importanti,
tante figure interne), spesso di produzione, lavorate una o poche alla volta.

**Terminologia condivisa col marketing**: Standard e Deep sono "analisi commerciale"
(qualifica per la gestione sales, aziende di ogni tipo); questo tier è "analisi
strategica" (marketing + commerciale + operativa). Le informazioni di base sono le
stesse: la strategica AGGIUNGE moduli, non sostituisce nulla del Deep.

`Strategica = Deep + i quattro moduli qui sotto.`

## Proporzionalità (prima di partire)

- **Poche aziende alla volta.** Con più di 3 aziende chiedi conferma esplicita
  all'utente anche se il tier è già dichiarato nella richiesta ("la Strategica è
  pensata per pochi account: confermi su N aziende, o Strategica sulle prime e
  Standard/Deep sul resto?"). I lotti di Fase 2 in Strategica sono di 2-3 aziende
  (vedi `research-waves.md`).
- **Check di adeguatezza.** Su una PMI senza procurement strutturato la Wave D e i tre
  gruppi rendono poco: se l'azienda è piccola, nella domanda di Fase 0 consiglia il
  Deep e riserva la Strategica agli account con la complessità che la giustifica.
  L'override dell'utente vince comunque.
- **Costo.** Non ancora misurato su una run reale: più del Deep (una wave in più e
  Wave B/C estese). Dopo la prima run reale, annotare il riferimento misurato in
  SKILL.md come fatto per il Deep.

## 1. Wave D — Procurement & canale d'ingresso

Wave aggiuntiva di Fase 2 (grezzi in `wave-D.md` nella directory dei grezzi della run,
stesse regole delle altre):

- **Portale / albo fornitori**: esiste? Come ci si registra e ci si qualifica (requisiti,
  certificazioni richieste, documenti)? Link diretto al portale. Se non esiste, dirlo:
  l'accreditamento passa dalle persone (vedi gruppo Procurement sotto).
- **Processo acquisti**: come compra l'azienda (gare, vendor list, acquisti diretti),
  soglie note, policy pubbliche di fornitura.
- **Eventi e fiere**: dove l'azienda è presente (espone, sponsorizza, parla): sono i
  punti di contatto fisici per la strategia di ingaggio.

Due regole di disciplina:

- **Dichiara l'entità titolare.** Portale e processo acquisti valgono per una specifica
  entità giuridica: gruppo o singola società? Filiale italiana con procurement centrale
  estero? Se il perimetro non è certo, label `[Ipotesi]` + gap ("verificare a quale
  entità si applica il portale"). Un accreditamento sull'entità sbagliata brucia tempo
  del sales.
- **Round proporzionati.** Se il primo ciclo di ricerca non fa emergere né portale né
  processo strutturato, non insistere per 4-6 round: chiudi la wave con l'esito
  negativo dichiarato e il canale persone come alternativa.

L'esistenza del portale fornitori NON chiude la ricerca delle persone: le figure si
mappano comunque, in parallelo.

## 2. Organigramma a tre gruppi di figure (estensione Wave C)

In strategica l'organigramma copre tre gruppi, oltre alle regole di
`people-mapping.md` (fasce decide/influenza/usa, nodo ★, fantasmi):

| Gruppo | Figure tipiche | Perché |
|---|---|---|
| IT & Innovation | CIO, IT Director, IT Manager, Innovation Manager, R&D manager | interlocutore naturale su cloud e AI |
| Procurement | Responsabile acquisti, purchase manager, buyer di categoria | accreditamento e trattativa |
| Core business / Operations | il referente che vive i problemi del core e ha il mandato di risolverli | è lì che nascono i progetti con budget |

Il terzo gruppo si declina sul settore: manifattura → direttore di produzione, di
stabilimento, operations manager, direttore di linea; logistica → logistics manager;
retail → direttore operations retail. La domanda guida: "chi conosce i problemi del
core business e ha l'obiettivo di risolverli?".

**I tre gruppi dicono DOVE cercare, non sono una quota da riempire.** Un gruppo senza
figure reperibili si rende con UN nodo fantasma e un gap dichiarato, non con nomi
single-source infilati per completezza: valgono le regole di `people-mapping.md` (solo
persone rilevanti, contatti azionabili). E i gruppi non sostituiscono le fasce: il
procurement tipicamente INFLUENZA il progetto e decide sull'accreditamento, non è un
decisore di budget progetto — ogni persona va comunque collocata nella fascia giusta.

## 3. Relazione AWS (fonte interna, riservata)

Chi copre l'account lato AWS e quanto è ingaggiato non si trova con la ricerca web: si
chiede al referente AWS di reparto (canale demand / partner development). La skill
prepara il lavoro, non inventa e non diffonde:

- Nel dossier il blocco RELAZIONE AWS contiene SOLO ciò che il web dà (case study,
  utilizzo dichiarato, job posting) e la **lista di domande pronta da girare al
  referente AWS**: chi è l'account manager sull'azienda; quanto spende oggi su AWS;
  che progetti ci sono in corso; quali partner ci stanno già lavorando; quanto l'AM è
  ingaggiato con quei partner.
- **Niente [Stima] su questi campi.** AM, spending, progetti e partner ingaggiati
  ammettono solo `[Dato]` da fonte web o `[Da chiedere ad AWS]`: uno spending stimato
  a benchmark presentato al referente AWS come intelligence è il modo migliore per
  perdere credibilità.
- **Le risposte del referente sono informazione interna, non fonte pubblica: NON vanno
  nel dossier che si carica su Drive.** Si annotano in una nota locale nella directory
  di lavoro (es. `relazione-aws-{slug}.md`), fuori dal PDF/DOCX condiviso. Giudizi su
  persone AWS o sui loro rapporti coi partner in un documento di reparto sono un
  rischio di relazione: non devono esistere.
- **Lettura del contesto, non sequenza di contatto.** Se emerge che l'AM è molto legato
  a un partner incumbent, nel materiale locale si annota come segnale di rischio
  ("possibile conflitto d'interesse dell'AM: valutare l'ordine di ingaggio col
  referente AWS e col sales"), mai come istruzione operativa ("non passare dall'AM"):
  il dossier resta fotografia, l'ordine di ingaggio lo decide il sales — e in un deal
  con fondi AWS l'AM è comunque un passaggio obbligato.

## 4. Case pubblici multi-cloud (estensione Wave B)

In strategica la Wave B cerca i case study pubblici anche fuori da AWS (Azure, GCP,
OCI): un case pubblico su un altro cloud è un dato di incumbent di prima qualità e
cambia la strategia di ingresso.

## Strategica su un PARTNER

I moduli sopra assumono un PROSPECT. Se il target è un PARTNER (angolo alleanza, vedi
`partner-vs-prospect.md`), i moduli si declinano così:

- **Wave D**: non si cerca l'accreditamento come fornitore; si cercano il programma
  partner/canale (se esiste), i modelli di collaborazione noti (subappalto, co-selling,
  white label) e gli eventi dove incontrarli.
- **Tre gruppi**: al posto di Procurement e Core business si mappano alliance/partner
  manager, responsabili commerciali e practice lead delle aree in overlap.
- **Relazione AWS**: le domande al referente cambiano taglio: che tier di partnership
  AWS ha, quali competency, con chi co-sella, dove ci sovrapponiamo e dove siamo
  complementari.

Restano invariati: regole di riservatezza del blocco AWS, proporzionalità, onestà.

## Upgrade da una run precedente

L'azienda è spesso già stata mappata in Standard o Deep. In quel caso non si rifà tutto
e non si riusa secco: si propone l'**upgrade incrementale** (vedi Fase 0 in SKILL.md):
si riusano le wave A-C recenti e si eseguono solo la Wave D e le estensioni di B e C.
I grezzi della run Strategica vanno nella directory del suo tier
(`raw-strategica/{slug}/`, regola generale in `research-waves.md`): mai sovrascrivere
i grezzi delle run precedenti.

## Scheda e datastore

La scheda azienda guadagna due blocchi (vedi `scheda-template.md`):

```
PROCUREMENT & CANALE: {portale fornitori (link, entità titolare) / processo acquisti / eventi e fiere}   (solo Strategica)
RELAZIONE AWS: {solo dati web} [Da chiedere ad AWS] + domande pronte per il referente   (solo Strategica)
```

Nel CSV le due colonne `procurement` e `relazione_aws` vanno in coda (vedi
`data-store.md`); `tier` vale `Strategica`. Le risposte del referente AWS NON entrano
nel CSV né nel dossier: vivono nella nota locale.

## TODO — Integrazione Odoo (non ancora attiva, da progettare con cura)

Emersa nella stessa raccolta requisiti ma volutamente NON implementata: va disegnata
bene prima di attivarla (matching senza falsi positivi, regole anti-duplicato, GDPR sui
contatti trovati sul web, cosa scrivere e cosa no). Le due idee parcheggiate:

1. **Cross-reference Odoo in Fase 1**: contatti (`res.partner`) e lead/opportunità
   (`crm.lead`, anche non attivi) già esistenti sull'azienda, per conoscere lo stato
   della relazione prima di pianificare l'ingaggio. Sola lettura.
2. **Caricamento contatti su Odoo (sperimentale)**: a dossier consegnato, riportare a
   CRM il profilo azienda e i contatti mappati (arricchire gli esistenti, creare i
   nuovi solo con recapiti verificati). Scrittura verso l'esterno: comunque solo con
   ok esplicito dell'utente.

Fino ad allora la skill NON interroga né scrive Odoo: se serve lo stato CRM, si
verifica a mano fuori dalla skill.

## Cosa la strategica NON è

Il dossier resta la fotografia dell'azienda: la strategia di contatto operativa (chi
scrive, quando, con che materiale, a che evento) la costruisce il sales/marketing a
valle. Le bozze di ingaggio non entrano nel dossier, come per gli altri tier.
