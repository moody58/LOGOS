# LOGOS_SUPABASE_RUNTIME_REAL
Versione: v22

DATA: 2027-01-01

## Prove M10

### T2 · verifica degli effetti e della contesa

Le prove del 30 dicembre 2026 – 1° gennaio 2027 riguardano `logos_template` e i [flussi della Draft](LOGOS_RETOOL_RUNTIME_REAL.md#draft-m10). Le sigle in questa sezione appartengono a T2.

| Fase | Risultato osservato |
| --- | --- |
| R04 | Installato il registro T2. Una chiusura seguita da un invio tardivo ha impedito l’effetto con rollback della prova. |
| R06 e R07 | In laboratorio PostgreSQL 17 e trasporto simulato, risposta persa dopo commit, ripresa in un’altra sessione, ripresentazione esplicita e salvataggio composto con ruoli. R07-A concede EXECUTE su t2_digest e t2_lookup a logos_retool_t2. |
| R08 | EXECUTE su t2_act a logos_retool_t2 e su logos_t3.save_event a logos_m10_owner. Due chiamate identiche nella stessa transazione hanno prodotto una sola bozza e una sola ricevuta. Rollback verificato separatamente. |
| R09 | In Preview, prima lettura nella stessa istruzione inconcludente. Controllo corretto sulla ricevuta restituita, rollback e verifica indipendente senza residui. |
| R10 e R12 | Il salvataggio persistente ha prodotto l’evento informativo `46910ee8-16a3-4fe0-b3e8-ad1106b877f5` e la richiesta `9dba9cc6-6301-42ce-8e0d-7410c0f90f6e`. Dopo i due PASS personali risulta una sola copia, stato WRITTEN e una sola decisione. La richiesta di approvazione è `67588495-680f-423c-b24c-80be4c437e8a`. Entrambe le ricevute T2 sono done e coerenti con il proprio UUID. |

**Dati di collaudo.** Escludere dalle letture operative la riga sintetica R10 sopra identificata, senza importo, unità, progetto, soggetto o Operation. Conservare anche le esclusioni storiche T1. Il secondo PASS riguarda la consultazione di un riferimento predisposto su iPhone. Non implica una terza scrittura.

**R12 · due sessioni PostgreSQL.** Due esecuzioni scriventi su UUID sintetico con rollback esplicito sono arrivate in sequenza. Non provano la contesa. Il controllo separato ha trovato zero eventi, zero esiti per il riferimento sintetico e nessuna abilitazione temporanea SET residua. Un successivo tentativo di scrittura concorrente tramite Retool è stato bloccato prima dell’esecuzione.

Sulla risorsa PostgreSQL di Retool sono state quindi osservate due transazioni sovrapposte, limitate alla stessa espressione di lock di `t2_act`, senza invocare la mutazione. Il 1° gennaio 2027 il backend 4099110 ha acquisito il blocco alle 16:58:42.943 UTC e terminato alle 16:58:44.945. Il backend 4099112 ha ottenuto false alle 16:58:42.963. Il corpo verificato di `t2_act` restituisce `busy` in quel ramo, prima della scrittura. Questa conclusione deriva dal codice e dal lock osservato. Non è stato osservato un ritorno busy da due salvataggi simultanei completi. Le contese di T1 restano evidenze distinte.

### T1 · prove e accessi precedenti

**Supabase logos_template · `utvwefciuxtwoqvvcwel`.** Riscontri documentati nelle ricevute del 27–29 dicembre 2026. Nessuna nuova interrogazione per il consolidamento. [Contratti R04](05_LOGOS_Database_Schema.md#schema-m10) · [Flusso Classic](LOGOS_RETOOL_RUNTIME_REAL.md#draft-m10)

[Definizioni delle 13 funzioni interne e delle sette API](#definizioni-dal-catalogo-r04-d)

| Lotto applicato una volta | Migrazione | Casi sintetici | Riscontro |
| --- | --- | ---: | --- |
| R04-A | `20261227200805 logos_m10_review_r04a` | 28/28 | Snapshot, decisione e ricevuta. Rifiuti su variazione di importo o sole coppie e rollback forzato dopo la transizione. |
| R04-B | `20261227202323 logos_m10_revisions_r04b` | 53/53 | Versioni, cambi di periodo e ruolo, importi esatti, minuti, duplicati, cancellazione e ripristino dell’ultimo contenuto. |
| R04-C | `20261227204042 logos_m10_refunds_r04c` | 60/60 | Parziali e totali, direzione, fonte e versione, eccedenze e incoerenze. Prova 59 con errore FK indotto fra approvazione e legame. |
| R04-D | `20261228135915 logos_m10_retool_api_r04d` | 55/55 | Sette funzioni con ruolo applicativo, campi riservati, concorrenza logica e paginazione 25 + 3. Prova 10 fermata e corretta nella sola attesa da 22023 a P0001 per invalid_snapshot. Nessuna seconda applicazione. |

**196/196 con rollback.** Nessun residuo delle fixture sintetiche nei controlli conclusivi. Restano le migrazioni. In R04-A la prima prova seriale e il percorso senza lock visibile non dimostravano sovrapposizione. A parte, le contese verificate per A/B/C/D hanno dato rispettivamente 1/2/3/3 risposte 55P03 senza effetti. Non sommare queste prove, simulazioni e UI ai 196 casi. Nessun collaudo scrivente simultaneo con due operatori.

### Accessi osservati

- R04-A limita il ruolo interno sulla tabella eventi alla lettura di 16 colonne e all’aggiornamento di status con due policy. `review_receipts` è privata tramite ACL, RLS disattivata. R04-B e C attestano RLS e policy SELECT/INSERT per `logos_m10_owner` su revisions, revision_pairs e refund_links. L’inserimento guidato passa da una funzione dedicata di proprietà T3. Nessun INSERT diretto su events per il ruolo M10.
- R04-D documenta sette funzioni SECURITY DEFINER con search_path vuoto e owner `logos_m10_owner` NOLOGIN NOBYPASSRLS. USAGE API e sette EXECUTE senza delega per `logos_retool_t2`. Nessun accesso diretto agli interni M10 o UPDATE status per tale ruolo. BYPASSRLS preesistente del ruolo condiviso invariato. Nessuna identificazione univoca dell’operatore. Nessun accesso API per anon, authenticated o service_role. Il privilegio di service_role sulla precedente RPC resta distinto.
- Il 28 dicembre alle 14:00:11 UTC la risorsa PostgreSQL `supabase_pg_t2` (`5f30c0db-ffe3-404c-b5ea-1ca6cbea3802`, production) ha verificato in lettura ruolo, READ COMMITTED, apertura mascherata, 17 attivi, zero annullati, dettaglio, pagina e richiesta ignota. Nessuna scrittura Retool in R04-D.

### Dati persistenti R06

**Escludere `M10R06E5AD` dalle analisi operative dei dati grezzi.** Nessuna pulizia autorizzata. Tra le 20:24 e le 20:39 UTC del 28 dicembre gli eventi sono passati da 285 a 288. Impronte invariate per eventi precedenti, anagrafiche e Operation. Due NEW dedicate e un rimborso generato. Inserimento diretto di partecipazione negato senza modifica ACL.

- Incasso `e5adf624-320e-4079-8dff-2f2358a5ff28` WRITTEN originale 40,1234 €. CORRECT v1 a 42,1234 € con una partecipazione aggiunta e motivo nullo. CANCEL v2 finale.
- Spesa `839de442-2be1-46df-9b71-846e6f42705e` WRITTEN di 12,1234 €, legata alla v1 dell’Incasso con ruolo ereditato. Il client aveva fermato 42,1235 € prima dell’invio. Residuo 30,0000 €, poi 42,1234 € dopo CANCEL, 30,0000 € dopo RESTORE, infine CANCEL v3 prima dell’annullamento della fonte. Zero attivi e due annullati per il tag.
- Evento `d1747a81-40d9-4dfa-a615-e5087080230c` ERROR. Il primo conflitto sulla nota ha lasciato NEW senza ricevuta. Il riferimento `2343a98e-9ea9-442d-9d07-838a5bb0feb0` è stato riconciliato separatamente. R06.1 ha gestito il conflitto inverso e lo scarto definitivo da una nuova revisione.

**Otto azioni UI riuscite, nove UUID distinti.** Tre ricevute di decisione inclusa quella interna al rimborso, cinque revisioni e un legame. Rilettura del 29 dicembre alle 05:43:35 UTC. In R09 il ruolo del connettore SQL non aveva EXECUTE su command_result. La risorsa dell’app ha ritrovato 9/9 richieste alle 12:15:12 UTC. R10 alle 12:57:45 UTC ha riscontrato per il solo tag gli stessi tre eventi e gli stessi nove UUID, senza attestare il resto del database.

| Richiesta | Famiglia | Effetto | Destinatario |
| --- | --- | --- | --- |
| `2319002b-cef2-48c4-8fd5-7302f7679270` | review | WRITTEN | `e5adf624-320e-4079-8dff-2f2358a5ff28` |
| `7621ae6d-1b61-4708-adb0-633c96aa74b5` | revision | CORRECT v1 | `e5adf624-320e-4079-8dff-2f2358a5ff28` |
| `300fc24e-4c86-4eaf-8981-0a4b99f2fb7c` | review | WRITTEN | `839de442-2be1-46df-9b71-846e6f42705e` |
| `b438010a-e2a2-4889-b996-e0b5459e9472` | refund | REFUND da v1 | `e5adf624-320e-4079-8dff-2f2358a5ff28` |
| `cc7d3d36-a1c8-4e59-98bb-12bf6a33c023` | revision | CANCEL v1 | `839de442-2be1-46df-9b71-846e6f42705e` |
| `e23ff6d5-54be-4608-baeb-720f6495fd91` | revision | RESTORE v2 | `839de442-2be1-46df-9b71-846e6f42705e` |
| `8284a666-7754-4bea-a04c-7f840f194273` | revision | CANCEL v3 | `839de442-2be1-46df-9b71-846e6f42705e` |
| `2010b4fe-cb2f-41fd-b41b-35da0c5a3f84` | revision | CANCEL v2 | `e5adf624-320e-4079-8dff-2f2358a5ff28` |
| `e2e78444-60ff-498c-9e6e-7c7bc7c10cf9` | review | ERROR | `d1747a81-40d9-4dfa-a615-e5087080230c` |

## Prove M06

**Supabase logos_template** `utvwefciuxtwoqvvcwel`. Evidenze trasferite al 26 dicembre 2026. Migrazione R05 già applicata. Il [contratto della guardia](05_LOGOS_Database_Schema.md#guardia-m06) riguarda solo NEW → WRITTEN. La RPC storica di stato opera per UUID. Non protegge atomicamente la versione revisionata.

| Prova | Riscontro | Persistenza |
| --- | --- | --- |
| R05 SQL | 26 transizioni con update_event_status, poi modifica simultanea respinta e transizione ERROR sulla ventisettesima riga | Rollback verificato per tutti i 27 UUID. Restano funzione, revoche e trigger. |
| R05 Chrome | Evento senza data a zero euro rifiutato dopo Confermo. NEW invariato alla rilettura | Fixture 475ae992-bdf0-4592-898a-e51060ccbb32 eliminata. I 284 eventi rilevati allora precedono R07. |
| SQL positivo | Incasso 0,0012 del 04/04/2026 passato a WRITTEN | Rollback |
| R07 Chrome e SELECT indipendente | Incasso 12,3456 del 04/04/2026, input invariato, NEW → WRITTEN. updated_at invariato | 222 → 223 → 222 NEW. Totale 284 → 285. Impronte dei 284 eventi precedenti invariate. |

**Escludere dalle analisi operative** la fixture terminale `9ca4c09f-0056-495e-920a-ee17e2b4f020`. Il controllo R05 aveva trovato 183 NEW senza tipo e due incompleti da correggere per l’approvazione. Nessuna bonifica generale. R08 non ha inviato eventi.

### Interrogabilità VF-07 limitata

Le SELECT usano CTE sintetiche, senza installare viste o dashboard. Per il primo progetto risultano 25 euro in entrata, 1,1234 in uscita e 135 minuti. Per il secondo 0,0012 in uscita e 90 minuti. I 31 euro senza progetto restano separati. NEW escluso. Sommare prima della formattazione dà 0,0049 + 0,0049 = 0,0098.

ADEXIMA separa 100 entrate, 20 uscite e 150 minuti. ASPRI attribuisce 300 ad A. MyLAB distingue 25 entrate di aprile e 25 senza data, con 6 in uscita, senza duplicare per ruolo. Nessuna quota implicita. Proiezioni e BI restano M13.

### Copia documentale della migrazione applicata

Il primo blocco crea la funzione e il trigger e controlla le ACL. Il blocco che dichiara ids esegue il collaudo con rollback interno. Il testo seguente conserva entrambe le parti per riscontro, senza richiesta di esecuzione. Impronta sul sorgente UTF-8/LF con terminatore.

### `20261226121154_logos_m06_written_guard_r05.sql`

4828 byte · SHA-256 `2ec83e0c88cda89e4dff20e6aacdf2943de389cbd972b262360d42adaad154b1`

````sql
DO $deployment$
BEGIN
PERFORM set_config('lock_timeout','3s',true);
EXECUTE $create$CREATE FUNCTION public.logos_m06_written_guard() RETURNS trigger LANGUAGE plpgsql SECURITY INVOKER SET search_path=pg_catalog AS $fn$
DECLARE reason text;
BEGIN
 reason := CASE
 WHEN NEW.type IS NULL OR NEW.type NOT IN ('Spesa','Incasso','Tempo','Evento') THEN 'tipo'
 WHEN NEW.raw_input IS NULL OR NEW.raw_input !~ '[^[:space:]]' THEN 'testo'
 WHEN NEW.event_date IS NOT NULL AND NOT isfinite(NEW.event_date) THEN 'data'
 WHEN NEW.type <> 'Evento' AND NEW.event_date > (statement_timestamp() AT TIME ZONE 'Europe/Rome')::date THEN 'futuro'
 WHEN NEW.type='Evento' AND NEW.amount IS NULL AND NEW.unit IS NULL THEN NULL
 WHEN NEW.amount IS NULL OR NEW.unit IS NULL THEN 'incompleto'
 WHEN NEW.amount::text IN ('NaN','Infinity','-Infinity') OR NEW.amount<=0 THEN 'valore'
 WHEN NEW.type IN ('Spesa','Incasso','Evento') AND NEW.unit='euro' AND NEW.amount=trunc(NEW.amount,4) THEN NULL
 WHEN NEW.type IN ('Tempo','Evento') AND NEW.unit='minuti' AND NEW.amount=trunc(NEW.amount) THEN NULL
 ELSE 'unita_precisione' END;
 IF reason IS NOT NULL THEN
  RAISE EXCEPTION 'LOGOS_M06: %',reason USING ERRCODE='23514';
 END IF;
 RETURN NEW;
END;
$fn$;$create$;
REVOKE ALL ON FUNCTION public.logos_m06_written_guard() FROM PUBLIC, anon, authenticated, service_role;
CREATE TRIGGER events_m06_written_guard AFTER UPDATE ON public.events
 FOR EACH ROW WHEN (OLD.status='NEW' AND NEW.status='WRITTEN')
 EXECUTE FUNCTION public.logos_m06_written_guard();

BEGIN
 IF EXISTS (SELECT 1 FROM pg_proc p CROSS JOIN LATERAL aclexplode(coalesce(p.proacl,acldefault('f',p.proowner))) a
 WHERE p.oid='public.logos_m06_written_guard()'::regprocedure AND a.grantee<>p.proowner) THEN RAISE EXCEPTION 'unexpected privileges'; END IF;
END;


DECLARE
 ids uuid[] := ARRAY[]::uuid[]; v record; target uuid; accepted boolean; n integer:=0; err_id uuid;
BEGIN
 BEGIN
 FOR v IN WITH cases AS (
SELECT src.*, 'prova'::text raw_input FROM (values
('Spesa',0.0001,'euro',true),('Incasso',1.23450,'euro',true),('Tempo',90.00,'minuti',true),
('Evento',NULL,NULL,true),('Evento',13,'euro',true),('Evento',15,'minuti',true),
('Spesa',0.00001,'euro',false),('Spesa',1.23451,'euro',false),('Spesa',0,'euro',false),('Incasso',-1,'euro',false),
('Spesa','NaN'::numeric,'euro',false),('Spesa','Infinity','euro',false),('Spesa','-Infinity','euro',false),
(NULL,2,'euro',false),('Tempo',1.1,'minuti',false),('Tempo',2,'euro',false),('Spesa',1,'minuti',false),
('Evento',1,NULL,false),('Evento',NULL,'minuti',false),('Evento',1,'ore',false),('Spesa',NULL,NULL,false),
('Incasso',123456789012345678901.1234,'euro',true)
) src(type,amount,unit,ok)), samples AS (
select *,null::date event_date from cases union all
select 'Tempo',1,'minuti',false,'test',date '9999-12-31' union all
select 'Evento',null,null,true,'test',date '9999-12-31' union all
select 'Evento',null,null,false,'test','infinity'::date union all
select 'Spesa',1,'euro',false,' ',date '2026-04-04')
 SELECT * FROM samples LOOP
   INSERT INTO public.events(raw_input,type,unit,amount,event_date,status)
   VALUES(v.raw_input,v.type,v.unit,v.amount,v.event_date,'NEW') RETURNING id INTO target;
   ids:=array_append(ids,target); accepted:=true;
   BEGIN
     PERFORM public.update_event_status(target::text,'WRITTEN');
   EXCEPTION WHEN check_violation THEN
     IF SQLERRM NOT LIKE 'LOGOS_M06: %' THEN RAISE; END IF;
     accepted:=false;
   END;
   IF accepted IS DISTINCT FROM v.ok OR NOT EXISTS (
     SELECT FROM public.events WHERE id=target AND status=CASE WHEN v.ok THEN 'WRITTEN' ELSE 'NEW' END
   ) THEN RAISE EXCEPTION 'M06 failure %',v; END IF;
   n:=n+1;
 END LOOP;
 IF n<>26 THEN RAISE EXCEPTION 'M06 cases %',n; END IF;
 INSERT INTO public.events(raw_input,type,amount,unit) VALUES('M06R05','Tempo',60,'minuti') RETURNING id INTO err_id;
 ids:=array_append(ids,err_id);
 BEGIN
   UPDATE public.events SET status='WRITTEN',amount=1.5 WHERE id=err_id;
   RAISE EXCEPTION 'invalid simultaneous edit allowed';
 EXCEPTION WHEN check_violation THEN
   IF SQLERRM NOT LIKE 'LOGOS_M06: %' THEN RAISE; END IF;
 END;
 IF NOT EXISTS (SELECT FROM public.events WHERE id=err_id AND amount=60 AND status='NEW') THEN RAISE EXCEPTION 'partial change'; END IF;
 UPDATE public.events SET type=NULL,amount=NULL WHERE id=err_id;
 PERFORM public.update_event_status(err_id::text,'ERROR');
 IF NOT EXISTS (SELECT FROM public.events WHERE id=err_id AND status='ERROR') THEN RAISE EXCEPTION 'ERROR transition'; END IF;
 RAISE EXCEPTION USING ERRCODE='Z0501',MESSAGE='rollback M06 cases';
 EXCEPTION WHEN SQLSTATE 'Z0501' THEN
   IF SQLERRM <> 'rollback M06 cases' THEN RAISE; END IF;
 END;
 IF cardinality(ids)<>27 OR EXISTS(SELECT FROM public.events WHERE id=ANY(ids)) THEN RAISE EXCEPTION 'rollback failure'; END IF;
END;
END;
$deployment$;
````

## Riscontri D-M05-05

**PASS integrativo del 20 dicembre 2026.** Il checkpoint della discussione operativa riporta evidenze LIVE e tre verifiche indipendenti Supabase. Il consolidamento documentale riusa questi riscontri senza ripetere il collaudo. La review conclusiva ha confermato D-M05-05, VF-04, CF-03 e M05.

Su `logos_template` (`utvwefciuxtwoqvvcwel`), la risorsa PostgreSQL Retool `supabase_pg_t2` (`5f30c0db-ffe3-404c-b5ea-1ca6cbea3802`) ha usato il login `logos_retool_t2` e le routine `logos_t3.save_event`, `logos_t3.set_operation_roles` e `logos_t3.read_roles`.

| Fixture · prefisso `LOGOS M05 D05 20261220` | Identificativo | Attribuzione o stato |
| --- | --- | --- |
| Entity A | `b5429821-61c0-4d60-b37d-dbe132567d9a` | Partecipante iniziale |
| Entity B | `89880296-e6f7-46cd-8bbe-5493eacaa2f6` | Partecipante subentrante |
| Operation | `92438397-c79d-47f1-a121-5a3747281398` | A → B nel ruolo `collaudo_al10_20261209_a` |
| ANCORA | `e52d9b90-94b5-43b7-89fc-0372456e9994` | NEW, importo NULL |
| VERSAMENTO | `5540c44b-b8b7-4683-ad96-999ac15a611d` | NEW, importo 300, unit `euro`, primaria A e partecipazione Event A |

| Ora UTC | PID | Riscontro indipendente |
| --- | --- | --- |
| 10:57:38 | 2779166 | Prenotazione con ancora senza incasso e partecipazione Operation A. |
| 10:57:49 | 2779167 | Versamento sulla stessa Operation con primaria A e ruolo Event A. |
| 10:58:01 | 2779168 | A lascia il ruolo Operation e subentra B. Il versamento resta integralmente attribuito ad A. |

Chiusura di A e apertura di B coincidono a `2026-12-20 10:58:01.102769 UTC`. `set_operation_roles` restituisce `changed = true`. `read_roles` conferma A nello storico e B corrente. Gli MD5 delle righe Event restano invariati al cambio di soggetto, `3c6c218c44c0f180b07540a84d4d2256` per ANCORA e `9fe9d3e6001d92e004f7faf0552a2e98` per VERSAMENTO.

**Delta osservato nel collaudo** — Events 282 → 284, Operations 4 → 5, Operation roles 4 → 6, Event roles 4 → 5. Nessuna nuova Entity o Project prevista. Nessuna migrazione, modifica della Draft, Publish o cleanup. L’autorizzazione tecnica è stata utilizzata per questa prova.

Il riscontro riguarda correlazione, routine applicative e persistenza degli Event NEW. Restano esclusi contabilizzazione definitiva, workflow settoriali e nuova verifica grafica. Escludere tutte le fixture sintetiche e i ruoli di prova dalle derivazioni delle istanze.

## Riscontri M05/T4

**PASS tecnico-funzionale per D-M05-04, percorso A.** Evidenze del 20 dicembre 2026 trasferite dalla discussione principale. Su `logos_template` (ref `utvwefciuxtwoqvvcwel`) sono state verificate le migrazioni T3 `20261208200108` e `20261209204919`, le FK RESTRICT e l’unicità attiva Project–Entity–ruolo. Riuso del catalogo e delle partecipazioni T3 senza nuove tabelle, routine, migrazioni, privilegi o ruoli tecnici.

La risorsa PostgreSQL `supabase_pg_t2` (`5f30c0db-ffe3-404c-b5ea-1ca6cbea3802`) di Retool Classic Logos (`18ea4684-29de-11f1-b868-0b05f2d402b2`) ha veicolato le chiamate. Supabase ha fornito il riscontro indipendente della persistenza. Resta la Draft T3 verificata, export 63 con 278 oggetti e `page.id 530323101`. Nessuna modifica applicativa o Publish. Le [prove desktop e Safari](LOGOS_RETOOL_RUNTIME_REAL.md#collaudo-integrato-r01) restano valide per i soli casi T3. Nessun nuovo collaudo grafico T4.

Al primo tentativo di associazione l’ordine dei parametri posizionali nella query della risorsa Retool era errato. Riconciliata l’assenza di scritture e verificata in lettura la correzione, il tentativo successivo autorizzato è riuscito. L’anomalia riguardava il trasporto.

### Fixture sintetiche T4

| Provenienza | Oggetto | Identificativo |
| --- | --- | --- |
| T3 | Ruoli Project riutilizzati | `collaudo_al10_20261209_a` e `collaudo_al10_20261209_b` |
| T3 | Entity A | `b5429821-61c0-4d60-b37d-dbe132567d9a` |
| T3 | Entity B | `89880296-e6f7-46cd-8bbe-5493eacaa2f6` |
| T4 | P1 · `[LOGOS T4 20261220] Cucciolata 01` | `45645206-a6d1-4633-b6d0-132135a4472b` |
| T4 | P2 · `[LOGOS T4 20261220] Cucciolata 02` | `77d968d6-9bb8-4ddb-86a4-4b76420e81fc` |
| T4 | `[LOGOS T4 20261220] Entità C - Rettifica` | `d70f991e-d10a-4422-b74e-97ea17737126` |
| T4 | NEW su P1 | `9b1fcb2c-e6c8-4144-bafe-f32767b7e162` |
| T4 | NEW su P1 | `b309de72-ac63-418e-9949-50fdedc40b54` |

Entrambi i Project hanno `parent_project_id` NULL. Entrambi gli eventi hanno Entity primaria e `reference_id` NULL. Il template è un ambiente di prova. Escludere dalle future derivazioni tutte le fixture sintetiche, le partecipazioni correnti e storiche di prova e i ruoli di collaudo, inclusi quelli riutilizzati. Nessun cleanup T4 effettuato o autorizzato. La pulizia richiede procedura e autorizzazione specifiche.

### Prove sulle relazioni stabili multiple

Il [conteggio per coppia](05_LOGOS_Database_Schema.md#conteggio-per-coppia-in-m05t4) è circoscritto a P1 e P2.

| Prova | Esito | Riscontro |
| --- | --- | --- |
| T4-01 · Rappresentazione | PASS LIVE | P1 e P2 associati entrambi ad A e B in ruoli distinti. |
| T4-02 · Persistenza e recuperabilità | PASS LIVE | Scrittura con `set_project_roles`, lettura con `read_roles` e verifica indipendente su Supabase. |
| T4-03 · Conteggio univoco | PASS LIVE | A–B conta due Project distinti. |
| T4-04 · Indipendenza dagli eventi | PASS LIVE | Dopo l’aggiunta dei due NEW al solo P1, P2 senza eventi, A–B resta a 2. |
| T4-05 · Rettifica e storico | PASS LIVE | Su P2 chiusura di A e apertura di C allo stesso istante, con B conservata. Quattro partecipazioni correnti e una storica chiusa nel lotto. |
| T4-06 · Incompletezza e ambiguità | PASS in simulazione SQL read-only | Varianti delle partecipazioni reali con posizione mancante, duplicata o ambigua, stesso soggetto nelle due posizioni o altra configurazione non qualificabile escluse dal conteggio. Nessuna prova LIVE di rifiuto in scrittura. |

La transizione di P2 è avvenuta il `2026-12-20 08:44:55.202235 UTC`. Un microsecondo prima, A–B contava 2 Project. Alla transizione e nelle letture successive A–B conta 1 (P1) e C–B conta 1 (P2), per 2 Project qualificati. Prima e dopo la rettifica, l’impronta dei soli due eventi è rimasta `49804da17f7a401ac45681357f26ba33`, calcolata con `md5(string_agg(to_jsonb(e)::text,',' order by e.id))`.

## Supabase M05/T3

**PASS acquisito su `logos_template`**, ref `utvwefciuxtwoqvvcwel`. Installazione e Verify di `20261208200108 / logos_m05_t3_participation_roles_r03` e, dopo riconciliazione, `20261209204919 / logos_m05_t3_catalog_admin_r01`. Le evidenze sono riferite alle rispettive esecuzioni. Il consolidamento non ripete le prove. [Schema e funzioni](05_LOGOS_Database_Schema.md#partecipazioni-con-ruolo)

### Privilegi e provisioning T3

Lo schema `logos_t3` appartiene a postgres. Il proprietario degli oggetti è `logos_t3_owner`, NOLOGIN, NOINHERIT, senza superuser, creazione ruoli o database né replica, con BYPASSRLS. Il privilegio rende rilevante il perimetro delle funzioni SECURITY DEFINER. Il ruolo conserva USAGE sullo schema e perde CREATE. Il grant temporaneo con SET viene revocato. Rimane la membership amministrativa preesistente di `postgres` in `logos_t3_owner`, concessa da `supabase_admin` con ADMIN attivo, INHERIT e SET disattivati. Le dipendenze in public usano grant di colonna su events, operations e projects e l’esecuzione di `logos_t2_start_operation`.

Il login `logos_retool_t2` ha USAGE nello schema privato ed EXECUTE sulle sole cinque funzioni applicative T3 con search_path vuoto. Nessun accesso diretto alle tabelle, alla vista, al tipo o alle routine interne T3. Revoche nello schema per PUBLIC, anon, authenticated e service_role. Le autorizzazioni T2 restano distinte.

Il provisioning consente a `postgres` SELECT sul catalogo, INSERT su scope, code, label ed enabled e UPDATE solo su label ed enabled. Non concede DELETE né cambio della chiave. La membership temporanea usata per il grant è revocata nella stessa transazione con verifica delle ACL e ripristino delle membership. Nessuna estensione del login applicativo. Il catalogo universale nasce vuoto. Le voci sintetiche non sono valori iniziali del Core.

Il [testo del provisioning](#provisioning-amministrativo-del-catalogo) conserva autorizzazioni e asserzioni esatte del registro migrazioni.

### Gate AL-10 e riscontri

AL-10/01–05 PASS attraverso `supabase_pg_t2`, con qualificazione di accesso, tipi e operazioni per `role_catalog`, `read_roles`, `save_event`, `set_operation_roles` e `set_project_roles`. Acquisiti casi positivi, no-op e rifiuto atteso. La verifica del trasporto vale per la risorsa PostgreSQL. Non attesta nuove esposizioni PostgREST. [Configurazioni Retool](LOGOS_RETOOL_RUNTIME_REAL.md#query-della-draft-t3)

Le prove locali precedenti comprendono 14 simulazioni funzionali, 10 prove PGlite e otto prove PostgreSQL 17.12 multibackend. Queste ultime coprono concorrenza, finalizzazione, DELETE NEW, protezione differita dell’ultima ancora, rollback atomico e rilettura indipendente al COMMIT con profilo applicativo locale. Le prove locali restano distinte dai Verify sull’installazione.

### Fixture sintetiche T3

Il lotto R01 lascia tre Event (due NEW e ANCORA WRITTEN), una Operation e cinque righe aggiuntive, di cui due storiche tra Operation e Project. Restano inoltre cinque ruoli abilitati del lotto AL-10. Sono conteggi di lotto, non totali del database. Escludere fixture, legami, storico e ruoli sintetici dalla futura derivazione delle istanze. Nessun cleanup autorizzato.

Il 15 dicembre 2026 la lettura PID `2287797` delle 21:47:34 CET trovava già la sola A/A su MULTIRUOLO `5546cf0e-b110-4164-a400-5c050121ac56`. Dopo la conferma in chat, la sessione indipendente PID `2287799` delle 21:48:16 CET ha riscontrato la stessa coppia e lo stesso MD5 dell’intera riga Event `f818a679423326910ad55ab887ae8a78`. Entity A `b5429821-61c0-4d60-b37d-dbe132567d9a`, ruolo `collaudo_al10_20261209_a`. Primaria B `89880296-e6f7-46cd-8bbe-5493eacaa2f6`, NEW, testo `LOGOS T3 UI 20261210 MULTIRUOLO RETTIFICA`, progetto e riferimento nulli. Questi campi e updated_at sono invariati rispetto all’osservazione B/A. La coppia è stata verificata separatamente dalla riga Event. [Sequenza completa](LOGOS_RETOOL_RUNTIME_REAL.md#collaudo-integrato-r01)

## Verifica storica Supabase M05/T2

**VERIFICATO LIVE, evidenza storica del 1° dicembre 2026.** PostgreSQL 17.6 su `logos_template` (`utvwefciuxtwoqvvcwel`). La migrazione `20261130211923 / logos_m05_t2_operation_identity_r03` è stata applicata una volta con esito SUCCESS. Il Verify strutturale indipendente ha riscontrato `operations`, la conversione di `events.reference_id` in UUID nullable, FK, indice, sei trigger, cinque funzioni, RLS e privilegi. [DDL e vincoli](05_LOGOS_Database_Schema.md#delta-r03-installato)

**Baseline storica, 1° dicembre 2026 alle 15:50 CET.** Verify di 38 Projects, 33 Entities, 272 Events, zero operations e tutti i 272 `reference_id` NULL. Impronte e protezioni LOGOS preservate.

| Oggetto | MD5 storico |
| --- | --- |
| Projects | `722f8af91a92bc7b723c47efbd575ccf` |
| Entities | `f71aa1e73f609d46e96ed93668c88b30` |
| Events | `639b3edf4d05ee8c48cdb4751fe99823` |
| Guardia lifecycle | `910bc4cd3b8c949de2fda112e2f8a41d` |
| RPC `update_event_status` | `04c9ebd176ef8bfbb68c7da2c6a625f0` |

### Inventario PostgreSQL R03

**DOCUMENTATO dal sorgente R03.** I corpi e i binding riportati qui descrivono gli oggetti della migrazione. La ricevuta strutturale storica qualifica il catalogo sul target. Le ricevute native separate di Apply, Verify e gate REST rimangono non acquisite. [Sorgente e DDL](05_LOGOS_Database_Schema.md#delta-r03-installato)

| Funzione installata in `public` | Ritorno | Responsabilità |
| --- | --- | --- |
| `logos_t2_guard_operation_identity()` | `trigger` | Rifiuta UPDATE, DELETE e TRUNCATE del registro delle operazioni. |
| `logos_t2_lock_event_operation()` | `trigger` | Presidia le variazioni di correlazione in READ COMMITTED con controllo di visibilità e lock advisory transazionali sulle operazioni interessate. |
| `logos_t2_check_operation_has_event()` | `trigger` | Controlla a fine transazione che l'operazione inserita o privata di un legame abbia almeno un evento. |
| `logos_t2_start_operation(p_raw_input text, p_type text, p_amount numeric, p_unit text, p_event_date date, p_project_id uuid, p_entity_id uuid, p_existing_event_id uuid DEFAULT NULL, p_expected_reference_id uuid DEFAULT NULL)` | `TABLE(operation_id uuid, event_id uuid)` | Crea atomicamente l'operazione e il primo NEW. Se parte da un NEW esistente, confronta il riferimento atteso e conserva l'ID evento. |
| `logos_t2_set_event_reference(p_event_id uuid, p_expected_reference_id uuid, p_new_reference_id uuid)` | `TABLE(event_id uuid, reference_id uuid)` | Cambia il legame di un NEW dopo confronto NULL-safe con il valore atteso. Tutti e tre gli argomenti sono obbligatori. Un nuovo valore NULL indica lo sgancio e un atteso NULL richiede un evento scollegato. |

Tutte e cinque le funzioni sono PL/pgSQL, `SECURITY INVOKER` e con `search_path` vuoto. La funzione di cardinalità è dichiarata `VOLATILE` e imposta `row_security = off`. La lettura fallisce se soggetta a RLS. L'impostazione non conferisce privilegi.

| Trigger | Oggetto e attivazione | Binding |
| --- | --- | --- |
| `operations_identity_row_guard` | `public.operations` · BEFORE UPDATE OR DELETE · per riga | `logos_t2_guard_operation_identity()` |
| `operations_identity_truncate_guard` | `public.operations` · BEFORE TRUNCATE · per statement | `logos_t2_guard_operation_identity()` |
| `events_operation_lock` | `public.events` · BEFORE INSERT OR UPDATE OR DELETE · per riga | `logos_t2_lock_event_operation()` |
| `operations_has_event_on_create` | `public.operations` · AFTER INSERT · per riga, differibile e inizialmente differito | `logos_t2_check_operation_has_event()` |
| `events_operation_has_event_on_delete` | `public.events` · AFTER DELETE · per riga se `OLD.reference_id IS NOT NULL`, differibile e inizialmente differito | `logos_t2_check_operation_has_event()` |
| `events_operation_has_event_on_update` | `public.events` · AFTER UPDATE · per riga se il riferimento precedente non è NULL e cambia, differibile e inizialmente differito | `logos_t2_check_operation_has_event()` |

**RLS e privilegi alla migrazione R03.** R03 abilita RLS su `public.operations` e non introduce policy sulla nuova tabella. Revoca i privilegi sulla tabella a `PUBLIC`, `anon`, `authenticated` e `service_role`, poi concede SELECT e INSERT a `service_role`. L'esecuzione diretta delle tre funzioni trigger è revocata agli stessi quattro ruoli. Per le due RPC la migrazione revoca i privilegi a `PUBLIC`, `anon` e `authenticated` e concede EXECUTE a `service_role`. Il controllo ACL R03 verifica anche l'assenza degli accessi incompatibili tramite privilegi effettivi nei ruoli previsti. Le policy preesistenti di `events` sono preservate.

**Dipendenze e protezioni.** La correlazione usa la FK e l'indice documentati nello Schema. Il lock controlla che la modifica effettiva del legame avvenga in READ COMMITTED e con visibilità integrale su `events`. Una contesa advisory rifiuta l'operazione con `55P03`. Il vincolo differito preserva almeno un evento per operazione e permette la creazione atomica del primo legame. Le guardie lifecycle e `update_event_status` restano quelle preesistenti. R03 non introduce backfill, idempotenza globale o protezione dalla concorrenza sul solo contenuto.


#### Definizioni di funzioni e trigger R03

Sorgente DOCUMENTATO nella migrazione installata. Estratto originale delle definizioni, con terminatori Markdown.

```sql
CREATE FUNCTION public.logos_t2_guard_operation_identity()
RETURNS trigger LANGUAGE plpgsql SECURITY INVOKER SET search_path = '' AS $fn$
BEGIN
  RAISE EXCEPTION 'LOGOS_T2: identita operazione immutabile'
    USING ERRCODE = '23514';
END;
$fn$;
CREATE TRIGGER operations_identity_row_guard
  BEFORE UPDATE OR DELETE ON public.operations
  FOR EACH ROW EXECUTE FUNCTION public.logos_t2_guard_operation_identity();
CREATE TRIGGER operations_identity_truncate_guard
  BEFORE TRUNCATE ON public.operations
  FOR EACH STATEMENT EXECUTE FUNCTION public.logos_t2_guard_operation_identity();

-- Il lifecycle resta responsabile di stati e immutabilita dei terminali.
-- Ogni modifica della correlazione blocca entrambe le operazioni interessate.
-- Le chiavi sono distinte e ordinate per riga; nessuna attesa advisory.
-- Una collisione hash puo' respingere un'operazione distinta (55P03).
-- READ COMMITTED per queste modifiche. Nessun retry automatico.
CREATE FUNCTION public.logos_t2_lock_event_operation()
RETURNS trigger LANGUAGE plpgsql SECURITY INVOKER SET search_path = '' AS $fn$
DECLARE
  v_old uuid;
  v_new uuid;
  v_lock bigint;
BEGIN
  IF TG_OP <> 'INSERT' THEN v_old := OLD.reference_id; END IF;
  IF TG_OP <> 'DELETE' THEN v_new := NEW.reference_id; END IF;
  IF v_old IS DISTINCT FROM v_new THEN
    IF row_security_active('public.events'::regclass) THEN
      RAISE EXCEPTION 'LOGOS_T2: autorizzazione alla correlazione insufficiente'
        USING ERRCODE = '42501';
    END IF;
    IF current_setting('transaction_isolation') <> 'read committed' THEN
      RAISE EXCEPTION 'LOGOS_T2: modifica correlazione richiede READ COMMITTED'
        USING ERRCODE = '23514';
    END IF;
    FOR v_lock IN
      SELECT DISTINCT hashtextextended('LOGOS:T2:operation:' || ref::text, 0) AS k
      FROM unnest(ARRAY[v_old, v_new]) AS t(ref)
      WHERE ref IS NOT NULL ORDER BY k
    LOOP
      IF NOT pg_try_advisory_xact_lock(v_lock) THEN
        RAISE EXCEPTION 'LOGOS_T2: operazione occupata'
          USING ERRCODE = '55P03';
      END IF;
    END LOOP;
  END IF;
  IF TG_OP = 'DELETE' THEN RETURN OLD; END IF;
  RETURN NEW;
END;
$fn$;
CREATE TRIGGER events_operation_lock
  BEFORE INSERT OR UPDATE OR DELETE ON public.events
  FOR EACH ROW EXECUTE FUNCTION public.logos_t2_lock_event_operation();

-- Le cardinalita sono verificate a fine transazione: operations 1..N events.
-- ERROR conta come fatto persistito, non come fatto economicamente efficace.
-- Il controllo deve vedere tutti gli eventi. row_security=off fa fallire
-- una lettura soggetta a RLS e non attribuisce alcun privilegio.
CREATE FUNCTION public.logos_t2_check_operation_has_event()
RETURNS trigger LANGUAGE plpgsql VOLATILE SECURITY INVOKER
SET search_path = '' SET row_security = off AS $fn$
DECLARE
  v_operation uuid;
BEGIN
  IF TG_TABLE_NAME = 'operations' THEN
    v_operation := NEW.id;
  ELSE
    v_operation := OLD.reference_id;
  END IF;
  IF v_operation IS NOT NULL AND NOT EXISTS (
    SELECT 1 FROM public.events e WHERE e.reference_id = v_operation
  ) THEN
    RAISE EXCEPTION 'LOGOS_T2: operazione senza eventi: %', v_operation
      USING ERRCODE = '23514';
  END IF;
  RETURN NULL;
END;
$fn$;
CREATE CONSTRAINT TRIGGER operations_has_event_on_create
  AFTER INSERT ON public.operations DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION public.logos_t2_check_operation_has_event();
CREATE CONSTRAINT TRIGGER events_operation_has_event_on_delete
  AFTER DELETE ON public.events DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW WHEN (OLD.reference_id IS NOT NULL)
  EXECUTE FUNCTION public.logos_t2_check_operation_has_event();

CREATE CONSTRAINT TRIGGER events_operation_has_event_on_update
  AFTER UPDATE ON public.events DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW WHEN (OLD.reference_id IS NOT NULL AND OLD.reference_id IS DISTINCT FROM NEW.reference_id)
  EXECUTE FUNCTION public.logos_t2_check_operation_has_event();

-- Un'unica chiamata atomica per iniziare una nuova operazione con il suo
-- primo evento. In edit, solo un NEW con riferimento precedente atteso.
-- Il constraint operations_has_event_on_create deve restare differito.
-- Gli INSERT/PATCH ordinari e il passaggio a WRITTEN/ERROR restano separati.
-- Non e' un contratto di idempotenza globale; esito incerto = nessun retry.
CREATE FUNCTION public.logos_t2_start_operation(
  p_raw_input text, p_type text, p_amount numeric, p_unit text,
  p_event_date date, p_project_id uuid, p_entity_id uuid,
  p_existing_event_id uuid DEFAULT NULL,
  p_expected_reference_id uuid DEFAULT NULL
)
RETURNS TABLE(operation_id uuid, event_id uuid)
LANGUAGE plpgsql SECURITY INVOKER SET search_path = '' AS $fn$
DECLARE
  v_operation uuid;
  v_event uuid;
BEGIN
  IF current_setting('transaction_isolation') <> 'read committed' THEN
    RAISE EXCEPTION 'LOGOS_T2: creazione richiede READ COMMITTED' USING ERRCODE='23514';
  END IF;
  IF p_existing_event_id IS NULL AND p_expected_reference_id IS NOT NULL THEN
    RAISE EXCEPTION 'LOGOS_T2: riferimento atteso incompatibile con INSERT' USING ERRCODE='23514';
  END IF;
  INSERT INTO public.operations DEFAULT VALUES RETURNING id INTO v_operation;
  IF p_existing_event_id IS NULL THEN
    INSERT INTO public.events(raw_input,type,amount,unit,event_date,project_id,entity_id,reference_id,status,updated_at,payload)
    VALUES(p_raw_input,p_type,p_amount,p_unit,p_event_date,p_project_id,p_entity_id,v_operation,'NEW',now(),'{}'::jsonb)
    RETURNING id INTO v_event;
  ELSE
    UPDATE public.events AS e
    SET raw_input=p_raw_input, type=p_type, amount=p_amount, unit=p_unit,
        event_date=p_event_date, project_id=p_project_id, entity_id=p_entity_id,
        reference_id=v_operation, updated_at=now()
    WHERE e.id=p_existing_event_id AND e.status='NEW'
      AND e.reference_id IS NOT DISTINCT FROM p_expected_reference_id
    RETURNING e.id INTO v_event;
    IF NOT FOUND THEN
      RAISE EXCEPTION 'LOGOS_T2: evento NEW assente o riferimento mutato' USING ERRCODE='23514';
    END IF;
  END IF;
  RETURN QUERY SELECT v_operation, v_event;
END;
$fn$;

-- Correlazione esplicita di un NEW. Un NULL esplicito come nuovo valore
-- rimuove il legame; un NULL atteso richiede un evento ancora scollegato.
CREATE FUNCTION public.logos_t2_set_event_reference(
  p_event_id uuid, p_expected_reference_id uuid, p_new_reference_id uuid
)
RETURNS TABLE(event_id uuid, reference_id uuid)
LANGUAGE plpgsql SECURITY INVOKER SET search_path = '' AS $fn$
BEGIN
  RETURN QUERY
  UPDATE public.events AS e
  SET reference_id=p_new_reference_id, updated_at=now()
  WHERE e.id=p_event_id AND e.status='NEW'
    AND e.reference_id IS NOT DISTINCT FROM p_expected_reference_id
    AND e.reference_id IS DISTINCT FROM p_new_reference_id
  RETURNING e.id, e.reference_id;
  IF NOT FOUND THEN
    RAISE EXCEPTION 'LOGOS_T2: evento NEW assente, riferimento mutato o nessuna modifica'
      USING ERRCODE = '23514';
  END IF;
END;
$fn$;
```

### Provisioning PostgreSQL R01

**DOCUMENTATO.** Risorsa Retool `production` `supabase_pg_t2` (`5f30c0db-ffe3-404c-b5ea-1ca6cbea3802`), destinazione `logos_template`, PostgreSQL 17.6, Session Pooler su TCP 5432 e database `postgres`. Il ruolo PostgreSQL è `logos_retool_t2`. TLS Full verification, credenziale server-side e prepared statements.

**VERIFICATO LIVE il 2 dicembre 2026.** Ruolo corrente e di sessione coerenti, isolamento READ COMMITTED, `row_security_active=false` per le due tabelle sotto il ruolo dedicato. Conteggi comparativi 272 eventi e 0 operazioni, impronte, guardie e privilegi degli altri ruoli preservati. EXPLAIN senza ANALYZE di `INSERT DEFAULT VALUES RETURNING id` qualificato. Le scritture attraverso Retool sono verificate nelle prove successive.

| Oggetto | Privilegio qualificato dopo il provisioning |
| --- | --- |
| Ruolo `logos_retool_t2` | LOGIN dopo verifica NOLOGIN, NOINHERIT, NOSUPERUSER, NOCREATEROLE, NOCREATEDB, NOREPLICATION, BYPASSRLS. Nessuna proprietà di tabelle o membership uscente. |
| Schema `public` | USAGE |
| `operations` | SELECT `id`, INSERT `created_at`. DEFAULT VALUES usa i default. Il grant consente anche il valore esplicito di `created_at`. |
| `events` · SELECT | `id, status, reference_id` |
| `events` · INSERT | `raw_input, type, amount, unit, event_date, project_id, entity_id, reference_id, status, updated_at, payload` |
| `events` · UPDATE | `raw_input, type, amount, unit, event_date, project_id, entity_id, reference_id, updated_at` |
| Routine | EXECUTE sulle due firme R03. L'EXECUTE effettivo via PUBLIC sulla guardia lifecycle appartiene al contesto trigger. |

Il provisioning qualifica DML diretto sulle colonne concesse come rischio accettato. BYPASSRLS appartiene al ruolo e le ACL limitano gli oggetti accessibili. Lifecycle, FK e cardinalità continuano a operare nel database. L’amministrazione di ruolo di postgres verso il ruolo dedicato è distinta da eventuali membership in uscita, assenti nelle verifiche. La configurazione di altre installazioni richiede risorse e autorizzazioni per ciascuna istanza. Sorgente documentale del provisioning R01, SHA-256 `838e8761b953a767e483c345edc49727921ef78ec359f54fe59ab04be442b9a3`.

### Riscontro UAT del 5 dicembre 2026

**VERIFICATO LIVE, riscontri circoscritti alle fixture.** Il 5 dicembre alle 13:05:35.059548 CET il riscontro indipendente ha confermato il mobile NEW a 21 euro con riferimento all’operazione A, l’ancora A a 50 euro e l’ancora B a 30 euro, entrambe NEW e sui riferimenti originari. L’identità dell’ancora A è distinta da quella dell’operazione A. Conteggi 275 Events e 2 Operations. Il 4 dicembre alle 06:40:11 CET le letture avevano riscontrato zero riferimenti su eventi esterni al lotto. La baseline 272/0 e le impronte del 1° dicembre sono una fotografia precedente. Impronte applicative integrali dopo UAT NON VERIFICATE. [Prove applicative](LOGOS_RETOOL_RUNTIME_REAL.md#verifiche-e-limiti-t2)


### Impedimento storico della Data API

- `events_new` esponeva `reference_id`. GET `/rest/v1/operations?limit=1&select=id` restituiva HTTP 404/PGRST205. Ultima discovery OpenAPI (HTTP 200, Swagger 2.0) senza `/operations`, `/rpc/logos_t2_start_operation` e `/rpc/logos_t2_set_event_reference`. Oggetti e privilegi previsti per `service_role` presenti nel catalogo. Al 1° dicembre nessuna RPC T2 era stata invocata sul target.
- Un reload autorizzato è risultato inefficace. Ricezione della notifica riportata dalla revisione indipendente, con completamento del reload non confermato. Il controllo della coda notifiche ha restituito 0.
- Su PostgREST 14.5, transazione aperta da circa 85 giorni già bloccante per Storage. Terminazione mirata del solo PID 699736 autorizzata, eseguita una sola volta e verificata. Blocco Storage cessato, integrità LOGOS preservata, esito finale dell'indice Storage non verificato.
- GET successivo ancora HTTP 404/PGRST205, discovery non ripetuta. **Causa radice NON IDENTIFICATA**. Relazione con la transazione terminata e attribuzione al fornitore o alla configurazione da dimostrare.

**VERIFICATO LIVE il 4 dicembre 2026.** Alle 21:10:54.672 CET la PATCH REST R01 combinata ha risposto HTTP 400. SQLSTATE `42804` nei log di PostgREST 14.5 identifica `reference_id` trattato come `text` nella query generata. GET 200 e SELECT indipendente hanno riscontrato il mobile invariato a 20 euro, NEW e con riferimento NULL. La causa a monte rimane NON VERIFICATA. Il percorso corrente della combinata è SQL R02.

**Laboratorio storico.** SQL 22/22 PASS sui casi con esito, un caso extra-laboratorio NON VERIFICATO. REST locale 19/19 e atomicità 7/7 PASS. L’escalation del 1° dicembre è stata approvata e la segnalazione predisposta. L’invio resta NON ATTESTATO.

**Sicurezza della credenziale, decisione del 1° dicembre.** Nel checkpoint del blocco REST la raccomandazione di sicurezza relativa alla credenziale fu rinviata per decisione dell’utente. Il checkpoint attesta che in quella sessione risorsa e credenziale rimasero invariate. Natura specifica della misura, esposizione effettiva e stato successivo NON ATTESTATI dalle fonti acquisite.


## Verifica Supabase M05/T1

Su `logos_template`, ref `utvwefciuxtwoqvvcwel`, il ledger riporta `20261124205352 / logos_m05_t1_parent_guards_r02`. Rilettura mirata del 27 novembre 2026. Corpo attivo SHA-256 `c90ba60e9bc53493498eee64b6b12585123ab37b8a8c427263f87a8c6f988161` e statement registrato SHA-256 `cb3a82e8be07d0c198718117bea3081bf847972001668148fcbff29083bf0f1a`. Contratto e DDL integrale nello [Schema](05_LOGOS_Database_Schema.md#gerarchie-stabili--contratto-d-m05-01).

| Oggetto | Risultato di catalogo |
| --- | --- |
| `projects_parent_not_self`, `entities_parent_not_self` | CHECK presenti e validati |
| `projects_parent_project_fkey`, `entities_parent_entity_fkey` | Autoreferenze same-type, ON UPDATE e ON DELETE RESTRICT, validate |
| `projects_parent_project_id_idx`, `entities_parent_entity_id_idx` | B-tree parziali su parent non nullo |
| `projects_parent_guard`, `entities_parent_guard` | BEFORE INSERT OR UPDATE, per riga, abilitati |
| `public.logos_parent_cycle_guard()` | SECURITY INVOKER, VOLATILE, search_path vuoto. EXECUTE assente per PUBLIC, esplicito per postgres, anon, authenticated e service_role |
| RLS di `projects` e `entities` | Abilitata, non forzata. La guardia rifiuta nuove assegnazioni se al ruolo si applica RLS |

Sequenziali acquisiti su auto-parent `23514`, FK e cancellazione con riferimenti `23503`, isolamento SERIALIZABLE `23514` e rollback. Per ciascun grafo, un caso concorrente PASS in due connessioni DBeaver. B in attesa sul lock advisory, poi A COMMIT, B `23514`, B ROLLBACK e readback. Varianti inverse, abort di A e deadlock esteso **NON ESEGUITE**. Le due PATCH Retool reali hanno scritto A→C e il readback indipendente ha confermato entrambe. La prova qualifica la risorsa di sviluppo nel suo perimetro.

Cleanup del 27 novembre eseguito con consenso separato sullo script del lotto, SHA-256 `cfdc375f552104246b1e14e73b86502edbe4a041344db86b0a32a043ae0bf890`. Tre Projects e tre Entities rimossi, zero fixture e zero riferimenti residui. Conteggi 41→38 Projects, 36→33 Entities, 272→272 Events. I digest MD5 integrali finali per le tre tabelle sono `722f8af91a92bc7b723c47efbd575ccf`, `f71aa1e73f609d46e96ed93668c88b30` e `639b3edf4d05ee8c48cdb4751fe99823`. Corrispondenza con le impronte storiche non verificata. UUID esatti e procedura di readback nel checkpoint. [Checkpoint M05/T1](https://chatgpt.com/library?file_id=libfile_fa071b6c4364819186fe70fba1d73e28&account_id=personal)

## Fotografia storica post-nodo 14 — integrità referenziale minima

Progetto `logos_template`, ref `utvwefciuxtwoqvvcwel`, schema `public`.
Migrazione applicata nella microsessione tecnica del 28 ottobre 2026:
`logos_n14_events_reference_integrity_20261028`, versione `20261028094937`.

| Vincolo validato | Riferimento | Regole |
| --- | --- | --- |
| `events_project_id_fkey` | `events.project_id → projects.id` | ON UPDATE RESTRICT; ON DELETE RESTRICT; NOT DEFERRABLE |
| `events_entity_id_fkey` | `events.entity_id → entities.id` | ON UPDATE RESTRICT; ON DELETE RESTRICT; NOT DEFERRABLE |

Entrambi i campi restano nullable. I riferimenti non NULL inesistenti sono
respinti; non è introdotta una cancellazione o modifica a cascata.
Matching e scelta semantica restano in Retool. Non sono state modificate
colonne, RPC, policy RLS, trigger lifecycle, codice Retool o altre tabelle.
Il dettaglio canonico del contratto è in `05_LOGOS_Database_Schema.md` v13
proposta nel medesimo lotto.

### Snapshot post-T8 trasferito — 28 ottobre 2026

| Proprietà | Risultato riferito |
| --- | --- |
| Eventi / progetti / entità | 268 / 32 / 30 |
| Riferimenti orfani | 0 |
| Eventi senza progetto / senza entità | 190 / 221 |
| FK evento | Entrambe presenti e validate |
| RLS | Attiva su events, projects, entities |

Fonte: checkpoint conversazionale del nodo
`CP-LOGOS-CORE-REF-INTEGRITY-20261028-14`, trasferito dall'utente nella
continuazione documentale. T1–T7 PASS nel perimetro tecnico riferito;
prove SQL sintetiche annullate senza record persistenti. T8 PASS circoscritto:
due modifiche reali dell'utente nella Draft Retool senza errori.
Il dettaglio delle prove e dei limiti è nello Schema; nessun test viene
ripetuto da questo consolidamento e nessuna nuova lettura LIVE è attestata.
I conteggi sono una fotografia storica, non una misura permanente.

La verifica referenziale contribuisce a CF-02/VF-02 senza completare
anagrafiche, Editor Base o duplicati. Nella fotografia del nodo 14 M04 era PARZIALE. Alle sole FK non era attribuito
un incremento della baseline. Le FK parent di Projects ed Entities sono una
modifica successiva, installata con la migrazione M05/T1 20261124205352.

Preimage locale completa v7, coerente con il blob canonico di
`moody58/LOGOS`, `main`, SHA `dfd05371a9ee1951a417522cf75de8b5c878463c`.
Questa v8 è una postimage proposta; non attesta propria copia, verifica
documentale o pubblicazione. Le prove 07/08 e i loro limiti, riportati
sotto, restano riferiti ai rispettivi istanti.

## Fotografia documentale Supabase dopo i nodi 07/08

Identità delle prove pregresse: `logos_template`, project ref
`utvwefciuxtwoqvvcwel`, schema public. Nessuna lettura live in questa revisione.

| Area | Risultato attestato dai checkpoint |
| --- | --- |
| Lifecycle | Migrazione guard_events_lifecycle_p0_20261027, versione 20261027160034; due trigger abilitati e conservati nell'ultimo Verify |
| projects / entities | ACL aggiuntive revocate, RLS attiva senza policy permissive introdotte; CRUD formali conservati |
| events | RLS attiva, zero policy nel Verify, revocati i quattro privilegi aggiuntivi ai ruoli ordinari |
| system_logs | RLS e restrizioni dei privilegi applicate/verificate nelle fasi precedenti del nodo 08; dettaglio ACL non interamente ripetuto nel checkpoint finale |
| RPC | EXECUTE revocato da PUBLIC/anon/authenticated e conservato per service_role; definizione e impostazioni rimaste invariate |
| Connessione Core | Privilegi conservati per service_role con BYPASSRLS; non è isolamento individuale via login Retool |

Le migrazioni denominate nel checkpoint 08 sono
`logos_n08_enable_rls_projects_entities_20261027` e
`logos_n08_events_acl_policies_rpc_20261027`. Le revoche manuali non sono
automaticamente migrazioni registrate. Per ACL/RLS, i limiti sui dettagli
non acquisiti e il provisioning con GRANT espliciti sulle nuove
tabelle public dal 30 ottobre 2026 consultare `05_LOGOS_Database_Schema.md`.
La fonte ufficiale non attesta che il rollout sia già avvenuto sul progetto.

Per le regole NEW/WRITTEN/ERROR consultare `03_LOGOS_Event_Lifecycle.md`:
DELETE di NEW rimane ammesso dalla guardia per ruoli con accesso sufficiente;
TRUNCATE protetto ma non eseguito come prova. Il nodo 07 superò 17 verifiche
transazionali con ROLLBACK, non un collaudo di ogni percorso amministrativo.

Il PASS finale delle letture Retool è manuale e successivo all'ultimo Apply.
Non è stato ripetuto un test di scrittura né il Security Advisor dopo
l'ultimo delta events. Nessuna readiness produttiva o release è attestata.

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
DESCRIZIONE
------------------------------------------------

⚠ ATTENZIONE

Questo documento è stato aggiornato per riflettere:

- completamento Normalization Layer Base lato Retool
- completamento Duration Normalization Base lato Retool
- completamento Type Classification Base lato Retool
- completamento Match Engine Unification First Controlled Level lato Retool
- completamento Project / Entity Create Suggestion First Controlled Level lato Retool
- completamento UX Mobile Coherence Pass lato Retool
- completamento Command Intent — Create Project / Entity lato Retool
- completamento UI Readiness / Visibility Aggregator First Controlled Level lato Retool
- completamento Preview Analysis State — First Controlled Layer lato Retool
- completamento Input Analysis Result / Single Interpretation Layer Base lato Retool
- completamento Input Analysis Result — Controlled UI Consumption Pass lato Retool
- completamento Input Analysis Result — Visibility Migration Completion lato Retool
- completamento Linting / Retool Query Safety Pass lato Retool
- stabilizzazione ui_state.parsed
- normalizzazione amount/unit prima di insert/update
- durate certe ore/minuti salvate come minuti
- type salvato in events.type
- project_id/entity_id più coerenti tramite match state
- project/entity creati solo tramite conferma utente
- comandi puri esclusi dal salvataggio eventi
- feedback_mode / feedback_summary non persistiti
- input_analysis_result / preview_analysis_state / ui_visibility_mode / ui_visibility_state non persistiti
- rimozione parsing legacy da button_input_confirm
- validazione insert/update con dati normalizzati
- fix refresh events_new dopo update
- linting Retool azzerati senza modifiche Supabase

Nota:

Tutti i nodi sopra elencati sono runtime Retool.
Non hanno modificato schema Supabase, tabelle, vincoli, payload o RPC.

Fonte canonica per il comportamento Retool completo:

- LOGOS_RETOOL_RUNTIME_REAL
- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture

Fonte canonica per lo schema DB:

- 05_LOGOS_Database_Schema

Versioni precedenti descrivevano un sistema con parsing avanzato,
ma non ancora normalizzato in modo stabile nel save flow.

Documento tecnico completo del database reale LOGOS su Supabase.

Obiettivo:

- fotografare lo stato reale del sistema AS-IS
- documentare ogni tabella, campo, vincolo e comportamento
- rappresentare fedelmente l’uso attuale lato Retool
chiarire il rapporto tra Supabase e i layer runtime Retool:

- Normalization Layer Base
- Duration Normalization Base
- Type Classification Base
- Match Engine Unification First Controlled Level
- Project / Entity Create Suggestion First Controlled Level
- Command Intent — Create Project / Entity
- UI Readiness / Visibility Aggregator
- Preview Analysis State
- Input Analysis Result
- Visibility Migration Completion
- Linting / Retool Query Safety Pass

Nota:

Supabase conserva i dati e applica anche protezioni lifecycle e accesso.

I layer Retool sopra indicati non vengono persistiti come stati DB,
non aggiungono campi,
non aggiungono tabelle,
non modificano payload,
non modificano RPC.

Il database conserva i dati e applica guardie lifecycle, ACL e RLS. Parsing, normalizzazione e matching restano in Retool.

------------------------------------------------
RESPONSABILITÀ CANONICA DEL DOCUMENTO
------------------------------------------------

Questo documento è fonte canonica per:

- runtime Supabase reale LOGOS as-is
- comportamento Supabase effettivo
- ruolo di Supabase come persistenza con protezioni lifecycle e accesso
- schemi public per le relazioni di base, logos_t3 per le partecipazioni, logos_m10 per il ledger e logos_m10_api per Classic
- tabelle realmente presenti:
  - events
  - projects
  - entities
  - system_logs
  - operations
- logos_t3 con catalogo, tre relazioni di partecipazione, vista interna e funzioni dedicate
- logos_m10 per decisioni, revisioni e rimborsi e logos_m10_api per Classic
- struttura reale delle tabelle Supabase
- vincoli realmente presenti / assenti
- RPC realmente presenti
- `update_event_status` come RPC storica. Nel percorso M10/T2 la funzione `t2_act` delega la decisione a `finish_review`.
- assenza di parsing/matching DB; protezioni lifecycle e accesso attive
- assenza di parsing lato Supabase
- assenza di normalization lato Supabase
- assenza di matching lato Supabase
- assenza di Command Intent lato Supabase
- assenza di input_analysis_result lato Supabase
- assenza di preview_analysis_state lato Supabase
- assenza di ui_visibility_mode / ui_visibility_state lato Supabase
- impatto reale dei nodi Retool su Supabase
- effetti storici dei nodi Retool distinti dagli interventi database dei nodi 07/08
- limiti Supabase attuali
- stato reale Supabase prima di eventuali future migrazioni DB

Questo documento NON è fonte canonica completa per:

- input flow / parser / normalization nel dettaglio runtime frontend
- Match Engine project/entity nel dettaglio runtime frontend
- lifecycle evento completo lato applicazione
- componenti / query / Hidden Retool completi
- Preview / Sintesi / hint / warning completi
- roadmap / priorità / gap governance
- schema DB come modello documentale generale

Fonti canoniche collegate:

- 01_LOGOS_Input_System per input flow, parser, normalization, Command Intent, create_suggestion_state e input_analysis_result.
- 02_LOGOS_Match_Engine per project_state / entity_state / matches / isAmbiguous / singleMatch / moreSpecificMatches / confirm guard matching.
- 03_LOGOS_Event_Lifecycle per lifecycle evento, edit, no-op, cancel, NEW / WRITTEN / ERROR e processing.
- 04_LOGOS_Retool_Architecture per componenti, query, Hidden, button_input_confirm, insert_event, update_event, insert_project, insert_entity e wiring Retool.
- 05_LOGOS_Database_Schema per schema DB LOGOS come modello documentale canonico.
- 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning, label visuali e micro-copy.
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is.

Nota post Pacchetto B:

State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo del runtime Supabase.
Il dettaglio completo del comportamento Supabase reale resta in questo documento e in 05_LOGOS_Database_Schema.

------------------------------------------------
ARCHITETTURA GENERALE
------------------------------------------------

Database:

PostgreSQL / Supabase

Schema:

`public` per le relazioni di base, `logos_t3` per le partecipazioni, `logos_m10` per le decisioni, le revisioni e i rimborsi. Alle sette funzioni di T1 in `logos_m10_api` si aggiungono `t2_digest`, `t2_lookup` e `t2_act` per il percorso T2.

Ruolo:

- persistenza dati
- fetch dati
- update eventi
- update status
- validazione lifecycle tramite trigger, senza interpretazione semantica completa
- guardie lifecycle con ACL e RLS secondo l’oggetto. La RPC storica resta separata dalle decisioni M10

Percorso ordinario di salvataggio del NEW

INPUT  
→ Retool JS  
→ ui_visibility_mode / command_intent_state  
→ se comando puro: azione command controllata senza insert_event  
→ se evento ordinario: parse_input_controlled  
→ ui_state.parsed  
→ select1.value  
→ project_state / entity_state  
→ create_suggestion_state eventuale  
→ select_project / select_entity  
→ dati risolti da `input_analysis_result.value.m06` e associazioni validate dal coordinatore
→ `button_input_confirm` delega `begin` a `confirm_event`  
→ `m10_t2_act` trasmette il comando `save` a `logos_m10_api.t2_act` sulla risorsa `supabase_pg_t2`
→ `logos_t3.save_event` e registrazione dell’esito nella stessa transazione

Per la decisione sul NEW e le operazioni sui definitivi, Classic usa PostgreSQL tramite `supabase_pg_t2`. Per lo storico degli scarti la Draft usa una GET REST distinta. [Contratto M10](05_LOGOS_Database_Schema.md#schema-m10)

---

Supabase NON esegue:

- parsing
- normalization
- duration normalization
- type classification
- matching
- match state
- risoluzione ambiguità project/entity
- create_suggestion_state
- command_intent_state
- preview_analysis_state
- input_analysis_result
- ui_visibility_mode
- ui_visibility_state
- feedback_mode
- feedback_summary
- creazione automatica project/entity
- distinzione autonoma tra evento ordinario e comando puro
- interpretazione della direzione economica dal testo libero
- scelta autonoma tra spesa e incasso per l’input ordinario. La direzione opposta del rimborso guidato deriva invece dalla fonte
- deduplicazione
- KPI

------------------------------------------------
ELENCO TABELLE
------------------------------------------------

CORE:

- events
- projects
- entities
- operations (installata con R03, esposizione REST bloccata nell'ultima verifica storica)
- partecipazioni T3 via funzioni PostgreSQL dedicate, fuori dal catalogo REST ordinario
- `logos_m10.review_receipts` per le decisioni sulle bozze
- `logos_m10.revisions` e `logos_m10.revision_pairs` per le versioni e le coppie per versione
- `logos_m10.refund_links` per origine, versione di origine e movimento collegato

SUPPORT:

- system_logs

## Provisioning amministrativo del catalogo

Testo dello statement registrato per `20261209204919 / logos_m05_t3_catalog_admin_r01` su `logos_template`. Il ripristino delle membership è verificato rispetto allo stato iniziale. La membership ADMIN preesistente con SET e INHERIT disattivati resta distinta dal grant temporaneo con SET. Le autorizzazioni amministrative persistenti sono limitate al catalogo. Il [sorgente R03](05_LOGOS_Database_Schema.md#sql-integrale-delle-partecipazioni) documenta la base su cui interviene il provisioning. Questo estratto è conservato per lettura e non autorizza operazioni.

<details><summary>20261209204919</summary>

SHA-256 <code>cd9dcb9413efebc401453cc6b01c451a97eedd0ed8cab168743f62fb774c9125</code> (UTF-8, LF finale).

```sql
-- LOGOS M05/T3, provisioning R01. Target via Supabase ref utvwefciuxtwoqvvcwel.
-- One statement. The role transition and its reversal share the ACL transaction.
DO $provision$
DECLARE
    v_catalog pg_catalog.regclass := 'logos_t3.participation_roles'::pg_catalog.regclass;
    v_owner pg_catalog.regrole := 'logos_t3_owner'::pg_catalog.regrole;
    v_admin pg_catalog.regrole := 'postgres'::pg_catalog.regrole;
    v_membership_before pg_catalog.jsonb;
    v_membership_after pg_catalog.jsonb;
    v_columns pg_catalog.jsonb;
    v_expected_columns constant pg_catalog.jsonb := '[
        ["scope","text",true,null], ["code","text",true,null],
        ["label","text",true,null], ["enabled","boolean",true,null]
    ]';
BEGIN
    PERFORM pg_catalog.set_config('search_path', 'pg_catalog, pg_temp', true);
    IF session_user <> 'postgres' OR current_user <> 'postgres'
       OR current_database() <> 'postgres' OR pg_is_in_recovery()
       OR current_setting('server_version_num')::integer / 10000 <> 17
       OR (SELECT rolsuper FROM pg_roles WHERE oid = v_admin) IS DISTINCT FROM false THEN
        RAISE EXCEPTION 'LOGOS T3 provisioning: unexpected installer session';
    END IF;
    PERFORM set_config('lock_timeout', '2s', true);
    -- Capture the role grant by issuer before any change.
    SELECT coalesce(jsonb_agg(jsonb_build_array(
               m.grantor::regrole::text, m.member::regrole::text,
               m.admin_option, m.inherit_option, m.set_option)
               ORDER BY m.grantor, m.member), '[]'::jsonb)
      INTO v_membership_before
      FROM pg_auth_members AS m WHERE m.roleid = v_owner;
    -- Compare the observed relation and column ACLs.
    SELECT jsonb_agg(jsonb_build_array(a.attname, format_type(a.atttypid, a.atttypmod),
               a.attnotnull, a.attacl::text) ORDER BY a.attnum)
      INTO v_columns
      FROM pg_attribute AS a
     WHERE a.attrelid = v_catalog AND a.attnum > 0 AND NOT a.attisdropped;
    IF v_membership_before IS DISTINCT FROM '[["supabase_admin","postgres",true,false,false]]'::jsonb
       OR EXISTS (SELECT 1 FROM pg_auth_members WHERE member = v_owner)
       OR (SELECT rolcanlogin FROM pg_roles WHERE oid = v_owner) IS DISTINCT FROM false
       OR v_columns IS DISTINCT FROM v_expected_columns
       OR NOT EXISTS (
           SELECT 1 FROM pg_class AS c JOIN pg_namespace AS n ON n.oid = c.relnamespace
            WHERE c.oid = v_catalog AND c.relkind = 'r' AND c.relowner = v_owner
              AND NOT c.relrowsecurity
              AND c.relacl::text = '{logos_t3_owner=arwdDxtm/logos_t3_owner}'
              AND n.nspowner = v_admin
              AND n.nspacl::text = '{postgres=UC/postgres,logos_t3_owner=U/postgres,logos_retool_t2=U/postgres}'
       ) THEN
        RAISE EXCEPTION 'LOGOS T3 provisioning: catalog ACL or membership preimage changed';
    END IF;
    -- The catalog owner issues the only durable grant.
    GRANT logos_t3_owner TO postgres WITH ADMIN FALSE, INHERIT FALSE, SET TRUE GRANTED BY postgres;
    SET LOCAL ROLE logos_t3_owner;
    IF current_user <> 'logos_t3_owner' THEN
        RAISE EXCEPTION 'LOGOS T3 provisioning: unexpected grantor';
    END IF;
    GRANT SELECT, INSERT (scope, code, label, enabled), UPDATE (label, enabled)
        ON TABLE logos_t3.participation_roles TO postgres;
    -- Revoke only the membership created by this statement.
    SET LOCAL ROLE NONE;
    REVOKE logos_t3_owner FROM postgres GRANTED BY postgres RESTRICT;
    SELECT coalesce(jsonb_agg(jsonb_build_array(
               m.grantor::regrole::text, m.member::regrole::text,
               m.admin_option, m.inherit_option, m.set_option)
               ORDER BY m.grantor, m.member), '[]'::jsonb)
      INTO v_membership_after
      FROM pg_auth_members AS m WHERE m.roleid = v_owner;
    -- An unexpected final state rolls back the entire statement.
    IF current_user <> 'postgres'
       OR v_membership_after IS DISTINCT FROM v_membership_before
       OR pg_has_role(v_admin, v_owner, 'SET') OR pg_has_role(v_admin, v_owner, 'USAGE')
       OR NOT EXISTS (
           SELECT 1 FROM pg_class AS c JOIN pg_namespace AS n ON n.oid = c.relnamespace
            WHERE c.oid = v_catalog AND c.relowner = v_owner
              AND c.relacl::text = '{logos_t3_owner=arwdDxtm/logos_t3_owner,postgres=r/logos_t3_owner}'
              AND n.nspowner = v_admin
              AND n.nspacl::text = '{postgres=UC/postgres,logos_t3_owner=U/postgres,logos_retool_t2=U/postgres}'
       ) OR EXISTS (
           SELECT 1 FROM pg_attribute AS a
            WHERE a.attrelid = v_catalog AND a.attnum > 0 AND NOT a.attisdropped
              AND a.attacl::text IS DISTINCT FROM CASE a.attname
                  WHEN 'scope' THEN '{postgres=a/logos_t3_owner}'
                  WHEN 'code' THEN '{postgres=a/logos_t3_owner}'
                  WHEN 'label' THEN '{postgres=aw/logos_t3_owner}'
                  WHEN 'enabled' THEN '{postgres=aw/logos_t3_owner}'
              END
       ) THEN
        RAISE EXCEPTION 'LOGOS T3 provisioning: unexpected final ACL or membership';
    END IF;
END;
$provision$ LANGUAGE plpgsql;
```

</details>

------------------------------------------------
TABELLA: events
------------------------------------------------

## STRUTTURA

id (uuid, NOT NULL, default: gen_random_uuid())

created_at (timestamp, NULL, default: now())

updated_at (timestamp, NULL)

event_date (date, NULL)

project_id (uuid, NULL)

entity_id (uuid, NULL)

type (text, NULL)

amount (numeric, NULL)

unit (text, NULL)

reference_id (uuid, NULL, FK verso operations.id dalla R03)

source (text, NULL)

payment_method (text, NULL)

notes (text, NULL)

raw_input (text, NULL)

payload (jsonb, NULL, default: {})

status (text, NULL, default: 'NEW')

------------------------------------------------
CONSTRAINT
------------------------------------------------

PRIMARY KEY:

- id

CHECK:

- 2200_17534_1_not_null

FOREIGN KEY VALIDATE:

- events_project_id_fkey: project_id → projects.id
- events_entity_id_fkey: entity_id → entities.id
- `events_reference_id_fkey`: `reference_id` → `operations.id`, dalla R03
- tutte con ON UPDATE RESTRICT, ON DELETE RESTRICT e NOT DEFERRABLE. I tre riferimenti sono nullable.
- `events_reference_id_idx` copre i soli valori `reference_id` non NULL.

ASSENTI:

- unique constraints aggiuntivi
- CHECK applicativi su status (la protezione lifecycle è nei trigger)
- CHECK globale su type. La guardia R05 verifica il tipo solo da NEW a WRITTEN.
- CHECK globale su amount/unit. La stessa guardia R05 controlla coppia, precisione e valore.

------------------------------------------------
UTILIZZO REALE
------------------------------------------------

Campi popolati:

- raw_input → sempre valorizzato in insert/update
- amount, unit ed event_date → risolti per campo in M06
- type → scelta contestuale verificata nel risultato m06
- project_id ed entity_id → risolti dal coordinatore con IAR, selezioni ordinarie e decisioni anagrafiche contestuali
- status → NEW in insert
- updated_at → valorizzato in insert/update
- payload → {}

---

`events.reference_id` è un UUID nullable dalla R03. `events_new` lo espone per lo snapshot d’edit; la correlazione esplicita è attiva nella Draft ibrida nel perimetro UAT documentato. [Percorsi e riscontri](LOGOS_RETOOL_RUNTIME_REAL.md#configurazione-effettiva-retool-m05t2) La routine T3 può salvare nella medesima transazione riferimento e partecipazioni.

Campi non utilizzati o non consolidati:

- source
- payment_method
- notes
- payload

---

Nota:

Nell’input ordinario amount/unit/date/type/project_id/entity_id sono determinati lato Retool. Per il rimborso M10 il database determina tipo opposto e unità euro.

Supabase non normalizza,
non classifica,
non esegue matching,
non risolve ambiguità,
non interpreta suggestion,
non interpreta command intent,
non interpreta input_analysis_result,
non interpreta preview_analysis_state,
non governa visibility/readiness UI.

La qualità semantica dipende dal payload inviato da Retool; le FK verificano
l’esistenza dei riferimenti project/entity non NULL.

Gli helper Retool successivi al 2026-05-02 migliorano interpretazione, visibilità e controllo UI,
ma non modificano il modello Supabase.

------------------------------------------------
NORMALIZATION / DURATION / TYPE / MATCH ENGINE — IMPATTO SU events
------------------------------------------------

La normalizzazione base avviene lato Retool,
prima di insert/update.

Supabase riceve:

- amount come numeric
- unit come text normalizzata
- event_date come date o null
- type come text
- project_id come uuid o null
- entity_id come uuid o null
- raw_input preservato

---

Esempi storici del parser base. Per il contratto attuale vedere [Misura e data](01_LOGOS_Input_System.md#misura-e-data).

```text
458,78 → 458.78
1,5 → 1.5
1.5 → 1.5
1.500 → 1500
1.500,50 → 1500.5
1500 → 1500

Unit normalizzate:

€, euro, eur → euro

h, ora, ore → minuti

min, minuto, minuti → minuti

Regola critica:

numeri senza unità NON vengono salvati come amount.

Esempi:

villa 2 → amount null
villa 2 mario → amount null
cliente 2026 → amount null

Esempi validati:

1.500,50 euro materiale
→ amount: 1500.5
→ unit: euro
→ type: Evento
→ status: NEW

1,5 ore lavoro
→ amount: 90
→ unit: minuti
→ type: Tempo
→ status: NEW

2h30 rendering
→ amount: 150
→ unit: minuti
→ type: Tempo
→ status: NEW

20 euro spesa materiale
→ amount: 20
→ unit: euro
→ type: Spesa
→ status: NEW

20 euro incasso cliente
→ amount: 20
→ unit: euro
→ type: Incasso
→ status: NEW

villa 2 mario
→ amount: null
→ unit: null
→ type: Evento
→ project_id: Villa 2
→ entity_id: Mario
→ status: NEW

18 min ristrutturazione bagno
→ amount: 18
→ unit: minuti
→ type: Tempo
→ project_id: Ristrutturazione Bagno
→ status: NEW
```

COMPORTAMENTO REALE

Parsing / Normalization / Type / Matching lato Retool:

parse_input_controlled
trigger_parse_debounced
ui_state.parsed
select1.value
project_state
entity_state
select_project
select_entity
`button_input_confirm` delega la conferma al coordinatore, che usa fonti runtime controllate
Per inserimento ed edit del NEW il coordinatore trasmette il comando `save` tramite PostgreSQL. Il server confronta la preimage in modifica e registra l’esito della richiesta.

Supporto attuale:

euro (€ / euro / eur)
ore (ora / ore / h)
minuti (min / minuto / minuti)
unità compatte
decimali italiani
migliaia italiane
multi-numero con selezione per prossimità
esclusione formato orario HH:MM
esclusione numeri senza unità
duration normalization ore/minuti → minuti
type classification base
match state project/entity
singleMatch project/entity
confirm guard su ambiguità non risolta

Limitazioni:

nessuna gestione multi-unità avanzata
giorni/settimane non convertiti automaticamente
giornata / mezza giornata non normalizzate
parole numeriche tipo “due ore” non supportate
nessuna type classification avanzata
nessun amount firmato
nessun direction field
nessun alias system
nessun fuzzy matching
il matching lato Retool non usa i riferimenti gerarchici introdotti da M05/T1
nessuna deduplicazione project/entity
creazione guidata project/entity implementata lato Retool tramite insert_project / insert_entity,
sempre previa conferma utente e senza salvataggio automatico dell’evento

EDITING EVENTI

Il sistema supporta modifica eventi in stato NEW.

Caratteristiche:

Il cambio del solo riferimento e l’apertura di una Operation usano lo stesso [comando di salvataggio](04_LOGOS_Retool_Architecture.md#instradamento-m06).

Campi modificati:

raw_input
amount
unit
event_date
project_id
entity_id
project_id/entity_id sono risolti dal coordinatore Retool da IAR e dalle scelte anagrafiche
updated_at
type

Vincoli applicativi:

editing consentito solo su eventi NEW
nessun edit diretto della riga WRITTEN o ERROR. Nella Draft i WRITTEN si rettificano tramite revisioni. Lo scarto ERROR rimane definitivo

Nota:

La guardia database rifiuta le operazioni incompatibili con il lifecycle, oltre alle guardie UI Retool.

Ingresso edit nella Draft T3

All’ingresso consentito `btn_edit` cattura l’evento NEW e il riferimento, poi avvia l’analisi correlata. Le guardie comprendono lo stato di riconciliazione T3, gli helper anagrafici e il compositore. Vedere il [registro T3](LOGOS_RETOOL_RUNTIME_REAL.md#cablaggio-corrente-t3).

------------------------------------------------
PROJECT / ENTITY CREATE SUGGESTION — IMPATTO SUPABASE
------------------------------------------------

Project / Entity Create Suggestion First Controlled Level è stato implementato lato Retool.

Impatto Supabase:

- nessuna modifica schema
- nessuna nuova tabella
- nessun nuovo campo
- nessuna modifica payload
- nessuna nuova RPC
- create_suggestion_state non viene persistito
- dismissed state non viene persistito
- candidateName / draftName non vengono persistiti come tali

Scritture possibili:

- insert_project scrive una nuova riga in projects
- insert_entity scrive una nuova riga in entities

Regole:

- insert_project / insert_entity partono solo dopo conferma esplicita utente
- la creazione project/entity non salva automaticamente l’evento
- l’evento richiede una conferma separata che invia il comando `save`
- project/entity mancanti possono restare null se l’utente ignora la suggestion
- project/entity ambigui bloccano il salvataggio lato Retool finché non risolti

Supabase non propone,
non decide,
non deduplica strutturalmente,
non collega automaticamente project/entity all’evento.

Fonte canonica per comportamento suggestion lato Retool:

- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

------------------------------------------------
COMMAND INTENT — IMPATTO SUPABASE
------------------------------------------------

Command Intent — Create Project / Entity è stato implementato lato Retool.

Impatto Supabase:

- nessuna modifica schema
- nessuna nuova tabella
- nessun campo command_intent
- nessun command_intent_payload
- nessun feedback_mode persistito
- nessuna modifica payload events
- nessuna nuova RPC

Comportamento:

- input “crea” mostra guida UI, senza scritture DB
- input “crea progetto [nome]” può eseguire insert_project solo dopo conferma utente
- input “crea entità [nome]” può eseguire insert_entity solo dopo conferma utente
- input “crea progetto [nome esistente]” non duplica se il frontend riconosce elemento già presente
- input “modifica evento” esegue solo routing UI verso lista eventi, senza update_event

Regola critica:

i comandi puri non creano record in events.

Supabase non distingue autonomamente evento ordinario da comando puro.
La distinzione avviene lato Retool tramite command_intent_state / input_analysis_result.

Fonte canonica per Command Intent lato Retool:

- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

------------------------------------------------
UI READINESS / PREVIEW ANALYSIS / INPUT ANALYSIS RESULT — IMPATTO SUPABASE
------------------------------------------------

I layer:

- ui_visibility_mode
- ui_visibility_state
- preview_analysis_state
- input_analysis_result

sono helper Retool read-only / UI-runtime.

Impatto Supabase:

- nessuna modifica schema
- nessuna nuova tabella
- nessun nuovo campo
- nessuna modifica payload
- nessuna nuova RPC
- nessuna persistenza di readiness
- nessuna persistenza di raw / selection / effective
- nessuna persistenza di canShowConfirm / canConfirm
- nessuna persistenza di hint/status preview
- nessuna persistenza di visibility state

Regole:

- input_analysis_result non costruisce payload
- preview_analysis_state non costruisce payload
- ui_visibility_mode non viene salvato
- ui_visibility_state non viene salvato
- button_input_confirm.Disabled resta guard funzionale lato Retool
- `confirm_event` costruisce il payload e i bind del ramo applicabile
- Gli helper UI non inviano mutazioni. La conferma della bozza è separata dalle scritture anagrafiche.

Nota:

input_analysis_result governa gli Hidden principali del flow input lato Retool,
ma non modifica dati Supabase.

ui_visibility_state resta residuo tecnico deprecabile / rollback lato Retool,
non stato Supabase.

Fonte canonica:

- 01_LOGOS_Input_System per logica input_analysis_result
- 06_LOGOS_View_Preview_System per preview_analysis_state / Sintesi / hint
- 04_LOGOS_Retool_Architecture per wiring Retool
- LOGOS_RETOOL_RUNTIME_REAL per runtime reale as-is

RACE CONDITION UPDATE → LISTA

Problema precedente:

update_event aggiornava correttamente il DB
events_new veniva refreshato troppo presto
la lista mostrava temporaneamente il dato vecchio
refresh pagina mostrava il dato corretto

Correzione lato Retool:

await savePromise
→ await events_new.trigger()

Risultato:

lista eventi aggiornata subito dopo update
nessun refresh pagina necessario
DB e UI allineati dopo save
ESEMPIO DATI REALI AGGIORNATI

Esempi storici non più rappresentativi:

"50 euro vaccinazione Alfie allevamento Aspri"
→ unit: null

non rappresenta più il comportamento atteso dopo Normalization Layer Base.

Comportamento atteso attuale:

50 euro vaccinazione Alfie allevamento Aspri
→ amount: 50
→ unit: euro
→ type: Evento o selezione manuale utente
→ project/entity secondo match state e select

50 minuti di prove
→ amount: 50
→ unit: minuti
→ type: Tempo

15:35 TEST
→ amount: null
→ unit: null
→ type: Evento

villa 2 mario
→ amount: null
→ unit: null
→ type: Evento
→ project_id: Villa 2
→ entity_id: Mario

1.500,50 euro materiale
→ amount: 1500.5
→ unit: euro
→ type: Evento

20 euro spesa materiale
→ amount: 20
→ unit: euro
→ type: Spesa

20 euro incasso cliente
→ amount: 20
→ unit: euro
→ type: Incasso

2h30 rendering
→ amount: 150
→ unit: minuti
→ type: Tempo

18 min ristrutturazione bagno
→ amount: 18
→ unit: minuti
→ type: Tempo
→ project_id: Ristrutturazione Bagno

4 aprile benzina 50 euro alfie allevamento aspri
→ amount: 50
→ unit: euro
→ type: Evento
→ project_id: ASPRI
→ entity_id: null finché ambiguità non risolta

Esempi successivi Project / Entity Create Suggestion:

villa sierri 15 sopralluogo referente kappa
→ insert_project se confermato dall’utente
→ insert_entity se confermato dall’utente
→ il comando `save` parte solo dopo Conferma evento
→ nessun salvataggio automatico evento

Esempi successivi Command Intent:

crea progetto Villa Nuova
→ insert_project se confermato dall’utente
→ nessuna scrittura di eventi

crea entità Patrizio
→ insert_entity se confermato dall’utente
→ nessuna scrittura di eventi

modifica evento
→ routing UI verso lista eventi
→ nessuna modifica dell’evento

TABELLA: projects
STRUTTURA

id (uuid, NOT NULL, default: gen_random_uuid())

name (text, NULL)

parent_project_id (uuid, NULL)

type (text, NULL)

status (text, NULL, default: 'ACTIVE')

created_at (timestamp, NULL, default: now())

CONSTRAINT

PRIMARY KEY:

id

UNIQUE:

name

CHECK:

2200_17545_1_not_null

VINCOLI M05/T1

CHECK projects_parent_not_self e FK projects_parent_project_fkey validati.
Indice projects_parent_project_id_idx e trigger projects_parent_guard attivi.

CARATTERISTICHE
name univoco → base per matching
Gerarchia stabile Project tramite parent_project_id, supportata dall’Editor nella Draft T1.
campo type usato in creazione N18 e nell’Editor
campo status letto e, da N20, modificabile volontariamente nell’Editor Retool

UTILIZZO REALE

utilizzato per matching testuale lato Retool
caricato da projects_list
utilizzato da project_state
select_project legge singleMatch da project_state
project_id salvato in events quando selezionato
priority match minimo gestito lato Retool
popolabile tramite insert_project lato Retool
insert_project può essere invocato da Project Create Suggestion o Command Intent
creazione sempre previa conferma utente
La creazione non assegna parent. L’Editor T1 permette l’assegnazione esplicita.
nessun evento creato automaticamente dopo insert_project
N18 invia ACTIVE esplicito, distinto dal default DB. N20 usa la PATCH condizionale esistente per gli stati e non cambia schema o FK.
nessun filtro operativo di matching introdotto da N20 per status INACTIVE/NULL

Esempi runtime:

villa → Villa + hint progetti più specifici
villa 2 → Villa 2
ristrutturazione bagno → Ristrutturazione Bagno
casa mare → Casa Mare

TABELLA: entities
STRUTTURA

id (uuid, NOT NULL, default: gen_random_uuid())

type (text, NULL)

name (text, NULL)

parent_entity_id (uuid, NULL)

status (text, NULL; nessun default DB documentato)

metadata (jsonb, NULL, default: {})

created_at (timestamp, NULL, default: now())

updated_at (timestamp, NULL, default: now())

CONSTRAINT

PRIMARY KEY:

id

CHECK:

2200_17557_1_not_null

Non c’è un vincolo UNIQUE su name.

CHECK entities_parent_not_self e FK entities_parent_entity_fkey validati.
Indice entities_parent_entity_id_idx e trigger entities_parent_guard attivi.

CARATTERISTICHE
struttura simile a projects
nessun vincolo di unicità
possibili duplicati
metadata disponibile per estensioni
supporto aggiornamento updated_at
parent_entity_id consente la gerarchia stabile Entity nella Draft T1.

UTILIZZO REALE

caricata in UI tramite entities_list
utilizzata da entity_state
select_entity legge singleMatch da entity_state
entity_id salvato in events quando selezionato
priority match minimo gestito lato Retool
popolabile tramite insert_entity lato Retool
insert_entity può essere invocato da Entity Create Suggestion o Command Intent
creazione sempre previa conferma utente
La creazione non assegna parent. L’Editor T1 permette l’assegnazione esplicita.
metadata non usato in modo strutturale

**Riscontri N20 del 12 novembre 2026:** SELECT indipendenti sui soli record di prova confermano transizioni Project/Entity, mantenimento di NULL con sola Tipologia e classificazioni Entity. La prova del solo Nome con NULL e i casi Project NULL sono simulati. L’omonima rinominata durante il collaudo è stata ripristinata con consenso mirato e il riferimento all’evento tramite UUID è stato preservato. Nessuna nuova DDL o migrazione N20, e nessuna acquisizione live in DOC-01. Per dettaglio delle prove e del contratto vedere Retool Runtime Real e Retool Architecture.
nessun evento creato automaticamente dopo insert_entity
N18 invia ACTIVE esplicito. N20 usa la PATCH condizionale esistente: le Entity legacy con status NULL conservano NULL quando si modifica soltanto Nome/Tipologia e si classificano soltanto per scelta esplicita.

Esempi runtime:

mario → Mario + hint entità più specifiche
mario rossi → Mario Rossi + hint entità più specifiche
mario rossi alfredo → Mario Rossi Alfredo
alfie mario rossi → ambiguità reale, conferma bloccata finché non viene scelta entità

TABELLA: system_logs
STRUTTURA

id (uuid, NOT NULL, default: gen_random_uuid())

event_id (uuid, NULL)

action (text, NULL)

timestamp (timestamp, NULL, default: now())

note (text, NULL)

CONSTRAINT

PRIMARY KEY:

id

ASSENTI:

foreign key su event_id
CARATTERISTICHE
struttura per logging eventi
supporto audit trail potenziale
non integrata nel runtime attuale
UTILIZZO REALE
nessun inserimento operativo rilevante
nessuna integrazione con Retool
non usata per versioning modifiche
non usata per audit trail update_event
RPC STORICA · update_event_status

⚠ NOTA

update_event_status gestisce SOLO lo stato:

WRITTEN
ERROR

NON gestisce editing contenuto evento.

PARAMETRI

event_id (text)

new_status (text)

IMPLEMENTAZIONE
begin
update events
set status = new_status
where id = event_id::uuid;
end;
CARATTERISTICHE
il corpo RPC non valida semanticamente l'input né lo stato precedente; la guardia sulla tabella verifica il lifecycle
nessun ritorno
nessun logging
nessun updated_at documentato nella RPC
nessun controllo transizione nel corpo RPC; controllo tramite trigger sulla tabella
COMPORTAMENTO GLOBALE SISTEMA

Flusso create evento ordinario:

input testo
→ Retool ui_visibility_mode / command_intent_state
→ se NON è comando puro
→ Retool parsing controlled
→ Retool normalization base
→ Retool duration normalization
→ Retool type classification base
→ Retool match state project/entity
→ Retool create_suggestion_state eventuale
→ select_project / select_entity
→ Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
→ preview
→ conferma delegata a `confirm_event`
→ m10_t2_act con il comando save per la creazione, incluse le aperture con o senza coppie
→ status NEW, riscontro e refresh di `events_new`

Flusso command puro:

input testo
→ Retool command_intent_state
→ input_analysis_result governa visibilità command lato UI
→ eventuale insert_project / insert_entity se confermato dall’utente
→ oppure routing UI verso lista eventi
→ nessun insert_event
→ nessun evento NEW

Flusso edit:

evento NEW
→ load raw_input
→ Retool parsing controlled
→ Retool normalization base
→ Retool duration normalization
→ Retool type classification base
→ Retool match state project/entity
→ select_project / select_entity
→ preview
→ conferma delegata a `confirm_event`
→ comando `save` con preimage del NEW, riferimento e ruoli nella stessa richiesta
→ stato invariato NEW, anche se cambiano tipo o chiavi esterne anagrafiche
→ riscontro e aggiornamento di `events_new`. Un edit invariato non scrive

Flusso processing:

NEW
→ apertura con `open_review`, poi conferma con `t2_act` e comando `review` che invoca `finish_review`
→ ricevuta tramite `t2_lookup` e riscontro dell’effetto. Per le pendenze T1 resta `command_result`
→ WRITTEN oppure ERROR definitivo. L’annullamento di un WRITTEN cambia l’efficacia mediante una revisione, senza convertirlo in ERROR

Il database:

non interpreta semanticamente i dati; verifica i riferimenti project/entity tramite FK e valida il lifecycle tramite trigger
non corregge dati
non normalizza dati
gestisce le decisioni, lo storico e i legami dei rimborsi M10
versiona i WRITTEN tramite revisioni separate, senza storico generale dei NEW
riceve il tipo ordinario e determina quello opposto per il rimborso guidato
non decide project/entity
non risolve ambiguità
non propone project/entity
non crea project/entity automaticamente
non distingue evento ordinario da comando puro
non interpreta Command Intent
non interpreta input_analysis_result
non interpreta preview_analysis_state
non governa visibility/readiness UI
non riceve match state
non riceve suggestion state
non riceve command state
non riceve feedback_mode
non riceve feedback_summary

STATO SISTEMA

events:

attivo
utilizzato
riceve dati normalizzati base da Retool
riceve durate certe normalizzate in minuti
riceve il tipo risolto dal risultato m06 dopo la scelta contestuale
riceve project_id/entity_id risolti dal coordinatore Retool
può correlarsi a operations.id tramite reference_id nullable
modificabile in stato NEW, con guardia database oltre al frontend
originali conservati in events, revisioni separate in logos_m10

projects:

attivo
utilizzato per matching lato Retool
utilizzato da project_state
name univoco
popolabile tramite insert_project lato Retool
insert_project usato da Project Create Suggestion e Command Intent
creazione sempre previa conferma utente
nessun evento creato automaticamente dopo insert_project
gerarchia Project stabile con vincoli R02 e consultazione nella Draft T1

entities:

attivo
utilizzato per matching lato Retool
utilizzato da entity_state
nessun vincolo unique
popolabile tramite insert_entity lato Retool
insert_entity usato da Entity Create Suggestion e Command Intent
creazione sempre previa conferma utente
nessun evento creato automaticamente dopo insert_entity
gerarchia Entity stabile con vincoli R02 e consultazione nella Draft T1

operations:

registro UUID della R03, immutabile e con almeno un evento associato a fine transazione
usato dal percorso PostgreSQL T2 e dall’apertura atomica T3. Le partecipazioni correnti hanno intervalli propri.

system_logs:

presente
inattivo

RPC NEL CATALOGO POSTGRESQL E VISIBILITÀ DATA API

- `update_event_status` resta nel catalogo come RPC storica. La Draft trasmette le mutazioni Event tramite `logos_m10_api.t2_act`. Le funzioni applicative richiamate sono descritte nello [Schema M10](05_LOGOS_Database_Schema.md#schema-m10).
- `logos_t2_start_operation` e `logos_t2_set_event_reference` risultano installate con R03. Entrambe erano assenti dall'ultima discovery qualificata della Data API del 1° dicembre. Sono poi state invocate via PostgreSQL attraverso il ruolo dedicato nella Draft e verificate nell’UAT desktop. [Firme e privilegi](#inventario-postgresql-r03) · [Esito REST storico](#impedimento-storico-della-data-api)

## Funzioni PostgreSQL M10

### T2 · tabella e tre funzioni

Estratti della migrazione R04-A. Il seguente testo documenta struttura, policy e corpi. Sono omessi i controlli di installazione, i passaggi temporanei di ruolo e i privilegi successivi R07–R08, riportati nelle [prove M10](#prove-m10). Non usare gli estratti per eseguire una migrazione. Il confronto R12 su `pg_proc.prosrc` per `t2_act` ha restituito SHA-256 `c49adef766a181ebbc271fe3c5d785c5e6ee127f54c5913f0e32c61ad591e730`.

````sql
CREATE TABLE logos_m10.t2_outcomes (
 req uuid PRIMARY KEY, digest text NOT NULL CHECK(digest ~ '^t2v1:[0-9a-f]{64}:[0-9a-f]{64}$'),
 state text NOT NULL CHECK(state IN ('done','closed')),
 result jsonb, recorded_at timestamptz NOT NULL DEFAULT clock_timestamp(),
 CHECK((state='closed' AND result IS NULL) OR
       (state='done' AND result IS NOT NULL AND jsonb_typeof(result)='object'
        AND (result->>'request_id') IS NOT DISTINCT FROM req::text))
);
REVOKE ALL ON logos_m10.t2_outcomes FROM PUBLIC,anon,authenticated,service_role,logos_retool_t2;
ALTER TABLE logos_m10.t2_outcomes ENABLE ROW LEVEL SECURITY;
CREATE POLICY t2_see ON logos_m10.t2_outcomes FOR SELECT TO logos_m10_owner USING(true);
CREATE POLICY t2_add ON logos_m10.t2_outcomes FOR INSERT TO logos_m10_owner WITH CHECK(true);
GRANT SELECT, INSERT(req,digest,state,result) ON logos_m10.t2_outcomes TO logos_m10_owner;
````

````sql
CREATE FUNCTION logos_m10_api.t2_digest(r uuid,c jsonb) RETURNS text
 LANGUAGE sql IMMUTABLE STRICT SET search_path=''
 AS $$ WITH x AS (SELECT encode(sha256(convert_to(jsonb_build_array('logos.t2.v1',r,c)::text,'UTF8')),'hex') AS fp)
 SELECT 't2v1:'||fp||':'||encode(sha256(convert_to('utvwefciuxtwoqvvcwel:t2v1:'||r::text||':'||fp,'UTF8')),'hex') FROM x $$;
CREATE FUNCTION logos_m10_api.t2_lookup(r uuid,h text) RETURNS jsonb
 LANGUAGE plpgsql STABLE SECURITY DEFINER SET search_path='' AS $$
DECLARE a logos_m10.t2_outcomes%rowtype;
BEGIN
 IF r IS NULL OR h IS NULL OR h !~ '^t2v1:[0-9a-f]{64}:[0-9a-f]{64}$' OR split_part(h,':',3) IS DISTINCT FROM
 encode(sha256(convert_to('utvwefciuxtwoqvvcwel:t2v1:'||r::text||':'||split_part(h,':',2),'UTF8')),'hex') THEN RAISE EXCEPTION 'invalid_identity'; END IF;
 SELECT * INTO a FROM logos_m10.t2_outcomes WHERE req=r;
 IF FOUND THEN
   IF h<>a.digest THEN RETURN jsonb_build_object('state','collision','req',r); END IF;
   RETURN jsonb_build_object('state',a.state,'req',r,'digest',h,'receipt',a.result);
 END IF;
 IF EXISTS(SELECT FROM logos_m10.review_receipts WHERE request_id=r)
 OR EXISTS(SELECT FROM logos_m10.revisions WHERE request_id=r)
 OR EXISTS(SELECT FROM logos_m10.refund_links WHERE request_id=r)
 THEN RETURN jsonb_build_object('state','legacy','req',r); END IF;
 RETURN jsonb_build_object('state','unknown','req',r);
END $$;
CREATE FUNCTION logos_m10_api.t2_act(m text,r uuid,h text,c jsonb) RETURNS jsonb
 LANGUAGE plpgsql VOLATILE SECURITY DEFINER SET search_path='' SET lock_timeout='3s'
 SET timezone='UTC' SET datestyle='ISO, YMD' AS $$
DECLARE a jsonb; b jsonb; id uuid; k text; f jsonb; keys text[];
BEGIN
 IF current_setting('transaction_isolation')<>'read committed' OR r IS NULL OR m IS NULL OR
    m NOT IN ('execute','close') OR (m='close')<>(c IS NULL) THEN RAISE EXCEPTION 'invalid_mode'; END IF;
 IF m='execute' AND (jsonb_typeof(c) IS DISTINCT FROM 'object' OR h IS DISTINCT FROM logos_m10_api.t2_digest(r,c)) THEN
    RAISE EXCEPTION 'command_mismatch'; END IF;
 IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:req:'||r::text,0)) THEN
    RETURN jsonb_build_object('state','busy','req',r); END IF;
 a:=logos_m10_api.t2_lookup(r,h);
 IF a->>'state'<>'unknown' THEN RETURN a; END IF;
 IF m='close' THEN
   INSERT INTO logos_m10.t2_outcomes(req,digest,state) VALUES(r,h,'closed');
   RETURN logos_m10_api.t2_lookup(r,h);
 END IF;
 k:=c->>'kind'; id:=(c->>'id')::uuid;
 keys:=ARRAY['kind','id'] || CASE k
  WHEN 'save' THEN ARRAY['expected','event','open','before','after','op_pairs']
  WHEN 'review' THEN ARRAY['status','seen']
  WHEN 'revision' THEN ARRAY['expected','action','patch','reason','family']
  WHEN 'refund' THEN ARRAY['seen','input','again']
  ELSE NULL::text[] END;
 IF jsonb_typeof(c->'id') NOT IN ('string','null') OR k IS NULL OR k NOT IN ('save','review','revision','refund') OR NOT (c ?& keys) OR c-keys<>'{}'::jsonb
 OR (id IS NULL AND k<>'save') THEN RAISE EXCEPTION 'invalid_shape'; END IF;
 CASE k
 WHEN 'save' THEN
   IF jsonb_typeof(c->'open') IS DISTINCT FROM 'boolean' THEN RAISE EXCEPTION 'invalid_open'; END IF;
   SELECT jsonb_build_object('request_id',r,'event_id',x.event_id,'operation_id',x.operation_id,'roles',x.roles)
   INTO STRICT b FROM logos_t3.save_event(id,nullif(c->'expected','null'::jsonb),c->'event',(c->>'open')::boolean,
      c->'before',c->'after',nullif(c->'op_pairs','null'::jsonb)) x;
 WHEN 'review' THEN b:=logos_m10_api.finish_review(r,id,c->>'status',c->'seen');
 WHEN 'revision' THEN
   IF jsonb_typeof(c->'reason') NOT IN ('string','null') OR jsonb_typeof(c->'expected')<>'number' THEN
    RAISE EXCEPTION 'invalid_revision'; END IF;
   b:=logos_m10_api.revise(r,id,(c->>'expected')::integer,c->>'action',c->'patch',c->>'reason',c->'family');
 WHEN 'refund' THEN
   IF jsonb_typeof(c->'again') IS DISTINCT FROM 'boolean' THEN RAISE EXCEPTION 'invalid_ack'; END IF;
   f:=logos_m10.refund_state(id);
   IF f->'seen' IS DISTINCT FROM c->'seen' THEN RAISE EXCEPTION 'family_changed'; END IF;
   IF NOT (c->>'again')::boolean AND EXISTS(SELECT FROM jsonb_array_elements(f->'items') j
      WHERE j->'active'='true'::jsonb AND (j->>'amount')::numeric=(c#>>'{input,amount}')::numeric)
      THEN RAISE EXCEPTION 'explicit_ack_required'; END IF;
   b:=logos_m10_api.record_refund(r,id,c->'seen',c->'input');
 END CASE;
 INSERT INTO logos_m10.t2_outcomes(req,digest,state,result) VALUES(r,h,'done',b||jsonb_build_object('kind',k,'target',id));
 RETURN logos_m10_api.t2_lookup(r,h);
END $$;
````

### T1 · catalogo precedente

### Definizioni dal catalogo R04-D

Trascrizione documentale delle 13 funzioni interne e delle sette API dal campo `catalogo.dopo.preimage` della ricevuta R04-D. La fonte registra le definizioni PostgreSQL. I blocchi non ricostruiscono gli script di migrazione con DDL, ACL e controlli e non sono una procedura da eseguire.

<details><summary><code>logos_m10.review_snapshot</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.review_snapshot(p_id uuid)
 RETURNS jsonb
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
 SET "TimeZone" TO 'UTC'
 SET "DateStyle" TO 'ISO, YMD'
AS $function$
SELECT jsonb_build_object(
 'snapshot_format',1,'id',e.id,'status',e.status,'raw_input',e.raw_input,'type',e.type,
 'amount_exact',e.amount::text,'unit',e.unit,'event_date',e.event_date,
 'project_id',e.project_id,'entity_id',e.entity_id,'reference_id',e.reference_id,
 'notes',e.notes,'source',e.source,'payment_method',e.payment_method,
 'payload_text',e.payload::text,'updated_at',e.updated_at,'created_at',e.created_at,
 'pairs',(SELECT coalesce(jsonb_agg(jsonb_build_array(r.entity_id,r.role_code)
         ORDER BY r.entity_id,r.role_code COLLATE pg_catalog."C"),'[]'::jsonb)
         FROM logos_t3.read_roles('event',e.id) r))
FROM public.events e WHERE e.id=p_id
$function$
````

</details>

<details><summary><code>logos_m10.review_transition</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.review_transition(p_request uuid, p_id uuid, p_status text, p_seen jsonb)
 RETURNS jsonb
 LANGUAGE plpgsql
 SECURITY DEFINER
 SET search_path TO ''
 SET lock_timeout TO '3s'
 SET "TimeZone" TO 'UTC'
AS $function$
DECLARE
 v_changed uuid; v_now jsonb; v_log logos_m10.review_receipts%ROWTYPE;
BEGIN
 IF current_setting('transaction_isolation') <> 'read committed'
 OR p_request IS NULL OR p_id IS NULL OR p_status IS NULL
 OR p_status NOT IN ('WRITTEN','ERROR') OR jsonb_typeof(p_seen) IS DISTINCT FROM 'object'
 OR p_seen->'snapshot_format' IS DISTINCT FROM '1'::jsonb OR p_seen->>'status' IS DISTINCT FROM 'NEW' OR p_seen->>'id' IS DISTINCT FROM p_id::text
 THEN RAISE EXCEPTION 'LOGOS_M10: invalid_request' USING ERRCODE='22023'; END IF;
 IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:req:'||p_request::text,0))
 THEN RAISE EXCEPTION 'LOGOS_M10: busy' USING ERRCODE='55P03'; END IF;
 PERFORM 1 FROM public.events WHERE id=p_id FOR NO KEY UPDATE;
 IF NOT FOUND THEN RAISE EXCEPTION 'LOGOS_M10: missing'; END IF;
 v_now:=logos_m10.review_snapshot(p_id);
 IF v_now IS NULL THEN RAISE EXCEPTION 'LOGOS_M10: missing_snapshot'; END IF;
 SELECT * INTO v_log FROM logos_m10.review_receipts WHERE request_id=p_request;
 IF FOUND THEN
   IF v_log.snapshot_format<>1 OR v_log.event_id IS DISTINCT FROM p_id OR v_log.outcome IS DISTINCT FROM p_status
      OR v_now IS DISTINCT FROM (p_seen||jsonb_build_object('status',p_status))
   THEN RAISE EXCEPTION 'LOGOS_M10: request_collision'; END IF;
   RETURN to_jsonb(v_log);
 END IF;
 IF v_now IS DISTINCT FROM p_seen THEN RAISE EXCEPTION 'LOGOS_M10: review_changed'; END IF;
 UPDATE public.events SET status=p_status WHERE id=p_id AND status='NEW' RETURNING id INTO STRICT v_changed;
 v_now:=logos_m10.review_snapshot(p_id);
 IF v_changed IS DISTINCT FROM p_id OR v_now IS DISTINCT FROM (p_seen||jsonb_build_object('status',p_status))
 THEN RAISE EXCEPTION 'LOGOS_M10: transition_mismatch'; END IF;
 INSERT INTO logos_m10.review_receipts(request_id,event_id,outcome)
 VALUES (p_request,p_id,p_status) RETURNING * INTO v_log;
 RETURN to_jsonb(v_log);
END
$function$
````

</details>

<details><summary><code>logos_m10.review_result</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.review_result(p_request uuid)
 RETURNS jsonb
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
 SET "TimeZone" TO 'UTC'
AS $function$ SELECT to_jsonb(r) FROM logos_m10.review_receipts r WHERE r.request_id=p_request $function$
````

</details>

<details><summary><code>logos_m10.reject_edit</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.reject_edit()
 RETURNS trigger
 LANGUAGE plpgsql
 SET search_path TO ''
AS $function$
BEGIN RAISE EXCEPTION 'LOGOS_M10B: immutable' USING ERRCODE='23514'; END
$function$
````

</details>

<details><summary><code>logos_m10.check_event_additions</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.check_event_additions(p_delta jsonb)
 RETURNS void
 LANGUAGE sql
 SECURITY DEFINER
 SET search_path TO ''
AS $function$ SELECT logos_t3.check_roles('event',p_delta) $function$
````

</details>

<details><summary><code>logos_m10.fact_state</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.fact_state(p_root uuid, p_include_cancelled boolean DEFAULT false)
 RETURNS TABLE(root_id uuid, head_rev integer, content_rev integer, active boolean, recorded_at timestamp with time zone, reference_id uuid, original_input text, raw_input text, type text, amount numeric, unit text, event_date date, project_id uuid, entity_id uuid, pairs jsonb, contribution text)
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
AS $function$
WITH chosen AS (
 SELECT e.id AS root_id,coalesce(h.rev,0) AS head_rev,coalesce(c.rev,0) AS content_rev,
        (h.action IS DISTINCT FROM 'CANCEL') AS active,h.recorded_at,
        e.reference_id,e.raw_input AS original_input,
        CASE WHEN c.rev IS NULL THEN e.raw_input ELSE c.raw_input END AS raw_input,
        CASE WHEN c.rev IS NULL THEN e.type ELSE c.type END AS type,
        CASE WHEN c.rev IS NULL THEN e.amount ELSE c.amount END AS amount,
        CASE WHEN c.rev IS NULL THEN e.unit ELSE c.unit END AS unit,
        CASE WHEN c.rev IS NULL THEN e.event_date ELSE c.event_date END AS event_date,
        CASE WHEN c.rev IS NULL THEN e.project_id ELSE c.project_id END AS project_id,
        CASE WHEN c.rev IS NULL THEN e.entity_id ELSE c.entity_id END AS entity_id,
        CASE WHEN c.rev IS NULL THEN
         (SELECT jsonb_agg(jsonb_build_object('entity_id',r.entity_id,'role_code',r.role_code)
            ORDER BY r.entity_id,r.role_code COLLATE pg_catalog."C") FROM logos_t3.read_roles('event',e.id) r)
        ELSE
         (SELECT jsonb_agg(jsonb_build_object('entity_id',r.entity_id,'role_code',r.role_code)
            ORDER BY r.entity_id,r.role_code COLLATE pg_catalog."C") FROM logos_m10.revision_pairs r WHERE r.root_id=e.id AND r.rev=c.rev)
        END AS role_pairs
 FROM public.events e
 LEFT JOIN LATERAL (SELECT r.rev,r.action,r.recorded_at FROM logos_m10.revisions r WHERE r.root_id=e.id ORDER BY r.rev DESC LIMIT 1) h ON true
 LEFT JOIN LATERAL (SELECT r.* FROM logos_m10.revisions r WHERE r.root_id=e.id AND r.action='CORRECT' ORDER BY r.rev DESC LIMIT 1) c ON true
 WHERE e.status='WRITTEN' AND (p_root IS NULL OR e.id=p_root)
   AND e.id<>'9ca4c09f-0056-495e-920a-ee17e2b4f020'::uuid
)
SELECT s.root_id,s.head_rev,s.content_rev,s.active,s.recorded_at,s.reference_id,s.original_input,
 s.raw_input,s.type,s.amount,s.unit,s.event_date,s.project_id,s.entity_id,coalesce(s.role_pairs,'[]'::jsonb),
 CASE WHEN NOT s.active THEN 'cancelled'
      WHEN s.type='Evento' THEN 'informational'
      WHEN s.amount>0 AND s.amount<'Infinity'::numeric AND s.type IN ('Incasso','Spesa') AND s.unit='euro' AND s.amount=trunc(s.amount,4) THEN 'money'
      WHEN s.amount>0 AND s.amount<'Infinity'::numeric AND s.type='Tempo' AND s.unit='minuti' AND s.amount=trunc(s.amount) THEN 'duration'
      ELSE 'unclassified' END
FROM chosen s WHERE s.active OR p_include_cancelled IS TRUE
$function$
````

</details>

<details><summary><code>logos_m10.revision_result</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.revision_result(p_request uuid)
 RETURNS jsonb
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
 SET "TimeZone" TO 'UTC'
AS $function$
 SELECT jsonb_build_object('request_id',r.request_id,'root_id',r.root_id,'rev',r.rev,'action',r.action,'recorded_at',r.recorded_at)
 FROM logos_m10.revisions r WHERE r.request_id=p_request
$function$
````

</details>

<details><summary><code>logos_m10.revise</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.revise(p_request uuid, p_root uuid, p_expected integer, p_action text, p_patch jsonb, p_reason text DEFAULT NULL::text)
 RETURNS jsonb
 LANGUAGE plpgsql
 SECURITY DEFINER
 SET search_path TO ''
 SET lock_timeout TO '3s'
 SET "TimeZone" TO 'UTC'
 SET "DateStyle" TO 'ISO, YMD'
AS $function$
DECLARE
 v_old logos_m10.revisions%ROWTYPE;
 v_curr record; v_next record; v_fields record;
 v_reason text:=nullif(btrim(p_reason),'');
 v_patch jsonb:=p_patch;
 v_data jsonb; v_pairs jsonb; v_added jsonb; v_rev int;
BEGIN
 IF current_setting('transaction_isolation')<>'read committed' OR p_request IS NULL OR p_root IS NULL
 OR p_expected IS NULL OR p_expected<0 OR p_action IS NULL OR p_action NOT IN ('CORRECT','CANCEL','RESTORE')
 OR jsonb_typeof(v_patch) IS DISTINCT FROM 'object'
 OR (p_action='CORRECT')<>(v_patch<>'{}'::jsonb)
 OR v_patch-ARRAY['raw_input','type','amount','unit','event_date','project_id','entity_id','pairs']<>'{}'::jsonb
 THEN RAISE EXCEPTION 'LOGOS_M10B: invalid_request' USING ERRCODE='22023'; END IF;
 IF v_patch ? 'pairs' THEN
  v_patch:=jsonb_set(v_patch,'{pairs}',logos_t3.pairs(v_patch->'pairs'));
 END IF;
 IF v_patch ? 'amount' AND v_patch->'amount'<>'null'::jsonb THEN
  IF jsonb_typeof(v_patch->'amount')<>'string' OR (v_patch->>'amount') COLLATE pg_catalog."C" !~ '^[0-9]+([.][0-9]+)?$'
  THEN RAISE EXCEPTION 'LOGOS_M10B: exact_decimal_required' USING ERRCODE='22023'; END IF;
  v_patch:=jsonb_set(v_patch,'{amount}',to_jsonb((v_patch->>'amount')::numeric));
 END IF;
 IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:req:'||p_request::text,0))
 THEN RAISE EXCEPTION 'LOGOS_M10B: busy' USING ERRCODE='55P03'; END IF;
 SELECT * INTO v_old FROM logos_m10.revisions WHERE request_id=p_request;
 IF FOUND THEN
  IF v_old.root_id<>p_root OR v_old.rev-1<>p_expected OR v_old.action<>p_action OR v_old.patch<>v_patch
   OR v_old.reason IS DISTINCT FROM v_reason
  THEN RAISE EXCEPTION 'LOGOS_M10B: request_collision'; END IF;
  RETURN logos_m10.revision_result(p_request);
 END IF;
 IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:root:'||p_root::text,0))
 THEN RAISE EXCEPTION 'LOGOS_M10B: busy' USING ERRCODE='55P03'; END IF;
 SELECT * INTO v_curr FROM logos_m10.fact_state(p_root,true);
 IF NOT FOUND THEN RAISE EXCEPTION 'LOGOS_M10B: ineligible'; END IF;
 IF v_curr.head_rev<>p_expected THEN RAISE EXCEPTION 'LOGOS_M10B: review_changed'; END IF;
 IF v_curr.active=(p_action='RESTORE') THEN RAISE EXCEPTION 'LOGOS_M10B: wrong_action'; END IF;
 v_rev:=p_expected+1;
 IF p_action='CORRECT' THEN
  v_pairs:=coalesce(v_patch->'pairs',v_curr.pairs);
  v_data:=jsonb_build_object('raw_input',v_curr.raw_input,'type',v_curr.type,'amount',v_curr.amount,'unit',v_curr.unit,
    'event_date',v_curr.event_date,'project_id',v_curr.project_id,'entity_id',v_curr.entity_id,'reference_id',v_curr.reference_id)
    || (v_patch-'pairs');
  SELECT f.* INTO STRICT v_fields FROM logos_t3.parse_event(v_data) f;
  IF ROW(v_fields.raw_input,v_fields.type,v_fields.amount,v_fields.unit,v_fields.event_date,v_fields.project_id,v_fields.entity_id,v_pairs)
   IS NOT DISTINCT FROM ROW(v_curr.raw_input,v_curr.type,v_curr.amount,v_curr.unit,v_curr.event_date,v_curr.project_id,v_curr.entity_id,v_curr.pairs)
   THEN RAISE EXCEPTION 'LOGOS_M10B: unchanged'; END IF;
  SELECT coalesce(jsonb_agg(x.item),'[]'::jsonb) INTO v_added FROM jsonb_array_elements(v_pairs) x(item)
    WHERE NOT (v_curr.pairs @> jsonb_build_array(x.item));
  PERFORM logos_m10.check_event_additions(v_added);
  INSERT INTO logos_m10.revisions(root_id,rev,request_id,action,reason,patch,raw_input,type,amount,unit,event_date,project_id,entity_id)
   VALUES(p_root,v_rev,p_request,p_action,v_reason,v_patch,v_fields.raw_input,v_fields.type,v_fields.amount,v_fields.unit,
     v_fields.event_date,v_fields.project_id,v_fields.entity_id);
  INSERT INTO logos_m10.revision_pairs(root_id,rev,entity_id,role_code)
   SELECT p_root,v_rev,d.entity_id,d.role_code FROM jsonb_to_recordset(v_pairs) d(entity_id uuid,role_code text);
 ELSE
  INSERT INTO logos_m10.revisions(root_id,rev,request_id,action,reason,patch)
   VALUES(p_root,v_rev,p_request,p_action,v_reason,v_patch);
 END IF;
 SELECT * INTO STRICT v_next FROM logos_m10.fact_state(p_root,true);
 IF v_next.head_rev<>v_rev OR v_next.active<>(p_action<>'CANCEL')
 OR v_next.reference_id IS DISTINCT FROM v_curr.reference_id
 OR v_next.content_rev<>(CASE WHEN p_action='CORRECT' THEN v_rev ELSE v_curr.content_rev END)
 OR v_next.pairs IS DISTINCT FROM coalesce(v_pairs,v_curr.pairs)
 THEN RAISE EXCEPTION 'LOGOS_M10B: mismatch'; END IF;
 IF p_action='CORRECT' THEN
  IF ROW(v_next.raw_input,v_next.type,v_next.amount,v_next.unit,v_next.event_date,v_next.project_id,v_next.entity_id)
    IS DISTINCT FROM ROW(v_fields.raw_input,v_fields.type,v_fields.amount,v_fields.unit,v_fields.event_date,v_fields.project_id,v_fields.entity_id)
  THEN RAISE EXCEPTION 'LOGOS_M10B: content_mismatch'; END IF;
 ELSE
  IF ROW(v_next.raw_input,v_next.type,v_next.amount,v_next.unit,v_next.event_date,v_next.project_id,v_next.entity_id)
    IS DISTINCT FROM ROW(v_curr.raw_input,v_curr.type,v_curr.amount,v_curr.unit,v_curr.event_date,v_curr.project_id,v_curr.entity_id)
  THEN RAISE EXCEPTION 'LOGOS_M10B: restore_mismatch'; END IF;
 END IF;
 RETURN logos_m10.revision_result(p_request);
END
$function$
````

</details>

<details><summary><code>logos_m10.fact_history</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.fact_history(p_root uuid)
 RETURNS TABLE(rev integer, request_id uuid, action text, recorded_at timestamp with time zone, reason text, changes jsonb)
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
AS $function$
 SELECT r.rev,r.request_id,r.action,r.recorded_at,r.reason,
 CASE WHEN jsonb_typeof(r.patch->'amount')='number' THEN jsonb_set(r.patch,'{amount}',to_jsonb(r.patch->>'amount')) ELSE r.patch END
 FROM logos_m10.revisions r WHERE r.root_id=p_root ORDER BY r.rev
$function$
````

</details>

<details><summary><code>logos_m10.refund_insert_new</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.refund_insert_new(p_event jsonb, p_pairs jsonb)
 RETURNS uuid
 LANGUAGE sql
 SECURITY DEFINER
 SET search_path TO ''
AS $function$
 SELECT s.event_id FROM logos_t3.save_event(NULL,NULL,p_event,false,'[]'::jsonb,p_pairs,NULL) s
$function$
````

</details>

<details><summary><code>logos_m10.refund_result</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.refund_result(p_request uuid)
 RETURNS jsonb
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
 SET "TimeZone" TO 'UTC'
AS $function$
 SELECT jsonb_build_object('request_id',l.request_id,'source_id',l.source_id,'source_rev',l.source_rev,
    'refund_id',l.refund_id,'review_request_id',a.request_id,'recorded_at',l.recorded_at)
 FROM logos_m10.refund_links l JOIN logos_m10.review_receipts a ON a.event_id=l.refund_id
 WHERE l.request_id=p_request AND a.outcome='WRITTEN'
$function$
````

</details>

<details><summary><code>logos_m10.refund_state</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.refund_state(p_event uuid)
 RETURNS jsonb
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
 SET "DateStyle" TO 'ISO, YMD'
AS $function$
WITH target AS (
 SELECT coalesce((SELECT r.source_id FROM logos_m10.refund_links r WHERE r.refund_id=p_event),p_event) AS id
), src AS (
 SELECT e.* FROM target t CROSS JOIN LATERAL logos_m10.fact_state(t.id,true) e WHERE t.id IS NOT NULL AND e.root_id=t.id
), children AS (
 SELECT l.refund_id,l.source_rev,c.head_rev,c.active,c.event_date,c.type,c.amount,
  (s.active AND s.contribution='money' AND c.contribution='money' AND ((s.type='Incasso' AND c.type='Spesa') OR (s.type='Spesa' AND c.type='Incasso'))
   AND c.reference_id IS NOT DISTINCT FROM s.reference_id
   AND (s.event_date IS NULL OR c.event_date IS NULL OR c.event_date>=s.event_date)) IS TRUE AS valid
 FROM src s JOIN logos_m10.refund_links l ON l.source_id=s.root_id
 LEFT JOIN LATERAL logos_m10.fact_state(l.refund_id,true) c ON true
), totals AS (
 SELECT coalesce(sum(amount) FILTER (WHERE active AND valid),0) AS used,
  coalesce(bool_or(head_rev IS NULL OR (active AND NOT valid)),false) AS conflict,
  coalesce(bool_or(active AND event_date IS NULL),false) AS undated,
  coalesce(jsonb_agg(jsonb_build_array(refund_id,head_rev) ORDER BY refund_id),'[]'::jsonb) AS versions,
  coalesce(jsonb_agg(jsonb_build_object('id',refund_id,'source_rev',source_rev,'rev',head_rev,'active',active,
    'amount',amount::text,'type',type,'date',event_date,'consistent',CASE WHEN active THEN valid END) ORDER BY refund_id),'[]'::jsonb) AS items
 FROM children
), context AS (
 SELECT s.*,t.*,
  CASE WHEN NOT s.active THEN 'cancelled'
       WHEN s.contribution<>'money' THEN 'ineligible'
       WHEN t.conflict THEN 'inconsistent'
       WHEN t.used>s.amount THEN 'excess'
       WHEN t.used=s.amount THEN 'full'
       ELSE 'available' END AS state
 FROM src s CROSS JOIN totals t
)
SELECT jsonb_build_object(
 'seen',jsonb_build_object('format',1,'source_id',x.root_id,'source_rev',x.head_rev,'children',x.versions),
 'source_id',x.root_id,'source_rev',x.head_rev,'type',x.type,'amount',x.amount::text,'event_date',x.event_date,
 'project_id',x.project_id,'entity_id',x.entity_id,'operation_id',x.reference_id,'pairs',x.pairs,
 'state',x.state,'refunded',CASE WHEN x.state IN ('available','full','excess') THEN x.used::text END,
 'remaining',CASE WHEN x.state IN ('available','full') THEN (x.amount-x.used)::text END,
 'excess',CASE WHEN x.state='excess' THEN (x.used-x.amount)::text END,
 'chronology_incomplete',x.undated OR x.event_date IS NULL,'items',x.items)
FROM context x
$function$
````

</details>

<details><summary><code>logos_m10.record_refund</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10.record_refund(p_request uuid, p_source uuid, p_seen jsonb, p_input jsonb)
 RETURNS jsonb
 LANGUAGE plpgsql
 SECURITY DEFINER
 SET search_path TO ''
 SET lock_timeout TO '3s'
 SET "TimeZone" TO 'UTC'
 SET "DateStyle" TO 'ISO, YMD'
AS $function$
DECLARE
 v_keys text[]:=ARRAY['raw_input','amount','event_date','project_id','entity_id','pairs'];
 v_command jsonb; v_pairs jsonb; v_prev logos_m10.refund_links%ROWTYPE;
 v_state jsonb; v_amount numeric; v_type text; v_event jsonb; v_fields record;
 v_id uuid; v_child uuid; v_seen jsonb; v_review uuid; v_ack jsonb; v_after jsonb; v_result jsonb;
BEGIN
 IF current_setting('transaction_isolation')<>'read committed' OR p_request IS NULL OR p_source IS NULL
 OR jsonb_typeof(p_seen) IS DISTINCT FROM 'object' OR jsonb_typeof(p_input) IS DISTINCT FROM 'object'
 OR NOT (p_input ?& v_keys) OR p_input-v_keys<>'{}'::jsonb
 OR jsonb_typeof(p_input->'amount') IS DISTINCT FROM 'string'
 OR (p_input->>'amount') COLLATE pg_catalog."C" !~ '^[0-9]+([.][0-9]+)?$'
 THEN RAISE EXCEPTION 'LOGOS_M10C: invalid_request' USING ERRCODE='22023'; END IF;
 v_amount:=(p_input->>'amount')::numeric;
 v_pairs:=logos_t3.pairs(p_input->'pairs');
 v_command:=jsonb_build_object('seen',p_seen,'input',jsonb_set(p_input,'{pairs}',v_pairs));
 IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:req:'||p_request::text,0))
 THEN RAISE EXCEPTION 'LOGOS_M10C: busy' USING ERRCODE='55P03'; END IF;
 SELECT * INTO v_prev FROM logos_m10.refund_links WHERE request_id=p_request;
 IF FOUND THEN
  IF v_prev.source_id<>p_source OR v_prev.command<>v_command THEN RAISE EXCEPTION 'LOGOS_M10C: request_collision'; END IF;
  v_result:=logos_m10.refund_result(p_request);
  IF v_result IS NULL THEN RAISE EXCEPTION 'LOGOS_M10C: missing_receipt'; END IF;
  RETURN v_result;
 END IF;
 IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:root:'||p_source::text,0))
 THEN RAISE EXCEPTION 'LOGOS_M10C: busy' USING ERRCODE='55P03'; END IF;
 IF EXISTS(SELECT FROM logos_m10.refund_links WHERE refund_id=p_source)
 THEN RAISE EXCEPTION 'LOGOS_M10C: nested'; END IF;
 FOR v_child IN SELECT refund_id FROM logos_m10.refund_links WHERE source_id=p_source ORDER BY refund_id LOOP
  IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:root:'||v_child::text,0))
  THEN RAISE EXCEPTION 'LOGOS_M10C: busy' USING ERRCODE='55P03'; END IF;
 END LOOP;
 v_state:=logos_m10.refund_state(p_source);
 IF v_state IS NULL OR (v_state->>'source_id')::uuid IS DISTINCT FROM p_source
 THEN RAISE EXCEPTION 'LOGOS_M10C: ineligible'; END IF;
 IF v_state->'seen' IS DISTINCT FROM p_seen THEN RAISE EXCEPTION 'LOGOS_M10C: review_changed'; END IF;
 IF v_state->>'state' IS DISTINCT FROM 'available' THEN RAISE EXCEPTION 'LOGOS_M10C: unavailable'; END IF;
 IF v_amount>(v_state->>'remaining')::numeric THEN RAISE EXCEPTION 'LOGOS_M10C: exceeds_remaining'; END IF;
 v_type:=CASE v_state->>'type' WHEN 'Incasso' THEN 'Spesa' WHEN 'Spesa' THEN 'Incasso' END;
 v_event:=(p_input-'pairs') || jsonb_build_object('type',v_type,'unit','euro','amount',v_amount,'reference_id',v_state->'operation_id');
 SELECT f.* INTO STRICT v_fields FROM logos_t3.parse_event(v_event) f;
 IF v_fields.event_date<(v_state->>'event_date')::date THEN RAISE EXCEPTION 'LOGOS_M10C: before_source'; END IF;
 v_id:=logos_m10.refund_insert_new(v_event,v_pairs);
 v_seen:=logos_m10.review_snapshot(v_id);
 IF v_id IS NULL OR v_seen IS NULL OR v_seen->>'status' IS DISTINCT FROM 'NEW'
 OR (v_seen->>'id')::uuid IS DISTINCT FROM v_id
 OR ROW(v_seen->>'raw_input',v_seen->>'type',(v_seen->>'amount_exact')::numeric,v_seen->>'unit',
    (v_seen->>'event_date')::date,(v_seen->>'project_id')::uuid,(v_seen->>'entity_id')::uuid,(v_seen->>'reference_id')::uuid)
 IS DISTINCT FROM ROW(v_fields.raw_input,v_type,v_amount,'euro'::text,v_fields.event_date,v_fields.project_id,v_fields.entity_id,v_fields.reference_id)
 OR v_seen->'pairs' IS DISTINCT FROM (SELECT coalesce(jsonb_agg(jsonb_build_array(j->'entity_id',j->'role_code') ORDER BY i),'[]'::jsonb)
    FROM jsonb_array_elements(v_pairs) WITH ORDINALITY t(j,i))
 THEN RAISE EXCEPTION 'LOGOS_M10C: draft_mismatch'; END IF;
 v_review:=gen_random_uuid();
 v_ack:=logos_m10.review_transition(v_review,v_id,'WRITTEN',v_seen);
 IF (v_ack->>'event_id')::uuid IS DISTINCT FROM v_id OR (v_ack->>'request_id')::uuid IS DISTINCT FROM v_review
 OR v_ack->>'outcome' IS DISTINCT FROM 'WRITTEN'
 THEN RAISE EXCEPTION 'LOGOS_M10C: review_mismatch'; END IF;
 INSERT INTO logos_m10.refund_links(request_id,source_id,source_rev,refund_id,command)
 VALUES(p_request,p_source,(v_state->>'source_rev')::integer,v_id,v_command);
 v_after:=logos_m10.refund_state(v_id);
 v_result:=logos_m10.refund_result(p_request);
 IF v_after IS NULL OR (v_after->>'source_id')::uuid IS DISTINCT FROM p_source
 OR (v_after->>'remaining')::numeric IS DISTINCT FROM (v_state->>'remaining')::numeric-v_amount
 OR v_result IS NULL OR (v_result->>'refund_id')::uuid IS DISTINCT FROM v_id
 OR (v_result->>'review_request_id')::uuid IS DISTINCT FROM v_review
 THEN RAISE EXCEPTION 'LOGOS_M10C: result_mismatch'; END IF;
 RETURN v_result;
END
$function$
````

</details>

<details><summary><code>logos_m10_api.open_review</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10_api.open_review(p_id uuid)
 RETURNS jsonb
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
AS $function$
 SELECT (s-ARRAY['payload_text','source','payment_method','notes']) || jsonb_build_object('aux_digest',encode(sha256(convert_to((jsonb_build_object('payload_text',s->'payload_text','source',s->'source','payment_method',s->'payment_method','notes',s->'notes'))::text,'UTF8')),'hex'))
 FROM (SELECT logos_m10.review_snapshot(p_id) AS s OFFSET 0) r WHERE s->>'status'='NEW'
$function$
````

</details>

<details><summary><code>logos_m10_api.fact_detail</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10_api.fact_detail(p_id uuid)
 RETURNS jsonb
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
 SET "TimeZone" TO 'UTC'
 SET "DateStyle" TO 'ISO, YMD'
AS $function$
 SELECT jsonb_build_object(
 'current',to_jsonb(f)||jsonb_build_object('amount',f.amount::text),
 'original',logos_m10.review_snapshot(f.root_id)-ARRAY['payload_text','source','payment_method','notes'],
 'history',(SELECT coalesce(jsonb_agg(to_jsonb(h) ORDER BY h.rev),'[]'::jsonb) FROM logos_m10.fact_history(f.root_id) h),
 'family',logos_m10.refund_state(f.root_id))
 FROM logos_m10.fact_state(p_id,true) f WHERE p_id IS NOT NULL AND f.root_id=p_id
$function$
````

</details>

<details><summary><code>logos_m10_api.list_facts</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10_api.list_facts(p_active boolean, p_after uuid, p_search text, p_projects uuid[], p_entities uuid[])
 RETURNS jsonb
 LANGUAGE sql
 STABLE SECURITY DEFINER
 SET search_path TO ''
 SET "TimeZone" TO 'UTC'
 SET "DateStyle" TO 'ISO, YMD'
AS $function$
WITH cursor_row AS (
 SELECT e.id,e.created_at FROM public.events e JOIN logos_m10.fact_state(p_after,true) a ON a.root_id=e.id WHERE e.id=p_after AND a.active=p_active
), page AS (
 SELECT f.root_id,f.head_rev,f.active,f.raw_input,f.type,f.amount::text AS amount,f.unit,f.event_date,
        f.project_id,f.entity_id,f.reference_id,f.contribution,l.source_id AS refund_of,e.created_at
 FROM logos_m10.fact_state(NULL,true) f
 JOIN public.events e ON e.id=f.root_id
 LEFT JOIN logos_m10.refund_links l ON l.refund_id=f.root_id
 LEFT JOIN cursor_row c ON true
 WHERE f.active=p_active AND (p_after IS NULL OR (c.id IS NOT NULL AND
       ((c.created_at IS NOT NULL AND (e.created_at IS NULL OR e.created_at<c.created_at))
        OR (e.created_at IS NOT DISTINCT FROM c.created_at AND e.id<c.id))))
 AND (nullif(btrim(p_search),'') IS NULL OR
      strpos(lower(concat_ws(' ',f.raw_input,f.type,f.amount::text,replace(f.amount::text,'.',','),f.unit,f.event_date::text,
          to_char(f.event_date,'DD/MM/YYYY'),CASE WHEN l.refund_id IS NOT NULL THEN 'rimborso' END)),lower(btrim(p_search)))>0
      OR f.project_id=ANY(p_projects) OR f.entity_id=ANY(p_entities)
      OR EXISTS(SELECT FROM jsonb_array_elements(f.pairs) x WHERE (x->>'entity_id')::uuid=ANY(p_entities)))
 ORDER BY e.created_at DESC NULLS LAST,e.id DESC LIMIT 26
), ranked AS (
 SELECT p.*,row_number() OVER (ORDER BY p.created_at DESC NULLS LAST,p.root_id DESC) AS ix FROM page p
)
SELECT jsonb_build_object('rows',coalesce(jsonb_agg(to_jsonb(r)-'ix' ORDER BY r.ix) FILTER(WHERE r.ix<=25),'[]'::jsonb),
 'more',count(*)>25,'cursor_valid',p_after IS NULL OR EXISTS(SELECT FROM cursor_row))
FROM ranked r
$function$
````

</details>

<details><summary><code>logos_m10_api.command_result</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10_api.command_result(p_kind text, p_request uuid, p_target uuid)
 RETURNS jsonb
 LANGUAGE plpgsql
 STABLE SECURITY DEFINER
 SET search_path TO ''
 SET "TimeZone" TO 'UTC'
AS $function$
DECLARE v jsonb; k text;
BEGIN
 IF p_request IS NULL OR p_target IS NULL THEN RAISE EXCEPTION 'LOGOS_M10D: missing_id'; END IF;
 CASE p_kind
 WHEN 'review' THEN v:=logos_m10.review_result(p_request); k:='event_id';
 WHEN 'revision' THEN v:=logos_m10.revision_result(p_request); k:='root_id';
 WHEN 'refund' THEN v:=logos_m10.refund_result(p_request); k:='source_id';
 ELSE RAISE EXCEPTION 'LOGOS_M10D: unknown_command';
 END CASE;
 IF v IS NOT NULL AND (v->>k)::uuid IS DISTINCT FROM p_target THEN RAISE EXCEPTION 'LOGOS_M10D: request_collision'; END IF;
 RETURN jsonb_build_object('found',v IS NOT NULL,'kind',p_kind,'target',p_target,'request_id',p_request,'receipt',v);
END
$function$
````

</details>

<details><summary><code>logos_m10_api.finish_review</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10_api.finish_review(p_request uuid, p_id uuid, p_status text, p_seen jsonb)
 RETURNS jsonb
 LANGUAGE plpgsql
 SECURITY DEFINER
 SET search_path TO ''
AS $function$
DECLARE s jsonb; aux jsonb;
BEGIN
 IF jsonb_typeof(p_seen) IS DISTINCT FROM 'object' OR p_seen ?| ARRAY['payload_text','source','payment_method','notes']
 THEN RAISE EXCEPTION 'LOGOS_M10D: invalid_snapshot'; END IF;
 s:=logos_m10.review_snapshot(p_id);
 aux:=jsonb_build_object('payload_text',s->'payload_text','source',s->'source','payment_method',s->'payment_method','notes',s->'notes');
 IF s IS NULL OR p_seen->>'aux_digest' IS DISTINCT FROM encode(sha256(convert_to((aux)::text,'UTF8')),'hex')
 THEN RAISE EXCEPTION 'LOGOS_M10D: review_changed'; END IF;
 RETURN logos_m10.review_transition(p_request,p_id,p_status,(p_seen-'aux_digest')||aux);
END
$function$
````

</details>

<details><summary><code>logos_m10_api.record_refund</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10_api.record_refund(p_request uuid, p_source uuid, p_seen jsonb, p_input jsonb)
 RETURNS jsonb
 LANGUAGE sql
 SECURITY DEFINER
 SET search_path TO ''
AS $function$
 SELECT logos_m10.record_refund(p_request,p_source,p_seen,p_input)
$function$
````

</details>

<details><summary><code>logos_m10_api.revise</code></summary>

````sql
CREATE OR REPLACE FUNCTION logos_m10_api.revise(p_request uuid, p_id uuid, p_expected integer, p_action text, p_patch jsonb, p_reason text, p_family_seen jsonb)
 RETURNS jsonb
 LANGUAGE plpgsql
 SECURITY DEFINER
 SET search_path TO ''
 SET lock_timeout TO '3s'
AS $function$
DECLARE src uuid; child uuid; v jsonb;
BEGIN
 IF current_setting('transaction_isolation')<>'read committed' OR p_id IS NULL OR p_request IS NULL
 OR jsonb_typeof(p_family_seen) IS DISTINCT FROM 'object'
 THEN RAISE EXCEPTION 'LOGOS_M10D: invalid_request' USING ERRCODE='22023'; END IF;
 IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:req:'||p_request::text,0))
 THEN RAISE EXCEPTION 'LOGOS_M10D: busy' USING ERRCODE='55P03'; END IF;
 IF logos_m10.revision_result(p_request) IS NULL THEN
  SELECT coalesce((SELECT l.source_id FROM logos_m10.refund_links l WHERE l.refund_id=p_id),p_id) INTO src;
  IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:root:'||src::text,0))
  THEN RAISE EXCEPTION 'LOGOS_M10D: busy' USING ERRCODE='55P03'; END IF;
  FOR child IN SELECT l.refund_id FROM logos_m10.refund_links l WHERE l.source_id=src ORDER BY l.refund_id LOOP
   IF NOT pg_try_advisory_xact_lock(hashtextextended('LOGOS:M10:root:'||child::text,0))
   THEN RAISE EXCEPTION 'LOGOS_M10D: busy' USING ERRCODE='55P03'; END IF;
  END LOOP;
  v:=logos_m10.refund_state(p_id);
  IF v IS NULL OR v->'seen' IS DISTINCT FROM p_family_seen THEN RAISE EXCEPTION 'LOGOS_M10D: family_changed'; END IF;
 END IF;
 RETURN logos_m10.revise(p_request,p_id,p_expected,p_action,p_patch,p_reason);
END
$function$
````

</details>

LIMITI SUPABASE ATTUALI
DB CON PROTEZIONI LIFECYCLE E ACCESSO
parsing e matching restano nel frontend
guardie lifecycle e ACL/RLS attive

VALIDAZIONE REFERENZIALE DISTINTA DALLA SEMANTICA
project_id/entity_id nullable, protetti dalle FK validate del nodo 14
la pertinenza semantica di un riferimento esistente resta responsabilità del frontend/utente
status governato dai trigger lifecycle; non si aggiunge qui un CHECK
type può mancare sul NEW. La guardia M06 controlla il passaggio a WRITTEN.

MATCH STATE NON PERSISTITO
matches non salvati
count non salvato
isAmbiguous non salvato
singleMatch non salvato
moreSpecificMatches non salvato
confirm guard gestita solo lato Retool

BOZZE NEW SENZA VERSIONAMENTO GENERALE
logos_t3.save_event aggiorna il contenuto del NEW con verifica della preimage
lo storico M10 riguarda le revisioni successive alla conferma
system_logs non utilizzata

TYPE UTILIZZATO A LIVELLO BASE
Spesa / Incasso / Tempo / Evento salvati in events.type
type ordinario deciso lato Retool. Direzione del rimborso guidato derivata lato SQL.
non sufficiente da solo per output/KPI avanzati
nessun amount firmato
nessun direction field

PAYLOAD NON UTILIZZATO
sempre {}
nessuna struttura definita

DATI STORICI NON RETRO-NORMALIZZATI
eventi precedenti possono avere qualità inferiore
nessuna bonifica automatica

PROJECT / ENTITY — LIMITI DEL PERIMETRO ATTUALE

nessun alias system
nessun fuzzy matching
nessuna deduplicazione strutturale DB
gerarchie monogenitore Project/Entity attive nel perimetro T1. Le [relazioni stabili multiple T4](#riscontri-m05t4) usano i ruoli T3 distinti dai parent. Restano fuori perimetro la genealogia avanzata e i vincoli settoriali di cardinalità in scrittura.
creazione guidata project/entity implementata lato Retool a primo livello controllato
insert_project / insert_entity disponibili come scritture controllate
nessuna creazione automatica project/entity lato DB
nessun evento creato automaticamente dopo creazione project/entity

CONCLUSIONI

Il database LOGOS:

è strutturalmente solido
è progettato per scalabilità
applica i vincoli referenziali RESTRICT del nodo 14 mantenendo associazioni nullable
applica le FK parent e le guardie di ciclo R02 alle gerarchie stabili M05/T1
applica registro, FK e guardie R03 alla correlazione degli eventi M05/T2, verificata nel perimetro UAT della Draft ibrida sul percorso PostgreSQL qualificato

Gestisce le partecipazioni esplicite T3 per Event, Operation e Project attraverso le cinque funzioni autorizzate.
Le sette funzioni di `logos_m10_api` espongono a Classic decisioni, revisioni, consultazione, rimborsi e recupero delle ricevute nel perimetro documentato.
delega interpretazione, matching e scelta semantica a Retool
applica anche protezioni lifecycle e accesso
riceve dati più coerenti dopo Normalization Layer Base

Stato attuale:

sistema funzionante
parsing controllato lato client
normalization base lato client
duration normalization base lato client
type classification base lato client
Match Engine Unification First Controlled Level lato client
matching project/entity unificato a primo livello controllato
Project / Entity Create Suggestion lato client
Command Intent — Create Project / Entity lato client
UI Readiness / Preview Analysis State / Input Analysis Result lato client
Visibility Migration Completion lato client
Linting / Retool Query Safety Pass lato client
editing eventi disponibile
edit flow allineato a match state
update flow attivo
lista aggiornata dopo save
grande capacità inutilizzata

⚠ qualità semantica e matching dipendono dal frontend; riferimenti, lifecycle e accesso sono protetti anche nel database

⚠ Le modifiche dei NEW non hanno versionamento generale. Gli intervalli delle partecipazioni Operation e Project mantengono lo storico specifico.

⚠ Supabase non esegue parsing/matching; applica anche guardie lifecycle e accesso

⚠ match state non viene persistito

⚠ output/KPI non attivi

------------------------------------------------
NOTA POST VISIBILITY MIGRATION / LINTING PASS
------------------------------------------------

I nodi:

- Input Analysis Result — Visibility Migration Completion
- Linting / Retool Query Safety Pass

non hanno modificato Supabase.

Conferme:

- schema DB invariato
- tabelle invariate
- campi invariati
- payload invariato
- RPC invariate
- nessun dato input_analysis_result persistito
- nessun dato preview_analysis_state persistito
- nessun dato ui_visibility_state persistito
- nessun dato ui_visibility_mode persistito
- nessun dato feedback_mode / feedback_summary persistito
- linting Retool azzerati lato frontend
- nessuna modifica alla logica Supabase

La fonte canonica per i dettagli Retool è LOGOS_RETOOL_RUNTIME_REAL.
La fonte canonica per lo schema DB è 05_LOGOS_Database_Schema.

## Revisione storica v8

v8 — 2026-10-28 — Consolidamento proposto della fotografia post-nodo 14: FK events/project ed events/entity validate, RESTRICT, nullable e snapshot post-T8; prove trasferite, nessuna nuova lettura live. Applicazione e pubblicazione documentali non attestate.

### Revisione precedente

v7 — 2026-10-27 — Riconciliazione documentale post-hardening 07/08: protezioni, provenienza e limiti delle prove; nessuna modifica applicativa. Lo storico precedente segue integralmente.

CHANGELOG

v1 — 2026-04-01

runtime iniziale Supabase
documentazione schema reale
DB passivo
eventi NEW

v2 — 2026-04-23

aggiornamento parsing avanzato lato Retool
introduzione update_event
introduzione editing eventi
aggiunta updated_at
allineamento con runtime reale Retool

v3 — 2026-04-30

nessuna modifica schema Supabase
integrazione Normalization Layer Base lato Retool
aggiornato comportamento amount/unit ricevuto da Retool
chiarito che Supabase non esegue normalizzazione
aggiornati esempi reali dopo fix parser
documentato amount numeric e unit text normalizzata
documentato fix update → events_new refresh lato Retool
esplicitato che dati storici non sono retro-normalizzati
esplicitati limiti: no versioning, no duration normalization, no type classification

v4 — 2026-05-02

nessuna modifica schema Supabase
integrazione Duration Normalization Base lato Retool
integrazione Type Classification Base lato Retool
integrazione Match Engine Unification First Controlled Level lato Retool
chiarito che Supabase riceve durate certe come amount minuti / unit minuti
chiarito che Supabase riceve type da select1.value
chiarito che Supabase riceve project_id/entity_id da select_project/select_entity
documentato project_state/entity_state come runtime frontend
documentato che match state non viene persistito
documentato che Supabase non decide type
documentato che Supabase non decide project/entity
documentato che Supabase non risolve ambiguità
documentato che Supabase non crea project/entity automaticamente
documentato confirm guard su ambiguità non risolta lato Retool
documentati esempi 2h30 rendering, 20 euro spesa materiale, villa 2 mario, ristrutturazione bagno
documentato edit flow aggiornato con match state live
confermata assenza versioning
confermato output/KPI non attivi

v5 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicata normalizzazione controllata Pacchetto A — Allineamento alto / Lifecycle / Supabase
- allineato il documento allo stato post Project / Entity Create Suggestion First Controlled Level
- allineato il documento allo stato post UX Mobile Coherence Pass
- allineato il documento allo stato post Command Intent — Create Project / Entity
- allineato il documento allo stato post UI Readiness / Visibility Aggregator First Controlled Level
- allineato il documento allo stato post Preview Analysis State — First Controlled Layer
- allineato il documento allo stato post Input Analysis Result / Single Interpretation Layer Base
- allineato il documento allo stato post Input Analysis Result — Controlled UI Consumption Pass
- allineato il documento allo stato post Input Analysis Result — Visibility Migration Completion
- allineato il documento allo stato post Linting / Retool Query Safety Pass
- chiarito che tutti questi nodi sono runtime Retool e non modificano Supabase
- confermato schema DB invariato
- confermate tabelle invariate
- confermati campi invariati
- confermato payload invariato
- confermate RPC invariate
- documentato che create_suggestion_state non viene persistito
- documentato che command_intent_state non viene persistito
- documentato che preview_analysis_state non viene persistito
- documentato che input_analysis_result non viene persistito
- documentato che ui_visibility_mode / ui_visibility_state non vengono persistiti
- documentato che feedback_mode / feedback_summary non vengono persistiti
- documentato che insert_project / insert_entity possono essere usati da Project / Entity Create Suggestion e Command Intent
- confermato che insert_project / insert_entity partono solo previa conferma utente
- confermato che la creazione project/entity non salva automaticamente eventi
- confermato che i comandi puri non creano record in events
- confermato che “modifica evento” da Command Intent non esegue update_event
- chiarito che input_analysis_result governa visibility/readiness UI lato Retool, non dati Supabase
- chiarito che ui_visibility_state resta residuo tecnico deprecabile / rollback lato Retool
- aggiunti richiami canonici a:
  - LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
  - 01_LOGOS_Input_System per input / command / input_analysis_result
  - 04_LOGOS_Retool_Architecture per wiring Retool
  - 06_LOGOS_View_Preview_System per preview_analysis_state / Sintesi / hint
  - 05_LOGOS_Database_Schema per schema DB
- nessuna modifica runtime LOGOS
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica schema
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica save flow
- nessuna anticipazione output / KPI / dashboard

v6 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicato Pacchetto C — Documenti tecnici canonici su LOGOS_SUPABASE_RUNTIME_REAL
- documento aggiornato da v5 a v6
- confermato LOGOS_SUPABASE_RUNTIME_REAL come fonte canonica per runtime Supabase reale as-is, comportamento storage layer passivo, tabelle presenti, vincoli presenti/assenti, RPC reali e impatto dei nodi Retool su Supabase
- aggiunta sezione RESPONSABILITÀ CANONICA DEL DOCUMENTO
- chiarito che State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo del runtime Supabase
- chiarito che il dettaglio completo del comportamento Supabase reale resta in questo documento e in 05_LOGOS_Database_Schema
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System per input flow, parser, normalization, Command Intent, create_suggestion_state e input_analysis_result
  - 02_LOGOS_Match_Engine per Match Engine project/entity
  - 03_LOGOS_Event_Lifecycle per lifecycle evento
  - 04_LOGOS_Retool_Architecture per componenti/query/Hidden/button_input_confirm/insert_event/update_event/insert_project/insert_entity/wiring Retool
  - 05_LOGOS_Database_Schema per schema DB LOGOS come modello documentale canonico
  - 06_LOGOS_View_Preview_System per Sintesi, preview, hint e warning
  - LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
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
- nessuna anticipazione output / KPI / dashboard

v9 — 2026-11-12 — N20/DOC-01, candidato PREPARE. Conservata la fotografia DB dei default, integrato uso Retool di type/status e documentate le SELECT N20 circoscritte.

v10 — 2026-11-27 — Acquisita la configurazione effettiva R02. Rettificate Projects ed Entities e registrate le prove, il cleanup e i limiti. La revisione R02 rettifica anche i raccordi interni interessati.

v11 — 2026-12-01 — Registrati migrazione R03, Verify strutturale storico, baseline dati e impedimento Data API M05/T2 con i relativi limiti.

Rettifica documentale R02 della candidata v11 — 2026-12-01 — Integrati firme, trigger e privilegi R03 e riconciliati catalogo PostgreSQL e visibilità Data API.

v12 — 2026-12-07 — Consolidamento M05/T2. Inventario R03 e ACL R01, binding Session Pooler, baseline e riscontro UAT. PASS limitato alle prove UAT acquisite. Consolidamento definitivo delle fonti T2 nella stessa versione candidata.

v13 — 2026-12-07 — Registrata la raccomandazione di sicurezza rinviata durante il blocco REST, con stato ed esposizione successivi non attestati. Allineato il riepilogo corrente agli oggetti T2 R03 installati e al perimetro UAT PostgreSQL.

v14 — 2026-12-15 — Registrati Verify T3 e amministrazione catalogo, AL-10, riscontri e fixture da escludere dalle istanze.

v15 — 2026-12-16 — Integrato lo statement di provisioning e aggiornati i percorsi effettivi di edit e salvataggio.

v16 — 2026-12-20 — Registrati i riscontri M05/T4, il limite della simulazione e le fixture da escludere dalle derivazioni.

v17 — 2026-12-21 — Registrata la prova integrativa D-M05-05 con identificativi, riscontri indipendenti trasferiti, impronte, conteggi e limiti.

v18 — 2026-12-26 — Registrati migrazione R05, rollback, fixture terminale R07 e aggregazioni sintetiche.

v19 — 2026-12-29 — Acquisiti i quattro lotti M10, il catalogo R04-D, le fixture R06 e la riconciliazione fino a R10.

v20 — 2026-12-29 — Integrati schemi, controllo dei rimborsi e definizioni del catalogo nelle sezioni su database, RPC e funzioni.

v21 — 2027-01-01 — Aggiunti registro, tre funzioni T2, permessi, prove di persistenza e contesa circoscritta.

v22 — 2027-01-01 — Corretti i percorsi PostgreSQL per creazione, edit, decisione ed esito. Distinte le scritture anagrafiche.