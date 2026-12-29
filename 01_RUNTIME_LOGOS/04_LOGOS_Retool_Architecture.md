# 04_LOGOS_Retool_Architecture
Versione: v40

DATA: 2026-12-29

## Instradamento M06

Nella Draft Classic la stessa analisi precede tutti i rami. Il parser finale R08 alimenta lo snapshot. `preview_analysis_state` incorpora il risolutore, poi `input_analysis_result` espone m06 alla Sintesi e al coordinatore. Il coordinatore verifica richiesta, revisione, testo, tipo selezionato e readiness di `input_analysis_result.value.m06`. Da questo risultato prende raw_input, type, amount, unit ed event_date. Le FK derivano da `finalAssociationId` dopo le decisioni contestuali.

Le GET manuali senza cache `verify_projects_m06` e `verify_entities_m06` su `supabase_api_secure_test` verificano i riferimenti senza azzerare le Select con un refresh dei cataloghi. Il coordinatore verifica contesto, fingerprint e consenso prima della mutazione. `events_new` espone `t3_amount_exact:amount::text` per confrontare la preimage senza perdere cifre.

| Priorità | Condizione | Percorso |
| --- | --- | --- |
| 1 | Coppie Event cambiate, ruoli in apertura, modifica del contenuto o apertura da NEW, oppure perdita di precisione nel passaggio a Number per insert ordinario | `t3_save_event` con controllo dei campi e dei ruoli pertinenti |
| 2 | Nessun cambiamento in edit | No-op senza mutazione |
| 3 | Apertura da nuovo input senza coppie | `t2_start_operation` |
| 4 | Solo riferimento del NEW | `t2_set_event_reference` |
| 5 | Altra creazione ordinaria | `insert_event` |

`reference_id` identifica Operation. Le combinazioni incompatibili o prive di preimage attendibile fermano il ramo. I riscontri distinguono Event, Operation e partecipazioni. Per Approva e Scarta la Draft usa [M10](#eventi-m10) al posto della RPC storica. [Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06) · [Conferma e incertezze](03_LOGOS_Event_Lifecycle.md#conferma-m06)

## Partecipazioni nella Draft

La Draft aggiunge quattro pannelli in pagina al layout condiviso desktop/mobile. Non introduce una nuova pagina o una modale T3. Le sezioni si aprono su richiesta. Il compositore di Event riusa lo snapshot e il Click di conferma esistente.

| Componente | Collocazione | Chiave e responsabilità |
| --- | --- | --- |
| `participation_event` | `container_inactive_associations` | Nuovo input o UUID del NEW. Coppie Event affidate a confirm_event. |
| `participation_operation` | `container_t2_correlation` | In apertura accompagna l’ancora. Per Operation esistente gestisce l’UUID collegato con salvataggio separato. |
| `participation_archive` | `container_events_list` | Elenco WRITTEN ed ERROR e dettaglio Event in sola lettura. Eventuale gestione esplicita dell’Operation riferita. |
| `participation_project` | `project_selection_context` | UUID di table_projects_anag.selectedRow, gestione diretta del Project. |

`t3_roles_action` governa caricamento, aggiunta, rimozione e salvataggi dei soli contenitori esistenti. `t3_roles_view` proietta il pannello valido per vista, selezione e modalità. `t3_roles_state` è il relativo stato UI. Le bozze del compositore e le richieste da riconciliare hanno chiavi distinte. L’applicazione usa le cinque funzioni PostgreSQL autorizzate. La manutenzione del catalogo rimane amministrativa.

[Configurazione e sorgenti](LOGOS_RETOOL_RUNTIME_REAL.md#query-della-draft-t3) · [Conferma unica](03_LOGOS_Event_Lifecycle.md#salvataggio-event-con-partecipazioni) · [Presentazione](06_LOGOS_View_Preview_System.md#layout-condiviso-t3)

Il [registro dei componenti T3](#componenti-e-posizioni-t3) esplicita gerarchie, identificativi, posizioni e proprietà native aggiornate.

Il raccordo Q2 del 20 novembre e le configurazioni T2/T3 documentano le rispettive revisioni. Per le decisioni sulle bozze prevale [M10](#eventi-m10). Per le altre proprietà cambiate in M06 vale il [Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06).

<a id="m05t2--contratto-applicativo-candidato-per-r03"></a>

## M05/T2 — contratto applicativo ibrido

Classic `Logos/page1`, ambiente Retool `production`, Draft salvata. Il contratto applicativo usa due trasporti sulla stessa istanza `logos_template`. Gli esiti desktop R01 e Safari R02 sono VERIFICATI LIVE nel perimetro UAT del 4–5 dicembre 2026. UUID, proprietà e sorgenti sono nel [Runtime Retool](LOGOS_RETOOL_RUNTIME_REAL.md#configurazione-effettiva-retool-m05t2).

### Binding e dipendenze

Le risorse, le query e i riscontri sono descritti in [Supabase — integrazione](#integrazione-supabase-della-draft). La scelta della correlazione resta facoltativa e separata dalle decisioni anagrafiche INACTIVE.

### Wiring inline e controllo dell’esito

Il compositore usa `t2_operation`, `t2_form` e `t2_operation_action`. Si apre su scelta esplicita, abilita il catalogo quando richiesto e separa gli eventi ERROR dalle opzioni ordinarie. La selezione rappresenta un’operazione tramite un evento associato e salva l’UUID dell’operazione. Il [registro T3](LOGOS_RETOOL_RUNTIME_REAL.md#cablaggio-corrente-t3) documenta il cambio di modalità e le invalidazioni. Per il layout attuale vedere [View Preview](06_LOGOS_View_Preview_System.md#layout-condiviso-t3). Le prove precedenti restano nel [registro storico T2](LOGOS_RETOOL_RUNTIME_REAL.md#wiring-t2-retool).

Il [flusso di conferma](#conferma-nella-draft) descrive la guardia Disabled, l’invio singolo e le condizioni del riscontro. Il dettaglio delle transizioni è nel [Lifecycle](03_LOGOS_Event_Lifecycle.md#conferma-unica-e-salvataggio-t2).

### Provenienza e passaggi storici

La prima variante REST combinata è **storica**. R01 ha introdotto il trasporto PostgreSQL dove la Data API non esponeva le superfici. R02 ha sostituito la PATCH combinata con `t2_patch_event` SQL e il relativo coordinatore, entrambi riletti nella Draft. Gli export 58 e 60 coincidono e documentano la base post-R02 anteriore a T3. [Prove Retool](LOGOS_RETOOL_RUNTIME_REAL.md#verifiche-e-limiti-t2) · [Riscontro storico Data API](LOGOS_SUPABASE_RUNTIME_REAL.md#impedimento-storico-della-data-api)


## Contratto finale Q2 — wiring inline

Nella fotografia Q2 il percorso era input → snapshot correlato → proiezione IAR → decisioni native inline → unico button_input_confirm(begin) → confirm_event → unico INSERT/UPDATE. Componenti e UUID sono quelli riletti dopo STEP 3-B; nessuna nuova pagina o motore. Il codice dei motori sta in Input/Match, la persistenza in Lifecycle, il renderer in Preview; qui sono conservati wiring, binding e configurazioni native.

Host container_inactive_associations contiene Sintesi, gruppo Project e gruppo Entity nello Stack verticale; ogni gruppo contiene Text poi Select. Hidden dei gruppi combina analisi presente, canShowEventPreview e requiresDecision del proprio livello; i controlli mantengono il binding del livello. L’host/Sintesi non dipendono dalla presenza di decisioni INACTIVE e restano disponibili nei casi ACTIVE ordinari secondo le proprie guardie. Le due Select hanno esattamente Collega/Non collegare, valori contestuali, required, validazione, nessun handler di persistenza. Nella fotografia Q2 il pulsante finale è disabilitato per scelte mancanti o obsolete, oltre alla readiness canonica e isFetching.

Toggle «Modifica associazioni», default false, modifica soltanto Hidden dei campi manuali. Tipo rimane accessibile. Nessun handler/reset aggiunto al Toggle; la chiusura non cancella valori e il default chiuso vale al caricamento, non è un reset forzato ad ogni nuovo evento.

Eliminate le dodici sole chiamate modalFrame1.setHidden(true) dagli handler qualificati, preservando le invalidazioni esplicite. Successivamente eliminati il frame e gli otto figli legacy. event_confirmation, confirm_event, IAR, Select inline e pulsante normale preservati. Non esistono più controlli modali da riattivare o mantenere come secondo finale.

**Provenienza e limiti:** comportamento VERIFICATO LIVE nei checkpoint Q2 del 18–20 novembre 2026; in questo STEP 4 soltanto DOCUMENTATO e riconciliato sui file, senza nuovi accessi Retool/Supabase. UAT Safari UX-R1 4/4 PASS dichiarati dall’utente. Inventario 171→162 riconciliato da prove native; nessun export completo post-Delete. L08: Click «Vai agli eventi» non verificato LIVE, né PASS né FAIL. Draft non pubblicata, manutenzione ancora attiva. Il presente contenuto è PREPARE documentale per review: non attesta propria copia, verifica locale o pubblicazione Git.

## Wiring N21 — associazioni Project ed Entity (snapshot 15 novembre 2026)

### Inventario funzionale N21

I riferimenti 01–12 seguono il [registro dei sorgenti finali](LOGOS_RETOOL_RUNTIME_REAL.md#appendice-n21--sorgenti-delle-proprietà). La Draft N21 di riferimento è quella collaudata il 15 novembre 2026.

| ID | Proprietà | Collegamento operativo e responsabilità |
| --- | --- | --- |
| 01 | `project_state.query` | `input_raw.value` / `projects_list.data` → candidati Project B1 e prefissi informativi UX. |
| 02 | `entity_state.query` | `input_raw.value` / `entities_list.data` → candidati Entity B1. Read-only in UX. |
| 03 | `create_suggestion_state.query` | State + repertori completi + UUID delle Select → oggetti project/entity per hint e suggestion. |
| 04 | `select_project.defaultValue` | FK originale in edit o `singleMatch` ACTIVE nel nuovo evento. |
| 05 | `select_project.mappedOptionDisabled` | Opzioni Project complete, eccezione per lo stesso UUID storico. |
| 06 | `select_entity.defaultValue` | FK originale in edit o `singleMatch` ACTIVE nel nuovo evento. |
| 07 | `select_entity.mappedOptionDisabled` | Opzioni Entity complete, eccezione per lo stesso UUID storico. |
| 08 | `button_input_confirm.click` | Guardie, GET per nuove FK e invio POST/PATCH; reset e feedback dopo il successo. |
| 09 | `update_event.urlParameter.id` | ID del PATCH da `additionalScope.confirm_event_id`. |
| 10 | `preview_analysis_state.funcBody` | State, selezioni, suggestion e contesto edit → avvisi e status di Sintesi. |
| 11 | `sintesi.value` | Rappresentazione HTML di Sintesi / Da verificare con escaping e highlight testuale. |
| 12 | `select_entity.labels` | Mapped options → Label: suffisso UUID solo per omonimi, value `item.id`. |

Lotti: B1 01–03, B2/R01 04–09, UX 01, 03 e 10–12. I 14 interventi coinvolgono 12 proprietà perché 01 e 03 hanno una seconda versione UX. `button_input_confirm.Disabled` e Hidden, il data/value mapping delle Select, le liste anagrafiche, `btn_edit`, `create_anagrafica`, `input_raw.change`, R2 Dirty, G35 e N22 rimangono fuori dal delta.

| Oggetto | Proprietà e ruolo |
| --- | --- |
| `project_state`, `entity_state` | Query B1 sul repertorio completo. Solo `project_state` espone anche `prefixAlternatives` per la UX. |
| `create_suggestion_state` | Query B1 di estensione da match/UUID. Coordina il suggerimento Project con le alternative da prefisso; la creazione canonica N18 è separata. |
| `select_project`, `select_entity` | Default value e Mapped options → Disabled applicano il filtro ACTIVE in nuova associazione e preservano il valore storico in edit. Mapping value `item.id`. Il mapping Label Entity distingue omonimi con prefisso UUID della lunghezza necessaria. |
| `button_input_confirm` | Click R01: preflight per nuove FK, confronto del contesto e lock. La [madre Lifecycle](03_LOGOS_Event_Lifecycle.md) documenta il contratto del salvataggio. |
| `update_event` | URL parameter `id` risolto da `confirm_event_id`. Body e risorsa precedenti conservati. |
| `preview_analysis_state`, `sintesi` | Func body e value producono e rendono le informazioni contestuali. La [madre Preview](06_LOGOS_View_Preview_System.md) documenta il comportamento. |

`projects_list` e `entities_list` mantengono i GET completi senza cache. Non sono stati aggiunti componenti, query o regole SQL. La [fotografia runtime](LOGOS_RETOOL_RUNTIME_REAL.md) riporta i collaudi nella Draft e i limiti della verifica. Gli estratti di wiring dei nodi precedenti conservano la loro data.

## Wiring N19 — preview_analysis_state (checkpoint Work)

Nel Func body page1, i rami Project/Entity usano selectedProject/selectedEntity già risolti tramite UUID select_project.value/select_entity.value, sia nella guardia sia nell'avviso. candidateName rimane testo letto. Il contratto completo e i casi Select vuota/ambiguità sono nella madre 06_LOGOS_View_Preview_System.md, «Contratto corrente N19»; non sono duplicate qui logiche di matching o Conferma.

Il contratto e le prove N18 seguenti conservano integralmente la propria fotografia, compreso R1 allora aperto.

Fonti: dossier Work LOGOS_N19_DOC01_EVIDENZE_WORK_PROJECT_ENTITY_20261111.md, raccolto l'11 novembre 2026: checkpoint Project T1–T3 PASS ed Entity E1–E3 PASS trasferiti dalla conversazione Work. Sono collaudi LIVE riportati da Work, non nuove verifiche LIVE indipendenti di N19/DOC-01. Work riferisce la Draft salvata (Save disabilitato dopo il salvataggio), senza Publish. Non è disponibile un export completo post-N19. L'hash della preimage Entity applicativa non è riportato nel dossier; l'immagine Project T3 citata non è allegata e non è dichiarata acquisita.

R2 Dirty projects_list resta escluso e irrisolto; G35 Status Semantics Alignment resta aperto e distinto da R1. Nessuna modifica N19 a parser, matching, database, lifecycle, salvataggio eventi, create_anagrafica, N17/UX-06; limiti di concorrenza, feedback e linting invariati. Core 35%, M04 PARZIALE.

## Creazione canonica Project / Entity — contratto tecnico N18 (PASS funzionale)

App Classic Logos `18ea4684-29de-11f1-b868-0b05f2d402b2`, Draft; fonte madre del contratto di creazione per i quattro percorsi.

### Contratto dettagliato di `create_anagrafica`

La query manuale `page1.create_anagrafica` riceve `anagKind`, `anagName`, `anagType` in `additionalScope`. Il Nome deve essere una stringa: trim e collasso degli spazi producono il valore da inserire; maiuscole e diacritici del nome salvato sono conservati. `anagKind` ammette solo `project`/`entity`; `anagType` deve essere una stringa presente nel rispettivo catalogo, senza conversioni automatiche di maiuscole. Un Nome non vuoto la cui chiave normalizzata è vuota è comunque invalido. Il controllo delle omonimie usa invece minuscole, NFD, rimozione dei combining mark U+0300–U+036F, collasso spazi e trim. Non confondere questa chiave con il Nome persistito.

L'oggetto restituito ha sempre `ok`, `code`, `record`, `message`, `refresh`:

| `code` | Condizione / fase | `ok` | `record` | `refresh` | Effetto |
|---|---|---|---|---|---|
| `INVALID_KIND` | Kind diverso da Project/Entity | false | null | `not_run` | Nessuna POST |
| `INVALID_INPUT` | Nome o Tipologia invalidi, inclusa chiave Nome vuota | false | null | `not_run` | Nessuna POST |
| `BUSY` | Snapshot o INSERT pertinenti già in esecuzione | false | null | `not_run` | Nessuna nuova POST |
| `PREFLIGHT_FAILED` | GET fallita o snapshot non qualificato | false | null | `not_run` | Nessuna POST |
| `DUPLICATE` | Nome normalizzato già presente nello snapshot | false | null | `not_run` | Nessuna POST |
| `INSERT_UNCERTAIN` | Eccezione nella POST o rappresentazione non conforme | false | null | `not_run` | La POST può avere scritto; verificare prima di ripetere |
| `CREATED` | Rappresentazione verificata e record presente nel refresh | true | riga verificata | `ok` | Creazione confermata |
| `CREATED_REFRESH_FAILED` | Rappresentazione verificata, refresh fallito/non coerente | true | riga verificata | `failed` | Creazione confermata; elenco da ricaricare |

`message` è il testo diagnostico da presentare o richiamare nel feedback. `refresh: not_run` nei risultati negativi significa che il refresh post-creazione non è stato avviato, non che la GET di preflight non sia stata eseguita. Non usare `ok=false` come prova di assenza di scrittura per `INSERT_UNCERTAIN`. Non sono previsti retry automatici. Il guard interno BUSY riguarda snapshot/INSERT; i quattro Disabled controllano inoltre `create_anagrafica.isFetching`.

### Preflight e query fisiche riutilizzate

| Dipendenza | Contratto configurato / origine |
|---|---|
| `save_snapshot_project_anag` | `RESTQuery`, GET `/projects?select=id,name,type,status&order=id&limit=1000`, `Prefer: count=exact`, transformer abilitato `return { data, metadata };` |
| `save_snapshot_entity_anag` | `RESTQuery`, GET `/entities?select=id,name,type,status&order=id&limit=1000`, stesso header e transformer |
| `insert_project` | `RESTQuery`, POST `projects`, risorsa esistente `supabase_api_secure_test`; body Raw condiviso qui sotto |
| `insert_entity` | `RESTQuery`, POST `entities`, stessa risorsa e body |
| `projects_list` / `entities_list` | Refresh post-POST, array dati ordinari; non sostituiscono gli snapshot qualificati del preflight |

Le due snapshot sono dipendenze N16 **riutilizzate in sola lettura**, non nuovi oggetti né query modificate da N18. La baseline (36) attesta runWhenPageLoads=false, runWhenModelUpdates=false, paginationEnabled=false ed enableCaching=false. Gli snapshot hanno entrambe le notifiche native disattivate. Per le INSERT la baseline attesta transformer `return data` **disabilitato** (`enableTransformer=false`), non una trasformazione dati attiva; N18 cambia body e `showSuccessToaster` a false, conserva `showFailureToaster=true`, metodo, endpoint e `Prefer: return=representation`. Il testo di un transformer presente non prova che sia abilitato. Queste configurazioni derivano da baseline e checkpoint statico; non sono una nuova esecuzione delle query.

**Gate salvataggi prima dei collaudi (6 novembre):** il checkpoint COLLAUDO_T1_BLOCCATO_SCOPE documenta in `insert_entity` una copia pendente con `enableTransformer=true`, poi la disattivazione del transformer mediante il solo Save e la riapertura con `enableTransformer=false`, body Raw N18, Prefer e notifiche preservati. Il ripristino riporta la configurazione alla preimage: non attribuire a N18 una trasformazione attiva dei risultati né confondere questo caso risolto con R2, che riguarda la copia locale Dirty di `projects_list` lasciata pendente. Nella nuova scheda salvata `projects_list` manteneva il transformer disabilitato; nessun Save o scarto della vecchia copia. Prima dello spostamento di scope, un tentativo T1 fallì a monte di snapshot/INSERT perché la query globale non poteva accedere a `save_snapshot_project_anag` di page1: zero righe create, eventi 268→268. Il T1 successivo alla correzione produsse invece la riga persistita e il FAIL di selezione poi superato da T1B. Questi tentativi non aumentano il numero delle cinque INSERT effettive.

**Qualifica dello spostamento di scope:** `Convert to page code` conserva una sola `create_anagrafica`; checkpoint SCOPE_APPLICATO_T1_SELEZIONE: 122 voci del pannello Stato confrontate identiche, sorgente e interfaccia invariati, modalità manuale, page load disattivo, timeout 10000 ms. Le snapshot e le INSERT sono page1, le liste ordinarie sono Global; la ricerca della chiamata condivisa restituisceva i quattro pulsanti previsti.


```js
{{ JSON.stringify({ name: createName, type: createType, status: "ACTIVE" }) }}
```

`createName` e `createType` sono forniti dalla query condivisa mediante `additionalScope`; le query fisiche non leggono più i campi Nome inline. Prima, Project leggeva `input_new_project_name.value?.trim()` e impostava già ACTIVE senza type; Entity leggeva solo `input_new_entity_name.value?.trim()`, senza type né status espliciti. Il nuovo contratto uniforma entrambi e mantiene due soli punti fisici POST.

La funzione `header()` confronta i **nomi** degli header senza distinzione di maiuscole, usa il primo valore se l'header è un array e lo converte in stringa. I valori attesi restano confronti esatti: `count=exact` fra i token separati da virgola e project-ref `utvwefciuxtwoqvvcwel`. Lo snapshot deve avere `data` array, assenza di `error`, HTTP numerico 200/206, massimo 1000 righe e `Content-Range` esattamente `0-(n-1)/n`; per zero righe serve `*/0`. Il limite non è una promessa di completezza: se la tabella supera 1000 righe il range non coincide e la creazione viene bloccata; la procedura non pagina automaticamente.

Ogni riga snapshot deve avere UUID sintatticamente valido e Nome stringa oppure null; UUID duplicati sono esclusi anche se differiscono soltanto per maiuscole. `null` è ammesso nei nomi preesistenti, non nel Nome di una nuova anagrafica. Lo snapshot non filtra ACTIVE/INACTIVE/NULL: l'omonimia riguarda tutte le righe restituite. Non attribuire a N18 i filtri funzionali futuri N17. I controlli qualificano la risposta della singola chiamata, non `query.data` persistente. Una riga omonima normalizzata blocca la POST. Il confronto applicativo non rende atomica la sequenza GET→POST tra utenti concorrenti.

La POST deve restituire un array di lunghezza uno con UUID valido, Nome **esattamente** uguale al Nome preparato, Tipologia uguale alla scelta e status ACTIVE. Il refresh cerca la stessa combinazione id/name/type/status nell'array restituito dalla lista; un'eccezione o un array privo del record produce `CREATED_REFRESH_FAILED`. Non basta un ID da una risposta precedente; non si usa fallback su `.data` di una vecchia INSERT.

### Handler di creazione: contratto comune e differenze

Tutti e quattro gli script chiamano soltanto `create_anagrafica.trigger({ additionalScope: ... })`, catturano un'eccezione come `creation=null`, quindi richiedono `creation?.ok === true` e `creation.record?.id`. Altrimenti mostrano «Creazione non confermata» e fanno return **prima del cleanup**: warning per DUPLICATE/INVALID_INPUT, error per gli altri codici, con `creation.message` o avviso di esito incerto. La query condivisa possiede validazioni, preflight, POST e refresh; gli handler possiedono la UX contestuale. Nessuno chiama insert_event o update_event.

| Chiamante | `additionalScope` | Sequenza dopo creazione verificata |
|---|---|---|
| `btn_create_project_inline` | kind=`project`; name=`input_new_project_name.value`; type=`select_new_project_type_inline.value` | Calcola refreshed; chiude form, imposta dismissal=true, azzera Nome e Tipologia; **solo se refreshed**, await project_state.trigger e poi await select_project.setValue(record.id); sempre await create_suggestion_state.trigger; toast success/warning |
| `btn_create_entity_inline` | kind=`entity`; name=`input_new_entity_name.value`; type=`select_new_entity_type_inline.value` | **Solo se refreshed**, await select_entity.setValue(record.id); chiude form, dismissal=true, azzera Nome e Tipologia; sempre await create_suggestion_state.trigger; toast success/warning. Non rilancia entity_state, per preservare una selezione manuale che può non essere nel testo |
| `btn_command_create_project` | kind=`project`; name=`projectName`; type=`select_command_project_type.value` | Valida prima Nome risolto e canExecute; cleanup di entrambi i micro-editor, quattro Tipologie, input_home/input_raw e Select decisionali; prepara nextFeedbackState, await ui_state.setValue, micro-tick 0, routing feedback; ritorno Home dopo 1800 ms |
| `btn_command_create_entity` | kind=`entity`; name=`entityName`; type=`select_command_entity_type.value` | Stesse guardie e cleanup; await ui_state.setValue con feedback Entity, micro-tick 0, routing feedback e ritorno Home dopo 1800 ms |

Nei due Command Intent il Nome è `String(candidateName || typedName || "").trim().replace(/\s+/g, " ")`: il candidato precede il testo digitato. I return per Nome mancante o `canExecute !== true` precedono la chiamata condivisa e mostrano warning contestuale. I Disabled aggiungono query in corso e Tipologia mancante, conservando la condizione needsCompletion/Nome; gli Hidden conservano il confronto normalizzato fra rawInput dello state e input corrente, commandType pertinente e canExecute=true. Non trasformare questi Hidden in una nuova guardia del motore condiviso.

I due inline conservano nel Disabled il precedente controllo locale su Nome e omonimie delle liste ordinarie, anteponendo query in corso e Tipologia mancante. È una guardia UI, distinta dal preflight autorevole a snapshot completo. Gli Hidden dei form e dei controlli preesistenti sono conservati; la sequenza Project è stata corretta dopo T1, mentre Entity conserva la propria selezione manuale senza trigger di entity_state.

**Limite della diagnosi T1:** il checkpoint DIAGNOSI_SELEZIONE_T1 verifica l’interferenza fra il ricalcolo successivo di project_state e il Default value reattivo di select_project, oltre al valore finale errato. La Timeline non campionava il valore immediatamente dopo setValue: non è attestato il singolo istante della sovrascrittura, né quando la nuova opzione fu recepita. La presenza del record nel refresh non prova questi istanti. create_suggestion_state legge la Select e project_state, ma non scrive la Select. Il riordino applicato è verificato staticamente; T1B attesta poi il criterio funzionale a elaborazione conclusa, senza trasformare la precedente diagnosi in una traccia temporale più precisa.


### Rami indipendenti di refresh, chiusura e feedback

| Esito condiviso | Selezione inline | Form / campi inline | Command Intent |
|---|---|---|---|
| `ok=false` o record.id assente | Nessuna nuova assegnazione | Lo script termina prima di chiusura/reset | Nessun cleanup o routing di successo |
| `CREATED`, refresh=ok | Nuovo UUID; Project dopo project_state, Entity direttamente | Form chiuso, dismissal=true, Nome e Tipologia azzerati | Cleanup e feedback strutturale, poi Home |
| `CREATED_REFRESH_FAILED`, refresh=failed | Nessuna nuova assegnazione; non viene forzato il vecchio valore né annullata la creazione | **Form ugualmente chiuso**, dismissal=true, Nome e Tipologia ugualmente azzerati; suggerimenti ricalcolati | **Stesso cleanup e routing**; feedback_summary.text usa creation.message anziché il testo ordinario |

Inline: refresh riuscito produce titolo «Progetto creato»/«Entità creata», descrizione record.name e notificationType=success; refresh fallito produce «Anagrafica creata, elenco da ricaricare», creation.message e warning. Nei Command Intent feedback_mode resta project_created/entity_created anche se il refresh è fallito: il titolo strutturale resta di creazione, mentre cambia il testo di riepilogo. Non documentare un toast warning Command Intent che il codice non emette.

Project Command Intent valorizza feedback_project=projectName e feedback_summary.project; Entity usa feedback_project=null, feedback_summary.project="—" ed entity=entityName. parsed amount/unit/event_date sono null, status=idle. Dopo l'applicazione dello state, entrambi attendono un micro-tick prima di rendere visibile container_feedback, nascondendo input/home/events_list. Il timer di 1800 ms ripristina view=home e azzera feedback_mode/text/project/summary, mostra Home, nasconde gli altri contenitori e richiama focus_input_home.trigger?.(). Queste sono sequenze statiche lette; non attestano una nuova osservazione del feedback transitorio T2/T3.

### Controlli Nome, Tipologia e Annulla

I quattro campi Nome sono Text Input preesistenti: `input_new_project_name`, `input_new_entity_name`, `input_command_project_name`, `input_command_entity_name`; non sono quattro nuovi oggetti N18. I nuovi controlli sono quattro **Select** distinti, inizialmente vuoti, senza custom value. Inline: `select_new_project_type_inline` e `select_new_entity_type_inline`, in container_association_suggestions subito dopo i rispettivi Nomi. Command: `select_command_project_type` e `select_command_entity_type`, in container_command_intent dopo i rispettivi Nomi e visibili nel percorso Crea pertinente. Cataloghi Project: Area/workspace, Luogo/location, Lavoro/job, Interno/internal, Generico/generic; Entity: Persona/person, Azienda/organization, Animale/animal, Generica/generic. L'obbligatorietà funzionale è garantita da Disabled e validazione della query: non inferire da questo una proprietà Retool `required=true` non acquisita.

| Annulla | Ordine effettivo letto nello script finale |
|---|---|
| `btn_cancel_project_inline` | project_create_inline_open=false; project_create_suggestion_dismissed=true; await Nome Project=""; await select_new_project_type_inline.clearValue() |
| `btn_cancel_entity_create` | entity_create_inline_open=false; entity_create_suggestion_dismissed=true; await Nome Entity=""; await select_new_entity_type_inline.clearValue() |
| `btn_cancel_project_create` | Chiude entrambi i form; entrambi i dismissal=true; await entrambi i Nomi=""; await Tipologia Project inline, poi Entity inline |
| `btn_cancel_input_home` | Cancella parseTimer se presente e trigger_parse_debounced.cancel?.(); chiude form e dismissal=false, azzera Nomi inline; await quattro Tipologie nell'ordine Project inline, Entity inline, Project command, Entity command; await input_home/input_raw=""; clear select_project/select_entity/select1; ui_state view=home, parsed null, status idle, feedback_text/project null; routing Home |

I quattro Annulla non chiamano INSERT. I reset Nome/stato precedenti restano preservati; N18 aggiunge il reset delle Tipologie. Il reset Home non è un nuovo percorso di salvataggio né una correzione del parser.

### Provenienza della revisione tecnica N18/DOC-01

Baseline locale `Logos (36).json`: 454054 byte, SHA-256 `96ce6bd2741ecc13f6855487f572068b451322a12e6483f6a3b747df948195da`, pre-Apply, 145 plugin. Il file locale `(35)` è stato confrontato byte per byte ed è identico, ma conserva la propria provenienza N16 e data di acquisizione distinta. P0 attesta gli otto handler precedenti, non quelli finali. Delta iniziale e nuovi Select: checkpoint Apply statico 5 novembre; prove funzionali e rettifiche: tre checkpoint conclusivi 6 novembre. Il 9 novembre N18/DOC-01 ha letto in sola lettura gli otto script finali e il sorgente di create_anagrafica da una nuova scheda dell'editor Draft. Nessun Run/Test/Save/Publish o intervento sulla scheda Dirty di projects_list. Il sorgente finale condiviso coincide con il digest attestato `9af65a418532c67ac92cb55fb3a19cc6c4087f989967d1866d3f7a6496db1f05`; le due correzioni rispetto al digest iniziale `0d80f10534f6cac0d7b5ffe4796a4b69d4dbc1113b02b4e49d665bdf1ec02222` restano esclusivamente formali, con AST identico attestato nel checkpoint originario.

La lettura mirata non è un export completo della Draft né un nuovo collaudo di persistenza. Le proprietà delle INSERT e snapshot non rilette in questa revisione restano DOCUMENTATE da baseline/checkpoint, non ricertificate LIVE. Le classi serializzate dei nuovi Select non sono state esportate: la classe UI attestata è Select. Non attribuire numeri globali correnti della Draft sommando automaticamente i delta alla baseline.


### Sorgente integrale condiviso finale (sola lettura)

```js
const kind = typeof anagKind === "undefined" ? null : anagKind;
const name = typeof anagName === "string" ? anagName.trim().replace(/\s+/g, " ") : "";
const type = typeof anagType === "string" ? anagType : null;

const result = (code, message) => ({
  ok: false, code, record: null, message, refresh: "not_run"
});
const catalogs = {
  project: ["workspace", "location", "job", "internal", "generic"],
  entity: ["person", "organization", "animal", "generic"]
};
if (kind !== "project" && kind !== "entity") {
  return result("INVALID_KIND", "Tipo di anagrafica non valido.");
}
if (!name || !catalogs[kind].includes(type)) {
  return result("INVALID_INPUT", "Inserisci il Nome e scegli una Tipologia valida.");
}

const normalize = value => String(value ?? "").toLowerCase().normalize("NFD")
  .replace(/[\u0300-\u036f]/g, "").replace(/\s+/g, " ").trim();
const uuid = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
const nameKey = normalize(name);
if (!nameKey) return result("INVALID_INPUT", "Inserisci un Nome valido.");

const snapshotQuery = kind === "project" ? save_snapshot_project_anag : save_snapshot_entity_anag;
const insertQuery = kind === "project" ? insert_project : insert_entity;
const listQuery = kind === "project" ? projects_list : entities_list;
const header = (response, key) => {
  const entry = Object.entries(response?.metadata?.headers ?? {})
    .find(([name]) => name.toLowerCase() === key);
  const value = entry?.[1];
  return Array.isArray(value) ? String(value[0] ?? "") : String(value ?? "");
};

if (snapshotQuery.isFetching || insertQuery.isFetching) {
  return result("BUSY", "Attendi la conclusione della richiesta in corso.");
}

const preflightFailure = () => result(
  "PREFLIGHT_FAILED",
  "Impossibile verificare l'elenco completo. Nessuna creazione avviata."
);
let snapshot;
try {
  snapshot = await snapshotQuery.trigger();
} catch {
  return preflightFailure();
}

const rows = snapshot?.data;
const range = header(snapshot, "content-range");
const expectedRange = Array.isArray(rows) ?
  (rows.length ? "0-" + (rows.length - 1) + "/" + rows.length : "*/0") : null;
const exactCount = header(snapshot, "preference-applied").split(",")
  .some(value => value.trim() === "count=exact");
const validRow = row => row && typeof row.id === "string" && uuid.test(row.id) &&
  (typeof row.name === "string" || row.name === null);

if (snapshot?.error || !Array.isArray(rows) || rows.length > 1000 ||
    ![200, 206].includes(Number(snapshot?.metadata?.status)) ||
    header(snapshot, "sb-project-ref") !== "utvwefciuxtwoqvvcwel" ||
    !exactCount || range !== expectedRange || !rows.every(validRow) ||
    new Set(rows.map(row => row.id.toLowerCase())).size !== rows.length) {
  return preflightFailure();
}
if (rows.some(row => normalize(row.name) === nameKey)) {
  return result("DUPLICATE", "Esiste già un'anagrafica con questo Nome.");
}

const uncertain = () => result(
  "INSERT_UNCERTAIN",
  "Esito incerto. Verifica l'anagrafica prima di ripetere la creazione."
);
let response;
try {
  response = await insertQuery.trigger({
    additionalScope: { createName: name, createType: type }
  });
} catch {
  return uncertain();
}
const record = Array.isArray(response) && response.length === 1 ? response[0] : null;
if (!validRow(record) || record.name !== name || record.type !== type ||
    record.status !== "ACTIVE") {
  return uncertain();
}

let refreshed = false;
try {
  const list = await listQuery.trigger();
  refreshed = Array.isArray(list) && list.some(row =>
    row?.id === record.id && row.name === name && row.type === type &&
    row.status === "ACTIVE"
  );
} catch {
  refreshed = false;
}

return {
  ok: true,
  code: refreshed ? "CREATED" : "CREATED_REFRESH_FAILED",
  record,
  message: refreshed ? "Creazione verificata." : "Creazione verificata. Ricarica l'elenco.",
  refresh: refreshed ? "ok" : "failed"
};
```

### Prove e limiti N18

T1–T4 e T1B: **cinque INSERT autorizzate e verificate** con SELECT indipendenti su `logos_template` nelle date di collaudo. T1 originale: persistenza PASS ma selezione automatica FAIL; T1B successivo: persistenza e selezione PASS (`40a4ffd2-8acc-4d9c-a97e-af060f6f4a20`, `workspace`, `ACTIVE`). T2 Entity inline: creazione e selezione PASS; T3/T4 Command Intent: creazione e ritorno Home PASS. T2 toast e T3 feedback transitori non catturati direttamente; T4 feedback osservato. Eventi `public.events` **268 prima e dopo**, nessun salvataggio evento automatico. Contatore linting da 13 a 11 dopo sola formattazione di `create_anagrafica`, AST invariato. La fonte runtime finale è il checkpoint del 6 novembre, **non un nuovo export completo post-N18**.

**R1** — dopo T1B l'avviso «Villa selezionato · testo letto: Villa Sierri», derivato da `preview_analysis_state`, è rimasto incoerente con Select e Sintesi corrette. **R2** — una vecchia scheda Chrome conserva copia `SaveIndicator::Dirty` di `projects_list`; la versione salvata verificata mantiene `enableTransformer: false`; nessun Save, Save & Run o scarto effettuato. Questi residui non invalidano le prove di persistenza/selezione e non autorizzano modifiche. Nessuna nuova implementazione N17 di filtri/stati INACTIVE/NULL/UX-06, nessuna modifica all'Editor N16, schema, parser, eventi, lifecycle o Publish.

**Provenienza:** checkpoint N18 del 05–06/11/2026; N16/A4 pubblicato al commit `dab06fa7df871b482bad691e530c62f5fd8b0260`; N17 approvazione decisionale distinta. Questo documento riporta il **contratto tecnico documentato dai checkpoint**, con lettura mirata aggiuntiva dei sorgenti in N18/DOC-01; nessun nuovo collaudo o lettura Supabase.

## Snapshot precedente N16 — contratto dell'Editor Base (2 novembre 2026)

La Retool Classic `Logos` conserva un'unica vista **Anagrafiche** con schede
Project/Entity, ricerca e selezione per UUID, dettagli e Editor di modifica
di **Nome** e **Tipologia**. Lo **Stato** compare in consultazione ma
non è editabile nella tranche Base: `Entity.status=NULL` storico non
viene convertito automaticamente in `ACTIVE`.

- I salvataggi sono gestiti dagli handler di `btn_save_project_anag` e
  `btn_save_entity_anag`, riutilizzando rispettivamente
  `update_project_anag` / `update_entity_anag` e
  `save_snapshot_project_anag` / `save_snapshot_entity_anag`.
- I controlli UX omonimie usano `projects_duplicate_check_anag` e
  `entities_duplicate_check_anag`; il messaggio informativo Project non
  equivale a un override del blocco Save.
- Il Save preserva l'UUID, evita no-op e Nomi vuoti/solo spazi, richiede
  snapshot GET completo (`count=exact`), controlla i valori originali
  `name/type/status`, ignora l'UUID corrente nella verifica dei nomi
  normalizzati, ricontrolla la selezione, esegue PATCH PostgREST condizionale
  UUID + preimage e verifica l'unica riga con una nuova GET post-save.
- Notifica positiva e chiusura automatica dell'Editor avvengono soltanto
  dopo verifica e refresh; la selezione della tabella è conservata.
  Errori o verifica incerta non equivalgono a rollback né a Save confermato.
- Le label italiane `Generico`/`Generica` sono mappate al valore DB
  `generic`; lo Stato non è nella PATCH. La Select ordinaria non accetta
  `type` custom; la difesa dell'handler isolato contro iniezioni artificiali
  è un limite residuo, non un PASS di sicurezza aggiuntivo.

**Limite strutturale accettato:** la normalizzazione per omonimie su GET
pre-save non offre garanzia **atomica** tra due PATCH su UUID differenti.
La UNIQUE esatta di `projects.name` non copre equivalenze normalizzate,
e `entities.name` non ha una UNIQUE: non dichiarare protezione concorrente
verificata o blocco DB generalizzato. Nessun lock, nuovo vincolo o query
aggiuntiva è stata introdotta in A2; correzione A2-C non autorizzata.

**Evidenze:** R03 — Save Nome Project/Entity PASS LIVE storico, correzione
filtri e rimozione delle sole query diagnostiche `test_snapshot_r03` e
`diag_entity_filter_r03` (export finale `Logos (35).json`: 145 oggetti/plugin);
A1 — persistenza `type NULL → generic` PASS LIVE, UUID/Nome/Stato invariati;
A2 — protezioni PASS circoscritto a prove storiche, statiche e simulate;
A3 — consultazione, navigazione ed Editor desktop/iPhone Safari 8/8 PASS
**dichiarati dall'utente**, senza scritture. I MOCK non sono prove LIVE.

**Confine della fotografia N16 (precedente a N18):** nessuna estensione alla gestione avanzata degli stati,
trattamento degli inattivi UX-06; a quella data il default `ACTIVE` per nuove Entity era ancora da uniformare,
Command Intent «Altre opzioni», creazione diretta da Anagrafiche, parent,
metadata, alias, merge, guided event mode o verticalizzazioni; invariati
in questo consolidamento schema, parser, Match Engine, payload e flussi
eventi. Fonti documentali N16, non nuova acquisizione live completa della Draft.

### Inventario N16 e confine delle evidenze

Fonte statica acquisita integralmente in A4: `Logos (35).json`,
454.054 byte, SHA-256
`96ce6bd2741ecc13f6855487f572068b451322a12e6483f6a3b747df948195da`.
145 oggetti/plugin complessivi: 106 widget, 24 datasource, 8 state,
3 function, 2 frame, 1 screen, 1 setting; 15 datasource RESTQuery.
Non chiamare i 145 oggetti tutti «componenti UI». Nessun confronto live
byte-esatto con la Draft corrente è attestato.

I checkpoint Q1/Q2A/Q2B qualificano la storia delle introduzioni; l'export
attesta la configurazione finale statica. Q1/Q2A sono riportati dal checkpoint
cumulativo ricostruito, che dichiara i propri limiti di provenienza.
Non si inferisce la storia di una modifica dal solo timestamp dell'export.

| Oggetti introdotti nel percorso N16 | Funzione e wiring finale attestato dall'export |
| --- | --- |
| `container_anagrafiche`, `Anagrafiche`, `projects_container_title`, `entity_container_title` | Vista dentro wrapper, titolo e intestazioni; Hidden del container segue `ui_state.value.view !== "anagrafiche"` |
| `btn_nav_anagrafiche` | Nel dock: azzera gli state Editor, nasconde Home/Events/Input/Feedback, imposta view anagrafiche, aggiorna entrambe le liste e solo dopo cancella entrambe le selezioni |
| `table_projects_anag`, `table_entities_anag` | Liste derivate da projects_list/entities_list, campi id/name/type/status; scelta singola, nessuna riga predefinita, nessuna persistenza selezione; identità UUID |
| `input_search_projects_anag`, `input_search_entities_anag` | Alimentano searchTerm della tabella corrispondente; Change cancella la selezione |
| `text_project_detail_anag`, `text_entity_detail_anag` | Reperiscono il record originale per UUID, distinguono NULL/vuoto/non disponibile, applicano escaping HTML e label italiane |
| `state_edit_project_anag`, `state_edit_entity_anag` | State null iniziale; alla modifica conservano id/name/type/status originali, distinti dal record renderizzato in tabella |
| `btn_edit_project_anag`, `btn_edit_entity_anag` | Verificano selezione e presenza del record, chiudono l'altro Editor, acquisiscono preimage, compilano i campi e attivano una GET omonimie dedicata |
| `container_edit_project_anag`, `container_edit_entity_anag` | Visibili solo con id nello state uguale alla selezione della tabella |
| `input_edit_project_name_anag`, `input_edit_entity_name_anag` | Nome editabile; customValidation segnala una modifica vuota/soli spazi, preservando il caso storico invariato |
| `select_edit_project_type_anag`, `select_edit_entity_type_anag` | Valori tecnici e label italiane, allowCustomValue=false; sentinelle __NULL__/__EMPTY__ e valori legacy esistenti |
| `text_edit_project_status_anag`, `text_edit_entity_status_anag` | Snapshot N16: visualizzazione Stato e avviso omonimie. Da N20 la modifica è affidata ai due Select dedicati |
| `btn_cancel_project_anag`, `btn_cancel_entity_anag` | Azzerano soltanto il rispettivo state Editor, senza PATCH |
| `btn_save_project_anag`, `btn_save_entity_anag` | Disabled e handler Click distinti; dal primo modulo senza persistenza al Save R03 e alla chiusura post-save verificata |

Componenti introdotti e poi modificati nel medesimo N16: tabelle
(changeFilter → clearSelection, changeRowSelection → state Editor null),
pulsante Anagrafiche (reset dopo refresh), campi/select, testi Stato/omonimie,
pulsanti Modifica e Salva. Le quattro invalidazioni ricerca/filtro di Q2B-2A
sono diverse dai successivi reset Editor al cambio riga.

Preesistenti riutilizzati/modificati: `projects_list` e `entities_list`
sono letture già presenti, adeguate in Q1 a id/name/type/status;
`container_app_nav` rimane il dock, con Hidden comprendente anagrafiche.
`ui_state` è riutilizzato per view, non sostituito da un nuovo stato globale.
Il solo export finale non prova un delta integrale degli altri handler
Home/Eventi: non attribuire loro modifiche N16 non documentate.
I due insert anagrafici preesistenti non sono le PATCH dell'Editor.

### Query anagrafiche N16/N20 — configurazione storica precedente a T1

Tutte le otto query della tabella seguente usano nell'export la risorsa
`supabase_api_secure_test` (UUID `8630d849-f250-4840-a005-47810223f6ea`).
Le sei query *_anag sono nuove nel percorso N16; non sono nuove in A4.

| Query | Classe | Contratto statico |
| --- | --- | --- |
| `projects_list`, `entities_list` | Preesistenti, riutilizzate e adeguate in Q1 | GET /projects?select=id,name,type,status&order=name e GET /entities?select=id,name,type,status&order=name; array dati, non snapshot qualificato di salvataggio |
| `projects_duplicate_check_anag`, `entities_duplicate_check_anag` | Nuove, Q2B-3B | GET rispettiva tabella con select=id,name,type,status&order=id&limit=1000; Prefer count=exact; transformer disabilitato, dati per avvisi UI |
| `save_snapshot_project_anag`, `save_snapshot_entity_anag` | Nuove, percorso Save | Stessa GET limit=1000, Prefer count=exact; transformer attivo return { data, metadata }; nuove letture pre-PATCH e post-PATCH |
| `update_project_anag`, `update_entity_anag` | Nuove, percorso Save | PATCH su patchPath via additionalScope, body JSON.stringify(patchBody); Content-Type application/json, Prefer return=representation; transformer return { data, metadata } |

Le sei nuove query non partono al caricamento pagina né automaticamente
al cambio modello; sono attivate dagli handler. Gli snapshot funzionali
non sono diagnostica eliminabile. `test_snapshot_r03` e
`diag_entity_filter_r03` sono assenti dalla baseline finale: eliminazione
storica attestata da R03, non un cleanup eseguito in A4.

### Delta N20 nei due Editor anagrafici (Draft, 12 novembre 2026)

| Oggetto | Proprietà | Comportamento N20 |
| --- | --- | --- |
| `select_edit_project_status_anag` | Nuovo Select nel container Project | Default `__KEEP_STATUS__`, label «Modifica stato» |
| `select_edit_entity_status_anag` | Nuovo Select nel container Entity | Stesso contratto, indipendente dal Project |
| `btn_edit_project_anag`, `btn_edit_entity_anag` | Click, due proprietà | Reset del rispettivo Select a `__KEEP_STATUS__` prima di valorizzare la preimage |
| `btn_save_project_anag`, `btn_save_entity_anag` | Click, due proprietà | Validano la scelta, calcolano il delta status, la ricontrollano dopo la GET e verificano l'esito atteso |
| `btn_save_project_anag`, `btn_save_entity_anag` | Disabled, due proprietà | Includono il cambio volontario di Stato nella decisione no-op e bloccano valori non ammessi |

Le opzioni sono «Mantieni stato attuale» (`__KEEP_STATUS__`), «Attivo» (`ACTIVE`) e «Inattivo» (`INACTIVE`). La sentinella è solo UI. Il default vale anche su record con status NULL. Il Select permette ACTIVE ↔ INACTIVE e la classificazione esplicita NULL → ACTIVE/INACTIVE. Il Select non offre il ritorno a NULL. I due testi storici mostrano lo Stato originale e gli avvisi, Annulla chiude senza PATCH e la riapertura azzera la scelta.

N20 aveva riusato le query PATCH e snapshot N16 senza modifiche. N18
resta il percorso INSERT con ACTIVE esplicito. I collaudi N20, dietro
questo confine storico, sono conservati in LOGOS_RETOOL_RUNTIME_REAL.md.

### Editor anagrafico corrente — gerarchie M05/T1

Nella Draft `Logos`, `page1`, i due elenchi espongono il riepilogo gerarchico sotto Nome. Una selezione carica il dettaglio per UUID. Il pulsante Gerarchia apre un pannello compatto con superiore, figli diretti e navigazione per ogni ramo, con risalita tramite Indietro. Apertura e cambio selezione inizializzano gli stati locali `state_hierarchy_project_anag` e `state_hierarchy_entity_anag`. La consultazione non salva dati. Il clic sulla colonna Nome di Entities seleziona il record e non invoca PATCH.

`projects_list` e `entities_list` restano Global, restituiscono anche la colonna parent e ordinano per nome. Il rispettivo Success attiva la GET gerarchica **Global** soltanto nella vista Anagrafiche. Le nuove GET manuali richiedono `Prefer: count=exact`, ordinamento UUID e limite 1000, restituiscono `{ data, metadata }` e hanno entrambe le notifiche disattivate. Gli snapshot Save restano query locali distinte, per la rilettura prima e dopo la scrittura. Le PATCH locali preesistenti ricevono `patchPath` e `patchBody` via `additionalScope` e restituiscono rappresentazione e metadata. Definizioni integrali in [Retool Runtime](LOGOS_RETOOL_RUNTIME_REAL.md#configurazione-effettiva-retool-m05t1).

I transformer locali `hierarchy_project_view_anag` e `hierarchy_entity_view_anag` qualificano in modalità fail-closed lo snapshot e il confronto con la lista. Controllano esito, metadati del progetto, completezza, forma dei record, UUID e consistenza della catena. Le opzioni per la scelta del superiore sono filtrate per evitare il record stesso e i discendenti. Un modello non verificabile disabilita i Select interessati.

In Modifica il pulsante R04.1 mostra il superiore attuale o il primo livello. Il nuovo Select, tra Gerarchia e Annulla, propone Mantieni (`__KEEP_PARENT__`), rimozione del superiore (`__NO_PARENT__`, persistita come `NULL`) o un UUID valido dello stesso tipo. Le scelte Stato e Superiore rimangono indipendenti, quindi cambiare soltanto parent conserva Nome, Tipologia e Stato. Lo Stato legacy NULL rimane tale se mantenuto. Annulla chiude senza PATCH.

### Salvataggio T1 — confronto, PATCH condizionale e verifica

1. Acquisisce UUID e preimage con `name`, `type`, `status` e colonna parent. Calcola il solo delta effettivo, con parent presente nel body solo quando modificato. Un no-op termina prima della PATCH.
2. Rilegge lo snapshot qualificato per UUID, nome, tipologia, stato e parent. Richiede completezza e coerenza del risultato. Conserva il controllo delle omonimie normalizzate per la rinomina. Per nuova assegnazione non nulla percorre gli antenati e respinge il proprio UUID, un ciclo o una catena non verificabile.
3. Ricontrolla selezione, preimage e input dopo la GET. Invia una sola PATCH filtrata su UUID e sui quattro valori originali, con `is.null` per i null e `eq.` con valore codificato per gli altri. La guardia SQL decide l’invariante concorrente del grafo.
4. Richiede HTTP 200, progetto atteso, `return=representation` e una sola riga dell’UUID con i valori attesi. Rilegge lo snapshot e aggiorna l’elenco. La chiusura dell’Editor segue l’esito verificato e il refresh coerente. Conflitto o esito non qualificabile generano feedback distinto, senza retry o rollback automatico.

Limite architetturale: il confronto UUID+preimage tutela il record corrente,
non serializza due rinomine di UUID diversi verso nomi normalizzati uguali.
Rischio concorrente accettato in A2, protezione atomica NON implementata.
Il limite 1000 non significa che le righe oltre soglia siano ignorate come
se il controllo fosse completo: la mancata qualifica impedisce il Save.

### Provenienza delle prove N16 e rinvii storici

Q1/Q2A/Q2B: costruzione progressiva UI e validazioni; R03: persistenza Nome,
filtri e UX post-save; A1: Tipologia persistita con SELECT indipendente;
A2: PASS circoscritto, prove storiche/statiche/simulate distinte;
A3: 8/8 conferme manuali utente desktop/iPhone Safari, nessuna scrittura.
La base R03 qui riusata è DOCUMENTATA STATICAMENTE dall'export N16 acquisito,
non VERIFICATO LIVE in A4. La matrice N16 → oggetto/proprietà → documento
→ evidenza è nel pacchetto A4; nessun nuovo test applicativo richiesto.

La decodifica di appState è stata riscontrata con il lettore ufficiale
Cognitect transit-js 0.8.874: i 37 oggetti del perimetro coincidono nelle
proprietà documentate con l'inventario acquisito. I timestamp interni non
sono usati per attribuire fasi o date d'introduzione.
Limite statico sugli avvisi: le stringhe value dei due Text Stato/omonimie
contengono regex con backslash doppi, differenti dagli escape singoli dei
Save. Non si attesta l'equivalenza funzionale delle due normalizzazioni
senza qualificare l'interpretazione della stringa nel valutatore Retool.
I PASS storici restano riferiti ai casi provati; nessuna correzione
applicativa, nuova prova o nuovo nodo è autorizzato da questo rilievo.

> **Lettura delle revisioni precedenti.** Fino a «Revisioni precedenti v25/v24» le configurazioni, i test e gli esempi di parser, Sintesi e salvataggio anteriori a M06 descrivono le rispettive revisioni. I riferimenti a “corrente” e “attivo” in quelle fotografie valgono alla data della prova. Per queste funzioni seguire il [contratto M06](#instradamento-m06) e i raccordi M06 indicati nel testo.

## Snapshot storico — confine Retool/Supabase dopo l'hardening (27 ottobre 2026)

L'applicazione di riferimento è l'originale Classic `Logos`, UUID
`18ea4684-29de-11f1-b868-0b05f2d402b2`, mantenuta in Draft.
Il checkpoint conclusivo 08 attesta nove binding REST migrati alla risorsa
`supabase_api_secure_test`. Tale attestazione non è un nuovo export completo
di query, header e handler e non autorizza modifiche a questi componenti.

La connessione server-side è privilegiata, coerente con service_role.
Il login Retool non costituisce automaticamente un'identità Supabase
individuale. La RLS dei ruoli ordinari non fornisce isolamento tra utilizzatori
di tale risorsa. La protezione dei terminali rimane affidata anche ai trigger.
Il modello approvato usa utenti fidati e conserva i rischi noti dei privilegi
Retool Free; non si attribuisce alla sola UI un confine di autorizzazione.

La vecchia risorsa `supabase_api` rimane una dipendenza di tre app legacy.
La loro possibile perdita di accesso dopo le revoche è stata accettata
esplicitamente. Non è attestato un collaudo completo di quelle tre app.
Draft non equivale a database isolato e non rende innocue le scritture.

Il collaudo finale dopo l'ultimo Apply events è soltanto READ-ONLY, riferito
dall'utente: Home, lista NEW, selettore progetti e selettore entità PASS.
Le prove di scrittura precedenti restano nel loro contesto temporale;
non sono un nuovo test di scrittura dopo l'ultimo hardening. Non è stata
pubblicata l'app. Gli script storici conservati nel documento non sono
un export nuovamente acquisito della Draft dopo la migrazione dei binding.

Per la fotografia as-is consultare `LOGOS_RETOOL_RUNTIME_REAL.md`; per
le garanzie database consultare Schema ed Event Lifecycle.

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
- struttura UI completa  
- flow input → parsing → normalization → duration normalization → type classification → match state → preview → insert/update documentato  
- query e componenti allineati al runtime reale  
- ui_state.parsed documentato come fonte amount/unit/event_date  
- select1.value documentato come fonte type  
- project_state / entity_state documentati come fonte minima matching  
- select_project / select_entity documentati come derivati da singleMatch  
- confirm guard aggiornata su ambiguità non risolta  
- create flow e edit flow aggiornati con match state live  
- refresh lista dopo save documentato  
- preview alignment documentato  
- duration normalization documentata  
- type classification base documentata  
- Match Engine Unification First Controlled Level documentato   
- UX / Cleanup Micro-Batch Post Match Engine documentato
- btn_cancel_edit documentato
- input_events_search documentato
- no-op edit guard documentato
- label creato/modificato lista eventi documentata
- fix UI state nuovo input da lista documentato
- Linting / State Helper Cleanup documentato
- edit_mode / editing_event ripuliti da additionalScope { value }
- helper state tecnici documentati
- create/edit/annulla/no-op edit rivalidati dopo cleanup helper
- Project / Entity Create Suggestion First Controlled Level documentato
- create_suggestion_state documentato
- insert_project / insert_entity documentati
- variabili inline project/entity documentate
- container suggestion inline documentato
- micro-editor project/entity documentati
- ignore globale documentato
- entity autofill controlled minimal documentato
- flow combinato project + entity validato
- UX Mobile Coherence Pass documentato
- container_app_nav / navigation dock documentata
- feedback_summary documentato in ui_state
- feedback mobile stabilizzato
- routing post-save contestuale documentato
- insert → feedback → Home documentato
- update → feedback → Lista eventi documentato
- no-op edit → Lista eventi senza feedback documentato
- cancel create/edit contestuale documentato
- handle_event_success disabilitato come gestore UI documentato
- success handler UI duplicati rimossi da insert_event/update_event
- Dati evento compatti con label inline documentati
- Icon add-ons Retool documentati sui pulsanti reali
- font-size 16px input/select mobile Safari documentato
- Command Intent — Create Project / Entity documentato
- command_intent_state documentato come query page-level Retool
- container_command_intent documentato
- input_command_project_name / input_command_entity_name documentati
- btn_command_create_project / btn_command_create_entity documentati
- btn_command_go_events documentato
- feedback_mode documentato in ui_state
- feedback project_created / entity_created documentato
- guida modifica evento da command documentata
- blocco duplicati project/entity esistenti da command documentato
- evento ordinario non regressivo dopo Command Intent documentato
- UI Readiness / Visibility Aggregator First Controlled Level documentato
- ui_visibility_mode documentato come Variable Retool
- ui_visibility_state documentato come Transformer read-only
- trigger_parse_debounced aggiornato con gestione ui_visibility_mode
- window.__logos_visibility_run_id documentato
- centralizzazione Hidden principali documentata
- container_input storicamente stabilizzato tramite ui_visibility_state e poi migrato a input_analysis_result per gli Hidden principali del flow input
- container_app_nav micro-fix documentato
- text_input_analysis_loading documentato
- text_edit_mode_notice documentato
- edit mode prevalente su Command Intent documentato
- feedback project/entity timing alignment documentato
- micro-flash feedback project/entity residuo documentato
- 5 linting Retool residui documentati
- residuo “modifica” generico non riconosciuto come guida edit documentato
- Preview Analysis State — First Controlled Layer
- preview_analysis_state come Transformer read-only per hint/status della Sintesi
- Input Analysis Result / Single Interpretation Layer Base — Read-only Diagnostic
- input_analysis_result come layer compositivo raw / selection / effective
- Input Analysis Result — Controlled UI Consumption Pass
- migrazione parziale degli Hidden principali da ui_visibility_state a input_analysis_result
- distinzione tra raw command e effective command
- distinzione tra raw match e project/entity effective usability
- edit mode prevalente su Command Intent a livello effective
- stabilizzazione edit mode + input vuoto
- Home idle container nascosti durante edit mode
- notice associazioni mancanti coerente con presenza reale dei suggerimenti operativi
- documentato che nella fase Controlled UI Consumption Pass ui_visibility_state era ancora operativo; stato successivamente superato da Visibility Migration Completion, che lo ha riclassificato come residuo tecnico deprecabile / rollback
- button_input_confirm non ancora migrato a input_analysis_result
- linting Retool attuali saliti a 19
- Input Analysis Result — Visibility Migration Completion documentato
- container_input.Hidden migrato a input_analysis_result
- text_input_analysis_loading.Hidden migrato a input_analysis_result
- btn_cancel_edit.Hidden migrato a input_analysis_result
- btn_cancel_input_home.Hidden migrato a input_analysis_result
- button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
- canShowConfirm documentato come flag visibility-only
- button_input_confirm.Disabled allineato localmente a project_state/entity_state isAmbiguous
- rimosso fallback grezzo matches.length > 1 dalla guard Disabled
- button_input_confirm payload preservato invariato
- rimossa dipendenza input_analysis_result → ui_visibility_state
- ui_visibility_state documentato come residuo tecnico deprecabile
- ui_visibility_mode confermato come latch leggero empty / event / command
- routing principale container_home / container_feedback / container_events_list confermato su ui_state.view
- Linting / Retool Query Safety Pass documentato
- linting Retool azzerati
- typing_state eliminato come query legacy unused
- handle_event_success eliminato come query legacy unused
- Performance unused query risolta
- documentata responsabilità canonica del documento nel modello post Pacchetto B
- chiarito che State, Roadmap e Gap Register richiamano l’architettura Retool senza duplicarne il dettaglio tecnico completo
- aggiunti richiami canonici ai documenti tecnici collegati
- riallineati residui documentali su ui_visibility_state come stato storico / residuo tecnico deprecabile
- INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION documentato come analisi Retool senza modifiche definitive di wiring
- G29 registrato come residuo UX minore accettabile / in osservazione
- confermato container_input.Hidden invariato su input_analysis_result.value?.mode?.effectiveIsInputFlow
- confermato che input_shell_visible non è parte dell’architettura Retool attiva
- BUTTON CONFIRM READINESS ALIGNMENT documentato
- button_input_confirm.Disabled aggiornato senza modificare Hidden, payload, insert_event, update_event o save flow
- confermata separazione tra canShowConfirm, canConfirm e Disabled
- PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE documentato
- G22 completato con micro-fix Retool locale
- create_suggestion_state aggiornato con requiresUserOverride
- preview_analysis_state aggiornato con warning mirato “Associazione progetto/entità da controllare”
- create_suggestion_hint aggiornato per mantenere solo la suggestion operativa senza duplicare la selezione corrente
- warning generici moreSpecificMatches rimossi dal caso G22
- separazione semantica tra Da verificare e Suggerimenti associazione documentata
- confermato button_input_confirm.Disabled invariato post G22
- confermati payload, insert_event, update_event e save flow invariati post G22
- INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY documentato
- command_intent_state aggiornato con edit_generic_help per modifica / correggi / cambia
- txt_command_intent_description aggiornato per mostrare guida generica
- button_input_confirm aggiornato con EDIT MODE COMMAND GUARD locale
- text_edit_mode_notice aggiornato con notice contestuale su command rilevato in edit mode
- input_analysis_result rollbackato alla base stabile dopo test su approccio più invasivo
- residuo UX edit mode command-like accettato e documentato

Q (Qualità): 9.5/10  
- architettura reale documentata  
- distinzione chiara tra parsing, normalization base, duration normalization, type classification, match state, preview, matching e save  
- preview visualmente allineata ai dati normalizzati  
- matching project/entity più coerente  
- select / hint / highlight / confirm guard allineati a project_state/entity_state  
- durate certe ore/minuti normalizzate in minuti  
- type persistito in events.type  
- controllo manuale utente preservato  
- debiti residui esplicitati  
- rumore tecnico Retool su edit_mode / editing_event eliminato
- helper edit mode più ricostruibili e meno ambigui
- non introduce modello ideale non implementato
- creazione project/entity guidata senza automatismi silenziosi
- select_project / select_entity confermati come decisione utente finale
- raw_input preservato anche dopo creazione inline
- evento non salvato automaticamente dopo creazione project/entity
- Core Event System rafforzato senza anticipare moduli verticali  
- UX mobile ora coerente tra Home, Input, Events list e Feedback
- feedback non bloccante e contestuale
- navigation dock predisposta senza anticipare Dashboard/KPI
- comportamento create/edit più coerente con contesto utente
- validazione reale iPhone 13 Safari integrata
- Command Intent introdotto senza creare logiche DB parallele
- command_intent_state separato da parser, matching e create_suggestion_state
- comandi puri esclusi dal save flow evento
- creazione project/entity da command solo previa conferma utente
- insert_project / insert_entity riusati come azioni operative controllate
- “modifica evento” gestito come guida non operativa, senza edit flow parallelo
- UX Command Intent rifinita in ottica mobile
- UI Readiness introdotta senza creare un Input Analysis Model completo
- ui_visibility_state separato da parser, matching, suggestion e command intent
- ui_visibility_mode usato come latch UI leggero empty/event/command
- flow event / command più stabile
- container vuoto durante digitazione risolto
- bottom bar flash risolto
- edit mode reso più comprensibile all’utente
- Hidden duplicate principali ridotti tramite aggregatore read-only
- cleanup obsolete guards rimandato consapevolmente a nodo futuro
- preview_analysis_state riduce la logica hint/status embedded nella Sintesi senza trasformarla in view pura
- input_analysis_result introduce una lettura compositiva raw / selection / effective senza creare motore monolitico
- moduli specializzati preservati: parser, matching, suggestion, command, select, save flow
- controlled partial UI consumption completata senza modificare DB, parser, matching o save flow
- distinzione tra missing association notice e suggestion operativa chiarita
- distinzione tra command raw e command effective chiarita
- edit mode prevalente su command intent formalizzato anche in input_analysis_result
- stato intermedio ui_visibility_state / input_analysis_result documentato senza dichiarare decommission prematura
- visibility migration degli Hidden principali completata senza creare motore monolitico
- input_analysis_result consolidato come fonte UI controllata per Hidden principali del flow input
- canShowConfirm distinto da canConfirm
- visibilità Conferma separata da Disabled/readiness funzionale
- button_input_confirm.Disabled resta guard funzionale separata ma ora legge solo isAmbiguous come fonte interpretata
- eliminato uso di matches.length > 1 come blocco funzionale grezzo
- warning match più specifici preservati come non bloccanti
- ui_visibility_state non più letto da input_analysis_result
- routing principale app mantenuto su ui_state.view
- rumore tecnico Retool ridotto con linting azzerati
- query legacy unused rimosse senza regressioni
- rafforzato il ruolo del documento come fonte madre per componenti, query, Hidden e wiring Retool
- ridotto rischio di ricalcolo futuro della struttura Retool reale
- chiariti i confini tra Retool Architecture e documenti canonici collegati
- chiarito che il micro-flash container_input non ha prodotto nuovo wiring stabile
- evitata introduzione documentale di helper sperimentali non mantenuti
- mantenuta distinzione tra architettura attiva e tentativi di debug
- mantenuta distinzione tra micro-fix G33 e temi Match Engine futuri
- evitata duplicazione di nuovi gap separati per auto-select confidence / candidate filtering
- ridotto il rischio di salvataggio inconsapevole su match generico auto-selezionato
- migliorata la semantica mobile tra warning decisionale e azione suggerita
- evitata duplicazione informativa tra Da verificare e Suggerimenti associazione
- mantenuta la natura non bloccante delle suggestion
- evitata modifica a select_project / select_entity
- evitata modifica a button_input_confirm.Disabled
- evitata apertura anticipata di Match Engine Advanced / G10A
- migliorata la separazione tra input evento, command intent ed edit flow
- evitato che alias generici modifica / correggi / cambia vengano salvati come eventi
- evitato che command riconosciuti durante edit mode diventino update_event
- mantenuta la stabilità di input_analysis_result evitando modifiche Hidden più ampie
- accettato residuo UX visivo perché il blocco funzionale impedisce update_event e creazioni improprie

D (Deployabilità): 10/10  
- utilizzabile come riferimento tecnico reale  
- coerente con implementazione Retool attuale  
- utile per ricostruzione runtime  
- nodo Preview Alignment Base validato runtime  
- nodo Duration Normalization validato runtime  
- nodo Type Classification Base validato runtime  
- nodo Match Engine Unification First Controlled Level validato runtime  
- nodo UX / Cleanup Micro-Batch Post Match Engine validato runtime
- create/edit/lista/annulla/ricerca/WRITTEN/ERROR validati
- nodo Linting / State Helper Cleanup validato runtime
- linting edit_mode / editing_event risolti
- create/edit/annulla/no-op edit/edit reale rivalidati dopo cleanup helper
- nodo Project / Entity Create Suggestion validato runtime
- insert_project validato su DB reale
- insert_entity validato su DB reale
- evento salvato con project_id/entity_id creati inline validato
- no-match generico salvabile validato
- edit/no-op non regressivo validato dopo create suggestion
- UX Mobile Coherence Pass validato runtime
- iPhone 13 Safari reale validato
- zoom automatico iOS risolto tramite font-size 16px
- select mobile validate in digitazione e dropdown
- routing insert/update/no-op validato
- cancel create/edit validato
- nodo Command Intent — Create Project / Entity validato runtime
- command_intent_state validato runtime
- btn_command_create_project validato runtime
- btn_command_create_entity validato runtime
- btn_command_go_events validato runtime
- feedback project_created / entity_created validato runtime
- evento normale non regressivo validato dopo Command Intent
- edit flow non regressivo validato dopo Command Intent
- nodo UI Readiness / Visibility Aggregator validato runtime
- ui_visibility_mode validato runtime
- ui_visibility_state validato runtime
- trigger_parse_debounced aggiornato e validato con empty/event/command
- container_command_intent / sintesi / suggestion / dati evento / conferma migrati progressivamente
- container_input validato su input vuoto / evento / command / edit mode
- container_app_nav validato su Home vuota / input attivo / Events list / Feedback
- text_input_analysis_loading validato
- text_edit_mode_notice validato
- test obbligatori 1–16 superati
- DB invariato
- parser invariato
- matching invariato
- save flow invariato
- nodo Preview Analysis State validato runtime
- nodo Input Analysis Result Read-only Diagnostic validato runtime
- nodo Input Analysis Result Controlled UI Consumption Pass validato runtime
- sintesi.Hidden migrato a input_analysis_result e validato
- Dati evento / select Hidden migrati a input_analysis_result e validati
- container_command_intent.Hidden migrato a input_analysis_result e validato
- container_association_suggestions.Hidden migrato a input_analysis_result e validato
- edit mode + input vuoto validato
- Home idle container nascosti durante edit mode validati
- micro-copy notice associazioni mancanti validata
- button_input_confirm non migrato e mantenuto invariato
- ui_visibility_state mantenuto come residuo tecnico deprecabile / rollback, non più fonte degli Hidden principali migrati
- nodo Input Analysis Result — Visibility Migration Completion validato runtime
- container_input.Hidden validato su input vuoto / evento / command / edit
- text_input_analysis_loading.Hidden validato
- btn_cancel_edit / btn_cancel_input_home Hidden validati
- button_input_confirm.Hidden validato
- button_input_confirm.Disabled aggiornato e validato
- button_input_confirm payload non modificato
- input_analysis_result non dipende più da ui_visibility_state
- graph Retool verificato post-rimozione dipendenza
- nodo Linting / Retool Query Safety Pass validato runtime
- linting Retool portati a 0
- typing_state eliminato e testato
- handle_event_success eliminato e testato
- DB invariato
- parser invariato
- matching invariato
- save flow invariato
- documento coerente con la Documentation Architecture Audit / Redundancy Reduction
- pronto come fonte canonica per future sessioni su Retool UI / componenti / query / Hidden
- confermato rollback alla base stabile dopo G29
- confermato nessun impatto su parser, matching funzionale, command intent, preview, save flow, payload o DB
- BUTTON CONFIRM READINESS ALIGNMENT validato runtime
- Disabled allineato a isAmbiguous senza regressioni su evento normale, warning non bloccanti, command intent ed edit flow
- G22 validato runtime Retool reale
- test 20 euro villa validato senza warning project non necessario
- test 20 euro villa sierri validato con warning mirato project e suggestion operativa
- test 20 euro villa sierri 6 validato con match specifico diretto
- test 20 euro tecnico mario validato senza warning entity non necessario
- test crea progetto test validato senza regressione command intent
- test 20 euro mario rossi validato con match specifico diretto
- test 20 euro mario giordano validato con warning mirato entity e suggestion operativa
- nessuna regressione su Conferma evento
- nessuna regressione su Command Intent
- nessuna regressione su edit/no-op osservata
- Input Context Consistency validato runtime Retool reale
- create flow modifica / correggi / cambia validato senza creazione evento
- edit flow modifica / correggi / cambia validato con blocco update_event
- edit flow crea progetto test / crea entità test validato con blocco update_event e nessuna creazione strutturale
- edit flow input evento valido validato con update_event corretto
- Annulla modifica validato
- G22 20 euro villa sierri non regressivo
- linting Retool 0

------------------------------------------------
SCOPO DEL DOCUMENTO
------------------------------------------------

Documentare l’architettura reale dell’interfaccia LOGOS
sviluppata in Retool.

Il documento descrive:

- struttura componenti
- organizzazione UI
- logica runtime
- flussi operativi reali
- parsing controllato
- normalization layer base
- duration normalization base
- type classification base
- preview alignment base
- insert/update flow
- stato UI condiviso
- salvataggio type in events.type
- Match Engine Unification First Controlled Level
- match state project/entity
- allineamento select / hint / highlight / confirm guard
- match state live in create/edit flow
- UX / Cleanup Micro-Batch Post Match Engine
- annulla modifica evento
- search/filter lista eventi
- label creato/modificato lista eventi
- no-op edit guard
- fix UI state nuovo input da lista eventi
- Linting / State Helper Cleanup
- helper edit_mode / editing_event senza additionalScope { value }
- passaggio tecnico controllato tramite window.__logos_edit_mode_value / window.__logos_editing_event_value
- Project / Entity Create Suggestion First Controlled Level
- create_suggestion_state
- insert_project / insert_entity
- container suggestion inline
- micro-editor project/entity
- ignore globale suggestion
- entity autofill controlled minimal
- regola select = decisione utente finale
- vincolo: evento non salvato automaticamente dopo creazione project/entity
- UX Mobile Coherence Pass
- Home mobile rifinita
- Events list mobile rifinita
- Feedback mobile stabilizzato
- feedback_summary
- routing post-save contestuale
- Navigation dock Home / Eventi / Dashboard
- cancel create/edit contestuale
- Dati evento compatti con label inline
- Icon add-ons Retool nei pulsanti reali
- font-size 16px come baseline mobile Safari per input/select
- Command Intent — Create Project / Entity
- command_intent_state
- container_command_intent
- distinzione input evento / comando strutturale puro
- creazione project/entity da command solo previa conferma utente
- esclusione dei comandi puri dal salvataggio evento
- guida non operativa “modifica evento”
- feedback_mode
- feedback project_created / entity_created
- riuso insert_project / insert_entity da command
- UI Readiness / Visibility Aggregator — First Controlled Level
- ui_visibility_mode
- ui_visibility_state
- centralizzazione Hidden principali del flow input
  - Nota aggiornata:

  la centralizzazione storica tramite ui_visibility_state è stata superata dalla Visibility Migration Completion.
  Gli Hidden principali del flow input leggono ora input_analysis_result.
  ui_visibility_state resta residuo tecnico deprecabile / rollback e non fonte canonica della visibility del flow input.

- container_input stabilizzato
- container_app_nav micro-fix bottom bar
- text_input_analysis_loading
- text_edit_mode_notice
- edit mode prevalente su Command Intent
- feedback project/entity timing alignment
- residui UI Readiness
- Preview Analysis State — First Controlled Layer
- preview_analysis_state come Transformer read-only per hint/status della Sintesi
- Input Analysis Result / Single Interpretation Layer Base — Read-only Diagnostic
- input_analysis_result come Transformer compositivo raw / selection / effective
- Input Analysis Result — Controlled UI Consumption Pass
- controlled partial UI consumption da input_analysis_result
- prima migrazione controllata degli Hidden principali da ui_visibility_state a input_analysis_result
- Input Analysis Result — Visibility Migration Completion
- migrazione completata degli Hidden principali del flow input a input_analysis_result
- container_input.Hidden migrato a input_analysis_result
- text_input_analysis_loading.Hidden migrato a input_analysis_result
- btn_cancel_edit / btn_cancel_input_home Hidden migrati a input_analysis_result
- button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
- canShowConfirm distinto da canConfirm
- button_input_confirm.Disabled come guard funzionale separata allineata a isAmbiguous
- button_input_confirm payload invariato
- input_analysis_result non legge più ui_visibility_state
- ui_visibility_state residuo tecnico deprecabile, non cancellato
- routing principale app su ui_state.view
- Linting / Retool Query Safety Pass
- linting Retool azzerati (risultato storico pre-N18; finale N18: 11 residui qualificati)
- typing_state eliminato come query legacy unused
- handle_event_success eliminato come query legacy unused
- Input Flow / Transition Micro-flash Stabilization
- classificazione G29 come residuo UX minore accettabile / in osservazione
- conferma che nessun nuovo helper o wiring Retool è stato mantenuto dopo G29
- Button Confirm Readiness Alignment
- aggiornamento locale di button_input_confirm.Disabled
- distinzione confermata tra Hidden, Disabled, canShowConfirm e canConfirm
- conferma che G33 non modifica payload, save flow, DB, parser, matching o preview
- Project Create Suggestion — Match Present / User Override / Auto-select Confidence
- aggiornamento locale di create_suggestion_state con requiresUserOverride
- aggiornamento preview_analysis_state per warning mirato G22
- aggiornamento create_suggestion_hint nel container_association_suggestions
- separazione tra warning decisionale e azione di creazione
- conferma che G22 non modifica button_input_confirm.Disabled, payload, save flow, DB o Supabase
- Input Context Consistency — Edit / Suggestion / Command Boundary
- aggiornamento locale command_intent_state per alias generici modifica / correggi / cambia
- aggiornamento txt_command_intent_description per edit_generic_help
- aggiornamento button_input_confirm con EDIT MODE COMMAND GUARD
- aggiornamento text_edit_mode_notice con micro-copy contestuale
- conferma rollback input_analysis_result alla base stabile
- conferma che button_input_confirm.Disabled resta invariato
- conferma che payload, insert_event, update_event e save flow restano invariati

------------------------------------------------
RESPONSABILITÀ CANONICA DEL DOCUMENTO
------------------------------------------------

Questo documento è fonte canonica per:

- architettura Retool reale LOGOS
- struttura componenti
- container principali
- query Retool attive
- helper state Retool
- Hidden / visibility / readiness wiring
- componenti input / preview / command / suggestion / feedback / events list
- wiring Retool tra input_home, input_raw, trigger_parse_debounced, parser, matching, suggestion, command, preview, input_analysis_result e confirm
- button_input_confirm come componente Retool
- guardia di `confirm_event` contro i comandi riconosciuti e coerenti con lo snapshot corrente durante la modifica
- micro-copy contestuale text_edit_mode_notice
- rendering command container per edit_generic_help
- comportamento Retool degli alias generici modifica / correggi / cambia
- insert_event / update_event come query Retool
- insert_project / insert_entity come query Retool
- navigation dock
- edit flow lato Retool
- cancel flow lato Retool
- feedback/routing post-save lato Retool
- linting / query safety lato Retool
- componenti deprecabili / legacy / residui tecnici lato Retool

Questo documento NON è fonte canonica completa per:

- logica parser / normalization nel dettaglio algoritmico completo
- Match Engine project/entity nel dettaglio algoritmico completo
- lifecycle evento nel dettaglio semantico completo
- schema DB Supabase completo
- preview/Sintesi/hint/warning nel dettaglio visuale completo
- runtime Supabase / persistenza protetta completo
- roadmap / priorità / gap governance

Fonti canoniche collegate:

- 01_LOGOS_Input_System per input flow, parser, normalization, Command Intent nel contesto input, create_suggestion_state e input_analysis_result.
- 02_LOGOS_Match_Engine per project_state / entity_state / singleMatch / isAmbiguous / moreSpecificMatches / confirm guard matching.
- 03_LOGOS_Event_Lifecycle per lifecycle evento, edit, no-op, cancel, NEW / WRITTEN / ERROR e processing.
- 05_LOGOS_Database_Schema per schema DB, tabelle, campi e vincoli.
- 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning, highlight, label visuali e micro-copy.
- LOGOS_RETOOL_RUNTIME_REAL per manifest runtime Retool reale as-is.
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase / persistenza protetta.

Nota post Pacchetto B:

State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo dell’architettura Retool.
Il dettaglio completo di componenti, query, Hidden e wiring Retool resta in questo documento e nei documenti canonici collegati.

------------------------------------------------
STRUTTURA GENERALE
------------------------------------------------

Applicazione:

- Single Page
- Nessun routing
- Navigazione tramite stato UI
- Logica client-side JavaScript
- Supabase come backend con protezioni lifecycle e accesso

---

Gerarchia:

page1  
└── Main  
    └── wrapper  
        ├── container_home  
        ├── container_input  
        ├── container_feedback  
        ├── container_events_list  
        ├── container_anagrafiche  
        └── container_app_nav / navigation dock

Nota:

container_app_nav è usato come navigation dock contestuale.

Comportamento:

- Home vuota → nav visibile in basso
- Input/Sintesi attiva → nav nascosta
- Events list → nav visibile in alto
- Anagrafiche → nav visibile
- Feedback → nav nascosta

Micro-fix post UI Readiness:

container_app_nav.Hidden usa input_home.value per determinare input attivo,
non più input_raw.value.

Motivo:

input_raw può aggiornarsi in ritardo rispetto a input_home e causare flash della bottom bar durante la digitazione.

Formula consolidata:

{{
  !(
    ui_state.value?.view === "events" ||
    ui_state.value?.view === "anagrafiche" ||
    (ui_state.value?.view === "home" && !input_home.value)
  )
}}

La nav non è fixed/sticky.
La posizione resta controllata dal layout Retool per evitare instabilità mobile.

------------------------------------------------
GESTIONE STATO UI
------------------------------------------------

State Retool:

ui_state

---

Struttura attuale:

```js
{
  view: "home",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: null,
  feedback_mode: null,
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
}
```

Ruolo:

controllare la vista attiva
conservare dati parsati
mantenere feedback post-save
supportare create/edit
fornire fonte controllata per amount/unit/event_date in insert/update

feedback_summary:

oggetto UI temporaneo usato solo dal feedback mobile.

Contiene:

{
  type,
  date,
  amount,
  project,
  entity,
  text
}

Regole:

- creato prima del reset input/select
- usato solo per mostrare il riepilogo feedback
- non salvato nel DB
- non parte del modello dati Supabase
- azzerato dopo auto-return feedback

feedback_mode:

valore UI temporaneo usato dal feedback mobile.

Valori usati:

- project_created
- entity_created
- null / event_created

Regole:

- non viene salvato nel DB
- non fa parte del modello dati Supabase
- distingue il tipo di feedback mostrato
- viene azzerato dopo auto-return feedback

Binding principali:

container_home:
visibile quando view = "home"

container_feedback:
Hidden = view !== "feedback"

container_events_list:
visibile quando view = "events"

container_input:
visibile quando input_home / input_raw contiene testo operativo

container_anagrafiche:
Hidden = view !== "anagrafiche"

container_app_nav:
visibile in Home vuota, Events list oppure Anagrafiche
nascosto durante input attivo e feedback

Principio:

UI = funzione dello stato

Stato dati:

Il risultato m06 validato fornisce i valori effettivi dei campi seguenti

amount
unit
event_date

La scelta verificata in select1 determina il campo seguente

type

Usato da:

preview
confirm_event (builder delegato dal pulsante)
insert_event
update_event (storico). M06 usa t3_save_event per modificare il contenuto del NEW.

Nota:

Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
La scelta in select1 viene verificata e riportata nel tipo risolto da M06.

project_state / entity_state alimentano il matching project/entity.

select_project.value alimenta la selezione Project ordinaria/storica nella proiezione IAR.

select_entity.value alimenta la selezione Entity ordinaria/storica nella proiezione IAR.

Fonti controllate aggiornate:

- amount / unit / event_date → input_analysis_result.value.m06
- type → tipo risolto in m06
- matching project/entity → project_state / entity_state
- project_id → finalAssociationId("project") nel coordinatore
- entity_id → finalAssociationId("entity") nel coordinatore
- feedback temporaneo → ui_state.feedback_summary
- modalità feedback → ui_state.feedback_mode
- command intent → command_intent_state
- view corrente → ui_state.view
- modalità visiva input → ui_visibility_mode
- latch visivo input → ui_visibility_mode
- readiness / visibility Hidden principali flow input → input_analysis_result
- hint/status Sintesi → preview_analysis_state
- residuo tecnico visibility legacy → ui_visibility_state

ui_state.parsed NON contiene project/entity.

Nota:

ui_state.parsed deve restare sempre strutturato:

{
  amount: null,
  unit: null,
  event_date: null
}

e non deve tornare null.

ui_state.parsed NON contiene command intent.

Il command intent è gestito da:

input_home / input_raw
→ command_intent_state
→ container_command_intent

command_intent_state non è fonte dati salvabile per events.
Serve solo a distinguere comando puro da evento ordinario
e ad attivare UI/azioni controllate dedicate.

ui_state.parsed NON contiene preview_analysis_state.

ui_state.parsed NON contiene input_analysis_result.

preview_analysis_state è un layer read-only specializzato per hint/status della Sintesi.

input_analysis_result è un layer compositivo read-only che aggrega stato input,
parsed, type, project/entity, selection, suggestion, command, preview e readiness.

input_analysis_result non è fonte salvabile per events.
Non costruisce payload insert/update.

------------------------------------------------
UI READINESS / INPUT ANALYSIS RESULT STATE
------------------------------------------------

Dopo il nodo UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
sono stati introdotti due helper UI:

- ui_visibility_mode
- ui_visibility_state

Successivamente, dopo i nodi Preview Analysis State e Input Analysis Result,
sono stati introdotti:

- preview_analysis_state
- input_analysis_result

Questi helper non sono fonte business e non salvano dati.

Servono a coordinare:

- visibilità del flow input
- hint/status della Sintesi
- stato compositivo raw / selection / effective
- readiness UI parziale

---

UI_VISIBILITY_MODE

Tipo:

Variable Retool

Valori supportati:

- empty
- event
- command

Ruolo:

latch leggero di modalità visiva input.

Significato:

empty:
input vuoto / nessun flow input attivo

event:
evento ordinario

command:
command intent / guida command

Aggiornato da:

trigger_parse_debounced

Letto da:

- ui_visibility_state
- input_analysis_result

Non è:

- parser
- matching engine
- command intent engine
- Input Analysis Model completo
- fonte salvabile
- fonte DB

---

UI_VISIBILITY_STATE

Tipo:

Transformer Retool legacy/residuo.

Ruolo storico:

aggregatore read-only di visibilità UI.

Stato attuale post Visibility Migration Completion:

deprecabile, ma non eliminato.

Non è più letto da input_analysis_result.
Non governa più gli Hidden principali del flow input.

Motivo della non eliminazione immediata:

- conservare rollback tecnico
- evitare cleanup fuori nodo
- rinviare eliminazione a CLEANUP OBSOLETE UI GUARDS / QUERY REDUCTION

Regole:

- ui_visibility_state non salva dati
- ui_visibility_state non modifica DB
- ui_visibility_state non modifica parser
- ui_visibility_state non modifica matching
- ui_visibility_state non modifica command_intent_state
- ui_visibility_state non modifica create_suggestion_state
- ui_visibility_state non costruisce payload
- ui_visibility_state non sostituisce preview
- ui_visibility_state non deve leggere input_analysis_result
- non introdurre dipendenze circolari tra helper visibility/readiness

Componenti non più governati da ui_visibility_state:

- container_input.Hidden
- text_input_analysis_loading.Hidden
- btn_cancel_edit.Hidden
- btn_cancel_input_home.Hidden
- button_input_confirm.Hidden

---

PREVIEW_ANALYSIS_STATE

Tipo:

Transformer Retool read-only

Ruolo:

fonte specializzata per hint/status della Sintesi.

Raccoglie:

- hints
- hasHints
- hasBlockingAmbiguity
- hasWarning
- statusLabel
- statusColor
- statusBg
- dotColor
- missingAssociationTitle
- showMissingAssociationNotice

Regole:

- non salva dati
- non modifica parser
- non modifica matching
- non modifica command_intent_state
- non modifica create_suggestion_state
- non modifica save flow
- non modifica DB
- non trasforma la Sintesi in view pura

Nota post G22:

preview_analysis_state legge anche create_suggestion_state per rilevare:

- project.requiresUserOverride
- entity.requiresUserOverride

Descrizione del wiring storico G22, precedente a N19: quando requiresUserOverride = true, generava un warning mirato non bloccante:
Nota temporale N19: le formule baseName riportate sotto descrivono il wiring originario G22. Il wiring corrente usa selectedProject/selectedEntity risolti dalle Select; guardia e contratto sono nella madre Preview, sezione «Contratto corrente N19».


Project:
Associazione progetto da controllare
[baseName] selezionato · testo letto: [candidateName]

Entity:
Associazione entità da controllare
[baseName] selezionata · testo letto: [candidateName]

Regole:

- non usa moreSpecificMatches come fonte del warning G22
- non modifica parser
- non modifica project_state / entity_state
- non modifica select_project / select_entity
- non modifica button_input_confirm.Disabled
- non modifica payload
- non modifica save flow
- non modifica DB

---

INPUT_ANALYSIS_RESULT

Tipo:

Transformer Retool compositivo read-only

Ruolo:

comporre lo stato operativo dell’input flow.

Legge:

- input_home/input_raw, ui_state e ui_visibility_mode per testo e contesto UI;
- analysis_snapshot.parsed, .project, .entity, .command e .suggestion per i risultati correlati;
- edit_mode/editing_event, cataloghi, select1, select_project/select_entity e preview_analysis_state.

Espone mode/input/parsed/type, project ed entity raw/selection/effective, suggestion, command, preview, readiness e diagnostics; inoltre analysis, association, associationContext e choiceValues contestuali. Le scelte inline non sono lette da IAR: nessuna dipendenza inversa o secondo matching. association è input di confirm_event, senza costruzione o persistenza del payload nel transformer.

Concetti:

raw:
stato tecnico prodotto dai layer esistenti.

selection:
valore attuale delle select.

effective:
stato realmente valido nel flow corrente.

Esempi:

- in command flow, project/entity raw possono esistere ma non sono usabili come dati evento
- in edit mode, command raw può essere true ma command effective viene soppresso
- in event flow, project/entity diventano usabili se coerenti con il flow

Readiness già consumata da UI:

- canShowEventPreview
- canShowCommandContainer
- canShowEventData
- canShowAssociationSuggestions
- canShowConfirm

Regole:

- input_analysis_result non salva dati
- input_analysis_result non modifica DB
- input_analysis_result non modifica parser
- input_analysis_result non ricalcola matching
- input_analysis_result non alimenta select_project / select_entity
- input_analysis_result non modifica create_suggestion_state
- input_analysis_result non modifica command_intent_state
- input_analysis_result non costruisce payload
- input_analysis_result non è ancora Input Analysis Model completo
- input_analysis_result non è Event Interpretation Engine
- input_analysis_result non è un motore monolitico
- input_analysis_result non legge più ui_visibility_state
- input_analysis_result espone canShowConfirm solo per visibilità del bottone
- canConfirm resta readiness funzionale distinta
- button_input_confirm.Disabled resta guard funzionale separata
- button_input_confirm.Disabled non è migrato dentro input_analysis_result
- dopo G33, button_input_confirm.Disabled legge solo project_state/entity_state isAmbiguous

Nota post Input Context Consistency:

Durante il nodo INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
è stato testato un approccio più invasivo su input_analysis_result per trasformare i command riconosciuti in edit mode in command flow.

Esito:

- approccio respinto
- app rallentata
- linting emerso
- command container diventato operativo durante edit mode
- rischio creazione project/entity senza preservare correttamente lo stato edit

Decisione finale:

input_analysis_result è stato rollbackato alla base stabile.

La protezione finale non avviene tramite Hidden multipli o cambio effectiveFlowType,
ma tramite:

- command_intent_state per riconoscere alias generici
- `confirm_event` per arrestare il salvataggio prima di qualsiasi mutazione quando rileva un comando fresco in edit mode
- text_edit_mode_notice per guidance contestuale

Non modificare input_analysis_result per questo caso fuori da nodo dedicato.

Regola anti-loop:

input_analysis_result non legge più ui_visibility_state.
ui_visibility_state non deve leggere input_analysis_result.
Non introdurre dipendenze circolari tra helper visibility/readiness.

------------------------------------------------
HELPER STATE TECNICI
------------------------------------------------

Oltre a ui_state, il flow edit usa due helper Retool:

- edit_mode
- editing_event

Questi helper NON sono fonte business.

Servono solo per controllare:

- modalità inserimento / modifica
- evento NEW attualmente in modifica
- no-op edit guard
- annulla modifica
- reset del flow edit

---

EDIT_MODE

Ruolo:

indicare se il sistema è in modalità modifica evento.

Valori attesi:

- true
- false

Dopo Linting / State Helper Cleanup,
edit_mode non usa più:

additionalScope: { value: ... }

Nuovo pattern runtime:

- il chiamante scrive window.__logos_edit_mode_value
- edit_mode legge window.__logos_edit_mode_value
- edit_mode cancella la chiave window dopo la lettura
- edit_mode ritorna Boolean(nextValue)

Codice runtime:

```js
const key = "__logos_edit_mode_value";

if (!Object.prototype.hasOwnProperty.call(window, key)) {
  return false;
}

const nextValue = window[key];

delete window[key];

return Boolean(nextValue);
```

------------------------------------------------
HELPER VISIBILITY TECNICI
------------------------------------------------

Oltre agli helper edit, il flow input usa helper di visibilità e composizione:

- ui_visibility_mode
- ui_visibility_state
- preview_analysis_state
- input_analysis_result

Questi helper sono stati introdotti per ridurre guardie Hidden duplicate
e stabilizzare il rendering del flow input.

---

UI_VISIBILITY_MODE

Tipo:

Variable Retool

Valori:

- empty
- event
- command

Aggiornata in:

trigger_parse_debounced

Ruolo:

distinguere il flow visivo dell’input.

Non è fonte dati.
Non viene salvata.
Non sostituisce command_intent_state.

---

UI_VISIBILITY_STATE

Tipo:

Transformer Retool

Ruolo:

helper legacy/residuo post Visibility Migration Completion.

Componenti non più governati:

- container_input.Hidden
- text_input_analysis_loading.Hidden
- button_input_confirm.Hidden
- btn_cancel_edit.Hidden
- btn_cancel_input_home.Hidden

Stato:

- deprecabile
- non fonte canonica visibility flow input
- non fonte business
- non fonte salvabile
- non eliminato fuori da cleanup dedicato

Componenti non più governati direttamente da ui_visibility_state:

- container_command_intent
- sintesi
- container_association_suggestions
- text_event_data_title
- select1
- select_project
- select_entity

Questi componenti leggono ora input_analysis_result.readiness.

Componenti non governati direttamente:

- container_home
- container_feedback
- container_events_list
- list_events

container_app_nav:

non è governato direttamente da ui_visibility_state,
ma ha ricevuto un micro-fix Hidden per eliminare il flash bottom bar.

PREVIEW_ANALYSIS_STATE

Tipo:

Transformer Retool read-only

Ruolo:

fonte per hint/status/missing association della Sintesi.

INPUT_ANALYSIS_RESULT

Tipo:

Transformer Retool compositivo read-only

Ruolo:

fonte UI controllata per gli Hidden principali del flow input e per readiness effettiva.

Governa:

- container_command_intent.Hidden
- sintesi.Hidden
- container_association_suggestions.Hidden
- text_event_data_title.Hidden
- select1.Hidden
- select_project.Hidden
- select_entity.Hidden
- container_input.Hidden
- text_input_analysis_loading.Hidden
- btn_cancel_edit.Hidden
- btn_cancel_input_home.Hidden
- button_input_confirm.Hidden

Espone:

- canShowConfirm = visibilità Conferma
- canConfirm = readiness funzionale distinta

Non sostituisce parser, matching, select, suggestion, command o save flow.

Nota post G33:

button_input_confirm.Disabled resta fuori da input_analysis_result.
La guard funzionale del componente è stata però allineata localmente a project_state/entity_state isAmbiguous.

CONTAINER HOME

Componenti:

input_home
container_esempi
container_azioni_rapide
container_eventi_da_verificare
container_app_nav

Funzione:

punto ingresso sistema
input principale
accesso rapido alla creazione evento
accesso alla lista eventi da verificare
predisposizione UX a future azioni rapide

INPUT:

campo libero

AZIONI RAPIDE:

- Registra spesa
- Registra incasso
- Registra tempo
- Registra evento

Stato:

- presenti come scorciatoie UX
- graficamente rifinite
- Icon add-ons Retool introdotti
- non ancora operative come flow guidato
- non modificano modello dati
- non salvano eventi
- non bypassano input libero / select / conferma

EVENTI DA VERIFICARE:

card di accesso alla lista eventi NEW / da verificare.

Ruolo:

- rendere visibile il secondo asse operativo del sistema
- collegare Home e Events list
- ridurre ambiguità sul workflow WRITTEN / ERROR / Modifica

CONTAINER INPUT

Gerarchia nativa finale Q2 (body/view effettivi; nessun ordinal nominale da forzare):

| Componente | UUID | Parent | View | Ordinal |
|---|---|---|---|---|
| `container_inactive_associations` | `e1da2257-12e0-4de9-b643-2fa3274c68ea` | `container_input` | `00030` | 0 |
| `sintesi` | `44dde8d3-73bd-449a-81a0-630474f0c7d1` | `container_inactive_associations` | `00030` | 0 |
| `container_inactive_project_choice` | `5c19aba3-e538-49a0-ba41-9e0250056696` | `container_inactive_associations` | `00030` | 1 |
| `text_inline_inactive_project` | `143f41f0-94e7-4419-963d-089064de49bd` | `container_inactive_project_choice` | `00030` | 0 |
| `select_inline_inactive_project` | `4b735a8d-fbc7-4f27-8ec2-907a46bb2176` | `container_inactive_project_choice` | `00030` | 1 |
| `container_inactive_entity_choice` | `bc6e28c9-4c34-467b-9f58-09dff103a508` | `container_inactive_associations` | `00030` | 2 |
| `text_inline_inactive_entity` | `2b8370fd-49a5-49ce-9d80-9da7e2e729ee` | `container_inactive_entity_choice` | `00030` | 0 |
| `select_inline_inactive_entity` | `3179d38d-47fc-4834-ad21-ae2516d0511e` | `container_inactive_entity_choice` | `00030` | 1 |
| `select1` | `c22d5279-8d11-4c51-8dd4-206166c48fb1` | `container_input` | `00030` | 5 |
| `toggle_manual_associations` | `23336781-75d2-4090-b9b6-3aa659bfb6b3` | `container_input` | `00030` | 6 |
| `select_project` | `68d8a923-adc1-4e70-9ee4-204adb684287` | `container_input` | `00030` | 7 |
| `select_entity` | `f5c6d996-0642-47a2-84f5-4a6689be5af9` | `container_input` | `00030` | 8 |
| `button_input_confirm` | `503dbbe3-64c4-4fbc-a345-59e560f2615b` | `container_input` | `00030` | 9 |

Le query e gli stati sono page-level e non figli grafici di container_input. L’elenco funzionale storico seguente raggruppa anche riferimenti logici: non assegna parent/view e non sostituisce la matrice o le configurazioni finali.

input_raw (hidden)
sintesi (preview)
select1 (type)
select_project
select_entity
button_input_confirm
btn_cancel_edit
button_cancel_input_home / cancel contestuale
project_state
entity_state
create_suggestion_state
command_intent_state
ui_visibility_mode
ui_visibility_state
preview_analysis_state
input_analysis_result
text_input_analysis_loading
text_edit_mode_notice
EDIT MODE COMMAND GUARD in confirm_event (il pulsante delega begin)
edit_mode
editing_event
container_association_suggestions
container_command_intent
txt_command_intent_loading
txt_command_intent_title
txt_command_intent_description
txt_command_edit_steps
divider_command_intent_main
txt_command_intent_summary
input_command_project_name
input_command_entity_name
btn_command_create_project
btn_command_create_entity
btn_command_go_events
txt_command_intent_notice
txt_command_intent_guide_notice
input_new_project_name
input_new_entity_name
btn_open_project_create
btn_open_entity_create
btn_create_project_inline
btn_create_entity_inline
btn_ignore_global_suggestions / bottone Ignora globale
btn_cancel_project_inline
btn_cancel_entity_create

Nota post Visibility Migration Completion:

gli Hidden principali del container input leggono input_analysis_result.

ui_visibility_state resta presente come helper legacy/residuo,
ma non governa più gli Hidden principali migrati.

Nota post INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION:

Durante G29 è stato analizzato un micro-flash/riga container_input durante transizioni input / command / empty.

Esito:

- comportamento riproducibile ma non bloccante
- nessun errore console
- nessuna regressione funzionale
- nessuna modifica definitiva mantenuta

Wiring attivo confermato:

container_input.Hidden:

{{ !input_analysis_result.value?.mode?.effectiveIsInputFlow }}

Tentativi non mantenuti:

- modifiche alternative a container_input.Hidden
- modifiche layout/stile come soluzione definitiva
- micro-latch input_shell_visible

Decisione:

input_shell_visible non fa parte dell’architettura Retool attiva.
G29 resta residuo UX minore accettabile / in osservazione.
Non riaprire salvo peggioramento UX evidente o nodo dedicato/refactor visibility/rendering.

Nota post BUTTON CONFIRM READINESS ALIGNMENT:

Durante G33 è stato aggiornato solo button_input_confirm.Disabled.

Esito:

- button_input_confirm.Hidden invariato
- button_input_confirm.Disabled aggiornato
- button_input_confirm payload invariato
- insert_event / update_event invariati
- save flow invariato
- input_analysis_result invariato
- parser invariato
- matching invariato nella logica funzionale
- preview invariata
- DB invariato

La guard Disabled ora legge solo:

- project_state.data?.isAmbiguous
- entity_state.data?.isAmbiguous

È stato rimosso il fallback grezzo:

- matches.length > 1

Il nodo non ha modificato la policy del Match Engine.
I warning “progetti più specifici” / “entità più specifiche” restano non bloccanti.

Nota post PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE:

Durante G22 sono stati aggiornati solo:

- create_suggestion_state
- preview_analysis_state
- create_suggestion_hint

Obiettivo:

gestire il caso match presente + suggestion extension.

Caso guida:

20 euro villa sierri
→ select_project = Villa
→ suggestion: possibile nuovo progetto Villa Sierri
→ Conferma attiva

Comportamento finale:

- select_project resta valorizzata su Villa
- button_input_confirm resta attivo
- preview_analysis_state mostra in Da verificare:
  Associazione progetto da controllare
  Villa selezionato · testo letto: Villa Sierri
- container_association_suggestions mostra:
  Possibile nuovo progetto: Villa Sierri
  Crea progetto

Caso entity simmetrico:

20 euro mario giordano
→ select_entity = Mario
→ suggestion: possibile nuova entità Mario Giordano

Comportamento finale:

- select_entity resta valorizzata su Mario
- button_input_confirm resta attivo
- preview_analysis_state mostra in Da verificare:
  Associazione entità da controllare
  Mario selezionata · testo letto: Mario Giordano
- container_association_suggestions mostra:
  Possibile nuova entità: Mario Giordano
  Crea entità

Non sono stati modificati:

- project_state
- entity_state
- select_project
- select_entity
- btn_open_project_create
- btn_open_entity_create
- button_input_confirm.Disabled
- button_input_confirm.Hidden
- button_input_confirm payload
- insert_event
- update_event
- DB
- Supabase

Decisione UI:

Da verificare segnala il rischio decisionale.
Suggerimenti associazione propone l’azione disponibile.

Nota post INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY:

Durante il nodo sono state applicate modifiche Retool locali per stabilizzare il confine tra:

- create flow
- edit flow
- Command Intent
- suggestion project/entity
- alias generici modifica / correggi / cambia

Esito storico di Input Context Consistency, precedente al coordinatore Q2/T2:

- command_intent_state riconosce modifica / correggi / cambia come edit_generic_help
- txt_command_intent_description mostra guida non operativa per edit_generic_help
- il Click dell’epoca conteneva la guardia contro i comandi freschi in edit mode; nella Draft T3 la guardia è in `confirm_event`
- text_edit_mode_notice mostra un testo contestuale quando viene rilevato un command in edit mode

Rollback finale:

- input_analysis_result è stato riportato alla base stabile
- nessuna modifica finale mantenuta su input_analysis_result

Comportamento finale:

Create flow:
- modifica / correggi / cambia non mostrano Sintesi evento
- non mostrano Dati evento
- non mostrano Conferma evento
- non creano eventi

Edit flow:
- modifica / correggi / cambia restano nel contesto edit
- crea progetto test / crea entità test restano nel contesto edit
- un comando fresco blocca il salvataggio. Nella Draft T3 `button_input_confirm` delega `begin`, quindi `confirm_event` interrompe il percorso prima di qualsiasi mutazione
- project/entity non vengono creati
- Annulla modifica resta disponibile

Residuo UX accettato:

in edit mode, Sintesi / Suggerimenti associazione / Dati evento possono restare visibili
anche quando l’input è un command riconosciuto.

Decisione:

non correggere ora tramite input_analysis_result o Hidden multipli.
Il blocco funzionale è sufficiente e più stabile.

Funzione:

preview dati
classificazione type base tramite select1
validazione manuale
selezione project/entity
conferma inserimento o modifica
annullamento modifica senza update_event
creazione guidata project/entity inline
gestione suggestion no-match project/entity
ignore globale suggestion
annullamento contestuale create/edit
riconoscimento command intent base
distinzione comando puro / evento ordinario
creazione project/entity da command previa conferma utente
guida non operativa verso lista eventi
esclusione comandi puri dal salvataggio evento
stabilizzazione visibilità event / command / empty
centralizzazione Hidden principali del flow input
messaggio micro-stato Analisi input
notice edit mode
composizione raw / selection / effective
readiness UI parziale tramite input_analysis_result
guard funzionale Conferma tramite button_input_confirm.Disabled
hint/status Sintesi tramite preview_analysis_state

Preview:

MAIN:

event_date + amount + unit + label

HINT:

- hint/status principali alimentati da preview_analysis_state
- hint duration/type ancora parzialmente embedded nella preview
- hint matching project/entity alimentati da project_state/entity_state per ambiguità reali
- warning G22 alimentati da create_suggestion_state.requiresUserOverride
- moreSpecificMatches resta segnale disponibile nel Match Engine, ma non genera più il warning principale nel caso match presente + suggestion extension

Esempi:

entity_state.isAmbiguous = true + select_entity vuoto
→ "Più entità trovate"

project_state.isAmbiguous = true + select_project vuoto
→ "Più progetti trovati"

create_suggestion_state.data?.entity?.requiresUserOverride = true
→ "Associazione entità da controllare"

create_suggestion_state.data?.project?.requiresUserOverride = true
→ "Associazione progetto da controllare"

Nota:

I vecchi warning generici da hasMoreSpecificMatches non sono più il comportamento principale per G22,
perché indicano solo che nel DB esistono record più specifici, non che l’input corrente stia chiedendo una nuova associazione.

Caratteristiche:

✔ preview rappresenta i dati principali parsati
Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
✔ preview visualizza amount/unit in formato italiano

✔ preview non modifica DB
✔ preview non blocca input
✔ preview supporta create/edit
✔ label cleaning aggiornato sui casi normalizzati
✔ date separate correttamente dalla descrizione
✔ highlight locale reso unit-safe

⚠ contiene ancora logiche di derivazione
⚠ contiene label + rendering HTML finale
✔ hint/status principali separati a primo livello in preview_analysis_state
⚠ non è una view completamente pura
✔ matching project/entity alimentato da project_state/entity_state  
✔ hint ambiguità matching alimentati da isAmbiguous  
✔ highlight project/entity alimentato da matches  
✔ detection locale preview non più fonte decisionale matching  

⚠ preview ancora ibrida  
⚠ hint duration/type ancora embedded nella preview  

Nota:

La label è:

✔ generata in tempo reale
✔ non persistita
✔ derivata da raw_input
✔ embedded nella preview

Preview Alignment Base:

✔ completato  
✔ formattazione italiana amount implementata nella sintesi  
La Sintesi M06 mostra il testo integrale, l’anno e la misura risolta. Per gli euro usa la virgola, almeno due decimali e le ulteriori cifre significative del valore, senza separatore delle migliaia. Esempi validi sono 1500,50 € e 12,3456 €. Una durata di 150 minuti appare come 150 minuti.
✔ migliaia ammesse nel testo di ingresso
✔ ore/minuti visualizzati coerentemente  
✔ singolare/plurale unit gestito  
✔ testo originale visibile nella Sintesi M06
✔ bug "minuti" → "uti" risolto  
✔ separatore data/descrizione uniformato  
✔ unità tecniche escluse dall'highlight locale  
✔ durata visualizzata in forma umana dopo Duration Normalization  
✔ hint normalizzazione durata introdotto  
✔ hint durata ambigua introdotto  

Storico precedente a M06 — Type Classification Base:

✔ completata  
✔ select1 allineato a ui_state.parsed.unit  
✔ parsed.unit = minuti → Tempo  
✔ euro + keyword controllate di uscita → Spesa  
✔ euro + keyword controllate di entrata → Incasso  
✔ euro senza direzione chiara → Evento  
✔ segnali economici contrastanti → Evento  
✔ scelta manuale utente preservata  
✔ type salvato in events.type tramite confirm flow  
✔ insert_event salva type  
✔ T3 aggiorna il tipo del NEW in M06

Nota:

la formattazione è solo visuale.
Il dato interno resta numerico e viene salvato invariato.

Per le durate certe, dopo Duration Normalization:

- il dato interno è salvato in minuti
- amount = totale minuti
- unit = "minuti"
- raw_input conserva la forma originale
- la preview mostra una forma umana leggibile

Esempio:

2h30 rendering
→ ui_state.parsed.amount = 150
→ ui_state.parsed.unit = minuti
Esempio storico della Sintesi precedente a M06 — → preview = 2 ore 30 minuti • rendering
→ hint = Normalizzato: 150 minuti

Type:

2h30 rendering
→ select1 = Tempo
→ events.type = Tempo

Match Engine Unification First Controlled Level:

✔ completato  
✔ project_state / entity_state come fonte minima matching  
✔ select_project / select_entity alimentati da singleMatch  
✔ hint ambiguità alimentati da isAmbiguous  
✔ highlight alimentato da matches  
✔ confirm guard basata su ambiguità non risolta  
✔ button_input_confirm.Disabled allineato a isAmbiguous dopo G33
✔ Disabled non usa più matches.length > 1 come blocco grezzo
✔ priority match minimo implementato  
✔ hint match più specifici implementato  
✔ match state live in create flow  
✔ match state live in edit flow  
✔ bug €500 label preview risolto  
✔ linting edit_mode / editing_event risolti nel nodo successivo Linting / State Helper Cleanup

Project / Entity Create Suggestion First Controlled Level:

✔ completato
✔ create_suggestion_state introdotto
✔ insert_project implementato
✔ insert_entity implementato
✔ container suggestion inline implementato
✔ micro-editor project implementato
✔ micro-editor entity implementato
✔ bottone Ignora globale implementato
✔ bottoni Annulla contestuali implementati
✔ project/entity mancanti non bloccano salvataggio
✔ project/entity ambigui bloccano salvataggio finché non risolti manualmente
✔ project/entity possono essere creati solo previa conferma utente
✔ evento non viene salvato automaticamente dopo creazione project/entity
✔ select_project valorizzata dopo creazione project
✔ select_entity valorizzata dopo creazione entity
✔ entity autofill controlled minimal implementato
✔ una sola creazione guidata aperta alla volta
✔ flow combinato project + entity validato
✔ G22 Match Present / User Override completato
✔ requiresUserOverride introdotto in create_suggestion_state
✔ match presente + suggestion extension gestito senza bloccare Conferma
✔ warning mirato in Da verificare introdotto tramite preview_analysis_state
✔ container_association_suggestions mantenuto come area azione
✔ duplicazione informativa tra Da verificare e Suggerimenti associazione rimossa

Nota:

create_suggestion_state non sostituisce project_state / entity_state.
Li consuma per generare suggestion controllate.

Regola critica:

select_project / select_entity sono decisione utente finale.
Valgono anche se il valore selezionato non è presente nel raw_input.

UX Mobile Coherence Pass:

✔ Sintesi strutturata mantenuta
✔ card “Da verificare” confermata
✔ notice associazioni mancanti confermato
✔ suggestion container rifinito graficamente
✔ Dati evento compattati con label inline nelle select
✔ pulsante Conferma evento rifinito
✔ pulsante cancel reso contestuale:
  - create/input → Torna alla home
  - edit → Annulla modifica
✔ nav nascosta durante input attivo
✔ font-size 16px applicato a input/select principali per stabilità Safari iOS

Command Intent — Create Project / Entity:

✔ completato
✔ command_intent_state introdotto come query Retool page-level
✔ command_intent_state riconosce comandi puri
✔ comando generico “crea” gestito
✔ create project incompleto gestito
✔ create project completo gestito
✔ create entity incompleto gestito
✔ create entity completo gestito
✔ sinonimi base supportati: crea, aggiungi, inserisci, nuovo, nuova
✔ comandi puri non mostrano Sintesi evento / Dati evento
✔ comandi puri non salvano eventi
✔ container_command_intent introdotto dentro container_input
✔ input_command_project_name introdotto
✔ input_command_entity_name introdotto
✔ btn_command_create_project collegato a insert_project esistente
✔ btn_command_create_entity collegato a insert_entity esistente
✔ btn_command_go_events collegato alla lista eventi
✔ elementi già presenti riconosciuti e non duplicati
✔ “crea progetto villa” validato come elemento già presente
✔ “modifica evento” gestito come guida non operativa
✔ nessun edit flow parallelo introdotto
✔ feedback_mode introdotto in ui_state
✔ feedback project_created implementato
✔ feedback entity_created implementato
✔ feedback evento ordinario preservato
✔ feedback_resume adattato a Evento / Progetto / Entità
✔ ritorno Home automatico dopo feedback project/entity validato
✔ evento normale non regressivo validato
✔ edit flow non regressivo validato
✔ DB invariato
✔ parser invariato
✔ matching invariato
✔ create_suggestion_state invariato
✔ type classification invariata
✔ duration normalization invariata

Limiti:

⚠ Command Intent è solo un primo livello controllato
⚠ non è intent engine globale
⚠ non gestisce dashboard/report
⚠ non gestisce modifica project/entity da command
⚠ non apre edit flow evento automatico
⚠ non unifica tutte le fonti di interpretazione
⚠ rendering progressivo input evento normale ancora migliorabile
⚠ “Da verificare” resta dentro Sintesi perché non è blocco autonomo

UI Readiness / Visibility Aggregator First Controlled Level:

✔ completato
✔ ui_visibility_mode introdotto come Variable Retool
✔ ui_visibility_state introdotto come Transformer read-only
✔ trigger_parse_debounced aggiorna ui_visibility_mode
✔ window.__logos_visibility_run_id introdotto per evitare update stale
✔ classificazione locale empty/event/command usata solo per visibilità UI
✔ in quella fase gli Hidden principali furono centralizzati tramite ui_visibility_state
✔ in quella fase container_input fu stabilizzato tramite ui_visibility_state.isInputFlow
    Nota storica:

    questo descrive lo stato del nodo UI Readiness / Visibility Aggregator.
    Lo stato attuale post Visibility Migration Completion è diverso:

  - gli Hidden principali del flow input leggono input_analysis_result
  - container_input.Hidden legge input_analysis_result
  - ui_visibility_state resta residuo tecnico deprecabile / rollback
  - ui_visibility_state non è più fonte canonica della visibility del flow input

✔ container vuoto durante digitazione risolto
✔ flash input flow ridotto
✔ bottom bar flash risolto
✔ text_input_analysis_loading introdotto vicino all’input principale
✔ text_edit_mode_notice introdotto per chiarire edit mode
✔ edit mode prevale su command intent
✔ durante edit mode scrivere “crea” non apre Command Intent
✔ feedback project/entity allineato nel timing
✔ test obbligatori 1–16 superati
✔ DB invariato
✔ parser invariato
✔ matching invariato
✔ create_suggestion_state invariato
✔ command_intent_state invariato
✔ preview content invariato
✔ button_input_confirm payload invariato
✔ insert_event / update_event invariati
✔ insert_project / insert_entity invariati

Preview Analysis State — First Controlled Layer:

✔ completato
✔ preview_analysis_state introdotto come Transformer read-only
✔ hint/status/warning/Da verificare/associazioni mancanti raccolti a primo livello
✔ Sintesi aggiornata per leggere preview_analysis_state
✔ layout Sintesi preservato
✔ UX mobile preservata
✔ parser invariato
✔ matching invariato
✔ command_intent_state invariato
✔ create_suggestion_state invariato
✔ save flow invariato
✔ DB invariato

Input Analysis Result — Controlled UI Consumption Pass:

✔ completato
✔ input_analysis_result introdotto come Transformer compositivo
✔ raw / selection / effective state introdotti
✔ event / command / edit flow distinti
✔ raw command / effective command distinti
✔ edit mode prevale su command intent a livello effective
✔ project/entity raw match distinti da effective usability
✔ sintesi.Hidden migrato a input_analysis_result
✔ text_event_data_title.Hidden migrato a input_analysis_result
✔ select1.Hidden migrato a input_analysis_result
✔ select_project.Hidden migrato a input_analysis_result
✔ select_entity.Hidden migrato a input_analysis_result
✔ container_command_intent.Hidden migrato a input_analysis_result
✔ container_association_suggestions.Hidden migrato a input_analysis_result
✔ notice associazioni mancanti allineata alla presenza reale dei suggerimenti operativi
✔ edit mode + input vuoto stabilizzato
✔ Home idle container nascosti durante edit mode
✔ Dati evento / Sintesi / Conferma nascosti con edit input vuoto
✔ solo Annulla modifica resta visibile in edit input vuoto
✔ button_input_confirm payload invariato
✔ insert_event / update_event invariati

Stato successivo:

La migrazione parziale è stata completata nel nodo successivo
INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION.

Limiti residui dopo il pass:

⚠ button_input_confirm.Hidden ancora da migrare nel nodo successivo
⚠ container_input / loading / cancel ancora da migrare nel nodo successivo
⚠ save readiness non centralizzata

Input Analysis Result — Visibility Migration Completion:

✔ completato
✔ container_input.Hidden migrato a input_analysis_result
✔ text_input_analysis_loading.Hidden migrato a input_analysis_result
✔ btn_cancel_edit.Hidden migrato a input_analysis_result
✔ btn_cancel_input_home.Hidden migrato a input_analysis_result
✔ button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
✔ canShowConfirm introdotto come visibility-only
✔ canShowConfirm distinto da canConfirm
✔ button_input_confirm.Disabled invariato nel nodo Visibility Migration
✔ button_input_confirm.Disabled aggiornato successivamente nel nodo G33
✔ button_input_confirm payload invariato
✔ insert_event / update_event invariati
✔ rimossa dipendenza input_analysis_result → ui_visibility_state
✔ input_analysis_result non legge più ui_visibility_state
✔ graph Retool verificato post-rimozione dipendenza
✔ ui_visibility_state mantenuto come residuo tecnico deprecabile
✔ ui_visibility_mode confermato come latch leggero empty / event / command
✔ routing principale container_home / container_feedback / container_events_list confermato su ui_state.view
✔ event flow preservato
✔ command flow preservato
✔ edit flow preservato
✔ suggestion flow preservato
✔ confirm Hidden migrato senza toccare Disabled
✔ save flow invariato
✔ DB invariato
✔ parser invariato
✔ matching invariato
✔ command_intent_state invariato nella logica funzionale
✔ create_suggestion_state invariato

Limiti:

✔ button_input_confirm.Disabled allineato localmente a isAmbiguous nel nodo G33
⚠ button_input_confirm.Disabled non migrato dentro input_analysis_result
⚠ save readiness completa non centralizzata
⚠ ui_visibility_state ancora presente fisicamente come residuo tecnico
⚠ cleanup obsolete UI guards / query reduction rimandato
⚠ Input Analysis Model completo non implementato
⚠ label “Importo” ancora usata su valore durata nei Dati evento

Linting / Retool Query Safety Pass:

✔ completato
✔ linting Retool azzerati (risultato storico pre-N18; finale N18: 11 residui qualificati)
✔ risolti “Misleading line break before ?”
✔ sostituiti ternari multilinea ambigui con if / else equivalenti
✔ corretti:
  - input_analysis_result
  - preview_analysis_state
  - create_suggestion_state
  - command_intent_state
✔ eliminata query legacy unused typing_state
✔ eliminata query legacy unused handle_event_success
✔ Performance unused query risolta
✔ test post-fix superati
✔ nessuna modifica funzionale intenzionale
✔ DB invariato
✔ parser invariato
✔ matching invariato
✔ save flow invariato
✔ payload invariato

Limiti:

⚠ flash residui durante digitazione/cambio schermata ancora presenti
⚠ cleanup più ampio query/componenti obsolete rimandato a nodo dedicato

INPUT FLOW

Nella Draft `input_home` è il testo modificabile e `input_raw` è l’adapter tecnico. Un esito T3 non riscontrato in Home impedisce di abbandonare la bozza. Il Change consuma il marcatore `__logosOwnedInputWrite` e termina se testo ed epoch corrispondono alla scrittura già gestita. Altrimenti incrementa gli epoch di analisi e consenso e azzera il consenso pendente. A testo vuoto dopo trim azzera le bozze pertinenti T2 e T3. A testo non vuoto conserva la composizione e rinnova revisione, analisi e consenso.

Il Change scrive `analysis_revision`, azzera `event_confirmation` e sincronizza `input_raw`. I controlli sull’epoch dopo le attese, e sul testo visibile dopo la sincronizzazione, fermano i percorsi superati. Con testo non vuoto imposta `ui_state.view = "home"`, mostra Home e Input e nasconde lista eventi e feedback. Avvia il debounce con `analysis_revision_id`. [Change corrente](LOGOS_RETOOL_RUNTIME_REAL.md#handler-esistenti-modificati)

Il debounce correla parser, matching Project/Entity e Command Intent, quindi calcola la suggestion dello stesso run e pubblica il bundle completo. IAR governa la readiness e il rendering usa l’analisi coerente con revisione e contesto. La CTA ordinaria delega al coordinatore, che sceglie il ramo di salvataggio e gestisce feedback e routing dopo il riscontro. I comandi puri seguono le azioni dedicate. [Conferma nella Draft](#conferma-nella-draft)

Nel nodo storico G29 fu scartata la soluzione sperimentale `input_shell_visible` e fu ripristinato il Change pre-latch dell’epoca. Quel rollback documenta G29. Per la Draft T3 vale il Change collegato sopra.

input_raw:

adapter tecnico
derivato da input_home
hidden
base per parsing e matching

trigger_parse_debounced:

riduce parsing per-lettera
richiama parse_input_controlled con ritardo controllato

parse_input_controlled:

esegue parsing
applica normalization base
applica duration normalization base
restituisce amount/unit/event_date

ui_state.parsed:

mantiene il mirror compatibile dell’analisi pubblicata. Preview e conferma dei flussi T2 e T3 usano lo snapshot correlato e corrente

Storico precedente a M06 — select1:

riceve indirettamente il segnale da ui_state.parsed.unit
alimenta type classification base
alimenta payload.type

project_state / entity_state:

ricevono input_raw
calcolano il matching project/entity
espongono matches / count / isAmbiguous / singleMatch / moreSpecificMatches
alimentano select_project/select_entity
alimentano hint/highlight
alimentano confirm guard

select_project / select_entity:

leggono singleMatch
restano fonte finale salvabile per project_id/entity_id

Principio:

input_home = fonte UX
Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
La scelta in select1 viene verificata e riportata nel tipo risolto da M06.
project_state/entity_state = fonte minima matching
create_suggestion_state = fonte suggestion project/entity
command_intent_state = fonte command intent controllata
ui_visibility_mode = latch UI empty/event/command
ui_visibility_mode = latch UI empty/event/command
preview_analysis_state = fonte hint/status della Sintesi
input_analysis_result = layer compositivo raw / selection / effective e fonte UI per Hidden principali
ui_visibility_state = residuo tecnico deprecabile, non più fonte degli Hidden principali migrati
select_project/select_entity = fonte project_id/entity_id

Regola Command Intent:

command_intent_state NON è fonte salvabile per events.
I comandi puri devono essere intercettati prima del save flow evento.

Se command_intent_state riconosce un comando puro:

- Sintesi evento e Dati evento vengono nascosti
- container_command_intent viene mostrato
- button_input_confirm non deve essere usato
- eventuale creazione project/entity avviene solo tramite conferma utente
- insert_project / insert_entity restano le query operative

Risultato:

✔ ridotto loop reattivo critico
✔ parsing non duplicato nel save
✔ create/edit più coerenti
✔ input e salvataggio allineati
✔ durate certe ore/minuti normalizzate in minuti
✔ raw_input durata preservato
Storico precedente a M06 — ✔ type classification base allineata a parsed.unit
✔ type salvato in events.type
✔ match state live in create flow  
✔ match state live in edit flow  
✔ select_project/select_entity allineati a singleMatch  
✔ hint/highlight/confirm guard allineati a match state  
✔ priority match minimo implementato  
✔ suggestion project/entity controllata implementata
✔ creazione inline project/entity implementata
✔ salvataggio evento separato dalla creazione project/entity
✔ Dati evento compattati con label inline
✔ feedback_summary creato prima del reset input/select
✔ feedback post-save centralizzato
✔ routing post-save contestuale
✔ nav nascosta durante input attivo
✔ input/select mobile Safari stabilizzati con font-size 16px
✔ preview_analysis_state introdotto
✔ input_analysis_result introdotto
✔ Hidden principali del flow input migrati a input_analysis_result
✔ button_input_confirm.Hidden migrato a canShowConfirm
✔ button_input_confirm.Disabled preservato separato e allineato a isAmbiguous
✔ linting Retool azzerati (risultato storico pre-N18; finale N18: 11 residui qualificati)
✔ query legacy unused rimosse
✔ edit mode + input vuoto stabilizzato
✔ Home idle container nascosti durante edit mode
✔ notice associazioni mancanti coerente con suggestion operative

TRIGGER_PARSE_DEBOUNCED

JS Query canonica di orchestrazione Q2. Scope effettivo: analysis_revision_id e analysis_expected_context. Congela richiesta, testi, contesto e cataloghi; attesa cancellabile 350 ms; Promise.all dei quattro motori con risultati request-scoped; suggestion subordinata agli stessi risultati; pubblicazione unica del bundle completo e parsed compatibile. current e __logosRequestId vengono ricontrollati, non sostituiti da throttle, ready, visibilità o semplice await trigger.

Il publisher indipendente Success del parser è rimosso. I consumer decisivi leggono analysis_snapshot; input/cancel/edit/nav invalidano mediante epoch e contesto, con codice finale nelle configurazioni di questo documento. Il corpo integrale dell’orchestratore e il dettaglio dei suoi consumer sono in [Input System](01_LOGOS_Input_System.md#q2-source-trigger-parse-debounced-query). La vecchia classificazione parallela di visibilità e __logos_visibility_run_id non sono la prova funzionale di completamento.

------------------------------------------------


UI VISIBILITY / INPUT ANALYSIS RESULT — HIDDEN CENTRALIZATION
------------------------------------------------

Il nodo UI Readiness ha inizialmente centralizzato gli Hidden principali del flow input tramite ui_visibility_state.

Il nodo Input Analysis Result — Controlled UI Consumption Pass ha migrato una prima parte degli Hidden a input_analysis_result.

Il nodo Input Analysis Result — Visibility Migration Completion ha completato la migrazione degli Hidden principali del flow input a input_analysis_result.

Componenti ora governati da input_analysis_result:

- container_command_intent.Hidden
- sintesi.Hidden
- container_association_suggestions.Hidden
- text_event_data_title.Hidden
- select1.Hidden
- select_project.Hidden
- select_entity.Hidden
- container_input.Hidden
- text_input_analysis_loading.Hidden
- btn_cancel_edit.Hidden
- btn_cancel_input_home.Hidden
- button_input_confirm.Hidden

Pattern principali:

```js
{{ !input_analysis_result.value?.readiness?.canShowCommandContainer }}
{{ !input_analysis_result.value?.readiness?.canShowEventPreview }}
{{ !input_analysis_result.value?.readiness?.canShowAssociationSuggestions }}
{{ !input_analysis_result.value?.readiness?.canShowEventData }}
{{ !input_analysis_result.value?.readiness?.canShowConfirm }}
{{ !input_analysis_result.value?.mode?.effectiveIsInputFlow }}
```

button_input_confirm.Hidden:

{{ !input_analysis_result.value?.readiness?.canShowConfirm }}

button_input_confirm.Disabled:

resta guard funzionale separata.
Non è stato modificato nel nodo Visibility Migration.
È stato aggiornato successivamente nel nodo BUTTON CONFIRM READINESS ALIGNMENT.

Regola:

canShowConfirm = visibilità bottone Conferma
canConfirm = readiness funzionale
Disabled = guard funzionale autonoma nel componente
Disabled legge project_state/entity_state isAmbiguous
payload = invariato

Componenti NON migrati perché routing principale app:

container_home.Hidden
container_feedback.Hidden
container_events_list.Hidden

Regola:

ui_state.view = routing principale app
input_analysis_result = readiness / visibility flow input
ui_visibility_mode = latch empty / event / command
ui_visibility_state = residuo tecnico deprecabile

Stato ui_visibility_state:

non è più letto da input_analysis_result
non governa più gli Hidden principali migrati
non è fonte canonica della visibility flow input
non è fonte business
non è fonte salvabile
non va eliminato fuori da cleanup dedicato

Risultato:

✔ ridotte guardie duplicate
✔ flow event / command più stabile
✔ container vuoto durante digitazione eliminato
✔ UI più ricostruibile
✔ input flow più leggibile su mobile
✔ visibility ora letta da input_analysis_result per gli Hidden principali
✔ distinzione raw / selection / effective disponibile
✔ edit empty state stabilizzato
✔ nessun loop input_analysis_result / ui_visibility_state
✔ save flow invariato

Nota post G29:

Il nodo INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION ha verificato il residuo micro-flash container_input.

Non sono state mantenute modifiche a:

- input_analysis_result
- ui_visibility_mode
- ui_visibility_state
- command_intent_state
- preview_analysis_state
- button_input_confirm
- container_input.Hidden

La base stabile resta:

{{ !input_analysis_result.value?.mode?.effectiveIsInputFlow }}

Il residuo è classificato come UX minore accettabile / in osservazione.

Nota:

Le guardie interne dei micro-editor project/entity restano locali.

Esempio:

{{ !entity_create_inline_open.value }}

Motivo:

sono stati di micro-flow specifici,
non visibilità generale del flow input.

Nota post G33:

Il nodo BUTTON CONFIRM READINESS ALIGNMENT ha aggiornato solo la guard Disabled del bottone Conferma.

La base stabile è:

button_input_confirm.Hidden:
{{ !input_analysis_result.value?.readiness?.canShowConfirm }}

Fotografia storica G33 — button_input_confirm.Disabled:
nel pass G33 leggeva soltanto `isAmbiguous`. Il binding UX-R1 è conservato nella fotografia Q2. T2 ha aggiunto la guardia del compositore e il [Disabled T3](LOGOS_RETOOL_RUNTIME_REAL.md#guardie-dei-campi-t3) controlla anche la presenza della chiave di risoluzione.

Non sono stati modificati:

- input_analysis_result
- ui_visibility_mode
- ui_visibility_state
- command_intent_state
- preview_analysis_state
- button_input_confirm payload
- insert_event
- update_event
- save flow
- DB

Storico precedente a M06 — PARSING FLOW + NORMALIZATION BASE + DURATION NORMALIZATION

Nota canonica:

La fonte completa per input flow, parser, normalization base,
duration normalization base e type classification nel contesto input è:

- 01_LOGOS_Input_System

Questo documento conserva il wiring Retool reale:

- parse_input_controlled
- trigger_parse_debounced
- trigger come unico publisher del bundle; analysis_snapshot per i consumer e ui_state.parsed come mirror compatibile
- select1
- collegamento verso preview / confirm / save flow

Regola:

Retool Architecture documenta dove e come i componenti sono collegati.
Input System documenta la logica completa dell’input/parser.

Eseguito in:

parse_input_controlled

Non più eseguito in:

button_input_confirm

Output:

{
  amount,
  unit,
  event_date
}

Success handler storico pre-Q2 — NON ATTIVO / NON RICOPIARE:

Il parser corrente ha template.events=[]: il solo trigger correla le risposte e pubblica bundle e mirror. Il vecchio estratto è conservato qui soltanto come provenienza della migrazione. INIZIO ESTRATTO STORICO:

const parsed = parse_input_controlled.data || {};

ui_state.setValue({
  ...ui_state.value,
  parsed: {
    amount: parsed.amount ?? null,
    unit: parsed.unit ?? null,
    event_date: parsed.event_date ?? null
  }
});
FINE ESTRATTO STORICO. Il publisher corrente è il sorgente integrale trigger_parse_debounced in Input System.

Caratteristiche:

✔ normalizzazione input
✔ riconoscimento unità
✔ selezione amount per prossimità
✔ gestione decimali
✔ gestione migliaia italiane
✔ esclusione formato HH:MM
✔ supporto unit compatte
✔ supporto forme testuali compatte
✔ duration normalization base
✔ conversione ore/minuti in minuti
✔ supporto durate composte
✔ supporto forme compatte tipo 2h30
✔ gestione input multi-numero
✔ nessun amount se manca unità
✔ output stabile in ui_state.parsed

UNIT SUPPORTATE:

EURO:

€
euro
eur
€20
20€
€ 20

TEMPO:

ora
ore
h
min
minuto
minuti

Output canonico dopo Duration Normalization:

minuti

Formati supportati:

2h
h2
2 h
1ora
2ore
18min
min30
30 minuti
30minuti
0.5h
1.5 ore
1,5 ore
1 ora e 15 minuti
1 ora 15 minuti
2 ore e 30 minuti
2 ore 30
2h30
2 h 30
90 minuti

Conversioni validate:

1 ora → amount 60, unit minuti
2 ore → amount 120, unit minuti
1,5 ore → amount 90, unit minuti
1 ora e 15 minuti → amount 75, unit minuti
2h30 → amount 150, unit minuti
A fine testo, `2 ore 30` e `2 h 30` indicano 150 minuti. Se segue un termine come in `2 ore 30 rendering`, la cifra potrebbe essere un conteggio. R08 chiede di chiarire. Usare `2h30 rendering` o `2h 30 minuti al rendering`.
90 minuti → amount 90, unit minuti

AMOUNT NORMALIZATION:

458,78 → 458.78
1,5 → 1.5
1.5 → 1.5
1.500 → 1500
1.500,50 → 1500.5
1500 → 1500

REGOLA CRITICA:

Numeri senza unità NON diventano amount.

Esempi:

villa 2 → amount null
villa 2 mario → amount null
cliente 2026 → amount null

LIMITI:

⚠ giorni/settimane non convertiti automaticamente
⚠ giornata / mezza giornata non normalizzate
⚠ parole numeriche tipo “due ore” non supportate
⚠ forme colloquiali tipo “un paio d’ore” non supportate
✔ 2h e mezza indica 150 minuti in R08
⚠ parsing non semantico
✔ type classification base consolidata nello STEP 6.3
⚠ type classification avanzata non implementata

------------------------------------------------
MOBILE SAFARI BASELINE
------------------------------------------------

Durante test reale su iPhone 13 Safari sono stati rilevati due problemi:

1. tap su input causava zoom automatico iOS
2. dopo lo zoom l’app veniva troncata lateralmente
3. le select Tipo / Progetto / Entità non mostravano correttamente il dropdown completo

Fix applicato:

- font-size portato a 16px sui campi editabili/select principali

Campi coinvolti:

- input_home
- input_events_search
- select1
- select_project
- select_entity
- input_new_project_name
- input_new_entity_name

Esito:

✔ zoom automatico Safari iOS risolto
✔ layout non più troncato
✔ select funzionanti sia in digitazione sia in dropdown
✔ validazione reale su iPhone 13 Safari completata

Regola architetturale:

Su mobile Safari, input e select principali devono mantenere font-size minimo 16px.

Eventuali rifiniture visive future non devono scendere sotto una soglia che riattivi lo zoom automatico iOS.

MATCHING FLOW — FIRST CONTROLLED LEVEL

Nota canonica:

La fonte completa per la logica Match Engine project/entity è:

- 02_LOGOS_Match_Engine

Questo documento conserva il wiring Retool reale:

- project_state
- entity_state
- select_project
- select_entity
- consumatori Retool di singleMatch / isAmbiguous / matches
- collegamento con preview, suggestion e confirm guard

Regola:

Retool Architecture documenta componenti e collegamenti.
Match Engine documenta la logica matching completa.

Eseguito tramite:

project_state
entity_state

Consumatori:

select_project
select_entity
sintesi / preview
button_input_confirm.disabled

OUTPUT STANDARD:

project_state / entity_state espongono:

- matches
- count
- hasMatch
- isAmbiguous
- singleMatch
- moreSpecificMatches
- hasMoreSpecificMatches

---

PROJECT MATCH:

- normalizzazione testo base
- match su parole significative
- gestione numeri nei nomi progetto
- full name match
- priority match minimo
- rimozione match generici coperti da match specifici
- hint informativo per progetti più specifici

Esempi:

villa → Villa + hint progetti più specifici  
villa 2 → Villa 2  
casa mare → Casa Mare  
ristrutturazione bagno → Ristrutturazione Bagno  

---

ENTITY MATCH:

- normalizzazione testo base
- match su parole significative
- full name match
- priority match minimo
- rimozione match generici coperti da match specifici
- hint informativo per entità più specifiche

Esempi:

mario → Mario + hint entità più specifiche  
mario rossi → Mario Rossi + hint entità più specifiche  
mario rossi alfredo → Mario Rossi Alfredo  
alfie mario rossi → ambiguità reale  

---

AUTO-SELECT:

solo tramite singleMatch

select_project:
→ project_state.data.singleMatch

select_entity:
→ entity_state.data.singleMatch

---

COMPORTAMENTO:

match univoco in nuovo evento:
→ singleMatch valorizzato anche se INACTIVE o NULL
→ default valorizzato solo se ACTIVE
→ la sola mancanza di associazione non costituisce blocco

match ambiguo non risolto:
→ isAmbiguous = true
→ select vuota
→ hint rosso
→ conferma disabilitata

match ambiguo risolto manualmente:
→ select valorizzata dall’utente
→ hint rosso rimosso
→ conferma abilitata

nessun match:
→ select vuota
→ nessun hint ambiguità
→ conferma abilitata

match generico semplice:
→ singleMatch valorizzato
→ nessun blocco
→ conferma abilitata

match presente + suggestion extension:
→ singleMatch valorizzato
→ create_suggestion_state genera candidate più specifica
→ requiresUserOverride = true
→ preview_analysis_state mostra warning mirato in Da verificare
→ container_association_suggestions mostra l’azione di creazione
→ conferma abilitata

Nota post G33:

button_input_confirm.Disabled non usa più matches.length > 1.
Nel binding storico G33 il ramo ambiguità usava `isAmbiguous` e la Select vuota. Il Click storico R01 eseguiva il gate ACTIVE.

Nota post G22:

Il caso match presente + suggestion extension non viene trattato come ambiguità bloccante.

G22 lasciò invariato il binding dell’epoca. La Draft usa il [Disabled T3](LOGOS_RETOOL_RUNTIME_REAL.md#guardie-dei-campi-t3), che include il compositore e il controllo dell’esito per contesto.

Il warning G22 deriva da:

- create_suggestion_state.data?.project?.requiresUserOverride
- create_suggestion_state.data?.entity?.requiresUserOverride

Non deriva più dal solo hasMoreSpecificMatches.

---

Caratteristiche:

✔ matching osservabile tramite state  
✔ select non ricalcolano matching  
✔ preview non usa detection locale come fonte decisionale  
✔ confirm guard basata su ambiguità non risolta  
✔ confirm guard Disabled allineata a isAmbiguous dopo G33
✔ auto-select nel nuovo evento solo per singleMatch ACTIVE; edit inizializzato con la FK originale  
✔ utente mantiene controllo  
✔ match state live in create/edit  

---

Non implementato:

- fuzzy matching
- alias system
- uso delle relazioni gerarchiche nelle decisioni di matching
- deduplicazione
- guided mode completa project/entity (distinta dai percorsi UI base di creazione già documentati e dall'Editor Base N16)
- ranking avanzato
- match engine separato come modulo autonomo

PROJECT_STATE

Ruolo:

fonte minima matching project.

Nel contratto N21, D1–D3 sono trattati dal matcher B1 con parole intere, normalizzazione NFD e frase numerica completa. Ai campi base si aggiungono `plausibleAlternatives` e `hasPlausibleAlternatives`. Per D4 la query Project UX aggiunge `prefixAlternatives` come uscita informativa, senza cambiare i candidati canonici.

Input:

- input_raw.value
- projects_list.data

Output:

- matches
- count
- hasMatch
- isAmbiguous
- singleMatch
- moreSpecificMatches
- hasMoreSpecificMatches

Comportamento:

- count = 1 → singleMatch valorizzato
- count > 1 → isAmbiguous true
- count = 0 → nessun match
- più specifici disponibili → hasMoreSpecificMatches true

Nota:

project_state non salva dati.
project_id viene salvato solo tramite select_project.value.

---

ENTITY_STATE

Ruolo:

fonte minima matching entity.

B1 introduce `plausibleAlternatives` e `hasPlausibleAlternatives` con le stesse regole di testo e numeri del Project. Il campo informativo dei prefissi è solo Project. Gli omonimi Entity mantengono i loro UUID.

Input:

- input_raw.value
- entities_list.data

Output:

- matches
- count
- hasMatch
- isAmbiguous
- singleMatch
- moreSpecificMatches
- hasMoreSpecificMatches

Comportamento:

- count = 1 → singleMatch valorizzato
- count > 1 → isAmbiguous true
- count = 0 → nessun match
- più specifici disponibili → hasMoreSpecificMatches true

Nota:

entity_state non salva dati.
entity_id viene salvato solo tramite select_entity.value.

---

SELECT_PROJECT

Data: `projects_list.data`, repertorio completo. Mapped options → Value: `item.id`. Il default B2/R01 restituisce `editing_event.data?.project_id || null` se `edit_mode.data === true`; altrimenti solo `analysis_snapshot.value?.project?.singleMatch.id` quando lo Stato del match è ACTIVE.

Mapped options → Disabled disabilita ogni opzione con `item.status !== "ACTIVE"` salvo stesso UUID dell’evento in edit. L’etichetta Project non cambia. `select_project.value` è la selezione ordinaria; IAR e confirm_event risolvono la FK finale con l’eventuale decisione INACTIVE, ricontrollata nel coordinatore.

---

SELECT_ENTITY

Data: `entities_list.data`, repertorio completo. Mapped options → Value: `item.id`. Default e Disabled seguono lo stesso contratto di Project usando `analysis_snapshot.value?.entity` e `editing_event.data?.entity_id`. Il match NULL/INACTIVE resta identificato da Entity e non viene preselezionato in un nuovo evento.

Mapped options → Label confronta `entity.name === item.name` sul repertorio completo. In caso di omonimia esatta mostra `nome · prefisso UUID` senza trattini. Parte da otto caratteri e allunga finché il prefisso distingue l’opzione dalle altre, nei limiti del suo UUID. In assenza di omonimi o UUID usa il solo nome. `select_entity.value` resta l’UUID originale.

Il default storico e l’eccezione Disabled restano propri delle Select ordinarie; Q2 usa separatamente la proiezione canonica e le Select INACTIVE inline. Nessun nuovo filtro nelle GET anagrafiche, nessuna ricerca manuale INACTIVE. Le configurazioni finali Q2 in appendice usano analysis_snapshot per il default e il Toggle per Hidden.

------------------------------------------------
CREATE SUGGESTION FLOW — FIRST CONTROLLED LEVEL
------------------------------------------------

Il ramo N21 risolve l’eventuale record scelto col valore UUID, poi usa `singleMatch` come alternativa. I risultati del matching, compreso il prefisso informativo Project, hanno precedenza sulla suggestion. `container_association_suggestions` e i draft dei form consumano `shouldSuggestCreate`, `candidateName` e `draftName`; la Preview usa `requiresUserOverride` solo per l’avviso G22. Il flusso che scrive l’anagrafica rimane quello canonico N18.

Eseguito tramite:

create_suggestion_state

Consumatori:

- container_association_suggestions
- create_suggestion_hint
- btn_open_project_create
- btn_open_entity_create
- input_new_project_name
- input_new_entity_name
- btn_create_project_inline
- btn_create_entity_inline
- bottone Ignora globale

Input usati:

- input_raw.value
- project_state.data
- entity_state.data
- projects_list.data
- entities_list.data
- select_project.value
- select_entity.value

Output logico:

create_suggestion_state espone:

- project.noMatch
- project.shouldShowNoMatchHint
- project.shouldSuggestCreate
- project.candidateName
- project.draftName
- project.baseName
- entity.noMatch
- entity.shouldShowNoMatchHint
- entity.shouldSuggestCreate
- entity.candidateName
- entity.draftName
- entity.baseName
- project.requiresUserOverride
- entity.requiresUserOverride

Principi:

- suggestion ≠ decisione
- suggestion ≠ salvataggio
- creazione solo previa conferma utente
- evento non salvato automaticamente dopo creazione project/entity
- project/entity mancanti non bloccano Conferma
- project/entity ambigui bloccano Conferma se non risolti manualmente
- match generici con suggerimenti più specifici restano warning non bloccanti
- project/entity ambigui non permettono nuova creazione
- una sola creazione guidata aperta alla volta
- raw_input resta invariato

Nota post G22:

requiresUserOverride viene esposto quando:

- esiste un singleMatch già selezionabile
- l’input contiene una candidate più specifica non ancora presente
- la candidate è una extension del match base
- non esiste ambiguità reale

requiresUserOverride:

- non salva dati
- non crea project/entity
- non cambia select_project / select_entity
- non disabilita Conferma
- non modifica button_input_confirm
- non modifica payload

Serve solo a permettere a preview_analysis_state di mostrare un warning decisionale mirato.

---

PROJECT CREATE SUGGESTION

Comportamento:

- se input contiene un project base esistente più possibile estensione specifica
- e non c’è ambiguità
- e la candidate non esiste già
- allora viene proposta creazione project inline

Esempio:

villa sierri 15 sopralluogo
→ base project = Villa
→ candidate project = Villa Sierri 15

Flow:

1. utente apre Crea progetto; il Nome può essere precompilato dalla suggestion
2. utente conferma Nome e sceglie una Tipologia valida nel Select inline
3. btn_create_project_inline chiama page1.create_anagrafica con anagKind, anagName e anagType
4. la procedura valida input e snapshot completo, blocca omonimie e verifica la rappresentazione della POST insert_project con status ACTIVE
5. se la creazione è confermata, il form viene chiuso e Nome/Tipologia azzerati anche se il refresh fallisce
6. soltanto con refresh coerente project_state viene ricalcolato prima di assegnare il nuovo UUID a select_project
7. create_suggestion_state viene ricalcolato e il feedback distingue CREATED da CREATED_REFRESH_FAILED
8. evento NON salvato automaticamente; refresh fallito non autorizza una nuova POST

Per guardie, ordine esatto e rami di errore vedere il contratto N18 in apertura di Architecture.

Le sequenze G22 seguenti sono esempi storici pre-N21. Nel caso N21 con varianti Villa Sierri già presenti, valgono alternative e ambiguità canoniche.

Nota post G22:

Il caso:

20 euro villa sierri
→ select_project = Villa
→ suggestion: possibile nuovo progetto Villa Sierri
→ Conferma attiva

è stato risolto in G22 senza modificare il save flow.

Classificazione:

match presente + suggestion extension

Comportamento finale:

- create_suggestion_state.project.requiresUserOverride = true
- preview_analysis_state mostra warning mirato in Da verificare
- create_suggestion_hint mostra solo la suggestion operativa
- select_project resta valorizzata
- Conferma resta attiva
- suggestion ignorata non blocca salvataggio

Il caso non richiede G10A.

---

ENTITY CREATE SUGGESTION

Comportamento:

- se entity no-match reale
- e non c’è ambiguità
- e non esiste una entity selezionata
- allora viene proposta creazione entity inline

Flow:

1. utente apre Crea entità; il Nome può essere precompilato dalla suggestion
2. utente conferma Nome e sceglie una Tipologia valida nel Select inline
3. btn_create_entity_inline chiama page1.create_anagrafica con anagKind, anagName e anagType
4. la procedura valida input e snapshot completo, blocca omonimie e verifica la rappresentazione della POST insert_entity con status ACTIVE
5. se la creazione è confermata, il form viene chiuso e Nome/Tipologia azzerati anche se il refresh fallisce
6. soltanto con refresh coerente viene assegnato il nuovo UUID a select_entity; entity_state non è richiamato esplicitamente
7. create_suggestion_state viene ricalcolato e il feedback distingue CREATED da CREATED_REFRESH_FAILED
8. evento NON salvato automaticamente; refresh fallito non autorizza una nuova POST

Per guardie, ordine esatto e rami di errore vedere il contratto N18 in apertura di Architecture.

---

ENTITY AUTOFILL CONTROLLED MINIMAL

Per entity è disponibile un autofill minimale controllato.

Regole:

- non crea automaticamente entità
- non seleziona automaticamente entità
- non modifica DB
- non modifica raw_input
- precompila solo input_new_entity_name quando la candidate è sicura

Candidate consentite solo se:

- entity no-match reale
- entity non ambigua
- nessuna entity già selezionata
- testo residuo pulito
- presenza di prefisso entity forte

Prefissi ammessi:

- referente
- tecnico
- cliente
- fornitore
- operaio
- collaboratore
- contatto
- responsabile
- muratore
- idraulico
- elettricista
- geometra
- architetto

Esempio positivo:

villa sierri 15 sopralluogo referente kappa
→ input_new_entity_name = Referente Kappa

Esempio negativo:

acquisto 50 euro materiale nuovo
→ input_new_entity_name vuoto

---

IGNORE GLOBALE

Un solo bottone Ignora globale è visibile nello stato chiuso del container.

Comportamento:

- chiude project_create_inline_open
- chiude entity_create_inline_open
- imposta project_create_suggestion_dismissed = true
- imposta entity_create_suggestion_dismissed = true
- svuota input_new_project_name
- svuota input_new_entity_name
- non modifica input_raw
- non modifica select_project
- non modifica select_entity
- non blocca Conferma

---

ANNULLA MICRO-EDITOR

Annulla project:

- chiude micro-editor project
- ignora solo la proposta project corrente
- non cancella il match base già riconosciuto
- non cancella select_project

Annulla entity:

- chiude micro-editor entity
- ignora proposta entity corrente
- svuota input_new_entity_name
- non modifica raw_input
- non modifica project

---

DUPLICATE GUARD

In N18 il Disabled dei quattro Crea verifica Nome, Tipologia, stato di esecuzione e guardie del percorso; la protezione dalle omonimie prima della POST appartiene a page1.create_anagrafica, mediante snapshot qualificato, non alla sola lista UI. La precedente descrizione del Disabled come controllo sufficiente sui nomi di projects_list/entities_list era riferita alla baseline pre-N18. Il preflight blocca il duplicato normalizzato, ma non rende atomica la concorrenza fra creatori. Dettagli, codici e limiti nel contratto N18 di Architecture.

------------------------------------------------
COMMAND INTENT FLOW — CREATE PROJECT / ENTITY
------------------------------------------------

Eseguito tramite:

command_intent_state

Consumatori:

- container_command_intent
- txt_command_intent_loading
- txt_command_intent_title
- txt_command_intent_description
- txt_command_edit_steps
- divider_command_intent_main
- txt_command_intent_summary
- input_command_project_name
- input_command_entity_name
- btn_command_create_project
- btn_command_create_entity
- btn_command_go_events
- txt_command_intent_notice
- txt_command_intent_guide_notice

Input usati:

- input_home.value
- input_raw.value
- projects_list.data
- entities_list.data

Output logico:

command_intent_state espone:

- isCommand
- isPureCommand
- commandFamily
- commandType
  - include edit_generic_help per modifica / correggi / cambia
- targetType
- candidateName
- existingId
- needsCompletion
- canExecute
- guideMessage
- rawInput

Principi:

- command intent ≠ evento ordinario
- command intent ≠ salvataggio automatico
- command intent ≠ parser amount/unit/date
- command intent ≠ matching engine
- command intent ≠ create_suggestion_state
- command intent ≠ edit flow automatico
- project/entity da command vengono creati solo previa conferma utente
- comandi puri non salvano eventi
- insert_project / insert_entity restano le query operative
- ui_visibility_mode può anticipare visivamente il flow command
- input_analysis_result mostra/nasconde il container command per gli Hidden migrati
- ui_visibility_state resta presente solo come residuo tecnico deprecabile / rollback, non come fonte canonica degli Hidden principali migrati
- command_intent_state resta la fonte funzionale del command
- select_project / select_entity restano decisione finale per eventi ordinari
- modifica / correggi / cambia sono command guide non operative
- questi alias non salvano eventi
- questi alias non aprono edit flow automatico
- durante edit mode, command riconosciuti non devono diventare update_event

---

COMANDO GENERICO

Input:

crea
aggiungi
inserisci
nuovo
nuova

Comportamento:

- mostra guida con esempi
- non mostra Sintesi evento
- non mostra Dati evento
- non salva eventi

---

CREATE PROJECT INCOMPLETO

Input:

crea progetto

Comportamento:

- mostra input_command_project_name
- bottone Crea progetto disabilitato finché il nome è vuoto
- non salva eventi

---

CREATE PROJECT COMPLETO

Input:

crea progetto Villa Nuova
aggiungi progetto Villa Nuova
inserisci progetto Villa Nuova
nuovo progetto Villa Nuova

Comportamento:

- mostra riepilogo progetto
- mostra btn_command_create_project
- crea project solo dopo click utente
- riusa insert_project esistente
- non salva eventi

---

CREATE ENTITY INCOMPLETO

Input:

crea entità

Comportamento:

- mostra input_command_entity_name
- bottone Crea entità disabilitato finché il nome è vuoto
- non salva eventi

---

CREATE ENTITY COMPLETO

Input:

crea entità Patrizio
aggiungi entità Referente Kappa
inserisci entità Marco Parisi
nuova entità Marco Parisi

Comportamento:

- mostra riepilogo entità
- mostra btn_command_create_entity
- crea entity solo dopo click utente
- riusa insert_entity esistente
- non salva eventi

---

ELEMENTO GIÀ PRESENTE

Input:

crea progetto villa

se Villa esiste già.

Comportamento:

- mostra Elemento già presente
- nessun bottone crea
- nessuna duplicazione
- nessun evento salvato
- guida l’utente a usare il dato esistente o un nome più specifico

---

GUIDA MODIFICA EVENTO

Input:

modifica evento
correggi evento
cambia evento
come modifico evento
devo modificare evento

Guida generica post Input Context Consistency:

modifica
correggi
cambia

→ riconosciuti come edit_generic_help
→ guida generica non operativa
→ non salvano eventi
→ non aprono edit flow automatico
→ non modificano record

Comportamento:

- mostra guida con step
- mostra btn_command_go_events
- non modifica record
- non apre edit flow automatico
- non salva eventi

Comportamento per edit_generic_help:

- mostra container_command_intent in create flow
- mostra descrizione guidata tramite txt_command_intent_description
- non mostra Sintesi evento
- non mostra Dati evento
- non mostra Conferma evento
- non salva eventi

---

AZIONI COMMAND

btn_command_create_project:

- ricava il Nome normalizzato da candidateName oppure input_command_project_name e richiede canExecute === true
- usa select_command_project_type e chiama page1.create_anagrafica con additionalScope anagKind/anagName/anagType
- la procedura comune esegue preflight, insert_project, verifica riga e refresh; un esito non confermato ferma il percorso
- a creazione confermata resetta input command/suggestion, tutti i quattro Select Tipologia, input principali e Select evento; non precompila il vecchio input_new_project_name come passaggio alla POST
- prepara feedback_mode = project_created e feedback_summary prima di mostrare il container; micro-tick 0 e ritorno Home dopo 1800 ms
- con refresh fallito il cleanup e il routing restano eseguiti, ma il testo segnala l'elenco da ricaricare; nessun evento salvato
- sequenza e differenze esatte nel contratto N18 in apertura di Architecture

Timing feedback post UI Readiness:

- prepara nextFeedbackState
- await ui_state.setValue(nextFeedbackState)
- micro-tick setTimeout 0
- mostra container_feedback

btn_command_create_entity:

- ricava il Nome normalizzato da candidateName oppure input_command_entity_name e richiede canExecute === true
- usa select_command_entity_type e chiama page1.create_anagrafica con additionalScope anagKind/anagName/anagType
- la procedura comune esegue preflight, insert_entity, verifica riga e refresh; un esito non confermato ferma il percorso
- a creazione confermata resetta input command/suggestion, tutti i quattro Select Tipologia, input principali e Select evento; non precompila il vecchio input_new_entity_name come passaggio alla POST
- prepara feedback_mode = entity_created e feedback_summary prima di mostrare il container; micro-tick 0 e ritorno Home dopo 1800 ms
- con refresh fallito il cleanup e il routing restano eseguiti, ma il testo segnala l'elenco da ricaricare; nessun evento salvato
- sequenza e differenze esatte nel contratto N18 in apertura di Architecture

btn_command_go_events:

- resetta input command
- refresh events_new
- apre container_events_list
- non modifica eventi
- non crea eventi

Regola edit mode:

btn_command_create_project e btn_command_create_entity non devono essere usati come azioni operative durante edit mode.

Nel risultato finale del nodo Input Context Consistency, input_analysis_result resta rollbackato alla base stabile.
Quindi in edit mode il container command non diventa operativo.

Se l’utente scrive un command riconosciuto durante edit mode e preme Conferma evento,
`button_input_confirm` delega `begin`; `confirm_event` confronta il comando dello snapshot corrente con il testo normalizzato e interrompe la conferma prima di qualsiasi mutazione.

Comportamento:

- nessun insert_project
- nessun insert_entity
- nessun update_event
- edit_mode resta attivo
- l’utente può correggere input o premere Annulla modifica

------------------------------------------------
TYPE CLASSIFICATION BASE
------------------------------------------------

Componente:

select1

Stato:

✔ implementata

Ruolo:

classificare l’evento in modo minimo, prudente e correggibile dall’utente.

Valori reali disponibili:

- Evento
- Tempo
- Spesa
- Incasso

------------------------------------------------
LOGICA STORICA ANTERIORE A M06
------------------------------------------------

Fonte primaria per Tempo:

ui_state.parsed.unit

Regola:

parsed.unit = "minuti"
→ Tempo

Motivo:

dopo Duration Normalization tutte le durate certe ore/minuti vengono salvate come:

amount = totale minuti
unit = minuti

Esempi:

2h30 rendering
→ parsed.amount = 150
→ parsed.unit = minuti
→ select1 = Tempo

1 ora lavoro
→ parsed.amount = 60
→ parsed.unit = minuti
→ select1 = Tempo

18min test
→ parsed.amount = 18
→ parsed.unit = minuti
→ select1 = Tempo

---

SPESA:

Regola:

Storico precedente a M06 — euro + keyword controllate di uscita
→ Spesa

Keyword base:

- spesa
- acquisto
- acquistato
- comprato
- pagato
- pagamento
- costo
- costi
- uscita
- acconto dato
- acconto versato
- saldo pagato
- saldo versato

Esempi:

20 euro spesa materiale
→ select1 = Spesa

20 euro acquisto materiale
→ select1 = Spesa

20 euro pagato materiale
→ select1 = Spesa

20 euro acconto dato
→ select1 = Spesa

---

INCASSO:

Regola:

euro + keyword controllate di entrata
→ Incasso

Keyword base:

- incasso
- incassato
- entrata
- vendita
- venduto
- pagamento ricevuto
- acconto ricevuto
- saldo ricevuto

Esempi:

20 euro incasso cliente
→ select1 = Incasso

20 euro vendita cucciolo
→ select1 = Incasso

20 euro acconto ricevuto
→ select1 = Incasso

20 euro pagamento ricevuto
→ select1 = Incasso

---

EVENTO / FALLBACK PRUDENTE:

Regola:

euro senza direzione chiara
→ Evento

segnali economici contrastanti
→ Evento

nessuna unit significativa
→ Evento

Esempi:

20 euro materiale
→ select1 = Evento

20 euro acconto
→ select1 = Evento

20 euro spesa incasso
→ select1 = Evento

materiale ricevuto 20 euro
→ select1 = Evento

saldo 20 euro
→ select1 = Evento

villa 2 mario
→ select1 = Evento

2 giorni rendering
→ select1 = Evento

4 aprile benzina 50 euro alfie allevamento aspri
→ select1 = Evento

Nota:

"benzina" non viene classificata automaticamente come Spesa.
È una parola di dominio, non una direzione contabile esplicita.

------------------------------------------------
CODICE RUNTIME select1 — DEFAULT VALUE
------------------------------------------------

{{
(() => {
  const text = (input_raw.value || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "");

  const parsed = ui_state.value?.parsed || {};
  const parsedUnit = String(parsed.unit || "").toLowerCase();

  if (parsedUnit === "minuti") {
    return "Tempo";
  }

  const hasEuro =
    parsedUnit === "euro" ||
    /€|\beuro\b|\beur\b/.test(text);

  const isIncasso =
    /\bincasso\b/.test(text) ||
    /\bincassato\b/.test(text) ||
    /\bentrata\b/.test(text) ||
    /\bvendita\b/.test(text) ||
    /\bvenduto\b/.test(text) ||
    /\bpagamento ricevuto\b/.test(text) ||
    /\bacconto ricevuto\b/.test(text) ||
    /\bsaldo ricevuto\b/.test(text);

  const isSpesa =
    /\bspesa\b/.test(text) ||
    /\bacquisto\b/.test(text) ||
    /\bacquistato\b/.test(text) ||
    /\bcomprato\b/.test(text) ||
    /\bpagato\b/.test(text) ||
    /\bpagamento\b/.test(text) ||
    /\bcosto\b/.test(text) ||
    /\bcosti\b/.test(text) ||
    /\buscita\b/.test(text) ||
    /\bacconto dato\b/.test(text) ||
    /\bacconto versato\b/.test(text) ||
    /\bsaldo pagato\b/.test(text) ||
    /\bsaldo versato\b/.test(text);

  if (isIncasso && isSpesa) {
    return "Evento";
  }

  if (isIncasso) {
    return "Incasso";
  }

  if (isSpesa) {
    return "Spesa";
  }

  if (hasEuro) {
    return "Evento";
  }

  return "Evento";
})()
}}

------------------------------------------------
CONTROLLO UTENTE
------------------------------------------------

La classificazione automatica è base.

L’utente può sempre modificare manualmente select1.

La scelta manuale prevale sul default automatico
e viene salvata in events.type.

Validato:

20 euro materiale
→ default Evento
→ utente seleziona Spesa
→ DB: type Spesa

20 euro materiale
→ default Evento
→ utente seleziona Incasso
→ DB: type Incasso

------------------------------------------------
PERSISTENZA TYPE
------------------------------------------------

Catena runtime:

`select1.value` → `payload.type` nel coordinatore → ramo di salvataggio che scrive contenuto → `events.type`

Insert:

✔ salva type

Update:

✔ aggiorna type

Esempi DB validati:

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

------------------------------------------------
LIMITI TYPE
------------------------------------------------

Non implementato:

- classificazione economica avanzata
- dizionario esteso keyword
- parole di dominio automatiche
- amount firmato
- direction field
- report/KPI
- retro-normalizzazione eventi storici

Nota:

type è ora persistito come classificazione base,
ma non abilita ancora automaticamente reportistica o KPI.

LABEL (RUNTIME)

Eseguito in:

sintesi (preview)

Caratteristiche:

✔ generata runtime
✔ non persistita
✔ non esiste come layer separato
✔ derivata da raw_input
✔ utile per UX
✔ allineata ai casi normalizzati principali


Operazioni:

rimozione amount + unit già rappresentati dal value
rimozione date già parse
normalizzazione spazi
preservazione numeri semantici
compound token
gestione unità compatte
rimozione durate composte già normalizzate
rimozione residui “e/ed” dopo cleaning durata
label leggibile

Aggiornamenti Preview Alignment Base:

✔ euro separati / compatti rimossi dalla label  
✔ ore separate / compatte rimosse dalla label  
✔ minuti separati / compatti rimossi dalla label  
✔ bug "minuti" → "uti" risolto  
✔ "villa 2" preservato  
✔ data separata dalla descrizione  
✔ durate composte rimosse dalla label dopo Duration Normalization  
✔ forme compatte tipo 2h30 rimosse dalla label  
✔ residui congiunzione “e/ed” rimossi  
✔ bug duplicazione €500 risolto  
✔ gestione € prima del numero corretta  

Nota:

✔ utile per UX
✔ non modifica DB
✔ non è fonte dati strutturata
✔ non modifica ui_state.parsed

⚠ parte della logica preview
⚠ non riutilizzabile come modulo
⚠ non isolata
⚠ preview non ancora view pura

PREVIEW (SINTESI)

Nota canonica:

La fonte completa per Sintesi, preview, hint, warning,
highlight, label visuali e micro-copy è:

- 06_LOGOS_View_Preview_System

Questo documento conserva il wiring Retool reale:

- sintesi
- preview_analysis_state
- input_analysis_result
- fonti lette dalla preview
- relazione con componenti e Hidden Retool

Regola:

Retool Architecture documenta collegamento e componenti.
View Preview System documenta comportamento visuale e semantico della preview.

Ruolo:

mostrare interpretazione sistema
aiutare l’utente prima del salvataggio
visualizzare amount/unit/type/label/project/entity/hint

Input usati:

input_raw.value
analysis_snapshot.parsed (il mirror ui_state.parsed non è il risultato autorevole consumato separatamente)
select_project.value
select_entity.value
projects_list.data
entities_list.data
analysis_snapshot.value?.project
analysis_snapshot.value?.entity
select1.value
preview_analysis_state.value per hint/status/missing association
input_analysis_result.value per associazioni/readiness e le due Select inline per rappresentare le scelte contestuali
ui_visibility_state resta helper fisico legacy; non è fonte del contenuto corrente di Sintesi

Nota:

select1.value viene usato per type.
La preview può mostrare/supportare il type,
ma la persistenza avviene tramite button_input_confirm.

Output:

labelStyled
typeBadge
hint

Caratteristiche:

✔ non blocca input
✔ non salva dati
✔ supporta correzione utente
✔ mostra dati principali
Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
✔ visualizza amount/unit in formato italiano
✔ visualizza durata normalizzata in forma umana
✔ mostra valore tecnico normalizzato come hint
✔ segnala giorni/settimane come durata ambigua
✔ separa correttamente data e descrizione
✔ applica label cleaning sui casi normalizzati
✔ highlight locale reso unit-safe
✔ legge project_state/entity_state per matching project/entity  
✔ hint ambiguità matching alimentati da isAmbiguous  
✔ hint match più specifici alimentati da hasMoreSpecificMatches  
✔ highlight project/entity alimentato da matches  
✔ detection locale preview non più fonte decisionale matching  

⚠ contiene logiche di trasformazione
⚠ contiene label cleaning
⚠ contiene hint logic
⚠ non è ancora view pura
⚠ utilizza fonti multiple
⚠ preview resta layer ibrido
✔ visibilità della Sintesi governata da input_analysis_result.readiness.canShowEventPreview
✔ hint/status principali alimentati da preview_analysis_state
✔ Sintesi nascosta durante command intent puro
✔ Sintesi non viene più usata per mostrare input command

VALUE BUILDER:

Il value builder costruisce la rappresentazione visuale del dato normalizzato.

Funzioni runtime introdotte:

formatAmountIT
formatUnitIT
formatDurationHumanIT
formatDurationMinutesIT

Comportamento:

- euro → simbolo €
La Sintesi M06 mostra il testo integrale, l’anno e la misura risolta. Per gli euro usa la virgola, almeno due decimali e le ulteriori cifre significative del valore, senza separatore delle migliaia. Esempi validi sono 1500,50 € e 12,3456 €. Una durata di 150 minuti appare come 150 minuti.
- nessun separatore delle migliaia nel valore mostrato
- durate canoniche in minuti interi
- virgola italiana nei decimali
- singolare/plurale unit gestito

Esempi:

1500 euro materiale
→ 1.500,00 € • materiale

1.500,50 euro materiale
Esempio storico della Sintesi precedente a M06 — → 1.500,50 € • materiale

1ora lavoro
→ 1 ora • lavoro
→ Normalizzato: 60 minuti

18min test
→ 18 minuti • test

2,7 ore sviluppo sistema aspri
→ 2 ore 42 minuti • sviluppo sistema aspri
→ Normalizzato: 162 minuti

1 ora e 15 minuti sopralluogo
→ 1 ora 15 minuti • sopralluogo
→ Normalizzato: 75 minuti

2h30 rendering
Esempio storico della Sintesi precedente a M06 — → 2 ore 30 minuti • rendering
→ Normalizzato: 150 minuti

2 giorni rendering
→ 2 giorni rendering
→ Durata ambigua: specifica ore/minuti per salvarla come tempo analizzabile

REGOLA CRITICA:

La formattazione italiana è solo visuale.

Il dato interno resta numerico.

Esempio:

input:
1.500,50 euro

ui_state.parsed.amount:
1500.5

ui_state.parsed.unit:
euro

preview:
Esempio storico della Sintesi precedente a M06 — 1.500,50 €

DB:
amount 1500.5
unit euro

REGOLA DURATION:

Per le durate certe il dato interno viene salvato in minuti.

Esempio:

input:
2h30 rendering

ui_state.parsed.amount:
150

ui_state.parsed.unit:
minuti

preview:
Esempio storico della Sintesi precedente a M06 — 2 ore 30 minuti • rendering

hint:
Normalizzato: 150 minuti

DB:
amount 150
unit minuti
raw_input 2h30 rendering

REGOLA TYPE:

Per l’input ordinario il risolutore M06 verifica il tipo scelto in select1. La direzione del rimborso guidato deriva dalla fonte nel database.

Esempio:

input:
2h30 rendering

ui_state.parsed.amount:
150

ui_state.parsed.unit:
minuti

select1:
Tempo

DB:
type Tempo
amount 150
unit minuti
raw_input 2h30 rendering

REGOLA MATCHING:

Il matching project/entity è determinato da project_state/entity_state.

La preview legge il match state per:

- hint ambiguità
- hint match più specifici
- highlight project/entity

La preview non decide project/entity
e non è fonte di salvataggio.

Esempio:

villa 2 mario
→ project_state.singleMatch = Villa 2
→ entity_state.singleMatch = Mario
→ preview evidenzia villa 2 e mario
→ DB riceve le FK risolte da confirm_event: selezione ordinaria/storica oppure candidato INACTIVE con decisione esplicita; mai dal renderer

REGOLA PREVIEW_ANALYSIS_STATE:

preview_analysis_state prepara hint/status/missing association della Sintesi.

La Sintesi resta responsabile del rendering HTML finale,
ma non deve duplicare la logica hint/status già esposta da preview_analysis_state.

REGOLA INPUT_ANALYSIS_RESULT:

input_analysis_result legge preview_analysis_state
e decide la readiness/visibility parziale della UI.

input_analysis_result non modifica il contenuto salvabile.

Nota post Visibility Migration Completion:

input_analysis_result non legge più ui_visibility_state.
La Sintesi non dipende più da ui_visibility_state per la visibility principale.

Residuo semantico rilevato nei test:

2h30 rendering lavoro
→ durata riconosciuta correttamente
→ type Tempo corretto
→ amount 150 / unit minuti corretti
→ Dati evento mostra ancora label “Importo” per valore durata

Questo è un problema di label visuale,
non di parser, normalization o save flow.

Nodo futuro candidato:

PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT

DATE DISPLAY:

La data viene formattata in forma breve:

YYYY-MM-DD → d mese breve

Esempi:

2026-04-06 → 6 apr
2026-04-04 → 4 apr

La data viene separata dalla descrizione anche quando non esiste amount/unit.

Esempio:

6/4/26 inseminazione alfie
→ 6 apr • inseminazione alfie

HIGHLIGHT UNIT-SAFE:

È stato introdotto un filtro locale per evitare che unità tecniche vengano evidenziate come match.

Token esclusi:

ora
ore
h
min
minuto
minuti
euro
eur
giorno
giorni
settimana
settimane
giornata
giornate

Funzioni runtime:

previewStopTokens
getPreviewTokens

Risultato:

2 ore sopralluogo villa 2
→ "ore" non viene più colorato impropriamente

Nota:

il filtro token tecnici resta utile per evitare highlight impropri.

Dopo Match Engine Unification First Controlled Level,
l’highlight project/entity legge i matches da:

- project_state.data.matches
- entity_state.data.matches

La preview non usa più detection locale come fonte decisionale matching.

<a id="conferma-nella-draft"></a>

CONFIRM FLOW — DRAFT M06

[Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06) · [Instradamento M06](#instradamento-m06)

Il Click unico delega `confirm_event(begin)`. Hidden dipende dalla readiness. Disabled combina readiness, `isFetching`, validità dei token anagrafici e `t2_form.invalid`, oltre alla presenza della chiave in `t3_event_resolution`. Il coordinatore cattura contesto e riferimento atteso del NEW, conserva lock e guardie fino a riscontro e reset e invia al più una mutazione. Una rappresentazione REST vuota indica conflitto nel ramo ordinario. T3 confronta anche campi e coppie attese. A esito incerto mantenere l’input per riconciliazione. La precedente combinata R02 è fuori dal routing M06. La RPC di stato appartiene al percorso precedente. Per le decisioni della Draft vale [Eventi M10](#eventi-m10). L’idempotenza generale resta da qualificare.

Le descrizioni e gli estratti fino a «SALVATAGGIO ORDINARIO E CORRELAZIONE» conservano il flusso post-G33/R01 precedente al coordinatore Q2. [Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06)



EDIT MODE:

edit_mode = true → update_event
edit_mode = false → insert_event

VINCOLI:

✔ conferma bloccata se:

- input_raw vuoto
- project_state.data?.isAmbiguous = true e select_project vuoto
- entity_state.data?.isAmbiguous = true e select_entity vuoto

✔ conferma consentita se:

- match univoco
- nessun match
- match generico semplice
- match presente + suggestion extension con warning G22 non bloccante
- suggestion ignorata
- ambiguità risolta manualmente

✔ nessuna ambiguità non risolta consentita in insert/update

Nota post G33:

button_input_confirm.Disabled non usa più matches.length > 1 come criterio grezzo.
Nel binding storico G33 il ramo ambiguità usava `isAmbiguous` e la Select vuota. Il Click storico R01 eseguiva il gate ACTIVE.

Principio:

button_input_confirm NON esegue parsing.

Il parsing legacy è stato rimosso.

Fonte dati:

const parsed = ui_state.value?.parsed || {
  amount: null,
  unit: null,
  event_date: null
};

type viene letto da:

select1.value

Payload:

const payload = {
  raw_input: input_raw.value,
  type: select1.value || "Evento",
  amount: parsed.amount,
  unit: parsed.unit,
  event_date: parsed.event_date,
  project_id: select_project.value || null,
  entity_id: select_entity.value || null
};

Nota post G22:

button_input_confirm non legge requiresUserOverride come blocco.

requiresUserOverride non modifica:

- Hidden
- Disabled
- payload
- insert_event
- update_event
- save flow

Il caso match presente + suggestion extension resta confermabile.

Nota post Input Context Consistency:

button_input_confirm legge command_intent_state solo per una guard locale di sicurezza in edit mode.

Scopo:

evitare che un command riconosciuto venga salvato come modifica evento.

La guard non usa command_intent_state come fonte dati salvabile.
Non modifica payload.
Non modifica insert_event / update_event.
Non modifica button_input_confirm.Disabled.

Esempi bloccati in edit mode:

- modifica
- correggi
- cambia
- crea progetto test
- crea entità test

EDIT MODE COMMAND GUARD:

In edit mode, prima del no-op edit guard e prima di update_event,
button_input_confirm verifica se l’input corrente corrisponde a un command riconosciuto fresco.

Scopo:

- impedire update_event impropri
- impedire che alias generici diventino modifiche evento
- impedire che command strutturali scritti durante edit mode modifichino l’evento
- lasciare l’utente in edit mode

Campi / fonti lette:

- edit_mode.data
- input_raw.value
- command_intent_state.data?.isCommand
- command_intent_state.data?.rawInput

Logica:

- normalizza input_raw corrente
- normalizza command_intent_state.data.rawInput
- verifica che edit_mode sia true
- verifica che command_intent_state.data.isCommand sia true
- verifica che il rawInput del command sia coerente con l’input corrente
- se il command è fresco, mostra notifica warning e interrompe il confirm handler

Effetti:

- update_event non parte
- insert_event non è coinvolto
- insert_project non parte
- insert_entity non parte
- edit_mode resta true
- editing_event resta valorizzato
- payload non viene modificato
- button_input_confirm.Disabled non viene modificato

Codice runtime concettuale:

const normalizeCommandText = (value) => {
  return String(value || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\\u0300-\\u036f]/g, "")
    .replace(/\\s+/g, " ")
    .trim();
};

const currentInputForCommandGuard = normalizeCommandText(input_raw.value);
const commandRawForGuard = normalizeCommandText(command_intent_state.data?.rawInput);

const isFreshCommandInEditMode =
  wasEditMode === true &&
  command_intent_state.data?.isCommand === true &&
  currentInputForCommandGuard &&
  commandRawForGuard === currentInputForCommandGuard;

if (isFreshCommandInEditMode) {
  utils.showNotification({
    title: "Comando non disponibile durante la modifica",
    description: "Completa la modifica dell’evento oppure premi Annulla modifica prima di usare un comando.",
    notificationType: "warning"
  });

  return;
}

**Storico pre-Q2.** I campi esclusi in questa prova sono invece confrontati nel flusso M06.

NO-OP EDIT GUARD:

In edit mode, prima di eseguire update_event,
button_input_confirm verifica se i campi realmente modificabili dall’utente
sono rimasti invariati.

Campi confrontati:

- raw_input
- type
- project_id
- entity_id

Campi esclusi dal confronto:

- amount
- unit
- event_date

Motivo:

amount / unit / event_date sono derivati dal parser.
Una rielaborazione del parser non deve essere considerata modifica utente.

Comportamento:

se edit_mode = true
e raw_input / type / project_id / entity_id non cambiano:

- update_event NON viene eseguito
- updated_at NON viene aggiornato
- edit_mode viene chiuso
- editing_event viene azzerato
- input/select/ui_state.parsed vengono resettati
- la UI torna alla lista eventi

Risultato:

edit senza modifiche reali non produce falsa label “modificato”.

Disabled logic:

button_input_confirm non ricalcola parsing.
button_input_confirm non ricalcola matching.
button_input_confirm non gestisce command intent.
button_input_confirm.Hidden è migrato a input_analysis_result.readiness.canShowConfirm.

EDIT MODE COMMAND GUARD:

button_input_confirm contiene anche una guard locale runtime contro command freschi in edit mode.

Questa guard è separata da Disabled.

Motivo:

Disabled resta focalizzato sulle ambiguità project/entity.
La guard command/edit è una protezione contestuale del click handler.

Non modificare button_input_confirm.Disabled per gestire questo caso.

Stato attuale post G33:

- button_input_confirm.Hidden migrato
- button_input_confirm.Disabled resta guard funzionale autonoma
- button_input_confirm.Disabled legge solo project_state/entity_state isAmbiguous
- payload invariato
- insert_event / update_event invariati
- save readiness completa non centralizzata

Nodo completato:

BUTTON CONFIRM READINESS ALIGNMENT

I comandi puri riconosciuti da command_intent_state devono essere esclusi
dal save flow evento.
Il filtro visivo degli Hidden principali avviene tramite ui_visibility_mode + input_analysis_result.
ui_visibility_state resta solo residuo tecnico deprecabile.
La conferma funzionale resta separata in command_intent_state e button_input_confirm.

Per command intent:

- create project/entity usa btn_command_create_project / btn_command_create_entity
- guida modifica evento usa btn_command_go_events
- button_input_confirm resta dedicato agli eventi ordinari

Legge:

- input_raw.value
- project_state.data?.isAmbiguous
- entity_state.data?.isAmbiguous
- select_project.value
- select_entity.value

Decisione:

- ambiguità non risolta → blocco
- ambiguità risolta manualmente → conferma consentita
- nessun match → conferma consentita

Reset UI / Feedback:

button_input_confirm crea feedbackSummary prima del reset input/select.

ui_state viene aggiornato con:

{
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "success",
  view: "feedback",
  feedback_mode: null,
  feedback_text: feedbackText,
  feedback_project: feedbackProject,
  feedback_summary: feedbackSummary
}

container_home.setHidden(true)
container_input.setHidden(true)
container_events_list.setHidden(true)
container_feedback.setHidden(false)

Nota:

Per feedback da Command Intent:

- feedback_mode = project_created dopo btn_command_create_project
- feedback_mode = entity_created dopo btn_command_create_entity

Per feedback evento ordinario:

- feedback_mode = null / event_created

Regola:

Il feedback viene mostrato come ultimo stato UI visibile,
per evitare che input_home.setValue("") o altri handler di change sovrascrivano la vista.

Save / refresh / routing:

const wasEditMode = edit_mode.data;

Prima della costruzione del no-op edit guard,
button_input_confirm applica EDIT MODE COMMAND GUARD.

Se la guard intercetta un command riconosciuto durante edit mode:

- mostra notifica warning
- interrompe il click handler
- non costruisce salvataggio effettivo
- non esegue update_event
- non aggiorna events_new
- non resetta edit_mode
- non mostra feedback evento

const savePromise = wasEditMode
  ? update_event.trigger({ additionalScope: payload })
  : insert_event.trigger({ additionalScope: payload });

await savePromise;

await events_new.trigger();

if (wasEditMode) {
  window.__logos_edit_mode_value = false;
  await edit_mode.trigger();

  window.__logos_editing_event_value = null;
  await editing_event.trigger();
}

Routing post-save:

- insert reale → feedback 1800 ms → Home
- update reale → feedback 1800 ms → Lista eventi
- no-op edit → Lista eventi immediata, senza feedback, senza update_event

handle_event_success:

è stato eliminato come query legacy unused dopo Linting / Retool Query Safety Pass.

Decisione:

button_input_confirm centralizza feedback e routing post-save.
insert_event / update_event non devono avere success handler UI duplicati che cambiano view.

Risultati:

✔ parsing duplicato eliminato
✔ insert/update coerenti
✔ type salvato in insert/update
✔ feedback immediato
✔ lista aggiornata dopo salvataggio reale
✔ update visibile senza refresh pagina
✔ edit senza modifiche reali non esegue update_event
✔ updated_at non cambia su conferma senza modifiche
✔ label creato/modificato resta coerente
✔ edit_mode azzerato senza additionalScope { value }
✔ editing_event azzerato anche dopo update reale completato
✔ linting edit_mode / editing_event risolti
✔ feedback_summary introdotto
✔ feedback mobile stabilizzato
✔ handle_event_success eliminato come query legacy unused
✔ routing post-save contestuale
✔ insert → feedback → Home
✔ update → feedback → Lista eventi
✔ no-op edit → Lista eventi senza feedback

SALVATAGGIO ORDINARIO E CORRELAZIONE

In modifica del contenuto o in apertura da NEW si usa `t3_save_event`. Il solo riferimento senza altri delta usa `t2_set_event_reference`. `update_event` e `t2_patch_event` restano presenti ma esclusi dal percorso qualificato.

Il no-op in edit confronta testo, misura esatta, unità, data, Tipo, FK anagrafiche, intenzione di correlazione e coppie Event. Senza modifica e senza apertura di un’operazione termina senza mutazione e senza modificare `updated_at`. Dopo un salvataggio riuscito `confirm_event` esegue il riscontro previsto, quindi reset e routing passando da `events_new`. [Lifecycle](03_LOGOS_Event_Lifecycle.md#conferma-unica-e-salvataggio-t2)

**Prove storiche del ramo ordinario.** Le regressioni storiche di durata hanno salvato 105 e 150 minuti con stato NEW. La prova di Type Classification Base ha aggiornato a Tempo, 105 minuti e NEW, con aggiornamento di `raw_input` e `updated_at`. Le regressioni di parsing e di insert storiche restano qualificate nella madre [Input System](01_LOGOS_Input_System.md). Queste prove precedono T2.


BTN_EDIT — FLOW AGGIORNATO

In Home `btn_edit` preserva il contesto se l’esito T3 è irrisolto. All’ingresso consentito invalida epoch e consenso e pulisce la composizione e il pannello precedenti. Rilascia solo il pending verificato pertinente. Seleziona un NEW con UUID valido e riferimento presente, anche nullo, inizializza lo snapshot d’edit, ripristina input e FK storiche e avvia l’analisi correlata. L’attesa del solo debounce non attesta un’analisi completa. [Sorgente btn_edit](LOGOS_RETOOL_RUNTIME_REAL.md#handler-esistenti-modificati)
Le configurazioni Q2 e il [registro T2](LOGOS_RETOOL_RUNTIME_REAL.md#wiring-t2-retool) conservano gli handler delle fasi precedenti. La Draft usa il [registro T3](LOGOS_RETOOL_RUNTIME_REAL.md#cablaggio-corrente-t3).

INIZIO ESTRATTO STORICO EDIT PRE-Q2 — non applicabile senza raccordo F:
Il pulsante edit rilancia anche il match state.

Sequenza:

1. window.__logos_editing_event_value = item
2. editing_event.trigger()
3. window.__logos_edit_mode_value = true
4. edit_mode.trigger()
5. mostra container input
5A. forza container_events_list nascosto
5B. forza container_feedback nascosto
1. pulisce select_project / select_entity
2. carica item.raw_input in input_home e input_raw
3. rilancia:
   - parse_input_controlled
   - project_state
   - entity_state
4. ripristina project_id/entity_id salvati se presenti

Codice helper aggiornato:

```js
// salva evento in editing
window.__logos_editing_event_value = item;
await editing_event.trigger();

// attiva edit mode
window.__logos_edit_mode_value = true;
await edit_mode.trigger();
```
FINE ESTRATTO STORICO EDIT PRE-Q2.

Risultato:

✔ edit flow coerente con create flow  
✔ suggerimenti funzionano in modalità modifica  
✔ select/hint/confirm guard aggiornati anche in edit  
✔ dati salvati precedenti preservati se presenti  
✔ doppia visibilità input/lista dopo Annulla evitata

------------------------------------------------
CANCEL CONTESTUALE — CREATE / EDIT FLOW
------------------------------------------------

Componente:

pulsante cancel contestuale

Ruolo:

annullare input corrente oppure modifica evento,
senza salvare nulla.

Label dinamica:

- create/input mode → Torna alla home
- edit mode → Annulla modifica

Prima dei reset, cancel invalida sincronicamente analysis/consenso e cancella timer parse/edit 0/150; aggiorna analysis_revision e verifica il proprietario dopo gli await. Pulisce analysis e il mirror parsed insieme al contesto edit e ai valori previsti. Le navigazioni mantengono le invalidazioni esplicite dei rispettivi handler; la rimozione delle dodici chiusure visive legacy non le sostituisce. Per ordine ed effetti esatti valgono gli handler finali integrali in Architecture, non un nuovo reset generico.

Effetti UI del cancel create/input, dopo invalidazione:

1. cancella eventuale debounce pendente
2. cancella eventuale timer feedback pendente
3. esce da edit mode se necessario
4. azzera editing_event
5. resetta input_home
6. resetta input_raw
7. pulisce select_project
8. pulisce select_entity
9. pulisce select1
10. resetta ui_state.parsed
11. azzera feedback_text / feedback_project / feedback_summary
12. imposta ui_state.view = "home"
13. mostra container_home
14. nasconde container_input
15. nasconde container_feedback
16. nasconde container_events_list

Comportamento edit:

1. cancella eventuale debounce pendente
2. cancella eventuale timer feedback pendente
3. scrive window.__logos_edit_mode_value = false
4. rilancia edit_mode
5. scrive window.__logos_editing_event_value = null
6. rilancia editing_event
7. resetta input_home
8. resetta input_raw
9. pulisce select_project
10. pulisce select_entity
11. pulisce select1
12. resetta ui_state.parsed
13. azzera feedback_text / feedback_project / feedback_summary
14. imposta ui_state.view = "events"
15. nasconde container_input
16. nasconde container_home
17. nasconde container_feedback
18. mostra container_events_list

Risultato:

✔ create/input cancel torna Home
✔ edit cancel torna Lista eventi
✔ nessun insert_event
✔ nessun update_event
✔ updated_at invariato
✔ nav corretta dopo cancel
✔ edit_mode.data = false
✔ editing_event.data = null

Notice edit mode post Input Context Consistency:

Durante edit mode viene mostrato text_edit_mode_notice.

Contenuto standard:

Evento in modifica · Premi Annulla modifica per uscire.

Contenuto quando l’input corrente è un command riconosciuto fresco:

Comando rilevato · Premi Annulla modifica prima di usare comandi.

Scopo:

- chiarire che l’utente è ancora in modalità modifica
- spiegare perché scrivere un command non esegue azioni strutturali
- anticipare la guard di button_input_confirm
- evitare che l’utente si aspetti la creazione project/entity durante edit mode

Hidden:

{{ edit_mode.data !== true }}

Nota:

la notice è solo UX.
Non modifica eventi.
Non modifica command_intent_state.
Non modifica input_analysis_result.
Non modifica save flow.

Hidden:

{{ edit_mode.data !== true }}

Codice helper aggiornato:

```js
window.__logos_edit_mode_value = false;
await edit_mode.trigger();

window.__logos_editing_event_value = null;
await editing_event.trigger();
```

EVENTS_NEW

Tipo:

REST Query Supabase

Uso:

recupera eventi NEW
alimenta lista processing
mostra eventi modificabili

Query attuale:

events?select=*,t3_amount_exact:amount::text&status=eq.NEW&order=updated_at.desc.nullslast,created_at.desc

Ruolo nel flow:

Dopo insert/update:

await events_new.trigger()

Motivo:

evitare race condition tra save e refresh lista.

Lista eventi:

events_new alimenta list_events.

Dopo UX Cleanup, list_events usa un filtro client-side
basato su input_events_search.

La proiezione `t3_amount_exact` conserva l’importo esatto per il confronto all’apertura della scheda. [Query riletta](LOGOS_RETOOL_RUNTIME_REAL.md#m06-6)

La Data source di list_events filtra su:

- raw_input
- type
- status
- nome progetto
- nome entità

La ricerca è solo UX client-side:

- non modifica DB
- non modifica query Supabase
- non modifica status eventi
- non modifica insert/update

------------------------------------------------
LISTA EVENTI — SEARCH / FILTER / LABEL
------------------------------------------------

Componenti:

container_events_list
events_title
input_events_search
list_events

---

INPUT_EVENTS_SEARCH

Tipo:

Text Input

Ruolo:

filtrare rapidamente la lista eventi NEW.

Placeholder:

Cerca evento...

Comportamento:

- campo vuoto → lista completa
- testo inserito → filtro client-side

Ricerca su:

- item.raw_input
- item.type
- item.status
- nome progetto
- nome entità

Vincoli:

Nella prova storica events_new era invariato. M06 aggiunge la proiezione testuale dell’importo.
✔ nessuna modifica DB
✔ nessuna modifica insert/update
✔ nessuna modifica parser
✔ nessuna modifica matching
✔ nessuna modifica type/duration

UX Mobile Coherence Pass:

- search bar ridimensionata
- icona search monotona tramite add-on Retool
- font-size 16px per stabilità Safari iOS

------------------------------------------------
NAVIGATION DOCK
------------------------------------------------

Componente:

container_app_nav

Voci:

- Home
- Eventi
- Anagrafiche
- Dashboard

Stato Dashboard:

- presente come voce prevista
- disabilitata
- nessuna dashboard implementata
- nessun KPI anticipato

Comportamento:

Home vuota:

- nav visibile in basso

Input/Sintesi attiva:

- nav nascosta

Events list:

- nav visibile in alto

Anagrafiche:

- nav visibile

Feedback:

- nav nascosta

Hidden logic consolidata:

{{
  !(
    ui_state.value?.view === "events" ||
    ui_state.value?.view === "anagrafiche" ||
    (ui_state.value?.view === "home" && !input_home.value)
  )
}}

La nav è visibile solo quando serve come navigazione principale,
non durante inserimento attivo o feedback temporaneo.

Nota post UI Readiness:

la formula usa input_home.value, non input_raw.value,
per evitare flash della bottom bar durante la digitazione.

Decisione:

Navigation dock contestuale.
Non fixed/sticky.

Motivo:

- evitare sovrapposizioni mobile
- evitare instabilità Retool
- rendere la nav utile in lista eventi lunga
- non disturbare input/sintesi
- predisporre Dashboard senza implementarla

Pattern:

Navigation Dock Pattern
Future Section Placeholder Pattern

---

LIST_EVENTS

Tipo:

ListView

Data source:

events_new.data filtrato client-side tramite input_events_search.

Azioni disponibili:

- Modifica per il contenuto del NEW
- Approva apre la scheda per NEW → WRITTEN
- Scarta apre la scheda per NEW → ERROR definitivo

UX Mobile Coherence Pass (configurazione storica dei pulsanti prima di M10):

- card evento rese più leggibili
- pulsanti OK / No / Modifica rifiniti
- Icon add-ons Retool introdotti nei pulsanti
- navigation dock visibile in alto nella vista Events
- freccia indietro non più necessaria

---

## Eventi M10

**Classic · page1 · Draft.** La lista dei NEW mantiene Modifica e il salvataggio ordinario. La decisione sulla bozza e le operazioni sui definitivi passano da `m10_flow`. [Proprietà e sorgenti](LOGOS_RETOOL_RUNTIME_REAL.md#draft-m10) · [Significato delle azioni](03_LOGOS_Event_Lifecycle.md#rettifiche-m10)

| Ingresso | Stato e controlli | Trasporto |
| --- | --- | --- |
| `btn_written` / `btn_error` | Click con riga e azione WRITTEN o ERROR. Verifica pendenza T3, stato NEW, identità, campi della lista, valore testuale e formato dello snapshot. Se divergono aggiorna la lista e richiede una nuova lettura. | `m10_open_review`, poi `m10_finish_review` solo dopo conferma esplicita con lo stesso snapshot. |
| Archivio eventi | Registrati o Annullati. Cerca considera anche gli ID dei nomi corrispondenti. Continua dall’ultima radice solo con filtri invariati. Cursore scaduto o radici duplicate richiedono una nuova ricerca. | `m10_list_facts` e `m10_fact_detail`. Il dettaglio include originale, versione attuale, storico e rimborsi. |
| Scartati | Lettura ERROR separata, dettaglio senza ripristino. Incremento per offset di massimo 25 righe, la ventiseiesima segnala la pagina successiva. Il filtro testuale non è passato alla GET. | `m10_discarded` via REST. |
| Correggi, Annulla, Ripristina | Versione di testa e famiglia viste, azione, variazioni e motivo facoltativo. | `m10_revise`. |
| Registra rimborso | Solo dalla fonte disponibile. Confronto in decimillesimi interi con il residuo. Invia dati e famiglia vista, senza imporre direzione o Operation. | `m10_record_refund`. |
| Verifica esito | `m10_recover` richiama `check`. Una richiesta irrisolta non interrompe la verifica delle successive. | `m10_command_result` e rilettura dell’effetto. |

**Eventi conclusi** conserva il percorso T3 per WRITTEN ed ERROR e le relative partecipazioni. Non equivale alla vista efficace M10. Il selettore dell’Archivio e la lista delle bozze possono coesistere. Vedere [revisione UX R08](../00_FONDAMENTA_PROGETTO/00_PROJECT_Gap_Register.md#ux-eventi-r08).

### Conferma e riscontro

1. `m10_panel` governa elenco, dettaglio, storico, modifica, conferma e conflitto. In modifica il catalogo ruoli ha ambito Event. Il riepilogo conserva la proposta precedente per tornare indietro. Una correzione senza delta viene fermata. Il token della conferma identifica la richiesta. L’invio è ammesso da 700 a 120000 ms con token coincidente e salvataggio T3 risolto.
2. Le sette query PostgreSQL manuali di R05 usano `supabase_pg_t2`, parametri via `additionalScope` e un solo `result` testuale da decodificare. Gli ultimi tre comandi scriventi del [contratto SQL](05_LOGOS_Database_Schema.md#schema-m10) sono SELECT con effetti. R06.1 raccoglie anche `onSuccess` e `onFailure`. Il blocco in memoria della finestra non coordina due operatori.
3. Prima della mutazione R10 salva solo `req`, `id`, `kind`, `action` e, quando disponibile, `rev`. Usa `logos.page1.m10.pending.v2.<UUID>`, legge anche `logos.page1.m10.pending.v1` e la memoria della finestra, controlla forma e chiave e deduplica per UUID. Con pendenze visibili blocca le altre azioni del flusso.
4. Verifica famiglia di comando, UUID, destinatario e ricevuta. Per una decisione verifica esito e stato con `t3_read_event_exact`, poi aggiorna `events_new`. Per una revisione confronta radice, azione, versione attesa + 1 e testa riletta almeno a quella versione. Per un rimborso verifica la fonte e la presenza del figlio nella famiglia riletta.
5. A riscontro positivo azzera solo i riferimenti corrispondenti. Se la verifica non conferma e il comando ha restituito un rifiuto LOGOS riconosciuto, esclusa `request_collision`, libera quella pendenza e mostra il conflitto. In caso di incertezza conserva la richiesta senza reinvio. Il recupero percorre in sequenza le pendenze visibili. Ricaricare per acquisire i riferimenti aggiunti altrove.

LABEL DATA LISTA EVENTI

La lista eventi distingue:

- creato
- modificato

Regole:

- created_at / updated_at normalizzati in modo robusto
- date DB trattate coerentemente come UTC
- visualizzazione convertita Europe/Rome
- updated_at vicino a created_at non viene considerato modifica reale
- eventi mai modificati → creato
- eventi modificati realmente → modificato
- eventi modificati mostrano marcatore leggero

Esempio:

creato oggi • 13:02

✎ modificato oggi • 13:19

Nota:

La label lista eventi è UX/processing.
Non è preview.
Non viene persistita.
Non modifica DB.

QUERY — INVENTARIO STORICO PRE-N18 CON INTEGRAZIONE N16

Le liste seguenti conservano gli oggetti della baseline precedente e includono
le aggiunte N16. Per proprietà e handler dell'Editor vale «Snapshot precedente
N16 — contratto dell'Editor Base», acquisito dall'export; per le creazioni
vale «Creazione canonica Project / Entity — contratto tecnico N18».
Gli script storici degli altri flussi
non sono ricertificati integralmente dalla presente revisione.

PAGE1 — ANAGRAFICHE N16:

projects_duplicate_check_anag
entities_duplicate_check_anag
update_project_anag
update_entity_anag
save_snapshot_project_anag
save_snapshot_entity_anag

PAGE1 — STATE EDITOR N16:

state_edit_project_anag
state_edit_entity_anag

GLOBAL:

projects_list
entities_list

PAGE1 — INPUT / PARSING:

trigger_parse_debounced
parse_input_controlled
analysis_snapshot (transformer del bundle validato)

PAGE1 — DATA / MATCHING / SUGGESTION:

project_state
entity_state
create_suggestion_state
command_intent_state
ui_visibility_state (legacy/residuo deprecabile)
preview_analysis_state
input_analysis_result

command_intent_state:

query page-level Run JS Code.
Riconosce comandi puri e distingue input evento da comando strutturale.

Dopo Input Context Consistency riconosce anche:

- modifica
- correggi
- cambia

come guide generiche non operative con commandType edit_generic_help.

Non salva dati.
Non modifica DB.
Non modifica parser.
Non modifica matching.
Non sostituisce create_suggestion_state.

PAGE1 — EVENTI:

confirm_event (coordinatore unico)
insert_event
update_event (storica, esclusa dal salvataggio qualificato)
events_new
m10_flow per le decisioni e l’archivio della Draft
m10_open_review, m10_finish_review e m10_command_result per decisione e verifica
m10_list_facts, m10_fact_detail e m10_discarded per consultazione
m10_revise e m10_record_refund per revisioni e rimborsi
update_written e update_error conservate come query storiche
insert_project
insert_entity

PAGE1 — STATE / UI:

ui_state (analysis e mirror parsed)
analysis_revision
event_confirmation (stato condiviso conservato)
m10_panel per elenco, dettaglio, storico, proposta, conferma e conflitto
Riferimenti locali per richiesta e recupero tramite m10_recover. Vedi [conferma e riscontro](#conferma-e-riscontro).
edit_mode ed editing_event: query canoniche dello stato edit
edit_mode
focus_input_home
editing_event
project_create_inline_open
project_create_suggestion_dismissed
entity_create_inline_open
entity_create_suggestion_dismissed
ui_visibility_mode
preview_analysis_state
input_analysis_result

window.__logos_edit_mode_value
window.__logos_editing_event_value
window.__logosAnalysisEpoch / __logosAnalysisCurrentRequest / __logosAnalysisRequestSerial
window.__logosConsentEpoch / __logosPendingConsent / __logosConsumedConsent / __logosEventConfirmPending
window.__logosEditTimer0 / __logosEditTimer150 / __parseTimer
window.__logos_visibility_run_id è un riferimento storico di visibilità, non prova di completamento dell’analisi; valgono le guardie F del trigger e del coordinatore.

handle_event_success:

eliminato come query legacy unused dopo Linting / Retool Query Safety Pass.

La gestione feedback/routing del salvataggio evento è centralizzata in confirm_event; il normale pulsante delega soltanto begin.

PAGE1 — COMPONENTI UI RILEVANTI:

EVENTI M10

`btn_written`, `btn_error`, `m10_box`, `m10_open`, `m10_filter`, `m10_searchbox`, `m10_pick`, `m10_commit`, `m10_back`, `m10_close` e `m10_recover`. [Proprietà della Draft](LOGOS_RETOOL_RUNTIME_REAL.md#postimage-r10)

ANAGRAFICHE N16 (proprietà e collegamenti in «Snapshot precedente N16 — contratto dell’Editor Base»):

container_anagrafiche
Anagrafiche
table_projects_anag
table_entities_anag
btn_nav_anagrafiche
projects_container_title
entity_container_title
input_search_projects_anag
input_search_entities_anag
text_entity_detail_anag
text_project_detail_anag
btn_edit_project_anag
btn_edit_entity_anag
container_edit_project_anag
input_edit_project_name_anag
select_edit_project_type_anag
text_edit_project_status_anag
btn_cancel_project_anag
btn_save_project_anag
container_edit_entity_anag
input_edit_entity_name_anag
select_edit_entity_type_anag
text_edit_entity_status_anag
btn_cancel_entity_anag
btn_save_entity_anag

BASELINE DEGLI ALTRI FLUSSI:

select1
select_project
select_entity
btn_cancel_edit
input_events_search
list_events
container_association_suggestions
container_command_intent
txt_command_intent_loading
txt_command_intent_title
txt_command_intent_description
txt_command_edit_steps
divider_command_intent_main
txt_command_intent_summary
input_command_project_name
input_command_entity_name
btn_command_create_project
btn_command_create_entity
btn_command_go_events
txt_command_intent_notice
txt_command_intent_guide_notice
input_new_project_name
input_new_entity_name
btn_open_project_create
btn_open_entity_create
btn_create_project_inline
btn_create_entity_inline
bottone Ignora globale
btn_cancel_project_inline
btn_cancel_entity_create
container_app_nav
btn_nav_home
btn_nav_events
btn_nav_dashboard
btn_cancel_edit / pulsante cancel contestuale
text_input_analysis_loading
text_edit_mode_notice
sintesi
text_event_data_title
text_input_analysis_loading

Nota:

select1 è un componente UI Select di Retool,
non una query.
Il suo Default value contiene la logica Type Classification Base.
Il valore runtime select1.value alimenta payload.type.

Nota:

select_project e select_entity non ricalcolano più matching.
Leggono singleMatch da project_state/entity_state.

Nota:

create_suggestion_state non è fonte di salvataggio.
Serve a mostrare suggestion controllate, alimentare i micro-flow di creazione inline
ed esporre requiresUserOverride per i casi G22 di match presente + suggestion extension.

Nota:

preview_analysis_state è fonte read-only per hint/status della Sintesi.

Nota:

input_analysis_result è fonte read-only compositiva per readiness/visibility parziale.

Non costruisce né salva il payload; association/associationContext sono input controllati del builder unico in confirm_event.
Non salva dati.
Non sostituisce parser, matching, suggestion, command o select.

insert_project / insert_entity vengono eseguite solo da azione esplicita utente.

LEGACY / DEBITO:

eventuali residui parse_input non devono essere considerati fonte di verità se ancora presenti
typing_state è stato eliminato come query legacy unused
handle_event_success è stato eliminato come query legacy unused
fonte operativa parsing = parse_input_controlled
Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.

<a id="integrazione-supabase-della-draft"></a>

SUPABASE INTEGRAZIONE — DRAFT T2 E T3

Per i controlli isolati delle FK e la precedenza T3 vedere [Instradamento M06](#instradamento-m06).

La risorsa REST server-side `supabase_api_secure_test` gestisce `t2_lookup_events`, `t2_read_event` e i salvataggi ordinari. `events_new` espone `reference_id` per lo snapshot d’edit. Il catalogo è esplicito, paginato e distingue gli eventi ERROR. In T2 `supabase_pg_t2` legge il solo UUID dell’operazione e invoca le due RPC R03 o l’UPDATE R02. In T3 la stessa risorsa esegue le cinque funzioni dedicate e REST copre anche GET esatto e archivio. [Risorse e binding](LOGOS_RETOOL_RUNTIME_REAL.md#configurazione-effettiva-retool-m05t2)

| Intenzione | Query scrivente | Riscontro |
| --- | --- | --- |
| Nuovo evento ordinario | `insert_event` REST, riferimento omesso nel flusso senza correlazione | Rappresentazione dell’INSERT |
| Nuovo evento con legame esplicito verso operazione esistente | `insert_event` REST con riferimento | Rappresentazione con legame atteso |
| Solo contenuto di un NEW | `t3_save_event` | GET esatto e verifica dei ruoli |
| Apertura con primo evento, da nuovo input senza coppie | `t2_start_operation` PostgreSQL, RPC atomica R03 | GET evento e SELECT operazione |
| Solo legame di un NEW | `t2_set_event_reference` PostgreSQL, RPC R03 con atteso NULL-safe | GET evento |
| Contenuto e legame di un NEW | `t3_save_event` | GET esatto e verifica dei ruoli |
| Coppie modificate, apertura da NEW, ruoli in apertura o insert a rischio di perdita di precisione | `t3_save_event` PostgreSQL con precedenza sugli altri rami | ID, riferimento, ruoli e riscontro indipendente |

Altri impieghi REST e percorsi ordinari:

fetch projects
fetch entities
insert project controllato
insert entity controllato
update Nome/Tipologia Project/Entity tramite PATCH condizionale UUID + preimage
snapshot pre-save e post-save qualificati, distinti dagli avvisi omonimie UI
insert eventi
`update_event` conservato fuori dal routing M06
update status
fetch eventi NEW

Nota:

database con protezioni lifecycle e accesso

Supabase:

✔ salva dati
✔ espone API
✔ restituisce lista eventi

NON:

interpreta input
valida semantica
normalizza amount/unit
decide project/entity
classifica autonomamente spesa/incasso
decide autonomamente type
crea automaticamente project/entity
deduplica automaticamente project/entity
interpreta command intent
distingue evento ordinario da comando puro

Nota Command Intent:

Command Intent è gestito interamente lato Retool.

Supabase riceve scritture solo quando l’utente conferma:

- insert_project per progetto da command
- insert_entity per entità da command

Nessun evento viene creato da un comando puro.

PATTERN ARCHITETTURALI

✔ Adapter Pattern (input_raw)
✔ State-driven UI
✔ Client-side logic
✔ Append-only controllato (editing su NEW)
Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
✔ Fonte runtime type: select1.value
✔ Async save con refresh lista post-save
✔ Progressive enhancement
✔ Match State Pattern per project/entity  
✔ Controlled Select Pattern tramite singleMatch  
✔ Confirm Guard basata su ambiguità non risolta 
✔ No-op Edit Guard
✔ Client-side List Filter
✔ Controlled Edit Cancel Flow
✔ Created/Updated Display Guard 
✔ Window-backed Helper State per edit_mode / editing_event
✔ Linting-safe Edit Helper Pattern
✔ Create Suggestion State Pattern
✔ Inline Resource Creation Pattern
✔ User-confirmed Insert Pattern
✔ Suggestion Dismiss Pattern
✔ Manual Select Override Pattern
✔ One Inline Creation At A Time Pattern
✔ Feedback Summary Pattern
✔ Centralized Post-save Routing Pattern
✔ Contextual Cancel Pattern
✔ Navigation Dock Pattern
✔ Future Section Placeholder Pattern
✔ Mobile Safari 16px Input Baseline Pattern
✔ Retool Icon Add-on Pattern
✔ Compact Select Label Pattern
✔ Command Intent State Pattern
✔ Command Intent Container Pattern
✔ Pure Command Exclusion Pattern
✔ Guided Command Action Pattern
✔ Existing Resource Guard Pattern
✔ Command Feedback Mode Pattern
✔ UI Visibility Aggregator Pattern
✔ UI Visibility Mode Latch Pattern
✔ Read-only Visibility State Pattern
✔ Hidden Centralization Pattern
✔ Input Flow Readiness Pattern
✔ Edit Mode Notice Pattern
✔ Bottom Bar Flash Guard Pattern
✔ Preview Analysis State Pattern
✔ Input Analysis Result Composition Pattern
✔ Raw / Selection / Effective State Pattern
✔ Controlled Partial UI Consumption Pattern
✔ Anti-loop Visibility Composition Pattern
✔ Missing Association Notice ≠ Operational Suggestion Pattern
✔ Visibility Migration Completion Pattern
✔ Confirm Visibility ≠ Confirm Readiness Pattern
✔ Confirm Disabled IsAmbiguous Guard Pattern
✔ Retool Linting Safety Pass Pattern
✔ Legacy Unused Query Removal Pattern
✔ Documentation Canonical Source Principle — applicato nel nodo Documentation Architecture Audit / Redundancy Reduction
✔ Micro-flash Residual Observation Pattern
✔ Match Present User Override Pattern
✔ Decision Warning vs Suggestion Action Pattern
✔ Edit Mode Command Guard Pattern
✔ Generic Edit Guide Command Pattern
✔ Contextual Edit Notice Pattern

Nota:

Micro-flash Residual Observation Pattern indica che un residuo visuale non bloccante è stato analizzato,
classificato e lasciato in osservazione senza introdurre refactor o helper paralleli non risolutivi.

Confirm Disabled IsAmbiguous Guard Pattern indica che la readiness funzionale del bottone Conferma resta locale al componente,
ma legge una fonte interpretata stabile:

- project_state.data?.isAmbiguous
- entity_state.data?.isAmbiguous

Il pattern evita di usare matches.length > 1 come blocco grezzo,
preservando warning informativi e match più specifici come non bloccanti.

Match Present User Override Pattern indica che un singleMatch già selezionato
può convivere con una suggestion extension più specifica.

Il sistema non blocca e non svuota la select.
Espone invece requiresUserOverride e mostra un warning mirato in Da verificare.

Decision Warning vs Suggestion Action Pattern indica la separazione:

- Da verificare = rischio decisionale
- Suggerimenti associazione = azione disponibile

Generic Edit Guide Command Pattern indica che alias generici come:

- modifica
- correggi
- cambia

sono riconosciuti come guide non operative e non come eventi ordinari.

In edit mode `confirm_event` verifica il comando fresco nello snapshot corrente, mostra l’avviso e arresta il flusso prima di ogni scrittura. `button_input_confirm` delega `begin`. `Disabled` resta una proprietà di readiness del componente.

Contextual Edit Notice Pattern indica che text_edit_mode_notice mostra una micro-copy diversa
quando rileva un command fresco durante edit mode.

PROBLEMI NOTI

RISOLTI:

✔ parsing fragile → risolto
✔ perdita unit → risolta
✔ mismatch amount → risolto
✔ numeri senza unità → risolti
✔ parsing duplicato nel confirm → risolto
✔ divergenza save / DB → risolta
✔ race condition update → events_new → risolta
✔ lista vecchia dopo update → risolta
✔ loop input/parsing critico → risolto
✔ preview alignment base → completato
✔ formattazione italiana amount in preview → risolta
✔ grouping migliaia visuale → risolto
✔ bug "minuti" → "uti" → risolto
✔ separatore data/descrizione → risolto
✔ highlight improprio su unità → risolto
✔ duration normalization base → completata
✔ durate ore/minuti non confrontabili → risolte
✔ 1 ora e 15 minuti non normalizzato → risolto
✔ 2h30 non normalizzato → risolto
✔ 2 ore 30 non normalizzato → risolto
✔ ore decimali non convertite in minuti → risolto
✔ preview durata tecnica poco leggibile → risolta
✔ giorni/settimane silenziosi → ridotti tramite hint ambiguità
✔ select1 non allineato a Duration Normalization → risolto
✔ 2h30 mostrato come Evento → risolto
✔ type non persistito in DB → risolto
✔ insert_event senza type → risolto
✔ update_event senza type → risolto
✔ override manuale type non validato → risolto
✔ matching non unificato tra state/select/preview/confirm → RISOLTO A PRIMO LIVELLO  
✔ select_project/select_entity con logica autonoma duplicata → RISOLTO  
✔ hint ambiguità incoerenti rispetto a project_state/entity_state → RISOLTO  
✔ confirm guard fragile su matches array → RISOLTO  
✔ confirm bloccato anche dopo scelta manuale → RISOLTO  
✔ match state non live nel create flow → RISOLTO  
✔ match state non live nell’edit flow → RISOLTO  
✔ ristrutturazione bagno ambiguo con Ristrutturazione → RISOLTO  
✔ villa 2 evidenziato solo come villa → RISOLTO  
✔ bug €500 nella label preview → RISOLTO  
✔ linting project_state/entity_state → RISOLTO  
✔ assenza annulla modifica in edit mode → RISOLTO
✔ doppia visibilità input/lista dopo Annulla → RISOLTO
✔ lista eventi non filtrabile → RISOLTO
✔ eventi appena inseriti mostrati come modificati → RISOLTO
✔ edit senza modifiche aggiornava updated_at → RISOLTO
✔ nuovo input da lista eventi lasciava visibili input e lista insieme → RISOLTO
✔ linting edit_mode: 'value' is not defined → RISOLTO
✔ linting editing_event: 'value' is not defined → RISOLTO
✔ additionalScope { value } su helper edit_mode / editing_event → RIMOSSO
✔ creazione guidata project/entity non implementata → RISOLTA A PRIMO LIVELLO
✔ no-match project/entity senza assistenza → RISOLTO A PRIMO LIVELLO
✔ creazione project inline → IMPLEMENTATA
✔ creazione entity inline → IMPLEMENTATA
✔ salvataggio evento dopo creazione project/entity → VALIDATO
✔ evento salvabile senza project/entity → VALIDATO
✔ blocco solo su ambiguità attiva → VALIDATO
✔ entity autofill controllato → IMPLEMENTATO
✔ UI suggestion container grezza → RISOLTA A LIVELLO MOBILE BASE
✔ Home mobile grezza → RISOLTA
✔ Events list mobile poco rifinita → RISOLTA
✔ Feedback rapido/conflittuale → RISOLTO
✔ handle_event_success duplicava gestione UI post-save → RISOLTO
✔ routing post-save non contestuale → RISOLTO
✔ cancel create/edit non contestuale → RISOLTO
✔ assenza navigation dock → RISOLTA A LIVELLO BASE
✔ Dati evento troppo alti → RIDOTTI con label inline
✔ pulsanti non uniformi → RIDOTTI con Icon add-ons Retool
✔ zoom automatico Safari iOS su input → RISOLTO
✔ app troncata lateralmente dopo zoom iOS → RISOLTO
✔ select mobile senza dropdown stabile → RISOLTO con font-size 16px
✔ command intent non implementato → RISOLTO A PRIMO LIVELLO
✔ input “crea progetto...” trattato come evento ordinario → RISOLTO
✔ input “crea entità...” trattato come evento ordinario → RISOLTO
✔ comando puro salvabile come evento → RISOLTO
✔ duplicazione project/entity già esistenti da command → RISOLTA
✔ feedback “Evento salvato” su creazione project/entity → RISOLTO
✔ “modifica evento” senza guida da input libero → RISOLTO
✔ rendering progressivo input evento normale → RIDOTTO A PRIMO LIVELLO
✔ container vuoto durante digitazione → RISOLTO
✔ bottom bar flash durante digitazione → RISOLTO
✔ Hidden duplicate principali del flow input → CENTRALIZZATI
✔ edit mode poco distinguibile → RISOLTO con notice compatta
✔ Command Intent durante edit mode potenzialmente ambiguo → CHIARITO
✔ hint/status Sintesi completamente embedded → RIDOTTO con preview_analysis_state
✔ assenza layer compositivo input → RISOLTA A PRIMO LIVELLO con input_analysis_result
✔ doppia lettura preview/data/command/suggestion → RIDOTTA con Controlled UI Consumption Pass
✔ edit mode + input vuoto bloccante/incoerente → RISOLTO
✔ Home idle container visibili durante edit mode → RISOLTO
✔ Dati evento visibili con edit input vuoto → RISOLTO
✔ container suggestion vuoto → RISOLTO
✔ notice “usa i suggerimenti” senza suggestion visibili → RISOLTO
✔ Full Visibility Migration degli Hidden principali → RISOLTA
✔ container_input.Hidden ancora su ui_visibility_state → RISOLTO
✔ text_input_analysis_loading.Hidden ancora su ui_visibility_state → RISOLTO
✔ btn_cancel_edit.Hidden ancora su ui_visibility_state → RISOLTO
✔ btn_cancel_input_home.Hidden ancora su ui_visibility_state → RISOLTO
✔ button_input_confirm.Hidden ancora su ui_visibility_state → RISOLTO
✔ button_input_confirm.Disabled basato anche su matches.length > 1 → RISOLTO
✔ rischio blocco grezzo da matches multipli informativi → RIDOTTO
✔ input_analysis_result leggeva ui_visibility_state come raw diagnostic → RISOLTO
✔ rischio loop input_analysis_result / ui_visibility_state → RISOLTO
✔ linting Retool 19 → RISOLTO / AZZERATO (risultato storico pre-N18; finale N18: 11 residui qualificati)
✔ Performance unused query typing_state → RISOLTO con eliminazione query
✔ Performance unused query handle_event_success → RISOLTO con eliminazione query
✔ match generico salvabile senza avviso adeguato → RISOLTO A PRIMO LIVELLO CON G22
✔ 20 euro villa sierri salvabile su Villa senza warning mirato → RISOLTO
✔ 20 euro mario giordano salvabile su Mario senza warning mirato → RISOLTO
✔ duplicazione tra warning e suggestion action nel caso G22 → RISOLTA
✔ warning generico “Esistono progetti/entità più specifiche” fuorviante nei casi G22 → RISOLTO
✔ “modifica” generico salvabile come evento → RISOLTO
✔ “correggi” generico salvabile come evento → RISOLTO
✔ “cambia” generico salvabile come evento → RISOLTO
✔ command riconosciuto durante edit mode poteva diventare update_event → RISOLTO CON GUARD LOCALE
✔ crea progetto test durante edit mode poteva aggiornare evento → RISOLTO CON GUARD LOCALE
✔ crea entità test durante edit mode poteva aggiornare evento → RISOLTO CON GUARD LOCALE
✔ text_edit_mode_notice non segnalava subito command in edit mode → RISOLTO CON MICRO-COPY CONTESTUALE

UI:

⚠ input non multilinea
⚠ preview migliorabile come architettura
⚠ preview non pura
⚠ label cleaning ancora embedded
✔ hint matching project/entity state-driven  
✔ annulla modifica implementato
✔ lista eventi filtrabile
✔ label creato/modificato coerente
✔ nuovo input da lista eventi non lascia più doppia vista
⚠ hint duration/type ancora embedded nella preview  
⚠ “Da verificare” resta dentro Sintesi e non è blocco autonomo
✔ rendering progressivo input evento normale ridotto tramite UI Readiness
⚠ micro-flash feedback project/entity ancora presente
✔ “modifica”, “correggi”, “cambia” riconosciuti come guide generiche non operative
⚠ in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili anche quando l’input è command riconosciuto
⚠ residuo accettato perché update_event e creazioni improprie sono bloccati da button_input_confirm
✔ linting Retool azzerati (risultato storico pre-N18; finale N18: 11 residui qualificati)
✔ Full Visibility Migration degli Hidden principali completata
✔ button_input_confirm.Hidden migrato a input_analysis_result
✔ button_input_confirm.Disabled allineato localmente a isAmbiguous
⚠ button_input_confirm.Disabled non migrato dentro input_analysis_result
⚠ micro-flash container_input durante transizioni input / command / empty presente come residuo UX minore accettabile / in osservazione
✔ label “Importo” su valore durata risolta tramite label semantica Importo / Durata / Valore
⚠ status OK + card Da verificare da riallineare semanticamente
✔ warning G22 “Associazione progetto/entità da controllare” introdotto
✔ Da verificare e Suggerimenti associazione separati semanticamente
⚠ balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
⚠ badge OK / status Sintesi da riallineare semanticamente

✔ formattazione italiana amount allineata nella sintesi

DATA:

✔ gerarchia stabile Entity e Project disponibile in Anagrafiche nella Draft M05/T1
⚠ dati storici non retro-normalizzati
⚠ payload non usato

TYPE:

✔ Type Classification Base implementata
✔ Spesa / Incasso / Tempo / Evento persistiti in events.type
⚠ type classification avanzata non implementata
⚠ amount firmato non implementato
⚠ direction field non implementato
⚠ type non sufficiente da solo per KPI avanzati

ARCHITETTURA:

⚠ accoppiamento preview / label / hint
✔ matching project/entity unificato a primo livello controllato  
✔ hint matching project/entity state-driven  
⚠ match engine avanzato separato non implementato  
⚠ alias e deduplicazione avanzata da attuare  
✔ creazione guidata project/entity implementata a primo livello controllato
✔ command intent create project/entity implementato a primo livello controllato
⚠ command intent avanzato non implementato
✔ input_analysis_result implementato come layer compositivo per Hidden principali del flow input
⚠ Input Analysis Model completo non implementato
✔ UI Readiness / Visibility Aggregator implementato a primo livello
✔ Preview Analysis State implementato a primo livello
✔ Controlled UI Consumption Pass completato
✔ Visibility Migration Completion completata per Hidden principali
⚠ ui_visibility_state ancora presente fisicamente come residuo tecnico deprecabile
⚠ save readiness completa non centralizzata
✔ auto-select confidence / match generico salvabile risolto a primo livello in G22
✔ edit/command boundary stabilizzato a primo livello
✔ input_analysis_result preservato stabile dopo rollback
✔ comando fresco in edit intercettato da `confirm_event`, dopo la delega del Click
⚠ residuo UX command-like in edit mode non risolto tramite Hidden multipli
⚠ select_project/select_entity non filtrano né prioritizzano ancora candidati contestuali
⚠ cleanup obsolete UI guards / query reduction non eseguito
✔ UI suggestion container rifinita a livello mobile base
⚠ Cambia / Scegli nella Sintesi ancora non cliccabili
⚠ Azioni rapide non operative
⚠ Dashboard predisposta ma non implementata
⚠ mobile polish finale font/spaziature rimandato 
⚠ G29 analizzato: nessun micro-fix Hidden/layout/latch ha prodotto wiring stabile migliorativo

STATO ARCHITETTURA

✔ funzionante
✔ coerente nei dati strutturati principali
✔ insert stabile
✔ update stabile
✔ lista eventi coerente dopo save
✔ parsing affidabile
✔ normalization base implementata
✔ preview alignment base completato
✔ duration normalization base completata
✔ type classification base completata
Storico precedente a M06 — ✔ select1 allineato a ui_state.parsed.unit
✔ events.type persistito in insert/update
✔ durate certe ore/minuti salvate in minuti
✔ preview durata in forma umana
✔ amount/unit/date visualizzati coerentemente
✔ label pipeline stabile
✔ UX migliorata
✔ Match Engine Unification First Controlled Level completato  
✔ project_state/entity_state fonte minima matching  
✔ select_project/select_entity allineati a singleMatch  
✔ priority match minimo implementato  
✔ hint ambiguità matching allineati a isAmbiguous  
✔ confirm guard basata su ambiguità non risolta  
✔ match state live in create flow  
✔ match state live in edit flow  
✔ bug €500 preview risolto  
✔ UX / Cleanup Micro-Batch Post Match Engine completato
✔ btn_cancel_edit implementato
✔ input_events_search implementato
✔ no-op edit guard implementato
✔ label creato/modificato lista eventi corretta
✔ nuovo input da lista eventi gestito correttamente
✔ create/edit/lista/WRITTEN/ERROR validati dopo cleanup
✔ Linting / State Helper Cleanup completato
✔ edit_mode / editing_event non usano più additionalScope { value }
✔ linting edit_mode / editing_event risolti
✔ create/edit/annulla/no-op edit/edit reale rivalidati dopo cleanup helper
✔ Project / Entity Create Suggestion First Controlled Level completato
✔ create_suggestion_state implementato
✔ insert_project implementato e validato
✔ insert_entity implementato e validato
✔ container suggestion inline implementato
✔ micro-editor project/entity implementati
✔ ignore globale suggestion implementato
✔ entity autofill controlled minimal implementato
✔ flow combinato project + entity validato
✔ salvataggio evento con project_id/entity_id creati inline validato
✔ UX Mobile Coherence Pass completato
✔ Home mobile rifinita
✔ Events list mobile rifinita
✔ Feedback mobile stabilizzato
✔ feedback_summary introdotto
✔ routing post-save contestuale
✔ insert → feedback → Home
✔ update → feedback → Lista eventi
✔ no-op edit → Lista eventi senza update_event
✔ cancel create/input → Home
✔ cancel edit → Lista eventi
✔ Navigation dock Home / Eventi / Dashboard introdotta
✔ Dashboard predisposta ma disabilitata
✔ Dati evento compattati con label inline
✔ Icon add-ons Retool introdotti nei pulsanti reali
✔ font-size 16px input/select validato su Safari iOS
✔ validazione reale iPhone 13 Safari completata
✔ Command Intent — Create Project / Entity completato
✔ command_intent_state implementato
✔ container_command_intent implementato
✔ input_command_project_name implementato
✔ input_command_entity_name implementato
✔ btn_command_create_project implementato e validato
✔ btn_command_create_entity implementato e validato
✔ btn_command_go_events implementato e validato
✔ feedback_mode implementato
✔ feedback project_created implementato
✔ feedback entity_created implementato
✔ comandi puri esclusi dal save flow evento
✔ evento normale non regressivo dopo Command Intent validato
✔ edit flow non regressivo dopo Command Intent validato
✔ UI Readiness / Visibility Aggregator First Controlled Level completato
✔ ui_visibility_mode implementato
✔ ui_visibility_state implementato
✔ trigger_parse_debounced aggiorna ui_visibility_mode
✔ window.__logos_visibility_run_id introdotto
✔ Hidden principali storicamente centralizzati e poi migrati a input_analysis_result
✔ container_input storicamente stabilizzato tramite ui_visibility_state.isInputFlow e poi migrato a input_analysis_result per gli Hidden principali del flow input
✔ container vuoto durante digitazione risolto
✔ flash input flow ridotto
✔ bottom bar flash risolto
✔ text_input_analysis_loading introdotto
✔ text_edit_mode_notice introdotto
✔ edit mode prevale su command intent
✔ feedback project/entity timing allineato
✔ test obbligatori 1–16 superati
✔ Preview Analysis State — First Controlled Layer completato
✔ preview_analysis_state implementato
✔ hint/status/missing association della Sintesi letti da preview_analysis_state
✔ Input Analysis Result / Single Interpretation Layer Base completato come diagnostico
✔ input_analysis_result implementato
✔ raw / selection / effective state introdotti
✔ Input Analysis Result — Controlled UI Consumption Pass completato
✔ sintesi.Hidden migrato a input_analysis_result
✔ Dati evento / select Hidden migrati a input_analysis_result
✔ container_command_intent.Hidden migrato a input_analysis_result
✔ container_association_suggestions.Hidden migrato a input_analysis_result
✔ edit mode + input vuoto stabilizzato
✔ Home idle container nascosti durante edit mode
✔ notice associazioni mancanti coerente con presenza suggerimenti
✔ INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION completato come analisi architetturale Retool
✔ G29 classificato come residuo UX minore accettabile / in osservazione
✔ nessun nuovo helper/wiring Retool mantenuto dopo G29
✔ container_input.Hidden confermato su input_analysis_result.value?.mode?.effectiveIsInputFlow
✔ BUTTON CONFIRM READINESS ALIGNMENT completato
✔ button_input_confirm.Disabled aggiornato
✔ Disabled allineato a project_state/entity_state isAmbiguous
✔ fallback matches.length > 1 rimosso da Disabled
✔ test post-fix superati senza regressioni
✔ PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE completato
✔ G22 risolto con micro-fix Retool locale
✔ create_suggestion_state espone requiresUserOverride
✔ preview_analysis_state mostra warning mirato G22
✔ create_suggestion_hint mantiene solo la suggestion operativa
✔ Da verificare e Suggerimenti associazione separati semanticamente
✔ button_input_confirm.Disabled invariato post G22
✔ payload e save flow invariati post G22
✔ G10A non necessario per il caso G22
✔ INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY completato
✔ modifica / correggi / cambia gestiti come edit_generic_help
✔ create flow protetto da eventi impropri su alias generici
✔ edit flow protetto da update_event impropri su command riconosciuti
✔ command create project/entity bloccati funzionalmente durante edit mode
✔ nel nodo Input Context Consistency la guardia era nel Click; nella Draft T3 risiede in `confirm_event`
✔ text_edit_mode_notice contestuale su command rilevato in edit mode
✔ txt_command_intent_description aggiornata per edit_generic_help
✔ input_analysis_result rollbackato alla base stabile
✔ linting 0 dopo rollback e micro-fix locali (risultato storico pre-N18; finale N18: 11 residui qualificati)


⚠ non completamente stabile nei layer evolutivi
⚠ preview ancora ibrida
⚠ match engine avanzato separato non implementato
⚠ alias e deduplicazione avanzata da attuare
✔ creazione guidata project/entity implementata a primo livello controllato
⚠ command intent avanzato non implementato
✔ input_analysis_result implementato come layer compositivo per Hidden principali del flow input
⚠ Input Analysis Model completo non implementato
✔ rendering progressivo input evento normale ridotto tramite UI Readiness e input_analysis_result
⚠ micro-flash feedback project/entity ancora presente
✔ linting Retool azzerati (risultato storico pre-N18; finale N18: 11 residui qualificati)
✔ ui_visibility_state non più letto da input_analysis_result
✔ ui_visibility_state residuo tecnico deprecabile
✔ Full Visibility Migration degli Hidden principali completata
✔ button_input_confirm.Hidden migrato
✔ button_input_confirm.Disabled allineato localmente a isAmbiguous
⚠ button_input_confirm.Disabled non migrato dentro input_analysis_result
⚠ save readiness completa non centralizzata
⚠ micro-flash container_input durante transizioni input / command / empty in osservazione come residuo UX minore accettabile
✔ label “Importo” su durata risolta
✔ “modifica” generico riconosciuto come guida non operativa insieme a “correggi” e “cambia”
⚠ residuo UX: in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili con command riconosciuto
⚠ suggestion create vs edit consistency: parte base command/edit trattata in Input Context Consistency; ulteriori casi restano da verificare
✔ project creation override con match generico risolto a primo livello in G22
✔ auto-select confidence / match generico salvabile risolto a primo livello in G22
⚠ select_project/select_entity non filtrano né prioritizzano ancora candidati contestuali
⚠ Azioni rapide non operative
⚠ Dashboard non implementata
⚠ Icon System non completamente standardizzato
⚠ output non attivo

------------------------------------------------
BUTTON CONFIRM READINESS ALIGNMENT — TEST / ANALISI
------------------------------------------------

Nodo:

BUTTON CONFIRM READINESS ALIGNMENT

Gap collegato:

G33 — Button Confirm Readiness Alignment

Obiettivo:

allineare button_input_confirm.Disabled alla readiness funzionale reale del bottone Conferma,
distinguendo:

- visibilità del bottone
- abilitazione / disabilitazione
- blocchi reali
- warning non bloccanti
- command intent esclusi dal save flow evento

Modifica applicata:

button_input_confirm.Disabled è stato aggiornato per leggere solo:

- project_state.data?.isAmbiguous
- entity_state.data?.isAmbiguous

È stato rimosso il fallback grezzo:

- matches.length > 1

Codice runtime validato:

{{
  (() => {
    const projectAmbiguous =
      Boolean(project_state.data?.isAmbiguous);

    const entityAmbiguous =
      Boolean(entity_state.data?.isAmbiguous);

    return (
      !input_raw.value ||
      (projectAmbiguous && !select_project.value) ||
      (entityAmbiguous && !select_entity.value)
    );
  })()
}}

Test AS-IS pre-fix:

- 20 euro materiale → Conferma attiva
- 20 euro spesa materiale → Conferma attiva
- 2h30 rendering lavoro → Conferma attiva
- 20 euro attività generica → Conferma attiva, rilevato possibile falso positivo matching GENERIC fuori nodo
- 20 euro giardino → Conferma attiva
- 20 euro brico center → Conferma attiva
- 20 euro villa → Conferma attiva con hint progetti più specifici
- 20 euro mario → Conferma attiva con hint entità più specifiche
- crea → Conferma evento nascosta
- crea progetto test → Conferma evento nascosta
- crea entità test → Conferma evento nascosta
- edit evento NEW con input pieno → Conferma attiva
- edit evento NEW con input vuoto → Conferma non mostrata
- edit no-op → nessun update_event, comportamento invariato

Test mirati su dati reali:

- 20 euro villa sierri → select_project valorizzata su Villa, suggerimento nuovo progetto Villa Sierri, Conferma attiva
- 20 euro cucciolata marzo → nessun blocco, Conferma attiva
- 20 euro villa → Conferma attiva con warning non bloccante
- 20 euro tecnico → nessun blocco, Conferma attiva
- 20 euro mario → Conferma attiva con warning non bloccante
- 20 euro cliente → nessun blocco, Conferma attiva

Test post-fix:

- 20 euro materiale → Conferma visibile e attiva
- 20 euro villa → Conferma attiva con warning non bloccante
- 20 euro villa sierri → Conferma attiva; rischio match generico osservato fuori nodo
- crea progetto test → container command visibile, Conferma evento non mostrata

Esito:

- nessuna regressione evento ordinario
- nessuna regressione warning non bloccanti
- nessuna regressione match più specifici
- nessuna regressione command intent
- nessuna regressione edit flow osservata
- payload invariato
- insert_event invariato
- update_event invariato
- DB invariato
- Supabase invariato

Classificazione finale:

G33 completato.

button_input_confirm.Disabled è ora più coerente con la fonte interpretata del Match Engine,
ma resta separato da input_analysis_result.

Nota fuori nodo:

I test hanno evidenziato un rischio collegato a match generico / auto-select confidence:

20 euro villa sierri
→ select_project = Villa
→ suggestion: possibile nuovo progetto Villa Sierri
→ Conferma attiva

Questo non è un problema di Disabled,
ma un tema da assorbire in G22:

Project Create Suggestion — Match Present / User Override

Possibile estensione futura:

- auto-select confidence
- gestione match generico salvabile
- filtro/priorità contestuale delle select project/entity

Vincoli:

- non modificata la policy del Match Engine nel nodo G33
- non trasformati warning informativi in blocchi
- non modificati select_project / select_entity
- non modificata create_suggestion_state
- non modificato input_analysis_result
- nessuna centralizzazione completa della save readiness

------------------------------------------------
PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE — TEST / ANALISI
------------------------------------------------

Nodo:

PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE

Gap collegato:

G22 — Project Create Suggestion — Match Present / User Override / Auto-select Confidence

Obiettivo:

rendere più sicuro il caso in cui il sistema auto-seleziona un match generico
ma l’input suggerisce una candidate project/entity più specifica.

Modifiche applicate:

1. create_suggestion_state

Aggiunto flag:

requiresUserOverride

Condizione:

- hasSingle = true
- hasStrongCandidate = true
- extension.reason = "extension"

Significato:

match presente + suggestion extension.

2. preview_analysis_state

Aggiunta lettura di:

create_suggestion_state.data.project
create_suggestion_state.data.entity

Aggiunti warning mirati non bloccanti:

Project:
Associazione progetto da controllare
[baseName] selezionato · testo letto: [candidateName]

Entity:
Associazione entità da controllare
[baseName] selezionata · testo letto: [candidateName]

3. create_suggestion_hint

Mantenuta solo la suggestion operativa:

- Possibile nuovo progetto: [candidateName]
- Possibile nuova entità: [candidateName]

Rimossa duplicazione della selezione corrente nel container suggerimenti.

Ruoli UI consolidati:

Da verificare:
segnala il rischio decisionale.

Suggerimenti associazione:
propone l’azione disponibile.

Test validati:

1. 20 euro villa

- Progetto = Villa
- nessun warning project G22
- nessuna suggestion project
- Conferma attiva

RISULTATO:
OK

2. 20 euro villa sierri

- Progetto = Villa
- Da verificare:
  Associazione progetto da controllare
  Villa selezionato · testo letto: Villa Sierri
- Suggerimenti associazione:
  Possibile nuovo progetto: Villa Sierri
- Conferma attiva

RISULTATO:
OK

3. 20 euro villa sierri 6

- Progetto = Villa Sierri 6
- nessun warning project G22
- nessuna suggestion project
- Conferma attiva

RISULTATO:
OK

4. 20 euro tecnico mario

- Entità = Mario
- nessun warning entity G22
- nessuna suggestion entity
- Conferma attiva

RISULTATO:
OK

5. crea progetto test

- container command visibile
- Sintesi evento nascosta
- Dati evento nascosti
- Conferma evento non mostrata
- nessun evento salvato

RISULTATO:
OK

6. 20 euro mario rossi

- Entità = Mario Rossi
- nessun warning entity G22
- nessuna suggestion entity
- Conferma attiva

RISULTATO:
OK

7. 20 euro mario giordano

- Entità = Mario
- Da verificare:
  Associazione entità da controllare
  Mario selezionata · testo letto: Mario Giordano
- Suggerimenti associazione:
  Possibile nuova entità: Mario Giordano
- Conferma attiva

RISULTATO:
OK

Non modificati:

- project_state
- entity_state
- select_project
- select_entity
- btn_open_project_create
- btn_open_entity_create
- button_input_confirm.Disabled
- button_input_confirm.Hidden
- button_input_confirm payload
- insert_event
- update_event
- parser
- DB
- Supabase

Classificazione finale:

G22 completato a primo livello controllato.

Non serve G10A per questo caso.

------------------------------------------------
INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY — TEST / ANALISI
------------------------------------------------

Nodo:

INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY

Gap collegati:

- G21 — Suggestion Create vs Edit Consistency
- G30 — Command Intent — Edit Guide Generic Alias

Obiettivo:

stabilizzare il confine tra:

- create flow
- edit flow
- Command Intent
- suggestion project/entity
- input ordinario
- input command-like
- alias generici modifica / correggi / cambia

Analisi AS-IS:

command_intent_state riconosceva:

- crea
- crea progetto
- crea entità
- modifica evento

ma non riconosceva:

- modifica
- correggi
- cambia

Risultato AS-IS:

Create flow:

modifica / correggi / cambia
→ trattati come evento ordinario
→ Sintesi visibile
→ Dati evento visibili
→ Conferma evento visibile
→ evento creato

Edit flow:

modifica / correggi / cambia
→ trattati come input edit ordinario
→ update_event possibile

crea progetto test / crea entità test durante edit mode
→ command raw soppresso da input_analysis_result
→ edit mode prevalente
→ update_event possibile

Approccio scartato:

modificare input_analysis_result per rendere command flow effettivo anche in edit mode.

Esito:

- app rallentata
- nuovo linting
- command container operativo durante edit mode
- rischio creazione project/entity senza preservare correttamente il contesto edit
- rollback immediato alla base stabile

Modifiche finali mantenute:

1. command_intent_state

- aggiunto riconoscimento:
  - modifica
  - correggi
  - cambia
- commandType:
  edit_generic_help
- commandFamily:
  guide
- canExecute:
  false
- comportamento:
  guida non operativa

2. txt_command_intent_description

- aggiunta micro-copy per edit_generic_help:
  Vuoi modificare qualcosa? Se intendi un evento già creato, apri la lista Eventi e usa Modifica.

3. button_input_confirm

- aggiunta EDIT MODE COMMAND GUARD
- blocca update_event se edit_mode = true e input corrente corrisponde a un command riconosciuto fresco
- mostra notifica warning
- non chiude edit mode
- non modifica payload
- non modifica Disabled
- non modifica insert_event / update_event

4. text_edit_mode_notice

- notice standard:
  Evento in modifica · Premi Annulla modifica per uscire.

- notice con command rilevato:
  Comando rilevato · Premi Annulla modifica prima di usare comandi.

Test finali validati:

Create flow:

modifica
→ command rilevato
→ guida visibile
→ nessun evento creato

correggi
→ command rilevato
→ guida visibile
→ nessun evento creato

cambia
→ command rilevato
→ guida visibile
→ nessun evento creato

crea progetto test
→ command create project funzionante
→ nessun evento salvato

crea entità test
→ command create entity funzionante
→ nessun evento salvato

Edit flow:

modifica
→ notice contestuale
→ Conferma bloccata da guard
→ nessun update_event

correggi
→ stesso comportamento
→ nessun update_event

cambia
→ stesso comportamento
→ nessun update_event

crea progetto test
→ nessun project creato
→ nessun update_event
→ warning mostrato
→ edit mode resta attivo

crea entità test
→ nessuna entity creata
→ nessun update_event
→ warning mostrato
→ edit mode resta attivo

Edit flow con input evento valido:

30 euro villa
→ update_event corretto

Annulla modifica:

→ funzionante
→ nessun update_event

Regressioni:

20 euro villa sierri
→ G22 invariato
→ warning mirato
→ suggestion operativa
→ Conferma attiva

Linting:

0

Residuo UX accettato:

in edit mode, quando viene rilevato un command:

- Sintesi resta visibile
- Suggerimenti associazione resta visibile
- Dati evento restano visibili

Decisione:

residuo accettato perché:

- update_event è bloccato
- project/entity non vengono creati
- Annulla modifica resta disponibile
- input_analysis_result resta stabile
- non vengono introdotte nuove dipendenze Hidden
- non viene aperto G10A
- non viene introdotto alias system globale


------------------------------------------------
STATO DOCUMENTALE / REGOLE DI AGGIORNAMENTO
------------------------------------------------

04_LOGOS_Retool_Architecture è documento tecnico canonico per:

- componenti Retool
- query Retool
- Hidden
- helper state
- wiring Retool
- graph/component relationships
- architettura UI reale come modello tecnico

Questo documento non governa:

- nodo attivo
- roadmap
- priorità operative
- ordine dei prossimi nodi

Nodo attivo, priorità e sequenza sono governati da:

- 00_PROJECT_State
- 00_PROJECT_Roadmap
- 00_PROJECT_Gap_Register

Questo documento va aggiornato solo quando cambia una logica dell’area Retool oppure quando serve registrare un impatto documentale diretto su:

- componenti
- query
- Hidden
- helper state
- wiring
- graph Retool
- input container
- command container
- suggestion container
- Sintesi come componente Retool
- confirm flow
- edit/cancel flow
- feedback/routing
- query safety / linting

Regola:

non usare questo documento come Roadmap.
Non inserire qui “nodo corrente”, “prossimo nodo” o pacchetti documentali in corso.

Le evoluzioni future collegate a Retool devono restare in:

- 00_PROJECT_Roadmap per sequenza e priorità
- 00_PROJECT_Gap_Register per gap e debiti
- LOGOS_RETOOL_RUNTIME_REAL se cambia il runtime reale as-is
- checkpoint operativo solo durante il nodo attivo

## Revisioni precedenti v25/v24

v25 — 2026-11-02 — Documentato Editor Base N16: Anagrafiche, Save Nome/Tipologia, componenti e guardie, limiti di concorrenza e prova distinta R03/A1/A2/A3; nessuna nuova modifica applicativa in A4.

v24 — 2026-10-27 — Riconciliazione documentale post-hardening 07/08: protezioni, provenienza e limiti delle prove; nessuna modifica applicativa. Lo storico precedente segue integralmente.

**Archivio T3 dell’export 63.** Per le proprietà aggiornate vedere il [Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06).

## Componenti e posizioni T3

Il confronto riguarda la stessa app Classic tra `Logos (60).json` (198 oggetti, SHA-256 `caf0281b673ad546473b893260ce443eb0f5cbc7ff308f07915c5aa466e4d468`) e `Logos (63).json` (278 oggetti, SHA-256 `5837a33a40381375fd1460545eaa9083eccddc5cc0f7b986f5bc9e00c89bf37d`). Entrambi i conteggi sono per nome plugin. Nessun nome rimosso. Oltre agli 80 nuovi oggetti, tra i preesistenti variano 27 template, 28 valori di position2 e sei UUID. I gruppi si sovrappongono. La tabella riunisce i 129 oggetti distinti interessati.

La Sintesi e la scheda Event sono figli di `participation_event`. Il toggle di correlazione e la scheda Operation sono figli di `participation_operation`. Nel contesto Project la tabella occupa l’ordinale 2 e la gestione partecipazioni il 4. In archivio il pannello è in `container_events_list`. Le posizioni sono valori dichiarati nell’export, distinti dai riscontri visivi R01.

Per `btn_edit`, `btn_written` e `btn_error` il layout è grid. La riga è circa 1,8 e le colonne sono rispettivamente 8, 0 e 4. Il campo stackPosition.ordinal conservato nell’export per questi pulsanti non determina la loro posizione nella griglia.

| Nome | Tipo | Nuovo oggetto o proprietà variate | Contenitore | Ordinale stack o riga grid |
| --- | --- | --- | --- | --- |
| `btn_cancel_edit` | ButtonWidget2 | events, position2 | container_input | 12 |
| `btn_cancel_input_home` | ButtonWidget2 | events, position2 | container_input | 13 |
| `btn_command_create_entity` | ButtonWidget2 | events | container_command_intent | 12 |
| `btn_command_create_project` | ButtonWidget2 | events | container_command_intent | 13 |
| `btn_command_go_events` | ButtonWidget2 | events | container_command_intent | 10 |
| `btn_create_entity_inline` | ButtonWidget2 | events | container_association_suggestions | 5 |
| `btn_create_project_inline` | ButtonWidget2 | events | container_association_suggestions | 10 |
| `btn_edit` | ButtonWidget2 | events | container_events | grid r≈1,8 c8 |
| `btn_error` | ButtonWidget2 | events | container_events | grid r≈1,8 c4 |
| `btn_nav_anagrafiche` | ButtonWidget2 | events | container_app_nav | 2 |
| `btn_nav_events` | ButtonWidget2 | events | container_app_nav | 1 |
| `btn_nav_home` | ButtonWidget2 | events | container_app_nav | 0 |
| `btn_project_hierarchy_anag` | ButtonWidget2 | position2 | container_anagrafiche | 5 |
| `btn_t2_archive` | ButtonWidget2 | position2 | container_t2_correlation | 3 |
| `btn_t2_more` | ButtonWidget2 | position2 | container_t2_correlation | 2 |
| `btn_t2_toggle` | ButtonWidget2 | position2, uuid | participation_operation | 0 |
| `btn_written` | ButtonWidget2 | events | container_events | grid r≈1,8 c0 |
| `button_handle_attivita` | ButtonWidget2 | events | container_attivita | 2 |
| `button_input_confirm` | ButtonWidget2 | disabled, position2 | container_input | 11 |
| `confirm_event` | JavascriptQuery | query | - | - |
| `container_association_suggestions` | ContainerWidget2 | position2 | container_input | 3 |
| `container_command_intent` | ContainerWidget2 | position2 | container_input | 2 |
| `container_inactive_associations` | ContainerWidget2 | position2 | container_input | 0 |
| `container_inactive_entity_choice` | ContainerWidget2 | position2 | container_inactive_associations | 3 |
| `container_inactive_project_choice` | ContainerWidget2 | position2 | container_inactive_associations | 2 |
| `entity_container_title` | TextWidget2 | position2 | container_anagrafiche | 9 |
| `events_title` | TextWidget2 | position2 | container_events_list | 0 |
| `events_title2` | TextWidget2 | position2 | container_events_list | 1 |
| `input_events_search` | TextInputWidget2 | position2 | container_events_list | 2 |
| `input_home` | TextInputWidget2 | disabled,events | container_home | 0 |
| `input_raw` | TextAreaWidget | disabled | container_input | 1 |
| `input_search_entities_anag` | TextInputWidget2 | position2 | container_anagrafiche | 10 |
| `input_search_projects_anag` | TextInputWidget2 | position2, uuid | project_selection_context | 1 |
| `list_events` | ListViewWidget2 | position2 | container_events_list | 4 |
| `participation_archive` | ContainerWidget2 | nuovo | container_events_list | 0 |
| `participation_archive_add` | ButtonWidget2 | nuovo | participation_archive_details | 10 |
| `participation_archive_back` | ButtonWidget2 | nuovo | participation_archive_details | 4 |
| `participation_archive_card` | ContainerWidget2 | nuovo | participation_archive | 0 |
| `participation_archive_details` | ContainerWidget2 | nuovo | participation_archive_card | 1 |
| `participation_archive_empty` | TextWidget2 | nuovo | participation_archive_details | 6 |
| `participation_archive_entity` | SelectWidget2 | nuovo | participation_archive_details | 8 |
| `participation_archive_message` | TextWidget2 | nuovo | participation_archive_details | 0 |
| `participation_archive_more` | ButtonWidget2 | nuovo | participation_archive_details | 3 |
| `participation_archive_open_operation` | ButtonWidget2 | nuovo | participation_archive_details | 5 |
| `participation_archive_open_terminal` | ButtonWidget2 | nuovo | participation_archive_details | 2 |
| `participation_archive_past` | TextWidget2 | nuovo | participation_archive_details | 14 |
| `participation_archive_past_toggle` | ButtonWidget2 | nuovo | participation_archive_details | 13 |
| `participation_archive_reconcile` | ButtonWidget2 | nuovo | participation_archive_details | 12 |
| `participation_archive_remove` | ButtonWidget2 | nuovo | participation_archive_rows | grid r1 |
| `participation_archive_role` | SelectWidget2 | nuovo | participation_archive_details | 9 |
| `participation_archive_row_label` | TextWidget2 | nuovo | participation_archive_rows | grid r0 |
| `participation_archive_rows` | ListViewWidget2 | nuovo | participation_archive_details | 7 |
| `participation_archive_save` | ButtonWidget2 | nuovo | participation_archive_details | 11 |
| `participation_archive_terminal` | SelectWidget2 | nuovo | participation_archive_details | 1 |
| `participation_archive_toggle` | ButtonWidget2 | nuovo | participation_archive_card | 0 |
| `participation_event` | ContainerWidget2 | nuovo | container_inactive_associations | 0 |
| `participation_event_add` | ButtonWidget2 | nuovo | participation_event_details | 5 |
| `participation_event_card` | ContainerWidget2 | nuovo | participation_event | 1 |
| `participation_event_details` | ContainerWidget2 | nuovo | participation_event_card | 1 |
| `participation_event_empty` | TextWidget2 | nuovo | participation_event_details | 1 |
| `participation_event_entity` | SelectWidget2 | nuovo | participation_event_details | 3 |
| `participation_event_message` | TextWidget2 | nuovo | participation_event_details | 0 |
| `participation_event_past` | TextWidget2 | nuovo | participation_event_details | 7 |
| `participation_event_past_toggle` | ButtonWidget2 | nuovo | participation_event_details | 6 |
| `participation_event_remove` | ButtonWidget2 | nuovo | participation_event_rows | grid r1 |
| `participation_event_role` | SelectWidget2 | nuovo | participation_event_details | 4 |
| `participation_event_row_label` | TextWidget2 | nuovo | participation_event_rows | grid r0 |
| `participation_event_rows` | ListViewWidget2 | nuovo | participation_event_details | 2 |
| `participation_event_toggle` | ButtonWidget2 | nuovo | participation_event_card | 0 |
| `participation_operation` | ContainerWidget2 | nuovo | container_t2_correlation | 0 |
| `participation_operation_add` | ButtonWidget2 | nuovo | participation_operation_details | 5 |
| `participation_operation_card` | ContainerWidget2 | nuovo | participation_operation | 1 |
| `participation_operation_details` | ContainerWidget2 | nuovo | participation_operation_card | 1 |
| `participation_operation_empty` | TextWidget2 | nuovo | participation_operation_details | 1 |
| `participation_operation_entity` | SelectWidget2 | nuovo | participation_operation_details | 3 |
| `participation_operation_message` | TextWidget2 | nuovo | participation_operation_details | 0 |
| `participation_operation_past` | TextWidget2 | nuovo | participation_operation_details | 9 |
| `participation_operation_past_toggle` | ButtonWidget2 | nuovo | participation_operation_details | 8 |
| `participation_operation_reconcile` | ButtonWidget2 | nuovo | participation_operation_details | 7 |
| `participation_operation_remove` | ButtonWidget2 | nuovo | participation_operation_rows | grid r1 |
| `participation_operation_role` | SelectWidget2 | nuovo | participation_operation_details | 4 |
| `participation_operation_row_label` | TextWidget2 | nuovo | participation_operation_rows | grid r0 |
| `participation_operation_rows` | ListViewWidget2 | nuovo | participation_operation_details | 2 |
| `participation_operation_save` | ButtonWidget2 | nuovo | participation_operation_details | 6 |
| `participation_operation_toggle` | ButtonWidget2 | nuovo | participation_operation_card | 0 |
| `participation_project` | ContainerWidget2 | nuovo | project_selection_context | 4 |
| `participation_project_add` | ButtonWidget2 | nuovo | participation_project_details | 5 |
| `participation_project_card` | ContainerWidget2 | nuovo | participation_project | 0 |
| `participation_project_details` | ContainerWidget2 | nuovo | participation_project_card | 1 |
| `participation_project_empty` | TextWidget2 | nuovo | participation_project_details | 1 |
| `participation_project_entity` | SelectWidget2 | nuovo | participation_project_details | 3 |
| `participation_project_message` | TextWidget2 | nuovo | participation_project_details | 0 |
| `participation_project_past` | TextWidget2 | nuovo | participation_project_details | 9 |
| `participation_project_past_toggle` | ButtonWidget2 | nuovo | participation_project_details | 8 |
| `participation_project_reconcile` | ButtonWidget2 | nuovo | participation_project_details | 7 |
| `participation_project_remove` | ButtonWidget2 | nuovo | participation_project_rows | grid r1 |
| `participation_project_role` | SelectWidget2 | nuovo | participation_project_details | 4 |
| `participation_project_row_label` | TextWidget2 | nuovo | participation_project_rows | grid r0 |
| `participation_project_rows` | ListViewWidget2 | nuovo | participation_project_details | 2 |
| `participation_project_save` | ButtonWidget2 | nuovo | participation_project_details | 6 |
| `participation_project_toggle` | ButtonWidget2 | nuovo | participation_project_card | 0 |
| `project_selection_context` | ContainerWidget2 | nuovo | container_anagrafiche | 0 |
| `projects_container_title` | TextWidget2 | position2, uuid | project_selection_context | 0 |
| `select_entity` | SelectWidget2 | disabled | container_input | 8 |
| `select_inline_inactive_entity` | SelectWidget2 | disabled | container_inactive_entity_choice | 1 |
| `select_inline_inactive_project` | SelectWidget2 | disabled | container_inactive_project_choice | 1 |
| `select_project` | SelectWidget2 | disabled | container_input | 7 |
| `select_t2_mode` | SelectWidget2 | disabled | container_t2_correlation | 4 |
| `select_t2_operation` | SelectWidget2 | disabled, position2 | container_t2_correlation | 6 |
| `select1` | SelectWidget2 | disabled, position2 | container_input | 5 |
| `sintesi` | TextWidget2 | position2, uuid | participation_event | 0 |
| `t2_operation_action` | JavascriptQuery | query | - | - |
| `t3_event_resolution` | State | nuovo | - | - |
| `t3_read_event_exact` | RESTQuery | nuovo | - | - |
| `t3_read_roles` | SqlQueryUnified | nuovo | - | - |
| `t3_reconcile_event` | ButtonWidget2 | nuovo | container_input | 10 |
| `t3_role_catalog` | SqlQueryUnified | nuovo | - | - |
| `t3_roles_action` | JavascriptQuery | nuovo | - | - |
| `t3_roles_state` | State | nuovo | - | - |
| `t3_roles_view` | Function | nuovo | - | - |
| `t3_save_event` | SqlQueryUnified | nuovo | - | - |
| `t3_set_operation_roles` | SqlQueryUnified | nuovo | - | - |
| `t3_set_project_roles` | SqlQueryUnified | nuovo | - | - |
| `t3_terminal_events` | RESTQuery | nuovo | - | - |
| `table_entities_anag` | TableWidget2 | position2 | container_anagrafiche | 11 |
| `table_projects_anag` | TableWidget2 | events, position2, uuid | project_selection_context | 2 |
| `text_event_data_title` | TextWidget2 | position2 | container_input | 4 |
| `text_project_detail_anag` | TextWidget2 | position2, uuid | project_selection_context | 3 |
| `txt_t2_catalogue` | TextWidget2 | position2 | container_t2_correlation | 1 |

### Proprietà dichiarate nella Draft

Il blocco seguente raccoglie UUID correnti e, dove cambiati, precedenti, contesto, risorsa e position2. Per i nuovi oggetti riporta le proprietà del template salvo campi riservati vuoti e corpi delegati. I valori compositi mantengono le strutture Transit dell’export. Gli array position2 riportano tipo, contenitore, area, sottocontenitore, riga, colonna, altezza, larghezza e dati di stack. Questi dati documentano il confronto e non costituiscono un pacchetto di importazione.

Per i nuovi controlli leggere il [registro degli handler](LOGOS_RETOOL_RUNTIME_REAL.md#comandi-dei-pannelli-t3) per nome. Per query e transformer valgono i [sorgenti della Draft](LOGOS_RETOOL_RUNTIME_REAL.md#query-della-draft-t3). Le proprietà funzionali modificate di oggetti esistenti sono nel [cablaggio corrente](LOGOS_RETOOL_RUNTIME_REAL.md#cablaggio-corrente-t3) e nel [coordinatore di conferma](03_LOGOS_Event_Lifecycle.md#sorgente-corrente-di-confirm_event). I campi storici Q2 e T2 cedono la precedenza a questi valori.

<details><summary>Proprietà native e posizione per oggetto</summary>

SHA-256 <code>f973a1e0c2642bf20bda3ca742caa8191f5a4e6f61756c4430490c33d4089677</code> (UTF-8, senza LF finale).

```json
{
"btn_cancel_edit": {"uuid":"c6c2aa84-6fdd-4897-8435-fa0ac8fde7ca","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",32.6,"col",0,"^1M",1,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",12,"^1R","fixed","^1N",300,"^1M",45]]]]},
"btn_cancel_input_home": {"uuid":"e275c435-c1ec-45e0-82c7-b602f289d566","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",33.800000000000004,"col",0,"^1M",1,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",13,"^1R","fixed","^1N",300,"^1M",45]]]]},
"btn_command_create_entity": {"uuid":"db1cf20d-1305-4637-ab8a-1a6d408a70d7","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_command_intent","^1K","body","^1L","00030","row",8.4,"col",0,"^1M",1,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",12,"^1R","fill","^1N",50,"^1M",42]]]]},
"btn_command_create_project": {"uuid":"e0c26d19-8a9b-4d00-b53e-7244cb6f37be","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_command_intent","^1K","body","^1L","00030","row",5.4,"col",0,"^1M",1,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",13,"^1R","fill","^1N",50,"^1M",42]]]]},
"btn_command_go_events": {"uuid":"4c5e7f42-99c8-4b14-a107-7c7e7743322f","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_command_intent","^1K","body","^1L","00030","row",6.6,"col",0,"^1M",1,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",10,"^1R","fill","^1N",50,"^1M",42]]]]},
"btn_create_entity_inline": {"uuid":"b6c6470e-8251-4695-953e-911a2631d05b","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_association_suggestions","^1K","body","^1L","00030","row",5.200000000000003,"col",1,"^1M",0.9999999999999998,"^1N",5,"^1O",0,"^1P",["^ ","^1Q",5,"^1R","fixed","^1N",230,"^1M",44]]]]},
"btn_create_project_inline": {"uuid":"c7502901-202d-4a69-b585-80a16cb6dc5d","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_association_suggestions","^1K","body","^1L","00030","row",6.199999999999994,"col",1,"^1M",1.0000000000000002,"^1N",5,"^1O",0,"^1P",["^ ","^1Q",10,"^1R","fixed","^1N",230,"^1M",44]]]]},
"btn_edit": {"uuid":"807c76b2-fc32-4305-a557-0c25c6864f95","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","container_events","^1K","body","^1L","00030","row",1.7999999999999998,"col",8,"^1M",0.8000000000000002,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fixed","^1N",0,"^1M",0]]]]},
"btn_error": {"uuid":"20771370-bc6d-4051-9ee0-b1569092463d","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","container_events","^1K","body","^1L","00030","row",1.7999999999999994,"col",4,"^1M",0.8,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fixed","^1N",0,"^1M",0]]]]},
"btn_nav_anagrafiche": {"uuid":"d6f46932-e0fe-4f10-bae6-aa8c7c8e96f1","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_app_nav","^1K","body","^1L","00030","row",1.6,"col",0,"^1M",0.8,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fixed","^1N",150,"^1M",48]]]]},
"btn_nav_events": {"uuid":"57b1c29f-9673-4c1f-8f2a-d60b9db67e8e","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_app_nav","^1K","body","^1L","00030","row",0.8,"col",0,"^1M",0.8,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fixed","^1N",150,"^1M",48]]]]},
"btn_nav_home": {"uuid":"4dfd5d60-8609-4768-b23e-b72598949992","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_app_nav","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.8,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fixed","^1N",150,"^1M",48]]]]},
"btn_project_hierarchy_anag": {"uuid":"6eb0d422-c47b-4fba-8c0d-7cd709e48e30","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_anagrafiche","^1K","body","^1L","00030","row",17.2,"col",0,"^1M",1,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",5,"^1R","fill","^1N",50,"^1M",44]]]]},
"btn_t2_archive": {"uuid":"50df9144-e5a2-45a7-8802-7dd2e2d5aba9","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_t2_correlation","^1K","body","^1L","00030","row",1.4,"col",0,"^1M",1,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",3,"^1R","fill","^1N",20,"^1M",40]]]]},
"btn_t2_more": {"uuid":"2f4c4303-980f-4f73-9491-e1753957a2fa","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_t2_correlation","^1K","body","^1L","00030","row",2.6000000000000005,"col",0,"^1M",1,"^1N",2,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fill","^1N",20,"^1M",40]]]]},
"btn_t2_toggle": {"uuid":"9b465581-5d5b-4cd0-8b8e-1cf3b325887b","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation","^1K","body","^1L","00030","row",0.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",40]]]],"previous_uuid":"2db1f245-8f12-4313-96a2-5f7e2b275c26"},
"btn_written": {"uuid":"c19b8e15-2285-4abb-b736-ef8697236a16","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","container_events","^1K","body","^1L","00030","row",1.8,"col",0,"^1M",0.8,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fixed","^1N",0,"^1M",0]]]]},
"button_handle_attivita": {"uuid":"11500a68-3e79-48f7-b319-e912a7eda900","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_attivita","^1K","body","^1L","00030","row",1.2,"col",0,"^1M",1,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fixed","^1N",295,"^1M",40]]]]},
"button_input_confirm": {"uuid":"503dbbe3-64c4-4fbc-a345-59e560f2615b","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",13,"col",2,"^1M",1,"^1N",1,"^1O",0,"^1P",["^ ","^1Q",11,"^1R","fixed","^1N",300,"^1M",45]]]]},
"confirm_event": {"uuid":null,"type":"datasource","subtype":"JavascriptQuery","resource":null,"screen":"page1","position2":null},
"container_association_suggestions": {"uuid":"4c0fd7b0-0621-439c-a716-f91ba0c7d8eb","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",35.40000000000001,"col",0,"^1M",0.9999999999999996,"^1N",6,"^1O",0,"^1P",["^ ","^1Q",3,"^1R","fixed","^1N",335,"^1M",152]]]]},
"container_command_intent": {"uuid":"24ae70fe-350e-4ebf-b26e-71b119e598cd","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",36.400000000000006,"col",0,"^1M",3.8,"^1N",6,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fill","^1N",168,"^1M",144]]]]},
"container_inactive_associations": {"uuid":"e1da2257-12e0-4de9-b643-2fa3274c68ea","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",28.8,"col",0,"^1M",3.8,"^1N",6,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",168,"^1M",40]]]]},
"container_inactive_entity_choice": {"uuid":"bc6e28c9-4c34-467b-9f58-09dff103a508","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_inactive_associations","^1K","body","^1L","00030","row",29.000000000000004,"col",0,"^1M",3.8,"^1N",6,"^1O",0,"^1P",["^ ","^1Q",3,"^1R","fill","^1N",156,"^1M",40]]]]},
"container_inactive_project_choice": {"uuid":"5c19aba3-e538-49a0-ba41-9e0250056696","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_inactive_associations","^1K","body","^1L","00030","row",25.200000000000003,"col",0,"^1M",3.8,"^1N",6,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fill","^1N",156,"^1M",40]]]]},
"entity_container_title": {"uuid":"144f84f3-e882-4280-aa74-4ff4d7acfd0a","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_anagrafiche","^1K","body","^1L","00030","row",27.200000000000003,"col",0,"^1M",0.6,"^1N",3,"^1O",0,"^1P",["^ ","^1Q",9,"^1R","auto","^1N",84,"^1M",24]]]]},
"events_title": {"uuid":"eca82e7e-0c95-40e2-90bf-41911e408527","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_events_list","^1K","body","^1L","00030","row",1,"col",2,"^1M",1,"^1N",9,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fixed","^1N",238,"^1M",43]]]]},
"events_title2": {"uuid":"8e8b302b-725d-4ae7-8613-3986ada4afe4","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_events_list","^1K","body","^1L","00030","row",2,"col",2,"^1M",0.6,"^1N",9,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",238,"^1M",43]]]]},
"input_events_search": {"uuid":"5f749f60-51f1-46ca-89fb-fc8b9f7d2b04","type":"widget","subtype":"TextInputWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_events_list","^1K","body","^1L","00030","row",2.6,"col",4,"^1M",0.2,"^1N",6,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fixed","^1N",300,"^1M",40]]]]},
"input_home": {"uuid":"50132396-de46-4bc4-b400-65bfb4967927","type":"widget","subtype":"TextInputWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_home","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fixed","^1N",335,"^1M",48]]]]},
"input_raw": {"uuid":"3c1d1f78-3088-4075-b1f7-b4030f22eddd","type":"widget","subtype":"TextAreaWidget","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",0,"col",0,"^1M",1,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",112,"^1M",40]]]]},
"input_search_entities_anag": {"uuid":"2e941607-0458-4ce0-a5f0-eb8ca63d482a","type":"widget","subtype":"TextInputWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_anagrafiche","^1K","body","^1L","00030","row",29.2,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",10,"^1R","fixed","^1N",150,"^1M",40]]]]},
"input_search_projects_anag": {"uuid":"95cd0fbe-acd9-408b-8787-74a1bcbaf77e","type":"widget","subtype":"TextInputWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","project_selection_context","^1K","body","^1L","00030","row",27.4,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fixed","^1N",150,"^1M",8]]]],"previous_uuid":"99d24c82-d621-4148-9f9d-fa1635d8d2c5"},
"list_events": {"uuid":"76f6cc1a-2a39-4c03-addc-59052fb0dc29","type":"widget","subtype":"ListViewWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_events_list","^1K","body","^1L","00030","row",4,"col",2,"^1M",1,"^1N",9,"^1O",0,"^1P",["^ ","^1Q",4,"^1R","fill","^1N",252,"^1M",960]]]]},
"participation_archive": {"uuid":"3b5daa89-a2c6-4548-b030-a1483aec5743","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_events_list","^1K","body","^1L","00030","row",5,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":false,"hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"0","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_archive_add": {"uuid":"e5b7473c-7248-42d5-b2ba-d57cd19bd980","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",2.8,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",10,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked || !participation_archive_entity.value || !participation_archive_role.value }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canEdit }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Aggiungi","tooltipText":""}},
"participation_archive_back": {"uuid":"b8186fae-5d15-4eb1-926a-c72775c1166e","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",1.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",4,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canBack }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Torna agli eventi conclusi","tooltipText":""}},
"participation_archive_card": {"uuid":"3c50be45-565b-4db3-80bd-c1134d9c7dd3","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":false,"hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"4px","showBody":true,"showBorder":true,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",["border","#53718c","background","#f8fafc","borderRadius","10px"]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_archive_details": {"uuid":"a02d36a0-658d-4d21-a027-f441e9b94782","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_card","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":"{{ !(t3_roles_view.value?.expanded === true && [\"terminal_list\", \"terminal\", \"terminal_operation\"].includes(t3_roles_view.value?.kind)) }}","hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"4px","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_archive_empty": {"uuid":"c4a42b2a-abe1-4b1b-8f76-d2e69bc5bb12","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",1.5999999999999999,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",6,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.showRows || t3_roles_view.value?.currentRows?.length > 0 }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"Nessuna partecipazione.","verticalAlign":"center"}},
"participation_archive_entity": {"uuid":"fdca6a03-b731-4d82-8013-880528dc70bc","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",2.4,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",8,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.entities || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.canEdit }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Entità","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.id }}"}},
"participation_archive_message": {"uuid":"4533aaa4-0f50-415e-843d-d466ca659bd2","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"polite","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.message }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ t3_roles_view.value?.message || \"\" }}","verticalAlign":"center"}},
"participation_archive_more": {"uuid":"510842a6-d126-4ada-8223-4556300aba69","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",1,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",3,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.showList || !t3_roles_view.value?.more }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Carica altri eventi","tooltipText":""}},
"participation_archive_open_operation": {"uuid":"9b354803-2b01-4a96-9551-4bd4bdad8a6f","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",1.4,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",5,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.linkedFromTerminal }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Partecipazioni dell’operazione","tooltipText":""}},
"participation_archive_open_terminal": {"uuid":"34b1e51b-f64d-45c9-9401-0ae9ca6085f7","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",0.8,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked || !participation_archive_terminal.value }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.showList }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Mostra partecipazioni","tooltipText":""}},
"participation_archive_past": {"uuid":"518f8017-f515-4dfb-99d3-1841282bd13f","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",3.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",14,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.historyOpen || !t3_roles_view.value?.history }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ t3_roles_view.value?.history || \"\" }}","verticalAlign":"center"}},
"participation_archive_past_toggle": {"uuid":"30ea59df-3ba2-4ee0-a8ef-554ff27719af","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",3.4,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",13,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.history }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"{{ t3_roles_view.value?.historyOpen ? \"Chiudi storico\" : \"Storico\" }}","tooltipText":""}},
"participation_archive_reconcile": {"uuid":"5c88a408-fc1e-4a75-aa80-072b3672aeef","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",3.1999999999999997,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",12,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canCheck }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Verifica esito partecipazioni","tooltipText":""}},
"participation_archive_remove": {"uuid":"ac074471-6f67-4889-9f58-8b35a462de3f","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","participation_archive_rows","^1K","body","^1L","","row",1,"col",0,"^1M",1.4,"^1N",12,"^1O",0,"^1P",null]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canEdit }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Rimuovi","tooltipText":""}},
"participation_archive_role": {"uuid":"459efff5-93e1-48ff-8a87-cea95f99e6b1","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",2.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",9,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.catalogue || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked || !participation_archive_entity.value }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.canEdit }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Ruolo","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.code }}"}},
"participation_archive_row_label": {"uuid":"3ae62271-1f64-414b-88dc-e0fd29f8afa7","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","participation_archive_rows","^1K","body","^1L","","row",0,"col",0,"^1M",1,"^1N",12,"^1O",0,"^1P",null]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":false,"horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ item.label }}","verticalAlign":"center"}},
"participation_archive_rows": {"uuid":"7ba6e5c5-2cd9-4fcc-9c88-6a843ebcb803","type":"widget","subtype":"ListViewWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",2.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",7,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_enabledInstances":null,"_primaryKeys":"{{ item.id }}","_type":"grid","data":"{{ t3_roles_view.value?.currentRows || [] }}","direction":"vertical","enableInstanceValues":false,"formDataKey":"{{ self.id }}","gap":"","heightType":"auto","hidden":"{{ !t3_roles_view.value?.showRows || !t3_roles_view.value?.currentRows?.length }}","instanceValues":null,"itemWidth":"200px","layoutType":"list","maintainSpaceWhenHidden":false,"margin":"0","maxHeight":"","numColumns":3,"overflowType":"scroll","padding":"0","primaryKeyFieldNameOverride":"value","showInEditor":false}},
"participation_archive_save": {"uuid":"a0619cb1-dd47-4b75-9fec-1a8b50429468","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",3,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",11,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canSave }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Salva partecipazioni","tooltipText":""}},
"participation_archive_terminal": {"uuid":"dc142d47-1555-489a-9cfe-8ab8bef797d4","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_details","^1K","body","^1L","00030","row",0.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.items || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.showList }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Evento concluso","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.id }}"}},
"participation_archive_toggle": {"uuid":"09f726c1-1b8a-41e0-bf49-55d4f42d4d4f","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_archive_card","^1K","body","^1L","00030","row",0.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":false,"horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"style":["^15",["border","#53718c","background","#f8fafc"]],"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"{{ (t3_roles_view.value?.expanded === true && [\"terminal_list\",\"terminal\",\"terminal_operation\"].includes(t3_roles_view.value?.kind)) ? \"Chiudi · Eventi conclusi\" : \"Eventi conclusi\" }}","tooltipText":""}},
"participation_event": {"uuid":"921aa4be-23d9-49eb-908d-d724be60d557","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_inactive_associations","^1K","body","^1L","00030","row",22.400000000000002,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":false,"hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"0","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_event_add": {"uuid":"a7f0f434-5435-4192-a1df-abfdcefdff15","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_details","^1K","body","^1L","00030","row",1.8,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",5,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked || !participation_event_entity.value || !participation_event_role.value }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canEdit }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Aggiungi","tooltipText":""}},
"participation_event_card": {"uuid":"62fd5eb1-7e21-47b4-9648-bc42d58d1192","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event","^1K","body","^1L","00030","row",0.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":"{{ !input_analysis_result.value?.readiness?.canShowConfirm }}","hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"4px 20px","showBody":true,"showBorder":true,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",["border","#53718c","background","#f8fafc","borderRadius","10px"]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_event_details": {"uuid":"abc8eb4d-7b06-4308-af81-e9919020d5aa","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_card","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":"{{ !(t3_roles_view.value?.expanded === true && [\"event\"].includes(t3_roles_view.value?.kind)) }}","hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"4px","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_event_empty": {"uuid":"967d35a7-092c-4893-84d4-e205cb14cb3d","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_details","^1K","body","^1L","00030","row",0.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.showRows || t3_roles_view.value?.currentRows?.length > 0 }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"Nessuna partecipazione.","verticalAlign":"center"}},
"participation_event_entity": {"uuid":"889820eb-3b46-4fd0-a550-2c829cd23fff","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_details","^1K","body","^1L","00030","row",1.4,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",3,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.entities || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.canEdit }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Entità","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.id }}"}},
"participation_event_message": {"uuid":"e942e0ad-5b6f-42a7-8e56-4a3fde17887e","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_details","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"polite","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.message }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ t3_roles_view.value?.message || \"\" }}","verticalAlign":"center"}},
"participation_event_past": {"uuid":"a62d9b18-4b6b-4ddc-bfcb-b57fd9467927","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_details","^1K","body","^1L","00030","row",2.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",7,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.historyOpen || !t3_roles_view.value?.history }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ t3_roles_view.value?.history || \"\" }}","verticalAlign":"center"}},
"participation_event_past_toggle": {"uuid":"77059db7-b767-4966-beb5-d307f75811ba","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_details","^1K","body","^1L","00030","row",2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",6,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.history }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"{{ t3_roles_view.value?.historyOpen ? \"Chiudi storico\" : \"Storico\" }}","tooltipText":""}},
"participation_event_remove": {"uuid":"7aae8700-5e6b-4d69-b665-05952ad3a0c4","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","participation_event_rows","^1K","body","^1L","","row",1,"col",0,"^1M",1.4,"^1N",12,"^1O",0,"^1P",null]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canEdit }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Rimuovi","tooltipText":""}},
"participation_event_role": {"uuid":"ff33232a-ac89-4cb5-a1a2-0c20e28c0236","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_details","^1K","body","^1L","00030","row",1.5999999999999999,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",4,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.catalogue || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked || !participation_event_entity.value }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.canEdit }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Ruolo","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.code }}"}},
"participation_event_row_label": {"uuid":"fcf46420-055a-4c83-867b-a699d009bd8c","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","participation_event_rows","^1K","body","^1L","","row",0,"col",0,"^1M",1,"^1N",12,"^1O",0,"^1P",null]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":false,"horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ item.label }}","verticalAlign":"center"}},
"participation_event_rows": {"uuid":"14b4011e-79e5-4fc0-83fa-19d93ff6a399","type":"widget","subtype":"ListViewWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_details","^1K","body","^1L","00030","row",1.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_enabledInstances":null,"_primaryKeys":"{{ item.id }}","_type":"grid","data":"{{ t3_roles_view.value?.currentRows || [] }}","direction":"vertical","enableInstanceValues":false,"formDataKey":"{{ self.id }}","gap":"","heightType":"auto","hidden":"{{ !t3_roles_view.value?.showRows || !t3_roles_view.value?.currentRows?.length }}","instanceValues":null,"itemWidth":"200px","layoutType":"list","maintainSpaceWhenHidden":false,"margin":"0","maxHeight":"","numColumns":3,"overflowType":"scroll","padding":"0","primaryKeyFieldNameOverride":"value","showInEditor":false}},
"participation_event_toggle": {"uuid":"6c98d342-0b69-4296-819e-82fd8b23041f","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event_card","^1K","body","^1L","00030","row",0.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",40]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":false,"horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"style":["^15",["border","#53718c","background","#f8fafc"]],"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"{{ (t3_roles_view.value?.expanded === true && [\"event\"].includes(t3_roles_view.value?.kind)) ? \"Chiudi · Partecipazioni (facoltative)\" : \"Partecipazioni (facoltative)\" }}","tooltipText":""}},
"participation_operation": {"uuid":"fd629bad-2d01-46be-9974-6f6c12a560a5","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_t2_correlation","^1K","body","^1L","00030","row",1.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":false,"hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"0","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_operation_add": {"uuid":"a6c10d17-fd77-438e-9c7f-ff7bef12bd30","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",1.8,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",5,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked || !participation_operation_entity.value || !participation_operation_role.value }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canEdit }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Aggiungi","tooltipText":""}},
"participation_operation_card": {"uuid":"fa5735f2-8922-4938-989c-1ad6f1db3c72","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":"{{ !t2_form.value?.expanded || !(t2_form.value?.mode === \"new\" || (t2_form.value?.mode === \"existing\" && t2_form.value?.selectedId && !t2_form.value?.loading) || (t2_form.value?.mode === \"keep\" && edit_mode.data === true && editing_event.data?.reference_id)) }}","hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"4px","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",["border","#53718c","background","#f8fafc","borderRadius","10px"]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_operation_details": {"uuid":"56db9592-c9c8-49e3-84bd-2ecc2b802406","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_card","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":"{{ !(t3_roles_view.value?.expanded === true && [\"opening\", \"linked\"].includes(t3_roles_view.value?.kind)) }}","hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"4px","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_operation_empty": {"uuid":"cd66b5cb-bfa1-4f00-8361-dd38a3564dfa","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",0.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.showRows || t3_roles_view.value?.currentRows?.length > 0 }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"Nessuna partecipazione.","verticalAlign":"center"}},
"participation_operation_entity": {"uuid":"cdf9f85e-8df3-4890-b38c-c666039d2a60","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",1.4,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",3,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.entities || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.canEdit }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Entità","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.id }}"}},
"participation_operation_message": {"uuid":"3cbc437a-eb47-4882-a8a2-0a8dba4bd928","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"polite","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.message }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ t3_roles_view.value?.message || \"\" }}","verticalAlign":"center"}},
"participation_operation_past": {"uuid":"1da48992-611c-4aa1-917e-553b2579d85e","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",2.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",9,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.historyOpen || !t3_roles_view.value?.history }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ t3_roles_view.value?.history || \"\" }}","verticalAlign":"center"}},
"participation_operation_past_toggle": {"uuid":"73e38df9-791c-45d1-a770-067d35764c1c","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",2.4,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",8,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.history }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"{{ t3_roles_view.value?.historyOpen ? \"Chiudi storico\" : \"Storico\" }}","tooltipText":""}},
"participation_operation_reconcile": {"uuid":"84cd827a-4662-4b5d-928f-de88c128b700","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",2.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",7,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canCheck }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Verifica esito partecipazioni","tooltipText":""}},
"participation_operation_remove": {"uuid":"890b13ac-9494-4dba-8815-0633150f9300","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","participation_operation_rows","^1K","body","^1L","","row",1,"col",0,"^1M",1.4,"^1N",12,"^1O",0,"^1P",null]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canEdit }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Rimuovi","tooltipText":""}},
"participation_operation_role": {"uuid":"d51591b9-48e2-43a3-9998-dff59f0842cd","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",1.5999999999999999,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",4,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.catalogue || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked || !participation_operation_entity.value }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.canEdit }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Ruolo","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.code }}"}},
"participation_operation_row_label": {"uuid":"845a65db-92ca-4be7-86a2-0da3e3c7a566","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","participation_operation_rows","^1K","body","^1L","","row",0,"col",0,"^1M",1,"^1N",12,"^1O",0,"^1P",null]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":false,"horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ item.label }}","verticalAlign":"center"}},
"participation_operation_rows": {"uuid":"dda489f3-e8f5-4785-aab0-b57b958fee07","type":"widget","subtype":"ListViewWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",1.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_enabledInstances":null,"_primaryKeys":"{{ item.id }}","_type":"grid","data":"{{ t3_roles_view.value?.currentRows || [] }}","direction":"vertical","enableInstanceValues":false,"formDataKey":"{{ self.id }}","gap":"","heightType":"auto","hidden":"{{ !t3_roles_view.value?.showRows || !t3_roles_view.value?.currentRows?.length }}","instanceValues":null,"itemWidth":"200px","layoutType":"list","maintainSpaceWhenHidden":false,"margin":"0","maxHeight":"","numColumns":3,"overflowType":"scroll","padding":"0","primaryKeyFieldNameOverride":"value","showInEditor":false}},
"participation_operation_save": {"uuid":"554dc64c-30a1-4053-aebd-c7a6505c3d67","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_details","^1K","body","^1L","00030","row",2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",6,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canSave }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Salva partecipazioni","tooltipText":""}},
"participation_operation_toggle": {"uuid":"dc912d94-1537-4674-aa22-0655e26645df","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_operation_card","^1K","body","^1L","00030","row",0.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",40]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":false,"horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"style":["^15",["border","#53718c","background","#f8fafc"]],"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"{{ (t3_roles_view.value?.expanded === true && [\"opening\",\"linked\"].includes(t3_roles_view.value?.kind)) ? \"Chiudi · Partecipazioni dell’operazione\" : \"Partecipazioni dell’operazione\" }}","tooltipText":""}},
"participation_project": {"uuid":"a5ee9031-591a-423e-ab63-9384c375209a","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","project_selection_context","^1K","body","^1L","00030","row",57.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",4,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":"{{ !table_projects_anag.selectedRow?.id }}","hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"0","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_project_add": {"uuid":"c934ab92-825b-4294-b47b-1f1188b9086e","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",1.8,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",5,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked || !participation_project_entity.value || !participation_project_role.value }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canEdit }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Aggiungi","tooltipText":""}},
"participation_project_card": {"uuid":"1ac16403-fd24-458c-9750-464c495ff6cd","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":false,"hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"0","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",["border","#53718c","background","#f8fafc","borderRadius","10px"]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_project_details": {"uuid":"58928bde-968d-4db1-b1cf-213dc51c6236","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_card","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":"{{ !(t3_roles_view.value?.expanded === true && [\"project\"].includes(t3_roles_view.value?.kind)) }}","hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"4px","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"participation_project_empty": {"uuid":"7c48fa31-a44e-4dcb-a411-dea8c2f94fe7","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",0.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.showRows || t3_roles_view.value?.currentRows?.length > 0 }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"Nessuna partecipazione.","verticalAlign":"center"}},
"participation_project_entity": {"uuid":"ce0b8bed-7065-4079-9253-0773bfb8e456","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",1.4,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",3,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.entities || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.canEdit }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Entità","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.id }}"}},
"participation_project_message": {"uuid":"18f50a1b-7b10-4d02-a6a3-34de9875d892","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"polite","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.message }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ t3_roles_view.value?.message || \"\" }}","verticalAlign":"center"}},
"participation_project_past": {"uuid":"1c71e4ee-a710-4a24-bc12-504e681f29d6","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",2.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",9,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":"{{ !t3_roles_view.value?.historyOpen || !t3_roles_view.value?.history }}","horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ t3_roles_view.value?.history || \"\" }}","verticalAlign":"center"}},
"participation_project_past_toggle": {"uuid":"10d03980-bb65-44df-ade8-941b4100a077","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",2.4,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",8,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.history }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"{{ t3_roles_view.value?.historyOpen ? \"Chiudi storico\" : \"Storico\" }}","tooltipText":""}},
"participation_project_reconcile": {"uuid":"01cb5c2e-1605-4e71-b6d8-9e859e72e3e1","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",2.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",7,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canCheck }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Verifica esito partecipazioni","tooltipText":""}},
"participation_project_remove": {"uuid":"b42962fe-83de-4de7-a3c1-e1d3e2c6df8b","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","participation_project_rows","^1K","body","^1L","","row",1,"col",0,"^1M",1.4,"^1N",12,"^1O",0,"^1P",null]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canEdit }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Rimuovi","tooltipText":""}},
"participation_project_role": {"uuid":"44bf1601-a46b-445c-a24d-44969f5fd414","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",1.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",4,"^1R","fill","^1N",480,"^1M",72]]]],"properties":{"_captionByIndex":["^A",[]],"_colorByIndex":["^A",[]],"_disabledByIndex":["^A",[]],"_fallbackTextByIndex":["^A",[]],"_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[]],"_iconByIndex":["^A",[]],"_ids":["^A",[]],"_imageByIndex":["^A",[]],"_labels":["^A",[]],"_tooltipByIndex":["^A",[]],"_validate":false,"_values":["^A",[]],"allowCustomValue":false,"allowDeselect":false,"automaticItemColors":false,"captionByIndex":[],"clearInputValueOnChange":false,"colorByIndex":[],"customValidation":"","data":"{{ t3_roles_view.value?.catalogue || [] }}","deprecatedLabels":[],"disabled":"{{ t3_roles_view.value?.locked || !participation_project_entity.value }}","disabledByIndex":[],"disabledValues":[],"emptyMessage":"No options","events":["^15",[]],"fallbackTextByIndex":[],"formDataKey":"{{ self.id }}","hidden":"{{ !t3_roles_view.value?.canEdit }}","hiddenByIndex":[],"hideValidationMessage":false,"iconAfter":"","iconBefore":"","iconByIndex":[],"imageByIndex":[],"inputValue":"","invalid":false,"itemAdornmentShape":"circle","itemAdornmentSize":"auto","itemMode":"dynamic","label":"Ruolo","labelAlign":"left","labelCaption":"","labelPosition":"top","labels":"{{ item.label }}","labelWidth":"33","labelWidthUnit":"%","labelWrap":false,"loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","overlayMaxHeight":375,"overlayMinWidth":null,"placeholder":"Select an option","readOnly":false,"required":false,"searchMode":"fuzzy","selectedIndex":null,"selectedItem":null,"selectedLabel":"","showClear":true,"showInEditor":false,"showSelectionIndicator":true,"style":["^15",["fontSize","16px"]],"textAfter":"","textBefore":"","tooltipByIndex":[],"tooltipText":"","validationMessage":"","value":null,"values":"{{ item.code }}"}},
"participation_project_row_label": {"uuid":"582c3e6f-c857-4839-8b35-32e125740c01","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","grid","^1D","participation_project_rows","^1K","body","^1L","","row",0,"col",0,"^1M",1,"^1N",12,"^1O",0,"^1P",null]]],"properties":{"ariaLive":"off","disableMarkdown":true,"heightType":"auto","hidden":false,"horizontalAlign":"left","imageWidth":"fit","maintainSpaceWhenHidden":false,"margin":"4px 8px","overflowType":"scroll","showInEditor":false,"tooltipText":"","value":"{{ item.label }}","verticalAlign":"center"}},
"participation_project_rows": {"uuid":"eba39908-9d05-4819-a3dd-6e39655b7b47","type":"widget","subtype":"ListViewWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",1.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_enabledInstances":null,"_primaryKeys":"{{ item.id }}","_type":"grid","data":"{{ t3_roles_view.value?.currentRows || [] }}","direction":"vertical","enableInstanceValues":false,"formDataKey":"{{ self.id }}","gap":"","heightType":"auto","hidden":"{{ !t3_roles_view.value?.showRows || !t3_roles_view.value?.currentRows?.length }}","instanceValues":null,"itemWidth":"200px","layoutType":"list","maintainSpaceWhenHidden":false,"margin":"0","maxHeight":"","numColumns":3,"overflowType":"scroll","padding":"0","primaryKeyFieldNameOverride":"value","showInEditor":false}},
"participation_project_save": {"uuid":"8bfc387f-eb8c-4f32-8d89-a78c5a47720b","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_details","^1K","body","^1L","00030","row",2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",6,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ t3_roles_view.value?.locked }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !t3_roles_view.value?.canSave }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Salva partecipazioni","tooltipText":""}},
"participation_project_toggle": {"uuid":"935c7c07-0f0e-4691-95d7-6964603a24b3","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_project_card","^1K","body","^1L","00030","row",0.2,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":false,"horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"style":["^15",["border","#53718c","background","#f8fafc"]],"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"{{ (t3_roles_view.value?.expanded === true && [\"project\"].includes(t3_roles_view.value?.kind)) ? \"Chiudi · Partecipazioni\" : \"Partecipazioni\" }}","tooltipText":""}},
"project_selection_context": {"uuid":"592730de-1fa6-459b-9c58-e84ea1c63c83","type":"widget","subtype":"ContainerWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_anagrafiche","^1K","body","^1L","00030","row",57.6,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"properties":{"_align":"start","_direction":"vertical","_disabledByIndex":["^A",[""]],"_flexWrap":false,"_gap":"8px","_hasMigratedNestedItems":true,"_hiddenByIndex":["^A",[""]],"_iconByIndex":["^A",[""]],"_iconPositionByIndex":["^A",[""]],"_ids":["^A",["00030"]],"_justify":"start","_labels":["^A",[""]],"_tooltipByIndex":["^A",[""]],"_type":"stack","_viewKeys":["^A",["View 1"]],"clickable":false,"currentViewIndex":null,"currentViewKey":null,"disabled":false,"disabledByIndex":[],"enableFullBleed":false,"events":["^A",[]],"footerPadding":"4px 12px","headerPadding":"0","heightType":"auto","hidden":false,"hiddenByIndex":[],"hoistFetching":false,"hovered":false,"iconByIndex":[],"iconPositionByIndex":[],"itemMode":"static","labels":[],"loading":false,"maintainSpaceWhenHidden":false,"margin":"0","overflowType":"scroll","padding":"0","showBody":true,"showBorder":false,"showFooter":false,"showFooterBorder":true,"showHeader":false,"showHeaderBorder":false,"showInEditor":false,"style":["^15",[]],"tooltipByIndex":[],"tooltipText":"","transition":"none","viewKeys":[],"views":[]}},
"projects_container_title": {"uuid":"26167386-1577-4eb8-b1c4-03c48b92d219","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","project_selection_context","^1K","body","^1L","00030","row",26.2,"col",0,"^1M",0.6,"^1N",3,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","auto","^1N",84,"^1M",24]]]],"previous_uuid":"74eb58fc-b00b-46ef-ac42-b10024685fa2"},
"select_entity": {"uuid":"f5c6d996-0642-47a2-84f5-4a6689be5af9","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",3.2,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",8,"^1R","fill","^1N",112,"^1M",8]]]]},
"select_inline_inactive_entity": {"uuid":"3179d38d-47fc-4834-ad21-ae2516d0511e","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_inactive_entity_choice","^1K","body","^1L","00030","row",0.6,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",104,"^1M",64]]]]},
"select_inline_inactive_project": {"uuid":"4b735a8d-fbc7-4f27-8ec2-907a46bb2176","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_inactive_project_choice","^1K","body","^1L","00030","row",0.6,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",104,"^1M",8]]]]},
"select_project": {"uuid":"68d8a923-adc1-4e70-9ee4-204adb684287","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",3,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",7,"^1R","fill","^1N",112,"^1M",8]]]]},
"select_t2_mode": {"uuid":"202ffa69-ac74-4e02-885c-974563d67588","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_t2_correlation","^1K","body","^1L","00030","row",1,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",4,"^1R","fill","^1N",39,"^1M",8]]]]},
"select_t2_operation": {"uuid":"d7d60000-a720-4744-8e25-990b352234a0","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_t2_correlation","^1K","body","^1L","00030","row",2.4000000000000004,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",6,"^1R","fill","^1N",39,"^1M",8]]]]},
"select1": {"uuid":"c22d5279-8d11-4c51-8dd4-206166c48fb1","type":"widget","subtype":"SelectWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",33.599999999999994,"col",0,"^1M",0.2,"^1N",4,"^1O",0,"^1P",["^ ","^1Q",5,"^1R","fill","^1N",334,"^1M",64]]]]},
"sintesi": {"uuid":"01c54a77-99af-433b-9d30-e8ab21983641","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","participation_event","^1K","body","^1L","00030","row",0,"col",0,"^1M",0.2,"^1N",12,"^1O",0,"^1P",["^ ","^1Q",0,"^1R","fill","^1N",480,"^1M",32]]]],"previous_uuid":"44dde8d3-73bd-449a-81a0-630474f0c7d1"},
"t2_operation_action": {"uuid":null,"type":"datasource","subtype":"JavascriptQuery","resource":null,"screen":"page1","position2":null},
"t3_event_resolution": {"uuid":null,"type":"state","subtype":"State","resource":null,"screen":"page1","position2":null,"properties":{"value":"{}"}},
"t3_read_event_exact": {"uuid":null,"type":"datasource","subtype":"RESTQuery","resource":"supabase_api_secure_test","screen":"page1","position2":null,"properties":{"_additionalScope":["^A",["t2_event_id"]],"allowedGroupIds":["^A",[]],"allowedGroups":["^A",[]],"body":"","bodyType":"none","cacheKeyTtl":"","changeset":"","changesetIsObject":false,"changesetObject":"","confirmationMessage":null,"cookies":"","data":null,"enableCaching":false,"enableErrorTransformer":false,"enableTransformer":false,"error":null,"errorTransformer":"return data.error","events":null,"finished":null,"forceResponseBase64":false,"functionDescription":null,"functionParameters":null,"headers":"[{\"key\":\"Accept\",\"value\":\"application/json\"}]","importedQueryDefaults":["^1>",[]],"importedQueryInputs":["^1>",[]],"isFetching":false,"isFunction":false,"isImported":false,"lastReceivedFromResourceAt":null,"metadata":null,"notificationDuration":"","offlineOptimisticResponse":null,"offlineQueryType":"None","offlineUserQueryInputs":"","openAPIOperationId":"","openAPIParams":"{}","openAPIRequestBody":"","openAPIResolvedSpec":"","overrideOrgCacheForUserCache":false,"paginationDataField":"","paginationEnabled":false,"paginationLimit":"","paginationPaginationField":"","playgroundQueryId":null,"playgroundQuerySaveId":"latest","playgroundQueryUuid":"","queryDisabled":"","queryDisabledMessage":"","queryFailureConditions":"","queryRefreshTime":"","queryRunOnSelectorUpdate":false,"queryRunTime":null,"queryThrottleTime":"750","queryTimeout":"10000","queryTriggerDelay":"0","rawData":null,"requestSentTimestamp":null,"requireConfirmation":false,"resourceNameOverride":"","resourceTypeOverride":null,"runWhenModelUpdates":false,"runWhenPageLoads":false,"runWhenPageLoadsDelay":"","servedFromCache":false,"showFailureToaster":false,"showLatestVersionUpdatedWarning":false,"showSuccessToaster":false,"showUpdateSetValueDynamicallyToggle":true,"streamResponse":false,"successMessage":"","timestamp":0,"transformer":"return data","type":"GET","updateSetValueDynamically":false,"version":2,"watchedParams":["^A",[]],"workflowId":null,"workflowParams":null,"workflowRunBodyType":"raw","workflowRunExecutionType":"sync"}},
"t3_read_roles": {"uuid":null,"type":"datasource","subtype":"SqlQueryUnified","resource":"supabase_pg_t2","screen":"page1","position2":null,"properties":{"_additionalScope":["^A",["t3_scope","t3_parent_id"]],"actionType":"","allowedGroupIds":["^A",[]],"allowedGroups":["^A",[]],"bulkUpdatePrimaryKey":"","cacheKeyTtl":"","changeset":"","changesetIsObject":false,"changesetObject":"","confirmationMessage":null,"data":null,"dataArray":["^A",[]],"doNotThrowOnNoOp":false,"editorMode":"sql","enableBulkUpdates":false,"enableCaching":false,"enableErrorTransformer":false,"enableTransformer":false,"error":null,"errorTransformer":"return data.error","events":null,"filterBy":"","finished":null,"functionDescription":null,"functionParameters":null,"importedQueryDefaults":["^1>",[]],"importedQueryInputs":["^1>",[]],"isFetching":false,"isFunction":false,"isImported":false,"lastReceivedFromResourceAt":null,"metadata":null,"notificationDuration":"","offlineOptimisticResponse":null,"offlineQueryType":"None","offlineUserQueryInputs":"","overrideOrgCacheForUserCache":false,"playgroundQueryId":null,"playgroundQuerySaveId":"latest","playgroundQueryUuid":"","queryDisabled":"","queryDisabledMessage":"","queryFailureConditions":"","queryRefreshTime":"","queryRunOnSelectorUpdate":false,"queryRunTime":null,"queryThrottleTime":"750","queryTimeout":"10000","queryTriggerDelay":"0","rawData":null,"recordId":"","records":"","requestSentTimestamp":null,"requireConfirmation":false,"resourceNameOverride":"","resourceTypeOverride":null,"runWhenModelUpdates":false,"runWhenPageLoads":false,"runWhenPageLoadsDelay":"","servedFromCache":false,"shouldEnableBatchQuerying":false,"shouldUseLegacySql":false,"showFailureToaster":true,"showLatestVersionUpdatedWarning":false,"showSuccessToaster":true,"showUpdateSetValueDynamicallyToggle":true,"streamResponse":false,"successMessage":"","tableName":"","timestamp":0,"transformer":"return data","updateSetValueDynamically":false,"warningCodes":["^A",[]],"watchedParams":["^A",[]],"workflowId":null,"workflowParams":null,"workflowRunBodyType":"raw","workflowRunExecutionType":"sync"}},
"t3_reconcile_event": {"uuid":"504f4f31-1356-470f-b92c-8123fb193688","type":"widget","subtype":"ButtonWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",3.6,"col",0,"^1M",0.2,"^1N",1,"^1O",0,"^1P",["^ ","^1Q",10,"^1R","fill","^1N",480,"^1M",56]]]],"properties":{"allowWrap":true,"ariaLabel":"","clickable":false,"disabled":"{{ confirm_event.isFetching || t3_roles_action.isFetching }}","events":"vedere handler per ID nel registro T3","heightType":"fixed","hidden":"{{ !Object.hasOwn(t3_event_resolution.value || {}, (edit_mode.data === true ? \"event:\" + editing_event.data?.id : \"new\")) || t3_event_resolution.value?.[(edit_mode.data === true ? \"event:\" + editing_event.data?.id : \"new\")] === true }}","horizontalAlign":"stretch","iconAfter":"","iconBefore":"","loaderPosition":"auto","loading":false,"maintainSpaceWhenHidden":false,"margin":"4px 8px","showInEditor":false,"styleVariant":"outline","submit":false,"submitTargetId":null,"text":"Verifica esito partecipazioni","tooltipText":""}},
"t3_role_catalog": {"uuid":null,"type":"datasource","subtype":"SqlQueryUnified","resource":"supabase_pg_t2","screen":"page1","position2":null,"properties":{"_additionalScope":["^A",["t3_scope"]],"actionType":"","allowedGroupIds":["^A",[]],"allowedGroups":["^A",[]],"bulkUpdatePrimaryKey":"","cacheKeyTtl":"","changeset":"","changesetIsObject":false,"changesetObject":"","confirmationMessage":null,"data":null,"dataArray":["^A",[]],"doNotThrowOnNoOp":false,"editorMode":"sql","enableBulkUpdates":false,"enableCaching":false,"enableErrorTransformer":false,"enableTransformer":false,"error":null,"errorTransformer":"return data.error","events":null,"filterBy":"","finished":null,"functionDescription":null,"functionParameters":null,"importedQueryDefaults":["^1>",[]],"importedQueryInputs":["^1>",[]],"isFetching":false,"isFunction":false,"isImported":false,"lastReceivedFromResourceAt":null,"metadata":null,"notificationDuration":"","offlineOptimisticResponse":null,"offlineQueryType":"None","offlineUserQueryInputs":"","overrideOrgCacheForUserCache":false,"playgroundQueryId":null,"playgroundQuerySaveId":"latest","playgroundQueryUuid":"","queryDisabled":"","queryDisabledMessage":"","queryFailureConditions":"","queryRefreshTime":"","queryRunOnSelectorUpdate":false,"queryRunTime":null,"queryThrottleTime":"750","queryTimeout":"10000","queryTriggerDelay":"0","rawData":null,"recordId":"","records":"","requestSentTimestamp":null,"requireConfirmation":false,"resourceNameOverride":"","resourceTypeOverride":null,"runWhenModelUpdates":false,"runWhenPageLoads":false,"runWhenPageLoadsDelay":"","servedFromCache":false,"shouldEnableBatchQuerying":false,"shouldUseLegacySql":false,"showFailureToaster":true,"showLatestVersionUpdatedWarning":false,"showSuccessToaster":true,"showUpdateSetValueDynamicallyToggle":true,"streamResponse":false,"successMessage":"","tableName":"","timestamp":0,"transformer":"return data","updateSetValueDynamically":false,"warningCodes":["^A",[]],"watchedParams":["^A",[]],"workflowId":null,"workflowParams":null,"workflowRunBodyType":"raw","workflowRunExecutionType":"sync"}},
"t3_roles_action": {"uuid":null,"type":"datasource","subtype":"JavascriptQuery","resource":null,"screen":"page1","position2":null,"properties":{"_additionalScope":["^A",["t3_action","t3_choice"]],"allowedGroupIds":["^A",[]],"allowedGroups":["^A",[]],"cacheKeyTtl":"","changeset":"","changesetIsObject":false,"changesetObject":"","confirmationMessage":null,"data":null,"enableCaching":false,"enableErrorTransformer":false,"enableTransformer":false,"error":null,"errorTransformer":"return data.error","events":["^A",[]],"finished":null,"functionDescription":null,"functionParameters":null,"importedQueryDefaults":["^1>",[]],"importedQueryInputs":["^1>",[]],"isFetching":false,"isFunction":false,"isImported":false,"lastReceivedFromResourceAt":null,"metadata":null,"notificationDuration":4.5,"offlineOptimisticResponse":null,"offlineQueryType":"None","offlineUserQueryInputs":"","overrideOrgCacheForUserCache":false,"playgroundQueryId":null,"playgroundQuerySaveId":"latest","playgroundQueryUuid":"","queryDisabled":"","queryDisabledMessage":"","queryFailureConditions":"","queryRefreshTime":"","queryRunOnSelectorUpdate":false,"queryRunTime":null,"queryThrottleTime":"750","queryTimeout":"10000","queryTriggerDelay":"0","rawData":null,"requestSentTimestamp":null,"requireConfirmation":false,"resourceNameOverride":"","resourceTypeOverride":null,"runWhenModelUpdates":false,"runWhenPageLoads":false,"runWhenPageLoadsDelay":"","servedFromCache":false,"showFailureToaster":true,"showLatestVersionUpdatedWarning":false,"showSuccessToaster":false,"showUpdateSetValueDynamicallyToggle":true,"streamResponse":false,"successMessage":"","timestamp":0,"transformer":"return data","updateSetValueDynamically":false,"watchedParams":["^A",[]],"workflowId":null,"workflowParams":null,"workflowRunBodyType":"raw","workflowRunExecutionType":"sync"}},
"t3_roles_state": {"uuid":null,"type":"state","subtype":"State","resource":null,"screen":"page1","position2":null,"properties":{"value":null}},
"t3_roles_view": {"uuid":null,"type":"function","subtype":"Function","resource":null,"screen":"page1","position2":null,"properties":{"runBehavior":"throttled","value":""}},
"t3_save_event": {"uuid":null,"type":"datasource","subtype":"SqlQueryUnified","resource":"supabase_pg_t2","screen":"page1","position2":null,"properties":{"_additionalScope":["^A",["t3_event_id","t3_expected_event","t3_event","t3_open_operation","t3_expected_pairs","t3_desired_pairs","t3_operation_pairs"]],"actionType":"","allowedGroupIds":["^A",[]],"allowedGroups":["^A",[]],"bulkUpdatePrimaryKey":"","cacheKeyTtl":"","changeset":"","changesetIsObject":false,"changesetObject":"","confirmationMessage":null,"data":null,"dataArray":["^A",[]],"doNotThrowOnNoOp":false,"editorMode":"sql","enableBulkUpdates":false,"enableCaching":false,"enableErrorTransformer":false,"enableTransformer":false,"error":null,"errorTransformer":"return data.error","events":null,"filterBy":"","finished":null,"functionDescription":null,"functionParameters":null,"importedQueryDefaults":["^1>",[]],"importedQueryInputs":["^1>",[]],"isFetching":false,"isFunction":false,"isImported":false,"lastReceivedFromResourceAt":null,"metadata":null,"notificationDuration":"","offlineOptimisticResponse":null,"offlineQueryType":"None","offlineUserQueryInputs":"","overrideOrgCacheForUserCache":false,"playgroundQueryId":null,"playgroundQuerySaveId":"latest","playgroundQueryUuid":"","queryDisabled":"","queryDisabledMessage":"","queryFailureConditions":"","queryRefreshTime":"","queryRunOnSelectorUpdate":false,"queryRunTime":null,"queryThrottleTime":"750","queryTimeout":"10000","queryTriggerDelay":"0","rawData":null,"recordId":"","records":"","requestSentTimestamp":null,"requireConfirmation":false,"resourceNameOverride":"","resourceTypeOverride":null,"runWhenModelUpdates":false,"runWhenPageLoads":false,"runWhenPageLoadsDelay":"","servedFromCache":false,"shouldEnableBatchQuerying":false,"shouldUseLegacySql":false,"showFailureToaster":true,"showLatestVersionUpdatedWarning":false,"showSuccessToaster":true,"showUpdateSetValueDynamicallyToggle":true,"streamResponse":false,"successMessage":"","tableName":"","timestamp":0,"transformer":"return data","updateSetValueDynamically":false,"warningCodes":["^A",[]],"watchedParams":["^A",[]],"workflowId":null,"workflowParams":null,"workflowRunBodyType":"raw","workflowRunExecutionType":"sync"}},
"t3_set_operation_roles": {"uuid":null,"type":"datasource","subtype":"SqlQueryUnified","resource":"supabase_pg_t2","screen":"page1","position2":null,"properties":{"_additionalScope":["^A",["t3_parent_id","t3_expected_pairs","t3_desired_pairs"]],"actionType":"","allowedGroupIds":["^A",[]],"allowedGroups":["^A",[]],"bulkUpdatePrimaryKey":"","cacheKeyTtl":"","changeset":"","changesetIsObject":false,"changesetObject":"","confirmationMessage":null,"data":null,"dataArray":["^A",[]],"doNotThrowOnNoOp":false,"editorMode":"sql","enableBulkUpdates":false,"enableCaching":false,"enableErrorTransformer":false,"enableTransformer":false,"error":null,"errorTransformer":"return data.error","events":null,"filterBy":"","finished":null,"functionDescription":null,"functionParameters":null,"importedQueryDefaults":["^1>",[]],"importedQueryInputs":["^1>",[]],"isFetching":false,"isFunction":false,"isImported":false,"lastReceivedFromResourceAt":null,"metadata":null,"notificationDuration":"","offlineOptimisticResponse":null,"offlineQueryType":"None","offlineUserQueryInputs":"","overrideOrgCacheForUserCache":false,"playgroundQueryId":null,"playgroundQuerySaveId":"latest","playgroundQueryUuid":"","queryDisabled":"","queryDisabledMessage":"","queryFailureConditions":"","queryRefreshTime":"","queryRunOnSelectorUpdate":false,"queryRunTime":null,"queryThrottleTime":"750","queryTimeout":"10000","queryTriggerDelay":"0","rawData":null,"recordId":"","records":"","requestSentTimestamp":null,"requireConfirmation":false,"resourceNameOverride":"","resourceTypeOverride":null,"runWhenModelUpdates":false,"runWhenPageLoads":false,"runWhenPageLoadsDelay":"","servedFromCache":false,"shouldEnableBatchQuerying":false,"shouldUseLegacySql":false,"showFailureToaster":true,"showLatestVersionUpdatedWarning":false,"showSuccessToaster":true,"showUpdateSetValueDynamicallyToggle":true,"streamResponse":false,"successMessage":"","tableName":"","timestamp":0,"transformer":"return data","updateSetValueDynamically":false,"warningCodes":["^A",[]],"watchedParams":["^A",[]],"workflowId":null,"workflowParams":null,"workflowRunBodyType":"raw","workflowRunExecutionType":"sync"}},
"t3_set_project_roles": {"uuid":null,"type":"datasource","subtype":"SqlQueryUnified","resource":"supabase_pg_t2","screen":"page1","position2":null,"properties":{"_additionalScope":["^A",["t3_parent_id","t3_expected_pairs","t3_desired_pairs"]],"actionType":"","allowedGroupIds":["^A",[]],"allowedGroups":["^A",[]],"bulkUpdatePrimaryKey":"","cacheKeyTtl":"","changeset":"","changesetIsObject":false,"changesetObject":"","confirmationMessage":null,"data":null,"dataArray":["^A",[]],"doNotThrowOnNoOp":false,"editorMode":"sql","enableBulkUpdates":false,"enableCaching":false,"enableErrorTransformer":false,"enableTransformer":false,"error":null,"errorTransformer":"return data.error","events":null,"filterBy":"","finished":null,"functionDescription":null,"functionParameters":null,"importedQueryDefaults":["^1>",[]],"importedQueryInputs":["^1>",[]],"isFetching":false,"isFunction":false,"isImported":false,"lastReceivedFromResourceAt":null,"metadata":null,"notificationDuration":"","offlineOptimisticResponse":null,"offlineQueryType":"None","offlineUserQueryInputs":"","overrideOrgCacheForUserCache":false,"playgroundQueryId":null,"playgroundQuerySaveId":"latest","playgroundQueryUuid":"","queryDisabled":"","queryDisabledMessage":"","queryFailureConditions":"","queryRefreshTime":"","queryRunOnSelectorUpdate":false,"queryRunTime":null,"queryThrottleTime":"750","queryTimeout":"10000","queryTriggerDelay":"0","rawData":null,"recordId":"","records":"","requestSentTimestamp":null,"requireConfirmation":false,"resourceNameOverride":"","resourceTypeOverride":null,"runWhenModelUpdates":false,"runWhenPageLoads":false,"runWhenPageLoadsDelay":"","servedFromCache":false,"shouldEnableBatchQuerying":false,"shouldUseLegacySql":false,"showFailureToaster":true,"showLatestVersionUpdatedWarning":false,"showSuccessToaster":true,"showUpdateSetValueDynamicallyToggle":true,"streamResponse":false,"successMessage":"","tableName":"","timestamp":0,"transformer":"return data","updateSetValueDynamically":false,"warningCodes":["^A",[]],"watchedParams":["^A",[]],"workflowId":null,"workflowParams":null,"workflowRunBodyType":"raw","workflowRunExecutionType":"sync"}},
"t3_terminal_events": {"uuid":null,"type":"datasource","subtype":"RESTQuery","resource":"supabase_api_secure_test","screen":"page1","position2":null,"properties":{"_additionalScope":["^A",["t3_offset"]],"allowedGroupIds":["^A",[]],"allowedGroups":["^A",[]],"body":"","bodyType":"none","cacheKeyTtl":"","changeset":"","changesetIsObject":false,"changesetObject":"","confirmationMessage":null,"cookies":"","data":null,"enableCaching":false,"enableErrorTransformer":false,"enableTransformer":false,"error":null,"errorTransformer":"return data.error","events":null,"finished":null,"forceResponseBase64":false,"functionDescription":null,"functionParameters":null,"headers":"[{\"key\":\"Accept\",\"value\":\"application/json\"}]","importedQueryDefaults":["^1>",[]],"importedQueryInputs":["^1>",[]],"isFetching":false,"isFunction":false,"isImported":false,"lastReceivedFromResourceAt":null,"metadata":null,"notificationDuration":"","offlineOptimisticResponse":null,"offlineQueryType":"None","offlineUserQueryInputs":"","openAPIOperationId":"","openAPIParams":"{}","openAPIRequestBody":"","openAPIResolvedSpec":"","overrideOrgCacheForUserCache":false,"paginationDataField":"","paginationEnabled":false,"paginationLimit":"","paginationPaginationField":"","playgroundQueryId":null,"playgroundQuerySaveId":"latest","playgroundQueryUuid":"","queryDisabled":"","queryDisabledMessage":"","queryFailureConditions":"","queryRefreshTime":"","queryRunOnSelectorUpdate":false,"queryRunTime":null,"queryThrottleTime":"750","queryTimeout":"10000","queryTriggerDelay":"0","rawData":null,"requestSentTimestamp":null,"requireConfirmation":false,"resourceNameOverride":"","resourceTypeOverride":null,"runWhenModelUpdates":false,"runWhenPageLoads":false,"runWhenPageLoadsDelay":"","servedFromCache":false,"showFailureToaster":false,"showLatestVersionUpdatedWarning":false,"showSuccessToaster":false,"showUpdateSetValueDynamicallyToggle":true,"streamResponse":false,"successMessage":"","timestamp":0,"transformer":"return data","type":"GET","updateSetValueDynamically":false,"version":2,"watchedParams":["^A",[]],"workflowId":null,"workflowParams":null,"workflowRunBodyType":"raw","workflowRunExecutionType":"sync"}},
"table_entities_anag": {"uuid":"7d65f454-0b18-4a2e-899c-6bdcabe1ef51","type":"widget","subtype":"TableWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_anagrafiche","^1K","body","^1L","00030","row",18.2,"col",0,"^1M",8,"^1N",8,"^1O",0,"^1P",["^ ","^1Q",11,"^1R","fill","^1N",224,"^1M",320]]]]},
"table_projects_anag": {"uuid":"78d0eec5-0b31-4522-9423-5211d39baa5e","type":"widget","subtype":"TableWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","project_selection_context","^1K","body","^1L","00030","row",0,"col",0,"^1M",8,"^1N",8,"^1O",0,"^1P",["^ ","^1Q",2,"^1R","fill","^1N",224,"^1M",320]]]],"previous_uuid":"24d94cae-0af5-446a-885a-29729beffa14"},
"text_event_data_title": {"uuid":"94fdd943-6b2f-4db3-831a-dc32e0381626","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_input","^1K","body","^1L","00030","row",34.800000000000004,"col",0,"^1M",0.6,"^1N",3,"^1O",0,"^1P",["^ ","^1Q",4,"^1R","fixed","^1N",317,"^1M",24]]]]},
"text_project_detail_anag": {"uuid":"516f701e-2b84-44c8-b24a-3def8cc7b383","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","project_selection_context","^1K","body","^1L","00030","row",12.6,"col",0,"^1M",0.6,"^1N",3,"^1O",0,"^1P",["^ ","^1Q",3,"^1R","fill","^1N",251.25,"^1M",24]]]],"previous_uuid":"def865ca-efd6-40a3-81b6-d98ca0d28429"},
"txt_t2_catalogue": {"uuid":"075e9946-f070-4087-b28b-2b85432c7ed3","type":"widget","subtype":"TextWidget2","resource":null,"screen":"page1","position2":["^0",["^ ","n","position2","v",["^ ","^18","stack","^1D","container_t2_correlation","^1K","body","^1L","00030","row",3.6,"col",0,"^1M",0.6,"^1N",3,"^1O",0,"^1P",["^ ","^1Q",1,"^1R","fill","^1N",29,"^1M",24]]]]}
}
```

</details>

## Q2 — configurazioni native finali

Le configurazioni storiche Q2 seguenti conservano il punto di partenza. Per ogni proprietà sostituita da T3 prevale il [registro T3](LOGOS_RETOOL_RUNTIME_REAL.md#cablaggio-corrente-t3). Il [registro dei componenti](#componenti-e-posizioni-t3) identifica anche i nuovi UUID e le posizioni. Per i campi e gli handler toccati da T2 valgono il contratto ibrido e la [ricevuta per oggetto](LOGOS_RETOOL_RUNTIME_REAL.md#wiring-t2-retool). I blocchi Q2 sono integrali salvo le sole proprietà espressamente delegate alla madre indicata: reinserendole dai rispettivi blocchi sorgente si ricostruisce esattamente il modello nativo decodificato. Il JSON non è un nuovo oggetto Retool né un import applicabile. Il source completo senza deleghe è conservato in source_evidence/native_final_widgets.json del lotto.

UUID, parent/view, ordinal, row, dimensioni e metadati sono quelli realmente assegnati. Nelle copie native STEP 3-B row/height sono rappresentati con fattore 5 rispetto all’export originale: non confondere le due serializzazioni o forzare coordinate nominali. Nessun drag/riordino nel consolidamento documentale.

| ID | UUID | Parent / view | Ordinal |
| --- | --- | --- | --- |
| `container_inactive_associations` | `e1da2257-12e0-4de9-b643-2fa3274c68ea` | `container_input` / `00030` | `0` |
| `sintesi` | `44dde8d3-73bd-449a-81a0-630474f0c7d1` | `container_inactive_associations` / `00030` | `0` |
| `container_inactive_project_choice` | `5c19aba3-e538-49a0-ba41-9e0250056696` | `container_inactive_associations` / `00030` | `1` |
| `text_inline_inactive_project` | `143f41f0-94e7-4419-963d-089064de49bd` | `container_inactive_project_choice` / `00030` | `0` |
| `select_inline_inactive_project` | `4b735a8d-fbc7-4f27-8ec2-907a46bb2176` | `container_inactive_project_choice` / `00030` | `1` |
| `container_inactive_entity_choice` | `bc6e28c9-4c34-467b-9f58-09dff103a508` | `container_inactive_associations` / `00030` | `2` |
| `text_inline_inactive_entity` | `2b8370fd-49a5-49ce-9d80-9da7e2e729ee` | `container_inactive_entity_choice` / `00030` | `0` |
| `select_inline_inactive_entity` | `3179d38d-47fc-4834-ad21-ae2516d0511e` | `container_inactive_entity_choice` / `00030` | `1` |
| `toggle_manual_associations` | `23336781-75d2-4090-b9b6-3aa659bfb6b3` | `container_input` / `00030` | `6` |
| `select1` | `c22d5279-8d11-4c51-8dd4-206166c48fb1` | `container_input` / `00030` | `5` |
| `select_project` | `68d8a923-adc1-4e70-9ee4-204adb684287` | `container_input` / `00030` | `7` |
| `select_entity` | `f5c6d996-0642-47a2-84f5-4a6689be5af9` | `container_input` / `00030` | `8` |
| `button_input_confirm` | `503dbbe3-64c4-4fbc-a345-59e560f2615b` | `container_input` / `00030` | `9` |
| `input_home` | `50132396-de46-4bc4-b400-65bfb4967927` | `container_home` / `00030` | `0` |
| `input_raw` | `3c1d1f78-3088-4075-b1f7-b4030f22eddd` | `container_input` / `00030` | `1` |
| `btn_cancel_edit` | `c6c2aa84-6fdd-4897-8435-fa0ac8fde7ca` | `container_input` / `00030` | `10` |
| `btn_cancel_input_home` | `e275c435-c1ec-45e0-82c7-b602f289d566` | `container_input` / `00030` | `11` |
| `button_handle_attivita` | `11500a68-3e79-48f7-b319-e912a7eda900` | `container_attivita` / `00030` | `2` |
| `btn_edit` | `807c76b2-fc32-4305-a557-0c25c6864f95` | `container_events` / `00030` | `0` |
| `btn_nav_home` | `4dfd5d60-8609-4768-b23e-b72598949992` | `container_app_nav` / `00030` | `0` |
| `btn_nav_events` | `57b1c29f-9673-4c1f-8f2a-d60b9db67e8e` | `container_app_nav` / `00030` | `1` |
| `btn_command_go_events` | `4c5e7f42-99c8-4b14-a107-7c7e7743322f` | `container_command_intent` / `00030` | `10` |
| `btn_nav_anagrafiche` | `d6f46932-e0fe-4f10-bae6-aa8c7c8e96f1` | `container_app_nav` / `00030` | `2` |
| `btn_create_project_inline` | `c7502901-202d-4a69-b585-80a16cb6dc5d` | `container_association_suggestions` / `00030` | `10` |
| `btn_create_entity_inline` | `b6c6470e-8251-4695-953e-911a2631d05b` | `container_association_suggestions` / `00030` | `5` |
| `btn_command_create_project` | `e0c26d19-8a9b-4d00-b53e-7244cb6f37be` | `container_command_intent` / `00030` | `13` |
| `btn_command_create_entity` | `db1cf20d-1305-4637-ab8a-1a6d408a70d7` | `container_command_intent` / `00030` | `12` |
| `create_suggestion_hint` | `25859f72-bb0b-4757-9f29-b1c12114fa14` | `container_association_suggestions` / `00030` | `1` |
| `container_association_suggestions` | `4c0fd7b0-0621-439c-a716-f91ba0c7d8eb` | `container_input` / `00030` | `3` |
| `btn_open_project_create` | `d84075c0-25cb-48b5-9ec9-4085376242cb` | `container_association_suggestions` / `00030` | `12` |
| `btn_open_entity_create` | `6c1c7634-6964-4b3d-be15-9e78af50347f` | `container_association_suggestions` / `00030` | `13` |
| `btn_cancel_project_create` | `5f53c58c-5237-460a-8836-c4a1fb500e34` | `container_association_suggestions` / `00030` | `14` |
| `text_event_data_title` | `94fdd943-6b2f-4db3-831a-dc32e0381626` | `container_input` / `00030` | `4` |

### Configurazioni e handler finali

```json
{
  "container_inactive_associations": {
    "native_configuration_except_delegated_properties": {
      "id": "container_inactive_associations",
      "uuid": "e1da2257-12e0-4de9-b643-2fa3274c68ea",
      "_comment": null,
      "type": "widget",
      "subtype": "ContainerWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "_direction": "vertical",
        "_disabledByIndex": [
          ""
        ],
        "heightType": "auto",
        "currentViewKey": null,
        "iconByIndex": [],
        "_flexWrap": false,
        "clickable": false,
        "_iconByIndex": [
          ""
        ],
        "headerPadding": "4px 12px",
        "showFooterBorder": true,
        "_align": "center",
        "enableFullBleed": false,
        "showBorder": true,
        "hidden": "{{ !input_analysis_result.value?.analysis || input_analysis_result.value?.mode?.effectiveIsCommandFlow }}",
        "showHeader": false,
        "hoistFetching": false,
        "margin": "0",
        "views": [],
        "showInEditor": false,
        "tooltipText": "",
        "padding": "12px",
        "_justify": "start",
        "style": {
          "background": "#ffffff",
          "border": "#e5e7eb",
          "borderRadius": "10px"
        },
        "hiddenByIndex": [],
        "_hiddenByIndex": [
          ""
        ],
        "currentViewIndex": null,
        "_hasMigratedNestedItems": true,
        "transition": "none",
        "showHeaderBorder": true,
        "footerPadding": "4px 12px",
        "itemMode": "static",
        "_gap": "8px",
        "_tooltipByIndex": [
          ""
        ],
        "tooltipByIndex": [],
        "showFooter": false,
        "_viewKeys": [
          "View 1"
        ],
        "_type": "stack",
        "events": {},
        "_ids": [
          "00030"
        ],
        "viewKeys": [],
        "iconPositionByIndex": [],
        "_iconPositionByIndex": [
          ""
        ],
        "hovered": false,
        "loading": false,
        "overflowType": "scroll",
        "disabled": false,
        "_labels": [
          ""
        ],
        "disabledByIndex": [],
        "maintainSpaceWhenHidden": false,
        "showBody": true,
        "labels": []
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 140,
        "col": 0,
        "height": 19,
        "width": 6,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 0,
          "widthType": "fill",
          "width": 168,
          "height": 40
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1795013327343",
      "updatedAt": "~m1795037070280",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "sintesi": {
    "native_configuration_except_delegated_properties": {
      "id": "sintesi",
      "uuid": "44dde8d3-73bd-449a-81a0-630474f0c7d1",
      "_comment": null,
      "type": "widget",
      "subtype": "TextWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "left",
        "hidden": "{{ !input_analysis_result.value?.analysis || input_analysis_result.value?.mode?.effectiveIsCommandFlow }}",
        "imageWidth": "fit",
        "margin": "4px 8px",
        "showInEditor": false,
        "verticalAlign": "center",
        "tooltipText": "",
        "ariaLive": "off",
        "disableMarkdown": false,
        "overflowType": "scroll",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_inactive_associations",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 90,
        "col": 0,
        "height": 3,
        "width": 3,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 0,
          "widthType": "fill",
          "width": 260,
          "height": 24
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1774703520012",
      "updatedAt": "~m1795127942720",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {
      "template.value": {
        "mother": "06_LOGOS_View_Preview_System.md",
        "anchor": "q2-source-sintesi-value",
        "sha256_utf8_LF": "f2724be8b9cd9ad76967c0af11744bc4c0261403060996fb185112cf79b26dcb"
      }
    }
  },
  "container_inactive_project_choice": {
    "native_configuration_except_delegated_properties": {
      "id": "container_inactive_project_choice",
      "uuid": "5c19aba3-e538-49a0-ba41-9e0250056696",
      "_comment": null,
      "type": "widget",
      "subtype": "ContainerWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "_direction": "vertical",
        "_disabledByIndex": [
          ""
        ],
        "heightType": "auto",
        "currentViewKey": null,
        "iconByIndex": [],
        "_flexWrap": false,
        "clickable": false,
        "_iconByIndex": [
          ""
        ],
        "headerPadding": "4px 12px",
        "showFooterBorder": true,
        "_align": "center",
        "enableFullBleed": false,
        "showBorder": true,
        "hidden": "{{ !input_analysis_result.value?.analysis || !input_analysis_result.value?.readiness?.canShowEventPreview || !input_analysis_result.value?.association?.project?.requiresDecision }}",
        "showHeader": false,
        "hoistFetching": false,
        "margin": "0",
        "views": [],
        "showInEditor": false,
        "tooltipText": "",
        "padding": "12px",
        "_justify": "start",
        "style": {
          "background": "#fffbeb",
          "border": "highlight",
          "borderRadius": "10px"
        },
        "hiddenByIndex": [],
        "_hiddenByIndex": [
          ""
        ],
        "currentViewIndex": null,
        "_hasMigratedNestedItems": true,
        "transition": "none",
        "showHeaderBorder": true,
        "footerPadding": "4px 12px",
        "itemMode": "static",
        "_gap": "8px",
        "_tooltipByIndex": [
          ""
        ],
        "tooltipByIndex": [],
        "showFooter": false,
        "_viewKeys": [
          "View 1"
        ],
        "_type": "stack",
        "events": {},
        "_ids": [
          "00030"
        ],
        "viewKeys": [],
        "iconPositionByIndex": [],
        "_iconPositionByIndex": [
          ""
        ],
        "hovered": false,
        "loading": false,
        "overflowType": "scroll",
        "disabled": false,
        "_labels": [
          ""
        ],
        "disabledByIndex": [],
        "maintainSpaceWhenHidden": false,
        "showBody": true,
        "labels": []
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_inactive_associations",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 93,
        "col": 0,
        "height": 19,
        "width": 6,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 1,
          "widthType": "fill",
          "width": 156,
          "height": 40
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1795113263687",
      "updatedAt": "~m1795127729633",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "text_inline_inactive_project": {
    "native_configuration_except_delegated_properties": {
      "id": "text_inline_inactive_project",
      "uuid": "143f41f0-94e7-4419-963d-089064de49bd",
      "_comment": null,
      "type": "widget",
      "subtype": "TextWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "left",
        "hidden": "{{ !input_analysis_result.value?.association?.project?.requiresDecision }}",
        "imageWidth": "fit",
        "margin": "4px 8px",
        "showInEditor": false,
        "verticalAlign": "center",
        "tooltipText": "",
        "value": "{{ (() => { const entry = input_analysis_result.value?.association?.project; const escape = value => String(value || \"\").replace(/&/g,\"&amp;\").replace(/</g,\"&lt;\").replace(/>/g,\"&gt;\").replace(/\"/g,\"&quot;\").replace(/'/g,\"&#39;\"); return `<div style=\"font-weight:600;color:#92400e;font-size:13px;margin-bottom:6px;\">Associazione progetto</div><div style=\"color:#1f1a17;font-size:13px;line-height:1.45;\">${escape(entry?.message)}</div><div style=\"color:#64748b;font-size:12px;line-height:1.4;margin-top:6px;\">${escape(entry?.information)}</div>`; })() }}",
        "ariaLive": "off",
        "disableMarkdown": false,
        "overflowType": "scroll",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_inactive_project_choice",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 0,
        "col": 0,
        "height": 3,
        "width": 3,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 0,
          "widthType": "fill",
          "width": 78,
          "height": 24
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1795116293261",
      "updatedAt": "~m1795127878505",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "select_inline_inactive_project": {
    "native_configuration_except_delegated_properties": {
      "id": "select_inline_inactive_project",
      "uuid": "4b735a8d-fbc7-4f27-8ec2-907a46bb2176",
      "_comment": null,
      "type": "widget",
      "subtype": "SelectWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "imageByIndex": [],
        "_disabledByIndex": [
          "",
          ""
        ],
        "showSelectionIndicator": true,
        "_values": [
          "{{ input_analysis_result.value?.association?.project?.choiceValues?.link || \"unavailable:project:link\" }}",
          "{{ input_analysis_result.value?.association?.project?.choiceValues?.skip || \"unavailable:project:skip\" }}"
        ],
        "iconByIndex": [],
        "values": [],
        "readOnly": false,
        "clearInputValueOnChange": false,
        "iconAfter": "",
        "_iconByIndex": [
          "",
          ""
        ],
        "overlayMinWidth": null,
        "allowDeselect": false,
        "inputValue": "",
        "hidden": "{{ !input_analysis_result.value?.association?.project?.requiresDecision }}",
        "customValidation": "{{ (() => { const entry = input_analysis_result.value?.association?.project; if (!entry?.requiresDecision) return \"\"; return typeof self.value === \"string\" && self.value && [entry.choiceValues?.link, entry.choiceValues?.skip].includes(self.value) ? \"\" : self.value ? \"I dati sono cambiati: ripeti la scelta.\" : \"Scegli Collega oppure Non collegare.\"; })() }}",
        "data": [],
        "searchMode": "fuzzy",
        "hideValidationMessage": false,
        "fallbackTextByIndex": [],
        "textBefore": "",
        "_fallbackTextByIndex": [
          "",
          ""
        ],
        "selectedItem": null,
        "validationMessage": "",
        "margin": "4px 8px",
        "automaticItemColors": false,
        "itemAdornmentShape": "circle",
        "textAfter": "",
        "showInEditor": false,
        "showClear": false,
        "tooltipText": "",
        "labelAlign": "left",
        "formDataKey": "{{ self.id }}",
        "value": null,
        "hiddenByIndex": [],
        "labelCaption": "",
        "labelWidth": "33",
        "deprecatedLabels": [],
        "_hiddenByIndex": [
          "",
          ""
        ],
        "placeholder": "Scegli come proseguire",
        "_captionByIndex": [
          "",
          ""
        ],
        "itemAdornmentSize": "auto",
        "label": "Associazione progetto",
        "_hasMigratedNestedItems": true,
        "captionByIndex": [],
        "_validate": false,
        "itemMode": "static",
        "labelWidthUnit": "%",
        "allowCustomValue": false,
        "invalid": false,
        "selectedIndex": null,
        "_tooltipByIndex": [
          "",
          ""
        ],
        "_colorByIndex": [
          "",
          ""
        ],
        "tooltipByIndex": [],
        "iconBefore": "",
        "colorByIndex": [],
        "selectedLabel": "",
        "events": {},
        "_ids": [
          "00030",
          "00031"
        ],
        "emptyMessage": "No options",
        "overlayMaxHeight": 375,
        "loading": false,
        "disabled": "{{ confirm_event.isFetching }}",
        "labelPosition": "top",
        "_labels": [
          "Collega",
          "Non collegare"
        ],
        "labelWrap": true,
        "disabledValues": [],
        "disabledByIndex": [],
        "maintainSpaceWhenHidden": false,
        "_imageByIndex": [
          "",
          ""
        ],
        "required": true,
        "labels": []
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_inactive_project_choice",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 3,
        "col": 0,
        "height": 1,
        "width": 4,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 1,
          "widthType": "fill",
          "width": 104,
          "height": 8
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1795116391027",
      "updatedAt": "~m1795121674658",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "container_inactive_entity_choice": {
    "native_configuration_except_delegated_properties": {
      "id": "container_inactive_entity_choice",
      "uuid": "bc6e28c9-4c34-467b-9f58-09dff103a508",
      "_comment": null,
      "type": "widget",
      "subtype": "ContainerWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "_direction": "vertical",
        "_disabledByIndex": [
          ""
        ],
        "heightType": "auto",
        "currentViewKey": null,
        "iconByIndex": [],
        "_flexWrap": false,
        "clickable": false,
        "_iconByIndex": [
          ""
        ],
        "headerPadding": "4px 12px",
        "showFooterBorder": true,
        "_align": "center",
        "enableFullBleed": false,
        "showBorder": true,
        "hidden": "{{ !input_analysis_result.value?.analysis || !input_analysis_result.value?.readiness?.canShowEventPreview || !input_analysis_result.value?.association?.entity?.requiresDecision }}",
        "showHeader": false,
        "hoistFetching": false,
        "margin": "0",
        "views": [],
        "showInEditor": false,
        "tooltipText": "",
        "padding": "12px",
        "_justify": "start",
        "style": {
          "background": "#fffbeb",
          "border": "highlight",
          "borderRadius": "10px"
        },
        "hiddenByIndex": [],
        "_hiddenByIndex": [
          ""
        ],
        "currentViewIndex": null,
        "_hasMigratedNestedItems": true,
        "transition": "none",
        "showHeaderBorder": true,
        "footerPadding": "4px 12px",
        "itemMode": "static",
        "_gap": "8px",
        "_tooltipByIndex": [
          ""
        ],
        "tooltipByIndex": [],
        "showFooter": false,
        "_viewKeys": [
          "View 1"
        ],
        "_type": "stack",
        "events": {},
        "_ids": [
          "00030"
        ],
        "viewKeys": [],
        "iconPositionByIndex": [],
        "_iconPositionByIndex": [
          ""
        ],
        "hovered": false,
        "loading": false,
        "overflowType": "scroll",
        "disabled": false,
        "_labels": [
          ""
        ],
        "disabledByIndex": [],
        "maintainSpaceWhenHidden": false,
        "showBody": true,
        "labels": []
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_inactive_associations",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 112,
        "col": 0,
        "height": 19,
        "width": 6,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 2,
          "widthType": "fill",
          "width": 156,
          "height": 40
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1795111963895",
      "updatedAt": "~m1795127868566",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "text_inline_inactive_entity": {
    "native_configuration_except_delegated_properties": {
      "id": "text_inline_inactive_entity",
      "uuid": "2b8370fd-49a5-49ce-9d80-9da7e2e729ee",
      "_comment": null,
      "type": "widget",
      "subtype": "TextWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "left",
        "hidden": "{{ !input_analysis_result.value?.association?.entity?.requiresDecision }}",
        "imageWidth": "fit",
        "margin": "4px 8px",
        "showInEditor": false,
        "verticalAlign": "center",
        "tooltipText": "",
        "value": "{{ (() => { const entry = input_analysis_result.value?.association?.entity; const escape = value => String(value || \"\").replace(/&/g,\"&amp;\").replace(/</g,\"&lt;\").replace(/>/g,\"&gt;\").replace(/\"/g,\"&quot;\").replace(/'/g,\"&#39;\"); return `<div style=\"font-weight:600;color:#92400e;font-size:13px;margin-bottom:6px;\">Associazione entità</div><div style=\"color:#1f1a17;font-size:13px;line-height:1.45;\">${escape(entry?.message)}</div><div style=\"color:#64748b;font-size:12px;line-height:1.4;margin-top:6px;\">${escape(entry?.information)}</div>`; })() }}",
        "ariaLive": "off",
        "disableMarkdown": false,
        "overflowType": "scroll",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_inactive_entity_choice",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 0,
        "col": 0,
        "height": 3,
        "width": 3,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 0,
          "widthType": "fill",
          "width": 78,
          "height": 48
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1795117259540",
      "updatedAt": "~m1795127903788",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "select_inline_inactive_entity": {
    "native_configuration_except_delegated_properties": {
      "id": "select_inline_inactive_entity",
      "uuid": "3179d38d-47fc-4834-ad21-ae2516d0511e",
      "_comment": null,
      "type": "widget",
      "subtype": "SelectWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "imageByIndex": [],
        "_disabledByIndex": [
          "",
          ""
        ],
        "showSelectionIndicator": true,
        "_values": [
          "{{ input_analysis_result.value?.association?.entity?.choiceValues?.link || \"unavailable:entity:link\" }}",
          "{{ input_analysis_result.value?.association?.entity?.choiceValues?.skip || \"unavailable:entity:skip\" }}"
        ],
        "iconByIndex": [],
        "values": [],
        "readOnly": false,
        "clearInputValueOnChange": false,
        "iconAfter": "",
        "_iconByIndex": [
          "",
          ""
        ],
        "overlayMinWidth": null,
        "allowDeselect": false,
        "inputValue": "",
        "hidden": "{{ !input_analysis_result.value?.association?.entity?.requiresDecision }}",
        "customValidation": "{{ (() => { const entry = input_analysis_result.value?.association?.entity; if (!entry?.requiresDecision) return \"\"; return typeof self.value === \"string\" && self.value && [entry.choiceValues?.link, entry.choiceValues?.skip].includes(self.value) ? \"\" : self.value ? \"I dati sono cambiati: ripeti la scelta.\" : \"Scegli Collega oppure Non collegare.\"; })() }}",
        "data": [],
        "searchMode": "fuzzy",
        "hideValidationMessage": false,
        "fallbackTextByIndex": [],
        "textBefore": "",
        "_fallbackTextByIndex": [
          "",
          ""
        ],
        "selectedItem": null,
        "validationMessage": "",
        "margin": "4px 8px",
        "automaticItemColors": false,
        "itemAdornmentShape": "circle",
        "textAfter": "",
        "showInEditor": false,
        "showClear": false,
        "tooltipText": "",
        "labelAlign": "left",
        "formDataKey": "{{ self.id }}",
        "value": null,
        "hiddenByIndex": [],
        "labelCaption": "",
        "labelWidth": "33",
        "deprecatedLabels": [],
        "_hiddenByIndex": [
          "",
          ""
        ],
        "placeholder": "Scegli come proseguire",
        "_captionByIndex": [
          "",
          ""
        ],
        "itemAdornmentSize": "auto",
        "label": "Associazione entità",
        "_hasMigratedNestedItems": true,
        "captionByIndex": [],
        "_validate": false,
        "itemMode": "static",
        "labelWidthUnit": "%",
        "allowCustomValue": false,
        "invalid": false,
        "selectedIndex": null,
        "_tooltipByIndex": [
          "",
          ""
        ],
        "_colorByIndex": [
          "",
          ""
        ],
        "tooltipByIndex": [],
        "iconBefore": "",
        "colorByIndex": [],
        "selectedLabel": "",
        "events": {},
        "_ids": [
          "00030",
          "00031"
        ],
        "emptyMessage": "No options",
        "overlayMaxHeight": 375,
        "loading": false,
        "disabled": "{{ confirm_event.isFetching }}",
        "labelPosition": "top",
        "_labels": [
          "Collega",
          "Non collegare"
        ],
        "labelWrap": true,
        "disabledValues": [],
        "disabledByIndex": [],
        "maintainSpaceWhenHidden": false,
        "_imageByIndex": [
          "",
          ""
        ],
        "required": true,
        "labels": []
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_inactive_entity_choice",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 3,
        "col": 0,
        "height": 1,
        "width": 4,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 1,
          "widthType": "fill",
          "width": 104,
          "height": 64
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1795117340979",
      "updatedAt": "~m1795121784746",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "toggle_manual_associations": {
    "native_configuration_except_delegated_properties": {
      "id": "toggle_manual_associations",
      "uuid": "23336781-75d2-4090-b9b6-3aa659bfb6b3",
      "_comment": null,
      "type": "widget",
      "subtype": "ToggleButtonWidget",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "horizontalAlign": "stretch",
        "iconPosition": "right",
        "hidden": "{{ !input_analysis_result.value?.readiness?.canShowEventData }}",
        "ariaLabel": "",
        "text": "Modifica associazioni",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "value": false,
        "iconForFalse": "bold/interface-arrows-button-down",
        "styleVariant": "outline",
        "events": {},
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "iconForTrue": "bold/interface-arrows-button-up",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 135,
        "col": 0,
        "height": 5,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 6,
          "widthType": "fill",
          "width": 56,
          "height": 40
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1795125702528",
      "updatedAt": "~m1795125765257",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "select1": {
    "native_configuration_except_delegated_properties": {
      "id": "select1",
      "uuid": "c22d5279-8d11-4c51-8dd4-206166c48fb1",
      "_comment": null,
      "type": "widget",
      "subtype": "SelectWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "imageByIndex": [],
        "_disabledByIndex": [
          "",
          "",
          "",
          false
        ],
        "showSelectionIndicator": true,
        "_values": [
          "Evento",
          "Incasso",
          "Spesa",
          "Tempo"
        ],
        "iconByIndex": [],
        "values": [],
        "readOnly": false,
        "clearInputValueOnChange": false,
        "iconAfter": "",
        "_iconByIndex": [
          "",
          "",
          "",
          ""
        ],
        "overlayMinWidth": null,
        "allowDeselect": false,
        "inputValue": "",
        "hidden": "{{ !input_analysis_result.value?.readiness?.canShowEventData }}",
        "customValidation": "",
        "data": [],
        "searchMode": "fuzzy",
        "hideValidationMessage": false,
        "fallbackTextByIndex": [],
        "textBefore": "",
        "_fallbackTextByIndex": [
          "",
          "",
          "",
          ""
        ],
        "selectedItem": null,
        "validationMessage": "",
        "margin": "4px 8px",
        "automaticItemColors": false,
        "itemAdornmentShape": "circle",
        "textAfter": "",
        "showInEditor": false,
        "showClear": false,
        "tooltipText": "",
        "labelAlign": "left",
        "formDataKey": "{{ self.id }}",
        "style": {
          "sharedLabel": "#64748b",
          "fontSize": "16px",
          "fontWeight": "400",
          "fontFamily": "Inter"
        },
        "hiddenByIndex": [],
        "labelCaption": "",
        "hideLabel": false,
        "labelWidth": "25",
        "deprecatedLabels": [],
        "_hiddenByIndex": [
          "",
          "",
          "",
          false
        ],
        "placeholder": "Seleziona tipo evento...",
        "_captionByIndex": [
          "",
          "",
          "",
          ""
        ],
        "itemAdornmentSize": "auto",
        "label": "Tipo evento",
        "_hasMigratedNestedItems": true,
        "captionByIndex": [],
        "_validate": false,
        "itemMode": "static",
        "labelWidthUnit": "%",
        "allowCustomValue": false,
        "invalid": false,
        "selectedIndex": null,
        "_tooltipByIndex": [
          "",
          "",
          "",
          ""
        ],
        "_colorByIndex": [
          "",
          "",
          "",
          ""
        ],
        "tooltipByIndex": [],
        "iconBefore": "",
        "colorByIndex": [],
        "selectedLabel": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nawait event_confirmation.setValue(null);\n\n"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "change",
            "type": "script",
            "id": "dc33f060",
            "waitMs": "0"
          }
        ],
        "_ids": [
          "00030",
          "00031",
          "00032",
          "6e0ad"
        ],
        "emptyMessage": "No options",
        "overlayMaxHeight": 375,
        "loading": false,
        "disabled": false,
        "labelPosition": "left",
        "_labels": [
          "",
          "",
          "",
          ""
        ],
        "labelWrap": false,
        "disabledValues": [],
        "disabledByIndex": [],
        "maintainSpaceWhenHidden": false,
        "_imageByIndex": [
          "",
          "",
          "",
          ""
        ],
        "required": false,
        "labels": []
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 164,
        "col": 0,
        "height": 1,
        "width": 4,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 5,
          "widthType": "fill",
          "width": 334,
          "height": 64
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1774704195849",
      "updatedAt": "~m1795181822564",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {
      "template.value": {
        "mother": "01_LOGOS_Input_System.md",
        "anchor": "q2-source-select1-value",
        "sha256_utf8_LF": "321f51a11f027fee961ec3cba6f2a61c2e141a539e8b3fe6d84f12b4dea79289"
      }
    }
  },
  "select_project": {
    "native_configuration_except_delegated_properties": {
      "id": "select_project",
      "uuid": "68d8a923-adc1-4e70-9ee4-204adb684287",
      "_comment": null,
      "type": "widget",
      "subtype": "SelectWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "imageByIndex": [],
        "_disabledByIndex": [],
        "showSelectionIndicator": true,
        "_values": [],
        "iconByIndex": [],
        "values": "{{ item.id }}",
        "readOnly": false,
        "clearInputValueOnChange": false,
        "iconAfter": "",
        "_iconByIndex": [],
        "overlayMinWidth": null,
        "allowDeselect": false,
        "inputValue": "",
        "hidden": "{{ !input_analysis_result.value?.readiness?.canShowEventData || !toggle_manual_associations.value }}",
        "customValidation": "",
        "data": "{{ projects_list.data }}",
        "searchMode": "fuzzy",
        "hideValidationMessage": false,
        "fallbackTextByIndex": [],
        "textBefore": "",
        "_fallbackTextByIndex": [],
        "selectedItem": null,
        "validationMessage": "",
        "margin": "4px 8px",
        "automaticItemColors": false,
        "itemAdornmentShape": "circle",
        "textAfter": "",
        "showInEditor": false,
        "showClear": true,
        "tooltipText": "",
        "labelAlign": "left",
        "formDataKey": "{{ self.id }}",
        "value": "{{\n  (() => {\n    if (edit_mode.data === true) {\n      return editing_event.data?.project_id || null;\n    }\n\n    const singleMatch = analysis_snapshot.value?.project?.singleMatch || null;\n    return singleMatch?.status === \"ACTIVE\" ? singleMatch.id || null : null;\n  })()\n}}",
        "style": {
          "sharedLabel": "#64748b",
          "fontSize": "16px",
          "fontWeight": "400",
          "fontFamily": "Inter"
        },
        "hiddenByIndex": [],
        "labelCaption": "",
        "labelWidth": "25",
        "deprecatedLabels": [],
        "_hiddenByIndex": [],
        "placeholder": "Seleziona progetto...",
        "_captionByIndex": [],
        "itemAdornmentSize": "auto",
        "label": "Progetto",
        "_hasMigratedNestedItems": true,
        "captionByIndex": "",
        "_validate": false,
        "itemMode": "dynamic",
        "labelWidthUnit": "%",
        "allowCustomValue": false,
        "invalid": false,
        "selectedIndex": null,
        "_tooltipByIndex": [],
        "_colorByIndex": [],
        "tooltipByIndex": [],
        "iconBefore": "",
        "colorByIndex": [],
        "selectedLabel": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nawait event_confirmation.setValue(null);\n\n"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "change",
            "type": "script",
            "id": "eb265ab3",
            "waitMs": "0"
          }
        ],
        "_ids": [],
        "emptyMessage": "No options",
        "overlayMaxHeight": 375,
        "loading": false,
        "disabled": "{{ !input_raw.value }}",
        "labelPosition": "left",
        "_labels": [],
        "labelWrap": false,
        "disabledValues": [],
        "disabledByIndex": "{{ item.status !== \"ACTIVE\" && !(edit_mode.data === true && item.id === editing_event.data?.project_id) }}",
        "maintainSpaceWhenHidden": false,
        "_imageByIndex": [],
        "required": false,
        "labels": "{{ item.name }}"
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 15,
        "col": 0,
        "height": 1,
        "width": 4,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 7,
          "widthType": "fill",
          "width": 112,
          "height": 8
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1774621528564",
      "updatedAt": "~m1795181713194",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "select_entity": {
    "native_configuration_except_delegated_properties": {
      "id": "select_entity",
      "uuid": "f5c6d996-0642-47a2-84f5-4a6689be5af9",
      "_comment": null,
      "type": "widget",
      "subtype": "SelectWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "imageByIndex": [],
        "_disabledByIndex": [],
        "showSelectionIndicator": true,
        "_values": [],
        "iconByIndex": [],
        "values": "{{ item.id }}",
        "readOnly": false,
        "clearInputValueOnChange": false,
        "iconAfter": "",
        "_iconByIndex": [],
        "overlayMinWidth": null,
        "allowDeselect": false,
        "inputValue": "",
        "hidden": "{{ !input_analysis_result.value?.readiness?.canShowEventData || !toggle_manual_associations.value }}",
        "customValidation": "",
        "data": "{{ entities_list.data }}",
        "searchMode": "fuzzy",
        "hideValidationMessage": false,
        "fallbackTextByIndex": [],
        "textBefore": "",
        "_fallbackTextByIndex": [],
        "selectedItem": null,
        "validationMessage": "",
        "margin": "4px 8px",
        "automaticItemColors": false,
        "itemAdornmentShape": "circle",
        "textAfter": "",
        "showInEditor": false,
        "showClear": true,
        "tooltipText": "",
        "labelAlign": "left",
        "formDataKey": "{{ self.id }}",
        "value": "{{\n  (() => {\n    if (edit_mode.data === true) {\n      return editing_event.data?.entity_id || null;\n    }\n\n    const singleMatch = analysis_snapshot.value?.entity?.singleMatch || null;\n    return singleMatch?.status === \"ACTIVE\" ? singleMatch.id || null : null;\n  })()\n}}",
        "style": {
          "sharedLabel": "#64748b",
          "fontSize": "16px",
          "fontWeight": "400",
          "fontFamily": "Inter"
        },
        "hiddenByIndex": [],
        "labelCaption": "",
        "labelWidth": "25",
        "deprecatedLabels": [],
        "_hiddenByIndex": [],
        "placeholder": "Seleziona entità...",
        "_captionByIndex": [],
        "itemAdornmentSize": "auto",
        "label": "Entità",
        "_hasMigratedNestedItems": true,
        "captionByIndex": [],
        "_validate": false,
        "itemMode": "dynamic",
        "labelWidthUnit": "%",
        "allowCustomValue": false,
        "invalid": false,
        "selectedIndex": null,
        "_tooltipByIndex": [],
        "_colorByIndex": [],
        "tooltipByIndex": [],
        "iconBefore": "",
        "colorByIndex": [],
        "selectedLabel": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nawait event_confirmation.setValue(null);\n\n"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "change",
            "type": "script",
            "id": "f93e6c67",
            "waitMs": "0"
          }
        ],
        "_ids": [],
        "emptyMessage": "No options",
        "overlayMaxHeight": 375,
        "loading": false,
        "disabled": "{{ !input_raw.value }}",
        "labelPosition": "left",
        "_labels": [],
        "labelWrap": false,
        "disabledValues": [],
        "disabledByIndex": "{{ item.status !== \"ACTIVE\" && !(edit_mode.data === true && item.id === editing_event.data?.entity_id) }}",
        "maintainSpaceWhenHidden": false,
        "_imageByIndex": [],
        "required": false,
        "labels": "{{ (() => {\n  const duplicates = (entities_list.data || []).filter(entity => entity.name === item.name);\n  if (duplicates.length < 2 || !item.id) return item.name;\n  const key = String(item.id).replace(/-/g, \"\");\n  let length = 8;\n  while (length < key.length && duplicates.some(entity =>\n    entity.id !== item.id && String(entity.id).replace(/-/g, \"\").startsWith(key.slice(0, length))\n  )) length++;\n  return `${item.name} · ${key.slice(0, length)}`;\n})() }}"
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 16,
        "col": 0,
        "height": 1,
        "width": 4,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 8,
          "widthType": "fill",
          "width": 112,
          "height": 8
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1774621714747",
      "updatedAt": "~m1795181783860",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "button_input_confirm": {
    "native_configuration_except_delegated_properties": {
      "id": "button_input_confirm",
      "uuid": "503dbbe3-64c4-4fbc-a345-59e560f2615b",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{ !input_analysis_result.value?.readiness?.canShowConfirm }}",
        "ariaLabel": "",
        "text": "Conferma evento",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "primary",
          "hoverBackground": "primary",
          "borderRadius": "10px"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-validation-check-circle",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "return confirm_event.trigger({additionalScope:{confirmation_action:\"begin\"}});"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "8dd911a8",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": "{{ !input_analysis_result.value?.readiness?.canConfirm || confirm_event.isFetching || [\"project\", \"entity\"].some(layer => { const entry = input_analysis_result.value?.association?.[layer]; const value = layer === \"project\" ? select_inline_inactive_project.value : select_inline_inactive_entity.value; return entry?.requiresDecision && ![entry.choiceValues?.link, entry.choiceValues?.skip].some(token => typeof token === \"string\" && token.length > 0 && token === value); }) }}",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 65,
        "col": 2,
        "height": 5,
        "width": 1,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 9,
          "widthType": "fixed",
          "width": 300,
          "height": 45
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1774622274482",
      "updatedAt": "~m1795125660854",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "input_home": {
    "native_configuration_except_delegated_properties": {
      "id": "input_home",
      "uuid": "50132396-de46-4bc4-b400-65bfb4967927",
      "_comment": null,
      "type": "widget",
      "subtype": "TextInputWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "spellCheck": false,
        "readOnly": false,
        "iconAfter": "",
        "showCharacterCount": false,
        "autoComplete": false,
        "enforceMaxLength": false,
        "maxLength": null,
        "hidden": false,
        "customValidation": "",
        "patternType": "",
        "hideValidationMessage": false,
        "textBefore": "",
        "validationMessage": "",
        "margin": "4px 8px",
        "textAfter": "",
        "showInEditor": false,
        "showClear": true,
        "pattern": "",
        "tooltipText": "",
        "labelAlign": "left",
        "formDataKey": "{{ self.id }}",
        "value": "",
        "style": {
          "borderRadius": "12px",
          "border": "#d1d5db",
          "fontSize": "16px",
          "fontWeight": "400",
          "fontFamily": "Source Sans 3"
        },
        "labelCaption": "",
        "hideLabel": true,
        "labelWidth": "33",
        "autoFill": "",
        "placeholder": "✎ Scrivi cosa vuoi fare...",
        "label": "",
        "_validate": false,
        "labelWidthUnit": "%",
        "invalid": false,
        "iconBefore": "",
        "minLength": null,
        "inputTooltip": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "const value = String(input_home.value || \"\");\nconst ownedWrite = window.__logosOwnedInputWrite;\nwindow.__logosOwnedInputWrite = null;\nif (ownedWrite?.raw === value && ownedWrite.epoch === window.__logosAnalysisEpoch) return;\nconst epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\nawait input_raw.setValue(value);\nif (window.__logosAnalysisEpoch !== epoch || input_home.value !== value) return;\nif (value.trim()) {\n  await ui_state.setValue({...ui_state.value,view:\"home\"});\n  if (window.__logosAnalysisEpoch !== epoch) return;\n  container_events_list.setHidden(true);\n  container_feedback.setHidden(true);\n  container_home.setHidden(false);\n  container_input.setHidden(false);\n}\nreturn trigger_parse_debounced.trigger({additionalScope:{analysis_revision_id:String(epoch)}});\n"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "change",
            "type": "script",
            "id": "6a93bb9b",
            "waitMs": "0"
          }
        ],
        "autoCapitalize": "none",
        "loading": false,
        "disabled": false,
        "labelPosition": "top",
        "labelWrap": false,
        "maintainSpaceWhenHidden": false,
        "required": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_home",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 0,
        "col": 0,
        "height": 1,
        "width": 12,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 0,
          "widthType": "fixed",
          "width": 335,
          "height": 48
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1774789915166",
      "updatedAt": "~m1795181865578",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "input_raw": {
    "native_configuration_except_delegated_properties": {
      "id": "input_raw",
      "uuid": "3c1d1f78-3088-4075-b1f7-b4030f22eddd",
      "_comment": null,
      "type": "widget",
      "subtype": "TextAreaWidget",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "spellCheck": false,
        "readOnly": false,
        "autoResize": true,
        "showCharacterCount": false,
        "autoComplete": false,
        "enforceMaxLength": false,
        "maxLength": null,
        "hidden": "true",
        "customValidation": "",
        "hideValidationMessage": false,
        "minLines": 2,
        "validationMessage": "",
        "margin": "4px 8px",
        "showInEditor": false,
        "pattern": "",
        "tooltipText": "",
        "labelAlign": "left",
        "formDataKey": "{{ self.id }}",
        "value": "",
        "style": {},
        "labelCaption": "",
        "labelWidth": "33",
        "autoFill": "",
        "placeholder": "Scrivi un evento...",
        "label": "",
        "_validate": false,
        "labelWidthUnit": "%",
        "invalid": false,
        "minLength": null,
        "inputTooltip": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "const text = input_raw.value?.trim() || \"\";\n\nconst normalize = (str) =>\n  (str || \"\").toLowerCase().replace(/\\s+/g, \" \").trim();\n\nconst cleanText = normalize(text);\n\nconst projects = projects_list.data || [];\nconst entities = entities_list.data || [];\n\n// STOPWORDS\nconst STOPWORDS = [\n  \"di\",\"del\",\"della\",\"dei\",\"degli\",\"delle\",\n  \"per\",\"con\",\"e\",\"a\",\"da\",\"in\",\"su\"\n];\n\n// TOKEN INPUT\nconst inputTokens = cleanText\n  .split(\" \")\n  .filter(w => w.length > 2)\n  .filter(w => !STOPWORDS.includes(w));\n\n\n// =====================\n// PROJECT MATCH (CORE)\n// =====================\n\nconst scoredMatches = projects.map(p => {\n  const name = normalize(p.name);\n\n  const nameWords = name\n    .split(\" \")\n    .filter(w => w.length > 2)\n    .filter(w => isNaN(w));\n\n  let score = 0;\n\n  // EXACT MATCH\n  if (cleanText === name) score += 100;\n\n  // FULL MATCH\n  const matchedWords = nameWords.filter(word =>\n    inputTokens.includes(word)\n  );\n\n  if (matchedWords.length === nameWords.length && nameWords.length > 0) {\n    score += 50;\n  }\n\n  // PARTIAL MATCH\n  const partialMatches = nameWords.filter(word =>\n    inputTokens.some(t => t.startsWith(word))\n  );\n\n  score += partialMatches.length * 10;\n\n  return {\n    project: p,\n    score\n  };\n});\n\n// SORT\nconst ranked = scoredMatches\n  .filter(m => m.score > 0)\n  .sort((a, b) => b.score - a.score);\n\n// ESTRAZIONE\nlet finalMatches = ranked.map(m => m.project);\n\n// DISAMBIGUAZIONE NUMERICA\nconst numbers = cleanText.match(/\\d+/g);\n\nif (numbers && finalMatches.length > 1) {\n  const filtered = finalMatches.filter(p => {\n    const name = normalize(p.name);\n    return numbers.some(n => name.includes(n));\n  });\n\n  if (filtered.length === 1) {\n    finalMatches = filtered;\n  }\n}\n\n// AUTO-SELECT DISABILITATO (STEP 1 — ALIGN_MATCH_TO_SELECTION_SAFE)\n// const topMatch = ranked[0];\n\n// if (\n//   finalMatches.length === 1 &&\n//   topMatch &&\n//   topMatch.score >= 80\n// ) {\n//   if (!select_project.value) {\n//     select_project.setValue(finalMatches[0].id);\n//   }\n// }\n\n\n// =====================\n// ENTITY MATCH (SEMPLICE E COERENTE)\n// =====================\n\nconst entityMatches = entities.filter(e => {\n  const name = normalize(e.name);\n\n  const nameWords = name\n    .split(\" \")\n    .filter(w => w.length > 2);\n\n  return nameWords.some(word => cleanText.includes(word));\n});\n\n\n// =====================\n// STATE UPDATE (UX)\n// =====================\n\n// PROJECT\n// await project_state.trigger({\n//   additionalScope: {\n//     matches: finalMatches.length\n//   }\n// });\n\n// ENTITY\n// await entity_state.trigger({\n//   additionalScope: {\n//     matches: entityMatches.length\n//   }\n// });"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "change",
            "type": "script",
            "id": "01a309f9",
            "waitMs": "0"
          }
        ],
        "autoCapitalize": "none",
        "maxLines": null,
        "loading": false,
        "disabled": false,
        "labelPosition": "top",
        "labelWrap": false,
        "maintainSpaceWhenHidden": false,
        "required": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 0,
        "col": 0,
        "height": 5,
        "width": 4,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 1,
          "widthType": "fill",
          "width": 112,
          "height": 40
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1774617980372",
      "updatedAt": "~m1778331191506",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_cancel_edit": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_cancel_edit",
      "uuid": "c6c2aa84-6fdd-4897-8435-fa0ac8fde7ca",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{\n  !(\n    input_analysis_result.value?.mode?.effectiveIsInputFlow === true &&\n    input_analysis_result.value?.mode?.isEditMode === true\n  )\n}}",
        "ariaLabel": "",
        "text": "{{ edit_mode.data ? \"Annulla modifica\" : \"Torna alla home\" }}",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "#f8fafc",
          "border": "#e2e8f0",
          "label": "#475569",
          "hoverBackground": "#f8fafc",
          "borderRadius": "10px"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-delete-circle-alternate",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "// Invalidate analysis and any exceptional consent before the first await.\nconst epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nif (window.__parseTimer) clearTimeout(window.__parseTimer);\nif (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);\nif (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);\nwindow.__parseTimer = null;\nif (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);\nwindow.__logosAnalysisDelayResolve = null;\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n\n// --- CANCEL / RETURN CONTEXTUAL ---\n\nconst wasEditMode = Boolean(edit_mode.data);\nconst targetView = wasEditMode ? \"events\" : \"home\";\n\n// 1. Ferma eventuale debounce pendente\nif (window.__parseTimer) {\n  clearTimeout(window.__parseTimer);\n  window.__parseTimer = null;\n}\n\ntrigger_parse_debounced.cancel?.();\n\n// 2. Ferma eventuale timer feedback pendente\nif (window.__logos_feedback_timer) {\n  clearTimeout(window.__logos_feedback_timer);\n  window.__logos_feedback_timer = null;\n}\n\n// 3. Esci sempre da edit mode\nwindow.__logos_edit_mode_value = false;\nawait edit_mode.trigger();\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n// 4. Svuota evento in modifica\nwindow.__logos_editing_event_value = null;\nawait editing_event.trigger();\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n// 5. Reset input\nwindow.__logosOwnedInputWrite = {raw:\"\",epoch:window.__logosAnalysisEpoch};\nawait input_home.setValue(\"\");\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait input_raw.setValue(\"\");\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n// 6. Reset select\nselect_project.clearValue();\nselect_entity.clearValue();\nselect1.clearValue?.();\n\n// 7. Reset parsed/state controllato\nui_state.setValue({\n  ...ui_state.value,\n  view: targetView,\n  parsed: {\n    amount: null,\n    unit: null,\n    event_date: null\n  },\n  status: \"idle\",\n  feedback_text: null,\n  feedback_project: null,\n  feedback_summary: null\n});\n\n// 8. Routing UI contestuale\ncontainer_input.setHidden(true);\ncontainer_feedback.setHidden(true);\n\nif (targetView === \"events\") {\n  container_home.setHidden(true);\n  container_events_list.setHidden(false);\n} else {\n  container_events_list.setHidden(true);\n  container_home.setHidden(false);\n}"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "0b517d3e",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": "",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 159,
        "col": 0,
        "height": 5,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 10,
          "widthType": "fixed",
          "width": 300,
          "height": 45
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1777715211761",
      "updatedAt": "~m1795181979951",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_cancel_input_home": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_cancel_input_home",
      "uuid": "e275c435-c1ec-45e0-82c7-b602f289d566",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{\n  !(\n    input_analysis_result.value?.mode?.effectiveIsInputFlow === true &&\n    input_analysis_result.value?.mode?.isEditMode !== true\n  )\n}}",
        "ariaLabel": "",
        "text": "Torna alla home",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "border": "#e2e8f0",
          "label": "#334155",
          "background": "#f8fafc",
          "hoverBackground": "#f1f5f9",
          "borderRadius": "10px"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-arrows-left-circle-1-alternate",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "// Invalidate analysis and any exceptional consent before the first await.\nconst epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nif (window.__parseTimer) clearTimeout(window.__parseTimer);\nif (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);\nif (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);\nwindow.__parseTimer = null;\nif (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);\nwindow.__logosAnalysisDelayResolve = null;\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n\n// --- TORNA ALLA HOME / ANNULLA INPUT NUOVO ---\n\n// 1. Ferma eventuale debounce pendente\nif (window.__parseTimer) {\n  clearTimeout(window.__parseTimer);\n  window.__parseTimer = null;\n}\n\ntrigger_parse_debounced.cancel?.();\n\n// 2. Chiudi micro-editor e suggestion project\nproject_create_inline_open.setValue(false);\nproject_create_suggestion_dismissed.setValue(false);\ninput_new_project_name.setValue(\"\");\n\n// 3. Chiudi micro-editor e suggestion entity\nentity_create_inline_open.setValue(false);\nentity_create_suggestion_dismissed.setValue(false);\ninput_new_entity_name.setValue(\"\");\n\nawait select_new_project_type_inline.clearValue();\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait select_new_entity_type_inline.clearValue();\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait select_command_project_type.clearValue();\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait select_command_entity_type.clearValue();\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n// 4. Reset input principale e adapter tecnico\nwindow.__logosOwnedInputWrite = {raw:\"\",epoch:window.__logosAnalysisEpoch};\nawait input_home.setValue(\"\");\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait input_raw.setValue(\"\");\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n// 5. Reset select decisionali\nselect_project.clearValue();\nselect_entity.clearValue();\nselect1.clearValue?.();\n\n// 6. Reset parsed/state controllato\nui_state.setValue({\n  ...ui_state.value,\n  view: \"home\",\n  parsed: {\n    amount: null,\n    unit: null,\n    event_date: null\n  },\n  status: \"idle\",\n  feedback_text: null,\n  feedback_project: null\n});\n\n// 7. Torna alla home\ncontainer_input.setHidden(true);\ncontainer_home.setHidden(false);\ncontainer_feedback.setHidden(true);\ncontainer_events_list.setHidden(true);"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "0b517d3e",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": "",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 165,
        "col": 0,
        "height": 5,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 11,
          "widthType": "fixed",
          "width": 300,
          "height": 45
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778330540420",
      "updatedAt": "~m1795182015888",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "button_handle_attivita": {
    "native_configuration_except_delegated_properties": {
      "id": "button_handle_attivita",
      "uuid": "11500a68-3e79-48f7-b319-e912a7eda900",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": false,
        "ariaLabel": "",
        "text": "Gestisci eventi  ›",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "primary",
          "fontSize": "h6Font",
          "fontWeight": "h6Font",
          "fontFamily": "h6Font"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "// Invalidate analysis and any exceptional consent before the first await.\nconst epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nif (window.__parseTimer) clearTimeout(window.__parseTimer);\nif (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);\nif (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);\nwindow.__parseTimer = null;\nif (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);\nwindow.__logosAnalysisDelayResolve = null;\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n\nawait ui_state.setValue({...ui_state.value,view:\"events\"});\nif (window.__logosAnalysisEpoch !== epoch) return;\ncontainer_events_list.setHidden(false)\ncontainer_home.setHidden(true)"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "44bb8471",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_attivita",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 6,
        "col": 0,
        "height": 5,
        "width": 12,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 2,
          "widthType": "fixed",
          "width": 295,
          "height": 40
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1774791054221",
      "updatedAt": "~m1795181905500",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_edit": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_edit",
      "uuid": "807c76b2-fc32-4305-a557-0c25c6864f95",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": false,
        "ariaLabel": "Modifica",
        "text": "Modifica",
        "margin": "2px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "border": "info",
          "label": "info",
          "borderRadius": "10px",
          "hoverBackground": "#eff6ff"
        },
        "allowWrap": true,
        "styleVariant": "outline",
        "submit": false,
        "iconBefore": "bold/interface-edit-pencil",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "const epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nconst original = JSON.parse(JSON.stringify(item));\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\nwindow.__logos_editing_event_value = original;\nconst loadedEvent = await editing_event.trigger();\nif (window.__logosAnalysisEpoch !== epoch || loadedEvent?.id !== original.id) return;\nwindow.__logos_edit_mode_value = true;\nconst loadedEditMode = await edit_mode.trigger();\nif (window.__logosAnalysisEpoch !== epoch || loadedEditMode !== true) return;\nawait ui_state.setValue({...ui_state.value,view:\"home\",analysis:null});\nif (window.__logosAnalysisEpoch !== epoch) return;\ncontainer_events_list.setHidden(true);\ncontainer_feedback.setHidden(true);\ncontainer_home.setHidden(false);\ncontainer_input.setHidden(false);\nwindow.__logosOwnedInputWrite = {raw:original.raw_input || \"\",epoch:window.__logosAnalysisEpoch};\nawait input_home.setValue(original.raw_input || \"\");\n// setValue may emit change: let that new owner complete the analysis instead.\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait input_raw.setValue(original.raw_input || \"\");\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait select_project.setValue(original.project_id || null);\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait select_entity.setValue(original.entity_id || null);\nif (window.__logosAnalysisEpoch !== epoch) return;\nreturn trigger_parse_debounced.trigger({additionalScope:{\n  analysis_revision_id:String(epoch),\n  analysis_expected_context:JSON.stringify([\"home\",true,loadedEvent])\n}});\n"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "c11af1ad",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "grid",
        "container": "container_events",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 9,
        "col": 8,
        "height": 4,
        "width": 4,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 0,
          "widthType": "fixed",
          "width": 0,
          "height": 0
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1776862267020",
      "updatedAt": "~m1795181939922",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_nav_home": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_nav_home",
      "uuid": "4dfd5d60-8609-4768-b23e-b72598949992",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": false,
        "ariaLabel": "",
        "text": "Home",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "#ffffff",
          "border": "primary",
          "label": "primary",
          "activeBackground": "#f1e8e1",
          "hoverBackground": "#f1e8e1"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "{{  \"/icon:bold/interface-home-2\"  }}",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "// Invalidate analysis and any exceptional consent before the first await.\nconst epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nif (window.__parseTimer) clearTimeout(window.__parseTimer);\nif (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);\nif (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);\nwindow.__parseTimer = null;\nif (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);\nwindow.__logosAnalysisDelayResolve = null;\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n\nui_state.setValue({\n  ...ui_state.value,\n  view: \"home\"\n});\n\ncontainer_home.setHidden(false);\ncontainer_input.setHidden(!input_raw.value);\ncontainer_events_list.setHidden(true);\ncontainer_feedback.setHidden(true);\nif (String(input_home.value || \"\").trim()) return trigger_parse_debounced.trigger({additionalScope:{analysis_revision_id:String(epoch)}});"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "fe9f8378",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_app_nav",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 0,
        "col": 0,
        "height": 4,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 0,
          "widthType": "fixed",
          "width": 150,
          "height": 48
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778416800759",
      "updatedAt": "~m1795182047665",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_nav_events": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_nav_events",
      "uuid": "57b1c29f-9673-4c1f-8f2a-d60b9db67e8e",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": false,
        "ariaLabel": "",
        "text": "Eventi",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "#ffffff",
          "border": "primary",
          "label": "primary",
          "activeBackground": "#f1e8e1",
          "hoverBackground": "#f1e8e1"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-file-clipboard-text",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "// Invalidate analysis and any exceptional consent before the first await.\nconst epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nif (window.__parseTimer) clearTimeout(window.__parseTimer);\nif (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);\nif (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);\nwindow.__parseTimer = null;\nif (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);\nwindow.__logosAnalysisDelayResolve = null;\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n\nui_state.setValue({\n  ...ui_state.value,\n  view: \"events\"\n});\n\ncontainer_home.setHidden(true);\ncontainer_input.setHidden(true);\ncontainer_feedback.setHidden(true);\ncontainer_events_list.setHidden(false);\n\nawait events_new.trigger();\nif (window.__logosAnalysisEpoch !== epoch) return;"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "fe9f8378",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_app_nav",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 4,
        "col": 0,
        "height": 4,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 1,
          "widthType": "fixed",
          "width": 150,
          "height": 48
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778417015196",
      "updatedAt": "~m1795182087727",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_command_go_events": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_command_go_events",
      "uuid": "4c5e7f42-99c8-4b14-a107-7c7e7743322f",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{\n  (() => {\n    const text = String(input_home.value || input_raw.value || \"\")\n      .toLowerCase()\n      .normalize(\"NFD\")\n      .replace(/[\\u0300-\\u036f]/g, \"\")\n      .replace(/\\s+/g, \" \")\n      .trim();\n\n    const stateRaw = String(command_intent_state.data?.rawInput || \"\")\n      .toLowerCase()\n      .normalize(\"NFD\")\n      .replace(/[\\u0300-\\u036f]/g, \"\")\n      .replace(/\\s+/g, \" \")\n      .trim();\n\n    const stateReady = stateRaw === text;\n\n    return !(\n      stateReady &&\n      command_intent_state.data?.commandType === \"edit_event_help\"\n    );\n  })()\n}}",
        "ariaLabel": "",
        "text": "Vai agli eventi",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "#2563eb",
          "hoverBackground": "#1d4ed8",
          "borderRadius": "10px"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-text-formatting-list-bullets",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "// Invalidate analysis and any exceptional consent before the first await.\nconst epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nif (window.__parseTimer) clearTimeout(window.__parseTimer);\nif (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);\nif (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);\nwindow.__parseTimer = null;\nif (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);\nwindow.__logosAnalysisDelayResolve = null;\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n\n// --- COMMAND INTENT: GUIDE TO EVENTS LIST ---\n\n// Ferma eventuale debounce pendente\nif (window.__parseTimer) {\n  clearTimeout(window.__parseTimer);\n  window.__parseTimer = null;\n}\n\ntrigger_parse_debounced.cancel?.();\n\n// Reset input principale\nwindow.__logosOwnedInputWrite = {raw:\"\",epoch:window.__logosAnalysisEpoch};\nawait input_home.setValue(\"\");\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait input_raw.setValue(\"\");\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n// Reset command inputs\ninput_command_project_name.clearValue?.();\ninput_command_entity_name.clearValue?.();\n\n// Reset micro-editor\nproject_create_inline_open.setValue(false);\nproject_create_suggestion_dismissed.setValue(false);\ninput_new_project_name.setValue(\"\");\n\nentity_create_inline_open.setValue(false);\nentity_create_suggestion_dismissed.setValue(false);\ninput_new_entity_name.setValue(\"\");\n\n// Reset select\nselect_project.clearValue();\nselect_entity.clearValue();\nselect1.clearValue?.();\n\n// Stato UI\nui_state.setValue({\n  ...ui_state.value,\n  view: \"events\",\n  status: \"idle\",\n  feedback_mode: null,\n  feedback_text: null,\n  feedback_project: null,\n  feedback_summary: null\n});\n\n// Aggiorna eventi se disponibile\nawait events_new.trigger?.();\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n// Vai alla lista eventi\ncontainer_input.setHidden(true);\ncontainer_home.setHidden(true);\ncontainer_feedback.setHidden(true);\ncontainer_events_list.setHidden(false);"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "4af043fc",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": "",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_command_intent",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 33,
        "col": 0,
        "height": 5,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 10,
          "widthType": "fill",
          "width": 50,
          "height": 42
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778619339857",
      "updatedAt": "~m1795182124831",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_nav_anagrafiche": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_nav_anagrafiche",
      "uuid": "d6f46932-e0fe-4f10-bae6-aa8c7c8e96f1",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": false,
        "ariaLabel": "",
        "text": "Anagrafiche",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "#ffffff",
          "border": "primary",
          "label": "primary",
          "activeBackground": "#f1e8e1",
          "hoverBackground": "#f1e8e1"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-user-single",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "// Invalidate analysis and any exceptional consent before the first await.\nconst epoch = (window.__logosAnalysisEpoch || 0) + 1;\nwindow.__logosAnalysisEpoch = epoch;\nwindow.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;\nwindow.__logosPendingConsent = null;\nif (window.__parseTimer) clearTimeout(window.__parseTimer);\nif (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);\nif (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);\nwindow.__parseTimer = null;\nif (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);\nwindow.__logosAnalysisDelayResolve = null;\nawait analysis_revision.setValue(String(epoch));\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait event_confirmation.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\n\nawait state_edit_project_anag.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\nawait state_edit_entity_anag.setValue(null);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\ncontainer_home.setHidden(true);\ncontainer_events_list.setHidden(true);\ncontainer_input.setHidden(true);\ncontainer_feedback.setHidden(true);\n\nui_state.setValue({\n  ...ui_state.value,\n  view: \"anagrafiche\"\n});\n\nawait Promise.all([\n  projects_list.trigger(),\n  entities_list.trigger()\n]);\nif (window.__logosAnalysisEpoch !== epoch) return;\n\ntable_projects_anag.clearSelection();\ntable_entities_anag.clearSelection();"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "fe9f8378",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_app_nav",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 8,
        "col": 0,
        "height": 4,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 2,
          "widthType": "fixed",
          "width": 150,
          "height": 48
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1793197731642",
      "updatedAt": "~m1795182160435",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_create_project_inline": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_create_project_inline",
      "uuid": "c7502901-202d-4a69-b585-80a16cb6dc5d",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{ !project_create_inline_open.value }}",
        "ariaLabel": "",
        "text": "Crea progetto",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-folder",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "const inlineEpoch = window.__logosAnalysisEpoch;\nlet creation;\ntry {\n  creation = await create_anagrafica.trigger({\n    additionalScope: { anagKind: \"project\", anagName: input_new_project_name.value, anagType: select_new_project_type_inline.value }\n  });\n} catch {\n  creation = null;\n}\nif (window.__logosAnalysisEpoch !== inlineEpoch) return;\nif (creation?.ok !== true || !creation.record?.id) {\n  utils.showNotification({\n    title: \"Creazione non confermata\",\n    description: creation?.message || \"Esito incerto. Verifica l'anagrafica prima di riprovare.\",\n    notificationType: creation?.code === \"DUPLICATE\" || creation?.code === \"INVALID_INPUT\" ? \"warning\" : \"error\"\n  });\n  return;\n}\nconst refreshed = creation.refresh === \"ok\";\nproject_create_inline_open.setValue(false);\nproject_create_suggestion_dismissed.setValue(true);\nawait input_new_project_name.setValue(\"\");\nawait select_new_project_type_inline.clearValue();\nif (refreshed) {\n  await select_project.setValue(creation.record.id);\n}\nawait trigger_parse_debounced.trigger();\nutils.showNotification({\n  title: refreshed ? \"Progetto creato\" : \"Anagrafica creata, elenco da ricaricare\",\n  description: refreshed ? creation.record.name : creation.message,\n  notificationType: refreshed ? \"success\" : \"warning\"\n});"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "84e460f5",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": "{{ create_anagrafica.isFetching || !select_new_project_type_inline.value || ((() => {\n    const name = input_new_project_name.value?.trim() || \"\";\n\n    if (!name) return true;\n\n    const normalize = (str) =>\n      String(str || \"\")\n        .toLowerCase()\n        .normalize(\"NFD\")\n        .replace(/[\\u0300-\\u036f]/g, \"\")\n        .replace(/\\s+/g, \" \")\n        .trim();\n\n    return (projects_list.data || []).some(\n      (p) => normalize(p.name) === normalize(name)\n    );\n  })()) }}",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_association_suggestions",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 31,
        "col": 1,
        "height": 5,
        "width": 5,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 10,
          "widthType": "fixed",
          "width": 230,
          "height": 44
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778071152772",
      "updatedAt": "~m1794980244753",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_create_entity_inline": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_create_entity_inline",
      "uuid": "b6c6470e-8251-4695-953e-911a2631d05b",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{ !entity_create_inline_open.value }}",
        "ariaLabel": "",
        "text": "Crea entità",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-user-single",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "const inlineEpoch = window.__logosAnalysisEpoch;\nlet creation;\ntry {\n  creation = await create_anagrafica.trigger({\n    additionalScope: { anagKind: \"entity\", anagName: input_new_entity_name.value, anagType: select_new_entity_type_inline.value }\n  });\n} catch {\n  creation = null;\n}\nif (window.__logosAnalysisEpoch !== inlineEpoch) return;\nif (creation?.ok !== true || !creation.record?.id) {\n  utils.showNotification({\n    title: \"Creazione non confermata\",\n    description: creation?.message || \"Esito incerto. Verifica l'anagrafica prima di riprovare.\",\n    notificationType: creation?.code === \"DUPLICATE\" || creation?.code === \"INVALID_INPUT\" ? \"warning\" : \"error\"\n  });\n  return;\n}\nconst refreshed = creation.refresh === \"ok\";\nif (refreshed) await select_entity.setValue(creation.record.id);\nentity_create_inline_open.setValue(false);\nentity_create_suggestion_dismissed.setValue(true);\nawait input_new_entity_name.setValue(\"\");\nawait select_new_entity_type_inline.clearValue();\nawait trigger_parse_debounced.trigger();\nutils.showNotification({\n  title: refreshed ? \"Entità creata\" : \"Anagrafica creata, elenco da ricaricare\",\n  description: refreshed ? creation.record.name : creation.message,\n  notificationType: refreshed ? \"success\" : \"warning\"\n});"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "84e460f5",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": "{{ create_anagrafica.isFetching || !select_new_entity_type_inline.value || ((() => {\n    const name = input_new_entity_name.value?.trim() || \"\";\n\n    if (!name) return true;\n\n    const normalize = (str) =>\n      String(str || \"\")\n        .toLowerCase()\n        .normalize(\"NFD\")\n        .replace(/[\\u0300-\\u036f]/g, \"\")\n        .replace(/\\s+/g, \" \")\n        .trim();\n\n    return (entities_list.data || []).some(\n      (e) => normalize(e.name) === normalize(name)\n    );\n  })()) }}",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_association_suggestions",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 26,
        "col": 1,
        "height": 5,
        "width": 5,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 5,
          "widthType": "fixed",
          "width": 230,
          "height": 44
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778159568032",
      "updatedAt": "~m1794980265080",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_command_create_project": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_command_create_project",
      "uuid": "e0c26d19-8a9b-4d00-b53e-7244cb6f37be",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{\n  (() => {\n    const text = String(input_home.value || input_raw.value || \"\")\n      .toLowerCase()\n      .normalize(\"NFD\")\n      .replace(/[\\u0300-\\u036f]/g, \"\")\n      .replace(/\\s+/g, \" \")\n      .trim();\n\n    const stateRaw = String(command_intent_state.data?.rawInput || \"\")\n      .toLowerCase()\n      .normalize(\"NFD\")\n      .replace(/[\\u0300-\\u036f]/g, \"\")\n      .replace(/\\s+/g, \" \")\n      .trim();\n\n    const stateReady = stateRaw === text;\n\n    return !(\n      stateReady &&\n      command_intent_state.data?.commandType === \"create_project\" &&\n      command_intent_state.data?.canExecute === true\n    );\n  })()\n}}",
        "ariaLabel": "",
        "text": "{{\n  command_intent_state.data?.candidateName\n    ? \"Crea progetto\"\n    : \"Crea progetto\"\n}}",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "primary",
          "borderRadius": "10px"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-folder",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "const commandEpoch = window.__logosAnalysisEpoch;\nconst commandSnapshot = analysis_snapshot.value;\nif (!commandSnapshot || commandSnapshot.revision !== String(commandEpoch) || edit_mode.data === true) return;\n// --- COMMAND INTENT: CREATE PROJECT ---\n\nconst candidateName = commandSnapshot.command?.candidateName;\nconst typedName = input_command_project_name.value;\n\nconst projectName = String(candidateName || typedName || \"\")\n  .trim()\n  .replace(/\\s+/g, \" \");\n\nif (!projectName) {\n  utils.showNotification({\n    title: \"Nome progetto mancante\",\n    description: \"Inserisci il nome del progetto da creare.\",\n    notificationType: \"warning\"\n  });\n  return;\n}\n\n// Sicurezza: non creare se command_intent_state segnala elemento già esistente\nif (commandSnapshot.command?.canExecute !== true) {\n  utils.showNotification({\n    title: \"Creazione non disponibile\",\n    description: commandSnapshot.command?.guideMessage || \"Il comando non può essere eseguito.\",\n    notificationType: \"warning\"\n  });\n  return;\n}\n\nlet creation;\ntry {\n  creation = await create_anagrafica.trigger({\n    additionalScope: { anagKind: \"project\", anagName: projectName, anagType: select_command_project_type.value }\n  });\n} catch {\n  creation = null;\n}\nif (window.__logosAnalysisEpoch !== commandEpoch) return;\nif (creation?.ok !== true || !creation.record?.id) {\n  utils.showNotification({\n    title: \"Creazione non confermata\",\n    description: creation?.message || \"Esito incerto. Verifica l'anagrafica prima di riprovare.\",\n    notificationType: creation?.code === \"DUPLICATE\" || creation?.code === \"INVALID_INPUT\" ? \"warning\" : \"error\"\n  });\n  return;\n}\n\n// Pulizia input command / suggestion\ninput_command_project_name.clearValue?.();\nproject_create_inline_open.setValue(false);\nproject_create_suggestion_dismissed.setValue(false);\ninput_new_project_name.setValue(\"\");\n\nentity_create_inline_open.setValue(false);\nentity_create_suggestion_dismissed.setValue(false);\ninput_new_entity_name.setValue(\"\");\n\nawait select_new_project_type_inline.clearValue();\nawait select_new_entity_type_inline.clearValue();\nawait select_command_project_type.clearValue();\nawait select_command_entity_type.clearValue();\n\n// Reset input principale\nwindow.__logosOwnedInputWrite = {raw:\"\",epoch:window.__logosAnalysisEpoch};\nawait input_home.setValue(\"\");\nawait input_raw.setValue(\"\");\n\n// Reset select\nselect_project.clearValue();\nselect_entity.clearValue();\nselect1.clearValue?.();\n\nconst feedbackEpoch = window.__logosAnalysisEpoch;\n// Feedback strutturale tramite container_feedback esistente.\n// Importante: preparare tutto lo stato feedback PRIMA di mostrare il container.\nconst nextFeedbackState = {\n  ...ui_state.value,\n  view: \"feedback\",\n  parsed: {\n    amount: null,\n    unit: null,\n    event_date: null\n  },\n  status: \"idle\",\n  feedback_mode: \"project_created\",\n  feedback_text: \"Progetto creato\",\n  feedback_project: projectName,\n  feedback_summary: {\n    type: \"Progetto\",\n    date: \"—\",\n    amount: \"—\",\n    project: projectName,\n    entity: \"—\",\n    text: creation.refresh === \"ok\" ? \"Nuovo progetto creato correttamente.\" : creation.message\n  }\n};\n\nawait ui_state.setValue(nextFeedbackState);\n\n// Lascia un micro-tick a Retool per applicare ui_state prima di rendere visibile il feedback.\n// Evita il flash del contenuto fallback/evento generico.\nawait new Promise((resolve) => setTimeout(resolve, 0));\nif (window.__logosAnalysisEpoch !== feedbackEpoch) return;\n\n// Routing UI\ncontainer_input.setHidden(true);\ncontainer_home.setHidden(true);\ncontainer_feedback.setHidden(false);\ncontainer_events_list.setHidden(true);\n\n// Ritorno controllato alla Home dopo feedback strutturale\nsetTimeout(() => {\nif (window.__logosAnalysisEpoch !== feedbackEpoch) return;\nui_state.setValue({\n  ...ui_state.value,\n  view: \"home\",\n  status: \"idle\",\n  feedback_mode: null,\n  feedback_text: null,\n  feedback_project: null,\n  feedback_summary: null\n});\n\n  container_feedback.setHidden(true);\n  container_input.setHidden(true);\n  container_events_list.setHidden(true);\n  container_home.setHidden(false);\n\n  focus_input_home.trigger?.();\n}, 1800);"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "eeeea328",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": "{{ create_anagrafica.isFetching || !select_command_project_type.value || !String(command_intent_state.data?.candidateName || input_command_project_name.value || \"\").trim() || (command_intent_state.data?.needsCompletion === true &&\n  !input_command_project_name.value) }}",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_command_intent",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 27,
        "col": 0,
        "height": 5,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 13,
          "widthType": "fill",
          "width": 50,
          "height": 42
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778619091780",
      "updatedAt": "~m1794980292691",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_command_create_entity": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_command_create_entity",
      "uuid": "db1cf20d-1305-4637-ab8a-1a6d408a70d7",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{\n  (() => {\n    const text = String(input_home.value || input_raw.value || \"\")\n      .toLowerCase()\n      .normalize(\"NFD\")\n      .replace(/[\\u0300-\\u036f]/g, \"\")\n      .replace(/\\s+/g, \" \")\n      .trim();\n\n    const stateRaw = String(command_intent_state.data?.rawInput || \"\")\n      .toLowerCase()\n      .normalize(\"NFD\")\n      .replace(/[\\u0300-\\u036f]/g, \"\")\n      .trim();\n\n    const stateReady = stateRaw === text;\n\n    return !(\n      stateReady &&\n      command_intent_state.data?.commandType === \"create_entity\" &&\n      command_intent_state.data?.canExecute === true\n    );\n  })()\n}}",
        "ariaLabel": "",
        "text": "Crea entità",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {
          "background": "primary",
          "borderRadius": "10px"
        },
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "bold/interface-user-single",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "const commandEpoch = window.__logosAnalysisEpoch;\nconst commandSnapshot = analysis_snapshot.value;\nif (!commandSnapshot || commandSnapshot.revision !== String(commandEpoch) || edit_mode.data === true) return;\n// --- COMMAND INTENT: CREATE ENTITY ---\n\nconst candidateName = commandSnapshot.command?.candidateName;\nconst typedName = input_command_entity_name.value;\n\nconst entityName = String(candidateName || typedName || \"\")\n  .trim()\n  .replace(/\\s+/g, \" \");\n\nif (!entityName) {\n  utils.showNotification({\n    title: \"Nome entità mancante\",\n    description: \"Inserisci il nome dell’entità da creare.\",\n    notificationType: \"warning\"\n  });\n  return;\n}\n\n// Sicurezza: non creare se command_intent_state segnala elemento già esistente\nif (commandSnapshot.command?.canExecute !== true) {\n  utils.showNotification({\n    title: \"Creazione non disponibile\",\n    description: commandSnapshot.command?.guideMessage || \"Il comando non può essere eseguito.\",\n    notificationType: \"warning\"\n  });\n  return;\n}\n\nlet creation;\ntry {\n  creation = await create_anagrafica.trigger({\n    additionalScope: { anagKind: \"entity\", anagName: entityName, anagType: select_command_entity_type.value }\n  });\n} catch {\n  creation = null;\n}\nif (window.__logosAnalysisEpoch !== commandEpoch) return;\nif (creation?.ok !== true || !creation.record?.id) {\n  utils.showNotification({\n    title: \"Creazione non confermata\",\n    description: creation?.message || \"Esito incerto. Verifica l'anagrafica prima di riprovare.\",\n    notificationType: creation?.code === \"DUPLICATE\" || creation?.code === \"INVALID_INPUT\" ? \"warning\" : \"error\"\n  });\n  return;\n}\n\n// Pulizia input command / suggestion\ninput_command_entity_name.clearValue?.();\nproject_create_inline_open.setValue(false);\nproject_create_suggestion_dismissed.setValue(false);\ninput_new_project_name.setValue(\"\");\n\nentity_create_inline_open.setValue(false);\nentity_create_suggestion_dismissed.setValue(false);\ninput_new_entity_name.setValue(\"\");\n\nawait select_new_project_type_inline.clearValue();\nawait select_new_entity_type_inline.clearValue();\nawait select_command_project_type.clearValue();\nawait select_command_entity_type.clearValue();\n\n// Reset input principale\nwindow.__logosOwnedInputWrite = {raw:\"\",epoch:window.__logosAnalysisEpoch};\nawait input_home.setValue(\"\");\nawait input_raw.setValue(\"\");\n\n// Reset select\nselect_project.clearValue();\nselect_entity.clearValue();\nselect1.clearValue?.();\n\nconst feedbackEpoch = window.__logosAnalysisEpoch;\n// Feedback strutturale provvisorio tramite container_feedback esistente\nawait ui_state.setValue({\n  ...ui_state.value,\n  view: \"feedback\",\n  parsed: {\n    amount: null,\n    unit: null,\n    event_date: null\n  },\n  status: \"idle\",\n  feedback_mode: \"entity_created\",\n  feedback_text: \"Entità creata\",\n  feedback_project: null,\n  feedback_summary: {\n    type: \"Entità\",\n    date: \"—\",\n    amount: \"—\",\n    project: \"—\",\n    entity: entityName,\n    text: creation.refresh === \"ok\" ? \"Nuova entità creata correttamente.\" : creation.message\n  }\n});\n\nawait new Promise(resolve => setTimeout(resolve, 0));\nif (window.__logosAnalysisEpoch !== feedbackEpoch) return;\n\n// Routing UI\ncontainer_input.setHidden(true);\ncontainer_home.setHidden(true);\ncontainer_feedback.setHidden(false);\ncontainer_events_list.setHidden(true);\n\n// Ritorno controllato alla Home dopo feedback strutturale\nsetTimeout(() => {\nif (window.__logosAnalysisEpoch !== feedbackEpoch) return;\n  ui_state.setValue({\n    ...ui_state.value,\n    view: \"home\",\n    status: \"idle\",\n    feedback_mode: null,\n    feedback_text: null,\n    feedback_project: null,\n    feedback_summary: null\n  });\n\n  container_feedback.setHidden(true);\n  container_input.setHidden(true);\n  container_events_list.setHidden(true);\n  container_home.setHidden(false);\n\n  focus_input_home.trigger?.();\n}, 1800);"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "656da0f4",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": "{{ create_anagrafica.isFetching || !select_command_entity_type.value || !String(command_intent_state.data?.candidateName || input_command_entity_name.value || \"\").trim() || (command_intent_state.data?.needsCompletion === true &&\n  !input_command_entity_name.value) }}",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_command_intent",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 42,
        "col": 0,
        "height": 5,
        "width": 2,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 12,
          "widthType": "fill",
          "width": 50,
          "height": 42
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778619238759",
      "updatedAt": "~m1794980318073",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "create_suggestion_hint": {
    "native_configuration_except_delegated_properties": {
      "id": "create_suggestion_hint",
      "uuid": "25859f72-bb0b-4757-9f29-b1c12114fa14",
      "_comment": null,
      "type": "widget",
      "subtype": "TextWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "left",
        "hidden": "",
        "imageWidth": "fit",
        "margin": "4px 8px",
        "showInEditor": false,
        "verticalAlign": "center",
        "tooltipText": "",
        "ariaLive": "off",
        "disableMarkdown": false,
        "overflowType": "scroll",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_association_suggestions",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 5,
        "col": 0,
        "height": 3,
        "width": 12,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 1,
          "widthType": "fixed",
          "width": 308,
          "height": 24
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778014892968",
      "updatedAt": "~m1795130299526",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {
      "template.value": {
        "mother": "06_LOGOS_View_Preview_System.md",
        "anchor": "q2-source-create-suggestion-hint-value",
        "sha256_utf8_LF": "1fd22b8d81a62cf74d7952810a4dc5c9f247f2d89d60633b116766ad76eb8942"
      }
    }
  },
  "container_association_suggestions": {
    "native_configuration_except_delegated_properties": {
      "id": "container_association_suggestions",
      "uuid": "4c0fd7b0-0621-439c-a716-f91ba0c7d8eb",
      "_comment": null,
      "type": "widget",
      "subtype": "ContainerWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "_direction": "vertical",
        "_disabledByIndex": [
          ""
        ],
        "heightType": "auto",
        "currentViewKey": null,
        "iconByIndex": [],
        "_flexWrap": false,
        "clickable": false,
        "_iconByIndex": [
          ""
        ],
        "headerPadding": "4px 12px",
        "showFooterBorder": true,
        "_align": "center",
        "enableFullBleed": false,
        "showBorder": true,
        "hidden": "{{ !input_analysis_result.value?.readiness?.canShowAssociationSuggestions || (!create_suggestion_hint.value && !project_create_inline_open.value && !entity_create_inline_open.value) }}",
        "showHeader": false,
        "hoistFetching": false,
        "margin": "4px 8px",
        "views": [],
        "showInEditor": false,
        "tooltipText": "",
        "padding": "12px",
        "_justify": "start",
        "style": {
          "background": "#f7fbff",
          "border": "#dcebff",
          "borderRadius": "10px"
        },
        "hiddenByIndex": [],
        "_hiddenByIndex": [
          ""
        ],
        "currentViewIndex": null,
        "_hasMigratedNestedItems": true,
        "transition": "none",
        "showHeaderBorder": true,
        "footerPadding": "4px 12px",
        "itemMode": "static",
        "_gap": "6px",
        "_tooltipByIndex": [
          ""
        ],
        "tooltipByIndex": [],
        "showFooter": false,
        "_viewKeys": [
          "View 1"
        ],
        "_type": "stack",
        "events": {},
        "_ids": [
          "00030"
        ],
        "viewKeys": [],
        "iconPositionByIndex": [],
        "_iconPositionByIndex": [
          ""
        ],
        "hovered": false,
        "loading": false,
        "overflowType": "scroll",
        "disabled": false,
        "_labels": [
          ""
        ],
        "disabledByIndex": [],
        "maintainSpaceWhenHidden": false,
        "showBody": true,
        "labels": []
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 173,
        "col": 0,
        "height": 5,
        "width": 6,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 3,
          "widthType": "fixed",
          "width": 335,
          "height": 152
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778072544279",
      "updatedAt": "~m1779367937844",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_open_project_create": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_open_project_create",
      "uuid": "d84075c0-25cb-48b5-9ec9-4085376242cb",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "bold/interface-arrows-button-right",
        "submitTargetId": null,
        "hidden": "{{\n  !input_raw.value ||\n  project_create_inline_open.value ||\n  entity_create_inline_open.value ||\n  project_create_suggestion_dismissed.value ||\n  !(\n    create_suggestion_state.data?.project?.shouldShowNoMatchHint ||\n    create_suggestion_state.data?.project?.shouldSuggestCreate\n  ) ||\n  Boolean(project_state.data?.isAmbiguous) ||\n  ((project_state.data?.matches?.length ?? 0) > 1) ||\n  Boolean(input_analysis_result.value?.association?.project?.selectedId || input_analysis_result.value?.association?.project?.candidateId)\n  }}",
        "ariaLabel": "",
        "text": "Crea progetto",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "project_create_inline_open.setValue(true);\n\nawait input_new_project_name.setValue(\n  create_suggestion_state.data?.project?.draftName || \"\"\n);"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "2823ed80",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_association_suggestions",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 8,
        "col": 1,
        "height": 5,
        "width": 5,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 12,
          "widthType": "fixed",
          "width": 230,
          "height": 44
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778070789638",
      "updatedAt": "~m1795130319385",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_open_entity_create": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_open_entity_create",
      "uuid": "6c1c7634-6964-4b3d-be15-9e78af50347f",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "bold/interface-arrows-button-right",
        "submitTargetId": null,
        "hidden": "{{\n  !input_raw.value ||\n  project_create_inline_open.value ||\n  entity_create_inline_open.value ||\n  entity_create_suggestion_dismissed.value ||\n  !(\n    create_suggestion_state.data?.entity?.shouldShowNoMatchHint ||\n    create_suggestion_state.data?.entity?.shouldSuggestCreate\n  ) ||\n  Boolean(entity_state.data?.isAmbiguous) ||\n  ((entity_state.data?.matches?.length ?? 0) > 1) ||\n  Boolean(input_analysis_result.value?.association?.entity?.selectedId || input_analysis_result.value?.association?.entity?.candidateId)\n  }}",
        "ariaLabel": "",
        "text": "Crea entità",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "allowWrap": true,
        "styleVariant": "solid",
        "submit": false,
        "iconBefore": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "const draftName =\n  create_suggestion_state.data?.entity?.draftName || \"\";\n\nawait input_new_entity_name.setValue(draftName);\n\nentity_create_inline_open.setValue(true);"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "2823ed80",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_association_suggestions",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 8,
        "col": 6,
        "height": 5,
        "width": 5,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 13,
          "widthType": "fixed",
          "width": 230,
          "height": 44
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778159055061",
      "updatedAt": "~m1795130334605",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "btn_cancel_project_create": {
    "native_configuration_except_delegated_properties": {
      "id": "btn_cancel_project_create",
      "uuid": "5f53c58c-5237-460a-8836-c4a1fb500e34",
      "_comment": null,
      "type": "widget",
      "subtype": "ButtonWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "fixed",
        "horizontalAlign": "stretch",
        "clickable": false,
        "iconAfter": "",
        "submitTargetId": null,
        "hidden": "{{ !create_suggestion_hint.value || ((() => {\n    if (project_create_inline_open.value || entity_create_inline_open.value) {\n      return true;\n    }\n\n    const project = create_suggestion_state.data?.project || {};\n    const entity = create_suggestion_state.data?.entity || {};\n\n    const hasProjectSuggestion =\n      !project_create_suggestion_dismissed.value &&\n      (\n        project.shouldShowNoMatchHint ||\n        project.shouldSuggestCreate\n      );\n\n    const hasEntitySuggestion =\n      !entity_create_suggestion_dismissed.value &&\n      (\n        entity.shouldShowNoMatchHint ||\n        entity.shouldSuggestCreate\n      );\n\n    return !(hasProjectSuggestion || hasEntitySuggestion);\n    })()) }}",
        "ariaLabel": "",
        "text": "Non ora",
        "margin": "4px 8px",
        "showInEditor": false,
        "tooltipText": "",
        "style": {},
        "allowWrap": true,
        "styleVariant": "outline",
        "submit": false,
        "iconBefore": "",
        "events": [
          {
            "method": "run",
            "params": {
              "src": "project_create_inline_open.setValue(false);\nentity_create_inline_open.setValue(false);\n\nproject_create_suggestion_dismissed.setValue(true);\nentity_create_suggestion_dismissed.setValue(true);\n\nawait input_new_project_name.setValue(\"\");\nawait input_new_entity_name.setValue(\"\");\nawait select_new_project_type_inline.clearValue();\nawait select_new_entity_type_inline.clearValue();"
            },
            "targetId": null,
            "pluginId": "",
            "waitType": "debounce",
            "event": "click",
            "type": "script",
            "id": "af27d91f",
            "waitMs": "0"
          }
        ],
        "loading": false,
        "loaderPosition": "auto",
        "disabled": false,
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_association_suggestions",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 13,
        "col": 1,
        "height": 5,
        "width": 10,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 14,
          "widthType": "fixed",
          "width": 230,
          "height": 44
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778071036027",
      "updatedAt": "~m1795130361773",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  },
  "text_event_data_title": {
    "native_configuration_except_delegated_properties": {
      "id": "text_event_data_title",
      "uuid": "94fdd943-6b2f-4db3-831a-dc32e0381626",
      "_comment": null,
      "type": "widget",
      "subtype": "TextWidget2",
      "namespace": null,
      "resourceName": null,
      "resourceDisplayName": null,
      "template": {
        "heightType": "auto",
        "horizontalAlign": "left",
        "hidden": "{{ !input_analysis_result.value?.readiness?.canShowEventData }}",
        "imageWidth": "fit",
        "margin": "4px 8px",
        "showInEditor": false,
        "verticalAlign": "center",
        "tooltipText": "",
        "value": "Dati evento",
        "style": {
          "fontSize": "13px",
          "fontWeight": "600",
          "fontFamily": "Inter",
          "color": "#111827"
        },
        "ariaLive": "off",
        "disableMarkdown": false,
        "overflowType": "scroll",
        "maintainSpaceWhenHidden": false
      },
      "style": {},
      "position2": {
        "type": "stack",
        "container": "container_input",
        "rowGroup": "body",
        "subcontainer": "00030",
        "row": 170,
        "col": 0,
        "height": 3,
        "width": 3,
        "tabNum": 0,
        "stackPosition": {
          "ordinal": 4,
          "widthType": "fixed",
          "width": 317,
          "height": 24
        }
      },
      "mobilePosition2": null,
      "mobileAppPosition": null,
      "tabIndex": null,
      "container": "",
      "createdAt": "~m1778279045417",
      "updatedAt": "~m1779367205923",
      "folder": "",
      "presetName": null,
      "screen": "page1",
      "boxId": null,
      "subBoxIds": null
    },
    "delegated_properties": {}
  }
}
```

### Dodici distacchi visivi legacy

Ogni handler ha già invalidazione esplicita del consenso prima della vecchia chiusura: incremento ConsentEpoch, PendingConsent=null e await event_confirmation.setValue(null). La rimozione non delega più tale responsabilità a Hide. Restanti istruzioni, eventi e loro ID conservati. L08 rimane non verificato LIVE.

| Componente | Evento / ID | Statement eliminato |
| --- | --- | --- |
| `select_project` | `change` / `eb265ab3` | `modalFrame1.setHidden(true);` |
| `select_entity` | `change` / `f93e6c67` | `modalFrame1.setHidden(true);` |
| `select1` | `change` / `dc33f060` | `modalFrame1.setHidden(true);` |
| `input_home` | `change` / `6a93bb9b` | `modalFrame1.setHidden(true);` |
| `button_handle_attivita` | `click` / `44bb8471` | `modalFrame1.setHidden(true);` |
| `btn_edit` | `click` / `c11af1ad` | `modalFrame1.setHidden(true);` |
| `btn_cancel_edit` | `click` / `0b517d3e` | `modalFrame1.setHidden(true);` |
| `btn_cancel_input_home` | `click` / `0b517d3e` | `modalFrame1.setHidden(true);` |
| `btn_nav_home` | `click` / `fe9f8378` | `modalFrame1.setHidden(true);` |
| `btn_nav_events` | `click` / `fe9f8378` | `modalFrame1.setHidden(true);` |
| `btn_command_go_events` | `click` / `4af043fc` | `modalFrame1.setHidden(true);` |
| `btn_nav_anagrafiche` | `click` / `fe9f8378` | `modalFrame1.setHidden(true);` |

### Oggetti legacy assenti

modalFrame1 (uuid null nel formato originale), modalTitle1, modalCloseButton1, text_exception_project, select_exception_project, text_exception_entity, select_exception_entity, button_exception_confirm e button_exception_cancel sono rimossi. Nessuna nuova modale sostitutiva; nessuna eliminazione di event_confirmation. UUID originali degli otto figli e diff integrale nel registro Runtime/pacchetto finale.

CHANGELOG

v01 — 2026-04-01

documentazione architettura base

v02 — 2026-04-03

integrazione parsing retrofit
integrazione matching step 2

v03 — 2026-04-03

fix pipeline insert
supporto unit compatte

v04 — 2026-04-04

introduzione label layer
integrazione label pipeline
miglioramento UX hint
gestione ambiguità input corto

v05 — 2026-04-23

introduzione update_event
introduzione edit_mode
aggiornamento confirm flow
centralizzazione UI state
aggiornamento append-only controllato
identificazione loop reattivo
allineamento architettura con runtime reale

v06 — 2026-04-30

introduzione parse_input_controlled come fonte parsing runtime
introduzione trigger_parse_debounced
stabilizzazione ui_state.parsed
completamento Normalization Layer Base
normalizzazione amount formato italiano
normalizzazione unit base
supporto unità compatte testuali
rimozione amount per numeri senza unità
rimozione parsing legacy da button_input_confirm
allineamento insert/update a ui_state.parsed
validazione insert con amount/unit normalizzati
validazione update con amount/unit normalizzati
fix race condition update → events_new
aggiornamento lista eventi dopo save completato
apertura prossimo nodo consigliato: Preview Alignment Base

v07 — 2026-04-30

completamento PREVIEW ALIGNMENT BASE
documentata formattazione italiana amount nella sintesi
introduzione formatAmountIT
introduzione formatUnitIT
euro visualizzato con due decimali
grouping migliaia visuale
unità tempo visualizzate coerentemente
singolare/plurale unit gestito
label cleaning preview aggiornato
rimozione amount/unit dalla label migliorata
risolto bug "minuti" → "uti"
separatore data/descrizione uniformato
introduzione previewStopTokens
introduzione getPreviewTokens
highlight locale reso unit-safe
confermato che preview non modifica DB
confermato save flow invariato
aggiornamento prossimo nodo consigliato: STEP 6.2 — DURATION NORMALIZATION

v08 — 2026-04-30

completamento ENGINE BASE — DURATION NORMALIZATION
definita unità canonica tempo in minuti
durate certe ore/minuti convertite in minuti
1 ora → 60 minuti
1,5 ore → 90 minuti
1 ora e 15 minuti → 75 minuti
2h30 → 150 minuti
2 ore 30 → 150 minuti
90 minuti → 90 minuti
giorni/settimane riconosciuti come ambigui ma non convertiti
aggiornato parse_input_controlled
preview durata aggiornata con forma umana
introdotto hint “Normalizzato: X minuti”
introdotto hint durata ambigua
label cleaning aggiornato per rimuovere durate composte
insert/update validati runtime
regressioni euro/date/numeri semantici superate
nessuna modifica DB
nessuna modifica button_input_confirm
nessuna modifica insert_event/update_event
nessuna modifica matching
nessuna type classification
aggiornamento prossimo nodo consigliato: STEP 6.3 — TYPE CLASSIFICATION BASE

v09 — 2026-05-01

completamento ENGINE BASE — TYPE CLASSIFICATION BASE
select1 allineato a ui_state.parsed.unit
parsed.unit = minuti → Tempo
euro + keyword controllate di uscita → Spesa
euro + keyword controllate di entrata → Incasso
euro senza direzione chiara → Evento
segnali economici contrastanti → Evento
scelta manuale utente preservata
type aggiunto al payload di button_input_confirm
insert_event salva events.type
update_event aggiorna events.type
override manuale validato su Spesa / Incasso
reset/stale value verificato
type persistito in DB
nessuna modifica schema DB
nessuna modifica parser
nessuna modifica matching
nessun refactor preview
nessun output/KPI anticipato
linting Retool residuo registrato come anomalia non bloccante
aggiornamento prossimo nodo consigliato: STEP 6.4 — MATCH ENGINE UNIFICATION

v10 — 2026-05-02

completamento MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL
project_state aggiornato come fonte minima matching project
entity_state aggiornato come fonte minima matching entity
aggiunti output matching:
- matches
- count
- hasMatch
- isAmbiguous
- singleMatch
- moreSpecificMatches
- hasMoreSpecificMatches
select_project allineato a project_state.data.singleMatch
select_entity allineato a entity_state.data.singleMatch
trigger_parse_debounced aggiorna parse_input_controlled + project_state + entity_state
btn_edit aggiorna parse_input_controlled + project_state + entity_state
match state live in create flow
match state live in edit flow
preview hint ambiguità allineati a isAmbiguous
preview highlight alimentato da matches
detection locale preview rimossa come fonte decisionale matching
confirm guard basata su ambiguità non risolta
ambiguità risolta manualmente non blocca salvataggio
nessun match non blocca salvataggio
priority match minimo implementato
ristrutturazione bagno → Ristrutturazione Bagno
casa mare → Casa Mare
villa 2 → Villa 2
hint informativo match più specifici introdotto
mario → Mario + hint entità più specifiche
villa → Villa + hint progetti più specifici
bug €500 nella label preview risolto
linting project_state/entity_state ripuliti
linting residui edit_mode/editing_event mantenuti come nodo futuro
nessuna modifica DB
nessuna modifica parser
nessuna modifica type classification
nessuna modifica duration normalization
nessun output/KPI anticipato

v11 — 2026-05-02

completamento UX / CLEANUP MICRO-BATCH POST MATCH ENGINE
documentato btn_cancel_edit
documentato annulla modifica senza update_event
documentato reset edit_mode / editing_event / input / select / ui_state.parsed
documentato fix doppia visibilità input/lista dopo Annulla
documentato input_events_search
documentato filtro client-side su list_events
documentata ricerca su raw_input / type / status / project / entity
documentata label creato/modificato lista eventi
documentata normalizzazione robusta created_at / updated_at
documentato marcatore leggero per eventi modificati
documentato no-op edit guard in button_input_confirm
documentato edit senza modifiche reali non aggiorna updated_at
documentato fix UI state per nuovo input da lista eventi
create flow validato
edit flow validato
annulla modifica validato
search/filter lista validato
WRITTEN / ERROR validati
regressione match/type/duration validata
DB invariato
parser invariato
Match Engine invariato
Type Classification invariata
Duration Normalization invariata
linting edit_mode/editing_event ancora residui non bloccanti
aggiornamento prossimo nodo consigliato a NEXT NODE da definire dopo chiusura aggiornamento documentale minimo

v12 — 2026-05-03

completamento LINTING / STATE HELPER CLEANUP
documentata risoluzione linting edit_mode: 'value' is not defined
documentata risoluzione linting editing_event: 'value' is not defined
rimossa dipendenza da additionalScope { value } per edit_mode / editing_event
introdotto passaggio controllato tramite window.__logos_edit_mode_value
introdotto passaggio controllato tramite window.__logos_editing_event_value
documentato edit_mode come helper tecnico window-backed
documentato editing_event come helper tecnico window-backed
documentato reset chiavi window dopo lettura helper
aggiornato btn_edit
aggiornato btn_cancel_edit
aggiornato button_input_confirm nel ramo no-op edit guard
aggiornato button_input_confirm nel reset finale dopo salvataggio reale
editing_event azzerato anche dopo update reale completato
create flow validato
edit flow validato
annulla modifica validato
edit senza modifiche reali validato
edit con modifica reale validato
updated_at / label creato-modificato validati
WRITTEN / ERROR validati
DB invariato
parser invariato
Match Engine invariato
Type Classification invariata
Duration Normalization invariata
preview invariata
lista eventi invariata
nessun output/KPI anticipato
aggiornamento prossimo nodo consigliato a NEXT NODE POST LINTING CLEANUP DA DEFINIRE

v13 — 2026-05-07

completamento PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
documentato create_suggestion_state
documentate variabili project_create_inline_open / project_create_suggestion_dismissed
documentate variabili entity_create_inline_open / entity_create_suggestion_dismissed
documentato insert_project
documentato insert_entity
documentato container_association_suggestions
documentati micro-editor project/entity
documentato bottone Ignora globale
documentati bottoni Annulla contestuali
documentato Duplicate Guard project/entity
documentato entity autofill controlled minimal
documentato project create flow
documentato entity create flow
documentato ignore globale suggestion
documentato che evento non viene salvato automaticamente dopo creazione project/entity
documentato che select_project/select_entity sono decisione utente finale
documentato flow combinato project + entity validato
documentato no-match generico salvabile
documentato blocco solo su ambiguità attiva
documentate nuove query attive insert_project / insert_entity
aggiornata integrazione Supabase con insert project/entity controllato
aggiunti pattern Create Suggestion State / Inline Resource Creation / User-confirmed Insert
DB schema invariato
parser invariato
type classification invariata
duration normalization invariata
nessun output/KPI anticipato
aggiornamento prossimo nodo consigliato a NEXT NODE POST PROJECT / ENTITY CREATE SUGGESTION DA DEFINIRE

v14 — 2026-05-09

completamento UX MOBILE COHERENCE PASS
documentata Home mobile rifinita
documentata card Esempi coerente
documentate Azioni rapide rifinite e predisposte
documentata Events list mobile rifinita
documentato Feedback mobile stabilizzato
documentato feedback_summary in ui_state
documentato handle_event_success non più gestore UI post-save
documentata rimozione success handler UI duplicati da insert_event / update_event
documentato button_input_confirm come gestore centrale feedback/routing
documentato insert reale → feedback 1800 ms → Home
documentato update reale → feedback 1800 ms → Lista eventi
documentato no-op edit → Lista eventi immediata senza update_event
documentato cancel create/input → Home
documentato cancel edit → Lista eventi
documentata Navigation dock Home / Eventi / Dashboard
documentata Dashboard presente ma disabilitata
documentata nav contestuale Home/Events
documentata nav nascosta durante input attivo e feedback
documentati Dati evento compatti con label inline nelle select
documentati Icon add-ons Retool nei pulsanti reali
documentato font-size input/select 16px per Safari iOS
documentato zoom automatico iOS Safari risolto
documentate select mobile funzionanti sia in digitazione sia in dropdown
documentata validazione reale iPhone 13 Safari
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
type classification invariata
duration normalization invariata
nessun output/KPI anticipato
aggiornamento prossimo nodo consigliato a NEXT NODE POST UX MOBILE COHERENCE PASS DA DEFINIRE

v15 — 2026-05-13

completamento COMMAND INTENT — CREATE PROJECT / ENTITY
documentato command_intent_state come query Retool page-level
documentato container_command_intent
documentati input_command_project_name / input_command_entity_name
documentati btn_command_create_project / btn_command_create_entity / btn_command_go_events
documentato comando generico “crea”
documentato create project incompleto
documentato create project completo
documentato create entity incompleto
documentato create entity completo
documentati sinonimi base crea / aggiungi / inserisci / nuovo / nuova
documentato elemento già presente
documentato “crea progetto villa” come blocco duplicato controllato
documentata guida non operativa “modifica evento”
documentato che comandi puri non salvano eventi
documentato che project/entity da command richiedono conferma utente
documentato riuso insert_project / insert_entity
documentato feedback_mode in ui_state
documentato feedback project_created
documentato feedback entity_created
documentato feedback evento ordinario preservato
documentato feedback_resume adattato a Evento / Progetto / Entità
aggiornato trigger_parse_debounced con command_intent_state
aggiornata pipeline input con command intent
aggiunto Command Intent Flow
aggiunti pattern Command Intent State / Pure Command Exclusion / Guided Command Action
evento normale non regressivo validato
edit flow non regressivo validato
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
type classification invariata
duration normalization invariata
nessun output/KPI anticipato
documentati residui:
- rendering progressivo input evento normale
- “Da verificare” interno alla Sintesi
- input analysis model unico non implementato
aggiornato next step architetturale post Command Intent

v16 — 2026-05-18

completamento UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
integrato esito CHECKPOINT — INPUT RENDERING STABILITY / PRIORITY REVIEW
integrato esito CHECKPOINT — UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
documentato ui_visibility_mode come Variable Retool
documentato ui_visibility_state come Transformer read-only
documentato ui_visibility_mode con valori empty / event / command
documentato trigger_parse_debounced aggiornato per ui_visibility_mode
documentato window.__logos_visibility_run_id
documentata classificazione locale event/command solo per visibilità UI
documentato che ui_visibility_state non sostituisce parser, matching, command_intent_state o create_suggestion_state
documentata centralizzazione Hidden principali:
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
documentato che in quella fase container_input era stabilizzato tramite ui_visibility_state.isInputFlow; stato successivamente superato dalla migrazione degli Hidden principali del flow input a input_analysis_result
documentato container vuoto durante digitazione risolto
documentato flash input flow ridotto
documentato container_app_nav micro-fix da input_raw.value a input_home.value
documentato bottom bar flash risolto
documentato text_input_analysis_loading vicino all’input principale
documentato text_edit_mode_notice per edit mode
documentato edit mode prevalente su command intent
documentato che durante edit mode scrivere “crea” non apre Command Intent
documentato feedback project/entity timing alignment
documentato micro-flash feedback project/entity residuo
documentati 5 linting Retool residui
documentato residuo “modifica” generico non riconosciuto come guida edit
documentato Input Analysis Model completo non implementato
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
command_intent_state invariato
preview content invariato
button_input_confirm payload invariato
insert_event / update_event invariati
insert_project / insert_entity invariati
test obbligatori 1–16 superati
aggiornato next step architetturale post UI Readiness

v17 — 2026-05-20

completamento PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
documentato preview_analysis_state come Transformer read-only
documentato preview_analysis_state come fonte hint/status/warning/Da verificare/associazioni mancanti della Sintesi
documentato che preview_analysis_state non modifica parser, matching, command_intent_state, create_suggestion_state, save flow o DB
documentato che la Sintesi resta responsabile del rendering HTML finale

completamento INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC
documentato input_analysis_result come Transformer compositivo read-only
documentata distinzione raw / selection / effective
documentato event / command / edit effective flow
documentato command raw vs command effective
documentato edit mode prevalente su command intent
documentato project/entity raw match vs effective usability
documentato che input_analysis_result non alimenta select_project / select_entity
documentato che input_analysis_result non costruisce payload save
documentato che input_analysis_result non sostituisce parser o matching

completamento INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS
documentato input_analysis_result come fonte UI controllata parziale
documentata migrazione di sintesi.Hidden a input_analysis_result
documentata migrazione di text_event_data_title / select1 / select_project / select_entity Hidden a input_analysis_result
documentata migrazione di container_command_intent.Hidden a input_analysis_result
documentata migrazione di container_association_suggestions.Hidden a input_analysis_result
documentata micro-copy notice associazioni mancanti coerente con presenza reale suggerimenti
documentato edit mode + input vuoto stabilizzato
documentato Home idle container nascosti durante edit mode
documentato Dati evento / Sintesi / Conferma nascosti con edit input vuoto
documentato che solo Annulla modifica resta visibile in edit input vuoto
documentato che in quella fase ui_visibility_state restava ancora operativo; stato successivamente superato da Visibility Migration Completion, che lo ha riclassificato come residuo tecnico deprecabile / rollback
documentato che container_input / loading / cancel / confirm restano fuori dalla migrazione corrente
documentato che button_input_confirm non è ancora migrato
documentato che button_input_confirm payload resta invariato
documentato che save readiness non è centralizzata
documentato aumento linting Retool a 19
aggiornati problemi noti
aggiornato stato architettura
aggiornati next step architetturali
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
command_intent_state invariato
insert_event / update_event invariati
insert_project / insert_entity invariati
nessun output/KPI anticipato

v18 — 2026-05-23

completamento INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
documentata migrazione container_input.Hidden a input_analysis_result
documentata migrazione text_input_analysis_loading.Hidden a input_analysis_result
documentata migrazione btn_cancel_edit.Hidden a input_analysis_result
documentata migrazione btn_cancel_input_home.Hidden a input_analysis_result
documentato canShowConfirm come flag visibility-only
documentata migrazione button_input_confirm.Hidden a input_analysis_result.readiness.canShowConfirm
documentato canShowConfirm distinto da canConfirm
documentato button_input_confirm.Disabled invariato
documentato button_input_confirm payload invariato
documentata rimozione dipendenza input_analysis_result → ui_visibility_state
documentato che input_analysis_result non legge più ui_visibility_state
documentato ui_visibility_state come residuo tecnico deprecabile
documentato ui_visibility_mode come latch leggero empty / event / command
documentato routing principale app su ui_state.view
documentati test Visibility Migration Completion
documentato residuo label “Importo” su durata
documentato residuo flash digitazione/cambio schermata

completamento LINTING / RETOOL QUERY SAFETY PASS
documentato linting Retool azzerato
documentata sostituzione ternari multilinea ambigui con if / else equivalenti
documentate correzioni in input_analysis_result
documentate correzioni in preview_analysis_state
documentate correzioni in create_suggestion_state
documentate correzioni in command_intent_state
documentata eliminazione query legacy typing_state
documentata eliminazione query legacy handle_event_success
documentata Performance unused query risolta
documentati test post-rimozione query legacy
aggiornata sezione QUERY ATTIVE
aggiornata sezione HELPER VISIBILITY TECNICI
aggiornato blocco UI VISIBILITY / INPUT ANALYSIS RESULT — HIDDEN CENTRALIZATION
aggiornati problemi noti
aggiornato stato architettura
aggiornati next step architetturali
confermato DB invariato
confermato parser invariato
confermato matching invariato
confermato command intent invariato nella logica funzionale
confermato suggestion invariata nella logica funzionale
confermato save flow invariato
confermato payload invariato

v19 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicato Pacchetto C — Documenti tecnici canonici su 04_LOGOS_Retool_Architecture
- documento aggiornato da v18 a v19
- confermato 04_LOGOS_Retool_Architecture come fonte canonica per componenti, query, Hidden, helper state, wiring Retool, input flow Retool, confirm flow Retool, feedback/routing, edit/cancel flow, suggestion/command UI e linting/query safety
- aggiunta sezione RESPONSABILITÀ CANONICA DEL DOCUMENTO
- chiarito che State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo dell’architettura Retool
- chiarito che il dettaglio completo resta in questo documento e nei documenti canonici collegati
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System per input flow, parser, normalization, Command Intent nel contesto input, create_suggestion_state e input_analysis_result
  - 02_LOGOS_Match_Engine per Match Engine project/entity
  - 03_LOGOS_Event_Lifecycle per lifecycle evento
  - 05_LOGOS_Database_Schema per schema DB
  - 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning, highlight e label visuali
  - LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
  - LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase as-is
- riallineati residui documentali su ui_visibility_state come stato storico / residuo tecnico deprecabile
- chiarito che gli Hidden principali del flow input leggono input_analysis_result dopo Visibility Migration Completion
- chiarito che ui_visibility_state resta presente solo come residuo tecnico deprecabile / rollback
- corretto residuo storico nel changelog v17 su ui_visibility_state operativo/non deprecato
- aggiunte note canoniche nelle sezioni:
  - PARSING FLOW + NORMALIZATION BASE + DURATION NORMALIZATION
  - MATCHING FLOW — FIRST CONTROLLED LEVEL
  - PREVIEW (SINTESI)
  - CONFIRM FLOW
- aggiornata sezione NEXT STEP / STATO DOCUMENTALE
- nessuna riduzione aggressiva applicata
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica preview
- nessuna modifica save flow
- nessuna modifica payload

v20 — 2026-06-01

- aggiornamento post INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION
- documento aggiornato da v19 a v20
- G29 Feedback / Input Flow Micro-flash Cleanup analizzato dal punto di vista Retool Architecture
- osservato micro-flash/riga container_input durante transizioni input / command / empty
- confermato comportamento riproducibile ma non bloccante
- confermata console Retool senza errori
- confermato che non sono state mantenute modifiche definitive al wiring
- confermato container_input.Hidden su input_analysis_result.value?.mode?.effectiveIsInputFlow
- confermato input_home Change handler nella versione pre-latch
- confermato che input_shell_visible non è parte dell’architettura Retool attiva
- confermato input_analysis_result invariato
- confermato ui_visibility_mode invariato
- confermato ui_visibility_state invariato come residuo tecnico deprecabile / rollback
- confermato command_intent_state invariato
- confermato preview_analysis_state invariato
- confermato button_input_confirm invariato
- confermato button_input_confirm.Disabled invariato
- confermato payload invariato
- confermato save flow invariato
- confermati insert_event / update_event invariati
- confermato DB invariato
- confermato Supabase invariato
- G29 classificato come residuo UX minore accettabile / in osservazione
- aggiunto Micro-flash Residual Observation Pattern
- nessuna anticipazione Preview Model / Hint State Consolidation
- nessuna anticipazione cleanup ui_visibility_state
- nessuna anticipazione output / KPI / dashboard

v21 — 2026-06-01

- completamento BUTTON CONFIRM READINESS ALIGNMENT
- documento aggiornato da v20 a v21
- aggiornato wiring Retool di button_input_confirm.Disabled
- Disabled ora legge solo project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo matches.length > 1 dalla guard Disabled
- confermato button_input_confirm.Hidden invariato
- confermato canShowConfirm come visibility-only
- confermato canConfirm come readiness funzionale distinta
- confermato button_input_confirm.Disabled come guard funzionale separata
- confermato button_input_confirm payload invariato
- confermati insert_event / update_event invariati
- confermato save flow invariato
- confermato parser invariato
- confermata duration normalization invariata
- confermata type classification invariata
- confermato matching invariato nella logica funzionale
- confermati project_state/entity_state come fonti matching
- confermati select_project/select_entity invariati
- confermato command_intent_state invariato
- confermato create_suggestion_state invariato
- confermato preview_analysis_state invariato
- confermato input_analysis_result invariato
- confermato DB invariato
- confermato Supabase invariato
- test AS-IS eseguiti su evento normale, spesa, durata, no-match, match univoco, warning più specifici, command intent, edit flow
- test mirati eseguiti su dati reali projects/entities
- test post-fix superati:
  - 20 euro materiale
  - 20 euro villa
  - 20 euro villa sierri
  - crea progetto test
- confermato che warning “progetti più specifici” e “entità più specifiche” restano non bloccanti
- rilevato fuori nodo rischio match generico / auto-select confidence
- caso osservato: 20 euro villa sierri → select_project = Villa + suggerimento nuovo progetto Villa Sierri
- deciso di assorbire il tema nel gap G22 Project Create Suggestion — Match Present / User Override
- nessun nuovo gap autonomo creato per evitare ridondanza e loop documentali
- nessuna anticipazione Match Engine Advanced
- nessuna modifica select options / candidate filtering
- nessuna modifica save readiness centralizzata
- nessuna anticipazione dashboard / KPI / output

v22 — 2026-06-04

- aggiornamento post PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE
- documento aggiornato da v21 a v22
- G22 completato a primo livello controllato
- create_suggestion_state aggiornato con requiresUserOverride
- requiresUserOverride documentato come flag per match presente + suggestion extension
- preview_analysis_state aggiornato per leggere create_suggestion_state.data.project/entity
- introdotti warning mirati:
  - Associazione progetto da controllare
  - Associazione entità da controllare
- create_suggestion_hint rifinito per mostrare solo la suggestion operativa
- rimossa duplicazione della selezione corrente nel container Suggerimenti associazione
- separazione semantica consolidata:
  - Da verificare = rischio decisionale
  - Suggerimenti associazione = azione disponibile
- documentato comportamento project:
  - 20 euro villa
  - 20 euro villa sierri
  - 20 euro villa sierri 6
- documentato comportamento entity:
  - 20 euro tecnico mario
  - 20 euro mario rossi
  - 20 euro mario giordano
- confermato che suggestion ignorata non blocca il salvataggio
- confermato che button_input_confirm.Disabled resta invariato
- confermato che button_input_confirm.Hidden resta invariato
- confermato payload invariato
- confermati insert_event / update_event invariati
- confermato save flow invariato
- confermato parser invariato
- confermato project_state / entity_state invariati
- confermati select_project / select_entity invariati
- confermato DB invariato
- confermato Supabase invariato
- confermato Command Intent non regressivo
- confermato che G22 non richiede G10A
- registrati residui fuori nodo:
  - balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
  - badge OK / status Sintesi da riallineare semanticamente
  - residui grafici/mobile polish da trattare in nodi UX dedicati o sessioni brevi

  v23 — 2026-06-15

- aggiornamento post INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
- documento aggiornato da v22 a v23
- documentato micro-nodo tecnico-funzionale su confine input/edit/command/suggestion
- documentata analisi AS-IS di command_intent_state, input_analysis_result e button_input_confirm
- documentato che command_intent_state non riconosceva modifica / correggi / cambia
- documentato rischio AS-IS:
  - modifica / correggi / cambia salvabili come eventi in create flow
  - modifica / correggi / cambia salvabili come update_event in edit flow
  - crea progetto test / crea entità test durante edit mode potevano diventare update_event
- documentato approccio scartato su input_analysis_result
- documentato rollback input_analysis_result alla base stabile
- confermato che nessuna modifica finale è stata mantenuta su input_analysis_result
- command_intent_state aggiornato con edit_generic_help
- modifica / correggi / cambia riconosciuti come guide generiche non operative
- txt_command_intent_description aggiornato per edit_generic_help
- text_edit_mode_notice aggiornato con micro-copy contestuale
- button_input_confirm aggiornato con EDIT MODE COMMAND GUARD
- guard locale button_input_confirm documentata nel confirm flow
- guard locale blocca command freschi durante edit mode prima di update_event
- guard locale mostra notifica warning
- guard locale non chiude edit mode
- guard locale non azzera editing_event
- guard locale non modifica payload
- guard locale non modifica button_input_confirm.Disabled
- guard locale non modifica insert_event / update_event
- command create project/entity durante edit mode non crea project/entity
- command create project/entity durante edit mode non aggiorna evento
- create flow modifica / correggi / cambia validato senza evento creato
- edit flow modifica / correggi / cambia validato senza update_event
- edit flow crea progetto test / crea entità test validato senza project/entity creati e senza update_event
- edit flow con input evento valido validato
- Annulla modifica validato
- G22 20 euro villa sierri non regressivo
- linting Retool 0
- aggiunti pattern:
  - Generic Edit Guide Command Pattern
  - Edit Mode Command Guard Pattern
  - Contextual Edit Notice Pattern
- registrato residuo UX accettato:
  in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili quando l’input è command riconosciuto
- residuo accettato perché update_event e creazioni improprie sono bloccati funzionalmente
- nessuna modifica DB
- nessuna modifica Supabase
- nessuna modifica payload
- nessuna modifica save flow
- nessuna modifica insert_event / update_event
- nessuna modifica button_input_confirm.Disabled
- nessuna modifica Match Engine
- nessuna riapertura G22
- nessuna anticipazione G10A
- nessun fuzzy matching
- nessun alias system globale
- nessun Input Analysis Model completo

v26 — 2026-11-02 — Revisione documentale N16/A4 — lotto completo per review.

- Revisione della preimage locale confermata dall'utente, inclusi i delta non
  approvati del primo lotto; nessuna loro approvazione implicita.
- Riconciliate le affermazioni operative pertinenti a N16 e qualificato lo
  storico; preservati i contenuti estranei al mandato e le revisioni anteriori.
- Documentati inventario, query, handler e limiti dall'export statico Logos (35).json.
- Preparazione per review: nessuna copia/Apply, nuova verifica live,
  pubblicazione o completamento definitivo A4 attestati.

v27 — 2026-11-09 — Preparazione documentale N18/DOC-01, non ancora copiata o pubblicata. Revisione R04: riconciliazione integrale delle sezioni preesistenti e dei rinvii, con matrice dedicata; copertura tecnica N18 e Source Coverage R03 preservate.

- Inserito contratto N18 della query condivisa, quattro chiamanti, nuovi Select, INSERT/feedback/refresh, riordino selezione T1B e limiti.
- Conservata la fotografia N16 come storico e corretti i soli rinvii di stato corrente; nessuna nuova verifica live o implementazione.

v28 — 2026-11-12 — N19/DOC-01, candidato documentale PREPARE.

- Recepiti i checkpoint Work Project T1–T3 ed Entity E1–E3 PASS, con provenienza e limiti dichiarati.
- R1 risolto nel perimetro delle prove; G35 e R2 distinti, storia G22/N18 preservata.
- Nessuna propria applicazione, verifica operativa o pubblicazione attestata; Core 35%, M04 PARZIALE.

v29 — 2026-11-12 — N20/DOC-01, candidato PREPARE. Contratto Salva corrente, Select e sei proprietà N20 documentati nel wiring. N16 conservato come baseline storica.

v30 — 2026-11-15 — N21, candidato PREPARE documentale. Contratto e prove nel raccordo N21 in apertura. Copia, verifica documentale assistita e pubblicazione Git pendenti.

v31 — 2026-11-16 — N21/DOC PREPARE R03: allineati inventario, Select, suggestion e ordine delle operazioni Conferma.

v32 — 2026-11-20 — Q2/STEP 4 PREPARE documentale finale: contratti correnti inline, sorgenti/configurazioni di competenza e rinvii riconciliati; storia preservata. Nessuna propria copia/Apply o pubblicazione attestata.

v33 — 2026-11-27 — Riconciliato il contratto corrente dell'Editor con M05/T1, mantenendo il wiring di Q2 e le evidenze N16/N20 come storico. La revisione R02 rettifica anche i raccordi interni interessati.

v34 — 2026-12-01 — Documentato il Prepare congelato M05/T2, con binding, contratto candidato e gate REST. Fotografia della Draft e wiring storico preservati.

v35 — 2026-12-07 — Consolidamento M05/T2. Tabella dei trasporti, wiring inline, conferma nel corpo e configurazioni native Q2. PASS limitato alle prove UAT acquisite. Consolidamento definitivo delle fonti T2 nella stessa versione candidata.

v36 — 2026-12-15 — Raccordati pannelli condivisi, confini di persistenza, guardie e matrice dei trasporti T3.

v37 — 2026-12-16 — Documentati i componenti dell’export 63, i cambi di UUID e posizione e i collegamenti ai sorgenti correnti.

v38 — 2026-12-26 — Allineati flusso comune, GET isolate, precedenza T3 e percorsi T2 residui.

v39 — 2026-12-29 — Raccordati processing, archivio, conferme e recupero R10 ai trasporti e alle proprietà della Draft.

v40 — 2026-12-29 — Integrati la query della lista NEW, il pannello Eventi e le azioni M10 nel cablaggio di page1.