# LOGOS — Road to Core v1.0
## Checkpoint strategico della Regia R02

**Data:** 29 novembre 2026 (Europe/Rome)  
**Progetto:** LOGOS — Event Operating System  
**Origine:** discussione Regia LOGOS R02, continuità della Regia precedente  
**Natura:** checkpoint conversazionale di pianificazione; consegna autonoma, non documento madre, non pubblicazione canonica  
**Snapshot documentale:** `moody58/LOGOS`, branch `main`, commit `ab1ffdf2e341d59023d00e95dac21e6354bb64f3`  
**Nodo funzionale attivo:** nessun nuovo nodo attivato in Regia; M05/T2 candidato prossimo nodo, non ancora confermato espressamente.  
**Esito:** orientamento strategico approvato; piano qualificato e rettificato per BI, da recepire nei documenti canonici con distinzione delle decisioni ancora candidate. Nessuna attestazione di Apply, Verify, commit, push o Publish.

## 1. Mandato e decisioni della Regia

### 1.1 Approvato esplicitamente

L'utente ha dichiarato: «Approvo l'orientamento strategico Road to Core v1.0. Qualifichiamo la sequenza delle microsessioni residue e i criteri anti-loop prima di confermare M05/T2.»

- Obiettivo prioritario: completare il Core universale di LOGOS, quale base comune di sviluppo, prima della prima installazione operativa ASPRI e, successivamente, ADEXIMA.
- Preservare il Core esistente, lo stack Retool + Supabase, il Modello A e il contratto C1/C2: installazioni indipendenti dello stesso Core versionato, binding fissi e fail-closed, dati e risorse separati.
- Non inseguire la perfezione teorica: completare e verificare le capacità universali obbligatorie, ridurre il lavoro correttivo ripetitivo e rinviare le evoluzioni non indispensabili.
- Preservare il contratto funzionale, la baseline di misurazione v1.0, i pesi delle milestone e i PASS già validi. Non modificare il significato del 100% per ragioni di calendario.
- Vincolo chiarito dall'utente: scelta, integrazione e collaudo reale di una piattaforma analitica affiancata a LOGOS prima di passare alle istanze. Distinguere la qualificazione BI/Dashboard Base dalle dashboard avanzate e verticali, che possono essere successive.
- Conservare e consolidare la programmazione strategica per non perderla alla saturazione della Regia.

### 1.2 Qualificato, con assenso generale ma da formalizzare puntualmente

L'utente ha espresso accordo di massima con il resto del piano. Non equiparare questa dichiarazione a una conferma puntuale di ogni tranche, stima o criterio operativo.

- Sequenza indicativa di 14 microsessioni residue (13 originarie + qualificazione BI); ordine subordinato alle dipendenze effettive. Non sono 14 nodi già aperti, né 14 mandati di Apply.
- Criteri AL-01…AL-09 proposti al §6; riferimenti conversazionali, non identificativi persistenti né modifiche dei protocolli AIOS.
- Conferma di M05/T2 come prossimo nodo operativo ancora pendente. L'orientamento strategico non costituisce blocco di apertura né autorizzazione a scrivere.
- Posizionamento di M13/BI dopo le proiezioni e prima della release; eventuale separazione o accorpamento dei collaudi, subordinati ai criteri di uscita.

## 2. Baseline e stato di partenza

State v48 e Roadmap v38, 27/11/2026, allo SHA sopra indicato. M04 PASS pubblicato; M05/T1 concluso nel perimetro concordato e consolidamento documentale R02 pubblicato (verifica documentale assistita 9/9 riferita dalla Regia). Core ufficiale **42/100**, 7 milestone PASS e 8 residue; M05 parziale, senza incremento di punteggio per T1.

