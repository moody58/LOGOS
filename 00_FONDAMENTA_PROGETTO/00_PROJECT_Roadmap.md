# 00_PROJECT_Roadmap
Versione: v48

DATA: 2027-01-01

## Tranche M10

**Fase B · 07/14 · 1° gennaio 2027.** [M10/T1](00_PROJECT_State.md#esito-m10t1) ha qualificato le rettifiche e i rimborsi. [M10/T2](00_PROJECT_State.md#esito-m10t2) completa la parte di CF-05 e VF-08 relativa alle ripetizioni, alle richieste concorrenti e ai confini delle transazioni composte. Il peso di M10 si assegna una volta sola. Core 60 → 69/100, 10 PASS su 15, 31 punti residui. Traguardo B 78%. Consuntivo orario T1 e T2 non acquisito.

**P1-04 qualificata nei flussi interessati.** La protezione riguarda la stessa richiesta di salvataggio, decisione, rettifica o rimborso. Una nuova conferma con un altro UUID ha identità distinta. R12 verifica la contesa del blocco per richiesta. Per la portata delle prove e i vincoli di riuso vedere [residui M10](00_PROJECT_Gap_Register.md#residui-m10).

Seguono nel piano M07, M12, M13, M13/BI, M14/T1, M14/T2 e M15. Prima di M07 verificare pubblicazione documentale, rebind e mandato della Regia. Portare i [tre riscontri R08](00_PROJECT_Gap_Register.md#ux-eventi-r08) alla revisione finale di Eventi secondo AL-05. Per M13 usare i fatti efficaci e distinguere i rimborsi. Nessuna attivazione implicita.

## Avanzamento della fase B al 26 dicembre 2026

**Tranche 05/14 · M06 PASS tecnico-funzionale.** L’[accettazione M06](00_PROJECT_State.md#accettazione-m06) copre CF-04 per economia e tempo, con VF-01 e VF-07 limitate. Sulla baseline v1.0 il Core passa da 52/100 a **60/100** (+8 punti, 9/15, 40 residui). Il traguardo della fase B resta 78%.

Alla chiusura M06 la tranche successiva prevista era M10/T1. Per l’avanzamento successivo vale [Tranche M10](#tranche-m10).

<a id="avanzamento-della-fase-a-al-15-dicembre-2026"></a>

<a id="avanzamento-della-fase-a-al-20-dicembre-2026"></a>

## Avanzamento della fase A al 21 dicembre 2026

**Tranche 03/14 · M05/T4 · PASS tecnico-funzionale.** D-M05-04 è soddisfatta nel perimetro qualificato. Il percorso A riusa le partecipazioni T3 per associare più Entity allo stesso Project e contare i Project distinti per coppia senza dipendere dagli eventi. [Stato e limiti T4](00_PROJECT_State.md#m05t4--relazioni-stabili-multiple)

**Tranche 04/14 · M05 e CF-03 PASS tecnico-funzionale.** Il 20 dicembre la review indipendente ha confermato l’accettazione. La fase A raggiunge **52/100** sulla baseline v1.0. Il consolidamento M05 è pubblicato nel pin di partenza di M06. G11 resta INTEGRATO PARZIALE. Nessun consuntivo orario acquisito. [Esiti VF-03, VF-04 e VF-06](00_PROJECT_State.md#accettazione-m05)

## Road to Core v1.0

La Regia R02 ha approvato il completamento del Core universale prima delle installazioni operative ASPRI e ADEXIMA, in quest'ordine. Il percorso usa Retool e Supabase, il Modello A e il contratto C1/C2. Le installazioni indipendenti condividono lo stesso Core versionato e hanno dati, risorse e binding fissi e separati, con blocco in caso di configurazione incoerente. All’avvio del piano la misura sulla baseline v1.0 era di **42/100** con sette milestone PASS e otto residue. M05/T1 è concluso e vale zero punti aggiuntivi.

**Grado di approvazione.** L'orientamento e il gate BI sono approvati. La sequenza delle 14 microsessioni, i criteri di uscita e le stime restano un piano indicativo con assenso di massima. La Regia conferma i singoli mandati secondo le dipendenze effettive. M05/T2 è stato confermato il 29 novembre 2026 e ha ottenuto **PASS funzionale nel perimetro UAT accettato** e **PASS documentale assistito 12/12**. Consolidamento pubblicato e verificato. [Stato T2](00_PROJECT_State.md#m05t2--pass-funzionale-e-consolidamento-pubblicato)

### Sequenza indicativa

| # | Fase | Microsessione | Criterio di uscita da qualificare nel mandato | Ore |
|---:|:---:|---|---|---:|
| 1 | A | M05/T2 · Identità delle operazioni · completato nel perimetro T2 | Identità opaca persistente, ancora anche senza incasso, correlazione 1:N, trattamento dei legacy e separazione dalla rettifica | 5–8 |
| 2 | A | M05/T3 · Partecipazioni con ruolo · completata, documenti pubblicati | Relazioni esplicite con FK, ambito, ruoli e storico, mantenendo le FK primarie | 6–10 |
| 3 | A | M05/T4 · Relazioni stabili multiple · PASS tecnico-funzionale | Due posizioni genitoriali rappresentabili nel Core con ruoli distinti, recuperabilità e conteggio univoco | 4–7 |
| 4 | A | M05 · Accettazione CF-03 · PASS tecnico-funzionale | VF-03, VF-04 e VF-06 verificati riusando le prove valide e integrando il residuo | 2–4 |
| 5 | B | M06 · Economia e tempo · PASS nel perimetro M06 | Importi, unità, date, durata e classificazione interrogabili, con spese e incassi distinguibili | 5–9 |
| 6 | B | M10/T1 · Rettifiche · PASS tecnico-funzionale nel perimetro T1 | Correzione dei fatti definitivi con originale, lineage ed efficacia coerente | 5–9 |
| 7 | B | M10/T2 · Idempotenza e atomicità · PASS qualificato | Garanzie nei flussi necessari al ledger, con verifica degli effetti duplicati | 4–7 |
| 8 | B | M07 · Obbligazioni, versamenti e scadenze | Rapporto rappresentabile anche senza pagamento, con prezzo, acconti, saldo e scadenze coerenti | 8–14 |
| 9 | C | M12 · Revisione NEW e UX funzionale | Revisione del dato destinato a persistenza, leggibilità e operatività su mobile | 5–8 |
| 10 | C | M13 · Proiezioni e aggregazioni | Dati efficaci affidabili per progetto, entità, periodo, correlazioni e rettifiche | 6–10 |
| 11 | C | M13/BI · Qualificazione analitica | Piattaforma scelta, integrata e collaudata con Dashboard Base dimostrativa | 4–8 |
| 12 | D | M14/T1 · Release e configurazione | Artefatti versionati, compatibilità schema e risorse/binding configurabili | 5–9 |
| 13 | D | M14/T2 · Replica e ripristino | Replica di qualificazione indipendente, isolamento e ripristino comprovati | 4–7 |
| 14 | D | M15 · Accettazione integrata | VF-01–08 nei casi Core pertinenti, VF-09 qualificato in M14 e assenza di impedimenti obbligatori | 5–8 |

| Fase | Ore ordinarie | Proiezione Core a PASS effettivi |
|---|---:|---:|
| A · Struttura e correlazioni | 17–29 | 42% → 52% raggiunto |
| B · Economia e affidabilità | 22–39 | 52% → 78% |
| C · Utilizzabilità e analisi | 15–26 | 78% → 89% |
| D · Release e accettazione | 14–24 | 89% → 100% |

**Stima ordinaria 68–118 ore, budget prudenziale 85–150 ore.** Le ore sono indicative e comprendono il collaudo e il consolidamento ordinari. Registrare a ogni chiusura esito tecnico, pubblicazione, milestone PASS, percentuale ufficiale, ore effettive, residuo, rischi e prossimo passo. La fotografia iniziale è 0/14 tranche del piano e nessun consuntivo acquisito. Aggiornare le stime sul residuo effettivo e contabilizzare separatamente l'eventuale lavoro documentale straordinario fuori budget.

### Dipendenze e criteri di variazione

- Acquisire la fonte applicativa autorevole P0-01 prima di ogni modifica Retool pertinente. Preservare le garanzie P0-02 di lifecycle e sicurezza. Trattare i residui P1-01 nei mandati che ne dipendono.
- P1-02/M05 soddisfa il prerequisito di correlazione per i flussi che usano identità di operazione e partecipazioni. In T2 il contratto D-M05-02, D-M05-05 e D-M05-06 è qualificato. Autorità persistente per installazione, distinta da Event, Project e rettifiche, utilizzabile prima degli incassi. Cardinalità 0..1 operazioni per evento e 1..N eventi per operazione. SQL R03 installato e Draft ibrida R01/R02 verificata nel perimetro UAT. Consolidamento documentale pubblicato e verificato. Publish Retool conserva il proprio gate. Partecipazioni T3 verificate nel perimetro R01. T4 riusa queste relazioni per il caso rappresentativo VF-06. Genealogia avanzata, saldi e rettifiche hanno mandati propri.
- M06 precede le aggregazioni e i flussi che ne usano la classificazione. T1 qualifica le rettifiche nel proprio perimetro. T2 qualifica P1-04 per i flussi economici provati. Preservare le garanzie in M07.
- M13/P1-05 usa le semantiche economiche, le obbligazioni e le rettifiche pertinenti. Il collaudo BI segue le proiezioni affidabili e precede la release per le istanze. M14/P2 copre rilascio, compatibilità, separazione dei binding, replica e backup/ripristino. M15 integra le verifiche rappresentative usando le prove riutilizzabili.
- Accorpare collaudi solo se il mandato copre requisiti e prove di entrambe le uscite. Segmentare per rischio, dipendenze o limiti di contesto. Il passaggio operativo ad ASPRI richiede **Core al 100% secondo baseline**, capacità universali obbligatorie verificate, impedimenti bloccanti chiusi, release/replica C1/C2 qualificata e gate BI superato. Ogni installazione richiede un mandato proprio.

### Gate BI prima delle istanze

La scelta, l'integrazione e il collaudo reale di una piattaforma BI sono obbligatori prima delle istanze operative. Il gate si raccorda a M13 e M14, con una Dashboard Base dimostrativa su proiezioni qualificate. I risultati CF-07/VF-07 si verificano secondo il contratto funzionale. La BI aggiunge zero punti alla baseline e le dashboard grafiche avanzate o verticali sono rinviabili.

**Criteri candidati per il collaudo.**

1. Connessione a Supabase/PostgreSQL con binding dedicati e minimo privilegio in lettura. Verificare isolamento e protezione delle credenziali.
2. Verificare assenza di costi ricorrenti obbligatori per l'uso previsto e funzionamento online senza dipendenza da un PC locale a regime.
3. Usare il percorso reale iPhone/browser con report salvati e filtri per progetto, entità, periodo e correlazioni pertinenti.
4. Verificare prima nota dimostrativa e KPI di costi, incassi, saldi e tempi contro risultati attesi su casi noti.
5. Misurare la freschezza effettiva dopo una variazione controllata. Qualificare una soglia nell'ordine dei minuti.
6. Provare l'accesso da LOGOS. Scegliere la modalità di integrazione nel mandato.
7. Verificare replicabilità di report e configurazione e separazione effettiva di endpoint e credenziali tra installazioni, in raccordo con M14.
8. Motivare la scelta del prodotto e documentare limiti e manutenzione.

Looker Studio è il candidato preferenziale. In P4 è riportata la connettività PostgreSQL via Session Pooler, distinta dalla risorsa REST Retool. La freschezza su dati variabili è ancora da dimostrare. Preset/Apache Superset è l'alternativa storica, da valutare se i requisiti restano scoperti. Il checkpoint R02 qualifica la provenienza conversazionale di queste prove storiche.

### Residui e criteri anti-loop approvati

| Trattamento candidato | Residui |
|---|---|
| Necessari | Residuo autonomo G11, G13 per il residuo avanzato, conservazione di P1-03 e P1-04 nel perimetro M10, P1-05, P2, G24 per la qualificazione BI e requisiti obbligatori del contratto |
| Condizionati all'impatto sul Core | P1-01 residuo, G08A, G17/G35/G38, UX-A/B/C/D, N22/G25, lint/R2, G32/G34 |
| Rinviabili se estranei ai criteri di uscita | G10A, G28, G23, G05/G06, dashboard avanzate o verticali e refactor migliorativi. G29/G39 si riesaminano su nuovo impatto pertinente. |

Classificare ogni anomalia come bloccante per sicurezza, integrità o requisito obbligatorio, funzionale pertinente, residuo accettabile motivato o miglioramento futuro. Preservare le osservazioni sulla visibilità dei campi in «Modifica associazioni», la priorità dei Dati evento, leggibilità, sovrapposizioni e linting storico. I singoli stati dei gap restano nel [Gap Register](00_PROJECT_Gap_Register.md).

| Rif. della Regia | Criterio approvato per LOGOS |
|---|---|
| AL-01 | Riutilizzare prove complete valide a condizioni immutate e verificare il delta con le regressioni pertinenti. |
| AL-02 | Formulare una domanda discriminante per ogni diagnosi, con nuova evidenza attesa e criterio di arresto. |
| AL-03 | Rivalutare dopo al massimo due tentativi motivati o indicativamente 30–45 minuti senza nuova evidenza discriminante. Le soglie attivano il riesame, con i gate ancora vincolanti. |
| AL-04 | Fermare la sola azione estranea o incompatibile e conservare la prova. |
| AL-05 | Valutare l'UX che impedisce l'uso corretto e programmare separatamente il perfezionamento estetico. |
| AL-06 | Motivare e qualificare il cambio di percorso. Fallback, retry, cleanup e rollback richiedono autorizzazione pertinente. |
| AL-07 | Riutilizzare le autorizzazioni organizzative ancora valide e rinnovare quelle tecniche consumate quando necessario. |
| AL-08 | Riesaminare residuo, prove, dipendenze e stima quando si supera il budget del nodo. |
| AL-09 | Assegnare PASS soltanto quando i risultati obbligatori sono verificati. |

Il checkpoint strategico R02 conserva la proposta originaria, SHA-256 `0334a2a76a190eade1499467be8fd80c1a0b77e7dd587b04f38a808c90826511`. [Checkpoint R02](../05_WORKSPACE/CHECKPOINT_LOGOS_ROAD_TO_CORE_V1_0_REGIA_R02_20261129.md)

La Regia ha approvato **AL-01…AL-09** il 29 novembre e **AL-10** il 1° dicembre 2026 per LOGOS, nel rispetto di protocolli, protezioni, Source Guard e autorizzazioni.

**AL-10 — Qualificazione anticipata delle dipendenze reali.** Verificare disponibilità e idoneità di servizi, risorse e capacità esecutive prima delle attività dipendenti. Per nuove strutture SQL utilizzate tramite Data API:

1. Qualificare la dipendenza REST esistente.
2. Preparare e installare SQL con l'autorizzazione pertinente.
3. Verificare subito l'esposizione dei nuovi oggetti con un gate dedicato.
4. Implementare le funzionalità applicative dipendenti.
5. Eseguire il collaudo funzionale integrato.

AL-10 distingue la qualificazione delle superfici esistenti dalla verifica dei nuovi oggetti dopo la migrazione. Nel caso T2 la Data API non esponeva le nuove superfici durante la prova del 1° dicembre. Il ramo abilitato dal trasporto PostgreSQL dedicato ha poi superato il perimetro UAT. L’anomalia è circoscritta a oggetti e istanti osservati. [Riscontro storico Data API](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#impedimento-storico-della-data-api)

<a id="raccordo-corrente--m04-pubblicato-m05t1-concluso-e-m05t2-verificato-nel-perimetro-uat"></a>

<a id="raccordo-corrente--m04-pubblicato-m05t1-concluso-e-m05t2-completato"></a>

<a id="raccordo-corrente--m04-pubblicato-e-copertura-m05t1t4"></a>

<a id="raccordo-corrente--m05-accettata"></a>

<a id="raccordo-corrente--m06-accettata"></a>

<a id="raccordo-corrente--m10-parziale"></a>

## Raccordo corrente — M10 qualificata

**Core 69%**, baseline v1.0 invariata. M04 PASS per CF-02/VF-02 e pubblicazione Q4 verificata. La matrice sottostante mantiene 15 milestone, 100 punti, 10 PASS e 5 non-PASS. [commit M04-Q4](https://github.com/moody58/LOGOS/commit/3a52a33782e8bedad09ae81530f7680ba1806b22)

P1-02 ha approvato D-M05-01…06. **M05/T1** ha attuato D-M05-01 nelle gerarchie monogenitore Project/Entity, con PASS funzionale nel perimetro concordato. Il consolidamento documentale R02 della tranche T1 è pubblicato su main. La Regia riferisce verifica documentale assistita PASS su 9/9 file. G11 rimane INTEGRATO PARZIALE. [Commit M05/T1 R02](https://github.com/moody58/LOGOS/commit/ab1ffdf2e341d59023d00e95dac21e6354bb64f3) [Contratto minimo P1-02](https://chatgpt.com/library?file_id=libfile_a677c7f29fd8819189daa54ce6b28954&account_id=personal) · [Checkpoint M05/T1](https://chatgpt.com/library?file_id=libfile_fa071b6c4364819186fe70fba1d73e28&account_id=personal)

M05/T2 è completato nel perimetro D-M05-02/05/06: PASS funzionale UAT sulla Draft ibrida, PASS documentale assistito 12/12 e pubblicazione verificata. La pulizia Workspace è conclusa, con rimozione del checkpoint REST in un commit separato. [Stato e commit T2](00_PROJECT_State.md#m05t2--pass-funzionale-e-consolidamento-pubblicato)

M05/T3 è completata con PASS integrato R01 in Draft, layout condiviso accettato e consolidamento documentale verificato 11/11 e pubblicato. Il perfezionamento grafico segue AL-05. Publish richiede una decisione distinta. [Stato e limiti T3](00_PROJECT_State.md#m05t3--esito-al-15-dicembre-2026)

T4 copre la rappresentazione delle due posizioni, il recupero e il conteggio per coppia, inclusa la rettifica con storico. I casi incompleti o ambigui sono stati esclusi dal conteggio in simulazione SQL in sola lettura. Non si presume alcun rifiuto in scrittura. La [prova integrativa D-M05-05](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#riscontri-d-m05-05) completa VF-04. Il cambio di partecipante da A a B nello stesso ruolo sull’Operation conserva l’attribuzione del versamento ad A. P1-02 è soddisfatta nel perimetro CF-03.

R-A2-01 e GET→write non atomica restano limiti accettati. A2-C, G35, R2 Dirty, N22, UX-A/B/C/D, lint e residui P1-01 restano nei propri perimetri. Le fotografie Q2 e precedenti conservano valori e limiti della propria data.

## Snapshot editoriale Q2 — 20 novembre 2026

Rettifica editoriale STEP 4 del 20 novembre 2026, PREPARE della medesima versione non pubblicata: aggiornati i soli raccordi Q2 e i confini degli snapshot storici. Nessuna modifica applicativa, copia o pubblicazione attestata.

### Snapshot Q2 — M04 dopo Q2

| Tranche | Risultato e residuo |
| --- | --- |
| N16–N21 | Capacità e limiti storici conservati: Editor Base/Stato, creazione canonica, matching e guardie ordinarie ACTIVE. |
| Q2 / UX-06 | Conferma INACTIVE inline implementata e collaudata nel perimetro: due decisioni indipendenti, snapshot correlato, unico coordinatore, UX-R1 e modale legacy rimossa. |
| Prove | Safari UX-R1 4/4 PASS dichiarati dall’utente; un INSERT e un UPDATE sullo stesso UUID con letture indipendenti e feedback/reset; rimozione persistita dopo reload. L08 resta non verificato LIVE. |
| Consolidamento | PREPARE delle madri; review, copia autorizzata, verifica documentale assistita e pubblicazione manuale non attestati dalla candidata. Nessuna riapertura ordinaria. |
| M04 | PARZIALE; UX-06 non è più una funzione da implementare nel perimetro Q2. Restano G11/P1-01, omonimie concorrenti non atomiche e funzioni avanzate, senza assorbire G35/R2/N22. Core v1.0 35% invariato. |

Nessun nuovo peso, priorità o nodo. Fonti e copertura in [Retool Runtime Real](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#fotografia-finale-q2--draft-inline-senza-modale). Le fotografie seguenti restano storiche.


## Snapshot storico — M04 dopo N20 (12 novembre 2026)

| Tranche | Esito e perimetro |
| --- | --- |
| N16 | Editor Base Nome/Tipologia e UUID, A4 pubblicato |
| N18 | Quattro percorsi di creazione Project/Entity con ACTIVE esplicito |
| N19 | R1 risolto nel perimetro Project/Entity e consolidamento pubblicato a `e8bfd8f06a0072681bf29f7ce9c68f649b33fe16` |
| N20 | Stato editabile con scelta esplicita nella Draft, PASS funzionale e nessun Publish. NULL preservato se lo Stato non cambia. Copertura LIVE/simulata e Safari utente nella fotografia Retool Runtime Real |
| M04 | PARZIALE. Al 12 novembre, policy di matching e filtri INACTIVE/NULL precedevano l’attuazione N21. Restavano UX-06, omonimie concorrenti non atomiche e residui G11/P1-01. G35 e R2 restano distinti. Core 35% → 35% |

Lo snapshot del 12 novembre recepisce il consolidamento N20/DOC-01. Lo SHA pubblicato si verifica su GitHub. Nessun nuovo peso, priorità o nodo funzionale.

## Snapshot N18 — raccordo storico M04 al 9 novembre 2026

**Nodo documentato:** `CP-LOGOS-M04-ANAG-CREATE-ACTIVE-20261104-18`. N16 Editor Base è **PASS** con A4 **pubblicato** al commit `dab06fa7df871b482bad691e530c62f5fd8b0260`. N17 ha definito il **contratto funzionale** per ACTIVE/INACTIVE/NULL e UX-06 senza implementarlo; N18 ha conseguito **PASS funzionale** nella Draft per il default `ACTIVE` dei nuovi Project/Entity nei quattro percorsi qualificati.

| Risultato M04 / CF-02 / VF-02 | Stato e confine |
| --- | --- |
| N18 creazione canonica | `create_anagrafica` unica in `page1`; Nome e Tipologia obbligatori, `ACTIVE` esplicito per inline Project/Entity e Command Intent Project/Entity, riuso due POST, guardie preflight e post-INSERT verificate nel perimetro |
| Prove | Cinque INSERT autorizzate e verificate; T1B ha superato il precedente fallimento di selezione automatica Project; Entity inline e Command Intent PASS; eventi 268 → 268, nessun auto-save evento |
| Runtime e distribuzione | Retool Classic Logos **Draft**, nessun Publish; N18 non ha introdotto nuova DDL o correzione al DB; linting 13 → 11 con 11 segnalazioni qualificate |
| Residui / dipendenze | **R1** avviso incoerente nella fotografia N18, poi risolto da N19; **R2** copia Chrome locale Dirty `projects_list` non salvata; feedback T2/T3 non osservati interamente; concorrenza omonimie non atomica accettata; Editor Stato/UX-06/NULL e filtri ACTIVE ancora da implementare nei futuri nodi confermati |
| Misurazione | **M04 PARZIALE**, peso 7% non conteggiato; **Core Global Completion v1.0 35% → 35%**, nessuna nuova milestone PASS |

In questa fotografia, il sotto-lotto **N18/DOC-01** preparava soltanto il consolidamento delle madri: la pubblicazione non era ancora attestata prima di review, consenso, copia e nuovo SHA verificato. Le capacità N18 sono prova limitata ai quattro percorsi, non un'attestazione di governance dei record storici, filtri `INACTIVE`/`NULL`, protezione atomica o rilascio del Core. Le priorità, le dipendenze P0/P1/P2 e i pesi della baseline v1.0 restano invariati. Fonte tecnica: Architecture e Retool Runtime Real; checkpoint N18 del 5–6 novembre 2026 e N17 decisionale.

## Snapshot storico N16 — preparazione A4 del 2 novembre 2026

Nodo: `CP-LOGOS-DEV-EDITOR-BASE-20261028-16`. Lo sviluppo e il collaudo
dell'Editor Base si sono conclusi tecnicamente nel perimetro approvato:
**A1 PASS LIVE**, **A2 PASS circoscritto** con limite di concorrenza accettato,
**A3 PASS 8/8** desktop/iPhone Safari. **Alla data della fotografia**
A4 preparava il consolidamento, prima della copia e della pubblicazione.
**Successivamente N16/A4 è stato pubblicato** il 2 novembre 2026 al
commit `dab06fa7df871b482bad691e530c62f5fd8b0260`; non va riaperto per N18.

| Risultato M04/CF-02/VF-02 | Evidenza e confine |
| --- | --- |
| Nome/Tipologia Project ed Entity | Persistenza Nome PASS LIVE storico R03; Tipologia `NULL → generic` PASS LIVE A1 su entrambi, UUID/Nome/Stato preservati |
| Editor/consultazione | Vista Anagrafiche, ricerca, selezione, dettaglio, apertura, Annulla e salvataggio; A3 8/8 test manuali PASS su desktop e Safari iPhone |
| Protezioni | No-op, input nome, snapshot e PATCH condizionale, omonimie rilevate prima del Save: prove statiche/MOCK A2; LIVE non inferito dai MOCK |
| Residuo critico accettato | Omonimie concorrenti normalizzate tra UUID distinti non prevenute atomicamente; A2-C non autorizzata; nessuna garanzia DB inventata |
| Restante per M04 | Gestione dello Stato ancora read-only nell'Editor Base; UX-06, default nuove Entity, semantica `NULL`, copertura duplicati/concorrenza e residui di qualità dati/valori base non qualificati come completi |
| Misura globale | M04 **PARZIALE** (7 punti non conteggiati). Baseline v1.0 **35% → 35%**, variazione **0 pp**; nessun nuovo PASS di milestone |

I miglioramenti «Altre opzioni» del Command Intent, creazione diretta da
Anagrafiche, gerarchie, metadata, merge, alias, guided mode completa, dashboard
e verticalizzazioni restano fuori dal mandato N16/A4 e non sono attivati.
Fonti: checkpoint conclusivi R03, A1, A2, A3 e decisione N16/A2
riportata dall'utente; provenienza GitHub `moody58/LOGOS`, `main`,
`ab67cf84fbb1b8e6d0eb2fa8ed21801a3250ced1`.

## Snapshot precedente — tranche referenziale P1-01, nodo 14

`CP-LOGOS-CORE-REF-INTEGRITY-20261028-14`: PASS tecnico trasferito dal
checkpoint conversazionale del 28 ottobre 2026. La prosecuzione allora in corso
preparava il consolidamento documentale, senza autorizzare copia/Apply,
modifiche applicative o nuovi nodi.

| Riferimento | Delta e residuo |
| --- | --- |
| P1-01 | Completata tecnicamente la tranche minima events.project_id/entity_id → projects/entities: due FK validate, RESTRICT, campi nullable. Non è chiuso tutto il requisito di integrità e valori base |
| CF-02 / VF-02 | Verifica referenziale riconosciuta; gestione anagrafica completa non attestata |
| M04 | Resta PARZIALE: Editor Base G11 e protezione/gestione duplicati non completati |
| M03 / altre milestone | Nessun nuovo PASS o doppio conteggio; matching e integrità referenziale restano capacità distinte |
| Sequenza | Nessuna nuova priorità o attivazione implicita. Restano le dipendenze funzionali P1/P2 e i gate fonte Retool pertinenti |

Baseline LOGOS Core Global Completion v1.0 e pesi invariati; il PASS di
questa tranche non produce incremento percentuale. Il valore corrente e
il confronto 35% → 35% sono nello State; la matrice sotto conserva criteri,
pesi e residui. Le prove T1–T7 e il collaudo utente T8 circoscritto sono
trasferiti, non ripetuti. Dettagli e limiti nei due documenti database.

Snapshot documentale: `moody58/LOGOS`, `main`,
`dfd05371a9ee1951a417522cf75de8b5c878463c`; preimage locale completa v28.
La proposta v29 non certifica la propria applicazione o pubblicazione.
Le sezioni esplicitamente storiche conservano le condizioni dei nodi
precedenti. Alla stesura di questo raccordo il lavoro corrente era il
consolidamento N16/A4, poi pubblicato il 2 novembre 2026. Per il consolidamento
N20/DOC-01 vedere «Snapshot storico — M04 dopo N20 (12 novembre 2026)» e
«NODO ATTIVO / PROSSIMO NODO OPERATIVO».

## Baseline globale del Core universale — v1.0 (nodo 13)

**Nodo di origine:** `CP-LOGOS-CORE-GLOBAL-BASELINE-20261028-13`.
**Snapshot documentale di provenienza:** `moody58/LOGOS`, `main`, commit `4ce064aad531c2999259cc6a8892d5cfda6d3597`.
**Fonte madre di perimetro e calcolo:** `00_PROJECT_Functional_Contract.md` v1.1, sezioni 5–11.
**Confine:** completamento e qualifica del Core universale, incluse release e replica C1/C2; escluse le implementazioni verticali ASPRI/ADEXIMA, le dashboard avanzate e le integrazioni future Siri/API.

La presente baseline definisce 15 milestone verificabili per 100 punti percentuali. Il criterio è binario: una milestone conta il proprio peso soltanto quando il relativo risultato e tutte le condizioni di PASS sono sostenuti da prove sufficienti. Stati PARZIALE, MANCANTE e NON DETERMINABILE non producono credito percentuale. Il valore iniziale approvato per il consolidamento è 35/100, fondato su sei PASS circoscritti e prove storiche riutilizzabili. Nella preparazione documentale originaria del nodo 13, l'ufficializzazione della misura era condizionata alla verifica delle postimage applicate e alla pubblicazione manuale di Roadmap e State; prima di quel gate era indicata come DA BASELINARE. Questo richiamo conserva il criterio e il limite storico, senza attestare qui quel trasferimento. Per N16/A4 il valore di riferimento del mandato è Core 35%, invariato.

### Matrice v1.0: risultati, pesi e prove

| ID | Risultato/criterio PASS specifico | CF/VF pertinenti | Peso | Stato corrente | Evidenza e limite | Dipendenze/residuo |
|---|---|---|---:|---|---|---|
| M01 | Input originale conservato, parsing e normalizzazione base coerenti; dati supportati correttamente trasferiti al salvataggio negli scenari base provati | CF-01; VF-01 limitata | 8% | PASS storico | Input System v20, Retool Runtime v22, prove pregresse di parsing/normalizzazione/save flow; non attestano interpretazione universale né nuove scritture dopo ultimo hardening | Capacità semantiche più ampie in M06; nessun intent engine globale implicito |
| M02 | Comandi di primo livello distinti da eventi ordinari; comandi puri non persistiti come eventi, edit flow protetto da comandi riconosciuti | CF-01 | 4% | PASS storico | Input System v20, Retool Architecture v24, prove Command Intent e Input Context Consistency; solo primo livello controllato | Nuovi comandi solo quando richiesti da capacità approvate |
| M03 | Matching Project/Entity, single-match e disambiguazione controllata funzionano nei casi di test; nessuna selezione ambigua salvata senza decisione | CF-02; VF-02 limitata | 7% | PASS storico | Match Engine v12 e G22 come prove storiche. [Contratto Match Engine N21](../01_RUNTIME_LOGOS/02_LOGOS_Match_Engine.md) e collaudi B1/UX precisano la disambiguazione; le protezioni FK e i limiti di concorrenza rientrano in M04 | Integrità e CRUD in M04 |
| M04 | Progetti/entità gestibili con identificativi stabili, name/type/status pertinenti, associazioni ammesse e protezione da riferimenti errati/duplicati incontrollati | CF-02; VF-02 | 7% | PASS qualificato, pubblicato in Q4 | Q4 accetta CF-02/VF-02 sulla base di N14/Q1, Editor N16/N20, creazione N18, parità N19, disambiguazione/filtri N21 e consenso INACTIVE Q2; prove pregresse riusate senza nuovi test LIVE. Decisione Q3 trasferita dalla Regia, originale autonomo non acquisito direttamente | R-A2-01 e GET→write non atomici accettati; A2-C non autorizzata. Alla chiusura M04, G11 avanzato/M05, M10, G35, R2 Dirty, N22 e residui P1-01 distinti e non chiusi |
| M05 | Gerarchie e correlazioni con semantica e cardinalità esplicite, con contenitori/figli, ruoli e legami occasionali recuperabili senza confusione e genealogia con due genitori rappresentabile | CF-03; VF-03, VF-04, VF-06 | 10% | PASS tecnico-funzionale | T1 gerarchie, T2 identità e legami, T3 partecipazioni, T4 conteggio per coppia. D05 integrativa su Event NEW e review indipendente PASS il 20 dicembre 2026. | G11 parziale. Saldi, rettifiche definitive e workflow di settore restano distinti. |
| M06 | Eventi economicamente e temporalmente classificati, importi/unità/date/durate sufficienti e interrogabili; spesa e incasso distinguibili in aggregazione | CF-04; VF-01, VF-07 limitate | 8% | PASS tecnico-funzionale | R07 LIVE con rilettura, anteprime R08 e SELECT sintetiche per progetto. Una misura per Event, direzione dal tipo e data civile. | Guardia R05 circoscritta. Restano M10, M07, M12 e M13 nei rispettivi ambiti. |
| M07 | Prezzo concordato, più versamenti, saldo residuo, stati delle obbligazioni e scadenze future rappresentabili e collegati agli oggetti giusti | CF-04; VF-05; scenari CF §7–8 | 9% | MANCANTE come funzione qualificata | Requisiti definiti nel contratto funzionale, non un modello persistente verificato | Relazioni M05, struttura obbligazioni/tempi, casi ASPRI |
| M08 | Guardie verificabili per INSERT NEW, update NEW, stati terminali e protezione delle transizioni previste dal ledger | CF-05; VF-08 limitata | 8% | PASS storico | Nodo 07: 17 prove SQL transazionali con ROLLBACK e migrazione guardie; DELETE NEW consentito ai ruoli idonei, TRUNCATE non provato | Rettifiche definitive e idempotenza separatamente in M10 |
| M09 | RLS/ACL ed EXECUTE nel perimetro Core controllato secondo il modello di fiducia approvato, senza attribuire a RLS un isolamento non posseduto | CF-05 e CF-08, sottoinsieme sicurezza | 5% | PASS tecnico storico | Nodo 08 PASS: RLS/ACL su quattro tabelle e RPC nel perimetro attestato; service_role BYPASSRLS, Security Advisor non ripetuto dopo ultimo delta | Isolamento dei binding per istanza e release in M14 |
| M10 | Rettifiche definitive riconducibili agli originali, retry idempotenti ove necessari e garanzie transazionali sui flussi composti effettivamente richiesti | CF-05, VF-08 | 9% | PASS qualificato | T1 R04–R10, T2 R04–R12. Ricevute, riscontro di stato, contesa del lock e prove personali 2/2 | Preservare identità e confini transazionali. Nessuna garanzia di deduplica fra decisioni distinte |
| M11 | Home e consultazione dell'elenco NEW con navigazione e selettori di base operativi | CF-06, sottoinsieme consultazione | 3% | PASS storico | Smoke test manuale READ-ONLY dopo ultimo hardening: Home, NEW, projects/entities; non certifica WRITTEN o revisione strutturata | M12 per dettaglio persistito, M13 per proiezioni |
| M12 | Revisione NEW capace di mostrare dati strutturati effettivamente persistibili, lacune e associazioni, con controllo umano coerente | CF-06 | 3% | PARZIALE | UI di conferma presente; corrispondenza completa preview/persistenza ancora da qualificare | Contratti dati M04/M06 e revisione NEW |
| M13 | Proiezioni e aggregazioni corrette degli eventi validi per progetto, entità e periodo, con trattamento coerente dei movimenti e delle rettifiche | CF-07; VF-05, VF-07 | 8% | MANCANTE come funzione qualificata | Contratto analitico e query/report affidabili non attestati | P1-05, M06/M07/M10, definizione inclusione dei ledger state |
| M14 | Release versionata e replicabile del Core comune, binding validati fail-closed, compatibilità aggiornamenti e ripristino comprovato fra installazioni indipendenti | CF-08; VF-09 | 7% | MANCANTE come funzione qualificata | Modello A C1/C2 approvato; P5 PASS solo su app semplice; app Core originale Draft | P0-01 per fonte applicativa, P2, release, backup/restore, verifica isolamento |
| M15 | Scenari end-to-end rappresentativi VF-01–VF-08 superati con dati e correlazioni reali o di prova qualificati, senza confondere Core e workflow verticali | CF-01–CF-07; VF-01–VF-08 integrati | 4% | NON DETERMINABILE COME PASS | Test isolati esistenti non certificano scenari integrati; nessun nuovo test scrivente nel nodo 13 | M04–M13, campioni operativi rappresentativi e criteri finali |
| **Totale** | **15 milestone** | **CF-01–CF-08, VF-01–VF-09 complessivamente coperti** | **100%** | **10 PASS, 5 non-PASS** | **69 punti PASS** | **31 punti residui** |

### Requisiti dati e vincoli di accettazione

La verifica del dato segue il Contratto Funzionale §6: presenza del campo, dato realmente scritto, significato, cardinalità, vincoli, possibilità di lettura e aggregazione. La lista seguente è un insieme di **requisiti informativi**, non una proposta di nuove colonne SQL e non attesta l'esistenza di tutti i campi citati.

| Milestone | Informazioni e vincoli necessari per il PASS |
|---|---|
| M01 | `raw_input`, valore interpretato, `amount`, `unit`, `event_date` e payload di scrittura coerenti per i casi supportati; input originale preservato. |
| M02 | Distinzione evento/comando e assenza di evento generato da comando puro; creazioni strutturali soltanto dopo conferma. |
| M03 | `projects.id`, `entities.id`, selezione coerente di `project_id`/`entity_id` e blocco delle ambiguità non risolte; nullable dove previsto. |
| M04 | Identificativi persistenti; `name`, `type`, `status` pertinenti; regole sui duplicati, sui riferimenti inesistenti e su aggiornamenti/eliminazioni. |
| M05 | Gerarchia stabile separata da correlazioni occasionali; `parent_project_id`/`parent_entity_id` non sufficienti per genealogia a due genitori; T4 qualifica due posizioni su ruoli Project–Entity distinti nella lettura temporale, senza imporre due partecipazioni a ogni Project. Un Event ha 0..1 Operation, ciascuna Operation ha 1..N Event. Nel caso D05 il cambio di partecipante sull’Operation conserva le attribuzioni Event. |
| M06 | `events.type`, `amount`, `unit`, `event_date` e durata normalizzata, con distinzione spesa/incasso coerente e dato strutturato effettivamente persistito. |
| M07 | Identità dell'obbligazione/prenotazione, soggetti associati, prezzo, versamenti, saldo, stato, date future/effettive e collegamenti non ambigui. |
| M08 | `events.status` e transizioni ammesse; guardie al confine DB sui terminali; comportamento di DELETE NEW e TRUNCATE descritto nei limiti realmente provati. |
| M09 | RLS, ACL, privilegi su tabelle e RPC, ruolo effettivo delle risorse; limiti di `service_role` e BYPASSRLS espliciti. |
| M10 | Tracciamento originale/rettifica, operazioni ripetute senza duplicazioni incompatibili e confini transazionali dei flussi composti interessati. |
| M11 | Recuperabilità verificata dell'elenco NEW e dei progetti/entità con navigazione e ricerca base; nessuna vista terminale implicita. |
| M12 | Dati di preview e conferma riconciliabili con dati salvabili, stati, importi, associazioni e informazioni mancanti. |
| M13 | Query/aggregazioni su eventi ammessi dal ledger, per progetto, entità e periodo; gestione di spese, incassi, durate e rettifiche. |
| M14 | Identità d'istanza, binding fisso fail-closed, credenziali/risorse separate, compatibilità schema, migrazioni, backup e ripristino verificabili. |
| M15 | Dataset di test rappresentativi con risultati attesi VF-01–VF-08: output integrati, isolamento Core/verticale e tracciabilità dei risultati. |

Campo esistente ma mai valorizzato, testo libero non strutturato e soluzione soltanto documentata non soddisfano da soli il requisito. Ogni estensione schema richiede nodo, contratto e autorizzazione dedicati. I controlli su ASPRI e ADEXIMA sono scenari per il Core, non richiesta di attivare le due istanze.

### Verifica anti-doppio conteggio

- M01 copre l'acquisizione/normalizzazione base; M06 la semantica strutturata di economia e tempo. La stessa prova di parser non prova M06.
- M02 riguarda il confine comandi/eventi, distinto da interpretazione di M01 e management di M04.
- M03 riguarda match/disambiguazione, mentre M04 richiede anagrafiche e integrità dei riferimenti.
- M05 riguarda gerarchie e correlazioni; M07 applica tali legami a obbligazioni e scadenze.
- M08 riguarda guardie/transizioni del lifecycle; M09 riguarda permessi/RLS/ACL; M10 rettifiche, idempotenza e transazioni.
- M11 copre la sola consultazione base NEW; M12 la revisione strutturata NEW.
- M13 copre proiezioni affidabili, non UI grafica completa; M14 soltanto release/replica/binding; M15 accettazione end-to-end dei casi rappresentativi, non il re-test isolato delle altre milestone.

### Misurazione iniziale storica — nodo 13

Ricostruzione storica al nodo 13. Formula ufficiale rinviata a `00_PROJECT_Functional_Contract.md` §11.2: somma pesi PASS/somma pesi baseline × 100. Pesi PASS M01 8 + M02 4 + M03 7 + M08 8 + M09 5 + M11 3 = **35/100 = 35%**. I restanti 65 punti non sono sinonimo di 65% di sviluppo da zero: comprendono funzioni già parzialmente costruite, prive del PASS complessivo.

Dipendenze preservate: P0-01 fonte e snapshot autorevole dell'app prima di modifiche Retool; P1-01 integrità riferimenti e valori base; P1-02 correlazioni; P1-03 rettifiche; P1-04 idempotenza/concorrenza/atomicità; P1-05 proiezione affidabile; P2 release/replica/compatibilità. Editor Base G11 è stato successivamente realizzato e collaudato nel perimetro N16, ma il macro-gap e M04 restano parziali. La tranche minima referenziale P1-01 è stata completata tecnicamente nel nodo 14; restano il consolidamento documentale e i residui distinti. Nessun ulteriore nodo è attivato da questo raccordo.

**Limiti:** Retool e Supabase non verificati LIVE nel nodo 13; prove storiche conservate nei rispettivi checkpoint/documenti; nessuna nuova scrittura di test, nuova istanza o release. I PASS non attestano readiness produttiva e non devono essere allargati per inferenza. Nuova baseline/pesi richiedono nuova decisione esplicita e tracciata; i checkpoint futuri applicano il report del Contratto §11.4.

### Efficacia e provenienza della baseline

La struttura di 15 milestone con pesi invariati è stata **approvata dalla Regia** nella prosecuzione del nodo 13 il 28 ottobre 2026. Alla preparazione originaria del nodo 13, la revisione si fondava sulle preimage locali allegate, allora verificate identiche ai blob GitHub dello snapshot indicato; la stesura della postimage non attestava copia, verifica o pubblicazione. L'ufficializzazione del 35% era subordinata al gate di consolidamento e pubblicazione manuale; prima di quel gate lo State riportava `DA BASELINARE`. È una condizione storica: il raccordo N20/DOC-01 conserva Core 35%.

La prova storica delle milestone M01/M02/M03 risiede in Input System v20, Match Engine v12, Retool Architecture v24 e Retool Runtime v22; M08 nei checkpoint 07 e Lifecycle v14; M09 nel checkpoint 08, Database Schema v12 e Supabase Runtime v7; M11 nel collaudo READ-ONLY riferito dall'utente e nel Retool Runtime v22. Tutti restano riferiti ai propri istanti e limiti; nessun test Retool/Supabase è stato ripetuto nel nodo 13. I report successivi applicano il Contratto §11.4 senza contare un PASS di sessione come PASS automatico di milestone.


## Snapshot precedente — raccordo del contratto funzionale (nodo 12)

Nodo CP-LOGOS-DOC-FUNCTIONAL-CONTRACT-20261028-12; solo documentazione.
Fonte dei requisiti stabili: 00_FONDAMENTA_PROGETTO/00_PROJECT_Functional_Contract.md
v1.0 pubblicata su main afc0c26a92aaf2a1256c55605eb2f9b776e5da41.
La sua valutazione funzionale e creazione sono concluse, non si ripetono.
Il nodo 10 e' pubblicato a ef377a38f77c995af29e16be06741b9eb3cd0073;
il blocco post-hardening seguente conserva le dipendenze, senza riattivare quel nodo.

### Requisiti, accettazione e dipendenze

Il raccordo seguente non e' una baseline di milestone pesate e non assegna
nuove percentuali o attestazioni d'implementazione. CF e VF sono gli ID gia'
definiti dal contratto; P0/P1/P2 e gap mantengono natura e limiti precedenti.

| Requisito del contratto | Verifiche pertinenti | Lavoro residuo / dipendenze da qualificare nei mandati competenti |
|---|---|---|
| CF-01 Acquisizione e interpretazione | VF-01 | Riusare prove input valide; qualificare capacita' e dati richiesti dal caso d'uso; P0-01 prima di modifiche Retool |
| CF-02 Progetti ed entita' | VF-02 | Editor Base N16 collaudato e A4 pubblicato il 2 novembre 2026. N18 creazione canonica e N20 Editor Stato verificati nei rispettivi perimetri. N21 applica la policy ACTIVE alle nuove FK, conserva quelle storiche invariate e mostra alternative, Stati e omonimi nella Draft. G11 e M04 restano parziali. Q2 attua UX-06 nel perimetro verificato; duplicati e P1-01 restano residui distinti. |
| CF-03 Gerarchie e correlazioni | VF-03, VF-04, VF-06 | Al nodo 12, modello minimo, cardinalita' e ruoli da qualificare; P1-02 e contratto dati nodo 03 candidato; parent non equivale a genealogia. Dopo il nodo 12, P1-02 approvata sul piano logico e prove T1–T4 registrate nella matrice v1.0. Con D05 integrativa, PASS complessivo per CF-03 e VF-03/04/06. |
| CF-04 Eventi, economia, tempi e scadenze | VF-01, VF-05, VF-07 | M06 PASS per economia e tempo con VF-01 e VF-07 limitate. Restano obbligazioni e scadenze M07 e proiezioni M13. Restano le dipendenze P1-01/P1-02/P1-05 e G13 avanzato. G08A non attivato. |
| CF-05 Lifecycle, affidabilita' e rettifiche | VF-08 | Conservare PASS 07/08 nei loro limiti; P1-01/P1-03/P1-04 restano distinti; nessuna garanzia universale dedotta dall'hardening |
| CF-06 Consultazione e gestione | VF-02 e criteri di CF-06 | Verificare recuperabilita' e dati strutturati dei NEW; revisione/conferma semplificata solo dopo prove sufficienti |
| CF-07 Proiezione e analisi minima | VF-05, VF-07, VF-08 | P1-05 e semantica ledger/rettifiche prima dei report dipendenti; contratto analitico e correttezza dati precedono dashboard |
| CF-08 Distribuzione e continuita' | VF-09 | P2, C1/C2, compatibilita', backup/ripristino; release e replica dopo completamento necessario del Core; nessuna istanza attivata |

ASPRI e ADEXIMA restano scenari di accettazione del Core e future installazioni,
non mandati verticali. CF-01–CF-08 non si trasformano automaticamente in otto
nodi o otto milestone equivalenti. Le verifiche dati seguono il contratto §6;
campo esistente o requisito documentato non significano funzione completata.

### Milestone e avanzamento

Alla data del nodo 12, LOGOS Core Global Completion era DA BASELINARE. Il successivo riferimento N16/A4 è Core 35%, invariato; il valore corrente resta nello State.
Metodo e criteri nel contratto §§10–11. Prima di un calcolo occorre una baseline
approvata con milestone, criteri, pesi e prove; questo lotto non la definisce.
La futura baseline dovra' collegare ogni milestone ai requisiti CF/VF pertinenti,
alle evidenze valide riutilizzate, al residuo e alle dipendenze sopra indicate,
senza duplicare il metodo di misura o inventare un denominatore.

Ogni futuro checkpoint conclusivo di sviluppo deve rendere ricostruibili
stato globale, percentuale precedente/successiva, milestone verificate,
avanzamento reale e variazione motivata, lavoro residuo e dipendenze, con
baseline/versione, fonti e SHA secondo il contratto §11.4. Senza baseline:
DA BASELINARE / DA BASELINARE e variazione NON CALCOLABILE. Un PASS senza
milestone globale verificata non produce automaticamente un incremento.

Sequenza preservata: predisposizione minima → completamento funzionale Core →
stabilizzazione/release/replica qualificate → installazioni indipendenti.
Il vincolo sulle dashboard non rinvia la qualifica dei dati e del contratto
analitico necessari a CF-07. Nessun requisito del contratto autorizza da solo
modifiche runtime, schema, nuove funzioni o apertura di candidati storici.
Il nodo funzionale successivo resta da confermare; nessuna baseline o
implementazione si avvia implicitamente. Il raccordo proposto non attesta
propria applicazione, Check, verifica o pubblicazione.

## Snapshot precedente — dipendenze post-hardening (nodo 10)

Nodo documentale CP-LOGOS-DOC-GOVERNANCE-ALIGN-20261028-10.
La sequenza funzionale e il backlog sottostanti sono preservati; le dipendenze
seguenti ne condizionano l'esecuzione, senza autorizzare nuove implementazioni.
Snapshot: moody58/LOGOS main c2788ef4adf9c1121e985d0bbfca53c388fda82c.
Fonti: piano del nodo 06 e riconciliazione del nodo 10, decisioni riportate nel
blocco di ripresa, baseline architetturale v1.0 e checkpoint conclusivo 09.

### Sequenza vincolante

Predisposizione strutturale minima → completamento funzionale del Core comune →
stabilizzazione, release e replica qualificate → installazioni ASPRI/ADEXIMA
indipendenti con database e risorse propri. Modello A C1/C2 approvato;
implementazione del contratto d'istanza distinta dalla sua approvazione.
Nessuna release definitiva o istanza verticale è creata da questo allineamento.

| Classe | Requisito e stato | Dipendenza operativa |
|---|---|---|
| P0-01 | Fonte autorevole e snapshot di sviluppo dell'app originale Logos; non dichiarato globalmente concluso | Qualificare identità e contenuto pertinente prima di successive modifiche Retool; non è una release distribuibile |
| P0-02 | Guardie lifecycle: nodo 07 PASS nel perimetro collaudato; nodo 08 PASS tecnico RLS/ACL | Riutilizzare le prove; nessuna riapertura automatica. Scritture dopo l'ultimo hardening non nuovamente collaudate |
| P1-01 | FK minime qualificate e valori M06 controllati al passaggio NEW → WRITTEN. Residui da qualificare per flusso | Prima dei flussi che richiedono integrità referenziale o modificano/eliminano riferimenti; verificare dati esistenti e mantenere associazioni opzionali ove consentite |
| P1-02 | Correlazione universale: candidato del contratto dati nodo 03 | Prima delle funzionalità multi-evento/multi-soggetto; decisione sul contratto e cardinalità necessarie |
| P1-03 | Rettifiche definitive qualificate nel perimetro M10/T1 | Conservare originale, versioni e movimenti collegati. Conservare P1-04 e verificare le proiezioni P1-05 |
| P1-04 | Qualificata con M10/T2 per i comandi interessati del ledger | Conservare le protezioni di T1 e T2. Valutare i nuovi flussi composti nel relativo mandato |
| P1-05 | Proiezione affidabile degli eventi effettivi da qualificare | Prima dei report/KPI dipendenti; richiede semantica del ledger e trattamento delle rettifiche |
| P2 | Binding e compatibilità per installazione, release, replica, aggiornamenti, backup e ripristino | Dopo il completamento necessario del Core e prima della distribuzione definitiva; C1/C2 e compatibilità schema sono requisiti, non prove di implementazione |

P0/P1/P2 sono riferimenti del piano, non nuovi Gap ID. Un P1 si affronta al
momento della funzionalità dipendente, non diventa automaticamente il prossimo nodo.
Il contratto dati nodo 03 è completato come candidato, non integralmente approvato
o implementato. Le garanzie del nodo 07 non chiudono automaticamente tutti i delta.
La prova P5 su app semplice non qualifica la replica del Core completo.

### Stato e prossimo lavoro

Nodo 09 PASS documentale: cinque file tecnici pubblicati allo SHA indicato.
App Logos ancora in Draft; ultimo collaudo post-hardening READ-ONLY. Nessuna
readiness produttiva complessiva attestata, nessuna nuova lettura live in questo nodo.
Alla data dello snapshot del nodo 10 il prossimo nodo era da confermare e
l'Editor Base non era attivo. La tranche Base è stata poi realizzata in N16.
La preparazione di questa v26 non ne attesta applicazione, Check o pubblicazione.

Le sezioni di REENTRY e i risultati dei cicli precedenti conservati sotto sono
storici: riferimenti a 403, documenti allora invariati e prossimi nodi di quelle
sessioni non sostituiscono il quadro corrente sopra. Il backlog mantiene i suoi
vincoli funzionali e non autorizza attività implicite.

------------------------------------------------
ALLINEAMENTO REENTRY / REGOLA DI RIPRESA
------------------------------------------------

Fotografia REENTRY del 30 settembre 2026: Readiness completata;
Editor Base allora non implementato né testato. Tale stato è superato
per la tranche Base dai risultati N16 descritti in apertura.
Il prossimo nodo sarà definito e confermato con l'utente dopo questo aggiornamento.
I candidati di backlog e il GO storico non costituiscono un'apertura operativa automatica.
Nessuna implementazione o modifica runtime in questo ciclo.
Le descrizioni e i test delle fasi già completate restano riferimenti della baseline, non nuove verifiche live del 2026-09-30.

------------------------------------------------
SCOPO DEL DOCUMENTO
------------------------------------------------

Definire la sequenza operativa vincolante
per lo sviluppo del sistema LOGOS.

La roadmap:

- guida lo sviluppo
- stabilisce priorità
- previene deriva
- definisce ordine corretto delle fasi

---

La roadmap è:

✔ operativa  
✔ aggiornata nel tempo  
✔ dipendente dallo stato reale  

---

NON è:

❌ strategica (ruolo della Regia)  
❌ descrittiva (ruolo dello State)  

------------------------------------------------
PRINCIPIO FONDANTE
------------------------------------------------

SVILUPPO SEQUENZIALE VINCOLATO

---

Ogni fase:

- deve essere completata
- deve essere validata
- non può essere saltata

---

Divieto:

- lavorare su più fasi contemporaneamente
- anticipare output prima di dati coerenti
- introdurre engine avanzato senza base stabile
- anticipare istanze verticali prima del Core Event System stabile
- trasformare LOGOS in gestionale monolitico o verticale prima del consolidamento core

------------------------------------------------
PRINCIPIO STRATEGICO OPERATIVO
------------------------------------------------

LOGOS evolve come Core Event System modulare.

Il cuore operativo resta:

INPUT
→ interpretazione controllata
→ project / entity / type / amount / date
→ evento normalizzato
→ ledger eventi
→ viste / moduli / dashboard futuri

Le istanze ASPRI / ADEXIMA / MaurizioLab sono derivate future del core,
non nodi da anticipare ora.

La Roadmap deve quindi preservare questa sequenza:

1. consolidare cuore eventi
2. consolidare project/entity
3. rifinire UX mobile base
4. introdurre command intent guidato
5. consolidare UI readiness / visibility del flow input
6. consolidare preview / hint / input analysis
7. consolidare data structure / relazioni / qualità dati
8. solo dopo aprire viste, dashboard operative, istanze o moduli verticali

Nota post Input Analysis Result Controlled UI Consumption:

Il consolidamento UI Readiness / Visibility Aggregator è stato completato a primo livello controllato.

Successivamente sono stati completati:

- PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
- INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC
- INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS

Questo NON equivale ancora a un Input Analysis Model completo e NON equivale a un Event Interpretation Engine.

Stato corretto aggiornato post Visibility Migration Completion:

- UI Readiness / Visibility Aggregator → completato a primo livello
- preview_analysis_state → operativo nella Sintesi per hint/status/missing association
- input_analysis_result → operativo come fonte UI controllata per gli Hidden principali del flow input
- ui_visibility_mode → ancora attivo come latch leggero empty / event / command
- ui_visibility_state → residuo tecnico deprecabile, non più letto da input_analysis_result
- button_input_confirm.Hidden → migrato a input_analysis_result.readiness.canShowConfirm
- button_input_confirm.Disabled → non migrato dentro input_analysis_result, ma allineato localmente a isAmbiguous dopo G33
- button_input_confirm.Disabled → resta guard funzionale separata
- button_input_confirm payload / save flow → invariati
- Event Interpretation Engine / Multi-source Input → futuro avanzato, non attivo

Principio architetturale:

LOGOS non evolve verso un motore monolitico.
LOGOS evolve verso un’architettura modulare coordinata:

- i moduli specializzati calcolano;
- input_analysis_result compone raw / selection / effective state;
- la UI legge progressivamente una verità operativa coerente.

Nota post Linting / Retool Query Safety Pass:

Il rumore tecnico Retool è stato ridotto:

- linting Retool azzerati
- query legacy unused typing_state eliminata
- query legacy unused handle_event_success eliminata
- test post-fix superati

Questo non abilita nuovi layer funzionali, ma riduce rischio di manutenzione e falsi allarmi prima dei prossimi nodi.

Divieto operativo:

- non aprire dashboard ASPRI
- non aprire CRM ADEXIMA
- non aprire gestione MaurizioLab
- non aprire moduli animali / allevamento
- non aprire moduli fatture / preventivi
- non aprire moduli clienti avanzati

prima che il Core Event System sia sufficientemente stabile.

Nota post Button Confirm Readiness Alignment:

Il nodo BUTTON CONFIRM READINESS ALIGNMENT è stato completato.

Esito:

- button_input_confirm.Disabled aggiornato
- Disabled ora legge solo project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo matches.length > 1
- button_input_confirm.Hidden invariato
- canShowConfirm resta visibility-only
- canConfirm resta readiness funzionale distinta
- payload e save flow invariati
- parser, matching funzionale, preview, DB e Supabase invariati

Il nodo non ha centralizzato la save readiness completa
e non ha trasformato i warning informativi in blocchi.

Nota post Project Create Suggestion — Match Present / User Override:

Il nodo G22 è stato completato.

Caso guida:

20 euro villa sierri
→ select_project = Villa
→ suggestion: possibile nuovo progetto Villa Sierri
→ Conferma attiva

Esito:

- match presente + suggestion extension classificato
- create_suggestion_state espone requiresUserOverride
- preview_analysis_state mostra warning mirato in Da verificare
- create_suggestion_hint mostra solo la suggestion operativa
- Da verificare e Suggerimenti associazione separati semanticamente
- Conferma resta attiva
- suggestion ignorata non blocca salvataggio
- button_input_confirm.Disabled invariato
- payload e save flow invariati
- DB e Supabase invariati
- G10A non necessario per questo caso

Residui emersi fuori nodo:

- Status Semantics Alignment
- Preview / Missing Association Notice Cleanup
- residui grafici/mobile polish non bloccanti

Nota post Input Context Consistency — Edit / Suggestion / Command Boundary:

Il nodo INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY è stato completato.

Esito:

- G21 trattato a primo livello controllato per il confine edit / command / suggestion
- G30 integrato base per gli alias generici modifica / correggi / cambia
- command_intent_state riconosce modifica / correggi / cambia come edit_generic_help
- create flow protetto da eventi impropri su alias generici
- edit flow protetto da update_event impropri su command riconosciuti
- command create project/entity bloccati funzionalmente durante edit mode
- nel nodo Input Context Consistency la guardia era nel Click. Nella Draft T2 è in `confirm_event`
- text_edit_mode_notice mostra guidance contestuale se rileva command in edit mode
- input_analysis_result rollbackato alla base stabile dopo test non stabile

Il nodo non ha modificato:

- DB
- Supabase
- payload
- insert_event / update_event
- button_input_confirm.Disabled
- Match Engine
- G22
- save flow

Residuo UX accettato:

in edit mode, con command riconosciuto, Sintesi / Suggerimenti associazione / Dati evento possono restare visibili.

Decisione:

non aprire un nuovo nodo immediato su questo residuo.
Tracciarlo come G39 — Edit Mode Command-like Visual Residue, in osservazione.

Nota post Data Structure / Entity Hierarchy — Policy Decision Model:

Il nodo DATA STRUCTURE / ENTITY HIERARCHY — CONTROLLED AS-IS + DECISION MODEL è stato completato come nodo decisionale/policy.

Esito:

- export Supabase reali analizzati:
  - projects
  - entities
  - events
  - system_logs
- confermato che il DB attuale è sufficiente per preparare una policy senza migrazione immediata
- confermato che parent_project_id / parent_entity_id sono capacità dormienti, non inutili
- confermato che type deve rappresentare la natura dell'oggetto, non il ruolo occasionale
- consolidata policy DB value tecnico in inglese + label UI italiana
- consolidata distinzione:
  - project = contenitore operativo
  - entity = soggetto coinvolto
- consolidato principio LOGOS vertical-ready, non vertical-hardcoded
- metadata confermato come capacità strategica futura, da valorizzare tramite modalità guidata/editor, non dall'input evento rapido
- duplicati da prevenire con alert/warning futuri, non da fondere automaticamente
- alias confermati come futuro modello dedicato, non parent
- Data Hygiene rimandata a fine sviluppo core / pre-analisi dati
- guided mode completa giudicata troppo ampia come nodo immediato

Il nodo non ha modificato:

- DB
- Supabase
- Retool runtime
- payload
- insert_event / update_event
- insert_project / insert_entity
- parser
- Match Engine
- command_intent_state
- input_analysis_result
- preview_analysis_state
- button_input_confirm

Decisione post Readiness:

PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE è completato.
Input libero assistito e guided mode completa restano distinti.
GO storico per PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT; NO-GO guided event mode completa.
Nella precedente chat Editor Base collegata alla Readiness non erano stati applicati codice né eseguiti test; quella fotografia è superata dalla tranche implementata e collaudata in N16.
In quella ripresa il prossimo nodo restava da definire e confermare dopo l'allineamento. Il successivo consolidamento N16/A4 è stato pubblicato il 2 novembre 2026. Il consolidamento N20/DOC-01 è descritto nello snapshot M04 dopo N20. Il nodo corrente è indicato in «NODO ATTIVO / PROSSIMO NODO OPERATIVO».

------------------------------------------------
STATO DELLA FOTOGRAFIA STORICA PRE-N16
------------------------------------------------

FASE COMPLETATA:

✔ STEP 1 — INPUT RELIABILITY (STABILIZZATO)  
✔ STEP 2 — MATCHING BASE (STABILE)  
✔ STEP 3 — LABEL QUALITY (COMPLETATO)  
✔ STEP 3.5 — STRUCTURE STABILIZATION (COMPLETATO)  
✔ STEP 4 — EVENT EDITING (COMPLETATO)  
✔ STEP 6.1 — ENGINE BASE / NORMALIZATION LAYER BASE (COMPLETATO)  
✔ PREVIEW ALIGNMENT BASE (COMPLETATO)  
✔ STEP 6.2 — ENGINE BASE / DURATION NORMALIZATION (COMPLETATO)  
✔ STEP 6.3 — ENGINE BASE / TYPE CLASSIFICATION BASE (COMPLETATO)
✔ STEP 6.4 — MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL (COMPLETATO)  
✔ UX / CLEANUP MICRO-BATCH POST MATCH ENGINE (COMPLETATO) 
✔ LINTING / STATE HELPER CLEANUP (COMPLETATO) 
✔ PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL (COMPLETATO)
✔ UX MOBILE COHERENCE PASS (COMPLETATO)
✔ COMMAND INTENT — CREATE PROJECT / ENTITY (COMPLETATO)
✔ UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL (COMPLETATO)
✔ PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER (COMPLETATO)
✔ INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC (COMPLETATO)
✔ INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS (COMPLETATO)
✔ INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION (COMPLETATO)
✔ LINTING / RETOOL QUERY SAFETY PASS (COMPLETATO)
✔ DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION (COMPLETATO)
✔ PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT (COMPLETATO)
✔ INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION (CHIUSO COME RESIDUO UX MINORE ACCETTABILE / IN OSSERVAZIONE)
✔ BUTTON CONFIRM READINESS ALIGNMENT (COMPLETATO)
✔ PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE (COMPLETATO)
✔ INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY (COMPLETATO)
✔ DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL (COMPLETATO COME POLICY / NESSUNA IMPLEMENTAZIONE RUNTIME)
✔ PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE (COMPLETATO COME READINESS / NESSUNA IMPLEMENTAZIONE RUNTIME)

---

FASE ATTIVA / TRANSIZIONE:

REENTRY DOCUMENTALE COMPLETATO — POST READINESS / PROSSIMO NODO DA DEFINIRE E CONFERMARE

Stato post audit documentale:

- DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION completato
- Pacchetto A completato come ALLINEAMENTO, non riduzione
- Pacchetto B — Core Governance completato
- Pacchetto C — Documenti tecnici canonici completato
- Pacchetto D — LOGOS_RETOOL_RUNTIME_REAL / Runtime Manifest Normalization completato
- 00_PROJECT_KERNEL_MANIFEST aggiornato a v03
- controllo finale / stress test documentale completato

Esito:

- fonti canoniche definite
- documenti core alleggeriti
- documenti tecnici canonici preservati
- runtime manifest distinti e normalizzati
- Session Boot Matrix consolidata
- regola aggiornamenti futuri consolidata
- ridotto rischio loop documentale
- ridotto costo aggiornamenti futuri

Nota:

Il nodo documentale completato non ha modificato runtime LOGOS,
Retool, Supabase, DB, parser, matching, preview, payload o save flow.

Stato post Preview / Event Data Label Semantic Alignment:

- PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT completato
- G36 integrato
- label “Importo” su durata risolta
- riga valore della Sintesi allineata semanticamente:
  - euro → Importo
  - ore / minuti → Durata
  - fallback non riconosciuto → Valore
- modifica limitata a micro-copy visuale
- parser invariato
- duration normalization invariata
- type classification invariata
- matching invariato
- input_analysis_result invariato
- preview_analysis_state invariato
- button_input_confirm invariato
- payload invariato
- save flow invariato
- DB invariato

Stato post Input Flow / Transition Micro-flash Stabilization:

- nodo completato come analisi runtime
- G29 classificato come residuo UX minore accettabile / in osservazione
- nessuna modifica runtime definitiva mantenuta
- rollback alla base stabile effettuato
- parser invariato
- matching invariato
- input_analysis_result invariato in modo definitivo
- button_input_confirm invariato
- payload invariato
- save flow invariato
- DB invariato

Stato post Button Confirm Readiness Alignment:

- G33 completato
- button_input_confirm.Disabled aggiornato
- Disabled ora legge solo project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo matches.length > 1
- Hidden invariato su input_analysis_result.readiness.canShowConfirm
- canShowConfirm confermato visibility-only
- canConfirm confermato readiness funzionale distinta
- Disabled resta guard funzionale separata
- payload invariato
- insert_event / update_event invariati
- save flow invariato
- parser invariato
- matching invariato nella logica funzionale
- preview invariata in G33
- DB invariato
- Supabase invariato

Stato post Project Create Suggestion — Match Present / User Override:

- G22 completato
- caso guida “20 euro villa sierri” risolto
- match presente + suggestion extension gestito senza bloccare Conferma
- create_suggestion_state espone requiresUserOverride
- preview_analysis_state mostra warning mirato in Da verificare
- create_suggestion_hint mostra solo la suggestion operativa
- Da verificare e Suggerimenti associazione separati semanticamente
- warning generici “Esistono progetti più specifici” / “Esistono entità più specifiche” non usati più come segnale principale nei casi G22
- button_input_confirm.Disabled invariato
- payload invariato
- insert_event / update_event invariati
- save flow invariato
- parser invariato
- matching primario invariato
- input_analysis_result invariato
- DB invariato
- Supabase invariato
- G10A non necessario per questo caso

Test G22 validati:

- 20 euro villa → nessun warning G22 project
- 20 euro villa sierri → warning G22 project + suggestion project
- 20 euro villa sierri 6 → match specifico diretto
- 20 euro tecnico mario → nessun warning G22 entity
- crea progetto test → command container, nessuna Conferma evento
- 20 euro mario rossi → match specifico diretto
- 20 euro mario giordano → warning G22 entity + suggestion entity

Stato post Input Context Consistency — Edit / Suggestion / Command Boundary:

- nodo completato su runtime Retool reale
- G21 integrato parziale per la parte command/edit/suggestion trattata
- G30 integrato base
- modifica / correggi / cambia riconosciuti come guide generiche non operative
- commandType edit_generic_help introdotto
- create flow protetto:
  - modifica / correggi / cambia non creano eventi
  - Sintesi evento non mostrata
  - Dati evento non mostrati
  - Conferma evento non mostrata
- edit flow protetto:
  - command riconosciuti non diventano update_event
  - crea progetto test / crea entità test non creano project/entity durante edit mode
  - la guardia bloccava il salvataggio nel Click dell’epoca. Il coordinatore T2 applica la guardia dopo la delega `begin`
- text_edit_mode_notice mostra guidance contestuale
- input_analysis_result rollbackato alla base stabile
- button_input_confirm.Disabled invariato
- payload invariato
- insert_event / update_event invariati
- save flow invariato
- DB invariato
- Supabase invariato
- G22 non regressivo
- linting Retool 0

Test Input Context Consistency validati:

- create flow modifica → nessun evento creato
- create flow correggi → nessun evento creato
- create flow cambia → nessun evento creato
- create flow crea progetto test → command funzionante
- create flow crea entità test → command funzionante
- edit flow modifica → nessun update_event
- edit flow correggi → nessun update_event
- edit flow cambia → nessun update_event
- edit flow crea progetto test → nessun project creato, nessun update_event
- edit flow crea entità test → nessuna entity creata, nessun update_event
- edit flow con input evento valido → update_event corretto
- Annulla modifica → funzionante
- 20 euro villa sierri → G22 invariato

Stato post Data Structure / Entity Hierarchy — Policy Decision Model:

- nodo completato come policy decisionale, non come implementazione runtime
- export reali Supabase analizzati:
  - projects
  - entities
  - events
  - system_logs
- confermato schema DB invariato
- confermato Retool runtime invariato
- confermato save flow invariato
- confermato input rapido evento invariato
- confermata distinzione project/entity:
  - project = contenitore operativo
  - entity = soggetto coinvolto
- confermato type come natura dell'oggetto, non ruolo occasionale
- confermate chiavi tecniche DB in inglese e label UI italiane
- confermato parent come gerarchia stabile futura, non alias o duplicato
- confermato metadata come profilo controllato futuro, non payload caotico
- confermato duplicato come alert/warning futuro, non merge automatico
- confermato alias come futuro modello dedicato
- confermata Data Hygiene come nodo successivo alla maturazione core / prima di analisi dati
- confermato principio LOGOS vertical-ready, non vertical-hardcoded
- checkpoint temporaneo prodotto e assorbito nei documenti canonici

Decisione roadmap post Readiness:

- Readiness completata come decisione, senza modifica runtime
- Editor Base definito nella Readiness come tranche limitata; successivamente implementato e collaudato in N16
- input libero assistito non equivale a guided mode completa
- nessuna migrazione DB richiesta dalla decisione Readiness
- prossimo nodo alla ripresa non preassegnato: scopo, risultato e perimetro saranno chiariti con l'utente dopo l'aggiornamento
- nessuna riapertura Data Structure o Readiness salvo incoerenza reale

Residuo post Input Context Consistency:

G39 — Edit Mode Command-like Visual Residue

Descrizione:

in edit mode, quando viene rilevato un command, Sintesi / Suggerimenti associazione / Dati evento possono restare visibili.

Classificazione:

residuo UX accettato.

Motivo:

- update_event è bloccato
- project/entity non vengono creati
- edit mode resta attivo
- Annulla modifica resta disponibile
- input_analysis_result resta stabile

Residui emersi post G22:

1. STATUS SEMANTICS ALIGNMENT

Il badge OK nella Sintesi può risultare semanticamente debole quando esiste una card Da verificare significativa.

2. PREVIEW / MISSING ASSOCIATION NOTICE CLEANUP

Il balloon blu “Manca progetto / Manca entità” può risultare ridondante rispetto al container Suggerimenti associazione in alcuni casi.

3. ICON SYSTEM / MOBILE POLISH FINALE

Residui puramente grafici/mobile polish da trattare più avanti o in sessioni brevi.

Backlog di riferimento post Readiness; ordine precedente conservato senza riconfermare la priorità della ripresa:

1. PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT — candidatura storica superata da N16; nessuna riapertura
2. STATUS SEMANTICS ALIGNMENT
3. PREVIEW / MISSING ASSOCIATION NOTICE CLEANUP
4. PREVIEW MODEL / HINT STATE CONSOLIDATION
5. EDIT MODE COMMAND-LIKE VISUAL RESIDUE — solo se il residuo UX diventa realmente problematico
6. MATCH ENGINE EVOLUTION ADVANCED / PARTIAL AMBIGUITY — solo per ranking/fuzzy/alias/confidence avanzata reale
7. ECONOMIC DIRECTION ADVANCED
8. DURATION ADVANCED — GIORNI / SETTIMANE
9. CLEANUP OBSOLETE UI GUARDS / UI VISIBILITY STATE DECOMMISSION
10. AZIONI RAPIDE OPERATIVE
11. DASHBOARD BASE — vedi G24 e [gate BI](#gate-bi-prima-delle-istanze)
12. ICON SYSTEM / MOBILE POLISH FINALE

Nota:

DATA STRUCTURE / ENTITY HIERARCHY non è più un nodo astratto da valutare in blocco.

È stato completato un primo nodo decisionale/policy.
Il quadro distingue la tranche già realizzata dai miglioramenti ancora rinviati, senza attivare nuovi nodi:

- Editor Base name/type/duplicate alert realizzato e collaudato in N16; A4 documentale pubblicato il 2 novembre 2026, evoluzioni solo su mandato distinto
- parent guidato realizzato e collaudato in Anagrafiche nella Draft M05/T1
- metadata guidato
- alias model
- merge/dedup dedicato
- data hygiene

Nota sequenza post Input Context Consistency:

G22 è completato e non è più nodo operativo immediato.
G30 è completato a livello base e non è più nodo operativo immediato.
G21 è integrato parziale per la parte command/edit/suggestion trattata.

G10A resta macro-gap futuro.
Va aperto solo per evoluzioni realmente ampie del Match Engine:

- ranking globale
- fuzzy matching
- alias
- confidence strutturale
- partial ambiguity avanzata
- uso delle relazioni nel matching avanzato
- deduplicazione
- filtering contestuale delle select

Non usare G10A per:

- rifinire micro-copy
- correggere status preview
- correggere notice visuali
- correggere residui command/edit
- riaprire G22
- riaprire G30
- anticipare Input Analysis Model completo

La sequenza deve evitare loop tra:

- G22 già completato
- G30 già completato
- G21 integrato parziale
- G10A futuro
- input_analysis_result
- Preview Model / Hint State Consolidation
Candidati non immediati:

- DASHBOARD BASE — qualificazione prima delle istanze secondo il [gate BI](#gate-bi-prima-delle-istanze)
- ICON SYSTEM / MOBILE POLISH FINALE, salvo sessioni brevi di solo polish
- ISTANZE / MODULI VERTICALI ASPRI / ADEXIMA / MAURIZIOLAB

------------------------------------------------
ROADMAP MASTER — SINTESI OPERATIVA
------------------------------------------------

La Roadmap mantiene la sequenza vincolante dello sviluppo LOGOS.

Il dettaglio tecnico completo dei nodi completati non viene duplicato qui.
Resta documentato nei documenti canonici e nei checkpoint consolidati.

Fonte canonica tecnica:

- 01_LOGOS_Input_System per input flow, parser, normalization, type, command intent e input_analysis_result
- 02_LOGOS_Match_Engine per matching project/entity
- 03_LOGOS_Event_Lifecycle per lifecycle evento, edit, no-op, cancel, WRITTEN / ERROR
- 04_LOGOS_Retool_Architecture per componenti, query, Hidden e wiring Retool
- 05_LOGOS_Database_Schema per schema DB
- 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning e label visuali
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase as-is

------------------------------------------------
STEP COMPLETATI
------------------------------------------------

STEP 1 — INPUT RELIABILITY

Stato:

COMPLETATO

Risultato:

- input utilizzabile
- parsing base stabilizzato
- riduzione ambiguità iniziale

Fonte canonica:
- 01_LOGOS_Input_System

---

STEP 2 — MATCHING BASE

Stato:

COMPLETATO / STABILE

Risultato:

- matching project/entity utilizzabile
- suggerimenti non bloccanti
- controllo utente preservato

Fonte canonica:
- 02_LOGOS_Match_Engine

---

STEP 3 — LABEL QUALITY / INPUT COMPLETENESS

Stato:

COMPLETATO

Risultato:

- label più leggibile
- preview più coerente
- riduzione variabilità descrizioni

Fonte canonica:
- 06_LOGOS_View_Preview_System

---

STEP 3.5 — STRUCTURE STABILIZATION

Stato:

COMPLETATO

Risultato:

- parser controllato
- debounce parsing
- loop reattivo principale eliminato
- input → parsing → UI stabilizzato

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture

---

STEP 4 — EVENT EDITING

Stato:

COMPLETATO

Risultato:

- editing eventi NEW operativo
- update_event implementato
- no-op edit consolidato
- annulla modifica consolidato

Fonte canonica:
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture

---

STEP 6.1 — ENGINE BASE / NORMALIZATION LAYER BASE

Stato:

COMPLETATO

Risultato:

- amount/unit normalizzati a livello base
- numeri senza unità non interpretati come amount
- insert/update allineati a ui_state.parsed

Fonte canonica:
- 01_LOGOS_Input_System
- 05_LOGOS_Database_Schema

---

PREVIEW ALIGNMENT BASE

Stato:

COMPLETATO

Risultato:

- Sintesi allineata ai dati normalizzati
- formattazione italiana amount/unit
- preview più leggibile

Fonte canonica:
- 06_LOGOS_View_Preview_System

---

STEP 6.2 — ENGINE BASE / DURATION NORMALIZATION

Stato:

COMPLETATO

Risultato:

- durate certe ore/minuti normalizzate in minuti
- giorni/settimane riconosciuti come ambigui ma non convertiti

Fonte canonica:
- 01_LOGOS_Input_System
- 06_LOGOS_View_Preview_System per rendering/hint durata

---

STEP 6.3 — ENGINE BASE / TYPE CLASSIFICATION BASE

Stato:

COMPLETATO

Risultato:

- type base Evento / Tempo / Spesa / Incasso
- type salvato in events.type
- classificazione prudente con override manuale utente

Fonte canonica:
- 01_LOGOS_Input_System
- 05_LOGOS_Database_Schema

---

STEP 6.4 — MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL

Stato:

COMPLETATO

Risultato:

- project_state / entity_state fonte minima matching
- select, preview, hint e confirm guard allineati a primo livello
- ambiguità non risolta blocca Conferma
- scelta manuale utente preservata

Fonte canonica:
- 02_LOGOS_Match_Engine
- 04_LOGOS_Retool_Architecture

---

UX / CLEANUP MICRO-BATCH POST MATCH ENGINE

Stato:

COMPLETATO

Risultato:

- annulla modifica
- ricerca lista eventi
- no-op edit guard
- label creato/modificato
- fix nuovo input da lista eventi

Fonte canonica:
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture

---

LINTING / STATE HELPER CLEANUP

Stato:

COMPLETATO

Risultato:

- linting edit_mode / editing_event risolti
- helper state ripuliti
- create/edit/annulla/no-op rivalidati

Fonte canonica:
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL

Stato:

COMPLETATO

Risultato:

- project/entity possono essere creati inline previa conferma
- evento non salvato automaticamente dopo creazione
- select manuale resta decisione finale

Fonte canonica:
- 01_LOGOS_Input_System
- 02_LOGOS_Match_Engine
- 04_LOGOS_Retool_Architecture
- 05_LOGOS_Database_Schema

---

UX MOBILE COHERENCE PASS

Stato:

COMPLETATO

Risultato:

- Home mobile rifinita
- Events list rifinita
- Feedback stabilizzato
- Navigation dock predisposta
- vincolo font-size 16px su input/select Safari iOS consolidato

Fonte canonica:
- 04_LOGOS_Retool_Architecture
- 06_LOGOS_View_Preview_System

---

COMMAND INTENT — CREATE PROJECT / ENTITY

Stato:

COMPLETATO — FIRST CONTROLLED LEVEL

Risultato:

- comandi puri create project/entity distinti dagli eventi ordinari
- project/entity creati solo previa conferma
- “modifica evento” gestito come guida non operativa
- nessun evento creato da comando puro

Fonte canonica:
- 01_LOGOS_Input_System
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture

---

UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL

Stato:

COMPLETATO

Risultato:

- ui_visibility_mode introdotto come latch empty / event / command
- primo coordinamento visibility/readiness
- rendering progressivo ridotto
- container vuoto durante digitazione risolto

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

Nota:

Dopo Visibility Migration Completion, ui_visibility_state resta residuo tecnico deprecabile / rollback,
non più fonte primaria degli Hidden principali migrati.

---

PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER

Stato:

COMPLETATO

Risultato:

- preview_analysis_state introdotto come layer read-only per hint/status/warning
- Sintesi continua a renderizzare, ma legge parte della logica da preview_analysis_state

Fonte canonica:
- 06_LOGOS_View_Preview_System

---

INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC

Stato:

COMPLETATO

Risultato:

- input_analysis_result introdotto come layer compositivo raw / selection / effective
- non sostituisce parser, matching, select, suggestion, command o save flow

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture

---

INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS

Stato:

COMPLETATO

Risultato:

- input_analysis_result diventato fonte UI controllata parziale
- migrati Sintesi, Dati evento, select, command container e association suggestion container

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture

---

INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION

Stato:

COMPLETATO

Risultato:

- Hidden principali del flow input migrati a input_analysis_result
- button_input_confirm.Hidden migrato a canShowConfirm
- button_input_confirm.Disabled e payload invariati
- input_analysis_result non legge più ui_visibility_state

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

LINTING / RETOOL QUERY SAFETY PASS

Stato:

COMPLETATO

Risultato:

- linting Retool azzerati
- query legacy typing_state eliminata
- query legacy handle_event_success eliminata
- nessuna modifica funzionale intenzionale

Fonte canonica:
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION

Stato:

COMPLETATO

Risultato:

- fonti canoniche definite
- documenti core alleggeriti
- documenti tecnici canonici preservati
- runtime manifest normalizzati
- Kernel Manifest aggiornato
- Session Boot Matrix consolidata
- regola aggiornamenti futuri consolidata

Fonte canonica:
- 00_PROJECT_KERNEL_MANIFEST
- 00_PROJECT_State
- 00_PROJECT_Gap_Register

---

PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT

Stato:

COMPLETATO

Risultato:

- label “Importo” su durata risolta
- riga valore della Sintesi allineata semanticamente
- euro → Importo
- ore / minuti → Durata
- fallback non riconosciuto → Valore
- modifica limitata a micro-copy visuale
- parser, DB, payload e save flow invariati

Fonte canonica:
- 06_LOGOS_View_Preview_System
- LOGOS_RETOOL_RUNTIME_REAL

---

INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION

Stato:

CHIUSO COME RESIDUO UX MINORE ACCETTABILE / IN OSSERVAZIONE

Risultato:

- G29 analizzato su runtime Retool reale
- flash/riga container_input osservato durante transizioni input / command / empty
- comportamento riproducibile ma non bloccante
- console Retool senza errori
- testati Hidden, layout, wrapper e micro-latch
- nessuna modifica runtime definitiva mantenuta
- rollback alla base stabile effettuato

Fonte canonica:
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

Regola:

non riaprire G29 salvo peggioramento UX evidente o nodo/refactor dedicato.

---

BUTTON CONFIRM READINESS ALIGNMENT

Stato:

COMPLETATO

Risultato:

- G33 completato su runtime Retool reale
- button_input_confirm.Disabled aggiornato
- Disabled ora legge solo project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo matches.length > 1
- button_input_confirm.Hidden invariato
- canShowConfirm resta visibility-only
- canConfirm resta readiness funzionale distinta
- Disabled resta guard funzionale separata
- payload invariato
- insert_event / update_event invariati
- save flow invariato
- parser invariato
- matching invariato nella logica funzionale
- input_analysis_result invariato
- DB invariato

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

Regola:

G33 non deve essere riaperto salvo regressione reale del bottone Conferma.
Eventuali evoluzioni della save readiness completa devono essere nodo separato.

---

PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE

Stato:

COMPLETATO — FIRST CONTROLLED LEVEL

Risultato:

- G22 completato su runtime Retool reale
- caso guida “20 euro villa sierri” risolto
- match presente + suggestion extension classificato
- create_suggestion_state espone requiresUserOverride
- preview_analysis_state mostra warning mirato in Da verificare
- create_suggestion_hint mostra solo la suggestion operativa
- Da verificare e Suggerimenti associazione separati semanticamente
- Conferma resta attiva
- suggestion ignorata resta non bloccante
- G10A non necessario per questo caso
- button_input_confirm.Disabled invariato
- payload e save flow invariati
- DB e Supabase invariati

Fonte canonica:
- 02_LOGOS_Match_Engine
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- 06_LOGOS_View_Preview_System
- LOGOS_RETOOL_RUNTIME_REAL

Regola:

G22 non deve essere riaperto salvo regressione reale del caso match presente + suggestion extension.
Eventuali evoluzioni ranking/fuzzy/alias/confidence strutturale restano in G10A.

---

INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY

Stato:

COMPLETATO — FIRST CONTROLLED LEVEL

Risultato:

- G21 trattato a primo livello controllato nel confine command/edit/suggestion
- G30 integrato base per alias generici modifica / correggi / cambia
- modifica / correggi / cambia riconosciuti come edit_generic_help
- create flow protetto da eventi impropri su alias generici
- edit flow protetto da update_event impropri su command riconosciuti
- command create project/entity bloccati funzionalmente durante edit mode
- nel nodo Input Context Consistency la guardia era nel Click. Nella Draft T2 è in `confirm_event`
- text_edit_mode_notice contestuale su command rilevato in edit mode
- input_analysis_result rollbackato alla base stabile
- G22 non regressivo

Fonte canonica:
- 01_LOGOS_Input_System
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

Regola:

G30 non deve essere riaperto come nodo base.
G21 non deve essere riaperto salvo nuovo caso funzionale concreto o regressione reale.
G39 resta residuo UX in osservazione, non nodo immediato.

------------------------------------------------
STEP PARZIALI / NON ATTIVI / FUTURI
------------------------------------------------

STEP 5 — DATA STRUCTURE

Stato:

PARZIALE — EDITOR BASE N16 COLLAUDATO E CONSOLIDATO IN A4. GERARCHIE STABILI M05/T1 CON PASS FUNZIONALE, SQL R02 INSTALLATO E RETOOL IN DRAFT. T2 E T3 COMPLETATE. T4 E M05 PASS TECNICO-FUNZIONALE.

Esito storico della policy e della tranche N16:

- project/entity analizzati su export Supabase reali
- project definito come contenitore operativo
- entity definita come soggetto coinvolto
- type definito come natura dell'oggetto, non ruolo occasionale
- DB value tecnici in inglese + label UI italiane
- parent definito nella policy per la futura gerarchia stabile, con alias e deduplicazione in contratti distinti
- metadata definito come profilo controllato futuro
- prevenzione duplicati base implementata in N16 con snapshot pre-save; limite concorrente accettato, nessun merge automatico
- Data Hygiene rimandata a fine core / pre-analisi dati
- nessuna migrazione DB immediata

Consolidamento corrente e capacità rinviate:

- consolidamento documentale N16/A4 dell'Editor Base già collaudato; nessuna nuova implementazione implicita
- Readiness già completata: nessuna implementazione prodotta dal nodo
- parent guidato M05/T1 per Project ed Entity in Anagrafiche. Per D-M05-02, D-M05-05 e D-M05-06 il SQL R03 è installato in T2. La Draft ibrida R01/R02 ha superato il perimetro UAT. Il consolidamento documentale è pubblicato e verificato. Partecipazioni T3 verificate in Draft. T4 dimostra le relazioni stabili multiple nel Core comune. Configurazione e validazione settoriali competono alle future istanze.
- metadata guidato e omonimie concorrenti restano residui autonomi di G11
- alias/dedup/merge solo con nodi futuri specifici

Fonte canonica:
- 05_LOGOS_Database_Schema
- 00_PROJECT_Gap_Register
- 00_PROJECT_Roadmap
- 04_LOGOS_Retool_Architecture per architettura e contratto dell'Editor Base N16
- LOGOS_RETOOL_RUNTIME_REAL per inventario e fotografia dell'export qualificato

---

STEP 7 — OUTPUT

Stato:

NON ATTIVO

Motivo:

La qualificazione di output, Dashboard Base e KPI richiede dati e proiezioni affidabili. I fattori da valutare per i casi pertinenti sono:

- data structure / entity hierarchy
- economic direction
- qualità matching
- qualità dati
- preview / input analysis se necessario
- readiness save

Divieto:

Usare proiezioni qualificate per Dashboard Base e report dimostrativi. Per la dipendenza tra collaudo BI, release e istanze operative vale il [gate BI](#gate-bi-prima-delle-istanze).

------------------------------------------------
VINCOLO DI AVANZAMENTO
------------------------------------------------

Per qualificare lo STEP 7, verificare la pertinenza delle seguenti dipendenze rispetto ai risultati richiesti in M13 e M13/BI:

1. Data Structure / Entity Hierarchy. Riutilizzare P1-02 qualificata in M05 e valutare solo i residui G11 pertinenti all’output.
2. Economic Direction Advanced
3. eventuale amount firmato / direction field
4. Duration Advanced — giorni / settimane
5. sufficienza dati reali per report iniziali
6. eventuale consolidamento Preview / Input Analysis per evitare output fuorvianti

Motivo:

senza questi passaggi, output e KPI rischierebbero aggregazioni premature o interpretazioni fuorvianti.

------------------------------------------------
REGOLA ANTI-DERIVA ROADMAP
------------------------------------------------

La Roadmap non deve duplicare dettagli tecnici completi.

La Roadmap deve indicare:

- sequenza
- priorità
- stato dei nodi
- vincoli
- blocchi
- cosa non anticipare

Le logiche complete restano nei documenti canonici.

------------------------------------------------
NODO ATTIVO / PROSSIMO NODO OPERATIVO
------------------------------------------------

`CP-LOGOS-M05-ACCETTAZIONE-CF03-20261220-01` — tranche 04/14. Dopo il PASS tecnico-funzionale restano copia personale, review visiva, verifica assistita, pubblicazione documentale e rebind. Nessuna attivazione automatica della fase B.

------------------------------------------------
BACKLOG POST READINESS — NESSUN PROSSIMO NODO PREASSEGNATO
------------------------------------------------

Elenco conservato come backlog di riferimento; nessun nodo viene aperto in questo aggiornamento.

1. PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE

Stato:
COMPLETATO COME READINESS DECISIONALE — NON DA RIAPRIRE COME CANDIDATO.

Esito: GO per Editor Base limitato; NO-GO guided event mode completa; runtime invariato nel nodo.

---

2. PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT

Stato:
**TRANCHE BASE IMPLEMENTATA E COLLAUDATA IN N16** (R03/A1/A2/A3); A4 documentale pubblicato il 2 novembre 2026. La candidatura e lo stato M04 PARZIALE appartengono a quella fotografia.

Scopo emerso dalla Readiness:
- completare in modo limitato l'editor project/entity esistente
- preservare gestione name e alert/protezione duplicato esatto già presenti
- gestire type con chiavi tecniche DB e label italiane

Fuori scope del candidato: parent, metadata avanzato, alias, merge, fuzzy/G10A, Data Hygiene, guided event mode completa, dashboard/KPI/output e verticalizzazioni.

L'apertura della vecchia chat non costituisce implementazione e non autorizza il recupero automatico dei suoi comandi.

---

3. STATUS SEMANTICS ALIGNMENT

Obiettivo:

- riallineare badge OK / Verifica / Attenzione della Sintesi
- evitare che OK comunichi “tutto risolto” quando è presente una card Da verificare significativa
- mantenere distinzione tra stato visuale e readiness funzionale
- non trasformare warning non bloccanti in blocchi

Vincoli:

- nessuna modifica DB
- nessuna modifica payload
- nessuna modifica save flow
- nessuna modifica button_input_confirm.Disabled
- nessuna modifica matching
- nessuna riapertura G22 salvo regressione reale

---

4. PREVIEW / MISSING ASSOCIATION NOTICE CLEANUP

Obiettivo:

- rivalutare il balloon blu “Manca progetto / Manca entità”
- verificare se resta utile nella Sintesi o se crea ridondanza con Suggerimenti associazione
- mantenere distinta la notice informativa dalla suggestion operativa
- migliorare UX mobile

Vincoli:

- nessuna modifica DB
- nessuna modifica payload
- nessuna modifica save flow
- nessuna modifica button_input_confirm.Disabled
- nessuna modifica create_suggestion_state salvo necessità esplicita

---

5. PREVIEW MODEL / HINT STATE CONSOLIDATION

Obiettivo:

- ridurre natura ibrida della Sintesi
- consolidare preview_analysis_state
- separare hint, warning, status e “Da verificare” se necessario
- assorbire eventualmente G35/G38 se si decide per un nodo Preview più ampio

Vincoli:

- non trasformare preview in motore decisionale
- non modificare payload/save flow
- non anticipare Input Analysis Model completo

---

6. EDIT MODE COMMAND-LIKE VISUAL RESIDUE

Stato:

NON PRIORITARIO IMMEDIATO

Obiettivo:

- rivalutare il residuo UX se diventa realmente problematico
- chiarire ulteriormente la UI quando in edit mode viene rilevato un command
- evitare che Sintesi / Suggerimenti / Dati evento restino visivamente ambigui

Vincoli:

- non modificare input_analysis_result fuori nodo dedicato
- non rendere container_command_intent operativo in edit mode
- non modificare save flow
- non modificare payload
- non modificare button_input_confirm.Disabled
- non riaprire G21/G30 salvo regressione reale

---

7. MATCH ENGINE EVOLUTION ADVANCED / PARTIAL AMBIGUITY

Obiettivo:

- aprire solo per evoluzione ampia reale
- valutare alias, fuzzy leggero, ranking, confidence e partial ambiguity
- non duplicare G22 già chiuso
- non usare G10A per problemi di micro-copy, status preview o residui edit command-like

---

8. ECONOMIC DIRECTION ADVANCED

Obiettivo:

- valutare amount firmato, direction field e regole contabili
- non attivo finché data quality non è sufficiente

---

9. DURATION ADVANCED — GIORNI / SETTIMANE

Obiettivo:

- decidere conversione giorni/settimane
- evitare conversioni automatiche ambigue

---

10. CLEANUP OBSOLETE UI GUARDS / UI VISIBILITY STATE DECOMMISSION

Obiettivo:

- valutare decommission ui_visibility_state
- rimuovere guardie duplicate solo dopo stabilità documentata
- non modificare parser/matching/save flow

---

11. AZIONI RAPIDE OPERATIVE

Obiettivo:

- rendere operative le azioni rapide già predisposte
- evitare bypass di parser, matching, input_analysis_result o conferma utente

---

12. DASHBOARD BASE

Obiettivo:

- qualificare la Dashboard Base sulle proiezioni affidabili secondo [G24](00_PROJECT_Gap_Register.md#g24--dashboard-base-e-qualificazione-bi) e il [gate BI](#gate-bi-prima-delle-istanze)

---

13. ICON SYSTEM / MOBILE POLISH FINALE

Obiettivo:

- standardizzare icone/font/spaziature senza toccare runtime
- preservare baseline 16px mobile Safari
- può essere affrontato in sessioni brevi solo se non interferisce con nodi funzionali

---

14. ISTANZE / MODULI VERTICALI ASPRI / ADEXIMA / MAURIZIOLAB

Stato:

NON ATTIVO.

Regola:

Il passaggio operativo ad ASPRI e poi ad ADEXIMA segue i criteri di uscita della [Road to Core v1.0](#road-to-core-v10). MaurizioLab resta una derivazione futura.

------------------------------------------------
REGOLE OPERATIVE
------------------------------------------------

VIETATO:

- anticipare step successivi
- lavorare su più layer
- introdurre automazioni premature
- modificare architettura senza necessità
- modificare schema DB fuori nodo
- trasformare preview alignment in engine semantico
- introdurre dashboard/KPI prima dell’engine sufficiente

---

CONSENTITO:

- miglioramenti incrementali
- test reali
- iterazioni rapide
- micro-patch controllate
- aggiornamenti documentali dopo checkpoint
- verifica runtime reale prima delle modifiche

------------------------------------------------
CRITERIO DI PASSAGGIO STEP
------------------------------------------------

Uno step è considerato completato solo se:

✔ utilizzabile in modo reale  
✔ stabile anche reattivamente  
✔ senza blocchi evidenti  
✔ validato su uso concreto  
✔ documentato in checkpoint  
✔ riflesso in State/Roadmap se cambia lo stato reale  

---

Se non soddisfa questi criteri:

→ lo step NON è chiuso

------------------------------------------------
GESTIONE EVOLUZIONE ROADMAP
------------------------------------------------

La roadmap può essere aggiornata SOLO se:

- cambia lo stato reale del sistema
- emerge un blocco strutturale
- audit evidenzia errore critico
- un checkpoint operativo è stato completato
- la Regia approva un orientamento o un nuovo vincolo di pianificazione da recepire

---

Aggiornamento tramite:

versione progressiva

------------------------------------------------
NOTE STRATEGICHE
------------------------------------------------

Il sistema NON deve evolvere per:

- completezza teorica
- feature non validate
- complessità non necessaria
- anticipazione di output non fondati

---

Il sistema deve evolvere per:

- uso reale
- qualità dati
- affidabilità
- progressiva normalizzazione
- stabilità runtime

---

Principio attuale:

Prima rendere i dati coerenti,
poi renderli leggibili,
poi renderli analizzabili.

---

Principio strategico confermato:

Prima qualificare dati e proiezioni, poi collaudare la Dashboard Base. Le istanze operative seguono la qualificazione del Core e della release/replica e il superamento del [gate BI](#gate-bi-prima-delle-istanze).

LOGOS non deve diventare un gestionale verticale prematuro.
ASPRI, ADEXIMA e MaurizioLab sono istanze future del core,
non direzioni operative da anticipare ora.

------------------------------------------------
BLOCCO ATTUALE / VINCOLO DI AVANZAMENTO
------------------------------------------------

Rimando operativo allo STEP 7 — OUTPUT e al [gate BI](#gate-bi-prima-delle-istanze).

Elenco storico dei fattori di maturità da valutare nei soli casi pertinenti:

1. Data Structure / Entity Hierarchy. Riutilizzare P1-02 qualificata in M05 e valutare solo i residui G11 pertinenti all’output.
2. Economic Direction Advanced
3. eventuale amount firmato / direction field
4. Duration Advanced — giorni / settimane
5. sufficienza dati reali per report iniziali
6. eventuale consolidamento Preview / Input Analysis per evitare output fuorvianti

Stato attuale:

- Core Event System funzionante
- input/parsing stabilizzati
- matching stabilizzato a primo livello
- type classification base completata
- project/entity creation controllata completata
- command intent base completato
- input_analysis_result operativo come fonte UI controllata per gli Hidden principali
- linting Retool: fotografia storica azzerata; inventario Q2 46/46 documentato nel checkpoint mobile/linting del 18 novembre, non nuova attestazione LIVE o azzeramento corrente
- documentation architecture audit completato
- fonti canoniche consolidate
- Session Boot Matrix consolidata

Residui non bloccanti ma rilevanti:

- preview ancora layer ibrido
- label “Importo” su durata risolta
- flash residui digitazione/cambio schermata classificati come G29 in osservazione
- `button_input_confirm.Disabled` combina `readiness.canConfirm`, `confirm_event.isFetching`, validità dei token anagrafici e `t2_form.invalid`. Le guardie finali risiedono in `confirm_event`
- save readiness completa non centralizzata
- match generico salvabile / auto-select confidence risolto a primo livello in G22
- status OK / Da verificare da riallineare semanticamente
- notice “Manca progetto / Manca entità” da rivalutare lato Preview/UX
- residuo UX edit command-like: in edit mode Sintesi / Suggerimenti / Dati evento possono restare visibili con command riconosciuto
- ui_visibility_state ancora presente fisicamente
- Input Analysis Model completo non implementato
- guided mode completa project/entity non implementata; Editor Base limitato realizzato e collaudato in N16, con consolidamento A4 pubblicato il 2 novembre 2026
- data structure / entity hierarchy policy completata, implementazione guided mode non attiva
- output / KPI / dashboard non attivi

Regola:

I residui sopra orientano la qualifica nei mandati pertinenti. Per la sequenza corrente e i criteri di uscita vale la [Road to Core v1.0](#road-to-core-v10).

------------------------------------------------
CHANGELOG
------------------------------------------------

v30 — 2026-11-02

- recepiti esiti tecnico-funzionali N16/A1–A3 e R03, senza riaprire collaudi
- riallineati G11 e M04: Editor Base realizzato ma macro-milestone ancora PARZIALE, Core 35% invariato
- tracciati rischio omonimie concorrenti accettato e stato ancora read-only, senza nuova priorità automatica

v29 — 2026-10-28

- riconosciuto PASS tecnico trasferito della tranche referenziale P1-01 del nodo 14
- aggiornata evidenza M04 mantenendo PARZIALE, peso 7% e residui G11/duplicati
- baseline v1.0 e pesi invariati, nessun nuovo PASS o incremento percentuale
- raccordato il nodo attivo alla preparazione documentale; nessuna applicazione/pubblicazione o nuova priorità attestata

v28 — 2026-10-28

- approvata dalla Regia la baseline LOGOS Core Global Completion v1.0 con 15 milestone pesate (100%)
- qualificati 6 PASS storici: M01, M02, M03, M08, M09, M11, per 35 punti candidati
- distinti 18 punti parziali, 43 mancanti e 4 non determinabili come PASS
- esplicitati criteri dati, verifiche VF, dipendenze e separazione anti-doppio conteggio
- recepimento e 35% ufficiale condizionati a verifica postimage e pubblicazione manuale; nessuna modifica applicativa

v27 — 2026-10-28

- raccordati requisiti CF-01–CF-08, verifiche VF e dipendenze esistenti
- distinta la matrice requisiti dalla futura baseline di milestone e pesi
- richiamato il report globale a ogni checkpoint conclusivo di sviluppo
- preservati backlog, sequenza e gate; nessuna implementazione/pubblicazione attestata

v26 — 2026-10-28

- recepite dipendenze P0/P1/P2 post-hardening preservando sequenza e backlog
- distinti lifecycle concluso, gate fonte/snapshot e contratto dati candidato
- release/replica definitive rinviate al completamento necessario del Core
- nessun nuovo nodo funzionale, implementazione o pubblicazione attestati

v01 — 2026-04-02

- Creazione roadmap separata dalla Regia
- Definizione sequenza operativa vincolante
- Allineamento con audit e stato reale sistema

v03 — 2026-04-24

- completamento STEP 3.5 (Structure Stabilization)
- eliminazione loop reattivo
- introduzione parsing controllato
- unificazione parsing (single source of truth)
- stabilizzazione UX input
- chiusura dipendenza STEP 4 da stabilizzazione
- apertura transizione verso ENGINE BASE

v04 — 2026-04-30

- completamento STEP 6.1 — ENGINE BASE / NORMALIZATION LAYER BASE
- introduzione normalizzazione amount base
- introduzione normalizzazione unit base
- supporto formato numerico italiano
- gestione numeri senza unità
- rimozione parsing legacy da button_input_confirm
- validazione insert/update con ui_state.parsed
- fix refresh lista eventi dopo update
- apertura nodo consigliato PREVIEW ALIGNMENT BASE
- definizione candidati futuri: Duration Normalization, Type Classification Base, Match Engine Unification
- confermato blocco verso OUTPUT fino a dati più coerenti

v05 — 2026-04-30

- completamento PREVIEW ALIGNMENT BASE
- formattazione italiana amount in preview
- euro visualizzato con due decimali
- grouping migliaia visuale
- unità tempo visualizzate coerentemente
- label cleaning preview aggiornato
- risolto bug "minuti" → "uti"
- separatore data/descrizione uniformato
- highlight locale reso unit-safe
- nessuna modifica a parser, DB, matching o save flow
- aggiornamento fase attiva consigliata a STEP 6.2 — DURATION NORMALIZATION
- mantenuto blocco verso OUTPUT fino a duration/type/matching

v06 — 2026-04-30

- completamento STEP 6.2 — ENGINE BASE / DURATION NORMALIZATION
- definita unità canonica durata in minuti
- amount tempo salvato come totale minuti
- unit tempo salvata come "minuti"
- raw_input preservato
- 1 ora → 60 minuti
- 1,5 ore → 90 minuti
- 1 ora e 15 minuti → 75 minuti
- 2h30 → 150 minuti
- 2 ore 30 → 150 minuti
- 90 minuti → 90 minuti
- giorni/settimane riconosciuti come ambigui ma non convertiti
- preview aggiornata con forma umana della durata
- introdotto hint “Normalizzato: X minuti”
- introdotto hint durata ambigua
- insert/update validati runtime
- regressioni euro/date/numeri semantici superate
- nessuna modifica DB
- nessuna modifica matching
- nessuna type classification
- aggiornamento fase attiva consigliata a STEP 6.3 — TYPE CLASSIFICATION BASE
- mantenuto blocco verso OUTPUT fino a type/matching/data quality

v07 — 2026-05-01

- completamento STEP 6.3 — ENGINE BASE / TYPE CLASSIFICATION BASE
- select1 allineato a ui_state.parsed.unit
- parsed.unit = minuti → Tempo
- euro + keyword controllate di uscita → Spesa
- euro + keyword controllate di entrata → Incasso
- euro senza direzione chiara → Evento
- segnali economici contrastanti → Evento
- scelta manuale utente preservata
- type aggiunto al payload di button_input_confirm
- insert_event salva events.type
- update_event aggiorna events.type
- override manuale validato su Spesa / Incasso
- reset/stale value verificato
- type persistito in DB
- nessuna modifica schema DB
- nessuna modifica parser
- nessuna modifica matching
- nessun refactor preview
- nessun output/KPI anticipato
- linting Retool residuo registrato come anomalia non bloccante
- aggiornamento fase attiva consigliata a STEP 6.4 — MATCH ENGINE UNIFICATION
- mantenuto blocco verso OUTPUT fino a matching/data quality/report readiness

v08 — 2026-05-02

- completamento STEP 6.4 — MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL
- project_state aggiornato come fonte minima matching project
- entity_state aggiornato come fonte minima matching entity
- aggiunti output matching:
  - matches
  - count
  - hasMatch
  - isAmbiguous
  - singleMatch
  - moreSpecificMatches
  - hasMoreSpecificMatches
- select_project allineato a project_state.data.singleMatch
- select_entity allineato a entity_state.data.singleMatch
- trigger_parse_debounced aggiorna parse_input_controlled + project_state + entity_state
- btn_edit aggiorna parse_input_controlled + project_state + entity_state
- match state live in create flow
- match state live in edit flow
- preview hint ambiguità allineati a isAmbiguous
- preview highlight alimentato da matches
- detection locale preview rimossa come fonte decisionale matching
- confirm guard basata su ambiguità non risolta
- ambiguità risolta manualmente non blocca salvataggio
- nessun match non blocca salvataggio
- priority match minimo implementato
- ristrutturazione bagno → Ristrutturazione Bagno
- casa mare → Casa Mare
- villa 2 → Villa 2
- hint informativo match più specifici introdotto
- bug €500 nella label preview risolto
- linting project_state/entity_state ripuliti
- linting residui edit_mode/editing_event mantenuti come nodo futuro
- nessuna modifica DB
- nessuna modifica parser
- nessuna modifica type classification
- nessuna modifica duration normalization
- nessun output/KPI anticipato
- aggiornamento fase attiva consigliata a NEXT NODE da definire dopo aggiornamento documentale
- mantenuto blocco verso OUTPUT fino a data structure / economic direction / report readiness

v09 — 2026-05-02

- completamento UX / CLEANUP MICRO-BATCH POST MATCH ENGINE
- aggiunto pulsante Annulla in edit mode
- Annulla modifica senza update_event
- reset edit_mode / editing_event / input / select / ui_state.parsed
- fix doppia visibilità input/lista dopo Annulla
- aggiunta barra ricerca lista eventi
- filtro client-side su eventi NEW
- ricerca su raw_input / type / status / project / entity
- corretta label creato/modificato nella lista eventi
- normalizzazione robusta created_at / updated_at
- marcatore leggero per eventi modificati
- aggiunto no-op edit guard in button_input_confirm
- edit senza modifiche reali non aggiorna updated_at
- fix UI state per nuovo input da lista eventi
- create flow validato
- edit flow validato
- annulla modifica validato
- search/filter lista validato
- WRITTEN / ERROR validati
- regressione match/type/duration validata
- DB invariato
- parser invariato
- Match Engine invariato
- Type Classification invariata
- Duration Normalization invariata
- linting edit_mode/editing_event ancora residui non bloccanti
- aggiornamento fase attiva consigliata a NEXT NODE da definire dopo chiusura aggiornamento documentale minimo
- mantenuto blocco verso OUTPUT fino a data structure / economic direction / report readiness

v10 — 2026-05-03

- completamento LINTING / STATE HELPER CLEANUP
- risolto linting Retool edit_mode: 'value' is not defined
- risolto linting Retool editing_event: 'value' is not defined
- rimossa dipendenza da additionalScope { value } per edit_mode / editing_event
- introdotto passaggio controllato tramite window.__logos_edit_mode_value
- introdotto passaggio controllato tramite window.__logos_editing_event_value
- edit_mode ora legge valore tecnico da window.__logos_edit_mode_value
- editing_event ora legge valore tecnico da window.__logos_editing_event_value
- gli helper cancellano la chiave window dopo la lettura
- aggiornato btn_edit
- aggiornato btn_cancel_edit
- aggiornato button_input_confirm nel ramo no-op edit guard
- aggiornato button_input_confirm nel reset finale dopo salvataggio reale
- editing_event azzerato anche dopo update reale completato
- create flow validato
- edit flow validato
- annulla modifica validato
- edit senza modifiche reali validato
- edit con modifica reale validato
- updated_at / label creato-modificato validati
- WRITTEN / ERROR validati
- DB invariato
- parser invariato
- Match Engine invariato
- Type Classification invariata
- Duration Normalization invariata
- preview invariata
- lista eventi invariata
- nessun output/KPI anticipato
- aggiornamento fase attiva consigliata a NEXT NODE POST LINTING CLEANUP DA DEFINIRE
- mantenuto blocco verso OUTPUT fino a project/entity create suggestion / data structure / economic direction / report readiness

v11 — 2026-05-07

- completamento PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
- introdotto create_suggestion_state
- introdotte variabili project_create_inline_open / project_create_suggestion_dismissed
- introdotte variabili entity_create_inline_open / entity_create_suggestion_dismissed
- introdotte query insert_project / insert_entity
- introdotto container suggestion inline
- introdotti micro-editor project/entity
- introdotto bottone Ignora globale
- introdotti bottoni Annulla contestuali
- creazione project inline validata su DB reale
- creazione entity inline validata su DB reale
- select_project valorizzata dopo creazione project
- select_entity valorizzata dopo creazione entity
- evento non salvato automaticamente dopo creazione project/entity
- evento salvato manualmente con project_id/entity_id corretti
- project/entity mancanti non bloccano salvataggio
- project/entity ambigui bloccano salvataggio finché non risolti manualmente
- entity autofill controlled minimal implementato
- flow combinato project + entity validato
- no-match generico salvabile validato
- edit/no-op non regressivo validato
- command intent registrato come nodo futuro
- UX cleanup suggestion container registrato come nodo futuro
- direzione LOGOS Core modulare riconfermata
- istanze ASPRI / ADEXIMA / MaurizioLab confermate come derivate future del core
- aggiornamento fase attiva consigliata a NEXT NODE POST PROJECT / ENTITY CREATE SUGGESTION DA DEFINIRE
- mantenuto blocco verso OUTPUT fino a data structure / economic direction / report readiness

v12 — 2026-05-09

- completamento UX MOBILE COHERENCE PASS
- Home mobile rifinita
- card Esempi resa coerente
- Azioni rapide rifinite e predisposte
- Events list mobile rifinita
- Feedback mobile stabilizzato
- feedback_summary introdotto in ui_state
- handle_event_success disabilitato come gestore UI post-save
- success handler UI rimossi da insert_event / update_event
- button_input_confirm centralizza feedback e routing post-save
- insert reale → feedback 1800 ms → Home
- update reale → feedback 1800 ms → Lista eventi
- no-op edit → Lista eventi immediata senza update_event
- cancel create/input → Home
- cancel edit → Lista eventi
- Navigation dock Home / Eventi / Dashboard introdotta
- Dashboard presente ma disabilitata
- nav contestuale visibile in Home vuota e Events list
- nav nascosta durante input attivo e feedback
- Dati evento compattati con label inline nelle select
- Icon add-ons Retool introdotti nei pulsanti reali
- font-size input/select portato a 16px per Safari iOS
- zoom automatico iOS Safari risolto
- select mobile validate sia in digitazione sia in dropdown
- validazione reale su iPhone 13 Safari completata
- UX cleanup suggestion container non è più candidato immediato
- Command Intent / Data Structure / Economic Direction restano candidati principali
- Dashboard resta non attiva nonostante predisposizione in nav
- DB invariato
- parser invariato
- matching invariato
- create_suggestion_state invariato
- type classification invariata
- duration normalization invariata
- nessun output/KPI anticipato
- aggiornamento fase attiva consigliata a NEXT NODE POST UX MOBILE COHERENCE PASS DA DEFINIRE

v13 — 2026-05-13

- completamento COMMAND INTENT — CREATE PROJECT / ENTITY
- introdotto command_intent_state come query Retool page-level
- gestito comando generico “crea”
- gestito create project incompleto
- gestito create project completo
- gestito create entity incompleto
- gestito create entity completo
- gestiti sinonimi base crea / aggiungi / inserisci / nuovo / nuova
- comandi puri esclusi dal salvataggio evento
- container_command_intent introdotto dentro container_input
- UI mobile Command Intent rifinita
- btn_command_create_project collegato a insert_project esistente
- btn_command_create_entity collegato a insert_entity esistente
- btn_command_go_events collegato alla lista eventi
- elementi già presenti riconosciuti e non duplicati
- “crea progetto villa” validato come elemento già presente
- “modifica evento” gestito come guida non operativa
- nessun edit flow alternativo introdotto
- feedback_mode introdotto in ui_state
- feedback project_created implementato
- feedback entity_created implementato
- feedback evento ordinario preservato
- feedback_resume adattato a Evento / Progetto / Entità
- ritorno Home automatico dopo feedback project/entity validato
- evento normale non regressivo validato
- edit evento reale non regressivo validato
- edit no-op / annulla modifica non regressivi validati
- DB invariato
- parser invariato
- matching invariato
- create_suggestion_state invariato
- type classification invariata
- duration normalization invariata
- nessun output/KPI anticipato
- roadmap aggiornata post Command Intent
- Command Intent rimosso dai candidati futuri immediati
- aggiunti candidati INPUT RENDERING STABILITY / CONTAINER STRUCTURE
- aggiunto candidato INPUT ANALYSIS MODEL / SINGLE INTERPRETATION LAYER
- PREVIEW MODEL / HINT STATE CONSOLIDATION promosso tra candidati principali
- confermato blocco verso OUTPUT fino a data structure / economic direction / report readiness

v14 — 2026-05-18

- completamento UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
- integrato esito CHECKPOINT — INPUT RENDERING STABILITY / PRIORITY REVIEW
- integrato esito CHECKPOINT — UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
- introdotto ui_visibility_state come Transformer read-only
- introdotto ui_visibility_mode come Variable Retool
- ui_visibility_mode supporta empty / event / command
- trigger_parse_debounced aggiorna ui_visibility_mode
- introdotto window.__logos_visibility_run_id per evitare update stale da debounce
- classificazione locale event/command usata solo per visibilità UI
- ui_visibility_state non sostituisce parser, matching, command_intent_state o create_suggestion_state
- Hidden principali centralizzati:
  - container_command_intent
  - sintesi
  - container_association_suggestions
  - text_event_data_title
  - select1
  - select_project
  - select_entity
  - button_input_confirm
  - btn_cancel_edit
  - btn_cancel_input_home
  - container_input
- container_input stabilizzato tramite ui_visibility_state.isInputFlow
- container vuoto durante digitazione risolto
- flash input flow ridotto
- container_app_nav corretto usando input_home.value al posto di input_raw.value
- bottom bar flash risolto
- text_input_analysis_loading introdotto vicino all’input principale
- text_edit_mode_notice introdotto per chiarire edit mode
- edit mode prevale su command intent
- durante edit mode scrivere “crea” non apre Command Intent
- btn_command_create_project / btn_command_create_entity allineati nel timing del feedback
- feedback project/entity funzionante con micro-flash residuo
- test obbligatori 1–16 superati
- DB invariato
- parser invariato
- matching invariato
- create_suggestion_state invariato
- command_intent_state invariato
- preview content invariato
- button_input_confirm payload invariato
- insert_event / update_event invariati
- insert_project / insert_entity invariati
- Input Analysis Model completo non implementato
- Event Interpretation Engine non implementato
- residuo “modifica” generico non riconosciuto come guida edit documentato
- residuo micro-flash feedback project/entity documentato
- 5 linting Retool residui documentati
- INPUT RENDERING STABILITY / CONTAINER STRUCTURE rimosso dai candidati principali perché completato a primo livello tramite UI Readiness
- aggiunti candidati:
  - COMMAND INTENT — EDIT GUIDE GENERIC ALIAS
  - FEEDBACK MICRO-FLASH CLEANUP
  - LINTING / MINOR CLEANUP
  - CLEANUP OBSOLETE UI GUARDS / QUERY REDUCTION
- Dashboard resta non attiva
- istanze verticali restano non attive
- blocco verso OUTPUT confermato

v15 — 2026-05-20

- completamento PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
- introdotto preview_analysis_state come Transformer read-only
- preview_analysis_state raccoglie hint / warning / status / Da verificare / associazioni mancanti della Sintesi
- Sintesi aggiornata per leggere hint/status/missing association da preview_analysis_state
- layout Sintesi preservato
- UX mobile preservata
- DB invariato
- parser invariato
- matching invariato
- save flow invariato

- completamento INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC
- introdotto input_analysis_result come layer compositivo read-only
- input_analysis_result aggrega input / parsed / type / project / entity / suggestion / command / preview / readiness
- introdotta distinzione raw / selection / effective
- edit mode prevale su command intent
- command raw e command effective distinti
- project/entity raw match distinti da project/entity effective
- input_analysis_result non sostituisce matching, parser, select, suggestion, command o save flow

- completamento INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS
- input_analysis_result diventato fonte UI controllata parziale
- migrato sintesi.Hidden a input_analysis_result
- migrati text_event_data_title / select1 / select_project / select_entity Hidden a input_analysis_result
- migrato container_command_intent.Hidden a input_analysis_result
- migrato container_association_suggestions.Hidden a input_analysis_result
- micro-copy notice associazioni mancanti allineato alla presenza reale dei suggerimenti
- bug edit mode + input vuoto corretto
- Home idle container nascosti correttamente durante edit mode
- Dati evento / Sintesi / Conferma nascosti con edit input vuoto
- solo Annulla modifica resta visibile in edit input vuoto
- ui_visibility_state resta operativo e non deprecato
- container_input / loading / cancel / confirm restano fuori dalla migrazione corrente
- button_input_confirm payload invariato
- insert_event / update_event invariati
- select value/default logic invariata
- create_suggestion_state invariato
- command_intent_state invariato
- DB invariato
- linting Retool attuali saliti a 19 e registrati come debito tecnico
- prossimo nodo consigliato: INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
- nodo tecnico consigliato: LINTING / RETOOL QUERY SAFETY PASS
- Dashboard resta non attiva
- istanze verticali restano non attive
- blocco verso OUTPUT confermato

v16 — 2026-05-23

- completamento INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
- container_input.Hidden migrato a input_analysis_result.mode.effectiveIsInputFlow
- text_input_analysis_loading.Hidden migrato a input_analysis_result
- btn_cancel_edit.Hidden migrato a input_analysis_result
- btn_cancel_input_home.Hidden migrato a input_analysis_result
- introdotto canShowConfirm come flag visibility-only
- button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
- button_input_confirm.Disabled invariato
- button_input_confirm payload invariato
- rimossa dipendenza input_analysis_result → ui_visibility_state
- input_analysis_result non legge più ui_visibility_state
- nessun loop tra ui_visibility_state e input_analysis_result
- ui_visibility_mode confermato come latch leggero empty / event / command
- ui_visibility_state mantenuto come residuo tecnico deprecabile
- routing principale container_home / container_feedback / container_events_list confermato su ui_state.view
- test visibility migration superati su evento, command, edit, suggestion, confirm

- completamento LINTING / RETOOL QUERY SAFETY PASS
- linting Retool azzerati
- risolti misleading line break before "?" in input_analysis_result / preview_analysis_state / create_suggestion_state / command_intent_state
- sostituiti ternari multilinea ambigui con if / else
- eliminata query legacy typing_state
- eliminata query legacy handle_event_success
- Performance unused query risolta
- test post-rimozione query superati
- DB invariato
- parser invariato
- matching invariato
- command intent invariato nella logica funzionale
- suggestion invariata nella logica funzionale
- save flow invariato
- payload invariato
- flash residui digitazione/cambio schermata documentati come nodo futuro
- label “Importo” su durata documentata come nodo futuro
- policy match più specifici documentata come nodo futuro
- prossimo nodo candidato prioritario: DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION

v17 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicato Pacchetto B — Core Governance su 00_PROJECT_Roadmap
- Roadmap aggiornata da v16 a v17
- fase attiva aggiornata a DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION — IN CORSO
- documentato Pacchetto A come allineato, non ridotto
- documentato Pacchetto B come in corso
- ridotta duplicazione tecnica lunga nella Roadmap
- sostituito ROADMAP MASTER esteso con ROADMAP MASTER — SINTESI OPERATIVA
- mantenuti step completati con stato, risultato e fonte canonica
- ridotti dettagli implementativi già coperti dai documenti canonici
- aggiornata sezione NODO ATTIVO
- aggiornata sezione NODI CANDIDATI POST DOCUMENTATION AUDIT
- ridotto BLOCCO ATTUALE / VINCOLO DI AVANZAMENTO
- confermato blocco verso STEP 7 — OUTPUT
- confermato divieto di anticipare Dashboard/KPI/reportistica/istanze verticali
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System
  - 02_LOGOS_Match_Engine
  - 03_LOGOS_Event_Lifecycle
  - 04_LOGOS_Retool_Architecture
  - 05_LOGOS_Database_Schema
  - 06_LOGOS_View_Preview_System
  - LOGOS_RETOOL_RUNTIME_REAL
  - LOGOS_SUPABASE_RUNTIME_REAL
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica preview
- nessuna modifica save flow
- nessuna modifica payload
- nessuna anticipazione output / KPI / dashboard

v18 — 2026-05-25

- aggiornamento finale post DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- Roadmap aggiornata da v17 a v18
- nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION registrato come COMPLETATO
- registrato completamento Pacchetto A — Allineamento alto / Lifecycle / Supabase
- registrato completamento Pacchetto B — Core Governance
- registrato completamento Pacchetto C — Documenti tecnici canonici
- registrato completamento Pacchetto D — LOGOS_RETOOL_RUNTIME_REAL / Runtime Manifest Normalization
- registrato aggiornamento 00_PROJECT_KERNEL_MANIFEST a v03
- registrato completamento controllo finale / stress test documentale
- confermato Principio Fonti Canoniche
- confermata Session Boot Matrix
- confermata regola aggiornamenti futuri
- rimossa DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION dai nodi candidati attivi
- aggiornata transizione verso PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT come prossimo nodo operativo consigliato
- chiarito che il prossimo nodo deve restare micro-nodo UX/semantico
- confermato blocco verso STEP 7 — OUTPUT
- confermato divieto di anticipare Dashboard/KPI/reportistica/istanze verticali
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica preview
- nessuna modifica save flow
- nessuna modifica payload
- nessuna anticipazione output / KPI / dashboard

v19 — 2026-05-26

- aggiornamento post PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT
- Roadmap aggiornata da v18 a v19
- nodo PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT registrato come COMPLETATO
- G36 registrato come integrato
- rimossa PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT dai nodi candidati attivi
- registrata risoluzione della label “Importo” su durata
- registrata riga valore Sintesi semanticamente allineata:
  - euro → Importo
  - ore / minuti → Durata
  - fallback non riconosciuto → Valore
- confermato che la modifica è solo visuale / micro-copy
- confermato parser invariato
- confermata duration normalization invariata
- confermata type classification invariata
- confermato matching invariato
- confermato input_analysis_result invariato
- confermato preview_analysis_state invariato
- confermato button_input_confirm invariato
- confermato payload invariato
- confermato save flow invariato
- confermato DB invariato
- aggiornato prossimo nodo operativo consigliato a INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION
- confermato che il prossimo nodo deve restare micro-nodo UX / visibility
- nessuna anticipazione Button Confirm Readiness Alignment
- nessuna anticipazione Preview Model / Hint State Consolidation
- nessuna anticipazione cleanup ui_visibility_state
- nessuna anticipazione output / KPI / dashboard

v20 — 2026-06-01

- aggiornamento post INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION e BUTTON CONFIRM READINESS ALIGNMENT
- Roadmap aggiornata da v19 a v20
- registrato completamento INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION
- G29 classificato come residuo UX minore accettabile / in osservazione
- confermato che G29 non ha mantenuto modifiche runtime definitive
- registrato completamento BUTTON CONFIRM READINESS ALIGNMENT
- G33 registrato come completato
- button_input_confirm.Disabled aggiornato
- Disabled ora legge solo project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo matches.length > 1 dalla guard Disabled
- confermato button_input_confirm.Hidden invariato
- confermato canShowConfirm come visibility-only
- confermato canConfirm come readiness funzionale distinta
- confermato button_input_confirm.Disabled come guard funzionale separata
- confermato button_input_confirm.Disabled non migrato dentro input_analysis_result
- confermato input_analysis_result invariato
- confermato button_input_confirm payload invariato
- confermati insert_event / update_event invariati
- confermato save flow invariato
- confermato parser invariato
- confermata normalization invariata
- confermata duration normalization invariata
- confermata type classification invariata
- confermato matching invariato nella logica funzionale
- confermati project_state/entity_state come fonti matching
- confermati select_project/select_entity come fonti salvabili finali
- confermato command_intent_state invariato
- confermato create_suggestion_state invariato
- confermato preview_analysis_state invariato
- confermato DB invariato
- confermato Supabase invariato
- rilevato fuori nodo rischio match generico / auto-select confidence
- caso osservato: 20 euro villa sierri → select_project = Villa + suggerimento nuovo progetto Villa Sierri
- deciso di assorbire il tema in G22 Project Create Suggestion — Match Present / User Override / Auto-select Confidence
- aggiornato prossimo nodo consigliato a G22
- G10A mantenuto come macro-gap futuro, da aprire solo se G22 richiede evoluzione ampia
- aggiornata sequenza candidati per evitare loop tra G22, Match Engine Advanced e select contextual filtering
- nessun nuovo gap autonomo creato
- nessuna anticipazione Input Analysis Model completo
- nessuna anticipazione dashboard / KPI / output

v21 — 2026-06-04

- aggiornamento post PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE
- Roadmap aggiornata da v20 a v21
- G22 registrato come COMPLETATO
- caso guida 20 euro villa sierri risolto
- match presente + suggestion extension consolidato
- create_suggestion_state.requiresUserOverride registrato
- preview_analysis_state warning G22 registrato
- Da verificare e Suggerimenti associazione separati semanticamente
- confermato che G22 non blocca Conferma
- confermato che suggestion ignorata non blocca salvataggio
- confermato button_input_confirm.Disabled invariato
- confermato payload invariato
- confermato save flow invariato
- confermato DB invariato
- confermato Supabase invariato
- confermato che G10A non è necessario per il caso G22
- G22 rimosso dai nodi candidati immediati
- G10A mantenuto come nodo futuro solo per ranking/fuzzy/alias/confidence avanzata reale
- registrati residui post G22:
  - Status Semantics Alignment
  - Preview / Missing Association Notice Cleanup
  - Icon System / Mobile Polish Finale
- aggiornato prossimo nodo consigliato a STATUS SEMANTICS ALIGNMENT
- aggiunto nodo alternativo PREVIEW / MISSING ASSOCIATION NOTICE CLEANUP
- aggiornata lista nodi candidati post G22
- confermato blocco verso dashboard / KPI / output
- confermato divieto di anticipare istanze verticali

v22 — 2026-06-15

- aggiornamento post INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
- Roadmap aggiornata da v21 a v22
- nodo Input Context Consistency registrato come COMPLETATO
- G21 registrato come integrato parziale per il confine command/edit/suggestion
- G30 registrato come integrato base
- modifica / correggi / cambia riconosciuti come edit_generic_help
- create flow protetto da eventi impropri su alias generici
- edit flow protetto da update_event impropri su command riconosciuti
- command create project/entity bloccati funzionalmente durante edit mode
- button_input_confirm aggiornato con EDIT MODE COMMAND GUARD locale
- text_edit_mode_notice aggiornato con guidance contestuale
- input_analysis_result rollbackato alla base stabile
- confermato button_input_confirm.Disabled invariato
- confermato payload invariato
- confermati insert_event / update_event invariati
- confermato save flow invariato
- confermato DB invariato
- confermato Supabase invariato
- G22 20 euro villa sierri rivalidato non regressivo
- linting Retool 0
- registrato G39 Edit Mode Command-like Visual Residue come residuo UX accettato
- rimosso COMMAND INTENT — EDIT MODE GUIDANCE / GENERIC ALIAS dai candidati immediati
- aggiunto EDIT MODE COMMAND-LIKE VISUAL RESIDUE come candidato non prioritario
- aggiornata lista nodi candidati post Input Context Consistency
- confermato prossimo nodo consigliato: STATUS SEMANTICS ALIGNMENT
- confermato nodo alternativo: PREVIEW / MISSING ASSOCIATION NOTICE CLEANUP
- confermato che G10A non va usato per residui command/edit visuali
- confermato blocco verso dashboard / KPI / output
- confermato divieto di anticipare istanze verticali
- nessuna anticipazione Input Analysis Model completo
- nessuna anticipazione Match Engine Advanced

v23 — 2026-06-23

- aggiornamento post DATA STRUCTURE / ENTITY HIERARCHY — CONTROLLED AS-IS + DECISION MODEL
- Roadmap aggiornata da v22 a v23
- nodo Data Structure / Entity Hierarchy registrato come completato a livello policy decisionale
- analizzati export Supabase reali:
  - projects
  - entities
  - events
  - system_logs
- confermato che il DB attuale è sufficiente per preparare policy senza migrazione immediata
- confermato schema DB invariato
- confermato Retool runtime invariato
- confermato save flow invariato
- confermato payload invariato
- confermato parser invariato
- confermato Match Engine invariato
- confermato command_intent_state invariato
- confermato input_analysis_result invariato
- consolidata distinzione project/entity:
  - project = contenitore operativo
  - entity = soggetto coinvolto
- consolidato type come natura dell'oggetto, non ruolo occasionale
- consolidata policy DB value tecnico in inglese + label UI italiana
- parent_project_id / parent_entity_id classificati come capacità dormienti future
- parent definito come gerarchia stabile, non alias o duplicato
- metadata confermato come capacità strategica futura guidata
- metadata non da valorizzare tramite input evento rapido
- duplicati da prevenire tramite alert/warning futuri
- merge duplicati non automatico e non immediato
- alias confermato come futuro modello dedicato
- Data Hygiene rimandata a fine sviluppo core / pre-analisi dati
- consolidato principio LOGOS vertical-ready, non vertical-hardcoded
- confermato che ASPRI / ADEXIMA / MaurizioLab restano istanze future e non nodi da anticipare
- aggiornato STEP 5 DATA STRUCTURE a PARZIALMENTE AVVIATO — POLICY DECISION MODEL COMPLETATO / IMPLEMENTAZIONE NON ATTIVA
- aggiornato prossimo nodo consigliato a PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE
- guided mode completa non autorizzata come nodo monolitico
- STATUS SEMANTICS ALIGNMENT mantenuto come nodo alternativo valido ma non più prioritario strategico
- confermato blocco verso dashboard / KPI / output
- nessuna anticipazione Match Engine Advanced
- nessuna anticipazione alias/fuzzy/merge/data hygiene

v24 — 2026-09-30

- aggiornamento documentale REENTRY / STATE RECONSTRUCTION
- assorbito esito PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE: readiness completata; input libero assistito distinto da guided mode completa
- registrato GO storico per Editor Base limitato e NO-GO guided event mode completa
- registrato PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT come chat aperta ma mai implementata né testata
- preservata distinzione tra codice proposto e runtime attivo
- prossimo nodo da definire e confermare con l'utente dopo l'allineamento; nessuna apertura automatica dell'Editor Base
- documentazione runtime distinta da verifica live, non effettuata in questo ciclo
- nessuna modifica Retool, Supabase, schema DB, parser, matching, preview, payload o save flow in questo ciclo
- Database Schema v11 e runtime manifest preservati
- checkpoint Data Structure già assorbito / archiviabile; checkpoint Readiness conservato come riferimento storico dopo assorbimento delle decisioni
- file consegnati per recepimento locale; scrittura GitHub via integrazione bloccata con errore 403, nessuna modifica remota eseguita
- storico revisioni precedente preservato integralmente

v25 — 2026-10-15: allineamento del solo richiamo alle fonti/copie/checkpoint; sequenza prodotto, gap e priorita' invariati.


v31 — 2026-11-02 — Revisione documentale N16/A4 — lotto completo per review.

- Revisione della preimage locale confermata dall'utente, inclusi i delta non
  approvati del primo lotto; nessuna loro approvazione implicita.
- Riconciliate le affermazioni operative pertinenti a N16 e qualificato lo
  storico; preservati i contenuti estranei al mandato e le revisioni anteriori.
- Preservati A1 PASS, A2 PASS circoscritto, A3 8/8, A4 aperto, Core 35% e M04 PARZIALE.
- Preparazione per review: nessuna copia/Apply, nuova verifica live,
  pubblicazione o completamento definitivo A4 attestati.

v32 — 2026-11-09 — Preparazione documentale N18/DOC-01, non ancora copiata o pubblicata. Revisione R04: riconciliazione integrale delle sezioni preesistenti e dei rinvii, con matrice dedicata; copertura tecnica N18 e Source Coverage R03 preservate.

- Aggiornata evidenza M04 della creazione canonica N18, conservati PASS N16/A4 e decisioni N17 nei propri limiti.
- Cinque INSERT N18 e nessun auto-save evento; R1/R2, concorrenza, stato Editor e UX-06 non attuati; nessuna modifica della sequenza.
- Core 35% → 35%, M04 PARZIALE; nessuna nuova milestone.

v33 — 2026-11-12 — N20/DOC-01, candidato PREPARE. Raccordo corrente e mandato DOC-01 aggiornati, evidenza M04 corretta nella matrice senza ricalcolo di pesi o priorità.

v34 — 2026-11-15 — N21, candidato PREPARE documentale. Contratto e prove nel raccordo N21 in apertura. Copia, verifica documentale assistita e pubblicazione Git pendenti.

v35 — 2026-11-16 — N21/DOC PREPARE R03: aggiornate evidenze M03/M04 e CF-02/VF-02 nel registro di milestone, pesi e scope invariati.


v36 — 2026-11-20 — Q2/STEP 4 PREPARE documentale finale: contratti correnti inline, sorgenti/configurazioni di competenza e rinvii riconciliati; storia preservata. Nessuna propria copia/Apply o pubblicazione attestata.


v37 — 2026-11-21 — M04-Q4, candidata PREPARE per review: PASS tecnico-funzionale CF-02/VF-02 e misura 35% → 42% subordinata al consolidamento; residui e snapshot storici preservati. Nessuna propria copia, verifica documentale assistita, commit/push o pubblicazione attestata.

v38 — 2026-11-27 — Matrice v1.0 e raccordi allineati alla pubblicazione Q4. Registrata la tranche M05/T1 e preservati criteri, pesi e dipendenze. La revisione R02 rettifica anche i raccordi interni interessati.

v39 — 2026-11-29 — Road to Core v1.0, sequenza indicativa, dipendenze, stime, criteri anti-loop e gate BI. Riconciliata la pubblicazione pregressa M05/T1 R02. M05/T2 da confermare, matrice e pesi v1.0 preservati. Riconciliati STEP 7, vincoli, backlog e politica di aggiornamento con il gate BI.

v40 — 2026-12-01 — Registrati conferma e blocco M05/T2, stato parziale della milestone, criteri AL approvati e gate di ripresa. Pesi e baseline v1.0 preservati.

v41 — 2026-12-07 — Consolidamento M05/T2. Sequenza e dipendenze, raccordo corrente, riga M05 e ripresa nel corpo. PASS limitato alle prove UAT acquisite. Consolidamento definitivo delle fonti T2 nella stessa versione candidata.

v42 — 2026-12-07 — Registrati chiusura e pubblicazione verificata M05/T2, con esiti e residui qualificati. M05 resta aperta, T3 richiede un mandato separato e pesi e baseline restano invariati.

v43 — 2026-12-15 — Allineati tranche 02/14, matrice M05 e residuo D-M05-04 al PASS integrato T3, a pesi invariati.

v44 — 2026-12-20 — Recepiti pubblicazione T3 e PASS T4 nella fase A, nelle dipendenze e nelle matrici. Distinta la futura accettazione M05, senza variazioni di peso.

v45 — 2026-12-21 — Accettata M05 per CF-03. Aggiornati tranche 04/14, dipendenze e matrice a 52/100 con 8 PASS su 15. Pesi invariati.

v46 — 2026-12-26 — Registrata la tranche 05/14 e aggiornata la matrice a 9 PASS, 60 punti e 40 residui. Pesi e obiettivi invariati.

v47 — 2026-12-29 — Aggiornate sequenza, matrice e dipendenze per T1. Conservati pesi e gate di M10/T2.

v48 — 2027-01-01 — Aggiornate tranche 07/14, matrice e dipendenze P1-04. M10 vale 9 punti, Core 69/100.
