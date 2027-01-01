# 00_PROJECT_Gap_Register
Versione: v43

DATA: 2027-01-01

## Residui M10

**P1-03 e P1-04 qualificate nei percorsi M10.** T1 conserva rettifiche e ricevute. T2 protegge la stessa richiesta e distingue un secondo rimborso intenzionale. La prova personale del 1° gennaio 2027 ha verificato la doppia conferma e il recupero su iPhone. Le due ricevute della prova R10 corrispondono a due azioni diverse, salvataggio e approvazione.

| Limite osservato | Trattamento |
| --- | --- |
| Due richieste con UUID diversi | Verificare l’esito di quella incerta. Un rimborso attivo dello stesso importo richiede conferma esplicita. |
| Risposta persa, memoria o stato discordanti | Dopo il ricaricamento manca il testo per ripresentare il comando. Un codice disponibile consente la verifica e, se necessario, il blocco tardivo. Per una NEW ancora diversa, controllare la scheda prima di continuare. Non forzare la pulizia. |
| Contesa fra operatori | R12 osserva l’esclusione transazionale sul medesimo identificativo. Nessuna prova di due scritture simultanee complete da operatori distinti. La perdita di risposta dopo commit è simulata. |
| Compatibilità | Ricaricare le pagine arretrate. Prima di ritirare privilegi diretti censire i chiamanti residui. Il ruolo condiviso non identifica la persona. Accumulo di chiavi locali nulle non misurato. |