| Milestone | Peso | Stato di partenza |
|---|---:|---|
| M01 — Normalizzazione input | 8 | PASS |
| M02 — Command Intent | 4 | PASS |
| M03 — Matching/disambiguazione | 7 | PASS |
| M04 — Anagrafiche | 7 | PASS |
| M05 — Gerarchie/correlazioni | 10 | PARZIALE |
| M06 — Classificazione economica e temporale | 8 | PARZIALE |
| M07 — Obbligazioni, versamenti e scadenze | 9 | MANCANTE come funzione qualificata |
| M08 — Lifecycle ledger | 8 | PASS |
| M09 — RLS/ACL | 5 | PASS nel perimetro storico |
| M10 — Rettifiche, idempotenza e atomicità | 9 | MANCANTE come funzione qualificata |
| M11 — Home e consultazione NEW base | 3 | PASS |
| M12 — Revisione strutturata NEW | 3 | PARZIALE |
| M13 — Proiezioni/aggregazioni | 8 | MANCANTE come funzione qualificata |
| M14 — Release/replica | 7 | MANCANTE come funzione qualificata |
| M15 — Accettazione integrata | 4 | NON DETERMINABILE COME PASS |

I 42 punti misurano le capacità verificate secondo la baseline, non il volume di codice realizzato o le ore residue. Nessuna percentuale anticipata per una tranche PASS senza PASS della relativa milestone.

### 2.1 Prove e vincoli da preservare

- M04 CF-02/VF-02: PASS nel perimetro accettato; rischio R-A2-01 di omonimie concorrenti e separazione GET/scrittura noto, non riaprire senza nuovo elemento pertinente.
- M05/P1-02: D-M05-01…06 approvate sul piano logico. D-M05-01 implementata nel nodo T1; le altre non sono per questo implementate. Non ripetere il contratto logico né attribuire al candidato storico del nodo 03 un'approvazione non provata.
- M05/T1 (`CP-LOGOS-M05-GERARCHIE-STABILI-20261121-T1`): SQL R02, migrazione `20261124205352`, prove sequenziali e caso concorrente principale per ciascun grafo PASS; varianti inverse, abort di A e deadlock esteso NON ESEGUITI. Retool R04/R04.1 verificati in Draft; export 53 documentato, Safari iPhone 7/7 funzionali dichiarati dall'utente. Publish non effettuato e subordinato a decisione separata. Grafica mobile chiara/dark adattiva non verificata; perfezionamento rinviato. Cleanup delle sei fixture verificato: 38 Projects, 33 Entities, 272 Events; confronto integrale con impronte storiche NON VERIFICATO.
- Non ripetere le prove storiche P2–P5 per sola continuità; P2/E2E non recuperati integralmente, P5 riguarda una app semplice e non certifica la replica del Core completo.
- Documentazione pubblicata contiene ancora raccordi editoriali storici PREPARE/review. Non usare tali frasi per annullare retroattivamente la pubblicazione verificata; riconciliare solo con delta autorizzato.
- Retool e Supabase non sono stati interrogati live in questa pianificazione: evidenze qui trasferite da fonti documentali e checkpoint, non nuove verifiche live.

## 3. Percorso candidato e stime

Le sigle T2/T3/T4, M13/BI ecc. sono etichette di pianificazione, non ID di nodi persistenti. Le ore sono stime di lavoro effettivo, comprensive del collaudo e consolidamento ordinario; non sono consuntivi né promesse. La stima va aggiornata dopo ogni chiusura sulla base del residuo e delle ore effettivamente rilevate.

