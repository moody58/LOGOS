# CHECKPOINT LOGOS — M05/T2

**Data:** 01/12/2026  
**Revisione:** R01  
**Nodo:** CP-LOGOS-M05-IDENTITA-OPERAZIONI-20261129-T2  
**Esito sessione:** BLOCCATA  
**Core ufficiale:** 42% invariato  
**Nodo:** APERTO

## 1. Mandato

Implementazione dell'identità persistente delle operazioni e della correlazione facoltativa degli eventi, secondo il contratto M05/P1-02 e le decisioni D-M05-02, D-M05-05 e D-M05-06.

Preservare centralità dell'evento, lifecycle, integrità storica e compatibilità con i successivi sviluppi del Core.

## 2. Fonti e provenienza

Repository: moody58/LOGOS  
Branch: main  
Riferimento documentale canonico della sessione:
88e1779ba2f268bec76c539b4c4a28f6ff1d32fc

- Universal Project Runtime v1.7.
- Kernel Manifest v07.
- Session Management Protocol v1.3.
- State v49.
- Roadmap v39.
- Gap Register v34.
- Checkpoint Road to Core v1.0, Regia R02.
- Contratto funzionale LOGOS.
- Contratto M05/P1-02.
- Checkpoint conclusivo M05/T1.
- Runtime e documentazione tecnica Retool/Supabase pertinenti.

Le acquisizioni canoniche e specialistiche sono state effettuate durante la sessione principale, Codex e Work. Nella discussione principale parte delle fonti estese è stata acquisita integralmente a livello strumentale ma consultata per sezioni pertinenti. Work ha attestato le proprie acquisizioni integrali.

Il riferimento GitHub identifica la fotografia documentale precedente all'implementazione T2.

Nessuna nuova pubblicazione documentale attestata.

## 3. Decisioni funzionali consolidate

- Identità operativa UUID persistente e distinta dall'identità dell'evento.
- Correlazione facoltativa: evento 0..1 operazioni.
- Operazione persistente associata ad almeno un evento.
- Identità non riciclabile.
- Creazione atomica dell'operazione e del primo evento.
- Correzione esplicita della correlazione degli eventi NEW, nel rispetto della cardinalità minima.
- Immutabilità degli eventi terminali preservata.
- Nessuna assegnazione retroattiva implicita.
- Correlazione applicativa facoltativa ed espandibile.
- Identità operativa distinta da rettifica e rilevanza economica.

## 4. Prepare SQL e qualificazione specialistica

R03 costituisce il candidato congelato.

Dimensione: 12686 byte.

SHA-256:
631d37af2a51d2ae4955082988cfd7ad8420583e6a4442fbe9917f1ec320feeb

Pacchetti da conservare:
- LOGOS_M05_T2_PREPARE_R03_LAB_20261130.zip
- LOGOS_M05_T2_R03_QUALIFICA_REST_20261130.zip
- LOGOS_M05_T2_RETOOL_PREPARE_20261130.zip

Prove specialistiche acquisite:
- PostgreSQL locale 17.12: 22/22 PASS.
- PostgREST locale 16.6: 19/19 PASS.
- Atomicità REST: 7/7 PASS.
- Prepare Retool: manifest 50/50 PASS.
- Simulazioni Retool: 22/22 PASS.

Le prove locali non attestano l'effettiva esposizione della Data API remota.

## 5. Implementazione Supabase

Target:
logos_template

Project ref:
utvwefciuxtwoqvvcwel

PostgreSQL remoto: 17.6.

Migrazione registrata:
20261130211923

Nome:
logos_m05_t2_operation_identity_r03

Apply SQL autorizzato ed eseguito una sola volta mediante apply_migration.

Esito: SUCCESS.

Verify indipendente strutturale: PASS.

Installati:
- public.operations.
- Conversione events.reference_id a UUID nullable.
- Foreign key RESTRICT.
- Indice parziale reference_id.
- Sei trigger T2.
- Cinque funzioni T2.
- Due RPC operative.
- RLS e privilegi previsti.

Nessun backfill.

## 6. Baseline dati verificata

Ultimo Verify indipendente: 01/12/2026, ore 15:50 CET.

Projects: 38  
Entities: 33  
Events: 272  
Operations: 0

Tutti i 272 reference_id NULL.

Impronte MD5 dei dati:

Projects:
722f8af91a92bc7b723c47efbd575ccf

Entities:
f71aa1e73f609d46e96ed93668c88b30

Events:
639b3edf4d05ee8c48cdb4751fe99823

Lifecycle guard:
910bc4cd3b8c949de2fda112e2f8a41d

RPC update_event_status:
04c9ebd176ef8bfbb68c7da2c6a625f0

Impronte identiche alla baseline.

Nessuna alterazione rilevata nei dati LOGOS.

## 7. Prepare Retool

Applicazione Classic: Logos.

UUID:
18ea4684-29de-11f1-b868-0b05f2d402b2

Pagina: page1.

Risorsa:
supabase_api_secure_test

UUID:
8630d849-f250-4840-a005-47810223f6ea

Ambiente Retool: production.

Delta:
- 16 nuovi componenti.
- 17 componenti esistenti interessati.
- Ordine operativo definito in ORDINE_APPLY_RETOOL.json.

Source Guard PASS attestato da Work.

Export 55 identico alla preimage 54.

