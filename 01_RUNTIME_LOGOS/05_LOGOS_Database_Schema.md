# 05_LOGOS_Database_Schema
Versione: v26

DATA: 2027-01-01

## Guardia M06

La migrazione applicata `20261226121154 logos_m06_written_guard_r05` riusa le colonne di `public.events`. Nessun campo direction. `amount` è numeric esatto. La lettura testuale `t3_amount_exact` è un alias. Il contratto T3 mantiene otto chiavi, raw_input, type, amount, unit, event_date, project_id, entity_id e reference_id. I ruoli si verificano separatamente.

`events_m06_written_guard` opera AFTER UPDATE per riga solo da NEW a WRITTEN. La funzione `public.logos_m06_written_guard()` è SECURITY INVOKER con search_path pg_catalog. Revoca a PUBLIC, anon, authenticated e service_role e verifica ACL senza beneficiari diversi dal proprietario. La prova riguarda le ACL della funzione, senza attestare privilegi effettivi per ogni sessione.

| Controllo sulla nuova riga | Condizione |
| --- | --- |
| Testo e tipo | Testo non vuoto né di soli spazi e uno dei quattro tipi ammessi |
| Spesa o Incasso | Valore finito positivo in euro uguale al troncamento a quattro decimali. Gli zeri finali sono ammessi. |
| Tempo | Minuti interi finiti positivi |
| Evento | Entrambi i campi NULL oppure una coppia valida euro o minuti, sempre informativa |
| Data | NULL ammesso. Se presente deve essere finita. Solo Evento può superare il giorno della dichiarazione SQL in Europe/Rome. |

Un rifiuto solleva 23514 con prefisso LOGOS_M06. Nessun arrotondamento SQL. La guardia non ricostruisce il testo, non verifica il consenso UI e non impone completezza su INSERT NEW o nel passaggio a ERROR. [Codice e collaudo](LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m06)

## Partecipazioni con ruolo