| N. | Fase | Intervento candidato | Uscita funzionale attesa | Ore |
|---:|---|---|---|---:|
| 1 | A | M05/T2 — Identità operazioni | Identità opaca persistente; ancora anche senza incasso; correlazione 1:N, legacy gestito, distinta da rettifica | 5–8 |
| 2 | A | M05/T3 — Partecipazioni con ruolo | Relazioni esplicite, FK, ambito, ruoli e storico coerenti, mantenendo le FK primarie | 6–10 |
| 3 | A | M05/T4 — Relazioni stabili multiple | Due posizioni genitoriali rappresentabili senza verticalizzare il Core, recuperabilità e conteggio univoco | 4–7 |
| 4 | A | M05 — Accettazione CF-03 | VF-03/04/06 verificati con prove riusate e integrazione del solo residuo | 2–4 |
| 5 | B | M06 — Economia e tempo | Importi, unità, date, durata e classificazione interrogabili; spesa/incasso distinguibili | 5–9 |
| 6 | B | M10/T1 — Rettifiche | Correggere fatti definitivi preservando originale, lineage ed efficacia coerente | 5–9 |
| 7 | B | M10/T2 — Idempotenza e atomicità | Garanzie nei soli flussi necessari; niente doppi effetti incompatibili con ledger | 4–7 |
| 8 | B | M07 — Obbligazioni/versamenti/scadenze | Rapporto anche senza pagamento, acconti, prezzo, saldo e scadenze coerenti | 8–14 |
| 9 | C | M12 — Revisione NEW e UX funzionale | Revisione del dato destinato a persistenza; leggibilità e operatività mobile | 5–8 |
| 10 | C | M13 — Proiezioni e aggregazioni | Dati efficaci affidabili per progetto, entità, periodo, correlazioni, rettifiche | 6–10 |
| 11 | C | M13/BI — Qualificazione analitica | Piattaforma scelta, integrata e collaudata con dashboard base dimostrativa | 4–8 |
| 12 | D | M14/T1 — Release/configurazione | Artefatti versionati, compatibilità schema, binding e risorse configurabili | 5–9 |
| 13 | D | M14/T2 — Replica e ripristino | Replica di qualificazione indipendente, isolamento e ripristino comprovati | 4–7 |
| 14 | D | M15 — Accettazione integrata | VF-01…08 integrati nel perimetro Core; VF-09 qualificato in M14; nessun blocco obbligatorio | 5–8 |
| | | **Totale ordinario** | | **68–118** |

| Fase | Nodi indicativi | Ore | Proiezione Core (solo a PASS effettivi) |
|---|---:|---:|---|
| A — Struttura e correlazioni | 4 | 17–29 | 42 → 52% |
| B — Economia e affidabilità | 4 | 22–39 | 52 → 78% |
| C — Utilizzabilità e analisi | 3 | 15–26 | 78 → 89% |
| D — Release e accettazione | 3 | 14–24 | 89 → 100% |

Budget prudenziale totale, inclusi imprevisti: **85–150 ore**. A 10 ore/settimana, circa 8,5–15 settimane di impegno; è uno scenario di capacità, non una scadenza approvata. Nessuno storico orario affidabile acquisito. Eventuale lavoro documentale strategico straordinario va contabilizzato separatamente se non ricompreso nel budget ordinario.

### 3.1 Dipendenze e criteri di sequenziamento

- P0-01: fonte applicativa autorevole prima delle modifiche Retool; P0-02: preservare lifecycle e sicurezza già qualificati. P1-01: integrità referenziale e valori base residui nei nodi pertinenti.
- P1-02 (M05) precede funzionalità che dipendono dall'identità di operazione e dalle partecipazioni. Il requisito genealogico è rappresentativo, non autorizza un modulo ASPRI nel Core.
- M06 prima delle aggregazioni e dei flussi economici che ne dipendono. P1-03/P1-04 (M10): semantica della rettifica e garanzie necessarie prima delle funzioni economiche dipendenti. M10 prima di M07 è una preferenza anti-rework, non ordine immutabile: qualificare contratti e dipendenze concrete, senza costruire un motore transazionale generico in anticipo.
- P1-05/M13 dopo le semantiche economiche, obbligazioni e rettifiche pertinenti; proiezioni affidabili prima di report dipendenti.
- M13/BI dopo disponibilità di dati affidabili, prima della release per istanze. Il relativo collaudo non sostituisce VF-07, né introduce automaticamente nuovi punti baseline. La separazione dei binding e la replica effettiva si verificano anche in M14/P2.
- P2/M14: release, backup/restore, isolamento, aggiornamenti, compatibilità schema. M15 verifica integrata senza ripetere indiscriminatamente test isolati.
- La replica di qualificazione non è ancora l'attivazione produttiva di ASPRI. Nessun avvio operativo delle istanze senza Core qualificato e BI collaudata. ASPRI prima, ADEXIMA seconda; niente multi-tenancy condivisa obbligatoria o hardcoding verticale nel Core.
- Accorpare un'accettazione solo se lo stesso mandato qualificato ne copre integralmente requisiti e prove; altrimenti mantenere nodo separato. Segmentare solo per rischio, dipendenze o contesto reale; non creare passaggi organizzativi superflui.