Dimensione: 616951 byte.

SHA-256:
ab01d82c612e39eb4f89c3a2da7f3a82312d9070f7a28453807f25df6185b3e3

Apply autorizzato ma NON ESEGUITO.

Fixture UAT autorizzate ma NON CREATE.

Residui delle due identità operative UAT persistenti accettati dall'utente.

## 8. Impedimento REST

GET events_new funziona ed espone reference_id.

GET /rest/v1/operations?limit=1&select=id

Esito persistente:
HTTP 404 — PGRST205.

Messaggio:
Could not find the table 'public.operations' in the schema cache.

Discovery OpenAPI qualificata mediante la medesima risorsa REST.

HTTP 200, Swagger 2.0.

Assenti:
- /operations
- /rpc/logos_t2_start_operation
- /rpc/logos_t2_set_event_reference

Gli oggetti sono presenti nel catalogo PostgreSQL e i privilegi previsti per service_role sono verificati.

Nessuna RPC T2 invocata sul target remoto.

Causa radice NON IDENTIFICATA.

## 9. Diagnostica e interventi eseguiti

### Reload schema

NOTIFY pgrst, 'reload schema';

Una sola esecuzione autorizzata.
Nessun errore restituito.
Nessuna risoluzione di PGRST205.

Astra ha successivamente riportato evidenza della ricezione del messaggio da parte di PostgREST, senza conferma del completamento del caricamento del nuovo catalogo.

### Coda notifiche

SELECT pg_notification_queue_usage();

Una sola esecuzione autorizzata.
Risultato: 0.
Nessuna risoluzione REST.

### Revisione indipendente Astra 6.2

Individuata una transazione PostgREST 14.5 aperta dal 07/09/2026.

PID: 699736.
Ruolo: authenticator.
Stato: idle in transaction.
Backend xmin: 2505.

La connessione bloccava il processo Storage PID 766690, impegnato nella creazione concorrente di un indice.

Anomalia verificata indipendentemente dalla discussione principale.

### Terminazione mirata

Source Guard: PASS.

Terminazione esclusiva del PID 699736, autorizzata dall'utente.

Una sola esecuzione.
Esito true.
Nessun retry.

Verify:
- Backend originale non più presente.
- Zero sessioni ancora bloccate dal PID.
- Processo Storage precedentemente bloccato non più presente.
- Integrità dati LOGOS preservata.

Esito finale dell'indice Storage NON VERIFICATO.

### Gate REST successivo

Una sola esecuzione GET operations.

HTTP 404 — PGRST205 persistente.

Discovery OpenAPI non ripetuta dopo la terminazione, per rispetto dello STOP.

La relazione causale tra la transazione anomala e il blocco REST T2 non è dimostrata.

Request ID storico riportato da Astra:
01a2320c-bbd8-7214-9314-163caa624b0d

## 10. Stato finale applicativo

Query diagnostiche temporanee rimosse e assenza verificata da Work.

Nessun delta T2 applicato alla Draft.

Nessuna fixture UAT creata.

Nessuna modifica della risorsa Supabase o della credenziale.

Nessun Publish.

Nessun rollback della migrazione R03.

Nessun ulteriore reload o riavvio.

## 11. Limiti e anomalie residue

- Causa radice dell'esposizione REST mancante non identificata.
- PostgREST remoto 14.5, differente dalla versione 16.6 del laboratorio.
- Disponibilità remota delle RPC non verificata.
- Runtime applicativo T2, desktop e Safari iPhone non collaudati.
- Concorrenza generica delle modifiche ai contenuti fuori scope.
- Raccomandazione di sicurezza sulla credenziale rinviata per decisione dell'utente.
- Assistenza Supabase non ancora attivata.

Il nodo non soddisfa i criteri di chiusura funzionale.

## 12. Valutazione metodologica

Il pilota ha prodotto risultati positivi nella qualificazione specialistica, nell'Apply mediante connettore Supabase e nella revisione indipendente.

Criticità:
- Gate REST remoto qualificato troppo tardi.
- Differenza tra laboratorio e ambiente gestito.
- Frammentazione tra chat standard, Codex e Work.
- Costo operativo elevato dei trasferimenti e della diagnostica.
- Mancato raggiungimento dell'obiettivo funzionale.

Il PASS strutturale SQL non sostituisce il PASS end-to-end.

## 13. STOP e condizioni di ripresa

SESSIONE BLOCCATA sull'Apply Retool.

Conservare integralmente Prepare, sorgenti, prove e consensi.

Non ripetere:
- Preparazione SQL e Retool.
- Test locali già validi.
- Diagnostica REST già conclusa.
- Interventi infrastrutturali senza nuove evidenze.

Condizione di ripresa:
nuova evidenza discriminante sulla mancata esposizione delle superfici T2, oppure percorso alternativo espressamente qualificato e approvato.

Il successivo passo operativo rimane il Gate REST, seguito dal delta Retool già preparato.

Verificare eventuali variazioni materiali di preimage e target intervenute nel frattempo, senza ricalcolare indiscriminatamente il lavoro.

La scelta di attività indipendenti o modifiche architetturali compete alla Regia LOGOS.

**Core ufficiale 42% invariato.**

**Nodo M05/T2 aperto.**

Checkpoint predisposto nella discussione. Archiviazione, consolidamento documentale e pubblicazione GitHub non ancora eseguiti.