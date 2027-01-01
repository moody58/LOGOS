# 00_PROJECT_System
Versione: v25

DATA: 2027-01-01

## Economia e tempo

M06 definisce un contratto comune alle istanze. Ogni Event conserva il testo di origine e al massimo una misura. La direzione dipende dal tipo. L’Operation resta il significato di `reference_id`.

| Fase | Responsabilità |
| --- | --- |
| Input | L’utente descrive il fatto e può correggere un NEW. Il testo resta distinto dalla sua interpretazione. |
| Riconoscimento | Il parser identifica alternative, direzione, data e possibili ambiguità. Un conteggio di clienti non diventa una durata. |
| Normalizzazione | Il risolutore confronta i campi con la preimage, rispetta la scelta manuale e segnala le altre misure da registrare separatamente. |
| Persistenza | Spesa e Incasso usano euro positivi fino a quattro decimali, Tempo minuti interi positivi. Evento è informativo. Una bozza può essere incompleta. Il database controlla la transizione a WRITTEN. |
| Presentazione | La Sintesi rende visibili data civile, anno, inferenze e arrotondamenti. Nei calcoli separare le unità, sommare prima di formattare e tenere fuori dai periodi le date assenti. |

Il fatto ha una data distinta dai timestamp tecnici. La proposta di oggi in Europe/Rome vale solo in creazione. M06 non introduce quote implicite per ruolo o proiezioni operative. Le rettifiche seguono M10. [Input](../01_RUNTIME_LOGOS/01_LOGOS_Input_System.md#misura-e-data) · [Ciclo di vita](../01_RUNTIME_LOGOS/03_LOGOS_Event_Lifecycle.md#conferma-m06)

## Partecipazioni nel Core universale

D-M05-03 aggiunge a Event, Operation e Project zero o più coppie esplicite Entity e ruolo. Il significato dipende dall’ambito. La partecipazione diretta al Project descrive il contenitore anche senza un suo evento. Un’Operation può avere partecipanti già con l’ancora, prima degli incassi. L’Event registra le attribuzioni del fatto senza ereditare quelle correnti dei contenitori. Nessuna propagazione o riclassificazione delle FK primarie, di Entity.type, del parent o dell’efficacia economica.

Il Core distingue la prenotazione dall’incasso. Ogni Operation persiste con almeno un Event, anche senza importo. Un Event può riferirsi a una sola Operation o restare senza legame. Le correlazioni sono esplicite, senza backfill. Il sistema protegge l’ultima ancora. Nella [prova D05](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#riscontri-d-m05-05) il cambio di partecipante sull’Operation lascia invariati primaria e ruolo del versamento NEW. Contabilizzazione definitiva e regole settoriali restano fuori dalla prova. Escludere fixture e ruoli sintetici dalle derivazioni.

Il catalogo è configurabile in amministrazione. L’applicazione usa ruoli abilitati su richiesta. ASPRI e ADEXIMA restano future istanze derivate, senza ruoli precostituiti nel Core. L’utente espande la sezione solo quando serve. `confirm_event` governa anche le modifiche alle sole coppie Event. Le modifiche correnti di Project e Operation esistenti hanno comandi autonomi circoscritti al rispettivo oggetto.

[Schema e storico](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#partecipazioni-con-ruolo) · [Architettura della Draft](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md#partecipazioni-nella-draft) · [Stato](00_PROJECT_State.md)

## Raccordo corrente — Core e gerarchie stabili

M04 è PASS qualificato per CF-02/VF-02, con consolidamento pubblicato. Con M05 il Core ha raggiunto il 52%, con M06 il 60% e con M10 il 69% sulla baseline v1.0. [State](00_PROJECT_State.md) e [Roadmap](00_PROJECT_Roadmap.md) governano stato ed esiti. [commit M04-Q4](https://github.com/moody58/LOGOS/commit/3a52a33782e8bedad09ae81530f7680ba1806b22)

Il layer Anagrafiche ora gestisce le gerarchie stabili previste da D-M05-01. G11 resta INTEGRATO PARZIALE. M05 ha superato l’accettazione complessiva CF-03 e VF-03/04/06. Identità e correlazione D-M05-02/05/06 hanno PASS funzionale nel perimetro UAT T2 e PASS documentale assistito 12/12. Consolidamento pubblicato e verificato, con pulizia Workspace completata. D-M05-03 ha superato R01 in Draft e il consolidamento documentale T3 è pubblicato. D-M05-04 ha ottenuto il PASS tecnico-funzionale con il riuso delle partecipazioni T3 nel caso rappresentativo di VF-06. Il PASS funzionale T1 riguarda SQL R02 installato e Retool in Draft. [Stato e commit T2](00_PROJECT_State.md#m05t2--pass-funzionale-e-consolidamento-pubblicato) · [Checkpoint M05/T1](https://chatgpt.com/library?file_id=libfile_fa071b6c4364819186fe70fba1d73e28&account_id=personal)

R-A2-01, G35, R2 Dirty e N22 restano distinti. Release, replica e integrazioni avanzate mantengono i propri gate.

## Nota editoriale Q2 — snapshot del 20 novembre 2026

Rettifica editoriale STEP 4 del 20 novembre 2026, PREPARE della medesima versione non pubblicata: aggiornati i soli raccordi Q2 e i confini degli snapshot storici. Nessuna modifica applicativa, copia o pubblicazione attestata.

<a id="architettura-alta-corrente--conferma-inline-q2"></a>


## Architettura alta corrente — conferma inline e identità operativa T2

La conferma degli eventi è coordinata da confirm_event, separata dalla rappresentazione. Input/parser/Match Engine/Command Intent restano moduli canonici; un bundle correlato lega analisi, contesto e consumer. IAR compone l’associazione; l’utente decide separatamente sui candidati INACTIVE ammessi, poi usa un solo pulsante finale. Nessuna nuova ricerca manuale INACTIVE o riattivazione automatica; NULL escluso dalle nuove eccezioni e FK storiche invariate preservate.

La vecchia interfaccia modale è rimossa; lo stato interno event_confirmation resta condiviso dal coordinatore. Toggle e suggerimenti sono presentazione, non un secondo sistema di associazioni. Il coordinatore mantiene command/no-op, preflight, fingerprint, lock e consume-once con al più una mutazione per conferma. REST gestisce il percorso ordinario e il riscontro evento. PostgreSQL gestisce l’apertura con ancora atomica, il cambio del solo legame e l’UPDATE combinato R02 e, quando pertinente, il salvataggio atomico T3. L’identità UUID per installazione resta distinta da Event, Project, Entity e rettifica. Il database impone almeno un evento per operazione e protegge i terminali. I riscontri sono richieste distinte dalla scrittura.

Fonti: [Input](../01_RUNTIME_LOGOS/01_LOGOS_Input_System.md), [Lifecycle](../01_RUNTIME_LOGOS/03_LOGOS_Event_Lifecycle.md), [Architecture](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md), [Preview](../01_RUNTIME_LOGOS/06_LOGOS_View_Preview_System.md) e [fotografia Runtime](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#fotografia-finale-q2--draft-inline-senza-modale). Il perimetro Q2 resta quello della conferma degli eventi. Il layer Anagrafiche descrive il delta M05/T1. Il [contratto ibrido T2](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md#m05t2--contratto-applicativo-ibrido) descrive il delta della persistenza eventi.

------------------------------------------------
IDENTITÀ SISTEMA
------------------------------------------------

Nome: LOGOS

Tipo:
Event Operating System

Definizione:

Sistema per la registrazione, gestione e trasformazione di eventi
in dati strutturati utilizzabili per analisi operative.

Modello:

Event Ledger user-driven  
Append-only controllato

------------------------------------------------
RESPONSABILITÀ DOCUMENTALE
------------------------------------------------

00_PROJECT_System descrive l’architettura alta del sistema LOGOS.

Questo documento è fonte di riferimento per:

- identità sistema
- modello architetturale alto
- stack tecnologico
- principi architetturali
- layer funzionali principali
- direzione evolutiva generale
- limiti strutturali al livello sistema

Questo documento NON governa:

- nodo attivo
- roadmap operativa
- priorità immediate
- ordine dei prossimi nodi
- gap aperti
- checkpoint attivi
- dettagli runtime Retool completi
- dettagli runtime Supabase completi
- implementazioni tecniche puntuali

Fonti competenti:

- 00_FONDAMENTA_PROGETTO/00_PROJECT_Functional_Contract.md per requisiti
  funzionali stabili del prodotto, capacita' universali, requisiti dati,
  criteri di accettazione/completamento e metodo di misurazione globale
- 00_FONDAMENTA_PROGETTO/00_PROJECT_Core_Architectural_Baseline.md per
  decisioni e invarianti architetturali approvate, con i propri limiti storici

- 00_PROJECT_State per stato corrente e prossimo nodo consigliato
- 00_PROJECT_Roadmap per sequenza operativa e priorità
- 00_PROJECT_Gap_Register per gap, debiti e futuri
- 00_PROJECT_KERNEL_MANIFEST per architettura documentale, fonti canoniche e Session Boot Matrix
- documenti tecnici canonici per logiche complete
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase reale as-is

Regola:

00_PROJECT_System non deve diventare Roadmap,
State, Gap Register o runtime manifest.

Deve restare documento di architettura alta.

Il contratto funzionale non sostituisce System e System non ne duplica i
requisiti. La loro descrizione non prova implementazione, collaudo o readiness.
Per LOGOS Core Global Completion il metodo risiede nel contratto funzionale.
State conserva valore corrente, baseline e istante. Roadmap governa milestone,
dipendenze e residui. Il 35% di N16 appartiene alla fotografia storica.

Le sezioni tecniche conservano la baseline sistemica del 25 maggio 2026 dove espressamente qualificata; non ricertificano database o runtime storici. Le revisioni successive descrivono anche capacità N16 e il contratto Q2 nel layer di salvataggio, con estensione T2 descritta nell’architettura alta, con rinvii alle madri e alle fonti finali. Non tutte le parti sotto sono quindi lo stesso snapshot storico: rispettare il perimetro dichiarato di ciascuna. Il FLOW COMPLETO esplicitamente PRE-N16 resta storico. Questa rettifica non esegue verifiche LIVE né aggiorna layer estranei.

------------------------------------------------
OBIETTIVO SISTEMA
------------------------------------------------

Trasformare input libero in:

- dati strutturati
- dati confrontabili
- dati progressivamente normalizzati
- dati analizzabili

Output atteso futuro:

- KPI
- analisi costi
- analisi tempi
- dashboard operative
- reportistica

Stato output:

❌ non ancora implementato

Motivo:

i dati non sono ancora sufficientemente completi per output affidabili.

------------------------------------------------
STACK TECNOLOGICO
------------------------------------------------

Frontend:

- Retool
- UI single page
- gestione stato lato client
- logica runtime JavaScript

Backend:

- Supabase
- database PostgreSQL
- REST API

Logica:

- JavaScript lato client
- parsing lato Retool
- normalization base lato Retool
- duration normalization lato Retool
- type classification base lato Retool
- matching lato Retool
- Match Engine Unification First Controlled Level lato Retool
- match state project/entity lato Retool
- preview lato Retool
- Project / Entity Create Suggestion lato Retool
- UX Mobile Coherence Pass lato Retool
- Command Intent — Create Project / Entity lato Retool
- UI Readiness / Visibility Aggregator lato Retool
- ui_visibility_mode lato Retool
- input_analysis_result lato Retool come layer compositivo read-only per gli Hidden principali del flow input
- ui_visibility_state lato Retool come residuo tecnico deprecabile / rollback, non più fonte primaria degli Hidden principali migrati
- feedback temporaneo lato Retool
- navigation dock lato Retool
- consultazione e modifica anagrafica Base Project/Entity lato Retool:
  ricerca, selezione UUID, dettaglio, modifica Nome/Tipologia/Stato e
  salvataggio condizionale N16/N20, distinto dall'editing degli eventi.
  Creazione N18 con ACTIVE esplicito; scelta «Mantieni stato attuale» in N20
  conserva anche NULL. Rinvio al contratto in 04_LOGOS_Retool_Architecture.md.

Nota canonica:

Per il comportamento completo di input_analysis_result, raw / selection / effective, readiness e Hidden principali del flow input,
la fonte canonica è:

- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture per wiring/componenti Retool
- LOGOS_RETOOL_RUNTIME_REAL per stato runtime reale as-is

Server / Database:

- passivo rispetto all’interpretazione dell’input
- integrità delle relazioni e persistenza delle attribuzioni esplicite tramite vincoli e routine
- nessun parsing
- nessuna normalizzazione
- nessuna classificazione autonoma
- per l’input ordinario il tipo viene dalla UI. Nel rimborso guidato M10 il database ricava la direzione opposta
- nessuna decisione project/entity lato DB
- nessuna risoluzione ambiguità lato DB
- nessuna creazione automatica project/entity lato DB
- nessuna gestione command intent lato DB
- nessuna gestione ui_visibility_mode lato DB
- nessuna gestione ui_visibility_state lato DB
- nessuna gestione feedback temporaneo lato DB
- nessuna gestione navigation dock lato DB

------------------------------------------------
PRINCIPI ARCHITETTURALI
------------------------------------------------

1. DATABASE E INTEGRITÀ

Il database:

- conserva le partecipazioni senza dedurre il ruolo dal testo o dalla tipologia
- protegge i riferimenti e l’unicità della partecipazione attiva Project–Entity–ruolo senza imporre cardinalità settoriali
- non interpreta eventi
- non esegue parsing
- non esegue normalizzazione
- non decide project/entity
- riceve dalla UI il tipo degli eventi ordinari
- determina il tipo opposto per un rimborso guidato M10
- riceve project_id/entity_id già determinati lato UI
- non riceve match state
- non salva matches / count / isAmbiguous / singleMatch
- non conosce command_intent_state
- non conosce create_suggestion_state
- non conosce ui_visibility_mode
- non conosce ui_visibility_state
- non conosce feedback_mode
- non governa visibilità UI
- non interpreta comandi puri
- non crea eventi da command intent

---

2. UI RESPONSABILE

La UI:

- gestisce input
- interpreta dati
- normalizza dati base
- normalizza durate certe ore/minuti
- classifica type a livello base
- calcola match state project/entity
- in creazione preseleziona Project/Entity solo da singleMatch ACTIVE; in modifica conserva la FK storica invariata
- gestisce ambiguità project/entity non risolte
- costruisce preview
- guida decisione utente
- invia payload al database
- propone creazione project/entity controllata
- distingue input evento da command intent
- esclude comandi puri dal salvataggio evento
- crea project/entity da command solo previa conferma utente
- coordina feedback temporaneo post-save / post-create
- coordina navigation dock
- distingue empty / event / command tramite ui_visibility_mode
- governa gli Hidden principali del flow input tramite input_analysis_result
- mantiene ui_visibility_state come residuo tecnico deprecabile / rollback, non come fonte primaria degli Hidden principali migrati

Nota:

ui_visibility_mode resta un latch UI leggero.
input_analysis_result compone lo stato operativo del flow input e governa gli Hidden principali migrati.
ui_visibility_state non è più letto da input_analysis_result e non deve tornare fonte primaria della visibility del flow input.

---

3. RAW INPUT COME VERITÀ ORIGINARIA

raw_input:

- è conservato al salvataggio del contenuto valido
- preserva il testo utente
- non viene alterato
- consente ricostruzione/correzione futura

---

4. DATI STRUTTURATI COME DERIVATI

Nella creazione ordinaria e in modifica del NEW, per amount, unit, event_date, type, project_id ed entity_id valgono queste regole.

- il risolutore M06 combina parsing e valori persistiti per amount, unit ed event_date
- La scelta in select1 viene verificata e riportata nel tipo risolto da M06.
- project_id deriva da select_project.value
- entity_id deriva da select_entity.value
- project_id/entity_id sono supportati da project_state/entity_state
- project_id/entity_id possono essere supportati da create_suggestion_state prima della conferma evento
- type/project/entity restano decisioni UI/utente prima del salvataggio
- possono essere incompleti
- possono essere corretti mentre l’evento è NEW
- non sostituiscono raw_input

Nota:

command_intent_state, ui_visibility_mode e ui_visibility_state non sono dati strutturati evento.
Sono helper runtime/UI e non vengono salvati negli eventi.

---

5. APPEND-ONLY CONTROLLATO

Eventi:

- append-only dopo validazione
- modificabili in fase NEW
- conservano lo stato terminale dopo la decisione
- espongono le revisioni dei WRITTEN tramite M10. Le modifiche dei NEW restano senza storico generale

Nota:

l’editing su eventi NEW è una violazione controllata
del modello append-only, accettata per migliorare qualità dati
prima della validazione.

---

6. SEPARAZIONE PROGRESSIVA DEI LAYER

Il sistema tende a separare:

- input
- parsing
- normalization
- duration normalization
- type classification
- preview
- matching
- insert/update
- processing
- output

Stato attuale:

✔ input/parsing/save più separati  
✔ normalization base introdotta  
✔ duration normalization base introdotta  
✔ type classification base introdotta  
✔ Match Engine Unification First Controlled Level introdotto  
✔ matching project/entity unificato a primo livello controllato  
✔ select / hint / highlight / confirm guard allineati a match state  
✔ Project / Entity Create Suggestion First Controlled Level introdotto
✔ UX Mobile Coherence Pass completato
✔ Command Intent — Create Project / Entity introdotto
✔ UI Readiness / Visibility Aggregator introdotto a primo livello
✔ ui_visibility_mode introdotto come latch UI empty / event / command
✔ input_analysis_result introdotto come layer compositivo read-only per raw / selection / effective / readiness
✔ Hidden principali del flow input migrati progressivamente a input_analysis_result
✔ ui_visibility_state riclassificato come residuo tecnico deprecabile / rollback
✔ input_analysis_result non legge più ui_visibility_state
✔ container vuoto durante digitazione risolto
✔ bottom bar flash risolto
⚠ preview ancora ibrida nel contenuto
⚠ input analysis model unico non implementato
⚠ match engine avanzato separato non implementato  
⚠ output non attivo      

------------------------------------------------
ARCHITETTURA FUNZIONALE
------------------------------------------------

LIVELLI ATTUALI:

1. INPUT LAYER
2. PARSING LAYER
3. NORMALIZATION BASE LAYER
4. DURATION NORMALIZATION BASE LAYER
5. TYPE CLASSIFICATION BASE LAYER
6. MATCH STATE LAYER — FIRST CONTROLLED LEVEL
7. PROJECT / ENTITY CREATE SUGGESTION LAYER
8. COMMAND INTENT LAYER — FIRST CONTROLLED LEVEL
9. UI READINESS / INPUT ANALYSIS RESULT LAYER — FIRST CONTROLLED LEVEL
10. PREVIEW / VIEW LAYER
11. UI STATE LAYER
12. INSERT / UPDATE LAYER
13. PROCESSING LAYER
14. UX MOBILE / NAVIGATION / FEEDBACK LAYER
15. DOCUMENTATION ARCHITECTURE / CANONICAL SOURCES LAYER
16. PROJECT / ENTITY MANAGEMENT — Editor Base N16, creazione N18, Editor Stato N20, gerarchie stabili M05/T1 e partecipazioni Project con ruolo M05/T3–T4

LIVELLI FUTURI:

17. PREVIEW MODEL / HINT STATE CONSOLIDATION
18. INPUT ANALYSIS MODEL / SINGLE INTERPRETATION LAYER
19. MATCH ENGINE EVOLUTION ADVANCED — OLTRE IL PRIMO LIVELLO
20. DATA STRUCTURE / ENTITY HIERARCHY — METADATA GUIDATO E ULTERIORI CORRELAZIONI OLTRE M05
21. ECONOMIC DIRECTION ADVANCED
22. OUTPUT / ANALYTICS LAYER

La gestione anagrafica Base è attiva nei perimetri N16/N18/N20. Nella
Draft N21, il matching B1, i filtri ACTIVE di B2/R01 per le nuove associazioni
e la guida UX su Stati, alternative e omonimi sono implementati e verificati
nei rispettivi casi di collaudo. Il Publish Retool non è attestato.
M05/T1 aggiunge le gerarchie stabili al layer Anagrafiche. G11 resta INTEGRATO PARZIALE per i suoi residui, tra cui il metadata guidato. Q4 ha qualificato il PASS tecnico-funzionale M04, poi pubblicato.
UX-06 è attuata e collaudata nella tranche Q2. La protezione dalle
omonimie concorrenti rimane non atomica.

Nota post Visibility Migration Completion:

Il layer UI Readiness non coincide più solo con ui_visibility_state.

Lo stato attuale distingue:

- ui_visibility_mode: latch UI leggero empty / event / command
- input_analysis_result: Transformer compositivo read-only che governa gli Hidden principali del flow input
- ui_visibility_state: residuo tecnico deprecabile / rollback

Fonte canonica per il comportamento completo:

- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

Nota post Documentation Architecture Audit:

La documentazione LOGOS è stata normalizzata secondo il principio di fonti canoniche.

Stato consolidato:

- documenti core alleggeriti
- documenti tecnici canonici preservati come fonti madri
- runtime manifest distinti dai documenti tecnici
- Kernel Manifest aggiornato con Principio Fonti Canoniche
- Session Boot Matrix consolidata
- regola aggiornamenti futuri consolidata

Questa modifica è documentale.
Non modifica runtime LOGOS, Retool, Supabase, DB, parser, matching, preview, payload o save flow.

Fonte canonica documentale:

- 00_PROJECT_KERNEL_MANIFEST
- CHECKPOINT — DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION

------------------------------------------------
1 — INPUT LAYER
------------------------------------------------

Componenti:

- input_home
- input_raw

Caratteristiche:

- input libero
- nessun vincolo formale
- inserimento libero, con verifica alla conferma
- source UX = input_home
- adapter tecnico = input_raw

Flow:

input_home
→ input_raw

Principio:

input_home = source of truth lato UX  
raw_input = source of truth lato persistenza

------------------------------------------------
2 — PARSING LAYER
------------------------------------------------

Componente principale:

- parse_input_controlled

Trigger:

- trigger_parse_debounced

Funzione:

Interpretazione base input.

Operazioni:

- estrazione amount
- riconoscimento unit
- parsing event_date
- esclusione orari HH:MM
- gestione multi-numero per prossimità
- supporto unità compatte
- supporto durate composte ore/minuti
- normalizzazione durata base in minuti

Caratteristiche:

- best-effort
- deterministico
- con blocco delle ambiguità riconosciute
- lato client
- non semantico

Output:

```js
{
  amount,
  unit,
  event_date
}
```

Consumo:

ui_state.parsed
preview
Percorsi storici di scrittura anteriori a M06

insert_event
update_event

Nota:

project/entity non sono contenuti in ui_state.parsed.

Il matching project/entity è gestito da:

input_raw
→ project_state / entity_state
→ select_project / select_entity

------------------------------------------------
3 — NORMALIZATION BASE LAYER
------------------------------------------------

Stato:

✔ implementato come primo blocco ENGINE BASE

Collocazione attuale:

incorporato in parse_input_controlled

Funzione:

rendere coerenti i dati minimi già parsati.

Ambito:

amount
unit
event_date preservato

Regole principali:

amount salvato come numero
unit salvata come testo normalizzato
raw_input preservato
numeri senza unità non diventano amount
formato italiano numerico convertito a numero

Esempi:

1.500,50 euro → amount 1500.5, unit euro
20 euro materiale → amount 20, unit euro
villa 2 mario → amount null, unit null

Non implementato:

giorni/settimane come conversione automatica
giornata lavorativa
mezza giornata
parole numeriche tipo “due ore”
forme colloquiali tipo “un paio d’ore”

------------------------------------------------
4 — DURATION NORMALIZATION BASE LAYER
------------------------------------------------

Stato:

✔ implementato

Collocazione attuale:

incorporato in parse_input_controlled

Funzione:

rendere confrontabili le durate certe espresse in ore/minuti.

Decisione:

amount tempo = totale minuti
unit tempo = "minuti"
raw_input preservato
nessuna modifica schema DB
nessun payload duration
nessun campo duration_minutes dedicato

Esempi:

1 ora → amount 60, unit minuti
1,5 ore → amount 90, unit minuti
1 ora e 15 minuti → amount 75, unit minuti
2h30 → amount 150, unit minuti
A fine testo, `2 ore 30` e `2 h 30` indicano 150 minuti. Se segue un termine come in `2 ore 30 rendering`, la cifra potrebbe essere un conteggio. R08 chiede di chiarire. Usare `2h30 rendering` o `2h 30 minuti al rendering`.
18min → amount 18, unit minuti
90 minuti → amount 90, unit minuti

Per un nuovo testo o una modifica del testo, giorni e settimane non determinano un totale in minuti. Se il parser rileva una durata irrisolta, la conferma richiede chiarimenti prima dell’invio.

2 giorni rendering → amount null, unit null
1 settimana lavoro → amount null, unit null
mezza giornata → amount null, unit null

Motivo:

giorni/settimane/giornate possono indicare calendario,
giornata lavorativa, evento, cantiere o turno operativo.

------------------------------------------------
5 — TYPE CLASSIFICATION BASE LAYER
------------------------------------------------

Stato:

✔ implementato

Componente principale:

select1

Funzione:

classificare l’evento a livello base,
in modo prudente e correggibile dall’utente.

Valori attuali:

- Evento
- Tempo
- Spesa
- Incasso

Esempi base di riconoscimento, subordinati alla risoluzione M06 prima del salvataggio

parsed.unit = "minuti"
→ Tempo

euro + keyword controllate di uscita
→ Spesa

euro + keyword controllate di entrata
→ Incasso

euro senza direzione chiara
→ Evento

segnali economici contrastanti
→ Evento

nessuna unit significativa
→ Evento

Esempi:

2h30 rendering
→ type Tempo
→ amount 150
→ unit minuti

20 euro spesa materiale
→ type Spesa
→ amount 20
→ unit euro

20 euro incasso cliente
→ type Incasso
→ amount 20
→ unit euro

20 euro materiale
→ type Evento
→ amount 20
→ unit euro

villa 2 mario
→ type Evento
→ amount null
→ unit null

Principio:

La classificazione automatica è base e prudente.
L’utente può sempre modificare select1 manualmente.

Persistenza:

`select1.value` → scelta verificata in `input_analysis_result.value.m06` → `payload.type` → `events.type`

Limiti:

nessuna classificazione economica avanzata
nessun amount firmato
nessun direction field
nessuna retro-normalizzazione storico
type non ancora sufficiente per KPI avanzati

6 — MATCH STATE LAYER — FIRST CONTROLLED LEVEL

Funzione:

Associazione input a project/entity esistenti.

Entità coinvolte:

projects
entities

Componenti / fonti:

projects_list
entities_list
project_state
entity_state
select_project
select_entity

Fonte minima matching:

project_state
entity_state

Output standard:

- matches
- count
- hasMatch
- isAmbiguous
- singleMatch
- moreSpecificMatches
- hasMoreSpecificMatches

Strategia attuale:

- matching testuale
- normalizzazione testo base
- full name match
- priority match minimo
- rimozione match generici coperti da match specifici
- nel flusso nuovo, preselezione solo per singleMatch ACTIVE
- nessuna inferenza definitiva
- nessuna creazione automatica project/entity

Regole:

match univoco in creazione
→ singleMatch, anche per record INACTIVE o NULL
→ Select preselezionata soltanto se ACTIVE
→ una FK storica invariata in modifica o una selezione ACTIVE valida prevale
→ con un candidato canonico univoco INACTIVE e senza una selezione prevalente, serve una scelta corrente Collega/Non collegare per ciascun livello
→ NULL legacy resta informativo e non apre una decisione inline. Con FK vuota valgono le altre guardie di conferma.

match ambiguo non risolto
→ isAmbiguous = true
→ select vuota
→ hint rosso
→ conferma bloccata

match ambiguo risolto manualmente
→ select valorizzata dall’utente
→ superata la guardia di ambiguità; il preflight sulle nuove FK resta applicabile

nessun match nel flusso nuovo
→ Select non preselezionata
→ project_id/entity_id null in assenza di scelta manuale
→ conferma soggetta alle altre guardie

Esempi storici di riconoscimento testuale (lo Stato decide l'associabilità):

villa 2 mario
→ project Villa 2
→ entity Mario

18 min ristrutturazione bagno
→ project Ristrutturazione Bagno

mario
→ entity Mario
→ hint entità più specifiche

villa
→ project Villa
→ hint progetti più specifici

alfie mario rossi
→ ambiguità reale entity

Limiti:

match engine avanzato separato non implementato
nessun fuzzy matching
nessun alias system
il matching non usa le gerarchie Project/Entity come criterio di associazione
nessuna deduplicazione
Il Match Engine non crea anagrafiche Project/Entity. La creazione guidata è gestita dal livello separato di suggestion e dai flussi canonici N18.
nessun ranking avanzato

------------------------------------------------
7 — PROJECT / ENTITY CREATE SUGGESTION LAYER
------------------------------------------------

Stato:

✔ implementato a primo livello controllato

Componenti:

- create_suggestion_state
- container_association_suggestions
- input_new_project_name
- input_new_entity_name
- insert_project
- insert_entity
- project_create_inline_open
- entity_create_inline_open
- project_create_suggestion_dismissed
- entity_create_suggestion_dismissed

Funzione:

Proporre la creazione guidata nel flusso evento ordinario quando
la suggestion riconosce un candidato coerente. In presenza di alternative
plausibili, o di varianti Project per prefisso comune, N21 privilegia
l'informazione sulle voci esistenti.

Regole:

- suggestion create opera dentro il flow evento ordinario
- non salva eventi automaticamente
- insert_project scrive solo in projects
- insert_entity scrive solo in entities
- dopo creazione, l’evento richiede comunque Conferma evento
- project/entity mancanti non bloccano il salvataggio evento
- project/entity ambigui bloccano conferma finché non risolti

Limiti:

- suggestion create vs edit consistency da verificare
- un'estensione suggerita può richiedere una scelta esplicita; la proposta non sostituisce automaticamente l'associazione
- entity/project hierarchy non implementata

------------------------------------------------
8 — COMMAND INTENT LAYER — FIRST CONTROLLED LEVEL
------------------------------------------------

Stato:

✔ implementato a primo livello controllato

Componenti:

- command_intent_state
- container_command_intent
- input_command_project_name
- input_command_entity_name
- btn_command_create_project
- btn_command_create_entity
- btn_command_go_events

Funzione:

distinguere comandi strutturali puri da eventi ordinari.

Casi gestiti:

- crea
- crea progetto
- crea progetto [nome]
- crea entità
- crea entità [nome]
- crea progetto [nome esistente]
- modifica evento

Regole:

- i comandi puri non generano eventi NEW
- il Click di `button_input_confirm` delega il begin a `confirm_event`. Durante la modifica, la guardia dei comandi riconosciuti e coerenti con lo snapshot corrente risiede in `confirm_event`.
- insert_project / insert_entity restano azioni controllate
- “modifica evento” guida alla lista eventi, non apre edit flow automatico
- Command Intent non modifica stati evento
- Command Intent non sostituisce parser/matching/suggestion

Limiti:

- `modifica`, `correggi` e `cambia` sono alias di guida controllati. In creazione non generano eventi e in edit non autorizzano aggiornamenti (G21). Resta il possibile residuo visivo G39.
- command intent avanzato non implementato
- non è intent engine globale

------------------------------------------------
9 — UI READINESS / INPUT ANALYSIS RESULT LAYER — FIRST CONTROLLED LEVEL
------------------------------------------------

Stato:

✔ implementato a primo livello controllato

Componenti / helper principali:

- ui_visibility_mode
- input_analysis_result
- ui_visibility_state
- text_input_analysis_loading
- text_edit_mode_notice

Funzione:

governare la visibilità del flow input senza modificare dati salvabili.

ui_visibility_mode:

- Variable Retool
- valori:
  - empty
  - event
  - command
- aggiornata da trigger_parse_debounced
- latch UI leggero
- non è fonte dati
- non sostituisce command_intent_state

input_analysis_result:

- Transformer Retool compositivo read-only
- compone raw / selection / effective state
- espone readiness del flow input
- governa gli Hidden principali del flow input migrati
- non salva dati
- non costruisce payload
- non sostituisce parser, matching, suggestion, command, select o save flow

Hidden principali migrati a input_analysis_result:

- container_input
- text_input_analysis_loading
- btn_cancel_edit
- btn_cancel_input_home
- button_input_confirm
- sintesi
- text_event_data_title
- select1
- select_project
- select_entity
- container_command_intent
- container_association_suggestions

ui_visibility_state:

- Transformer Retool read-only legacy/residuo
- residuo tecnico deprecabile / rollback
- non è più letto da input_analysis_result
- non governa più gli Hidden principali migrati
- non va eliminato fuori da un nodo cleanup dedicato

Regole:

- input_analysis_result non salva dati
- input_analysis_result non modifica DB
- input_analysis_result non modifica parser
- input_analysis_result non modifica matching
- input_analysis_result non modifica command_intent_state
- input_analysis_result non modifica create_suggestion_state
- input_analysis_result non costruisce payload
- input_analysis_result non sostituisce select_project / select_entity
- input_analysis_result non è Input Analysis Model completo
- ui_visibility_state resta residuo tecnico deprecabile / rollback
- non reintrodurre dipendenze circolari tra input_analysis_result e ui_visibility_state

Risultati:

✔ container vuoto durante digitazione risolto
✔ flash input flow ridotto
✔ bottom bar flash risolto
✔ flow event / command più stabile
✔ edit mode chiarito con notice dedicata

Limiti:

⚠ micro-flash feedback project/entity ancora presente
⚠ 5 linting Retool residui
⚠ cleanup obsolete UI guards / query reduction non ancora eseguito

10 — PREVIEW / VIEW LAYER

Funzione:

Mostrare all’utente l’interpretazione del sistema.

Mostra:

amount
unit
event_date
type / select1
label runtime
project/entity
hint
tipo evento base
match state project/entity
hint ambiguità matching
hint match più specifici
highlight project/entity

Caratteristiche:

✔ utile lato UX
✔ non salva dati
✔ non modifica DB
✔ supporta correzione manuale

Limiti:

⚠ non è view pura
✔ testo integrale con escape e ritorno a capo
⚠ contiene hint logic
⚠ contiene highlight
⚠ usa fonti multiple
✔ visibilità principale del flow input governata da input_analysis_result
    Nota:

    ui_visibility_state resta residuo tecnico deprecabile / rollback.
    Non è più fonte primaria degli Hidden principali migrati.
✔ nascosta durante command intent puro
✔ container_command_intent separato
✔ rendering progressivo input ridotto tramite UI Readiness
✔ avvisi contestuali tramite preview_analysis_state e IAR
✔ riscontri anagrafici legati allo snapshot
✔ detection locale preview non più fonte decisionale matching
✔ formattazione italiana amount allineata
✔ durata espressa in minuti
⚠ contenuto interno preview ancora ibrido
⚠ “Da verificare” ancora interno alla Sintesi / card collegata
⚠ Preview Model / Hint State Consolidation non implementato

Esempi attuali:

amount: 1500.5
unit: euro
→ Sintesi M06 1500,50 €

amount: 150
unit: minuti
raw_input: 2h30 rendering
→ Sintesi M06 150 minuti
→ testo conservato «2h30 rendering»

Nota:

Il tipo mostrato proviene dal risultato m06. Il Click delega il salvataggio a confirm_event.

Nota matching:

La Sintesi usa lo snapshot correlato e gli avvisi di preview_analysis_state,
ma non salva project/entity.

Il coordinatore risolve project_id ed entity_id con finalAssociationId sulla base di IAR e delle scelte contestuali.

11 — UI STATE LAYER

State principale:

ui_state

Struttura semplificata della proiezione storica

{
  view: "home",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: null,
  feedback_text: null,
  feedback_project: null,
  feedback_mode: null,
  feedback_summary: null
}

Ruolo:

gestione view
stato feedback
fonte dati parsati
compatibilità con i consumer precedenti. Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
supporto create/update

Principio:

UI = funzione dello stato

Fonte unica dati strutturati parsing/normalization:

ui_state.parsed

Fonte type:

select1.value

Fonte matching:

project_state / entity_state

Fonte project/entity salvabile:

select_project.value
select_entity.value

Fonte visibility/readiness:

ui_visibility_mode
input_analysis_result

Residuo tecnico:

ui_visibility_state

Nota:

ui_visibility_mode, input_analysis_result e ui_visibility_state non sono dati evento.

- ui_visibility_mode distingue il flow visivo empty / event / command
- input_analysis_result governa gli Hidden principali del flow input migrati
- ui_visibility_state resta residuo tecnico deprecabile / rollback

Nessuno di questi helper viene salvato nel DB.

Usato da:

preview
button_input_confirm
confirm_event
m10_t2_act per il salvataggio del NEW tramite logos_t3.save_event

Nota:

Il valore m06 di input_analysis_result fornisce amount, unit ed event_date.
Il tipo risolto tiene conto della selezione manuale.

project_state/entity_state alimentano il matching project/entity.
select_project/select_entity alimentano project_id/entity_id.

Regola:

ui_state.parsed deve restare sempre oggetto strutturato,
non null.

12 — CONFERMA E PERSISTENZA EVENTI

`button_input_confirm` delega `begin` a `confirm_event`. Il coordinatore usa m06 e le FK risolte dalla proiezione IAR e dalle decisioni contestuali. La Preview rappresenta gli stessi dati senza costruire il payload.

Il coordinatore cattura contesto e fingerprint, applica i controlli di comando, invariabilità e associazione e consuma l’eventuale consenso una sola volta. Hidden legge `canShowConfirm`. Disabled combina `canConfirm`, invio pendente, decisioni anagrafiche e guardie `t2_form` e `t3_event_resolution`. Il comando `save` comprende anche la sola variazione del riferimento oppure l’apertura di una Operation. Un edit invariato non scrive. Il riscontro precede il reset. [Instradamento](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md#instradamento-m06) · [Conferma](../01_RUNTIME_LOGOS/03_LOGOS_Event_Lifecycle.md#conferma-m06)

**Fotografia storica del solo percorso INSERT/UPDATE.** L’ordine con `savePromise` e i risultati seguenti appartengono alla baseline precedente.



Insert:

crea evento NEW
non viene eseguito se l’input è un comando puro
salva raw_input
salva type
salva amount/unit/event_date
salva project/entity se selezionati
blocca la conferma in caso di ambiguità Project/Entity non risolta
controlla con preflight lo Stato delle nuove FK: ACTIVE ordinario o INACTIVE canonico con decisione Q2 corrente

Update:

modifica evento NEW
mantiene status NEW
aggiorna type
aggiorna amount/unit/event_date
aggiorna project_id/entity_id se modificati, con preflight ACTIVE ordinario o consenso INACTIVE Q2 sulle nuove FK
mantiene le FK storiche invariate
aggiorna type
aggiorna updated_at
aggiorna lista dopo save completato

Ordine corretto:

savePromise
→ await savePromise
→ await events_new.trigger()

Risultato:

✔ insert stabile
✔ update stabile
✔ lista aggiornata senza refresh pagina
✔ parsing duplicato nel save rimosso
✔ comandi puri esclusi dal save flow
✔ project/entity da command creati senza creare eventi
✔ feedback temporaneo post-save / post-create separato dal DB

13 — PROCESSING LAYER

Funzione:

Gestione eventi inseriti.

Componenti:

events_new
`m10_flow` apre la scheda con `m10_open_review`. Dopo la conferma, il comando `review` di `m10_t2_act` invoca `finish_review` sul server.
Archivio eventi → list_facts e fact_detail per efficacia e storico
update_written e update_error nel percorso storico della RPC
edit su eventi NEW

Stati:

NEW
WRITTEN
ERROR

Transizioni:

NEW → NEW (edit)
NEW → WRITTEN
NEW → ERROR

Caratteristiche:

decisione manuale sulla bozza vista, con ricevuta e riscontro
per un rimborso confermato il database genera e collega il movimento opposto
edit diretto solo in NEW. Per i WRITTEN valgono le [rettifiche](#fatti-definitivi-m10)
updated_at usato per ordinamento/modifica

## Fatti definitivi M10

### Identità della richiesta

Una decisione dell’operatore genera un identificativo. Finché l’esito è incerto, verificare quella richiesta prima di decidere se ripresentarla. Una richiesta già eseguita restituisce la sua ricevuta. La chiusura senza effetti protegge da un arrivo tardivo e lascia valida ogni registrazione già avvenuta.

Due rimborsi dello stesso importo possono documentare restituzioni diverse. Se esiste già un rimborso attivo dello stesso importo, l’operatore deve confermare il secondo. Identità e controlli di famiglia restano separati. La [transazione](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#schema-m10) unisce l’effetto alla sua ricevuta. Il [recupero](../01_RUNTIME_LOGOS/06_LOGOS_View_Preview_System.md#conferma-in-eventi) legge lo stato corrente separatamente.

### Originale ed effetto

Il Core distingue la riga originale, la versione che produce effetti e un eventuale rimborso. L’approvazione fissa l’originale WRITTEN. Le rettifiche aggiungono versioni alla stessa radice senza sovrascriverla. Un annullamento sospende gli effetti e il ripristino recupera l’ultimo contenuto. Lo scarto ERROR della bozza è definitivo.

Un rimborso reale ha una radice propria, direzione opposta e legame esplicito con la versione di origine. `reference_id` continua a identificare Operation. Contare una volta ciascun fatto efficace, senza moltiplicarlo per ruolo o sommare insieme originale e revisioni. L’archivio della Draft Classic applica questa distinzione. Le proiezioni operative e le garanzie generali sui flussi composti restano da qualificare.

[Lifecycle](../01_RUNTIME_LOGOS/03_LOGOS_Event_Lifecycle.md#rettifiche-m10) · [Schema](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#schema-m10) · [Classic](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md#eventi-m10)

Limiti:

nessun nuovo stato fisico per annullamenti e ripristini
nessuno storico generale degli edit NEW
no stati intermedi
no revisione batch

------------------------------------------------
14 — UX MOBILE / NAVIGATION / FEEDBACK LAYER
------------------------------------------------

Stato:

✔ implementato a primo livello controllato

Componenti:

- feedback_summary
- feedback_mode
- container_feedback
- container_app_nav
- input_events_search
- text_input_analysis_loading
- text_edit_mode_notice

Funzione:

migliorare usabilità mobile e chiarezza del flow.

Elementi consolidati:

- feedback temporaneo post insert/update
- feedback project_created / entity_created
- routing post-save contestuale
- Home / Events / Feedback separati
- navigation dock contestuale
- events list mobile rifinita
- search/filter lista eventi
- font-size 16px su input/select per Safari iOS
- edit mode notice
- bottom bar flash risolto

Regole:

- feedback non è dato DB
- navigation dock non è stato evento
- feedback_mode non è stato evento
- text_edit_mode_notice non modifica eventi
- container_app_nav non abilita output/KPI

------------------------------------------------
16 — PROJECT / ENTITY MANAGEMENT — EDITOR E GERARCHIE STABILI
------------------------------------------------

Capacità architetturale documentata: consultare, ricercare e selezionare
Project/Entity per UUID; modificare Nome e Tipologia su record esistenti.
N16 visualizzava e preservava lo Stato. N20 aggiunge la scelta volontaria di ACTIVE/INACTIVE con mantenimento predefinito, anche su NULL. Il contratto tecnico corrente è nella madre Retool Architecture. INACTIVE conserva anagrafica e storico. Archiviazione ed eventuale eliminazione amministrativa appartengono alla [policy di conservazione](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#conservazione-delle-anagrafiche).

Il percorso è distinto dalla creazione anagrafica tramite Command Intent
e suggerimenti, dall'associazione agli eventi e dall'editing dei NEW.
I salvataggi confrontano una preimage, usano aggiornamento condizionale
e rilettura di verifica; dopo esito positivo aggiornano il dettaglio,
chiudono l'Editor e mantengono la selezione nel perimetro collaudato.
La protezione dalle omonimie normalizzate non è atomica fra UUID diversi:
il limite è accettato, non trasformato in garanzia del database.

Prove: R03 e A1 persistenza storica; A2 PASS circoscritto; A3 8/8 manuali
su desktop e Safari iPhone. Nessuna nuova verifica live in A4.
Inventario, query e limiti tecnici: [Retool Architecture](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md).
Fotografie e prove: [Retool Runtime Real](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md).

- N18 crea Project ed Entity con ACTIVE esplicito tramite il flusso
  canonico, a prescindere dal default del database.
- N20 consente di scegliere ACTIVE o INACTIVE nell'Editor. «Mantieni stato
  attuale» conserva anche NULL.
- N21 conserva il repertorio completo. Le nuove associazioni ordinarie
  richiedono ACTIVE. INACTIVE e NULL restano riconoscibili e consultabili,
  con le FK storiche invariate preservate in modifica. I NULL legacy
  rimangono tali fino a una classificazione esplicita, senza migrazione
  automatica. Q2 aggiunge la sola eccezione INACTIVE riconosciuta univocamente con decisione esplicita inline, senza ampliare il matching.
  Il [preflight applicativo](../01_RUNTIME_LOGOS/03_LOGOS_Event_Lifecycle.md)
  precede la scrittura con una lettura separata, con il limite di concorrenza
  documentato per N21.

- M05/T1 aggiunge consultazione del superiore e dei figli, navigazione per
  discendenza ed editing esplicito sul singolo UUID. Un record ha al più
  un superiore dello stesso tipo. Il DB protegge riferimenti e cicli.
- Il legame è stabile e non esprime ruoli occasionali, genealogia a due
  genitori, identità di un'operazione o rettifiche del ledger. Le FK
  primarie degli eventi restano un percorso distinto.
- Contratto e SQL effettivo nello [Schema](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#gerarchie-stabili--contratto-d-m05-01).
  Flusso di consultazione e salvataggio in [Retool Architecture](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md#editor-anagrafico-corrente--gerarchie-m05t1).

### Relazioni stabili multiple tra Project ed Entity

Un Project può avere più Entity con ruoli distinti, anche quando non contiene eventi. La stessa Entity può ricoprire più ruoli e lo stesso ruolo può avere più soggetti. La rettifica di una partecipazione chiude il suo intervallo e conserva lo storico. Le altre attribuzioni possono proseguire senza interruzione.

La cucciolata ASPRI esemplifica questa capacità comune. La futura istanza definisce quali Project considerare, il significato delle due posizioni e gli eventuali controlli in scrittura. Il Core non incorpora codici genitoriali né richiede due partecipanti per ogni Project. Le relazioni persistono separatamente dalle gerarchie T1 e dai metadata liberi.

In T4 la [lettura per coppia](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#conteggio-per-coppia-in-m05t4) qualifica i Project in base alle attribuzioni valide a un dato istante. È una dimostrazione di recuperabilità e conteggio. Rimangono fuori dal perimetro la genealogia verticale e la validazione universale delle cardinalità di settore.

FLOW COMPLETO SISTEMA — SNAPSHOT STORICO DEL FLOW EVENTI PRE-N16

CREATE FLOW:

utente scrive in input_home

↓

SYNC:

input_home → input_raw

↓

DEBOUNCE / UI READINESS:

trigger_parse_debounced
→ ui_visibility_mode

UI READINESS / INPUT ANALYSIS RESULT:

ui_visibility_mode
→ input_analysis_result

↓

COMMAND INTENT CHECK:

command_intent_state

↓

SE COMMAND:

ui_visibility_state
→ container_command_intent
→ eventuale insert_project / insert_entity / go events
→ feedback temporaneo oppure Lista eventi
→ nessun evento creato

↓

SE EVENTO:

parse_input_controlled

↓

NORMALIZATION BASE:

amount/unit/event_date

↓

DURATION NORMALIZATION:

durate certe ore/minuti → minuti

↓

TYPE CLASSIFICATION:

La scelta in select1 viene verificata e riportata nel tipo risolto da M06.

↓

MATCH STATE:

project_state / entity_state

↓

CREATE SUGGESTION:

create_suggestion_state
→ eventuale insert_project / insert_entity inline
→ evento ancora non salvato

↓

SELECT:

select_project / select_entity

↓

STATE:

analysis_snapshot e risultato m06

↓

UI VISIBILITY:

input_analysis_result

Nota:

ui_visibility_state resta residuo tecnico deprecabile / rollback,
non fonte primaria degli Hidden principali migrati.

↓

PREVIEW:

sintesi

↓

DATI EVENTO:

Tipo verificato e associazioni risolte dopo le scelte contestuali

↓

CONFERMA:

button_input_confirm

↓

INSERT:

confirm_event → m10_t2_act → logos_t3.save_event

↓

DATABASE:

evento salvato con status NEW, type valorizzato,
project_id/entity_id valorizzati se selezionati

↓

FEEDBACK:

feedback temporaneo

↓

REFRESH:

events_new

↓

PROCESSING:

utente decide:

✔ WRITTEN
✖ ERROR

EDIT FLOW:

evento NEW selezionato

↓

LOAD:

raw_input → input_home / input_raw

EDIT NOTICE:

text_edit_mode_notice visibile

↓

PARSING:

parse_input_controlled

↓

MATCH STATE:

project_state / entity_state

↓

STATE:

analysis_snapshot e risultato m06

↓

SELECT:

select_project / select_entity

↓

TYPE CLASSIFICATION:

La scelta in select1 viene verificata e riportata nel tipo risolto da M06.

↓

PREVIEW:

sintesi

↓

CONFERMA:

button_input_confirm

↓

UPDATE:

m10_t2_act per il salvataggio del NEW tramite logos_t3.save_event

Nota:

Durante edit mode, Command Intent non prende controllo del flow.
Scrivere “crea” resta testo dell’evento in modifica.
Per uscire bisogna usare Annulla modifica.

↓

DATABASE:

evento aggiornato, status NEW, type/project_id/entity_id aggiornati se modificati

↓

REFRESH:

events_new

↓

PROCESSING:

WRITTEN / ERROR

MODELLO DATI

Tabella principale:

events

Campi principali:

id
created_at
updated_at
event_date
project_id
entity_id
type
amount
unit
reference_id (UUID nullable verso operations.id dalla R03, per correlazione esplicita)
source
payment_method
notes
raw_input
payload
status

Tabelle correlate:

projects
entities
operations (opzionale per l’evento, con almeno un evento associato per operazione a fine transazione)

Per i ruoli, il catalogo `logos_t3.participation_roles` è comune. Le partecipazioni dirette in `logos_t3.project_entity_roles` sono indipendenti da `events.entity_id` e da `events.reference_id`. Vedi [relazioni nello schema logos_t3](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#relazioni-nello-schema-logos_t3).

Lo schema `logos_m10` conserva la decisione, le versioni con le attribuzioni e il legame dei rimborsi. Per determinare gli effetti considerare lo stato della revisione oltre a `events.status`.

Tabelle non operative:

system_logs

STATO ARCHITETTURALE — SNAPSHOT STORICO PRE-N16

✔ sistema coerente end-to-end
✔ flusso create funzionante
✔ flusso edit/update funzionante
✔ input stabilizzato
✔ parsing controllato attivo
✔ normalization base attiva
✔ duration normalization base attiva
✔ type classification base attiva
✔ Match Engine Unification First Controlled Level attivo
✔ project_state/entity_state fonte minima matching
✔ select_project/select_entity alimentati da singleMatch
✔ priority match minimo implementato
✔ hint ambiguità matching allineati a isAmbiguous
✔ confirm guard basata su ambiguità non risolta
✔ match state live in create flow
✔ match state live in edit flow
✔ salvataggio allineato al risultato m06 e alla scelta verificata
✔ DB coerente con payload
✔ events.type valorizzato in insert/update
✔ lista aggiornata dopo save/update
✔ Project / Entity Create Suggestion First Controlled Level completato
✔ create_suggestion_state introdotto
✔ creazione project/entity inline controllata
✔ evento non salvato automaticamente dopo creazione project/entity
✔ UX Mobile Coherence Pass completato
✔ feedback temporaneo post-save introdotto
✔ routing post-save contestuale introdotto
✔ navigation dock introdotta
✔ font-size 16px mobile Safari validato per input/select
✔ Command Intent — Create Project / Entity completato
✔ command_intent_state introdotto
✔ container_command_intent introdotto
✔ comandi puri esclusi dal save flow evento
✔ project/entity da command creati senza creare eventi
✔ “modifica evento” gestito come guida non operativa
✔ UI Readiness / Visibility Aggregator First Controlled Level completato
✔ Input Analysis Result / Single Interpretation Layer Base introdotto come layer compositivo read-only
✔ Input Analysis Result — Controlled UI Consumption Pass completato
✔ Input Analysis Result — Visibility Migration Completion completato
✔ ui_visibility_mode introdotto
✔ input_analysis_result consolidato come fonte UI controllata per gli Hidden principali del flow input
✔ ui_visibility_state riclassificato come residuo tecnico deprecabile / rollback
✔ input_analysis_result non legge più ui_visibility_state
✔ Hidden principali del flow input migrati a input_analysis_result
✔ container vuoto durante digitazione risolto
✔ bottom bar flash risolto
✔ edit mode chiarito con text_edit_mode_notice
✔ Documentation Architecture Audit / Redundancy Reduction completato
✔ fonti canoniche consolidate
✔ Kernel Manifest aggiornato
✔ Session Boot Matrix consolidata
✔ regola aggiornamenti futuri consolidata

⚠ sistema incompleto nei layer evolutivi:

preview model / hint state consolidation
input analysis model unico
match engine avanzato separato
alias / fuzzy / ranking avanzato
data structure avanzata
economic direction advanced
output

Gestione anagrafica Base nella Draft: Nome/Tipologia (N16), creazione
canonico-applicativa con ACTIVE (N18), Stato editabile per scelta volontaria
(N20), sempre con identità UUID. Controlli sui nomi normalizzati privi di
garanzia atomica. Le attestazioni precedenti restano storiche.

Layer esistenti ma parziali:

engine base
preview
matching avanzato
lifecycle

Layer non attivi:

analytics
dashboard
KPI

LIMITI STRUTTURALI

preview non ancora view pura nel contenuto
“Da verificare” ancora interno alla Sintesi / card collegata
hint/warning non ancora separati in modello autonomo
input_analysis_result non è Input Analysis Model completo
input analysis model unico non implementato
ui_visibility_state resta residuo tecnico deprecabile / rollback
matching project/entity unificato solo a primo livello controllato
match engine avanzato separato non implementato
hint duration/type ancora embedded nella preview
type classification base implementata ma non avanzata
spesa/incasso implementati solo a livello base
amount firmato non implementato
direction field non implementato
giorni/settimane non convertiti automaticamente
multi-unit avanzato non supportato
dati storici non retro-normalizzati
versioni dei fatti WRITTEN in M10, senza versionamento generale delle bozze
output non attivo
micro-flash feedback project/entity ancora presente
Linting Retool: lo zero dopo il Linting / Retool Query Safety Pass è un risultato storico pre-N18. L’ultima verifica N18 registrava 11 segnalazioni residue qualificate.
cleanup obsolete UI guards / query reduction non ancora eseguito
gli alias guida edit generici sono gestiti a primo livello in G21. Restano ulteriori casi di coerenza tra suggestion in creazione e modifica e il residuo visivo G39.
creazione guidata project/entity implementata a primo livello controllato
l’override esplicito con match generico è integrato a primo livello in G22. La variante avanzata resta fuori dal perimetro qualificato.
alias e deduplicazione avanzata da attuare. D-M05-02/05/06 sono coperti nel perimetro UAT T2. D-M05-03 coperta da T3 nel perimetro R01. D-M05-04 soddisfatta per la coppia qualificata in T4. La copertura non si estende al conteggio dei cuccioli.

DIREZIONE EVOLUTIVA

Ordine corretto sviluppo aggiornato:

input reliability ✔
event editing ✔
input system stabilization ✔
normalization layer base ✔
preview alignment base ✔
duration normalization ✔
type classification base ✔
match engine unification first controlled level ✔
micro-nodi UX/helper ✔
linting / state helper cleanup ✔
project/entity create suggestion ✔
UX mobile coherence pass ✔
command intent create project/entity ✔
UI readiness / visibility aggregator ✔
preview analysis state / input analysis result first controlled layers ✔
input_analysis_result visibility migration completion ✔
linting / Retool query safety pass ✔
documentation architecture audit / redundancy reduction ✔
preview / hint consolidation
input analysis model completo / single interpretation layer avanzato
data structure avanzata
economic direction advanced
output / dashboard

Candidati micro-nodo:

- COMMAND INTENT — EDIT GUIDE GENERIC ALIAS
- FEEDBACK MICRO-FLASH CLEANUP
- LINTING / MINOR CLEANUP
- CLEANUP OBSOLETE UI GUARDS / QUERY REDUCTION

Candidati non immediati:

- PREVIEW MODEL / HINT STATE CONSOLIDATION
- INPUT ANALYSIS MODEL / SINGLE INTERPRETATION LAYER
- DATA STRUCTURE / ENTITY HIERARCHY — P1-02 soddisfatta per M05. G11 resta parziale per metadata guidato, omonimie concorrenti e altri residui del [Gap Register](00_PROJECT_Gap_Register.md#raccordo-corrente--g11-integrato-parziale).
- ECONOMIC DIRECTION ADVANCED
- ALIAS / SYNONYMS CONTROLLED MATCHING
- MATCH CONFIDENCE / RANKING ADVANCED
- DASHBOARD BASE

Nota:

l’ordine può essere raffinato dalla Roadmap,
ma non deve essere anticipato senza checkpoint.

DOCUMENTI TECNICI COLLEGATI

Core / governance:

- 00_FONDAMENTA_PROGETTO/00_PROJECT_Functional_Contract.md
- 00_FONDAMENTA_PROGETTO/00_PROJECT_Core_Architectural_Baseline.md

- 00_PROJECT_State
- 00_PROJECT_Roadmap
- 00_PROJECT_Gap_Register
- 00_PROJECT_KERNEL_MANIFEST

Tecnici canonici:

- 01_LOGOS_Input_System
- 02_LOGOS_Match_Engine
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture
- 05_LOGOS_Database_Schema
- 06_LOGOS_View_Preview_System

Runtime manifest:

- LOGOS_RETOOL_RUNTIME_REAL
- LOGOS_SUPABASE_RUNTIME_REAL

Checkpoint attivo post-audit:

- CHECKPOINT — DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION

Checkpoint precedenti archiviabili:

- CHECKPOINT - INPUT ANALYSIS RESULT - VISIBILITY MIGRATION COMPLETION
- CHECKPOINT — LINTING RETOOL QUERY SAFETY PASS
- CHECKPOINT — DOCUMENTATION ARCHITECTURE MAP

Regola:

i checkpoint sono riferimenti storico-operativi.
Le regole permanenti devono restare nei documenti attivi,
in particolare:

- 00_PROJECT_KERNEL_MANIFEST per fonti canoniche e Session Boot Matrix
- 00_PROJECT_State per stato corrente
- 00_PROJECT_Roadmap per sequenza operativa
- 00_PROJECT_Gap_Register per gap e debiti

CHANGELOG

v01 — 2026-04-01

Definizione architettura reale sistema LOGOS
Allineamento completo con Retool e Supabase
Consolidamento layer funzionali
Eliminazione incoerenze tra documenti precedenti

v02 — 2026-04-23

aggiornamento modello append-only (editing su NEW)
introduzione update flow
allineamento parsing deterministico
aggiornamento UI state
introduzione problemi reattivi e accoppiamento layer

v03 — 2026-04-30

aggiornamento architettura dopo Input System Stabilization
introduzione parse_input_controlled
introduzione trigger_parse_debounced
aggiornamento ui_state.parsed come fonte unica dati strutturati
integrazione Engine Base / Normalization Layer Base
documentata normalizzazione amount/unit
documentata rimozione parsing duplicato da button_input_confirm
aggiornato insert/update flow
documentato refresh events_new dopo save completato
aggiornati limiti strutturali e direzione evolutiva

v04 — 2026-05-01

aggiornamento architettura dopo Type Classification Base
integrazione Duration Normalization Base
integrazione Type Classification Base
documentata unità canonica tempo = minuti
documentata catena select1.value → payload.type → events.type
documentato type persistito in insert_event/update_event
documentati valori type: Evento, Tempo, Spesa, Incasso
documentato che DB resta passivo e non decide type
documentato che type è deciso lato UI
documentato override manuale utente
documentato che amount resta positivo
documentato che output/KPI non sono attivi
documentato matching non unificato come prossimo nodo architetturale
aggiornati limiti strutturali e direzione evolutiva

v05 — 2026-05-02

aggiornamento architettura dopo Match Engine Unification First Controlled Level
documentato project_state/entity_state come fonte minima matching
documentato singleMatch / isAmbiguous / moreSpecificMatches
documentato select_project/select_entity alimentati da match state
documentato confirm guard su ambiguità non risolta
documentato match state live in create/edit flow
documentato priority match minimo
documentato hint match più specifici
documentato che preview legge matches/isAmbiguous ma non salva project/entity
documentato che DB resta passivo e non riceve match state
documentato che project_id/entity_id derivano da select_project/select_entity
documentato bug €500 preview risolto nei documenti tecnici collegati
aggiornati flow create/edit
aggiornati limiti strutturali
aggiornata direzione evolutiva
confermato output/KPI non attivi

v06 — 2026-05-18

- aggiornamento sistemico post Project / Entity Create Suggestion First Controlled Level
- aggiornamento sistemico post UX Mobile Coherence Pass
- aggiornamento sistemico post Command Intent — Create Project / Entity
- aggiornamento sistemico post UI Readiness / Visibility Aggregator — First Controlled Level
- documentato create_suggestion_state come layer project/entity create suggestion
- documentato Command Intent Layer come primo livello controllato
- documentato container_command_intent
- documentato che i comandi puri non generano eventi
- documentato che project/entity da command non generano eventi
- documentato “modifica evento” come guida non operativa
- documentato UI Readiness / Visibility Layer
- documentato ui_visibility_mode
- documentato ui_visibility_state
- documentato che ui_visibility_state non è Input Analysis Model completo
- documentata centralizzazione Hidden principali
- documentato container vuoto durante digitazione risolto
- documentato bottom bar flash risolto
- documentato text_edit_mode_notice
- documentato edit mode prevalente su Command Intent
- documentato feedback temporaneo post-save / post-create
- documentata navigation dock
- documentato font-size 16px mobile Safari per input/select
- aggiornati livelli architetturali attuali da 10 a 14
- aggiornati livelli futuri
- aggiornato flow completo create/edit
- aggiornati limiti strutturali
- aggiornata direzione evolutiva
- confermato DB passivo
- confermato output/KPI non attivi
- confermato Input Analysis Model completo non implementato
- confermato Event Interpretation Engine non implementato

v07 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicata normalizzazione controllata Pacchetto A — Allineamento alto / Lifecycle / Supabase
- allineato il documento allo stato post INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
- allineato il documento allo stato post LINTING / RETOOL QUERY SAFETY PASS
- aggiornato riferimento al layer UI Readiness / Visibility
- introdotto input_analysis_result come layer compositivo read-only per raw / selection / effective / readiness
- documentato input_analysis_result come fonte UI controllata per gli Hidden principali del flow input
- riclassificato ui_visibility_state come residuo tecnico deprecabile / rollback
- chiarito che ui_visibility_state non è più letto da input_analysis_result
- chiarito che ui_visibility_state non governa più gli Hidden principali migrati
- chiarito che ui_visibility_state non va eliminato fuori da nodo cleanup dedicato
- aggiornato il livello architetturale 9 in UI READINESS / INPUT ANALYSIS RESULT LAYER — FIRST CONTROLLED LEVEL
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System per comportamento input_analysis_result / raw / selection / effective / readiness
  - 04_LOGOS_Retool_Architecture per wiring, componenti Retool e Hidden
  - LOGOS_RETOOL_RUNTIME_REAL per stato runtime reale as-is
- aggiornato UI STATE LAYER distinguendo:
  - ui_visibility_mode come latch UI empty / event / command
  - input_analysis_result come fonte visibility/readiness per Hidden principali migrati
  - ui_visibility_state come residuo tecnico deprecabile
- aggiornato FLOW COMPLETO SISTEMA sostituendo ui_visibility_state con input_analysis_result come fonte primaria della visibility del flow input
- aggiornato STATO ARCHITETTURALE con:
  - Input Analysis Result / Single Interpretation Layer Base
  - Input Analysis Result — Controlled UI Consumption Pass
  - Input Analysis Result — Visibility Migration Completion
  - Linting / Retool Query Safety Pass
- aggiornati LIMITI STRUTTURALI:
  - input_analysis_result non è Input Analysis Model completo
  - ui_visibility_state resta residuo tecnico deprecabile / rollback
  - linting Retool azzerati dopo Linting / Retool Query Safety Pass
- aggiornata DIREZIONE EVOLUTIVA con preview_analysis_state / input_analysis_result first controlled layers completati
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica save flow
- nessuna modifica preview
- nessuna anticipazione output / KPI / dashboard
- mantenuto 00_PROJECT_System come documento di architettura alta, non come documento tecnico operativo

v08 — 2026-05-25

- aggiornamento finale post DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- System aggiornato da v07 a v08
- aggiunta sezione RESPONSABILITÀ DOCUMENTALE
- chiarito che 00_PROJECT_System descrive architettura alta e non governa nodo attivo, roadmap, priorità o gap
- aggiunto Documentation Architecture / Canonical Sources Layer
- registrato completamento Documentation Architecture Audit / Redundancy Reduction
- registrato consolidamento fonti canoniche
- registrato aggiornamento Kernel Manifest
- registrata Session Boot Matrix consolidata
- registrata regola aggiornamenti futuri consolidata
- corretto riferimento storico a ui_visibility_state nella Preview
- chiarito che la visibility principale del flow input è governata da input_analysis_result
- chiarito che ui_visibility_state resta residuo tecnico deprecabile / rollback
- corretto riferimento a button_input_confirm.showConfirm
- chiarito che button_input_confirm.Hidden è migrato a input_analysis_result.readiness.canShowConfirm
- confermato che button_input_confirm.Disabled resta guard funzionale separata
- aggiornata sezione DOCUMENTI TECNICI COLLEGATI
- sostituiti checkpoint precedenti con checkpoint attivo post-audit
- chiarito che i checkpoint sono riferimenti storico-operativi e non unica fonte delle regole permanenti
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

v09 — 2026-10-28

- raccordato il contratto funzionale come fonte dei requisiti stabili e dei
  criteri di completezza/misurazione; distinta la baseline architetturale
- preservata la responsabilita' di architettura alta di System e lo storico
- esplicitato il limite temporale dello snapshot tecnico conservato
- nessuna modifica runtime o nuova verifica live; pubblicazione da verificare

v10 — 2026-11-02 — Revisione documentale N16/A4 — lotto completo per review.

- Revisione della preimage locale confermata dall'utente, inclusi i delta non
  approvati del primo lotto; nessuna loro approvazione implicita.
- Riconciliate le affermazioni operative pertinenti a N16 e qualificato lo
  storico; preservati i contenuti estranei al mandato e le revisioni anteriori.
- Introdotta la capacità architetturale di gestione anagrafica Base, senza inventario di query.
- Preparazione per review: nessuna copia/Apply, nuova verifica live,
  pubblicazione o completamento definitivo A4 attestati.

v11 — 2026-11-12 — N20/DOC-01, candidato PREPARE. Aggiornati quadro capacità, layer anagrafico e limiti G11/M04 senza estendere schema, lifecycle o release.

v12 — 2026-11-16 — N21/DOC, proposta PREPARE. Riconciliati Architettura Funzionale, gestione anagrafica e passaggi collegati di matching, suggestion e conferma con N18/N20/N21. Nessuna nuova verifica runtime o pubblicazione attestata.

v13 — 2026-11-20 — Q2/STEP 4 PREPARE documentale finale: contratti correnti inline, sorgenti/configurazioni di competenza e rinvii riconciliati; storia preservata. Nessuna propria copia/Apply o pubblicazione attestata.

v14 — 2026-11-21 — M04-Q4, candidata PREPARE per review: PASS tecnico-funzionale CF-02/VF-02 e misura 35% → 42% subordinata al consolidamento; residui e snapshot storici preservati. Nessuna propria copia, verifica documentale assistita, commit/push o pubblicazione attestata.

v15 — 2026-11-27 — Integrato il confine architetturale D-M05-01 nel layer Anagrafiche. Riallineata la lettura della baseline pubblicata M04-Q4. La revisione R02 rettifica anche i raccordi interni interessati.

v16 — 2026-12-05 — Consolidamento M05/T2. Raccordo corrente, architettura alta e dipendenze dei layer. PASS limitato alle prove UAT acquisite. Riesame R03 documentale della stessa versione candidata.

v17 — 2026-12-07 — Raccordati chiusura M05/T2 e policy Q1 di conservazione delle anagrafiche. Nelle sezioni operative sono stati allineati associazioni, comandi in edit e limiti residui G21/G22/G39.

v18 — 2026-12-15 — Integrate le partecipazioni facoltative e i confini della conferma unica. D-M05-04 resta residua.

v19 — 2026-12-20 — Precisate le relazioni Project–Entity con ruolo, la responsabilità del database e i confini tra capacità comune, configurazione e validazione settoriale in T4.

v20 — 2026-12-21 — Raccordati il PASS M05 e la separazione fra ruolo Operation e attribuzione Event. Distinti i residui G11.

v21 — 2026-12-26 — Distinte le cinque fasi del contratto M06 e il controllo della transizione in Supabase.

v22 — 2026-12-29 — Distinte radice, efficacia e rimborso nel processing. Raccordato il percorso M10 della Draft.

v23 — 2026-12-29 — Integrati efficacia e rimborsi nel processing e nel modello dati.

v24 — 2027-01-01 — Integrate identità della decisione e transazione di salvataggio. Allineato il raccordo con il Core.

v25 — 2027-01-01 — Chiarita la distinzione tra conferma della bozza, comando di decisione e funzione interna.