## 4. Dashboard Base e qualificazione BI — vincolo prima delle istanze

### 4.1 Riconciliazione con le fonti

Il contratto funzionale v1.1, CF-07 e §10, consente il rinvio delle dashboard grafiche complete/avanzate, non della correttezza dei dati e del contratto analitico. Roadmap v38 attribuisce M13 a proiezioni/aggregazioni e M14 a release/replica; G24 nel Gap Register v33 è Dashboard Base, predisposta nel Navigation dock ma disabilitata, da attivare dopo consolidamento Core Event System e qualità dati sufficiente.

La precedente classificazione conversazionale genericamente «dashboard rinviabile» è rettificata: la scelta e il collaudo della piattaforma BI sono un gate strategico espresso dall'utente prima delle istanze. Non cambiare i pesi o reinterpretare tacitamente il contratto. Raccordare il gate alla Roadmap e alle verifiche M13/M14, e distinguere l'indicatore Core dalla readiness al passaggio ASPRI se le due condizioni maturano in momenti differenti.

### 4.2 Candidati e prove storiche

- Looker Studio: candidato preferenziale, non scelta definitiva. P4 ha dimostrato storicamente la connettività PostgreSQL via Session Pooler; la baseline architetturale distingue tale collegamento dalla risorsa REST Retool `supabase_api`.
- Preset / Apache Superset: alternativa nella shortlist storica approvata, non collaudata nel perimetro recuperato.
- Tracce conversazionali del 25–27/10/2026 recuperate mediante contesto personale: zero costi ricorrenti, uso prevalentemente iPhone/browser, report salvati/preimpostati e replicabili, aggiornamento nell'ordine dei minuti, sistema online senza dipendenza da PC locale in produzione, separazione istanze. P4 riportato come PASS per `SELECT 1`, ruolo BI dedicato, SSL, cache configurata a 5 minuti; freschezza effettiva su dati variabili non dimostrata. Tali dettagli sono riferiti da conversazioni indicizzate, non da un checkpoint P4 originale integralmente recuperato. Non attestano condizioni commerciali o configurazioni attuali. Nessuna prova che il pooler abbia modificato o bloccato la risorsa REST Retool.
- Riusare P4 nei suoi limiti, verificando soltanto delta, binding effettivi e proprietà necessarie alla futura integrazione. Confronto con l'alternativa se il candidato preferenziale non soddisfa requisiti, non un ciclo infinito di comparazioni.

### 4.3 Criteri candidati di accettazione M13/BI

1. Collegamento stabile a proiezioni qualificate Supabase/PostgreSQL con credenziali/binding specifici e minimo privilegio in lettura; niente accessi incrociati o segreti esposti.
2. Nessun costo ricorrente obbligatorio nel perimetro d'uso previsto; nessuna infrastruttura locale necessaria a regime. Verificare condizioni effettive all'epoca della scelta.
3. Consultazione reale iPhone/browser; report salvati e filtri per progetto, entità, periodo e correlazioni pertinenti.
4. Dashboard universale dimostrativa con prima nota di prova e KPI costi, incassi, saldi e tempi, ricavati dalle proiezioni efficaci; riconciliazione con risultati attesi su un insieme di casi noto.
5. Aggiornamento effettivo nell'ordine dei minuti, soglia concreta da qualificare; misurazione con variazione controllata dei dati. La sola impostazione cache non prova freschezza.
6. Accessibilità da LOGOS con modalità di integrazione da scegliere (non assumere embedding obbligatorio); collaudo del percorso utente.
7. Report/configurazione replicabili e separazione delle istanze verificata nel perimetro M13/BI e M14, senza riuso accidentale di credenziali o endpoint template.
8. Scelta motivata e documentata del prodotto; limiti e manutenzione sostenibile. Le dashboard specifiche ASPRI/ADEXIMA, grafica avanzata e automazioni future rimangono fuori scope.