[Esito e perimetro M10](00_PROJECT_Roadmap.md#tranche-m10) · [Riscontri di database](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10)

## UX Eventi R08

**Revisione finale · priorità alta proposta.** Maurizio ha superato le due prove guidate su Safari iPhone prima di R10. Conosceva percorso e termine di ricerca. Verificare anche la scoperta autonoma su desktop e Safari, separando gli impedimenti d’uso dalla rifinitura grafica secondo AL-05.

| Osservazione | Proposta da valutare | Criterio di verifica |
| --- | --- | --- |
| Dopo Cerca i risultati restano nascosti nel selettore. Le descrizioni lunghe si abbreviano. | Elenco subito sfogliabile anche senza testo, con data, descrizione su più righe, tipo, misura, stato, apertura al tocco e prosecuzione visibile. | Senza parole suggerite, trovare un rimborso annullato e distinguerlo dall’incasso. Se la ricerca è vuota di risultati, spiegare l’esito e permettere di azzerare il filtro. |
| Sotto Archivio eventi o Eventi conclusi restano ricerca, elenco e azioni delle bozze. | Mostrare una sola sezione con titolo e comandi propri. Conservare filtro, testo, risultati e posizione al ritorno. | Scorrere entrambe le sezioni fino in fondo senza incontrare la seconda ricerca o Approva e Scarta. Tornare alla verifica nello stesso punto. |
| Archivio eventi ed Eventi conclusi hanno nomi simili e pulsanti poco coerenti. | Confrontare prima dati e azioni di entrambi. Valutare accesso unico con filtri solo a copertura preservata, altrimenti nomi distinti, stile coerente e sezione attiva riconoscibile. | Scegliere al primo tentativo il percorso per un annullato, riconoscere la sezione e tornare alle bozze. |

La struttura dei due accessi resta da decidere. [Funzioni dei percorsi attuali](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md#eventi-m10).

## Direzione economica e valori di base

M06 porta il Core a **60/100**. G13 è soddisfatto per la sola direzione minima. P1-01 copre i valori verificati nella transizione NEW → WRITTEN, oltre alla precedente tranche referenziale. Restano fuori la bonifica dello storico, il controllo generale di ogni scrittura, la concorrenza M10 e i report M13. G11 resta INTEGRATO PARZIALE. Nessuna attivazione di G10A, G32/G34 o G08A. [Accettazione e limiti](00_PROJECT_State.md#accettazione-m06)

## G11 dopo M05/T3

**INTEGRATO PARZIALE.** D-M05-03 copre le coppie Entity e ruolo per Event, Operation e Project. Nel perimetro R01 sono accettati inserimento ordinario, gestione facoltativa e recupero. Restano distinte la FK primaria, la gerarchia stabile e l’identità dell’operazione. Le variazioni correnti non riscrivono i terminali né gli intervalli chiusi.

Il primo scostamento Safari resta senza diagnosi. La rettifica finale verificata chiude il residuo MULTIRUOLO. I due casi di bozza rilevati per lettura del sorgente sono [limiti di copertura](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#limiti-di-copertura-t3), senza attribuzione causale. Il consolidamento documentale T3 è verificato 11/11 e pubblicato.

## G11 dopo M05/T4

**INTEGRATO PARZIALE.** D-M05-04 è soddisfatta per le relazioni stabili multiple. Due Project possono condividere una coppia di Entity e restare distinguibili anche senza eventi. La rettifica conserva le attribuzioni precedenti. Il [riscontro T4](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#riscontri-m05t4) copre lo scenario rappresentativo di VF-06. La verifica complessiva M05 ha confermato il PASS di VF-06.

## Raccordo corrente — G11 integrato parziale

M04 è PASS qualificato per CF-02/VF-02, consolidato e pubblicato. Con il PASS di M05 il Core aveva raggiunto 52/100 sulla baseline v1.0 invariata. G11 recepisce la tranche D-M05-01 di M05/T1, con le gerarchie stabili in Supabase e nella Draft Retool. Il dettaglio del residuo è nella voce G11 di questo registro. [commit M04-Q4](https://github.com/moody58/LOGOS/commit/3a52a33782e8bedad09ae81530f7680ba1806b22) · [Checkpoint M05/T1](https://chatgpt.com/library?file_id=libfile_fa071b6c4364819186fe70fba1d73e28&account_id=personal)

M05/T2 copre D-M05-02/05/06 nel perimetro UAT della Draft ibrida R01/R02, con SQL R03 e provisioning PostgreSQL R01. PASS documentale assistito 12/12 e consolidamento pubblicato e verificato, con pulizia Workspace completata. T2 è concluso nel proprio perimetro. La [verifica complessiva](00_PROJECT_State.md#accettazione-m05) chiude P1-02 per CF-03. G11 resta **INTEGRATO PARZIALE**. [Stato e commit T2](00_PROJECT_State.md#m05t2--pass-funzionale-e-consolidamento-pubblicato)

R-A2-01 resta accettato. A2-C, G35, R2 Dirty, N22, UX-A/B/C/D, lint e i residui P1-01 esterni alla tranche M04 restano distinti. Le fotografie Q2 e precedenti mantengono i propri stati e il Core storico 35%.

## Snapshot Q2 — tranche UX-06 su G11

**G11 INTEGRATO PARZIALE, M04 PARZIALE, Core 35% invariato.** La tranche UX-06 è implementata e verificata nella Draft: riconoscimento canonico separato dall’associazione; decisioni INACTIVE indipendenti inline; freshness, consenso e percorso unico; Toggle e suggerimenti UX-R1; collaudo INSERT/UPDATE sullo stesso evento; dodici distacchi visivi e rimozione persistita della vecchia modale.

Restano gerarchie/metadata, omonimie concorrenti non atomiche, funzioni avanzate e residui P1-01. Non viene chiuso genericamente G35, G38 o R2 Dirty; il polish Q2 non ricertifica altri ambiti UI. N22/logo mobile resta escluso. L08 è limite di copertura LIVE del Click Vai agli eventi, non FAIL né nuovo handler da correggere. Linting inventariato, non azzerato.

Sorgenti, prove e limiti: [Retool Runtime Real](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#fotografia-finale-q2--draft-inline-senza-modale). Questo lotto prepara il consolidamento, non ne attesta copia/pubblicazione o chiusura globale. Le sezioni seguenti esplicitamente datate conservano i rispettivi stati storici.


## Snapshot — consolidamento N20/DOC-01

Questa revisione recepisce il consolidamento N20/DOC-01. La prova di pubblicazione richiede una verifica esterna dello SHA su GitHub.

G03 resta INTEGRATO BASE con la creazione canonica N18. G11 resta INTEGRATO PARZIALE: N16 Editor Base, N18 creazione con ACTIVE esplicito, N20 Editor Stato PASS nella Draft. La classificazione volontaria copre ACTIVE ↔ INACTIVE e NULL → ACTIVE/INACTIVE. Mantenendo lo Stato, anche NULL è preservato. Restano separati filtri INACTIVE/NULL, UX-06, policy di matching, gerarchie/metadata e limite di omonimie concorrenti non atomiche. **Core 35%, M04 PARZIALE.**

## Snapshot N19 — R1 e pubblicazione

R1 tecnicamente risolto nel perimetro dei checkpoint Work Project T1–T3 PASS ed Entity E1–E3 PASS, nodo CP-LOGOS-M04-R1-PREVIEW-SELECTION-20261111-19. Il contratto corrente del nome selezionato e del testo letto è nella madre 06_LOGOS_View_Preview_System.md; il registro non ne duplica la logica.

N19/DOC-01 pubblicato su main a `e8bfd8f06a0072681bf29f7ce9c68f649b33fe16`. G35 resta IDENTIFICATO e distinto e R2 Dirty projects_list resta irrisolto.

Il raccordo N18 seguente è conservato come fotografia storica: R1 era allora aperto.

Fonti: dossier Work LOGOS_N19_DOC01_EVIDENZE_WORK_PROJECT_ENTITY_20261111.md, raccolto l'11 novembre 2026: checkpoint Project T1–T3 PASS ed Entity E1–E3 PASS trasferiti dalla conversazione Work. Sono collaudi LIVE riportati da Work, non nuove verifiche LIVE indipendenti di N19/DOC-01. Work riferisce la Draft salvata (Save disabilitato dopo il salvataggio), senza Publish. Non è disponibile un export completo post-N19. L'hash della preimage Entity applicativa non è riportato nel dossier; l'immagine Project T3 citata non è allegata e non è dichiarata acquisita.

R2 Dirty projects_list resta escluso e irrisolto; G35 Status Semantics Alignment resta aperto e distinto da R1. Nessuna modifica N19 a parser, matching, database, lifecycle, salvataggio eventi, create_anagrafica, N17/UX-06; limiti di concorrenza, feedback e linting invariati. Core 35%, M04 PARZIALE.

------------------------------------------------
SNAPSHOT N18 / G03 E G11 — 9 NOVEMBRE 2026
------------------------------------------------

**G03 — Project/Entity Create Suggestion: INTEGRATO BASE, esteso e collaudato in N18.** Quattro percorsi Project/Entity inline e Command Intent convergono su `create_anagrafica` in `page1`, Nome/Tipologia obbligatori e `ACTIVE` esplicito, due INSERT riutilizzate, preflight omonimie e verifica post-INSERT. Cinque creazioni autorizzate confermate; evento non salvato automaticamente. Non è una garanzia atomica sulle omonimie concorrenti.

**G11 — Data Structure/Entity Hierarchy: INTEGRATO PARZIALE.** N16 Editor Base PASS, A4 pubblicato a `dab06fa7df871b482bad691e530c62f5fd8b0260`; N18 estende la creazione canonica, ma non completa M04. Il default `ACTIVE` dei **nuovi** Project ed Entity nei quattro percorsi N18 è attivo, mentre stato Editor, filtro matching/associazioni su `INACTIVE`/`NULL`, riattivazione e deroga UX-06 sono ancora da implementare secondo il contratto N17. Nessuna migrazione di record legacy o nuova regola DB.

**R1 osservato:** avviso «Villa selezionato» proveniente da `preview_analysis_state` dopo la corretta selezione T1B, senza correzione autorizzata. Il riferimento al preesistente G35 non ne attesta automaticamente l'assorbimento o la risoluzione. **R2 di sessione:** `projects_list` Dirty in una vecchia scheda Chrome, distinto dalla versione Draft salvata con `enableTransformer: false`; non trattarlo come query canonica modificata. Limiti di osservazione: toast T2 e feedback transitorio T3; nessun guasto inferibile. Concorrenza N16/A2 **non atomica** resta accettata.

**Prove/provenienza:** checkpoint N18 Apply statico, Apply/collaudo T1–T4, T1B conclusivo, linting/salvataggi; N16/A4 e N17 distinti. Eventi **268 → 268**, linting **13 → 11**. **Core 35% → 35%, M04 PARZIALE**. Nessun nuovo Gap ID, nuova priorità, nodo o correzione applicativa creati dal solo raccordo documentale.

------------------------------------------------

SNAPSHOT N16 — G11 (2 NOVEMBRE 2026, ANTECEDENTE A N18)
------------------------------------------------

G11 — Data Structure / Entity Hierarchy: **INTEGRATO BASE per la tranche
Editor Project/Entity Nome/Tipologia; macro-gap ancora INTEGRATO PARZIALE**.
La Readiness storica è completata e non va riaperta. L'Editor Base ora
esiste ed è stato collaudato: R03 Nome PASS LIVE, A1 Tipologia PASS LIVE,
A2 protezioni PASS circoscritto, A3 navigazione e mobile PASS 8/8 manuale.
Il consolidamento documentale A4 è stato pubblicato il 2 novembre 2026 al commit dab06fa7df871b482bad691e530c62f5fd8b0260. Seguì N18/DOC-01; le prove N16 restano storiche.

**Residuo R-A2-01 (accettato, non protetto):** controllo omonimie
normalizzate basato su snapshot pre-save, senza atomicità contro rinomine
concorrenti di UUID distinti. `projects.name` ha UNIQUE esatto, non
normalizzato; `entities.name` non ha UNIQUE. La correzione A2-C è esclusa
dalla decisione della discussione madre: nessuna attivazione implicita.

**Residui funzionali:** Stato visibile ma non editabile nell'Editor Base;
UX-06 sugli inattivi e significato dei `status=NULL` storici restano requisiti decisionali N17 da implementare; il default `ACTIVE` è già operativo nei quattro percorsi N18. Restano il limite difensivo A2 su un `type` artificialmente
iniettato fuori dalla UI; «Altre opzioni» nel Command Intent e possibile
creazione da Anagrafiche senza duplicazioni sono miglioramenti differiti.
Parent, metadata avanzati, alias, merge, fuzzy/G10A, Data Hygiene e guided
event mode completa non risultano integrati dalla tranche N16.

Fonte: checkpoint N16 Q1/Q2A/Q2B, R03, A1, A2, A3; prove LIVE,
statiche, MOCK e manuali distinte. M04 rimane PARZIALE e l'avanzamento Core
v1.0 resta 35% → 35%. Nessun nuovo ID gap o nodo creato.

------------------------------------------------
SCOPO
------------------------------------------------

Tracciare i gap strutturali, funzionali, UX e documentali emersi durante audit,
sviluppo reale e sessioni operative LOGOS.

Il Gap Register serve a:

- conservare debiti e nodi futuri
- distinguere gap integrati da gap aperti
- impedire perdita di elementi strategici
- evitare apertura di nodi non prioritari
- mantenere ordine tra backlog, roadmap e stato reale
- supportare la Roadmap senza duplicarla

Il documento NON deve diventare:

- diario operativo completo
- duplicato dello State
- duplicato della Roadmap
- duplicato dei documenti tecnici canonici
- raccolta completa dei test già consolidati altrove

Regola:

il Gap Register registra il gap, lo stato, la priorità e l’azione futura.

Il dettaglio tecnico completo resta nei documenti canonici:

- 01_LOGOS_Input_System per input / parser / command / input_analysis_result
- 02_LOGOS_Match_Engine per matching project/entity
- 03_LOGOS_Event_Lifecycle per lifecycle evento
- 04_LOGOS_Retool_Architecture per componenti/query/Hidden/wiring Retool
- 05_LOGOS_Database_Schema per schema DB
- 06_LOGOS_View_Preview_System per Sintesi / preview / hint / warning
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase as-is

------------------------------------------------
STATO GAP
------------------------------------------------

Ogni gap può essere:

- IDENTIFICATO
- IN OSSERVAZIONE
- VALIDATO
- INTEGRATO PARZIALE
- INTEGRATO
- INTEGRATO BASE
- SCARTATO
- NON PRIORITARIO

------------------------------------------------
GAP REGISTER — SINTESI CONTROLLATA
------------------------------------------------

Il dettaglio storico/implementativo dei gap integrati non viene duplicato qui.

Questo registro mantiene:

- ID gap
- stato
- significato operativo
- azione futura
- fonte canonica per il dettaglio completo

------------------------------------------------
SNAPSHOT STORICO — REENTRY 2026-09-30
------------------------------------------------

REENTRY / STATE RECONSTRUCTION — ALLINEAMENTO DOCUMENTALE COMPLETATO

Discrepanza trattata:
State v30, Roadmap v23 e Gap Register v21 indicavano ancora la Readiness come passo futuro, mentre la sessione Readiness era già conclusa.

Esito:
- discrepanza documentale assorbita nei tre documenti aggiornati
- Readiness completata senza modifiche runtime
- Editor Base aperto solo nella chat, mai applicato né testato
- nessuna regressione runtime dedotta dalla discrepanza
- G11 resta un macro-gap parzialmente trattato: policy e readiness completate, implementazione Editor Base non attiva
- nessun altro gap implementato o chiuso nel presente ciclo
- prossimo nodo da definire e confermare con l'utente dopo l'allineamento

Fonti:
- checkpoint Readiness già acquisito e conferma esplicita dell'utente nella ripresa
- baseline GitHub 5f21ee0 — ENTITY HIERARCHY
- State v30, Roadmap v23, Gap Register v21 e Database Schema v11
- runtime documentato Retool v21 / Supabase v6; nessuna verifica live effettuata nel ciclo

Checkpoint:
- Data Structure: già assorbito, archiviabile
- Readiness: esito e vincoli assorbiti; conservare originale come riferimento storico
- alla baseline 5f21ee0 il checkpoint originale Readiness non è ancora tracciato nel repository; questo ciclo non lo ricrea né lo altera

Documenti aggiornati e consegnati come file scaricabili:
- 00_PROJECT_State v31
- 00_PROJECT_Roadmap v24
- 00_PROJECT_Gap_Register v22

Documenti tecnici e runtime manifest invariati nel ciclo.
Le copie PC cambiano tramite il ciclo documentale; commit/push pubblicano i documenti.
Per gli allegati vale il Kernel Manifest: nessuna duplicazione ordinaria dei documenti
canonici; checkpoint attivi e materiali di chat hanno provenienza dichiarata.
Nessun aggiornamento automatico dello snapshot della sessione attiva.
GitHub resta alla baseline verificata finché l'utente non recepisce i file e completa commit/push locale.

------------------------------------------------
GAP RESIDUI PRIORITARI
------------------------------------------------

ID: G29

NOME:
Feedback / Input Flow Micro-flash Cleanup

STATO:
IN OSSERVAZIONE — RESIDUO UX MINORE ACCETTABILE

DESCRIZIONE:

Il nodo INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION ha analizzato il flash/riga container_input durante transizioni input / command / empty.

Il comportamento è risultato:

- riproducibile
- visivo
- non bloccante
- privo di errori console
- non collegato a parser
- non collegato a matching
- non collegato a DB
- non collegato a payload
- non collegato a save flow

Sono stati testati senza soluzione stabile definitiva:

- Hidden di container_input
- Hidden dei figli principali
- layout/stile di container_input
- container_home
- wrapper
- micro-latch input_shell_visible

Esito:

- nessuna modifica runtime definitiva mantenuta
- rollback effettuato alla base stabile
- residuo classificato come accettabile e da mantenere in osservazione

Azione:

non riaprire come micro-fix ordinario.

Riaprire solo se:

- il flash peggiora sensibilmente
- diventa bloccante
- genera regressioni UX reali
- viene aperto un nodo dedicato/refactor sulla visibility/rendering del flow input

Vincoli:

- non inseguire ulteriormente micro-flash non bloccanti
- non modificare parser
- non modificare matching
- non modificare DB
- non modificare insert/update
- non modificare payload
- non modificare save flow
- non introdurre latch paralleli senza nodo dedicato
- non eliminare ui_visibility_state fuori cleanup dedicato

Fonte canonica:
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

ID: G33

NOME:
Button Confirm Readiness Alignment

STATO:
INTEGRATO

DESCRIZIONE:

button_input_confirm.Hidden era già migrato a input_analysis_result.readiness.canShowConfirm.

Nel nodo BUTTON CONFIRM READINESS ALIGNMENT è stato verificato e aggiornato button_input_confirm.Disabled.

Esito:

- Hidden resta governato da input_analysis_result.readiness.canShowConfirm
- canShowConfirm resta visibility-only
- canConfirm resta readiness funzionale distinta
- Disabled resta guard funzionale separata
- Disabled ora legge solo project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo matches.length > 1
- payload invariato
- insert_event / update_event invariati
- parser invariato
- matching invariato nella logica funzionale
- input_analysis_result invariato
- DB invariato

Decisione:

G33 è chiuso.
Non resta nodo operativo aperto su button_input_confirm.Disabled.

Residui collegati ma fuori G33:

- save readiness completa non centralizzata
- button_input_confirm.Disabled non migrato dentro input_analysis_result
- match generico salvabile / auto-select confidence da assorbire in G22

Regola:

Non riaprire G33 salvo regressione reale del bottone Conferma.
Eventuali evoluzioni future della save readiness devono essere nodo separato.

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

ID: G17

NOME:
Preview Model / Hint State Consolidation

STATO:
IN OSSERVAZIONE — CANDIDATO POST INPUT ANALYSIS RESULT

DESCRIZIONE:

La Sintesi resta layer ibrido:

- rendering
- label cleaning
- highlight
- micro-copy
- hint/warning/status
- blocco “Da verificare”

preview_analysis_state ha ridotto parte della logica embedded,
ma non ha trasformato la Sintesi in view pura.

Azione:

valutare nodo dedicato solo dopo chiusura audit documentale o se emerge problema UX prioritario.

Fonte canonica:
- 06_LOGOS_View_Preview_System

---

ID: G35

NOME:
Status Semantics Alignment

STATO:
IDENTIFICATO — RESIDUO UX/SEMANTICO POST G22

DESCRIZIONE:

In alcuni casi la Sintesi può mostrare status OK insieme a card “Da verificare”.

Il nodo G22 ha reso più evidente il residuo:

- la card Da verificare può mostrare un warning decisionale non bloccante
- il badge OK può restare semanticamente debole se l’utente legge dall’alto verso il basso
- il problema è visuale/semantico, non funzionale

Nota temporale: la micro-copy dell'esempio G22 seguente è storica. La sorgente del nome nell'avviso è stata corretta in N19; il problema di status OK insieme al warning resta G35, IDENTIFICATO.

Esempio:

Da verificare:
Associazione progetto da controllare
Villa selezionato · testo letto: Villa Sierri

ma status Sintesi ancora OK.

Azione:

valutare nodo dedicato STATUS SEMANTICS ALIGNMENT.

Obiettivo:

- riallineare OK / Verifica / Attenzione alla presenza reale di warning significativi
- migliorare comprensione mobile
- non modificare save flow
- non modificare button_input_confirm.Disabled
- non trasformare warning non bloccanti in blocchi

Vincoli:

- non modificare payload
- non modificare DB
- non modificare Supabase
- non modificare matching
- non riaprire G22 salvo regressione reale
- non anticipare Input Analysis Model completo

Fonte canonica:
- 06_LOGOS_View_Preview_System
- 04_LOGOS_Retool_Architecture

---

ID: G38

NOME:
Preview / Missing Association Notice Cleanup

STATO:
IDENTIFICATO — RESIDUO UX/SEMANTICO POST G22

DESCRIZIONE:

Il balloon blu “Manca progetto / Manca entità” può risultare ridondante rispetto al container Suggerimenti associazione in alcuni casi.

Durante G22 è emerso che l’utente legge la UI dall’alto verso il basso:

- Sintesi
- Da verificare
- notice associazioni mancanti
- Suggerimenti associazione
- Dati evento

Il notice resta utile perché informa che manca un’associazione anche quando non esiste una suggestion operativa.

Tuttavia può creare rumore se nella stessa schermata sono già presenti suggerimenti operativi chiari.

Azione:

valutare nodo dedicato Preview/UX.

Obiettivo:

- decidere se mantenere il notice nella Sintesi
- decidere se spostarlo, ridurlo o renderlo più contestuale
- mantenere distinta la notice informativa dalla suggestion operativa
- migliorare leggibilità mobile

Vincoli:

- nessuna modifica DB
- nessuna modifica payload
- nessuna modifica save flow
- nessuna modifica button_input_confirm.Disabled
- nessuna modifica create_suggestion_state salvo necessità esplicita
- nessuna modifica G22 salvo regressione reale

Fonte canonica:
- 06_LOGOS_View_Preview_System
- 04_LOGOS_Retool_Architecture
- 01_LOGOS_Input_System

---

ID: G39

NOME:
Edit Mode Command-like Visual Residue

STATO:
IN OSSERVAZIONE — RESIDUO UX ACCETTABILE

DESCRIZIONE:

Dopo il nodo INPUT CONTEXT CONSISTENCY,
i command riconosciuti durante edit mode vengono bloccati funzionalmente.

Tuttavia, quando l’utente scrive un command durante edit mode, possono restare visibili:

- Sintesi
- Suggerimenti associazione
- Dati evento

Il comportamento è visivamente ambiguo,
ma non genera rischi funzionali perché:

- `button_input_confirm` delega `begin`. In edit `confirm_event` blocca ogni ramo di scrittura quando il comando fresco dello snapshot coincide con l’input normalizzato
- project/entity non vengono creati
- edit mode resta attivo
- Annulla modifica resta disponibile
- text_edit_mode_notice mostra guidance contestuale

Esempi:

- edit mode + modifica
- edit mode + correggi
- edit mode + cambia
- edit mode + crea progetto test
- edit mode + crea entità test

Azione:

non aprire come nodo immediato.

Rivalutare solo se:

- il residuo confonde realmente l’utente in uso continuativo
- si apre un nodo dedicato su edit mode UI / command visibility
- si decide consapevolmente di intervenire sugli Hidden senza destabilizzare input_analysis_result

Vincoli:

- non modificare input_analysis_result fuori nodo dedicato
- non rendere container_command_intent operativo in edit mode
- non modificare save flow
- non modificare payload
- non modificare button_input_confirm.Disabled
- non riaprire G21 o G30 salvo regressione reale
- non introdurre Input Analysis Model completo per un residuo visuale

Fonte canonica:
- 01_LOGOS_Input_System
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

ID: G30

NOME:
Command Intent — Edit Guide Generic Alias

STATO:
INTEGRATO BASE

DESCRIZIONE:

Il nodo INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY ha integrato a primo livello controllato gli alias generici:

- modifica
- correggi
- cambia

Comportamento:

- riconosciuti da command_intent_state
- commandType = edit_generic_help
- commandFamily = guide
- canExecute = false
- trattati come guide non operative
- non salvano eventi
- non aprono edit flow automatico
- non modificano record

Create flow:

- mostra guida generica non operativa
- nasconde Sintesi evento
- nasconde Dati evento
- nasconde Conferma evento
- nessun insert_event

Edit flow:

- edit mode resta prevalente
- text_edit_mode_notice mostra guidance contestuale
- `confirm_event` blocca ogni scrittura evento se il comando fresco dello snapshot corrisponde all’input in edit
- nessun update_event
- nessun insert_project / insert_entity

Residui fuori G30:

- alias system globale non implementato
- fuzzy / typo command recognition non implementati
- “modifica progetto” non gestito come command strutturale
- guidance UI più pulita in edit mode possibile solo in nodo futuro dedicato

Regola:

G30 non deve essere riaperto come nodo base.
Riaprire solo se:

- modifica / correggi / cambia tornano a essere salvabili come eventi
- modifica / correggi / cambia tornano a produrre update_event
- emergono regressioni command_intent_state su edit_generic_help

Fonte canonica:
- 01_LOGOS_Input_System
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

ID: G21

NOME:
Suggestion Create vs Edit Consistency

STATO:
INTEGRATO PARZIALE — COMMAND / EDIT BOUNDARY STABILIZZATO

DESCRIZIONE:

Il nodo INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY ha stabilizzato la parte più rischiosa del gap:

- input command-like durante edit mode
- command create project/entity durante edit mode
- alias generici modifica / correggi / cambia
- rischio update_event improprio
- rischio creazione strutturale impropria durante edit mode

Esito:

- command riconosciuti durante edit mode non diventano update_event
- crea progetto / crea entità durante edit mode non creano record strutturali
- modifica / correggi / cambia non creano eventi in create flow
- modifica / correggi / cambia non aggiornano eventi in edit flow
- la guardia introdotta in Input Context Consistency apparteneva al Click dell’epoca. Nella Draft T2 il Click delega a `confirm_event`, che applica la guardia
- input_analysis_result resta alla base stabile

Residuo UX accettato:

in edit mode, quando viene rilevato un command, possono restare visibili:

- Sintesi
- Suggerimenti associazione
- Dati evento

Classificazione residuo:

UX non bloccante.

Motivo:

- update_event è bloccato
- project/entity non vengono creati
- edit mode resta attivo
- Annulla modifica resta disponibile
- save flow resta sicuro

Azione futura:

non aprire nodo immediato.

Riaprire G21 solo se emergeranno casi reali in cui:

- suggestion create/edit divergono in modo funzionalmente rischioso
- in edit mode una suggestion produce creazione impropria
- una suggestion altera select_project/select_entity in modo inatteso
- un command riconosciuto aggira la guard e arriva a update_event

Vincoli:

- non modificare DB
- non modificare parser
- non introdurre creazioni automatiche
- non trasformare edit mode in command flow operativo
- non modificare input_analysis_result fuori nodo dedicato
- preservare select_project / select_entity come decisione utente
- non riaprire G22 salvo regressione reale

Fonte canonica:
- 01_LOGOS_Input_System
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

ID: G32

NOME:
Cleanup Obsolete UI Guards / Query Reduction

STATO:
IDENTIFICATO — CLEANUP FUTURO

DESCRIZIONE:

Dopo input_analysis_result e Visibility Migration Completion,
alcune guardie/query legacy possono essere obsolete.

Azione:

valutare solo dopo stabilità documentata e cleanup dedicato.

Vincoli:

- procedere uno alla volta
- test dopo ogni micro-rimozione
- non modificare parser/matching/save flow/DB
- non eliminare ui_visibility_state fuori nodo dedicato

Fonte canonica:
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

ID: G34

NOME:
UI Visibility State Decommission / Wrapper Reduction

STATO:
IDENTIFICATO — RESIDUO TECNICO POST VISIBILITY MIGRATION

DESCRIZIONE:

ui_visibility_state non è più letto da input_analysis_result
e non governa più gli Hidden principali migrati,
ma resta fisicamente presente come residuo tecnico / rollback.

Azione:

decommission solo in nodo dedicato.

Possibili esiti futuri:

1. eliminazione
2. archiviazione come riferimento storico
3. mantenimento temporaneo come rollback tecnico

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

------------------------------------------------
GAP STRUTTURALI FUTURI
------------------------------------------------

ID: G11

NOME:
Data Structure / Entity Hierarchy

STATO:
INTEGRATO PARZIALE — Editor Base, Stato, matching, UX-06, gerarchie T1, correlazioni T2 e partecipazioni T3 riutilizzate in T4 nei rispettivi perimetri

DESCRIZIONE:

Il nodo DATA STRUCTURE / ENTITY HIERARCHY — CONTROLLED AS-IS + DECISION MODEL ha consolidato la policy base per projects/entities senza modifiche DB o runtime.

La policy stabilisce:

- Project = contenitore operativo che può avere partecipanti anche senza eventi
- Entity = soggetto associabile direttamente a Project, Operation o Event con ruoli espliciti
- type = natura dell’oggetto, non ruolo occasionale
- chiavi DB type in inglese + label UI italiane
- parent_project_id / parent_entity_id = gerarchie stabili monogenitore della stessa classe, disponibili nel perimetro M05/T1
- metadata = campo strategico per profili guidati futuri
- duplicati = prevenzione base N16 tramite snapshot; atomicità fra UUID distinti non implementata, nessun merge automatico
- alias = futuro modello dedicato, non parent
- Data Hygiene storico = da rimandare a fine sviluppo core / pre-analisi dati
- LOGOS = vertical-ready, non vertical-hardcoded

Fotografia storica dell'export Supabase recepito nel giugno 2026
(non descrive la distribuzione corrente dei dati dopo N16):

- projects presenti e usati, ma parent_project_id vuoto e type quasi non valorizzato
- entities presenti e usate, ma parent_entity_id vuoto, metadata {}, status vuoto e type quasi non valorizzato
- rilevati record test/sviluppo, un project senza nome, una entity senza nome e duplicato Cliente Test
- eventi con riferimenti project/entity non orfani
- system_logs minimale

Decisioni operative della policy storica e del consolidamento:

- il nodo decisionale originario non prevedeva migrazioni. R02 è stato installato successivamente in M05/T1
- parent si assegna esplicitamente nell'Editor anagrafico, senza inferenza automatica
- non valorizzare metadata da input evento rapido
- non introdurre type verticali hard-coded
- non aprire alias engine
- non aprire merge duplicati
- non aprire Data Hygiene subito
- non aprire G10A per questo tema

Sotto-nodo readiness:

PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE

Stato: COMPLETATO COME READINESS DECISIONALE, senza modifiche runtime.

Esito:
- input libero assistito distinto da guided mode completa
- GO storico per PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT
- NO-GO guided event mode completa
- nessuna migrazione DB richiesta dalla Readiness

Tranche emersa:

PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT

Stato attestato: **EDITOR BASE IMPLEMENTATO E COLLAUDATO (N16)**;
A4 documentale è stato successivamente pubblicato a `dab06fa7df871b482bad691e530c62f5fd8b0260`.
La creazione canonica N18 sui quattro percorsi e l’Editor Stato N20 sono PASS nella Draft; G11 resta INTEGRATO PARZIALE. La candidatura storica non
descrive più il runtime presente.

Perimetro storico emerso dalla Readiness, ora da distinguere dall'implementazione:
- Editor Nome/Tipologia e controlli base realizzati e collaudati in N16
- UUID e Stato preservati nei salvataggi provati; Stato non editabile
- Select con chiavi DB e label italiane; nessuna attestazione di modifica
  generalizzata delle query insert o della gestione Stato dei nuovi record

N21 e Q2 mantengono il proprio perimetro nelle associazioni evento, con eccezione INACTIVE esplicita e conservazione della FK storica. M05/T1 attua le relazioni stabili intra-tipo. Il caso concorrente principale è collaudato per ciascun grafo. Direzioni inverse, abort di A, deadlock esteso e confronto integrale delle impronte storiche rimangono limiti delle evidenze T1.

**Residuo grafico accettato** — su Safari iPhone alcune righe di pulsanti si sovrappongono o cambiano posizione. Disposizione e leggibilità, in chiaro e dark adattiva, restano non verificate e sono rinviate al perfezionamento grafico. Il PASS funzionale Safari 7/7 resta valido. [Checkpoint M05/T1](https://chatgpt.com/library?file_id=libfile_fa071b6c4364819186fe70fba1d73e28&account_id=personal)

**Copertura M05** — D-M05-02, D-M05-05 e D-M05-06 hanno SQL R03 installato e Verify strutturale PASS storico. La Draft ibrida R01/R02 ha ottenuto PASS funzionale T2 nel perimetro UAT. Il consolidamento documentale è pubblicato e verificato. Publish Retool conserva il proprio gate. D-M05-03 ha PASS tecnico in Draft nel perimetro R01. T4 riusa T3 per il [conteggio per coppia](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#conteggio-per-coppia-in-m05t4). I casi incompleti o ambigui sono esclusi in simulazione SQL di sola lettura. Non è stato provato un rifiuto in scrittura. La Draft T1 resta distinta dalla pubblicazione.

Restano fuori dalla qualificazione la genealogia avanzata e le regole di validazione proprie delle istanze. Escludere dalle derivazioni tutte le fixture sintetiche e i ruoli di prova. Nessuna pulizia eseguita o autorizzata per T4.

La [prova D05](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#riscontri-d-m05-05) conferma che il cambio di partecipante sull’Operation conserva l’attribuzione del versamento NEW. Il PASS di VF-04 non copre la contabilizzazione definitiva.

**Residui autonomi G11** — Restano da qualificare il metadata guidato e la gestione delle omonimie concorrenti.

Altri ambiti residui:
- metadata avanzato
- merge duplicati
- alias engine
- fuzzy/G10A
- Data Hygiene storica
- qualificazione dell’archiviazione anagrafica e dell’eventuale eliminazione amministrativa. La policy Q1 conserva lo storico con INACTIVE. [Policy di conservazione](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#conservazione-delle-anagrafiche)
- guided event mode completa
- dashboard / KPI / output
- istanze verticali

**Rischio potenziale Data API.** Il 404/PGRST205 del 1° dicembre riguarda discovery e nuove superfici T2. PostgreSQL dedicato ha consentito il PASS UAT nel perimetro successivo. Causa radice ed estensione ad altre superfici NON VERIFICATE. [Riscontro storico](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#impedimento-storico-della-data-api) · [AL-10](00_PROJECT_Roadmap.md#residui-e-criteri-anti-loop-approvati)


I conteggi e i dati export recepiti nella policy sono quelli della sessione Data Structure del giugno 2026, non una nuova verifica live.

Fonte canonica:
- 05_LOGOS_Database_Schema
- 00_PROJECT_Roadmap
- 00_PROJECT_State
- 04_LOGOS_Retool_Architecture per il contratto tecnico dell'Editor Base N16
- LOGOS_RETOOL_RUNTIME_REAL per inventario e fotografia statica qualificata

---

ID: G13

NOME:
Economic Direction Advanced

STATO:
MINIMO QUALIFICATO IN M06 · PARTE AVANZATA APERTA

DESCRIZIONE:

Spesa e Incasso determinano rispettivamente uscita ed entrata. Sommare gli importi esatti prima di formattarli. Separare Tempo ed escludere Evento informativo dai flussi.

Attualmente:

- type Spesa / Incasso è persistito
- amount economico valido positivo in euro con al massimo quattro decimali significativi dopo la virgola
- nessun direction field
- nessun amount firmato
- nessun report economico attivo

Azione:

Usare la [versione efficace](../01_RUNTIME_LOGOS/03_LOGOS_Event_Lifecycle.md#rettifiche-m10) e distinguere i rimborsi collegati. I KPI richiedono ancora P1-05. Le [SELECT sintetiche](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m06) coprono solo VF-07 limitata.

Fonte canonica:
- 01_LOGOS_Input_System
- 05_LOGOS_Database_Schema
- 00_PROJECT_Roadmap

---

ID: G08A

NOME:
Duration Advanced — giorni / settimane

STATO:
IDENTIFICATO COME SOTTO-GAP FUTURO

DESCRIZIONE:

Ore/minuti sono normalizzati in minuti.
Giorni/settimane restano ambigui e non convertiti automaticamente.

Azione:

valutare solo in nodo dedicato.

Vincoli:

- evitare conversioni automatiche ambigue
- preservare duration normalization ore/minuti già stabile

Fonte canonica:
- 01_LOGOS_Input_System
- 06_LOGOS_View_Preview_System

---

ID: G10A

NOME:
Match Engine Evolution Advanced / Partial Ambiguity

STATO:
IDENTIFICATO COME SOTTO-GAP FUTURO

DESCRIZIONE:

Evoluzione futura del matching:

- alias
- fuzzy leggero
- ranking avanzato
- ambiguità parziale
- confidence
- filtering select su ambiguità

Azione:

non introdurre senza nodo dedicato.

Nota post G22:

il tema match presente + suggestion extension emerso durante G33 è stato risolto in G22 a primo livello controllato.

G10A resta macro-gap futuro solo per evoluzioni più ampie del Match Engine:

- ranking globale
- fuzzy matching
- alias
- confidence score strutturale
- uso delle relazioni nel matching avanzato
- deduplicazione
- partial ambiguity avanzata
- filtering contestuale delle select

Non riaprire G22 dentro G10A salvo regressione reale.

Il caso “20 euro villa sierri” non richiede G10A.

Fonte canonica:
- 02_LOGOS_Match_Engine

---

ID: G04

NOME:
Logging System / Versioning

STATO:
IN OSSERVAZIONE

DESCRIZIONE:

Sistema futuro di log, revisioni, errori, audit trail e rollback.

Azione:

non prioritario ora.
Da rivalutare se emerge bisogno reale di audit modifiche o rollback.

Fonte canonica:
- 03_LOGOS_Event_Lifecycle
- 05_LOGOS_Database_Schema
- LOGOS_SUPABASE_RUNTIME_REAL

---

ID: G05

NOME:
Input Modes — Libero vs Guidato

STATO:
IN OSSERVAZIONE

DESCRIZIONE:

Possibile doppia modalità futura:

- input libero
- form guidato

Azione:

non prioritario.
Da rivalutare dopo Command Intent, Input Analysis, Data Structure e Azioni Rapide.

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture

---

ID: G06

NOME:
Multi-source Input

STATO:
NON PRIORITARIO

DESCRIZIONE:

Input da API, voice, Siri, import o automazioni esterne.

Azione:

non lavorare ora.
Da rivalutare solo dopo input system maturo, engine più completo e sicurezza API valutata.

Fonte canonica:
- 01_LOGOS_Input_System
- 00_PROJECT_Roadmap

------------------------------------------------
GAP UX / MODULI FUTURI
------------------------------------------------

ID: G23

NOME:
Azioni Rapide Operative

STATO:
VALIDATO — NODO FUTURO

DESCRIZIONE:

La Home contiene azioni rapide predisposte ma non operative:

- Registra spesa
- Registra incasso
- Registra tempo
- Registra evento

Azione:

renderle operative solo in nodo dedicato,
senza bypassare input_analysis_result, parser, matching o conferma utente.

Fonte canonica:
- 04_LOGOS_Retool_Architecture
- 01_LOGOS_Input_System

---

### G24 — Dashboard Base e qualificazione BI

ID: G24

NOME:
Dashboard Base

STATO:
VALIDATO — QUALIFICAZIONE BI PENDENTE, OBBLIGATORIA PRIMA DELLE ISTANZE

DESCRIZIONE:

Dashboard predisposta e disabilitata nel Navigation dock secondo la fotografia documentale. L'orientamento approvato dalla Regia R02 richiede una piattaforma BI scelta, integrata e collaudata realmente prima delle installazioni operative ASPRI e ADEXIMA.

Azione:

Qualificare la piattaforma dopo il consolidamento delle proiezioni e della qualità dati. Usare una Dashboard Base dimostrativa per la verifica del percorso utente, della correttezza e freschezza dei dati, degli accessi e della replicabilità, in raccordo con M13/M14. Le dashboard avanzate e verticali restano rinviabili. Il gate BI vale zero punti aggiuntivi nella baseline del Core. La modalità di accesso da LOGOS e i criteri operativi puntuali si qualificano nel mandato BI.

Fonti:
- [Roadmap — gate BI prima delle istanze](00_PROJECT_Roadmap.md#gate-bi-prima-delle-istanze)
- [Schema database](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md)

---

ID: G25

NOME:
Icon System / Mobile Polish Finale

STATO:
IN OSSERVAZIONE

DESCRIZIONE:

Sistema icone misto:

- Icon add-ons Retool nei componenti reali
- emoji/HTML in Sintesi e Feedback

Nota post G22:

durante G22 sono emersi piccoli residui grafici/mobile polish legati a gerarchia visiva, hint/warning e leggibilità.

Questi residui sono puramente visuali e non bloccanti.
Vanno trattati più avanti o in sessioni brevi, senza riaprire logiche funzionali già consolidate.

N22/W ha salvato nella Draft Light Warm Hybrid, CTA e logo esteso. L’utente ha accettato la sospensione operativa. Il caso Safari iPhone riferito dall’utente lascia il logo al terzo posto, dopo titolo e sottotitolo, mentre su desktop era sopra entrambi. L’ultima posizione orizzontale dopo la prova di trascinamento e la causa del riordino restano senza riscontro conclusivo.

Rinviati alla futura UX/template: ordine responsive del logo, focus visibile di «Eventi» osservato come debole in Chrome, leggibilità mobile dei testi piccoli, eventuali override Inter, fallback e caricamento dei pesi di Source Sans 3 e IBM Plex Mono. Il dark globale fu revocato prima dell’Apply. Publish ed export integrale finale della Draft N22 restano non attestati.

Rivalutare questi residui durante il polish, preservando il layout desktop e senza estendere i PASS circoscritti a tutto il template. [Fotografia Retool N22](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#fotografia-n22--brand-identity-light-warm-hybrid)

Fonte canonica:
- 04_LOGOS_Retool_Architecture
- 06_LOGOS_View_Preview_System

---

ID: G20

NOME:
Core Event System / Modular Instances

STATO:
VALIDATO — VINCOLO STRATEGICO / VERTICAL-READY

DESCRIZIONE:

LOGOS resta Core Event System modulare.
ASPRI / ADEXIMA / MaurizioLab sono istanze future,
non nodi operativi da anticipare.

Nota post Data Structure / Entity Hierarchy:

Il principio viene precisato come:

LOGOS deve essere vertical-ready, non vertical-hardcoded.

Significa:

- il core resta neutro e stabile
- il sistema non deve diventare subito gestionale verticale rigido
- type, parent e metadata devono preparare profili applicativi futuri
- metadata può sostenere in futuro dati come coordinate cantieri, contatti, informazioni animali, note operative e profili specifici
- le istanze future devono appoggiarsi al core, non deformarlo prematuramente

Azione:

Preservare la neutralità del Core. Il passaggio operativo ad ASPRI e poi ad ADEXIMA segue la Road to Core v1.0, incluso il gate G24. Dashboard specifiche, CRM e altri moduli verticali restano nei rispettivi mandati futuri.

Fonte canonica:
- 00_PROJECT_Roadmap
- 00_PROJECT_State
- 05_LOGOS_Database_Schema

---

ID: G26

NOME:
Mobile Safari Font Baseline

STATO:
INTEGRATO COME REGOLA TECNICA

DESCRIZIONE:

Input/select mobile Safari devono mantenere font-size minimo 16px per evitare zoom automatico iOS.

Azione:

non riaprire salvo regressioni reali.
Da ricordare nel polish finale.

Fonte canonica:
- 04_LOGOS_Retool_Architecture

------------------------------------------------
GAP INTEGRATI / ARCHIVIO COMPATTO
------------------------------------------------

I gap seguenti sono integrati o integrati a livello base.

Non devono essere riaperti come nodo base.
Eventuali evoluzioni devono diventare sotto-gap o nodi dedicati.

G22 — Project Create Suggestion — Match Present / User Override / Auto-select Confidence
STATO: INTEGRATO BASE

Fonte canonica:
- 02_LOGOS_Match_Engine per policy match presente + suggestion extension
- 01_LOGOS_Input_System per create_suggestion_state / preview_analysis_state nel contesto input
- 04_LOGOS_Retool_Architecture per wiring Retool
- 06_LOGOS_View_Preview_System per warning Da verificare e micro-copy preview
- LOGOS_RETOOL_RUNTIME_REAL per runtime reale as-is

Nota temporale N19: gli esiti e le micro-copy G22 sotto conservano la baseline originaria. Per guardia e nome effettivamente selezionato vale il contratto N19 della madre Preview; la risoluzione R1 non riapre né riclassifica G22.

Esito:

- caso guida “20 euro villa sierri” risolto
- match presente + suggestion extension classificato
- create_suggestion_state espone requiresUserOverride
- requiresUserOverride segnala che esiste una select già valorizzata ma l’input suggerisce una candidate più specifica
- preview_analysis_state consuma requiresUserOverride
- card Da verificare mostra warning mirato:
  - Associazione progetto da controllare
  - Associazione entità da controllare
- micro-copy consolidata:
  - [baseName] selezionato · testo letto: [candidateName]
  - [baseName] selezionata · testo letto: [candidateName]
- container Suggerimenti associazione mostra solo l’azione disponibile:
  - Possibile nuovo progetto
  - Possibile nuova entità
- rimossa duplicazione della selezione corrente dal container Suggerimenti associazione
- warning generici “Esistono progetti più specifici” / “Esistono entità più specifiche” non usati più come segnale principale nei casi G22
- Conferma resta attiva
- suggestion ignorata non blocca salvataggio
- select_project / select_entity restano decisione finale salvabile
- button_input_confirm.Disabled invariato
- payload invariato
- save flow invariato
- DB invariato
- Supabase invariato
- G10A non necessario per questo caso

Regola:

G22 non deve essere riaperto come nodo base.

Riaprire solo se:

- compare regressione reale nel caso match presente + suggestion extension
- requiresUserOverride non viene generato quando necessario
- la UI torna a permettere salvataggio inconsapevole senza warning mirato
- si decide esplicitamente di aprire G10A per ranking/fuzzy/alias/confidence avanzata

Residui collegati ma fuori G22:

- G35 Status Semantics Alignment
- G38 Preview / Missing Association Notice Cleanup
- G25 Icon System / Mobile Polish Finale
- G10A Match Engine Evolution Advanced solo per casi realmente avanzati

---

G36 — Preview / Event Data Label Semantic Alignment
STATO: INTEGRATO

Fonte canonica:
- 06_LOGOS_View_Preview_System per comportamento visuale della Sintesi, label valore e micro-copy.
- LOGOS_RETOOL_RUNTIME_REAL per runtime reale Retool as-is.

Esito:

- risolto residuo semantico label “Importo” su valori durata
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

Regola:

G36 non deve essere riaperto come nodo base.
Eventuali evoluzioni future della Sintesi devono confluire in G17 Preview Model / Hint State Consolidation o in gap specifici.

G37 — Documentation Architecture Audit / Redundancy Reduction
STATO: COMPLETATO / INTEGRATO COME REGOLA DOCUMENTALE
Fonte canonica:
- 00_PROJECT_KERNEL_MANIFEST per Principio Fonti Canoniche e Session Boot Matrix
- CHECKPOINT — DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION per esito finale del nodo
- 00_PROJECT_State per stato post-audit
- 00_PROJECT_Roadmap per sequenza post-audit

Esito:

- fonti canoniche definite
- documenti core alleggeriti
- documenti tecnici canonici preservati
- runtime manifest normalizzati
- Kernel Manifest aggiornato
- Session Boot Matrix consolidata
- regola aggiornamenti futuri consolidata
- stress test documentale finale completato
- checkpoint finale prodotto

Regola:

G37 non deve essere riaperto come nodo documentale generico.
Eventuali futuri interventi documentali devono essere aperti solo se emerge un problema reale di ridondanza, perdita ricostruibilità o incoerenza tra fonti canoniche.

G33 — Button Confirm Readiness Alignment

STATO: INTEGRATO

Fonte canonica:
- 01_LOGOS_Input_System per relazione input flow / button_input_confirm / readiness
- 04_LOGOS_Retool_Architecture per wiring Retool
- LOGOS_RETOOL_RUNTIME_REAL per runtime reale as-is

Esito:

- button_input_confirm.Disabled aggiornato
- Disabled ora legge solo project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo matches.length > 1
- button_input_confirm.Hidden invariato
- canShowConfirm resta visibility-only
- canConfirm resta readiness funzionale distinta
- button_input_confirm.Disabled resta guard funzionale separata
- button_input_confirm.Disabled non migrato dentro input_analysis_result
- payload invariato
- insert_event / update_event invariati
- save flow invariato
- parser invariato
- matching invariato nella logica funzionale
- input_analysis_result invariato
- DB invariato
- Supabase invariato

Regola:

G33 non deve essere riaperto come nodo base.
Eventuali evoluzioni future della save readiness o della centralizzazione canConfirm devono essere nodo separato.

Nota post G22:

Il rischio match generico / auto-select confidence osservato durante G33 è stato assorbito e risolto in G22 a primo livello controllato.

G33 non deve essere riaperto per questo tema.

G30 — Command Intent — Edit Guide Generic Alias
STATO: INTEGRATO BASE

Fonte canonica:
- 01_LOGOS_Input_System per command_intent_state ed edit_generic_help
- 03_LOGOS_Event_Lifecycle per esclusione dal lifecycle evento
- 04_LOGOS_Retool_Architecture per wiring Retool
- LOGOS_RETOOL_RUNTIME_REAL per runtime reale as-is

Esito:

- modifica / correggi / cambia riconosciuti come guide generiche non operative
- commandType edit_generic_help introdotto
- create flow protetto da eventi impropri su alias generici
- edit flow protetto da update_event impropri tramite EDIT MODE COMMAND GUARD
- nessun edit flow automatico
- nessun evento salvato
- nessun record modificato automaticamente

Regola:

G30 non deve essere riaperto come nodo base.
Eventuali alias avanzati, typo/fuzzy recognition o command strutturali tipo “modifica progetto”
devono essere nodo futuro distinto.

G21 — Suggestion Create vs Edit Consistency
STATO: INTEGRATO PARZIALE

Fonte canonica:
- 01_LOGOS_Input_System
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

Esito:

- stabilizzato il rischio command/edit più immediato
- command riconosciuti durante edit mode non diventano update_event
- command create project/entity non creano project/entity durante edit mode
- alias generici modifica / correggi / cambia non salvano eventi
- input_analysis_result preservato stabile
- save flow preservato

Residuo:

resta possibile un residuo visuale in edit mode:
Sintesi / Suggerimenti / Dati evento possono restare visibili con command riconosciuto.

Classificazione:

residuo UX accettato e tracciato in G39.

Regola:

G21 non deve essere riaperto come nodo base salvo regressione reale o nuovo caso funzionale concreto.

G01 — Normalization Model
STATO: INTEGRATO PARZIALE
Fonte canonica: 01_LOGOS_Input_System

G02 — Processor / Engine Flow
STATO: VALIDATO / PARZIALMENTE AVVIATO
Fonte canonica: 01_LOGOS_Input_System, 04_LOGOS_Retool_Architecture, LOGOS_RETOOL_RUNTIME_REAL

G03 — Project / Entity Create Suggestion
STATO: INTEGRATO BASE
Fonte canonica: 01_LOGOS_Input_System, 02_LOGOS_Match_Engine, 04_LOGOS_Retool_Architecture, 05_LOGOS_Database_Schema

Nota:
il comportamento base di creazione project/entity resta in G03;
la creazione canonica N18 è ora collaudata nei quattro percorsi, con
Nome/Tipologia obbligatori e ACTIVE esplicito (dettaglio nelle madri Retool).
La policy match presente + suggestion extension è stata completata in G22.

G07 — Preview Alignment
STATO: INTEGRATO
Fonte canonica: 06_LOGOS_View_Preview_System

G08 — Duration Normalization Base
STATO: INTEGRATO BASE
Fonte canonica: 01_LOGOS_Input_System

G09 — Type Classification Base
STATO: INTEGRATO BASE
Fonte canonica: 01_LOGOS_Input_System, 05_LOGOS_Database_Schema

G10 — Match Engine Unification
STATO: INTEGRATO BASE
Fonte canonica: 02_LOGOS_Match_Engine

G12 — Events List Label / Updated At Display
STATO: INTEGRATO
Fonte canonica: 03_LOGOS_Event_Lifecycle, 04_LOGOS_Retool_Architecture

G14 — Linting / State Helper Cleanup
STATO: INTEGRATO
Fonte canonica: 04_LOGOS_Retool_Architecture, LOGOS_RETOOL_RUNTIME_REAL

G15 — Edit Mode Cancel / Return to Events List
STATO: INTEGRATO
Fonte canonica: 03_LOGOS_Event_Lifecycle, 04_LOGOS_Retool_Architecture

G16 — Events List Search / Filter Bar
STATO: INTEGRATO
Fonte canonica: 04_LOGOS_Retool_Architecture

G18 — UX Mobile Coherence Pass
STATO: INTEGRATO BASE
Fonte canonica: 04_LOGOS_Retool_Architecture, 06_LOGOS_View_Preview_System

Per la revisione finale di Eventi vedere [UX Eventi R08](#ux-eventi-r08).

G19 — Command Intent — Create Project / Entity
STATO: INTEGRATO BASE
Fonte canonica: 01_LOGOS_Input_System, 03_LOGOS_Event_Lifecycle, 04_LOGOS_Retool_Architecture

Nota post Input Context Consistency:

G19 resta integrato base.
Il nodo Input Context Consistency ha esteso il comportamento command con:

- edit_generic_help
- alias modifica / correggi / cambia
- blocco command riconosciuti durante edit mode tramite button_input_confirm

Questa estensione è documentata specificamente in G30 e G21.

G27 — Input Rendering Stability / Container Structure
STATO: INTEGRATO BASE / EVOLUTO IN INPUT ANALYSIS RESULT
Fonte canonica: 01_LOGOS_Input_System, 04_LOGOS_Retool_Architecture

G28 — Input Analysis Result / Single Interpretation Layer
STATO: INTEGRATO PARZIALE — VISIBILITY MIGRATION COMPLETION
Fonte canonica: 01_LOGOS_Input_System, 04_LOGOS_Retool_Architecture

G31 — Linting / Retool Query Safety Pass
STATO: INTEGRATO
Fonte canonica: 04_LOGOS_Retool_Architecture, LOGOS_RETOOL_RUNTIME_REAL

------------------------------------------------
ORDINE CONSIGLIATO GAP / NODI
------------------------------------------------

Nel REENTRY storico non era stato assegnato un prossimo nodo.
L'ordine di backlog precedente resta un riferimento storico. Lo snapshot N20 documenta il consolidamento N20/DOC-01. Il raccordo in apertura riporta lo stato corrente. Nessun nodo funzionale
successivo è assegnato da questo elenco.

Readiness G11 completata. Il macro-gap resta INTEGRATO PARZIALE dopo N16, N18, N20, N21, UX-06 Q2 e il PASS complessivo M05. Lo stato e i residui sono nella voce G11.

Backlog non attivato:
1. G11 — valutare nei mandati pertinenti i residui della voce G11, inclusi omonimie concorrenti e metadata guidato.
2. G35 — Status Semantics Alignment
3. G38 — Preview / Missing Association Notice Cleanup
4. G17 — Preview Model / Hint State Consolidation
5. G39 — Edit Mode Command-like Visual Residue, solo se il residuo UX diventa realmente problematico
6. G10A — Match Engine Evolution Advanced / Partial Ambiguity, solo per evoluzione avanzata reale
7. G13 — Economic Direction Advanced, residuo oltre il minimo M06
8. G08A — Duration Advanced / Giorni-Settimane
9. G32 / G34 — Cleanup Obsolete UI Guards / ui_visibility_state Decommission
10. G23 — Azioni Rapide Operative
11. G24 — [Dashboard Base e qualificazione BI](#g24--dashboard-base-e-qualificazione-bi). La posizione in questo elenco è storica. Per le dipendenze vale la Roadmap.
12. G04 — Logging / Versioning
13. G05 — Input Modes
14. G06 — Multi-source Input

I vincoli preesistenti sulle dipendenze e sull'anti-deriva restano validi.
Questo elenco appartiene al backlog storico. Per parent e correlazioni vedere G11. Per Dashboard Base, BI e istanze operative valgono G24 e la [Road to Core v1.0](00_PROJECT_Roadmap.md#road-to-core-v10).

Nota Data Hygiene:

Data Hygiene storico non va anticipato ora.
Va pianificato dopo consolidamento core e prima dell’analisi dati/KPI,
salvo protezioni anti-nuovo-sporco come blocco record senza nome o alert duplicato esatto.

Nota Match Engine:

G10A non va aperto per completare la policy data structure.
Alias, fuzzy, ranking, confidence e deduplicazione avanzata restano futuri
perché dipendono da una base project/entity più chiara.

Nota Preview/UX:

G35, G38 e G17 restano gap validi,
ma non devono bloccare il consolidamento data structure se non emergono regressioni UX reali.

Vincoli strategici permanenti:

- G20 — Core Event System / Modular Instances / Vertical-ready
- G26 — Mobile Safari Font Baseline

Nota:

G22 è completato e non è più nodo operativo immediato.
G30 è completato a livello base e non è più nodo operativo immediato.
G21 è integrato parziale per la parte command/edit/suggestion trattata.
G29 resta residuo UX minore accettabile in osservazione.
G33 è completato e non va riaperto salvo regressione reale.
G36 è completato e non resta nodo candidato attivo.

La sequenza deve evitare loop:

- non riaprire G22 salvo regressione reale
- non riaprire G30 salvo regressione reale
- non usare G10A per rifinire micro-copy o status preview
- non anticipare Input Analysis Model completo per residui visuali
- non modificare input_analysis_result per residui edit command-like fuori nodo dedicato
- non aprire guided mode completa senza readiness/minimum scope
- non usare metadata come scorciatoia caotica per relazioni core
- non usare parent per alias o duplicati

------------------------------------------------
REGOLA GAP REGISTER
------------------------------------------------

Un gap diventa nodo operativo solo se:

✔ necessario nello sviluppo reale
✔ validato su uso concreto
✔ non sostituibile da soluzione più semplice
✔ utile al nodo operativo imminente
✔ coerente con State e Roadmap

Un gap NON diventa nodo operativo se:

- anticipa la roadmap
- richiede refactor globale
- introduce complessità non validata
- non è necessario al problema immediato
- crea rischio di regressione su runtime stabile

CHANGELOG

v01 — 2026-04-01

Creazione Gap Register
Consolidamento gap da audit + gap analysis
Introduzione sistema di validazione progressiva

v02 — 2026-04-30

aggiornato G01 Normalization Model a INTEGRATO PARZIALE
aggiornato G02 Processor / Engine Flow a VALIDATO / PARZIALMENTE AVVIATO
aggiunti gap G07 Preview Alignment
aggiunto gap G08 Duration Normalization
aggiunto gap G09 Type Classification Base
aggiunto gap G10 Match Engine Unification
aggiunto gap G11 Data Structure / Entity Hierarchy
classificato G06 Multi-source Input come NON PRIORITARIO
aggiornato ordine consigliato gap/nodi
allineamento con State v10 e Roadmap v04

v03 — 2026-04-30

aggiornato G07 Preview Alignment a INTEGRATO
aggiornato G08 Duration Normalization a INTEGRATO BASE
documentata unità canonica tempo = minuti
documentata normalizzazione durate certe ore/minuti
documentato raw_input preservato
documentato che giorni/settimane restano sotto-gap avanzato
aggiornato G01 Normalization Model dopo Duration Normalization
aggiornato G02 Processor / Engine Flow
aggiornato G09 Type Classification Base come prossimo nodo candidato
aggiunto G12 Events List Label / Updated At Display
aggiornato ordine consigliato gap/nodi
allineamento con State v12 e Roadmap v06

v05 — 2026-05-02

aggiornato G10 Match Engine Unification a INTEGRATO BASE
documentato completamento Match Engine Unification First Controlled Level
documentato project_state/entity_state come fonte minima matching
documentato singleMatch / isAmbiguous / moreSpecificMatches
documentato select_project/select_entity allineati al match state
documentato confirm guard su ambiguità non risolta
documentato match state live in create/edit flow
documentato priority match minimo
documentato hint match più specifici
documentato bug €500 preview risolto
aggiornato G03 come Project / Entity Create Suggestion
aggiunto G14 Linting / State Helper Cleanup
aggiunto G15 Edit Mode Cancel / Return to Events List
aggiunto G16 Events List Search / Filter Bar
aggiunto G17 Preview Model / Hint State Consolidation
aggiornato G07 Preview Alignment con nota post Match Engine
aggiornato G11 Data Structure / Entity Hierarchy
aggiornato G12 Events List Label / Updated At Display
aggiornato G13 Economic Direction Advanced
aggiornato G06 Multi-source Input
aggiornato ordine consigliato gap/nodi
confermato output/KPI non attivi
allineamento con State v14 e Roadmap v08

v06 — 2026-05-02

aggiornato Gap Register dopo UX / CLEANUP MICRO-BATCH POST MATCH ENGINE
aggiornato G12 Events List Label / Updated At Display a INTEGRATO
documentata correzione label creato/modificato
documentata normalizzazione robusta created_at / updated_at
documentato no-op edit guard
documentato che edit senza modifiche non aggiorna updated_at
aggiornato G15 Edit Mode Cancel / Return to Events List a INTEGRATO
documentato btn_cancel_edit
documentato reset edit_mode / editing_event / input / select / ui_state.parsed
documentato ritorno lista eventi senza update_event
documentato fix doppia visibilità input/lista
aggiornato G16 Events List Search / Filter Bar a INTEGRATO
documentato input_events_search
documentato filtro client-side su list_events
documentata ricerca su raw_input / type / status / project / entity
aggiornato G14 Linting / State Helper Cleanup come unico micro-nodo residuo
confermato linting edit_mode/editing_event come residuo non bloccante
aggiornato G02 Processor / Engine Flow
aggiornato G17 Preview Model / Hint State Consolidation con nota post UX cleanup
aggiornato ordine consigliato gap/nodi
confermato output/KPI non attivi
allineamento con State v15 e Roadmap v09

v07 — 2026-05-03

aggiornato Gap Register dopo LINTING / STATE HELPER CLEANUP
aggiornato G14 Linting / State Helper Cleanup a INTEGRATO
documentata risoluzione linting edit_mode: 'value' is not defined
documentata risoluzione linting editing_event: 'value' is not defined
documentata rimozione additionalScope { value } da edit_mode / editing_event
documentato passaggio controllato tramite window.__logos_edit_mode_value
documentato passaggio controllato tramite window.__logos_editing_event_value
documentato reset chiavi window dopo lettura helper
documentato aggiornamento btn_edit
documentato aggiornamento btn_cancel_edit
documentato aggiornamento button_input_confirm nel ramo no-op edit guard
documentato aggiornamento button_input_confirm nel reset finale dopo salvataggio reale
documentato azzeramento editing_event dopo update reale completato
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
aggiornato G02 Processor / Engine Flow rimuovendo Linting Cleanup dai nodi residui
aggiornato G11 Data Structure / Entity Hierarchy dopo chiusura micro-nodi helper
aggiornato G13 Economic Direction Advanced con Linting Cleanup completato
aggiornato ordine consigliato gap/nodi
confermato output/KPI non attivi
allineamento con State v16 e Roadmap v10

v08 — 2026-05-07

aggiornato Gap Register dopo PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
aggiornato G03 Project / Entity Create Suggestion a INTEGRATO BASE
documentato create_suggestion_state
documentate variabili project/entity inline open e dismissed
documentate query insert_project / insert_entity
documentato container suggestion inline
documentati micro-editor project/entity
documentato bottone Ignora globale
documentati bottoni Annulla contestuali
documentata creazione project inline validata su DB reale
documentata creazione entity inline validata su DB reale
documentato select_project valorizzato dopo creazione project
documentato select_entity valorizzato dopo creazione entity
documentato evento non salvato automaticamente dopo creazione project/entity
documentato evento salvato manualmente con project_id/entity_id corretti
documentato blocco solo su ambiguità project/entity attiva
documentato salvataggio consentito senza project/entity
documentato entity autofill controlled minimal
documentato flow combinato project + entity
aggiunto G18 UX Cleanup — Suggestion Container / Mobile
aggiunto G19 Command Intent — Create Project / Entity
aggiunto G20 Core Event System / Modular Instances
aggiornato G02 Processor / Engine Flow
aggiornato G06 Multi-source Input
aggiornato G10 Match Engine Unification
aggiornato G11 Data Structure / Entity Hierarchy
aggiornato G13 Economic Direction Advanced
aggiornato ordine consigliato gap/nodi
confermato output/KPI non attivi
confermata direzione LOGOS Core modulare
confermate istanze ASPRI / ADEXIMA / MaurizioLab come derivate future del core
allineamento con State v17 e Roadmap v11

v09 — 2026-05-09

aggiornato Gap Register dopo UX MOBILE COHERENCE PASS
aggiornato G18 da UX Cleanup — Suggestion Container / Mobile a UX Mobile Coherence Pass
aggiornato G18 a INTEGRATO BASE
documentata Home mobile rifinita
documentata Events list mobile rifinita
documentato Feedback mobile stabilizzato
documentato feedback_summary in ui_state
documentato routing post-save contestuale
documentato insert → feedback → Home
documentato update → feedback → Lista eventi
documentato no-op edit → Lista eventi senza update_event
documentato cancel create/input → Home
documentato cancel edit → Lista eventi
documentata Navigation dock Home / Eventi / Dashboard
documentata Dashboard predisposta ma disabilitata
documentate Azioni rapide predisposte ma non operative
documentato font-size 16px input/select come fix iOS Safari
documentato zoom automatico Safari iOS risolto
documentata select mobile funzionante in digitazione/dropdown
aggiunto G21 Suggestion Create vs Edit Consistency
aggiunto G22 Project Create Suggestion — Match Present / User Override
aggiunto G23 Azioni Rapide Operative
aggiunto G24 Dashboard Base
aggiunto G25 Icon System / Mobile Polish Finale
aggiunto G26 Mobile Safari Font Baseline
aggiornato G02 Processor / Engine Flow
aggiornato G03 Project / Entity Create Suggestion
aggiornato G05 Input Modes
aggiornato G11 Data Structure / Entity Hierarchy
aggiornato G15 Edit Mode Cancel / Return to Events List
aggiornato G16 Events List Search / Filter Bar
aggiornato G19 Command Intent — Create Project / Entity
aggiornato G20 Core Event System / Modular Instances
aggiornato ordine consigliato gap/nodi
confermato output/KPI non attivi
confermata direzione LOGOS Core modulare
allineamento con State v18 e Roadmap v12

v10 — 2026-05-13

aggiornato Gap Register dopo COMMAND INTENT — CREATE PROJECT / ENTITY
aggiornato G19 Command Intent — Create Project / Entity a INTEGRATO BASE
documentato command_intent_state
documentato riconoscimento comando generico “crea”
documentato create project incompleto
documentato create project completo
documentato create entity incompleto
documentato create entity completo
documentati sinonimi base crea / aggiungi / inserisci / nuovo / nuova
documentato blocco duplicati project/entity già esistenti
documentato “crea progetto villa” come elemento già presente
documentata guida non operativa “modifica evento”
documentato container_command_intent
documentati btn_command_create_project / btn_command_create_entity / btn_command_go_events
documentato riuso insert_project / insert_entity
documentato feedback_mode in ui_state
documentato feedback project_created
documentato feedback entity_created
documentato feedback evento ordinario preservato
documentato che comandi puri non salvano eventi
documentato che project/entity da command richiedono conferma utente
documentato che Command Intent non modifica DB/parser/matching/create_suggestion_state
aggiornato G02 Processor / Engine Flow
aggiornato G03 Project / Entity Create Suggestion
aggiornato G05 Input Modes
aggiornato G06 Multi-source Input
aggiornato G07 Preview Alignment
aggiornato G10 Match Engine Unification
aggiornato G11 Data Structure / Entity Hierarchy
aggiornato G13 Economic Direction Advanced
aggiornato G17 Preview Model / Hint State Consolidation
aggiornato G18 UX Mobile Coherence Pass
aggiornato G20 Core Event System / Modular Instances
aggiornato G23 Azioni Rapide Operative
aggiornato G24 Dashboard Base
aggiunto G27 Input Rendering Stability / Container Structure
aggiunto G28 Input Analysis Model / Single Interpretation Layer
aggiornato ordine consigliato gap/nodi post Command Intent
confermato output/KPI non attivi
confermata direzione LOGOS Core modulare
allineamento con State v19 e Roadmap v13

v11 — 2026-05-18

aggiornato Gap Register dopo UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
integrato esito CHECKPOINT — INPUT RENDERING STABILITY / PRIORITY REVIEW
integrato esito CHECKPOINT — UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
aggiornato G02 Processor / Engine Flow con UI Readiness / Visibility Aggregator
aggiornato G05 Input Modes con distinzione visiva empty/event/command
aggiornato G07 Preview Alignment con nota post UI Readiness
aggiornato G10 Match Engine Unification con nota su ui_visibility_state non sostitutivo
aggiornato G11 Data Structure / Entity Hierarchy con nota su UI Readiness non strutturale
aggiornato G14 Linting / State Helper Cleanup con nota sui nuovi linting residui non trattati
aggiornato G17 Preview Model / Hint State Consolidation a candidato principale post UI Readiness
aggiornato G18 UX Mobile Coherence Pass con residui post UI Readiness
aggiornato G19 Command Intent — Create Project / Entity con residuo “modifica” generico
aggiornato G20 Core Event System / Modular Instances con UI Readiness
aggiornato G23 Azioni Rapide Operative con coordinamento futuro ui_visibility_state
aggiornato G24 Dashboard Base con UI Readiness completata
aggiornato G27 Input Rendering Stability / Container Structure a INTEGRATO BASE
documentato ui_visibility_state
documentato ui_visibility_mode
documentato trigger_parse_debounced aggiornato per ui_visibility_mode
documentato window.__logos_visibility_run_id
documentata centralizzazione Hidden principali
documentato container_input stabilizzato
documentato container vuoto durante digitazione risolto
documentato flash input flow ridotto
documentato bottom bar flash risolto
documentato text_input_analysis_loading
documentato text_edit_mode_notice
documentato edit mode prevalente su command intent
aggiornato G28 Input Analysis Model / Single Interpretation Layer con ui_visibility_state / ui_visibility_mode
aggiunto G29 Feedback Micro-flash Cleanup
aggiunto G30 Command Intent — Edit Guide Generic Alias
aggiunto G31 Linting / Minor Cleanup
aggiunto G32 Cleanup Obsolete UI Guards / Query Reduction
aggiornato ordine consigliato gap/nodi post UI Readiness
confermato output/KPI non attivi
confermata direzione LOGOS Core modulare

v12 — 2026-05-20

aggiornato Gap Register dopo PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
aggiornato Gap Register dopo INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC
aggiornato Gap Register dopo INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS

aggiornato G02 Processor / Engine Flow con:
- preview_analysis_state
- input_analysis_result
- controlled partial UI consumption
- ui_visibility_state ancora operativo

aggiornato G03 Project / Entity Create Suggestion con distinzione:
- missing association notice
- suggestion operativa

aggiornato G05 Input Modes con nota post input_analysis_result
aggiornato G07 Preview Alignment con preview_analysis_state e status residuale
aggiornato G10 Match Engine Unification con input_analysis_result come compositore non sostitutivo
aggiornato G14 Linting / State Helper Cleanup con 19 linting Retool attuali
aggiornato G17 Preview Model / Hint State Consolidation con nota post preview_analysis_state
aggiornato G19 Command Intent con command suppression in edit mode
aggiornato G20 Core Event System / Modular Instances con principio architettura modulare coordinata
aggiornato G21 Suggestion Create vs Edit Consistency con distinzione notice/suggestion
aggiornato G27 Input Rendering Stability / Container Structure con evoluzione input_analysis_result
aggiornato G28 da Input Analysis Model futuro a Input Analysis Result integrato parziale
aggiornato G31 da Linting / Minor Cleanup a Linting / Retool Query Safety Pass
aggiornato G32 Cleanup Obsolete UI Guards / Query Reduction dopo partial migration

aggiunti nuovi gap:
- G33 Button Confirm Readiness Alignment
- G34 UI Visibility State Decommission / Wrapper Reduction
- G35 Status Semantics Alignment

aggiornato ordine consigliato gap/nodi post Input Analysis Result
confermato prossimo nodo candidato:
- Input Analysis Result — Visibility Migration Completion

confermato nodo tecnico candidato:
- Linting / Retool Query Safety Pass

confermato blocco verso Output / Dashboard / KPI
confermata direzione LOGOS Core modulare e non monolitica

v13 — 2026-05-23

aggiornato Gap Register dopo INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
aggiornato Gap Register dopo LINTING / RETOOL QUERY SAFETY PASS

aggiornato G02 Processor / Engine Flow con:
- Visibility Migration Completion
- Linting / Retool Query Safety Pass
- input_analysis_result come fonte UI controllata per Hidden principali
- ui_visibility_state residuo tecnico deprecabile

aggiornato G03 Project / Entity Create Suggestion con visibility suggestion governata da input_analysis_result senza modificare create_suggestion_state
aggiornato G05 Input Modes dopo Visibility Migration Completion
aggiornato G07 Preview Alignment con residuo label “Importo” su durata
aggiornato G10 Match Engine Unification con policy match più specifici non bloccante
aggiornato G14 Linting / State Helper Cleanup con linting Retool azzerati
aggiornato G17 Preview Model / Hint State Consolidation dopo chiusura Visibility Migration
aggiornato G20 Core Event System / Modular Instances con nodo documentale futuro
aggiornato G27 Input Rendering Stability / Container Structure dopo Full Visibility Migration Hidden principali
aggiornato G28 Input Analysis Result / Single Interpretation Layer a INTEGRATO PARZIALE — VISIBILITY MIGRATION COMPLETION
aggiornato G29 Feedback Micro-flash Cleanup con flash residui digitazione/cambio schermata
aggiornato G31 Linting / Retool Query Safety Pass a INTEGRATO
aggiornato G32 Cleanup Obsolete UI Guards / Query Reduction dopo completion visibility/linting
aggiornato G33 Button Confirm Readiness Alignment a INTEGRATO PARZIALE — HIDDEN MIGRATO / DISABLED NON MIGRATO
aggiornato G34 UI Visibility State Decommission come residuo tecnico post migration

aggiunti nuovi gap:
- G36 Preview / Event Data Label Semantic Alignment
- G37 Documentation Architecture Audit / Redundancy Reduction

aggiornato ordine consigliato gap/nodi post Visibility Migration + Linting Safety Pass

prossimo nodo candidato prioritario:
- Documentation Architecture Audit / Redundancy Reduction

confermato:
- output/KPI non attivi
- Dashboard non attiva
- istanze verticali non attive
- LOGOS resta Core Event System modulare
- input_analysis_result non deve diventare motore monolitico

v14 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicato Pacchetto B — Core Governance su 00_PROJECT_Gap_Register
- Gap Register aggiornato da v13 a v14
- ridotta duplicazione tecnica lunga nel Gap Register
- riportato il documento alla funzione di registro gap / debiti / futuri
- sostituito GAP REGISTER esteso con GAP REGISTER — SINTESI CONTROLLATA
- mantenuti tutti gli ID gap principali
- mantenuti gap attivi, prioritari, strutturali, UX, strategici e integrati
- spostati i dettagli tecnici completi verso documenti canonici
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System
  - 02_LOGOS_Match_Engine
  - 03_LOGOS_Event_Lifecycle
  - 04_LOGOS_Retool_Architecture
  - 05_LOGOS_Database_Schema
  - 06_LOGOS_View_Preview_System
  - LOGOS_RETOOL_RUNTIME_REAL
  - LOGOS_SUPABASE_RUNTIME_REAL
- aggiornato G37 Documentation Architecture Audit / Redundancy Reduction a IN CORSO
- documentato Pacchetto A come allineato, non ridotto
- documentato Pacchetto B come in corso / quasi completato
- aggiornato ordine consigliato gap/nodi post Pacchetto B
- confermato blocco verso output / dashboard / KPI
- confermato divieto di anticipare istanze verticali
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

v15 — 2026-05-25

- aggiornamento finale post DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- Gap Register aggiornato da v14 a v15
- G37 Documentation Architecture Audit / Redundancy Reduction aggiornato da IN CORSO a COMPLETATO / INTEGRATO COME REGOLA DOCUMENTALE
- rimosso G37 da GAP ATTIVO DEL NODO CORRENTE
- registrato che non ci sono gap documentali attivi
- registrato G36 Preview / Event Data Label Semantic Alignment come prossimo gap operativo consigliato
- spostato G37 in GAP INTEGRATI / ARCHIVIO COMPATTO
- registrato esito G37:
  - fonti canoniche definite
  - documenti core alleggeriti
  - documenti tecnici canonici preservati
  - runtime manifest normalizzati
  - Kernel Manifest aggiornato
  - Session Boot Matrix consolidata
  - regola aggiornamenti futuri consolidata
  - stress test documentale finale completato
  - checkpoint finale prodotto
- aggiornata sezione ORDINE CONSIGLIATO GAP / NODI post audit documentale
- chiarito che G37 non deve essere riaperto come nodo documentale generico
- chiarito che le regole documentali permanenti sono nel Kernel Manifest
- confermato che i checkpoint sono riferimenti storico-operativi e non unica fonte delle regole permanenti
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

v16 — 2026-05-26

- aggiornamento post PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT
- Gap Register aggiornato da v15 a v16
- G36 Preview / Event Data Label Semantic Alignment aggiornato da IDENTIFICATO a INTEGRATO
- G36 spostato da GAP RESIDUI PRIORITARI a GAP INTEGRATI / ARCHIVIO COMPATTO
- registrata risoluzione del residuo label “Importo” su durata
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
- aggiornato prossimo gap operativo consigliato a G29 Feedback / Input Flow Micro-flash Cleanup
- confermato che G36 non va riaperto come nodo base
- confermato che eventuali evoluzioni più ampie della Sintesi restano in G17 Preview Model / Hint State Consolidation
- nessuna anticipazione Button Confirm Readiness Alignment
- nessuna anticipazione cleanup ui_visibility_state
- nessuna anticipazione output / KPI / dashboard

v17 — 2026-06-01

- aggiornamento post INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION
- Gap Register aggiornato da v16 a v17
- G29 Feedback / Input Flow Micro-flash Cleanup aggiornato da IDENTIFICATO — RESIDUO MINORE a IN OSSERVAZIONE — RESIDUO UX MINORE ACCETTABILE
- registrata analisi runtime Retool reale su flash/riga container_input
- confermato comportamento riproducibile ma non bloccante
- confermata console Retool senza errori
- testati Hidden di container_input
- testati Hidden dei figli principali:
  - text_input_analysis_loading
  - text_edit_mode_notice
  - btn_cancel_input_home
  - container_command_intent
- testati layout/stile di container_input
- verificati container_home e wrapper come possibili cause layout
- testata Strada B con micro-latch input_shell_visible
- micro-latch non risolutivo e non mantenuto
- rollback effettuato alla base stabile
- nessuna modifica runtime definitiva mantenuta
- confermato che G29 non impatta parser
- confermato che G29 non impatta matching
- confermato che G29 non impatta input_analysis_result in modo definitivo
- confermato che G29 non impatta command_intent_state in modo definitivo
- confermato che G29 non impatta preview_analysis_state
- confermato che G29 non impatta button_input_confirm.Disabled
- confermato che G29 non impatta payload
- confermato che G29 non impatta save flow
- confermato che G29 non impatta insert_event / update_event
- confermato che G29 non impatta DB
- confermato che G29 non impatta Supabase
- chiarito che G29 non va riaperto come micro-fix ordinario
- chiarito che G29 va riaperto solo in caso di peggioramento UX evidente o nodo dedicato/refactor visibility/rendering
- aggiornato prossimo gap operativo consigliato a G33 Button Confirm Readiness Alignment
- aggiornato ordine consigliato gap/nodi post G29
- nessuna anticipazione Preview Model / Hint State Consolidation
- nessuna anticipazione cleanup ui_visibility_state
- nessuna anticipazione output / KPI / dashboard

v18 — 2026-06-01

- aggiornamento post BUTTON CONFIRM READINESS ALIGNMENT
- Gap Register aggiornato da v17 a v18
- G33 Button Confirm Readiness Alignment aggiornato a INTEGRATO
- registrato completamento G33 su runtime Retool reale
- registrato aggiornamento button_input_confirm.Disabled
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
- deciso di assorbire il tema in G22 Project Create Suggestion — Match Present / User Override / Auto-select Confidence
- G22 aggiornato come candidato prossimo nodo
- G10A mantenuto come macro-gap futuro, senza duplicare G22
- nessun nuovo gap autonomo creato per evitare ridondanza e loop documentali
- aggiornato ordine consigliato gap/nodi post G33
- nessuna anticipazione Match Engine Advanced
- nessuna modifica select options / candidate filtering
- nessuna modifica save readiness centralizzata
- nessuna anticipazione dashboard / KPI / output

v19 — 2026-06-04

- aggiornamento post PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE
- Gap Register aggiornato da v18 a v19
- G22 Project Create Suggestion — Match Present / User Override aggiornato da IDENTIFICATO a INTEGRATO BASE
- caso guida 20 euro villa sierri risolto
- match presente + suggestion extension classificato
- create_suggestion_state aggiornato con requiresUserOverride
- requiresUserOverride registrato come flag UI derivato da create_suggestion_state
- preview_analysis_state aggiornato per warning mirato G22
- card Da verificare aggiornata con:
  - Associazione progetto da controllare
  - Associazione entità da controllare
- micro-copy consolidata:
  - [baseName] selezionato · testo letto: [candidateName]
  - [baseName] selezionata · testo letto: [candidateName]
- create_suggestion_hint rifinito come area azione
- rimossa duplicazione della selezione corrente dal container Suggerimenti associazione
- separazione semantica consolidata:
  - Da verificare = rischio decisionale
  - Suggerimenti associazione = azione disponibile
- confermato che G22 non blocca Conferma
- confermato che suggestion ignorata non blocca salvataggio
- confermato button_input_confirm.Disabled invariato
- confermato button_input_confirm.Hidden invariato
- confermato payload invariato
- confermati insert_event / update_event invariati
- confermato save flow invariato
- confermato parser invariato
- confermato matching primario invariato
- confermato input_analysis_result invariato
- confermato DB invariato
- confermato Supabase invariato
- confermato che G10A non è necessario per il caso G22
- G22 spostato in GAP INTEGRATI / ARCHIVIO COMPATTO
- G35 Status Semantics Alignment aggiornato come residuo UX/semantico post G22
- aggiunto G38 Preview / Missing Association Notice Cleanup
- aggiornato G10A per chiarire che non va usato per riaprire G22
- aggiornato G25 con nota sui residui grafici/mobile polish emersi durante G22
- aggiornato ordine consigliato gap/nodi post G22
- prossimo nodo operativo da decidere in Roadmap
- nessuna anticipazione Match Engine Advanced
- nessuna anticipazione Input Analysis Model completo
- nessuna anticipazione dashboard / KPI / output

v20 — 2026-06-15

- aggiornamento post INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
- Gap Register aggiornato da v19 a v20
- G21 Suggestion Create vs Edit Consistency aggiornato a INTEGRATO PARZIALE — COMMAND / EDIT BOUNDARY STABILIZZATO
- G30 Command Intent — Edit Guide Generic Alias aggiornato a INTEGRATO BASE
- registrato completamento nodo Input Context Consistency
- documentata analisi AS-IS:
  - modifica / correggi / cambia salvabili come eventi in create flow
  - modifica / correggi / cambia salvabili come update_event in edit flow
  - crea progetto test / crea entità test durante edit mode potevano diventare update_event
- documentato approccio scartato su input_analysis_result
- documentato rollback input_analysis_result alla base stabile
- command_intent_state aggiornato con edit_generic_help
- modifica / correggi / cambia riconosciuti come guide generiche non operative
- txt_command_intent_description aggiornato per edit_generic_help
- text_edit_mode_notice aggiornato con micro-copy contestuale
- button_input_confirm aggiornato con EDIT MODE COMMAND GUARD locale
- guard locale blocca command freschi durante edit mode prima di update_event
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
- aggiunto G39 Edit Mode Command-like Visual Residue
- G39 classificato come IN OSSERVAZIONE — RESIDUO UX ACCETTABILE
- G39 registra che in edit mode Sintesi / Suggerimenti associazione / Dati evento possono restare visibili con command riconosciuto
- residuo accettato perché update_event e creazioni improprie sono bloccati funzionalmente
- G30 spostato in GAP INTEGRATI / ARCHIVIO COMPATTO
- G21 spostato in GAP INTEGRATI / ARCHIVIO COMPATTO come integrato parziale
- aggiornato G10A per chiarire che non serve per residui command/edit visuali
- aggiornato G19 con nota post Input Context Consistency
- aggiornato ordine consigliato gap/nodi post Input Context Consistency
- prossimo nodo operativo da decidere in Roadmap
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

v21 — 2026-06-23

- aggiornamento post DATA STRUCTURE / ENTITY HIERARCHY — CONTROLLED AS-IS + DECISION MODEL
- Gap Register aggiornato da v20 a v21
- recepito CHECKPOINT — DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL come checkpoint temporaneo / assorbibile
- G11 Data Structure / Entity Hierarchy aggiornato a POLICY CONSOLIDATA — CORE DATA STRUCTURE VERTICAL-READY / GUIDED MODE DA VALUTARE
- registrata analisi export reali Supabase projects/entities/events/system_logs
- confermato schema DB invariato
- confermata assenza di migrazione Supabase
- confermata assenza di modifiche runtime Retool
- confermati parser, matching, preview, payload, insert_event e update_event invariati
- registrata policy Project = contenitore operativo dell’evento
- registrata policy Entity = soggetto coinvolto nell’evento
- registrata policy type = natura dell’oggetto, non ruolo occasionale
- registrata separazione chiavi DB type in inglese / label UI italiane
- registrati parent_project_id e parent_entity_id come capacità dormienti per gerarchie stabili future
- chiarito che parent non va usato per alias, duplicati o somiglianze testuali
- registrato metadata come campo strategico per profili guidati futuri
- chiarito che metadata non va valorizzato dall’input evento rapido
- chiarito che metadata non deve diventare contenitore caotico di relazioni core, alias o merge
- registrata gestione duplicati futura come alert/prevenzione, non merge automatico
- registrato alias come futuro modello dedicato, non parent
- registrato Data Hygiene storico come fase futura post consolidamento core / pre analisi dati
- aggiornato G20 Core Event System / Modular Instances con principio vertical-ready, non vertical-hardcoded
- aggiornato ordine consigliato gap/nodi post Data Structure
- prossimo nodo candidato: PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE
- chiarito che guided mode completa non deve essere aperta in un unico nodo
- prima tranche eventuale: PROJECT / ENTITY GUIDED MODE — NAME + TYPE + DUPLICATE ALERT BASE
- confermato che parent operativo completo, metadata avanzato, merge, alias engine, data hygiene storico, G10A, dashboard/KPI e istanze verticali restano fuori dalla prima tranche
- nessuna riapertura G22
- nessuna anticipazione G10A
- nessuna anticipazione dashboard / KPI / output

v22 — 2026-09-30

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

v23 — 2026-10-15: allineamento del solo richiamo alle fonti/copie/checkpoint; sequenza prodotto, gap e priorita' invariati.
v24 — 2026-11-02

- riconciliato G11 con Editor Base N16 realizzato e collaudato A1/A2/A3, macro-gap ancora parziale
- preservato il rischio concorrente R-A2-01 accettato e NON coperto, limiti di Stato/UX e miglioramenti differiti
- riclassificati REENTRY e candidatura Editor Base come fotografia storica; nessun nodo o gap aggiuntivo aperto


v25 — 2026-11-02 — Revisione documentale N16/A4 — lotto completo per review.

- Revisione della preimage locale confermata dall'utente, inclusi i delta non
  approvati del primo lotto; nessuna loro approvazione implicita.
- Riconciliate le affermazioni operative pertinenti a N16 e qualificato lo
  storico; preservati i contenuti estranei al mandato e le revisioni anteriori.
- Preservati A1 PASS, A2 PASS circoscritto, A3 8/8, A4 aperto, Core 35% e M04 PARZIALE.
- Preparazione per review: nessuna copia/Apply, nuova verifica live,
  pubblicazione o completamento definitivo A4 attestati.

v26 — 2026-11-09 — Preparazione documentale N18/DOC-01, non ancora copiata o pubblicata. Revisione R04: riconciliazione integrale delle sezioni preesistenti e dei rinvii, con matrice dedicata; copertura tecnica N18 e Source Coverage R03 preservate.

- G03 esteso ai quattro percorsi e al contratto create_anagrafica; G11 resta INTEGRATO PARZIALE.
- R1/R2, default ACTIVE verificato e residui N17 distinti, limite di concorrenza preservato. Nessun nuovo Gap ID.
- Core 35%, M04 PARZIALE; nessuna operazione Retool/Supabase.

v27 — 2026-11-12 — N19/DOC-01, candidato documentale PREPARE.

- Recepiti i checkpoint Work Project T1–T3 ed Entity E1–E3 PASS, con provenienza e limiti dichiarati.
- R1 risolto nel perimetro delle prove; G35 e R2 distinti, storia G22/N18 preservata.
- Nessuna propria applicazione, verifica operativa o pubblicazione attestata; Core 35%, M04 PARZIALE.

v28 — 2026-11-12 — N20/DOC-01, candidato PREPARE. Riallineati G11, raccordo e backlog a N20. Preservate fotografie storiche, G03, G35, R2 e priorità.

v29 — 2026-11-15 — N21, candidato PREPARE documentale. Contratto e prove nel raccordo N21 in apertura. Copia, verifica documentale assistita e pubblicazione Git pendenti.

v30 — 2026-11-16 — N21/DOC PREPARE R03: assorbiti contratto e residui N21 nel macro-gap G11, distinta la Readiness.


v31 — 2026-11-20 — Q2/STEP 4 PREPARE documentale finale: contratti correnti inline, sorgenti/configurazioni di competenza e rinvii riconciliati; storia preservata. Nessuna propria copia/Apply o pubblicazione attestata.


v32 — 2026-11-21 — M04-Q4, candidata PREPARE per review: PASS tecnico-funzionale CF-02/VF-02 e misura 35% → 42% subordinata al consolidamento; residui e snapshot storici preservati. Nessuna propria copia, verifica documentale assistita, commit/push o pubblicazione attestata.

v33 — 2026-11-27 — Aggiornati perimetro e residui G11 con il PASS funzionale M05/T1. Separati riserva probatoria e revisione grafica. La revisione R02 rettifica anche i raccordi interni interessati.

v34 — 2026-11-29 — G24 raccordato al gate strategico BI prima delle installazioni. Dashboard Base dimostrativa distinta dalle dashboard avanzate e verticali rinviabili. Stati e priorità degli altri gap preservati. Raccordati G20 e l’ordine storico a G24.

v35 — 2026-12-01 — Raccordato G11 allo stato parziale M05/T2 e registrato il rischio potenziale della dipendenza Data API. Stato del gap, Core 42% e storico preservati.

v36 — 2026-12-07 — Consolidamento M05/T2. Raccordo G11, Residuo G11, rischio Data API e AL-10. PASS limitato alle prove UAT acquisite.

v37 — 2026-12-07 — Registrata la chiusura T2 nel residuo G11, che resta INTEGRATO PARZIALE. Recepita la policy anagrafica Q1 e precisati i riscontri e le verifiche pendenti N22 in G25.

v38 — 2026-12-15 — Recepita D-M05-03 nel G11 parziale. Separati i limiti UAT dalla genealogia residua.

v39 — 2026-12-20 — Aggiornati G11 e backlog dopo T4. Distinti lo scenario VF-06 coperto, i limiti di validazione e l’accettazione M05 ancora aperta.

v40 — 2026-12-21 — Separata la copertura P1-02 dai residui G11 dopo il PASS M05. Precisati i limiti di D05.

v41 — 2026-12-26 — Qualificati G13 minimo e P1-01 sui valori M06. Separati i residui avanzati.

v42 — 2026-12-29 — Registrati il residuo P1-04, i limiti di R10 e i tre criteri UX di R08 per la revisione finale.

v43 — 2027-01-01 — Qualificata P1-04 nei flussi M10. Distinti i limiti di concorrenza, recupero e compatibilità.