Migrazione `20261208200108 / logos_m05_t3_participation_roles_r03`. Sorgente `T3_R03.sql`, 25.287 byte, SHA-256 `e60cbe16ff221f2514f28a68193d1820c510f3db67c08ba859370fdf531448ad`. [Proprietà e ACL](LOGOS_SUPABASE_RUNTIME_REAL.md#privilegi-e-provisioning-t3) · [Query tipizzate](LOGOS_RETOOL_RUNTIME_REAL.md#query-della-draft-t3) Il [sorgente SQL R03 integrale](#sql-integrale-delle-partecipazioni) è riportato accanto alle relazioni operative.

### Relazioni nello schema logos_t3

Ogni oggetto ammette 0..N coppie esplicite. Un’Entity può avere più ruoli e un ruolo può ricorrere per più Entity. Nessun singleton, requisito generale di Stato ACTIVE, backfill, inferenza da metadata o propagazione fra ambiti. Restano autonomi FK primarie, gerarchie, correlazione, rettifica ed efficacia economica.

| Relazione | Chiave primaria | Significato |
| --- | --- | --- |
| `participation_roles` | `scope, code` | Ambito event, operation o project. Codice in collation C conforme a `^[a-z][a-z0-9_]*$`, label non vuota dopo btrim, enabled obbligatorio con default true. |
| `event_entity_roles` | `event_id, entity_id, role_code` | Attribuzione diretta all’evento. Nessun intervallo né registro delle successive bozze NEW. |
| `operation_entity_roles` | `operation_id, entity_id, role_code, valid_from` | Partecipazione all’operazione, anche prima dell’incasso. |
| `project_entity_roles` | `project_id, entity_id, role_code, valid_from` | Partecipazione diretta al contenitore, indipendente dai suoi eventi. |

Ogni tabella di partecipazioni usa FK UUID reali verso il genitore e `public.entities`, ambito generato e FK composta `(scope, role_code)` verso il catalogo. UPDATE e DELETE RESTRICT. Indici su Entity e sulla coppia di catalogo. La vista interna `role_links` unifica la lettura per parent_id. Il tipo `event_fields` rappresenta i campi confrontati di Event.

Per Operation e Project l’indice unico parziale sulla tripla genitore, Entity e ruolo impedisce doppioni attivi. `valid_from` è timestamptz obbligatorio. `valid_to` nullo indica la riga corrente, altrimenti deve superare l’inizio. Il setter chiude le uscite e inserisce gli ingressi allo stesso istante, avanzando di almeno un microsecondo rispetto all’ultimo estremo del genitore. Rientrare crea un nuovo intervallo. La disabilitazione impedisce nuove attribuzioni ma conserva le precedenti. Le etichette sono quelle lette dal catalogo, senza versionamento del testo.

### Contratto delle funzioni applicative

- `role_catalog(text)` restituisce code e label abilitati nell’ambito. `read_roles(text,uuid)` restituisce entity_id, role_code, role_label, enabled, valid_from e valid_to anche per gli intervalli chiusi. Per Event le due date sono nulle. Zero righe non dimostrano l’esistenza del genitore.
- `set_operation_roles(uuid,jsonb,jsonb)` e `set_project_roles(uuid,jsonb,jsonb)` ricevono ID, insieme corrente atteso e insieme desiderato. In READ COMMITTED acquisiscono il lock advisory transazionale per genitore, verificano esistenza e atteso. Invariato restituisce false senza aggiornare. Un delta applicato restituisce true.
- `save_event(uuid,jsonb,jsonb,boolean,jsonb,jsonb,jsonb)` riceve ID, snapshot atteso, campi desiderati, apertura esplicita, coppie Event attese e desiderate, coppie Operation in apertura. In creazione ID e snapshot atteso sono SQL NULL e l’atteso coppie è `[]`. Senza apertura l’ultimo parametro è SQL NULL. In apertura il riferimento desiderato è nullo e si usa `public.logos_t2_start_operation`. Restituisce una riga con event_id, operation_id e roles Event. Il delta è atomico anche con apertura e coppie dell’Operation.
- Ogni insieme è un array JSON di oggetti con le sole chiavi entity_id e role_code, ordinato per il confronto e privo di doppioni. Lo snapshot comprende raw_input, type, amount numerico o null, unit, event_date ISO YYYY-MM-DD o null, project_id, entity_id e reference_id. In edit la routine blocca la riga FOR NO KEY UPDATE, richiede NEW e confronta i campi e le coppie. A soli ruoli modificati evita l’UPDATE della riga base.
- `event_role_guard` vieta UPDATE diretto delle coppie e limita inserimento e rimozione a NEW. `events_t3_remove_roles` interviene prima del DELETE dell’evento. Un rifiuto differito T2 al COMMIT ripristina anche le coppie. WRITTEN ed ERROR conservano le attribuzioni.
- Errori rilevanti comprendono formato o isolamento non ammesso (22023), doppione (23505), FK o ruolo assente nell’ambito (23503), guardia o ruolo disabilitato in aggiunta (23514), contesa (55P03) e snapshot superato (P0001). Nessuna garanzia generale di idempotenza.

### Conteggio per coppia in M05/T4

D-M05-04 è soddisfatta nel perimetro qualificato mediante le partecipazioni T3 (percorso A). La cucciolata ASPRI è un esempio di Project con relazioni persistenti verso Entity distinte. La base universale non fissa codici genitoriali né impone due partecipazioni a ogni Project. La futura istanza definisce la popolazione pertinente, il significato delle posizioni e le eventuali regole settoriali in scrittura.

La [prova del 20 dicembre](LOGOS_SUPABASE_RUNTIME_REAL.md#riscontri-m05t4) ha usato questa lettura dimostrativa, senza installare vista, routine o report.

1. Delimitare i Project da contare. Nel collaudo si usano i due UUID delle fixture, senza classificazione automatica delle cucciolate.
2. In `logos_t3.project_entity_roles` selezionare solo i due codici di ruolo configurati per l’ambito `project` in `logos_t3.participation_roles`. Altri ruoli sul Project non partecipano alla verifica e non lo escludono.
3. Per ciascun istante distinto `t` selezionare gli intervalli con `valid_from <= t AND (valid_to IS NULL OR t < valid_to)`. La validità registrata delle partecipazioni non determina la data biologica della nascita.
4. Raggruppare per `t` e `project_id`. Prima di qualsiasi deduplicazione richiedere insieme `COUNT(*) = 2`, `COUNT(DISTINCT role_code) = 2` e `COUNT(DISTINCT entity_id) = 2`. Una posizione assente o ambigua e il medesimo soggetto in entrambe le posizioni impediscono la qualificazione.
5. Conservare per ogni Project la corrispondenza tra ciascun ruolo e il suo UUID Entity. Solo per la chiave di aggregazione, ordinare i due UUID Entity in senso crescente secondo l’ordine PostgreSQL del tipo `uuid`. A parità di soggetti, invertire le posizioni non crea una seconda coppia.
6. Raggruppare per `t` e coppia normalizzata e calcolare `COUNT(DISTINCT project_id)`. Tenere separati gli istanti. Non unire gli eventi alle partecipazioni, così anche un Project senza eventi conta una volta e più eventi non moltiplicano le righe.

Questi criteri qualificano la lettura. L’unicità attiva della tripla Project–Entity–ruolo non limita il numero di soggetti per ruolo né quello di ruoli per soggetto. La simulazione delle esclusioni non dimostra rifiuti in scrittura.

## M05/T2 — identità delle operazioni e correlazione degli eventi

D-M05-02, D-M05-05 e D-M05-06 qualificano un'identità UUID persistente e non riciclabile per installazione, utilizzabile anche senza incasso. L'operazione è distinta da Event, Project e dalle rettifiche. Ogni evento ha zero o una operazione. Ogni operazione persistita ha almeno un evento, incluso un eventuale `ERROR` come fatto persistito. Correlazione facoltativa ed esplicita, senza backfill.

### Delta R03 installato

Migrazione `20261130211923 / logos_m05_t2_operation_identity_r03` su `logos_template`, secondo il [Verify storico Supabase](LOGOS_SUPABASE_RUNTIME_REAL.md#verifica-storica-supabase-m05t2). Sorgente congelato `LOGOS_M05_T2_SQL_R03_NON_ESEGUIRE_SU_REMOTO.sql`, 12.686 byte, SHA-256 `631d37af2a51d2ae4955082988cfd7ad8420583e6a4442fbe9917f1ec320feeb`.

- La [scheda di `public.operations`](#tabella-operations) descrive i campi, la persistenza e l’uso nel percorso collaudato.
- `events.reference_id` UUID nullable senza default. FK `events_reference_id_fkey` verso `operations.id` con ON UPDATE e ON DELETE RESTRICT. Indice `events_reference_id_idx` sui soli riferimenti non NULL.
- `events_operation_lock` presidia le variazioni di correlazione in READ COMMITTED con lock advisory transazionali. I tre constraint trigger differiti `operations_has_event_on_create`, `events_operation_has_event_on_delete` e `events_operation_has_event_on_update` controllano la cardinalità a fine transazione. Lo spostamento o la rimozione dell'ultimo legame falliscono.
- `logos_t2_start_operation` crea atomicamente la nuova operazione con il primo NEW, anche a partire da un NEW esistente. `logos_t2_set_event_reference` cambia o rimuove esplicitamente il legame di un NEW. I percorsi su NEW esistente confrontano il riferimento atteso. Le RPC usano SECURITY INVOKER, con EXECUTE per `service_role` dalla migrazione e revoca a PUBLIC, anon e authenticated. Il provisioning R01 concede EXECUTE anche al ruolo dedicato `logos_retool_t2`. [RLS e ACL effettive](LOGOS_SUPABASE_RUNTIME_REAL.md#provisioning-postgresql-r01)
- Il NEW conserva `reference_id` salvo modifica esplicita. Per decidere sullo stato, il comando T2 `review` invoca `finish_review` sul server. La RPC `update_event_status` è storica. Gli eventi terminali restano immutabili. Vedere [Schema M10](#schema-m10) per i limiti della protezione per richiesta.

Il Verify strutturale riguarda il catalogo PostgreSQL. Il percorso ibrido ha superato il perimetro UAT nella Draft salvata. [Evidenza e catalogo](LOGOS_SUPABASE_RUNTIME_REAL.md#inventario-postgresql-r03) · [Runtime Retool](LOGOS_RETOOL_RUNTIME_REAL.md#configurazione-effettiva-retool-m05t2)


## Conservazione delle anagrafiche

**Policy approvata dalla Regia dopo M04/Q1.** `INACTIVE` conserva Project o Entity e il relativo storico. L’archiviazione è una funzione distinta dall’inattivazione e richiede una qualificazione funzionale dedicata. `ARCHIVED` indica lo stato futuro da qualificare.

**Funzionalità implementata.** L’Editor Stato consente il passaggio volontario ACTIVE ↔ INACTIVE e la classificazione volontaria dei NULL storici. Mantenere lo Stato lascia invariato anche un valore NULL. Le FK degli eventi impediscono eliminazioni incompatibili in presenza di riferimenti. La conservazione delle FK storiche e le regole per i nuovi collegamenti sono nel [Match Engine](02_LOGOS_Match_Engine.md#contratto-finale-q2--riconoscimento-e-associazione).

**Funzionalità futura.** Archiviazione, stato `ARCHIVED` e procedura amministrativa di eliminazione definitiva restano da realizzare. La procedura dovrà verificare l’assenza di tutti i collegamenti pertinenti prima dell’eliminazione. Le due FK evento vanno considerate insieme alle altre relazioni applicabili. La decisione è successiva alle letture Q1 e mantiene distinti policy, garanzie DB e autorizzazioni operative.

## Snapshot del nodo 14 — integrità referenziale minima degli eventi

La tranche minima P1-01 del nodo `CP-LOGOS-CORE-REF-INTEGRITY-20261028-14`
ha introdotto nel progetto `logos_template` (`utvwefciuxtwoqvvcwel`), schema
`public`, la migrazione `logos_n14_events_reference_integrity_20261028`,
versione Supabase `20261028094937`.

| Vincolo | Riferimento | ON UPDATE | ON DELETE | Differibilità | Stato |
| --- | --- | --- | --- | --- | --- |
| `events_project_id_fkey` | `events.project_id → projects.id` | RESTRICT | RESTRICT | NOT DEFERRABLE | Validato |
| `events_entity_id_fkey` | `events.entity_id → entities.id` | RESTRICT | RESTRICT | NOT DEFERRABLE | Validato |

`project_id` ed `entity_id` restano nullable. Un riferimento non NULL deve
corrispondere a un identificativo esistente. Le restrizioni impediscono
l'aggiornamento dell'identificativo o l'eliminazione del record referenziato
quando incompatibili con gli eventi collegati; non introducono cascade.
Il matching, la risoluzione dell'ambiguità e la scelta dell'associazione
restano nel frontend. Le FK verificano l'esistenza del riferimento, non
la correttezza semantica della scelta né l'unicità dei nomi.

### Evidenze trasferite e limiti

Fonte: checkpoint conversazionale della microsessione tecnica del 28 ottobre
2026, nodo 14, trasferito dall'utente nella continuazione documentale.
T1 associazioni valide, T2 combinazioni NULL, T3 UUID inesistenti respinti,
T4 dati storici conservati, T5 aggiornamenti validi/restrizioni, T6 lifecycle
preservato e T7 RLS/ACL pertinenti conservate: PASS nel perimetro riferito.
Le prove sintetiche SQL sono state annullate senza record persistenti.
T8: due modifiche reali effettuate dall'utente nella Draft Retool senza errori,
PASS circoscritto; non è un collaudo dell'intera app.

Il controllo Supabase post-T8 riportato dal checkpoint attesta entrambe le
FK validate e zero riferimenti orfani; conteggi e NULL sono fotografati in
`LOGOS_SUPABASE_RUNTIME_REAL.md`. Non sono nuove letture LIVE di questa
revisione. Nessuna modifica a colonne, RPC, policy RLS, trigger lifecycle,
codice Retool o altre tabelle è attribuita al nodo 14.

Alla data del nodo 14, l'evidenza contribuiva a CF-02/VF-02 e M04 era
parziale. Le FK preservano gli UUID. Editor N16/N20 e creazione N18
usano i campi esistenti. Residui G11 e protezione avanzata dai duplicati
sono distinti. Per lo stato M04 pubblicato e M05/T1 vedere State.

### Provenienza documentale

Preimage locale completa v12, coerente con il blob canonico di
`moody58/LOGOS`, `main`, SHA `dfd05371a9ee1951a417522cf75de8b5c878463c`.
La v13 era una postimage proposta del nodo 14. Le iscrizioni storiche
di schema invariato valgono per i singoli interventi indicati, alla
propria data.
alla migrazione referenziale del nodo 14.

## Sicurezza e protezioni database consolidate dai nodi 07/08

Il modello conserva parsing, normalizzazione e matching nel frontend.
Supabase applica anche protezioni del lifecycle e dell'accesso: non è più
corretto descriverlo come privo di guardie database.

La funzione `public.logos_events_lifecycle_guard()` e i trigger
`events_lifecycle_row_guard` / `events_lifecycle_truncate_guard` provengono
dalla migrazione `guard_events_lifecycle_p0_20261027` (`20261027160034`).
Il contratto completo degli stati e dei limiti di DELETE NEW/TRUNCATE è
in `03_LOGOS_Event_Lifecycle.md`; qui si registrano oggetti e autorizzazioni.

| Oggetto | Assetto attestato dal checkpoint conclusivo 08 |
| --- | --- |
| projects / entities | RLS abilitata, nessuna policy permissiva introdotta; CRUD formalmente conservati per anon/authenticated |
| projects / entities | TRUNCATE, REFERENCES, TRIGGER, MAINTAIN revocati da anon/authenticated |
| events | RLS rimasta attiva; eliminate Allow select events, Allow insert events, Allow update events; zero policy nel Verify del delta |
| events | CRUD formalmente conservati; quattro privilegi aggiuntivi revocati da anon/authenticated |
| system_logs | Protezioni RLS e restrizioni dei privilegi applicate e verificate nel nodo 08; il checkpoint finale non dettaglia tutte le ACL né i relativi identificativi di migrazione |
| update_event_status(text,text) | EXECUTE revocato da PUBLIC, anon e authenticated; conservato per service_role |
| service_role | Privilegi previsti conservati e BYPASSRLS attestato nel Verify storico; la RLS non limita questa connessione privilegiata |

CRUD concesso a un ruolo non equivale ad accesso alle righe: con RLS attiva
e nessuna policy applicabile, anon/authenticated non ottengono tale accesso.
La RPC è `SECURITY INVOKER`; definizione, parametri e search_path sono rimasti
invariati nell'ultimo delta. I controlli delle transizioni sono nei trigger,
non vengono attribuiti al corpo della RPC.

Migrazioni denominate nel checkpoint 08:

- `logos_n08_enable_rls_projects_entities_20261027`.
- `logos_n08_events_acl_policies_rpc_20261027`.

Le revoche ACL manuali di projects/entities e gli altri passaggi precedenti
non diventano automaticamente migrazioni versionate. Non si inventano
nomi, versioni o SQL non presenti nelle fonti acquisite. Gli identificativi
non dettagliati nel checkpoint finale restano da recuperare dalle prove
originarie soltanto se necessari a una riproduzione esecutiva.

Il Security Advisor, dopo la RLS projects/entities, non riportava i precedenti
RLS Disabled e riportava informazioni RLS Enabled No Policy. Non fu eseguito
un ulteriore Advisor dopo l'ultima migrazione events; non si dichiara una
certificazione globale né la correzione del warning storico search_path.

### Provisioning futuro e Data API

Il changelog ufficiale Supabase del 28 aprile 2026 annuncia l'estensione
ai progetti esistenti dal 30 ottobre 2026 della mancata esposizione automatica
delle nuove tabelle public. I GRANT delle tabelle esistenti restano conservati.
Per nuove tabelle esposte via Data API, il provisioning dovrà versionare
i privilegi espliciti dei soli ruoli previsti, insieme alla RLS e alle policy
necessarie al modello scelto. Non concedere automaticamente accesso ad anon
o authenticated; BYPASSRLS non sostituisce i privilegi sugli oggetti.
Questa nota non attesta rollout o impostazioni live di logos_template.
Fonte: https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically

Restano approvate installazioni ASPRI/ADEXIMA indipendenti con database e
risorse separati, da un Core comune. Nessuna multi-tenancy, nuovo database,
release o creazione delle istanze deriva da questa revisione.

### Provenienza e limiti della riconciliazione

Riconciliazione documentale del 27 ottobre 2026, nodo
`CP-LOGOS-DOC-RUNTIME-ALIGN-20261027-09`, sulle preimage locali della repository
`moody58/LOGOS`, branch `main`, commit documentale
`abfd708f791bf66520fa720d954df43526d0fe67`.
Le prove tecniche sono quelle dei checkpoint conclusivi 07 e 08, recuperati
dalle conversazioni originali «Protezione lifecycle Core» e «Verifica sicurezza RLS».
Questa revisione non costituisce una nuova lettura live di Retool o Supabase.
I collaudi e i punteggi CQD precedenti conservati nel seguito appartengono
ai rispettivi contesti storici; non certificano nuovamente l'intera app al 27 ottobre.


------------------------------------------------
CQD — VALIDAZIONE STORICA DELLA BASELINE PRECEDENTE
------------------------------------------------

C (Completezza): 10/10  
- tutte le tabelle documentate  
- campi reali allineati  
- comportamento runtime incluso  
- update flow documentato  
- normalization base lato frontend integrata  
- duration normalization lato frontend integrata  
- type classification base lato frontend integrata  
- Match Engine Unification First Controlled Level integrato  
- utilizzo reale di events.type documentato  
- utilizzo più coerente di events.project_id / events.entity_id documentato  
- schema invariato esplicitato  
- Project / Entity Create Suggestion First Controlled Level integrato
- insert_project / insert_entity documentati come scritture controllate lato Retool
- popolamento projects/entities da UI documentato
- confermato che la creazione inline non modifica schema DB
- confermato che create_suggestion_state non viene persistito
- Command Intent — Create Project / Entity integrato
- confermato che command_intent_state non viene persistito
- confermato che Command Intent è gestito lato Retool
- confermato schema DB invariato dopo Command Intent
- confermato che nessun comando puro crea record in events
- confermato che insert_project / insert_entity sono riusati anche da Command Intent
- confermato che feedback_mode non viene persistito
- confermato che container_command_intent non modifica schema DB
- Documentation Architecture Audit / Redundancy Reduction integrato
- responsabilità canonica del documento esplicitata
- richiami canonici ai documenti tecnici collegati aggiunti
- confermato schema DB invariato dopo UX Mobile Coherence Pass
- confermato schema DB invariato dopo UI Readiness / Visibility Aggregator
- confermato schema DB invariato dopo Preview Analysis State
- confermato schema DB invariato dopo Input Analysis Result
- confermato schema DB invariato dopo Visibility Migration Completion
- confermato schema DB invariato dopo Linting / Retool Query Safety Pass
- confermato che input_analysis_result, preview_analysis_state, ui_visibility_mode e ui_visibility_state non vengono persistiti
- DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL assorbito nel documento
- politica core neutra ma vertical-ready documentata
- policy project/entity/type/parent/metadata consolidata senza modifiche schema
- stato reale export Supabase projects/entities/events/system_logs recepito in forma sintetica
- acquisita la fotografia anteriore a M05/T1, quando parent_project_id e parent_entity_id erano dormienti
- confermato che metadata è campo strategico futuro ma non valorizzato dall’input evento rapido
- confermata distinzione tra duplicate alert futuro e merge/deduplicazione non attivi

Q (Qualità): 9.5/10  
- struttura corretta  
- schema invariato esplicitato  
- append-only controllato documentato  
- interpretazione nel frontend e vincoli di integrità nel database
- chiarito che le durate certe vengono salvate in minuti canonici  
- chiarito che type viene deciso lato Retool e salvato nel DB  
- chiarito che project/entity matching viene deciso lato Retool  
- chiarito che il DB non decide type  
- chiarito che il DB non decide project/entity  
- limiti versioning / relazioni / output esplicitati  
- chiarito che projects/entities possono ora essere popolati da creazione inline controllata
- chiarito che il DB non interpreta suggestion
- chiarito che il DB non distingue evento operativo da command intent
- chiarito che nessun audit trail dedicato è stato introdotto
- chiarito che il DB non interpreta command intent
- chiarito che il DB non distingue input evento da comando puro
- chiarito che command_intent_state resta runtime frontend
- chiarito che i comandi puri vengono esclusi dal save flow evento lato Retool
- chiarito che project/entity creati da command sono normali record projects/entities
- chiarito che Command Intent non introduce deduplicazione strutturale DB
- rafforzato il ruolo del documento come fonte madre dello schema DB
- chiarito che i layer UI/readiness/preview non modificano Supabase
- chiarito che State, Roadmap e Gap Register non duplicano più il dettaglio tecnico DB
- ridotto rischio di interpretare helper Retool come campi DB
- chiarita distinzione tra valore tecnico DB e label UI italiane per i type project/entity
- chiarito che type project/entity descrive la natura dell’oggetto, non il ruolo occasionale
- chiarito che parent non rappresenta alias, duplicato o match testuale
- chiarito che metadata deve restare profilo guidato e non contenitore caotico

D (Deployabilità): 10/10  
- documento utilizzabile come riferimento AS-IS  
- coerente con Supabase runtime  
- non introduce modifiche schema non implementate  
- conferma schema invariato dopo Duration Normalization  
- conferma schema invariato dopo Type Classification Base  
- conferma schema invariato dopo Match Engine Unification First Controlled Level  
- conferma schema invariato dopo Project / Entity Create Suggestion First Controlled Level
- insert_project validato su DB reale
- insert_entity validato su DB reale
- evento con project_id/entity_id creati inline validato
- conferma schema invariato dopo Command Intent — Create Project / Entity
- command create project validato tramite insert_project esistente
- command create entity validato tramite insert_entity esistente
- comandi puri non salvano events validato runtime
- nessun campo command_intent aggiunto
- nessuna tabella command_intent aggiunta
- documento coerente con la Documentation Architecture Audit / Redundancy Reduction
- pronto come fonte canonica per future sessioni DB / Supabase
- nessuna migrazione Supabase richiesta
- nessuna modifica schema richiesta
- nessuna migrazione richiesta dopo il checkpoint Data Structure / Entity Hierarchy
- nessuna modifica runtime Retool richiesta dal recepimento della policy
- pronto come fonte canonica per il futuro nodo Project / Entity Guided Mode — Readiness & Minimum Scope

------------------------------------------------
SCOPO DEL DOCUMENTO
------------------------------------------------

Definire la struttura dati reale del sistema LOGOS
basata su Supabase / PostgreSQL.

Il documento descrive:

- tabelle
- campi
- comportamento reale
- limiti attuali
- rapporto tra schema DB e runtime Retool
- stato dei dati dopo Normalization Layer Base
- stato dei dati dopo Duration Normalization Base
- stato dei dati dopo Type Classification Base
- stato dei dati dopo Match Engine Unification First Controlled Level
- stato dei dati dopo Project / Entity Create Suggestion First Controlled Level
- popolamento controllato di projects/entities tramite Retool
- assenza di modifiche schema dopo creazione inline project/entity
- stato dei dati dopo Command Intent — Create Project / Entity
- assenza di modifiche schema dopo Command Intent
- Command Intent come logica frontend Retool non persistita
- esclusione dei comandi puri dalla tabella events
- riuso di insert_project / insert_entity anche da command
- feedback_mode come stato UI non persistito
- stato DB dopo UX Mobile Coherence Pass
- stato DB dopo UI Readiness / Visibility Aggregator
- stato DB dopo Preview Analysis State
- stato DB dopo Input Analysis Result
- stato DB dopo Input Analysis Result — Visibility Migration Completion
- stato DB dopo Linting / Retool Query Safety Pass
- assenza di persistenza per ui_visibility_mode
- assenza di persistenza per ui_visibility_state
- assenza di persistenza per preview_analysis_state
- assenza di persistenza per input_analysis_result
- assenza di modifiche schema dopo i nodi UI/readiness/visibility
- policy data structure project/entity post checkpoint
- distinzione project/entity come contenitore operativo vs soggetto coinvolto
- type project/entity come natura dell’oggetto
- parent_project_id / parent_entity_id come riferimenti monogenitore attivi per D-M05-01, con definizioni R02 e vincoli nel contratto delle gerarchie stabili
- metadata come campo strategico per profili guidati futuri
- duplicati / alias / data hygiene come limiti e sviluppi futuri non attivi
- conferma che il checkpoint è temporaneo e assorbito nei documenti canonici

------------------------------------------------
RESPONSABILITÀ CANONICA DEL DOCUMENTO
------------------------------------------------

Questo documento è fonte canonica per:

- schema DB LOGOS reale
- tabelle Supabase / PostgreSQL
- events
- projects
- entities
- system_logs
- campi persistiti
- campi non utilizzati
- campi non esistenti
- comportamento DB con protezioni lifecycle e accesso
- impatto DB di insert_event / update_event
- impatto DB di insert_project / insert_entity
- relazione tra frontend Retool e Supabase
- limiti attuali del modello dati
- trigger lifecycle e protezioni di accesso, senza parsing o matching DB
- assenza di audit trail dedicato
- assenza di retro-normalizzazione
- assenza di payload strutturato
- vincoli operativi su future modifiche schema
- policy project/entity/type/parent/metadata a livello schema
- distinzione tra core neutro e vertical-ready
- valori tecnici consigliati per type project/entity
- limiti attuali di parent_project_id / parent_entity_id
- limiti attuali di metadata
- limiti attuali su duplicati, alias e data hygiene

Questo documento NON è fonte canonica completa per:

- input flow / parser / normalization nel dettaglio runtime frontend
- Match Engine project/entity nel dettaglio runtime frontend
- lifecycle evento nel dettaglio UI/applicativo completo
- componenti / query / Hidden Retool completi
- Preview / Sintesi / hint / warning completi
- runtime Retool as-is completo
- roadmap / priorità / gap governance

Fonti canoniche collegate:

- 01_LOGOS_Input_System per input flow, parser, normalization, duration normalization, type classification base nel contesto input, Command Intent, create_suggestion_state e input_analysis_result.
- 02_LOGOS_Match_Engine per project_state / entity_state / matches / isAmbiguous / singleMatch / moreSpecificMatches / confirm guard matching.
- 03_LOGOS_Event_Lifecycle per lifecycle evento, edit, no-op, cancel, NEW / WRITTEN / ERROR e processing.
- 04_LOGOS_Retool_Architecture per componenti, query, Hidden, button_input_confirm, insert_event, update_event, insert_project, insert_entity e wiring Retool.
- 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning, label visuali e micro-copy.
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is.
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase / persistenza protetta.

Nota post Pacchetto B:

State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo dello schema DB.
Il dettaglio completo del modello dati resta in questo documento e nei documenti canonici collegati.

------------------------------------------------
PRINCIPIO ARCHITETTURALE
------------------------------------------------

Il database applica protezioni lifecycle e accesso; parsing, normalizzazione e matching restano nel frontend.

NON contiene:

- logica di business
- interpretazione e validazione semantica completa dei dati
- trasformazioni dati
- parsing
- matching
- normalizzazione
- classificazione autonoma tipo evento
- matching autonomo project/entity
- creazione automatica project/entity
- logica di suggestion project/entity
- command intent
- command_intent_state
- routing command intent
- distinzione autonoma tra evento e comando puro
- feedback_mode
- container_command_intent
- ui_visibility_mode
- ui_visibility_state
- preview_analysis_state
- input_analysis_result
- readiness UI
- visibility UI
- canShowEventPreview
- canShowCommandContainer
- canShowEventData
- canShowAssociationSuggestions
- canShowConfirm
- canConfirm
- button_input_confirm.Disabled
- stato Hidden componenti Retool
- stato loading/cancel/input container
- audit trail automatico per creazione project/entity
- audit trail automatico per creazione project/entity da command
- deduplicazione strutturale project/entity da command
- disambiguazione autonoma

---

Il database:

- memorizza eventi
- garantisce persistenza
- espone dati a Retool
- conserva lo stato corrente dell’evento
- distingue la riga originale dalla [versione efficace](#schema-m10) e conserva le decisioni e i legami di rimborso

---

Nota:

La normalizzazione base introdotta nel sistema avviene lato Retool,
prima di insert/update.

Supabase riceve già:

- amount numerico
- unit testuale normalizzata
- raw_input preservato
- durate certe ore/minuti normalizzate in minuti
- type determinato lato Retool per l’input ordinario

Nota Duration Normalization:

La normalizzazione durata avviene lato Retool.

Il database NON calcola durate,
NON converte ore/minuti,
NON interpreta giorni/settimane.

Riceve solo il payload già normalizzato dal frontend.

Nota Type Classification Base:

La classificazione type dell’input ordinario avviene lato Retool. Nel rimborso guidato M10 il database determina il tipo opposto a quello della fonte.

Per l’input ordinario il database NON decide type,
NON corregge type,
NON distingue autonomamente Spesa/Incasso/Tempo/Evento.

Riceve solo il valore già determinato dal frontend tramite:

select1.value
→ payload.type
→ events.type

Nota terminologica:

select1 è un componente UI Select di Retool,
non una query.

Nota Match Engine Unification First Controlled Level:

Il matching project/entity avviene lato Retool.

Il database NON decide project_id,
NON decide entity_id,
NON corregge associazioni,
NON risolve ambiguità,
NON crea project/entity automaticamente.

Riceve solo i valori già scelti o confermati dal frontend tramite:

project_state / entity_state
→ select_project.value / select_entity.value
→ payload.project_id / payload.entity_id
→ events.project_id / events.entity_id

Se non esiste match, o l’utente non seleziona project/entity,
i campi restano null.

Se esiste ambiguità non risolta,
il frontend blocca la conferma.

Se l’ambiguità viene risolta manualmente,
il frontend consente il salvataggio.

Nota Project / Entity Create Suggestion First Controlled Level:

La creazione guidata project/entity avviene lato Retool.

Il database NON propone project/entity.
Il database NON decide se creare project/entity.
Il database NON interpreta no-match.
Il database NON interpreta command intent.
Il database NON salva suggestion state.

Retool può ora eseguire:

insert_project
insert_entity

solo dopo conferma esplicita dell’utente.

Dopo creazione project/entity:

- projects / entities vengono aggiornate
- select_project / select_entity vengono valorizzate lato frontend
- l’evento NON viene salvato automaticamente
- l’utente deve confermare manualmente l’evento

Catena project:

create_suggestion_state
→ input_new_project_name
→ insert_project
→ projects
→ projects_list refresh
→ select_project.value
→ events.project_id su conferma evento

Catena entity:

create_suggestion_state
→ input_new_entity_name
→ insert_entity
→ entities
→ entities_list refresh
→ select_entity.value
→ events.entity_id su conferma evento

Nota Command Intent — Create Project / Entity:

Il Command Intent avviene lato Retool.

Il database NON interpreta frasi come:

- crea
- crea progetto Villa Nuova
- crea entità Patrizio
- modifica evento

Il database NON decide se un input è evento ordinario o comando puro.

Retool può eseguire:

- insert_project
- insert_entity

anche da Command Intent,
ma solo dopo conferma esplicita dell’utente.

Dopo creazione project/entity da command:

- projects / entities vengono aggiornate
- viene mostrato feedback UI temporaneo
- nessun record viene creato in events
- nessun evento NEW nasce automaticamente
- feedback_mode non viene salvato nel DB

Catena command project:

command_intent_state
→ container_command_intent
→ btn_command_create_project
→ insert_project
→ projects
→ projects_list refresh
→ feedback project_created
→ nessun insert_event

Catena command entity:

command_intent_state
→ container_command_intent
→ btn_command_create_entity
→ insert_entity
→ entities
→ entities_list refresh
→ feedback entity_created
→ nessun insert_event

Catena command guida evento:

command_intent_state
→ container_command_intent
→ btn_command_go_events
→ Lista eventi
→ nessun update_event
→ nessuna modifica DB

Nota UI Readiness / Preview Analysis State / Input Analysis Result:

I layer seguenti sono runtime frontend Retool e NON vengono persistiti nel DB:

- ui_visibility_mode
- ui_visibility_state
- preview_analysis_state
- input_analysis_result

Il database NON salva:

- readiness
- visibility
- raw / selection / effective state
- hasHints
- hasWarning
- hasBlockingAmbiguity
- statusLabel
- canShowEventPreview
- canShowCommandContainer
- canShowEventData
- canShowAssociationSuggestions
- canShowConfirm
- canConfirm

La Visibility Migration Completion ha modificato gli Hidden dei componenti Retool,
non lo schema Supabase.

Il Linting / Retool Query Safety Pass ha eliminato query Retool legacy unused,
non campi o tabelle DB.

Regola:

Supabase riceve solo i payload finali delle query di scrittura confermate.
Non riceve lo stato interno dei layer UI/readiness/preview.


------------------------------------------------
POLICY DATA STRUCTURE / PROJECT-ENTITY — POST CHECKPOINT 2026-06-23
------------------------------------------------

Origine:

CHECKPOINT — DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL

Stato:

- policy assorbita nel documento canonico 05_LOGOS_Database_Schema
- nessuna modifica schema DB eseguita
- nessuna migrazione Supabase eseguita
- nessuna modifica runtime Retool eseguita
- checkpoint temporaneo archiviabile dopo aggiornamento degli altri documenti canonici

------------------------------------------------
PRINCIPIO CORE
------------------------------------------------

LOGOS non deve essere un gestionale verticale hard-coded.

LOGOS deve essere un core estendibile e vertical-ready.

Definizione:

LOGOS mantiene un core neutro, stabile e coerente,
ma deve poter sostenere profili applicativi futuri tramite:

- type
- parent_project_id / parent_entity_id
- metadata
- modalità guidate project/entity
- feedback utente
- controlli anti-duplicazione

Formula decisionale:

vertical-ready, non vertical-hardcoded.

Conseguenze:

- non introdurre ora campi rigidi per ASPRI
- non introdurre ora campi rigidi per ADEXIMA
- non anticipare dashboard o KPI verticali
- non trasformare input evento rapido in gestionale complesso
- preparare metadata e profili utili a casi reali futuri
- mantenere il core abbastanza neutro da sostenere più istanze

------------------------------------------------
FOTOGRAFIA STORICA DELL’EXPORT SUPABASE — GIUGNO 2026
------------------------------------------------

Export analizzati:

- projects_rows.csv
- entities_rows.csv
- events_rows.csv
- system_logs_rows.csv

Sintesi:

- projects: 32 record
- entities: 30 record
- events: 266 record
- system_logs: 4 record

Projects:

- parent_project_id sempre vuoto
- type valorizzato solo in un caso rilevato
- status sempre ACTIVE
- rilevato un project senza nome
- nessun duplicato esatto normalizzato sul nome
- molti project non ancora usati o derivati da test/sviluppo

Entities:

- parent_entity_id sempre vuoto
- type quasi sempre vuoto
- status sempre vuoto
- metadata sempre {}
- rilevata una entity senza nome
- rilevato duplicato esatto Cliente Test
- entities contiene già persone, organizzazioni, animali, fornitori, referenti e record test

Events:

- molti eventi ancora NEW
- project_id e entity_id valorizzati solo su una parte degli eventi
- nessun riferimento project/entity orfano rilevato negli export
- payload quasi sempre {}
- dati ancora influenzati da sviluppo/test

Conclusione:

Il DB attuale contiene già campi utili per evolvere,
ma non deve attivare automaticamente gerarchie, metadata strutturati,
alias o deduplicazione senza modalità guidata e nodo dedicato.

------------------------------------------------
PROJECT — POLICY
------------------------------------------------

Project rappresenta un contenitore operativo dell’evento.

Può indicare:

- ambito
- luogo
- lavoro
- commessa
- progetto interno
- area operativa
- workspace applicativo

Regola utente:

se risponde a “su quale ambito / luogo / progetto / lavoro?”,
tende a essere project.

Esempi:

- ASPRI
- ADEXIMA
- Casa
- Casa Mare
- Villa Sierri
- Lavoro
- Ristrutturazione Bagno
- CEAS

Project non deve normalmente rappresentare:

- persona
- animale
- azienda come soggetto
- cliente come controparte
- fornitore
- referente

Eccezione:

un nome può essere project se rappresenta un contenitore operativo,
non il soggetto.

------------------------------------------------
ENTITY — POLICY
------------------------------------------------

Entity rappresenta un soggetto coinvolto nell’evento.

Può indicare:

- persona
- organizzazione
- azienda
- cliente
- fornitore
- referente
- tecnico
- animale
- soggetto generico

Regola utente:

se risponde a “chi / con chi / per chi / da chi?”,
tende a essere entity.

Esempi:

- Mario
- Mario Rossi
- Alfie
- Ikea
- Amazon
- Leroy Merlin
- Allevamento Aspri
- Referente Kappa

------------------------------------------------
TYPE PROJECT / ENTITY — POLICY
------------------------------------------------

Principio:

type deve indicare la natura dell’oggetto,
non il ruolo occasionale.

Esempi:

- Mario è person, anche se può essere cliente, referente o tecnico
- Ikea è organization, anche se può essere fornitore
- Alfie è animal, anche se appartiene a un contesto ASPRI
- Villa Sierri può essere location/job come project, non entity

Lingua:

- chiavi DB tecniche in inglese
- label UI in italiano

Motivo:

- il DB mantiene valori stabili
- l’utente vede testi italiani
- le label possono cambiare senza migrare dati
- il core resta più adatto a integrazioni future

Entities type base — valori DB consigliati:

- person
- organization
- animal
- generic

Entities type base — label UI:

- Persona
- Organizzazione
- Animale
- Generica

Projects type base — valori DB consigliati:

- workspace
- location
- job
- internal
- generic

Projects type base — label UI:

- Area / Sistema
- Luogo
- Lavoro / Intervento
- Interno
- Generico

Vincolo:

non introdurre type verticali specifici ora.

Evitare nel core:

- dog
- cantiere_adexima
- cliente_aspri
- cucciolata
- preventivo
- lead
- pratica
- ordine

Questi elementi possono essere supportati in futuro tramite:

- metadata profile
- relazioni dedicate
- moduli verticali futuri

Non devono diventare type base del core.

------------------------------------------------
## Gerarchie stabili — contratto D-M05-01

D-M05-01, approvata in P1-02 e attuata in M05/T1, usa `projects.parent_project_id` verso `projects.id` e `entities.parent_entity_id` verso `entities.id`. Ogni figlio ha zero o un superiore e ogni superiore zero o più figli. Gli UUID restano le identità. `NULL` identifica il primo livello. Nel perimetro T1 si leggono superiore, figli diretti e discendenti senza cambiare identità o classificazione. Un superiore inattivo o con stato non definito non viene staccato automaticamente.

Il legame esprime una struttura stabile, per esempio un contenitore e un sottocontenitore. Alias, omonimie, similarità testuali, ruolo occasionale, correlazioni di operazione e genealogia a due genitori appartengono a contratti separati. `metadata` resta descrittivo. Le FK primarie degli eventi non cambiano. D-M05-02/05/06 sono attuate nel perimetro T2 collaudato. D-M05-03 è attuata in T3. D-M05-04 è soddisfatta in T4 mediante [partecipazioni multiple](#conteggio-per-coppia-in-m05t4), senza modificare i parent. [Contratto minimo P1-02](https://chatgpt.com/library?file_id=libfile_a677c7f29fd8819189daa54ce6b28954&account_id=personal)

### Vincoli e concorrenza

- Entrambe le FK sono validate, nullable e `ON UPDATE RESTRICT ON DELETE RESTRICT`. Il riferimento a UUID inesistente e il DELETE di un superiore ancora referenziato sono respinti con `23503`. Indici B-tree parziali sulle colonne parent, per i soli valori non nulli.
- Entrambi i CHECK respingono l'auto-parent. I trigger `BEFORE INSERT OR UPDATE FOR EACH ROW` invocano la guardia condivisa. Il ramo UPDATE a parent identico e il ramo parent NULL, incluse le rimozioni, rientrano prima dei controlli di isolamento e del lock.
- Nuove assegnazioni non nulle passano solo in `READ COMMITTED`, con visibilità integrale del grafo. La funzione è `SECURITY INVOKER`, `VOLATILE` e con `search_path` vuoto. Se `row_security_active` è vero per il ruolo effettivo, rifiuta l'assegnazione invece di validare una catena parziale. RLS è abilitata sulle tabelle.
- Il lock transaction-level `pg_advisory_xact_lock(910415, 1)` per Projects e `pg_advisory_xact_lock(910415, 2)` per Entities precede la CTE ricorsiva sugli antenati. Il confronto con l'UUID figlio e il controllo dei già visitati rifiutano cicli con `23514`. Le prove coprono un caso concorrente principale per grafo. Varianti inverse, abort di A e deadlock esteso non eseguiti. [Verifiche Supabase](LOGOS_SUPABASE_RUNTIME_REAL.md#verifica-supabase-m05t1).
- La migrazione revoca `EXECUTE` a `PUBLIC`. Nel catalogo effettivo sono presenti gli assignment espliciti di `postgres`, `anon`, `authenticated` e `service_role`. Ciò descrive l'ACL effettiva della funzione trigger e non sostituisce le regole di visibilità o i grant delle tabelle.

### DDL R02 installata

Migrazione `20261124205352`, `logos_m05_t1_parent_guards_r02`, su `logos_template`. Il wrapper storico assicurava timeout locali, lock esclusivo delle due tabelle e colonne parent ancora vuote, nella transazione del runner. Qui sono riportate le istruzioni di schema effettivamente registrate, separate dal wrapper e dai commenti procedurali. Il corpo della funzione corrisponde byte per byte alla colonna `pg_proc.prosrc` (SHA-256 `c90ba60e9bc53493498eee64b6b12585123ab37b8a8c427263f87a8c6f988161`). Statement integrale del ledger SHA-256 `cb3a82e8be07d0c198718117bea3081bf847972001668148fcbff29083bf0f1a`. Definizioni, stato e ricevuta in [Supabase Runtime](LOGOS_SUPABASE_RUNTIME_REAL.md#verifica-supabase-m05t1).

```sql
ALTER TABLE public.projects
  ADD CONSTRAINT projects_parent_not_self
  CHECK (parent_project_id IS NULL OR parent_project_id <> id);

ALTER TABLE public.entities
  ADD CONSTRAINT entities_parent_not_self
  CHECK (parent_entity_id IS NULL OR parent_entity_id <> id);

ALTER TABLE public.projects
  ADD CONSTRAINT projects_parent_project_fkey
  FOREIGN KEY (parent_project_id)
  REFERENCES public.projects(id)
  ON UPDATE RESTRICT ON DELETE RESTRICT;

ALTER TABLE public.entities
  ADD CONSTRAINT entities_parent_entity_fkey
  FOREIGN KEY (parent_entity_id)
  REFERENCES public.entities(id)
  ON UPDATE RESTRICT ON DELETE RESTRICT;

CREATE INDEX projects_parent_project_id_idx
  ON public.projects (parent_project_id)
  WHERE parent_project_id IS NOT NULL;

CREATE INDEX entities_parent_entity_id_idx
  ON public.entities (parent_entity_id)
  WHERE parent_entity_id IS NOT NULL;

-- Una sola guardia universale, vincolata a questi due trigger/tabelle.
-- SECURITY INVOKER: la lettura dell'intera catena richiede visibilità
-- completa delle righe al ruolo scrivente. Verificare questo gate nell'uso
-- applicativo effettivo e nelle future istanze con RLS differente.
-- La serializzazione advisory riduce il rischio di write skew fra due
-- aggiornamenti parent in transazioni READ COMMITTED. La garanzia
-- concorrente deve essere ancora verificata con due sessioni reali.

CREATE FUNCTION public.logos_parent_cycle_guard()
RETURNS trigger
LANGUAGE plpgsql
SECURITY INVOKER
SET search_path = ''
AS $function$
DECLARE
  v_parent uuid;
  v_old_parent uuid;
  v_parent_column text;
  v_table text;
  v_graph integer;
  v_has_cycle boolean;
BEGIN
  IF TG_TABLE_SCHEMA <> 'public' THEN
    RAISE EXCEPTION 'LOGOS_PARENT: unsupported schema'
      USING ERRCODE = '23514';
  END IF;

  IF TG_TABLE_NAME = 'projects' THEN
    v_table := 'projects';
    v_parent_column := 'parent_project_id';
    v_graph := 1;
    v_parent := NEW.parent_project_id;
    IF TG_OP = 'UPDATE' THEN
      v_old_parent := OLD.parent_project_id;
    END IF;
  ELSIF TG_TABLE_NAME = 'entities' THEN
    v_table := 'entities';
    v_parent_column := 'parent_entity_id';
    v_graph := 2;
    v_parent := NEW.parent_entity_id;
    IF TG_OP = 'UPDATE' THEN
      v_old_parent := OLD.parent_entity_id;
    END IF;
  ELSE
    RAISE EXCEPTION 'LOGOS_PARENT: unsupported table'
      USING ERRCODE = '23514';
  END IF;

  IF TG_OP NOT IN ('INSERT', 'UPDATE') THEN
    RAISE EXCEPTION 'LOGOS_PARENT: unsupported operation'
      USING ERRCODE = '23514';
  END IF;

  IF TG_OP = 'UPDATE' AND v_parent IS NOT DISTINCT FROM v_old_parent THEN
    RETURN NEW;
  END IF;

  -- L'assenza di padre e la rimozione volontaria non possono creare cicli.
  IF v_parent IS NULL THEN
    RETURN NEW;
  END IF;

  IF v_parent = NEW.id THEN
    RAISE EXCEPTION 'LOGOS_PARENT: self-parent forbidden'
      USING ERRCODE = '23514';
  END IF;

  -- Non attestare protezione concorrente con snapshot stale.
  IF pg_catalog.current_setting('transaction_isolation') <> 'read committed' THEN
    RAISE EXCEPTION 'LOGOS_PARENT: parent writes require READ COMMITTED'
      USING ERRCODE = '23514';
  END IF;

  -- Fail-closed: una policy RLS attiva potrebbe rendere invisibili
  -- alcuni antenati e consentire falsi negativi nella ricerca dei cicli.
  -- Con ruoli RLS-attivi il percorso parent è bloccato finché il modello
  -- di autorizzazione non viene qualificato esplicitamente.
  IF pg_catalog.row_security_active(
    (CASE WHEN v_graph = 1
          THEN 'public.projects'::regclass
          ELSE 'public.entities'::regclass
     END)::oid
  ) THEN
    RAISE EXCEPTION 'LOGOS_PARENT: full ancestor visibility required'
      USING ERRCODE = '23514';
  END IF;

  -- Lock transaction-level, distinta per il grafo Project ed Entity.
  PERFORM pg_catalog.pg_advisory_xact_lock(910415, v_graph);

  EXECUTE pg_catalog.format($walk$
    WITH RECURSIVE ancestors (id, parent_id, visited, loop) AS (
      SELECT p.id, p.%1$I, ARRAY[p.id], FALSE
      FROM public.%2$I AS p
      WHERE p.id = $1

      UNION ALL

      SELECT p.id,
             p.%1$I,
             a.visited || p.id,
             p.id = ANY(a.visited)
      FROM public.%2$I AS p
      JOIN ancestors AS a ON p.id = a.parent_id
      WHERE NOT a.loop
    )
    SELECT COALESCE(BOOL_OR(id = $2 OR loop), FALSE)
    FROM ancestors
  $walk$, v_parent_column, v_table)
  INTO v_has_cycle
  USING v_parent, NEW.id;

  IF v_has_cycle THEN
    RAISE EXCEPTION 'LOGOS_PARENT: cycle forbidden'
      USING ERRCODE = '23514';
  END IF;

  RETURN NEW;
END;
$function$;

CREATE TRIGGER projects_parent_guard
BEFORE INSERT OR UPDATE ON public.projects
FOR EACH ROW
EXECUTE FUNCTION public.logos_parent_cycle_guard();

CREATE TRIGGER entities_parent_guard
BEFORE INSERT OR UPDATE ON public.entities
FOR EACH ROW
EXECUTE FUNCTION public.logos_parent_cycle_guard();

REVOKE EXECUTE ON FUNCTION public.logos_parent_cycle_guard() FROM PUBLIC;
```

------------------------------------------------
METADATA — POLICY
------------------------------------------------

metadata è fondamentale per il completamento futuro di LOGOS.

Non deve però essere valorizzato dall’input evento rapido
nella fase attuale.

Deve essere gestito tramite:

- modalità guidata
- editor project/entity
- Command Intent strutturale
- profilo project/entity

Regola:

metadata contiene attributi descrittivi estendibili.

metadata NON deve contenere:

- alias strutturali
- deduplicazioni
- relazioni core
- logiche di merge
- stato evento
- dati che richiedono query relazionali forti

Se una logica diventa fondamentale e interrogabile,
va valutata come struttura dedicata futura.

Ogni metadata strutturato dovrà prevedere:

schema_version

Motivo:

consentire evoluzioni future senza rompere record esistenti.

Profili metadata futuri possibili:

Project / location / job:

- address
- coordinates
- notes

Entity / person:

- phone
- email
- address
- notes

Entity / organization:

- phone
- email
- address
- vat
- fiscal_code
- notes

Entity / animal:

- species
- breed
- birth_date
- microchip
- notes

Questi profili preparano ASPRI, ADEXIMA e altre istanze
senza inserire logiche verticali rigide nel core.

------------------------------------------------
DUPLICATI — POLICY
------------------------------------------------

Stato reale:

è stato rilevato almeno un duplicato esatto negli export:

- Cliente Test

Possibili cause:

- seed iniziali
- test manuali
- Command Intent
- create suggestion
- assenza di vincolo unique su entities.name
- assenza di controllo normalizzato prima della creazione

Decisione:

non fondere duplicati ora.

Prima bisogna capire perché nascono e introdurre prevenzione lato UI.

Duplicato esatto:

nel futuro flow create project/entity,
se il nome normalizzato esiste già,
il sistema deve avvisare.

Micro-copy futura:

“Esiste già un elemento con questo nome. Vuoi usare quello esistente?”

Duplicato simile:

per nomi simili non bloccare automaticamente.

Mostrare warning:

“Esistono elementi simili. Controlla se vuoi usare uno di questi o crearne uno nuovo.”

Merge futuro:

la fusione duplicati deve essere un nodo dedicato.

Requisiti futuri:

- scelta record principale
- scelta record da assorbire
- conteggio eventi collegati
- riassegnazione eventi
- log operazione
- conferma esplicita utente

No merge automatico.

No merge dentro input rapido evento.

------------------------------------------------
ALIAS — POLICY
------------------------------------------------

Alias non viene implementato ora.

Alias non deve essere gestito tramite parent.

Alias non deve essere confuso con duplicato.

Alias significa:

- stesso oggetto reale
- nome alternativo
- abbreviazione
- variante frequente

Esempi:

- Villa S. → Villa Sierri
- Mario R. → Mario Rossi

Strategia futura:

alias strutturali probabilmente richiederanno una tabella dedicata.

metadata può eventualmente contenere alias temporanei solo come ponte,
ma non deve diventare alias engine definitivo.

------------------------------------------------
DATA HYGIENE — POLICY
------------------------------------------------

Data Hygiene non va eseguita subito dopo questo nodo.

Motivo:

- lo sviluppo core è ancora incompleto
- continueranno test e record tecnici
- non è ancora consolidata la modalità guidata project/entity
- non è ancora consolidata la gestione metadata
- pulire ora rischia di produrre nuovo sporco dopo poco

Momento corretto:

- fine sviluppo core principale
- oppure prima di analisi dati / dashboard / KPI
- comunque dopo policy e modalità guidata project/entity

Eccezione ammessa:

introdurre prima protezioni anti-nuovo-sporco:

- blocco record senza nome
- alert duplicato esatto
- warning elementi simili

Non eseguire cleanup storico ora.

------------------------------------------------
FEEDBACK UTENTE — POLICY
------------------------------------------------

Il sistema deve aiutare l’utente a scegliere tra project ed entity.

Non deve solo salvare.

Deve guidare.

Feedback project:

“Sembra un progetto o ambito operativo. Usalo per luoghi, lavori, commesse, aree operative o contenitori di eventi.”

Feedback entity:

“Sembra un’entità. Usala per persone, aziende, animali, fornitori, clienti o referenti.”

Feedback ambiguo:

“Questo nome potrebbe essere sia un project sia una entity. Scegli project se indica un ambito/lavoro/luogo. Scegli entity se indica una persona, azienda, animale o soggetto.”

Feedback parent:

“Puoi collegarlo a un elemento esistente solo se esiste una relazione stabile, non solo perché il nome è simile.”

Feedback duplicato:

“Esistono elementi uguali o simili. Controlla prima di crearne uno nuovo.”

------------------------------------------------
COMMAND INTENT / MODALITÀ GUIDATA — POLICY DB
------------------------------------------------

Non usare il termine “command event”.

Motivo:

in LOGOS event è l’unità salvata nel ledger.

I comandi strutturali non devono diventare eventi.

Termini corretti:

- Command Intent
- modalità guidata
- editor project/entity
- profilo project/entity

Regola:

i comandi strutturali modificano project/entity,
non generano eventi.

Esempi futuri:

- crea progetto Villa Sierri
- modifica progetto Villa Sierri
- aggiungi coordinate a Villa Sierri
- crea entità Alfie
- modifica entità Alfie
- aggiungi telefono a Mario

Questi input possono aprire modalità guidata o editor,
ma non devono creare eventi NEW.

------------------------------------------------
PROSSIMA EVOLUZIONE CONSIGLIATA
------------------------------------------------

Non aprire direttamente una guided mode completa.

Nodo candidato corretto:

PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE

Obiettivo:

valutare con codice reale Retool:

- componenti attuali di creazione project/entity
- query insert_project / insert_entity
- create_suggestion_state
- command_intent_state
- lista projects/entities
- fattibilità senza migrazione
- prima tranche implementabile e chiudibile

Output:

- specifica minima
- confini del primo nodo implementativo
- elenco codici necessari
- test di chiusura
- decisione go/no-go

Primo nodo implementativo eventuale, solo dopo readiness:

PROJECT / ENTITY GUIDED MODE — NAME + TYPE + DUPLICATE ALERT BASE

Ambito massimo:

- name
- type con label italiane
- alert duplicato esatto
- warning elementi simili se sostenibile
- micro-copy project/entity

Fuori scope:

- parent
- metadata avanzato
- merge
- alias engine
- data hygiene
- dashboard
- verticalizzazioni


------------------------------------------------
MODELLO DATI
------------------------------------------------

Tabelle principali:

- events
- projects
- entities
- operations (installata con R03 per la correlazione facoltativa degli eventi)

Relazioni del ledger M10

- `logos_m10.review_receipts` per l’esito di una decisione sulla bozza
- `logos_m10.revisions` e `logos_m10.revision_pairs` per azioni e attribuzioni per versione
- `logos_m10.refund_links` per il collegamento fra origine, sua versione e radice del rimborso

---

Tabelle accessorie:

- system_logs (presente ma non utilizzata)

------------------------------------------------
TABELLA: events
------------------------------------------------

Funzione:

contenitore eventi.

---

Caratteristiche:

- append-only controllato
- ogni riga = evento
- modificabile in stato NEW attraverso il comando `save` descritto in [Schema M10](#schema-m10).
- WRITTEN ed ERROR restano immutabili in `public.events`. Il primo può avere revisioni M10, il secondo è uno scarto definitivo
- lo storico dei WRITTEN è separato dalla riga events in [logos_m10](#schema-m10). Gli edit NEW non sono versionati
- updated_at usato per tracking ultima modifica

---

CAMPI:

id (uuid, PK)

created_at (timestamp)

updated_at (timestamp, utilizzato per tracking ultima modifica)

event_date (date)

project_id (uuid, opzionale)

entity_id (uuid, opzionale)

type (text, utilizzato per Type Classification Base)

amount (numeric)

unit (text)

reference_id (uuid, NULL, FK verso operations.id dalla R03; legame esplicito, vincolo RESTRICT e indice parziale per i riferimenti non NULL)

source (text, non utilizzato)

payment_method (text, non utilizzato)

notes (text)

raw_input (text)

payload (jsonb, default {})

status (text, default "NEW")

---

UTILIZZO REALE:

✔ raw_input sempre valorizzato  
✔ amount proviene dal risultato m06
✔ amount salvato come numeric  
✔ unit proviene dal risultato m06
✔ unit normalizzata lato frontend quando riconosciuta
✔ durate certe salvate con unit = minuti  
✔ amount tempo salvato come totale minuti 
✔ type valorizzato da payload.type  
✔ type risolto da M06 tenendo conto di select1.value
✔ valori type attuali: Evento, Tempo, Spesa, Incasso  
✔ type aggiornabile tramite logos_t3.save_event su eventi NEW
✔ event_date civile conservata per campo in modifica, oggi proposto solo in creazione se manca
✔ project_id opzionale  
✔ project_id derivato da select_project.value lato Retool  
✔ entity_id opzionale  
✔ entity_id derivato da select_entity.value lato Retool  
✔ project/entity matching calcolato lato Retool tramite project_state/entity_state  
✔ ambiguità project/entity non risolta bloccata lato frontend  
✔ nessun match project/entity non blocca il salvataggio  
✔ project_id può derivare da project creato inline e poi selezionato
✔ entity_id può derivare da entity creata inline e poi selezionata
✔ evento non salvato automaticamente dopo insert_project / insert_entity
✔ evento non salvato da comandi puri Command Intent
✔ input “crea progetto...” non genera record in events
✔ input “crea entità...” non genera record in events
✔ input “modifica evento” non genera update_event automatico
✔ feedback project_created / entity_created non genera record in events
✔ suggestion ignorata consente salvataggio con project_id/entity_id null  
✔ status sempre NEW in insert  
✔ updated_at valorizzato in insert/update  
✔ contenuto dei NEW modificabile con logos_t3.save_event
✔ nessuna sovrascrittura della riga WRITTEN o ERROR. Le revisioni si aggiungono separatamente

---

NORMALIZATION BASE + DURATION NORMALIZATION + TYPE CLASSIFICATION BASE + MATCH ENGINE UNIFICATION + PROJECT / ENTITY CREATE SUGGESTION + COMMAND INTENT + INPUT ANALYSIS RESULT — IMPATTO SU events:

La tabella non è stata modificata.

La qualità del dato è migliorata perché il frontend ora invia:

- amount numerico normalizzato
- unit coerente
- numeri senza unità non convertiti in amount
- durate certe ore/minuti convertite in minuti
- type base valorizzato
- raw_input preservato
- project_id più coerente quando il progetto è selezionato
- entity_id più coerente quando l’entità è selezionata
- ambiguità project/entity non salvate silenziosamente
- match univoci alimentati da singleMatch
- project_id/entity_id creati inline quando l’utente conferma la creazione project/entity
- project/entity mancanti ancora ammessi come null se l’utente ignora la suggestion
- nessuna ambiguità project/entity salvata silenziosamente
- comandi puri esclusi dal salvataggio evento
- nessun evento creato da “crea progetto...”
- nessun evento creato da “crea entità...”
- nessun update_event eseguito da “modifica evento”
- Command Intent non aggiunge campi a events
- command_intent_state non viene persistito in events
- input_analysis_result non viene persistito in events
- preview_analysis_state non viene persistito in events
- ui_visibility_mode non viene persistito in events
- ui_visibility_state non viene persistito in events
- canShowConfirm / canConfirm non vengono persistiti in events
- button_input_confirm.Hidden / Disabled non vengono persistiti in events
- visibility/readiness modificano solo la UI, non i campi salvati

Esempi:

1.500,50 euro
→ type: Evento
→ amount: 1500.5
→ unit: euro

1ora lavoro
→ type: Tempo
→ amount: 60
→ unit: minuti

1 ora e 15 minuti sopralluogo
→ type: Tempo
→ amount: 75
→ unit: minuti

2h30 rendering
→ type: Tempo
→ amount: 150
→ unit: minuti

2 ore 30 minuti al rendering
→ type: Tempo
→ amount: 150
→ unit: minuti

1,5 ore sopralluogo
→ type: Tempo
→ amount: 90
→ unit: minuti

18min test
→ type: Tempo
→ amount: 18
→ unit: minuti

20 euro spesa materiale
→ type: Spesa
→ amount: 20
→ unit: euro

20 euro incasso cliente
→ type: Incasso
→ amount: 20
→ unit: euro

20 euro materiale
→ type: Evento
→ amount: 20
→ unit: euro

2 giorni rendering (proposta prima del controllo, non un esempio di scrittura)
→ type: Evento
→ amount: null
→ unit: null
Per un nuovo testo o una modifica del testo, giorni e settimane non determinano un totale in minuti. Se il parser rileva una durata irrisolta, la conferma richiede chiarimenti prima dell’invio.

villa 2 mario
→ type: Evento
→ amount: null
→ unit: null

Esempi Match Engine Unification:

villa 2 mario
→ type: Evento
→ amount: null
→ unit: null
→ project_id: Villa 2
→ entity_id: Mario

18 min ristrutturazione bagno
→ type: Tempo
→ amount: 18
→ unit: minuti
→ project_id: Ristrutturazione Bagno

4 aprile benzina 50 euro alfie allevamento aspri
→ type: Evento
→ amount: 50
→ unit: euro
→ project_id: ASPRI
→ entity_id: null finché ambiguità non risolta

alfie mario rossi
→ entity ambigua
→ salvataggio bloccato finché l’utente non sceglie entità

acquisto 50 euro materiale nuovo
→ type: Spesa
→ amount: 50
→ unit: euro
→ project_id: null
→ entity_id: null
→ salvataggio consentito

Esempi Project / Entity Create Suggestion:

villa sierri 15 sopralluogo referente kappa
→ project creato inline: Villa Sierri 15
→ entity creata inline: Referente Kappa
→ evento salvato manualmente
→ project_id valorizzato
→ entity_id valorizzato
→ status NEW

acquisto 50 euro materiale nuovo
→ suggestion project/entity ignorata
→ type: Spesa
→ amount: 50
→ unit: euro
→ project_id: null
→ entity_id: null
→ status NEW

Esempi Command Intent:

crea
→ nessun record in events
→ nessun record in projects/entities
→ guida UI con esempi

crea progetto Villa Nuova
→ insert_project se confermato dall’utente
→ nuovo record in projects
→ nessun record in events

crea entità Patrizio
→ insert_entity se confermato dall’utente
→ nuovo record in entities
→ nessun record in events

crea progetto villa
→ se Villa esiste già, nessun insert_project
→ nessuna duplicazione
→ nessun record in events

modifica evento
→ nessun update_event
→ nessuna modifica DB
→ routing UI verso Lista eventi

CORRELAZIONE OPERATIVA M05/T2

`events.reference_id` è persistito nello schema PostgreSQL come UUID nullable con FK verso `operations.id`. Nel percorso T2, il solo legame di un NEW passa dalla RPC SQL. L'UPDATE combinato R02 impiega un solo statement con predicati su ID, NEW e `reference_id IS NOT DISTINCT FROM` rispetto al riferimento atteso. L'edit ordinario conserva il riferimento. [Query tipizzata](LOGOS_RETOOL_RUNTIME_REAL.md#sql-t2-retool) [Contratto SQL R03](#delta-r03-installato) Con delta di partecipazioni Event o coppie in apertura, `logos_t3.save_event` integra anche il riferimento.


CAMPI NON UTILIZZATI O NON CONSOLIDATI:

Campi esistenti ma non consolidati / non utilizzati:

source
payment_method
notes
payload

Campi / stati NON esistenti nello schema attuale:

command_intent_type
command_intent_payload
feedback_mode
ui_visibility_mode
ui_visibility_state
preview_analysis_state
input_analysis_result
canShowEventPreview
canShowCommandContainer
canShowEventData
canShowAssociationSuggestions
canShowConfirm
canConfirm
button_confirm_disabled_state
hidden_state_payload
readiness_payload
visibility_payload

Nota:

Questi campi NON esistono nello schema attuale.
Non sono stati aggiunti con il nodo Command Intent.

Command Intent resta stato runtime Retool,
non modello dati persistente.

Nota post Visibility Migration Completion:

input_analysis_result e preview_analysis_state sono transformer/helper Retool.
Non sono campi DB.
Non devono essere aggiunti allo schema senza nodo schema dedicato.

Nota post Linting / Retool Query Safety Pass:

typing_state e handle_event_success sono state query Retool legacy unused eliminate.
Non erano campi DB.
La loro eliminazione non modifica Supabase.

CAMPI ORA UTILIZZATI A LIVELLO BASE:

type
→ utilizzato per Type Classification Base
→ valori attuali: Evento, Tempo, Spesa, Incasso
→ non ancora sufficiente da solo per KPI avanzati

COMPORTAMENTO:

validazione lifecycle tramite trigger; nessuna validazione semantica completa dei dati
nessuna validazione semantica completa tramite constraint; guardie lifecycle attive
inserimento consentito lato frontend se non bloccato da ambiguità project/entity non risolta
update consentito sui NEW anche secondo la guardia database
DB rifiuta le operazioni incompatibili con la guardia lifecycle
qualità semantica e matching demandati a Retool; integrità referenziale, protezioni lifecycle e accesso anche nel DB

Regole matching lato frontend:

- match univoco → select valorizzata → project_id/entity_id salvabili
- match ambiguo non risolto → conferma bloccata
- match ambiguo risolto manualmente → conferma consentita
- nessun match → project_id/entity_id null → conferma consentita

TABELLA: projects

Funzione:

contenitore progetti.

CAMPI:

id (uuid, PK)

name (text, UNIQUE)

parent_project_id (uuid, nullable; FK validata verso projects.id, CHECK anti-self e guardia anti-ciclo)

type (text, nullable; usato negli Editor e nella creazione Retool)

status (text, nullable, default DB ACTIVE). N18 invia ACTIVE esplicito anche per Project. N20 permette modifica volontaria da Editor; scelta invariata conserva il valore originario, anche NULL.

created_at (timestamp)

UTILIZZO REALE:

✔ usata per matching lato Retool  
✔ caricata da projects_list  
✔ utilizzata da project_state  
✔ alimenta select_project tramite singleMatch  
✔ project_id salvato su events quando selezionato  
✔ priority match minimo gestito lato Retool  
✔ consultazione ed editing delle gerarchie stabili Project in Anagrafiche secondo D-M05-01
✔ popolabile tramite insert_project lato Retool
✔ `update_project_anag` riusata da N20 per PATCH condizionale su UUID e preimage; nessuna nuova DDL
✔ creazione inline project validata
✔ utilizzata anche da Project Create Suggestion First Controlled Level
✔ utilizzata anche da Command Intent — Create Project
✔ popolabile tramite btn_command_create_project + insert_project
✔ command create project validato runtime

NOTE:

name univoco = base matching
Il superiore Project è esplicito. Ruoli o correlazioni avanzate restano fuori T1.


Nota post Data Structure / Entity Hierarchy — Policy Decision Model:

projects rappresenta il contenitore operativo dell’evento.

Può rappresentare ambito, luogo, lavoro, commessa, progetto interno, area operativa o workspace applicativo.

Regola policy:

se risponde a “su quale ambito / luogo / progetto / lavoro?”, tende a essere project.

Type project futuro consigliato:

- workspace → Area / Sistema
- location → Luogo
- job → Lavoro / Intervento
- internal → Interno
- generic → Generico

Per il significato, le regole e la DDL di parent_project_id vedere [Gerarchie stabili — contratto D-M05-01](#gerarchie-stabili--contratto-d-m05-01).

metadata project non è presente come campo dedicato in projects.
Se serviranno profili project/location/job, l’uso di metadata richiederà valutazione schema o modello dedicato.


Project / Entity Create Suggestion First Controlled Level:

projects può ora essere popolata da Retool tramite insert_project.

Regole runtime:

- creazione solo previa conferma utente
- `create_anagrafica` verifica Nome e Tipologia validi e controlla le omonimie sul catalogo prima della scrittura. Il controllo non rende atomiche le creazioni concorrenti.
- `insert_project` riceve la Tipologia scelta e `status = ACTIVE` esplicito
- nessuna creazione automatica silenziosa
- `parent_project_id` resta NULL alla creazione
- evento non salvato automaticamente dopo creazione project

Command Intent — Create Project:

projects può essere popolata anche da command intent tramite insert_project.

Regole runtime:

- creazione solo previa conferma utente
- nessun evento creato automaticamente
- nessun command_intent_state persistito
- nessun command_intent_payload salvato
- nessuna gerarchia assegnata automaticamente
- la creazione lascia parent_project_id a NULL. La scelta volontaria del superiore avviene nell’Editor anagrafico
- valgono Nome, Tipologia, ACTIVE esplicito e preflight omonimie del percorso condiviso `create_anagrafica`
- nessuna deduplicazione strutturale DB introdotta

Esempi validati:

Command Final Project 2

Esempi validati:

Villa Sierri 6
Villa Sierri 7
Villa Sierri 15

Match Engine Unification First Controlled Level:

- Villa + Villa 2 → Villa 2 quando input contiene “villa 2”
- Ristrutturazione + Ristrutturazione Bagno → Ristrutturazione Bagno
- Casa + Casa Mare → Casa Mare
- match più specifici segnalati con hint informativo
- nessuna modifica schema projects

TABELLA: entities

Funzione:

contenitore entità.

CAMPI:

id (uuid, PK)

name (text)

type (text, nullable; usato negli Editor e nella creazione Retool)

parent_entity_id (uuid, nullable; FK validata verso entities.id, CHECK anti-self e guardia anti-ciclo)

status (text, nullable, senza default DB documentato). N18 invia ACTIVE esplicito anche per Entity. N20 conserva i NULL legacy salvo classificazione esplicita ad ACTIVE/INACTIVE.

metadata (jsonb, default {})

created_at (timestamp)

updated_at (timestamp)

UTILIZZO REALE:

✔ caricata in UI  
✔ caricata da entities_list  
✔ utilizzata da entity_state  
✔ alimenta select_entity tramite singleMatch  
✔ entity_id salvato su events quando selezionato  
✔ priority match minimo gestito lato Retool  
✔ consultazione ed editing delle gerarchie stabili Entity in Anagrafiche secondo D-M05-01
✔ popolabile tramite insert_entity lato Retool
✔ `update_entity_anag` riusata da N20 per PATCH condizionale su UUID e preimage; nessuna nuova DDL
✔ creazione inline entity validata
✔ utilizzata anche da Entity Create Suggestion First Controlled Level
✔ utilizzata anche da Command Intent — Create Entity
✔ popolabile tramite btn_command_create_entity + insert_entity
✔ command create entity validato runtime

LIMITI:

nessun vincolo UNIQUE su name
preflight omonimie sul catalogo tramite `create_anagrafica`; sono possibili duplicati in caso di creazioni concorrenti
La gerarchia stabile ha un solo superiore. La genealogia con due ruoli distinti è fuori T1.
metadata non usato in modo strutturale


Nota post Data Structure / Entity Hierarchy — Policy Decision Model:

entities rappresenta il soggetto coinvolto nell’evento.

Può rappresentare persona, organizzazione, azienda, cliente, fornitore, referente, tecnico, animale o soggetto generico.

Regola policy:

se risponde a “chi / con chi / per chi / da chi?”, tende a essere entity.

Type entity futuro consigliato:

- person → Persona
- organization → Organizzazione
- animal → Animale
- generic → Generica

Il type descrive la natura dell’oggetto, non il ruolo occasionale.

Esempio:

Ikea è organization anche se può agire da fornitore.
Mario è person anche se può agire da cliente, tecnico o referente.
Alfie è animal anche se usato in un contesto ASPRI.

Per il significato, le regole e la DDL di parent_entity_id vedere [Gerarchie stabili — contratto D-M05-01](#gerarchie-stabili--contratto-d-m05-01).

metadata è campo strategico futuro.

Deve essere gestito tramite modalità guidata / editor entity / Command Intent strutturale, non tramite input evento rapido.

Ogni metadata strutturato dovrà prevedere schema_version.

Profili futuri possibili:

- person: contatti, indirizzo, note
- organization: contatti, dati fiscali, indirizzo, note
- animal: specie, razza, nascita, microchip, note

metadata non deve contenere alias strutturali, deduplicazioni, relazioni core o logiche di merge.


Match Engine Unification First Controlled Level:

- Mario + Mario Rossi → Mario Rossi quando input contiene “mario rossi”
- Mario Rossi + Mario Rossi Alfredo → Mario Rossi Alfredo quando input contiene nome completo
- Mario → Mario con hint entità più specifiche se esistono varianti
- Alfie + Mario Rossi nello stesso input resta ambiguità reale
- nessuna modifica schema entities

Project / Entity Create Suggestion First Controlled Level:

entities può ora essere popolata da Retool tramite insert_entity.

Regole runtime:

- creazione solo previa conferma utente
- `create_anagrafica` verifica Nome e Tipologia validi e controlla le omonimie sul catalogo prima della scrittura. Il controllo non rende atomiche le creazioni concorrenti.
- `insert_entity` riceve la Tipologia scelta e `status = ACTIVE` esplicito
- nessuna creazione automatica silenziosa
- `parent_entity_id` resta NULL e `metadata` resta `{}`
- evento non salvato automaticamente dopo creazione entity

Esempi validati:

Tecnico Sierri 4
Referente Kappa

Nota:

entity autofill controlled minimal precompila input_new_entity_name,
ma non crea entity e non scrive nel DB senza conferma utente.

Command Intent — Create Entity:

entities può essere popolata anche da command intent tramite insert_entity.

Regole runtime:

- creazione solo previa conferma utente
- nessun evento creato automaticamente
- nessun command_intent_state persistito
- nessun command_intent_payload salvato
- nessuna gerarchia assegnata automaticamente
- la creazione lascia parent_entity_id a NULL. La scelta volontaria del superiore avviene nell’Editor anagrafico
- metadata resta {}
- valgono Nome, Tipologia, ACTIVE esplicito e preflight omonimie del percorso condiviso `create_anagrafica`
- nessuna deduplicazione strutturale DB introdotta

Esempi validati:

Command Final Entity 2

## Schema M10

Le quattro migrazioni R04 mantengono i tre stati di `public.events`. Il sottoschema privato `logos_m10` conserva decisioni, versioni e collegamenti. `logos_m10_api` espone alla risorsa PostgreSQL della Draft soltanto le funzioni dedicate. [Migrazioni, ruoli e riscontri](LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10) · [Conseguenze sui conteggi](03_LOGOS_Event_Lifecycle.md#rettifiche-m10)

### R04-A · Decisione

`review_snapshot` restituisce formato 1, ID, stato, contenuto, importo esatto come testo, FK, timestamp, campi ausiliari e coppie Event ordinate. `review_transition` richiede READ COMMITTED, UUID di richiesta e NEW osservato. Acquisisce il lock della richiesta e della riga, confronta lo snapshot, modifica solo lo stato e verifica la postimage. La transizione e l’inserimento in `review_receipts` appartengono alla stessa transazione. A parità di richiesta, decisione e contenuto riscontrato restituisce la ricevuta esistente. `review_result` la legge per UUID. Il confronto non rileva necessariamente un ritorno allo stesso identico contenuto.

### R04-B · Revisioni

- `revisions` identifica la versione con `root_id` e `rev`. Conserva richiesta, azione, istante, motivazione facoltativa e patch. Per CORRECT persiste anche il contenuto risultante con le coppie della versione in `revision_pairs`. Trigger di protezione contro modifiche del tracciato. La guardia M06 è riutilizzata. La radice WRITTEN e le sue attribuzioni originarie rimangono intatte.
- `fact_state` legge al massimo una riga per radice WRITTEN e scarta esplicitamente la fixture M06 `9ca4c09f-0056-495e-920a-ee17e2b4f020`. `head_rev` identifica l’ultima azione, `content_rev` l’ultima CORRECT. In assenza si usa 0. L’ultima azione CANCEL rende il fatto inattivo, visibile solo includendo gli annullati. `contribution` distingue money, duration, informational, unclassified e cancelled. `fact_history` ordina i cambiamenti per revisione e restituisce l’importo modificato in testo.
- `revise` confronta la versione di testa. Su radice attiva CORRECT richiede una variazione effettiva fra raw_input, type, amount, unit, event_date, project_id, entity_id e pairs. Omissione conserva il valore, NULL esplicito lo azzera dove ammesso. `reference_id` resta vincolato a Operation. Importo non nullo trasmesso come stringa decimale, euro positivi a quattro decimali al massimo, minuti interi positivi. Si conservano i ruoli storici, si controllano le aggiunte e si rifiutano i doppioni. CANCEL su attivo e RESTORE su annullato richiedono patch vuota. `revision_result` consente di rileggere l’esito storico.

### R04-C · Famiglia di rimborso

`refund_links` conserva request_id, source_id, source_rev, refund_id, comando e istante. `refund_state` risale alla fonte, legge le versioni di tutti i figli e restituisce `seen` con formato, fonte, versione e coppie ID/versione dei figli. Usa i figli attivi coerenti per il totale rimborsato. Per la coerenza servono movimenti monetari contrapposti, stessa Operation anche se assente e cronologia compatibile. La cronologia è incompleta se manca la data della fonte o di un figlio attivo. Il totale `refunded` è esposto per available, full ed excess. Il residuo `remaining` è esposto solo per available e full.

| Stato della famiglia | Effetto |
| --- | --- |
| cancelled / ineligible | Origine annullata o non monetaria. Nessun nuovo rimborso guidato. |
| inconsistent / excess | Figlio mancante o movimento attivo incoerente, oppure totale superiore al valore rettificato. Conservare legami e fatti. Segnalare l’eventuale eccedenza. |
| full / available | Disponibilità rispettivamente zero o positiva. Solo available ammette un ulteriore rimborso fino al residuo. |

`record_refund` verifica richiesta, origine e figli, esclude un rimborso di rimborso e confronta la famiglia vista. Richiede raw_input, amount testuale, event_date, project_id, entity_id e pairs. Deriva tipo opposto, euro e Operation. Se entrambe note, la data del rimborso non può precedere la fonte. Crea un NEW tramite `refund_insert_new` e T3, ne verifica il contenuto, lo approva con un UUID interno distinto, registra il legame e controlla residuo e ricevuta nello stesso comando. `refund_result` associa il comando esterno alla decisione interna.

### R04-D · Contratto PostgreSQL per Classic

| Funzione di logos_m10_api | Ingresso e risultato JSONB |
| --- | --- |
| `open_review` | UUID del NEW. Nasconde payload_text, source, payment_method e notes e consegna `aux_digest` sul loro insieme. |
| `fact_detail` | UUID della radice. Restituisce original senza i quattro campi riservati, current, history e family. |
| `list_facts` | Stato attivo, cursore UUID, ricerca e array UUID Project ed Entity. Ricerca anche fra partecipanti. Ordine created_at decrescente con NULL in coda, poi UUID decrescente. Fino a 25 righe, more e cursor_valid. |
| `command_result` | Famiglia review, revision o refund, UUID richiesta e destinatario. Una ricevuta per altro destinatario provoca collisione. |
| `finish_review` | UUID richiesta, ID, WRITTEN o ERROR e snapshot visto. Rifiuta i campi riservati, verifica il digest e ricompone lo snapshot per R04-A. |
| `revise` | UUID richiesta, radice, testa attesa, azione, patch, motivo e famiglia vista. Per una nuova richiesta protegge fonte e figli e confronta la famiglia prima di R04-B. |
| `record_refund` | UUID richiesta, fonte, famiglia vista e input di R04-C. Restituisce il collegamento riscontrato. |

Le ultime tre funzioni mutano dati anche se invocate con SELECT. I lock advisory transazionali presidiano le chiavi pertinenti in READ COMMITTED. La contesa provata restituisce 55P03. Il recupero per famiglia, richiesta e destinatario e i controlli sul riuso degli UUID coprono i casi qualificati. Il codice 55P03 qui riguarda le contese specifiche T1. Il coordinamento T2 aggiunge il seguente livello per UUID.

### Ricevute T2 e confini transazionali

`logos_m10.t2_outcomes` ha chiave primaria `req` UUID, `digest` testuale, `state`, `result` JSONB e `recorded_at`. La tabella privata ha RLS attiva. Le policy consentono al ruolo proprietario della logica di leggere e inserire. La risorsa Retool non dispone di accesso diretto. Per `done` il risultato contiene lo stesso request_id. Per `closed` il risultato è nullo.

| API in `logos_m10_api` | Contratto |
| --- | --- |
| `t2_digest(r,c)` | Calcola l’impronta del JSONB con UUID e versione e il legame con l’istanza. L’impronta non autentica la persona. |
| `t2_lookup(r,h)` | Controlla l’identità e distingue `unknown`, `legacy`, `collision`, `closed` e `done`. |
| `t2_act(m,r,h,c)` | In READ COMMITTED, controlla modalità e contenuto. Se la chiave transazionale è occupata restituisce `busy` prima di mutare. Rilegge l’esito sotto lock. Solo per richiesta assente esegue `execute` o registra `close`. |

Il comando `save` invoca `logos_t3.save_event`. `review`, `revision` e `refund` riusano rispettivamente `finish_review`, `revise` e `record_refund`, inclusi i controlli sulla versione o famiglia vista. Effetto e ricevuta T2 sono nella stessa transazione. Una chiusura non annulla un fatto registrato. Un [riscontro indipendente](LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10) distingue contesa e invio tardivo.

## TABELLA: operations

**Funzione nel Core.** `public.operations` è il registro delle identità operative. Una riga rappresenta un’operazione alla quale si possono correlare più eventi, anche a partire da un evento senza incasso. L’UUID identifica l’operazione per tutta la sua vita. L’evento conserva il proprio UUID e il proprio ruolo di fatto registrato. Project ed Entity restano rispettivamente il contenitore e il soggetto associati all’evento tramite riferimenti distinti. La correlazione operativa è indipendente dalla rilevanza economica e dal legame fra un fatto e la sua eventuale rettifica.

**Campi installati**

| Campo | Tipo e nullabilità | Default e vincoli | Significato, valorizzazione e uso |
| --- | --- | --- | --- |
| `id` | `uuid`, NOT NULL | `gen_random_uuid()`, chiave primaria univoca | Identità opaca, persistente e non riciclabile. Nel percorso qualificato il database la genera alla creazione e la RPC la restituisce come `operation_id`. Gli eventi collegati la memorizzano in `reference_id`. La Draft ibrida la usa per selezionare un’operazione e verificarne l’identità in rilettura. |
| `created_at` | `timestamptz`, NOT NULL | `now()` | Istante tecnico assegnato da PostgreSQL all’inserimento della riga nel percorso qualificato. Documenta la creazione del record operativo. La query SQL di riscontro legge soltanto `operations.id`. Il catalogo applicativo usa le date degli eventi associati. |

**Chiavi, indici e cardinalità.** La PK di `operations.id` dispone del proprio indice univoco. R03 non definisce altri indici su `operations`. Sul lato eventi, `events.reference_id` è un UUID nullable senza default e la FK `events_reference_id_fkey` punta a `operations.id` con `ON UPDATE RESTRICT` e `ON DELETE RESTRICT`. L’indice parziale `events_reference_id_idx` copre i soli riferimenti non NULL. Un evento può appartenere a zero o una operazione. Ogni operazione persistita deve avere almeno un evento al termine della transazione. Anche un evento `ERROR` conta per la cardinalità.

**DDL fisica R03, estratto documentale della migrazione installata.** Le ACL della migrazione e del provisioning sono nella fotografia Supabase.

```sql
CREATE TABLE public.operations (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  created_at timestamptz NOT NULL DEFAULT now()
);
ALTER TABLE public.operations ENABLE ROW LEVEL SECURITY;

ALTER TABLE public.events
  ALTER COLUMN reference_id TYPE uuid USING reference_id::uuid;
ALTER TABLE public.events
  ADD CONSTRAINT events_reference_id_fkey
  FOREIGN KEY (reference_id) REFERENCES public.operations(id)
  ON UPDATE RESTRICT ON DELETE RESTRICT;
CREATE INDEX events_reference_id_idx ON public.events(reference_id)
  WHERE reference_id IS NOT NULL;
```

**Creazione, persistenza e modifica**

1. `logos_t2_start_operation` crea l’operazione e il primo legame nella stessa transazione. Può inserire un nuovo evento `NEW` oppure partire da un `NEW` esistente, conservandone l’ID e confrontando il riferimento precedente atteso.
2. Un nuovo evento può essere associato esplicitamente a un’operazione esistente. Su un `NEW`, il contratto di correzione esplicito confronta il riferimento precedente e consente assegnazione, sostituzione o sgancio. L’edit ordinario conserva il legame. Le guardie lifecycle preservano gli eventi terminali.
3. Le guardie di `operations` rifiutano `UPDATE`, `DELETE` e `TRUNCATE`. Anche quando una modifica o una cancellazione di un evento è compatibile con il suo lifecycle, il controllo differito impedisce di lasciare l’operazione senza eventi.

**Uso e limiti.** R03 è installata con migrazione `20261130211923`. La baseline del 1° dicembre aveva zero operazioni e tutti i riferimenti NULL, senza backfill. L’UAT successivo ha osservato due operazioni e tre nuovi eventi di prova. Il ruolo dedicato R01 ha grant a livello di colonna e usa i default nell’apertura. Le guardie DB valgono anche per l’UPDATE diretto R02. La concorrenza sul solo contenuto e l’idempotenza globale restano fuori copertura. [Inventario R03](LOGOS_SUPABASE_RUNTIME_REAL.md#inventario-postgresql-r03) · [Contratto ibrido](04_LOGOS_Retool_Architecture.md#m05t2--contratto-applicativo-ibrido)

## SQL integrale delle partecipazioni

Il blocco documenta il sorgente `T3_R03.sql` associato alla migrazione installata `20261208200108`. Conserva intestazione e controlli originali del candidato qualificato. Il riferimento semantico è il [contratto delle partecipazioni](#partecipazioni-con-ruolo). La [migrazione amministrativa successiva](LOGOS_SUPABASE_RUNTIME_REAL.md#provisioning-amministrativo-del-catalogo) modifica le sole autorizzazioni specificate. Il codice è riportato per consultazione. Nessuna riesecuzione prevista.

<details><summary>20261208200108</summary>

SHA-256 <code>e60cbe16ff221f2514f28a68193d1820c510f3db67c08ba859370fdf531448ad</code> (UTF-8, LF finale).

```sql
-- LOGOS M05/T3 R03 - Candidato per laboratorio e review.
BEGIN;
SET LOCAL search_path = pg_catalog, pg_temp;
SET LOCAL lock_timeout = '2s';
SET LOCAL statement_timeout = '30s';

CREATE ROLE logos_t3_owner NOLOGIN NOINHERIT NOSUPERUSER
    NOCREATEROLE NOCREATEDB NOREPLICATION BYPASSRLS;
GRANT logos_t3_owner TO CURRENT_USER WITH SET TRUE, INHERIT FALSE GRANTED BY CURRENT_USER;
CREATE SCHEMA logos_t3;
GRANT USAGE,CREATE ON SCHEMA logos_t3 TO logos_t3_owner;

CREATE TABLE logos_t3.participation_roles (
    scope text NOT NULL CHECK (scope IN ('event','operation','project')),
    code text NOT NULL CHECK (code COLLATE pg_catalog."C" ~ '^[a-z][a-z0-9_]*$'),
    label text NOT NULL CHECK (btrim(label) <> ''),
    enabled boolean NOT NULL DEFAULT true,
    PRIMARY KEY (scope,code)
);

CREATE TABLE logos_t3.event_entity_roles (
    event_id uuid NOT NULL REFERENCES public.events(id) ON UPDATE RESTRICT ON DELETE RESTRICT,
    entity_id uuid NOT NULL REFERENCES public.entities(id) ON UPDATE RESTRICT ON DELETE RESTRICT,
    scope text GENERATED ALWAYS AS ('event'::text) STORED,
    role_code text NOT NULL,
    PRIMARY KEY (event_id,entity_id,role_code),
    FOREIGN KEY (scope,role_code) REFERENCES logos_t3.participation_roles(scope,code)
        ON UPDATE RESTRICT ON DELETE RESTRICT
);
CREATE INDEX ON logos_t3.event_entity_roles(entity_id);
CREATE INDEX ON logos_t3.event_entity_roles(scope,role_code);

CREATE TABLE logos_t3.operation_entity_roles (
    operation_id uuid NOT NULL REFERENCES public.operations(id) ON UPDATE RESTRICT ON DELETE RESTRICT,
    entity_id uuid NOT NULL REFERENCES public.entities(id) ON UPDATE RESTRICT ON DELETE RESTRICT,
    scope text GENERATED ALWAYS AS ('operation'::text) STORED,
    role_code text NOT NULL,
    valid_from timestamptz NOT NULL,
    valid_to timestamptz CHECK (valid_to > valid_from),
    PRIMARY KEY (operation_id,entity_id,role_code,valid_from),
    FOREIGN KEY (scope,role_code) REFERENCES logos_t3.participation_roles(scope,code)
        ON UPDATE RESTRICT ON DELETE RESTRICT
);
CREATE INDEX ON logos_t3.operation_entity_roles(entity_id);
CREATE INDEX ON logos_t3.operation_entity_roles(scope,role_code);
CREATE UNIQUE INDEX ON logos_t3.operation_entity_roles(operation_id,entity_id,role_code) WHERE valid_to IS NULL;

CREATE TABLE logos_t3.project_entity_roles (
    project_id uuid NOT NULL REFERENCES public.projects(id) ON UPDATE RESTRICT ON DELETE RESTRICT,
    entity_id uuid NOT NULL REFERENCES public.entities(id) ON UPDATE RESTRICT ON DELETE RESTRICT,
    scope text GENERATED ALWAYS AS ('project'::text) STORED,
    role_code text NOT NULL,
    valid_from timestamptz NOT NULL,
    valid_to timestamptz CHECK (valid_to > valid_from),
    PRIMARY KEY (project_id,entity_id,role_code,valid_from),
    FOREIGN KEY (scope,role_code) REFERENCES logos_t3.participation_roles(scope,code)
        ON UPDATE RESTRICT ON DELETE RESTRICT
);
CREATE INDEX ON logos_t3.project_entity_roles(entity_id);
CREATE INDEX ON logos_t3.project_entity_roles(scope,role_code);
CREATE UNIQUE INDEX ON logos_t3.project_entity_roles(project_id,entity_id,role_code) WHERE valid_to IS NULL;


CREATE VIEW logos_t3.role_links AS
SELECT scope,event_id AS parent_id,entity_id,role_code,NULL::timestamptz AS valid_from,NULL::timestamptz AS valid_to
FROM logos_t3.event_entity_roles
UNION ALL
SELECT scope,operation_id AS parent_id,entity_id,role_code,valid_from,valid_to
FROM logos_t3.operation_entity_roles
UNION ALL
SELECT scope,project_id AS parent_id,entity_id,role_code,valid_from,valid_to
FROM logos_t3.project_entity_roles;

CREATE TYPE logos_t3.event_fields AS (
    raw_input text, type text, amount numeric, unit text, event_date date,
    project_id uuid, entity_id uuid, reference_id uuid
);

CREATE FUNCTION logos_t3.parse_event(p_value jsonb)
RETURNS logos_t3.event_fields LANGUAGE plpgsql STABLE
SET search_path = '' SET datestyle = 'ISO, YMD'
AS $fn$
DECLARE
    v_keys text[] := ARRAY['raw_input','type','amount','unit','event_date','project_id','entity_id','reference_id'];
BEGIN
    IF jsonb_typeof(p_value) IS DISTINCT FROM 'object' THEN
        RAISE EXCEPTION 'event snapshot requires an object' USING ERRCODE='22023';
    END IF;
    IF NOT (p_value ?& v_keys) OR p_value - v_keys <> '{}'::jsonb
       OR EXISTS (
           SELECT 1 FROM jsonb_each(p_value) AS e(key,value)
           WHERE jsonb_typeof(e.value) NOT IN ('null',CASE WHEN e.key='amount' THEN 'number' ELSE 'string' END)
       ) THEN
        RAISE EXCEPTION 'event snapshot fields or types differ' USING ERRCODE='22023';
    END IF;
    IF (p_value->>'event_date') COLLATE pg_catalog."C" !~ '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' THEN
        RAISE EXCEPTION 'event_date must be ISO YYYY-MM-DD or null' USING ERRCODE='22023';
    END IF;
    RETURN jsonb_populate_record(NULL::logos_t3.event_fields,p_value);
END
$fn$;

CREATE FUNCTION logos_t3.pairs(p_value jsonb)
RETURNS jsonb LANGUAGE plpgsql IMMUTABLE SET search_path = ''
AS $fn$
DECLARE
    v_value jsonb;
    v_count bigint;
    v_unique bigint;
BEGIN
    IF jsonb_typeof(p_value) IS DISTINCT FROM 'array' THEN
        RAISE EXCEPTION 'participations require an array' USING ERRCODE='22023';
    END IF;
    IF EXISTS (
        SELECT 1 FROM jsonb_array_elements(p_value) AS x(item)
        WHERE (CASE WHEN jsonb_typeof(x.item)='object' THEN
            jsonb_typeof(x.item->'entity_id')='string'
            AND jsonb_typeof(x.item->'role_code')='string'
            AND x.item-'entity_id'-'role_code'='{}'::jsonb
            AND (x.item->>'role_code') COLLATE pg_catalog."C" ~ '^[a-z][a-z0-9_]*$'
            ELSE false END) IS NOT TRUE
    ) THEN
        RAISE EXCEPTION 'invalid participation pair' USING ERRCODE='22023';
    END IF;
    SELECT coalesce(jsonb_agg(to_jsonb(d) ORDER BY d.entity_id,d.role_code COLLATE pg_catalog."C"),'[]'::jsonb),
           count(*),count(DISTINCT (d.entity_id,d.role_code))
      INTO v_value,v_count,v_unique
      FROM jsonb_to_recordset(p_value) AS d(entity_id uuid,role_code text);
    IF v_count <> v_unique THEN
        RAISE EXCEPTION 'duplicate participation pair' USING ERRCODE='23505';
    END IF;
    RETURN v_value;
END
$fn$;

CREATE FUNCTION logos_t3.current_pairs(p_scope text,p_id uuid)
RETURNS jsonb LANGUAGE sql VOLATILE SET search_path = ''
AS $fn$
    SELECT coalesce(jsonb_agg(jsonb_build_object('entity_id',r.entity_id,'role_code',r.role_code)
                             ORDER BY r.entity_id,r.role_code COLLATE pg_catalog."C"),'[]'::jsonb)
    FROM logos_t3.role_links r
    WHERE r.scope=p_scope AND r.parent_id=p_id AND r.valid_to IS NULL
$fn$;

CREATE FUNCTION logos_t3.check_roles(p_scope text,p_delta jsonb)
RETURNS void LANGUAGE plpgsql VOLATILE SET search_path = ''
AS $fn$
DECLARE
    v_code text;
    v_enabled boolean;
BEGIN
    FOR v_code IN
        SELECT DISTINCT d.role_code COLLATE pg_catalog."C" FROM jsonb_to_recordset(p_delta) AS d(role_code text)
        ORDER BY 1
    LOOP
        SELECT r.enabled INTO v_enabled FROM logos_t3.participation_roles r
         WHERE r.scope=p_scope AND r.code=v_code FOR SHARE;
        IF NOT FOUND THEN
            RAISE EXCEPTION 'role does not exist in scope' USING ERRCODE='23503';
        END IF;
        IF NOT v_enabled THEN
            RAISE EXCEPTION 'role disabled for new assignments' USING ERRCODE='23514';
        END IF;
    END LOOP;
END
$fn$;

CREATE FUNCTION logos_t3.guard_event_role()
RETURNS trigger LANGUAGE plpgsql VOLATILE SET search_path = ''
AS $fn$
DECLARE
    v_status text;
BEGIN
    IF TG_OP='UPDATE' THEN
        RAISE EXCEPTION 'event pairs are replaced by delta' USING ERRCODE='23514';
    END IF;
    SELECT e.status INTO v_status FROM public.events e
      WHERE e.id=CASE WHEN TG_OP='DELETE' THEN OLD.event_id ELSE NEW.event_id END
      FOR NO KEY UPDATE;
    IF v_status IS DISTINCT FROM 'NEW' THEN
        RAISE EXCEPTION 'participations require a NEW event' USING ERRCODE='23514';
    END IF;
    IF TG_OP='DELETE' THEN RETURN OLD; END IF;
    RETURN NEW;
END
$fn$;

CREATE FUNCTION logos_t3.on_delete_event()
RETURNS trigger LANGUAGE plpgsql VOLATILE SECURITY DEFINER SET search_path = ''
AS $fn$
BEGIN
    IF OLD.status='NEW' THEN
        DELETE FROM logos_t3.event_entity_roles WHERE event_id=OLD.id;
    END IF;
    RETURN OLD;
END
$fn$;


CREATE FUNCTION logos_t3.set_operation_roles(p_id uuid,p_expected jsonb,p_desired jsonb)
RETURNS boolean LANGUAGE plpgsql VOLATILE SECURITY DEFINER SET search_path = ''
AS $fn$
DECLARE
    v_expected jsonb := logos_t3.pairs(p_expected);
    v_desired jsonb := logos_t3.pairs(p_desired);
    v_add jsonb;
    v_at timestamptz;
BEGIN
    IF p_id IS NULL OR current_setting('transaction_isolation') <> 'read committed' THEN
        RAISE EXCEPTION 'READ COMMITTED and parent UUID required' USING ERRCODE='22023';
    END IF;
    IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:T3:operation:'||p_id::text,0)) THEN
        RAISE EXCEPTION 'participations busy' USING ERRCODE='55P03';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM public.operations WHERE id=p_id) THEN
        RAISE EXCEPTION 'parent not found' USING ERRCODE='23503';
    END IF;
    IF logos_t3.current_pairs('operation',p_id) <> v_expected THEN
        RAISE EXCEPTION 'participation snapshot changed' USING ERRCODE='P0001';
    END IF;
    IF v_desired=v_expected THEN RETURN false; END IF;
    SELECT coalesce(jsonb_agg(x.item),'[]'::jsonb) INTO v_add
      FROM jsonb_array_elements(v_desired) AS x(item)
     WHERE NOT (v_expected @> jsonb_build_array(x.item));
    PERFORM logos_t3.check_roles('operation',v_add);
    SELECT greatest(clock_timestamp(),max(greatest(r.valid_from,r.valid_to))+interval '1 microsecond')
      INTO v_at FROM logos_t3.operation_entity_roles r WHERE r.operation_id=p_id;
    UPDATE logos_t3.operation_entity_roles r SET valid_to=v_at WHERE r.operation_id=p_id AND r.valid_to IS NULL
      AND NOT (v_desired @> jsonb_build_array(jsonb_build_object('entity_id',r.entity_id,'role_code',r.role_code)));
    INSERT INTO logos_t3.operation_entity_roles(operation_id,entity_id,role_code,valid_from)
      SELECT p_id,d.entity_id,d.role_code,v_at FROM jsonb_to_recordset(v_add) AS d(entity_id uuid,role_code text);
    RETURN true;
END
$fn$;

CREATE FUNCTION logos_t3.set_project_roles(p_id uuid,p_expected jsonb,p_desired jsonb)
RETURNS boolean LANGUAGE plpgsql VOLATILE SECURITY DEFINER SET search_path = ''
AS $fn$
DECLARE
    v_expected jsonb := logos_t3.pairs(p_expected);
    v_desired jsonb := logos_t3.pairs(p_desired);
    v_add jsonb;
    v_at timestamptz;
BEGIN
    IF p_id IS NULL OR current_setting('transaction_isolation') <> 'read committed' THEN
        RAISE EXCEPTION 'READ COMMITTED and parent UUID required' USING ERRCODE='22023';
    END IF;
    IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:T3:project:'||p_id::text,0)) THEN
        RAISE EXCEPTION 'participations busy' USING ERRCODE='55P03';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM public.projects WHERE id=p_id) THEN
        RAISE EXCEPTION 'parent not found' USING ERRCODE='23503';
    END IF;
    IF logos_t3.current_pairs('project',p_id) <> v_expected THEN
        RAISE EXCEPTION 'participation snapshot changed' USING ERRCODE='P0001';
    END IF;
    IF v_desired=v_expected THEN RETURN false; END IF;
    SELECT coalesce(jsonb_agg(x.item),'[]'::jsonb) INTO v_add
      FROM jsonb_array_elements(v_desired) AS x(item)
     WHERE NOT (v_expected @> jsonb_build_array(x.item));
    PERFORM logos_t3.check_roles('project',v_add);
    SELECT greatest(clock_timestamp(),max(greatest(r.valid_from,r.valid_to))+interval '1 microsecond')
      INTO v_at FROM logos_t3.project_entity_roles r WHERE r.project_id=p_id;
    UPDATE logos_t3.project_entity_roles r SET valid_to=v_at WHERE r.project_id=p_id AND r.valid_to IS NULL
      AND NOT (v_desired @> jsonb_build_array(jsonb_build_object('entity_id',r.entity_id,'role_code',r.role_code)));
    INSERT INTO logos_t3.project_entity_roles(project_id,entity_id,role_code,valid_from)
      SELECT p_id,d.entity_id,d.role_code,v_at FROM jsonb_to_recordset(v_add) AS d(entity_id uuid,role_code text);
    RETURN true;
END
$fn$;


CREATE FUNCTION logos_t3.save_event(
    p_event_id uuid,p_expected_event jsonb,p_event jsonb,p_open_operation boolean,
    p_expected_pairs jsonb,p_desired_pairs jsonb,p_operation_pairs jsonb DEFAULT NULL
) RETURNS TABLE(event_id uuid,operation_id uuid,roles jsonb)
LANGUAGE plpgsql VOLATILE SECURITY DEFINER SET search_path = ''
AS $fn$
DECLARE
    v_event logos_t3.event_fields := logos_t3.parse_event(p_event);
    v_expected logos_t3.event_fields;
    v_current logos_t3.event_fields;
    v_expected_pairs jsonb := logos_t3.pairs(p_expected_pairs);
    v_desired jsonb := logos_t3.pairs(p_desired_pairs);
    v_add jsonb;
    v_status text;
    v_id uuid := p_event_id;
    v_operation uuid := v_event.reference_id;
BEGIN
    IF current_setting('transaction_isolation') <> 'read committed' OR p_open_operation IS NULL THEN
        RAISE EXCEPTION 'READ COMMITTED and explicit opening flag required' USING ERRCODE='22023';
    END IF;
    IF p_operation_pairs IS NOT NULL AND NOT p_open_operation THEN
        RAISE EXCEPTION 'operation participations require opening' USING ERRCODE='22023';
    END IF;
    IF p_open_operation AND v_event.reference_id IS NOT NULL THEN
        RAISE EXCEPTION 'opening takes no target reference' USING ERRCODE='22023';
    END IF;
    IF p_event_id IS NULL THEN
        IF p_expected_event IS NOT NULL OR v_expected_pairs <> '[]'::jsonb THEN
            RAISE EXCEPTION 'unexpected snapshot for new event' USING ERRCODE='22023';
        END IF;
    ELSE
        v_expected := logos_t3.parse_event(p_expected_event);
        SELECT e.status INTO v_status FROM public.events e WHERE e.id=v_id FOR NO KEY UPDATE;
        IF NOT FOUND OR v_status IS DISTINCT FROM 'NEW' THEN
            RAISE EXCEPTION 'event missing or no longer NEW' USING ERRCODE='P0001';
        END IF;
        SELECT e.raw_input,e.type,e.amount,e.unit,e.event_date,e.project_id,e.entity_id,e.reference_id
          INTO v_current FROM public.events e WHERE e.id=v_id;
        IF v_expected IS DISTINCT FROM v_current
           OR v_expected_pairs <> logos_t3.current_pairs('event',v_id) THEN
            RAISE EXCEPTION 'event snapshot changed' USING ERRCODE='P0001';
        END IF;
    END IF;

    IF p_open_operation THEN
        SELECT x.event_id,x.operation_id INTO STRICT v_id,v_operation
          FROM public.logos_t2_start_operation(
            v_event.raw_input,v_event.type,v_event.amount,v_event.unit,v_event.event_date,
            v_event.project_id,v_event.entity_id,p_event_id,v_expected.reference_id
          ) x;
    ELSIF p_event_id IS NULL THEN
        INSERT INTO public.events(raw_input,type,amount,unit,event_date,project_id,entity_id,
                                  reference_id,status,updated_at,payload)
        VALUES(v_event.raw_input,v_event.type,v_event.amount,v_event.unit,v_event.event_date,
               v_event.project_id,v_event.entity_id,v_event.reference_id,'NEW',now(),'{}'::jsonb)
        RETURNING id INTO v_id;
    ELSIF v_current IS DISTINCT FROM v_event THEN
        UPDATE public.events e
           SET raw_input=v_event.raw_input,type=v_event.type,amount=v_event.amount,unit=v_event.unit,
               event_date=v_event.event_date,project_id=v_event.project_id,entity_id=v_event.entity_id,
               reference_id=v_event.reference_id,updated_at=now()
         WHERE e.id=v_id;
    END IF;

    SELECT coalesce(jsonb_agg(x.item),'[]'::jsonb) INTO v_add
      FROM jsonb_array_elements(v_desired) AS x(item)
     WHERE NOT (v_expected_pairs @> jsonb_build_array(x.item));
    PERFORM logos_t3.check_roles('event',v_add);
    DELETE FROM logos_t3.event_entity_roles r WHERE r.event_id=v_id
      AND NOT (v_desired @> jsonb_build_array(jsonb_build_object('entity_id',r.entity_id,'role_code',r.role_code)));
    INSERT INTO logos_t3.event_entity_roles(event_id,entity_id,role_code)
      SELECT v_id,d.entity_id,d.role_code FROM jsonb_to_recordset(v_add) AS d(entity_id uuid,role_code text);
    IF p_operation_pairs IS NOT NULL THEN
        PERFORM logos_t3.set_operation_roles(v_operation,'[]'::jsonb,p_operation_pairs);
    END IF;
    RETURN QUERY SELECT v_id,v_operation,logos_t3.current_pairs('event',v_id);
END
$fn$;

CREATE FUNCTION logos_t3.read_roles(p_scope text,p_id uuid)
RETURNS TABLE(entity_id uuid,role_code text,role_label text,enabled boolean,
              valid_from timestamptz,valid_to timestamptz)
LANGUAGE sql STABLE SECURITY DEFINER SET search_path = ''
AS $fn$
    SELECT a.entity_id,a.role_code,r.label,r.enabled,a.valid_from,a.valid_to
      FROM logos_t3.role_links a JOIN logos_t3.participation_roles r
        ON (r.scope,r.code)=(a.scope,a.role_code)
     WHERE a.scope=p_scope AND a.parent_id=p_id
     ORDER BY a.valid_from NULLS FIRST,a.entity_id,a.role_code COLLATE pg_catalog."C"
$fn$;

CREATE FUNCTION logos_t3.role_catalog(p_scope text)
RETURNS TABLE(code text,label text)
LANGUAGE sql STABLE SECURITY DEFINER SET search_path = ''
AS $fn$
    SELECT r.code,r.label FROM logos_t3.participation_roles r
    WHERE r.scope=p_scope AND r.enabled ORDER BY r.label,r.code
$fn$;


GRANT USAGE ON SCHEMA public TO logos_t3_owner;
GRANT SELECT (id,status,raw_input,type,amount,unit,event_date,project_id,entity_id,reference_id),
      INSERT (raw_input,type,amount,unit,event_date,project_id,entity_id,reference_id,status,updated_at,payload),
      UPDATE (raw_input,type,amount,unit,event_date,project_id,entity_id,reference_id,updated_at)
      ON public.events TO logos_t3_owner;
GRANT SELECT (id), INSERT (created_at) ON public.operations TO logos_t3_owner;
GRANT SELECT (id) ON public.projects TO logos_t3_owner;
GRANT EXECUTE ON FUNCTION public.logos_t2_start_operation(text,text,numeric,text,date,uuid,uuid,uuid,uuid)
      TO logos_t3_owner;

CREATE TRIGGER event_role_guard BEFORE INSERT OR UPDATE OR DELETE ON logos_t3.event_entity_roles
FOR EACH ROW EXECUTE FUNCTION logos_t3.guard_event_role();
CREATE TRIGGER events_t3_remove_roles BEFORE DELETE ON public.events
FOR EACH ROW EXECUTE FUNCTION logos_t3.on_delete_event();

REVOKE ALL ON SCHEMA logos_t3 FROM PUBLIC,anon,authenticated,service_role,logos_retool_t2;
REVOKE ALL ON ALL TABLES IN SCHEMA logos_t3 FROM PUBLIC,anon,authenticated,service_role,logos_retool_t2;
REVOKE ALL ON ALL FUNCTIONS IN SCHEMA logos_t3 FROM PUBLIC,anon,authenticated,service_role,logos_retool_t2;
REVOKE ALL ON TYPE logos_t3.event_fields FROM PUBLIC,anon,authenticated,service_role,logos_retool_t2;
GRANT USAGE ON SCHEMA logos_t3 TO logos_retool_t2;
GRANT EXECUTE ON FUNCTION logos_t3.save_event(uuid,jsonb,jsonb,boolean,jsonb,jsonb,jsonb) TO logos_retool_t2;
GRANT EXECUTE ON FUNCTION logos_t3.set_operation_roles(uuid,jsonb,jsonb) TO logos_retool_t2;
GRANT EXECUTE ON FUNCTION logos_t3.set_project_roles(uuid,jsonb,jsonb) TO logos_retool_t2;
GRANT EXECUTE ON FUNCTION logos_t3.read_roles(text,uuid) TO logos_retool_t2;
GRANT EXECUTE ON FUNCTION logos_t3.role_catalog(text) TO logos_retool_t2;

ALTER TABLE logos_t3.participation_roles OWNER TO logos_t3_owner;
ALTER TABLE logos_t3.event_entity_roles OWNER TO logos_t3_owner;
ALTER TABLE logos_t3.operation_entity_roles OWNER TO logos_t3_owner;
ALTER TABLE logos_t3.project_entity_roles OWNER TO logos_t3_owner;
ALTER VIEW logos_t3.role_links OWNER TO logos_t3_owner;
ALTER TYPE logos_t3.event_fields OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.parse_event(jsonb) OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.pairs(jsonb) OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.current_pairs(text,uuid) OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.check_roles(text,jsonb) OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.guard_event_role() OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.on_delete_event() OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.save_event(uuid,jsonb,jsonb,boolean,jsonb,jsonb,jsonb) OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.set_operation_roles(uuid,jsonb,jsonb) OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.set_project_roles(uuid,jsonb,jsonb) OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.read_roles(text,uuid) OWNER TO logos_t3_owner;
ALTER FUNCTION logos_t3.role_catalog(text) OWNER TO logos_t3_owner;
REVOKE CREATE ON SCHEMA logos_t3 FROM logos_t3_owner;
REVOKE logos_t3_owner FROM CURRENT_USER GRANTED BY CURRENT_USER;

DO $acl$
DECLARE
    v_role text;
    v_function oid;
    v_owner oid := 'logos_t3_owner'::regrole;
    v_retool oid := 'logos_retool_t2'::regrole;
    v_installer oid := current_user::regrole;
BEGIN
    IF EXISTS (
        SELECT 1 FROM pg_auth_members m
        WHERE m.roleid=v_owner AND (m.member<>v_installer OR m.set_option OR m.inherit_option)
    ) OR EXISTS (
        SELECT 1 FROM pg_auth_members m WHERE m.member=v_owner
    ) THEN
        RAISE EXCEPTION 'unexpected role membership for participation owner';
    END IF;
    IF EXISTS (
        SELECT 1 FROM pg_namespace n CROSS JOIN LATERAL aclexplode(n.nspacl) a
        WHERE n.nspname='logos_t3' AND a.grantee NOT IN (v_installer,v_owner,v_retool)
    ) OR EXISTS (
        SELECT 1 FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace
        CROSS JOIN LATERAL aclexplode(c.relacl) a
        WHERE n.nspname='logos_t3' AND a.grantee<>v_owner
    ) OR EXISTS (
        SELECT 1 FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace
        JOIN pg_attribute col ON col.attrelid=c.oid
        CROSS JOIN LATERAL aclexplode(col.attacl) a
        WHERE n.nspname='logos_t3' AND a.grantee<>v_owner
    ) OR EXISTS (
        SELECT 1 FROM pg_proc p JOIN pg_namespace n ON n.oid=p.pronamespace
        CROSS JOIN LATERAL aclexplode(coalesce(p.proacl,acldefault('f',p.proowner))) a
        WHERE n.nspname='logos_t3' AND a.grantee NOT IN (
           v_owner,CASE WHEN p.proname IN ('save_event','set_operation_roles','set_project_roles',
                                         'read_roles','role_catalog') THEN v_retool ELSE v_owner END)
    ) THEN
        RAISE EXCEPTION 'unexpected ACL grantee in private schema';
    END IF;
    IF NOT has_schema_privilege(v_owner,'logos_t3','USAGE')
       OR has_schema_privilege(v_owner,'logos_t3','CREATE')
       OR NOT has_schema_privilege(v_owner,'public','USAGE') THEN
        RAISE EXCEPTION 'unexpected schema privileges for participation owner';
    END IF;
    IF EXISTS (
        SELECT 1 FROM (VALUES
            ('public.events','SELECT',ARRAY['id','status','raw_input','type','amount','unit','event_date','project_id','entity_id','reference_id']),
            ('public.events','INSERT',ARRAY['raw_input','type','amount','unit','event_date','project_id','entity_id','reference_id','status','updated_at','payload']),
            ('public.events','UPDATE',ARRAY['raw_input','type','amount','unit','event_date','project_id','entity_id','reference_id','updated_at']),
            ('public.operations','SELECT',ARRAY['id']),
            ('public.operations','INSERT',ARRAY['created_at']),
            ('public.projects','SELECT',ARRAY['id'])
        ) AS spec(relation,privilege,columns)
        CROSS JOIN LATERAL unnest(spec.columns) AS requested(column_name)
        WHERE NOT has_column_privilege(v_owner,spec.relation,requested.column_name,spec.privilege)
    ) OR NOT has_function_privilege(v_owner,
        'public.logos_t2_start_operation(text,text,numeric,text,date,uuid,uuid,uuid,uuid)','EXECUTE') THEN
        RAISE EXCEPTION 'missing grants for participation owner';
    END IF;
    IF has_table_privilege(v_owner,'public.events','DELETE,TRUNCATE,TRIGGER')
       OR has_table_privilege(v_owner,'public.operations','UPDATE,DELETE,TRUNCATE,TRIGGER')
       OR has_table_privilege(v_owner,'public.projects','INSERT,UPDATE,DELETE,TRUNCATE,TRIGGER') THEN
        RAISE EXCEPTION 'unexpected grants for participation owner';
    END IF;
    FOREACH v_role IN ARRAY ARRAY['anon','authenticated','service_role','logos_retool_t2'] LOOP
        IF EXISTS (
            SELECT 1 FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace
            WHERE n.nspname='logos_t3' AND c.relkind IN ('r','v')
              AND (has_table_privilege(v_role,c.oid,'SELECT,INSERT,UPDATE,DELETE,TRUNCATE,REFERENCES,TRIGGER')
                   OR has_any_column_privilege(v_role,c.oid,'SELECT,INSERT,UPDATE,REFERENCES'))
        ) THEN
            RAISE EXCEPTION 'unexpected direct participation access for %',v_role;
        END IF;
        IF has_schema_privilege(v_role,'logos_t3','CREATE')
           OR (v_role<>'logos_retool_t2' AND has_schema_privilege(v_role,'logos_t3','USAGE')) THEN
            RAISE EXCEPTION 'unexpected participation schema privilege for %',v_role;
        END IF;
        FOR v_function IN
            SELECT p.oid FROM pg_proc p JOIN pg_namespace n ON n.oid=p.pronamespace
             WHERE n.nspname='logos_t3'
               AND (v_role<>'logos_retool_t2' OR p.proname NOT IN
                    ('save_event','set_operation_roles','set_project_roles','read_roles','role_catalog'))
        LOOP
            IF has_function_privilege(v_role,v_function,'EXECUTE') THEN
                RAISE EXCEPTION 'unexpected participation routine privilege for %',v_role;
            END IF;
        END LOOP;
    END LOOP;
END
$acl$;
COMMIT;
```

</details>

TABELLA: system_logs

Funzione:

logging eventi sistema.

STATO:

presente
NON utilizzata
RELAZIONI

events → projects

tramite project_id opzionale, protetto dalla FK validata events_project_id_fkey

events → entities

tramite entity_id opzionale, protetto dalla FK validata events_entity_id_fkey

events → operations

tramite reference_id opzionale, protetto dalla FK events_reference_id_fkey. Ogni operazione mantiene almeno un evento. Le partecipazioni dirette all’operazione restano indipendenti dai legami degli eventi.

Nota:

scelta semantica delle associazioni demandata al frontend; esistenza dei riferimenti non NULL e lifecycle protetti anche nel DB.

COMPORTAMENTO GLOBALE

Flusso create evento ordinario:

input
→ command_intent_state
→ se NON è comando puro
→ parsing controlled
→ normalization base
→ duration normalization
→ type classification base
→ match state project/entity
→ create_suggestion_state
→ eventuale insert_project / insert_entity inline previa conferma utente
→ select_project / select_entity
→ preview / suggestion container
→ conferma manuale delegata a `confirm_event`
→ comando `save` tramite `m10_t2_act`, con riferimento, coppie ed eventuale apertura della Operation
→ status NEW dopo la scrittura

Flusso command strutturale:

input
→ command_intent_state
→ se è comando puro
→ container_command_intent
→ eventuale insert_project / insert_entity previa conferma utente
→ feedback UI
→ nessun insert_event
→ nessun status NEW

Flusso UI readiness / visibility:

input / edit / command
→ ui_visibility_mode
→ preview_analysis_state
→ input_analysis_result
→ Hidden principali flow input
→ nessuna scrittura DB

Regola:

questo flusso coordina solo visibilità/readiness UI.
Non genera insert_event.
Non genera update_event.
Non genera insert_project.
Non genera insert_entity.
Non modifica schema.
Non persiste helper state.

Flusso edit:

evento NEW
→ load raw_input
→ parsing controlled
→ normalization base
→ duration normalization
→ type classification base
→ match state project/entity
→ create_suggestion_state
→ eventuale insert_project / insert_entity previa conferma utente
→ select_project / select_entity
→ preview / suggestion container
→ conferma manuale delegata a `confirm_event`
→ solo in presenza di variazioni o apertura, comando `save` con i dati attesi del NEW
→ il NEW mantiene il proprio stato. Il comando può modificare anche tipo e chiavi esterne anagrafiche
→ `updated_at` può cambiare anche a seguito di una modifica della correlazione. Il no-op non scrive

[Instradamento M06](04_LOGOS_Retool_Architecture.md#instradamento-m06)

Il database:

non interpreta dati
non esegue validazione semantica completa; verifica i riferimenti project/entity tramite FK
non corregge dati
non normalizza dati
non decide il tipo dell’input ordinario. Deriva il tipo del rimborso guidato M10
non decide project/entity
non risolve ambiguità project/entity
non crea project/entity automaticamente
non salva suggestion state
non interpreta command intent
non distingue evento ordinario da comando puro
non salva command_intent_state
non salva feedback_mode
non salva ui_visibility_mode
non salva ui_visibility_state
non salva preview_analysis_state
non salva input_analysis_result
non salva readiness/visibility UI
non salva stato Hidden componenti
non salva canShowConfirm / canConfirm
non crea record events da command intent
non esegue update_event da “modifica evento”
non collega automaticamente project/entity creati agli eventi
mantiene le revisioni M10 dei WRITTEN, senza storico generale degli edit NEW

Per l’input ordinario il database riceve type già determinato lato frontend.

Il database riceve project_id/entity_id già determinati lato frontend
tramite select_project.value / select_entity.value.

Se project/entity vengono creati inline,
il database riceve prima una nuova riga in projects/entities.
Solo dopo eventuale conferma evento riceve project_id/entity_id dentro events.

NORMALIZATION BASE / DURATION NORMALIZATION / TYPE CLASSIFICATION / MATCH ENGINE / CREATE SUGGESTION E DATABASE

La normalizzazione base, la duration normalization e la type classification base NON hanno modificato lo schema.

Hanno modificato solo la qualità del payload inviato a Supabase.

Normalizzazione / classificazione lato Retool:

amount numeric
unit text normalizzata
event_date civile proposta solo in creazione se assente, conservata per campo in edit
durate certe ore/minuti convertite in minuti
type valorizzato a livello base
raw_input preservato

Regole principali:

458,78 → 458.78
1.500 → 1500
1.500,50 → 1500.5

Durate certe:

1ora → amount 60, unit minuti
1 ora → amount 60, unit minuti
1,5 ore → amount 90, unit minuti
1 ora e 15 minuti → amount 75, unit minuti
2h30 → amount 150, unit minuti
A fine testo, `2 ore 30` e `2 h 30` indicano 150 minuti. Se segue un termine come in `2 ore 30 rendering`, la cifra potrebbe essere un conteggio. R08 chiede di chiarire. Usare `2h30 rendering` o `2h 30 minuti al rendering`.
18min → amount 18, unit minuti
90 minuti → amount 90, unit minuti

Per un nuovo testo o una modifica del testo, giorni e settimane non determinano un totale in minuti. Se il parser rileva una durata irrisolta, la conferma richiede chiarimenti prima dell’invio.

2 giorni → amount null, unit null
1 settimana → amount null, unit null

Numeri semantici:

villa 2 → amount null, unit null

Decisione:

Il formato localizzato italiano NON viene salvato come stringa.

Il DB salva:

1500.5

La Sintesi presenta il valore in formato italiano, per esempio

1500,50 €

Questo appartiene al layer preview/output, non allo schema DB.

Esempi di classificazione base anteriori al risolutore M06

parsed.unit = minuti → type Tempo
euro + keyword controllate di uscita → type Spesa
euro + keyword controllate di entrata → type Incasso
euro senza direzione chiara → type Evento
segnali economici contrastanti → type Evento
nessuna unit significativa → type Evento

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

Match Engine Unification First Controlled Level:

project_state / entity_state calcolano:
- matches
- count
- hasMatch
- isAmbiguous
- singleMatch
- moreSpecificMatches
- hasMoreSpecificMatches

select_project / select_entity sono le fonti finali per:
- events.project_id
- events.entity_id

Il DB non riceve match state,
non riceve matches,
non riceve confidence,
non riceve moreSpecificMatches.

Riceve solo:
- project_id
- entity_id

oppure null.

Project / Entity Create Suggestion First Controlled Level:

create_suggestion_state calcola suggestion lato Retool.

Non viene persistito:

- noMatch
- shouldSuggestCreate
- candidateName
- draftName
- dismissed state
- create_suggestion_state.data

Il DB riceve solo:

- nuova riga in projects, se l’utente conferma insert_project
- nuova riga in entities, se l’utente conferma insert_entity
- project_id/entity_id in events, solo se l’utente conferma l’evento

Nessuna modifica schema è stata introdotta.

------------------------------------------------
INPUT ANALYSIS RESULT / PREVIEW ANALYSIS STATE / UI READINESS E DATABASE
------------------------------------------------

Decisione:

UI Readiness / Visibility Aggregator,
Preview Analysis State,
Input Analysis Result,
Visibility Migration Completion
e Linting / Retool Query Safety Pass
NON modificano lo schema DB.

Sono rimasti invariati:

- events
- projects
- entities
- payload
- system_logs

Non sono stati aggiunti:

- input_analysis_result
- preview_analysis_state
- ui_visibility_mode
- ui_visibility_state
- readiness_state
- visibility_state
- canShowEventPreview
- canShowCommandContainer
- canShowEventData
- canShowAssociationSuggestions
- canShowConfirm
- canConfirm
- button_confirm_state
- hidden_state_payload
- preview_status_payload
- hint_payload
- command_visibility_payload

Origine runtime:

- ui_visibility_mode lato Retool
- preview_analysis_state lato Retool
- input_analysis_result lato Retool
- ui_visibility_state residuo tecnico Retool deprecabile / rollback

Regole:

- input_analysis_result governa Hidden principali del flow input
- preview_analysis_state alimenta hint/status della Sintesi
- ui_visibility_mode agisce come latch empty / event / command
- ui_visibility_state resta residuo tecnico deprecabile / rollback
- nessuno di questi helper viene persistito
- nessuno di questi helper modifica amount / unit / event_date / type / project_id / entity_id
- nessuno di questi helper modifica raw_input
- nessuno di questi helper modifica payload
- nessuno di questi helper crea eventi
- nessuno di questi helper crea project/entity

Impatto DB:

nessuno.

Impatto runtime:

solo frontend Retool.

Nota:

button_input_confirm.Hidden è stato migrato a input_analysis_result.readiness.canShowConfirm.
button_input_confirm.Disabled resta guard funzionale separata.
Entrambi restano stati UI / component state Retool e non vengono persistiti nel DB.

Nota Linting / Retool Query Safety Pass:

typing_state e handle_event_success sono state eliminate come query legacy unused.
Questa eliminazione non ha modificato:

- schema DB
- tabelle
- campi
- payload
- query Supabase di scrittura
- dati persistiti

------------------------------------------------
DURATION NORMALIZATION E DATABASE
------------------------------------------------

Decisione:

La durata certa viene salvata usando i campi esistenti:

amount = totale minuti
unit = minuti

Non sono stati aggiunti campi dedicati.

NON esistono attualmente:

- duration_minutes
- duration_unit
- duration_payload
- duration_type
- duration_confidence

payload resta vuoto.

Esempio:

Input:

2h30 rendering

Frontend:

input_analysis_result.value.m06.amount = "150"
input_analysis_result.value.m06.unit = "minuti"

DB:

amount = 150
unit = minuti
raw_input = 2h30 rendering

Preview:

150 minuti
Il testo integrale rimane visibile.

Nota:

Il DB conserva il dato strutturato minimo.
La forma originale resta in raw_input.
La visualizzazione leggibile resta compito della preview/output.

Giorni e settimane:

2 giorni rendering
→ amount null
→ unit null
Per un nuovo testo o una modifica del testo, giorni e settimane non determinano un totale in minuti. Se il parser rileva una durata irrisolta, la conferma richiede chiarimenti prima dell’invio.

Motivo:

2 giorni può significare:

- 48 ore
- due giornate lavorative
- due giornate operative
- due giorni calendario

La conversione automatica non viene eseguita senza nodo dedicato.

------------------------------------------------
TYPE CLASSIFICATION BASE E DATABASE
------------------------------------------------

Decisione:

Il type viene salvato usando il campo esistente:

events.type

Non sono stati aggiunti campi dedicati.

Valori attuali:

- Evento
- Tempo
- Spesa
- Incasso

Origine runtime:

La scelta in select1 viene verificata e riportata nel tipo risolto da M06.

Catena:

select1.value
→ tipo risolto da M06 e verificato dal coordinatore
→ ramo di salvataggio pertinente quando cambia il contenuto
→ events.type

Nota terminologica:

select1 è un componente UI Select di Retool,
non una query.

------------------------------------------------
MATCH ENGINE UNIFICATION E DATABASE
------------------------------------------------

Fotografia del Match Engine Unification First Controlled Level. Le catene seguenti descrivono l’integrazione originaria. Nello stato T2 le FK anagrafiche sono risolte dal coordinatore, indipendentemente da `reference_id`.

Il nodo Match Engine Unification First Controlled Level non ha modificato lo schema DB.

Sono rimasti invariati:

- events.project_id
- events.entity_id
- projects
- entities
- payload

Non sono stati aggiunti:

- match_confidence
- match_source
- match_payload
- project_match_status
- entity_match_status
- pending_project_name
- pending_entity_name
- alias table
- relation table
- hierarchy table

Origine runtime:

project_state / entity_state lato Retool

Catena project:

project_state
→ select_project.value
→ payload.project_id
Storico prima di M06 → insert_event / update_event
→ events.project_id

Catena entity:

entity_state
→ select_entity.value
→ payload.entity_id
Storico prima di M06 → insert_event / update_event
→ events.entity_id

Regole:

- match univoco → select valorizzata
- match ambiguo non risolto → confirm bloccato
- match ambiguo risolto manualmente → confirm consentito
- nessun match → project_id/entity_id null
- project/entity non vengono creati automaticamente

Esempi:

villa 2 mario
→ events.project_id = Villa 2
→ events.entity_id = Mario

18 min ristrutturazione bagno
→ events.project_id = Ristrutturazione Bagno
→ events.type = Tempo
→ events.amount = 18
→ events.unit = minuti

mario
→ events.entity_id = Mario
→ hint più specifici gestito solo in UI
→ DB salva solo entity_id

alfie mario rossi
→ ambiguità entity
→ nessun insert/update finché non viene scelta entità

------------------------------------------------
PROJECT / ENTITY CREATE SUGGESTION E DATABASE
------------------------------------------------

Le catene della tranche originaria sotto conservano l’evidenza di creazione e selezione anagrafica. La conferma dell’evento segue oggi il [Lifecycle T3](03_LOGOS_Event_Lifecycle.md#salvataggio-event-con-partecipazioni).

Decisione:

Project / Entity Create Suggestion First Controlled Level NON modifica lo schema DB.

Sono rimasti invariati:

- events
- projects
- entities
- payload
- system_logs

Non sono stati aggiunti:

- pending_project_name
- pending_entity_name
- project_suggestion_status
- entity_suggestion_status
- suggestion_payload
- command_intent_type
- command_intent_payload
- audit trail dedicato
- relation table
- alias table

Origine runtime:

create_suggestion_state lato Retool

Catena project:

create_suggestion_state
→ input_new_project_name
→ insert_project
→ projects
→ projects_list refresh
→ select_project.value
→ payload.project_id
Storico prima di M06 → insert_event / update_event
→ events.project_id

Catena entity:

create_suggestion_state
→ input_new_entity_name
→ insert_entity
→ entities
→ entities_list refresh
→ select_entity.value
→ payload.entity_id
Storico prima di M06 → insert_event / update_event
→ events.entity_id

Regole:

- suggestion non viene persistita
- dismissed state non viene persistito
- project/entity creati inline sono record reali
- evento non viene salvato automaticamente dopo creazione project/entity
Storico prima di M06 - insert_event/update_event restano azioni separate
- project/entity mancanti non bloccano il salvataggio
- project/entity ambigui bloccano il salvataggio lato frontend
- nessuna creazione automatica lato DB

Esempio validato:

Input:
villa sierri 15 sopralluogo referente kappa

Step DB:

1. insert_project
→ projects.name = Villa Sierri 15

1. insert_entity
→ entities.name = Referente Kappa

1. Conferma manuale dell’evento tramite `confirm_event` e comando `save`
→ events.project_id = Villa Sierri 15
→ events.entity_id = Referente Kappa
→ events.raw_input = villa sierri 15 sopralluogo referente kappa
→ events.status = NEW

------------------------------------------------
COMMAND INTENT E DATABASE
------------------------------------------------

Decisione:

Command Intent — Create Project / Entity NON modifica lo schema DB.

Sono rimasti invariati:

- events
- projects
- entities
- payload
- system_logs

Non sono stati aggiunti:

- command_intent_type
- command_intent_payload
- command_intent_state
- command_action
- command_status
- feedback_mode
- command_log
- project_command_source
- entity_command_source
- event_command_source
- audit trail dedicato command
- relation table
- alias table
- deduplication table

Origine runtime:

command_intent_state lato Retool

Catena command project:

command_intent_state
→ container_command_intent
→ btn_command_create_project
→ insert_project
→ projects
→ projects_list refresh
→ feedback project_created
→ nessun insert_event

Catena command entity:

command_intent_state
→ container_command_intent
→ btn_command_create_entity
→ insert_entity
→ entities
→ entities_list refresh
→ feedback entity_created
→ nessun insert_event

Catena command guida evento:

command_intent_state
→ container_command_intent
→ btn_command_go_events
→ Lista eventi
→ nessuna scrittura DB

Regole:

- command_intent_state non viene persistito
- feedback_mode non viene persistito
- container_command_intent non viene persistito
- project/entity creati da command sono normali record projects/entities
- nessun evento viene creato da comando puro
- “modifica evento” da command non aggiorna events
- nessun audit trail dedicato command è stato introdotto
- nessuna deduplicazione strutturale DB è stata introdotta

Esempio validato project:

Input:

crea progetto Command Final Project 2

Step DB:

1. insert_project
→ projects.name = Command Final Project 2

2. nessun insert_event

Risultato:

- nuovo project creato
- nessun evento NEW creato

---

Esempio validato entity:

Input:

crea entità Command Final Entity 2

Step DB:

1. insert_entity
→ entities.name = Command Final Entity 2

2. nessun insert_event

Risultato:

- nuova entity creata
- nessun evento NEW creato

---

Esempio validato elemento già presente:

Input:

crea progetto villa

Step DB:

nessuna scrittura

Risultato:

- project esistente riconosciuto lato Retool
- nessuna duplicazione
- nessun evento NEW creato

---

Esempio validato guida evento:

Input:

modifica evento

Step DB:

nessuna scrittura

Risultato:

- routing UI verso Lista eventi
- nessun update_event

------------------------------------------------
INSERT
------------------------------------------------

Fotografia storica del payload insert_event anteriore a M06

type: type

Esempi validati:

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
→ project_id Villa 2
→ entity_id Mario

18 min ristrutturazione bagno
→ type Tempo
→ amount 18
→ unit minuti
→ project_id Ristrutturazione Bagno

Project / Entity Create Suggestion — insert_event validato:

villa sierri 15 sopralluogo referente kappa
→ project_id = Villa Sierri 15
→ entity_id = Referente Kappa
→ type Evento
→ amount null
→ unit null
→ status NEW

acquisto 50 euro materiale nuovo
→ project_id null
→ entity_id null
→ type Spesa
→ amount 50
→ unit euro
→ status NEW

Command Intent:

I comandi puri non chiamano insert_event.

Esempi:

crea progetto Command Final Project 2
→ insert_project
→ nessun insert_event

crea entità Command Final Entity 2
→ insert_entity
→ nessun insert_event

crea progetto villa
→ nessun insert_project se Villa esiste già
→ nessun insert_event

modifica evento
→ nessun insert_event

------------------------------------------------
UPDATE
------------------------------------------------

Percorso storico prima di M06. Campi aggiornati da update_event

type

Esempio validato:

Evento precedente senza type valorizzato,
modificato in:

1 ora e 45 minuti lavoro

DB dopo update:

type Tempo
amount 105
unit minuti
raw_input aggiornato
updated_at aggiornato
status NEW

Validazione Match Engine:

Evento modificato in:

villa 2 mario

DB dopo update:

type Evento
amount null
unit null
project_id Villa 2
entity_id Mario
raw_input aggiornato
updated_at aggiornato
status NEW

Evento modificato in:

18 min ristrutturazione bagno

DB dopo update:

type Tempo
amount 18
unit minuti
project_id Ristrutturazione Bagno
raw_input aggiornato
updated_at aggiornato
status NEW

Command Intent:

Il comando “modifica evento” non chiama update_event.

Comportamento:

modifica evento
→ guida UI
→ btn_command_go_events
→ Lista eventi
→ nessun update_event

L’update_event resta attivabile solo dal normale edit flow
su evento NEW selezionato dalla lista eventi.

------------------------------------------------
CONTROLLO UTENTE
------------------------------------------------

La classificazione automatica è prudente.

L’utente può modificare manualmente select1.

La scelta manuale viene salvata in events.type.

Esempi validati:

20 euro materiale
→ default Evento
→ utente seleziona Spesa
→ DB type Spesa

20 euro materiale
→ default Evento
→ utente seleziona Incasso
→ DB type Incasso

------------------------------------------------
CONTROLLO UTENTE SU PROJECT / ENTITY CREATE
------------------------------------------------

La creazione project/entity inline è controllata dall’utente.

Regole:

- Retool può proporre una creation suggestion
- l’utente deve confermare Crea progetto / Crea entità
- insert_project / insert_entity partono solo dopo azione esplicita
- il DB non crea risorse automaticamente
- dopo creazione project/entity, l’evento resta non salvato
- l’utente deve confermare manualmente l’evento
- l’utente può ignorare suggestion e salvare evento incompleto
- l’utente deve risolvere ambiguità project/entity prima del salvataggio

Questo mantiene separati:

- creazione risorsa
- salvataggio evento

La stessa regola vale per Command Intent:

- command create project crea solo project
- command create entity crea solo entity
- nessun evento viene salvato automaticamente
- l’eventuale uso del nuovo project/entity in events avviene solo in un successivo flow evento ordinario

------------------------------------------------
LIMITI
------------------------------------------------


Nota post Data Structure / Entity Hierarchy:

Non implementato anche:

- modalità guidata project/entity completa
- valorizzazione type project/entity da UI
- valorizzazione metadata guidata
- profili metadata operativi
- duplicate alert strutturato nel create flow
- warning elementi simili nel create flow
- merge duplicati
- data hygiene storico
- alias engine

Decisione:

questi elementi restano evoluzioni future e non modificano lo schema attuale.

Non implementato:

- classificazione economica avanzata
- dizionario esteso keyword
- classificazione automatica da parole di dominio
- benzina/materiale/mangime → Spesa automatica
- amount firmato
- direction field
- KPI/reportistica
- retro-normalizzazione eventi storici
- match engine avanzato separato
- alias system
- fuzzy matching
- ranking avanzato
- command intent avanzato oltre create project/entity
- input analysis model unico
- input_analysis_result persistente
- preview_analysis_state persistente
- visibility/readiness persistente
- audit trail UI readiness
- audit trail preview/status/hint
- pending state avanzato project/entity
- audit trail dedicato creazione project/entity
- audit trail dedicato command intent

Nota:

events.type è ora valorizzato a livello base,
ma non abilita automaticamente output/KPI.

DATI PARZIALMENTE NORMALIZZATI
amount/unit base ora normalizzati lato frontend
duration normalization base implementata lato frontend
durate certe ore/minuti salvate in minuti
type classification base implementata lato frontend
events.type valorizzato per nuovi insert/update
giorni/settimane non convertiti automaticamente
type non sufficiente da solo per KPI avanzati
dati storici non retro-normalizzati
Match Engine Unification First Controlled Level implementato lato frontend
project_id/entity_id più coerenti quando selezionati
ambiguità project/entity non risolta bloccata lato frontend
nessun match project/entity non blocca il salvataggio
Project / Entity Create Suggestion First Controlled Level implementato lato frontend
projects/entities popolabili tramite insert inline controllato
evento salvabile con project_id/entity_id appena creati
suggestion ignorata consente project_id/entity_id null
Command Intent implementato lato frontend
command create project/entity non crea events
command_intent_state non persistito
feedback_mode non persistito

RELAZIONI OPZIONALI CON INTEGRITÀ REFERENZIALE
project/entity opzionali: NULL resta ammesso
events.project_id ed events.entity_id protetti dalle due FK validate del nodo 14
scelta semantica delle associazioni nel frontend; riferimenti e lifecycle protetti anche nel DB
match state non persistito
singleMatch non persistito
moreSpecificMatches non persistito

ENTITY — GERARCHIE E LIMITI DEL MATCHING
gerarchia stabile monogenitore disponibile secondo D-M05-01
ambiguità possibile
duplicati possibili
priority match minimo implementato lato Retool
hint più specifici implementato lato Retool
nessuna deduplicazione strutturale
creazione entity inline implementata a primo livello controllato
deduplicazione base solo lato frontend

PROJECT / ENTITY CREATE SUGGESTION

Implementata a primo livello lato Retool.

Limiti:

- nessun audit trail dedicato
- nessun pending state persistito
- command intent create project/entity implementato a primo livello controllato
- nessun command intent avanzato
- nessun command_intent_state persistito
- nessuna deduplicazione DB avanzata
- nessun alias system
- nessuna associazione automatica Project/Entity. La partecipazione esplicita è gestita da `logos_t3.project_entity_roles`.
- nessuna gerarchia automatica
- nessun vincolo DB introdotto dal nodo Create Suggestion; le FK evento appartengono al nodo 14

TYPE UTILIZZATO A LIVELLO BASE

events.type è ora utilizzato per Type Classification Base.

Valori attuali:

- Evento
- Tempo
- Spesa
- Incasso

Caratteristiche:

- scelto in Retool per l’input ordinario
- La scelta in select1 viene verificata e riportata nel tipo risolto da M06.
- in creazione ed edit del NEW il comando `save` passa il tipo a `logos_t3.save_event`
- modificabile direttamente nel NEW. Sul WRITTEN la correzione riguarda la versione efficace

Limiti:

- per il rimborso guidato il database determina il tipo opposto a quello della fonte
- nessun CHECK globale su type. La guardia M06 controlla il passaggio a WRITTEN e la correzione deve rispettare il contratto di misura
- non è retro-normalizzato sugli eventi storici
- non è ancora sufficiente da solo per KPI avanzati
- non gestisce amount firmato
- non gestisce direction field
- non contiene logica contabile avanzata

PAYLOAD INUTILIZZATO
sempre vuoto
nessuna struttura definita

Nota:

Duration Normalization NON usa payload.

Non è stato introdotto:

payload.duration
payload.duration_minutes
payload.duration_original_unit
payload.command_intent
payload.command_type
payload.feedback_mode

Questa scelta mantiene il modello dati semplice
e coerente con amount/unit esistenti.

Command Intent non usa payload.

Non è stato introdotto:

payload.command_intent
payload.command_type
payload.command_action
payload.feedback_mode

BOZZE NEW SENZA VERSIONAMENTO GENERALE
le modifiche alla bozza non sono tracciate storicamente
lo stato precedente del NEW viene sovrascritto. Per i WRITTEN vale [M10](#schema-m10)
logos_t3.save_event aggiorna il NEW dopo il confronto della preimage

DATI STORICI
eventi inseriti prima del Normalization Layer Base possono avere qualità inferiore
eventi inseriti prima della Duration Normalization possono avere durate in forma precedente
eventi inseriti prima della Type Classification Base possono avere type null o non valorizzato
nessuna retro-normalizzazione automatica implementata
eventuale bonifica futura richiede nodo dedicato

VINCOLI OPERATIVI
NON modificare schema attuale senza nodo dedicato
NON introdurre vincoli rigidi prematuri
mantenere flessibilità
evitare update su eventi WRITTEN / ERROR
preservare i trigger lifecycle approvati; ulteriori trigger o logiche DB richiedono un nodo dedicato
non spostare duration normalization in Supabase
non aggiungere campo duration_minutes senza nodo schema dedicato
non usare payload.duration senza decisione architetturale dedicata
non usare type per KPI finché matching/data quality/report readiness non saranno stabilizzati
non introdurre amount firmato senza nodo dedicato
non introdurre direction field senza nodo dedicato
non aggiungere constraint DB su type senza nodo schema dedicato
non aggiungere alias table senza nodo dedicato
non aggiungere project/entity relation table senza nodo dedicato
non aggiungere pending project/entity fields senza nodo dedicato
non aggiungere suggestion_payload senza nodo dedicato
non aggiungere ulteriori command_intent fields senza nodo dedicato
non spostare matching logic in Supabase
non spostare create_suggestion_state in Supabase
non spostare command_intent_state in Supabase
non creare eventi da comandi puri
non salvare feedback_mode nel DB
non salvare input_analysis_result nel DB
non salvare preview_analysis_state nel DB
non salvare ui_visibility_mode nel DB
non salvare ui_visibility_state nel DB
non salvare readiness/visibility UI nel DB
non aggiungere campi canShow* senza nodo schema dedicato
non aggiungere campi hint/status preview senza nodo schema dedicato
non usare payload per stati UI/readiness senza decisione architetturale dedicata
non creare project/entity automaticamente lato DB
non aggiungere audit trail project/entity senza nodo dedicato

assegnare, cambiare o rimuovere il superiore mediante l’Editor anagrafico e le guardie D-M05-01
non usare parent per alias, duplicati o somiglianze testuali
non valorizzare metadata da input evento rapido senza nodo dedicato
non usare metadata come contenitore caotico di relazioni core
non introdurre type verticali hard-coded nel core
non trasformare ruoli occasionali cliente/fornitore/tecnico in type base senza modello relazionale dedicato
non eseguire data hygiene storico prima della fine sviluppo core o prima della fase analisi dati/KPI
non eseguire merge duplicati automatico
non aprire guided mode completa senza readiness/minimum scope

Motivazione:

sistema ancora in fase evolutiva.

La qualità semantica viene migliorata progressivamente lato frontend;
il database preserva anche l’integrità dei riferimenti mediante le FK del nodo 14.

EVOLUZIONE FUTURA NON ATTIVA

Possibili estensioni:


DATA STRUCTURE / GUIDED MODE:

Project / Entity Guided Mode — Readiness & Minimum Scope
Project / Entity Guided Mode — Name + Type + Duplicate Alert Base
valorizzazione controllata type project/entity
label UI italiane per type tecnici DB
metadata guidato con schema_version
profili metadata location/person/organization/animal
duplicate alert esatto
warning elementi simili
merge duplicati controllato solo in nodo dedicato
data hygiene storico prima di analisi dati/KPI


TYPE:

classificazione economica avanzata
dizionario esteso keyword
amount firmato
direction field
eventuale vincolo valori type
eventuale bonifica type storico

ENTITY:

Genealogia avanzata e validazioni settoriali restano fuori dal Core qualificato. P1-02 comprende le gerarchie T1, la correlazione T2, le partecipazioni T3 e il [conteggio dimostrato in T4](#conteggio-per-coppia-in-m05t4).
Eventuali legami Entity–Project diversi dalle partecipazioni con ruolo richiedono un contratto proprio.
alias project/entity
deduplicazione
command intent avanzato oltre create project/entity
pending project/entity workflow avanzato
audit trail creazione project/entity

DATA QUALITY:

flag qualità evento
review status
confidence
source quality

eventuale audit trail UI/readiness solo con nodo dedicato
eventuale persistenza hint/status solo con nodo dedicato
eventuale preview_status persistente solo con nodo dedicato

ENGINE SUPPORT:

tabelle derivate
normalizzazione avanzata
duration advanced per giorni/settimane
type classification avanzata
economic direction advanced
deduplicazione
eventuale campo duration_minutes solo con nodo schema dedicato
eventuale payload.duration solo con nodo architetturale dedicato
match engine avanzato
fuzzy matching controllato
ranking avanzato
advanced command intent
input analysis model unico
suggestion model persistente solo se validato da nodo dedicato

eventuale input_analysis_result persistente solo se validato da nodo dedicato
eventuale preview_analysis_state persistente solo se validato da nodo dedicato
eventuale readiness model persistente solo se validato da nodo dedicato

VERSIONING FUTURO DELLE BOZZE NEW (distinto dalle revisioni M10 dei WRITTEN)

event_revisions
audit trail modifiche
storico raw_input / amount / unit
rollback eventi NEW

OUTPUT:

viste aggregate
dashboard
KPI
reportistica

OBIETTIVO DATABASE

Fornire base dati:

stabile
persistente
flessibile
semplice
compatibile con evoluzione incrementale

NON essere:

intelligente
autonoma
decisionale
vincolante in modo prematuro

Principio:

scelta semantica e coerenza applicativa governate dal frontend;
esistenza dei riferimenti non NULL garantita anche dalle FK del nodo 14.

Rischio:

incoerenze semantiche restano possibili con dati errati o associazioni a record
esistenti ma non pertinenti; le FK non sostituiscono matching e controllo umano.

Mitigazione attuale:

ui_state.parsed come fonte per amount/unit/event_date
select1.value come fonte per type
project_state/entity_state come fonte minima matching
select_project.value come fonte per project_id
select_entity.value come fonte per entity_id
insert_project / insert_entity controllati lato Retool
create_suggestion_state non persistito
command_intent_state non persistito
feedback_mode non persistito
separazione tra creazione risorsa e salvataggio evento
separazione tra comando puro e salvataggio evento
confirm guard su ambiguità non risolta
normalization base lato Retool
duration normalization lato Retool
type classification base lato Retool
insert/update validati su casi reali
raw_input preservato per debug/correzione futura

## Revisione storica v13

v13 — 2026-10-28 — Consolidamento proposto della tranche P1-01 referenziale del nodo 14: due FK evento validate, RESTRICT e nullable conservati; prove tecniche trasferite, nessun nuovo test live. Applicazione e pubblicazione documentali non attestate.

### Revisione precedente

v12 — 2026-10-27 — Riconciliazione documentale post-hardening 07/08: protezioni, provenienza e limiti delle prove; nessuna modifica applicativa. Lo storico precedente segue integralmente.

CHANGELOG

v01 — 2026-04-01

definizione schema base

v02 — 2026-04-03

allineamento utilizzo reale
distinzione campi attivi/non attivi
integrazione comportamento runtime

v03 — 2026-04-23

introduzione updated_at
introduzione update_event
aggiornamento modello append-only controllato
supporto editing eventi NEW

v04 — 2026-04-30

nessuna modifica schema DB
integrazione Normalization Layer Base lato frontend
chiarito amount numeric e unit text
documentata normalizzazione amount/unit prima di insert/update
documentato che raw_input resta preservato
chiarito che Supabase resta database passivo
esplicitato che i dati storici non sono retro-normalizzati
esplicitati limiti: no versioning, no type affidabile, no duration normalization

v05 — 2026-04-30

nessuna modifica schema DB
integrazione Duration Normalization Base lato frontend
chiarito che le durate certe ore/minuti vengono salvate come minuti
definita rappresentazione DB: amount = totale minuti, unit = minuti
documentato che raw_input preserva la forma originaria
documentato che giorni/settimane non vengono convertiti automaticamente
documentato che payload resta inutilizzato
documentato che non è stato introdotto duration_minutes
documentato che Supabase resta passivo
validati insert/update con durate normalizzate
esplicitati limiti: dati storici non retro-normalizzati, type non affidabile, giorni/settimane non normalizzati

v06 — 2026-05-01

nessuna modifica schema DB
integrazione Type Classification Base lato frontend
chiarito utilizzo reale di events.type
definiti valori attuali type: Evento, Tempo, Spesa, Incasso
documentato che type deriva da select1.value
chiarito che select1 è componente UI Retool, non query
documentata catena select1.value → payload.type → events.type
documentato insert_event con type
documentato update_event con type
documentato che DB non decide type
documentato che Supabase resta passivo
documentato amount ancora positivo per Spesa/Incasso
documentato che non esiste direction field
documentato che non esiste amount firmato
validati insert/update con type persistito
documentato override manuale utente su Spesa/Incasso
esplicitati limiti: no KPI automatici, no retro-normalizzazione storico, no classificazione economica avanzata
aggiornamento prossimo nodo consigliato: MATCH ENGINE UNIFICATION

v07 — 2026-05-02

nessuna modifica schema DB
integrazione Match Engine Unification First Controlled Level lato frontend
chiarito utilizzo più coerente di events.project_id / events.entity_id
documentato che project_id deriva da select_project.value
documentato che entity_id deriva da select_entity.value
documentato che select_project/select_entity sono alimentati da project_state/entity_state
documentato che DB non decide project/entity
documentato che DB non risolve ambiguità
documentato che DB non crea project/entity automaticamente
documentato che match state non viene persistito
documentato che matches/count/isAmbiguous/singleMatch/moreSpecificMatches restano runtime frontend
documentato confirm guard su ambiguità non risolta lato Retool
documentato che nessun match project/entity salva null e non blocca
documentato che ambiguità risolta manualmente consente salvataggio
documentati esempi villa 2 mario, ristrutturazione bagno, mario, alfie mario rossi
confermato schema invariato dopo Match Engine Unification
confermato payload inutilizzato
confermati limiti: no alias, no fuzzy, no ranking avanzato, no creazione guidata project/entity
nessun output/KPI anticipato

v08 — 2026-05-07

nessuna modifica schema DB
integrazione Project / Entity Create Suggestion First Controlled Level lato frontend
documentato insert_project
documentato insert_entity
documentato popolamento projects/entities da UI controllata
documentato che create_suggestion_state non viene persistito
documentato che suggestion / candidate / dismissed state non vengono salvati nel DB
documentato che evento non viene salvato automaticamente dopo creazione project/entity
documentata separazione tra creazione risorsa e salvataggio evento
documentato project_id/entity_id derivati da select dopo creazione inline
documentati esempi Villa Sierri 15 e Referente Kappa
documentato no-match generico salvabile con project_id/entity_id null
confermato schema invariato
confermato payload inutilizzato
confermato DB passivo
confermato nessun command intent implementato
confermato nessun audit trail dedicato project/entity
confermato nessuna deduplicazione avanzata DB
nessun output/KPI anticipato

v09 — 2026-05-13

nessuna modifica schema DB
integrazione Command Intent — Create Project / Entity lato Retool
documentato command_intent_state come stato runtime non persistito
documentato feedback_mode come stato UI non persistito
documentato container_command_intent come UI non persistita
documentato che Command Intent non aggiunge campi a events
documentato che Command Intent non aggiunge campi a projects
documentato che Command Intent non aggiunge campi a entities
documentato che Command Intent non aggiunge tabelle
documentato che nessun comando puro crea record in events
documentato che “crea progetto...” usa insert_project solo previa conferma utente
documentato che “crea entità...” usa insert_entity solo previa conferma utente
documentato che project/entity creati da command sono normali record projects/entities
documentato che feedback project_created / entity_created non viene salvato nel DB
documentato che “modifica evento” da command non chiama update_event
documentato “crea progetto villa” come nessuna duplicazione e nessun evento
documentata sezione Command Intent e Database
aggiornato impatto su events
aggiornato comportamento globale
aggiornati limiti
aggiornati vincoli operativi
confermato DB passivo
confermato payload inutilizzato
confermato nessun command_intent_payload
confermato nessun audit trail command
confermata nessuna deduplicazione strutturale DB
confermato nessun output/KPI anticipato

v10 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicato Pacchetto C — Documenti tecnici canonici su 05_LOGOS_Database_Schema
- documento aggiornato da v09 a v10
- confermato 05_LOGOS_Database_Schema come fonte canonica per schema DB LOGOS reale, tabelle, campi persistiti, campi non utilizzati, campi non esistenti, comportamento DB passivo, impatto insert/update e vincoli schema futuri
- aggiunta sezione RESPONSABILITÀ CANONICA DEL DOCUMENTO
- chiarito che State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo dello schema DB
- chiarito che il dettaglio completo del modello dati resta in questo documento e nei documenti canonici collegati
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System per input flow, parser, normalization, Command Intent, create_suggestion_state e input_analysis_result
  - 02_LOGOS_Match_Engine per Match Engine project/entity
  - 03_LOGOS_Event_Lifecycle per lifecycle evento
  - 04_LOGOS_Retool_Architecture per componenti/query/Hidden/button_input_confirm/insert_event/update_event/insert_project/insert_entity/wiring Retool
  - 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning e label visuali
  - LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
  - LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase as-is
- confermato schema DB invariato dopo UX Mobile Coherence Pass
- confermato schema DB invariato dopo UI Readiness / Visibility Aggregator
- confermato schema DB invariato dopo Preview Analysis State
- confermato schema DB invariato dopo Input Analysis Result
- confermato schema DB invariato dopo Visibility Migration Completion
- confermato schema DB invariato dopo Linting / Retool Query Safety Pass
- chiarito che ui_visibility_mode, ui_visibility_state, preview_analysis_state e input_analysis_result sono helper/transformer Retool non persistiti
- chiarito che canShowEventPreview, canShowCommandContainer, canShowEventData, canShowAssociationSuggestions, canShowConfirm e canConfirm non sono campi DB
- chiarito che button_input_confirm.Hidden e button_input_confirm.Disabled non vengono persistiti
- aggiunta sezione INPUT ANALYSIS RESULT / PREVIEW ANALYSIS STATE / UI READINESS E DATABASE
- aggiornati campi/stati non esistenti nello schema attuale
- aggiornati limiti e vincoli operativi
- nessuna riduzione aggressiva applicata
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica schema
- nessuna migrazione Supabase
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica preview
- nessuna modifica save flow
- nessuna modifica payload

v11 — 2026-06-23

- assorbito CHECKPOINT — DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL
- confermato checkpoint come documento temporaneo / archiviabile dopo aggiornamento documentale
- confermato schema DB invariato
- confermata assenza di migrazione Supabase
- confermata assenza di modifiche runtime Retool
- confermata assenza di modifiche parser, matching, preview, save flow e payload
- aggiunta sezione POLICY DATA STRUCTURE / PROJECT-ENTITY — POST CHECKPOINT 2026-06-23
- recepita fotografia reale export Supabase projects/entities/events/system_logs in forma sintetica
- consolidato principio LOGOS vertical-ready, non vertical-hardcoded
- definita policy Project come contenitore operativo dell’evento
- definita policy Entity come soggetto coinvolto nell’evento
- definito type project/entity come natura dell’oggetto e non ruolo occasionale
- stabilita separazione tra chiavi tecniche DB in inglese e label UI italiane
- proposti valori futuri project.type: workspace, location, job, internal, generic
- proposti valori futuri entity.type: person, organization, animal, generic
- chiarito che parent_project_id e parent_entity_id sono capacità dormienti, non inutili
- chiarito che parent va usato solo per gerarchie stabili e non per alias, duplicati o somiglianze testuali
- chiarito che metadata è fondamentale per il futuro ma deve essere guidato, non valorizzato da input evento rapido
- introdotto principio schema_version per metadata strutturati futuri
- indicati profili metadata futuri location/person/organization/animal senza renderli runtime attivo
- chiarito che metadata non deve contenere alias strutturali, deduplicazioni, relazioni core o merge
- registrata policy duplicati: alert futuro, nessun merge automatico
- registrata policy alias: futuro modello dedicato, non parent
- registrata policy Data Hygiene: rimandata a fine core / pre-analisi dati, salvo protezioni anti-nuovo-sporco
- chiarito che i comandi strutturali restano Command Intent / modalità guidata e non command event
- indicato prossimo nodo candidato: PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE
- indicato primo nodo implementativo eventuale: PROJECT / ENTITY GUIDED MODE — NAME + TYPE + DUPLICATE ALERT BASE
- esplicitato che guided mode completa non deve essere aperta come nodo unico troppo ampio

v14 — 2026-11-12 — N20/DOC-01, candidato PREPARE. Allineati campi type/status, default DB e ACTIVE applicativo; preservata la separazione tra schema, valori legacy e uso Retool.

v15 — 2026-11-27 — Sostituita la policy parent dormiente con il contratto effettivo D-M05-01. Integrata la migrazione R02 verificata e circoscritto lo storico. La revisione R02 rettifica anche i raccordi interni interessati.

v16 — 2026-12-01 — Documentato il delta DB M05/T2 R03 installato e raccordato il modello dati corrente. Fotografie storiche preservate. Registrato il blocco REST applicativo.

Rettifica documentale R02 della candidata v16 — 2026-12-01 — Spostato il riferimento operativo nella sezione di competenza, con persistenza SQL e stato applicativo espliciti.

Rettifica documentale R03 della candidata v16 — 2026-12-01 — Aggiunta la scheda organica di operations nel modello dati. Versione candidata e storico preservati.

v17 — 2026-12-07 — Consolidamento M05/T2. R03, schede events/operations, garanzie e utilizzo SQL R02. PASS limitato alle prove UAT acquisite. Consolidamento definitivo delle fonti T2 nella stessa versione candidata.

v18 — 2026-12-07 — Recepita la policy Q1 per INACTIVE, il futuro ARCHIVED e le precondizioni amministrative. Riconciliate le schede Project/Entity con Nome, Tipologia e ACTIVE esplicito nei quattro flussi N18.

v19 — 2026-12-15 — Documentate le partecipazioni R03, le tutele di stato, la concorrenza e le routine per ambito.

v20 — 2026-12-16 — Integrato nel corpo il sorgente completo SQL R03 e il rimando al provisioning amministrativo.

v21 — 2026-12-20 — Documentata la lettura temporale per coppia in M05/T4 e distinto il perimetro delle gerarchie T1.

v22 — 2026-12-26 — Precisati i controlli R05, l’ambito del trigger, i privilegi e il riuso del contratto T3.

v23 — 2026-12-29 — Integrati R04-A–D, oggetti privati, semantica delle versioni, rimborsi e contratto delle sette funzioni.

v24 — 2026-12-29 — Inseriti gli oggetti M10 nel modello dati e precisata la derivazione del tipo nei rimborsi.

v25 — 2027-01-01 — Integrati ricevute, ruoli e API T2. Distinta la contesa per richiesta da quella interna T1.

v26 — 2027-01-01 — Allineati tipo, esempi di creazione, modifica del NEW e invocazione della decisione sul server.