## 5. Gestione dei gap e del perimetro

Classificazione candidata, non modifica del Gap Register:

- **Necessari:** G11 e D-M05-02…06; G13 semantica economica; P1-03/P1-04 garanzie ledger; P1-05 proiezioni; P2 release; qualificazione BI/Dashboard Base prima delle istanze; altri requisiti espressi dal contratto funzionale.
- **Condizionati all'impatto sul Core:** P1-01; G08A durate giorni/settimane; G17/G35/G38 preview, status e avvisi; UX-A/B/C/D, N22/G25 e mobile polish; lint/R2 e G32/G34 cleanup guardie/query obsolete. Non dichiarare i gap risolti o rinviati definitivamente senza verifica del loro impatto. Conservare le osservazioni su «Modifica associazioni» che nasconde campi, suggerimenti facoltativi concorrenti con Dati evento, leggibilità, sovrapposizioni e linting (conteggi storici, non inventario live attuale).
- **Rinviabili se non necessari ai criteri obbligatori:** fuzzy/alias/ranking avanzati G10A, modello analisi avanzato G28, G23 azioni rapide, G05/G06 guided mode completa e Siri/API, dashboard grafiche avanzate/verticali, refactor puramente migliorativi. G29/G39 residui visuali precedentemente accettati/in osservazione: riaprire solo se nuovo impatto pertinente.

Non anticipare moduli verticali, non introdurre tabelle/colonne per preferenza, non cambiare stack o riscrivere il Core senza nuova decisione strutturale. Qualificare la soluzione meno complessa che soddisfi davvero le invarianti.

## 6. Criteri anti-loop — proposta qualificata

Non sostituiscono Source Guard, State Guard, CQD, STP, procedure documentali, autorizzazioni e verifiche previste. Nessuna auto-esecuzione o enforcement autonomo.

| Riferimento conversazionale | Criterio |
|---|---|
| AL-01 | Non ripetere prove complete valide a condizioni immutate; verificare delta e regressioni pertinenti. |
| AL-02 | Ogni diagnosi deve avere domanda discriminante, nuova evidenza attesa e criterio di arresto. |
| AL-03 | Dopo al massimo due tentativi diagnostici motivati, oppure indicativamente 30–45 minuti senza nuova evidenza discriminante, rivalutare il percorso. Il tempo è una soglia di revisione, non un permesso di aggirare un gate o reiterare automaticamente. |
| AL-04 | DEVIAZIONE DAL NODO: fermare la sola azione estranea/incompatibile, conservare prova e discutere alternative senza correggere fuori scope. |
| AL-05 | Non confondere perfezionamento estetico con completezza funzionale; UX che impedisce un uso corretto resta pertinente. |
| AL-06 | Cambi di strumento/percorso solo motivati e qualificati; nessun fallback, retry, cleanup o rollback automatico non autorizzato. |
| AL-07 | Non richiedere nuovi consensi organizzativi per passi già autorizzati; non riusare approvazioni tecniche consumate. |
| AL-08 | Al superamento del budget del nodo, rivedere residuo, evidenze, dipendenze e stima; non proseguire per inerzia. |
| AL-09 | Mai dichiarare PASS per rispettare un tempo o una percentuale se mancano risultati obbligatori verificati. |

Classificare anomalie: bloccante (sicurezza/integrità/requisito obbligatorio), funzionale pertinente, residuo accettabile motivato, miglioramento futuro. STOP mirato sulle azioni dipendenti; conservare checkpoint riutilizzabile; non confondere blocco con fallimento globale. Una variazione strategica fuori mandato torna in Regia, un passo già autorizzato no.

Ciclo standard: mandato → qualifica fonti/preimage/dipendenze → Prepare e review/gate → esecuzione autorizzata → Verify indipendente e regressioni pertinenti → checkpoint/consolidamento → pubblicazione e recap unico. Work e Codex sono strumenti, non livelli decisionali; Regia non esegue coding, debug o scritture. Una microsessione, un nodo; #switch soltanto per perdita di contesto/saturazione o secondo protocollo, preservando prove/consensi validi.

