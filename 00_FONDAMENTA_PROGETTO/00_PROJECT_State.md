# 00_PROJECT_State
Versione: v58

DATA: 2027-01-01

## Esito M10/T2

**PASS tecnico-funzionale per M10 · fase B, tranche 07/14.** Il 1° gennaio 2027 il coordinatore ha valutato il nodo `CP-LOGOS-M10-IDEMPOTENZA-ATOMICITA-20261230-T2` sulla base `f2216e5233c91a6e32924dbe3c6b72cc6d2d4e9b` di moody58/LOGOS, main. T1 copre le rettifiche P1-03. T2 qualifica P1-04 per le operazioni del ledger descritte sotto. Maurizio ha comunicato PASS per entrambe le prove personali, doppia conferma da PC e recupero su iPhone. La verifica indipendente su Supabase ha trovato una copia dell’evento R10, una decisione WRITTEN e due ricevute distinte, salvataggio e approvazione.

**Core 60/100 → 69/100.** Il peso di M10 vale 9 punti assegnati una sola volta nella [matrice v1.0](00_PROJECT_Roadmap.md#tranche-m10). Dieci milestone su quindici sono PASS. Restano M07, M12, M13, M14 e M15 per 31 punti. L’aggiornamento della misura è subordinato alla verifica e pubblicazione documentale. Nessun Publish Retool.

| Requisito | Riscontro | Confine |
| --- | --- | --- |
| Ripetizione della stessa decisione | R04–R08, R10 e prove personali. Un UUID riutilizzato con la stessa impronta riconduce all’esito già registrato. | Un altro UUID può rappresentare una scelta distinta, compreso un rimborso intenzionale dello stesso importo. |
| Concorrenza e atomicità | [Prove PostgreSQL](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10). Blocco esclusivo per richiesta, esito ed effetto nella stessa transazione, controlli specifici di T1. | R12 dimostra la contesa del lock. Non sono stati osservati due comandi scriventi simultanei da operatori distinti. |
| Recupero | [Draft Classic](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#draft-m10). R09–R12, codice su altro dispositivo e riconoscimento della decisione già presa. | La perdita di risposta dopo commit è simulata in laboratorio. Per i [residui](00_PROJECT_Gap_Register.md#residui-m10) vale il perimetro qualificato. |

## Esito M10/T1

**PASS tecnico-funzionale nel perimetro qualificato.** Il 29 dicembre 2026 il coordinatore ha valutato la tranche 06/14 della fase B, Regia R03, nodo `CP-LOGOS-M10-RETTIFICHE-DEFINITIVE-20261227-T1`. Maurizio ha confermato le due consultazioni guidate su Safari iPhone e autorizzato R10. Alla data di T1 restava da confermare l’accettazione personale complessiva.

**Core 60/100 → 60/100, 9 milestone su 15.** Sulla baseline v1.0 la copertura di CF-05 e VF-08 è parziale. T1 vale zero punti aggiuntivi. Alla chiusura di T1 mancavano le garanzie di idempotenza e atomicità. Restano anche M07, M12, M13, M14 e M15.

| Ambito | Evidenza acquisita | Limite |
| --- | --- | --- |
| [Decisioni e rettifiche](../01_RUNTIME_LOGOS/03_LOGOS_Event_Lifecycle.md#rettifiche-m10) | R04-A–D, 196 casi sintetici con rollback. R06 conserva originale, rettifica con ruolo, rimborso collegato, annullamenti e scarto definitivo. | Le tre fixture R06 restano nel database. Escludere il tag `M10R06E5AD` dalle letture operative dei dati grezzi. |
| [Classic](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#draft-m10) | R05–R06.1 nella Draft. R07 Chrome e R08 Safari 2/2 prima di R10. R10 supera il rischio di perdita del riferimento R09 nei casi provati in Chrome. | La Draft non è stata pubblicata. Una scheda già aperta può essere arretrata. Riaprire Eventi e verificare ogni esito incerto prima di un nuovo invio. |
| [Verifica degli effetti](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10) | Nove UUID riconciliati. Due WRITTEN annullati nel modello efficace e un ERROR. | Il ruolo tecnico condiviso non identifica la persona. Restano la [revisione UX](00_PROJECT_Gap_Register.md#ux-eventi-r08) e le garanzie generali del ledger. |

Fonte del delta sulla base `f28cfc422c5c6fa04afc793bf6113aa4efd2e7f8` pubblicata per M06, checkpoint tecnico T1 del 29 dicembre e ricevute allegate. Nessuna nuova verifica live nel consolidamento. [Prosecuzione con M10/T2](00_PROJECT_Roadmap.md#tranche-m10).

## Accettazione M06

**PASS tecnico-funzionale accettato da Maurizio il 26 dicembre 2026.** Il nodo `CP-LOGOS-M06-CONTRATTO-ECONOMICO-TEMPORALE-20261221-01` copre economia e tempo di CF-04 nella tranche 05/14 della fase B (Regia R03, mandato R02). La decisione segue la proposta R08 e prevale sulle riserve intermedie.

| Verifica | Risultato accettato | Confine |
| --- | --- | --- |
| VF-01 limitata | In Draft, registrazione e approvazione R07 di un Incasso di 12,3456 euro del 04/04/2026. Testo conservato e riscontro indipendente in Supabase. | R08 ha verificato sorgenti e anteprime senza invio. Conservazione mista e riapertura 2026 → 2027 simulate. Nessuna certificazione Safari M06. |
| VF-07 limitata | Le SELECT sintetiche separano entrate, uscite e minuti per progetto, senza moltiplicare gli eventi per ruolo. | Nessun report operativo qualificato. Escludere le fixture, compresa la riga WRITTEN `9ca4c09f-0056-495e-920a-ee17e2b4f020` rimasta nello storico. |

Al pin `b4382473cb405cf2af91774c0d36c4c3038fb81b` State v55 e Roadmap v45 riportano 52/100 (8/15). M06 aggiunge una sola volta 8 punti. I lotti R02–R08 sono prove della stessa milestone. L’accettazione porta a **60/100 (9/15)**. Restano M07, M10, M12, M13, M14 e M15. Il consolidamento M06 risulta pubblicato alla base di T1. Nessun Publish Retool attestato.

**Rettifica dello storico v12.** Le equivalenze riportate il 30 aprile sono conservate come trascrizione. I valori corretti sono 84 minuti per 1,4 ore e 150 minuti per 2h30 o 2 ore 30 a fine testo. La presenza di parole dopo i minuti può richiedere una precisazione. [Esempi R08](../01_RUNTIME_LOGOS/01_LOGOS_Input_System.md#misura-e-data)

[Contratto](00_PROJECT_System.md#economia-e-tempo) · [Percorsi nella Draft](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06) · [Prove SQL](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m06)

## Accettazione M05

**PASS tecnico-funzionale il 20 dicembre 2026** per M05 e CF-03. La Regia R03 ha affidato la tranche 04/14 della fase A al nodo `CP-LOGOS-M05-ACCETTAZIONE-CF03-20261220-01`. Il checkpoint trasferito dalla discussione operativa riporta PASS per tutte le decisioni D-M05-01…06 e per la review indipendente conclusiva.

| Verifica | Esito | Evidenza determinante |
| --- | --- | --- |
| VF-03 | PASS | T1 (01). Identità UUID, FK e guardie contro i cicli preservano le gerarchie monogenitore e il recupero dei figli. |
| VF-04 | PASS | T2 (02/05/06) distingue Operation, Event, Project e rettifica. T3 (03) distingue i ruoli per ambito. Nel [collaudo integrativo D05](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#riscontri-d-m05-05) la prenotazione precede l’incasso. Dopo il cambio A → B sull’Operation, il versamento NEW di 300 euro resta attribuito ad A. |
| VF-06 | PASS | T4 (04). Cinque prove LIVE e una simulazione SQL in sola lettura qualificano la rappresentazione e il conteggio per coppia. Nessuna validazione settoriale in scrittura dimostrata. |

Il PASS riguarda il Core universale. Restano esclusi contabilizzazione definitiva, workflow verticali e nuova verifica grafica. Escludere tutte le fixture sintetiche e i ruoli di prova dalle istanze. La Draft resta separata dal Publish.

## M05/T4 — relazioni stabili multiple

**PASS tecnico-funzionale per D-M05-04 il 20 dicembre 2026.** Nella tranche 03/14 della fase A, il percorso A ha riusato le partecipazioni T3. Due Project distinti per la stessa coppia restano due anche dopo l’aggiunta di eventi a uno solo. Dopo la rettifica, ogni coppia conta un Project e le attribuzioni precedenti restano ricostruibili. VF-06 è coperta per questo scenario rappresentativo. L’accettazione complessiva è riportata sopra.

Le prove LIVE trasferite riguardano le routine via PostgreSQL Retool e la persistenza su Supabase. T4-06 è una simulazione SQL in sola lettura. Nessuna nuova prova grafica T4. Restano valide le sole evidenze T3 nei rispettivi limiti. Nessun Publish. Escludere fixture e ruoli sintetici dalle derivazioni. Nessun cleanup eseguito o autorizzato. [Criteri di conteggio](../01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#conteggio-per-coppia-in-m05t4) · [Prove e fixture](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#riscontri-m05t4)

## M05/T3 — esito al 15 dicembre 2026

**D-M05-03 ha superato il collaudo integrato R01 nella Draft.** Le partecipazioni con ruolo sono facoltative per Event, Operation e Project. La registrazione ordinaria resta disponibile senza aprire la sezione. SQL R03 e provisioning amministrativo installati e verificati, gate AL-10 superato, Apply e Verify Retool Draft riusciti. Desktop e Safari iPhone accettati nel perimetro provato.

MULTIRUOLO ha mantenuto B/A alla prima verifica Safari, per causa indeterminata. Il 15 dicembre alle 21:48:16 CET la rilettura indipendente PID `2287799` ha confermato la sola A/A, primaria B e stato NEW invariati. [Prove distinte per canale](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#collaudo-integrato-r01) · [Residui nel template](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#fixture-sintetiche-t3)

**M05/T3 completata.** Consolidamento documentale verificato 11/11 e [pubblicato su main](https://github.com/moody58/LOGOS/commit/b99d4803db4cd42f68aa5cdfff4f5163acf4a439). La pubblicazione riguarda i documenti. L’applicazione rimane in Draft.

## Orientamento strategico — Road to Core v1.0

La Regia R02 ha approvato il completamento del Core universale prima delle installazioni operative ASPRI e ADEXIMA, in quest'ordine. Stack, Modello A e contratto C1/C2 seguono la baseline architetturale v1.0. La [matrice della Roadmap](00_PROJECT_Roadmap.md#matrice-v10-risultati-pesi-e-prove) attribuisce i 10 punti di M05 una sola volta, dopo il PASS complessivo.

La [Roadmap](00_PROJECT_Roadmap.md#road-to-core-v10) descrive l'ordine indicativo delle 14 microsessioni, con 68–118 ore ordinarie e budget prudenziale 85–150 ore. Sequenza e stime hanno assenso di massima. La Regia ha confermato **M05/T2** e approvato AL-01…AL-09 il 29 novembre 2026. La microsessione T2 è **PASS funzionale nel perimetro UAT accettato**. Il consolidamento documentale ha ottenuto PASS assistito 12/12 ed è pubblicato e verificato su `main`.

Prima delle istanze servono il Core qualificato e la scelta, integrazione e prova reale della piattaforma BI. Il gate BI si raccorda a M13/M14, vale zero punti aggiuntivi e lascia rinviabili le dashboard avanzate o verticali. [Gap G24](00_PROJECT_Gap_Register.md#g24--dashboard-base-e-qualificazione-bi)

<a id="stato-corrente--m04-pubblicato-m05t1-verificato-m05t2-verificato-nel-perimetro-uat"></a>

<a id="stato-corrente--m04-pubblicato-m05t1-verificato-m05t2-completato"></a>

<a id="stato-corrente--m04-pubblicato-m05t1-verificato-m05t2-completato-e-t3-pass-tecnico"></a>

<a id="stato-corrente--m04-completata-m05t1t3-completate-e-t4-pass-tecnico-funzionale"></a>

<a id="stato-corrente--m05-accettata"></a>

<a id="stato-corrente--m06-accettata"></a>

<a id="stato-corrente--m10-aperta"></a>

## Stato corrente — M10 qualificata

**Core 69/100 (69%) · baseline v1.0 · 10 PASS su 15 · 31 punti residui. PASS per M01–M06 e M08–M11.** M04 è PASS tecnico-funzionale qualificato per CF-02/VF-02 e il consolidamento Q4 è pubblicato. I suoi 7 punti hanno portato il Core dal 35% al 42%. [commit M04-Q4](https://github.com/moody58/LOGOS/commit/3a52a33782e8bedad09ae81530f7680ba1806b22)

**P1-02 soddisfatta nel perimetro minimo di M05.** P1-02 ha approvato le decisioni logiche D-M05-01…06. T1 ha ottenuto il PASS funzionale nel percorso minimo concordato per D-M05-01, gerarchie stabili Project→Project ed Entity→Entity. SQL R02 è installato. R04 + R04.1 sono verificati nella Draft Retool, ancora da pubblicare con decisione separata. In T2, D-M05-02, D-M05-05 e D-M05-06 hanno PASS funzionale nel perimetro UAT della Draft ibrida R01/R02 e consolidamento documentale pubblicato e verificato. T3 copre D-M05-03 e T4 soddisfa D-M05-04 nei limiti indicati sopra. G11 resta INTEGRATO PARZIALE. [Contratto minimo P1-02](https://chatgpt.com/library?file_id=libfile_a677c7f29fd8819189daa54ce6b28954&account_id=personal)

La Regia ha accettato il rinvio della resa grafica mobile. Restano circoscritti i limiti delle prove concorrenti e il mancato confronto integrale con le impronte storiche. Evidenze nel checkpoint e nelle madri tecniche. Il consolidamento documentale R02 della tranche M05/T1 è pubblicato su main. La Regia riferisce verifica documentale assistita PASS su 9/9 file. [Commit M05/T1 R02](https://github.com/moody58/LOGOS/commit/ab1ffdf2e341d59023d00e95dac21e6354bb64f3) [Checkpoint M05/T1](https://chatgpt.com/library?file_id=libfile_fa071b6c4364819186fe70fba1d73e28&account_id=personal)

Q4 ha recepito CF-02/VF-02 con i limiti R-A2-01 e GET→write non atomica. A2-C resta fuori dall'autorizzazione. L08 conserva il successivo PASS manuale riportato dall'utente. La decisione Q3 è trasferita dalla Regia. G35, R2 Dirty, N22, UX-A/B/C/D, lint e residui P1-01 esterni alla tranche M04 restano distinti.

Prova Q4 conservata in `LOGOS_M04_Q4_CHECKPOINT_ACCETTAZIONE_20261120.md`, nodo `CP-LOGOS-M04-CF02-VF02-ACCEPTANCE-20261120-Q4`, SHA-256 `67430c79c37af6fa13d8a904ec9b6d73132d88ec649238c0fa5674654d48f301`. Gli snapshot seguenti mantengono l'istante e il perimetro originali.

<a id="m05t2--stato-parziale-e-condizioni-di-ripresa"></a>


<a id="m05t2--pass-funzionale-e-consolidamento-pendente"></a>

## M05/T2 — PASS funzionale e consolidamento pubblicato

**VERIFICATO LIVE nel perimetro UAT accettato.** Il 4 dicembre 2026 la Draft R01 ha superato apertura con primo evento, apertura da NEW esistente, cambio e sgancio del legame e rifiuto della rimozione dell’ultima ancora. Il 5 dicembre la Draft R02 ha superato il ramo combinato in Safari. Il ruolo PostgreSQL dedicato ha eseguito una mutazione con riscontro REST e lettura Supabase indipendente. SQL R03 e provisioning R01 sono installati sul target qualificato. [Prove Retool](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#verifiche-e-limiti-t2) · [Runtime Supabase](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#verifica-storica-supabase-m05t2)

**DOCUMENTATO.** REST gestisce il percorso ordinario e il riscontro evento. PostgreSQL gestisce l’apertura con ancora, la modifica del solo legame e il salvataggio combinato. Restano tre eventi di prova e due operazioni. Il contingente UAT è esaurito. La Draft è salvata e la decisione di Publish è separata. [Contratto applicativo](../01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md#m05t2--contratto-applicativo-ibrido)

**Chiusura documentale, 7 dicembre 2026.** PASS documentale assistito **12/12** e pubblicazione verificata su `main`. Il commit `c42d54324d4067ee06f86fc9430ab1e308c3797e` pubblica i documenti approvati. Il commit separato `535f9653276c7e3cf4cd7f72e6af20fe6e43e99f` registra la rimozione del checkpoint REST tracciato. La pulizia di `05_WORKSPACE` è verificata: cinque file conservati, quattro archiviati e una copia autonoma N22 byte-identica al membro dello ZIP eliminata. Il checkpoint N21 era fra i cinque file conservati al termine della pulizia. M05/T2 è completato nel proprio perimetro. M05 resta aperta, G11 resta **INTEGRATO PARZIALE** e il Core resta al **42%**, baseline v1.0. [Commit documentale](https://github.com/moody58/LOGOS/commit/c42d54324d4067ee06f86fc9430ab1e308c3797e) · [Commit Workspace e SHA canonico](https://github.com/moody58/LOGOS/commit/535f9653276c7e3cf4cd7f72e6af20fe6e43e99f)

**Residui.** Il riordino iPhone segue AL-05. Causa PostgREST, ritorno iniziale alla Home, callback Safari nativo e impronte applicative immediatamente successive all’UAT T2 restano NON VERIFICATI o non acquisiti. Escalation approvata il 1° dicembre, invio non attestato. Gli export 58 e 60 coincidono e documentano la base post-R02 anteriore a T3. La genealogia avanzata e la pulizia delle fixture richiedono decisioni proprie. [Criteri AL](00_PROJECT_Roadmap.md#residui-e-criteri-anti-loop-approvati) · [Storico Data API](../01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#impedimento-storico-della-data-api)

### Valutazione della Regia sul pilota

Risultato operativo insoddisfacente. Orchestrazione autonoma non dimostrata e coordinamento in parte a carico dell'utente. Frammentazione delle discussioni e consumo Work insoddisfacenti. Qualificazione Data API tardiva. PGRST202 in T1 sottovalutato nella pianificazione T2, identità della causa non dimostrata. Nessuna prova che il pilota abbia causato il malfunzionamento.

Preservare la qualificazione specialistica Codex, l'uso del connettore Supabase e la revisione indipendente. Un coordinamento più semplice resta un indirizzo da valutare nel quadro dei protocolli AIOS vigenti.


## Snapshot editoriale Q2 — 20 novembre 2026

Rettifica editoriale STEP 4 del 20 novembre 2026, PREPARE della medesima versione non pubblicata: aggiornati i soli raccordi Q2 e i confini degli snapshot storici. Nessuna modifica applicativa, copia o pubblicazione attestata.

### Snapshot Q2 — conferma INACTIVE inline

Nodo `CP-LOGOS-M04-UX06-INACTIVE-EXCEPTION-20261117-Q2`. **Tecnico Q2 PASS nel perimetro verificato**: analisi correlata e recovery edit, conferma inline A4, UX-R1, collaudo INSERT/UPDATE sullo stesso evento e rimozione della modale legacy. Consolidamento delle madri in PREPARE; copia, verifica documentale assistita, commit/push e chiusura del nodo restano distinti.

L’evento conserva associazioni facoltative. Una selezione ACTIVE valida o la FK storica invariata prevale; soltanto un candidato canonico univoco INACTIVE senza tale selezione richiede Collega/Non collegare, indipendentemente per Project ed Entity. NULL escluso dalle nuove eccezioni, nessuna riattivazione o ricerca manuale INACTIVE aggiunta. Guardie N21, fingerprint, preflight e unico `confirm_event` preservati; `button_input_confirm` delega il solo begin. Sintesi, scelte e payload consumano lo stesso contesto; risultati superati/falliti non autorizzano una nuova FK.

«Modifica associazioni» mostra/nasconde soltanto le Select manuali senza azzerarle; Tipo evento resta accessibile. Dodici sole chiamate visive alla vecchia modale eliminate; poi `modalFrame1` e otto figli rimossi e assenti dopo reload. `event_confirmation` rimane stato condiviso necessario.

**Core Global Completion v1.0 35% → 35%, 0 pp; M04 PARZIALE.** Il PASS della tranche UX-06 non chiude gerarchie/metadata, omonimie concorrenti non atomiche, P1-01 o le altre condizioni della milestone. G35, R2 Dirty e N22 restano distinti: UX-R1 non ne dichiara la risoluzione generale.

**Provenienza e limiti:** comportamento VERIFICATO LIVE nei checkpoint Q2 del 18–20 novembre 2026; in questo STEP 4 soltanto DOCUMENTATO e riconciliato sui file, senza nuovi accessi Retool/Supabase. UAT Safari UX-R1 4/4 PASS dichiarati dall’utente. Inventario 171→162 riconciliato da prove native; nessun export completo post-Delete. L08: Click «Vai agli eventi» non verificato LIVE, né PASS né FAIL. Draft non pubblicata, manutenzione ancora attiva. Il presente contenuto è PREPARE documentale per review: non attesta propria copia, verifica locale o pubblicazione Git.

Dettagli, sorgenti e prove in [Retool Runtime Real](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#fotografia-finale-q2--draft-inline-senza-modale); responsabilità funzionali nelle madri tecniche. Il raccordo N21 precedente resta una prova storica del 15 novembre, non il flusso attuale di conferma.


## Snapshot N20 — Editor Stato e consolidamento DOC-01

Fotografia del 12 novembre 2026. I filtri INACTIVE/NULL qui descritti come successivi a N20 sono stati attuati nel perimetro B2/R01 di N21. UX-06 resta separata.

Nodo `CP-LOGOS-M04-ANAG-STATUS-EDITOR-20261112-20`. **N20 PASS funzionale nella Draft** secondo il checkpoint Work e il PASS iPhone Safari reale attestato dall'utente. Due Select Stato e sei proprietà, 36/36 simulazioni, ACTIVE ↔ INACTIVE per Project/Entity e salvataggio combinato Project verificati. Per Entity legacy sono verificati NULL → INACTIVE, sola Tipologia con Stato NULL e NULL → ACTIVE con ripristino Tipologia nella stessa operazione. Il solo Nome con Stato NULL e i casi Project NULL hanno copertura simulata. Il nome dell'Entity omonima coinvolta nel collaudo è stato ripristinato con consenso mirato, SELECT indipendente e collegamento evento preservato.

N20 attua il delta Editor del contratto N17: mantenere il valore attuale anche se NULL oppure scegliere ACTIVE/INACTIVE. N18 resta la creazione canonica con ACTIVE esplicito. UX-06, filtri INACTIVE/NULL e policy completa di matching sono residui, con G35 e R2 distinti. Nessuna migrazione, DDL, nuova query, modifica del lifecycle o Publish Retool. Le omonimie concorrenti non sono protette atomicamente. **Core 35% → 35%, M04 PARZIALE.**

**Questa revisione recepisce il consolidamento N20/DOC-01.** La prova di pubblicazione richiede una verifica esterna dello SHA su GitHub. Fonti tecniche: Retool Architecture, Retool Runtime Real e checkpoint N20; Safari reale attestato dall'utente, distinto dallo smoke Chrome 390 × 844. Retool e Supabase non interrogati live in DOC-01.

## Snapshot N19 — parità Project/Entity e pubblicazione documentale

Nodo CP-LOGOS-M04-R1-PREVIEW-SELECTION-20261111-19. N19 funzionale concluso PASS secondo i checkpoint Work Project T1–T3 ed Entity E1–E3; R1 tecnicamente risolto nei limiti di quelle prove. Il contratto corrente è nella madre Preview, il wiring in Architecture e la fotografia qualificata in Retool Runtime Real.

N19/DOC-01 pubblicato su main al commit `e8bfd8f06a0072681bf29f7ce9c68f649b33fe16`. La qualificazione delle prove N19 resta circoscritta alla parità R1; R2 e G35 rimangono aperti.

Fonti: dossier Work LOGOS_N19_DOC01_EVIDENZE_WORK_PROJECT_ENTITY_20261111.md, raccolto l'11 novembre 2026: checkpoint Project T1–T3 PASS ed Entity E1–E3 PASS trasferiti dalla conversazione Work. Sono collaudi LIVE riportati da Work, non nuove verifiche LIVE indipendenti di N19/DOC-01. Work riferisce la Draft salvata (Save disabilitato dopo il salvataggio), senza Publish. Non è disponibile un export completo post-N19. L'hash della preimage Entity applicativa non è riportato nel dossier; l'immagine Project T3 citata non è allegata e non è dichiarata acquisita.

R2 Dirty projects_list resta escluso e irrisolto; G35 Status Semantics Alignment resta aperto e distinto da R1. Nessuna modifica N19 a parser, matching, database, lifecycle, salvataggio eventi, create_anagrafica, N17/UX-06; limiti di concorrenza, feedback e linting invariati. Core 35%, M04 PARZIALE.

## Snapshot N18 — creazione canonica Project/Entity (stato documentale al 9 novembre 2026)

**Nodo:** `CP-LOGOS-M04-ANAG-CREATE-ACTIVE-20261104-18`. **Sottolotto:** N18/DOC-01, esclusivamente documentale, autorizzazione PREPARE. L'implementazione nella Draft Retool Classic `Logos` ha conseguito **PASS funzionale N18** il 6 novembre 2026; l'aggiornamento delle madri, la review, la copia e la pubblicazione **non erano ancora attestate in questa fotografia**. Il precedente N16/A4 è invece **PASS documentale pubblicato e verificato** sul commit GitHub `dab06fa7df871b482bad691e530c62f5fd8b0260`.

| Dimensione | Stato confermato dalle prove di origine |
| --- | --- |
| Creazione Project/Entity | Una sola procedura `create_anagrafica` in `page1`, invocata dai quattro percorsi inline Project, inline Entity, Command Intent Project, Command Intent Entity; Nome e Tipologia obbligatori, `ACTIVE` esplicito |
| INSERT e controllo | Riusate `insert_project`/`insert_entity`, preflight delle omonimie su snapshot completo, verifica della singola riga restituita prima del feedback, refresh distinto dalla persistenza |
| Collaudi | T1–T4 e T1B: **cinque INSERT autorizzate e verificate** con SELECT indipendenti; selezione Project inline PASS in T1B dopo il riordino dell'handler; Entity inline e due Command Intent PASS nei limiti dei checkpoint |
| Invarianti | `public.events` **268 → 268**; nessun salvataggio evento automatico; Retool ancora **Draft**, nessun Publish; nessuna modifica schema/DDL Supabase |
| Residui | **R1**: avviso «Villa selezionato» non coerente con la Select in T1B, origine `preview_analysis_state`; osservazione storica poi risolta da N19. **R2**: vecchia scheda Chrome con copia Dirty di `projects_list`, distinta dalla versione Draft salvata `enableTransformer: false`, non salvata né scartata. Feedback transitori T2/T3 non catturati direttamente; preflight omonimie non atomico tra creazioni concorrenti |
| Linting | Da **13 a 11**, dopo sola formattazione di `create_anagrafica` con AST invariato; 11 segnalazioni residue qualificate come riferimenti forniti tramite `additionalScope` nei chiamanti osservati, non prova di bug runtime né di collaudo universale |
| Contratto stati N17 | Default `ACTIVE` sui **quattro percorsi N18** realizzato; policy `INACTIVE`/`NULL` per matching, filtri, transizioni Editor ed eccezione UX-06 **approvata ma non implementata in N17/N18** |
| Milestone | **M04 PARZIALE**; Core Global Completion v1.0 **35% → 35%**, +0 punti; nessuna nuova milestone globale PASS |

Provenienza: N18 APPLY statico 05/11/2026, collaudo T1–T4, T1B conclusivo PASS e verifica linting/salvataggi 06/11/2026; N16/A4 pubblicato a `dab06fa7df871b482bad691e530c62f5fd8b0260`; N17 contratto decisionale distinto, non attuazione complessiva. Le osservazioni Retool/Supabase sono **VERIFICATE LIVE nei rispettivi checkpoint N18**, non nuovamente collaudate in N18/DOC-01; la revisione è **DOCUMENTALE**, con lettura mirata READ-ONLY dei nove sorgenti Retool il 9 novembre e nessuna nuova interrogazione Supabase.

**Confine:** R1/R2 non autorizzano correzioni Retool in questa procedura. In N18/DOC-01 sono stati soltanto riletti i nove sorgenti nella Draft salvata il 9 novembre, come qualificato sopra: nessuna scrittura Retool, nessuna lettura o scrittura Supabase e nessun nuovo collaudo. Questo gate R04 usa le prove già acquisite e non effettua nuove letture live. I contenuti dei successivi snapshot N16 descrivono correttamente la propria data, non il runtime attuale dopo N20.

## Snapshot storico N16 — Editor Base alla preparazione di A4 (2 novembre 2026)

Nodo di sviluppo: `CP-LOGOS-DEV-EDITOR-BASE-20261028-16`; verifica
funzionale e UX conclusa il **2 novembre 2026**; **alla data di questa
fotografia** il consolidamento A4 era ancora in preparazione/review.
**Aggiornamento successivo verificato:** A4 è stato pubblicato il 2 novembre
2026 al commit `dab06fa7df871b482bad691e530c62f5fd8b0260`; il successivo N18 ha realizzato la creazione
con stato `ACTIVE` sui quattro percorsi, come registrato nella sezione corrente.

| Area | Risultato e grado di prova |
| --- | --- |
| Editor Base | Vista Anagrafiche Project/Entity, ricerca/selezione per UUID, dettaglio, modifica Nome e Tipologia, controlli omonimie e Salva; esiti dei checkpoint N16 Q1–R03 e A1–A3 |
| R03 / persistenza Nome | PASS LIVE storico per Project ed Entity, verifica Supabase indipendente; salvataggio confermato, Editor chiuso, selezione mantenuta; due query diagnostiche eliminate nell'export `Logos (35).json` |
| A1 / persistenza Tipologia | **PASS LIVE** Project ed Entity: `type NULL → generic` su due UUID esistenti; `name`, `id`, `status` invariati; SELECT Supabase indipendente 02/11/2026 ore 18:19:26 Europe/Rome |
| A2 / protezioni | **PASS CIRCOSCRITTO** dei criteri residui: analisi statica, prove pregresse, 28 simulazioni ordinarie e 2 scenari concorrenti; test MOCK non considerati LIVE |
| A3 / navigazione e mobile | **PASS 8/8** da collaudi manuali dichiarati dall'utente su Retool Anteprima desktop e Safari iPhone; nessuna scrittura in A3 |
| Stato anagrafiche | Visualizzato ma **non modificabile** dall'Editor Base; `Entity.status=NULL` storico conservato, nessun default `ACTIVE` introdotto o normalizzazione automatica |
| Regola omonimie | Blocchi pre-save su snapshot per nomi normalizzati di UUID diversi. **NON atomici** contro due salvataggi concorrenti: rischio R-A2-01 accettato dalla discussione madre dopo STP; correzione A2-C non autorizzata |
| Milestone e Core | **M04 PARZIALE**, LOGOS Core Global Completion v1.0 **35% → 35%**, +0 punti; 15 milestone e pesi invariati |
| App e dati | App Retool Classic `Logos` in Draft; `logos_template`. Nessuna release e nessuna nuova modifica Retool/Supabase nel consolidamento A4 |

Restano **differiti, non implementati automaticamente**: gestione avanzata degli
stati (UX-06: inattivi consultabili, fuori preselezioni automatiche, associazione
con avviso/conferma e riattivazione controllata), default `ACTIVE` delle nuove
Entity e semantica dei `NULL` storici, «Altre opzioni» nel Command Intent,
eventuale creazione diretta da Anagrafiche senza duplicare i flussi, parent,
metadata, alias, merge e funzioni verticali. Il limite difensivo A2 sugli input
`type` artificialmente iniettati fuori dalla Select ordinaria resta documentato.

**Provenienza:** checkpoint `CP_LOGOS_N16_R03_UX_INTERMEDIO_20261030.md`,
`CHECKPOINT_LOGOS_N16_A1_TIPOLOGIA_PASS_20261102.md`,
`CHECKPOINT_LOGOS_N16_A2_CONCLUSIVO_PASS_20261102.md`,
`CHECKPOINT_LOGOS_N16_A3_CONCLUSIVO_PASS_20261102.md`, e checkpoint storici
Q1/Q2A/Q2B nello `05_WORKSPACE.zip` fornito dall'utente. GitHub
`moody58/LOGOS`, `main`, commit documentale base
`ab67cf84fbb1b8e6d0eb2fa8ed21801a3250ced1`; preimage effettive della working copy
`C:\AIOS_GITHUB\LOGOS`, acquisite il 2 novembre 2026 e confermate
esplicitamente dall'utente anche per i delta locali N16 non approvati.
Gli ZIP appartengono alla provenienza del primo lotto superato. La preparazione documentale non è
un nuovo collaudo LIVE della Draft o del database e non certifica l'intero Core.

La procedura prevede review delle postimage complete e dei diff in VS Code,
consenso alla copia manuale, verifica dei file effettivamente sostituiti e
commit/push manuali. Gli undici checkpoint non vengono rimossi né archiviati
prima del consolidamento e di una decisione distinta sulla loro destinazione.

## Snapshot precedente — integrità referenziale minima Core (nodo 14)

Nodo confermato: `CP-LOGOS-CORE-REF-INTEGRITY-20261028-14`.
La microsessione tecnica del 28 ottobre 2026 ha conseguito PASS nel proprio
perimetro; la prosecuzione documentale qui descritta appartiene allo
snapshot del nodo 14, precedente a N16.

| Ambito | Stato corrente |
| --- | --- |
| Risultato tecnico | Due FK validate da events verso projects/entities, UPDATE/DELETE RESTRICT, NOT DEFERRABLE; project_id/entity_id restano nullable |
| Tranche P1-01 | Integrità referenziale minima completata tecnicamente; non equivale a P1-01 integralmente chiuso |
| Prove | T1–T7 PASS trasferiti dal checkpoint; T8 PASS circoscritto a due modifiche reali dell'utente nella Draft Retool |
| Consolidamento documentale | Postimage proposte nel presente lotto; copia/applicazione, verifica e pubblicazione ancora pendenti |
| Baseline | LOGOS Core Global Completion v1.0, pesi invariati; Roadmap v28 pubblicata e v29 proposta per il solo raccordo |
| Misura precedente → successiva | **35% → 35%; variazione 0 punti percentuali** |
| Milestone | Nessuna nuova milestone PASS; M04 resta PARZIALE |
| CF-02 / VF-02 | Riconosciuta la sola verifica referenziale, non la gestione anagrafica completa |
| Residui | Editor Base G11 e gestione duplicati non completati; ulteriori residui P1-01 da qualificare nei mandati pertinenti |
| Prossimo passo | Review del lotto, qualificazione della corsia e successivo consenso puntuale prima di qualsiasi applicazione |

Fonte tecnica: checkpoint conversazionale del nodo 14 trasferito dall'utente
nel blocco di continuazione. Migrazione
`logos_n14_events_reference_integrity_20261028` / `20261028094937`, progetto
`logos_template` / `utvwefciuxtwoqvvcwel`. Dettaglio tecnico nei documenti
`05_LOGOS_Database_Schema.md` e `LOGOS_SUPABASE_RUNTIME_REAL.md` del lotto.
Nessuna nuova lettura LIVE Retool/Supabase o ripetizione T1–T8 in questa fase.
Il collaudo T8 non certifica ogni flusso dell'app né readiness produttiva.

Fonte della misura: baseline v1.0 del nodo 13, State v37 e Roadmap v28 su
`moody58/LOGOS`, `main`, SHA `dfd05371a9ee1951a417522cf75de8b5c878463c`;
preimage locali complete coerenti con i rispettivi blob canonici.
Il valore 35% precedente è ripreso dal mandato di continuità: le FK non
soddisfano da sole tutti i criteri di M04 e non producono credito aggiuntivo.
Questa proposta v38 non attesta la propria applicazione o pubblicazione;
nessun nuovo nodo è aperto e il recap per Regia rimane da trasferire.

Gli snapshot seguenti conservano il testo e le condizioni dei nodi di
origine, incluse le formulazioni allora candidate della baseline e i
riferimenti DA BASELINARE. Non sostituiscono il quadro corrente sopra.
La sezione OBIETTIVO IMMEDIATO segue l'orientamento Road to Core. Le condizioni di pubblicazione descritte negli snapshot appartengono ai rispettivi nodi.

## Snapshot precedente — LOGOS Core Global Completion, baseline v1.0 (nodo 13)

Nodo di provenienza: `CP-LOGOS-CORE-GLOBAL-BASELINE-20261028-13`.
Snapshot documentale usato per la qualifica: `moody58/LOGOS`, branch `main`, SHA `4ce064aad531c2999259cc6a8892d5cfda6d3597`.
Fonte della matrice e dei pesi: `00_PROJECT_Roadmap.md` v28; perimetro e criterio di calcolo: `00_PROJECT_Functional_Contract.md` v1.1, §§10–11.

| Campo | Valore della baseline candidata alla pubblicazione |
|---|---|
| Indicatore | LOGOS Core Global Completion |
| Baseline | v1.0, 15 milestone, pesi 100% |
| Prima misura | 35/100 = **35%**, efficace come valore ufficiale soltanto dopo verifica del lotto e pubblicazione manuale |
| Valore precedente | DA BASELINARE |
| Variazione | Prima misurazione: nessuna differenza percentuale retroattiva calcolabile da DA BASELINARE |
| PASS (35 punti) | M01 8%, M02 4%, M03 7%, M08 8%, M09 5%, M11 3% |
| Parziali (18 punti non conteggiati) | M04 7%, M06 8%, M12 3% |
| Mancanti/non qualificati come completi (43 punti) | M05 10%, M07 9%, M10 9%, M13 8%, M14 7% |
| Non determinabile come PASS (4 punti) | M15 4% |
| Residuo complessivo non conteggiato | **65 punti**, anche quando esistono implementazioni parziali |
| Fonte prove | Documenti tecnici Retool e Supabase, checkpoint storici nodi 07/08, prove pregresse Input/Matching, smoke test READ-ONLY post-hardening |
| Stato Core | Draft; non qualificato come completo, nessuna release/replica definitiva attestata |
| Runtime nel nodo 13 | Retool NON VERIFICATO LIVE; Supabase NON VERIFICATO LIVE; nessun test scrivente |
| Dipendenze | P0-01; P1-01–P1-05 pertinenti; P2; Editor Base G11 candidato, non attivo |
| Prossimo nodo implementativo | P1-01 minimo raccomandato, da scegliere e confermare separatamente; nessuna attivazione implicita |

La qualificazione del presente contenuto **non certifica la sua pubblicazione**. Il valore ufficiale resta **DA BASELINARE finché il lotto non è applicato, verificato e pubblicato**. In seguito alla pubblicazione verificata di Roadmap v28 e State v37, la prima percentuale ufficiale diventa **35%**, riferita esclusivamente alla baseline v1.0 e ai PASS circoscritti; conservare il nuovo SHA effettivo nel checkpoint conclusivo. Nessun PASS viene esteso a capacità non collaudate; le percentuali storiche ~95% restano indicatori di layer diversi.

Ogni futuro checkpoint di sviluppo confronta percentuale precedente/successiva sulla stessa baseline, milestone chiuse con relative prove, variazione e dipendenze. Un PASS tecnico privo di milestone globale completata lascia invariato il 35%. I pesi cambiano soltanto con decisione e nuova baseline comparabile.

**Condizione di validità:** questo documento è preparato come postimage di consolidamento; il valore 35% è la prima misurazione *da rendere ufficiale* tramite pubblicazione verificata, non un nuovo test tecnico. Nessun dato corrente Retool/Supabase è stato acquisito in questo nodo. Riferimento autorevole di pesi, condizioni PASS e residui: Roadmap v28. Il nuovo SHA di pubblicazione va rilevato e registrato nel checkpoint finale, non anticipato nel testo.


## Snapshot precedente — raccordo del contratto funzionale (nodo 12)

CP-LOGOS-DOC-FUNCTIONAL-CONTRACT-20261028-12. Mandato esclusivamente documentale.
Il contratto funzionale v1.0 e' pubblicato in
00_FONDAMENTA_PROGETTO/00_PROJECT_Functional_Contract.md, main,
afc0c26a92aaf2a1256c55605eb2f9b776e5da41. La creazione e' conclusa;
la correzione editoriale v1.1 e i raccordi di questo lotto hanno gate propri.
Il nodo 10 e' stato pubblicato a ef377a38f77c995af29e16be06741b9eb3cd0073.
Gli snapshot sottostanti conservano provenienza, risultati e limiti storici.

### LOGOS Core Global Completion

| Campo | Stato corrente |
|---|---|
| Stato globale | Core non ancora qualificato come completo; app Draft secondo le prove documentate |
| Valore ufficiale | DA BASELINARE |
| Baseline di misurazione / versione | Non definita; denominatore, milestone e pesi da approvare nel mandato pertinente |
| Rilevazione documentale | 28 ottobre 2026, snapshot main afc0c26a92aaf2a1256c55605eb2f9b776e5da41; nessuna misurazione percentuale eseguita |
| Percentuale precedente / successiva del presente raccordo | DA BASELINARE / DA BASELINARE |
| Variazione percentuale | NON CALCOLABILE in assenza di baseline; nessun incremento dedotto dal PASS documentale |
| Milestone della baseline verificate | Non classificabili finche' la baseline non e' definita; prove valide precedenti da riutilizzare |
| Lavoro residuo / dipendenze | Roadmap: raccordo CF-01–CF-08 / VF-01–VF-09, P0/P1/P2 e backlog; nessun nuovo nodo attivato |

Fonte madre del metodo: 00_FONDAMENTA_PROGETTO/00_PROJECT_Functional_Contract.md,
sezioni 10–11. State conserva soltanto valore corrente, versione della baseline
e istante; non introduce pesi o criteri alternativi. Il ~95% e le percentuali
per layer conservati sotto sono indicatori storici di altro perimetro:
non rappresentano la completezza del Core, non sono la baseline iniziale
e non possono essere sommati o mediati per ottenere il nuovo indicatore.

Ogni futuro checkpoint conclusivo di sviluppo deve riportare stato globale,
percentuale precedente e successiva, milestone verificate con prove,
avanzamento reale e variazione motivata, lavoro residuo e dipendenze,
oltre a baseline/versione, fonti, SHA e provenienza secondo il contratto §11.4.
Senza baseline mantenere DA BASELINARE e variazione NON CALCOLABILE.
Un PASS tecnico puo' lasciare invariata la percentuale e non chiude da solo
una milestone globale. Nessuna prova storica valida viene azzerata.

Retool/Supabase NON VERIFICATI LIVE in questo nodo. Nessuna implementazione,
release, dashboard, istanza verticale o attivazione dell'Editor Base.
Il presente contenuto e' una proposta: non attesta propria applicazione,
verifica successiva o pubblicazione; nodo 12 aperto fino ai gate richiesti.

------------------------------------------------
SNAPSHOT STORICO — ALLINEAMENTO GOVERNANCE POST-HARDENING (NODO 10)
------------------------------------------------

CP-LOGOS-DOC-GOVERNANCE-ALIGN-20261028-10.
Mandato documentale: allineare State e Roadmap ai risultati del 27 ottobre;
nessuna modifica runtime, release o installazione verticale autorizzata.
La revisione del contenuto non attesta la propria applicazione o pubblicazione.
Alla data dello snapshot precedente l'Editor Base non era attivato.
Il successivo N16 ne ha realizzato e collaudato la tranche Base.

## Stato consolidato al 27 ottobre 2026

- APPROVATO: Modello A e contratto C1/C2; Core comune versionato per ASPRI e
  ADEXIMA, installazioni con database Supabase e risorse Retool indipendenti.
  Configurazione fissa per installazione e fail-closed; nessuna multi-tenancy.
- DOCUMENTATO: baseline architetturale v1.0 in
  00_PROJECT_Core_Architectural_Baseline.md; valutazione favorevole con condizioni,
  distinta dalla qualifica produttiva e dall'implementazione di C1/C2.
- CANDIDATO: contratto dati del nodo 03 completato; non integralmente approvato
  né implementato. Correlazioni, rettifiche, idempotenza e proiezioni affidabili
  restano subordinati alle decisioni e alle funzionalità dipendenti.
- IMPLEMENTATO E VERIFICATO STORICAMENTE: nodo 07 lifecycle PASS; guardie DB
  sulle transizioni e sui terminali. NEW resta modificabile nel perimetro
  consentito. DELETE NEW non è vietato in generale dalla guardia.
- PASS TECNICO STORICO: nodo 08 RLS/ACL nel perimetro autorizzato. La risorsa
  server-side privilegiata non offre isolamento RLS per persona tramite il
  solo login Retool; restano i limiti del modello di fiducia approvato.
- PUBBLICATO: nodo 09 PASS documentale, cinque file tecnici consolidati al commit
  c2788ef4adf9c1121e985d0bbfca53c388fda82c: Lifecycle v14, Database Schema v12,
  Retool Architecture v24, Supabase Runtime v7, Retool Runtime v22.

## Collaudo, distribuzione e limiti

App Classic originale Logos in Draft; nessuna release definitiva, nessuna
installazione ASPRI/ADEXIMA creata e nessuna replica del Core completo qualificata.
Il collaudo finale post-hardening del nodo 08 era READ-ONLY, riferito dall'utente:
Home, lista NEW, selettori progetti/entità PASS. Scritture dopo l'ultimo hardening
non nuovamente collaudate; nessun nuovo Security Advisor dopo l'ultimo delta events.
I test precedenti conservano il proprio perimetro e istante: non certificano
nuovamente l'intera app né readiness produttiva. Retool/Supabase NON VERIFICATI
LIVE in questo nodo documentale.

## Dipendenze e continuità

P0-02 lifecycle trattato nel nodo 07; P0-01 fonte/snapshot dell'app da qualificare
per successive modifiche Retool. Non dichiarare tutti i P0 conclusi dal solo
hardening. Le dipendenze P1/P2 sono ordinate nella Roadmap, senza aprire nuovi nodi.
Sequenza: predisposizione minima → completamento funzionale del Core →
stabilizzazione/release/replica → installazioni indipendenti.
Fotografia del 27 ottobre 2026: Readiness completata, Editor Base non ancora
applicato o testato nelle fonti allora consolidate. Superata per la tranche
Base dalle prove N16; backlog avanzato preservato, senza nuova priorità.

## Provenienza e procedura

Snapshot documentale moody58/LOGOS, main,
c2788ef4adf9c1121e985d0bbfca53c388fda82c; blocco di ripresa della Regia del
28 ottobre e checkpoint conclusivo 09 recuperato dalla chat originale.
Nessuna nuova verifica applicativa; dettaglio tecnico nei cinque documenti madre
pubblicati. Il checkpoint Fonti Canoniche del 30 settembre resta storico e invariato.
Runtime documentale vigente v1.6, Modello D: il limite del marker P6 permane;
R01 ha una dipendenza Python divergente e R02 non è adottato. Questa revisione
non ripara il motore, non cambia profili e non autorizza copia o Apply.

------------------------------------------------
SNAPSHOT STORICO — BRAND IDENTITY & FONT — 2026-10-16
------------------------------------------------

Pubblicazione iniziale dei sei file (due documenti originari e quattro PNG) registrata nella baseline `f4e02738dd43668c7ce6e16821e81c02846423d6`.
Consolidamento documentale: Visual Identity v1.1 e Typography System v1.2. Il commit iniziale pubblicava le versioni originarie Visual Identity v1.0 e Typography v1.1. Identità, palette, artwork, PNG, Source Sans 3, IBM Plex Mono e criteri approvati invariati.
Limiti P6: i due pathname Brand Identity non rientrano nei target qualificati; il marker iniziale versionato non può essere modificato tramite modify_ranges.
Stato funzionale, Roadmap e Gap Register invariati; nessuna verifica live del prodotto.

------------------------------------------------
SNAPSHOT PRECEDENTE — PROCEDURA DOCUMENTALE LOGOS P6 — 2026-10-15
------------------------------------------------

PROCEDURA DOCUMENTALE LOGOS — P6 INTEGRATO E VERIFICATO NEL PERIMETRO QUALIFICATO

Esito consolidato al 2026-10-14:
- upgrade reale del motore installato e verificato con processo Verify indipendente
- cicli documentali reali su Runtime, istruzioni universali e AIOS_REFERENCE completati e revisionati
- commit/push manuali conclusi: b0d8614b6c373857406e27ca3f66cfe75d91af9b
- contenuti pubblicati confrontati con le postimage approvate; stato Git locale finale segnalato pulito
- P4 resta concluso in AIOS_CORE; la portabilità LOGOS non ne riapre il perimetro

Fonte madre della procedura:
- 98_SISTEMA_TECNICO/98_PROJECT_RUNTIME.md v1.2: attivazione, ruoli, archivi, messaggi rapidi, evidenze e dipendenze
- UNIVERSAL_PROJECT_RUNTIME_INSTRUCTIONS.md v1.1, AGENTS.md e AIOS_REFERENCE.md contengono i rimandi operativi
- il dettaglio tecnico non viene duplicato nello State

Perimetro e limiti dell'esito:
- trenta pathname Markdown canonici esistenti, con un documento modify_ranges per transazione; nessuna atomicità multi-documento
- setup verificato non equivale ad autorizzazione di nuovi delta, baseline adottata o readiness produttiva globale
- baseline_adopted=false e production_ready=false restano i valori delle evidenze finali
- Prepare originale P5 resta UNKNOWN: gli esiti successivi non ne attestano retroattivamente il completamento
- individuato nell'allineamento del 2026-10-15 un limite del modify_ranges: il marker iniziale deve essere preservato; la prima riga versionata di State e Changelog richiede un percorso di aggiornamento distinto o un'estensione qualificata
- non generalizzare i cicli riusciti alla modifica arbitraria delle intestazioni, dei nuovi file, del codice o delle configurazioni

Allineamento e ripresa:
- questa revisione registra la conclusione tecnica P6; il recepimento del candidato State e del Changelog è distinto dalla preparazione in Work
- istruzioni nelle tab dei progetti ChatGPT LOGOS e AIOS ancora da acquisire integralmente e confrontare; nessun recepimento automatico dai file
- ripristino delle regie tramite nuovo boot sulle fonti effettivamente recepite, senza trascinare i vecchi comandi o aprire candidati storici
- installazione della procedura nella repository ADEXIMA soltanto da valutare in un nodo distinto, con accesso e binding specifici; non costituisce avvio dell'istanza applicativa LOGOS/ADEXIMA

Stato funzionale del prodotto preservato:
- Fotografia storica del ciclo P6: Readiness completata; Editor Base allora non applicato né testato; tranche Base successivamente realizzata in N16
- prossimo nodo di sviluppo DA DEFINIRE E CONFERMARE CON L'UTENTE
- nessuna operazione su Retool, Supabase, DB, parser, matching, preview, payload o save flow nel ciclo documentale P6
- nessuna nuova verifica live del prodotto; percentuali, test e conteggi storici sottostanti non sono nuove misurazioni
- Roadmap v24 e Gap Register v22 preservati; nessuna nuova priorità di sviluppo assegnata

------------------------------------------------

SNAPSHOT FONTI CANONICHE / BOOT CONTROLLATO — STORICO 2026-09-30:
------------------------------------------------

FONTI CANONICHE / BOOT CONTROLLATO — AGGIORNAMENTO DOCUMENTALE COMPLETATO

Scopo del nodo autorizzato dall'utente:
- rendere ripetibile la lettura delle fonti al boot con provenienza e limiti dichiarati
- conservare lo snapshot della micro-sessione e impedire fallback silenziosi
- separare acquisizione fonti e autorizzazione a scrivere

Output del nodo:
- istruzioni progetto v1.0 allineate al testo attivo nell'app e al Kernel aggiornato
- 00_PROJECT_KERNEL_MANIFEST v04: fonte madre per repository, percorsi, identità Supabase e boot
- 98_PROJECT_Session_Management_Protocol v1.0 incluso con contenuto originale invariato
- CHECKPOINT_FONTI_CANONICHE_BOOT_CONTROLLATO.md
- State v32; Roadmap v24 e Gap Register v22 preservati

Recepimento e attivazione:
- il pacchetto deve essere presente nella repository utilizzata dal prossimo boot
- la tab istruzioni dell'app richiede recepimento del testo consegnato; non si aggiorna automaticamente
- al prossimo #start verificare commit corrente, presenza dei file e testo applicato;
  non dedurre l'attivazione dalla sola generazione o consegna del pacchetto
- permessi dei collegamenti non modificati da questo nodo; sola lettura tecnica non certificata
- pubblicazione via integrazione rifiutata con errore 403: nessun aggiornamento remoto;
  recepire il pacchetto verificato sul PC e pubblicarlo tramite il normale commit/push

Fonti e verifiche realmente effettuate:
- baseline documentale GitHub: e08b07fee77a372cde7e7f6fa94b668e700010fb — reentry project
- Kernel v03 e State v31 acquisiti integralmente e coincidenti con gli allegati del progetto
- istruzioni GitHub precedenti meno complete delle istruzioni attive nell'app: riallineate nel pacchetto
- Session Protocol originale disponibile tra gli allegati, assente dalla baseline GitHub: incluso nel pacchetto
- Supabase logos_template / utvwefciuxtwoqvvcwel: accesso e stato ACTIVE_HEALTHY rilevati;
  lette le sole informazioni restituite dall'elenco di events, projects, entities e system_logs
- nessuna certificazione del contenuto delle tabelle, dello schema completo, delle funzioni o del frontend Retool
- nessuna verifica live del codice Retool

Stato funzionale LOGOS:
- Fotografia storica del nodo fonti: Readiness completata; Editor Base allora non applicato né testato, prima di N16
- runtime Retool/Supabase e schema DB invariati da questo nodo
- nessuna migrazione, modifica query, RLS, parser, matching, preview, payload o save flow
- prossimo nodo di sviluppo ancora DA DEFINIRE E CONFERMARE CON L'UTENTE
- l'aggiornamento delle fonti non riconferma automaticamente l'Editor Base né apre altri candidati

Checkpoint:
- ultimo checkpoint pertinente a ripresa/fonti:
  00_FONDAMENTA_PROGETTO/CHECKPOINT_FONTI_CANONICHE_BOOT_CONTROLLATO.md
- decisioni Readiness già assorbite nei documenti canonici; originale storico non ricreato
- se una futura sessione richiede dettagli non assorbiti, recuperare l'originale prima dell'operatività

Il blocco REENTRY seguente è conservato come snapshot storico del precedente ciclo.
I suoi riferimenti a consegna locale, scrittura 403 e sincronizzazione da eseguire descrivono
quell'istante storico e non costituiscono una misurazione dello stato corrente della repository.

------------------------------------------------
SNAPSHOT REENTRY PRECEDENTE — STORICO:
------------------------------------------------

REENTRY / STATE RECONSTRUCTION — ALLINEAMENTO DOCUMENTALE COMPLETATO

Perimetro del ciclo:
- ripresa controllata e assorbimento delle decisioni post-Readiness
- aggiornamento di State, Roadmap e Gap Register
- nessun audit completo e nessuna implementazione
- scelta del prossimo nodo rinviata su istruzione dell'utente del 2026-09-30

Ultimo nodo realmente completato:
PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE

Esito consolidato:
- readiness decisionale completata; nessuna implementazione runtime prodotta
- input libero assistito distinto da guided mode completa
- GO storico per una prima tranche limitata: PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT
- NO-GO per guided event mode completa
- name e protezione/alert duplicato esatto già presenti a livello base nel runtime documentato
- gestione type project/entity in liste, UI e insert non resa attiva dalla Readiness
- parent, metadata avanzato, alias, merge, fuzzy/G10A, Data Hygiene, dashboard/KPI/output e istanze verticali fuori dalla prima tranche

Ultimo nodo aperto solo nella conversazione:
PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT

Stato:
- codice proposto ma mai applicato dall'utente
- nessun test del pacchetto proposto eseguito
- nessuna modifica runtime attribuibile a quel nodo
- la vecchia chat non costituisce fonte di implementazione attiva

Prossimo nodo operativo:
DA DEFINIRE E CONFERMARE CON L'UTENTE DOPO L'ALLINEAMENTO DOCUMENTALE.

L'Editor Base resta il candidato emerso dalla Readiness, non un nodo attivo o una scelta automaticamente riconfermata alla ripresa.
Prima di aprire una nuova micro-sessione saranno chiariti scopo, risultato utile e perimetro.
Non riaprire la Readiness già completata salvo incoerenza reale.

Fonti e limiti della ricostruzione:
- baseline GitHub verificata al commit 5f21ee091f46ba4f3146e854d497c3fc0f55d9bb — ENTITY HIERARCHY
- State v30, Roadmap v23, Gap Register v21 e Database Schema v11 acquisiti come baseline
- checkpoint Readiness acquisito nella chat di ripresa; decisioni già ricostruite nella sessione e assorbite in questo ciclo
- LOGOS_RETOOL_RUNTIME_REAL v21 e LOGOS_SUPABASE_RUNTIME_REAL v6 restano le fotografie documentali di riferimento
- runtime precedente al pacchetto Editor Base, secondo documentazione e conferma esplicita dell'utente
- nessuna ispezione live di Retool o Supabase effettuata nel presente ciclo
- assenza di modifiche riferita a Readiness, pacchetto Editor Base non applicato e presente allineamento; non certifica tutte le impostazioni operative esterne al nodo
- conteggi export, test e percentuali riportati sotto sono dati della baseline, non nuove misurazioni del 2026-09-30

Checkpoint e sincronizzazione:
- Data Structure / Entity Hierarchy: policy già assorbita; checkpoint archiviabile
- Readiness: esito e vincoli assorbiti nei tre documenti di governance; conservare il checkpoint originale come riferimento storico
- alla baseline 5f21ee0 il checkpoint originale Readiness non è ancora tracciato nel repository
- questo ciclo non ricrea né altera il checkpoint originale
- file aggiornati consegnati come pacchetto scaricabile; applicazione sul PC e successivo commit/push restano da eseguire
- GitHub non è stato modificato: la scrittura precedente è stata rifiutata dall'integrazione con errore 403
- una nuova sessione dovrà acquisire le versioni aggiornate; lo snapshot della sessione corrente non cambia automaticamente

------------------------------------------------
NODO PRECEDENTE CONSOLIDATO — DATI DEL 2026-06-23:
------------------------------------------------

DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL — COMPLETATO

Stato nodo:

- micro-sessione decisionale completata
- nodo dedicato alla valutazione controllata della struttura dati reale projects/entities
- export Supabase reali analizzati:
  - projects_rows.csv
  - entities_rows.csv
  - events_rows.csv
  - system_logs_rows.csv
- checkpoint temporaneo prodotto:
  CHECKPOINT — DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL
- checkpoint classificato come temporaneo / archiviabile dopo assorbimento documentale
- policy assorbita nei documenti canonici competenti
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna migrazione DB
- nessuna modifica schema
- nessuna modifica parser
- nessuna modifica Match Engine
- nessuna modifica insert_event / update_event
- nessuna modifica save flow
- nessuna modifica payload

Obiettivo del nodo:

valutare in modo controllato:

- projects
- entities
- parent_project_id
- parent_entity_id
- type
- metadata
- duplicati
- alias futuri
- Data Hygiene futura
- propedeuticità verso qualità dati e output futuri

Principio consolidato:

LOGOS deve essere vertical-ready, non vertical-hardcoded.

Significato:

- il core resta neutro, stabile e non monolitico
- le istanze ASPRI / ADEXIMA / CEAS / MaurizioLab restano future
- il core deve però poter sostenere profili applicativi futuri tramite type, parent, metadata e modalità guidate
- non introdurre campi o moduli verticali rigidi nel core ora
- non anticipare dashboard / KPI / output / istanze verticali

Stato AS-IS rilevato dagli export:

Projects:

- 32 record
- parent_project_id sempre vuoto
- type quasi sempre vuoto
- status sempre ACTIVE
- 1 project senza nome
- nessun duplicato esatto normalizzato sul nome
- molti project di test/sviluppo

Entities:

- 30 record
- parent_entity_id sempre vuoto
- type quasi sempre vuoto
- status sempre vuoto
- metadata sempre {}
- 1 entity senza nome
- duplicato esatto Cliente Test
- entities contiene persone, organizzazioni, animali, fornitori, referenti e record test

Events:

- 266 eventi
- 205 NEW
- 45 ERROR
- 16 WRITTEN
- 76 eventi con project_id
- 46 eventi con entity_id
- nessun riferimento project/entity orfano
- payload quasi sempre {}

System logs:

- 4 log
- tutti collegati a eventi esistenti

Decisioni consolidate:

Project:

- rappresenta il contenitore operativo dell’evento
- può indicare ambito, luogo, lavoro, commessa, progetto interno, area operativa o workspace applicativo
- risponde a “su quale ambito / luogo / progetto / lavoro?”

Entity:

- rappresenta un soggetto coinvolto nell’evento
- può indicare persona, organizzazione, azienda, cliente, fornitore, referente, tecnico, animale o soggetto generico
- risponde a “chi / con chi / per chi / da chi?”

Type:

- indica la natura dell’oggetto, non il ruolo occasionale
- chiavi tecniche DB in inglese
- label UI in italiano

Entities type base futuro:

- person → Persona
- organization → Organizzazione
- animal → Animale
- generic → Generica

Projects type base futuro:

- workspace → Area / Sistema
- location → Luogo
- job → Lavoro / Intervento
- internal → Interno
- generic → Generico

Parent — fotografia storica della policy Data Structure, precedente a M05/T1:

- In quello snapshot `parent_project_id` e `parent_entity_id` erano dormienti e senza Editor dedicato.
- parent significa gerarchia stabile
- parent non significa alias, duplicato, nome simile o match generico
- parent non deve essere assegnato automaticamente da matching testuale

Metadata:

- metadata è campo strategico per il completamento futuro di LOGOS
- non deve essere valorizzato dall’input evento rapido nella fase attuale
- deve essere gestito tramite modalità guidata, editor project/entity o Command Intent strutturale
- metadata deve essere guidato, con schema_version e profili coerenti
- metadata non deve diventare contenitore caotico per alias, deduplicazioni o relazioni core

Duplicati:

- non fondere duplicati ora
- prima introdurre prevenzione/alert lato UI
- duplicato esatto → avviso e proposta uso elemento esistente
- duplicato simile → warning non bloccante
- merge duplicati solo in nodo futuro dedicato

Alias:

- alias non implementato ora
- alias non deve usare parent
- alias non deve essere confuso con duplicato
- eventuale alias engine futuro probabilmente richiederà struttura dedicata

Data Hygiene:

- non eseguirla ora
- rimandarla a fine sviluppo core o prima di analisi dati / dashboard / KPI
- ammessa prima solo protezione anti-nuovo-sporco:
  - blocco record senza nome
  - alert duplicato esatto
  - warning elementi simili

STP consolidato:

- guided mode completa subito sarebbe troppo ampia
- Match Engine Advanced / G10A non è il prossimo passo corretto
- cleanup UX/preview resta utile ma meno strategico
- indicazione storica del nodo Data Structure: readiness controllata, successivamente completata; prossimo nodo alla ripresa da confermare

Output del nodo:

- checkpoint temporaneo prodotto
- 05_LOGOS_Database_Schema aggiornato
- 00_PROJECT_Gap_Register aggiornato
- 00_PROJECT_Roadmap aggiornato
- 00_PROJECT_State aggiornato

Documenti aggiornati nel ciclo documentale:

- 05_LOGOS_Database_Schema
- 00_PROJECT_Gap_Register
- 00_PROJECT_Roadmap
- 00_PROJECT_State

Documenti non aggiornati:

- LOGOS_RETOOL_RUNTIME_REAL
- LOGOS_SUPABASE_RUNTIME_REAL
- 01_LOGOS_Input_System
- 02_LOGOS_Match_Engine
- 03_LOGOS_Event_Lifecycle
- 04_LOGOS_Retool_Architecture
- 06_LOGOS_View_Preview_System
- 00_PROJECT_KERNEL_MANIFEST

Motivo:

nessuna modifica runtime, Retool, Supabase, input, matching, lifecycle, preview o schema DB è stata eseguita.

Transizione post nodo Data Structure:

La Readiness indicata nella v30 come passo successivo è stata completata.
Nella fotografia post-Readiness l'Editor Base era candidato, non applicato
né testato. N16 ha successivamente realizzato e collaudato la tranche Base;
N18 e N19 hanno preceduto il consolidamento documentale N20/DOC-01 recepito in questa revisione.

------------------------------------------------
FASE:
------------------------------------------------

STEP 4 — EVENT EDITING (COMPLETATO)
STEP 4.1 — INPUT SYSTEM STABILIZATION (COMPLETATO)
STEP 6.1 — ENGINE BASE / NORMALIZATION LAYER BASE (COMPLETATO)
PREVIEW ALIGNMENT BASE (COMPLETATO)
STEP 6.2 — ENGINE BASE / DURATION NORMALIZATION (COMPLETATO)
STEP 6.3 — ENGINE BASE / TYPE CLASSIFICATION BASE (COMPLETATO)
STEP 6.4 — MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL (COMPLETATO)
UX / CLEANUP MICRO-BATCH POST MATCH ENGINE (COMPLETATO)
LINTING / STATE HELPER CLEANUP (COMPLETATO)
PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL (COMPLETATO)
UX MOBILE COHERENCE PASS (COMPLETATO)
COMMAND INTENT — CREATE PROJECT / ENTITY (COMPLETATO)
UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL (COMPLETATO)
PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER (COMPLETATO)
INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC (COMPLETATO)
INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS (COMPLETATO)
INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION — COMPLETATO
LINTING / RETOOL QUERY SAFETY PASS — COMPLETATO
DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION — COMPLETATO
PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT — COMPLETATO
✔ INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION — CHIUSO COME RESIDUO UX MINORE ACCETTABILE / IN OSSERVAZIONE
✔ BUTTON CONFIRM READINESS ALIGNMENT — COMPLETATO
✔ PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE — COMPLETATO
✔ INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY — COMPLETATO
✔ DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL — COMPLETATO
✔ PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE — COMPLETATO COME READINESS / NESSUNA IMPLEMENTAZIONE

TRANSIZIONE → POST READINESS / PROSSIMO NODO DA CONFERMARE

Nota:

Il nodo Data Structure / Entity Hierarchy è stato completato come nodo decisionale e documentale.

Non ha modificato runtime LOGOS.
Non ha modificato Retool.
Non ha modificato Supabase.
Non ha modificato schema DB.
Non ha modificato parser.
Non ha modificato matching.
Non ha modificato preview.
Non ha modificato save flow.
Non ha modificato payload.

Risultato:

- policy project/entity consolidata
- principio vertical-ready / non vertical-hardcoded consolidato
- type base futuro definito come natura dell’oggetto
- parent classificato come capacità dormiente futura
- metadata classificato come campo strategico guidato
- duplicati da prevenire con alert, non fondere ora
- alias rimandato a modello futuro dedicato
- Data Hygiene rimandata a fine core / pre-analisi dati
- guided mode completa dichiarata troppo ampia come nodo immediato
- Readiness successivamente completata senza modifiche runtime; prossimo nodo alla ripresa da confermare

------------------------------------------------
CQD — VALIDAZIONE STORICA DELLA REVISIONE PRECEDENTE
------------------------------------------------

- documento completo preservato; aggiornati soltanto intestazione, esito documentale, richiamo CQD, obiettivo immediato e storico della revisione
- State v32 e relativi snapshot conservati come storico esplicito; nessuna sintesi sostitutiva dei contenuti precedenti
- conclusione tecnica P6 distinta dallo stato del prodotto e dal recepimento dei candidati di allineamento
- limite dell'intestazione versionata dichiarato senza estendere tacitamente la qualifica del motore
- prossimi nodi di sviluppo non preassegnati; regie e istruzioni nelle tab da riallineare separatamente
- metriche e confronto del candidato completi nel relativo pacchetto; Check/Apply di questa revisione non attestati da questa sezione

------------------------------------------------
IDENTIFICAZIONE PROGETTO
------------------------------------------------

Nome: LOGOS  
Tipo: Event Operating System  

Stack:

Frontend: Retool  
Backend: Supabase  
Logica: Client-side (JavaScript)  
Modello dati: Event Ledger (append-only controllato)  

------------------------------------------------
STATO GENERALE SISTEMA — BASELINE STORICA PRE-HARDENING
------------------------------------------------

Le attestazioni, percentuali e catene sotto descrivono la baseline funzionale
precedente. Il quadro corrente, le guardie DB e i limiti produttivi sono nella
sezione iniziale «Stato corrente» e nella [scheda M05/T2](#m05t2--pass-funzionale-e-consolidamento-pubblicato). Il dettaglio è nei documenti tecnici competenti. La fotografia N21 del 15 novembre resta storica; i collaudi Q2 pertinenti sono del 18–20 novembre 2026, con i limiti dei rispettivi checkpoint. Codice e prove finali sono tracciati in [Retool Runtime Real](../01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md#fotografia-finale-q2--draft-inline-senza-modale). «produzione reale», «DB invariato» e «storage passivo»
non costituiscono attestazioni correnti. I candidati non sono nodi attivati.

Sistema funzionante end-to-end:

INPUT  
→ PARSING  
→ NORMALIZATION  
→ MATCHING  
→ PREVIEW  
→ INSERT / UPDATE  
→ PROCESSING  
→ FEEDBACK

Stato consolidato:

✔ sistema funzionante  
✔ utilizzabile in produzione reale  
✔ comportamento quasi deterministico  
✔ input/parsing stabilizzati  
✔ normalization base completata  
✔ duration normalization completata per ore/minuti certi  
✔ type classification base completata  
✔ matching project/entity unificato a primo livello controllato  
✔ project/entity create suggestion completata a primo livello controllato  
✔ Command Intent create project/entity completato a primo livello controllato  
✔ UX mobile rifinita  
✔ preview/hint migliorati ma ancora ibridi  
✔ label riga valore Sintesi semanticamente allineata a Importo / Durata / Valore  
✔ input_analysis_result consolidato come fonte UI controllata per gli Hidden principali del flow input  
✔ ui_visibility_state riclassificato come residuo tecnico deprecabile / rollback  
✔ linting Retool azzerati  
✔ DB invariato  
✔ Supabase resta storage layer passivo 
✔ Documentation Architecture Audit / Redundancy Reduction completato
✔ fonti canoniche consolidate
✔ Session Boot Matrix consolidata nel Kernel Manifest
✔ regola aggiornamenti futuri consolidata 
✔ G29 analizzato e classificato come residuo UX minore non bloccante
✔ micro-flash input/command transition mantenuto in osservazione
✔ nessuna modifica runtime definitiva mantenuta dopo il nodo G29
✔ G33 Button Confirm Readiness Alignment completato
✔ button_input_confirm.Disabled allineato a project_state/entity_state isAmbiguous
✔ fallback matches.length > 1 rimosso da Disabled
✔ warning match più specifici preservati come non bloccanti dove pertinenti
✔ G22 Project Create Suggestion — Match Present / User Override completato
✔ match presente + suggestion extension gestito con warning mirato non bloccante
✔ Da verificare e Suggerimenti associazione separati 
✔ Input Context Consistency completato
✔ modifica / correggi / cambia gestiti come guide generiche non operative
✔ create flow protetto da eventi impropri su alias generici
✔ edit flow protetto da update_event impropri su command riconosciuti
✔ command create project/entity bloccati funzionalmente durante edit mode
✔ text_edit_mode_notice contestuale su command rilevato in edit mode
✔ button_input_confirm include EDIT MODE COMMAND GUARD locale
✔ input_analysis_result rollbackato alla base stabile dopo test non stabile
✔ Data Structure / Entity Hierarchy — Policy Decision Model completato
✔ policy Project / Entity consolidata su export Supabase reali
✔ LOGOS confermato vertical-ready, non vertical-hardcoded
✔ type / parent / metadata / duplicati / alias / Data Hygiene inquadrati come policy futura controllata

Debiti principali:

⚠ preview ancora layer ibrido, non view pura  
⚠ input_analysis_result non è Input Analysis Model completo  
⚠ ui_visibility_state non ancora eliminato fisicamente  
✔ button_input_confirm.Disabled allineato localmente a isAmbiguous  
⚠ button_input_confirm.Disabled non migrato dentro input_analysis_result  
⚠ save readiness completa non centralizzata  
✔ auto-select confidence / match generico salvabile risolto a primo livello in G22  
⚠ auto-select confidence avanzata / ranking globale non implementati
⚠ Status Semantics Alignment da valutare: badge OK può risultare debole con card Da verificare
⚠ Missing Association Notice Cleanup da valutare: balloon blu “Manca progetto / Manca entità”
✔ data structure / entity hierarchy policy completata
⚠ guided mode project/entity non implementata
⚠ parent / metadata / alias / deduplicazione non ancora operativi  
⚠ output / dashboard / KPI non attivi  
⚠ micro-flash input/command transition residuo non bloccante, da non inseguire fuori nodo dedicato
⚠ residuo UX edit command-like: in edit mode Sintesi / Suggerimenti associazione / Dati evento possono restare visibili con command riconosciuto

Fonte completa:

- SNAPSHOT FUNZIONALE CONSOLIDATO in questo documento per la baseline storica pre-N16; stato corrente nella sezione iniziale «Stato corrente»
- 01_LOGOS_Input_System per input/parser/input_analysis_result
- 02_LOGOS_Match_Engine per matching
- 03_LOGOS_Event_Lifecycle per lifecycle
- 04_LOGOS_Retool_Architecture per componenti/query/Hidden
- 05_LOGOS_Database_Schema per schema DB
- 06_LOGOS_View_Preview_System per preview/hint
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase as-is

------------------------------------------------
SNAPSHOT FUNZIONALE CONSOLIDATO — BASELINE STORICA PRE-N16
------------------------------------------------

La numerazione dei layer sottostante conserva la fotografia precedente;
non include l'Editor N16 né il delta N18. Capacità corrente nella sezione
«Stato corrente»; struttura generale
in 00_FONDAMENTA_PROGETTO/00_PROJECT_System.md e contratto tecnico in 04_LOGOS_Retool_Architecture.md.
Nessun ricalcolo delle percentuali storiche dei singoli layer.

Il sistema LOGOS è stabilizzato su venticinque layer fondamentali.

Layer completati:

1. INPUT RELIABILITY — PARSING
2. MATCHING BASE
3. LABEL QUALITY
4. ENGINE BASE — NORMALIZATION LAYER BASE
5. PREVIEW ALIGNMENT BASE
6. ENGINE BASE — DURATION NORMALIZATION
7. ENGINE BASE — TYPE CLASSIFICATION BASE
8. MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL
9. UX / CLEANUP MICRO-BATCH POST MATCH ENGINE
10. LINTING / STATE HELPER CLEANUP
11. PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
12. UX MOBILE COHERENCE PASS
13. COMMAND INTENT — CREATE PROJECT / ENTITY
14. UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
15. PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
16. INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC
17. INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS
18. INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
19. LINTING / RETOOL QUERY SAFETY PASS
20. DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
21. PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT
22. BUTTON CONFIRM READINESS ALIGNMENT
23. PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE
24. INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
25. DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL

------------------------------------------------
CATENE RUNTIME — SINTESI STORICA PRE-N16, NON INTERPRETATIVA
------------------------------------------------

Catena input / parsing / dati strutturati:

input_home
→ input_raw
→ trigger_parse_debounced
→ parse_input_controlled
→ ui_state.parsed

Fonte canonica:
- 01_LOGOS_Input_System per input flow, parser, normalization, duration normalization, type base e input_analysis_result nel contesto input.
- 04_LOGOS_Retool_Architecture per wiring Retool dei componenti e query coinvolte.

Nota:
il dettaglio completo del parser e delle normalizzazioni non viene duplicato nello State.

---

Catena salvataggio evento:

ui_state.parsed
→ button_input_confirm payload
→ insert_event / update_event
→ Supabase
→ events_new refresh

Fonti canoniche:
- 01_LOGOS_Input_System per origine dei dati salvabili lato input.
- 03_LOGOS_Event_Lifecycle per lifecycle evento, edit, no-op, cancel, WRITTEN / ERROR.
- 05_LOGOS_Database_Schema per struttura DB e campi persistiti.
- LOGOS_SUPABASE_RUNTIME_REAL per comportamento Supabase as-is.

Nota:
button_input_confirm.Disabled e payload sono rimasti separati da input_analysis_result dopo Visibility Migration Completion.

Nota post Input Context Consistency:

button_input_confirm contiene una guard locale aggiuntiva:

EDIT MODE COMMAND GUARD

Scopo:

- bloccare update_event quando edit_mode è attivo e l’input corrente è un command riconosciuto fresco
- non modificare payload
- non modificare Disabled
- non modificare insert_event / update_event
- lasciare attivo edit mode

---

Catena type:

ui_state.parsed.unit
→ select1.value
→ events.type

Fonte canonica:
- 01_LOGOS_Input_System per Type Classification Base.
- 05_LOGOS_Database_Schema per persistenza di events.type.

Regola consolidata:
type attuali = Evento / Tempo / Spesa / Incasso.

---

Catena matching project/entity:

input_raw
→ project_state / entity_state
→ select_project / select_entity
→ events.project_id / events.entity_id

Fonte canonica:
- 02_LOGOS_Match_Engine per project_state / entity_state / matches / count / isAmbiguous / singleMatch / moreSpecificMatches / confirm guard.
- 04_LOGOS_Retool_Architecture per wiring Retool.
- 06_LOGOS_View_Preview_System per hint/highlight collegati alla Sintesi.

Regole consolidate:
- auto-select solo tramite singleMatch
- ambiguità non risolta blocca Conferma
- ambiguità risolta manualmente consente Conferma
- nessun match non blocca il salvataggio
- match generico semplice resta confermabile
- match presente + suggestion extension genera warning G22 non bloccante
- blocco Conferma basato solo su isAmbiguous non risolto

---

Catena project/entity creation:

create_suggestion_state
→ container suggestion
→ input_new_project_name / input_new_entity_name
→ insert_project / insert_entity
→ projects_list / entities_list refresh
→ select_project / select_entity
→ Conferma evento manuale

Fonte canonica:
- 01_LOGOS_Input_System per create_suggestion_state e flow input.
- 04_LOGOS_Retool_Architecture per componenti/query.
- 05_LOGOS_Database_Schema per impatto DB.

Regole consolidate:
- nessuna creazione automatica project/entity
- creazione solo previa conferma utente
- evento non salvato automaticamente dopo creazione project/entity
- select_project / select_entity restano decisione utente finale
- match presente + suggestion extension espone requiresUserOverride
- requiresUserOverride non blocca Conferma e non salva dati

---


Catena Command Intent:

input_home / input_raw
→ command_intent_state
→ container_command_intent
→ btn_command_create_project / btn_command_create_entity / btn_command_go_events
→ insert_project / insert_entity oppure events_new
→ feedback project/entity oppure lista eventi

Fonte canonica:
- 01_LOGOS_Input_System per Command Intent nel contesto input.
- 04_LOGOS_Retool_Architecture per componenti/query Retool.
- 03_LOGOS_Event_Lifecycle per distinzione comando puro / evento ordinario.

Regole consolidate:
- comandi puri non salvano eventi
- “crea progetto...” e “crea entità...” creano risorse solo previa conferma
- “modifica evento” è guida non operativa verso lista eventi
- nessun update_event automatico da - modifica / correggi / cambia sono guide generiche non operative
- in create flow non salvano eventi
- in edit flow non aggiornano eventi
- durante edit mode command create project/entity non creano project/entity
- EDIT MODE COMMAND GUARD blocca command freschi prima di update_event

---

Catena UI readiness / visibility:

input_home / input_raw
→ ui_visibility_mode
→ input_analysis_result
→ Hidden principali flow input

Fonte canonica:
- 01_LOGOS_Input_System per input_analysis_result, raw / selection / effective / readiness.
- 04_LOGOS_Retool_Architecture per Hidden/componenti Retool.
- LOGOS_RETOOL_RUNTIME_REAL per stato runtime as-is.

Regole consolidate:
- input_analysis_result governa gli Hidden principali migrati del flow input
- ui_visibility_state non è più letto da input_analysis_result
- ui_visibility_state resta residuo tecnico deprecabile / rollback
- ui_state.view resta fonte del routing principale app
- button_input_confirm.Disabled resta guard funzionale separata
- button_input_confirm.Disabled legge project_state/entity_state isAmbiguous
- button_input_confirm.Disabled non usa più matches.length > 1 come blocco grezzo

---

Catena preview / hint:

ui_state.parsed
→ project_state / entity_state
→ select / type
→ preview_analysis_state
→ Sintesi

Fonte canonica:
- 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning, label visuali, micro-copy e limiti preview.
- 02_LOGOS_Match_Engine per hint e highlight derivati dal matching.
- 01_LOGOS_Input_System per dati parsati consumati dalla preview.

Regole consolidate:
- preview non salva
- preview non valida evento
- preview non è fonte del payload
- preview resta layer ibrido, non view pura
- riga valore Sintesi allineata semanticamente:
  - euro → Importo
  - ore/minuti → Durata
  - fallback → Valore
- Da verificare segnala il rischio decisionale nei casi G22
- Suggerimenti associazione propone l’azione disponibile

------------------------------------------------
RISULTATI FUNZIONALI CONSOLIDATI
------------------------------------------------

Sistema:

✔ funzionante end-to-end
✔ utilizzabile in produzione reale
✔ input/parsing stabilizzati
✔ normalizzazione amount/unit implementata
✔ durate certe ore/minuti normalizzate in minuti
✔ type classification base implementata
✔ matching project/entity unificato a primo livello controllato
✔ project/entity creation controllata implementata
✔ Command Intent create project/entity implementato
✔ UI mobile rifinita
✔ feedback temporaneo stabilizzato
✔ input_analysis_result consolidato come fonte UI controllata per gli Hidden principali del flow input
✔ linting Retool azzerati
✔ query legacy typing_state / handle_event_success eliminate
✔ DB invariato
✔ parser/matching/save flow preservati dopo gli ultimi nodi
✔ label “Importo” su durata risolta
✔ riga valore della Sintesi semanticamente coerente con unità rilevata
✔ button_input_confirm.Disabled allineato alla fonte interpretata isAmbiguous
✔ G22 match presente + suggestion extension completato
✔ warning “Associazione progetto/entità da controllare” introdotto
✔ warning “progetti più specifici” / “entità più specifiche” non usati più come segnale principale nei casi G22
✔ suggestion ignorata resta non bloccante
✔ modifica / correggi / cambia non creano più eventi ordinari
✔ command riconosciuti durante edit mode non diventano update_event
✔ crea progetto / crea entità durante edit mode non creano record strutturali
✔ notice edit mode contestuale su command rilevato
✔ input_analysis_result preservato stabile

------------------------------------------------
DEBITI TECNICI / FUNZIONALI RESIDUI
------------------------------------------------

Input / parsing:

- date relative non implementate
- giorni/settimane non convertiti automaticamente
- parole numeriche tipo “due ore” non supportate
- forme colloquiali tipo “un paio d’ore” non supportate

Fonte canonica:
- 01_LOGOS_Input_System

---

Matching / entity structure:

- fuzzy matching non implementato
- alias system non implementato
- policy data structure / entity hierarchy completata a livello decisionale
- Correlazioni D-M05-02, D-M05-05 e D-M05-06: contratto qualificato e SQL R03 installato in T2. Draft ibrida R01/R02 verificata nel perimetro UAT. Consolidamento documentale pubblicato e verificato. D-M05-03 ha superato R01 in T3. T4 riusa i ruoli Project–Entity per D-M05-04 senza cambiare la gerarchia monogenitore. Le gerarchie stabili D-M05-01 sono operative nel perimetro T1, con SQL installato e interfaccia nella Draft.
- guided mode project/entity non implementata
- deduplicazione avanzata non implementata
- select options non filtrate in caso di ambiguità
- policy match presente + suggestion extension risolta a primo livello in G22
- auto-select confidence avanzata / ranking globale ancora non implementati

Fonte canonica:
- 02_LOGOS_Match_Engine
- 05_LOGOS_Database_Schema
- 00_PROJECT_Gap_Register per stato dei gap futuri

---

Preview / hint:

- preview ancora layer ibrido
- “Da verificare” ancora embedded nella Sintesi
- micro-azioni Cambia / Scegli non cliccabili
- label “Importo” su durata risolta tramite micro-copy semantica della riga valore
- badge OK / status Sintesi da riallineare semanticamente
- balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
- residui grafici/mobile polish da trattare in nodi UX dedicati o sessioni brevi

Fonte canonica:
- 06_LOGOS_View_Preview_System

---

Input analysis / UI readiness:

- input_analysis_result non è Input Analysis Model completo
- ui_visibility_state resta residuo tecnico deprecabile
- cleanup obsolete UI guards / query reduction non ancora eseguito
- save readiness completa non centralizzata
- button_input_confirm.Disabled non migrato dentro input_analysis_result
- button_input_confirm.Disabled allineato localmente a isAmbiguous

Fonte canonica:
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

Command Intent:

- Command Intent implementato solo a primo livello controllato
- engine intent globale non implementato
- alias generici modifica / correggi / cambia implementati solo come guide non operative
- non esiste alias system globale
- fuzzy / typo command recognition non implementati
- “modifica progetto” non gestito come command strutturale
- non apre edit flow automatici
- residuo UX edit command-like accettato: Sintesi / Suggerimenti / Dati evento possono restare visibili in edit mode con command riconosciuto

Fonte canonica:
- 01_LOGOS_Input_System
- 03_LOGOS_Event_Lifecycle

---

DB / Supabase:

- DB passivo
- nessun versioning modifiche
- payload non utilizzato
- dati storici non retro-normalizzati
- nessun audit trail dedicato

Fonte canonica:
- 05_LOGOS_Database_Schema
- LOGOS_SUPABASE_RUNTIME_REAL

---

Output / Dashboard:

- Dashboard predisposta ma non implementata
- KPI/reportistica non attivi
- output non anticipato

Fonte canonica:
- 00_PROJECT_Roadmap
- 00_PROJECT_Gap_Register

------------------------------------------------
UI ARCHITECTURE — SINTESI
------------------------------------------------

LOGOS resta una Single Page App in Retool.

Container principali:

- container_home
- container_input
- container_feedback
- container_events_list
- container_app_nav / navigation dock

Routing principale:

ui_state.view

Visibility interna flow input:

input_analysis_result

Latch visivo empty / event / command:

ui_visibility_mode

Residuo tecnico deprecabile:

ui_visibility_state

Regole consolidate:

- ui_state.view governa Home / Feedback / Events List
- input_analysis_result governa gli Hidden principali migrati del flow input
- ui_visibility_state non è più fonte primaria degli Hidden principali migrati
- ui_visibility_state non va eliminato fuori da cleanup dedicato
- button_input_confirm.Disabled resta separato
- button_input_confirm.Disabled è allineato localmente a isAmbiguous
- button_input_confirm payload resta invariato

Fonte canonica:
- 04_LOGOS_Retool_Architecture per componenti, query, Hidden e wiring Retool.
- 01_LOGOS_Input_System per input_analysis_result.
- LOGOS_RETOOL_RUNTIME_REAL per runtime reale as-is.

------------------------------------------------
STATO LAYER SISTEMA — INDICATORI STORICI, NON CORE GLOBAL COMPLETION
------------------------------------------------

Layer 1 — Input: ~99%
Layer Command Intent: ~78%
Layer 2 — Matching / Suggestion: ~94%
Layer 3 — View / Preview: ~96%
Layer HINT SYSTEM: ~94%
Layer UX Mobile: ~96%
Layer UI Readiness / Visibility: ~95% — G33 completato, residuo micro-flash G29 e residuo edit command-like in osservazione
Layer Input Analysis / Composition: ~69% — preservato stabile, non esteso nel nodo Input Context Consistency
Layer 4 — Data Structure: ~40% — policy decision model completato, implementazione guided mode non attiva
Layer 4 — Engine: ~48%
Layer 6 — Output: 0%

---

STATO COMPLESSIVO STORICO (PERIMETRO PRECEDENTE):

~95%

Non usare il ~95% come valore di LOGOS Core Global Completion. DA BASELINARE era il riferimento della fotografia precedente; N16/A4 aveva conservato Core v1.0 al 35%; La fotografia N18 conservava il 35% e M04 PARZIALE. La misura corrente è riportata in apertura.

------------------------------------------------
FASE DELLA FOTOGRAFIA STORICA PRE-N16
------------------------------------------------

✔ INPUT RELIABILITY — COMPLETATA  
✔ MATCHING BASE — COMPLETATO  
✔ LABEL QUALITY — COMPLETATO  
✔ EVENT EDITING — COMPLETATO  
✔ INPUT SYSTEM STABILIZATION — COMPLETATA  
✔ ENGINE BASE — NORMALIZATION LAYER BASE — COMPLETATO  
✔ PREVIEW ALIGNMENT BASE — COMPLETATO  
✔ ENGINE BASE — DURATION NORMALIZATION — COMPLETATO  
✔ ENGINE BASE — TYPE CLASSIFICATION BASE — COMPLETATO  
✔ MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL — COMPLETATO 
✔ UX / CLEANUP MICRO-BATCH POST MATCH ENGINE — COMPLETATO 
✔ LINTING / STATE HELPER CLEANUP — COMPLETATO
✔ PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL — COMPLETATO
✔ UX MOBILE COHERENCE PASS — COMPLETATO
✔ COMMAND INTENT — CREATE PROJECT / ENTITY — COMPLETATO
✔ UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL — COMPLETATO
✔ PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER — COMPLETATO
✔ INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC — COMPLETATO
✔ INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS — COMPLETATO
✔ INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION — COMPLETATO
✔ LINTING / RETOOL QUERY SAFETY PASS — COMPLETATO
✔ DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION — COMPLETATO
✔ PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT — COMPLETATO
✔ INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION — CHIUSO COME RESIDUO UX MINORE ACCETTABILE / IN OSSERVAZIONE
✔ BUTTON CONFIRM READINESS ALIGNMENT — COMPLETATO
✔ PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE — COMPLETATO
✔ INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY — COMPLETATO
✔ DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL — COMPLETATO
✔ PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE — COMPLETATO COME READINESS / NESSUNA IMPLEMENTAZIONE

---

TRANSIZIONE:

→ POST READINESS / PROSSIMO NODO DA DEFINIRE E CONFERMARE

Nota:

le precedenti transizioni documentali post Input Analysis Result,
Visibility Migration e Linting Safety Pass sono state completate e consolidate
nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION.

------------------------------------------------
OBIETTIVO IMMEDIATO
------------------------------------------------

Completare il consolidamento documentale M05 con approvazione, backup e copia personali, review a video in VS Code e verifica assistita. Pubblicazione manuale e rebind restano da verificare. Nessun nuovo nodo attivato. Publish Retool separato.

------------------------------------------------
NOTE STRATEGICHE
------------------------------------------------

Il sistema:

✔ è funzionale  
✔ è utilizzabile  
✔ è estendibile  
✔ ha una prima base engine reale  
⚠ non è ancora stabile architetturalmente in tutti i layer  

---

DIREZIONE STRATEGICA CONFERMATA:

LOGOS mantiene l’obiettivo di essere un sistema espandibile a blocchi,
fondato su un Core Event System centrale.

Il core attuale è:

input libero
→ interpretazione controllata
→ project / entity / type / amount / date
→ evento normalizzato
→ ledger eventi
→ viste / moduli / dashboard futuri

Le istanze ASPRI / ADEXIMA / MaurizioLab restano derivate future del core,
non nodi da anticipare ora.

Regola anti-deriva:

Non aprire moduli verticali specifici prima che il Core Event System sia consolidato.

Esempi di moduli da NON anticipare ora:

- dashboard ASPRI
- CRM ADEXIMA
- gestione MaurizioLab
- moduli animali / allevamento
- moduli fatture / preventivi
- moduli clienti avanzati

Sequenza corretta futura:

1. consolidare cuore eventi
2. consolidare gestione project/entity
3. introdurre command intent guidato ✔
4. UX mobile base rifinita e completata ✔
5. consolidare preview / hint / input analysis
4.1 visibility migration degli Hidden principali completata
4.2 consolidare preview / label / hint residui
4.3 semplificare architettura documentale per ridurre ridondanza senza perdere ricostruibilità
1. introdurre data structure / logiche avanzate
2. solo dopo aprire viste, dashboard operative, istanze o moduli verticali

---

La label è:

→ layer derivato  
→ non persistito  
→ base utile per evoluzione preview / engine  
→ ancora embedded nella preview  

---

Priorità aggiornata:

1. input reliability ✔
2. label quality ✔
3. normalization layer base ✔
4. preview alignment ✔
4. duration normalization ✔
6. type classification base ✔
7. match engine unification first controlled level ✔
8. UX / cleanup post match engine ✔
9. linting / state helper cleanup ✔
10. project/entity create suggestion ✔
11. UX mobile coherence pass ✔
12. command intent create project/entity ✔
13. UI readiness / visibility aggregator ✔
14. preview analysis state ✔
14. input analysis result controlled layers ✔
16. input analysis result visibility migration ✔
17. linting / Retool query safety pass ✔
18. documentation architecture audit / redundancy reduction ✔
19. preview / event data label semantic alignment ✔
20. input flow / transition micro-flash stabilization ✔
21. button confirm readiness alignment ✔
22. project create suggestion / match present / user override ✔
23. input context consistency — edit / suggestion / command boundary ✔
24. data structure / entity hierarchy — policy decision model ✔
25. project / entity guided mode — readiness & minimum scope ✔ (decisionale, runtime invariato)
26. project / entity editor base — name + type + duplicate alert (tranche Base realizzata e collaudata in N16: A1 PASS, A2 PASS circoscritto, A3 PASS; consolidamento A4 pubblicato il 2 novembre 2026; evoluzioni rinviate senza nuovi nodi impliciti)
27. preview model / hint state consolidation
28. input analysis model completo / single interpretation layer avanzato
29. economic direction advanced
30. output      

---

Il sistema attuale è:

✔ UX-driven  
✔ safe  
✔ non decisionale  
✔ progressivamente normalizzato  

---

BACKLOG DI RIFERIMENTO — PRIORITÀ ALLA RIPRESA DA CONFERMARE:

1. Project / Entity Guided Mode — Readiness & Minimum Scope: completato, non più lavoro futuro
2. Project / Entity Editor Base — Name + Type + Duplicate Alert: tranche Base realizzata e collaudata in N16; A4 documentale pubblicato il 2 novembre 2026, evoluzioni successive rinviate
3. Preview / status / hint cleanup se necessario
4. input analysis model / single interpretation layer avanzato
5. economic direction advanced
6. duration advanced — giorni / settimane
7. dashboard / KPI base

Nota strategica post UI Readiness:

Il checkpoint INPUT RENDERING STABILITY / PRIORITY REVIEW ha confermato che LOGOS può tendere in futuro
a un Input Analysis Result / Single Interpretation Layer, ma non come implementazione immediata.

Nel nodo appena completato è stato implementato solo il livello ammesso:
un aggregatore UI/readiness e un latch di visibilità, senza introdurre fonte unica interpretativa,
senza sostituire parser/matching/command/suggestion e senza creare un Event Interpretation Engine.

Direzione futura:

- Livello 1 completato: UI Readiness / Visibility Aggregator
- Livello 2 futuro: Input Analysis Result / Single Interpretation Layer
- Livello 3 futuro avanzato: Event Interpretation Engine / Multi-source Input

Nota strategica post Input Analysis Result:

LOGOS non deve evolvere verso un mega-motore monolitico.

La direzione corretta è:

- moduli specializzati che calcolano:
  - parsing
  - matching
  - suggestion
  - command
  - preview hint/status
  - save flow

- input_analysis_result che compone:
  - raw state
  - selection state
  - effective state
  - readiness UI

- UI che legge progressivamente una verità operativa coerente

Obiettivo:

massimo controllo,
massima flessibilità,
riduzione delle verità parallele,
senza eliminare i moduli specializzati che funzionano.

Nota strategica post Visibility Migration Completion:

La migrazione visibility degli Hidden principali è stata completata senza trasformare input_analysis_result in motore monolitico.

Stato consolidato:

- moduli specializzati continuano a calcolare
- input_analysis_result compone
- UI legge contratti più stabili
- ui_state.view governa il routing principale app
- ui_visibility_mode resta latch leggero
- ui_visibility_state resta residuo tecnico deprecabile

Regola:

Non migrare tutto dentro input_analysis_result.
Usare input_analysis_result per composizione/readiness/visibility,
non per sostituire parser, matching, suggestion, command, preview hint o save flow.

Nota strategica post Documentation Architecture Audit:

Il nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION è completato.

Decisione consolidata:

- una logica fondamentale deve essere completa in un solo documento canonico
- gli altri documenti devono richiamarla esplicitamente
- i documenti core devono restare leggeri e ricostruibili
- lo State non deve duplicare implementazioni lunghe
- la Roadmap non deve duplicare dettagli tecnici estesi
- il Gap Register non deve diventare diario operativo completo
- LOGOS_RETOOL_RUNTIME_REAL va normalizzato per ultimo

Pacchetti completati:

- Pacchetto A completato come allineamento, non riduzione
- Pacchetto B completato sui documenti core governance
- Pacchetto C completato sui documenti tecnici canonici
- Pacchetto D completato su LOGOS_RETOOL_RUNTIME_REAL
- Kernel Manifest aggiornato
- stress test documentale finale completato

------------------------------------------------
NEXT NODES CANDIDATI
------------------------------------------------

Elenco di riferimento del backlog; non determina il prossimo nodo alla ripresa.

1. PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE

Stato:
COMPLETATO COME READINESS DECISIONALE — NON DA RIAPRIRE COME CANDIDATO.

Esito: GO per Editor Base limitato; NO-GO guided event mode completa; runtime invariato nel nodo.

---

2. PROJECT / ENTITY EDITOR BASE — NAME + TYPE + DUPLICATE ALERT

Stato:
TRANCHE BASE REALIZZATA E COLLAUDATA IN N16; CONSOLIDAMENTO A4 PUBBLICATO IL 2 NOVEMBRE 2026.
A1 PASS, A2 PASS circoscritto con limite concorrente non atomico accettato, A3 PASS 8/8.
La precedente candidatura post-Readiness è superata per questa tranche; non va riaperta.

Scopo storico emerso dalla Readiness, ora coperto dalla tranche Base N16:
- completare in modo limitato l'editor project/entity esistente
- preservare gestione name e alert/protezione duplicato esatto già presenti
- gestire type con chiavi tecniche DB e label italiane

Fuori scope della tranche Base: parent, metadata avanzato, alias, merge, fuzzy/G10A, Data Hygiene, guided event mode completa, dashboard/KPI/output e verticalizzazioni. Gestione modificabile dello Stato, politica generale sui NULL storici, inattivi, Altre opzioni e altre evoluzioni restano rinviati; il default ACTIVE per i nuovi Project/Entity è invece implementato nei quattro percorsi N18. Nessun ulteriore nodo è implicitamente approvato.

L'apertura della vecchia chat, precedente a N16, non costituiva implementazione. Le prove della tranche realizzata sono i checkpoint N16, non i comandi storici; nessun loro recupero automatico è autorizzato.

---

3. STATUS SEMANTICS ALIGNMENT

Scopo:

- riallineare il badge OK / Verifica / Attenzione della Sintesi
- evitare che la Sintesi mostri OK quando è presente una card Da verificare significativa
- non modificare save flow
- non modificare button_input_confirm.Disabled
- non trasformare warning non bloccanti in blocchi
- mantenere distinzione tra stato visuale e readiness funzionale

Nota:

resta candidato valido, ma non è più la priorità strategica principale dopo il nodo Data Structure.

---

4. PREVIEW / MISSING ASSOCIATION NOTICE CLEANUP

Scopo:

- rivalutare il balloon blu “Manca progetto / Manca entità”
- verificare se resta utile nella Sintesi o se crea ridondanza con Suggerimenti associazione
- mantenere distinta la notice informativa dalla suggestion operativa
- migliorare UX mobile senza alterare logica di salvataggio

---

5. PREVIEW MODEL / HINT STATE CONSOLIDATION

Scopo:

- ridurre ulteriormente la natura ibrida della Sintesi
- consolidare preview_analysis_state come fonte hint/status
- separare meglio hint bloccanti / warning informativi / suggerimenti
- valutare se “Da verificare” debba diventare blocco autonomo

---

6. MATCH ENGINE — MORE SPECIFIC MATCH POLICY / G10A ADVANCED

Stato:

NON PRIORITARIO IMMEDIATO

Scopo:

- aprire solo per evoluzione ampia reale
- ranking globale
- fuzzy matching
- alias
- uso delle relazioni nel matching avanzato
- deduplicazione
- confidence score strutturale

Vincoli:

- non necessario per il caso “20 euro villa sierri”
- non anticipare se il nodo guided mode richiede solo alert duplicati o type base
- non usare G10A per problemi di micro-copy, status preview o residui edit command-like

---

7. ECONOMIC DIRECTION ADVANCED

Scopo:

- valutare amount firmato
- valutare direction field
- valutare regole contabili per Spesa/Incasso

Vincoli:

- non attivo finché data quality e data structure non sono sufficienti

---

8. DURATION ADVANCED — GIORNI / SETTIMANE

Scopo:

- decidere conversione giorni/settimane
- valutare giornata lavorativa
- valutare mezza giornata
- evitare conversioni automatiche ambigue

---

9. CLEANUP OBSOLETE UI GUARDS / QUERY REDUCTION

Scopo:

- valutare eliminazione ui_visibility_state
- rimuovere guardie duplicate ormai sostituite da input_analysis_result
- eliminare componenti/query obsolete solo dopo stabilità documentata

---

10. AZIONI RAPIDE OPERATIVE

Scopo:

- rendere operative le Azioni rapide oggi solo predisposte
- collegarle a flow già stabili
- evitare scorciatoie che bypassino input_analysis_result, parser, matching o conferma utente

---

11. DASHBOARD BASE

Scopo:

- qualificare la Dashboard Base sulle proiezioni affidabili secondo il [gate BI della Roadmap](00_PROJECT_Roadmap.md#gate-bi-prima-delle-istanze)

------------------------------------------------

1. STATUS SEMANTICS ALIGNMENT

Scopo:

- riallineare il badge OK / Verifica / Attenzione della Sintesi
- evitare che la Sintesi mostri OK quando è presente una card Da verificare significativa
- non modificare save flow
- non modificare button_input_confirm.Disabled
- non trasformare warning non bloccanti in blocchi
- mantenere distinzione tra stato visuale e readiness funzionale

Vincoli:

- nodo Preview/Status dedicato
- nessuna modifica DB
- nessuna modifica payload
- nessuna modifica matching
- nessuna modifica G22
- nessuna anticipazione Input Analysis Model completo

---

2. PREVIEW / MISSING ASSOCIATION NOTICE CLEANUP

Scopo:

- rivalutare il balloon blu “Manca progetto / Manca entità”
- verificare se resta utile nella Sintesi o se crea ridondanza con Suggerimenti associazione
- mantenere distinta la notice informativa dalla suggestion operativa
- migliorare UX mobile senza alterare logica di salvataggio

Vincoli:

- nodo Preview/UX dedicato
- nessuna modifica DB
- nessuna modifica payload
- nessuna modifica save flow
- nessuna modifica create_suggestion_state salvo necessità esplicita

---

3. MATCH ENGINE — MORE SPECIFIC MATCH POLICY / G10A ADVANCED

Scopo:

- mantenere G10A come nodo futuro solo per casi realmente avanzati
- valutare ranking globale, fuzzy matching, alias, uso delle relazioni nel matching, deduplicazione o confidence score strutturale
- non riaprire G22 salvo regressione reale

Vincoli:

- non necessario per il caso “20 euro villa sierri”
- non anticipare se i residui sono solo preview/status/micro-copy
- evitare loop con select contextual filtering o Input Analysis Model

---

4. PREVIEW MODEL / HINT STATE CONSOLIDATION

Scopo:

- ridurre ulteriormente la natura ibrida della Sintesi
- consolidare preview_analysis_state come fonte hint/status
- separare meglio hint bloccanti / warning informativi / suggerimenti
- valutare se “Da verificare” debba diventare blocco autonomo
- preparare la Sintesi come view più pura

---

5. CLEANUP OBSOLETE UI GUARDS / QUERY REDUCTION

Scopo:

- valutare eliminazione ui_visibility_state
- rimuovere guardie duplicate ormai sostituite da input_analysis_result
- eliminare componenti/query obsolete solo dopo stabilità documentata
- non modificare parser/matching/save flow
- non fare cleanup prima della conclusione documentale

---

6. COMMAND INTENT — ADVANCED GUIDANCE / ALIAS SYSTEM FUTURE

Stato:

NON PRIORITARIO IMMEDIATO

Motivo:

la parte minima sugli alias generici modifica / correggi / cambia è stata risolta nel nodo Input Context Consistency.

Resta fuori scope:

- alias system globale
- fuzzy / typo command recognition
- “modifica progetto” come command strutturale
- command intent avanzato
- guidance UI più pulita in edit mode tramite Hidden/input_analysis_result dedicati

Vincoli:

- non riaprire il nodo appena completato salvo regressione reale
- non trasformare il residuo UX edit command-like in refactor input_analysis_result fuori nodo dedicato

---

7. DATA STRUCTURE / ENTITY HIERARCHY

Scopo:

- riusare le correlazioni P1-02 accettate con M05. Restano autonomi il metadata guidato e le omonimie concorrenti di G11
- valutare alias
- valutare deduplicazione
- distinguere le partecipazioni Project–Entity disponibili dalle ulteriori regole settoriali delle future istanze
- non introdurre prima di nodo dedicato

---

8. ECONOMIC DIRECTION ADVANCED

Scopo:

- valutare amount firmato
- valutare direction field
- valutare regole contabili per Spesa/Incasso
- non attivo finché matching/data quality/report readiness non saranno stabilizzati

---

9. DURATION ADVANCED — GIORNI / SETTIMANE

Scopo:

- decidere conversione giorni/settimane
- valutare giornata lavorativa
- valutare mezza giornata
- evitare conversioni automatiche ambigue

---

10. SUGGESTION CREATE VS EDIT CONSISTENCY

Scopo:

- verificare differenze suggestion tra create flow e edit flow
- chiarire quando create_suggestion_state deve produrre contenuti operativi in edit mode
- mantenere distinta la notice “Manca progetto/entità” dalla suggestion operativa

---

11. AZIONI RAPIDE OPERATIVE

Scopo:

- rendere operative le Azioni rapide oggi solo predisposte
- collegarle a flow già stabili
- evitare scorciatoie che bypassino input_analysis_result, parser, matching o conferma utente

---

12. DASHBOARD BASE

Scopo:

- qualificare la Dashboard Base sulle proiezioni affidabili secondo il [gate BI della Roadmap](00_PROJECT_Roadmap.md#gate-bi-prima-delle-istanze)

---

INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION

Stato:

CHIUSO COME RESIDUO UX MINORE ACCETTABILE / IN OSSERVAZIONE

Nota:

Il flash/riga container_input durante transizioni input / command / empty è stato analizzato.
Non è bloccante.
Non genera errori console.
Non modifica dati.
Non impatta parser, matching, payload, save flow o DB.
Non va riaperto salvo peggioramento UX evidente o refactor dedicato della visibility/rendering.

------------------------------------------------
BUTTON CONFIRM READINESS ALIGNMENT
------------------------------------------------

Stato:

COMPLETATO

Nota:

Il nodo G33 ha aggiornato button_input_confirm.Disabled.
La modifica è locale, reversibile e testata.
Il bottone Conferma resta separato da input_analysis_result per la readiness funzionale.
Il payload e il save flow restano invariati.

Disabled ora blocca solo:

- input_raw vuoto
- project_state.data?.isAmbiguous = true senza select_project
- entity_state.data?.isAmbiguous = true senza select_entity

Warning informativi e match più specifici non sono stati trasformati in blocchi.

------------------------------------------------
PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE
------------------------------------------------

Stato:

COMPLETATO

Nota:

Nota temporale: il resoconto G22 seguente conserva gli esempi originari. Il raccordo corrente N19 in apertura registra R1 risolto secondo Work; contratto tecnico e avvisi correnti nella madre Preview.

Il nodo G22 ha introdotto una policy locale per il caso match presente + suggestion extension.

Esempio:

20 euro villa sierri
→ select_project = Villa
→ suggestion: possibile nuovo progetto Villa Sierri

Comportamento consolidato:

- select_project resta valorizzata
- Conferma resta attiva
- Da verificare mostra:
  Associazione progetto da controllare
  Villa selezionato · testo letto: Villa Sierri
- Suggerimenti associazione mostra:
  Possibile nuovo progetto: Villa Sierri

Caso entity simmetrico:

20 euro mario giordano
→ select_entity = Mario
→ suggestion: possibile nuova entità Mario Giordano

Comportamento consolidato:

- select_entity resta valorizzata
- Conferma resta attiva
- Da verificare mostra:
  Associazione entità da controllare
  Mario selezionata · testo letto: Mario Giordano
- Suggerimenti associazione mostra:
  Possibile nuova entità: Mario Giordano

Il nodo non modifica:

- button_input_confirm.Disabled
- payload
- insert_event / update_event
- save flow
- DB
- Supabase

G10A non è necessario per questo caso.

------------------------------------------------
INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
------------------------------------------------

Stato:

COMPLETATO

Nota:

Il nodo ha stabilizzato a primo livello il confine tra input evento, Command Intent ed edit flow.

Comportamento consolidato:

- modifica / correggi / cambia sono guide generiche non operative
- in create flow non creano eventi
- in create flow non mostrano Conferma evento
- in edit flow non aggiornano eventi
- command create project/entity non crea project/entity durante edit mode
- command riconosciuti durante edit mode vengono bloccati da button_input_confirm
- text_edit_mode_notice mostra guidance contestuale
- input_analysis_result resta alla base stabile

Il nodo non modifica:

- payload
- insert_event / update_event
- button_input_confirm.Disabled
- DB
- Supabase
- Match Engine
- G22

Residuo UX:

in edit mode Sintesi / Suggerimenti associazione / Dati evento possono restare visibili con command riconosciuto.

Decisione:

residuo accettato perché il blocco funzionale impedisce update_event e creazioni improprie.

------------------------------------------------
CHANGELOG
------------------------------------------------

v39 — 2026-11-02

- preparato raccordo documentale N16: R03 e A1 persistenza Nome/Tipologia PASS LIVE storico, A2 protezioni PASS circoscritto, A3 UX desktop/mobile PASS 8/8 manuale
- registrato limite non atomico delle omonimie concorrenti accettato, senza dichiararlo protezione verificata; preservati residui stato/UX
- mantenuto Core Completion v1.0 35% → 35% e M04 PARZIALE; A4 review/copia/pubblicazione pendenti

v38 — 2026-10-28

- registrato PASS tecnico trasferito del nodo 14 e completamento della sola tranche referenziale P1-01
- distinti consolidamento documentale proposto, applicazione, verifica e pubblicazione ancora pendenti
- misura baseline v1.0 invariata 35% → 35%; M04 PARZIALE, CF-02/VF-02 solo componente referenziale
- conservati residui G11/Editor Base/duplicati, snapshot storici e prove valide; nessun nuovo test live

v37 — 2026-10-28

- preparato lo stato della baseline v1.0 approvata nel nodo 13: 15 milestone, 100 punti
- prima misurazione candidata 35%, basata su 6 PASS storici circoscritti
- distinti 65 punti residui non conteggiati: parziali, mancanti e non determinabili
- valore ufficiale DA BASELINARE fino a verifica delle postimage e pubblicazione manuale
- nessun nuovo test live, nessuna implementazione o attivazione di P1-01/Editor Base

v36 — 2026-10-28

- raccordato il contratto funzionale v1.0 pubblicato e introdotto il valore
  corrente LOGOS Core Global Completion: DA BASELINARE
- distinti indicatori storici, prove riutilizzabili e futura baseline approvata
- richiamato il report obbligatorio dei checkpoint conclusivi di sviluppo
- nodo 12 documentale aperto; nessuna propria applicazione/pubblicazione attestata

v35 — 2026-10-28

- allineati stato corrente, architettura approvata e limiti post-hardening 07/08/09
- contratto dati candidato distinto da approvazione, implementazione e collaudo
- preservati backlog, snapshot storici e checkpoint Fonti Canoniche; nessuna release
- questa voce non attesta la propria applicazione o pubblicazione

v01 — 2026-04-01  
documento iniziale  

v02 — 2026-04-02  
parsing retrofit  

v03 — 2026-04-03  
matching retrofit  

v04 — 2026-04-03  
fix insert pipeline  

v04 — 2026-04-04  
introduzione label layer  
implementazione label pipeline  
miglioramento UX hint  
riduzione variabilità descrizioni  

v06 — 2026-04-09  
refinement UX hint  
introduzione multi-hint  
introduzione gerarchia visiva  
emersione criticità matching duplicato  

v07 — 2026-04-22  
introduzione event editing  
implementazione update_event  
introduzione updated_at  

v08 — 2026-04-23  
stabilizzazione UI state  
fix feedback flow  
ordinamento eventi per updated_at  
identificazione loop reattivo  
allineamento stato sistema reale  

v09 — 2026-04-24  
introduzione parse_input_controlled  
introduzione debounce parsing  
eliminazione loop reattivo  
unificazione parsing (single source of truth)  
fix edit mode (trigger parse)  
stabilizzazione UI state  
eliminazione flash feedback  
ottimizzazione UX async save  

v10 — 2026-04-30  
completamento ENGINE BASE — NORMALIZATION LAYER BASE  
stabilizzazione ui_state.parsed  
normalizzazione amount formato italiano  
normalizzazione unit base  
supporto unità compatte testuali  
rimozione amount senza unità  
rimozione parsing legacy da button_input_confirm  
validazione insert con dati normalizzati  
validazione update con dati normalizzati  
fix refresh lista eventi dopo update  
aggiornamento stato Engine da 0% a 14%  
apertura transizione verso Preview Alignment Base  

v11 — 2026-04-30  
completamento PREVIEW ALIGNMENT BASE  
formattazione italiana amount in preview  
introduzione formatAmountIT  
introduzione formatUnitIT  
euro visualizzato con due decimali  
grouping migliaia visuale  
ore/minuti visualizzati coerentemente  
singolare/plurale unit gestito  
label cleaning preview aggiornato  
rimozione amount/unit dalla label migliorata  
risolto bug "minuti" → "uti"  
separatore data/label uniformato  
introduzione previewStopTokens  
highlight unit-safe  
nessuna modifica a parser, DB, matching o save flow  
transizione verso STEP 6.2 — DURATION NORMALIZATION 

v12 — 2026-04-30  
completamento ENGINE BASE — DURATION NORMALIZATION  
definita unità canonica durata in minuti  
durate certe ore/minuti convertite in minuti  
1 ora → 60 minuti  
1,4 ore → 90 minuti  
1 ora e 14 minuti → 74 minuti  
2h30 → 140 minuti  
2 ore 30 → 140 minuti  
aggiornato parse_input_controlled  
aggiornata preview durata con forma umana  
aggiunto hint “Normalizzato: X minuti”  
aggiunto hint durata ambigua per giorni/settimane  
giorni/settimane non convertiti automaticamente  
raw_input preservato  
nessuna modifica DB  
nessuna modifica button_input_confirm  
nessuna modifica insert_event/update_event  
nessuna modifica matching  
nessuna type classification  
insert/update validati runtime con amount/unit normalizzati  
transizione verso STEP 6.3 — TYPE CLASSIFICATION BASE  

v13 — 2026-04-01  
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
matching non unificato confermato come prossimo nodo logico  
transizione verso STEP 6.4 — MATCH ENGINE UNIFICATION  

v14 — 2026-04-02  
completamento MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL  
project_state aggiornato come fonte minima matching project  
entity_state aggiornato come fonte minima matching entity  
aggiunti output matches / count / hasMatch / isAmbiguous / singleMatch / moreSpecificMatches / hasMoreSpecificMatches  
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
bug €400 nella label preview risolto  
linting project_state/entity_state ripuliti  
linting residui edit_mode/editing_event mantenuti come nodo futuro  
nessuna modifica DB  
nessuna modifica parser  
nessuna modifica type classification  
nessuna modifica duration normalization  
nessun output/KPI anticipato  
transizione verso NEXT NODE da definire in Roadmap

v14 — 2026-04-02  
completamento UX / CLEANUP MICRO-BATCH POST MATCH ENGINE  
aggiunto btn_cancel_edit in edit mode  
Annulla modifica resetta edit_mode / editing_event / input / select / ui_state.parsed  
Annulla torna alla lista eventi senza update_event  
rafforzato btn_edit per evitare doppia visibilità input/lista  
aggiunta barra ricerca lista eventi  
filtro client-side su raw_input / type / status / project / entity  
nessuna modifica a events_new  
corretta label creato/modificato nella lista eventi  
normalizzazione robusta created_at / updated_at  
marcatore leggero per eventi modificati  
aggiunto no-op edit guard in button_input_confirm  
edit senza modifiche reali non esegue update_event  
updated_at non cambia su conferma senza modifiche  
amount / unit / event_date esclusi dal confronto no-op perché derivati dal parser  
fix input_home change handler per nuovo input da lista eventi  
create flow validato  
edit flow validato  
annulla modifica validato  
search/filter lista validato  
WRITTEN / ERROR validati  
regressione match/type/duration validata  
linting edit_mode/editing_event ancora residui non bloccanti  
DB invariato  
parser invariato  
Match Engine invariato  
Type Classification invariata  
Duration Normalization invariata  
nessun output/KPI anticipato  
transizione verso NEXT NODE da definire in Roadmap

v16 — 2026-04-03  
completamento LINTING / STATE HELPER CLEANUP  
risolto linting Retool edit_mode: 'value' is not defined  
risolto linting Retool editing_event: 'value' is not defined  
rimossa dipendenza da additionalScope { value } per edit_mode / editing_event  
introdotto passaggio controllato tramite window.__logos_edit_mode_value  
introdotto passaggio controllato tramite window.__logos_editing_event_value  
edit_mode ora legge valore tecnico da window.__logos_edit_mode_value  
editing_event ora legge valore tecnico da window.__logos_editing_event_value  
gli helper cancellano la chiave window dopo la lettura  
aggiornato btn_edit  
aggiornato btn_cancel_edit  
aggiornato button_input_confirm nel ramo no-op edit guard  
aggiornato button_input_confirm nel reset finale dopo salvataggio reale  
editing_event viene azzerato anche dopo update reale completato  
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
transizione verso NEXT NODE da definire in Roadmap

v17 — 2026-04-07
completamento PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
introdotto create_suggestion_state
introdotte variabili project_create_inline_open / project_create_suggestion_dismissed
introdotte variabili entity_create_inline_open / entity_create_suggestion_dismissed
introdotta query insert_project
introdotta query insert_entity
introdotto container suggestion inline
introdotti micro-editor project/entity
introdotto ignore globale suggestion
introdotti bottoni Annulla contestuali
creazione project inline validata su DB reale
creazione entity inline validata su DB reale
select_project valorizzata dopo creazione project
select_entity valorizzata dopo creazione entity
evento non salvato automaticamente dopo creazione project/entity
evento salvato manualmente con project_id/entity_id corretti
project/entity mancanti non bloccano salvataggio
project/entity ambigui bloccano salvataggio finché non risolti manualmente
select manuale confermata come decisione utente finale
entity autofill controlled minimal implementato
entity autofill validato su Referente Kappa
entity autofill non attivo su materiale nuovo
flow combinato project + entity validato
no-match generico salvabile validato
edit/no-op non regressivo validato
DB schema invariato
parser invariato
type classification invariata
duration normalization invariata
nessun output/KPI anticipato
command intent registrato come nodo futuro
UX cleanup suggestion container registrato come nodo futuro
direzione LOGOS Core modulare riconfermata
istanze ASPRI / ADEXIMA / MaurizioLab confermate come derivate future del core
transizione verso NEXT NODE da definire in Roadmap

v18 — 2026-04-09
completamento UX MOBILE COHERENCE PASS
Home mobile rifinita
card Esempi resa coerente
Azioni rapide rifinite e predisposte
Events list mobile rifinita
Feedback mobile stabilizzato
feedback_summary introdotto in ui_state
handle_event_success disabilitato come gestore UI post-save
success handler UI rimossi da insert_event / update_event
button_input_confirm centralizza feedback e routing post-save
insert reale → feedback 1800 ms → Home
update reale → feedback 1800 ms → Lista eventi
no-op edit → Lista eventi immediata senza update_event
cancel create/input → Home
cancel edit → Lista eventi
Navigation dock Home / Eventi / Dashboard introdotta
Dashboard presente ma disabilitata
nav contestuale visibile in Home vuota e Events list
nav nascosta durante input attivo e feedback
Dati evento compattati con label inline nelle select
Icon add-ons Retool introdotti nei pulsanti reali
font-size input/select portato a 16px per Safari iOS
zoom automatico iOS Safari risolto
select mobile validate sia in digitazione sia in dropdown
validazione reale su iPhone 13 Safari completata
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
type classification invariata
duration normalization invariata
nessun output/KPI anticipato
transizione verso NEXT NODE da definire in Roadmap

v19 — 2026-04-13
completamento COMMAND INTENT — CREATE PROJECT / ENTITY
introdotto command_intent_state come query Retool page-level
command_intent_state riconosce comandi puri senza salvare dati
gestito comando generico “crea”
gestito create project incompleto
gestito create project completo
gestito create entity incompleto
gestito create entity completo
gestiti sinonimi base crea / aggiungi / inserisci / nuovo / nuova
comandi puri esclusi dal salvataggio evento
container_command_intent introdotto dentro container_input
UI mobile command intent rifinita
btn_command_create_project collegato a insert_project esistente
btn_command_create_entity collegato a insert_entity esistente
btn_command_go_events collegato alla lista eventi
nessuna nuova query DB duplicata per creazione project/entity
elementi già presenti riconosciuti e non duplicati
“crea progetto villa” validato come elemento già presente
“modifica evento” gestito come guida non operativa
nessun edit flow alternativo introdotto
nessuna modifica automatica evento da command
feedback_mode introdotto in ui_state
feedback project_created implementato
feedback entity_created implementato
feedback evento ordinario preservato
feedback_resume adattato a Evento / Progetto / Entità
ritorno Home automatico dopo feedback project/entity validato
routing “Vai agli eventi” validato
evento normale non regressivo validato
edit evento reale non regressivo validato
edit no-op / annulla modifica non regressivi validati
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
type classification invariata
duration normalization invariata
nessun output/KPI anticipato
residuo “Da verificare” dentro Sintesi documentato
residuo rendering progressivo input evento normale documentato
direzione futura Input Analysis Model / Single Interpretation Layer documentata
transizione verso NEXT NODE da definire in Roadmap

v20 — 2026-04-18
completamento UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
integrato esito CHECKPOINT — INPUT RENDERING STABILITY / PRIORITY REVIEW
integrato esito CHECKPOINT — UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
introdotto ui_visibility_state come Transformer read-only
introdotto ui_visibility_mode come Variable Retool
ui_visibility_mode supporta empty / event / command
trigger_parse_debounced aggiorna ui_visibility_mode
introdotto window.__logos_visibility_run_id per evitare update stale da debounce
classificazione locale event/command usata solo per visibilità UI
ui_visibility_state non sostituisce parser, matching, command_intent_state o create_suggestion_state
Hidden principali centralizzati:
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
container_input stabilizzato tramite ui_visibility_state.isInputFlow
container vuoto durante digitazione risolto
flash input flow ridotto
container_app_nav corretto usando input_home.value al posto di input_raw.value
bottom bar flash risolto
text_input_analysis_loading introdotto vicino all’input principale
text_edit_mode_notice introdotto per chiarire edit mode
edit mode prevale su command intent
durante edit mode scrivere “crea” non apre Command Intent
btn_command_create_project / btn_command_create_entity allineati nel timing del feedback
feedback project/entity funzionante con micro-flash residuo
test obbligatori 1–16 superati
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
command_intent_state invariato
preview content invariato
button_input_confirm payload invariato
insert_event / update_event invariati
insert_project / insert_entity invariati
Input Analysis Model completo non implementato
Event Interpretation Engine non implementato
residuo “modifica” generico non riconosciuto come guida edit documentato
residuo micro-flash feedback project/entity documentato
4 linting Retool residui documentati
transizione verso aggiornamento documentale post UI Readiness

v21 — 2026-04-20
completamento PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
introdotto preview_analysis_state come Transformer read-only
preview_analysis_state raccoglie hint / warning / status / Da verificare / associazioni mancanti della Sintesi
Sintesi aggiornata per leggere hint/status/missing association da preview_analysis_state
layout Sintesi preservato
UX mobile preservata
DB invariato
parser invariato
matching invariato
save flow invariato

completamento INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC
introdotto input_analysis_result come layer compositivo read-only
input_analysis_result aggrega input / parsed / type / project / entity / suggestion / command / preview / readiness
introdotta distinzione raw / selection / effective
edit mode prevale su command intent
command raw e command effective distinti
project/entity raw match distinti da project/entity effective
input_analysis_result non sostituisce matching, parser, select, suggestion, command o save flow

completamento INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS
input_analysis_result diventato fonte UI controllata parziale
migrato sintesi.Hidden a input_analysis_result
migrati text_event_data_title / select1 / select_project / select_entity Hidden a input_analysis_result
migrato container_command_intent.Hidden a input_analysis_result
migrato container_association_suggestions.Hidden a input_analysis_result
micro-copy notice associazioni mancanti allineato alla presenza reale dei suggerimenti
bug edit mode + input vuoto corretto
Home idle container nascosti correttamente durante edit mode
Dati evento / Sintesi / Conferma nascosti con edit input vuoto
solo Annulla modifica resta visibile in edit input vuoto
ui_visibility_state resta operativo e non deprecato
container_input / loading / cancel / confirm restano fuori dalla migrazione corrente
button_input_confirm payload invariato
insert_event / update_event invariati
select value/default logic invariata
create_suggestion_state invariato
command_intent_state invariato
DB invariato
linting Retool attuali saliti a 19 e registrati come debito tecnico
prossimo nodo consigliato: INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
nodo parallelo consigliato: LINTING / RETOOL QUERY SAFETY PASS

v22 — 2026-04-23
completamento INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
container_input.Hidden migrato a input_analysis_result.mode.effectiveIsInputFlow
text_input_analysis_loading.Hidden migrato a input_analysis_result
btn_cancel_edit.Hidden migrato a input_analysis_result
btn_cancel_input_home.Hidden migrato a input_analysis_result
button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
introdotto canShowConfirm come flag visibility-only
canConfirm preservato come readiness funzionale distinta
button_input_confirm.Disabled invariato
button_input_confirm payload invariato
rimossa dipendenza input_analysis_result → ui_visibility_state
input_analysis_result non legge più ui_visibility_state
nessun loop tra ui_visibility_state e input_analysis_result
ui_visibility_mode confermato come latch leggero empty / event / command
ui_visibility_state mantenuto come residuo tecnico deprecabile, non cancellato
routing principale container_home / container_feedback / container_events_list confermato su ui_state.view
test visibility migration superati:
- home vuota
- evento normale
- durata normalizzata
- command crea
- command crea progetto Nome Test
- match più specifici
- suggestion project
- edit input pieno
- edit input vuoto

completamento LINTING / RETOOL QUERY SAFETY PASS
linting Retool azzerati
risolti misleading line break before "?" in:
- input_analysis_result
- preview_analysis_state
- create_suggestion_state
- command_intent_state
sostituiti ternari multilinea ambigui con if / else
eliminata query legacy typing_state
eliminata query legacy handle_event_success
Performance unused query risolta
test post-rimozione query superati
DB invariato
parser invariato
matching invariato
command intent invariato nella logica funzionale
suggestion invariata nella logica funzionale
save flow invariato
payload invariato
flash residui digitazione/cambio schermata documentati come nodo futuro
label “Importo” su durata documentata come nodo futuro
policy match più specifici documentata come nodo futuro
prossimo nodo candidato prioritario: DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION

v23 — 2026-04-24

aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION

Pacchetto B — Core Governance avviato su 00_PROJECT_State

applicata riduzione controllata dello State
lo State è stato riportato alla funzione di stato corrente reale del progetto
ridotte duplicazioni tecniche lunghe già coperte da documenti canonici
sostituiti blocchi estesi di runtime con snapshot funzionale consolidato
aggiunte catene runtime sintetiche non interpretative
aggiunti richiami canonici a:
- 01_LOGOS_Input_System per input flow, parser, normalization, type, command e input_analysis_result
- 02_LOGOS_Match_Engine per matching project/entity
- 03_LOGOS_Event_Lifecycle per stati evento, edit, no-op, cancel e processing
- 04_LOGOS_Retool_Architecture per componenti/query/Hidden/wiring Retool
- 05_LOGOS_Database_Schema per schema DB
- 06_LOGOS_View_Preview_System per Sintesi, preview, hint e label visuali
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
- LOGOS_SUPABASE_RUNTIME_REAL per comportamento Supabase as-is

aggiornato NODO ATTIVO a DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION — IN CORSO
documentato Pacchetto A come allineato ma non ridotto
documentato Pacchetto B come avviato
aggiornata sezione OBIETTIVO IMMEDIATO
aggiornata priorità strategica
aggiornata voce NEXT NODES CANDIDATI
mantenuta ricostruibilità totale tramite richiami canonici espliciti
nessuna modifica runtime LOGOS
nessuna modifica Retool
nessuna modifica Supabase
nessuna modifica DB
nessuna modifica parser
nessuna modifica matching
nessuna modifica preview
nessuna modifica save flow
nessuna modifica payload
nessuna anticipazione output / KPI / dashboard

v24 — 2026-04-24

aggiornamento finale post DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION

- State aggiornato da v23 a v24
- nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION registrato come COMPLETATO
- registrato completamento Pacchetto A — Allineamento alto / Lifecycle / Supabase
- registrato completamento Pacchetto B — Core Governance
- registrato completamento Pacchetto C — Documenti tecnici canonici
- registrato completamento Pacchetto D — LOGOS_RETOOL_RUNTIME_REAL / Runtime Manifest Normalization
- registrato aggiornamento 00_PROJECT_KERNEL_MANIFEST a v03
- registrato completamento controllo finale / stress test documentale
- registrato checkpoint finale CHECKPOINT — DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- confermato che le regole permanenti sono state consolidate nel Kernel Manifest
- confermato Principio Fonti Canoniche
- confermata Session Boot Matrix
- confermata regola aggiornamenti futuri
- confermata archiviabilità dei checkpoint precedenti:
  - CHECKPOINT - INPUT ANALYSIS RESULT - VISIBILITY MIGRATION COMPLETION
  - CHECKPOINT — LINTING RETOOL QUERY SAFETY PASS
  - CHECKPOINT — DOCUMENTATION ARCHITECTURE MAP
- aggiornata transizione verso PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT come prossimo nodo operativo consigliato
- chiarito che il prossimo nodo deve restare micro-nodo UX/semantico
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

v24 — 2026-04-26

aggiornamento post PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT

- State aggiornato da v24 a v24
- nodo PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT registrato come COMPLETATO
- registrata risoluzione G36 lato runtime
- registrata correzione label “Importo” su durata
- registrata riga valore Sintesi semanticamente allineata:
  - euro → Importo
  - ore / minuti → Durata
  - fallback non riconosciuto → Valore
- confermato che la modifica è solo visuale / micro-copy
- confermato codice reale Sintesi acquisito prima della modifica
- confermati test runtime superati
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
- documenti tecnici aggiornati:
  - 06_LOGOS_View_Preview_System
  - LOGOS_RETOOL_RUNTIME_REAL
- prossimo nodo operativo consigliato aggiornato a INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION
- nessuna anticipazione Preview Model / Hint State Consolidation
- nessuna anticipazione Button Confirm Readiness Alignment
- nessuna anticipazione cleanup ui_visibility_state
- nessuna anticipazione output / KPI / dashboard

v26 — 2026-06-01

aggiornamento post INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION

- State aggiornato da v25 a v26
- nodo INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION chiuso come RESIDUO UX MINORE ACCETTABILE / IN OSSERVAZIONE
- G29 analizzato su runtime Retool reale
- osservato flash/riga container_input durante transizioni input / command / empty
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
- confermato container_input.Hidden basato su input_analysis_result.value?.mode?.effectiveIsInputFlow
- confermato input_home Change handler pre-latch
- nessuna modifica runtime definitiva mantenuta
- nessuna modifica parser
- nessuna modifica parse_input_controlled
- nessuna modifica duration normalization
- nessuna modifica type classification
- nessuna modifica matching
- nessuna modifica project_state/entity_state
- nessuna modifica command_intent_state mantenuta
- nessuna modifica create_suggestion_state
- nessuna modifica input_analysis_result mantenuta
- nessuna modifica preview_analysis_state
- nessuna modifica button_input_confirm.Disabled
- nessuna modifica payload
- nessuna modifica save flow
- nessuna modifica insert_event / update_event
- nessuna modifica DB
- nessuna modifica Supabase
- nessuna eliminazione ui_visibility_state
- nessun cleanup globale
- prossimo nodo operativo consigliato aggiornato a BUTTON CONFIRM READINESS ALIGNMENT
- nessuna anticipazione Preview Model / Hint State Consolidation
- nessuna anticipazione cleanup ui_visibility_state
- nessuna anticipazione output / KPI / dashboard

v27 — 2026-06-01

aggiornamento post BUTTON CONFIRM READINESS ALIGNMENT

- State aggiornato da v26 a v27
- nodo BUTTON CONFIRM READINESS ALIGNMENT registrato come COMPLETATO
- G33 completato su runtime Retool reale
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
- prossimo passo: aggiornamento 00_PROJECT_Gap_Register
- Roadmap da aggiornare solo se cambia la sequenza del prossimo nodo
- nessuna anticipazione Match Engine Advanced
- nessuna modifica select options / candidate filtering
- nessuna modifica save readiness centralizzata
- nessuna anticipazione dashboard / KPI / output

v28 — 2026-06-04

aggiornamento post PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE

- State aggiornato da v27 a v28
- nodo G22 registrato come COMPLETATO
- caso guida 20 euro villa sierri risolto
- match presente + suggestion extension classificato e consolidato
- create_suggestion_state aggiornato con requiresUserOverride
- requiresUserOverride registrato come flag UI derivato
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
- test validati:
  - 20 euro villa
  - 20 euro villa sierri
  - 20 euro villa sierri 6
  - 20 euro tecnico mario
  - crea progetto test
  - 20 euro mario rossi
  - 20 euro mario giordano
- confermato che G10A non è necessario per il caso G22
- registrati residui fuori nodo:
  - Status Semantics Alignment
  - Preview / Missing Association Notice Cleanup
  - residui grafici/mobile polish
- prossimo passo: aggiornamento 00_PROJECT_Gap_Register
- Roadmap da aggiornare solo se cambia sequenza o priorità
- nessuna anticipazione Match Engine Advanced
- nessuna anticipazione Input Analysis Model completo
- nessuna anticipazione dashboard / KPI / output

v29 — 2026-06-15

aggiornamento post INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY

- State aggiornato da v28 a v29
- nodo Input Context Consistency registrato come COMPLETATO
- G21 trattato a primo livello controllato nel confine edit / suggestion / command
- G30 trattato a primo livello controllato sugli alias generici modifica / correggi / cambia
- documentata analisi AS-IS:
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
- button_input_confirm aggiornato con EDIT MODE COMMAND GUARD locale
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
- registrato residuo UX accettato:
  in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili quando l’input è command riconosciuto
- residuo accettato perché update_event e creazioni improprie sono bloccati funzionalmente
- aggiornato snapshot funzionale consolidato a 24 layer
- aggiornato Stato generale sistema
- aggiornati Debiti Command Intent
- aggiornati Next Nodes candidati
- rimossa priorità immediata del nodo Command Intent — Edit Mode Guidance / Generic Alias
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

v30 — 2026-06-23

aggiornamento post DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL

- State aggiornato da v29 a v30
- nodo Data Structure / Entity Hierarchy registrato come COMPLETATO a livello policy decisionale
- export Supabase reali analizzati:
  - projects_rows.csv
  - entities_rows.csv
  - events_rows.csv
  - system_logs_rows.csv
- checkpoint temporaneo prodotto:
  CHECKPOINT — DATA STRUCTURE / ENTITY HIERARCHY — POLICY DECISION MODEL
- checkpoint classificato come archiviabile dopo assorbimento nei documenti canonici
- principio LOGOS vertical-ready / non vertical-hardcoded registrato
- Project definito come contenitore operativo
- Entity definita come soggetto coinvolto
- Type definito come natura dell’oggetto, non ruolo occasionale
- chiavi DB inglesi + label UI italiane registrate come policy
- parent_project_id / parent_entity_id classificati come capacità dormienti future
- parent escluso come soluzione per alias, duplicati o match testuale
- metadata registrato come campo strategico guidato con schema_version futura
- metadata escluso dall’input evento rapido nella fase attuale
- duplicati classificati come tema di prevenzione/alert futuro, non merge automatico
- alias classificato come futuro modello dedicato, non parent
- Data Hygiene rimandata a fine sviluppo core / pre-analisi dati
- guided mode completa dichiarata troppo ampia come nodo immediato
- prossimo nodo operativo consigliato aggiornato a PROJECT / ENTITY GUIDED MODE — READINESS & MINIMUM SCOPE
- STATUS SEMANTICS ALIGNMENT mantenuto come candidato UX valido ma non priorità strategica principale
- blocco verso dashboard / KPI / output confermato
- divieto di anticipare istanze verticali confermato
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica schema
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica preview
- nessuna modifica save flow
- nessuna modifica payload

v31 — 2026-09-30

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

v32 — 2026-09-30

- chiuso documentalmente il nodo FONTI CANONICHE / BOOT CONTROLLATO
- registrati Kernel v04, istruzioni v1.0, protocollo sessioni originale e checkpoint del nodo
- distinta preparazione del pacchetto da recepimento nella repo e attivazione nella tab dell'app
- registrate soltanto le verifiche GitHub/Supabase effettivamente effettuate
- conservato il precedente snapshot REENTRY come storico esplicito
- preservati integralmente snapshot funzionale e changelog precedenti
- Roadmap v24 e Gap Register v22 invariati; prossimo nodo di sviluppo da confermare
- nessuna modifica al runtime LOGOS o ai permessi dei collegamenti

v33 — 2026-10-15

- registrata la conclusione tecnica P6 e il commit/push del 2026-10-14
- richiamato il Runtime v1.2 senza duplicare il manuale operativo
- preservati lo stato prodotto, la Readiness e il prossimo nodo da confermare
- dichiarati il limite del marker iniziale, le tab ChatGPT da verificare e il ripristino separato delle regie
- distinta la portabilità documentale ADEXIMA dall'implementazione dell'istanza applicativa
- preservati integralmente storico e snapshot precedenti, salvo i richiami correnti esplicitamente aggiornati
- nessuna nuova qualifica, verifica live del prodotto o adozione automatica di baseline

v34 — 2026-10-16

- registrata la pubblicazione iniziale dei sei file nella baseline `f4e02738dd43668c7ce6e16821e81c02846423d6` e il successivo consolidamento documentale Visual Identity v1.1 / Typography System v1.2
- preservati identità, colori, artwork, PNG, font e criteri approvati; il commit iniziale contiene Visual Identity v1.0 e Typography v1.1, non le revisioni successive
- dichiarati i limiti P6 sui nuovi pathname e sul marker versionato


v40 — 2026-11-02 — Revisione documentale N16/A4 — lotto completo per review.

- Revisione della preimage locale confermata dall'utente, inclusi i delta non
  approvati del primo lotto; nessuna loro approvazione implicita.
- Riconciliate le affermazioni operative pertinenti a N16 e qualificato lo
  storico; preservati i contenuti estranei al mandato e le revisioni anteriori.
- Preservati A1 PASS, A2 PASS circoscritto, A3 8/8, A4 aperto, Core 35% e M04 PARZIALE.
- Preparazione per review: nessuna copia/Apply, nuova verifica live,
  pubblicazione o completamento definitivo A4 attestati.

v41 — 2026-11-09 — Preparazione documentale N18/DOC-01, non ancora copiata o pubblicata. Revisione R04: riconciliazione integrale delle sezioni preesistenti e dei rinvii, con matrice dedicata; copertura tecnica N18 e Source Coverage R03 preservate.

- Allineata la fotografia corrente al PASS funzionale N18 e al precedente N16/A4 pubblicato; conservato lo snapshot N16 della fase preparatoria.
- Distinto default ACTIVE sui quattro percorsi N18 dalle decisioni N17 ancora non implementate; R1/R2 e limite di concorrenza preservati.
- Core v1.0 35% → 35%; M04 PARZIALE; nessuna nuova verifica live o nuova milestone.

v42 — 2026-11-12 — N19/DOC-01, candidato documentale PREPARE.

- Recepiti i checkpoint Work Project T1–T3 ed Entity E1–E3 PASS, con provenienza e limiti dichiarati.
- R1 risolto nel perimetro delle prove; G35 e R2 distinti, storia G22/N18 preservata.
- Nessuna propria applicazione, verifica operativa o pubblicazione attestata; Core 35%, M04 PARZIALE.

v43 — 2026-11-12 — N20/DOC-01, candidato PREPARE. Raccordo N20 e obiettivo operativo aggiornati. N19 pubblicato e snapshot N18/N16 conservati con data e limiti.

v44 — 2026-11-15 — N21, candidato PREPARE documentale. Contratto e prove nel raccordo N21 in apertura. Copia, verifica documentale assistita e pubblicazione Git pendenti.

v45 — 2026-11-16 — N21/DOC PREPARE R03: riconciliati stato tecnico, snapshot R02, esito documentale e gate di pubblicazione.


v46 — 2026-11-20 — Q2/STEP 4 PREPARE documentale finale: contratti correnti inline, sorgenti/configurazioni di competenza e rinvii riconciliati; storia preservata. Nessuna propria copia/Apply o pubblicazione attestata.


v47 — 2026-11-21 — M04-Q4, candidata PREPARE per review: PASS tecnico-funzionale CF-02/VF-02 e misura 35% → 42% subordinata al consolidamento; residui e snapshot storici preservati. Nessuna propria copia, verifica documentale assistita, commit/push o pubblicazione attestata.

v48 — 2026-11-27 — Consolidato D-M05-01 nel percorso minimo T1. Recepiti pubblicazione M04-Q4 e residui T1 con Core 42%. La revisione R02 rettifica anche i raccordi interni interessati.

v49 — 2026-11-29 — Recepito l’orientamento Road to Core v1.0 con rimando alla Roadmap. Riconciliata la pubblicazione M05/T1 R02. Core 42%, prossimo candidato M05/T2 da confermare. Riallineati obiettivo immediato e rimandi nel corpo.

v50 — 2026-12-01 — Registrato il consolidamento parziale M05/T2, con R03 installata, impedimento REST, ripresa condizionata e decisioni della Regia. Nodo aperto e Core ufficiale 42%, baseline v1.0.

v51 — 2026-12-07 — Consolidamento M05/T2. Orientamento, stato T2, copertura e ripresa nel corpo. PASS limitato alle prove UAT acquisite. Consolidamento definitivo delle fonti T2 nella stessa versione candidata.

v52 — 2026-12-07 — Registrati la chiusura M05/T2, i PASS UAT e documentale 12/12, i commit verificati e la pulizia Workspace. Allineati il raccordo corrente, i limiti e il prossimo mandato. M05 resta aperta, Core 42% sulla baseline v1.0.

v53 — 2026-12-15 — Registrato il PASS tecnico M05/T3 con riscontro Safari finale. Distinti i residui, il gate documentale e Publish.

v54 — 2026-12-20 — Registrati pubblicazione T3 e PASS tecnico-funzionale T4. Allineati stato, correlazioni, obiettivo e residuo P1-02. M05 aperta, Core 42%.

v55 — 2026-12-21 — Registrato il PASS complessivo CF-03 e VF-03/04/06 con la prova integrativa D05. Core da 42 a 52 punti, G11 parziale.

v56 — 2026-12-26 — Accettata M06 per economia e tempo. Distinte le verifiche VF-01 e VF-07 e aggiornato il Core a 60/100.

v57 — 2026-12-29 — Recepito il PASS circoscritto M10/T1. Distinte valutazione, conferma personale, pubblicazione e avanzamento invariato.

v58 — 2027-01-01 — Qualificata M10 con T1 e T2. Integrati i due PASS personali e i limiti di concorrenza. Core 69/100.