## 7. STP strategico e limiti

STP v1.0 applicato alla pianificazione, senza riaprire la valutazione generale dello stack:

- L1 — coerenza interna: favorevole alla sequenza dipendente e al mantenimento di baseline e confini.
- L2 — tesi opposta/scenari limite: anticipare ASPRI rischia debito strutturale e verticalizzazione; chiudere tutti i gap o refactor generale ritarda la release; un ordine rigido M07/M10 può causare rework se i contratti reali lo contraddicono. Un limite diagnostico rigido può mascherare un difetto bloccante: usare la soglia come riesame, non come PASS automatico.
- L3 — simulazione esterna ragionata: un operatore deve poter registrare/consultare dati da iPhone senza equivoci; chi mantiene due installazioni deve poter replicare e isolare release/report; una piattaforma BI inadatta può imporre rilavorazioni dopo la replica. Simulazione, non prova empirica o collaudo live.
- Conclusione: favorevole con condizioni; 14 tranche indicative dopo rettifica BI, non una sequenza irrevocabile. La rettifica BI è coerente con la finalità di readiness e non modifica autonomamente baseline o contratto.

I criteri anti-loop con possibile utilità trasversale saranno eventualmente sottoposti alla Control Room AIOS con SYNC separato (tipo: proposta metodologica; area: gestione microsessioni/diagnostica; impatto: ridurre ripetizioni, preserving gate; fonti: questo checkpoint e STP v1.0; richiesta: valutare applicabilità comune). Nessun SYNC inviato, nessun registro AIOS aggiornato. La sola pianificazione LOGOS non richiede modifica del metodo AIOS.

## 8. Monitoraggio e criteri di chiusura

Situazione iniziale R02: 0/14 tranche del nuovo piano concluse; Core 42%; 68–118 ore ordinarie, 85–150 prudenziali; ore consuntivate da rilevare. Non contare T1 una seconda volta. Dopo ogni rientro, aggiornare nella Regia e nelle fonti canoniche pertinenti: nodo, esito tecnico, stato consolidamento/pubblicazione, milestone PASS effettive, percentuale ufficiale precedente/successiva, ore impiegate, residuo, rischi e prossimo passo. Niente nuovo registro parallelo come fonte madre.

Traguardo: Core al 100% secondo baseline, capacità universali obbligatorie implementate e verificate, nessun impedimento bloccante pertinente, release/replica C1/C2 qualificata e piattaforma BI idonea dimostrata. Solo allora autorizzare il passaggio alla prima installazione ASPRI con mandato proprio. Il 100% non equivale da solo a pubblicazione, deploy o apertura automatica delle istanze.

## 9. Prossimo nodo candidato: M05/T2

Nessuna attivazione in questo checkpoint. Mandato da confermare in Regia, poi blocco d'apertura dedicato.

Obiettivo: qualificare e attuare, attraverso gate separati, l'identità persistente dell'operazione D-M05-02, il requisito di ancora senza incasso D-M05-05 e la separazione semantica da rettifica D-M05-06. Predisporre compatibilità con partecipazioni future senza implementare T3/T4/M07/M10.

Alternative fisiche da confrontare: riuso `events.reference_id` (TEXT nullable, non operativo nella fotografia documentale), ancora mediante evento iniziale, registro autorevole di operazioni o combinazione minima coerente. Non sono tre scelte necessariamente mutualmente esclusive; il campo di correlazione deve avere un'identità autorevole. Nessuna tabella o colonna nuova approvata da questo checkpoint.

Criteri minimi: identità opaca stabile per installazione, separata da `Event.id` e Project; evento 0..1 operazione, operazione 1..N eventi nel contratto minimo; operazioni distinte nello stesso progetto; ancora persistente prima dei pagamenti, anche in presenza delle regole di modifica/cancellazione NEW; `NULL` non è un gruppo comune, inventario e trattamento esplicito dei legacy non null; recuperabilità, integrità e assenza di collisioni indebite; separazione dal lineage rettifiche ed efficacia; compatibilità con ruoli. Verifiche concrete e scope UI da qualificare nel nodo, senza anticipare saldi, genealogia, dashboard o refactor.

Fonti decisive da acquisire integralmente nel futuro nodo secondo Boot Matrix e dipendenze: State/Roadmap/checkpoint, contratto P1-02, Functional Contract, schema DB, Supabase Runtime, Event Lifecycle, Retool Architecture/Runtime se coinvolti, fonti ulteriori necessarie. Letture live mirate solo sugli oggetti coinvolti; P0-01 prima di modifiche Retool. Nessun consenso Apply ereditato da questa pianificazione.

## 10. Consolidamento documentale proposto

Fonte madre della sequenza: `00_FONDAMENTA_PROGETTO/00_PROJECT_Roadmap.md` (v38 al riferimento attuale). Inserire una sezione corrente Road to Core v1.0 con obiettivo, tranche indicative, dipendenze, stime, gate BI e criteri di variazione; preservare storico e matrice baseline. Non creare una seconda Roadmap permanente.

- `00_PROJECT_State.md` v48: stato della decisione strategica, 42% invariato, M05/T1 consolidato e prossimo nodo ancora candidato fino a conferma; raccordo alla Roadmap, non duplicazione integrale.
- `00_PROJECT_Gap_Register.md` v33: chiarire G24 distinguendo Dashboard Base/qualificazione BI prima delle istanze da dashboard avanzate/verticali; verificare effettiva necessità degli altri raccordi, senza chiudere gap per decreto.
- `00_PROJECT_Functional_Contract.md` v1.1: preservare requisito CF-07 e baseline; nessuna modifica implicita. Il gate strategico BI va recepito nella Roadmap; se emerge una vera variazione dei requisiti canonici, qualificare e autorizzare separatamente.
- `00_PROJECT_Regia.md` v03, System v15, baseline architetturale v1.0, documenti runtime 01 e protocolli AIOS: nessuna riscrittura automatica; aggiornare solo se un impatto concreto rende necessario un delta autorizzato. Il checkpoint può essere assorbito e successivamente archiviato secondo Sistema Fonti, non duplicato indefinitamente.

Prossimo passaggio consigliato: nodo documentale circoscritto di consolidamento strategico prima di confermare T2, senza coding, accessi live o implementazione. Applicare procedura documentale LOGOS Modello D: leggere fonte madre/README/contratti; qualificare target e protezioni, preimage locale completa anche dirty, hash/BOM/EOL; scegliere corsia C solo per file esistenti tracciati, non protetti e basso rischio, altrimenti percorso autorizzato appropriato. Preparare postimage/diff/hash e review; nessuna copia/Apply automatica; verifica assistita o nativa secondo corsia, commit/push manuali e nuovo rebind a SHA pubblicato. Questo checkpoint non attesta alcuna di tali operazioni.

## 11. Ricevuta delle fonti e limiti

Riferimento attivo per le letture canoniche: `ab1ffdf2e341d59023d00e95dac21e6354bb64f3` (main, accesso GitHub verificato al boot della Regia R02; nessuna nuova risoluzione del branch in questa consegna).

| Fonte (path relativo alla root) | Versione/data | Provenienza e completezza nella Regia R02 |
|---|---|---|
| `UNIVERSAL_PROJECT_RUNTIME_INSTRUCTIONS.md` | v1.7 / 02-11-2026 | GitHub, lettura integrale dichiarata nel Core Boot precedente |
| `00_FONDAMENTA_PROGETTO/00_PROJECT_KERNEL_MANIFEST.md` | v07 / 28-10-2026 | GitHub, integrale; Matrix riletta nella pianificazione |
| `98_SISTEMA_TECNICO/98_PROJECT_Session_Management_Protocol.md` | v1.3 / 27-10-2026 | GitHub, integrale dichiarata al boot |
| `00_FONDAMENTA_PROGETTO/00_PROJECT_State.md` | v48 / 27-11-2026 | GitHub, integrale acquisito e letto al boot |
| `00_FONDAMENTA_PROGETTO/00_PROJECT_Roadmap.md` | v38 / 27-11-2026 | GitHub, integrale al boot; sezioni correnti richiamate per BI |
| `00_FONDAMENTA_PROGETTO/00_PROJECT_Regia.md` | v03 / 18-10-2026 | GitHub, integrale al boot |
| `00_FONDAMENTA_PROGETTO/00_PROJECT_Functional_Contract.md` | v1.1 / 28-10-2026 | GitHub, integrale al boot; CF-07/§9–10 riesaminati |
| `00_FONDAMENTA_PROGETTO/00_PROJECT_Core_Architectural_Baseline.md` | v1.0 / 27-10-2026 | GitHub, integrale durante qualificazione Road to Core |
| `00_FONDAMENTA_PROGETTO/00_PROJECT_Gap_Register.md` | v33 / 27-11-2026 | GitHub, contenuto acquisito; consultazione parziale, G24 riesaminato |
| `00_FONDAMENTA_PROGETTO/00_PROJECT_System.md` | v15 / 27-11-2026 | GitHub, contenuto acquisito; consultazione parziale |
| `98_SISTEMA_TECNICO/98_PROJECT_STP_Protocol.md` | v1.0 | GitHub, integrale nella qualificazione |
| `01_RUNTIME_LOGOS/01_LOGOS_Input_System.md` | v25 / 20-11-2026 | GitHub, acquisito; consultazione mirata, non lettura integrale attestata |
| `01_RUNTIME_LOGOS/02_LOGOS_Match_Engine.md` | v15 / 20-11-2026 | Idem |
| `01_RUNTIME_LOGOS/03_LOGOS_Event_Lifecycle.md` | v17 / 20-11-2026 | Idem |
| `01_RUNTIME_LOGOS/04_LOGOS_Retool_Architecture.md` | v33 / 27-11-2026 | Idem |
| `01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md` | v15 / 27-11-2026 | Idem |
| `01_RUNTIME_LOGOS/06_LOGOS_View_Preview_System.md` | v20 / 20-11-2026 | Idem |
| `01_RUNTIME_LOGOS/LOGOS_RETOOL_RUNTIME_REAL.md` | v31 / 27-11-2026 | Idem; fotografia documentale, non verifica live attuale |
| `01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md` | v10 / 27-11-2026 | Idem; fotografia documentale, non verifica live attuale |

Checkpoint e fonti conversazionali:

- [CHECKPOINT_LOGOS_M05_T1_CONCLUSIVO_20261127.md](https://chatgpt.com/library?file_id=libfile_fa071b6c4364819186fe70fba1d73e28&account_id=personal), Library, 82 righe, letto integralmente al boot R02; precedente alla pubblicazione R02, da interpretare con la successiva evidenza GitHub.
- [LOGOS_M05_P102_Contratto_Minimo_Qualificato_20261121.md](https://chatgpt.com/library?file_id=libfile_a677c7f29fd8819189daa54ce6b28954&account_id=personal), Library, 200 righe, acquisito integralmente nella qualificazione strategica; SHA di origine `3a52a33782e8bedad09ae81530f7680ba1806b22`, decisioni D-M05-01…06 successivamente approvate dalla Regia. Non confondere le foto storiche pre-T1 con lo stato corrente.
- Discussioni Regia precedente/R02: recupero parziale; dichiarazioni esplicite dell'utente nella R02 costituiscono la fonte delle decisioni odierne. Tracce BI del 25–27 ottobre recuperate per il presente checkpoint, non originali integrali P4/P2/E2E.

**Chiusura del checkpoint:** consegna strategica predisposta, non chiusura tecnica di un nodo né aggiornamento ufficiale State/Roadmap. Nessuna scrittura nei servizi o repository, nessun Apply, Publish, commit/push, registrazione AIOS o trasferimento conversazionale attestato. Il passo pendente è consolidamento canonico autorizzato e successiva conferma mirata del nodo M05/T2. Core ufficiale invariato: 42%.
