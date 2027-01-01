# LOGOS_RETOOL_RUNTIME_REAL
Versione: v40

DATA: 2027-01-01

## Draft M10

### T2 · salvataggio e recupero

La Draft di Logos Classic, page1, usa [due coordinatori e quattro query T2](#sorgenti-t2). La risorsa è `supabase_pg_t2`. R07-B e C hanno verificato prima il trasporto in lettura e poi il riferimento locale dopo ricaricamento. R08 ha integrato i due coordinatori. In Chrome i quattro comandi di recupero osservati misuravano 311 × 46 px. Senza pendenze il pulsante di verifica scompare.

| Passaggio | Verifica e limite |
| --- | --- |
| T2 R09 | Codice copiato e recuperato tramite Archivio in Chrome con memoria locale vuota. Nessun reinvio sul dispositivo di destinazione. La query di prova con rollback è stata sostituita dal testo SQL originale. |
| T2 R10 | Il 1° gennaio 2027 un clic in Preview ha salvato la bozza informativa R10, riletta nei NEW e su Supabase. |
| T2 R11 | Rilettura integrale di `m10_flow` dopo salvataggio e ricaricamento. Ultimo riscontro del connettore il 1° gennaio alle 10:04:14.096 UTC. Cinque prove locali con dipendenze simulate. Il controllo dello stato successivo interviene soltanto durante il recupero. |
| T2 R12 | Maurizio riferisce PASS su PC per il doppio clic finale di approvazione e PASS su iPhone Safari per Cerca con il riferimento predisposto della stessa bozza. [Riscontro SQL](LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10) su evento e ricevute. Nessun Publish e nessuna sincronizzazione automatica presunta. |

### T1 · fotografia precedente

**Logos Classic · page1 · Latest · production** · app `18ea4684-29de-11f1-b868-0b05f2d402b2`. Fotografia documentale della Draft basata sulle ricevute del 28–29 dicembre 2026. L’ambiente della risorsa non attesta un Publish. Nessuna pubblicazione Retool per T1. Il contenuto di un’eventuale versione pubblicata non è verificato da queste prove.

[Storico T1, query e sette condizioni R10](#postimage-r10) · [Click e query di trasporto R05](#collegamenti-introdotti-in-r05)

| Passaggio | Riscontro acquisito | Confine |
| --- | --- | --- |
| R05 · 28 dicembre 19:22:36.656 UTC | Riletti i Click di Approva e Scarta, le sette query manuali su `supabase_pg_t2`, la GET ERROR separata e il flusso iniziale. La ricerca non trova più chiamate a `update_written.trigger` o `update_error.trigger`. | Le query storiche e la RPC restano. Nel percorso senza invio, 17 registrati, nessun annullato e 25 poi 45 scartati. Anteprima Tempo 50 → 51 senza conferma. |
| R06 e R06.1 · 28 dicembre 20:37:30.555 UTC | Rettifica e rimborso positivi prima della correzione. Con nota cambiata, il rifiuto lasciava bloccata la UI. Dopo riscontro sul DB e riconciliazione mirata, R06.1 intercetta i callback. Nuovo conflitto respinto con proposta leggibile e chiudibile, poi scarto da una nuova scheda di revisione. | 12/12 risposte simulate sulle tre famiglie. [Effetti persistenti](LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10). |
| R07 e R08 · 29 dicembre | Chrome 390 × 844 e 844 × 390, ritorno ai risultati e storico. In orizzontale una colonna a sinistra, posizione di scorrimento incerta. Safari iPhone 2/2 riferito da Maurizio, storico del rimborso e confronto incasso con rotazione e chiusura. | Consultazioni guidate prima di R10. [Tre osservazioni UX](../00_FONDAMENTA_PROGETTO/00_PROJECT_Gap_Register.md#ux-eventi-r08). |
| R09 | Chiave unica R06.1, nessun recupero completo in 27 scenari concorrenti simulati. Controllare soltanto l’UUID prima della pulizia risolve verifiche tardive e sovrapposte, ma fallisce nei 9 casi di doppio invio. | Il server restituiva 9/9 ricevute note. La perdita del riferimento locale non prova una perdita di dati o una doppia contabilizzazione. |
| R10 · 29 dicembre 12:50:30.694 UTC | Una chiave per UUID, lettura v1 e pulizia mirata. Invariati il Click di `m10_recover` con azione `check` e le query di persistenza. Dopo il timeout del controllo sul pulsante Run, nessun secondo salvataggio. Riletti query e 7/7 condizioni identiche al preparato. Query ancora identica al riavvio finale. | Conferma sul recupero in Chrome. Nessun nuovo Safari, nessun export completo successivo attestato. |

### Recupero R10

- **Simulazioni locali.** 27/27 combinazioni concorrenti, 3/3 compatibilità mista, 9/9 per ciascuno dei casi di blocco del terzo comando, sequenza ordinata ed errore parziale. Inoltre 18/18 a finestra singola e 12/12 su risposte ed errori. Le 504 valutazioni booleane riguardano sette condizioni, sei stati di memoria, sei del pannello e due di esecuzione.
- **Chrome sulla Draft.** Predisposti riferimenti locali alle operazioni R06. Una verifica ha riconciliato ERROR v1, CORRECT e REFUND v2. Nella prova a due schede la vista meno recente vedeva solo A. Dopo la sua verifica e la riapertura, B restava disponibile e bloccava le azioni. Verificata B, Archivio disponibile, Approva e Scarta attivi senza pendenze visibili. Nessun reinvio economico. Script temporanei annullati.
- **Limiti.** Ricaricare le schede precedenti. Nessuna sincronizzazione istantanea garantita, esclusione reciproca tra finestre o prova di due operatori scriventi. Nessuna interruzione deliberata della rete dopo commit. L’azzeramento a null può lasciare chiavi vuote. Accumulo non misurato.

<a id="proprieta-m06"></a>

## Proprietà M06

**Draft Classic Logos** `18ea4684-29de-11f1-b868-0b05f2d402b2`, page1, 26 dicembre 2026. Le proprietà sotto provengono dalle riletture riportate per R02–R08. Gli export 64 e 65 precedono le modifiche. I 278 plugin confrontati erano identici. Nessun export integrale successivo attestato, nessun Publish. I registri T3, T2, Q2 e N21 conservano le configurazioni delle rispettive date. Per le decisioni NEW prevale la [Draft M10](#draft-m10). I sorgenti M06 seguenti descrivono il 26 dicembre.

| Funzione | Proprietà e configurazione |
| --- | --- |
| Analisi | Parser R08 rettificato, risolutore incorporato in preview_analysis_state, proiezione input_analysis_result e scelta select1. Nessuna dipendenza esterna da resolve.js. |
| Bozze | events_new legge anche l’importo testuale. confirm_event usa le GET manuali senza cache verify_projects_m06 e verify_entities_m06 tramite supabase_api_secure_test. |
| Presentazione | sintesi.value R06 mostra il testo completo e gli avvisi del risultato corrente. |
| Approvazione storica M06 | Stato temporaneo di pagina m06_review iniziale null. btn_written usa text, ariaLabel, disabled e click R05. Successo automatico di update_written disattivato. Body RPC e GET di riscontro conservati. |

Per il salvataggio attuale vedere i [sorgenti M10/T2](#sorgenti-t2). La copia di `confirm_event.query` in questa sezione documenta la revisione M06.

**Prove trasferite.** R02 ha mostrato 12,34565 → 12,3457 e una modifica Tempo 150 → 90 con ruolo e data NULL. R04 ha isolato le GET dopo la perdita di selezione. Nei cambi distinti di progetto ed entità sono rimasti 7,1234 e il 04/04/2025 nel 2026. Nel conflitto su 7,9876 sono rimasti contenuto esterno e timestamp. Notifica non acquisita. R05 ha preservato la bozza negativa. In Chrome R07 una nuova riga Incasso è passata a WRITTEN con feedback e storico verificati.

**Limiti R08.** Il primo confronto locale è passato da 12/25 a 25/25, quello rettificato ha dato 28/28. Non sommare insiemi sovrapposti. Il confronto selettivo della misura mista, i NULL e il cambio 2026 → 2027 sono simulati. Sei anteprime prima e tre dopo la rettifica distinguono durate e conteggi. Nessuna nuova registrazione R08 o prova Safari M06.

Indice dei sorgenti riletti. Le impronte si riferiscono ai byte UTF-8/LF, prendendo esattamente la lunghezza indicata dall’inizio del blocco.

[btn_written.ariaLabel](#m06-1) · [btn_written.click.js](#m06-2) · [btn_written.disabled](#m06-3) · [btn_written.text](#m06-4) · [confirm_event.query · storico M06](#m06-5) · [events_new.query](#m06-6) · [input_analysis_result.funcBody](#m06-7) · [parse_input_controlled.query](#m06-8) · [preview_analysis_state.funcBody](#m06-9) · [select1.value](#m06-10) · [sintesi.value](#m06-11) · [update_written.body](#m06-12) · [update_written.query](#m06-13) · [verify_entities_m06.query](#m06-14) · [verify_projects_m06.query](#m06-15)

<a id="m06-1"></a>

### `btn_written.ariaLabel`

318 byte · SHA-256 `3aa307707988d45bfffdc7716f52e332b44cbb3797f989c08136701897491f86`

````javascript
{{ m06_review.value?.id === item.id && m06_review.value.until > Date.now() && m06_review.value.key === JSON.stringify([item.id,item.raw_input,item.type,item.t3_amount_exact,item.unit,item.event_date,item.project_id,item.entity_id,item.reference_id,item.updated_at]) ? "Confermo. "+m06_review.value.note : "Conferma" }}
````

<a id="m06-2"></a>

### `btn_written.click.js`

4341 byte · SHA-256 `721380fb6b9947451ee570f2bcf2aed864bb38080e1fb2b8cc7529b7403ebf3f`

````javascript
const unresolved = window.__logosT3EventPending?.["event:" + item.id];
if (unresolved && unresolved.verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"Verifica il salvataggio prima di chiudere questo evento.",notificationType:"warning"});
  return;
}
const id=item.id, clickedAt=Date.now(), prior=m06_review.value;
const notify=(title,description,notificationType="warning")=>utils.showNotification({title,description,notificationType,duration:title==="Verifica prima di approvare"?30:7});
const fields=["id","raw_input","type","t3_amount_exact","unit","event_date","project_id","entity_id","reference_id","updated_at"];
const key=r=>JSON.stringify(fields.map(k=>r[k]));
const read=async()=>{
 const data=await t3_read_event_exact.trigger({additionalScope:{t2_event_id:id}});
 const rows=Array.isArray(data)?data:data?.data;
 if(!Array.isArray(rows)||rows.length!==1||rows[0]?.id!==id||fields.some(k=>rows[0][k]===undefined))throw Error("Rilettura incompleta");
 return rows[0];
};
const busy=window.__logosM06Busy??=new Set();
const uncertain=window.__logosM06Uncertain??=new Set();
if(busy.has(id))return;
busy.add(id);
let sent=false;
try{
 const row=await read();
 if(uncertain.has(id)){
  if(["ERROR","WRITTEN"].includes(row.status))uncertain.delete(id);
  notify("Verifica esito","Stato rilevato: "+row.status+". Nessun nuovo invio. Se resta NEW, verifica il registro prima di riaprire la pagina.");
  await events_new.trigger();return;
 }
 if(row.status!=="NEW"||item.status!=="NEW"||key(row)!==key(item)){
  await m06_review.setValue(null);
  notify("Evento cambiato","Rivedi la scheda aggiornata prima di approvare.");
  await events_new.trigger();return;
 }
 const informational=row.type==="Evento",undated=row.event_date===null;
 if(!row.type||!row.raw_input?.trim()||((!informational||row.unit!==null||row.t3_amount_exact!==null)&&(!row.unit||row.t3_amount_exact===null))){
  await m06_review.setValue(null);
  notify("Completa la bozza","Usa Modifica per controllare testo, tipo, valore e unità.");return;
 }

 if((informational||undated)&&!(prior?.id===id&&prior.key===key(row)&&prior.issuedAt+700<=clickedAt&&prior.until>Date.now()&&m06_review.value?.issuedAt===prior.issuedAt)){
  const note=[informational?"Solo informativo, escluso da incassi, spese e tempo svolto.":"",undated?"Senza data, escluso dai riepiloghi per periodo.":""].filter(Boolean).join(" ");
  const issuedAt=Date.now();
  await m06_review.setValue({id,key:key(row),issuedAt,until:issuedAt+30000,note});
  const token=String(id)+":"+issuedAt;
  window.__logosM06ReviewToken=token;
  setTimeout(()=>{if(window.__logosM06ReviewToken===token)m06_review.setValue(null)},30000);
  notify("Verifica prima di approvare",note+" Premi Confermo entro 30 secondi per procedere.");return;
 }
 await m06_review.setValue(null);
 const pending=window.__logosT3EventPending?.["event:"+id];
 if(pending&&pending.verified!==true){notify("Verifica le partecipazioni","Nessun invio.");return}
 sent=true;
 uncertain.add(id);
 let failure="";
 try{await new Promise((ok,fail)=>Promise.resolve(update_written.trigger({additionalScope:{id},onSuccess:ok,onFailure:fail})).catch(fail))}
 catch(e){failure=JSON.stringify(e)+" "+String(e)}
 const after=await read();
 if(after.status==="WRITTEN"){
  uncertain.delete(id);
  const same=fields.filter(k=>k!=="updated_at").every(k=>row[k]===after[k]);
  if(same)notify("Evento approvato","Stato verificato.","success");
  else notify("Evento approvato con dati diversi","Verifica il contenuto registrato.");
 }else if(after.status==="NEW"&&failure.includes("LOGOS_M06:")){
  uncertain.delete(id);
  const code=failure.match(/LOGOS_M06:\s*([a-z_]+)/)?.[1];
  notify("Bozza conservata",({futuro:"Verifica la data futura.",data:"Correggi la data.",valore:"Indica un valore positivo.",tipo:"Scegli il tipo di evento.",testo:"Completa il testo."})[code]||"Verifica tipo, unità, euro fino a quattro decimali o minuti interi.");
 }else notify("Esito da verificare","Stato rilevato: "+after.status+". Non ripetere l’invio.");
 await events_new.trigger().catch(()=>notify("Elenco non aggiornato","Ricarica gli eventi."));
}catch(e){notify(sent?"Esito da verificare":"Verifica non riuscita",sent?"Controlla lo stato prima di procedere.":"Nessun invio. Riapri la scheda.")}
finally{busy.delete(id)}
````

<a id="m06-3"></a>

### `btn_written.disabled`

65 byte · SHA-256 `6cffc301e2c10314787a5ef22507e69fce2036072fb21df44e1841d124424de4`

````javascript
{{ update_written.isFetching || t3_read_event_exact.isFetching }}
````

<a id="m06-4"></a>

### `btn_written.text`

293 byte · SHA-256 `939cbf9901d9060689a7ab5b3b298e17a791cde103ab209da89a8ee8aa39271e`

````javascript
{{ m06_review.value?.id === item.id && m06_review.value.until > Date.now() && m06_review.value.key === JSON.stringify([item.id,item.raw_input,item.type,item.t3_amount_exact,item.unit,item.event_date,item.project_id,item.entity_id,item.reference_id,item.updated_at]) ? "Confermo" : "Approva" }}
````

<a id="m06-5"></a>

### `confirm_event.query` · storico M06

41497 byte · SHA-256 `2bb8dcaed514abb1875a62ba10bc5173b7a7a6a826a9790cb090d1d809f5aad7`

````javascript
// Q2 inline coordinator: only the normal final confirmation may begin saving.
const action = typeof confirmation_action === "undefined" ? "begin" : confirmation_action;
if (action === "cancel") {
  window.__logosConsentEpoch = (window.__logosConsentEpoch || 0)+1;
  window.__logosPendingConsent = null;
  await event_confirmation.setValue(null);
  return;
}
if (action !== "begin") {
  utils.showNotification({title:"Conferma non disponibile",description:"Usa il pulsante Conferma evento sotto la Sintesi.",notificationType:"warning"});
  return;
}
if (window.__logosEventConfirmPending || window.__logosT3PanelWrite) return;
window.__logosEventConfirmPending = true;
try {
const t3Uuid = value => typeof value === "string" && /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);
const t3RoleCode = value => typeof value === "string" && /^[a-z][a-z0-9_]*$/.test(value);
const t3PairKey = pair => `${pair.entity_id}|${pair.role_code}`;

const t3Rows = (result, columns) => {
  const data = result && Object.keys(result).length === 1 && Object.hasOwn(result, "data") ? result.data : result;
  if (Array.isArray(data) && data.every(row => row && columns.every(key => Object.hasOwn(row, key)))) return data;
  if (data && typeof data === "object" && !Array.isArray(data) &&
      columns.every(key => Array.isArray(data[key]) && data[key].length === data[columns[0]].length)) {
    return data[columns[0]].map((_, index) => Object.fromEntries(columns.map(key => [key, data[key][index]])));
  }
  throw new Error("Risposta partecipazioni non valida");
};

const t3ExactlyOne = (result, columns) => {
  const rows = t3Rows(result, columns);
  if (rows.length !== 1) throw new Error("Attesa una sola riga");
  return rows[0];
};

const t3Pairs = value => {
  const input = typeof value === "string" ? JSON.parse(value) : value;
  if (!Array.isArray(input)) throw new Error("Elenco partecipazioni non valido");
  const pairs = input.map(row => {
    if (!t3Uuid(row?.entity_id) || !t3RoleCode(row?.role_code)) throw new Error("Coppia entità/ruolo non valida");
    return {entity_id:row.entity_id.toLowerCase(), role_code:row.role_code};
  });
  const keys = pairs.map(t3PairKey);
  if (new Set(keys).size !== keys.length) throw new Error("Partecipazione duplicata");
  return pairs;
};

const t3PairsKey = value => JSON.stringify(t3Pairs(value).map(t3PairKey).sort());

const t3RoleRows = result => {
  const rows = t3Rows(result, ["entity_id","role_code","role_label","enabled","valid_from","valid_to"]);
  const dateOK = value => value === null || (typeof value === "string" && Number.isFinite(Date.parse(value)));
  if (rows.some(row => !t3Uuid(row.entity_id) || !t3RoleCode(row.role_code) ||
      typeof row.role_label !== "string" || typeof row.enabled !== "boolean" ||
      !dateOK(row.valid_from) || !dateOK(row.valid_to) ||
      (row.valid_to !== null && (row.valid_from === null || Date.parse(row.valid_to) < Date.parse(row.valid_from))))) {
    throw new Error("Storico partecipazioni non valido");
  }
  t3Pairs(rows.filter(row => row.valid_to === null));
  return rows;
};

const t3Call = (query, additionalScope) => new Promise((resolve, reject) => {
  Promise.resolve(query.trigger({additionalScope,onSuccess:resolve,onFailure:reject})).catch(reject);
});

const t3Rejection = (error, depth = 0) => {
  if (depth > 4 || error == null) return false;
  const states = ["22023","23503","23505","23514","42501","55P03","P0001"];
  const messages = ["operation participations require opening","event missing or no longer NEW","event snapshot changed",
    "parent not found","participation snapshot changed","role does not exist in scope","role disabled for new assignments",
    "participations busy","duplicate participation pair","invalid participation pair"];
  if (typeof error === "string") {
    if (messages.includes(error.trim())) return true;
    try { return t3Rejection(JSON.parse(error),depth+1); } catch { return false; }
  }
  if (typeof error !== "object") return false;
  return [error.code,error.sqlstate,error.sqlState].some(code => states.includes(code)) ||
    [error.message,error.error,error.data,error.response,error.cause].some(value => t3Rejection(value,depth+1));
};

const t3LoadRoles = async (scope, id) => {
  if (!["event","operation","project"].includes(scope) || !t3Uuid(id)) throw new Error("Contesto partecipazioni non valido");
  return t3RoleRows(await t3Call(t3_read_roles,{t3_scope:scope,t3_parent_id:id}));
};

const t3CurrentPairs = rows => t3Pairs(rows.filter(row => row.valid_to === null));
const t3ComposerKey = () => edit_mode.data === true ? editing_event.data?.id : "new";
const t3Opening = () => window.__logosT2Draft?.key === t3ComposerKey() && window.__logosT2Draft?.mode === "new";
const t3ExistingOperation = () => {
  const draft = window.__logosT2Draft?.key === t3ComposerKey() ? window.__logosT2Draft : null;
  return draft?.mode === "existing" ? (draft.loading ? null : draft.selectedId) :
    !draft || draft.mode === "keep" ? (edit_mode.data === true ? editing_event.data?.reference_id : null) : null;
};

const jsonNumber = /^(-?)(0|[1-9]\d*)(?:\.(\d+))?(?:[eE]([+-]?\d+))?$/;

function exactAmountLiteral(amount) {
  if (amount === null) return "null";
  if (typeof amount === "number" && !Number.isFinite(amount)) throw new TypeError("Importo non finito");
  if (typeof amount !== "number" && typeof amount !== "string") throw new TypeError("Tipo importo non valido");
  const literal = String(amount);
  if (!jsonNumber.test(literal)) throw new TypeError("Importo PostgreSQL non valido");
  return literal;
}

function canonicalAmount(amount) {
  if (amount === null) return null;
  const [, sign, integer, fraction = "", exponent = "0"] = exactAmountLiteral(amount).match(jsonNumber);
  const nonZero = (integer + fraction).replace(/^0+/, "");
  if (!nonZero) return "0";
  const digits = nonZero.replace(/0+$/, "");
  const power = BigInt(exponent) - BigInt(fraction.length) + BigInt(nonZero.length - digits.length);
  return `${sign}${digits}e${power}`;
}

function encodeEventForPostgres(event) {
  const {raw_input, type, amount, unit, event_date, project_id, entity_id, reference_id} = event;
  const otherFields = {raw_input, type, unit, event_date, project_id, entity_id, reference_id};
  if (Object.values(otherFields).some(value => value !== null && typeof value !== "string")) {
    throw new TypeError("Snapshot evento incompleto");
  }
  // The text projection of a persisted numeric stays a JSON number on the wire.
  return JSON.stringify(otherFields).slice(0, -1) + ',"amount":' + exactAmountLiteral(amount) + '}';
}

const t3EventKeys = ["raw_input","type","amount","unit","event_date","project_id","entity_id","reference_id"];
const t3RestEventKeys = ["id","status","updated_at","t3_amount_exact",...t3EventKeys];

const t3EventFields = (source, amount) => {
  if (!source || t3EventKeys.some(key => !Object.hasOwn(source, key))) throw new Error("Snapshot evento incompleto");
  const fields = Object.fromEntries(t3EventKeys.map(key => [key, source[key]]));
  fields.amount = amount;
  exactAmountLiteral(fields.amount);
  for (const key of ["project_id","entity_id","reference_id"]) {
    if (fields[key] !== null && !t3Uuid(fields[key])) throw new Error("Identità evento non valida");
    if (fields[key] !== null) fields[key] = fields[key].toLowerCase();
  }
  for (const key of ["raw_input","type","unit","event_date"]) {
    if (fields[key] !== null && typeof fields[key] !== "string") throw new Error("Tipo campo evento non valido");
  }
  if (fields.event_date !== null && !/^\d{4}-\d{2}-\d{2}$/.test(fields.event_date)) throw new Error("Data evento non valida");
  return fields;
};

const t3PersistedEvent = row => {
  if (!row || !Object.hasOwn(row, "t3_amount_exact") ||
      (row.t3_amount_exact !== null && typeof row.t3_amount_exact !== "string") ||
      (row.amount === null) !== (row.t3_amount_exact === null)) throw new Error("Importo esatto non disponibile");
  return t3EventFields(row, row.t3_amount_exact);
};

const t3EventKey = fields => JSON.stringify(t3EventKeys.map(key => key === "amount" ? canonicalAmount(fields.amount) : fields[key]));

const t3ReconcileOpeningSnapshot = (original, fresh) => {
  if (!Object.hasOwn(original,"updated_at") || fresh.updated_at !== original.updated_at || fresh.status !== "NEW") {
    throw new Error("Lo snapshot dell’evento è cambiato");
  }
  const exact = t3PersistedEvent(fresh);
  if (t3EventKey(t3PersistedEvent(original)) !== t3EventKey(exact)) throw new Error("I campi dell’evento sono cambiati");

  return exact;
};

const t3ReadEvent = async id => {
  if (!t3Uuid(id)) throw new Error("ID evento non disponibile");
  const row = t3ExactlyOne(await t3Call(t3_read_event_exact,{t2_event_id:id}), t3RestEventKeys);
  if (row.id !== id || !["NEW","WRITTEN","ERROR"].includes(row.status)) throw new Error("Identità evento cambiata");
  return row;
};

const t3VerifySavedEvent = async record => {
  if (!t3Uuid(record.id)) throw new Error("ID evento da riconciliare separatamente");
  const [event, roles] = await Promise.all([t3ReadEvent(record.id),t3LoadRoles("event",record.id)]);
  const reference = record.open ? (record.operationId || event.reference_id) : record.fields.reference_id;
  if (record.open && (!t3Uuid(reference) || reference === record.beforeReference || reference === event.id)) {
    throw new Error("Riferimento Operation non riconciliato");
  }
  if (event.status !== "NEW" || t3EventKey(t3PersistedEvent(event)) !== t3EventKey({...record.fields,reference_id:reference}) ||
      t3PairsKey(t3CurrentPairs(roles)) !== t3PairsKey(record.desired)) throw new Error("Evento o ruoli non riconciliati");
  if (record.open) {
    const operation = t3ExactlyOne(await t3Call(t2_read_operation,{t2_operation_id:reference}),["id"]);
    if (operation.id !== reference || operation.id === event.id) throw new Error("Operazione non riconciliata");
    if (record.openPairs !== null && t3PairsKey(t3CurrentPairs(await t3LoadRoles("operation",reference))) !== t3PairsKey(record.openPairs)) {
      throw new Error("Ruoli Operation non riconciliati");
    }
  }
  return event;
};

const t3SaveKey = key => key === "new" ? "new" : `event:${key}`;

const warnFresh = () => utils.showNotification({title:"Analisi da aggiornare",description:"Modifica il testo o riapri Home per aggiornare l’analisi, poi premi Conferma.",notificationType:"warning"});
const t2Uuid = value => typeof value === "string" &&
  /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);
const t2HasReference = row => Boolean(row && Object.prototype.hasOwnProperty.call(row, "reference_id") &&
  (row.reference_id === null || t2Uuid(row.reference_id)));
const t2Key = () => edit_mode.data === true ? editing_event.data?.id : "new";
const t2Draft = () => {
  const draft = window.__logosT2Draft;
  return draft && draft.key === t2Key() ? draft : null;
};
const clearT2 = async () => {
  if (!window.__logosT2Draft) return;
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
};
const snapshot = ui_state.value?.analysis;
const analysis = input_analysis_result.value;
const liveSnapshotValid = () => Boolean(snapshot && snapshot.status === "complete" &&
  snapshot.id === ui_state.value?.analysis?.id && snapshot.id === window.__logosAnalysisCurrentRequest &&
  snapshot.revision === String(window.__logosAnalysisEpoch || 0) && snapshot.revision === analysis_revision.value &&
  snapshot.raw === input_home.value && snapshot.raw === input_raw.value && snapshot.raw.trim() &&
  snapshot.context === JSON.stringify([String(ui_state.value?.view || "home"),edit_mode.data === true,
    edit_mode.data === true ? editing_event.data || null : null]) &&
  snapshot.catalogue === JSON.stringify([projects_list.data || [],entities_list.data || []]));
const fingerprint = () => JSON.stringify([input_analysis_result.value?.m06,
  String(window.__logosAnalysisEpoch || 0),String(window.__logosConsentEpoch || 0),
  input_home.value,input_raw.value,ui_state.value?.view,
  edit_mode.data === true,edit_mode.data === true ? editing_event.data : null,
  select_project.value || null,select_entity.value || null,select1.value ?? null,
  select_inline_inactive_project.value || null,select_inline_inactive_entity.value || null,
  t2Draft()?.mode || "keep",t2Draft()?.selectedId || null,t2Draft()?.loading === true,
  window.__logosT3Compose?.key === t3ComposerKey() ? window.__logosT3Compose : null
]);
if (!liveSnapshotValid() ||
    snapshot.id !== window.__logosAnalysisCurrentRequest ||
    analysis?.analysis?.id !== snapshot.id || !analysis?.readiness?.canConfirm ||
    analysis.associationContext !== JSON.stringify([snapshot.id,select_project.value || null,select_entity.value || null,
      select1.value ?? null,edit_mode.data === true,edit_mode.data === true ? editing_event.data : null])) {
  warnFresh();return;
}
const initialFingerprint = fingerprint();
const association = analysis.association;
let consent = null;
const consentIsCurrent = () => Boolean(consent &&
  window.__logosPendingConsent?.id === consent.id && event_confirmation.value?.id === consent.id &&
  consent.snapshotId === snapshot.id && consent.revision === snapshot.revision &&
  consent.context === snapshot.context && consent.fingerprint === fingerprint() &&
  input_analysis_result.value?.readiness?.canConfirm === true &&
  input_analysis_result.value?.associationContext === analysis.associationContext &&
  JSON.stringify(input_analysis_result.value?.association) === JSON.stringify(consent.association) &&
  !window.__logosConsumedConsent?.has(consent.id));
if (Object.values(association).some(x => x.requiresDecision)) {
  const choices = {};
  for (const [layer,control] of [["project",select_inline_inactive_project],["entity",select_inline_inactive_entity]]) {
    const entry = association[layer];
    if (!entry.requiresDecision) continue;
    const value = control.value;
    choices[layer] = typeof value === "string" && value && value === entry.choiceValues?.link ? "link"
      : typeof value === "string" && value && value === entry.choiceValues?.skip ? "skip" : null;
    if (!choices[layer]) {
      utils.showNotification({title:"Scegli come proseguire",description:"Per ogni voce inattiva scegli Collega oppure Non collegare. Se i dati sono cambiati, ripeti la scelta.",notificationType:"warning"});
      return;
    }
  }
  const id = snapshot.id+":"+String((window.__logosConsentSerial || 0)+1);
  window.__logosConsentSerial = (window.__logosConsentSerial || 0)+1;
  consent = {id,snapshotId:snapshot.id,revision:snapshot.revision,context:snapshot.context,
    fingerprint:initialFingerprint,association:JSON.parse(JSON.stringify(association)),
    projectChoice:choices.project || null,entityChoice:choices.entity || null};
  window.__logosPendingConsent = consent;
  await event_confirmation.setValue(consent);
  if (fingerprint() !== initialFingerprint || !liveSnapshotValid() || !consentIsCurrent()) {warnFresh();return;}
}
const finalAssociationId = layer => association[layer].requiresDecision
  ? consent?.[layer+"Choice"] === "link" ? association[layer].candidateId : null
  : association[layer].selectedId;
const verifiesInactiveCandidate = layer => Boolean(consent && association[layer].requiresDecision);
const consumeConsent = async () => {
  if (!consent) return true;
  window.__logosConsumedConsent = window.__logosConsumedConsent || new Set();
  if (!consentIsCurrent()) return false;
  window.__logosConsumedConsent.add(consent.id);
  window.__logosPendingConsent = null;
  await event_confirmation.setValue(null);
  return true;
};

// --- INSERT / UPDATE SWITCH ---
const m06 = analysis.m06;
if (!m06 || m06.selectedType !== (select1.value ?? null) || m06.snapshotId !== snapshot.id || m06.revision !== snapshot.revision ||
    m06.raw_input !== snapshot.raw || !["type","amount","unit","event_date"].every(key =>
      Object.hasOwn(m06,key) && (m06[key] === null || typeof m06[key] === "string")) ||
    (m06.amount !== null && !/^-?(?:0|[1-9]\d*)(?:\.\d+)?$/.test(m06.amount))) {
  warnFresh();return;
}
if (m06.ready !== true) {
  utils.showNotification({title:"Controlla la sintesi",description:m06.reason || "Completa le scelte indicate.",notificationType:"warning"});
  return;
}
const payload = {
  raw_input:m06.raw_input, type:m06.type, amount:m06.amount, unit:m06.unit,
  event_date:m06.event_date, project_id:finalAssociationId("project"), entity_id:finalAssociationId("entity")
};

// --- NO-OP EDIT GUARD ---
// Se siamo in edit mode ma il payload non cambia nulla,
// non eseguiamo update_event e non aggiorniamo updated_at.

const originalEvent = editing_event.data;
const wasEditMode = edit_mode.data;
if (wasEditMode && (!t2Uuid(originalEvent?.id) || originalEvent.status !== "NEW" ||
    !t2HasReference(originalEvent))) {
  utils.showNotification({title:"Evento non verificabile",description:"Ricarica la lista e riapri il NEW.",notificationType:"warning"});
  return;
}
const expectedReference = wasEditMode ? originalEvent.reference_id : null;
const draft = t2Draft();
const correlationMode = draft?.mode || "keep";
const selectedOperation = draft?.options?.find(option => option.id === draft.selectedId);
if (!["keep","new","existing","remove"].includes(correlationMode) ||
    (correlationMode === "existing" && (!selectedOperation || draft.loading || !t2Uuid(selectedOperation.id))) ||
    (correlationMode === "remove" && (!wasEditMode || expectedReference === null))) {
  utils.showNotification({title:"Scelta correlazione incompleta",description:"Seleziona un’operazione o mantieni il collegamento attuale.",notificationType:"warning"});
  return;
}
const nextReference = correlationMode === "existing" ? selectedOperation.id :
  correlationMode === "remove" ? null : expectedReference;
const correlationChanged = correlationMode === "new" || nextReference !== expectedReference;

// --- EDIT MODE COMMAND GUARD ---
// In edit mode un command riconosciuto non deve diventare update_event.
// Esempi:
// - modifica
// - correggi
// - cambia
// - crea progetto test
// - crea entità test
//
// Non salva.
// Non crea project/entity.
// Non chiude edit mode.
// L’utente può correggere l’input oppure premere Annulla modifica.

const normalizeCommandText = (value) => {
  return String(value || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/\s+/g, " ")
    .trim();
};

const currentInputForCommandGuard = normalizeCommandText(input_raw.value);
const commandRawForGuard = normalizeCommandText(snapshot.command?.rawInput);

const isFreshCommandInEditMode =
  wasEditMode === true &&
  snapshot.command?.isCommand === true &&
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

let originalFields = null;
try {
  if (wasEditMode) originalFields = t3PersistedEvent(originalEvent);
  t3EventFields({...payload,reference_id:nextReference},payload.amount);
} catch {
  utils.showNotification({title:"Evento non verificabile",description:"Ricarica la lista e riapri la bozza.",notificationType:"warning"});
  return;
}
const sameProject = payload.project_id === originalFields?.project_id;
const sameEntity = payload.entity_id === originalFields?.entity_id;
const sameOrdinaryContent = wasEditMode &&
  t3EventKey({...payload,reference_id:expectedReference}) === t3EventKey(originalFields);

const t3Key = t3ComposerKey();
const t3Draft = window.__logosT3Compose?.key === t3Key ? window.__logosT3Compose : null;
const t3EventLane = t3Draft?.event?.ready ? t3Draft.event : null;
const t3OpeningLane = correlationMode === "new" && t3Draft?.opening?.ready ? t3Draft.opening : null;
const t3EventChanged = Boolean(t3EventLane && t3PairsKey(t3EventLane.expected) !== t3PairsKey(t3EventLane.desired));
const t3OpenPairs = t3OpeningLane?.desired.length ? t3Pairs(t3OpeningLane.desired) : null;
// M06. Compare edits atomically with the exact eight fields and roles.
const restAmount = payload.amount === null ? null : Number(payload.amount);
const needExactInsert = !wasEditMode && correlationMode !== "new" && restAmount !== null &&
  (!Number.isFinite(restAmount) || canonicalAmount(restAmount) !== canonicalAmount(payload.amount));
const t3Requested = t3EventChanged || t3OpenPairs !== null || needExactInsert ||
  (wasEditMode && (!sameOrdinaryContent || correlationMode === "new"));
const t3PendingKey = t3SaveKey(t3Key);
if (window.__logosT3EventPending?.[t3PendingKey]) {
  utils.showNotification({title:"Esito evento da verificare",description:"Usa Verifica esito partecipazioni oppure riapri l’evento dopo il riscontro.",notificationType:"warning"});
  return;
}

const isSamePayload = sameOrdinaryContent && !correlationChanged && !t3Requested;

if (isSamePayload) {
  // reset edit mode senza salvare
  if (!await consumeConsent()) return;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
  await clearT2();
  window.__logosAnalysisEpoch = (window.__logosAnalysisEpoch || 0)+1;
  await analysis_revision.setValue(String(window.__logosAnalysisEpoch));
  if (window.__parseTimer) {
    clearTimeout(window.__parseTimer);
    window.__parseTimer = null;
  }

  trigger_parse_debounced.cancel?.();

  window.__logos_edit_mode_value = false;
await edit_mode.trigger();

window.__logos_editing_event_value = null;
await editing_event.trigger();

  window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
  await input_home.setValue("");
  await input_raw.setValue("");

  select_project.clearValue();
  select_entity.clearValue();
  select1.clearValue?.();

  ui_state.setValue({
  ...ui_state.value,
  view: "events",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

  container_input.setHidden(true);
  container_home.setHidden(true);
  container_feedback.setHidden(true);
  container_events_list.setHidden(false);

  return;
}

const feedbackText = input_raw.value;
const feedbackProject = (projects_list.data || []).find(x => x.id === payload.project_id)?.name || null;
const feedbackEntity = (entities_list.data || []).find(x => x.id === payload.entity_id)?.name || null;

const formatFeedbackDate = (dateStr) => {
  if (!dateStr) return "—";
  const [y, m, d] = String(dateStr).split("-");
  if (!y || !m || !d) return "—";
  return `${d}/${m}/${y}`;
};

const formatFeedbackAmount = (amount,unit) => {
  if (amount === null) return unit ? "— ("+unit+")" : "—";
  const [whole,frac=""] = amount.split(".");
  const significant = frac.replace(/0+$/,"");
  const f = unit === "euro" ? significant.padEnd(2,"0") : significant;
  return whole+(f ? ","+f : "")+" "+(unit === "euro" ? "€" : unit ?? "(unità assente)");
};
const feedbackSummary = {

  project: feedbackProject || "—",
  entity: feedbackEntity || "—",
  text: feedbackText || "—"
};

// Verifica soltanto le nuove FK non vuote usando il risultato del GET senza cache.
const associationsToVerify = [
  { layer:"project", label: "Progetto", id: payload.project_id || (consent && association.project.requiresDecision ? association.project.candidateId : null), unchanged: wasEditMode && sameProject && !verifiesInactiveCandidate("project"), query: verify_projects_m06 },
  { layer:"entity", label: "Entità", id: payload.entity_id || (consent && association.entity.requiresDecision ? association.entity.candidateId : null), unchanged: wasEditMode && sameEntity && !verifiesInactiveCandidate("entity"), query: verify_entities_m06 }
].filter(({ id, unchanged }) => id && !unchanged);

const warn = (title, description) => utils.showNotification({
  title,
  description,
  notificationType: "warning"
});

if (wasEditMode && !originalEvent?.id) {
  warn("Evento non verificabile", "Riapri l’evento prima di salvare.");
  return;
}

  const results = await Promise.all(associationsToVerify.map(async ({ layer, label, id, query }) => {
    try {
      const rows = await query.trigger();
      const frozenCatalogue = JSON.parse(snapshot.catalogue)[layer === "project" ? 0 : 1];
      if (JSON.stringify(rows) !== JSON.stringify(frozenCatalogue)) {
        return {label,reason:"Elenco anagrafiche cambiato: aggiorna l’analisi"};
      }
      const matches = Array.isArray(rows) ? rows.filter(row => row?.id === id) : [];
      if (matches.length !== 1 || !["ACTIVE", "INACTIVE", null].includes(matches[0].status)) {
        return { label, reason: "Stato non verificabile" };
      }
      const expected = verifiesInactiveCandidate(layer) ? "INACTIVE" : "ACTIVE";
      return matches[0].status === expected ? null : { label, reason: "Stato anagrafica cambiato" };
    } catch {
      return { label, reason: "Stato non verificabile" };
    }
  }));

  const blocked = results.find(Boolean);
  if (blocked) {
    warn(blocked.reason, `${blocked.label}: riapri Home o modifica il testo per aggiornare l’analisi, poi premi Conferma.`);
    return;
  }

  if (
    edit_mode.data !== wasEditMode ||
    (wasEditMode && editing_event.data?.id !== originalEvent.id) ||
    input_raw.value !== payload.raw_input ||
    input_analysis_result.value?.readiness?.canConfirm !== true ||
    fingerprint() !== initialFingerprint ||
    !liveSnapshotValid() ||
    (consent && !consentIsCurrent())
  ) {
    warn("Dati evento cambiati", "Controlla i dati correnti e premi di nuovo Conferma.");
    return;
  }

  let t3Submission = null;
  let referencePairs = null;
  if (t3Requested || wasEditMode) {
    try {
      const expectedEvent = wasEditMode ? t3ReconcileOpeningSnapshot(originalEvent,await t3ReadEvent(originalEvent.id)) : null;

      const fields = sameOrdinaryContent && correlationMode !== "new"
        ? {...expectedEvent,reference_id:nextReference}
        : t3EventFields({...payload,reference_id:correlationMode === "new" ? null : nextReference},payload.amount);
      let expected = t3EventLane ? t3Pairs(t3EventLane.expected) : [];
      let desired = t3EventLane ? t3Pairs(t3EventLane.desired) : [];
      if (wasEditMode && !t3EventLane) {
        expected = desired = t3CurrentPairs(await t3LoadRoles("event",originalEvent.id));
      }

      if (fingerprint() !== initialFingerprint || !liveSnapshotValid() || (consent && !consentIsCurrent())) {
        throw new Error("Il contesto dell’evento è cambiato");
      }
      if (!t3Requested) referencePairs = expected;
      else t3Submission = {id:wasEditMode ? originalEvent.id : null,operationId:null,beforeReference:expectedEvent?.reference_id ?? null,fields,desired,
        open:correlationMode === "new",openPairs:t3OpenPairs,args:{
          t3_event_id:wasEditMode ? originalEvent.id : null,
          t3_expected_event:expectedEvent === null ? null : encodeEventForPostgres(expectedEvent),
          t3_event:encodeEventForPostgres(fields),t3_open_operation:correlationMode === "new",
          t3_expected_pairs:JSON.stringify(expected),t3_desired_pairs:JSON.stringify(desired),
          t3_operation_pairs:t3OpenPairs === null ? null : JSON.stringify(t3OpenPairs)
        }};

    } catch (error) {
      warn("Evento non verificabile",`${error.message || "Rilettura non riuscita"}. Le modifiche sono conservate.`);
      return;
    }
  }

  // Consume once, immediately before the only persistence branch.
  if (consent) {
    if (!await consumeConsent()) return;
    if (fingerprint() !== initialFingerprint || !liveSnapshotValid()) {warnFresh();return;}
  }
  // One write for each confirmation. Follow-up queries are read-only.
  const call = (query, scope) => new Promise((resolve,reject) => {
    const run = query.trigger({ additionalScope:scope, onSuccess:resolve, onFailure:reject });
    Promise.resolve(run).catch(reject);
  });
  const resultRow = (rows, allowConflict = false) => {
    if (allowConflict && Array.isArray(rows) && rows.length === 0) throw { t2Conflict:true };
    if (!Array.isArray(rows) || rows.length !== 1 || !rows[0] || typeof rows[0] !== "object") {
      throw new Error("Rappresentazione evento inattesa");
    }
    return rows[0];
  };
  // Classic SQL can return rows or an object of column arrays.
  const sqlRow = (result, columns) => {
    const data = result && Object.keys(result).length === 1 &&
      Object.prototype.hasOwnProperty.call(result, "data") ? result.data : result;
    if (Array.isArray(data)) {
      const row = resultRow(data);
      if (columns.every(key => Object.prototype.hasOwnProperty.call(row, key))) return row;
    } else if (data && typeof data === "object" &&
        Object.keys(data).length === columns.length &&
        columns.every(key => Array.isArray(data[key]) && data[key].length === 1)) {
      return Object.fromEntries(columns.map(key => [key, data[key][0]]));
    }
    throw new Error("Risposta SQL non riconciliata");
  };
  const errorCode = (error, depth = 0) => {
    if (depth > 4 || error == null) return null;
    if (typeof error === "string") {
      try { return errorCode(JSON.parse(error),depth + 1); }
      catch {
        return /(?:["'](?:code|sqlstate|sqlState)["']\s*:\s*["']|\bSQLSTATE[\s:=\[]+)(23514|23503|55P03|42501)\b/i.exec(error)?.[1]?.toUpperCase() || null;
      }
    }
    if (typeof error !== "object") return null;
    for (const state of [error.code, error.sqlState, error.sqlstate]) {
      if (["23514","23503","55P03","42501"].includes(state)) return state;
    }
    for (const part of [error.data,error.body,error.response,error.error,error.message,error.cause,error.metadata]) {
      const code = errorCode(part,depth + 1);
      if (code) return code;
    }
    return null;
  };
  const verifyEvent = (row, id, reference, checkReference) => {
    if (!t2Uuid(row.id) || (id && row.id !== id) || row.status !== "NEW" ||
        !t2HasReference(row) || (checkReference && row.reference_id !== reference)) {
      throw new Error("Identità o correlazione non riconciliata");
    }
  };
  let exactAfter = null;

  let sqlWriteReturned = false;
  let eventReadbackStarted = false;
  const readSavedEvent = (id) => {
    eventReadbackStarted = true;
    return call(t2_read_event, {t2_event_id:id});
  };
  let committedReference;
  let observedEventId = wasEditMode ? originalEvent.id : null;
  const eventBody = { ...payload, updated_at:new Date().toISOString() };
  try {
    if (t3Submission) {
      window.__logosT3EventPending ||= {};
      window.__logosT3EventPending[t3PendingKey] = t3Submission;
      const reply = await call(t3_save_event,t3Submission.args);
      sqlWriteReturned = true;
      const row = t3ExactlyOne(reply,["event_id","operation_id","roles"]);
      if (!t3Uuid(row.event_id) || (wasEditMode && row.event_id !== originalEvent.id)) throw new Error("Risposta Event non riconciliata");
      observedEventId = t3Submission.id = row.event_id;
      if (t3Submission.open && t3Uuid(row.operation_id) && row.operation_id !== row.event_id) t3Submission.operationId = row.operation_id;
      const reference = t3Submission.open ? t3Submission.operationId : t3Submission.fields.reference_id;
      if ((t3Submission.open && reference === null) || row.operation_id !== reference ||
          t3PairsKey(row.roles) !== t3PairsKey(t3Submission.desired)) throw new Error("Risposta partecipazioni non riconciliata");
      eventReadbackStarted = true;
      exactAfter = await t3VerifySavedEvent(t3Submission);
      committedReference = reference;
    } else if (!wasEditMode && correlationMode === "new") {
      const rpcBody = {
        p_raw_input:payload.raw_input, p_type:payload.type, p_amount:payload.amount ?? null,
        p_unit:payload.unit ?? null, p_event_date:payload.event_date ?? null,
        p_project_id:payload.project_id, p_entity_id:payload.entity_id

      };
      const reply = await call(t2_start_operation,{t2_body:rpcBody});
      sqlWriteReturned = true;
      const row = sqlRow(reply, ["operation_id", "event_id"]);
      if (!t2Uuid(row.operation_id) || !t2Uuid(row.event_id) ||
          (wasEditMode && row.event_id !== originalEvent.id)) {
        throw new Error("Identità RPC non riconciliata");
      }
      observedEventId = row.event_id;
      const [events,operations] = await Promise.all([
        readSavedEvent(row.event_id),
        call(t2_read_operation,{t2_operation_id:row.operation_id})
      ]);
      const savedEvent = resultRow(events);
      verifyEvent(savedEvent,row.event_id,row.operation_id,true);

      if (sqlRow(operations, ["id"]).id !== row.operation_id) throw new Error("Operazione non riletta");
      committedReference = row.operation_id;
    } else if (wasEditMode && correlationChanged && sameOrdinaryContent) {
      const reply = await call(t2_set_event_reference,{t2_body:{
        p_event_id:originalEvent.id, p_expected_reference_id:expectedReference, p_new_reference_id:nextReference
      }});
      sqlWriteReturned = true;
      const row = sqlRow(reply, ["event_id", "reference_id"]);
      if (row.event_id !== originalEvent.id || !t2HasReference(row) || row.reference_id !== nextReference) {
        throw new Error("Correlazione RPC non riconciliata");
      }
      const savedEvent = resultRow(await readSavedEvent(originalEvent.id));
      verifyEvent(savedEvent, originalEvent.id, nextReference, true);
      committedReference = row.reference_id;
    } else if (!wasEditMode) {
      const body = {...eventBody,amount:restAmount,status:"NEW",payload:{},
        ...(correlationChanged ? {reference_id:nextReference} : {})};
      const row = resultRow(await call(insert_event,{t2_body:body}));
      verifyEvent(row,null,nextReference,true);
      observedEventId = row.id;
      committedReference = row.reference_id;
    } else {
      throw new Error("Percorso di modifica non previsto");
    }
    if (!exactAfter) {
      eventReadbackStarted = true;
      exactAfter = await t3VerifySavedEvent({
        id:observedEventId, fields:{...payload,reference_id:committedReference},
        open:false, desired:wasEditMode ? referencePairs : []
      });
    }
    const saved = t3PersistedEvent(exactAfter);
    feedbackSummary.type = saved.type ?? "Da definire";
    feedbackSummary.date = formatFeedbackDate(saved.event_date);
    feedbackSummary.amount = formatFeedbackAmount(saved.amount,saved.unit);

  } catch (error) {
    if (t3Submission && window.__logosT3EventPending?.[t3PendingKey]) {
      if (!sqlWriteReturned && t3Rejection(error)) {
        delete window.__logosT3EventPending[t3PendingKey];
        warn("Modifica rifiutata","Riapri l’evento per controllare i dati e i ruoli aggiornati. La bozza è conservata.");
        return;
      }
      await t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
      warn("Salvataggio da verificare","L’input e le partecipazioni sono conservati. Usa Verifica esito partecipazioni prima di un nuovo invio.");
      return;
    }
    const code = errorCode(error);
    const description = error?.t2Conflict ? "L’evento o il riferimento atteso è cambiato."
      : sqlWriteReturned ? "La query SQL ha risposto, ma il risultato non è stato riconciliato."
      : code === "23514" ? "Controlla lo stato e il collegamento. L’ultimo legame non può essere rimosso."
      : code === "23503" ? "Il riferimento selezionato non è più verificabile."
      : code === "55P03" ? "L’operazione è occupata da una modifica concorrente."
      : code === "42501" ? "La risorsa non è autorizzata alla scrittura."
      : "La scrittura potrebbe essere avvenuta. Verifica prima di riprovare.";
    if (observedEventId && !eventReadbackStarted) {
      try {
        resultRow(await call(t2_read_event,{t2_event_id:observedEventId}));
      } catch {
        // The current form stays intact if independent readback is unavailable.
      }
    }
    warn("Salvataggio non confermato",description + " L’input è conservato. Riconcilia lo stato prima di un nuovo invio.");
    return;
  }
  if (fingerprint() !== initialFingerprint || !liveSnapshotValid()) {
    if (t3Submission) {
      const pending = window.__logosT3EventPending;
      pending[t3PendingKey] = {...t3Submission,verified:true};
      await t3_event_resolution.setValue(Object.fromEntries(Object.entries(pending).map(([id,item]) => [id,item.verified === true])));
      try {
        await t3Call(events_new,{});
      } catch {
        warn("Evento salvato", "L’evento è stato verificato. Chiudi il modulo e riapri la lista per aggiornare i risultati.");
        return;
      }
      warn("Evento salvato", "L’evento è stato verificato. Chiudi il modulo e controlla la lista eventi.");
      return;
    }
    warn("Evento salvato", "La vista è cambiata durante l’invio. Controlla il risultato nella lista eventi.");
    return;
  }
  if (t3Submission) delete window.__logosT3EventPending[t3PendingKey];
  if (correlationMode === "new") feedbackSummary.operation = "Nuova correlazione aperta";
  else if (correlationMode === "remove") feedbackSummary.operation = "Correlazione rimossa";
  else if (committedReference) feedbackSummary.operation =
    selectedOperation?.id === committedReference ? selectedOperation.label : "Operazione associata";
// Mantieni il lock anche durante il reset e la transizione al feedback.
// Il finally è posto a fine handler per coprire entrambe le fasi.

window.__logosAnalysisEpoch = (window.__logosAnalysisEpoch || 0)+1;
await analysis_revision.setValue(String(window.__logosAnalysisEpoch));
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
await clearT2();
// RESET INPUT / SELECT PRIMA DEL FEEDBACK
// Motivo: input_home.setValue("") può attivare handler di change.
// Quindi il feedback va impostato come ultimo stato UI visibile.

if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
await input_raw.setValue("");

select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// MOSTRA FEEDBACK COME ULTIMO STATO UI
ui_state.setValue({
  ...ui_state.value,
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "success",
  view: "feedback",
  feedback_text: feedbackText,
  feedback_project: feedbackProject,
  feedback_summary: feedbackSummary
});

// ALLINEAMENTO CONTAINER ESPLICITO
container_home.setHidden(true);
container_input.setHidden(true);
container_events_list.setHidden(true);
container_feedback.setHidden(false);

// ora la lista legge il dato aggiornato
await events_new.trigger();

// reset edit mode dopo il salvataggio
if (wasEditMode) {
  window.__logos_edit_mode_value = false;
  await edit_mode.trigger();

  window.__logos_editing_event_value = null;
  await editing_event.trigger();
}

// --- AUTO RETURN AFTER FEEDBACK ---
// Nuovo evento: feedback breve → Home
// Modifica evento reale: feedback breve → Lista eventi
// Gestito qui per evitare conflitti con insert_event/update_event success handlers.

const returnViewAfterFeedback = wasEditMode ? "events" : "home";
const feedbackEpoch = window.__logosAnalysisEpoch;

if (window.__logos_feedback_timer) {
  clearTimeout(window.__logos_feedback_timer);
  window.__logos_feedback_timer = null;
}

window.__logos_feedback_timer = setTimeout(() => {
  if (window.__logosAnalysisEpoch !== feedbackEpoch) return;
  ui_state.setValue({
    ...ui_state.value,
    view: returnViewAfterFeedback,
    parsed: {
      amount: null,
      unit: null,
      event_date: null
    },
    status: "idle",
    feedback_text: null,
    feedback_project: null,
    feedback_summary: null
  });

  container_feedback.setHidden(true);
  container_input.setHidden(true);

  if (returnViewAfterFeedback === "events") {
    container_home.setHidden(true);
    container_events_list.setHidden(false);
  } else {
    container_events_list.setHidden(true);
    container_home.setHidden(false);
  }

  window.__logos_feedback_timer = null;
}, 1800);
} finally {
  window.__logosEventConfirmPending = false;
  }
````

<a id="m06-6"></a>

### `events_new.query`

106 byte · SHA-256 `e29a19871bc30cc4fed6b5ab7a151c24e82d05f1dbea3f1f550fd9c0beff450d`

````text
events?select=*,t3_amount_exact:amount::text&status=eq.NEW&order=updated_at.desc.nullslast,created_at.desc
````

<a id="m06-7"></a>

### `input_analysis_result.funcBody`

15122 byte · SHA-256 `200104d65de841cd695c43502ff122bfece03b71d4b945b3c842bbc5a80578eb`

````javascript
const rawInput = String({{ input_home.value || input_raw.value || "" }} || "").trim();

const normalizedText = rawInput
  .toLowerCase()
  .normalize("NFD")
  .replace(/[\u0300-\u036f]/g, "")
  .replace(/\s+/g, " ")
  .trim();

const uiState = {{ ui_state.value || {} }};
const parsed = {{ preview_analysis_state.value?.m06 || {} }};

const visibilityMode = String({{ ui_visibility_mode.value || "empty" }});

const preview = {{ preview_analysis_state.value || {} }};

const command = {{ analysis_snapshot.value?.command || {} }};
const suggestion = {{ analysis_snapshot.value?.suggestion || {} }};

const projectMatch = {{ analysis_snapshot.value?.project || {} }};
const entityMatch = {{ analysis_snapshot.value?.entity || {} }};

const projects = {{ projects_list.data || [] }};
const entities = {{ entities_list.data || [] }};

const selectedProjectId = {{ select_project.value || null }};
const selectedEntityId = {{ select_entity.value || null }};

const selectedProject =
  projects.find(p => p.id === selectedProjectId) || null;

const selectedEntity =
  entities.find(e => e.id === selectedEntityId) || null;

const selectedProjectName = selectedProject?.name || null;
const selectedEntityName = selectedEntity?.name || null;

const typeValue = {{ select1.value ?? null }};

const amount = parsed.amount ?? null;
const unit = parsed.unit ?? null;
const eventDate = parsed.event_date ?? null;

const hasInput = rawInput.length > 0;

const hasAmount =
  amount !== null &&
  amount !== undefined &&
  amount !== "" &&
  Number.isFinite(Number(amount));

const hasUnit =
  unit !== null &&
  unit !== undefined &&
  String(unit).trim() !== "";

const hasDate =
  eventDate !== null &&
  eventDate !== undefined &&
  String(eventDate).trim() !== "";

const isEconomic = unit === "euro";
const isTime = unit === "minuti" || unit === "ore";

const isMissingEconomicDirection =
  isEconomic && typeValue === "Evento";

const projectMatchCount =
  Number(projectMatch.count ?? projectMatch.matches?.length ?? 0);

const entityMatchCount =
  Number(entityMatch.count ?? entityMatch.matches?.length ?? 0);

const projectIsAmbiguous =
  Boolean(projectMatch.isAmbiguous) || projectMatchCount > 1;

const entityIsAmbiguous =
  Boolean(entityMatch.isAmbiguous) || entityMatchCount > 1;

const projectSingleMatch = projectMatch.singleMatch || null;
const entitySingleMatch = entityMatch.singleMatch || null;

const hasProjectSuggestion =
  Boolean(suggestion.project) &&
  {{ !project_create_suggestion_dismissed.value }} &&
  (
    suggestion.project.shouldShowNoMatchHint === true ||
    suggestion.project.shouldSuggestCreate === true
  );

const hasEntitySuggestion =
  Boolean(suggestion.entity) &&
  {{ !entity_create_suggestion_dismissed.value }} &&
  (
    suggestion.entity.shouldShowNoMatchHint === true ||
    suggestion.entity.shouldSuggestCreate === true
  );

const rawHasAssociationSuggestion =
  hasProjectSuggestion === true ||
  hasEntitySuggestion === true;

const isEditMode = {{ edit_mode.data === true }};

// Command raw = stato tecnico prodotto da command_intent_state.
// In edit mode può risultare true, ma NON deve governare il flow.
const rawIsCommand = command.isCommand === true;
const rawIsPureCommand = command.isPureCommand === true;

// Command effettivo = command valido per il flow corrente.
// Regola consolidata: edit mode prevale su Command Intent.
const isCommand = !isEditMode && rawIsCommand;
const isPureCommand = !isEditMode && rawIsPureCommand;

// -----------------------------
// EFFECTIVE FLOW — CONTROLLED BASE
// -----------------------------

const view = String(uiState.view || "home");
const isHomeView = view === "home";

const effectiveIsInputFlow =
  isHomeView &&
  (
    (
      hasInput &&
      visibilityMode !== "empty"
    ) ||
    isEditMode
  );

let effectiveFlowType = "none";

if (effectiveIsInputFlow) {
  if (isEditMode) {
    effectiveFlowType = "edit";
  } else if (isPureCommand) {
    effectiveFlowType = "command";
  } else {
    effectiveFlowType = "event";
  }
}

const effectiveIsCommandFlow =
  effectiveFlowType === "command";

const effectiveIsEventFlow =
  effectiveFlowType === "event" ||
  effectiveFlowType === "edit";

const effectiveCanUseEventFields =
  effectiveIsEventFlow === true;

const effectiveCanUseCommandFields =
  effectiveIsCommandFlow === true;

// -----------------------------
// EFFECTIVE VISIBILITY — INTERNAL BASE
// -----------------------------

const isInputFlow = effectiveIsInputFlow;
const isEventFlow = effectiveIsEventFlow;

const showEventPreview =
  effectiveIsEventFlow === true &&
  hasInput;

const showCommandContainer =
  {{ Boolean(analysis_snapshot.value) }} &&
  effectiveIsCommandFlow === true;

const showEventData =
  {{ Boolean(analysis_snapshot.value) }} &&
  effectiveIsEventFlow === true &&
  hasInput;

const showConfirm =
  effectiveIsEventFlow === true &&
  hasInput;

  const showAssociationSuggestions =
  showEventData === true &&
  rawHasAssociationSuggestion === true;

const hasBlockingAmbiguity =
  preview.hasBlockingAmbiguity === true ||
  (
    projectIsAmbiguous &&
    !selectedProjectId
  ) ||
  (
    entityIsAmbiguous &&
    !selectedEntityId
  );

const hasPreviewWarnings =
  preview.hasWarning === true ||
  preview.hasHints === true;

const hasBlockingIssue =
  hasBlockingAmbiguity === true;

const hasNonBlockingWarnings =
  hasPreviewWarnings === true &&
  hasBlockingIssue === false;

const historical = {{ edit_mode.data === true ? editing_event.data : null }};
const projectSelection = selectedProject && (selectedProject.status === "ACTIVE" || historical?.project_id === selectedProject.id) ? selectedProject : null;
const entitySelection = selectedEntity && (selectedEntity.status === "ACTIVE" || historical?.entity_id === selectedEntity.id) ? selectedEntity : null;
const projectHistorical = Boolean(selectedProjectId && historical?.project_id === selectedProjectId);
const entityHistorical = Boolean(selectedEntityId && historical?.entity_id === selectedEntityId);
const invalidSelection = Boolean((selectedProjectId && !projectSelection && !projectHistorical) ||
  (selectedEntityId && !entitySelection && !entityHistorical));
const projectCandidate = !projectSelection && !projectHistorical && !projectIsAmbiguous && projectSingleMatch?.status === "INACTIVE" ? projectSingleMatch : null;
const entityCandidate = !entitySelection && !entityHistorical && !entityIsAmbiguous && entitySingleMatch?.status === "INACTIVE" ? entitySingleMatch : null;
const association = {
  project:{selectedId:projectHistorical ? selectedProjectId : projectSelection?.id || null,candidateId:projectCandidate?.id || null,
    candidateName:projectCandidate?.name || null,requiresDecision:Boolean(projectCandidate),
    message:projectCandidate ? `Il progetto “${projectCandidate.name}” è inattivo. Vuoi collegarlo a questo evento?` : null,
    information:"Il progetto resterà inattivo. L’evento sarà comunque consultabile."},
  entity:{selectedId:entityHistorical ? selectedEntityId : entitySelection?.id || null,candidateId:entityCandidate?.id || null,
    candidateName:entityCandidate?.name || null,requiresDecision:Boolean(entityCandidate),
    message:entityCandidate ? `L’entità “${entityCandidate.name}” è inattiva. Vuoi collegarla a questo evento?` : null,
    information:"L’entità resterà inattiva. L’evento sarà comunque consultabile."}
};

const associationContext = JSON.stringify([{{ analysis_snapshot.value?.id || null }},selectedProjectId,selectedEntityId,typeValue,isEditMode,historical]);
const associationSnapshot = {{ analysis_snapshot.value || null }};
// Correlate UI options only; do not read exception controls or consent here.
for (const layer of ["project", "entity"]) {
  const entry = association[layer];
  entry.choiceValues = associationSnapshot && entry.requiresDecision
    ? Object.fromEntries(["link", "skip"].map(choice => [choice, JSON.stringify([
        associationSnapshot.id, associationSnapshot.revision, associationSnapshot.context,
        associationContext, layer, entry.candidateId, choice
      ])]))
    : null;
}

const canConfirm = parsed.ready === true &&
  !invalidSelection &&
  {{ Boolean(analysis_snapshot.value) }} &&
  showConfirm === true &&
  hasBlockingIssue === false &&
  isPureCommand === false;

// -----------------------------
// EFFECTIVE PROJECT / ENTITY — READ ONLY
// -----------------------------

const projectHasSelectedValue = Boolean(selectedProjectId);
const entityHasSelectedValue = Boolean(selectedEntityId);

const projectHasRawMatch =
  projectMatchCount > 0 ||
  Boolean(projectSingleMatch?.id);

const entityHasRawMatch =
  entityMatchCount > 0 ||
  Boolean(entitySingleMatch?.id);

const projectIsBlocking =
  effectiveCanUseEventFields &&
  projectIsAmbiguous &&
  !projectHasSelectedValue;

const entityIsBlocking =
  effectiveCanUseEventFields &&
  entityIsAmbiguous &&
  !entityHasSelectedValue;

const projectIsUsableForEvent =
  effectiveCanUseEventFields &&
  projectHasSelectedValue &&
  !projectIsBlocking;

const entityIsUsableForEvent =
  effectiveCanUseEventFields &&
  entityHasSelectedValue &&
  !entityIsBlocking;

const projectHasNonBlockingWarning =
  effectiveCanUseEventFields &&
  !projectIsBlocking &&
  Boolean(projectMatch.hasMoreSpecificMatches);

const entityHasNonBlockingWarning =
  effectiveCanUseEventFields &&
  !entityIsBlocking &&
  Boolean(entityMatch.hasMoreSpecificMatches);

return {
  m06:parsed,
  association,
  associationContext,
  analysis: {{ analysis_snapshot.value || null }},
mode: {
  view: String(uiState.view || "home"),
  visibilityMode,
  isInputFlow,
  isEditMode,
  isCommand,
  isPureCommand,
  isEventFlow,
  effectiveFlowType,
  effectiveIsInputFlow,
  effectiveIsEventFlow,
  effectiveIsCommandFlow,
  effectiveCanUseEventFields,
  effectiveCanUseCommandFields
},

  input: {
    raw: rawInput,
    normalizedText,
    hasInput
  },

  parsed: {
    amount,
    unit,
    event_date: eventDate,
    hasAmount,
    hasUnit,
    hasDate,
    isEconomic,
    isTime
  },

  type: {
    value: typeValue,
    isMissingEconomicDirection
  },

project: {
  selectedId: selectedProjectId,
  selectedName: selectedProjectName,
  matchCount: projectMatchCount,
  isAmbiguous: projectIsAmbiguous,
  hasSingleMatch: Boolean(projectSingleMatch?.id),
  singleMatchId: projectSingleMatch?.id || null,
  singleMatchName: projectSingleMatch?.name || null,
  hasMoreSpecificMatches: Boolean(projectMatch.hasMoreSpecificMatches),
  isMissing: !selectedProjectId,

  raw: {
    matchCount: projectMatchCount,
    isAmbiguous: projectIsAmbiguous,
    hasSingleMatch: Boolean(projectSingleMatch?.id),
    singleMatchId: projectSingleMatch?.id || null,
    singleMatchName: projectSingleMatch?.name || null,
    hasMoreSpecificMatches: Boolean(projectMatch.hasMoreSpecificMatches),
    hasRawMatch: projectHasRawMatch
  },

  selection: {
    selectedId: selectedProjectId,
    selectedName: selectedProjectName,
    hasSelectedValue: projectHasSelectedValue,
    isMissing: !selectedProjectId
  },

  effective: {
    isUsableForEvent: projectIsUsableForEvent,
    isBlocking: projectIsBlocking,
    hasNonBlockingWarning: projectHasNonBlockingWarning,
    isIgnoredByCommandFlow: effectiveIsCommandFlow
  }
},

entity: {
  selectedId: selectedEntityId,
  selectedName: selectedEntityName,
  matchCount: entityMatchCount,
  isAmbiguous: entityIsAmbiguous,
  hasSingleMatch: Boolean(entitySingleMatch?.id),
  singleMatchId: entitySingleMatch?.id || null,
  singleMatchName: entitySingleMatch?.name || null,
  hasMoreSpecificMatches: Boolean(entityMatch.hasMoreSpecificMatches),
  isMissing: !selectedEntityId,

  raw: {
    matchCount: entityMatchCount,
    isAmbiguous: entityIsAmbiguous,
    hasSingleMatch: Boolean(entitySingleMatch?.id),
    singleMatchId: entitySingleMatch?.id || null,
    singleMatchName: entitySingleMatch?.name || null,
    hasMoreSpecificMatches: Boolean(entityMatch.hasMoreSpecificMatches),
    hasRawMatch: entityHasRawMatch
  },

  selection: {
    selectedId: selectedEntityId,
    selectedName: selectedEntityName,
    hasSelectedValue: entityHasSelectedValue,
    isMissing: !selectedEntityId
  },

  effective: {
    isUsableForEvent: entityIsUsableForEvent,
    isBlocking: entityIsBlocking,
    hasNonBlockingWarning: entityHasNonBlockingWarning,
    isIgnoredByCommandFlow: effectiveIsCommandFlow
  }
},

  suggestion: {
  hasProjectSuggestion,
  hasEntitySuggestion,
  hasAnySuggestion: rawHasAssociationSuggestion,

  effectiveHasProjectSuggestion:
    showAssociationSuggestions === true &&
    hasProjectSuggestion === true,

  effectiveHasEntitySuggestion:
    showAssociationSuggestions === true &&
    hasEntitySuggestion === true,

  effectiveHasAnySuggestion:
    showAssociationSuggestions === true,

  project: suggestion.project || null,
  entity: suggestion.entity || null
},

  command: {
  isCommand,
  isPureCommand,

  rawIsCommand,
  rawIsPureCommand,

  isSuppressedByEditMode:
    isEditMode && rawIsCommand,

  commandFamily: isCommand ? (command.commandFamily || null) : null,
  commandType: isCommand ? (command.commandType || null) : null,
  targetType: isCommand ? (command.targetType || null) : null,
  candidateName: isCommand ? (command.candidateName || null) : null,
  existingId: isCommand ? (command.existingId || null) : null,
  canExecute: isCommand && command.canExecute === true,
  needsCompletion: isCommand && command.needsCompletion === true,
  guideMessage: isCommand ? (command.guideMessage || null) : null
},

  preview: {
    hasHints: preview.hasHints === true,
    hints: Array.isArray(preview.hints) ? preview.hints : [],
    hasBlockingAmbiguity: preview.hasBlockingAmbiguity === true,
    hasWarning: preview.hasWarning === true,
    statusLabel: preview.statusLabel || "OK",
    missingAssociationTitle: preview.missingAssociationTitle || null,
    showMissingAssociationNotice: preview.showMissingAssociationNotice === true
  },

  readiness: {
  canShowEventPreview: showEventPreview,
  canShowCommandContainer: showCommandContainer,
  canShowEventData: showEventData,
  canShowAssociationSuggestions: showAssociationSuggestions,

  // Visibility-only flag.
  // Dice se il bottone Conferma deve essere mostrato nel flow evento/edit.
  // NON include blocchi funzionali come ambiguità o disabled state.
  canShowConfirm: showConfirm,

  // Functional readiness flag.
  // Dice se l'evento può essere confermato.
  // NON usarlo per Hidden del bottone.
  canConfirm,
  hasBlockingIssue,
  hasNonBlockingWarnings
},

diagnostics: {
  source: "input_analysis_result",
  layer: "single_interpretation_base_read_only",
  writesData: false,
  modifiesParser: false,
  modifiesMatching: false,
  modifiesVisibility: false,
  modifiesSaveFlow: false,
  modifiesDb: false,
  hasUiVisibilityDependency: false,
usesUiVisibilityOnlyAsRawDiagnostic: false,
effectiveReadinessComputedInternally: true,
isConsumptionReadyForUiVisibility: true,
antiLoopRule: "ui_visibility_state is no longer read by input_analysis_result; no reverse dependency is allowed"
}
};
````

<a id="m06-8"></a>

### `parse_input_controlled.query`

12427 byte · SHA-256 `45185316db9b74480cda5b465c003d85477d4e1e9b99dbdc2bb733bf01fc268f`

````javascript
// LOGOS M06. Proposals only. Never write these values directly in edit.
// The selected proposal and the stored event are reconciled per field.
const MONTHS = 'gennaio febbraio marzo aprile maggio giugno luglio agosto settembre ottobre novembre dicembre'.split(' ');
const pad2 = n => String(n).padStart(2,'0');
function valid(s) {
  if (!/^\d{4}-\d{2}-\d{2}$/.test(s) || s.startsWith('0000-')) return false;
  const d = new Date(s+'T00:00:00Z');
  return Number.isFinite(d.getTime()) && d.toISOString().slice(0,10)===s;
}
function dates(text,today,issues) {
  const found=[];
  // Mascherare i riferimenti impedisce che giorno/anno diventino importi.
  function take(re,fn) {
    text=text.replace(re,(source,...groups)=>{
      found.push({source,...fn(...groups)});
      return ' # ';
    });
  }
  function absolute(d,m,y) {
    if (!/^(\d{2}|\d{4})$/.test(y)) return {kind:'invalid'};
    return {kind:'explicit',iso:(y.length===2?'20':'')+y+'-'+pad2(m)+'-'+pad2(d)};
  }
  take(/\b(data (?:sconosciuta|ignota|non nota)|senza data)\b/g,()=>({kind:'unknown'}));
  take(/\b(\d{4})-(\d{1,2})-(\d{1,2})\b/g,(y,m,d)=>absolute(d,m,y));
  take(/\b(\d{1,2})-(\d{1,2})(?:-(\d+))?\b/g,(d,m,y)=>y?absolute(d,m,y):{kind:'partial'});
  take(/\b(\d{1,2})\/(\d{1,2})(?:\/(\d+))?\b/g,(d,m,y)=>y?absolute(d,m,y):{kind:'partial'});
  take(/\b(\d{1,2})\.(\d{1,2})\.(\d{2,4})\b/g,(d,m,y)=>absolute(d,m,y));
  const months=MONTHS.join('|');
  take(new RegExp(String.raw`\b\d{1,2}\s+(?:${months})\s+['’]?\d{1,3}\b(?![.,]\d|\s*(?:€|euro?\b|h|or[ae]\b|min|pz|kg|mq))`,'g'),()=>({kind:'ambiguous'}));
  take(new RegExp(String.raw`\b\d{1,2}\s+(?:${months})\s+\d{4}\s*(?:€|euro?\b)`,'g'),()=>{
    issues.push('DATE_AMOUNT_COLLISION');
    return {kind:'ambiguous'};
  });
  take(new RegExp(String.raw`\b(\d{1,2})\s+(${months})\b(?:\s+(\d{4})\b(?![.,]\d))?`,'g'),(d,m,y)=>({
    ...absolute(d,MONTHS.indexOf(m)+1,y||today.slice(0,4)),kind:y?'explicit':'inferred'
  }));
  take(new RegExp(String.raw`\b(?:${months})(?:\s+\d{4})?\b`,'g'),()=>({kind:'partial'}));
  take(/\b(oggi|ieri|domani)\b/g,word=>{
    const d=new Date(today+'T00:00:00Z');
    d.setUTCDate(d.getUTCDate()+({oggi:0,ieri:-1,domani:1})[word]);
    return {kind:'relative',iso:d.toISOString().slice(0,10)};
  });
  take(/(?<!\p{L})(?:luned[iì]|marted[iì]|mercoled[iì]|gioved[iì]|venerd[iì]|sabato|domenica|dopodomani|avantieri|(?:tra|fra) \d+ (?:giorni|settimane)|\d+ (?:giorni|settimane) fa)(?!\p{L})/gu,()=>({kind:'partial'}));
  take(/(?<![.,])(?<!€ )(?<!€)(?<!\beuro? )\b(?:19|20)\d\d\b(?!\s*(?:€|eur(?:o)?\b|[.,]\d|ore|minuti|h\b))/g,()=>({kind:'partial'}));
  take(/\b(?:(?:mese|anno|settimana|giorno) (?:scors[oa]|prossim[oa]|precedente|successiv[oa])|(?:scors[oa]|prossim[oa]) (?:mese|anno|settimana)|(?:tra|fra) \d+ (?:mesi|anni)|\d+ (?:mesi|anni) fa)\b/g,()=>({kind:'partial'}));
  take(/\b\d+(?:[.,]\d+)?\s*(?:€|euro?)\s+\d{1,2}\.\d{1,2}\b/g,()=>({kind:"ambiguous"}));
  take(/\bil\s+\d{1,2}\b(?![.,]\d|\s*(?:€|euro?\b|ore\b|minuti\b))/g,()=>({kind:'partial'}));
  take(/(?<![\d.,])(?<!€ )(?<!€)(?<!\beuro? )\b\d{1,2}\.\d{1,2}\b(?![.,]\d|\s*(?:€|euro?\b|h\b|or[ae]\b|min(?:ut[oi])?\b))/g,()=>({kind:'partial'}));
  let chosen=found[0]||{kind:'default',iso:today};
  if (found.length>1 || /\b(?:dal|da) \d{1,2} (?:al|a) #|\b\d{1,2}\s*[-–]\s*#/.test(text))
    chosen={kind:'multiple'};
  if (chosen.iso&&!valid(chosen.iso)) chosen={kind:'invalid'};
  if (['ambiguous','multiple','partial','invalid','inferred','relative','default'].includes(chosen.kind)) issues.push('DATE_'+chosen.kind.toUpperCase());
  if (chosen.iso>today) issues.push('FUTURE_DATE');
  return {text,event_date:chosen.iso||null,dateKind:chosen.kind,dateText:found.map(x=>x.source),today};
}
function decimal(s,money) {
  if (money && /^[1-9]\d{0,2}(?:\.\d{3})+(?:,\d+)?$/.test(s)) s=s.replace(/\./g,'');
  if (!/^\d+(?:[.,]\d+)?$/.test(s)) return null;
  const [whole,fraction='']=s.replace(',','.').split('.');
  return {whole:BigInt(whole),fraction};
}
function euro(s,issues) {
  const dec=decimal(s,true);
  if (!dec) return issues.push('INVALID_MONEY'),null;
  const {whole,fraction}=dec;
  const scaled=whole*10000n+BigInt(fraction.padEnd(4,'0').slice(0,4))+(fraction[4]>='5'?1n:0n);
  const digits=String(scaled%10000n).padStart(4,'0').replace(/0+$/,'');
  const amount=String(scaled/10000n)+(digits?'.'+digits:'');
  const display=String(scaled/10000n).replace(/\B(?=(\d{3})+(?!\d))/g,'.')+','+digits.padEnd(2,'0')+' €';
  const rounded=/[1-9]/.test(fraction.slice(4));
  if (rounded) issues.push('ROUNDED_HALF_UP');
  if (scaled===0n) issues.push('ZERO_VALUE');
  return {amount,unit:'euro',display,rounded,rounding:rounded?{from:s,to:amount,mode:'HALF_UP',scale:4}:null};
}
function duration(s,hours,extra,issues) {
  const dec=decimal(s,false);
  if (!dec || (extra!==undefined && (Number(extra)>=60 || dec.fraction))) return issues.push('INVALID_DURATION'),null;
  const factor=10n**BigInt(dec.fraction.length);
  const scaled=(dec.whole*factor+BigInt(dec.fraction||'0'))*(hours?60n:1n);
  if (scaled%factor) return issues.push('FRACTIONAL_MINUTES'),null;
  const amount=String(scaled/factor+BigInt(extra||'0'));
  if (amount==='0') issues.push('ZERO_VALUE');
  return {amount,unit:'minuti',display:amount+' min',type:'Tempo'};
}
function parse(raw,today) {
  if (typeof raw!=='string'||!valid(today)) throw new TypeError('Expected raw text and a valid ISO civil day');
  const clean=raw.toLowerCase().replace(/\s+/g,' ').trim();
  const issues=[], alternatives=[];
  let {text,...date}=dates(clean,today,issues);
  const income=/\b(?:incasso|incassato|ricevuto|entrata|vendita|venduto|(?:pagamento|acconto|saldo) ricevuto)\b/.test(clean);
  const expense=/\b(?:spesa|speso|acquisto|acquistato|comprato|pagato|pagamento|cost[oi]|uscita|acconto dato|(?:acconto|saldo) versato)\b/.test(clean.replace(/\bpagamento ricevuto\b/g,' '));
  const negated=/\b(?:non|mai)\s+(?:(?:ho|ha|hai|hanno|abbiamo|avete|avevo|avevi|aveva|avevano|avevamo|avevate|è|sono|era|erano|ancora|mai|più|piu|stato|stata|mi|ci|l['’])\s*){0,4}(?:incassat[oaie]|pagat[oaie]|ricevut[oaie]|spes[oaie]|vendut[oaie]|acquistat[oaie]|lavorat[oaie]|incasso|pago|spendo)\b/u.test(clean);
  if(negated)issues.push('NEGATED');
  const statedDirection=income===expense?'Evento':income?'Incasso':'Spesa';
  const forecast=/\b(?:preventivo|previst[ao]|da pagare|da incassare|scadenz[ae]|non pagato|non incassato|non ricevuto|non speso)\b/.test(clean);
  const prospective=negated||forecast||issues.includes('FUTURE_DATE');
  const direction=prospective?'Evento':statedDirection;
  if(income&&expense) issues.push('CONFLICTING_DIRECTION');
  if(prospective) issues.push('VERIFY_OCCURRENCE');
  if(/\b(?:giorn[oi]|giornat[ae]|settiman[ae])\b/.test(text)) issues.push('UNRESOLVED_DURATION');
  if(/[£$]|\b(?:usd|gbp|chf|dollari|sterline)\b/.test(text)) issues.push('UNSUPPORTED_CURRENCY');
  if(/\b\d+(?:[.,]\d+)?\s*(?:e|o|\+|\/|–)\s*\d+(?:[.,]\d+)?\s*(?:€|euro?\b|or[ae]\b|h\b|min(?:ut[oi])?\b)/u.test(text) ||
     /(?:€|\beuro?\b)\s*(?:e|o|\+|–)\s*\d+(?:[.,]\d+)?\b(?![.,]\d|\s*(?:€|euro?\b|h|or[ae]\b|min|pz|kg|mq))/u.test(text) ||
     /\(\s*(?:(?:€|euro?\b)\s*\d+[.,\d]*|\d+[.,\d]*\s*(?:€|euro?\b))\s*\)/u.test(text))
    issues.push('PARTIAL_MEASURE');
  if(/\b\d+\s*(?:h|or[ae])\s*(?:e\s+)?(?:un quarto|tre quarti|mezzo|un terzo|mezz['’]ora)\b/u.test(text))issues.push('FRACTION_TEXT');
  const quantities=[];
  const rate=/(?:€|\beuro?\b)\s*(?:al?\s+|all['’]|per\s+|\/\s*)(?:ora|h|pz|pezzo|kg|mq|litro|mese|anno|giorno|settimana)\b|\bcad(?:auno)?\b|\d\s*[×x]\s*\d/u.test(text);
  text=text.replace(/\b\d{1,2}:\d{2}\b/g,' # ');
  const num=String.raw`\d+(?:[.,]\d+)*`;
  const currency=String.raw`(?:€|euro?(?!\p{L}))`;
  const sign=String.raw`([+−-]\s*)?`;
  const start=String.raw`(?<![\p{L}\d.,+−-])`;
  function add(source,index,candidate) {
    if(candidate) alternatives.push({source,index,...candidate});
    return ' '.repeat(source.length);
  }
  text=text.replace(new RegExp(start+sign+'(?:('+num+')\\s*'+currency+'|'+currency+'\\s*'+sign+'('+num+')(?![\\d\\p{L}]|[.,]\\d))','gu'),(source,pre,n,post,m,index)=>{
    if (pre||post) return issues.push('SIGNED_VALUE'),add(source,index,null);
    if ((n && /\d\s+$/.test(text.slice(0,index))) ||
        (m && /^\s+\d{3}(?:[.,]\d+)?\b/.test(text.slice(index+source.length)))) {
      issues.push('INVALID_MONEY');
      return add(source,index,null);
    }
    const value=euro(n||m,issues);
    if(value&&direction==='Evento') issues.push('VERIFY_DIRECTION');
    return add(source,index,value&&{...value,type:direction});
  });
  if (/€|\beuro?\b/.test(text)||((income||expense)&&!alternatives.length)) issues.push('MISSING_OR_INVALID_MONEY');
  // Non sommare le quantità fisiche ai minuti di una durata precedente.
  text=text.replace(/\b\d+(?:[.,]\d+)?\s*(?:pezz[io]|pz|kg|mq|litr[oi]|unità|x)(?![\p{L}\d])/gu,src=>{
    quantities.push(src);
    return ' # ';
  });
  if (quantities.length||rate) issues.push('CHECK_QUANTITY_OR_RATE');
  // Non confondere secondi o frazioni con una coda di minuti interi.
  text=text.replace(/\b\d+(?:[.,]\d+)?\s*(?:h|or[ae]|min(?:ut[oi])?)\s*(?:e\s+)?(?:\d+[.,]\d+(?:\s*min(?:ut[oi])?)?|\d+\s*(?:sec(?:ond[oi])?|s))\b/g,src=>{
    issues.push('INVALID_DURATION');
    return ' '.repeat(src.length);
  });
  const time=new RegExp(start+sign+String.raw`(?:((?:${num}))\s*(h|or[ae]|min(?:ut[oi])?)(?:\s*(?:e\s+)?(mezza|\d+)(?!\s*(?:or[ae]|h)\b)(?:\s*(?:min(?:ut[oi])?|m|['′]))?)?|(h|min(?:ut[oi])?)\s*(${num}))(?![\p{L}\d]|[.,]\d)`,'gu');
  text=text.replace(time,(source,pre,n,unit,tail,prefix,m,index)=>{
    if(pre) return issues.push('SIGNED_VALUE'),add(source,index,null);
    const hours=!/min/.test(unit||prefix);
    if(tail!==undefined && !hours) return issues.push('INVALID_DURATION'),add(source,index,null);
    // Coda senza unità seguita da una parola: potrebbe essere un conteggio.
    if(tail && tail!=='mezza' && /\d$/.test(source) &&
       /^\s+\p{L}/u.test(text.slice(index+source.length)) &&
       !/^\d+h\d+$/.test(source) &&
       !/^\s+(?:al|alla|allo|agli|alle|per|di|del|della|in|sul|sulla|con|da)\b/u.test(text.slice(index+source.length))){
      issues.push('PARTIAL_MEASURE');
      return add(source,index,null);
    }
    return add(source,index,duration(n||m,hours,tail==='mezza'?'30':tail,issues));
  });
  if(/\b(?:ore|ora|minut[oi])\b/.test(text)) issues.push('UNRESOLVED_DURATION');
  // Cercare residui sul testo già privato delle misure riconosciute.
  if(/\bcentesim[oi]\b/u.test(text) ||
     (alternatives.some(x=>x.unit==='minuti') && /\bsecond[oi]\b/u.test(text) && /\be\s+\p{L}+\s+second[oi]\b/u.test(text)) ||
     /\d\s*(?:cent(?:esim[oi]|s)?|sec(?:ond[oi])?|s)\b/u.test(text) ||
     /\b(?:e|più|piu|meno)\s+(?:altr[ie]|ancora)\s+\d/u.test(text) ||
     (alternatives.length && /\be\s+(?:mezz[ao]|un quarto|tre quarti)\b/u.test(text)))
    issues.push('PARTIAL_MEASURE');
  alternatives.sort((a,b)=>a.index-b.index);
  for(const a of alternatives) delete a.index;
  if(negated&&alternatives.length===1&&alternatives[0].unit==='minuti')alternatives[0].type='Evento';
  if(alternatives.length>1) issues.push('CHOOSE_MEASURE');
  const selected=alternatives.length===1?alternatives[0]:{amount:null,unit:null,type:alternatives.length?'Evento':direction};
  return {raw,...date,forecast,negated,statedDirection,direction,...selected,alternatives,quantities,issues:[...new Set(issues)]};
};

const req = typeof analysis_request === "undefined" ? null : analysis_request;
const raw = req ? req.raw : input_raw.value ?? "";
const civilDay = instant => {
  const values = Object.fromEntries(new Intl.DateTimeFormat("it-IT", {
    timeZone:"Europe/Rome", year:"numeric", month:"2-digit", day:"2-digit"
  }).formatToParts(instant).map(x => [x.type, x.value]));
  return [values.year,values.month,values.day].join("-");
};
const today = req?.today ?? civilDay(new Date());
const proposal = parse(raw,today);
if (!raw.trim()) proposal.event_date = null;
const previousRaw = req?.previousRaw ?? (req?.context ? JSON.parse(req.context)[2]?.raw_input : null);
// Parsing the old text only compares tokens. It cannot replace confirmed values.
const previous = typeof previousRaw === "string"
  ? (previousRaw===raw ? {...proposal} : parse(previousRaw,today)) : null;
return {...proposal,previous,__logosRequestId:req?.id || null};
````

<a id="m06-9"></a>

### `preview_analysis_state.funcBody`

14980 byte · SHA-256 `6bccce14aee41a3f8d480fc47c7739bc975faf8833f55657e5412e58363617b0`

````javascript
const text = String({{ input_raw.value || "" }}).trim();
const lowerText = text.toLowerCase();

function resolveM06(s,b,t) {
 const p=s?.parsed, fail=reason=>({ready:false,reason,notice:reason});
 if(!p?.alternatives||p.raw!==s.raw||p.__logosRequestId!==s.id)return fail('Attendi la sintesi aggiornata.');
 if(b&&(!p.previous||p.previous.raw!==b.raw_input||!Object.hasOwn(b,'t3_amount_exact')||
 (b.t3_amount_exact===null)!==(b.amount===null)))return fail('Ricarica la lista e riapri la scheda.');
 const q=p.previous, same=(a,b)=>JSON.stringify(a)===JSON.stringify(b);
 const dims=x=>x.alternatives.map(a=>[a.source,a.amount,a.unit]);
 const unchanged=b&&b.raw_input===s.raw;
 const keepDate=b&&same(q.dateText,p.dateText)&&q.dateKind===p.dateKind;
 const selectedUnit=b?.unit??(b?.type==='Tempo'?'minuti':['Incasso','Spesa'].includes(b?.type)?'euro':null);
 const selected=x=>x.alternatives.filter(a=>a.unit===selectedUnit);
 const keepSelected=b && t===b.type && ['euro','minuti'].includes(selectedUnit) &&
   selected(q).length===1 && selected(p).length===1 &&
   selected(q)[0].source===selected(p)[0].source;
 const keepMeasure=b&&(same(dims(q),dims(p))||keepSelected);
 const notices=[];
 let reason='';
 const type=t??(b?b.type:null);
 const problems=p.issues.filter(k=>!['DATE_DEFAULT','DATE_INFERRED','DATE_RELATIVE','FUTURE_DATE','VERIFY_OCCURRENCE','VERIFY_DIRECTION','CHOOSE_MEASURE','ROUNDED_HALF_UP','CONFLICTING_DIRECTION','MISSING_OR_INVALID_MONEY','NEGATED'].includes(k));
 if(!unchanged&&problems.length)reason=problems.some(k=>k.startsWith('DATE_'))?'Precisa la data con giorno, mese e anno.':'Verifica quantità, segno e unità. Indica un solo totale positivo o una durata in minuti interi.';
 if(!unchanged&&problems.includes('FRACTION_TEXT'))reason='Scrivi la durata in ore e minuti, ad esempio 2 ore e 15 minuti.';
 if(!unchanged&&problems.includes('PARTIAL_MEASURE'))reason='Specifica il totale in euro o la durata in ore e minuti. Separa le altre quantità.';
 let a=p.alternatives[0];
 if(keepMeasure){
  a={amount:b.t3_amount_exact,unit:b.unit};
  if(!unchanged&&keepSelected&&p.alternatives.length>1)
   notices.push('Da registrare separatamente: '+p.alternatives.filter(x=>x.unit!==selectedUnit).map(x=>x.display).join(', '));
 }
 else if(p.alternatives.length>1){
  const options=p.alternatives.filter(x=>type==='Tempo'?x.unit==='minuti':['Incasso','Spesa'].includes(type)&&x.unit==='euro'&&(x.type===type||x.type==='Evento'));
  a=options.length===1?options[0]:null;
  if(!a)reason=reason||'Scegli il tipo da registrare. Se più valori hanno lo stesso tipo, separali nel testo.';
  notices.push('Da registrare separatamente: '+p.alternatives.filter(x=>x!==a).map(x=>x.display).join(', '));
 }
 if(!unchanged&&p.issues.includes('MISSING_OR_INVALID_MONEY')){
  if(/€|\beuro?\b/i.test(s.raw)||a)reason=reason||'Controlla l’importo in euro.';
  else notices.push('Importo mancante. La bozza resta incompleta.');
 }
 if(!keepMeasure||type!==b.type){
  if((a?.unit==='minuti'&&type!=='Tempo'&&!(p.negated&&type==='Evento'))||(a?.unit==='euro'&&type==='Tempo'))reason=reason||'Scegli un tipo coerente con la misura.';
  if(!p.negated&&a?.unit==='euro'&&type==='Evento')notices.push('Scegli Spesa o Incasso per indicare la direzione. Evento resta informativo.');
 }
 if(!unchanged&&problems.some(k=>['FRACTION_TEXT','PARTIAL_MEASURE','INVALID_DURATION','INVALID_MONEY','SIGNED_VALUE'].includes(k)))a=null;
 if(a?.rounded)notices.push('Arrotondamento: '+a.rounding.from+' → '+a.display);
 if(!keepDate&&p.dateKind==='default'&&!b)notices.push('Data proposta: oggi.');
 if(!keepDate&&['relative','inferred'].includes(p.dateKind))notices.push('Verifica la data ricavata dal testo.');
 const event_date=keepDate?b.event_date:b&&p.dateKind==='default'?null:p.event_date;
 if(b&&!keepDate&&event_date!==b.event_date)notices.push('Data modificata: '+(b.event_date||'assente')+' → '+(event_date||'senza data'));
 if(b&&!keepMeasure)notices.push('Misura precedente: '+(b.t3_amount_exact??'—')+' '+(b.unit||''));
 const touched=!unchanged||type!==b?.type;
 const cash=type==='Spesa'||type==='Incasso';
 const negated=p.issues.includes('NEGATED');
 if(touched&&negated){
  if(type!=='Evento')reason='Il testo indica un fatto non avvenuto. Scegli Evento informativo o correggi il testo.';
  else notices.push('Fatto non avvenuto. Solo informativo.');
 }
 if(touched&&!negated&&p.issues.includes('VERIFY_OCCURRENCE')&&(!keepDate||p.event_date===event_date||p.forecast))notices.push('Verifica che il fatto sia avvenuto.');
 if(touched&&!negated&&a?.unit==='euro'){
  if(b&&!unchanged&&cash&&p.statedDirection!=='Evento'&&p.statedDirection!==q.statedDirection&&type!==p.statedDirection)
   reason='Il testo indica '+p.statedDirection+'. Controlla il tipo o correggi il testo.';
  else if(p.issues.includes('CONFLICTING_DIRECTION')||cash&&p.statedDirection!=='Evento'&&type!==p.statedDirection)notices.push('Verifica la direzione scelta.');
 }
 return {negated,selectedType:t,snapshotId:s.id,revision:s.revision,raw_input:s.raw,type,amount:a?.amount??null,unit:a?.unit??null,event_date,ready:!reason,reason,notice:[reason,...notices].filter(Boolean).join(' · ')};
}

const parsed = resolveM06({{ analysis_snapshot.value }},{{ edit_mode.data === true ? editing_event.data : null }},{{ select1.value ?? null }});
const parsedAmount = parsed.amount || null;
const parsedUnit = parsed.unit || null;

const projects = {{ projects_list.data || [] }};
const entities = {{ entities_list.data || [] }};

const projectId = {{ select_project.value || null }};
const entityId = {{ select_entity.value || null }};

const selectedProject =
  projects.find(p => p.id === projectId)?.name || null;

const selectedEntity =
  entities.find(e => e.id === entityId)?.name || null;

const entityMatch = {{ analysis_snapshot.value?.entity || {} }};
const projectMatch = {{ analysis_snapshot.value?.project || {} }};

const selectType = String({{ select1.value || "Evento" }});

// -----------------------------
// DURATION DETECTION — SAME LOGIC AS CURRENT SINTESI
// -----------------------------

const hasHourDurationInput =
  /\b\d+(?:[,.]\d+)?\s*(h|ora|ore)\b/.test(lowerText) ||
  /\b\d+(?:[,.]\d+)?\s*h\s*\d{1,2}\b/.test(lowerText) ||
  /\bh\s*\d+(?:[,.]\d+)?\b/.test(lowerText);

const hasAmbiguousLongDuration =
  /\b\d+(?:[,.]\d+)?\s*(giorno|giorni|settimana|settimane|giornata|giornate)\b/.test(lowerText) ||
  /\b(giorno|giorni|settimana|settimane|giornata|giornate)\s*\d+(?:[,.]\d+)?\b/.test(lowerText) ||
  /\bmezza giornata\b/.test(lowerText);

const formatDurationMinutesIT = (minutesValue) => {
  const total = Number(minutesValue);

  if (!Number.isFinite(total)) return null;

  const rounded = Math.round(total);

  return `${rounded.toLocaleString("it-IT", {
    useGrouping: true,
    minimumFractionDigits: 0,
    maximumFractionDigits: 0
  })} ${rounded === 1 ? "minuto" : "minuti"}`;
};

// -----------------------------
// MATCH STATE
// -----------------------------

const entityMatchCount =
  Number(entityMatch.count ?? entityMatch.matches?.length ?? 0);

const projectMatchCount =
  Number(projectMatch.count ?? projectMatch.matches?.length ?? 0);

const entityIsAmbiguous =
  Boolean(entityMatch.isAmbiguous) || entityMatchCount > 1;

const projectIsAmbiguous =
  Boolean(projectMatch.isAmbiguous) || projectMatchCount > 1;

const isMeaningful = lowerText.length >= 3;

const suggestionState = {{ analysis_snapshot.value?.suggestion || {} }};
const projectSuggestion = suggestionState.project || {};
const entitySuggestion = suggestionState.entity || {};

// -----------------------------
// ACTION MAPPER
// -----------------------------

const getHintAction = (hintText) => {
  const value = String(hintText || "");

  if (value.includes("Più entità trovate")) {
    return "Scegli l’entità corretta nel campo Entità.";
  }

  if (value.includes("Più progetti trovati")) {
    return "Scegli il progetto corretto nel campo Progetto.";
  }

  if (value.includes("Definisci spesa o incasso")) {
    return "Controlla il campo Tipo evento.";
  }

  if (value.includes("Normalizzato:")) {
    return "Controlla che la durata interpretata sia corretta.";
  }

  if (value.includes("Durata ambigua")) {
    return "Specifica ore o minuti se vuoi salvare una durata analizzabile.";
  }

  return "Controlla i dati evento prima di confermare.";
};

const hints = [];

const pushHint = (text, color, actionOverride = null) => {
  hints.push({
    text,
    color,
    action: actionOverride || getHintAction(text)
  });
};

// -----------------------------
// AMBIGUITÀ MATCH
// -----------------------------

const availability = record =>
  record.status === "ACTIVE" ? "disponibile" :
  record.status === "INACTIVE" ? "inattivo" : "Stato da definire";

const showAlternatives = (title, records, field, blocking) => {
  const candidates = [...new Map(records.filter(r => r?.id).map(r => [r.id, r])).values()];
  if (!candidates.length) {
    if (blocking) pushHint(title, "#dc2626");
    return;
  }
  const active = candidates.filter(r => r.status === "ACTIVE");
  const ordered = [...active, ...candidates.filter(r => r.status !== "ACTIVE")];
  const shown = ordered.slice(0, 5);
  const names = shown.map(r => `${r.name} — ${availability(r)}`).join(" · ");
  const remaining = candidates.length - shown.length;
  const tail = remaining ? ` · altri: ${remaining}` : "";
  const action = active.length
    ? `Per usare una variante disponibile, scegli nel campo ${field}.`
    : "Nessuna di queste alternative è associabile. Verifica lo Stato nelle Anagrafiche.";
  pushHint(title, blocking ? "#dc2626" : "#6B7280", `${names}${tail}. ${action}`);
};

const showAssociationGuidance = ({ match, selectedId, ambiguous, field, ambiguityTitle, historicalId }) => {
  if (ambiguous && !selectedId) {
    showAlternatives(ambiguityTitle, match.matches || [], field, true);
    return;
  }
  const exact = match.singleMatch;
  if (exact && exact.status !== "ACTIVE" && exact.status !== "INACTIVE" &&
      !(selectedId === exact.id && historicalId === exact.id)) {
    const status = exact.status === "INACTIVE" ? "esiste, ma è inattivo" : "esiste, ma lo Stato non è definito";
    pushHint(`ℹ️ ${field}: ${exact.name} ${status}`, "#6B7280",
      `Non associabile a un nuovo evento. Scegli un’altra voce attiva nel campo ${field} oppure verifica lo Stato nelle Anagrafiche.`);
  }
  if (exact && (!selectedId || selectedId === exact.id)) {
    showAlternatives(`ℹ️ Varianti per ${exact.name}`, match.moreSpecificMatches || [], field, false);
  }
  if (!selectedId && !exact && match.prefixAlternatives?.length) {
    showAlternatives(`ℹ️ Progetti con nome simile al testo digitato`, match.prefixAlternatives, field, false);
  }
};

if (isMeaningful) {
  const historical = {{ edit_mode.data === true ? editing_event.data : null }};
  showAssociationGuidance({ match: entityMatch, selectedId: entityId, ambiguous: entityIsAmbiguous,
    field: "Entità", ambiguityTitle: "⚠️ Più entità trovate", historicalId: historical?.entity_id });
  showAssociationGuidance({ match: projectMatch, selectedId: projectId, ambiguous: projectIsAmbiguous,
    field: "Progetto", ambiguityTitle: "⚠️ Più progetti trovati", historicalId: historical?.project_id });
}

// -----------------------------
// G22 — MATCH PRESENT / USER OVERRIDE
// -----------------------------
// Warning mirato solo quando:
// - esiste una selezione attiva
// - l’input suggerisce una nuova associazione più specifica
// - la candidate nasce da create_suggestion_state
//
// Non usa moreSpecificMatches perché quello indica solo
// che nel DB esistono record più specifici,
// non che l’input corrente li stia richiedendo.

if (
  isMeaningful &&
  projectSuggestion.requiresUserOverride &&
  selectedProject &&
  projectSuggestion.candidateName
) {
  pushHint(
    "ℹ️ Associazione progetto da controllare",
    "#6B7280",
    `${selectedProject} selezionato · testo letto: ${projectSuggestion.candidateName}`
  );
}

if (
  isMeaningful &&
  entitySuggestion.requiresUserOverride &&
  selectedEntity &&
  entitySuggestion.candidateName
) {
  pushHint(
    "ℹ️ Associazione entità da controllare",
    "#6B7280",
    `${selectedEntity} selezionata · testo letto: ${entitySuggestion.candidateName}`
  );
}

// -----------------------------
// SPESA / INCASSO
// -----------------------------

if (!parsed.negated && parsedUnit === "euro" && selectType === "Evento") {
  pushHint("ℹ️ Definisci spesa o incasso", "#d97706");
}

// -----------------------------
// DURATA NORMALIZZATA / AMBIGUA
// -----------------------------

if (parsedUnit === "minuti" && parsedAmount && hasHourDurationInput) {
  const normalizedLabel = formatDurationMinutesIT(parsedAmount);

  if (normalizedLabel) {
    pushHint(`ℹ️ Normalizzato: ${normalizedLabel}`, "#6B7280");
  }
}

if (hasAmbiguousLongDuration && !parsedUnit) {
  pushHint(
    "⚠️ Durata ambigua: specifica ore/minuti per salvarla come tempo analizzabile",
    "#d97706"
  );
}

// -----------------------------
// STATUS
// -----------------------------

const hasHints = hints.length > 0;

const hasBlockingAmbiguity =
  (entityIsAmbiguous && !entityId) ||
  (projectIsAmbiguous && !projectId);

const hasWarning =
  hasBlockingAmbiguity ||
  hints.some(h => String(h.text || "").includes("⚠"));

let statusLabel = "OK";

if (hasBlockingAmbiguity) {
  statusLabel = "Verifica";
} else if (hasWarning) {
  statusLabel = "Attenzione";
}

let statusColor = "#059669";

if (hasBlockingAmbiguity || hasWarning) {
  statusColor = "#D97706";
}

let statusBg = "#ECFDF5";

if (hasBlockingAmbiguity || hasWarning) {
  statusBg = "#FEF3C7";
}

let dotColor = "#059669";

if (hasBlockingAmbiguity || hasWarning) {
  dotColor = "#D97706";
}

// -----------------------------
// ASSOCIAZIONI MANCANTI
// -----------------------------

const missingProject = !selectedProject;
const missingEntity = !selectedEntity;

let missingAssociationTitle = null;

if (missingProject && missingEntity) {
  missingAssociationTitle = "Manca un progetto e un’entità";
} else if (missingProject) {
  missingAssociationTitle = "Manca un progetto";
} else if (missingEntity) {
  missingAssociationTitle = "Manca un’entità";
}

const showMissingAssociationNotice =
  Boolean(missingAssociationTitle) &&
  !hasBlockingAmbiguity;

// -----------------------------
// OUTPUT READ-ONLY
// -----------------------------

return {
  m06:parsed,
  text,
  lowerText,

  parsedAmount,
  parsedUnit,

  selectedProject,
  selectedEntity,

  projectId,
  entityId,

  entityMatchCount,
  projectMatchCount,
  entityIsAmbiguous,
  projectIsAmbiguous,

  hasHourDurationInput,
  hasAmbiguousLongDuration,

  hints,
  hasHints,

  hasBlockingAmbiguity,
  hasWarning,

  statusLabel,
  statusColor,
  statusBg,
  dotColor,

  missingProject,
  missingEntity,
  missingAssociationTitle,
  showMissingAssociationNotice
};
````

<a id="m06-10"></a>

### `select1.value`

116 byte · SHA-256 `9de4d25e9a7283c73bdb600f7ef19070ed0a7c6274e7801ab518cd8267e949b2`

````javascript
{{ edit_mode.data === true ? editing_event.data?.type ?? null : analysis_snapshot.value?.parsed?.type ?? "Evento" }}
````

<a id="m06-11"></a>

### `sintesi.value`

10600 byte · SHA-256 `762e328a29a49a6f78f9d657deaef76270003f72d6082e84cdf2c34a3e804be8`

````javascript
{{
(() => {

  const text = input_raw.value?.trim() || "";


  const parsed = input_analysis_result.value?.m06 || {};
  const parsedAmount = parsed.amount || null;
  const parsedUnit = parsed.unit || null;
  const parsedDate = parsed.event_date || null;

  const projects = projects_list.data || [];
  const entities = entities_list.data || [];

  const projectId = select_project.value;
  const entityId = select_entity.value;

  const selectedProject = projects.find(p => p.id === projectId)?.name || null;
  const selectedEntity = entities.find(e => e.id === entityId)?.name || null;

  // -----------------------------
  // DATE
  // -----------------------------

  const formatDate = (dateStr) => {
    if (!dateStr) return null;
    const [y, m, d] = dateStr.split("-");
    const mesi = ["gen","feb","mar","apr","mag","giu","lug","ago","set","ott","nov","dic"];
    return `${parseInt(d)} ${mesi[parseInt(m)-1]} ${y}`;
  };

  const displayDate = formatDate(parsedDate);

  // -----------------------------
  const value = parsedAmount;
  const note = text;

  // DETECTION ENTITÀ / PROGETTI
  // -----------------------------

const detectedEntities =
  Array.isArray(analysis_snapshot.value?.entity?.matches)
    ? analysis_snapshot.value?.entity.matches
    : [];

const detectedProjects =
  Array.isArray(analysis_snapshot.value?.project?.matches)
    ? analysis_snapshot.value?.project.matches
    : [];

  const htmlCharacters = { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" };
  const escapeHtml = value =>
    String(value ?? "").replace(/[&<>"']/g, char => htmlCharacters[char]);

  // Applica l'evidenziazione solo a segmenti del testo originale.
  const escapeRegex = value => value.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
  let segments = [{ text: note, color: null }];
  const highlightName = (name, color) => {
    const parts = String(name || "").trim().split(/\s+/).filter(Boolean);
    if (!parts.length) return;
    const pattern = new RegExp(`\\b${parts.map(escapeRegex).join("\\s+")}\\b`, "gi");
    segments = segments.flatMap(segment => {
      if (segment.color) return [segment];
      const matches = [...segment.text.matchAll(pattern)];
      if (!matches.length) return [segment];
      const result = [];
      let offset = 0;
      for (const match of matches) {
        result.push({ text: segment.text.slice(offset, match.index), color: null });
        result.push({ text: match[0], color });
        offset = match.index + match[0].length;
      }
      result.push({ text: segment.text.slice(offset), color: null });
      return result;
    });
  };

  detectedProjects.forEach(p => highlightName(p.name, "#2563eb"));
  detectedEntities.forEach(e => highlightName(e.name, "#059669"));
  const styledNote = segments.map(({ text, color }) =>
    color ? `<span style="color:${color};font-weight:500;">${escapeHtml(text)}</span>` : escapeHtml(text)
  ).join("");
  const labelStyled = [styledNote].filter(Boolean).join(" • ");

// -----------------------------
// PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
// -----------------------------

const previewAnalysis = preview_analysis_state.value || {};

const hints = Array.isArray(previewAnalysis.hints)
  ? previewAnalysis.hints
  : [];

const hasHints =
  previewAnalysis.hasHints === true ||
  hints.length > 0;

const hasBlockingAmbiguity =
  previewAnalysis.hasBlockingAmbiguity === true;

const hasWarning =
  previewAnalysis.hasWarning === true;

// Badge derived below from canonical readiness and current inline choices.

const missingAssociationTitle =
  previewAnalysis.missingAssociationTitle || null;

const showMissingAssociationNotice =
  previewAnalysis.showMissingAssociationNotice === true;

// -----------------------------
// OUTPUT HINT / VERIFICATION CARD
// -----------------------------

const verificationOutput = hints
  .map((h, index) => {
    const isLast = index === hints.length - 1;

    const hintText = String(h.text || "");
    const hintColor = String(h.color || "#6B7280");
    const hintAction = String(
      h.action || "Controlla i dati evento prima di confermare."
    );

    return `<div style="padding:${index === 0 ? "0 0 8px 0" : "8px 0"};${!isLast ? "border-bottom:1px solid #F3F4F6;" : ""}"><div style="color:${hintColor};font-size:13px;font-weight:500;line-height:1.35;">${escapeHtml(hintText)}</div><div style="color:#6B7280;font-size:12px;line-height:1.35;margin-top:2px;">${escapeHtml(hintAction)}</div></div>`;
  })
  .join("");

// -----------------------------
// OUTPUT — PREVIEW CARD UX STRUCTURED BASE
// -----------------------------

const typeLabel = escapeHtml(parsed.type ?? "—");
const dateLabel = displayDate || "—";
const [whole,fraction=""]=String(parsedAmount??"").split(".");
const amountLabel = parsedAmount==null ? "—" : escapeHtml(parsedUnit==="euro" ? whole+","+fraction.replace(/0+$/,"").padEnd(2,"0")+" €" : parsedAmount+" "+(parsedUnit??""));

const valueRowLabel =
  parsedUnit === "euro"
    ? "Importo"
    : parsedUnit === "ore" || parsedUnit === "minuti"
      ? "Durata"
      : value
        ? "Valore"
        : "Valore";

const valueRowIcon =
  parsedUnit === "euro"
    ? "€"
    : parsedUnit === "ore" || parsedUnit === "minuti"
      ? "⏱️"
      : "🔢";

const inlineAssociation = input_analysis_result.value?.association || {};
const currentChoice = (layer, value) => {
  const entry = inlineAssociation[layer];
  if (!entry?.requiresDecision || typeof value !== "string" || !value) return null;
  return value === entry.choiceValues?.link ? "link" : value === entry.choiceValues?.skip ? "skip" : null;
};
const missingRequiredChoices = ["project", "entity"].filter(layer => {
  const entry = inlineAssociation[layer];
  const value = layer === "project" ? select_inline_inactive_project.value : select_inline_inactive_entity.value;
  return entry?.requiresDecision && !currentChoice(layer, value);
});
const t2Incomplete = t2_form.value?.invalid === true;
const canConfirmPresentation = !t2Incomplete && input_analysis_result.value?.readiness?.canConfirm === true &&
  !confirm_event.isFetching && missingRequiredChoices.length === 0;
const statusLabel = missingRequiredChoices.length || t2Incomplete ? "Da completare"
  : !canConfirmPresentation || hasHints || hasBlockingAmbiguity || hasWarning ? "Da verificare" : "OK";
const statusColor = statusLabel === "OK" ? "#059669" : "#9c6500";
const statusBg = statusLabel === "OK" ? "#ecfdf5" : "#fffbeb";
const dotColor = statusColor;
const confirmationHelp = missingRequiredChoices.length
  ? "Scegli Collega o Non collegare per ogni associazione richiesta."
  : t2Incomplete ? "Scegli un’operazione o mantieni il collegamento attuale."
  : confirm_event.isFetching ? "Conferma in corso…"
  : !input_analysis_result.value?.readiness?.canConfirm ? "Controlla i dati indicati prima di confermare."
  : "";
const associationLabel = (layer, selectedName, value, color) => {
  const entry = inlineAssociation[layer];
  if (!entry?.requiresDecision) return selectedName
    ? `<span style="color:${color};font-weight:500;">${escapeHtml(selectedName)}</span>` : "—";
  const choice = currentChoice(layer,value);
  if (choice === "skip") return "Non collegato";
  return `${escapeHtml(entry.candidateName || "")} · ${choice === "link" ? "da collegare" : "scelta richiesta"}`;
};
const projectLabel = associationLabel("project",selectedProject,select_inline_inactive_project.value,"#64748B");
const entityLabel = associationLabel("entity",selectedEntity,select_inline_inactive_entity.value,"#059669");

// -----------------------------
// NOTICE ASSOCIAZIONI MANCANTI
// -----------------------------

const canUseAssociationSuggestions =
  input_analysis_result.value?.readiness?.canShowAssociationSuggestions === true;

const missingAssociationHelpText = canUseAssociationSuggestions
  ? "Puoi selezionare i dati nei campi sotto o usare i suggerimenti."
  : "Puoi selezionare i dati nei campi sotto.";

const missingInlineProject = !inlineAssociation.project?.selectedId && !inlineAssociation.project?.requiresDecision;
const missingInlineEntity = !inlineAssociation.entity?.selectedId && !inlineAssociation.entity?.requiresDecision;
const inlineMissingTitle = missingInlineProject && missingInlineEntity ? "Manca un progetto e un’entità"
  : missingInlineProject ? "Manca un progetto" : missingInlineEntity ? "Manca un’entità" : null;
const missingAssociationNotice = confirmationHelp
  ? `<div style="margin-top:8px;color:#9c6500;font-size:12px;line-height:1.4;">${escapeHtml(confirmationHelp)}</div>`
  : "";

const row = (icon, label, val, action = "") =>
  `<div style="display:grid;grid-template-columns:24px 82px 1fr 52px;align-items:center;column-gap:4px;min-height:26px;font-size:13px;line-height:1.35;"><div style="font-size:13px;text-align:center;">${icon}</div><div style="color:#64748B;">${label}</div><div style="color:#111827;">${val}</div><div style="color:#64748B;font-size:11px;text-align:right;font-weight:500;white-space:nowrap;">${action}</div></div>`;

const verificationCard = hasHints
  ? `<div style="border:1px solid #FDE68A;border-radius:10px;background:#FFFBEB;padding:12px;margin-bottom:10px;"><div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:8px;"><div style="font-weight:600;font-size:13px;color:#111827;">Da verificare</div><div style="font-size:11px;font-weight:600;color:#B45309;background:#FEF3C7;border-radius:6px;padding:2px 6px;">Controlla</div></div><div>${verificationOutput}</div></div>`
  : "";

return `<div><div><div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;"><div style="font-weight:600;font-size:13px;color:#111827;"><span style="color:${dotColor};">●</span> Sintesi</div><div style="font-size:11px;font-weight:600;color:${statusColor};background:${statusBg};border-radius:6px;padding:2px 6px;">${statusLabel}</div></div><div style="font-size:13px;color:#111827;line-height:1.45;margin-bottom:6px;overflow-wrap:anywhere;">${labelStyled || "—"}</div><div style="border-top:1px solid #F3F4F6;padding-top:8px;">${row("🏷️", "Tipo", typeLabel)}${row("📅", "Data", dateLabel)}${row(valueRowIcon, valueRowLabel, amountLabel)}${row("📁", "Progetto", projectLabel)}${row("👤", "Entità", entityLabel)}${t2_form.value?.summary ? row("🔗", "Correlazione", escapeHtml(t2_form.value.summary)) : ""}</div>${parsed.notice ? `<div style="color:#92400e;margin-top:8px">${escapeHtml(parsed.notice)}</div>` : ""}${missingAssociationNotice}</div>${verificationCard}</div>`;

})()
  }}
````

<a id="m06-12"></a>

### `update_written.body`

65 byte · SHA-256 `9cf8b103fe52dfc4cc2d8ea22dfad320a0f31b00a93684dd07c7e6a759616f44`

````javascript
{{ JSON.stringify({
  event_id: id,
  new_status: "WRITTEN"
}) }}
````

<a id="m06-13"></a>

### `update_written.query`

23 byte · SHA-256 `9fa11881d63c438c23a4a72555a49bc8451da119034e0e24f7157b02acf7cbbd`

````text
rpc/update_event_status
````

<a id="m06-14"></a>

### `verify_entities_m06.query`

64 byte · SHA-256 `0a625256cba009d6d6f2e4e81ccb0c2c302ad3881bb0d160146833748440c02c`

````text
/entities?select=id,name,type,status,parent_entity_id&order=name
````

<a id="m06-15"></a>

### `verify_projects_m06.query`

65 byte · SHA-256 `d5913532560fb67f141f5fe87cda97c2b8b8da0fa76a24c9c1ca334225474e37`

````text
/projects?select=id,name,type,status,parent_project_id&order=name
````

## Draft Classic M05/T3

**Snapshot M05/T3.** **Configurazione rilevata.** Logos `18ea4684-29de-11f1-b868-0b05f2d402b2`, page1, main, Latest, production. Apply e Verify della Draft acquisiti come PASS. Nessun Publish attestato. L’export integrale `Logos (63).json` contiene 278 oggetti plugin, page.id `530323101`, updatedAt `2026-12-12T05:57:06.108Z`, 884.624 byte, SHA-256 `5837a33a40381375fd1460545eaa9083eccddc5cc0f7b986f5bc9e00c89bf37d`. Il timestamp identifica la configurazione, non il collaudo. `530284389` identifica la preimage della patch post-commit (export 62). Gli export 58 e 60 coincidono e documentano la base post-R02 prima di T3.

### Query della Draft T3

Le cinque query PostgreSQL sono associate a `supabase_pg_t2` (`5f30c0db-ffe3-404c-b5ea-1ca6cbea3802`, login `logos_retool_t2`). Le due GET usano `supabase_api_secure_test` (`8630d849-f250-4840-a005-47810223f6ea`). Tutte e sette sono manuali, senza avvio al caricamento o al cambio modello, con cache e transformer disattivati e timeout 10.000 ms. Notifiche native successo ed errore abilitate sulle cinque SQL e disabilitate sulle due GET. I seguenti valori provengono dalle proprietà query e _additionalScope dei plugin nell’export 63.

#### t3_role_catalog

Parametri t3_scope.

```sql
SELECT code, label FROM logos_t3.role_catalog({{ t3_scope }}::text);
```

#### t3_read_roles

Parametri t3_scope, t3_parent_id.

```sql
SELECT entity_id, role_code, role_label, enabled, valid_from, valid_to
FROM logos_t3.read_roles({{ t3_scope }}::text, {{ t3_parent_id }}::uuid);
```

#### t3_save_event

Parametri t3_event_id, t3_expected_event, t3_event, t3_open_operation, t3_expected_pairs, t3_desired_pairs, t3_operation_pairs.

```sql
SELECT event_id, operation_id, roles FROM logos_t3.save_event(
  {{ t3_event_id }}::uuid, {{ t3_expected_event }}::jsonb, {{ t3_event }}::jsonb,
  {{ t3_open_operation }}::boolean, {{ t3_expected_pairs }}::jsonb,
  {{ t3_desired_pairs }}::jsonb, {{ t3_operation_pairs }}::jsonb
);
```

#### t3_set_operation_roles

Parametri t3_parent_id, t3_expected_pairs, t3_desired_pairs.

```sql
SELECT logos_t3.set_operation_roles(
  {{ t3_parent_id }}::uuid, {{ t3_expected_pairs }}::jsonb, {{ t3_desired_pairs }}::jsonb
) AS changed;
```

#### t3_set_project_roles

Parametri t3_parent_id, t3_expected_pairs, t3_desired_pairs.

```sql
SELECT logos_t3.set_project_roles(
  {{ t3_parent_id }}::uuid, {{ t3_expected_pairs }}::jsonb, {{ t3_desired_pairs }}::jsonb
) AS changed;
```

#### t3_read_event_exact

Parametri t2_event_id.

```text
events?select=id,reference_id,raw_input,type,amount,t3_amount_exact:amount::text,unit,event_date,project_id,entity_id,updated_at,status&id=eq.{{ t2_event_id }}
```

#### t3_terminal_events

Parametri t3_offset.

```text
events?select=id,reference_id,raw_input,type,event_date,status&status=in.(WRITTEN,ERROR)&order=created_at.desc.nullslast,id.asc&limit=51&offset={{ t3_offset }}
```

Il catalogo restituisce i ruoli abilitati per ambito. La lettura delle partecipazioni include storico e ruoli disabilitati. Gli insiemi sono array JSON di coppie `entity_id` e `role_code`. I setter confrontano atteso e desiderato. Il comando evita l’invio se coincidono, richiede changed vero per la mutazione e rilegge l’insieme corrente e il genitore tramite `t2_read_operation` o `projects_list`. In caso incerto conserva la richiesta per verifica. Il [coordinatore Event](03_LOGOS_Event_Lifecycle.md#salvataggio-event-con-partecipazioni) applica il contratto di `save_event`, con controllo dell’importo esatto e rilettura degli ambiti coinvolti. L’archivio richiede 51 righe per pagina da 50, ordina per creazione decrescente con null in fondo e UUID crescente, elimina duplicati per UUID e ricontrolla stato e riferimento del dettaglio.

### Stato e comandi nativi T3

**Snapshot M05/T3.** I [quattro pannelli in pagina](04_LOGOS_Retool_Architecture.md#partecipazioni-nella-draft) condividono la proiezione `t3_roles_view`. `t3_roles_state` parte da null, `t3_event_resolution` da un oggetto vuoto. Il Click di `button_input_confirm` delega begin a `confirm_event`. La presenza della chiave di risoluzione blocca l’invio anche dopo riscontro, fino all’uscita dal modulo. `t3_reconcile_event` delega check_event. Il corpo del coordinatore è nel [Lifecycle](03_LOGOS_Event_Lifecycle.md#sorgente-corrente-di-confirm_event).

Il [registro del cablaggio](#cablaggio-corrente-t3) integra questi sorgenti con i comandi dei pannelli, gli handler modificati e le condizioni Disabled per contesto.

<details><summary>button_input_confirm.disabled</summary>

SHA-256 <code>4c9fa9aaf1ebcec35a43deb6551fb265c1e4e388627355d214501a9495c812c9</code> (senza LF finale).

```js
{{ Object.hasOwn(t3_event_resolution.value || {}, (edit_mode.data === true ? "event:" + editing_event.data?.id : "new")) || t2_form.value?.invalid === true || !input_analysis_result.value?.readiness?.canConfirm || confirm_event.isFetching || ["project", "entity"].some(layer => { const entry = input_analysis_result.value?.association?.[layer]; const value = layer === "project" ? select_inline_inactive_project.value : select_inline_inactive_entity.value; return entry?.requiresDecision && ![entry.choiceValues?.link, entry.choiceValues?.skip].some(token => typeof token === "string" && token.length > 0 && token === value); }) }}
```

</details>

<details><summary>t3_roles_action.query</summary>

SHA-256 <code>4ae92022daf5f3eaa65ee0449b0a8442a6b10b3d620187029b1429b4bd860d38</code> (LF finale).

```js
const t3Uuid = value => typeof value === "string" && /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);
const t3RoleCode = value => typeof value === "string" && /^[a-z][a-z0-9_]*$/.test(value);
const t3PairKey = pair => `${pair.entity_id}|${pair.role_code}`;

const t3Rows = (result, columns) => {
  const data = result && Object.keys(result).length === 1 && Object.hasOwn(result, "data") ? result.data : result;
  if (Array.isArray(data) && data.every(row => row && columns.every(key => Object.hasOwn(row, key)))) return data;
  if (data && typeof data === "object" && !Array.isArray(data) &&
      columns.every(key => Array.isArray(data[key]) && data[key].length === data[columns[0]].length)) {
    return data[columns[0]].map((_, index) => Object.fromEntries(columns.map(key => [key, data[key][index]])));
  }
  throw new Error("Risposta partecipazioni non valida");
};

const t3ExactlyOne = (result, columns) => {
  const rows = t3Rows(result, columns);
  if (rows.length !== 1) throw new Error("Attesa una sola riga");
  return rows[0];
};

const t3Pairs = value => {
  const input = typeof value === "string" ? JSON.parse(value) : value;
  if (!Array.isArray(input)) throw new Error("Elenco partecipazioni non valido");
  const pairs = input.map(row => {
    if (!t3Uuid(row?.entity_id) || !t3RoleCode(row?.role_code)) throw new Error("Coppia entità/ruolo non valida");
    return {entity_id:row.entity_id.toLowerCase(), role_code:row.role_code};
  });
  const keys = pairs.map(t3PairKey);
  if (new Set(keys).size !== keys.length) throw new Error("Partecipazione duplicata");
  return pairs;
};

const t3PairsKey = value => JSON.stringify(t3Pairs(value).map(t3PairKey).sort());

const t3RoleRows = result => {
  const rows = t3Rows(result, ["entity_id","role_code","role_label","enabled","valid_from","valid_to"]);
  const dateOK = value => value === null || (typeof value === "string" && Number.isFinite(Date.parse(value)));
  if (rows.some(row => !t3Uuid(row.entity_id) || !t3RoleCode(row.role_code) ||
      typeof row.role_label !== "string" || typeof row.enabled !== "boolean" ||
      !dateOK(row.valid_from) || !dateOK(row.valid_to) ||
      (row.valid_to !== null && (row.valid_from === null || Date.parse(row.valid_to) < Date.parse(row.valid_from))))) {
    throw new Error("Storico partecipazioni non valido");
  }
  t3Pairs(rows.filter(row => row.valid_to === null));
  return rows;
};

const t3Call = (query, additionalScope) => new Promise((resolve, reject) => {
  Promise.resolve(query.trigger({additionalScope,onSuccess:resolve,onFailure:reject})).catch(reject);
});

const t3Rejection = (error, depth = 0) => {
  if (depth > 4 || error == null) return false;
  const states = ["22023","23503","23505","23514","42501","55P03","P0001"];
  const messages = ["operation participations require opening","event missing or no longer NEW","event snapshot changed",
    "parent not found","participation snapshot changed","role does not exist in scope","role disabled for new assignments",
    "participations busy","duplicate participation pair","invalid participation pair"];
  if (typeof error === "string") {
    if (messages.includes(error.trim())) return true;
    try { return t3Rejection(JSON.parse(error),depth+1); } catch { return false; }
  }
  if (typeof error !== "object") return false;
  return [error.code,error.sqlstate,error.sqlState].some(code => states.includes(code)) ||
    [error.message,error.error,error.data,error.response,error.cause].some(value => t3Rejection(value,depth+1));
};

const t3LoadRoles = async (scope, id) => {
  if (!["event","operation","project"].includes(scope) || !t3Uuid(id)) throw new Error("Contesto partecipazioni non valido");
  return t3RoleRows(await t3Call(t3_read_roles,{t3_scope:scope,t3_parent_id:id}));
};

const t3CurrentPairs = rows => t3Pairs(rows.filter(row => row.valid_to === null));
const t3ComposerKey = () => edit_mode.data === true ? editing_event.data?.id : "new";
const t3Opening = () => window.__logosT2Draft?.key === t3ComposerKey() && window.__logosT2Draft?.mode === "new";
const t3ExistingOperation = () => {
  const draft = window.__logosT2Draft?.key === t3ComposerKey() ? window.__logosT2Draft : null;
  return draft?.mode === "existing" ? (draft.loading ? null : draft.selectedId) :
    !draft || draft.mode === "keep" ? (edit_mode.data === true ? editing_event.data?.reference_id : null) : null;
};

const jsonNumber = /^(-?)(0|[1-9]\d*)(?:\.(\d+))?(?:[eE]([+-]?\d+))?$/;

function exactAmountLiteral(amount) {
  if (amount === null) return "null";
  if (typeof amount === "number" && !Number.isFinite(amount)) throw new TypeError("Importo non finito");
  if (typeof amount !== "number" && typeof amount !== "string") throw new TypeError("Tipo importo non valido");
  const literal = String(amount);
  if (!jsonNumber.test(literal)) throw new TypeError("Importo PostgreSQL non valido");
  return literal;
}

function canonicalAmount(amount) {
  if (amount === null) return null;
  const [, sign, integer, fraction = "", exponent = "0"] = exactAmountLiteral(amount).match(jsonNumber);
  const nonZero = (integer + fraction).replace(/^0+/, "");
  if (!nonZero) return "0";
  const digits = nonZero.replace(/0+$/, "");
  const power = BigInt(exponent) - BigInt(fraction.length) + BigInt(nonZero.length - digits.length);
  return `${sign}${digits}e${power}`;
}

function encodeEventForPostgres(event) {
  const {raw_input, type, amount, unit, event_date, project_id, entity_id, reference_id} = event;
  const otherFields = {raw_input, type, unit, event_date, project_id, entity_id, reference_id};
  if (Object.values(otherFields).some(value => value !== null && typeof value !== "string")) {
    throw new TypeError("Snapshot evento incompleto");
  }
  // The text projection of a persisted numeric stays a JSON number on the wire.
  return JSON.stringify(otherFields).slice(0, -1) + ',"amount":' + exactAmountLiteral(amount) + '}';
}

const t3EventKeys = ["raw_input","type","amount","unit","event_date","project_id","entity_id","reference_id"];
const t3RestEventKeys = ["id","status","updated_at","t3_amount_exact",...t3EventKeys];

const t3EventFields = (source, amount) => {
  if (!source || t3EventKeys.some(key => !Object.hasOwn(source, key))) throw new Error("Snapshot evento incompleto");
  const fields = Object.fromEntries(t3EventKeys.map(key => [key, source[key]]));
  fields.amount = amount;
  exactAmountLiteral(fields.amount);
  for (const key of ["project_id","entity_id","reference_id"]) {
    if (fields[key] !== null && !t3Uuid(fields[key])) throw new Error("Identità evento non valida");
    if (fields[key] !== null) fields[key] = fields[key].toLowerCase();
  }
  for (const key of ["raw_input","type","unit","event_date"]) {
    if (fields[key] !== null && typeof fields[key] !== "string") throw new Error("Tipo campo evento non valido");
  }
  if (fields.event_date !== null && !/^\d{4}-\d{2}-\d{2}$/.test(fields.event_date)) throw new Error("Data evento non valida");
  return fields;
};

const t3PersistedEvent = row => {
  if (!row || !Object.hasOwn(row, "t3_amount_exact") ||
      (row.t3_amount_exact !== null && typeof row.t3_amount_exact !== "string") ||
      (row.amount === null) !== (row.t3_amount_exact === null)) throw new Error("Importo esatto non disponibile");
  return t3EventFields(row, row.t3_amount_exact);
};

const t3EventKey = fields => JSON.stringify(t3EventKeys.map(key => key === "amount" ? canonicalAmount(fields.amount) : fields[key]));

const t3ReconcileOpeningSnapshot = (original, fresh) => {
  if (!Object.hasOwn(original,"updated_at") || fresh.updated_at !== original.updated_at || fresh.status !== "NEW") {
    throw new Error("Lo snapshot dell’evento è cambiato");
  }
  const exact = t3PersistedEvent(fresh);
  const observed = t3EventFields(original,exact.amount);
  const amountMatches = original.amount === null ? exact.amount === null : exact.amount !== null &&
    (typeof original.amount === "string" ? canonicalAmount(original.amount) === canonicalAmount(exact.amount) :
      Number(exact.amount) === original.amount);
  if (!amountMatches || t3EventKey(observed) !== t3EventKey(exact)) throw new Error("I campi dell’evento sono cambiati");
  return exact;
};

const t3ReadEvent = async id => {
  if (!t3Uuid(id)) throw new Error("ID evento non disponibile");
  const row = t3ExactlyOne(await t3Call(t3_read_event_exact,{t2_event_id:id}), t3RestEventKeys);
  if (row.id !== id || !["NEW","WRITTEN","ERROR"].includes(row.status)) throw new Error("Identità evento cambiata");
  return row;
};

const t3VerifySavedEvent = async record => {
  if (!t3Uuid(record.id)) throw new Error("ID evento da riconciliare separatamente");
  const [event, roles] = await Promise.all([t3ReadEvent(record.id),t3LoadRoles("event",record.id)]);
  const reference = record.open ? (record.operationId || event.reference_id) : record.fields.reference_id;
  if (record.open && (!t3Uuid(reference) || reference === record.beforeReference || reference === event.id)) {
    throw new Error("Riferimento Operation non riconciliato");
  }
  if (event.status !== "NEW" || t3EventKey(t3PersistedEvent(event)) !== t3EventKey({...record.fields,reference_id:reference}) ||
      t3PairsKey(t3CurrentPairs(roles)) !== t3PairsKey(record.desired)) throw new Error("Evento o ruoli non riconciliati");
  if (record.open) {
    const operation = t3ExactlyOne(await t3Call(t2_read_operation,{t2_operation_id:reference}),["id"]);
    if (operation.id !== reference || operation.id === event.id) throw new Error("Operazione non riconciliata");
    if (record.openPairs !== null && t3PairsKey(t3CurrentPairs(await t3LoadRoles("operation",reference))) !== t3PairsKey(record.openPairs)) {
      throw new Error("Ruoli Operation non riconciliati");
    }
  }
  return event;
};

const t3SaveKey = key => key === "new" ? "new" : `event:${key}`;

const notifyT3 = (description, notificationType = "warning") => utils.showNotification({title:"Partecipazioni",description,notificationType});
const publishT3 = async panel => {
  window.__logosT3Panel = panel;
  await t3_roles_state.setValue(panel);
};
const panel = window.__logosT3Panel;
const view = () => ui_state.value?.view;
const actionT3 = t3_action;
const isComposition = kind => kind === "event" || kind === "opening";
const panelIdentity = item => JSON.stringify([item.view,item.kind,item.scope ?? null,item.id ?? null,item.key ?? null]);
const activeT3 = item => {
  if (!item || view() !== item.view) return false;
  if (isComposition(item.kind)) return t3ComposerKey() === item.key && (item.kind !== "opening" || t3Opening());
  if (item.kind === "project") return table_projects_anag.selectedRow?.id === item.id;
  if (item.kind === "linked") return t3ComposerKey() === item.key && t3ExistingOperation() === item.id;
  return true;
};
const pendingSaved = (scope, id) => window.__logosT3SavedPending?.[`${scope}:${id}`];
const editPairRead = ctx => ctx.id ? t3LoadRoles(ctx.scope,ctx.id) : Promise.resolve([]);
const panelTokenMatches = expected => window.__logosT3Panel === expected && activeT3(expected);
const resetPickers = async () => {
  await Promise.all([
    participation_event_entity,
    participation_event_role,
    participation_operation_entity,
    participation_operation_role,
    participation_project_entity,
    participation_project_role,
    participation_archive_entity,
    participation_archive_role
  ].map(picker => picker.clearValue()));
};
const readCatalogue = async scope => {
  const rows = t3Rows(await t3Call(t3_role_catalog,{t3_scope:scope}),["code","label"]);
  const codes = rows.map(row => row.code);
  if (rows.some(row => !t3RoleCode(row.code) || typeof row.label !== "string") || new Set(codes).size !== codes.length) {
    throw new Error("Catalogo ruoli non valido");
  }
  return rows;
};

const storeComposition = current => {
  if (!isComposition(current.kind)) return;
  const previous = window.__logosT3Compose?.key === current.key ? window.__logosT3Compose : {key:current.key};
  window.__logosT3Compose = {...previous,[current.kind]:{
    scope:current.scope,ready:current.ready,expected:current.expected,desired:current.desired,
    rows:current.rows,catalogue:current.catalogue
  }};
};

const openRoles = async ctx => {
  if (!activeT3(ctx) || (ctx.id !== null && !t3Uuid(ctx.id))) return;
  if (panel?.ready && !panel.loading && ['kind','scope','view','id','key'].every(k => panel[k] === ctx[k])) {
    return publishT3({...panel,expanded:true});
  }
  const saved = isComposition(ctx.kind) && window.__logosT3Compose?.key === ctx.key ? window.__logosT3Compose[ctx.kind] : null;
  if (saved?.ready) {
    const restored = {...ctx,...saved,loading:false,message:""};
    await publishT3(restored);
    if (panelTokenMatches(restored)) {
      await resetPickers();
    }
    return;
  }
  const unresolved = pendingSaved(ctx.scope,ctx.id);
  const waiting = {...ctx,ready:false,loading:true,rows:[],catalogue:[],expected:[],desired:[],message:"Caricamento…"};
  await publishT3(waiting);
  if (!panelTokenMatches(waiting)) return;
  await resetPickers();
  if (!panelTokenMatches(waiting)) return;
  try {
    if (ctx.kind === "terminal") {
      const event = await t3ReadEvent(ctx.id);
      if (!["WRITTEN","ERROR"].includes(event.status) || event.reference_id !== ctx.reference) throw new Error("Evento terminale cambiato");
    }
    if (ctx.scope === "operation" && ctx.id) {
      const operation = t3ExactlyOne(await t3Call(t2_read_operation,{t2_operation_id:ctx.id}),["id"]);
      if (operation.id !== ctx.id) throw new Error("Operation non verificata");
    }
    if (!panelTokenMatches(waiting)) return;
    const [rows,catalogue] = await Promise.all([editPairRead(ctx),ctx.readOnly ? [] : readCatalogue(ctx.scope)]);
    if (!panelTokenMatches(waiting)) return;
    const original = t3CurrentPairs(rows);
    const ready = {...waiting,ready:true,loading:false,rows,catalogue,expected:unresolved?.expected || original,
      desired:unresolved?.desired || original,unresolved:Boolean(unresolved),message:unresolved ? "Esito da verificare." : ""};
    storeComposition(ready);
    await publishT3(ready);
  } catch {
    if (panelTokenMatches(waiting)) await publishT3({...waiting,loading:false,message:"Dati indisponibili. Chiudi e riapri la sezione per rileggere."});
  }
};

const listTerminals = async old => {
  const starting = old || {kind:"terminal_list",view:"events",items:[],offset:0,more:true};
  if (!activeT3(starting) || !starting.more || starting.loading) return;
  const waiting = {...starting,loading:true,message:"Caricamento…"};
  await publishT3(waiting);
  if (!panelTokenMatches(waiting)) return;
  try {
    const response = await t3Call(t3_terminal_events,{t3_offset:starting.offset});
    if (!panelTokenMatches(waiting)) return;
    const page = t3Rows(response,["id","status","reference_id","raw_input","event_date"]);
    if (page.length > 51 || page.some(row => !t3Uuid(row.id) || !["WRITTEN","ERROR"].includes(row.status) ||
        (row.reference_id !== null && !t3Uuid(row.reference_id)))) throw new Error("Elenco terminali non valido");
    const byId = new Map(starting.items.map(item => [item.id,item]));
    for (const row of page.slice(0,50)) {
      const title = String(row.raw_input || "Evento").replace(/\s+/g," ").slice(0,90);
      byId.set(row.id,{id:row.id,status:row.status,reference:row.reference_id,label:`${title} · ${row.event_date || ""} · ${row.status}`});
    }
    await publishT3({...waiting,loading:false,items:[...byId.values()],offset:starting.offset+50,more:page.length>50,
      message:byId.size ? "" : "Nessun evento concluso."});
  } catch {
    if (panelTokenMatches(waiting)) await publishT3({...starting,loading:false,message:"Elenco indisponibile."});
  }
};

if (actionT3 === "close") {
  if (!activeT3(panel) || panel.loading || window.__logosT3PanelWrite || window.__logosEventConfirmPending) return;
  return publishT3({...panel,expanded:false});
}
if (window.__logosEventConfirmPending || window.__logosT3PanelWrite) return;
if (view() === "home" && actionT3 !== "check_event" && window.__logosT3EventPending?.[t3SaveKey(t3ComposerKey())]) {
  return notifyT3("Verifica l’esito dell’evento prima di cambiare altre partecipazioni.");
}

if (actionT3 === "open_event" || actionT3 === "open_opening") {
  const kind = actionT3 === "open_event" ? "event" : "opening";
  const key = t3ComposerKey();
  if (view() !== "home" || !input_analysis_result.value?.mode?.effectiveIsInputFlow || !key ||
      (key !== "new" && (!t3Uuid(key) || editing_event.data?.status !== "NEW")) || (kind === "opening" && !t3Opening())) return;
  return openRoles({view:"home",kind,key,scope:kind === "event" ? "event" : "operation",id:kind === "event" && key !== "new" ? key : null});
}
if (actionT3 === "open_project") {
  const id = table_projects_anag.selectedRow?.id;
  if (view() === "anagrafiche" && t3Uuid(id)) return openRoles({view:"anagrafiche",kind:"project",scope:"project",id});
  return;
}
if (actionT3 === "open_linked") {
  const id = t3ExistingOperation();
  if (view() === "home" && t3Uuid(id)) return openRoles({view:"home",kind:"linked",key:t3ComposerKey(),scope:"operation",id});
  return;
}
if (actionT3 === "check_event") {
  const key = t3SaveKey(t3ComposerKey());
  const record = window.__logosT3EventPending?.[key];
  if (view() !== "home" || !record || window.__logosT3EventCheck) return;
  window.__logosT3EventCheck = true;
  try {
    if (!t3Uuid(record.id)) {
      notifyT3("ID evento assente. Serve una verifica indipendente prima di proseguire. L’input è conservato.");
      return;
    }
    await t3VerifySavedEvent(record);
    await events_new.trigger();
    // Keep this form locked. Returning to the list removes any stale draft of this event.
    window.__logosT3EventPending[key] = {...record,verified:true};
    await t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
    notifyT3("Salvataggio riscontrato. Chiudi il modulo e controlla la lista eventi.","success");
  } catch {
    notifyT3("Esito ancora da verificare. Conserva l’evento e le selezioni.");
  } finally {
    window.__logosT3EventCheck = false;
  }
  return;
}
if (actionT3 === "open_terminals" && view() === "events") {
  if (panel?.kind === "terminal_list") {
    return publishT3({...panel,expanded:true});
  }
  return listTerminals(null);
}
if (!activeT3(panel) || panel.expanded === false) return;
if (actionT3 === "toggle_history") return publishT3({...panel,historyOpen:panel.historyOpen !== true});
if (actionT3 === "more" && panel.kind === "terminal_list") return listTerminals(panel);
if (actionT3 === "pick_terminal" && panel.kind === "terminal_list" && !panel.loading) {
  const row = panel.items.find(item => item.id === t3_choice);
  if (row) return openRoles({kind:"terminal",view:"events",scope:"event",id:row.id,reference:row.reference,readOnly:true,terminalList:panel});
  return;
}
if (actionT3 === "open_terminal_operation" && panel.kind === "terminal" && panel.ready && t3Uuid(panel.reference)) {
  return openRoles({kind:"terminal_operation",view:"events",scope:"operation",id:panel.reference,terminalList:panel.terminalList});
}
if (actionT3 === "back_terminals" && panel.terminalList) {
  await participation_archive_terminal.clearValue();
  return publishT3({...panel.terminalList,expanded:true});
}
if (!panel.ready || panel.loading || panel.readOnly) return;

if (actionT3 === "add" || actionT3 === "remove") {
  if (panel.unresolved || t3_choice?.panel !== panelIdentity(panel)) return;
  let next = panel.desired;
  if (actionT3 === "add") {
    const candidate = {entity_id:t3_choice.entityId,role_code:t3_choice.roleCode};
    if (!t3Uuid(candidate.entity_id) || !panel.catalogue.some(role => role.code === candidate.role_code) ||
        !(entities_list.data || []).some(row => row.id === candidate.entity_id)) return notifyT3("Scegli un’entità e un ruolo disponibile.");
    if (next.some(pair => t3PairKey(pair) === t3PairKey(candidate))) return notifyT3("Questa coppia è già presente.");
    next = t3Pairs([...next,candidate]);
  } else {
    if (!next.some(pair => t3PairKey(pair) === t3_choice.pairKey)) return;
    next = next.filter(pair => t3PairKey(pair) !== t3_choice.pairKey);
  }
  const changed = {...panel,desired:next,message:""};
  storeComposition(changed);
  return publishT3(changed);
}

if (isComposition(panel.kind) || (!panel.unresolved && actionT3 !== "save") || (panel.unresolved && actionT3 !== "check_saved")) return;
if (!t3Uuid(panel.id)) return;
const key = `${panel.scope}:${panel.id}`;
const record = pendingSaved(panel.scope,panel.id) || {expected:t3Pairs(panel.expected),desired:t3Pairs(panel.desired)};
if (actionT3 === "save" && t3PairsKey(record.expected) === t3PairsKey(record.desired)) return;
const waiting = {...panel,loading:true,message:actionT3 === "save" ? "Salvataggio…" : "Verifica…"};
window.__logosT3PanelWrite = true;
let invoked = false;
let writeReturned = false;
try {
  await publishT3(waiting);
  if (!panelTokenMatches(waiting)) return;
  if (actionT3 === "save") {
    const query = panel.scope === "project" ? t3_set_project_roles : t3_set_operation_roles;
    window.__logosT3SavedPending ||= {};
    window.__logosT3SavedPending[key] = record;
    invoked = true;
    const reply = await t3Call(query,{t3_parent_id:panel.id,t3_expected_pairs:JSON.stringify(record.expected),t3_desired_pairs:JSON.stringify(record.desired)});
    writeReturned = true;
    const row = t3ExactlyOne(reply,["changed"]);
    if (row.changed !== true) throw new Error("Mutazione non riconciliata");
  }
  const rows = await t3LoadRoles(panel.scope,panel.id);
  const actual = t3CurrentPairs(rows);
  if (t3PairsKey(actual) !== t3PairsKey(record.desired)) throw new Error("Rilettura incoerente");
  if (panel.scope === "operation") {
    const operation = t3ExactlyOne(await t3Call(t2_read_operation,{t2_operation_id:panel.id}),["id"]);
    if (operation.id !== panel.id) throw new Error("Operation non riletta");
  } else {
    const projects = await t3Call(projects_list,{});
    if (!Array.isArray(projects) || projects.filter(project => project.id === panel.id).length !== 1) throw new Error("Project non riletto");
  }
  delete window.__logosT3SavedPending[key];
  if (panelTokenMatches(waiting)) {
    await publishT3({...panel,loading:false,unresolved:false,rows,expected:actual,desired:actual,message:"Partecipazioni salvate."});
  }
} catch (error) {
  const rejected = invoked && !writeReturned && t3Rejection(error);
  if (rejected) delete window.__logosT3SavedPending[key];
  if (panelTokenMatches(waiting)) await publishT3({...panel,loading:false,unresolved:!rejected && (invoked || panel.unresolved),
    message:rejected ? "Modifica rifiutata. Le selezioni sono conservate." : "Esito da verificare. Le selezioni sono conservate."});
} finally {
  window.__logosT3PanelWrite = false;
}
```

</details>

<details><summary>t3_roles_view.funcBody</summary>

SHA-256 <code>a1a713cc0094ce389693edf56e9081a6c7702b18059a1fac27345a8cd3255e10</code> (LF finale).

```js
const panel = {{ t3_roles_state.value }};
const entities = {{ entities_list.data || [] }};
const locked = {{ confirm_event.isFetching || t3_roles_action.isFetching }};
const view = {{ ui_state.value?.view }};
const isEdit = {{ edit_mode.data === true }};
const current = {{ editing_event.data }};
const projectId = {{ table_projects_anag.selectedRow?.id }};
const correlations = {{ t2_form.value }};
const active = panel && panel.view === view &&
  (!['event','opening','linked'].includes(panel.kind) || panel.key === (isEdit ? current?.id : 'new')) &&
  (panel.kind !== 'project' || panel.id === projectId) &&
  (panel.kind !== 'opening' || correlations?.mode === 'new') &&
  (panel.kind !== 'linked' || panel.id === (correlations?.mode === 'existing' ? (!correlations.loading ? correlations.selectedId : null) :
    (correlations?.mode || 'keep') === 'keep' && isEdit ? current?.reference_id : null));
if (!active) return {};
const composing = ['event','opening'].includes(panel.kind);
const ready = panel.ready === true;
const canEdit = ready && !panel.readOnly && panel.kind !== 'terminal_list';
const existing = panel.rows || [];
const target = panel.desired || [];
const key = row => `${row.entity_id}|${row.role_code}`;
const names = new Map(entities.map(row => [row.id,String(row.name || row.id)]));
const labels = new Map([...(panel.catalogue || []).map(role => [role.code,role.label]), ...existing.map(row => [row.role_code,row.role_label])]);
const disabled = new Set(existing.filter(row => row.enabled === false).map(row => row.role_code));
const label = row => `${names.get(row.entity_id) || row.entity_id} · ${labels.get(row.role_code) || row.role_code}${disabled.has(row.role_code) ? ' (ruolo disabilitato)' : ''}`;
const currentRows = target.map(row => ({value:key(row),label:label(row)}));
const historical = existing.filter(row => row.valid_to !== null).map(row => `${label(row)} · ${row.valid_from} → ${row.valid_to}`);
const modified = canEdit && JSON.stringify((panel.expected || []).map(key).sort()) !== JSON.stringify(target.map(key).sort());
const scopeLabel = {event:'Evento',operation:'Operazione',project:'Progetto'}[panel.scope];
return {
  title:panel.kind === 'terminal_list' ? 'Eventi conclusi' : panel.kind === 'opening' ? 'Partecipazioni · nuova operazione' : `Partecipazioni · ${scopeLabel}`,
  message:panel.message || (composing && modified ? 'Modifiche da confermare con l’evento.' : ''),
  kind:panel.kind, identity:JSON.stringify([panel.view,panel.kind,panel.scope ?? null,panel.id ?? null,panel.key ?? null]),
  expanded:panel.expanded !== false, showRows:ready && panel.kind !== 'terminal_list',
  history:historical.join('\n'), historyOpen:panel.historyOpen === true, locked:locked || panel.loading === true, canEdit:canEdit && !panel.unresolved,
  catalogue:panel.catalogue || [], entities:entities.map(row => ({id:row.id,label:names.get(row.id)})),
  currentRows, canSave:canEdit && !composing && modified && !panel.unresolved,
  canCheck:Boolean(panel.unresolved), canBack:Boolean(panel.terminalList),
  showList:panel.kind === 'terminal_list', items:panel.items || [], more:panel.more === true,
  linkedFromTerminal:panel.kind === 'terminal' && ready && Boolean(panel.reference)
};
```

</details>

In `t3_roles_action.query` le righe 191–271 gestiscono contesto e caricamento, 297–299 la chiusura, 346–350 il rientro nell’archivio, 369–384 la gestione delle coppie, 389–429 il salvataggio dei contenitori e il riscontro. Gli hash dei sorgenti si riferiscono ai valori UTF-8 con LF dell’export.

### Collaudo integrato R01

**PASS acquisito.** Fonte degli esiti e dei PID riportati sotto è il report conclusivo del 15 dicembre 2026 aggiornato dopo le 21:48 CET. I dettagli della configurazione derivano dall’export. Le prove non sono state ripetute durante il consolidamento.

| Canale | Azione ed evidenza |
| --- | --- |
| Desktop | Rettifica combinata e associazione di ORDINARIO, poi sgancio con ANCORA ancora collegata. ANCORA approvata a WRITTEN e storicizzazione della sola A/A dell’Operation. Riletture PID 1936702, 1936722, 1936726 e 1936756. Rifiuto atteso sull’ultimo legame PID 1848837. Acquisiti anche Project, no-op, doppione e consultazione ERROR. |
| Safari iPhone, ORDINARIO | Conferma riferita dall’operatore. PID 2260471, stesso UUID, testo `LOGOS T3 UI 20261210 ORDINARIO RETTIFICA`, NEW, riferimento nullo e zero coppie. |
| Safari iPhone, MULTIRUOLO | Alla prima conferma rimaneva B/A con primaria B, testo, stato e riferimento invariati, PID 2260510. Causa indeterminata. |
| Chrome, sola simulazione | Viewport iPhone 13 verticale 390 × 844 CSS px, nessuno scorrimento orizzontale. A/A aggiunta in bozza. Chiusura e riapertura con pulsanti distinti. Rimozione di B/A lasciando A/A e primaria B. Annullamento. PID 2277496 alle 19:30:13 e 2277740 alle 19:31:57 CET confermano B/A prima e dopo. |
| Safari iPhone, rettifica conclusiva | L’operatore riferisce di aver premuto Conferma evento sul dispositivo. Alle 21:47:34 CET PID 2287797 trovava già A/A. Alle 21:48:16 CET PID 2287799 conferma la sola A/A su `5546cf0e-b110-4164-a400-5c050121ac56`, primaria B, NEW e altri campi invariati. [Impronta e valori persistiti](LOGOS_SUPABASE_RUNTIME_REAL.md#fixture-sintetiche-t3). La fase finale Work ha effettuato soltanto letture. |

### Limiti di copertura T3

MULTIRUOLO è chiuso nel perimetro collaudato. Due transizioni ulteriori emergono dalla lettura statica e non hanno un esito UAT specifico. In archivio la riapertura dal dettaglio Operation può ripartire dalla lista senza garantire la conservazione di una bozza non inviata. Uscendo da Nuova operazione e rientrando, `t2_operation_action` (righe 41–55) scarta la bozza di apertura e il pannello in memoria. La proiezione `t3_roles_state` potrebbe ancora mostrare dati precedenti. Nessuna relazione causale dimostrata con il primo scostamento Safari.

**Nota editoriale storica Q2, 20 novembre 2026.** La rettifica STEP 4 alla data della fotografia era in PREPARE e riguardava i raccordi e i confini degli snapshot. L’export 53 resta la fonte per gli oggetti T1. Il runtime T2 è documentato per oggetto nella sezione successiva.

## Configurazione effettiva Retool M05/T2

**DOCUMENTATO.** Classic `Logos/page1` (`18ea4684-29de-11f1-b868-0b05f2d402b2`), Draft salvata nell’ambiente `production`. REST `supabase_api_secure_test` (`8630d849-f250-4840-a005-47810223f6ea`) e PostgreSQL `supabase_pg_t2` (`5f30c0db-ffe3-404c-b5ea-1ca6cbea3802`) operano sulla stessa installazione `logos_template`. La configurazione è ricostruita per oggetto, con proprietà rilevate e fonti documentate distinte. L’export 56 è il Source Guard R01. Il 57 precede il completamento dei passi 6–8 e R02. Gli export 58 e 60 successivi a R02 coincidono. La configurazione T3 è documentata dall’export 63. [Contratto dei rami](04_LOGOS_Retool_Architecture.md#integrazione-supabase-della-draft)

### SQL T2 Retool

Configurazioni SQL manuali, scope esplicito, prepared statements della risorsa, trigger automatici e cache disattivati. La matrice R01 contiene tre query SQL. La quarta è la postimage R02 che sostituisce la PATCH REST combinata. SQL e JSON R02 riportano la stessa query. Il corpo integrale R02 di `confirm_event` è nel [Lifecycle](03_LOGOS_Event_Lifecycle.md#sorgente-confirm_event-r02).

#### Configurazioni SQL R01

Membro `postimage/t2_sql_queries.json`, 2299 byte, SHA-256 `8d66f0d3f1e022da7a46a4affefc3c368b814a8db165706874c996138027f8af` (LF finale). EOL di visualizzazione secondo il Markdown.

```json
{
  "t2_read_operation": {
    "resource": "supabase_pg_t2",
    "resourceId": "5f30c0db-ffe3-404c-b5ea-1ca6cbea3802",
    "environment": "production",
    "editorMode": "SQL",
    "query": "SELECT id\nFROM public.operations\nWHERE id = {{ t2_operation_id }}::uuid;",
    "runWhenPageLoads": false,
    "runWhenModelUpdates": false,
    "enableCaching": false,
    "showSuccessToaster": false,
    "showFailureToaster": false,
    "events": [],
    "enableTransformer": false,
    "additionalScope": [
      "t2_operation_id"
    ]
  },
  "t2_start_operation": {
    "resource": "supabase_pg_t2",
    "resourceId": "5f30c0db-ffe3-404c-b5ea-1ca6cbea3802",
    "environment": "production",
    "editorMode": "SQL",
    "query": "SELECT r.operation_id, r.event_id\nFROM public.logos_t2_start_operation(\n  p_raw_input => {{ t2_body.p_raw_input }}::text,\n  p_type => {{ t2_body.p_type }}::text,\n  p_amount => {{ t2_body.p_amount }}::numeric,\n  p_unit => {{ t2_body.p_unit }}::text,\n  p_event_date => {{ t2_body.p_event_date }}::date,\n  p_project_id => {{ t2_body.p_project_id }}::uuid,\n  p_entity_id => {{ t2_body.p_entity_id }}::uuid,\n  p_existing_event_id => {{ t2_body.p_existing_event_id ?? null }}::uuid,\n  p_expected_reference_id => {{ t2_body.p_expected_reference_id ?? null }}::uuid\n) AS r;",
    "runWhenPageLoads": false,
    "runWhenModelUpdates": false,
    "enableCaching": false,
    "showSuccessToaster": false,
    "showFailureToaster": false,
    "events": [],
    "enableTransformer": false,
    "additionalScope": [
      "t2_body"
    ]
  },
  "t2_set_event_reference": {
    "resource": "supabase_pg_t2",
    "resourceId": "5f30c0db-ffe3-404c-b5ea-1ca6cbea3802",
    "environment": "production",
    "editorMode": "SQL",
    "query": "SELECT r.event_id, r.reference_id\nFROM public.logos_t2_set_event_reference(\n  p_event_id => {{ t2_body.p_event_id }}::uuid,\n  p_expected_reference_id => {{ t2_body.p_expected_reference_id }}::uuid,\n  p_new_reference_id => {{ t2_body.p_new_reference_id }}::uuid\n) AS r;",
    "runWhenPageLoads": false,
    "runWhenModelUpdates": false,
    "enableCaching": false,
    "showSuccessToaster": false,
    "showFailureToaster": false,
    "events": [],
    "enableTransformer": false,
    "additionalScope": [
      "t2_body"
    ]
  }
}
```

#### Configurazione SQL R02 della combinata

Membro `postimage/t2_patch_event.json`, 1185 byte, SHA-256 `097614a5248ab3c49e18458eb8a7d583f6370dd257453911483dec52bd5a7456` (LF finale). EOL di visualizzazione secondo il Markdown.

```json
{
  "resource": "supabase_pg_t2",
  "resourceId": "5f30c0db-ffe3-404c-b5ea-1ca6cbea3802",
  "environment": "production",
  "editorMode": "SQL",
  "query": "WITH changed AS (\n  UPDATE public.events\n  SET raw_input    = {{ t2_body.raw_input }}::text,\n      type         = {{ t2_body.type }}::text,\n      amount       = {{ t2_body.amount }}::numeric,\n      unit         = {{ t2_body.unit }}::text,\n      event_date   = {{ t2_body.event_date }}::date,\n      project_id   = {{ t2_body.project_id }}::uuid,\n      entity_id    = {{ t2_body.entity_id }}::uuid,\n      reference_id = {{ t2_body.reference_id }}::uuid,\n      updated_at   = {{ t2_body.updated_at }}::timestamptz\n  WHERE id = {{ confirm_event_id }}::uuid\n    AND status = 'NEW'\n    AND reference_id IS NOT DISTINCT FROM {{ t2_expected_reference_id }}::uuid\n  RETURNING id\n)\nSELECT (SELECT id FROM changed) AS event_id;",
  "runWhenPageLoads": false,
  "runWhenModelUpdates": false,
  "enableCaching": false,
  "showSuccessToaster": false,
  "showFailureToaster": false,
  "events": [],
  "enableTransformer": false,
  "additionalScope": [
    "confirm_event_id",
    "t2_expected_reference_id",
    "t2_body"
  ]
}
```

#### Testo SQL R02 della combinata

Membro `postimage/t2_patch_event.sql`, 717 byte, SHA-256 `c99f53b5dbbb75ddcb9e5bd69ba13f26c49ba282a3bfc432812a752f0f951823` (LF finale). EOL di visualizzazione secondo il Markdown.

```sql
WITH changed AS (
  UPDATE public.events
  SET raw_input    = {{ t2_body.raw_input }}::text,
      type         = {{ t2_body.type }}::text,
      amount       = {{ t2_body.amount }}::numeric,
      unit         = {{ t2_body.unit }}::text,
      event_date   = {{ t2_body.event_date }}::date,
      project_id   = {{ t2_body.project_id }}::uuid,
      entity_id    = {{ t2_body.entity_id }}::uuid,
      reference_id = {{ t2_body.reference_id }}::uuid,
      updated_at   = {{ t2_body.updated_at }}::timestamptz
  WHERE id = {{ confirm_event_id }}::uuid
    AND status = 'NEW'
    AND reference_id IS NOT DISTINCT FROM {{ t2_expected_reference_id }}::uuid
  RETURNING id
)
SELECT (SELECT id FROM changed) AS event_id;
```

### REST T2 Retool

**Snapshot M05/T3.** Restano quattro configurazioni REST pertinenti. `t2_lookup_events` e `t2_read_event` provengono dal cablaggio base conservato in R01. `insert_event` e `update_event` usano `return=representation`, body costruito dal coordinatore e zero eventi UI di successo. Riletture ed esecuzioni hanno perimetri distinti.

#### Catalogo e riscontro evento

```json
{
  "t2_lookup_events": {
    "resource": "supabase_api_secure_test",
    "runWhenPageLoads": false,
    "runWhenModelUpdates": false,
    "enableCaching": false,
    "showSuccessToaster": false,
    "showFailureToaster": false,
    "events": [],
    "enableTransformer": false,
    "type": "GET",
    "query": "events?select=id,reference_id,raw_input,type,event_date,created_at,status&reference_id=not.is.null&status={{ t2_status_filter }}&order=created_at.desc.nullslast,id.asc&limit=51&offset={{ t2_offset }}",
    "additionalScope": [
      "t2_status_filter",
      "t2_offset"
    ],
    "headers": {
      "Accept": "application/json"
    }
  },
  "t2_read_event": {
    "resource": "supabase_api_secure_test",
    "runWhenPageLoads": false,
    "runWhenModelUpdates": false,
    "enableCaching": false,
    "showSuccessToaster": false,
    "showFailureToaster": false,
    "events": [],
    "enableTransformer": false,
    "type": "GET",
    "query": "events?select=id,reference_id,raw_input,type,amount,unit,event_date,project_id,entity_id,updated_at,status&id=eq.{{ t2_event_id }}",
    "additionalScope": [
      "t2_event_id"
    ],
    "headers": {
      "Accept": "application/json"
    }
  }
}
```

#### Inserimento ordinario

Membro `postimage/insert_event.config.json`, 514 byte, SHA-256 `3faf794d451d380132f802ca83bf780bb456b5f6f469da5fb0e52ed79a6050b7` (LF finale). EOL di visualizzazione secondo il Markdown.

```json
{
  "query": "events",
  "body": "{{ JSON.stringify(t2_body) }}",
  "headers": {
    "Accept": "application/json",
    "Content-Type": "application/json",
    "Prefer": "return=representation"
  },
  "type": "POST",
  "bodyType": "raw",
  "events": [],
  "_additionalScope": [
    "t2_body"
  ],
  "showSuccessToaster": false,
  "enableTransformer": false,
  "showFailureToaster": false,
  "runWhenPageLoads": false,
  "runWhenModelUpdates": false,
  "updateSetValueDynamically": false,
  "enableCaching": false
}
```

#### Aggiornamento ordinario

Membro `postimage/update_event.config.json`, 582 byte, SHA-256 `28db81d1d4ece67a5a4cbd7f219706acef06ffcf3f0204b55ecab693606b3fbd` (LF finale). EOL di visualizzazione secondo il Markdown.

```json
{
  "query": "events?id=eq.{{ confirm_event_id }}&status=eq.NEW",
  "body": "{{ JSON.stringify(t2_body) }}",
  "headers": {
    "Accept": "application/json",
    "Content-Type": "application/json",
    "Prefer": "return=representation"
  },
  "type": "PATCH",
  "bodyType": "raw",
  "events": [],
  "_additionalScope": [
    "confirm_event_id",
    "t2_body"
  ],
  "showSuccessToaster": false,
  "enableTransformer": false,
  "showFailureToaster": false,
  "runWhenPageLoads": false,
  "runWhenModelUpdates": false,
  "updateSetValueDynamically": false,
  "enableCaching": false
}
```

### Cablaggio corrente T3

La Draft di riferimento è l’export 63. Il confronto con l’export 60 post-R02 rileva 80 nuovi oggetti e 27 oggetti esistenti con variazioni di proprietà funzionali. I nomi e le posizioni sono nel [registro nativo](04_LOGOS_Retool_Architecture.md#componenti-e-posizioni-t3). Le sezioni T2 successive conservano la provenienza delle versioni precedenti. Per i campi condivisi prevalgono i valori T3 riportati qui e nei [sorgenti della Draft](#query-della-draft-t3).

**Snapshot M05/T3.** Il [coordinatore di conferma Event](03_LOGOS_Event_Lifecycle.md#sorgente-corrente-di-confirm_event) mantiene la scrittura unica. L’altra query esistente modificata è `t2_operation_action`. Uscire dalla modalità di creazione elimina `opening` dalla bozza e chiude il pannello in memoria. Cambiare l’operazione scelta invalida il pannello collegato. Per la possibile proiezione residua vedere i [limiti rilevati](#limiti-di-copertura-t3).

<details><summary>t2_operation_action.query</summary>

SHA-256 <code>e68f26b4eded25a201f01306af1ad0b274775858cdf5c2a2f7c661f5a969967f</code> (UTF-8, LF finale).

```js
// T2 drafts are scoped to one event or the current new-event form.
if (window.__logosEventConfirmPending || ui_state.value?.view !== "home" ||
    !input_analysis_result.value?.mode?.effectiveIsInputFlow ||
    !input_analysis_result.value?.analysis) return;

const key = edit_mode.data === true ? editing_event.data?.id : "new";
if (!key) return;
const cursorView = () => ui_state.value?.view === "home" &&
  (edit_mode.data === true ? editing_event.data?.id : "new") === key;
const previous = window.__logosT2Draft;
const current = previous?.key === key ? previous :
  { key, expanded: false, mode: "keep", selectedId: null, options: [], archive: false,
    offset: 0, more: false, loading: false, error: false };
const publish = next => {
  window.__logosT2Draft = next;
  return t2_operation.setValue(next);
};
const notify = message => utils.showNotification({
  title: "Correlazione", description: message, notificationType: "warning"
});
const validId = value => typeof value === "string" &&
  /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);

if (t2_action === "toggle") {
  return publish({ ...current, expanded: !current.expanded, loading: false });
}
if (!current.expanded) return;

if (t2_action === "select") {
  if (current.mode !== "existing" || current.loading) return;
  const id = t2_choice || null;
  if (id === current.selectedId || (id && !current.options.some(option => option.id === id))) return;
  if (window.__logosT3Panel?.kind === "linked") {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  return publish({ ...current, selectedId: id });
}

let base;
if (t2_action === "mode") {
  if (!["keep","new","existing","remove"].includes(t2_choice) || t2_choice === current.mode) return;
  if (t2_choice === "remove" && !validId(editing_event.data?.reference_id)) return;
  if (current.mode === "new" && window.__logosT3Compose?.key === key) {
    const {opening,...remaining} = window.__logosT3Compose;
    window.__logosT3Compose = remaining;
    if (window.__logosT3Panel?.kind === "opening") window.__logosT3Panel = null;
  }
  if (window.__logosT3Panel?.kind === "linked") {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  base = { ...current, mode: t2_choice, selectedId: null, options: [], archive: false,
    offset: 0, more: false, loading: false, error: false };
  if (base.mode !== "existing") return publish(base);
} else if (t2_action === "scope" && current.mode === "existing") {
  base = { ...current, archive: !current.archive, selectedId: null, options: [],
    offset: 0, more: false, error: false };
} else if (t2_action === "more" && current.mode === "existing" &&
           !current.loading && (current.more || current.error || current.offset === 0)) {
  base = { ...current, error: false };
} else return;

const pending = { ...base, loading: true };
const isCurrent = () => window.__logosT2Draft === pending && cursorView();
await publish(pending);
if (!isCurrent()) return;
try {
  const pageSize = 50;
  const rows = await t2_lookup_events.trigger({ additionalScope: {
    t2_status_filter: pending.archive ? "eq.ERROR" : "in.(NEW,WRITTEN)",
    t2_offset: pending.offset
  }});
  if (!isCurrent()) return;
  const expectedStatuses = pending.archive ? ["ERROR"] : ["NEW","WRITTEN"];
  if (!Array.isArray(rows) || rows.length > pageSize + 1 ||
      rows.some(row => !validId(row?.reference_id) || !expectedStatuses.includes(row?.status))) {
    throw new Error("Risposta catalogo T2 inattesa");
  }
  const options = new Map(pending.options.map(option => [option.id, option]));
  for (const row of rows.slice(0,pageSize)) {
    if (options.has(row.reference_id)) continue;
    const raw = String(row.raw_input ?? "").replace(/\s+/g," ").trim();
    const label = [
      raw && !validId(raw) ? raw.slice(0,82) : String(row.type || "Evento").slice(0,32),
      String(row.event_date || row.created_at || "").slice(0,10) || null,
      pending.archive ? "evento ERROR" : null
    ].filter(Boolean).join(" · ");
    options.set(row.reference_id,{ id: row.reference_id, label });
  }
  await publish({ ...pending, loading: false, options: [...options.values()],
    offset: pending.offset + pageSize, more: rows.length > pageSize });
} catch {
  if (!isCurrent()) return;
  await publish({ ...pending, loading: false, error: true });
  notify("Elenco indisponibile. Mantieni il collegamento attuale o riapri la consultazione.");
}
```

</details>

#### Guardie dei campi T3

Il [Disabled di Conferma](#stato-e-comandi-nativi-t3) valuta la presenza della chiave, compreso il caso già verificato. Le altre nove proprietà qui sotto bloccano per esito T3 solo quando il valore è esattamente false e preservano le condizioni proprie di ciascun controllo. La chiave è `new` oppure `event:<UUID>`. Il riscontro non autorizza un secondo invio.

<details><summary>input_home.disabled</summary>

SHA-256 <code>3965313aae51c01634ff85807c1b7ca0db2b88d4c40108b00260542ebf164866</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false }}
```

</details>

<details><summary>input_raw.disabled</summary>

SHA-256 <code>3965313aae51c01634ff85807c1b7ca0db2b88d4c40108b00260542ebf164866</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false }}
```

</details>

<details><summary>select_entity.disabled</summary>

SHA-256 <code>01492e2c7d352ad0ec5dca7d203e12cb45a0d5c1dada31e1d191adfe57291034</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false || (!input_raw.value) }}
```

</details>

<details><summary>select_inline_inactive_entity.disabled</summary>

SHA-256 <code>28bf9ff690ee260c48af8bd1cb772fe491b2450cf9c274834c863be4e339a5e8</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false || (confirm_event.isFetching) }}
```

</details>

<details><summary>select_inline_inactive_project.disabled</summary>

SHA-256 <code>28bf9ff690ee260c48af8bd1cb772fe491b2450cf9c274834c863be4e339a5e8</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false || (confirm_event.isFetching) }}
```

</details>

<details><summary>select_project.disabled</summary>

SHA-256 <code>01492e2c7d352ad0ec5dca7d203e12cb45a0d5c1dada31e1d191adfe57291034</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false || (!input_raw.value) }}
```

</details>

<details><summary>select_t2_mode.disabled</summary>

SHA-256 <code>28bf9ff690ee260c48af8bd1cb772fe491b2450cf9c274834c863be4e339a5e8</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false || (confirm_event.isFetching) }}
```

</details>

<details><summary>select_t2_operation.disabled</summary>

SHA-256 <code>0dcf06bc6a14c2d13ce53bb326590fef0e5ba66412d569a27ee01a23c80f8b38</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false || (confirm_event.isFetching || t2_form.value?.loading) }}
```

</details>

<details><summary>select1.disabled</summary>

SHA-256 <code>3965313aae51c01634ff85807c1b7ca0db2b88d4c40108b00260542ebf164866</code> (UTF-8, senza LF finale).

```js
{{ t3_event_resolution.value?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] === false }}
```

</details>

#### Handler esistenti modificati

**Snapshot M05/T3.** Le 16 proprietà di evento modificate coprono input, edit, annullamento, navigazione, comandi, creazione inline, esiti terminali e selezione Project. Un esito ancora da verificare protegge la bozza. `btn_written` e `btn_error` controllano la chiave dello specifico evento prima di passare al terminale. La selezione di un Project diverso invalida il pannello precedente. Ogni blocco riporta proprietà, ID nativo, metodo, attesa e sorgente. I Click di Approva e Scarta sono superati da M10.

<details><summary>btn_cancel_edit.events.click.src / 0b517d3e / run / debounce 0 ms</summary>

SHA-256 <code>c1529c06a4bc7d0bc042b47d3fb16a3c6b161d7d70723e1828a6a6d2b138b14a</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


// --- CANCEL / RETURN CONTEXTUAL ---

const wasEditMode = Boolean(edit_mode.data);
const targetView = wasEditMode ? "events" : "home";

// 1. Ferma eventuale debounce pendente
if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

// 2. Ferma eventuale timer feedback pendente
if (window.__logos_feedback_timer) {
  clearTimeout(window.__logos_feedback_timer);
  window.__logos_feedback_timer = null;
}

// 3. Esci sempre da edit mode
window.__logos_edit_mode_value = false;
await edit_mode.trigger();
if (window.__logosAnalysisEpoch !== epoch) return;

// 4. Svuota evento in modifica
window.__logos_editing_event_value = null;
await editing_event.trigger();
if (window.__logosAnalysisEpoch !== epoch) return;

// 5. Reset input
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;
await input_raw.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;

// 6. Reset select
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// 7. Reset parsed/state controllato
ui_state.setValue({
  ...ui_state.value,
  view: targetView,
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

// 8. Routing UI contestuale
container_input.setHidden(true);
container_feedback.setHidden(true);

if (targetView === "events") {
  container_home.setHidden(true);
  container_events_list.setHidden(false);
} else {
  container_events_list.setHidden(true);
  container_home.setHidden(false);
}
```

</details>

<details><summary>btn_cancel_input_home.events.click.src / 0b517d3e / run / debounce 0 ms</summary>

SHA-256 <code>f2cfe345d26e3b11691e8344d276e327c0f441eaad4c6acb0da2dc9045043755</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


// --- TORNA ALLA HOME / ANNULLA INPUT NUOVO ---

// 1. Ferma eventuale debounce pendente
if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

// 2. Chiudi micro-editor e suggestion project
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

// 3. Chiudi micro-editor e suggestion entity
entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

await select_new_project_type_inline.clearValue();
if (window.__logosAnalysisEpoch !== epoch) return;
await select_new_entity_type_inline.clearValue();
if (window.__logosAnalysisEpoch !== epoch) return;
await select_command_project_type.clearValue();
if (window.__logosAnalysisEpoch !== epoch) return;
await select_command_entity_type.clearValue();
if (window.__logosAnalysisEpoch !== epoch) return;

// 4. Reset input principale e adapter tecnico
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;
await input_raw.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;

// 5. Reset select decisionali
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// 6. Reset parsed/state controllato
ui_state.setValue({
  ...ui_state.value,
  view: "home",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_text: null,
  feedback_project: null
});

// 7. Torna alla home
container_input.setHidden(true);
container_home.setHidden(false);
container_feedback.setHidden(true);
container_events_list.setHidden(true);
```

</details>

<details><summary>btn_command_create_entity.events.click.src / 656da0f4 / run / debounce 0 ms</summary>

SHA-256 <code>e4bc717855ef0a88087f66849496f30ac7b2d0593a058f03b2887e971da4e4d1</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
const commandEpoch = window.__logosAnalysisEpoch;
const commandSnapshot = analysis_snapshot.value;
if (!commandSnapshot || commandSnapshot.revision !== String(commandEpoch) || edit_mode.data === true) return;
// --- COMMAND INTENT: CREATE ENTITY ---

const candidateName = commandSnapshot.command?.candidateName;
const typedName = input_command_entity_name.value;

const entityName = String(candidateName || typedName || "")
  .trim()
  .replace(/\s+/g, " ");

if (!entityName) {
  utils.showNotification({
    title: "Nome entità mancante",
    description: "Inserisci il nome dell’entità da creare.",
    notificationType: "warning"
  });
  return;
}

// Sicurezza: non creare se command_intent_state segnala elemento già esistente
if (commandSnapshot.command?.canExecute !== true) {
  utils.showNotification({
    title: "Creazione non disponibile",
    description: commandSnapshot.command?.guideMessage || "Il comando non può essere eseguito.",
    notificationType: "warning"
  });
  return;
}

let creation;
try {
  creation = await create_anagrafica.trigger({
    additionalScope: { anagKind: "entity", anagName: entityName, anagType: select_command_entity_type.value }
  });
} catch {
  creation = null;
}
if (window.__logosAnalysisEpoch !== commandEpoch) return;
if (creation?.ok !== true || !creation.record?.id) {
  utils.showNotification({
    title: "Creazione non confermata",
    description: creation?.message || "Esito incerto. Verifica l'anagrafica prima di riprovare.",
    notificationType: creation?.code === "DUPLICATE" || creation?.code === "INVALID_INPUT" ? "warning" : "error"
  });
  return;
}

// Pulizia input command / suggestion
input_command_entity_name.clearValue?.();
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

await select_new_project_type_inline.clearValue();
await select_new_entity_type_inline.clearValue();
await select_command_project_type.clearValue();
await select_command_entity_type.clearValue();

// Reset input principale
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  const t2ResetEpoch = window.__logosAnalysisEpoch;
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== t2ResetEpoch) return;
}
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
await input_raw.setValue("");

// Reset select
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

const feedbackEpoch = window.__logosAnalysisEpoch;
// Feedback strutturale provvisorio tramite container_feedback esistente
await ui_state.setValue({
  ...ui_state.value,
  view: "feedback",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_mode: "entity_created",
  feedback_text: "Entità creata",
  feedback_project: null,
  feedback_summary: {
    type: "Entità",
    date: "—",
    amount: "—",
    project: "—",
    entity: entityName,
    text: creation.refresh === "ok" ? "Nuova entità creata correttamente." : creation.message
  }
});

await new Promise(resolve => setTimeout(resolve, 0));
if (window.__logosAnalysisEpoch !== feedbackEpoch) return;

// Routing UI
container_input.setHidden(true);
container_home.setHidden(true);
container_feedback.setHidden(false);
container_events_list.setHidden(true);

// Ritorno controllato alla Home dopo feedback strutturale
setTimeout(() => {
if (window.__logosAnalysisEpoch !== feedbackEpoch) return;
  ui_state.setValue({
    ...ui_state.value,
    view: "home",
    status: "idle",
    feedback_mode: null,
    feedback_text: null,
    feedback_project: null,
    feedback_summary: null
  });

  container_feedback.setHidden(true);
  container_input.setHidden(true);
  container_events_list.setHidden(true);
  container_home.setHidden(false);

  focus_input_home.trigger?.();
}, 1800);
```

</details>

<details><summary>btn_command_create_project.events.click.src / eeeea328 / run / debounce 0 ms</summary>

SHA-256 <code>f4bee4f31c7ac41e7e2145949963643f0493c1ec62aa07de8ad471deec29fab4</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
const commandEpoch = window.__logosAnalysisEpoch;
const commandSnapshot = analysis_snapshot.value;
if (!commandSnapshot || commandSnapshot.revision !== String(commandEpoch) || edit_mode.data === true) return;
// --- COMMAND INTENT: CREATE PROJECT ---

const candidateName = commandSnapshot.command?.candidateName;
const typedName = input_command_project_name.value;

const projectName = String(candidateName || typedName || "")
  .trim()
  .replace(/\s+/g, " ");

if (!projectName) {
  utils.showNotification({
    title: "Nome progetto mancante",
    description: "Inserisci il nome del progetto da creare.",
    notificationType: "warning"
  });
  return;
}

// Sicurezza: non creare se command_intent_state segnala elemento già esistente
if (commandSnapshot.command?.canExecute !== true) {
  utils.showNotification({
    title: "Creazione non disponibile",
    description: commandSnapshot.command?.guideMessage || "Il comando non può essere eseguito.",
    notificationType: "warning"
  });
  return;
}

let creation;
try {
  creation = await create_anagrafica.trigger({
    additionalScope: { anagKind: "project", anagName: projectName, anagType: select_command_project_type.value }
  });
} catch {
  creation = null;
}
if (window.__logosAnalysisEpoch !== commandEpoch) return;
if (creation?.ok !== true || !creation.record?.id) {
  utils.showNotification({
    title: "Creazione non confermata",
    description: creation?.message || "Esito incerto. Verifica l'anagrafica prima di riprovare.",
    notificationType: creation?.code === "DUPLICATE" || creation?.code === "INVALID_INPUT" ? "warning" : "error"
  });
  return;
}

// Pulizia input command / suggestion
input_command_project_name.clearValue?.();
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

await select_new_project_type_inline.clearValue();
await select_new_entity_type_inline.clearValue();
await select_command_project_type.clearValue();
await select_command_entity_type.clearValue();

// Reset input principale
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  const t2ResetEpoch = window.__logosAnalysisEpoch;
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== t2ResetEpoch) return;
}
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
await input_raw.setValue("");

// Reset select
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

const feedbackEpoch = window.__logosAnalysisEpoch;
// Feedback strutturale tramite container_feedback esistente.
// Importante: preparare tutto lo stato feedback PRIMA di mostrare il container.
const nextFeedbackState = {
  ...ui_state.value,
  view: "feedback",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_mode: "project_created",
  feedback_text: "Progetto creato",
  feedback_project: projectName,
  feedback_summary: {
    type: "Progetto",
    date: "—",
    amount: "—",
    project: projectName,
    entity: "—",
    text: creation.refresh === "ok" ? "Nuovo progetto creato correttamente." : creation.message
  }
};

await ui_state.setValue(nextFeedbackState);

// Lascia un micro-tick a Retool per applicare ui_state prima di rendere visibile il feedback.
// Evita il flash del contenuto fallback/evento generico.
await new Promise((resolve) => setTimeout(resolve, 0));
if (window.__logosAnalysisEpoch !== feedbackEpoch) return;

// Routing UI
container_input.setHidden(true);
container_home.setHidden(true);
container_feedback.setHidden(false);
container_events_list.setHidden(true);

// Ritorno controllato alla Home dopo feedback strutturale
setTimeout(() => {
if (window.__logosAnalysisEpoch !== feedbackEpoch) return;
ui_state.setValue({
  ...ui_state.value,
  view: "home",
  status: "idle",
  feedback_mode: null,
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

  container_feedback.setHidden(true);
  container_input.setHidden(true);
  container_events_list.setHidden(true);
  container_home.setHidden(false);

  focus_input_home.trigger?.();
}, 1800);
```

</details>

<details><summary>btn_command_go_events.events.click.src / 4af043fc / run / debounce 0 ms</summary>

SHA-256 <code>b79876a6acda67fe36eeb1365e0210ae8a245890a14d955bb3b8e9e4a0415128</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


// --- COMMAND INTENT: GUIDE TO EVENTS LIST ---

// Ferma eventuale debounce pendente
if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

// Reset input principale
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;
await input_raw.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;

// Reset command inputs
input_command_project_name.clearValue?.();
input_command_entity_name.clearValue?.();

// Reset micro-editor
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

// Reset select
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// Stato UI
ui_state.setValue({
  ...ui_state.value,
  view: "events",
  status: "idle",
  feedback_mode: null,
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

// Aggiorna eventi se disponibile
await events_new.trigger?.();
if (window.__logosAnalysisEpoch !== epoch) return;

// Vai alla lista eventi
container_input.setHidden(true);
container_home.setHidden(true);
container_feedback.setHidden(true);
container_events_list.setHidden(false);
```

</details>

<details><summary>btn_create_entity_inline.events.click.src / 84e460f5 / run / debounce 0 ms</summary>

SHA-256 <code>28b52fef791bc1568883b384fc42de79ee376d001bef490ee063f6f2177a3263</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
const inlineEpoch = window.__logosAnalysisEpoch;
let creation;
try {
  creation = await create_anagrafica.trigger({
    additionalScope: { anagKind: "entity", anagName: input_new_entity_name.value, anagType: select_new_entity_type_inline.value }
  });
} catch {
  creation = null;
}
if (window.__logosAnalysisEpoch !== inlineEpoch) return;
if (creation?.ok !== true || !creation.record?.id) {
  utils.showNotification({
    title: "Creazione non confermata",
    description: creation?.message || "Esito incerto. Verifica l'anagrafica prima di riprovare.",
    notificationType: creation?.code === "DUPLICATE" || creation?.code === "INVALID_INPUT" ? "warning" : "error"
  });
  return;
}
const refreshed = creation.refresh === "ok";
if (refreshed) await select_entity.setValue(creation.record.id);
entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(true);
await input_new_entity_name.setValue("");
await select_new_entity_type_inline.clearValue();
await trigger_parse_debounced.trigger();
utils.showNotification({
  title: refreshed ? "Entità creata" : "Anagrafica creata, elenco da ricaricare",
  description: refreshed ? creation.record.name : creation.message,
  notificationType: refreshed ? "success" : "warning"
});
```

</details>

<details><summary>btn_create_project_inline.events.click.src / 84e460f5 / run / debounce 0 ms</summary>

SHA-256 <code>4f085295568a2dc9e16ff2ca1911ceb86ad174cf649c9fe0fcbf93cd495a3f02</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
const inlineEpoch = window.__logosAnalysisEpoch;
let creation;
try {
  creation = await create_anagrafica.trigger({
    additionalScope: { anagKind: "project", anagName: input_new_project_name.value, anagType: select_new_project_type_inline.value }
  });
} catch {
  creation = null;
}
if (window.__logosAnalysisEpoch !== inlineEpoch) return;
if (creation?.ok !== true || !creation.record?.id) {
  utils.showNotification({
    title: "Creazione non confermata",
    description: creation?.message || "Esito incerto. Verifica l'anagrafica prima di riprovare.",
    notificationType: creation?.code === "DUPLICATE" || creation?.code === "INVALID_INPUT" ? "warning" : "error"
  });
  return;
}
const refreshed = creation.refresh === "ok";
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(true);
await input_new_project_name.setValue("");
await select_new_project_type_inline.clearValue();
if (refreshed) {
  await select_project.setValue(creation.record.id);
}
await trigger_parse_debounced.trigger();
utils.showNotification({
  title: refreshed ? "Progetto creato" : "Anagrafica creata, elenco da ricaricare",
  description: refreshed ? creation.record.name : creation.message,
  notificationType: refreshed ? "success" : "warning"
});
```

</details>

<details><summary>btn_edit.events.click.src / c11af1ad / run / debounce 0 ms</summary>

SHA-256 <code>801803c73e34145dde0cbcb680e771b416635040214195f51369b9ad7c688abf</code> (UTF-8, LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
const original = JSON.parse(JSON.stringify(item ?? null));
const validUuid = value => typeof value === "string" &&
  /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);
if (!validUuid(original?.id) || original.status !== "NEW" ||
    !Object.prototype.hasOwnProperty.call(original,"reference_id") ||
    (original.reference_id !== null && !validUuid(original.reference_id))) {
  utils.showNotification({title:"Evento non verificabile",description:"Ricarica la lista e riapri il NEW.",notificationType:"warning"});
  return;
}
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;

window.__logos_editing_event_value = original;
const loadedEvent = await editing_event.trigger();
if (window.__logosAnalysisEpoch !== epoch || loadedEvent?.id !== original.id) return;
window.__logos_edit_mode_value = true;
const loadedEditMode = await edit_mode.trigger();
if (window.__logosAnalysisEpoch !== epoch || loadedEditMode !== true) return;
await ui_state.setValue({...ui_state.value,view:"home",analysis:null});
if (window.__logosAnalysisEpoch !== epoch) return;
container_events_list.setHidden(true);
container_feedback.setHidden(true);
container_home.setHidden(false);
container_input.setHidden(false);
window.__logosOwnedInputWrite = {raw:original.raw_input || "",epoch:window.__logosAnalysisEpoch};
await input_home.setValue(original.raw_input || "");
// setValue may emit change: let that new owner complete the analysis instead.
if (window.__logosAnalysisEpoch !== epoch) return;
await input_raw.setValue(original.raw_input || "");
if (window.__logosAnalysisEpoch !== epoch) return;
await select_project.setValue(original.project_id || null);
if (window.__logosAnalysisEpoch !== epoch) return;
await select_entity.setValue(original.entity_id || null);
if (window.__logosAnalysisEpoch !== epoch) return;
return trigger_parse_debounced.trigger({additionalScope:{
  analysis_revision_id:String(epoch),
  analysis_expected_context:JSON.stringify(["home",true,loadedEvent])
}});
```

</details>

<details><summary>Storico T3 precedente a M10 · btn_error.events.click.src / 52c719ce / run / debounce 0 ms</summary>

SHA-256 <code>b1993201e24f4dcaf6a78aec6a069cbfc29486a1769f0f864906122db139a600</code> (UTF-8, senza LF finale).

```js
const unresolved = window.__logosT3EventPending?.["event:" + item.id];
if (unresolved && unresolved.verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"Verifica il salvataggio prima di chiudere questo evento.",notificationType:"warning"});
  return;
}
await update_error.trigger({
  additionalScope: {
    id: item.id
  }
});

await events_new.trigger();
```

</details>

<details><summary>btn_nav_anagrafiche.events.click.src / fe9f8378 / run / debounce 0 ms</summary>

SHA-256 <code>330dd8f4e49eee2df1207f3fbe784a576d2485721253a8f8c3d9a5c112b20641</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


await state_edit_project_anag.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;
await state_edit_entity_anag.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;

container_home.setHidden(true);
container_events_list.setHidden(true);
container_input.setHidden(true);
container_feedback.setHidden(true);

ui_state.setValue({
  ...ui_state.value,
  view: "anagrafiche"
});

await Promise.all([
  projects_list.trigger(),
  entities_list.trigger()
]);
if (window.__logosAnalysisEpoch !== epoch) return;

table_projects_anag.clearSelection();
table_entities_anag.clearSelection();
```

</details>

<details><summary>btn_nav_events.events.click.src / fe9f8378 / run / debounce 0 ms</summary>

SHA-256 <code>7c215e6dd6b824adaba34b369f1886db91f51db8a7e7d198d88d802352b305f5</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


ui_state.setValue({
  ...ui_state.value,
  view: "events"
});

container_home.setHidden(true);
container_input.setHidden(true);
container_feedback.setHidden(true);
container_events_list.setHidden(false);

await events_new.trigger();
if (window.__logosAnalysisEpoch !== epoch) return;
```

</details>

<details><summary>btn_nav_home.events.click.src / fe9f8378 / run / debounce 0 ms</summary>

SHA-256 <code>a64fedde005ff43364cb4b1236f10475c75958f79ff10f4bcea22f6782430958</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


ui_state.setValue({
  ...ui_state.value,
  view: "home"
});

container_home.setHidden(false);
container_input.setHidden(!input_raw.value);
container_events_list.setHidden(true);
container_feedback.setHidden(true);
if (String(input_home.value || "").trim()) return trigger_parse_debounced.trigger({additionalScope:{analysis_revision_id:String(epoch)}});
```

</details>

<details><summary>Storico T3 precedente a R05 · btn_written.events.click.src / 47a9e171 / run / debounce 0 ms</summary>

SHA-256 <code>8be8256e11b46fc3ffac12c50495515534da8d4c3098c777de01f38618fdddb1</code> (UTF-8, senza LF finale).

```js
const unresolved = window.__logosT3EventPending?.["event:" + item.id];
if (unresolved && unresolved.verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"Verifica il salvataggio prima di chiudere questo evento.",notificationType:"warning"});
  return;
}
await update_written.trigger({
  additionalScope: {
    id: item.id
  }
});

await events_new.trigger();
```

</details>

<details><summary>button_handle_attivita.events.click.src / 44bb8471 / run / debounce 0 ms</summary>

SHA-256 <code>c50daf132a6c25a396f7faa4db615efa87458e7434e1ca4fe3edb9d1c5d4bc5b</code> (UTF-8, senza LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


await ui_state.setValue({...ui_state.value,view:"events"});
if (window.__logosAnalysisEpoch !== epoch) return;
container_events_list.setHidden(false)
container_home.setHidden(true)
```

</details>

<details><summary>input_home.events.change.src / 6a93bb9b / run / debounce 0 ms</summary>

SHA-256 <code>4827248312868198a84e4c37fdcdda27dee4b26bda8bb5829b0cf18ab160042c</code> (UTF-8, LF finale).

```js
if (ui_state.value?.view === "home" && window.__logosT3EventPending?.[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")] &&
    window.__logosT3EventPending[(edit_mode.data === true ? "event:" + editing_event.data?.id : "new")].verified !== true) {
  utils.showNotification({title:"Esito evento da verificare",description:"La bozza resta aperta fino al riscontro.",notificationType:"warning"});
  return;
}
const value = String(input_home.value || "");
const ownedWrite = window.__logosOwnedInputWrite;
window.__logosOwnedInputWrite = null;
if (ownedWrite?.raw === value && ownedWrite.epoch === window.__logosAnalysisEpoch) return;
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (!value.trim()) {
  if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
    window.__logosT3Compose = null;
    if (window.__logosT3Panel) {
      window.__logosT3Panel = null;
      t3_roles_state.setValue(null);
    }
    const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
    if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
      delete window.__logosT3EventPending[resolvedKey];
      t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
    }
  }
  if (window.__logosT2Draft) {
    window.__logosT2Draft = null;
    await t2_operation.setValue(null);
    if (window.__logosAnalysisEpoch !== epoch) return;
  }
}
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;

await input_raw.setValue(value);
if (window.__logosAnalysisEpoch !== epoch || input_home.value !== value) return;
if (value.trim()) {
  await ui_state.setValue({...ui_state.value,view:"home"});
  if (window.__logosAnalysisEpoch !== epoch) return;
  container_events_list.setHidden(true);
  container_feedback.setHidden(true);
  container_home.setHidden(false);
  container_input.setHidden(false);
}
return trigger_parse_debounced.trigger({additionalScope:{analysis_revision_id:String(epoch)}});
```

</details>

<details><summary>table_projects_anag.events.changeRowSelection.src / 1202972e / run / debounce 0 ms</summary>

SHA-256 <code>bc70b522214048831b6a7c62b18acac0fd9bbf6540e897da9b41d6fe9cfa273e</code> (UTF-8, LF finale).

```js
if (window.__logosT3Panel?.kind === "project" && window.__logosT3Panel.id !== table_projects_anag.selectedRow?.id) {
  window.__logosT3Panel = null;
  t3_roles_state.setValue(null);
}
state_edit_project_anag.setValue(null);
await state_hierarchy_project_anag.setValue({"rootId": null, "expanded": false, "cursorId": null, "trail": [], "editId": null, "editExpanded": false});
```

</details>

#### Comandi dei pannelli T3

I 27 nuovi handler comprendono apertura e chiusura, aggiunta, rimozione per coppia, consultazione degli intervalli, comandi per contenitori, paginazione dei terminali e verifica di esiti pendenti. Sono riportati anche i comandi ripetuti in più contesti, con l’ID di ogni binding.

<details><summary>participation_archive_add.events.click.src / a0b763bf / run / debounce 0 ms</summary>

SHA-256 <code>fbdf242d602c9155b7766ce3c83f7cb58f6fef1d275c8a75cc3613ea3a2b90e3</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"add",t3_choice:{panel:t3_roles_view.value?.identity,entityId:participation_archive_entity.value,roleCode:participation_archive_role.value}}});
```

</details>

<details><summary>participation_archive_back.events.click.src / ba41c77e / run / debounce 0 ms</summary>

SHA-256 <code>c3b721dcdfe308a80bc57ced4bfeec097a31c932763e51b337cfe990f6f9c5fa</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"back_terminals",t3_choice:null}});
```

</details>

<details><summary>participation_archive_more.events.click.src / 96c21845 / run / debounce 0 ms</summary>

SHA-256 <code>bdd2b39bd0fcf8ae908ae0e6a18c5deae4e3414090a226473e2f919336ee1ab4</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"more",t3_choice:null}});
```

</details>

<details><summary>participation_archive_open_operation.events.click.src / a52e7a85 / run / debounce 0 ms</summary>

SHA-256 <code>423f98148f96b6308c6ccefd534c802f36acd01e5d8d14a385d2398667ac3c30</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"open_terminal_operation",t3_choice:null}});
```

</details>

<details><summary>participation_archive_open_terminal.events.click.src / 3c539ac7 / run / debounce 0 ms</summary>

SHA-256 <code>d1ba5c0d5d0ad6e48de78e1dad40950b8524336a18669e9651d3206d751a897e</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"pick_terminal",t3_choice:participation_archive_terminal.value}});
```

</details>

<details><summary>participation_archive_past_toggle.events.click.src / e94af4fc / run / debounce 0 ms</summary>

SHA-256 <code>72a448fefc1e1e3a78836cffa618a8e5be987d8e741deae3a620ecee4ec392a9</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"toggle_history",t3_choice:null}});
```

</details>

<details><summary>participation_archive_reconcile.events.click.src / d3c4578c / run / debounce 0 ms</summary>

SHA-256 <code>ba8dca65fd0863e693101cdc9657cffd5a0d0adb247b9e6265465ed3976fa1d6</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"check_saved",t3_choice:null}});
```

</details>

<details><summary>participation_archive_remove.events.click.src / 53232536 / run / debounce 0 ms</summary>

SHA-256 <code>ac35bc051dc58af458947003ae0a64c5dd7be3c3b101a3ccba9cfcc0dfb65de0</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"remove",t3_choice:{panel:t3_roles_view.value?.identity,pairKey:item.value}}});
```

</details>

<details><summary>participation_archive_save.events.click.src / 94df40c6 / run / debounce 0 ms</summary>

SHA-256 <code>4c17996015133035876f11c25f71b13cd498ac2f1a2a20b3fe72f9a02e4c7b8b</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"save",t3_choice:null}});
```

</details>

<details><summary>participation_archive_toggle.events.click.src / 0a5a902d / run / debounce 0 ms</summary>

SHA-256 <code>7daa2ef1367caaf8491eaf063b1eb3469b3dba314c74cdec6736ffaa339631dc</code> (UTF-8, senza LF finale).

```js
if (t3_roles_view.value?.expanded === true && ["terminal_list","terminal","terminal_operation"].includes(t3_roles_view.value?.kind)) {
  return t3_roles_action.trigger({additionalScope:{t3_action:"close",t3_choice:null}});
}
return t3_roles_action.trigger({additionalScope:{t3_action:"open_terminals",t3_choice:null}});
```

</details>

<details><summary>participation_event_add.events.click.src / 81b6c6d7 / run / debounce 0 ms</summary>

SHA-256 <code>73ec44b8e7ca30e790bcb15475765d758aafbf42e3d85a5f3227614d98985474</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"add",t3_choice:{panel:t3_roles_view.value?.identity,entityId:participation_event_entity.value,roleCode:participation_event_role.value}}});
```

</details>

<details><summary>participation_event_past_toggle.events.click.src / c37047a4 / run / debounce 0 ms</summary>

SHA-256 <code>72a448fefc1e1e3a78836cffa618a8e5be987d8e741deae3a620ecee4ec392a9</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"toggle_history",t3_choice:null}});
```

</details>

<details><summary>participation_event_remove.events.click.src / 092b5067 / run / debounce 0 ms</summary>

SHA-256 <code>ac35bc051dc58af458947003ae0a64c5dd7be3c3b101a3ccba9cfcc0dfb65de0</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"remove",t3_choice:{panel:t3_roles_view.value?.identity,pairKey:item.value}}});
```

</details>

<details><summary>participation_event_toggle.events.click.src / 094cf752 / run / debounce 0 ms</summary>

SHA-256 <code>175c49feabf4f4b61b183580f17f83176939dab58483645c1833104f50332234</code> (UTF-8, senza LF finale).

```js
if (t3_roles_view.value?.expanded === true && ["event"].includes(t3_roles_view.value?.kind)) {
  return t3_roles_action.trigger({additionalScope:{t3_action:"close",t3_choice:null}});
}
return t3_roles_action.trigger({additionalScope:{t3_action:"open_event",t3_choice:null}});
```

</details>

<details><summary>participation_operation_add.events.click.src / a075813b / run / debounce 0 ms</summary>

SHA-256 <code>2e2457b6783d2d9a5cd89af446206963e6ca0e36c6ad6665b53488e247812b1f</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"add",t3_choice:{panel:t3_roles_view.value?.identity,entityId:participation_operation_entity.value,roleCode:participation_operation_role.value}}});
```

</details>

<details><summary>participation_operation_past_toggle.events.click.src / 7908c2df / run / debounce 0 ms</summary>

SHA-256 <code>72a448fefc1e1e3a78836cffa618a8e5be987d8e741deae3a620ecee4ec392a9</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"toggle_history",t3_choice:null}});
```

</details>

<details><summary>participation_operation_reconcile.events.click.src / e606b792 / run / debounce 0 ms</summary>

SHA-256 <code>ba8dca65fd0863e693101cdc9657cffd5a0d0adb247b9e6265465ed3976fa1d6</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"check_saved",t3_choice:null}});
```

</details>

<details><summary>participation_operation_remove.events.click.src / 9336fce2 / run / debounce 0 ms</summary>

SHA-256 <code>ac35bc051dc58af458947003ae0a64c5dd7be3c3b101a3ccba9cfcc0dfb65de0</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"remove",t3_choice:{panel:t3_roles_view.value?.identity,pairKey:item.value}}});
```

</details>

<details><summary>participation_operation_save.events.click.src / a0335677 / run / debounce 0 ms</summary>

SHA-256 <code>4c17996015133035876f11c25f71b13cd498ac2f1a2a20b3fe72f9a02e4c7b8b</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"save",t3_choice:null}});
```

</details>

<details><summary>participation_operation_toggle.events.click.src / 5ca77355 / run / debounce 0 ms</summary>

SHA-256 <code>c4f8e5318ba6a4664b9f24c4d3dc421fb16b093b05148d7f7bc483c2d8283eef</code> (UTF-8, senza LF finale).

```js
if (t3_roles_view.value?.expanded === true && ["opening","linked"].includes(t3_roles_view.value?.kind)) {
  return t3_roles_action.trigger({additionalScope:{t3_action:"close",t3_choice:null}});
}
return t3_roles_action.trigger({additionalScope:{t3_action:(t2_form.value?.mode === "new" ? "open_opening" : "open_linked"),t3_choice:null}});
```

</details>

<details><summary>participation_project_add.events.click.src / b2b544c3 / run / debounce 0 ms</summary>

SHA-256 <code>9f4345d661fa2bc157fc9d89a97751fa9ae66eb513bcffc80eb0589bdd2930f7</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"add",t3_choice:{panel:t3_roles_view.value?.identity,entityId:participation_project_entity.value,roleCode:participation_project_role.value}}});
```

</details>

<details><summary>participation_project_past_toggle.events.click.src / d4cbcd51 / run / debounce 0 ms</summary>

SHA-256 <code>72a448fefc1e1e3a78836cffa618a8e5be987d8e741deae3a620ecee4ec392a9</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"toggle_history",t3_choice:null}});
```

</details>

<details><summary>participation_project_reconcile.events.click.src / 32c1a2c1 / run / debounce 0 ms</summary>

SHA-256 <code>ba8dca65fd0863e693101cdc9657cffd5a0d0adb247b9e6265465ed3976fa1d6</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"check_saved",t3_choice:null}});
```

</details>

<details><summary>participation_project_remove.events.click.src / 6bc0eb00 / run / debounce 0 ms</summary>

SHA-256 <code>ac35bc051dc58af458947003ae0a64c5dd7be3c3b101a3ccba9cfcc0dfb65de0</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"remove",t3_choice:{panel:t3_roles_view.value?.identity,pairKey:item.value}}});
```

</details>

<details><summary>participation_project_save.events.click.src / 73011a04 / run / debounce 0 ms</summary>

SHA-256 <code>4c17996015133035876f11c25f71b13cd498ac2f1a2a20b3fe72f9a02e4c7b8b</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"save",t3_choice:null}});
```

</details>

<details><summary>participation_project_toggle.events.click.src / e8c3cbe4 / run / debounce 0 ms</summary>

SHA-256 <code>05421699259de8fa1df0da2330040d296b17efbdac904e9223dc35107ba8f2bd</code> (UTF-8, senza LF finale).

```js
if (t3_roles_view.value?.expanded === true && ["project"].includes(t3_roles_view.value?.kind)) {
  return t3_roles_action.trigger({additionalScope:{t3_action:"close",t3_choice:null}});
}
return t3_roles_action.trigger({additionalScope:{t3_action:"open_project",t3_choice:null}});
```

</details>

<details><summary>t3_reconcile_event.events.click.src / 6ded2210 / run / debounce 0 ms</summary>

SHA-256 <code>88adee2f8912d62794244e4efbf75cc1fd4b7f3ff294a4e424ba2bca077d2ca1</code> (UTF-8, senza LF finale).

```js
return t3_roles_action.trigger({additionalScope:{t3_action:"check_event",t3_choice:null}});
```

</details>

### Wiring T2 Retool

**Fotografia storica T2.** I 17 campi e le 16 aggiunte pianificate descrivono il lotto originario con le successive sostituzioni R01/R02. Per gli oggetti modificati dall’export 63 il [cablaggio corrente T3](#cablaggio-corrente-t3) sostituisce le sorgenti di questa tabella. I riferimenti storici identificano le prove dell’epoca.

| Oggetto | Proprietà | ID handler | Fonte |
| --- | --- | --- | --- |
| `confirm_event` | `query` | — | R02 `postimage/confirm_event.js` |
| `btn_edit` | `events.click.src` | `c11af1ad` | Base `postimage/btn_edit.js` |
| `btn_cancel_edit` | `events.click.src` | `0b517d3e` | Base `postimage/btn_cancel_edit.js` |
| `btn_nav_home` | `events.click.src` | `fe9f8378` | Base `postimage/btn_nav_home.js` |
| `btn_nav_events` | `events.click.src` | `fe9f8378` | Base `postimage/btn_nav_events.js` |
| `btn_nav_anagrafiche` | `events.click.src` | `fe9f8378` | Base `postimage/btn_nav_anagrafiche.js` |
| `button_handle_attivita` | `events.click.src` | `44bb8471` | Base `postimage/button_handle_attivita.js` |
| `btn_cancel_input_home` | `events.click.src` | `0b517d3e` | Base `postimage/btn_cancel_input_home.js` |
| `btn_command_go_events` | `events.click.src` | `4af043fc` | Base `postimage/btn_command_go_events.js` |
| `input_home` | `events.change.src` | `6a93bb9b` | Base `postimage/input_home.js` |
| `btn_command_create_project` | `events.click.src` | `eeeea328` | Base `postimage/btn_command_create_project.js` |
| `btn_command_create_entity` | `events.click.src` | `656da0f4` | Base `postimage/btn_command_create_entity.js` |
| `sintesi` | `value` | — | Base `postimage/sintesi.value.txt` |
| `feedback_resume` | `value` | — | Base `postimage/feedback_resume.value.txt` |
| `button_input_confirm` | `disabled` | — | Base `postimage/button_input_confirm.disabled.txt` |
| `insert_event` | `config` | — | Base `postimage/insert_event.config.json` |
| `update_event` | `config` | — | Base `postimage/update_event.config.json` |

#### Disabled del cablaggio T2, riletto al passo 8

Membro `postimage/button_input_confirm.disabled.txt`, 510 byte, SHA-256 `ff5f79b793b0dfd5a118f05be22d87392caf359080697cb40deee33d69eee6f0` (senza terminatore finale). EOL di visualizzazione secondo il Markdown.

```js
{{ t2_form.value?.invalid === true || !input_analysis_result.value?.readiness?.canConfirm || confirm_event.isFetching || ["project", "entity"].some(layer => { const entry = input_analysis_result.value?.association?.[layer]; const value = layer === "project" ? select_inline_inactive_project.value : select_inline_inactive_entity.value; return entry?.requiresDecision && ![entry.choiceValues?.link, entry.choiceValues?.skip].some(token => typeof token === "string" && token.length > 0 && token === value); }) }}
```

#### Pannello di correlazione

**DOCUMENTATO.** La matrice dei binding funzionali deriva da `postimage/t2_ui.json` del lotto base. Sono esclusi gli ordinali e le varianti nominali superati dalle osservazioni effettive. Le espressioni sotto sono fonte documentale per i campi indicati. Un export integrale con tutte le proprietà correnti resta NON ACQUISITO.

```json
{
  "t2_operation": {
    "type": "Temporary state",
    "initialValue": null
  },
  "t2_form": {
    "type": "Transformer",
    "source": "postimage/t2_form.js"
  },
  "t2_operation_action": {
    "type": "JavaScript query",
    "source": "postimage/t2_operation_action.js",
    "additionalScope": [
      "t2_action",
      "t2_choice"
    ],
    "updateSetValueDynamically": true,
    "runWhenPageLoads": false,
    "runWhenModelUpdates": false,
    "showSuccessToaster": false,
    "showFailureToaster": false
  },
  "container_t2_correlation": {
    "type": "Container",
    "parent": "container_inactive_associations",
    "hidden": "{{ !t2_form.value?.visible }}",
    "maintainSpaceWhenHidden": false,
    "showHeader": false,
    "heightType": "auto"
  },
  "btn_t2_toggle": {
    "type": "Button",
    "parent": "container_t2_correlation",
    "text": "{{ t2_form.value?.expanded ? \"Chiudi correlazione\" : \"Correlazione\" }}",
    "disabled": "{{ confirm_event.isFetching }}",
    "click": "return t2_operation_action.trigger({additionalScope:{t2_action:\"toggle\",t2_choice:null}});"
  },
  "select_t2_mode": {
    "type": "Select",
    "parent": "container_t2_correlation",
    "label": "Correlazione",
    "itemMode": "mapped",
    "dataSource": "{{ t2_form.value?.modes || [] }}",
    "mappedLabel": "{{ item.label }}",
    "mappedValue": "{{ item.value }}",
    "defaultValue": "{{ t2_form.value?.mode || \"keep\" }}",
    "allowCustomValue": false,
    "allowClear": false,
    "hidden": "{{ !t2_form.value?.visible || !t2_form.value?.expanded }}",
    "maintainSpaceWhenHidden": false,
    "disabled": "{{ confirm_event.isFetching }}",
    "change": "return t2_operation_action.trigger({additionalScope:{t2_action:\"mode\",t2_choice:select_t2_mode.value}});"
  },
  "select_t2_operation": {
    "type": "Select",
    "parent": "container_t2_correlation",
    "label": "Operazione · evento associato",
    "itemMode": "mapped",
    "dataSource": "{{ t2_form.value?.options || [] }}",
    "mappedLabel": "{{ item.label }}",
    "mappedValue": "{{ item.id }}",
    "defaultValue": "{{ t2_form.value?.selectedId ?? null }}",
    "allowCustomValue": false,
    "allowClear": true,
    "hidden": "{{ !t2_form.value?.existing }}",
    "maintainSpaceWhenHidden": false,
    "disabled": "{{ confirm_event.isFetching || t2_form.value?.loading }}",
    "change": "return t2_operation_action.trigger({additionalScope:{t2_action:\"select\",t2_choice:select_t2_operation.value}});"
  },
  "btn_t2_archive": {
    "type": "Button",
    "parent": "container_t2_correlation",
    "text": "{{ t2_form.value?.archive ? \"Torna alle operazioni ordinarie\" : \"Consulta eventi ERROR\" }}",
    "hidden": "{{ !t2_form.value?.existing }}",
    "maintainSpaceWhenHidden": false,
    "disabled": "{{ confirm_event.isFetching || t2_form.value?.loading }}",
    "click": "return t2_operation_action.trigger({additionalScope:{t2_action:\"scope\",t2_choice:null}});"
  },
  "btn_t2_more": {
    "type": "Button",
    "parent": "container_t2_correlation",
    "text": "Carica altri eventi",
    "hidden": "{{ !t2_form.value?.more }}",
    "maintainSpaceWhenHidden": false,
    "disabled": "{{ confirm_event.isFetching || t2_form.value?.loading }}",
    "click": "return t2_operation_action.trigger({additionalScope:{t2_action:\"more\",t2_choice:null}});"
  },
  "txt_t2_catalogue": {
    "type": "Text",
    "parent": "container_t2_correlation",
    "format": "plainText",
    "value": "{{ t2_form.value?.status || \"\" }}",
    "hidden": "{{ !t2_form.value?.existing || !t2_form.value?.status }}",
    "maintainSpaceWhenHidden": false
  }
}
```

**VERIFICATO LIVE per le proprietà rilevate.** Il pannello è figlio di `container_inactive_associations`. Nell’export intermedio ha ordinale 1, prima delle due scelte anagrafiche. Ordine figli osservato: toggle, catalogue, more, archive, operation, mode. Pannello e sei figli sono stati impostati a Width Fill. Toggle, Archivio e Carica altri usano Outline. Il passo 8 ha riletto Hidden dinamico, Disabled del pulsante di conferma e Click preservato. La mappatura della Select modalità risulta corretta al passo 7 dopo il residuo dell’istantanea intermedia. L’ordine Safari e il residuo AL-05 sono nel [Preview](06_LOGOS_View_Preview_System.md#correlazione-e-feedback-t2).

#### Stato delle proprietà dopo il cablaggio R01

- Il passo 7 documenta il confronto in editor degli undici handler e dei Value di `sintesi` e `feedback_resume`. Dopo ricarica indipendente dal buffer, sono stati riscontrati risorse, metodi, URL e filtro `status=eq.NEW`, body Raw, tre header, scope, modalità manuale e notifiche delle due query REST ordinarie.
- Il passo 8 documenta Hidden dinamico del container e Disabled effettivo del pulsante, con Click preesistente preservato. Pannello e sei figli impostati a Width Fill. Toggle, Archivio e Carica altri usano Outline. Il container ha ordinale 1 nell’export 57 e l’albero dopo il tentativo singolo lo mostra ancora prima delle due scelte anagrafiche. L’ordine interno esportato è toggle, catalogue, more, archive, operation, mode. L’ordine nominale della base e quello effettivamente osservato in Safari hanno provenienze distinte.
- Il mapper `select_t2_mode` aveva un residuo di completamento nell’istantanea del 3 dicembre. Il passo 7 riferisce mappatura corretta e variante Outline autorizzata. R02 ha toccato la query combinata e il coordinatore. La verifica T2 si fermò al perimetro descritto. Per posizioni e proprietà aggiornate consultare il [registro T3](04_LOGOS_Retool_Architecture.md#componenti-e-posizioni-t3).

#### Transformer e coordinatore del pannello

I due corpi seguenti appartengono al lotto base verificato al passo 5 di R01. `t2_form` è rimasto invariato tra gli export 60 e 63. Il sorgente corrente di `t2_operation_action` si trova nel [cablaggio T3](#cablaggio-corrente-t3).

`postimage/t2_form.js` · SHA-256 `8a85f63ca73d4cc7d009596fc2031e754b01ef4735294f0a52420c1093ccfe02`

```js
const editing = {{ edit_mode.data === true }};
const original = {{ editing_event.data }};
const saved = {{ t2_operation.value }};
const analysis = {{ input_analysis_result.value }};
const home = {{ ui_state.value?.view === "home" }};
const key = editing ? original?.id : "new";
const draft = saved?.key === key ? saved : null;
const mode = draft?.mode || "keep";
const currentReference = editing ? original?.reference_id : null;
const raw = String(original?.raw_input ?? "").replace(/\s+/g," ").trim();
const currentLabel = raw && !/^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(raw)
  ? raw.slice(0,82) : String(original?.type || "Evento").slice(0,32);
const selected = draft?.options?.find(option => option.id === draft.selectedId);
const summary = mode === "new" ? "Da aprire"
  : mode === "remove" ? "Da rimuovere"
  : mode === "existing" ? selected?.label || "Operazione da scegliere"
  : currentReference ? currentLabel : null;
const modes = [
  {value:"keep",label:currentReference ? "Mantieni correlazione" : "Nessun collegamento"},
  {value:"new",label:"Apri una nuova correlazione"},
  {value:"existing",label:"Collega a un’operazione esistente"},
  ...(currentReference ? [{value:"remove",label:"Rimuovi correlazione"}] : [])
];
const visible = home && Boolean(analysis?.analysis && analysis?.mode?.effectiveIsInputFlow &&
  !analysis?.mode?.effectiveIsCommandFlow);
const existing = visible && draft?.expanded === true && mode === "existing";
return { visible, existing, expanded:draft?.expanded === true, mode, modes, summary,
  options:draft?.options || [], selectedId:draft?.selectedId || null,
  archive:draft?.archive === true, loading:draft?.loading === true,
  more:existing && !draft.loading && (draft.more || draft.error || draft.offset === 0),
  invalid:mode === "existing" && (!selected || draft?.loading === true),
  status:draft?.loading ? "Caricamento operazioni…"
    : draft?.error ? "Elenco indisponibile."
    : existing && draft.offset > 0 && !draft.options.length ? "Nessuna operazione in questo elenco." : ""
};
```

`postimage/t2_operation_action.js` · SHA-256 `8494f9dcd47ee0bdbe4b93b9af48bc87005dced8ee50b48b67287890fc6c6788`

```js
// T2 drafts are scoped to one event or the current new-event form.
if (window.__logosEventConfirmPending || ui_state.value?.view !== "home" ||
    !input_analysis_result.value?.mode?.effectiveIsInputFlow ||
    !input_analysis_result.value?.analysis) return;

const key = edit_mode.data === true ? editing_event.data?.id : "new";
if (!key) return;
const cursorView = () => ui_state.value?.view === "home" &&
  (edit_mode.data === true ? editing_event.data?.id : "new") === key;
const previous = window.__logosT2Draft;
const current = previous?.key === key ? previous :
  { key, expanded: false, mode: "keep", selectedId: null, options: [], archive: false,
    offset: 0, more: false, loading: false, error: false };
const publish = next => {
  window.__logosT2Draft = next;
  return t2_operation.setValue(next);
};
const notify = message => utils.showNotification({
  title: "Correlazione", description: message, notificationType: "warning"
});
const validId = value => typeof value === "string" &&
  /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);

if (t2_action === "toggle") {
  return publish({ ...current, expanded: !current.expanded, loading: false });
}
if (!current.expanded) return;

if (t2_action === "select") {
  if (current.mode !== "existing" || current.loading) return;
  const id = t2_choice || null;
  if (id === current.selectedId || (id && !current.options.some(option => option.id === id))) return;
  return publish({ ...current, selectedId: id });
}

let base;
if (t2_action === "mode") {
  if (!["keep","new","existing","remove"].includes(t2_choice) || t2_choice === current.mode) return;
  if (t2_choice === "remove" && !validId(editing_event.data?.reference_id)) return;
  base = { ...current, mode: t2_choice, selectedId: null, options: [], archive: false,
    offset: 0, more: false, loading: false, error: false };
  if (base.mode !== "existing") return publish(base);
} else if (t2_action === "scope" && current.mode === "existing") {
  base = { ...current, archive: !current.archive, selectedId: null, options: [],
    offset: 0, more: false, error: false };
} else if (t2_action === "more" && current.mode === "existing" &&
           !current.loading && (current.more || current.error || current.offset === 0)) {
  base = { ...current, error: false };
} else return;

const pending = { ...base, loading: true };
const isCurrent = () => window.__logosT2Draft === pending && cursorView();
await publish(pending);
if (!isCurrent()) return;
try {
  const pageSize = 50;
  const rows = await t2_lookup_events.trigger({ additionalScope: {
    t2_status_filter: pending.archive ? "eq.ERROR" : "in.(NEW,WRITTEN)",
    t2_offset: pending.offset
  }});
  if (!isCurrent()) return;
  const expectedStatuses = pending.archive ? ["ERROR"] : ["NEW","WRITTEN"];
  if (!Array.isArray(rows) || rows.length > pageSize + 1 ||
      rows.some(row => !validId(row?.reference_id) || !expectedStatuses.includes(row?.status))) {
    throw new Error("Risposta catalogo T2 inattesa");
  }
  const options = new Map(pending.options.map(option => [option.id, option]));
  for (const row of rows.slice(0,pageSize)) {
    if (options.has(row.reference_id)) continue;
    const raw = String(row.raw_input ?? "").replace(/\s+/g," ").trim();
    const label = [
      raw && !validId(raw) ? raw.slice(0,82) : String(row.type || "Evento").slice(0,32),
      String(row.event_date || row.created_at || "").slice(0,10) || null,
      pending.archive ? "evento ERROR" : null
    ].filter(Boolean).join(" · ");
    options.set(row.reference_id,{ id: row.reference_id, label });
  }
  await publish({ ...pending, loading: false, options: [...options.values()],
    offset: pending.offset + pageSize, more: rows.length > pageSize });
} catch {
  if (!isCurrent()) return;
  await publish({ ...pending, loading: false, error: true });
  notify("Elenco indisponibile. Mantieni il collegamento attuale o riapri la consultazione.");
}
```


#### Sorgenti degli handler T2

**Storico T2.** Gli undici handler seguenti provengono dal lotto base verificato nel confronto in editor al passo 6 del 4 dicembre. L’export 57 precede questo passaggio. Per i sorgenti correnti consultare gli [handler dell’export 63](#handler-esistenti-modificati).

<a id="handler-t2-btn_edit"></a>

##### `btn_edit`

`events.click.src` · ID `c11af1ad` · SHA-256 sorgente `966887c98f6163f552fb1bfc1207fc1507d6e504924d0e2988f349843cca701f`.

```js
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
const original = JSON.parse(JSON.stringify(item ?? null));
const validUuid = value => typeof value === "string" &&
  /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);
if (!validUuid(original?.id) || original.status !== "NEW" ||
    !Object.prototype.hasOwnProperty.call(original,"reference_id") ||
    (original.reference_id !== null && !validUuid(original.reference_id))) {
  utils.showNotification({title:"Evento non verificabile",description:"Ricarica la lista e riapri il NEW.",notificationType:"warning"});
  return;
}
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;

window.__logos_editing_event_value = original;
const loadedEvent = await editing_event.trigger();
if (window.__logosAnalysisEpoch !== epoch || loadedEvent?.id !== original.id) return;
window.__logos_edit_mode_value = true;
const loadedEditMode = await edit_mode.trigger();
if (window.__logosAnalysisEpoch !== epoch || loadedEditMode !== true) return;
await ui_state.setValue({...ui_state.value,view:"home",analysis:null});
if (window.__logosAnalysisEpoch !== epoch) return;
container_events_list.setHidden(true);
container_feedback.setHidden(true);
container_home.setHidden(false);
container_input.setHidden(false);
window.__logosOwnedInputWrite = {raw:original.raw_input || "",epoch:window.__logosAnalysisEpoch};
await input_home.setValue(original.raw_input || "");
// setValue may emit change: let that new owner complete the analysis instead.
if (window.__logosAnalysisEpoch !== epoch) return;
await input_raw.setValue(original.raw_input || "");
if (window.__logosAnalysisEpoch !== epoch) return;
await select_project.setValue(original.project_id || null);
if (window.__logosAnalysisEpoch !== epoch) return;
await select_entity.setValue(original.entity_id || null);
if (window.__logosAnalysisEpoch !== epoch) return;
return trigger_parse_debounced.trigger({additionalScope:{
  analysis_revision_id:String(epoch),
  analysis_expected_context:JSON.stringify(["home",true,loadedEvent])
}});
```

<a id="handler-t2-btn_cancel_edit"></a>

##### `btn_cancel_edit`

`events.click.src` · ID `0b517d3e` · SHA-256 sorgente `bb7a97c125c639bfc3cae9d6ea1f131c102c3561243ea848b5add88e91c90c19`.

```js
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


// --- CANCEL / RETURN CONTEXTUAL ---

const wasEditMode = Boolean(edit_mode.data);
const targetView = wasEditMode ? "events" : "home";

// 1. Ferma eventuale debounce pendente
if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

// 2. Ferma eventuale timer feedback pendente
if (window.__logos_feedback_timer) {
  clearTimeout(window.__logos_feedback_timer);
  window.__logos_feedback_timer = null;
}

// 3. Esci sempre da edit mode
window.__logos_edit_mode_value = false;
await edit_mode.trigger();
if (window.__logosAnalysisEpoch !== epoch) return;

// 4. Svuota evento in modifica
window.__logos_editing_event_value = null;
await editing_event.trigger();
if (window.__logosAnalysisEpoch !== epoch) return;

// 5. Reset input
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;
await input_raw.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;

// 6. Reset select
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// 7. Reset parsed/state controllato
ui_state.setValue({
  ...ui_state.value,
  view: targetView,
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

// 8. Routing UI contestuale
container_input.setHidden(true);
container_feedback.setHidden(true);

if (targetView === "events") {
  container_home.setHidden(true);
  container_events_list.setHidden(false);
} else {
  container_events_list.setHidden(true);
  container_home.setHidden(false);
}
```

<a id="handler-t2-btn_nav_home"></a>

##### `btn_nav_home`

`events.click.src` · ID `fe9f8378` · SHA-256 sorgente `3e9dc28faa48bb8c49ca308054992a51b0426ba0538d4a64428409fc3d1d2cb4`.

```js
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


ui_state.setValue({
  ...ui_state.value,
  view: "home"
});

container_home.setHidden(false);
container_input.setHidden(!input_raw.value);
container_events_list.setHidden(true);
container_feedback.setHidden(true);
if (String(input_home.value || "").trim()) return trigger_parse_debounced.trigger({additionalScope:{analysis_revision_id:String(epoch)}});
```

<a id="handler-t2-btn_nav_events"></a>

##### `btn_nav_events`

`events.click.src` · ID `fe9f8378` · SHA-256 sorgente `45c0c588e997580f03ffa0e6f65d1526069d72ac7ea4525ad68b2a91b4dbe010`.

```js
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


ui_state.setValue({
  ...ui_state.value,
  view: "events"
});

container_home.setHidden(true);
container_input.setHidden(true);
container_feedback.setHidden(true);
container_events_list.setHidden(false);

await events_new.trigger();
if (window.__logosAnalysisEpoch !== epoch) return;
```

<a id="handler-t2-btn_nav_anagrafiche"></a>

##### `btn_nav_anagrafiche`

`events.click.src` · ID `fe9f8378` · SHA-256 sorgente `6f325c834e696b03896db0679e1a6da7d95b11ed321a3428cefa4ea9df43f698`.

```js
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


await state_edit_project_anag.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;
await state_edit_entity_anag.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;

container_home.setHidden(true);
container_events_list.setHidden(true);
container_input.setHidden(true);
container_feedback.setHidden(true);

ui_state.setValue({
  ...ui_state.value,
  view: "anagrafiche"
});

await Promise.all([
  projects_list.trigger(),
  entities_list.trigger()
]);
if (window.__logosAnalysisEpoch !== epoch) return;

table_projects_anag.clearSelection();
table_entities_anag.clearSelection();
```

<a id="handler-t2-button_handle_attivita"></a>

##### `button_handle_attivita`

`events.click.src` · ID `44bb8471` · SHA-256 sorgente `58242ab53bf028a796d2d25c8c407fd5a4850e3efae33aef12c5bc9b6580d3d4`.

```js
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


await ui_state.setValue({...ui_state.value,view:"events"});
if (window.__logosAnalysisEpoch !== epoch) return;
container_events_list.setHidden(false)
container_home.setHidden(true)
```

<a id="handler-t2-btn_cancel_input_home"></a>

##### `btn_cancel_input_home`

`events.click.src` · ID `0b517d3e` · SHA-256 sorgente `cdeff8383e0d2d223b8f16dd10a463975713d8a9e26780a61fb1a14e59e266cc`.

```js
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


// --- TORNA ALLA HOME / ANNULLA INPUT NUOVO ---

// 1. Ferma eventuale debounce pendente
if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

// 2. Chiudi micro-editor e suggestion project
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

// 3. Chiudi micro-editor e suggestion entity
entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

await select_new_project_type_inline.clearValue();
if (window.__logosAnalysisEpoch !== epoch) return;
await select_new_entity_type_inline.clearValue();
if (window.__logosAnalysisEpoch !== epoch) return;
await select_command_project_type.clearValue();
if (window.__logosAnalysisEpoch !== epoch) return;
await select_command_entity_type.clearValue();
if (window.__logosAnalysisEpoch !== epoch) return;

// 4. Reset input principale e adapter tecnico
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;
await input_raw.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;

// 5. Reset select decisionali
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// 6. Reset parsed/state controllato
ui_state.setValue({
  ...ui_state.value,
  view: "home",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_text: null,
  feedback_project: null
});

// 7. Torna alla home
container_input.setHidden(true);
container_home.setHidden(false);
container_feedback.setHidden(true);
container_events_list.setHidden(true);
```

<a id="handler-t2-btn_command_go_events"></a>

##### `btn_command_go_events`

`events.click.src` · ID `4af043fc` · SHA-256 sorgente `e1d27bc3ebe3db671a54ea197eb3db2d78d6cd48774e38e1c2a1534a57bbf08f`.

```js
// Invalidate analysis and any exceptional consent before the first await.
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (window.__logosT2Draft) {
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== epoch) return;
}
if (window.__parseTimer) clearTimeout(window.__parseTimer);
if (window.__logosEditTimer0) clearTimeout(window.__logosEditTimer0);
if (window.__logosEditTimer150) clearTimeout(window.__logosEditTimer150);
window.__parseTimer = null;
if (window.__logosAnalysisDelayResolve) window.__logosAnalysisDelayResolve(false);
window.__logosAnalysisDelayResolve = null;
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;


// --- COMMAND INTENT: GUIDE TO EVENTS LIST ---

// Ferma eventuale debounce pendente
if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

// Reset input principale
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;
await input_raw.setValue("");
if (window.__logosAnalysisEpoch !== epoch) return;

// Reset command inputs
input_command_project_name.clearValue?.();
input_command_entity_name.clearValue?.();

// Reset micro-editor
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

// Reset select
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// Stato UI
ui_state.setValue({
  ...ui_state.value,
  view: "events",
  status: "idle",
  feedback_mode: null,
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

// Aggiorna eventi se disponibile
await events_new.trigger?.();
if (window.__logosAnalysisEpoch !== epoch) return;

// Vai alla lista eventi
container_input.setHidden(true);
container_home.setHidden(true);
container_feedback.setHidden(true);
container_events_list.setHidden(false);
```

<a id="handler-t2-input_home"></a>

##### `input_home`

`events.change.src` · ID `6a93bb9b` · SHA-256 sorgente `8806b6ec8e71211e62385604520675d44af78b49b04bb872f0a720dc3fec5186`.

```js
const value = String(input_home.value || "");
const ownedWrite = window.__logosOwnedInputWrite;
window.__logosOwnedInputWrite = null;
if (ownedWrite?.raw === value && ownedWrite.epoch === window.__logosAnalysisEpoch) return;
const epoch = (window.__logosAnalysisEpoch || 0) + 1;
window.__logosAnalysisEpoch = epoch;
window.__logosConsentEpoch = (window.__logosConsentEpoch || 0) + 1;
window.__logosPendingConsent = null;
if (!value.trim()) {
  if (window.__logosT2Draft) {
    window.__logosT2Draft = null;
    await t2_operation.setValue(null);
    if (window.__logosAnalysisEpoch !== epoch) return;
  }
}
await analysis_revision.setValue(String(epoch));
if (window.__logosAnalysisEpoch !== epoch) return;
await event_confirmation.setValue(null);
if (window.__logosAnalysisEpoch !== epoch) return;

await input_raw.setValue(value);
if (window.__logosAnalysisEpoch !== epoch || input_home.value !== value) return;
if (value.trim()) {
  await ui_state.setValue({...ui_state.value,view:"home"});
  if (window.__logosAnalysisEpoch !== epoch) return;
  container_events_list.setHidden(true);
  container_feedback.setHidden(true);
  container_home.setHidden(false);
  container_input.setHidden(false);
}
return trigger_parse_debounced.trigger({additionalScope:{analysis_revision_id:String(epoch)}});
```

<a id="handler-t2-btn_command_create_project"></a>

##### `btn_command_create_project`

`events.click.src` · ID `eeeea328` · SHA-256 sorgente `76e719dfcdadfaee3e498c5a83a4a382a38a1ada0477d4eb6550e0e1517b677b`.

```js
const commandEpoch = window.__logosAnalysisEpoch;
const commandSnapshot = analysis_snapshot.value;
if (!commandSnapshot || commandSnapshot.revision !== String(commandEpoch) || edit_mode.data === true) return;
// --- COMMAND INTENT: CREATE PROJECT ---

const candidateName = commandSnapshot.command?.candidateName;
const typedName = input_command_project_name.value;

const projectName = String(candidateName || typedName || "")
  .trim()
  .replace(/\s+/g, " ");

if (!projectName) {
  utils.showNotification({
    title: "Nome progetto mancante",
    description: "Inserisci il nome del progetto da creare.",
    notificationType: "warning"
  });
  return;
}

// Sicurezza: non creare se command_intent_state segnala elemento già esistente
if (commandSnapshot.command?.canExecute !== true) {
  utils.showNotification({
    title: "Creazione non disponibile",
    description: commandSnapshot.command?.guideMessage || "Il comando non può essere eseguito.",
    notificationType: "warning"
  });
  return;
}

let creation;
try {
  creation = await create_anagrafica.trigger({
    additionalScope: { anagKind: "project", anagName: projectName, anagType: select_command_project_type.value }
  });
} catch {
  creation = null;
}
if (window.__logosAnalysisEpoch !== commandEpoch) return;
if (creation?.ok !== true || !creation.record?.id) {
  utils.showNotification({
    title: "Creazione non confermata",
    description: creation?.message || "Esito incerto. Verifica l'anagrafica prima di riprovare.",
    notificationType: creation?.code === "DUPLICATE" || creation?.code === "INVALID_INPUT" ? "warning" : "error"
  });
  return;
}

// Pulizia input command / suggestion
input_command_project_name.clearValue?.();
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

await select_new_project_type_inline.clearValue();
await select_new_entity_type_inline.clearValue();
await select_command_project_type.clearValue();
await select_command_entity_type.clearValue();

// Reset input principale
if (window.__logosT2Draft) {
  const t2ResetEpoch = window.__logosAnalysisEpoch;
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== t2ResetEpoch) return;
}
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
await input_raw.setValue("");

// Reset select
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

const feedbackEpoch = window.__logosAnalysisEpoch;
// Feedback strutturale tramite container_feedback esistente.
// Importante: preparare tutto lo stato feedback PRIMA di mostrare il container.
const nextFeedbackState = {
  ...ui_state.value,
  view: "feedback",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_mode: "project_created",
  feedback_text: "Progetto creato",
  feedback_project: projectName,
  feedback_summary: {
    type: "Progetto",
    date: "—",
    amount: "—",
    project: projectName,
    entity: "—",
    text: creation.refresh === "ok" ? "Nuovo progetto creato correttamente." : creation.message
  }
};

await ui_state.setValue(nextFeedbackState);

// Lascia un micro-tick a Retool per applicare ui_state prima di rendere visibile il feedback.
// Evita il flash del contenuto fallback/evento generico.
await new Promise((resolve) => setTimeout(resolve, 0));
if (window.__logosAnalysisEpoch !== feedbackEpoch) return;

// Routing UI
container_input.setHidden(true);
container_home.setHidden(true);
container_feedback.setHidden(false);
container_events_list.setHidden(true);

// Ritorno controllato alla Home dopo feedback strutturale
setTimeout(() => {
if (window.__logosAnalysisEpoch !== feedbackEpoch) return;
ui_state.setValue({
  ...ui_state.value,
  view: "home",
  status: "idle",
  feedback_mode: null,
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

  container_feedback.setHidden(true);
  container_input.setHidden(true);
  container_events_list.setHidden(true);
  container_home.setHidden(false);

  focus_input_home.trigger?.();
}, 1800);
```

<a id="handler-t2-btn_command_create_entity"></a>

##### `btn_command_create_entity`

`events.click.src` · ID `656da0f4` · SHA-256 sorgente `1bf11d157c6d982fbef98c1d58bfe272508308c086f0b61f4a4438346576f89a`.

```js
const commandEpoch = window.__logosAnalysisEpoch;
const commandSnapshot = analysis_snapshot.value;
if (!commandSnapshot || commandSnapshot.revision !== String(commandEpoch) || edit_mode.data === true) return;
// --- COMMAND INTENT: CREATE ENTITY ---

const candidateName = commandSnapshot.command?.candidateName;
const typedName = input_command_entity_name.value;

const entityName = String(candidateName || typedName || "")
  .trim()
  .replace(/\s+/g, " ");

if (!entityName) {
  utils.showNotification({
    title: "Nome entità mancante",
    description: "Inserisci il nome dell’entità da creare.",
    notificationType: "warning"
  });
  return;
}

// Sicurezza: non creare se command_intent_state segnala elemento già esistente
if (commandSnapshot.command?.canExecute !== true) {
  utils.showNotification({
    title: "Creazione non disponibile",
    description: commandSnapshot.command?.guideMessage || "Il comando non può essere eseguito.",
    notificationType: "warning"
  });
  return;
}

let creation;
try {
  creation = await create_anagrafica.trigger({
    additionalScope: { anagKind: "entity", anagName: entityName, anagType: select_command_entity_type.value }
  });
} catch {
  creation = null;
}
if (window.__logosAnalysisEpoch !== commandEpoch) return;
if (creation?.ok !== true || !creation.record?.id) {
  utils.showNotification({
    title: "Creazione non confermata",
    description: creation?.message || "Esito incerto. Verifica l'anagrafica prima di riprovare.",
    notificationType: creation?.code === "DUPLICATE" || creation?.code === "INVALID_INPUT" ? "warning" : "error"
  });
  return;
}

// Pulizia input command / suggestion
input_command_entity_name.clearValue?.();
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

await select_new_project_type_inline.clearValue();
await select_new_entity_type_inline.clearValue();
await select_command_project_type.clearValue();
await select_command_entity_type.clearValue();

// Reset input principale
if (window.__logosT2Draft) {
  const t2ResetEpoch = window.__logosAnalysisEpoch;
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
  if (window.__logosAnalysisEpoch !== t2ResetEpoch) return;
}
window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
await input_raw.setValue("");

// Reset select
select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

const feedbackEpoch = window.__logosAnalysisEpoch;
// Feedback strutturale provvisorio tramite container_feedback esistente
await ui_state.setValue({
  ...ui_state.value,
  view: "feedback",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_mode: "entity_created",
  feedback_text: "Entità creata",
  feedback_project: null,
  feedback_summary: {
    type: "Entità",
    date: "—",
    amount: "—",
    project: "—",
    entity: entityName,
    text: creation.refresh === "ok" ? "Nuova entità creata correttamente." : creation.message
  }
});

await new Promise(resolve => setTimeout(resolve, 0));
if (window.__logosAnalysisEpoch !== feedbackEpoch) return;

// Routing UI
container_input.setHidden(true);
container_home.setHidden(true);
container_feedback.setHidden(false);
container_events_list.setHidden(true);

// Ritorno controllato alla Home dopo feedback strutturale
setTimeout(() => {
if (window.__logosAnalysisEpoch !== feedbackEpoch) return;
  ui_state.setValue({
    ...ui_state.value,
    view: "home",
    status: "idle",
    feedback_mode: null,
    feedback_text: null,
    feedback_project: null,
    feedback_summary: null
  });

  container_feedback.setHidden(true);
  container_input.setHidden(true);
  container_events_list.setHidden(true);
  container_home.setHidden(false);

  focus_input_home.trigger?.();
}, 1800);
```

### Verifiche e limiti T2

**VERIFICATO LIVE nel perimetro UAT della Draft.** L’esito combina interazione utente, log applicativi e riscontri indipendenti. Gli orari sono CET.

| Caso | Esito e riscontro |
| --- | --- |
| Desktop R01 · apertura con primo NEW | 4 dicembre 06:33:57. Una RPC, due riscontri e ritorno Home. La risposta nativa per colonne conteneva un UUID per campo. |
| Desktop R01 · apertura da NEW esistente | 06:34–06:35. Il POST ordinario ha creato un NEW scollegato. La RPC ha aperto l’operazione sullo stesso ID evento, con entrambi i riscontri e ritorno alla lista. |
| Desktop R01 · solo legame | NULL → A → B → NULL. Una RPC e un GET per conferma. Ultimo sgancio alle 06:38:27. |
| Desktop R01 · ultima ancora | Rimozione rifiutata. Input, snapshot, stato e riferimento conservati. Il callback non ha esposto il codice SQLSTATE. |
| Safari R02 · combinata | 5 dicembre. Feedback di successo confermato dall’utente. Timestamp evento 13:03:52.456. Statistiche del ruolo dedicato: una chiamata e una riga. GET 200 alle 13:03:54.517 e SELECT indipendente alle 13:05:35.059548. |

La prova desktop di lettura per un’operazione assente aveva restituito `{"id":[]}`. Nel Debug d’edit si osservano avvisi su valori null delle Select anagrafiche, di provenienza storica non qualificata. Il precedente tentativo REST combinato R01 è storico e si è chiuso con 42804, senza modifica parziale. [Riscontro Supabase](LOGOS_SUPABASE_RUNTIME_REAL.md#riscontro-uat-del-5-dicembre-2026) · [Impedimento storico Data API](LOGOS_SUPABASE_RUNTIME_REAL.md#impedimento-storico-della-data-api)

**DOCUMENTATO come evidenza di preparazione.** Manifest R02 13/13, diff bidirezionale 2/2 e simulazioni mirate 29/29. EXPLAIN senza ANALYZE ha qualificato i bind sul ruolo. Questi esiti sono distinti dalla scrittura Safari.

**NON VERIFICATO.** Forma esatta del callback Debug Safari, causa del ritorno iniziale alla Home, concorrenza sul solo contenuto. Le tre fixture e le due operazioni consumano il contingente autorizzato. Publish e fixture hanno decisioni proprie.


## Configurazione effettiva Retool M05/T1

App Classic `Logos` in Draft, UUID `18ea4684-29de-11f1-b868-0b05f2d402b2`, `page1`. Acquisizione nativa di sola lettura `Logos (53).json`, SHA-256 `ab01d82c612e39eb4f89c3a2da7f3a82312d9070f7a28453807f25df6185b3e3`, 616951 byte, 182 oggetti. Timestamp della versione `2026-11-27T12:52:12.219Z`. Draft non pubblicata.

### Passaggio dalle preimage alla configurazione effettiva

| Confronto | Esito |
| --- | --- |
| Export 51 → 53 | 162 → 182 oggetti, con 20 aggiunte previste, 20 proprietà R04 su 12 oggetti esistenti, sei correzioni UTF-8 autorizzate e due ID Success generati da Retool. Le due PATCH sono dipendenze riusate. Altri 14 oggetti hanno differenze di solo `position2` per il layout. |
| Overlay R04.1 | Valori `text` e `ariaLabel` dei due pulsanti Gerarchia in Modifica riscontrati nei descrittori effettivi. |
| Export 52, storico | 182 oggetti, SHA-256 `a0f73a23ea5a573c0a8873b55a164f884e48dd36bc1bd239f8ac936670f5b975`. Antecedente alla rimozione dell’evento Entities `534f9d82` e al completamento dei quattro Select. |
| Export 52 → 53 | Due GET Global persistite (`screen=null`, `namespace=null`), notifiche successo/errore disattivate. Evento aggiuntivo `Click cell → update_entity_anag` rimosso da Nome di Entities. Wrapping abilitato e font locale Source Sans 3, 400, 21 px sui quattro Select. Cambio versione dell'editor 4.103.0 → 4.104.0. |

Native Classic mantiene `_dynamicRowHeights=true` con `_rowHeight=small`. Transformer `throttled`. Stack dei pannelli allineati `start` con larghezza dei figli `fill`. Ordine effettivo dell'Editor, dei pannelli e dei pulsanti verificato per parent e ordinali. Il valore serializzato dell'altezza dello stack del Select figli di Projects è 8. In Chrome il target interattivo dei Select è stato misurato a 45 px dopo la correzione del font. La misura CSS e il campo serializzato descrivono proprietà diverse.

### Collaudi e limiti

- Le GET Global hanno eseguito in una sessione indipendente. Anagrafiche si è aperta e il clic Nome in Entities ha aperto il dettaglio senza PATCH. Entrambe le query REST di aggiornamento hanno scritto A→C con HTTP 200 e una riga ciascuna, confermata dal readback indipendente.
- Safari iPhone 7/7 PASS funzionali, riportati dall'utente. Apertura Anagrafiche e, per Projects ed Entities, consultazione C, apertura del figlio A con ritorno e percorso Modifica → Mantieni → Annulla. La persistenza è stata provata nella prova REST. L'Anteprima Chrome a 390 px mostrava canvas vuoto.
- Leggibilità e disposizione in modalità chiara e dark adattiva **NON VERIFICATE**. Alcuni pulsanti si sovrappongono o cambiano riga o posizione durante l'uso. La Regia ha rinviato il perfezionamento grafico. Cleanup, conteggi e limiti della baseline in [Supabase Runtime](LOGOS_SUPABASE_RUNTIME_REAL.md#verifica-supabase-m05t1) e nel checkpoint. [Checkpoint M05/T1](https://chatgpt.com/library?file_id=libfile_fa071b6c4364819186fe70fba1d73e28&account_id=personal)

### Configurazione nativa completa degli oggetti T1

Trascrizione JSON decodificata dall'export 53. Contiene le 20 aggiunte, le 12 postimage, le due query PATCH riusate complete e i soli posizionamenti finali dei 14 oggetti esistenti toccati esclusivamente dal riordino dello stack. I valori JSON includono tutte le proprietà dei template pertinenti, gli script completi, le dipendenze per ID e le opzioni del motore. Le stringhe di script vanno lette come valori JSON (ad esempio `\n` diventa una nuova riga). Il riferimento alla risorsa rispetta il binding già in uso. Questo blocco è sorgente documentale. Il flusso con comportamento e responsabilità è in [Retool Architecture](04_LOGOS_Retool_Architecture.md#editor-anagrafico-corrente--gerarchie-m05t1).

SHA-256 del valore JSON in UTF-8, con newline LF e senza newline finale `773a1bf9a21fece7782b5c3224fdf6fd8893bfd13596963dfbdf8fb6505c4b47`.

```json
{
  "layout_only_position2": {
    "btn_cancel_entity_anag": {
      "col": 0,
      "container": "container_edit_entity_anag",
      "height": 1,
      "row": 1.2,
      "rowGroup": "body",
      "stackPosition": {
        "height": 38,
        "ordinal": 6,
        "width": 95,
        "widthType": "fixed"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 2
    },
    "btn_cancel_project_anag": {
      "col": 0,
      "container": "container_edit_project_anag",
      "height": 1,
      "row": 2.2,
      "rowGroup": "body",
      "stackPosition": {
        "height": 38,
        "ordinal": 6,
        "width": 95,
        "widthType": "fixed"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 2
    },
    "container_edit_entity_anag": {
      "col": 0,
      "container": "container_anagrafiche",
      "height": 0.2,
      "row": 52.599999999999994,
      "rowGroup": "body",
      "stackPosition": {
        "height": 152,
        "ordinal": 16,
        "width": 335,
        "widthType": "fill"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 6
    },
    "container_edit_project_anag": {
      "col": 0,
      "container": "container_anagrafiche",
      "height": 0.2,
      "row": 11.8,
      "rowGroup": "body",
      "stackPosition": {
        "height": 152,
        "ordinal": 8,
        "width": 335,
        "widthType": "fill"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 6
    },
    "entity_container_title": {
      "col": 0,
      "container": "container_anagrafiche",
      "height": 0.6,
      "row": 22.800000000000004,
      "rowGroup": "body",
      "stackPosition": {
        "height": 24,
        "ordinal": 9,
        "width": 84,
        "widthType": "auto"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 3
    },
    "input_search_entities_anag": {
      "col": 0,
      "container": "container_anagrafiche",
      "height": 0.2,
      "row": 23.6,
      "rowGroup": "body",
      "stackPosition": {
        "height": 40,
        "ordinal": 10,
        "width": 150,
        "widthType": "fixed"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 4
    },
    "input_search_projects_anag": {
      "col": 0,
      "container": "container_anagrafiche",
      "height": 0.2,
      "row": 23.400000000000002,
      "rowGroup": "body",
      "stackPosition": {
        "height": 8,
        "ordinal": 2,
        "width": 150,
        "widthType": "fixed"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 4
    },
    "projects_container_title": {
      "col": 0,
      "container": "container_anagrafiche",
      "height": 0.6,
      "row": 22.2,
      "rowGroup": "body",
      "stackPosition": {
        "height": 24,
        "ordinal": 1,
        "width": 84,
        "widthType": "auto"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 3
    },
    "select_edit_entity_status_anag": {
      "col": 0,
      "container": "container_edit_entity_anag",
      "height": 0.2,
      "row": 3.2,
      "rowGroup": "body",
      "stackPosition": {
        "height": 64,
        "ordinal": 1,
        "width": 99,
        "widthType": "fill"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 4
    },
    "select_edit_entity_type_anag": {
      "col": 0,
      "container": "container_edit_entity_anag",
      "height": 0.2,
      "row": 0.4,
      "rowGroup": "body",
      "stackPosition": {
        "height": 64,
        "ordinal": 0,
        "width": 295,
        "widthType": "fixed"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 4
    },
    "select_edit_project_status_anag": {
      "col": 0,
      "container": "container_edit_project_anag",
      "height": 0.2,
      "row": 4.2,
      "rowGroup": "body",
      "stackPosition": {
        "height": 8,
        "ordinal": 1,
        "width": 99,
        "widthType": "fill"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 4
    },
    "select_edit_project_type_anag": {
      "col": 0,
      "container": "container_edit_project_anag",
      "height": 0.2,
      "row": 0.4,
      "rowGroup": "body",
      "stackPosition": {
        "height": 64,
        "ordinal": 0,
        "width": 295,
        "widthType": "fixed"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 4
    },
    "text_edit_entity_status_anag": {
      "col": 0,
      "container": "container_edit_entity_anag",
      "height": 0.6,
      "row": 0.6000000000000001,
      "rowGroup": "body",
      "stackPosition": {
        "height": 24,
        "ordinal": 3,
        "width": 295,
        "widthType": "fixed"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 3
    },
    "text_edit_project_status_anag": {
      "col": 0,
      "container": "container_edit_project_anag",
      "height": 0.6,
      "row": 0.6000000000000001,
      "rowGroup": "body",
      "stackPosition": {
        "height": 24,
        "ordinal": 3,
        "width": 295,
        "widthType": "fixed"
      },
      "subcontainer": "00030",
      "tabNum": 0,
      "type": "stack",
      "width": 3
    }
  },
  "objects": {
    "btn_edit_entity_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793212356697",
      "folder": "",
      "id": "btn_edit_entity_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 1,
        "row": 51.599999999999994,
        "rowGroup": "body",
        "stackPosition": {
          "height": 40,
          "ordinal": 15,
          "width": 167.5,
          "widthType": "fixed"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "",
        "clickable": false,
        "disabled": "{{ !table_entities_anag.selectedRow?.id }}",
        "events": [
          {
            "event": "click",
            "id": "040f4799",
            "method": "run",
            "params": {
              "src": "\nconst id = table_entities_anag.selectedRow?.id;\n\nconst records = Array.isArray(entities_list.data)\n  ? entities_list.data\n  : [];\n\nconst record = records.find(r => r.id === id);\n\nif (!id || !record || !Object.prototype.hasOwnProperty.call(record, \"parent_entity_id\")) {\n  utils.showNotification({\n    title: \"Selezione non valida\",\n    description: \"Seleziona nuovamente un'entità.\",\n    notificationType: \"warning\"\n  });\n  return;\n}\n\n// Chiude l'eventuale modifica di un Progetto.\nawait state_edit_project_anag.setValue(null);\n\n// Azzera la scelta Stato prima di aprire la scheda.\nawait select_edit_entity_status_anag.setValue(\"__KEEP_STATUS__\");\nawait select_edit_entity_parent_anag.setValue(\"__KEEP_PARENT__\");\n\nawait state_hierarchy_entity_anag.setValue({ ...state_hierarchy_entity_anag.value, editId: id, editExpanded: false });\n\n// Conserva UUID e valori originali dell'Entità.\nawait state_edit_entity_anag.setValue({\n  id: record.id,\n  name: record.name,\n  type: record.type,\n  status: record.status,\n  parent_entity_id: record.parent_entity_id\n});\n\n// Compila il Nome.\nawait input_edit_entity_name_anag.setValue(\n  record.name ?? \"\"\n);\n\n// Compila la Tipologia conservando NULL e valori storici.\nawait select_edit_entity_type_anag.setValue(\n  record.type === \"\"\n    ? \"__EMPTY__\"\n    : record.type ?? \"__NULL__\"\n);\n\n// Q2B-3B: una sola lettura dedicata; errore esposto nel messaggio.\nawait entities_duplicate_check_anag.trigger();\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": false,
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "styleVariant": "solid",
        "submit": false,
        "submitTargetId": null,
        "text": "Modifica",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795726409111",
      "uuid": "723da6e7-9a1c-422a-998c-0a91e5891d01"
    },
    "btn_edit_entity_hierarchy_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795725117945",
      "folder": "",
      "id": "btn_edit_entity_hierarchy_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 6,
        "container": "container_edit_entity_anag",
        "height": 1,
        "row": 84.4,
        "rowGroup": "body",
        "stackPosition": {
          "height": 44,
          "ordinal": 4,
          "width": 186.66666666666666,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "{{ (() => {\n const source = state_edit_entity_anag.value;\n const selected = select_edit_entity_parent_anag.value;\n const chosen = selected === \"__KEEP_PARENT__\" ? source?.parent_entity_id : selected === \"__NO_PARENT__\" ? null : selected;\n const rows = hierarchy_entity_view_anag.value?.rows || [];\n const parent = chosen ? rows.find(r => String(r.id).toLowerCase() === String(chosen).toLowerCase()) : null;\n const summary = chosen === null ? \"Nessun superiore\" : parent ? \"Sotto \" + (String(parent.name || \"\").trim() || \"Senza nome\") : \"Superiore non verificato\";\n const pending = selected !== \"__KEEP_PARENT__\" && !Object.is(chosen, source?.parent_entity_id);\n const open = state_hierarchy_entity_anag.value?.editId === source?.id && state_hierarchy_entity_anag.value?.editExpanded;\n return (open ? \"Chiudi Gerarchia\" : \"Gerarchia\") + \" · \" + (pending ? \"Da salvare: \" : \"\") + summary;\n})() }}",
        "clickable": false,
        "disabled": false,
        "events": [
          {
            "event": "click",
            "id": "4d481cc2",
            "method": "run",
            "params": {
              "src": "const id = state_edit_entity_anag.value?.id;\nif (!id || id !== table_entities_anag.selectedRow?.id) return;\nconst old = state_hierarchy_entity_anag.value || {};\nawait state_hierarchy_entity_anag.setValue({ ...old, editId: id, editExpanded: old.editId === id ? !old.editExpanded : true });\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": false,
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "style": {},
        "styleVariant": "outline",
        "submit": false,
        "submitTargetId": null,
        "text": "{{ (() => {\n const source = state_edit_entity_anag.value;\n const selected = select_edit_entity_parent_anag.value;\n const chosen = selected === \"__KEEP_PARENT__\" ? source?.parent_entity_id : selected === \"__NO_PARENT__\" ? null : selected;\n const rows = hierarchy_entity_view_anag.value?.rows || [];\n const parent = chosen ? rows.find(r => String(r.id).toLowerCase() === String(chosen).toLowerCase()) : null;\n const summary = chosen === null ? \"Nessun superiore\" : parent ? \"Sotto \" + (String(parent.name || \"\").trim() || \"Senza nome\") : \"Superiore non verificato\";\n const pending = selected !== \"__KEEP_PARENT__\" && !Object.is(chosen, source?.parent_entity_id);\n const open = state_hierarchy_entity_anag.value?.editId === source?.id && state_hierarchy_entity_anag.value?.editExpanded;\n return (open ? \"Chiudi Gerarchia\" : \"Gerarchia\") + \" · \" + (pending ? \"Da salvare: \" : \"\") + summary;\n})() }}",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795725439593",
      "uuid": "ae8df89f-0376-44fb-8f8e-db5554dbc88a"
    },
    "btn_edit_project_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793212195652",
      "folder": "",
      "id": "btn_edit_project_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 1,
        "row": 50.6,
        "rowGroup": "body",
        "stackPosition": {
          "height": 40,
          "ordinal": 7,
          "width": 167.5,
          "widthType": "fixed"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "",
        "clickable": false,
        "disabled": "{{ !table_projects_anag.selectedRow?.id }}",
        "events": [
          {
            "event": "click",
            "id": "9d36ac42",
            "method": "run",
            "params": {
              "src": "\nconst id = table_projects_anag.selectedRow?.id;\n\nconst records = Array.isArray(projects_list.data)\n  ? projects_list.data\n  : [];\n\nconst record = records.find(r => r.id === id);\n\nif (!id || !record || !Object.prototype.hasOwnProperty.call(record, \"parent_project_id\")) {\n  utils.showNotification({\n    title: \"Selezione non valida\",\n    description: \"Seleziona nuovamente un progetto.\",\n    notificationType: \"warning\"\n  });\n  return;\n}\n\n// Chiude l'eventuale modifica di un'Entità.\nawait state_edit_entity_anag.setValue(null);\n\n// Azzera la scelta Stato prima di aprire la scheda.\nawait select_edit_project_status_anag.setValue(\"__KEEP_STATUS__\");\nawait select_edit_project_parent_anag.setValue(\"__KEEP_PARENT__\");\n\nawait state_hierarchy_project_anag.setValue({ ...state_hierarchy_project_anag.value, editId: id, editExpanded: false });\n\n// Conserva UUID e valori originali del progetto.\nawait state_edit_project_anag.setValue({\n  id: record.id,\n  name: record.name,\n  type: record.type,\n  status: record.status,\n  parent_project_id: record.parent_project_id\n});\n\n// Compila il campo Nome.\nawait input_edit_project_name_anag.setValue(\n  record.name ?? \"\"\n);\n\n// Compila la Tipologia senza alterare NULL o valori storici.\nawait select_edit_project_type_anag.setValue(\n  record.type === \"\"\n    ? \"__EMPTY__\"\n    : record.type ?? \"__NULL__\"\n);\n\n// Q2B-3B: una sola lettura dedicata; errore esposto nel messaggio.\nawait projects_duplicate_check_anag.trigger();\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": false,
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "styleVariant": "solid",
        "submit": false,
        "submitTargetId": null,
        "text": "Modifica",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795726343477",
      "uuid": "9144fed7-30ff-48fd-a4b0-11867a1c6445"
    },
    "btn_edit_project_hierarchy_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795672868616",
      "folder": "",
      "id": "btn_edit_project_hierarchy_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_edit_project_anag",
        "height": 1,
        "row": 1.2,
        "rowGroup": "body",
        "stackPosition": {
          "height": 44,
          "ordinal": 4,
          "width": 50,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "{{ (() => {\n const source = state_edit_project_anag.value;\n const selected = select_edit_project_parent_anag.value;\n const chosen = selected === \"__KEEP_PARENT__\" ? source?.parent_project_id : selected === \"__NO_PARENT__\" ? null : selected;\n const rows = hierarchy_project_view_anag.value?.rows || [];\n const parent = chosen ? rows.find(r => String(r.id).toLowerCase() === String(chosen).toLowerCase()) : null;\n const summary = chosen === null ? \"Nessun superiore\" : parent ? \"Sotto \" + (String(parent.name || \"\").trim() || \"Senza nome\") : \"Superiore non verificato\";\n const pending = selected !== \"__KEEP_PARENT__\" && !Object.is(chosen, source?.parent_project_id);\n const open = state_hierarchy_project_anag.value?.editId === source?.id && state_hierarchy_project_anag.value?.editExpanded;\n return (open ? \"Chiudi Gerarchia\" : \"Gerarchia\") + \" · \" + (pending ? \"Da salvare: \" : \"\") + summary;\n})() }}",
        "clickable": false,
        "disabled": "false",
        "events": [
          {
            "event": "click",
            "id": "1b46cee6",
            "method": "run",
            "params": {
              "src": "const id = state_edit_project_anag.value?.id;\nif (!id || id !== table_projects_anag.selectedRow?.id) return;\nconst old = state_hierarchy_project_anag.value || {};\nawait state_hierarchy_project_anag.setValue({ ...old, editId: id, editExpanded: old.editId === id ? !old.editExpanded : true });\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": false,
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "style": {},
        "styleVariant": "outline",
        "submit": false,
        "submitTargetId": null,
        "text": "{{ (() => {\n const source = state_edit_project_anag.value;\n const selected = select_edit_project_parent_anag.value;\n const chosen = selected === \"__KEEP_PARENT__\" ? source?.parent_project_id : selected === \"__NO_PARENT__\" ? null : selected;\n const rows = hierarchy_project_view_anag.value?.rows || [];\n const parent = chosen ? rows.find(r => String(r.id).toLowerCase() === String(chosen).toLowerCase()) : null;\n const summary = chosen === null ? \"Nessun superiore\" : parent ? \"Sotto \" + (String(parent.name || \"\").trim() || \"Senza nome\") : \"Superiore non verificato\";\n const pending = selected !== \"__KEEP_PARENT__\" && !Object.is(chosen, source?.parent_project_id);\n const open = state_hierarchy_project_anag.value?.editId === source?.id && state_hierarchy_project_anag.value?.editExpanded;\n return (open ? \"Chiudi Gerarchia\" : \"Gerarchia\") + \" · \" + (pending ? \"Da salvare: \" : \"\") + summary;\n})() }}",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795672944060",
      "uuid": "ed9fd7f8-9671-4e95-a18a-f3cabfe3b575"
    },
    "btn_entity_hierarchy_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795672396206",
      "folder": "",
      "id": "btn_entity_hierarchy_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 1,
        "row": 56.6,
        "rowGroup": "body",
        "stackPosition": {
          "height": 44,
          "ordinal": 13,
          "width": 56,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "{{ (state_hierarchy_entity_anag.value?.rootId === table_entities_anag.selectedRow?.id && state_hierarchy_entity_anag.value?.expanded) ? \"Chiudi Gerarchia del entità\" : \"Apri Gerarchia del entità\" }}",
        "clickable": false,
        "disabled": "{{ !table_entities_anag.selectedRow?.id }}",
        "events": [
          {
            "event": "click",
            "id": "6175e031",
            "method": "run",
            "params": {
              "src": "const id = table_entities_anag.selectedRow?.id;\nif (!id) return;\nconst old = state_hierarchy_entity_anag.value || {};\nconst same = old.rootId === id;\nawait state_hierarchy_entity_anag.setValue({ ...old, rootId: id, expanded: same ? !old.expanded : true, cursorId: same ? old.cursorId || id : id, trail: same ? old.trail || [] : [] });\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": false,
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "style": {},
        "styleVariant": "outline",
        "submit": false,
        "submitTargetId": null,
        "text": "{{ (state_hierarchy_entity_anag.value?.rootId === table_entities_anag.selectedRow?.id && state_hierarchy_entity_anag.value?.expanded) ? \"Chiudi Gerarchia\" : \"Gerarchia\" }}",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795672460630",
      "uuid": "ad58fb83-5290-4bba-838b-4ebbc8b0e9db"
    },
    "btn_entity_hierarchy_back_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795672012532",
      "folder": "",
      "id": "btn_entity_hierarchy_back_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_entity_hierarchy_anag",
        "height": 1,
        "row": 0.7999999999999998,
        "rowGroup": "body",
        "stackPosition": {
          "height": 44,
          "ordinal": 2,
          "width": 50,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "Torna al livello precedente della gerarchia",
        "clickable": false,
        "disabled": "{{ !hierarchy_entity_view_anag.value?.ready || !state_hierarchy_entity_anag.value?.trail?.length }}",
        "events": [
          {
            "event": "click",
            "id": "8aa38c8b",
            "method": "run",
            "params": {
              "src": "const id = table_entities_anag.selectedRow?.id;\nconst old = state_hierarchy_entity_anag.value || {};\nif (!id || old.rootId !== id || !old.trail?.length) return;\nconst trail = old.trail.slice();\nconst cursorId = trail.pop();\nawait state_hierarchy_entity_anag.setValue({ ...old, cursorId, trail });\nawait select_entity_hierarchy_child_anag.setValue(null);\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": false,
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "style": {},
        "styleVariant": "outline",
        "submit": false,
        "submitTargetId": null,
        "text": "Indietro",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795672044724",
      "uuid": "62ff4311-6c62-4032-857d-4a6f58ca6cc5"
    },
    "btn_project_hierarchy_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795671436603",
      "folder": "",
      "id": "btn_project_hierarchy_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 1,
        "row": 13.2,
        "rowGroup": "body",
        "stackPosition": {
          "height": 44,
          "ordinal": 5,
          "width": 50,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "{{ (state_hierarchy_project_anag.value?.rootId === table_projects_anag.selectedRow?.id && state_hierarchy_project_anag.value?.expanded) ? \"Chiudi Gerarchia del progetto\" : \"Apri Gerarchia del progetto\" }}",
        "clickable": false,
        "disabled": "{{ !table_projects_anag.selectedRow?.id }}",
        "events": [
          {
            "event": "click",
            "id": "1b46cee6",
            "method": "run",
            "params": {
              "src": "const id = table_projects_anag.selectedRow?.id;\nif (!id) return;\nconst old = state_hierarchy_project_anag.value || {};\nconst same = old.rootId === id;\nawait state_hierarchy_project_anag.setValue({ ...old, rootId: id, expanded: same ? !old.expanded : true, cursorId: same ? old.cursorId || id : id, trail: same ? old.trail || [] : [] });\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": false,
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "style": {},
        "styleVariant": "outline",
        "submit": false,
        "submitTargetId": null,
        "text": "{{ (state_hierarchy_project_anag.value?.rootId === table_projects_anag.selectedRow?.id && state_hierarchy_project_anag.value?.expanded) ? \"Chiudi Gerarchia\" : \"Gerarchia\" }}",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795671574639",
      "uuid": "6eb0d422-c47b-4fba-8c0d-7cd709e48e30"
    },
    "btn_project_hierarchy_back_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795671353071",
      "folder": "",
      "id": "btn_project_hierarchy_back_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_project_hierarchy_anag",
        "height": 1,
        "row": 0.7999999999999998,
        "rowGroup": "body",
        "stackPosition": {
          "height": 44,
          "ordinal": 2,
          "width": 50,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "Torna al livello precedente della gerarchia",
        "clickable": false,
        "disabled": "{{ !hierarchy_project_view_anag.value?.ready || !state_hierarchy_project_anag.value?.trail?.length }}",
        "events": [
          {
            "event": "click",
            "id": "1b46cee6",
            "method": "run",
            "params": {
              "src": "const id = table_projects_anag.selectedRow?.id;\nconst old = state_hierarchy_project_anag.value || {};\nif (!id || old.rootId !== id || !old.trail?.length) return;\nconst trail = old.trail.slice();\nconst cursorId = trail.pop();\nawait state_hierarchy_project_anag.setValue({ ...old, cursorId, trail });\nawait select_project_hierarchy_child_anag.setValue(null);\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": false,
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "style": {},
        "styleVariant": "outline",
        "submit": false,
        "submitTargetId": null,
        "text": "Indietro",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795671405410",
      "uuid": "9fe8e89c-f6d9-405f-a450-8ace37782a1b"
    },
    "btn_save_entity_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793219083968",
      "folder": "",
      "id": "btn_save_entity_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_edit_entity_anag",
        "height": 1,
        "row": 2.2,
        "rowGroup": "body",
        "stackPosition": {
          "height": 38,
          "ordinal": 7,
          "width": 95,
          "widthType": "fixed"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "",
        "clickable": false,
        "disabled": "\n{{\n  (() => {\n    const original = state_edit_entity_anag.value;\n    const selectedId = table_entities_anag.selectedRow?.id;\n    const name = input_edit_entity_name_anag.value;\n    const selected = select_edit_entity_type_anag.value;\n    const selectedStatus = select_edit_entity_status_anag.value;\n    const selectedParent = select_edit_entity_parent_anag.value;\n\n    const owns = k =>\n      original &&\n      Object.prototype.hasOwnProperty.call(original, k);\n\n    if (\n      !original?.id ||\n      original.id !== selectedId ||\n      !owns(\"name\") ||\n      !owns(\"type\") ||\n      !owns(\"status\") ||\n      !owns(\"parent_entity_id\") ||\n      typeof name !== \"string\" ||\n      typeof selected !== \"string\" ||\n      ![\"__KEEP_STATUS__\", \"ACTIVE\", \"INACTIVE\"].includes(selectedStatus) ||\n      !(selectedParent === \"__KEEP_PARENT__\" || selectedParent === \"__NO_PARENT__\" ||\n        (typeof selectedParent === \"string\" && /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i.test(selectedParent))) ||\n      (original.name !== null &&\n        typeof original.name !== \"string\") ||\n      (original.type !== null &&\n        typeof original.type !== \"string\") ||\n      [\"__NULL__\", \"__EMPTY__\"].includes(original.type) ||\n      (original.status !== null &&\n        typeof original.status !== \"string\") ||\n      (original.parent_entity_id !== null && typeof original.parent_entity_id !== \"string\") ||\n      update_entity_anag.isFetching ||\n      entities_duplicate_check_anag.isFetching ||\n      save_snapshot_entity_anag.isFetching\n    ) return true;\n\n    const type =\n      selected === \"__NULL__\" ? null :\n      selected === \"__EMPTY__\" ? \"\" :\n      selected;\n\n    const changedName =\n      name !== (original.name ?? \"\");\n\n    if (changedName && name.trim() === \"\") {\n      return true;\n    }\n\n    const changedStatus = selectedStatus !== \"__KEEP_STATUS__\" &&\n      selectedStatus !== original.status;\n    const nextParent = selectedParent === \"__KEEP_PARENT__\" ? original.parent_entity_id\n      : selectedParent === \"__NO_PARENT__\" ? null : selectedParent;\n    if (nextParent && nextParent === original.id) return true;\n    const changedParent = !Object.is(nextParent, original.parent_entity_id);\n    return !changedName && !changedStatus && !changedParent &&\n      Object.is(type, original.type);\n  })()\n}}\n  ",
        "events": [
          {
            "event": "click",
            "id": "06536b3a",
            "method": "run",
            "params": {
              "src": "// N16 Save Entity — R03, handler Click (Run script).\nconst source = state_edit_entity_anag.value;\nconst selectedId = table_entities_anag.selectedRow?.id;\nconst nameInput = input_edit_entity_name_anag.value;\nconst selectedType = select_edit_entity_type_anag.value;\nconst selectedStatus = select_edit_entity_status_anag.value;\nconst selectedParent = select_edit_entity_parent_anag.value;\nconst patchQuery = update_entity_anag;\nconst duplicateQuery = entities_duplicate_check_anag;\nconst snapshotQuery = save_snapshot_entity_anag;\n\nconst uuidPattern = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;\nconst sameId = (a, b) =>\n  String(a).toLowerCase() === String(b).toLowerCase();\nconst own = (obj, key) =>\n  Object.prototype.hasOwnProperty.call(obj, key);\n\nconst notice = (title, description, notificationType = \"warning\") =>\n  utils.showNotification({ title, description, notificationType });\n\nconst header = (result, key) => {\n  const headers = result?.metadata?.headers || {};\n  const entry = Object.entries(headers).find(\n    ([k]) => k.toLowerCase() === key\n  );\n  const v = entry?.[1];\n  return Array.isArray(v)\n    ? String(v[0] ?? \"\")\n    : typeof v === \"string\" ? v : \"\";\n};\n\nconst readQualified = (result, id, expected) => {\n  if (\n    !result ||\n    result.error ||\n    !Array.isArray(result.data) ||\n    ![200, 206].includes(Number(result.metadata?.status))\n  ) return false;\n\n  if (\n    header(result, \"sb-project-ref\") !==\n    \"utvwefciuxtwoqvvcwel\"\n  ) return false;\n\n  if (\n    !header(result, \"preference-applied\")\n      .split(\",\")\n      .some(s => s.trim() === \"count=exact\")\n  ) return false;\n\n  const rows = result.data;\n  const rawRange = header(result, \"content-range\");\n  const range = /^(\\d+)-(\\d+)\\/(\\d+)$/.exec(rawRange);\n  const total = range\n    ? Number(range[3])\n    : rawRange === \"*/0\" ? 0 : NaN;\n\n  if (\n    !Number.isFinite(total) ||\n    total !== rows.length ||\n    rows.length > 1000\n  ) return false;\n\n  if (\n    rows.length &&\n    (\n      !range ||\n      Number(range[1]) !== 0 ||\n      Number(range[2]) !== rows.length - 1\n    )\n  ) return false;\n\n  if (!rows.every(row =>\n    row &&\n    uuidPattern.test(row.id) &&\n    own(row, \"name\") &&\n    (row.name === null || typeof row.name === \"string\") &&\n    own(row, \"type\") &&\n    own(row, \"status\") &&\n    own(row, \"parent_entity_id\") &&\n    (row.parent_entity_id === null || uuidPattern.test(row.parent_entity_id))\n  )) return false;\n\n  if (\n    new Set(rows.map(row => row.id.toLowerCase())).size !==\n    rows.length\n  ) return false;\n\n  const matches = rows.filter(row => sameId(row.id, id));\n\n  return (\n    matches.length === 1 &&\n    Object.is(matches[0].name, expected.name) &&\n    Object.is(matches[0].type, expected.type) &&\n    Object.is(matches[0].status, expected.status) &&\n    Object.is(matches[0].parent_entity_id, expected.parent_entity_id)\n  );\n};\n\nif (\n  !source ||\n  !uuidPattern.test(source.id || \"\") ||\n  !sameId(source.id, selectedId) ||\n  ![\"name\", \"type\", \"status\", \"parent_entity_id\"].every(k => own(source, k))\n) {\n  notice(\n    \"Selezione non valida\",\n    \"Riapri Modifica dalla scheda selezionata.\"\n  );\n  return;\n}\n\nif (\n  patchQuery.isFetching ||\n  snapshotQuery.isFetching ||\n  duplicateQuery.isFetching\n) {\n  notice(\n    \"Operazione in corso\",\n    \"Attendi la conclusione della richiesta in corso.\"\n  );\n  return;\n}\n\nif (\n  (source.name !== null && typeof source.name !== \"string\") ||\n  (source.type !== null && typeof source.type !== \"string\") ||\n  (source.status !== null && typeof source.status !== \"string\") ||\n  (source.parent_entity_id !== null && !uuidPattern.test(source.parent_entity_id))\n) {\n  notice(\n    \"Record storico non supportato\",\n    \"Impossibile preservare esattamente i valori originali.\"\n  );\n  return;\n}\n\nif ([\"__NULL__\", \"__EMPTY__\"].includes(source.type)) {\n  notice(\n    \"Tipo storico ambiguo\",\n    \"Questo valore coincide con un marcatore UI; nessuna scrittura eseguita.\"\n  );\n  return;\n}\n\nif (\n  typeof nameInput !== \"string\" ||\n  typeof selectedType !== \"string\"\n) {\n  notice(\n    \"Campi incompleti\",\n    \"Controlla nome e tipologia prima del salvataggio.\"\n  );\n  return;\n}\n\nconst typeInput =\n  selectedType === \"__NULL__\" ? null :\n  selectedType === \"__EMPTY__\" ? \"\" :\n  selectedType;\n\nif (![\"__KEEP_STATUS__\", \"ACTIVE\", \"INACTIVE\"].includes(selectedStatus)) {\n  notice(\"Stato non valido\", \"Scegli se mantenere lo stato attuale, attivare o disattivare.\");\n  return;\n}\n\nconst parentSelectionValid = selectedParent === \"__KEEP_PARENT__\" ||\n  selectedParent === \"__NO_PARENT__\" ||\n  (typeof selectedParent === \"string\" && uuidPattern.test(selectedParent));\nif (!parentSelectionValid) {\n  notice(\"Superiore non valido\", \"Seleziona un superiore valido oppure mantieni/rimuovi il collegamento.\");\n  return;\n}\nconst nextParent = selectedParent === \"__KEEP_PARENT__\"\n  ? source.parent_entity_id\n  : selectedParent === \"__NO_PARENT__\" ? null : selectedParent;\nif (nextParent !== null && sameId(nextParent, source.id)) {\n  notice(\"Superiore non valido\", \"Un elemento non può essere superiore di sé stesso.\");\n  return;\n}\n\nconst patch = {};\n\nif (nameInput !== (source.name ?? \"\")) {\n  if (!nameInput.trim()) {\n    notice(\n      \"Nome non valido\",\n      \"Il nuovo nome non può essere vuoto o composto solo da spazi.\"\n    );\n    return;\n  }\n\n  patch.name = nameInput;\n}\n\nif (!Object.is(typeInput, source.type)) {\n  patch.type = typeInput;\n}\n\nif (selectedStatus !== \"__KEEP_STATUS__\" && selectedStatus !== source.status) {\n  patch.status = selectedStatus;\n}\n\nif (!Object.is(nextParent, source.parent_entity_id)) patch.parent_entity_id = nextParent;\n\nif (Object.keys(patch).length === 0) {\n  notice(\n    \"Nessuna modifica\",\n    \"Nome, tipologia, stato e superiore sono invariati.\",\n    \"info\"\n  );\n  return;\n}\n\n// GET completa prima della scrittura\nlet freshBefore;\n\ntry {\n  freshBefore = await snapshotQuery.trigger();\n} catch (err) {\n  notice(\n    \"Verifica non disponibile\",\n    \"Controllo pre-salvataggio non riuscito; nessuna scrittura eseguita.\"\n  );\n  return;\n}\n\nif (!readQualified(freshBefore, source.id, source)) {\n  notice(\n    \"Dati modificati o verifica incompleta\",\n    \"Riapri Modifica per ricaricare i dati; nessuna scrittura eseguita.\"\n  );\n  return;\n}\n\n// Check UX preliminare su GET completa; il DB resta autorità definitiva.\nif (own(patch, \"parent_entity_id\") && nextParent !== null) {\n  const byId = new Map(freshBefore.data.map(r => [String(r.id).toLowerCase(), r]));\n  let cursor = nextParent.toLowerCase();\n  const visited = new Set();\n  let invalid = false;\n  while (cursor) {\n    if (cursor === String(source.id).toLowerCase() || visited.has(cursor)) {\n      invalid = true;\n      break;\n    }\n    visited.add(cursor);\n    const record = byId.get(cursor);\n    if (!record) { invalid = true; break; }\n    cursor = record.parent_entity_id ? String(record.parent_entity_id).toLowerCase() : null;\n  }\n  if (invalid) {\n    notice(\"Gerarchia non valida\", \"Superiore inesistente, ciclo o struttura non verificabile: nessuna scrittura.\");\n    return;\n  }\n}\n\n// Controllo omonimie su altri UUID\nif (own(patch, \"name\")) {\n  const normalize = value =>\n    String(value || \"\")\n      .toLowerCase()\n      .normalize(\"NFD\")\n      .replace(/[\\u0300-\\u036f]/g, \"\")\n      .replace(/\\s+/g, \" \")\n      .trim();\n\n  const proposedName = normalize(patch.name);\n\n  const hasOtherHomonym = freshBefore.data.some(row =>\n    !sameId(row.id, source.id) &&\n    normalize(row.name) === proposedName\n  );\n\n  if (hasOtherHomonym) {\n    notice(\n      \"Nome gia' presente\",\n      \"Un'altra entità ha questo nome. Scegli un nome diverso; nessuna scrittura eseguita.\"\n    );\n    return;\n  }\n}\n\n// Verifica conservativa della selezione\nif (\n  !sameId(state_edit_entity_anag.value?.id, source.id) ||\n  !sameId(table_entities_anag.selectedRow?.id, source.id) ||\n  input_edit_entity_name_anag.value !== nameInput ||\n  select_edit_entity_type_anag.value !== selectedType ||\n  select_edit_entity_status_anag.value !== selectedStatus ||\n  select_edit_entity_parent_anag.value !== selectedParent ||\n  ![\"name\", \"type\", \"status\", \"parent_entity_id\"].every(k =>\n    Object.is(state_edit_entity_anag.value?.[k], source[k])\n  )\n) {\n  notice(\n    \"Editor cambiato\",\n    \"La selezione è cambiata durante la verifica; nessuna scrittura eseguita.\"\n  );\n  return;\n}\n\n// Filtri PostgREST sulla versione originale\n\nconst filter = value =>\n  value === null\n    ? \"is.null\"\n    : \"eq.\" + encodeURIComponent(value);\n\n\nconst patchPath =\n  \"/entities?\" +\n  \"id=eq.\" + encodeURIComponent(source.id) +\n  \"&name=\" + filter(source.name) +\n  \"&type=\" + filter(source.type) +\n  \"&status=\" + filter(source.status) +\n  \"&parent_entity_id=\" + filter(source.parent_entity_id) +\n  \"&select=id,name,type,status,parent_entity_id\";\n\nlet patchResult;\n\ntry {\n  patchResult = await patchQuery.trigger({\n    additionalScope: {\n      patchPath,\n      patchBody: patch\n    }\n  });\n} catch (err) {\n  const status = Number(\n    err?.status ?? err?.response?.status\n  );\n\n  if (status === 409 || status === 412) {\n    notice(\n      \"Conflitto al salvataggio\",\n      \"Vincolo o modifica concorrente: nessun nuovo tentativo automatico.\"\n    );\n  } else if (status >= 400 && status < 500) {\n    notice(\n      \"Salvataggio rifiutato\",\n      \"Errore HTTP \" + status + \"; correggi la causa prima di riprovare.\",\n      \"error\"\n    );\n  } else {\n    notice(\n      \"Esito incerto\",\n      \"Non ripetere Salva: verificare il record prima di qualsiasi altro tentativo.\",\n      \"error\"\n    );\n  }\n\n  return;\n}\n\n// Controllo risultato PATCH\nconst returned = patchResult?.data;\nconst status = Number(patchResult?.metadata?.status);\n\nif (\n  status !== 200 ||\n  header(patchResult, \"sb-project-ref\") !==\n    \"utvwefciuxtwoqvvcwel\" ||\n  !header(patchResult, \"preference-applied\")\n    .split(\",\")\n    .some(x => x.trim() === \"return=representation\") ||\n  !Array.isArray(returned)\n) {\n  notice(\n    \"Esito incerto\",\n    \"Risposta PATCH non verificabile: non ripetere il salvataggio.\",\n    \"error\"\n  );\n  return;\n}\n\nif (returned.length === 0) {\n  notice(\n    \"Conflitto di concorrenza\",\n    \"Il record non coincide più con la versione aperta. Riapri Modifica.\"\n  );\n  return;\n}\n\nif (returned.length !== 1) {\n  notice(\n    \"Esito anomalo\",\n    \"La PATCH ha restituito più record: sospendere ulteriori salvataggi.\",\n    \"error\"\n  );\n  return;\n}\n\nconst expected = {\n  name: own(patch, \"name\") ? patch.name : source.name,\n  type: own(patch, \"type\") ? patch.type : source.type,\n  status: own(patch, \"status\") ? patch.status : source.status,\n  parent_entity_id: own(patch, \"parent_entity_id\") ? patch.parent_entity_id : source.parent_entity_id\n};\n\nconst row = returned[0];\n\nif (\n  !row ||\n  !sameId(row.id, source.id) ||\n  ![\"name\", \"type\", \"status\", \"parent_entity_id\"].every(k =>\n    Object.is(row[k], expected[k])\n  )\n) {\n  notice(\n    \"Esito incerto\",\n    \"La risposta non corrisponde ai valori richiesti: non ripetere Salva.\",\n    \"error\"\n  );\n  return;\n}\n\n// Verifica effettiva della persistenza\nlet freshAfter;\n\ntry {\n  freshAfter = await snapshotQuery.trigger();\n} catch (err) {\n  notice(\n    \"Persistenza non verificata\",\n    \"La PATCH ha restituito un record, ma la rilettura è fallita. Non ripetere Salva.\",\n    \"error\"\n  );\n  return;\n}\n\nif (!readQualified(freshAfter, source.id, expected)) {\n  notice(\n    \"Persistenza non verificata\",\n    \"Rilettura incompleta o incoerente; non ripetere Salva.\",\n    \"error\"\n  );\n  return;\n}\n\n// Aggiornamento elenco Entity\nlet listRefreshed = false;\n\ntry {\n  const freshList = await entities_list.trigger();\n\n  listRefreshed = Array.isArray(freshList) &&\n    freshList.some(r =>\n      sameId(r.id, source.id) &&\n      Object.is(r.name, expected.name) &&\n      Object.is(r.type, expected.type) &&\n      Object.is(r.status, expected.status) &&\n      Object.is(r.parent_entity_id, expected.parent_entity_id)\n    );\n} catch (err) {\n  listRefreshed = false;\n}\n\n// Non chiudere e non deselezionare l'Editor\nif (listRefreshed) {\n  \n  // Chiude soltanto l'Editor del record appena salvato.\n  // La selezione della tabella rimane invariata.\n  if (\n    sameId(state_edit_entity_anag.value?.id, source.id) &&\n    sameId(table_entities_anag.selectedRow?.id, source.id)\n  ) {\n    await state_edit_entity_anag.setValue(null);\n  }\n\n  notice(\n    \"Salvataggio verificato\",\n    \"Modifiche salvate e verificate. Per modificare ancora, riapri la scheda.\",\n    \"success\"\n  );\n} else {\n  notice(\n    \"Salvato, elenco da ricaricare\",\n    \"Persistenza verificata nel database; elenco da ricaricare e scheda da riaprire.\",\n    \"warning\"\n  );\n}"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": "",
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "style": {},
        "styleVariant": "solid",
        "submit": false,
        "submitTargetId": null,
        "text": "Salva",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795726445652",
      "uuid": "1b9ad2e1-7a5a-4852-b078-4feaac797596"
    },
    "btn_save_project_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793218080171",
      "folder": "",
      "id": "btn_save_project_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_edit_project_anag",
        "height": 1,
        "row": 3.2,
        "rowGroup": "body",
        "stackPosition": {
          "height": 38,
          "ordinal": 7,
          "width": 95,
          "widthType": "fixed"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 2
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ButtonWidget2",
      "tabIndex": null,
      "template": {
        "allowWrap": true,
        "ariaLabel": "",
        "clickable": false,
        "disabled": "\n{{\n  (() => {\n    const original = state_edit_project_anag.value;\n    const selectedId = table_projects_anag.selectedRow?.id;\n    const name = input_edit_project_name_anag.value;\n    const selected = select_edit_project_type_anag.value;\n    const selectedStatus = select_edit_project_status_anag.value;\n    const selectedParent = select_edit_project_parent_anag.value;\n    const owns = k => original && Object.prototype.hasOwnProperty.call(original, k);\n\n    if (\n      !original?.id ||\n      original.id !== selectedId ||\n      !owns(\"name\") ||\n      !owns(\"type\") ||\n      !owns(\"status\") ||\n      !owns(\"parent_project_id\") ||\n      typeof name !== \"string\" ||\n      typeof selected !== \"string\" ||\n      ![\"__KEEP_STATUS__\", \"ACTIVE\", \"INACTIVE\"].includes(selectedStatus) ||\n      !(selectedParent === \"__KEEP_PARENT__\" || selectedParent === \"__NO_PARENT__\" ||\n        (typeof selectedParent === \"string\" && /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i.test(selectedParent))) ||\n      (original.name !== null && typeof original.name !== \"string\") ||\n      (original.type !== null && typeof original.type !== \"string\") ||\n      [\"__NULL__\", \"__EMPTY__\"].includes(original.type) ||\n      (original.status !== null && typeof original.status !== \"string\") ||\n      (original.parent_project_id !== null && typeof original.parent_project_id !== \"string\") ||\n      update_project_anag.isFetching ||\n      projects_duplicate_check_anag.isFetching ||\n      save_snapshot_project_anag.isFetching\n    ) return true;\n\n    const type =\n      selected === \"__NULL__\" ? null :\n      selected === \"__EMPTY__\" ? \"\" :\n      selected;\n\n    const changedName = name !== (original.name ?? \"\");\n\n    if (changedName && name.trim() === \"\") return true;\n\n    const changedStatus = selectedStatus !== \"__KEEP_STATUS__\" &&\n      selectedStatus !== original.status;\n    const nextParent = selectedParent === \"__KEEP_PARENT__\" ? original.parent_project_id\n      : selectedParent === \"__NO_PARENT__\" ? null : selectedParent;\n    if (nextParent && nextParent === original.id) return true;\n    const changedParent = !Object.is(nextParent, original.parent_project_id);\n    return !changedName && !changedStatus && !changedParent && Object.is(type, original.type);\n  })()\n}}\n  ",
        "events": [
          {
            "event": "click",
            "id": "9a552a68",
            "method": "run",
            "params": {
              "src": "// N16 Save Project — R03, handler Click (Run script).\nconst source = state_edit_project_anag.value;\nconst selectedId = table_projects_anag.selectedRow?.id;\nconst nameInput = input_edit_project_name_anag.value;\nconst selectedType = select_edit_project_type_anag.value;\nconst selectedStatus = select_edit_project_status_anag.value;\nconst selectedParent = select_edit_project_parent_anag.value;\nconst patchQuery = update_project_anag;\nconst duplicateQuery = projects_duplicate_check_anag;\nconst snapshotQuery = save_snapshot_project_anag;\nconst uuidPattern = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;\nconst sameId = (a, b) => String(a).toLowerCase() === String(b).toLowerCase();\nconst own = (obj, key) => Object.prototype.hasOwnProperty.call(obj, key);\nconst notice = (title, description, notificationType = \"warning\") =>\n  utils.showNotification({ title, description, notificationType });\n\nconst header = (result, key) => {\n  const headers = result?.metadata?.headers || {};\n  const entry = Object.entries(headers).find(([k]) => k.toLowerCase() === key);\n  const v = entry?.[1];\n  return Array.isArray(v) ? String(v[0] ?? \"\") : typeof v === \"string\" ? v : \"\";\n};\n\nconst readQualified = (result, id, expected) => {\n  if (!result || result.error || !Array.isArray(result.data) ||\n      ![200, 206].includes(Number(result.metadata?.status))) return false;\n\n  if (header(result, \"sb-project-ref\") !== \"utvwefciuxtwoqvvcwel\") return false;\n\n  if (!header(result, \"preference-applied\").split(\",\")\n      .some(s => s.trim() === \"count=exact\")) return false;\n\n  const rows = result.data;\n  const rawRange = header(result, \"content-range\");\n  const range = /^(\\d+)-(\\d+)\\/(\\d+)$/.exec(rawRange);\n  const total = range ? Number(range[3]) : rawRange === \"*/0\" ? 0 : NaN;\n\n  if (!Number.isFinite(total) || total !== rows.length || rows.length > 1000)\n    return false;\n\n  if (rows.length && (!range || Number(range[1]) !== 0 ||\n      Number(range[2]) !== rows.length - 1)) return false;\n\n  if (!rows.every(row =>\n    row &&\n    uuidPattern.test(row.id) &&\n    own(row, \"name\") &&\n    (row.name === null || typeof row.name === \"string\") &&\n    own(row, \"type\") &&\n    own(row, \"status\") &&\n    own(row, \"parent_project_id\") &&\n    (row.parent_project_id === null || uuidPattern.test(row.parent_project_id))\n  )) return false;\n\n  if (new Set(rows.map(row => row.id.toLowerCase())).size !== rows.length)\n    return false;\n\n  const matches = rows.filter(row => sameId(row.id, id));\n\n  return matches.length === 1 &&\n    Object.is(matches[0].name, expected.name) &&\n    Object.is(matches[0].type, expected.type) &&\n    Object.is(matches[0].status, expected.status) &&\n    Object.is(matches[0].parent_project_id, expected.parent_project_id);\n};\n\nif (!source || !uuidPattern.test(source.id || \"\") ||\n    !sameId(source.id, selectedId) ||\n    ![\"name\", \"type\", \"status\", \"parent_project_id\"].every(k => own(source, k))) {\n  notice(\"Selezione non valida\", \"Riapri Modifica dalla scheda selezionata.\");\n  return;\n}\n\nif (patchQuery.isFetching || snapshotQuery.isFetching || duplicateQuery.isFetching) {\n  notice(\"Operazione in corso\", \"Attendi la conclusione della richiesta in corso.\");\n  return;\n}\n\nif ((source.name !== null && typeof source.name !== \"string\") ||\n    (source.type !== null && typeof source.type !== \"string\") ||\n    (source.status !== null && typeof source.status !== \"string\") ||\n    (source.parent_project_id !== null && !uuidPattern.test(source.parent_project_id))) {\n  notice(\"Record storico non supportato\",\n    \"Impossibile preservare esattamente i valori originali.\");\n  return;\n}\n\nif ([\"__NULL__\", \"__EMPTY__\"].includes(source.type)) {\n  notice(\"Tipo storico ambiguo\",\n    \"Questo valore coincide con un marcatore UI; nessuna scrittura eseguita.\");\n  return;\n}\n\nif (typeof nameInput !== \"string\" || typeof selectedType !== \"string\") {\n  notice(\"Campi incompleti\",\n    \"Controlla nome e tipologia prima del salvataggio.\");\n  return;\n}\n\nconst typeInput = selectedType === \"__NULL__\" ? null :\n                  selectedType === \"__EMPTY__\" ? \"\" : selectedType;\n\nif (![\"__KEEP_STATUS__\", \"ACTIVE\", \"INACTIVE\"].includes(selectedStatus)) {\n  notice(\"Stato non valido\", \"Scegli se mantenere lo stato attuale, attivare o disattivare.\");\n  return;\n}\n\nconst parentSelectionValid = selectedParent === \"__KEEP_PARENT__\" ||\n  selectedParent === \"__NO_PARENT__\" ||\n  (typeof selectedParent === \"string\" && uuidPattern.test(selectedParent));\nif (!parentSelectionValid) {\n  notice(\"Superiore non valido\", \"Seleziona un superiore valido oppure mantieni/rimuovi il collegamento.\");\n  return;\n}\nconst nextParent = selectedParent === \"__KEEP_PARENT__\"\n  ? source.parent_project_id\n  : selectedParent === \"__NO_PARENT__\" ? null : selectedParent;\nif (nextParent !== null && sameId(nextParent, source.id)) {\n  notice(\"Superiore non valido\", \"Un elemento non può essere superiore di sé stesso.\");\n  return;\n}\n\nconst patch = {};\n\nif (nameInput !== (source.name ?? \"\")) {\n  if (!nameInput.trim()) {\n    notice(\"Nome non valido\",\n      \"Il nuovo nome non può essere vuoto o composto solo da spazi.\");\n    return;\n  }\n  patch.name = nameInput;\n}\n\nif (!Object.is(typeInput, source.type)) patch.type = typeInput;\n\nif (selectedStatus !== \"__KEEP_STATUS__\" && selectedStatus !== source.status) {\n  patch.status = selectedStatus;\n}\n\nif (!Object.is(nextParent, source.parent_project_id)) patch.parent_project_id = nextParent;\n\nif (Object.keys(patch).length === 0) {\n  notice(\"Nessuna modifica\", \"Nome, tipologia, stato e superiore sono invariati.\", \"info\");\n  return;\n}\n\n// Lettura completa prima della scrittura.\nlet freshBefore;\n\ntry {\n  freshBefore = await snapshotQuery.trigger();\n} catch (err) {\n  notice(\"Verifica non disponibile\",\n    \"Controllo pre-salvataggio non riuscito; nessuna scrittura eseguita.\");\n  return;\n}\n\nif (!readQualified(freshBefore, source.id, source)) {\n  notice(\"Dati modificati o verifica incompleta\",\n    \"Riapri Modifica per ricaricare i dati; nessuna scrittura eseguita.\");\n  return;\n}\n\n// Check UX preliminare su GET completa; il DB resta autorità definitiva.\nif (own(patch, \"parent_project_id\") && nextParent !== null) {\n  const byId = new Map(freshBefore.data.map(r => [String(r.id).toLowerCase(), r]));\n  let cursor = nextParent.toLowerCase();\n  const visited = new Set();\n  let invalid = false;\n  while (cursor) {\n    if (cursor === String(source.id).toLowerCase() || visited.has(cursor)) {\n      invalid = true;\n      break;\n    }\n    visited.add(cursor);\n    const record = byId.get(cursor);\n    if (!record) { invalid = true; break; }\n    cursor = record.parent_project_id ? String(record.parent_project_id).toLowerCase() : null;\n  }\n  if (invalid) {\n    notice(\"Gerarchia non valida\", \"Superiore inesistente, ciclo o struttura non verificabile: nessuna scrittura.\");\n    return;\n  }\n}\n\n// Controllo omonimie solo se cambia il nome.\nif (own(patch, \"name\")) {\n  const normalize = value => String(value || \"\")\n    .toLowerCase()\n    .normalize(\"NFD\")\n    .replace(/[\\u0300-\\u036f]/g, \"\")\n    .replace(/\\s+/g, \" \")\n    .trim();\n\n  const proposedName = normalize(patch.name);\n\n  const hasOtherHomonym = freshBefore.data.some(row =>\n    !sameId(row.id, source.id) &&\n    normalize(row.name) === proposedName\n  );\n\n  if (hasOtherHomonym) {\n    notice(\"Nome gia' presente\",\n      \"Un altro progetto ha questo nome. Scegli un nome diverso; nessuna scrittura eseguita.\");\n    return;\n  }\n}\n\n// Verifica conservativa della selezione prima della PATCH.\nif (!sameId(state_edit_project_anag.value?.id, source.id) ||\n    !sameId(table_projects_anag.selectedRow?.id, source.id) ||\n    input_edit_project_name_anag.value !== nameInput ||\n    select_edit_project_type_anag.value !== selectedType ||\n    select_edit_project_status_anag.value !== selectedStatus ||\n    select_edit_project_parent_anag.value !== selectedParent ||\n    ![\"name\", \"type\", \"status\", \"parent_project_id\"].every(k =>\n      Object.is(state_edit_project_anag.value?.[k], source[k]))) {\n  notice(\"Editor cambiato\",\n    \"La selezione è cambiata durante la verifica; nessuna scrittura eseguita.\");\n  return;\n}\n\n// Filtri PostgREST sulla versione originale.\n\nconst filter = value =>\n  value === null\n    ? \"is.null\"\n    : \"eq.\" + encodeURIComponent(value);\n\n\nconst patchPath = \"/projects?\" +\n  \"id=eq.\" + encodeURIComponent(source.id) +\n  \"&name=\" + filter(source.name) +\n  \"&type=\" + filter(source.type) +\n  \"&status=\" + filter(source.status) +\n  \"&parent_project_id=\" + filter(source.parent_project_id) +\n  \"&select=id,name,type,status,parent_project_id\";\n\nlet patchResult;\n\ntry {\n  patchResult = await patchQuery.trigger({\n    additionalScope: { patchPath, patchBody: patch }\n  });\n} catch (err) {\n  const status = Number(err?.status ?? err?.response?.status);\n\n  if (status === 409 || status === 412) {\n    notice(\"Conflitto al salvataggio\",\n      \"Vincolo o modifica concorrente: nessun nuovo tentativo automatico.\");\n  } else if (status >= 400 && status < 500) {\n    notice(\"Salvataggio rifiutato\",\n      \"Errore HTTP \" + status + \"; correggi la causa prima di riprovare.\",\n      \"error\");\n  } else {\n    notice(\"Esito incerto\",\n      \"Non ripetere Salva: verificare il record prima di qualsiasi altro tentativo.\",\n      \"error\");\n  }\n  return;\n}\n\n// Controllo della risposta della singola PATCH.\nconst returned = patchResult?.data;\nconst status = Number(patchResult?.metadata?.status);\n\nif (status !== 200 ||\n    header(patchResult, \"sb-project-ref\") !== \"utvwefciuxtwoqvvcwel\" ||\n    !header(patchResult, \"preference-applied\").split(\",\")\n      .some(x => x.trim() === \"return=representation\") ||\n    !Array.isArray(returned)) {\n  notice(\"Esito incerto\",\n    \"Risposta PATCH non verificabile: non ripetere il salvataggio.\",\n    \"error\");\n  return;\n}\n\nif (returned.length === 0) {\n  notice(\"Conflitto di concorrenza\",\n    \"Il record non coincide più con la versione aperta. Riapri Modifica.\");\n  return;\n}\n\nif (returned.length !== 1) {\n  notice(\"Esito anomalo\",\n    \"La PATCH ha restituito più record: sospendere ulteriori salvataggi.\",\n    \"error\");\n  return;\n}\n\nconst expected = {\n  name: own(patch, \"name\") ? patch.name : source.name,\n  type: own(patch, \"type\") ? patch.type : source.type,\n  status: own(patch, \"status\") ? patch.status : source.status,\n  parent_project_id: own(patch, \"parent_project_id\") ? patch.parent_project_id : source.parent_project_id\n};\n\nconst row = returned[0];\n\nif (!row || !sameId(row.id, source.id) ||\n    ![\"name\", \"type\", \"status\", \"parent_project_id\"].every(k =>\n      Object.is(row[k], expected[k]))) {\n  notice(\"Esito incerto\",\n    \"La risposta non corrisponde ai valori richiesti: non ripetere Salva.\",\n    \"error\");\n  return;\n}\n\n// Conferma della persistenza con una nuova GET qualificata.\nlet freshAfter;\n\ntry {\n  freshAfter = await snapshotQuery.trigger();\n} catch (err) {\n  notice(\"Persistenza non verificata\",\n    \"La PATCH ha restituito un record, ma la rilettura è fallita. Non ripetere Salva.\",\n    \"error\");\n  return;\n}\n\nif (!readQualified(freshAfter, source.id, expected)) {\n  notice(\"Persistenza non verificata\",\n    \"Rilettura incompleta o incoerente; non ripetere Salva.\",\n    \"error\");\n  return;\n}\n\n// Aggiornamento elenco.\nlet listRefreshed = false;\n\ntry {\n  const freshList = await projects_list.trigger();\n\n  listRefreshed = Array.isArray(freshList) &&\n    freshList.some(r =>\n      sameId(r.id, source.id) &&\n      Object.is(r.name, expected.name) &&\n      Object.is(r.type, expected.type) &&\n      Object.is(r.status, expected.status) &&\n      Object.is(r.parent_project_id, expected.parent_project_id)\n    );\n} catch (err) {\n  listRefreshed = false;\n}\n\n// Non chiudere né deselezionare automaticamente l'Editor.\nif (listRefreshed) {\n  \n  // Chiude soltanto l'Editor del progetto appena salvato.\n  // La selezione della tabella rimane invariata.\n  if (\n    sameId(state_edit_project_anag.value?.id, source.id) &&\n    sameId(table_projects_anag.selectedRow?.id, source.id)\n  ) {\n    await state_edit_project_anag.setValue(null);\n  }\n\n  notice(\"Salvataggio verificato\",\n    \"Modifiche salvate e verificate. Per modificare ancora, riapri la scheda.\",\n    \"success\");\n} else {\n  notice(\"Salvato, elenco da ricaricare\",\n    \"Persistenza verificata nel database; elenco da ricaricare e scheda da riaprire.\",\n    \"warning\");\n}"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "heightType": "fixed",
        "hidden": "",
        "horizontalAlign": "stretch",
        "iconAfter": "",
        "iconBefore": "",
        "loaderPosition": "auto",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "showInEditor": false,
        "style": {},
        "styleVariant": "solid",
        "submit": false,
        "submitTargetId": null,
        "text": "Salva",
        "tooltipText": ""
      },
      "type": "widget",
      "updatedAt": "~m1795726379000",
      "uuid": "f468cfec-0405-4928-b940-a74c3fb898fa"
    },
    "container_entity_hierarchy_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795671772684",
      "folder": "",
      "id": "container_entity_hierarchy_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 3.8,
        "row": 52.800000000000004,
        "rowGroup": "body",
        "stackPosition": {
          "height": 112,
          "ordinal": 14,
          "width": 168,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 6
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ContainerWidget2",
      "tabIndex": null,
      "template": {
        "_align": "start",
        "_direction": "vertical",
        "_disabledByIndex": [
          ""
        ],
        "_flexWrap": false,
        "_gap": "8px",
        "_hasMigratedNestedItems": true,
        "_hiddenByIndex": [
          ""
        ],
        "_iconByIndex": [
          ""
        ],
        "_iconPositionByIndex": [
          ""
        ],
        "_ids": [
          "00030"
        ],
        "_justify": "start",
        "_labels": [
          ""
        ],
        "_tooltipByIndex": [
          ""
        ],
        "_type": "stack",
        "_viewKeys": [
          "View 1"
        ],
        "clickable": false,
        "currentViewIndex": null,
        "currentViewKey": null,
        "disabled": false,
        "disabledByIndex": [],
        "enableFullBleed": false,
        "events": {},
        "footerPadding": "4px 12px",
        "headerPadding": "4px 12px",
        "heightType": "auto",
        "hidden": "{{ !(state_hierarchy_entity_anag.value?.rootId === table_entities_anag.selectedRow?.id && state_hierarchy_entity_anag.value?.expanded) }}",
        "hiddenByIndex": [],
        "hoistFetching": false,
        "hovered": false,
        "iconByIndex": [],
        "iconPositionByIndex": [],
        "itemMode": "static",
        "labels": [],
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overflowType": "scroll",
        "padding": "12px",
        "showBody": true,
        "showBorder": true,
        "showFooter": false,
        "showFooterBorder": true,
        "showHeader": false,
        "showHeaderBorder": true,
        "showInEditor": false,
        "tooltipByIndex": [],
        "tooltipText": "",
        "transition": "none",
        "viewKeys": [],
        "views": []
      },
      "type": "widget",
      "updatedAt": "~m1795725642765",
      "uuid": "3f63bdb9-a39d-4e7e-85d0-c36f2023883b"
    },
    "container_project_hierarchy_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795670830737",
      "folder": "",
      "id": "container_project_hierarchy_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 3.8,
        "row": 8,
        "rowGroup": "body",
        "stackPosition": {
          "height": 152,
          "ordinal": 6,
          "width": 335,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 6
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "ContainerWidget2",
      "tabIndex": null,
      "template": {
        "_align": "start",
        "_direction": "vertical",
        "_disabledByIndex": [
          ""
        ],
        "_flexWrap": false,
        "_gap": "8px",
        "_hasMigratedNestedItems": true,
        "_hiddenByIndex": [
          ""
        ],
        "_iconByIndex": [
          ""
        ],
        "_iconPositionByIndex": [
          ""
        ],
        "_ids": [
          "00030"
        ],
        "_justify": "start",
        "_labels": [
          ""
        ],
        "_tooltipByIndex": [
          ""
        ],
        "_type": "stack",
        "_viewKeys": [
          "View 1"
        ],
        "clickable": false,
        "currentViewIndex": null,
        "currentViewKey": null,
        "disabled": false,
        "disabledByIndex": [],
        "enableFullBleed": false,
        "events": {},
        "footerPadding": "4px 12px",
        "headerPadding": "4px 12px",
        "heightType": "auto",
        "hidden": "{{ !(state_hierarchy_project_anag.value?.rootId === table_projects_anag.selectedRow?.id && state_hierarchy_project_anag.value?.expanded) }}",
        "hiddenByIndex": [],
        "hoistFetching": false,
        "hovered": false,
        "iconByIndex": [],
        "iconPositionByIndex": [],
        "itemMode": "static",
        "labels": [],
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overflowType": "scroll",
        "padding": "12px",
        "showBody": true,
        "showBorder": true,
        "showFooter": false,
        "showFooterBorder": true,
        "showHeader": false,
        "showHeaderBorder": true,
        "showInEditor": false,
        "tooltipByIndex": [],
        "tooltipText": "",
        "transition": "none",
        "viewKeys": [],
        "views": []
      },
      "type": "widget",
      "updatedAt": "~m1795725610564",
      "uuid": "8d872aad-27a6-448e-a1dd-b113fdf57f32"
    },
    "entities_list": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1774621317759",
      "folder": "",
      "id": "entities_list",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": "supabase_api_secure_test",
      "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
      "screen": null,
      "style": null,
      "subBoxIds": null,
      "subtype": "RESTQuery",
      "tabIndex": null,
      "template": {
        "allowedGroupIds": [],
        "allowedGroups": [],
        "body": "",
        "bodyType": "none",
        "cacheKeyTtl": "",
        "changeset": "",
        "changesetIsObject": false,
        "changesetObject": "",
        "confirmationMessage": null,
        "cookies": "",
        "data": null,
        "enableCaching": false,
        "enableErrorTransformer": false,
        "enableTransformer": false,
        "error": null,
        "errorTransformer": "return data.error",
        "events": [
          {
            "event": "success",
            "id": "f51fe840",
            "method": "run",
            "params": {
              "src": "if (ui_state.value?.view === \"anagrafiche\") {\n  await hierarchy_entity_read_anag.trigger();\n}\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "finished": null,
        "forceResponseBase64": false,
        "functionDescription": null,
        "functionParameters": null,
        "headers": "",
        "importedQueryDefaults": {},
        "importedQueryInputs": {},
        "isFetching": false,
        "isFunction": false,
        "isImported": false,
        "isMultiplayerEdited": false,
        "lastReceivedFromResourceAt": null,
        "metadata": null,
        "notificationDuration": "",
        "offlineOptimisticResponse": null,
        "offlineQueryType": "None",
        "offlineUserQueryInputs": "",
        "openAPIOperationId": "",
        "openAPIParams": "{}",
        "openAPIRequestBody": "",
        "openAPIResolvedSpec": "",
        "overrideOrgCacheForUserCache": false,
        "paginationDataField": "",
        "paginationEnabled": false,
        "paginationLimit": "",
        "paginationPaginationField": "",
        "playgroundQueryId": null,
        "playgroundQuerySaveId": "latest",
        "playgroundQueryUuid": "",
        "privateParams": [],
        "query": "/entities?select=id,name,type,status,parent_entity_id&order=name",
        "queryDisabled": "",
        "queryDisabledMessage": "",
        "queryFailureConditions": "",
        "queryRefreshTime": "",
        "queryRunOnSelectorUpdate": false,
        "queryRunTime": null,
        "queryThrottleTime": "750",
        "queryTimeout": "10000",
        "queryTriggerDelay": "0",
        "rawData": null,
        "requestSentTimestamp": null,
        "requireConfirmation": false,
        "resourceNameOverride": "",
        "resourceTypeOverride": "",
        "runWhenModelUpdates": true,
        "runWhenPageLoads": false,
        "runWhenPageLoadsDelay": "",
        "servedFromCache": false,
        "showFailureToaster": true,
        "showLatestVersionUpdatedWarning": false,
        "showSuccessToaster": true,
        "showUpdateSetValueDynamicallyToggle": true,
        "streamResponse": false,
        "successMessage": "",
        "timestamp": 0,
        "transformer": "return data",
        "type": "GET",
        "updateSetValueDynamically": false,
        "version": 2,
        "watchedParams": [],
        "workflowId": null,
        "workflowParams": null,
        "workflowRunBodyType": "raw",
        "workflowRunExecutionType": "sync"
      },
      "type": "datasource",
      "updatedAt": "~m1795725892851",
      "uuid": null
    },
    "hierarchy_entity_read_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795639899125",
      "folder": "",
      "id": "hierarchy_entity_read_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": "supabase_api_secure_test",
      "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
      "screen": null,
      "style": null,
      "subBoxIds": null,
      "subtype": "RESTQuery",
      "tabIndex": null,
      "template": {
        "allowedGroupIds": [],
        "allowedGroups": [],
        "body": "",
        "bodyType": "none",
        "cacheKeyTtl": "",
        "changeset": "",
        "changesetIsObject": false,
        "changesetObject": "",
        "confirmationMessage": null,
        "cookies": "",
        "data": null,
        "enableCaching": false,
        "enableErrorTransformer": false,
        "enableTransformer": true,
        "error": null,
        "errorTransformer": "return data.error",
        "events": null,
        "finished": null,
        "forceResponseBase64": false,
        "functionDescription": null,
        "functionParameters": null,
        "headers": "[{\"key\":\"Prefer\",\"value\":\"count=exact\"}]",
        "importedQueryDefaults": {},
        "importedQueryInputs": {},
        "isFetching": false,
        "isFunction": false,
        "isImported": false,
        "lastReceivedFromResourceAt": null,
        "metadata": null,
        "notificationDuration": "",
        "offlineOptimisticResponse": null,
        "offlineQueryType": "None",
        "offlineUserQueryInputs": "",
        "openAPIOperationId": "",
        "openAPIParams": "{}",
        "openAPIRequestBody": "",
        "openAPIResolvedSpec": "",
        "overrideOrgCacheForUserCache": false,
        "paginationDataField": "",
        "paginationEnabled": false,
        "paginationLimit": "",
        "paginationPaginationField": "",
        "playgroundQueryId": null,
        "playgroundQuerySaveId": "latest",
        "playgroundQueryUuid": "",
        "privateParams": [],
        "query": "/entities?select=id,name,type,status,parent_entity_id&order=id&limit=1000",
        "queryDisabled": "",
        "queryDisabledMessage": "",
        "queryFailureConditions": "",
        "queryRefreshTime": "",
        "queryRunOnSelectorUpdate": false,
        "queryRunTime": null,
        "queryThrottleTime": "750",
        "queryTimeout": "10000",
        "queryTriggerDelay": "0",
        "rawData": null,
        "requestSentTimestamp": null,
        "requireConfirmation": false,
        "resourceNameOverride": "",
        "resourceTypeOverride": null,
        "runWhenModelUpdates": false,
        "runWhenPageLoads": false,
        "runWhenPageLoadsDelay": "",
        "servedFromCache": false,
        "showFailureToaster": false,
        "showLatestVersionUpdatedWarning": false,
        "showSuccessToaster": false,
        "showUpdateSetValueDynamicallyToggle": true,
        "streamResponse": false,
        "successMessage": "",
        "timestamp": 0,
        "transformer": "return { data, metadata };",
        "type": "GET",
        "updateSetValueDynamically": false,
        "version": 2,
        "watchedParams": [],
        "workflowId": null,
        "workflowParams": null,
        "workflowRunBodyType": "raw",
        "workflowRunExecutionType": "sync"
      },
      "type": "datasource",
      "updatedAt": "~m1795783603095",
      "uuid": null
    },
    "hierarchy_entity_view_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795640035215",
      "folder": "",
      "id": "hierarchy_entity_view_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": null,
      "subBoxIds": null,
      "subtype": "Function",
      "tabIndex": null,
      "template": {
        "funcBody": "function buildHierarchyModel(snapshot, list, readBusy, listBusy, readError, listError, parentKey) {\n  const unavailable = reason => ({ready:false, reason, rows:[], summaryById:{}, byId:{}, childrenById:{}});\n  if (readBusy || listBusy) return unavailable(\"loading\");\n  if (readError || listError) return unavailable(\"read_failed\");\n  if (!snapshot || !Array.isArray(snapshot.data) || !Array.isArray(list) ||\n      ![200,206].includes(Number(snapshot.metadata?.status))) return unavailable(\"missing_response\");\n  const headers=snapshot.metadata?.headers || {};\n  const header = name => {\n    const entry=Object.entries(headers).find(([key])=>key.toLowerCase()===name);\n    const value=entry?.[1];return Array.isArray(value)?String(value[0]??\"\"):String(value??\"\");\n  };\n  if (header(\"sb-project-ref\")!==\"utvwefciuxtwoqvvcwel\") return unavailable(\"wrong_project\");\n  if (!header(\"preference-applied\").split(\",\").some(s=>s.trim()===\"count=exact\")) return unavailable(\"missing_exact_count\");\n  const rows=snapshot.data;\n  const range=/^(\\d+)-(\\d+)\\/(\\d+)$/.exec(header(\"content-range\"));\n  const total=range?Number(range[3]):header(\"content-range\")===\"*/0\"?0:NaN;\n  if (!Number.isSafeInteger(total) || total!==rows.length || total>1000 ||\n      (rows.length && (!range || Number(range[1])!==0 || Number(range[2])!==rows.length-1)))\n    return unavailable(\"incomplete_range\");\n  const uuid=/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;\n  const own=(o,k)=>Object.prototype.hasOwnProperty.call(o,k);\n  const id=value=>String(value).toLowerCase();\n  const fields=[\"name\",\"type\",\"status\",parentKey];\n  if (!rows.every(r=>r && typeof r.id===\"string\" && uuid.test(r.id) &&\n      fields.every(k=>own(r,k)) && [\"name\",\"type\",\"status\"].every(k=>r[k]===null || typeof r[k]===\"string\") &&\n      (r[parentKey]===null || typeof r[parentKey]===\"string\" && uuid.test(r[parentKey]))))\n    return unavailable(\"unsupported_rows\");\n  const byId=Object.fromEntries(rows.map(r=>[id(r.id),r]));\n  if (Object.keys(byId).length!==rows.length) return unavailable(\"duplicate_ids\");\n  if (list.length!==rows.length) return unavailable(\"list_incomplete\");\n  const seenList=new Set();\n  for (const r of list) {\n    if (!r || typeof r.id!==\"string\" || !uuid.test(r.id) || seenList.has(id(r.id))) return unavailable(\"list_invalid\");\n    seenList.add(id(r.id));\n    const full=byId[id(r.id)];\n    if (!full || !fields.every(k=>own(r,k) && Object.is(r[k],full[k]))) return unavailable(\"list_mismatch\");\n  }\n  const childrenById=Object.fromEntries(rows.map(r=>[id(r.id),[]]));\n  for (const r of rows) {\n    if (r[parentKey]!==null) {\n      const p=id(r[parentKey]);\n      if (!byId[p]) return unavailable(\"unresolved_parent\");\n      childrenById[p].push(r);\n    }\n    let cursor=id(r.id);const seen=new Set();\n    while(cursor) {\n      if(seen.has(cursor)) return unavailable(\"cycle\");\n      seen.add(cursor);\n      const node=byId[cursor];\n      if(!node)return unavailable(\"unresolved_parent\");\n      cursor=node[parentKey]===null?null:id(node[parentKey]);\n    }\n  }\n  const name=r=>String(r?.name??\"\").trim() || \"Senza nome\";\n  const state=r=>r.status===\"ACTIVE\"?\"Attivo\":r.status===\"INACTIVE\"?\"Inattivo\":\n    r.status===null?\"Stato non definito\":String(r.status || \"Stato non compilato\");\n  const summaryById={};\n  for(const r of rows) {\n    const parent=r[parentKey]===null?null:byId[id(r[parentKey])];\n    const position=parent?\"Sotto \"+name(parent)+(parent.status===\"ACTIVE\"?\"\":\" (\"+state(parent)+\")\"):\"Nessun superiore\";\n    const count=childrenById[id(r.id)].length;\n    summaryById[id(r.id)]=position+\" · \"+(count===0?\"Nessun figlio\":count===1?\"1 figlio\":count+\" figli\");\n    childrenById[id(r.id)].sort((a,b)=>name(a).localeCompare(name(b),\"it\")||a.id.localeCompare(b.id));\n  }\n  return {ready:true,reason:null,rows,byId,childrenById,summaryById,total};\n}\nreturn buildHierarchyModel(\n  {{ hierarchy_entity_read_anag.data }}, {{ entities_list.data }},\n  {{ hierarchy_entity_read_anag.isFetching }}, {{ entities_list.isFetching }},\n  {{ hierarchy_entity_read_anag.error }}, {{ entities_list.error }}, \"parent_entity_id\"\n);\n",
        "runBehavior": "throttled",
        "value": ""
      },
      "type": "function",
      "updatedAt": "~m1795640047946",
      "uuid": null
    },
    "hierarchy_project_read_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795639730258",
      "folder": "",
      "id": "hierarchy_project_read_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": "supabase_api_secure_test",
      "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
      "screen": null,
      "style": null,
      "subBoxIds": null,
      "subtype": "RESTQuery",
      "tabIndex": null,
      "template": {
        "allowedGroupIds": [],
        "allowedGroups": [],
        "body": "",
        "bodyType": "none",
        "cacheKeyTtl": "",
        "changeset": "",
        "changesetIsObject": false,
        "changesetObject": "",
        "confirmationMessage": null,
        "cookies": "",
        "data": null,
        "enableCaching": false,
        "enableErrorTransformer": false,
        "enableTransformer": true,
        "error": null,
        "errorTransformer": "return data.error",
        "events": null,
        "finished": null,
        "forceResponseBase64": false,
        "functionDescription": null,
        "functionParameters": null,
        "headers": "[{\"key\":\"Prefer\",\"value\":\"count=exact\"}]",
        "importedQueryDefaults": {},
        "importedQueryInputs": {},
        "isFetching": false,
        "isFunction": false,
        "isImported": false,
        "lastReceivedFromResourceAt": null,
        "metadata": null,
        "notificationDuration": "",
        "offlineOptimisticResponse": null,
        "offlineQueryType": "None",
        "offlineUserQueryInputs": "",
        "openAPIOperationId": "",
        "openAPIParams": "{}",
        "openAPIRequestBody": "",
        "openAPIResolvedSpec": "",
        "overrideOrgCacheForUserCache": false,
        "paginationDataField": "",
        "paginationEnabled": false,
        "paginationLimit": "",
        "paginationPaginationField": "",
        "playgroundQueryId": null,
        "playgroundQuerySaveId": "latest",
        "playgroundQueryUuid": "",
        "privateParams": [],
        "query": "/projects?select=id,name,type,status,parent_project_id&order=id&limit=1000",
        "queryDisabled": "",
        "queryDisabledMessage": "",
        "queryFailureConditions": "",
        "queryRefreshTime": "",
        "queryRunOnSelectorUpdate": false,
        "queryRunTime": null,
        "queryThrottleTime": "750",
        "queryTimeout": "10000",
        "queryTriggerDelay": "0",
        "rawData": null,
        "requestSentTimestamp": null,
        "requireConfirmation": false,
        "resourceNameOverride": "",
        "resourceTypeOverride": null,
        "runWhenModelUpdates": false,
        "runWhenPageLoads": false,
        "runWhenPageLoadsDelay": "",
        "servedFromCache": false,
        "showFailureToaster": false,
        "showLatestVersionUpdatedWarning": false,
        "showSuccessToaster": false,
        "showUpdateSetValueDynamicallyToggle": true,
        "streamResponse": false,
        "successMessage": "",
        "timestamp": 0,
        "transformer": "return { data, metadata };",
        "type": "GET",
        "updateSetValueDynamically": false,
        "version": 2,
        "watchedParams": [],
        "workflowId": null,
        "workflowParams": null,
        "workflowRunBodyType": "raw",
        "workflowRunExecutionType": "sync"
      },
      "type": "datasource",
      "updatedAt": "~m1795783593501",
      "uuid": null
    },
    "hierarchy_project_view_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795639966616",
      "folder": "",
      "id": "hierarchy_project_view_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": null,
      "subBoxIds": null,
      "subtype": "Function",
      "tabIndex": null,
      "template": {
        "funcBody": "function buildHierarchyModel(snapshot, list, readBusy, listBusy, readError, listError, parentKey) {\n  const unavailable = reason => ({ready:false, reason, rows:[], summaryById:{}, byId:{}, childrenById:{}});\n  if (readBusy || listBusy) return unavailable(\"loading\");\n  if (readError || listError) return unavailable(\"read_failed\");\n  if (!snapshot || !Array.isArray(snapshot.data) || !Array.isArray(list) ||\n      ![200,206].includes(Number(snapshot.metadata?.status))) return unavailable(\"missing_response\");\n  const headers=snapshot.metadata?.headers || {};\n  const header = name => {\n    const entry=Object.entries(headers).find(([key])=>key.toLowerCase()===name);\n    const value=entry?.[1];return Array.isArray(value)?String(value[0]??\"\"):String(value??\"\");\n  };\n  if (header(\"sb-project-ref\")!==\"utvwefciuxtwoqvvcwel\") return unavailable(\"wrong_project\");\n  if (!header(\"preference-applied\").split(\",\").some(s=>s.trim()===\"count=exact\")) return unavailable(\"missing_exact_count\");\n  const rows=snapshot.data;\n  const range=/^(\\d+)-(\\d+)\\/(\\d+)$/.exec(header(\"content-range\"));\n  const total=range?Number(range[3]):header(\"content-range\")===\"*/0\"?0:NaN;\n  if (!Number.isSafeInteger(total) || total!==rows.length || total>1000 ||\n      (rows.length && (!range || Number(range[1])!==0 || Number(range[2])!==rows.length-1)))\n    return unavailable(\"incomplete_range\");\n  const uuid=/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;\n  const own=(o,k)=>Object.prototype.hasOwnProperty.call(o,k);\n  const id=value=>String(value).toLowerCase();\n  const fields=[\"name\",\"type\",\"status\",parentKey];\n  if (!rows.every(r=>r && typeof r.id===\"string\" && uuid.test(r.id) &&\n      fields.every(k=>own(r,k)) && [\"name\",\"type\",\"status\"].every(k=>r[k]===null || typeof r[k]===\"string\") &&\n      (r[parentKey]===null || typeof r[parentKey]===\"string\" && uuid.test(r[parentKey]))))\n    return unavailable(\"unsupported_rows\");\n  const byId=Object.fromEntries(rows.map(r=>[id(r.id),r]));\n  if (Object.keys(byId).length!==rows.length) return unavailable(\"duplicate_ids\");\n  if (list.length!==rows.length) return unavailable(\"list_incomplete\");\n  const seenList=new Set();\n  for (const r of list) {\n    if (!r || typeof r.id!==\"string\" || !uuid.test(r.id) || seenList.has(id(r.id))) return unavailable(\"list_invalid\");\n    seenList.add(id(r.id));\n    const full=byId[id(r.id)];\n    if (!full || !fields.every(k=>own(r,k) && Object.is(r[k],full[k]))) return unavailable(\"list_mismatch\");\n  }\n  const childrenById=Object.fromEntries(rows.map(r=>[id(r.id),[]]));\n  for (const r of rows) {\n    if (r[parentKey]!==null) {\n      const p=id(r[parentKey]);\n      if (!byId[p]) return unavailable(\"unresolved_parent\");\n      childrenById[p].push(r);\n    }\n    let cursor=id(r.id);const seen=new Set();\n    while(cursor) {\n      if(seen.has(cursor)) return unavailable(\"cycle\");\n      seen.add(cursor);\n      const node=byId[cursor];\n      if(!node)return unavailable(\"unresolved_parent\");\n      cursor=node[parentKey]===null?null:id(node[parentKey]);\n    }\n  }\n  const name=r=>String(r?.name??\"\").trim() || \"Senza nome\";\n  const state=r=>r.status===\"ACTIVE\"?\"Attivo\":r.status===\"INACTIVE\"?\"Inattivo\":\n    r.status===null?\"Stato non definito\":String(r.status || \"Stato non compilato\");\n  const summaryById={};\n  for(const r of rows) {\n    const parent=r[parentKey]===null?null:byId[id(r[parentKey])];\n    const position=parent?\"Sotto \"+name(parent)+(parent.status===\"ACTIVE\"?\"\":\" (\"+state(parent)+\")\"):\"Nessun superiore\";\n    const count=childrenById[id(r.id)].length;\n    summaryById[id(r.id)]=position+\" · \"+(count===0?\"Nessun figlio\":count===1?\"1 figlio\":count+\" figli\");\n    childrenById[id(r.id)].sort((a,b)=>name(a).localeCompare(name(b),\"it\")||a.id.localeCompare(b.id));\n  }\n  return {ready:true,reason:null,rows,byId,childrenById,summaryById,total};\n}\nreturn buildHierarchyModel(\n  {{ hierarchy_project_read_anag.data }}, {{ projects_list.data }},\n  {{ hierarchy_project_read_anag.isFetching }}, {{ projects_list.isFetching }},\n  {{ hierarchy_project_read_anag.error }}, {{ projects_list.error }}, \"parent_project_id\"\n);\n",
        "runBehavior": "throttled",
        "value": ""
      },
      "type": "function",
      "updatedAt": "~m1795640017385",
      "uuid": null
    },
    "projects_list": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1774621050403",
      "folder": "",
      "id": "projects_list",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": "supabase_api_secure_test",
      "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
      "screen": null,
      "style": null,
      "subBoxIds": null,
      "subtype": "RESTQuery",
      "tabIndex": null,
      "template": {
        "allowedGroupIds": [],
        "allowedGroups": [],
        "body": "",
        "bodyType": "none",
        "cacheKeyTtl": "",
        "changeset": "",
        "changesetIsObject": false,
        "changesetObject": "",
        "confirmationMessage": null,
        "cookies": "",
        "data": null,
        "enableCaching": false,
        "enableErrorTransformer": false,
        "enableTransformer": false,
        "error": null,
        "errorTransformer": "return data.error",
        "events": [
          {
            "event": "success",
            "id": "72150b4a",
            "method": "run",
            "params": {
              "src": "if (ui_state.value?.view === \"anagrafiche\") {\n  await hierarchy_project_read_anag.trigger();\n}\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "finished": null,
        "forceResponseBase64": false,
        "functionDescription": null,
        "functionParameters": null,
        "headers": "[{\"key\":\"\",\"value\":\"\"}]",
        "importedQueryDefaults": {},
        "importedQueryInputs": {},
        "isFetching": false,
        "isFunction": false,
        "isImported": false,
        "isMultiplayerEdited": false,
        "lastReceivedFromResourceAt": null,
        "metadata": null,
        "notificationDuration": "",
        "offlineOptimisticResponse": null,
        "offlineQueryType": "None",
        "offlineUserQueryInputs": "",
        "openAPIOperationId": "",
        "openAPIParams": "{}",
        "openAPIRequestBody": "",
        "openAPIResolvedSpec": "",
        "overrideOrgCacheForUserCache": false,
        "paginationDataField": "",
        "paginationEnabled": false,
        "paginationLimit": "",
        "paginationPaginationField": "",
        "playgroundQueryId": null,
        "playgroundQuerySaveId": "latest",
        "playgroundQueryUuid": "",
        "privateParams": [],
        "query": "/projects?select=id,name,type,status,parent_project_id&order=name",
        "queryDisabled": "",
        "queryDisabledMessage": "",
        "queryFailureConditions": "",
        "queryRefreshTime": "",
        "queryRunOnSelectorUpdate": false,
        "queryRunTime": null,
        "queryThrottleTime": "750",
        "queryTimeout": "10000",
        "queryTriggerDelay": "0",
        "rawData": null,
        "requestSentTimestamp": null,
        "requireConfirmation": false,
        "resourceNameOverride": "",
        "resourceTypeOverride": "",
        "runWhenModelUpdates": true,
        "runWhenPageLoads": false,
        "runWhenPageLoadsDelay": "",
        "servedFromCache": false,
        "showFailureToaster": true,
        "showLatestVersionUpdatedWarning": false,
        "showSuccessToaster": true,
        "showUpdateSetValueDynamicallyToggle": true,
        "streamResponse": false,
        "successMessage": "",
        "timestamp": 0,
        "transformer": "return data",
        "type": "GET",
        "updateSetValueDynamically": false,
        "version": 2,
        "watchedParams": [],
        "workflowId": null,
        "workflowParams": null,
        "workflowRunBodyType": "raw",
        "workflowRunExecutionType": "sync"
      },
      "type": "datasource",
      "updatedAt": "~m1795725923434",
      "uuid": null
    },
    "save_snapshot_entity_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793389204045",
      "folder": "",
      "id": "save_snapshot_entity_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": "supabase_api_secure_test",
      "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
      "screen": "page1",
      "style": null,
      "subBoxIds": null,
      "subtype": "RESTQuery",
      "tabIndex": null,
      "template": {
        "allowedGroupIds": [],
        "allowedGroups": [],
        "body": "",
        "bodyType": "none",
        "cacheKeyTtl": "",
        "changeset": "",
        "changesetIsObject": false,
        "changesetObject": "",
        "confirmationMessage": null,
        "cookies": "",
        "data": null,
        "enableCaching": false,
        "enableErrorTransformer": false,
        "enableTransformer": true,
        "error": null,
        "errorTransformer": "return data.error",
        "events": null,
        "finished": null,
        "forceResponseBase64": false,
        "functionDescription": null,
        "functionParameters": null,
        "headers": "[{\"key\":\"Prefer\",\"value\":\"count=exact\"}]",
        "importedQueryDefaults": {},
        "importedQueryInputs": {},
        "isFetching": false,
        "isFunction": false,
        "isImported": false,
        "lastReceivedFromResourceAt": null,
        "metadata": null,
        "notificationDuration": "",
        "offlineOptimisticResponse": null,
        "offlineQueryType": "None",
        "offlineUserQueryInputs": "",
        "openAPIOperationId": "",
        "openAPIParams": "{}",
        "openAPIRequestBody": "",
        "openAPIResolvedSpec": "",
        "overrideOrgCacheForUserCache": false,
        "paginationDataField": "",
        "paginationEnabled": false,
        "paginationLimit": "",
        "paginationPaginationField": "",
        "playgroundQueryId": null,
        "playgroundQuerySaveId": "latest",
        "playgroundQueryUuid": "",
        "privateParams": [],
        "query": "/entities?select=id,name,type,status,parent_entity_id&order=id&limit=1000",
        "queryDisabled": "",
        "queryDisabledMessage": "",
        "queryFailureConditions": "",
        "queryRefreshTime": "",
        "queryRunOnSelectorUpdate": false,
        "queryRunTime": null,
        "queryThrottleTime": "750",
        "queryTimeout": "10000",
        "queryTriggerDelay": "0",
        "rawData": null,
        "requestSentTimestamp": null,
        "requireConfirmation": false,
        "resourceNameOverride": "",
        "resourceTypeOverride": null,
        "runWhenModelUpdates": false,
        "runWhenPageLoads": false,
        "runWhenPageLoadsDelay": "",
        "servedFromCache": false,
        "showFailureToaster": false,
        "showLatestVersionUpdatedWarning": false,
        "showSuccessToaster": false,
        "showUpdateSetValueDynamicallyToggle": true,
        "streamResponse": false,
        "successMessage": "",
        "timestamp": 0,
        "transformer": "return { data, metadata };",
        "type": "GET",
        "updateSetValueDynamically": false,
        "version": 2,
        "watchedParams": [],
        "workflowId": null,
        "workflowParams": null,
        "workflowRunBodyType": "raw",
        "workflowRunExecutionType": "sync"
      },
      "type": "datasource",
      "updatedAt": "~m1795725761192",
      "uuid": null
    },
    "save_snapshot_project_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793388412162",
      "folder": "",
      "id": "save_snapshot_project_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": "supabase_api_secure_test",
      "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
      "screen": "page1",
      "style": null,
      "subBoxIds": null,
      "subtype": "RESTQuery",
      "tabIndex": null,
      "template": {
        "allowedGroupIds": [],
        "allowedGroups": [],
        "body": "",
        "bodyType": "none",
        "cacheKeyTtl": "",
        "changeset": "",
        "changesetIsObject": false,
        "changesetObject": "",
        "confirmationMessage": null,
        "cookies": "",
        "data": null,
        "enableCaching": false,
        "enableErrorTransformer": false,
        "enableTransformer": true,
        "error": null,
        "errorTransformer": "return data.error",
        "events": null,
        "finished": null,
        "forceResponseBase64": false,
        "functionDescription": null,
        "functionParameters": null,
        "headers": "[{\"key\":\"Prefer\",\"value\":\"count=exact\"}]",
        "importedQueryDefaults": {},
        "importedQueryInputs": {},
        "isFetching": false,
        "isFunction": false,
        "isImported": false,
        "lastReceivedFromResourceAt": null,
        "metadata": null,
        "notificationDuration": "",
        "offlineOptimisticResponse": null,
        "offlineQueryType": "None",
        "offlineUserQueryInputs": "",
        "openAPIOperationId": "",
        "openAPIParams": "{}",
        "openAPIRequestBody": "",
        "openAPIResolvedSpec": "",
        "overrideOrgCacheForUserCache": false,
        "paginationDataField": "",
        "paginationEnabled": false,
        "paginationLimit": "",
        "paginationPaginationField": "",
        "playgroundQueryId": null,
        "playgroundQuerySaveId": "latest",
        "playgroundQueryUuid": "",
        "privateParams": [],
        "query": "/projects?select=id,name,type,status,parent_project_id&order=id&limit=1000",
        "queryDisabled": "",
        "queryDisabledMessage": "",
        "queryFailureConditions": "",
        "queryRefreshTime": "",
        "queryRunOnSelectorUpdate": false,
        "queryRunTime": null,
        "queryThrottleTime": "750",
        "queryTimeout": "10000",
        "queryTriggerDelay": "0",
        "rawData": null,
        "requestSentTimestamp": null,
        "requireConfirmation": false,
        "resourceNameOverride": "",
        "resourceTypeOverride": null,
        "runWhenModelUpdates": false,
        "runWhenPageLoads": false,
        "runWhenPageLoadsDelay": "",
        "servedFromCache": false,
        "showFailureToaster": false,
        "showLatestVersionUpdatedWarning": false,
        "showSuccessToaster": false,
        "showUpdateSetValueDynamicallyToggle": true,
        "streamResponse": false,
        "successMessage": "",
        "timestamp": 0,
        "transformer": "return { data, metadata };",
        "type": "GET",
        "updateSetValueDynamically": false,
        "version": 2,
        "watchedParams": [],
        "workflowId": null,
        "workflowParams": null,
        "workflowRunBodyType": "raw",
        "workflowRunExecutionType": "sync"
      },
      "type": "datasource",
      "updatedAt": "~m1795725744903",
      "uuid": null
    },
    "select_edit_entity_parent_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795724987744",
      "folder": "",
      "id": "select_edit_entity_parent_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_edit_entity_anag",
        "height": 0.2,
        "row": 0.2,
        "rowGroup": "body",
        "stackPosition": {
          "height": 64,
          "ordinal": 5,
          "width": 280,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 4
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "SelectWidget2",
      "tabIndex": null,
      "template": {
        "_captionByIndex": [],
        "_colorByIndex": [],
        "_disabledByIndex": [],
        "_fallbackTextByIndex": [],
        "_hasMigratedNestedItems": true,
        "_hiddenByIndex": [],
        "_iconByIndex": [],
        "_ids": [],
        "_imageByIndex": [],
        "_labels": [],
        "_tooltipByIndex": [],
        "_validate": false,
        "_values": [],
        "allowCustomValue": false,
        "allowDeselect": false,
        "automaticItemColors": false,
        "captionByIndex": [],
        "clearInputValueOnChange": false,
        "colorByIndex": [],
        "customValidation": "",
        "data": "{{ (() => {\n  const records = hierarchy_entity_view_anag.value?.ready ? hierarchy_entity_view_anag.value.rows : [];\n  const original = state_edit_entity_anag.value;\n  const ownId = original?.id || null;\n  const excluded = new Set(ownId ? [String(ownId).toLowerCase()] : []);\n  // UI safeguard: exclude children and descendants of the edited object.\n  if (ownId) {\n    let frontier = [String(ownId).toLowerCase()];\n    while (frontier.length) {\n      const id = frontier.pop();\n      for (const r of records) {\n        if (!r.parent_entity_id || String(r.parent_entity_id).toLowerCase() !== id) continue;\n        const next = String(r.id).toLowerCase();\n        if (!excluded.has(next)) { excluded.add(next); frontier.push(next); }\n      }\n    }\n  }\n  const prefix = [\n    { value: \"__KEEP_PARENT__\", label: \"Mantieni superiore attuale\" },\n    { value: \"__NO_PARENT__\", label: \"Nessun superiore (rimuovi collegamento)\" }\n  ];\n  return prefix.concat(records\n    .filter(r => r?.id && !excluded.has(String(r.id).toLowerCase()))\n    .map(r => ({\n      value: r.id,\n      label: `${String(r.name || \"Senza nome\")} · ${r.status === \"ACTIVE\" ? \"Attivo\" : r.status === \"INACTIVE\" ? \"Inattivo\" : r.status === null ? \"Stato non definito\" : r.status} · ${String(r.id).slice(0,8)}`\n    }))\n    .sort((a,b) => a.label.localeCompare(b.label, \"it\")));\n})() }}",
        "deprecatedLabels": [],
        "disabled": "{{ !hierarchy_entity_view_anag.value?.ready }}",
        "disabledByIndex": [],
        "disabledValues": [],
        "emptyMessage": "No options",
        "events": {},
        "fallbackTextByIndex": [],
        "formDataKey": "{{ self.id }}",
        "hidden": "{{ !(state_hierarchy_entity_anag.value?.editId === state_edit_entity_anag.value?.id && state_hierarchy_entity_anag.value?.editExpanded) }}",
        "hiddenByIndex": [],
        "hideValidationMessage": false,
        "iconAfter": "",
        "iconBefore": "",
        "iconByIndex": [],
        "imageByIndex": [],
        "inputValue": "",
        "invalid": false,
        "itemAdornmentShape": "circle",
        "itemAdornmentSize": "auto",
        "itemMode": "dynamic",
        "label": "Entità superiore",
        "labelAlign": "left",
        "labelCaption": "",
        "labelPosition": "top",
        "labelWidth": "33",
        "labelWidthUnit": "%",
        "labelWrap": true,
        "labels": "{{ item.label }}",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overlayMaxHeight": 375,
        "overlayMinWidth": null,
        "placeholder": "Mantieni o scegli il superiore",
        "readOnly": false,
        "required": false,
        "searchMode": "fuzzy",
        "selectedIndex": null,
        "selectedItem": null,
        "selectedLabel": "",
        "showClear": false,
        "showInEditor": false,
        "showSelectionIndicator": true,
        "style": {
          "fontFamily": "Source Sans 3",
          "fontSize": "21px",
          "fontWeight": "400"
        },
        "textAfter": "",
        "textBefore": "",
        "tooltipByIndex": [],
        "tooltipText": "",
        "validationMessage": "",
        "value": "__KEEP_PARENT__",
        "values": "{{ item.value }}"
      },
      "type": "widget",
      "updatedAt": "~m1795783928473",
      "uuid": "8f1f4712-3ae1-4305-9c4f-aabdecfb7e20"
    },
    "select_edit_project_parent_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795724899527",
      "folder": "",
      "id": "select_edit_project_parent_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_edit_project_anag",
        "height": 0.2,
        "row": 0.2,
        "rowGroup": "body",
        "stackPosition": {
          "height": 64,
          "ordinal": 5,
          "width": 280,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 4
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "SelectWidget2",
      "tabIndex": null,
      "template": {
        "_captionByIndex": [],
        "_colorByIndex": [],
        "_disabledByIndex": [],
        "_fallbackTextByIndex": [],
        "_hasMigratedNestedItems": true,
        "_hiddenByIndex": [],
        "_iconByIndex": [],
        "_ids": [],
        "_imageByIndex": [],
        "_labels": [],
        "_tooltipByIndex": [],
        "_validate": false,
        "_values": [],
        "allowCustomValue": false,
        "allowDeselect": false,
        "automaticItemColors": false,
        "captionByIndex": [],
        "clearInputValueOnChange": false,
        "colorByIndex": [],
        "customValidation": "",
        "data": "{{ (() => {\n  const records = hierarchy_project_view_anag.value?.ready ? hierarchy_project_view_anag.value.rows : [];\n  const original = state_edit_project_anag.value;\n  const ownId = original?.id || null;\n  const excluded = new Set(ownId ? [String(ownId).toLowerCase()] : []);\n  // UI safeguard: exclude children and descendants of the edited object.\n  if (ownId) {\n    let frontier = [String(ownId).toLowerCase()];\n    while (frontier.length) {\n      const id = frontier.pop();\n      for (const r of records) {\n        if (!r.parent_project_id || String(r.parent_project_id).toLowerCase() !== id) continue;\n        const next = String(r.id).toLowerCase();\n        if (!excluded.has(next)) { excluded.add(next); frontier.push(next); }\n      }\n    }\n  }\n  const prefix = [\n    { value: \"__KEEP_PARENT__\", label: \"Mantieni superiore attuale\" },\n    { value: \"__NO_PARENT__\", label: \"Nessun superiore (rimuovi collegamento)\" }\n  ];\n  return prefix.concat(records\n    .filter(r => r?.id && !excluded.has(String(r.id).toLowerCase()))\n    .map(r => ({\n      value: r.id,\n      label: `${String(r.name || \"Senza nome\")} · ${r.status === \"ACTIVE\" ? \"Attivo\" : r.status === \"INACTIVE\" ? \"Inattivo\" : r.status === null ? \"Stato non definito\" : r.status} · ${String(r.id).slice(0,8)}`\n    }))\n    .sort((a,b) => a.label.localeCompare(b.label, \"it\")));\n})() }}",
        "deprecatedLabels": [],
        "disabled": "{{ !hierarchy_project_view_anag.value?.ready }}",
        "disabledByIndex": [],
        "disabledValues": [],
        "emptyMessage": "No options",
        "events": {},
        "fallbackTextByIndex": [],
        "formDataKey": "{{ self.id }}",
        "hidden": "{{ !(state_hierarchy_project_anag.value?.editId === state_edit_project_anag.value?.id && state_hierarchy_project_anag.value?.editExpanded) }}",
        "hiddenByIndex": [],
        "hideValidationMessage": false,
        "iconAfter": "",
        "iconBefore": "",
        "iconByIndex": [],
        "imageByIndex": [],
        "inputValue": "",
        "invalid": false,
        "itemAdornmentShape": "circle",
        "itemAdornmentSize": "auto",
        "itemMode": "dynamic",
        "label": "Progetto superiore",
        "labelAlign": "left",
        "labelCaption": "",
        "labelPosition": "top",
        "labelWidth": "33",
        "labelWidthUnit": "%",
        "labelWrap": true,
        "labels": "{{ item.label }}",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overlayMaxHeight": 375,
        "overlayMinWidth": null,
        "placeholder": "Mantieni o scegli il superiore",
        "readOnly": false,
        "required": false,
        "searchMode": "fuzzy",
        "selectedIndex": null,
        "selectedItem": null,
        "selectedLabel": "",
        "showClear": false,
        "showInEditor": false,
        "showSelectionIndicator": true,
        "style": {
          "fontFamily": "Source Sans 3",
          "fontSize": "21px",
          "fontWeight": "400"
        },
        "textAfter": "",
        "textBefore": "",
        "tooltipByIndex": [],
        "tooltipText": "",
        "validationMessage": "",
        "value": "__KEEP_PARENT__",
        "values": "{{ item.value }}"
      },
      "type": "widget",
      "updatedAt": "~m1795783909307",
      "uuid": "a7b154bd-9d9a-4559-900d-133c1ca8184e"
    },
    "select_entity_hierarchy_child_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795671917012",
      "folder": "",
      "id": "select_entity_hierarchy_child_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_entity_hierarchy_anag",
        "height": 0.2,
        "row": 0.6,
        "rowGroup": "body",
        "stackPosition": {
          "height": 64,
          "ordinal": 1,
          "width": 99,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 4
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "SelectWidget2",
      "tabIndex": null,
      "template": {
        "_captionByIndex": [],
        "_colorByIndex": [],
        "_disabledByIndex": [],
        "_fallbackTextByIndex": [],
        "_hasMigratedNestedItems": true,
        "_hiddenByIndex": [],
        "_iconByIndex": [],
        "_ids": [],
        "_imageByIndex": [],
        "_labels": [],
        "_tooltipByIndex": [],
        "_validate": false,
        "_values": [],
        "allowCustomValue": false,
        "allowDeselect": false,
        "automaticItemColors": false,
        "captionByIndex": [],
        "clearInputValueOnChange": false,
        "colorByIndex": [],
        "customValidation": "",
        "data": "{{ (() => {\nconst model = hierarchy_entity_view_anag.value;\nconst ui = state_hierarchy_entity_anag.value || {};\nconst rootId = table_entities_anag.selectedRow?.id;\nconst ownId = String(rootId || \"\").toLowerCase();\nlet cursorId = ui.rootId === rootId ? String(ui.cursorId || rootId).toLowerCase() : ownId;\nif (!model?.ready || !model.byId[ownId]) return [];\nconst seen = new Set();\nlet probe = cursorId;\nwhile (probe && probe !== ownId && !seen.has(probe)) {\n seen.add(probe);\n const p = model.byId[probe]?.parent_entity_id;\n probe = p ? String(p).toLowerCase() : \"\";\n}\nif (probe !== ownId) cursorId = ownId;\nconst current = model.byId[cursorId];\nconst children = model.childrenById[cursorId] || [];\nreturn children.map(r => ({ value:r.id, label:(String(r.name || \"\").trim() || \"Senza nome\")+\" · \"+(r.status === \"ACTIVE\" ? \"Attivo\" : r.status === \"INACTIVE\" ? \"Inattivo\" : r.status === null ? \"Stato non definito\" : r.status)+\" · \"+r.id.slice(0,8) }));\n})() }}",
        "deprecatedLabels": [],
        "disabled": "{{ !hierarchy_entity_view_anag.value?.ready }}",
        "disabledByIndex": [],
        "disabledValues": [],
        "emptyMessage": "No options",
        "events": [
          {
            "event": "change",
            "id": "864b3953",
            "method": "run",
            "params": {
              "src": "const next = select_entity_hierarchy_child_anag.value;\nconst id = table_entities_anag.selectedRow?.id;\nconst old = state_hierarchy_entity_anag.value || {};\nconst model = hierarchy_entity_view_anag.value;\nif (!id || !next || !model?.ready) return;\nconst current = old.rootId === id ? old.cursorId || id : id;\nif (!(model.childrenById[String(current).toLowerCase()] || []).some(r => String(r.id).toLowerCase() === String(next).toLowerCase())) return;\nawait state_hierarchy_entity_anag.setValue({ ...old, rootId:id, expanded:true, cursorId:next, trail:[...(old.rootId === id ? old.trail || [] : []),current] });\nawait select_entity_hierarchy_child_anag.setValue(null);\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "fallbackTextByIndex": [],
        "formDataKey": "{{ self.id }}",
        "hidden": false,
        "hiddenByIndex": [],
        "hideValidationMessage": false,
        "iconAfter": "",
        "iconBefore": "",
        "iconByIndex": [],
        "imageByIndex": [],
        "inputValue": "",
        "invalid": false,
        "itemAdornmentShape": "circle",
        "itemAdornmentSize": "auto",
        "itemMode": "dynamic",
        "label": "Esplora i figli di…",
        "labelAlign": "left",
        "labelCaption": "",
        "labelPosition": "top",
        "labelWidth": "33",
        "labelWidthUnit": "%",
        "labelWrap": true,
        "labels": "{{ item.label }}",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overlayMaxHeight": 375,
        "overlayMinWidth": null,
        "placeholder": "Scegli un figlio diretto",
        "readOnly": false,
        "required": false,
        "searchMode": "fuzzy",
        "selectedIndex": null,
        "selectedItem": null,
        "selectedLabel": "",
        "showClear": true,
        "showInEditor": false,
        "showSelectionIndicator": true,
        "style": {
          "fontFamily": "Source Sans 3",
          "fontSize": "21px",
          "fontWeight": "400"
        },
        "textAfter": "",
        "textBefore": "",
        "tooltipByIndex": [],
        "tooltipText": "",
        "validationMessage": "",
        "value": null,
        "values": "{{ item.value }}"
      },
      "type": "widget",
      "updatedAt": "~m1795783893307",
      "uuid": "4a6d0ad5-3020-4754-b7a4-37fad668502d"
    },
    "select_project_hierarchy_child_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795671108279",
      "folder": "",
      "id": "select_project_hierarchy_child_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_project_hierarchy_anag",
        "height": 0.2,
        "row": 0.6,
        "rowGroup": "body",
        "stackPosition": {
          "height": 8,
          "ordinal": 1,
          "width": 99,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 4
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "SelectWidget2",
      "tabIndex": null,
      "template": {
        "_captionByIndex": [],
        "_colorByIndex": [],
        "_disabledByIndex": [],
        "_fallbackTextByIndex": [],
        "_hasMigratedNestedItems": true,
        "_hiddenByIndex": [],
        "_iconByIndex": [],
        "_ids": [],
        "_imageByIndex": [],
        "_labels": [],
        "_tooltipByIndex": [],
        "_validate": false,
        "_values": [],
        "allowCustomValue": false,
        "allowDeselect": false,
        "automaticItemColors": false,
        "captionByIndex": [],
        "clearInputValueOnChange": false,
        "colorByIndex": [],
        "customValidation": "",
        "data": "{{ (() => {\nconst model = hierarchy_project_view_anag.value;\nconst ui = state_hierarchy_project_anag.value || {};\nconst rootId = table_projects_anag.selectedRow?.id;\nconst ownId = String(rootId || \"\").toLowerCase();\nlet cursorId = ui.rootId === rootId ? String(ui.cursorId || rootId).toLowerCase() : ownId;\nif (!model?.ready || !model.byId[ownId]) return [];\nconst seen = new Set();\nlet probe = cursorId;\nwhile (probe && probe !== ownId && !seen.has(probe)) {\n seen.add(probe);\n const p = model.byId[probe]?.parent_project_id;\n probe = p ? String(p).toLowerCase() : \"\";\n}\nif (probe !== ownId) cursorId = ownId;\nconst current = model.byId[cursorId];\nconst children = model.childrenById[cursorId] || [];\nreturn children.map(r => ({ value:r.id, label:(String(r.name || \"\").trim() || \"Senza nome\")+\" · \"+(r.status === \"ACTIVE\" ? \"Attivo\" : r.status === \"INACTIVE\" ? \"Inattivo\" : r.status === null ? \"Stato non definito\" : r.status)+\" · \"+r.id.slice(0,8) }));\n})() }}",
        "deprecatedLabels": [],
        "disabled": "{{ !hierarchy_project_view_anag.value?.ready }}",
        "disabledByIndex": [],
        "disabledValues": [],
        "emptyMessage": "No options",
        "events": [
          {
            "event": "change",
            "id": "4502bcc1",
            "method": "run",
            "params": {
              "src": "const next = select_project_hierarchy_child_anag.value;\nconst id = table_projects_anag.selectedRow?.id;\nconst old = state_hierarchy_project_anag.value || {};\nconst model = hierarchy_project_view_anag.value;\nif (!id || !next || !model?.ready) return;\nconst current = old.rootId === id ? old.cursorId || id : id;\nif (!(model.childrenById[String(current).toLowerCase()] || []).some(r => String(r.id).toLowerCase() === String(next).toLowerCase())) return;\nawait state_hierarchy_project_anag.setValue({ ...old, rootId:id, expanded:true, cursorId:next, trail:[...(old.rootId === id ? old.trail || [] : []),current] });\nawait select_project_hierarchy_child_anag.setValue(null);\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "fallbackTextByIndex": [],
        "formDataKey": "{{ self.id }}",
        "hidden": false,
        "hiddenByIndex": [],
        "hideValidationMessage": false,
        "iconAfter": "",
        "iconBefore": "",
        "iconByIndex": [],
        "imageByIndex": [],
        "inputValue": "",
        "invalid": false,
        "itemAdornmentShape": "circle",
        "itemAdornmentSize": "auto",
        "itemMode": "dynamic",
        "label": "Esplora i figli di…",
        "labelAlign": "left",
        "labelCaption": "",
        "labelPosition": "top",
        "labelWidth": "33",
        "labelWidthUnit": "%",
        "labelWrap": true,
        "labels": "{{ item.label }}",
        "loading": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overlayMaxHeight": 375,
        "overlayMinWidth": null,
        "placeholder": "Scegli un figlio diretto",
        "readOnly": false,
        "required": false,
        "searchMode": "fuzzy",
        "selectedIndex": null,
        "selectedItem": null,
        "selectedLabel": "",
        "showClear": true,
        "showInEditor": false,
        "showSelectionIndicator": true,
        "style": {
          "fontFamily": "Source Sans 3",
          "fontSize": "21px",
          "fontWeight": "400"
        },
        "textAfter": "",
        "textBefore": "",
        "tooltipByIndex": [],
        "tooltipText": "",
        "validationMessage": "",
        "value": null,
        "values": "{{ item.value }}"
      },
      "type": "widget",
      "updatedAt": "~m1795783865271",
      "uuid": "4edf3f91-5fb7-453e-a400-9df22f69689c"
    },
    "state_hierarchy_entity_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795639690348",
      "folder": "",
      "id": "state_hierarchy_entity_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": null,
      "subBoxIds": null,
      "subtype": "State",
      "tabIndex": null,
      "template": {
        "value": "{\"rootId\":null,\"expanded\":false,\"cursorId\":null,\"trail\":[],\"editId\":null,\"editExpanded\":false}"
      },
      "type": "state",
      "updatedAt": "~m1795639710077",
      "uuid": null
    },
    "state_hierarchy_project_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795639599692",
      "folder": "",
      "id": "state_hierarchy_project_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": null,
      "subBoxIds": null,
      "subtype": "State",
      "tabIndex": null,
      "template": {
        "value": "{\"rootId\":null,\"expanded\":false,\"cursorId\":null,\"trail\":[],\"editId\":null,\"editExpanded\":false}"
      },
      "type": "state",
      "updatedAt": "~m1795639671462",
      "uuid": null
    },
    "table_entities_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793197551189",
      "folder": "",
      "id": "table_entities_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 8,
        "row": 14.2,
        "rowGroup": "body",
        "stackPosition": {
          "height": 320,
          "ordinal": 11,
          "width": 224,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 8
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "TableWidget2",
      "tabIndex": null,
      "template": {
        "_actionDisabled": {},
        "_actionHidden": {},
        "_actionIcon": {},
        "_actionIds": [],
        "_actionLabel": {},
        "_actionsOverflowPosition": 0,
        "_afterCursor": "",
        "_alwaysShowRowSelectionCheckboxes": false,
        "_alwaysShowScrollbars": false,
        "_beforeCursor": "",
        "_calculatedPageSize": null,
        "_cellSelection": "none",
        "_changeset": null,
        "_clearChangeset": false,
        "_clearChangesetOnSave": true,
        "_columnAlignment": {
          "230f6": "left",
          "37794": "left",
          "63a39": "left",
          "fdd8f": "left"
        },
        "_columnAlternateRowBackgroundColor": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnBackgroundColor": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnCaption": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": "{{ hierarchy_entity_view_anag.value?.summaryById?.[String(currentSourceRow.id).toLowerCase()] || \"Gerarchia non verificata\" }}"
        },
        "_columnCellTooltip": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnCellTooltipMode": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnEditable": {
          "230f6": "false",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnEditableInNewRows": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnEditableOptions": {
          "230f6": {
            "spellCheck": false
          },
          "37794": {},
          "63a39": {},
          "fdd8f": {
            "spellCheck": false
          }
        },
        "_columnFormat": {
          "230f6": "string",
          "37794": "tag",
          "63a39": "tag",
          "fdd8f": "string"
        },
        "_columnFormatOptions": {
          "230f6": {
            "notation": "standard"
          },
          "37794": {
            "automaticColors": true
          },
          "63a39": {
            "automaticColors": true
          },
          "fdd8f": {}
        },
        "_columnGroupAggregationMode": {
          "230f6": "countDistinct",
          "37794": "none",
          "63a39": "none",
          "fdd8f": "none"
        },
        "_columnHeaderBackgroundColor": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnHeaderTextColor": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnHidden": {
          "230f6": "true",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnIcon": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnIds": [
          "230f6",
          "fdd8f",
          "63a39",
          "37794"
        ],
        "_columnKey": {
          "230f6": "id",
          "37794": "status",
          "63a39": "type",
          "fdd8f": "name"
        },
        "_columnLabel": {
          "230f6": "ID",
          "37794": "Stato",
          "63a39": "Tipologia",
          "fdd8f": "Nome"
        },
        "_columnOptionList": {
          "230f6": {},
          "37794": {},
          "63a39": {},
          "fdd8f": {}
        },
        "_columnPlaceholder": {
          "230f6": "Enter value",
          "37794": "Select option",
          "63a39": "Select option",
          "fdd8f": "Enter value"
        },
        "_columnPosition": {
          "230f6": "center",
          "37794": "center",
          "63a39": "center",
          "fdd8f": "center"
        },
        "_columnReferenceId": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnSearchMode": {
          "230f6": "default",
          "37794": "default",
          "63a39": "default",
          "fdd8f": "default"
        },
        "_columnSize": {
          "230f6": 40.796875,
          "37794": 100,
          "63a39": 100,
          "fdd8f": 100
        },
        "_columnSortDisabled": {
          "230f6": false,
          "37794": false,
          "63a39": false,
          "fdd8f": false
        },
        "_columnSortMode": {
          "230f6": "default",
          "37794": "default",
          "63a39": "default",
          "fdd8f": "default"
        },
        "_columnStatusIndicatorOptions": {
          "230f6": {},
          "37794": {},
          "63a39": {},
          "fdd8f": {}
        },
        "_columnSummaryAggregationMode": {
          "230f6": "none",
          "37794": "none",
          "63a39": "none",
          "fdd8f": "none"
        },
        "_columnTextColor": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnTooltip": {
          "230f6": "",
          "37794": "",
          "63a39": "",
          "fdd8f": ""
        },
        "_columnValueOverride": {
          "230f6": "",
          "37794": "{{\n  (() => {\n    const value = String(item ?? \"\").trim();\n    const key = value.toUpperCase();\n\n    if (!value || key === \"— (NULL)\" || key === \"NULL\") {\n      return \"N/D\";\n    }\n\n    const labels = {\n      ACTIVE: \"Attivo\",\n      INACTIVE: \"Inattivo\"\n    };\n\n    return labels[key] || value;\n  })()\n}}",
          "63a39": "{{\n  (() => {\n    const value = String(item ?? \"\").trim();\n    const key = value.toLowerCase();\n\n    if (!value || key === \"— (null)\" || key === \"null\") {\n      return \"N/D\";\n    }\n\n    const labels = {\n      person: \"Persona\",\n      organization: \"Azienda\",\n      animal: \"Animale\",\n      generic: \"Generica\"\n    };\n\n    return labels[key] || value;\n  })()\n}}",
          "fdd8f": ""
        },
        "_currentPage": 0,
        "_cursorCache": {},
        "_defaultFilterOperator": "and",
        "_defaultFilters": {},
        "_defaultSelectedRow": {
          "index": 0,
          "indexType": "display",
          "mode": "none"
        },
        "_defaultSort": null,
        "_disabledVirtualization": false,
        "_dynamicColumnFormatOptions": {},
        "_dynamicColumnProperties": {},
        "_dynamicColumnSize": {},
        "_dynamicColumnSource": [],
        "_dynamicColumnsEnabled": false,
        "_dynamicRowHeights": true,
        "_enableExpandableRows": false,
        "_enableSaveActions": true,
        "_expandedRowDataIndexes": [],
        "_expandedRows": null,
        "_groupByColumns": [],
        "_groupedColumnConfig": {},
        "_hasNextPage": false,
        "_headerTextWrap": false,
        "_includeRowInChangesetArray": false,
        "_isAddingNewRows": false,
        "_isSaving": false,
        "_limitOffsetRowCount": null,
        "_linkedFilterId": null,
        "_nextAfterCursor": "",
        "_nextBeforeCursor": "",
        "_pageSize": null,
        "_persistRowSelection": false,
        "_primaryKeyColumnId": "230f6",
        "_rowBackgroundColor": [],
        "_rowHeight": "small",
        "_rowSelection": "single",
        "_selectMultipleRowsOnActionClick": "no",
        "_selectSingleRowsOnActionClick": "replace",
        "_selectedCell": null,
        "_serverPaginated": false,
        "_serverPaginationType": "limitOffsetBased",
        "_showBorder": true,
        "_showColumnBorders": false,
        "_showFooter": true,
        "_showHeader": true,
        "_showSummaryRow": false,
        "_showToolbar": true,
        "_templatePageSize": null,
        "_toolbarButtonHidden": {
          "1a": "",
          "3c": "",
          "4d": ""
        },
        "_toolbarButtonIcon": {
          "1a": "bold/interface-text-formatting-filter-2",
          "3c": "bold/interface-download-button-2",
          "4d": "bold/interface-arrows-round-left"
        },
        "_toolbarButtonIds": [
          "1a",
          "3c",
          "4d"
        ],
        "_toolbarButtonLabel": {
          "1a": "Filter",
          "3c": "Download",
          "4d": "Refresh"
        },
        "_toolbarButtonType": {
          "1a": "filter",
          "3c": "custom",
          "4d": "custom"
        },
        "_toolbarPosition": "bottom",
        "_virtualizeEndIndex": 0,
        "_virtualizeStartIndex": 0,
        "autoColumnWidth": false,
        "caseSensitiveFiltering": false,
        "changesetArray": [],
        "changesetObject": null,
        "columnOrdering": [],
        "data": "{{\n  (entities_list.data || []).map(e => ({\n    id: e.id,\n    name: e.name?.trim() || \"— (vuoto)\",\n    type: e.type ?? \"— (NULL)\",\n    status: e.status ?? \"— (NULL)\"\n  }))\n}}",
        "disableEdits": false,
        "disableSave": false,
        "emptyMessage": "No rows found",
        "events": [
          {
            "event": "changeFilter",
            "id": "cef66aaf",
            "method": "run",
            "params": {
              "src": "table_entities_anag.clearSelection();"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          },
          {
            "event": "changeRowSelection",
            "id": "9d6a1dd3",
            "method": "run",
            "params": {
              "src": "state_edit_entity_anag.setValue(null);\nawait state_hierarchy_entity_anag.setValue({\"rootId\": null, \"expanded\": false, \"cursorId\": null, \"trail\": [], \"editId\": null, \"editExpanded\": false});\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          },
          {
            "event": "clickToolbar",
            "id": "d73c4eb8",
            "method": "exportData",
            "pluginId": "table_entities_anag",
            "targetId": "3c",
            "type": "widget",
            "waitMs": "0",
            "waitType": "debounce"
          },
          {
            "event": "clickToolbar",
            "id": "5e4f133d",
            "method": "refresh",
            "pluginId": "table_entities_anag",
            "targetId": "4d",
            "type": "widget",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "filterStack": null,
        "groupByColumns": [],
        "heightType": "fixed",
        "hidden": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "newRows": [],
        "overflowActionsOverlayMaxHeight": null,
        "overflowActionsOverlayMinWidth": null,
        "overflowType": "scroll",
        "pagination": null,
        "searchMode": "fuzzy",
        "searchTerm": "{{ input_search_entities_anag.value || \"\" }}",
        "selectedCell": null,
        "selectedDataIndex": null,
        "selectedDataIndexes": [],
        "selectedRow": null,
        "selectedRowKey": null,
        "selectedRowKeys": [],
        "selectedRows": [],
        "selectedSourceRow": null,
        "selectedSourceRows": [],
        "showInEditor": false,
        "sortArray": []
      },
      "type": "widget",
      "updatedAt": "~m1795783262278",
      "uuid": "7d65f454-0b18-4a2e-899c-6bdcabe1ef51"
    },
    "table_projects_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793197546709",
      "folder": "",
      "id": "table_projects_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 8,
        "row": 0,
        "rowGroup": "body",
        "stackPosition": {
          "height": 320,
          "ordinal": 3,
          "width": 224,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 8
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "TableWidget2",
      "tabIndex": null,
      "template": {
        "_actionDisabled": {},
        "_actionHidden": {},
        "_actionIcon": {},
        "_actionIds": [],
        "_actionLabel": {},
        "_actionsOverflowPosition": 0,
        "_afterCursor": "",
        "_alwaysShowRowSelectionCheckboxes": false,
        "_alwaysShowScrollbars": false,
        "_beforeCursor": "",
        "_calculatedPageSize": null,
        "_cellSelection": "none",
        "_changeset": null,
        "_clearChangeset": false,
        "_clearChangesetOnSave": true,
        "_columnAlignment": {
          "230f6": "left",
          "787fc": "left",
          "d29d2": "left",
          "f90e0": "left"
        },
        "_columnAlternateRowBackgroundColor": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnBackgroundColor": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnCaption": {
          "230f6": "",
          "787fc": "",
          "d29d2": "{{ hierarchy_project_view_anag.value?.summaryById?.[String(currentSourceRow.id).toLowerCase()] || \"Gerarchia non verificata\" }}",
          "f90e0": ""
        },
        "_columnCellTooltip": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnCellTooltipMode": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnEditable": {
          "230f6": "false",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnEditableInNewRows": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnEditableOptions": {
          "230f6": {
            "spellCheck": false
          },
          "787fc": {},
          "d29d2": {
            "spellCheck": false
          },
          "f90e0": {}
        },
        "_columnFormat": {
          "230f6": "string",
          "787fc": "tag",
          "d29d2": "string",
          "f90e0": "tag"
        },
        "_columnFormatOptions": {
          "230f6": {
            "notation": "standard"
          },
          "787fc": {
            "automaticColors": true
          },
          "d29d2": {},
          "f90e0": {
            "automaticColors": true
          }
        },
        "_columnGroupAggregationMode": {
          "230f6": "countDistinct",
          "787fc": "none",
          "d29d2": "none",
          "f90e0": "none"
        },
        "_columnHeaderBackgroundColor": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnHeaderTextColor": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnHidden": {
          "230f6": "true",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnIcon": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnIds": [
          "230f6",
          "d29d2",
          "f90e0",
          "787fc"
        ],
        "_columnKey": {
          "230f6": "id",
          "787fc": "status",
          "d29d2": "name",
          "f90e0": "type"
        },
        "_columnLabel": {
          "230f6": "ID",
          "787fc": "Stato",
          "d29d2": "Nome",
          "f90e0": "Tipologia"
        },
        "_columnOptionList": {
          "230f6": {},
          "787fc": {},
          "d29d2": {},
          "f90e0": {}
        },
        "_columnPlaceholder": {
          "230f6": "Enter value",
          "787fc": "Select option",
          "d29d2": "Enter value",
          "f90e0": "Select option"
        },
        "_columnPosition": {
          "230f6": "center",
          "787fc": "center",
          "d29d2": "center",
          "f90e0": "center"
        },
        "_columnReferenceId": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnSearchMode": {
          "230f6": "default",
          "787fc": "default",
          "d29d2": "default",
          "f90e0": "default"
        },
        "_columnSize": {
          "230f6": 30.796875,
          "787fc": 100,
          "d29d2": 100,
          "f90e0": 100
        },
        "_columnSortDisabled": {
          "230f6": false,
          "787fc": false,
          "d29d2": false,
          "f90e0": false
        },
        "_columnSortMode": {
          "230f6": "default",
          "787fc": "default",
          "d29d2": "default",
          "f90e0": "default"
        },
        "_columnStatusIndicatorOptions": {
          "230f6": {},
          "787fc": {},
          "d29d2": {},
          "f90e0": {}
        },
        "_columnSummaryAggregationMode": {
          "230f6": "none",
          "787fc": "none",
          "d29d2": "none",
          "f90e0": "none"
        },
        "_columnTextColor": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnTooltip": {
          "230f6": "",
          "787fc": "",
          "d29d2": "",
          "f90e0": ""
        },
        "_columnValueOverride": {
          "230f6": "",
          "787fc": "{{\n  (() => {\n    const value = String(item ?? \"\").trim();\n    const key = value.toUpperCase();\n\n    if (!value || key === \"— (NULL)\" || key === \"NULL\") {\n      return \"N/D\";\n    }\n\n    const labels = {\n      ACTIVE: \"Attivo\",\n      INACTIVE: \"Inattivo\"\n    };\n\n    return labels[key] || value;\n  })()\n}}",
          "d29d2": "",
          "f90e0": "{{\n  (() => {\n    const value = String(item ?? \"\").trim();\n    const key = value.toLowerCase();\n\n    if (!value || key === \"— (null)\" || key === \"null\") {\n      return \"N/D\";\n    }\n\n    const labels = {\n      workspace: \"Area\",\n      location: \"Luogo\",\n      job: \"Lavoro\",\n      internal: \"Interno\",\n      generic: \"Generico\",\n      business: \"Aziendale\"\n    };\n\n    return labels[key] || value;\n  })()\n}}"
        },
        "_currentPage": 0,
        "_cursorCache": {},
        "_defaultFilterOperator": "and",
        "_defaultFilters": {},
        "_defaultSelectedRow": {
          "index": 0,
          "indexType": "display",
          "mode": "none"
        },
        "_defaultSort": null,
        "_disabledVirtualization": false,
        "_dynamicColumnFormatOptions": {},
        "_dynamicColumnProperties": {},
        "_dynamicColumnSize": {},
        "_dynamicColumnSource": [],
        "_dynamicColumnsEnabled": false,
        "_dynamicRowHeights": true,
        "_enableExpandableRows": false,
        "_enableSaveActions": true,
        "_expandedRowDataIndexes": [],
        "_expandedRows": null,
        "_groupByColumns": [],
        "_groupedColumnConfig": {},
        "_hasNextPage": false,
        "_headerTextWrap": false,
        "_includeRowInChangesetArray": false,
        "_isAddingNewRows": false,
        "_isSaving": false,
        "_limitOffsetRowCount": null,
        "_linkedFilterId": null,
        "_nextAfterCursor": "",
        "_nextBeforeCursor": "",
        "_pageSize": null,
        "_persistRowSelection": false,
        "_primaryKeyColumnId": "230f6",
        "_rowBackgroundColor": [],
        "_rowHeight": "small",
        "_rowSelection": "single",
        "_selectMultipleRowsOnActionClick": "no",
        "_selectSingleRowsOnActionClick": "replace",
        "_selectedCell": null,
        "_serverPaginated": false,
        "_serverPaginationType": "limitOffsetBased",
        "_showBorder": true,
        "_showColumnBorders": false,
        "_showFooter": true,
        "_showHeader": true,
        "_showSummaryRow": false,
        "_showToolbar": true,
        "_templatePageSize": null,
        "_toolbarButtonHidden": {
          "1a": "",
          "3c": "",
          "4d": ""
        },
        "_toolbarButtonIcon": {
          "1a": "bold/interface-text-formatting-filter-2",
          "3c": "bold/interface-download-button-2",
          "4d": "bold/interface-arrows-round-left"
        },
        "_toolbarButtonIds": [
          "1a",
          "3c",
          "4d"
        ],
        "_toolbarButtonLabel": {
          "1a": "Filter",
          "3c": "Download",
          "4d": "Refresh"
        },
        "_toolbarButtonType": {
          "1a": "filter",
          "3c": "custom",
          "4d": "custom"
        },
        "_toolbarPosition": "bottom",
        "_virtualizeEndIndex": 0,
        "_virtualizeStartIndex": 0,
        "autoColumnWidth": false,
        "caseSensitiveFiltering": false,
        "changesetArray": [],
        "changesetObject": null,
        "columnOrdering": [],
        "data": "{{\n  (projects_list.data || []).map(p => ({\n    id: p.id,\n    name: p.name?.trim() || \"— (vuoto)\",\n    type: p.type ?? \"— (NULL)\",\n    status: p.status ?? \"— (NULL)\"\n  }))\n}}",
        "disableEdits": false,
        "disableSave": false,
        "emptyMessage": "No rows found",
        "events": [
          {
            "event": "changeFilter",
            "id": "d96c0dbe",
            "method": "run",
            "params": {
              "src": "table_projects_anag.clearSelection();"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          },
          {
            "event": "changeRowSelection",
            "id": "1202972e",
            "method": "run",
            "params": {
              "src": "state_edit_project_anag.setValue(null);\nawait state_hierarchy_project_anag.setValue({\"rootId\": null, \"expanded\": false, \"cursorId\": null, \"trail\": [], \"editId\": null, \"editExpanded\": false});\n"
            },
            "pluginId": "",
            "targetId": null,
            "type": "script",
            "waitMs": "0",
            "waitType": "debounce"
          },
          {
            "event": "clickToolbar",
            "id": "d73c4eb8",
            "method": "exportData",
            "pluginId": "table_projects_anag",
            "targetId": "3c",
            "type": "widget",
            "waitMs": "0",
            "waitType": "debounce"
          },
          {
            "event": "clickToolbar",
            "id": "5e4f133d",
            "method": "refresh",
            "pluginId": "table_projects_anag",
            "targetId": "4d",
            "type": "widget",
            "waitMs": "0",
            "waitType": "debounce"
          }
        ],
        "filterStack": null,
        "groupByColumns": [],
        "heightType": "fixed",
        "hidden": false,
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "newRows": [],
        "overflowActionsOverlayMaxHeight": null,
        "overflowActionsOverlayMinWidth": null,
        "overflowType": "scroll",
        "pagination": null,
        "searchMode": "fuzzy",
        "searchTerm": "{{ input_search_projects_anag.value || \"\" }}",
        "selectedCell": null,
        "selectedDataIndex": null,
        "selectedDataIndexes": [],
        "selectedRow": null,
        "selectedRowKey": null,
        "selectedRowKeys": [],
        "selectedRows": [],
        "selectedSourceRow": null,
        "selectedSourceRows": [],
        "showInEditor": false,
        "sortArray": []
      },
      "type": "widget",
      "updatedAt": "~m1795783274761",
      "uuid": "24d94cae-0af5-446a-885a-29729beffa14"
    },
    "text_entity_detail_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793202248697",
      "folder": "",
      "id": "text_entity_detail_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 0.6,
        "row": 12,
        "rowGroup": "body",
        "stackPosition": {
          "height": 24,
          "ordinal": 12,
          "width": 251.25,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 3
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "TextWidget2",
      "tabIndex": null,
      "template": {
        "ariaLive": "off",
        "disableMarkdown": false,
        "heightType": "auto",
        "hidden": false,
        "horizontalAlign": "left",
        "imageWidth": "fit",
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overflowType": "scroll",
        "showInEditor": false,
        "tooltipText": "",
        "value": "{{ (() => {\n  const id = table_entities_anag.selectedRow?.id;\n  const record = id ? (entities_list.data || []).find(row => row.id === id) : null;\n  const esc = value => String(value).replace(/&/g, \"&amp;\").replace(/</g, \"&lt;\").replace(/>/g, \"&gt;\").replace(/\"/g, \"&quot;\").replace(/'/g, \"&#39;\");\n  const display = (value, labels = {}, upper = false) => {\n    if (value === null) return \"Non definito (NULL)\";\n    if (value === undefined) return \"Non disponibile\";\n    const text = String(value);\n    if (!text.trim()) return \"Non compilato\";\n    const key = upper ? text.trim().toUpperCase() : text.trim().toLowerCase();\n    return esc(Object.prototype.hasOwnProperty.call(labels, key) ? labels[key] : text);\n  };\n  const body = !id ? \"Seleziona un’entità nella tabella per consultarne i dettagli.\" : !record ? \"Il record selezionato non è disponibile. Seleziona nuovamente un’entità.\" :\n    \"<p><b>Nome</b><br>\" + display(record.name) + \"</p><p><b>Tipologia</b><br>\" + display(record.type, {person: \"Persona\", organization: \"Azienda\", animal: \"Animale\", generic: \"Generica\"}) + \"</p><p><b>Stato</b><br>\" + display(record.status, {ACTIVE: \"Attivo\", INACTIVE: \"Inattivo\"}, true) + \"</p>\";\n  return '<div style=\"border:1px solid #e5e7eb;border-radius:12px;padding:12px;overflow-wrap:anywhere\"><strong>Dettaglio entità</strong><div style=\"color:#4b5563;font-size:14px\">Sola lettura</div>' + body + (record ? '<p><b>Gerarchia</b><br>' + esc(hierarchy_entity_view_anag.value?.summaryById?.[String(record.id).toLowerCase()] || 'Gerarchia non verificata') + '</p>' : '') + '</div>';\n})() }}",
        "verticalAlign": "center"
      },
      "type": "widget",
      "updatedAt": "~m1795726276098",
      "uuid": "40ac411e-344d-48d3-bc00-04d942811264"
    },
    "text_entity_hierarchy_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795671901025",
      "folder": "",
      "id": "text_entity_hierarchy_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_entity_hierarchy_anag",
        "height": 0.6,
        "row": 0,
        "rowGroup": "body",
        "stackPosition": {
          "height": 48,
          "ordinal": 0,
          "width": 74,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 3
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "TextWidget2",
      "tabIndex": null,
      "template": {
        "ariaLive": "off",
        "disableMarkdown": false,
        "heightType": "auto",
        "hidden": false,
        "horizontalAlign": "left",
        "imageWidth": "fit",
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overflowType": "scroll",
        "showInEditor": false,
        "tooltipText": "",
        "value": "{{ (() => {\nconst model = hierarchy_entity_view_anag.value;\nconst ui = state_hierarchy_entity_anag.value || {};\nconst rootId = table_entities_anag.selectedRow?.id;\nconst ownId = String(rootId || \"\").toLowerCase();\nlet cursorId = ui.rootId === rootId ? String(ui.cursorId || rootId).toLowerCase() : ownId;\nif (!model?.ready || !model.byId[ownId]) return \"Gerarchia non verificata. Aggiorna l’elenco per rileggerla.\";\nconst seen = new Set();\nlet probe = cursorId;\nwhile (probe && probe !== ownId && !seen.has(probe)) {\n seen.add(probe);\n const p = model.byId[probe]?.parent_entity_id;\n probe = p ? String(p).toLowerCase() : \"\";\n}\nif (probe !== ownId) cursorId = ownId;\nconst current = model.byId[cursorId];\nconst children = model.childrenById[cursorId] || [];\n\nconst esc = x => String(x).replace(/&/g,\"&amp;\").replace(/</g,\"&lt;\").replace(/>/g,\"&gt;\").replace(/\"/g,\"&quot;\").replace(/'/g,\"&#39;\");\nconst name = r => String(r?.name || \"\").trim() || \"Senza nome\";\nconst status = r => r.status === \"ACTIVE\" ? \"Attivo\" : r.status === \"INACTIVE\" ? \"Inattivo\" : r.status === null ? \"Stato non definito\" : String(r.status || \"Stato non compilato\");\nconst parent = current.parent_entity_id ? model.byId[String(current.parent_entity_id).toLowerCase()] : null;\nconst route=[];let node=current;\nwhile(node) { route.unshift(name(node));if(String(node.id).toLowerCase()===ownId)break;node=model.byId[String(node.parent_entity_id).toLowerCase()]; }\nconst superior = parent ? name(parent)+\" · \"+status(parent)+\" · \"+parent.id.slice(0,8) : \"Nessun superiore\";\nreturn '<p><b>Percorso</b><br>'+esc(route.join(\" › \"))+'</p><p><b>Entità superiore</b><br>'+esc(superior)+'</p><p><b>Figli diretti di '+esc(name(current))+'</b><br>'+children.length+'</p>'+\n(children.length ? '<ul>'+children.slice(0,5).map(r=>'<li>'+esc(name(r))+' · '+esc(status(r))+' · '+esc(r.id.slice(0,8))+'</li>').join(\"\")+'</ul>' : '<p>Nessun figlio diretto.</p>')+\n(children.length>5 ? '<p>Altri '+(children.length-5)+' figli disponibili nel selettore Esplora.</p>':'');\n})() }}",
        "verticalAlign": "center"
      },
      "type": "widget",
      "updatedAt": "~m1795671910997",
      "uuid": "f26cf3f4-65fb-42a4-bb9d-e47523fed10a"
    },
    "text_project_detail_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793202343126",
      "folder": "",
      "id": "text_project_detail_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_anagrafiche",
        "height": 0.6,
        "row": 12.599999999999998,
        "rowGroup": "body",
        "stackPosition": {
          "height": 24,
          "ordinal": 4,
          "width": 251.25,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 3
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "TextWidget2",
      "tabIndex": null,
      "template": {
        "ariaLive": "off",
        "disableMarkdown": false,
        "heightType": "auto",
        "hidden": false,
        "horizontalAlign": "left",
        "imageWidth": "fit",
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overflowType": "scroll",
        "showInEditor": false,
        "tooltipText": "",
        "value": "{{ (() => {\n  const id = table_projects_anag.selectedRow?.id;\n  const record = id ? (projects_list.data || []).find(row => row.id === id) : null;\n  const esc = value => String(value).replace(/&/g, \"&amp;\").replace(/</g, \"&lt;\").replace(/>/g, \"&gt;\").replace(/\"/g, \"&quot;\").replace(/'/g, \"&#39;\");\n  const display = (value, labels = {}, upper = false) => {\n    if (value === null) return \"Non definito (NULL)\";\n    if (value === undefined) return \"Non disponibile\";\n    const text = String(value);\n    if (!text.trim()) return \"Non compilato\";\n    const key = upper ? text.trim().toUpperCase() : text.trim().toLowerCase();\n    return esc(Object.prototype.hasOwnProperty.call(labels, key) ? labels[key] : text);\n  };\n  const body = !id ? \"Seleziona un progetto nella tabella per consultarne i dettagli.\" : !record ? \"Il record selezionato non è disponibile. Seleziona nuovamente un progetto.\" :\n    \"<p><b>Nome</b><br>\" + display(record.name) + \"</p><p><b>Tipologia</b><br>\" + display(record.type, {workspace: \"Area\", location: \"Luogo\", job: \"Lavoro\", internal: \"Interno\", generic: \"Generico\", business: \"Aziendale\"}) + \"</p><p><b>Stato</b><br>\" + display(record.status, {ACTIVE: \"Attivo\", INACTIVE: \"Inattivo\"}, true) + \"</p>\";\n  return '<div style=\"border:1px solid #e5e7eb;border-radius:12px;padding:12px;overflow-wrap:anywhere\"><strong>Dettaglio progetto</strong><div style=\"color:#4b5563;font-size:14px\">Sola lettura</div>' + body + (record ? '<p><b>Gerarchia</b><br>' + esc(hierarchy_project_view_anag.value?.summaryById?.[String(record.id).toLowerCase()] || 'Gerarchia non verificata') + '</p>' : '') + '</div>';\n})() }}",
        "verticalAlign": "center"
      },
      "type": "widget",
      "updatedAt": "~m1795726256773",
      "uuid": "def865ca-efd6-40a3-81b6-d98ca0d28429"
    },
    "text_project_hierarchy_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1795670988024",
      "folder": "",
      "id": "text_project_hierarchy_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": {
        "col": 0,
        "container": "container_project_hierarchy_anag",
        "height": 0.6,
        "row": 0,
        "rowGroup": "body",
        "stackPosition": {
          "height": 24,
          "ordinal": 0,
          "width": 74,
          "widthType": "fill"
        },
        "subcontainer": "00030",
        "tabNum": 0,
        "type": "stack",
        "width": 3
      },
      "presetName": null,
      "resourceDisplayName": null,
      "resourceName": null,
      "screen": "page1",
      "style": {},
      "subBoxIds": null,
      "subtype": "TextWidget2",
      "tabIndex": null,
      "template": {
        "ariaLive": "off",
        "disableMarkdown": false,
        "heightType": "auto",
        "hidden": false,
        "horizontalAlign": "left",
        "imageWidth": "fit",
        "maintainSpaceWhenHidden": false,
        "margin": "4px 8px",
        "overflowType": "scroll",
        "showInEditor": false,
        "tooltipText": "",
        "value": "{{ (() => {\nconst model = hierarchy_project_view_anag.value;\nconst ui = state_hierarchy_project_anag.value || {};\nconst rootId = table_projects_anag.selectedRow?.id;\nconst ownId = String(rootId || \"\").toLowerCase();\nlet cursorId = ui.rootId === rootId ? String(ui.cursorId || rootId).toLowerCase() : ownId;\nif (!model?.ready || !model.byId[ownId]) return \"Gerarchia non verificata. Aggiorna l’elenco per rileggerla.\";\nconst seen = new Set();\nlet probe = cursorId;\nwhile (probe && probe !== ownId && !seen.has(probe)) {\n seen.add(probe);\n const p = model.byId[probe]?.parent_project_id;\n probe = p ? String(p).toLowerCase() : \"\";\n}\nif (probe !== ownId) cursorId = ownId;\nconst current = model.byId[cursorId];\nconst children = model.childrenById[cursorId] || [];\n\nconst esc = x => String(x).replace(/&/g,\"&amp;\").replace(/</g,\"&lt;\").replace(/>/g,\"&gt;\").replace(/\"/g,\"&quot;\").replace(/'/g,\"&#39;\");\nconst name = r => String(r?.name || \"\").trim() || \"Senza nome\";\nconst status = r => r.status === \"ACTIVE\" ? \"Attivo\" : r.status === \"INACTIVE\" ? \"Inattivo\" : r.status === null ? \"Stato non definito\" : String(r.status || \"Stato non compilato\");\nconst parent = current.parent_project_id ? model.byId[String(current.parent_project_id).toLowerCase()] : null;\nconst route=[];let node=current;\nwhile(node) { route.unshift(name(node));if(String(node.id).toLowerCase()===ownId)break;node=model.byId[String(node.parent_project_id).toLowerCase()]; }\nconst superior = parent ? name(parent)+\" · \"+status(parent)+\" · \"+parent.id.slice(0,8) : \"Nessun superiore\";\nreturn '<p><b>Percorso</b><br>'+esc(route.join(\" › \"))+'</p><p><b>Progetto superiore</b><br>'+esc(superior)+'</p><p><b>Figli diretti di '+esc(name(current))+'</b><br>'+children.length+'</p>'+\n(children.length ? '<ul>'+children.slice(0,5).map(r=>'<li>'+esc(name(r))+' · '+esc(status(r))+' · '+esc(r.id.slice(0,8))+'</li>').join(\"\")+'</ul>' : '<p>Nessun figlio diretto.</p>')+\n(children.length>5 ? '<p>Altri '+(children.length-5)+' figli disponibili nel selettore Esplora.</p>':'');\n})() }}",
        "verticalAlign": "center"
      },
      "type": "widget",
      "updatedAt": "~m1795671044215",
      "uuid": "a46c406e-5dd6-4211-8663-ac84841478e4"
    },
    "update_entity_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793382061343",
      "folder": "",
      "id": "update_entity_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": "supabase_api_secure_test",
      "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
      "screen": "page1",
      "style": null,
      "subBoxIds": null,
      "subtype": "RESTQuery",
      "tabIndex": null,
      "template": {
        "allowedGroupIds": [],
        "allowedGroups": [],
        "body": "{{ JSON.stringify(patchBody) }}",
        "bodyType": "raw",
        "cacheKeyTtl": "",
        "changeset": "",
        "changesetIsObject": false,
        "changesetObject": "",
        "confirmationMessage": null,
        "cookies": "",
        "data": null,
        "enableCaching": false,
        "enableErrorTransformer": false,
        "enableTransformer": true,
        "error": null,
        "errorTransformer": "return data.error",
        "events": null,
        "finished": null,
        "forceResponseBase64": false,
        "functionDescription": null,
        "functionParameters": null,
        "headers": "[{\"key\":\"Content-Type\",\"value\":\"application/json\"},{\"key\":\"Prefer\",\"value\":\"return=representation\"}]",
        "importedQueryDefaults": {},
        "importedQueryInputs": {},
        "isFetching": false,
        "isFunction": false,
        "isImported": false,
        "lastReceivedFromResourceAt": null,
        "metadata": null,
        "notificationDuration": "",
        "offlineOptimisticResponse": null,
        "offlineQueryType": "None",
        "offlineUserQueryInputs": "",
        "openAPIOperationId": "",
        "openAPIParams": "{}",
        "openAPIRequestBody": "",
        "openAPIResolvedSpec": "",
        "overrideOrgCacheForUserCache": false,
        "paginationDataField": "",
        "paginationEnabled": false,
        "paginationLimit": "",
        "paginationPaginationField": "",
        "playgroundQueryId": null,
        "playgroundQuerySaveId": "latest",
        "playgroundQueryUuid": "",
        "privateParams": [],
        "query": "{{ patchPath }}",
        "queryDisabled": "",
        "queryDisabledMessage": "",
        "queryFailureConditions": "",
        "queryRefreshTime": "",
        "queryRunOnSelectorUpdate": false,
        "queryRunTime": null,
        "queryThrottleTime": "750",
        "queryTimeout": "10000",
        "queryTriggerDelay": "0",
        "rawData": null,
        "requestSentTimestamp": null,
        "requireConfirmation": false,
        "resourceNameOverride": "",
        "resourceTypeOverride": null,
        "runWhenModelUpdates": false,
        "runWhenPageLoads": false,
        "runWhenPageLoadsDelay": "",
        "servedFromCache": false,
        "showFailureToaster": false,
        "showLatestVersionUpdatedWarning": false,
        "showSuccessToaster": false,
        "showUpdateSetValueDynamicallyToggle": true,
        "streamResponse": false,
        "successMessage": "",
        "timestamp": 0,
        "transformer": "return { data, metadata };",
        "type": "PATCH",
        "updateSetValueDynamically": false,
        "version": 2,
        "watchedParams": [],
        "workflowId": null,
        "workflowParams": null,
        "workflowRunBodyType": "raw",
        "workflowRunExecutionType": "sync"
      },
      "type": "datasource",
      "updatedAt": "~m1793382061343",
      "uuid": null
    },
    "update_project_anag": {
      "_comment": null,
      "boxId": null,
      "container": "",
      "createdAt": "~m1793381933195",
      "folder": "",
      "id": "update_project_anag",
      "mobileAppPosition": null,
      "mobilePosition2": null,
      "namespace": null,
      "position2": null,
      "presetName": null,
      "resourceDisplayName": "supabase_api_secure_test",
      "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
      "screen": "page1",
      "style": null,
      "subBoxIds": null,
      "subtype": "RESTQuery",
      "tabIndex": null,
      "template": {
        "allowedGroupIds": [],
        "allowedGroups": [],
        "body": "{{ JSON.stringify(patchBody) }}",
        "bodyType": "raw",
        "cacheKeyTtl": "",
        "changeset": "",
        "changesetIsObject": false,
        "changesetObject": "",
        "confirmationMessage": null,
        "cookies": "",
        "data": null,
        "enableCaching": false,
        "enableErrorTransformer": false,
        "enableTransformer": true,
        "error": null,
        "errorTransformer": "return data.error",
        "events": null,
        "finished": null,
        "forceResponseBase64": false,
        "functionDescription": null,
        "functionParameters": null,
        "headers": "[{\"key\":\"Content-Type\",\"value\":\"application/json\"},{\"key\":\"Prefer\",\"value\":\"return=representation\"}]",
        "importedQueryDefaults": {},
        "importedQueryInputs": {},
        "isFetching": false,
        "isFunction": false,
        "isImported": false,
        "lastReceivedFromResourceAt": null,
        "metadata": null,
        "notificationDuration": "",
        "offlineOptimisticResponse": null,
        "offlineQueryType": "None",
        "offlineUserQueryInputs": "",
        "openAPIOperationId": "",
        "openAPIParams": "{}",
        "openAPIRequestBody": "",
        "openAPIResolvedSpec": "",
        "overrideOrgCacheForUserCache": false,
        "paginationDataField": "",
        "paginationEnabled": false,
        "paginationLimit": "",
        "paginationPaginationField": "",
        "playgroundQueryId": null,
        "playgroundQuerySaveId": "latest",
        "playgroundQueryUuid": "",
        "privateParams": [],
        "query": "{{ patchPath }}",
        "queryDisabled": "",
        "queryDisabledMessage": "",
        "queryFailureConditions": "",
        "queryRefreshTime": "",
        "queryRunOnSelectorUpdate": false,
        "queryRunTime": null,
        "queryThrottleTime": "750",
        "queryTimeout": "10000",
        "queryTriggerDelay": "0",
        "rawData": null,
        "requestSentTimestamp": null,
        "requireConfirmation": false,
        "resourceNameOverride": "",
        "resourceTypeOverride": null,
        "runWhenModelUpdates": false,
        "runWhenPageLoads": false,
        "runWhenPageLoadsDelay": "",
        "servedFromCache": false,
        "showFailureToaster": false,
        "showLatestVersionUpdatedWarning": false,
        "showSuccessToaster": false,
        "showUpdateSetValueDynamicallyToggle": true,
        "streamResponse": false,
        "successMessage": "",
        "timestamp": 0,
        "transformer": "return { data, metadata };",
        "type": "PATCH",
        "updateSetValueDynamically": false,
        "version": 2,
        "watchedParams": [],
        "workflowId": null,
        "workflowParams": null,
        "workflowRunBodyType": "raw",
        "workflowRunExecutionType": "sync"
      },
      "type": "datasource",
      "updatedAt": "~m1793382051242",
      "uuid": null
    }
  }
}
```

<a id='fotografia-finale-q2--draft-inline-senza-modale'></a>

## Fotografia storica Q2 — Draft inline senza modale

Draft Logos app UUID 18ea4684-29de-11f1-b868-0b05f2d402b2, page1. Nodo CP-LOGOS-M04-UX06-INACTIVE-EXCEPTION-20261117-Q2, esiti tecnici conclusivi 18–20 novembre 2026. Non una release pubblicata: manutenzione ancora attiva. Consolidamento presente PREPARE documentale, non copia/Apply o pubblicazione già eseguiti.

La logica finale è distribuita per responsabilità nelle madri; gli hash consentono il riscontro delle proprietà complete senza duplicarne qui il codice.

Fonti complete per responsabilità: [Input](01_LOGOS_Input_System.md#contratto-finale-q2--analisi-correlata), [Match](02_LOGOS_Match_Engine.md#contratto-finale-q2--riconoscimento-e-associazione), [Lifecycle](03_LOGOS_Event_Lifecycle.md#contratto-finale-q2--conferma-unica), [Architecture](04_LOGOS_Retool_Architecture.md#contratto-finale-q2--wiring-inline), [Preview](06_LOGOS_View_Preview_System.md#contratto-finale-q2--sintesi-e-decisioni), [Runtime](LOGOS_RETOOL_RUNTIME_REAL.md#fotografia-finale-q2--draft-inline-senza-modale).

**Provenienza e limiti:** comportamento VERIFICATO LIVE nei checkpoint Q2 del 18–20 novembre 2026; in questo STEP 4 soltanto DOCUMENTATO e riconciliato sui file, senza nuovi accessi Retool/Supabase. UAT Safari UX-R1 4/4 PASS dichiarati dall’utente. Inventario 171→162 riconciliato da prove native; nessun export completo post-Delete. L08: Click «Vai agli eventi» non verificato LIVE, né PASS né FAIL. Draft non pubblicata, manutenzione ancora attiva. Il presente contenuto è PREPARE documentale per review: non attesta propria copia, verifica locale o pubblicazione Git.

### Inventario e rimozione legacy

Export pre-Delete originale Logos (47).json, 559.936 byte, SHA-256 efd15215e5d0b25f7c3b681b890567d29db2dfe2dfeb709920b38f1c003aaaf8, 171 oggetti. modalFrame1 è unico, subtype ModalFrameWidget, uuid:null nel modello autentico. Rimossi con un solo Delete nativo il padre e otto figli; inventario finale 162 per riconciliazione, **non esiste un export completo post-Delete**.

119 sorgenti widget native finali complete confrontate dopo reload; inventario dei 40 oggetti Code dalla UI e conservazione di Main/pagina/tema riconciliati come nel checkpoint. Non dichiarare acquisizione byte-per-byte post-Delete di tutti i template query/tema. 50 UUID UX-R1 preservati, dodici handler STEP 3-A invariati, confirm_event 16.468 byte UTF-8 identici. I sorgenti query dal modello originale sono pre-Delete; il Delete non è una nuova certificazione globale dei loro byte. IAR e coordinatore hanno inoltre readback critici separati conformi.

Oggetti eliminati, inventario effettivo del checkpoint:

```json
[
  {
    "id": "modalFrame1",
    "position2": null,
    "preimage": "preimage/modalFrame1.source.json",
    "subtype": "ModalFrameWidget",
    "type": "frame",
    "uuid": null
  },
  {
    "id": "modalTitle1",
    "position2": {
      "col": 0,
      "container": "",
      "height": 0.6,
      "row": 0,
      "rowGroup": "header",
      "stackPosition": null,
      "subcontainer": "modalFrame1",
      "tabNum": 0,
      "type": "grid",
      "width": 9
    },
    "preimage": "preimage/modalTitle1.source.json",
    "subtype": "TextWidget2",
    "type": "widget",
    "uuid": "5bd1bfd5-c50f-4de6-b292-c62e374aa732"
  },
  {
    "id": "modalCloseButton1",
    "position2": {
      "col": 9,
      "container": "",
      "height": 1,
      "row": 0,
      "rowGroup": "header",
      "stackPosition": null,
      "subcontainer": "modalFrame1",
      "tabNum": 0,
      "type": "grid",
      "width": 3
    },
    "preimage": "preimage/modalCloseButton1.source.json",
    "subtype": "ButtonWidget2",
    "type": "widget",
    "uuid": "dac3979f-3412-489d-aa43-55a6676b777c"
  },
  {
    "id": "text_exception_project",
    "position2": {
      "col": 0,
      "container": "",
      "height": 0.6,
      "row": 0,
      "rowGroup": "body",
      "stackPosition": null,
      "subcontainer": "modalFrame1",
      "tabNum": 0,
      "type": "grid",
      "width": 12
    },
    "preimage": "preimage/text_exception_project.source.json",
    "subtype": "TextWidget2",
    "type": "widget",
    "uuid": "d17e8c7a-f343-411e-88c1-884fc9701356"
  },
  {
    "id": "select_exception_project",
    "position2": {
      "col": 0,
      "container": "",
      "height": 0.2,
      "row": 0.5999999999999999,
      "rowGroup": "body",
      "stackPosition": null,
      "subcontainer": "modalFrame1",
      "tabNum": 0,
      "type": "grid",
      "width": 12
    },
    "preimage": "preimage/select_exception_project.source.json",
    "subtype": "SelectWidget2",
    "type": "widget",
    "uuid": "045b50d6-0151-43ed-a22d-3d58de52620f"
  },
  {
    "id": "text_exception_entity",
    "position2": {
      "col": 0,
      "container": "",
      "height": 0.6,
      "row": 0.7999999999999998,
      "rowGroup": "body",
      "stackPosition": null,
      "subcontainer": "modalFrame1",
      "tabNum": 0,
      "type": "grid",
      "width": 12
    },
    "preimage": "preimage/text_exception_entity.source.json",
    "subtype": "TextWidget2",
    "type": "widget",
    "uuid": "c89afa29-6485-48a7-b70f-39d98f7ff617"
  },
  {
    "id": "select_exception_entity",
    "position2": {
      "col": 0,
      "container": "",
      "height": 0.2,
      "row": 1.4,
      "rowGroup": "body",
      "stackPosition": null,
      "subcontainer": "modalFrame1",
      "tabNum": 0,
      "type": "grid",
      "width": 12
    },
    "preimage": "preimage/select_exception_entity.source.json",
    "subtype": "SelectWidget2",
    "type": "widget",
    "uuid": "3db9b48e-f4da-479c-8ff3-aeefa4efa7dd"
  },
  {
    "id": "button_exception_confirm",
    "position2": {
      "col": 0,
      "container": "",
      "height": 1,
      "row": 4.2,
      "rowGroup": "body",
      "stackPosition": null,
      "subcontainer": "modalFrame1",
      "tabNum": 0,
      "type": "grid",
      "width": 6
    },
    "preimage": "preimage/button_exception_confirm.source.json",
    "subtype": "ButtonWidget2",
    "type": "widget",
    "uuid": "fb86f357-61dc-4339-bc22-3c133fdff215"
  },
  {
    "id": "button_exception_cancel",
    "position2": {
      "col": 0,
      "container": "",
      "height": 1,
      "row": 5.199999999999999,
      "rowGroup": "body",
      "stackPosition": null,
      "subcontainer": "modalFrame1",
      "tabNum": 0,
      "type": "grid",
      "width": 6
    },
    "preimage": "preimage/button_exception_cancel.source.json",
    "subtype": "ButtonWidget2",
    "type": "widget",
    "uuid": "a11bf313-046f-4c7e-8d1d-60fa2ba023af"
  }
]
```

### Prove riutilizzate e limiti

| Gruppo | Esito documentato | Classe / limite |
| --- | --- | --- |
| Gate F/P | 13 prove freshness e 24 simulazioni conferma, sintassi/hash di 56 proprietà | Locali sui sorgenti di allora, non suite LIVE finale né nuovo rerun; vecchi mock non consumavano i mailbox edit |
| Recovery EV01 | 6 prove mirate e ingresso edit LIVE senza salvare EV01; fix persistito | Corretta la lettura dei mailbox già consumati, usando dati canonici e contesto atteso; sorgenti finali sostituiscono le candidate precedenti |
| A4 inline | 15 prove locali adattate e smoke Chrome non persistenti | Project, Entity, entrambe, nessuna/ACTIVE, scelta mancante/scaduta, preflight/cancel/doppio invio nelle rispettive coperture; stub non provano reset/DB |
| UX-R1 | 12 prove candidate iniziali e 9 del completamento, readback/reload e UI mirata | Schede/badge/disabled, Toggle e pertinenza dei suggerimenti; nessun nuovo matcher/coordinatore |
| Safari UX-R1 | 4/4 PASS | Dichiarati dall’utente sul dispositivo reale, non rieseguiti da Work |
| Persistenza P1/P2 | INSERT e UPDATE sul medesimo evento, readback DB indipendente, feedback/reset | 271→272→272; nessun duplicato; nessuna autorizzazione DML residua |
| STEP 3-A | 12/12 statement visivi rimossi; delta esatto e reload | 24 compilazioni, 12 confronti e 48 casi prefissi locali; prove LIVE mirate con L08 escluso |
| STEP 3-B | Padre e otto figli assenti, zero riferimenti legacy, integrità inline e reload | Non persistente; nessun Click Conferma o nuovo test DB |

Evento di test: 7a4a32b4-76cb-4612-8335-ebe3f1db2cfc, NEW. P1 Spesa 20 euro, Project bf951f5a-2c01-4476-8e02-2d10033ebe3c collegato, Entity NULL. P2 stesso UUID Spesa 21 euro, Project invariato, Entity 0996b93d-dc44-4e86-ba9d-88b6a800bc1e collegata. Cambiati soltanto amount, entity_id, raw_input, updated_at; updated_at P2 2026-11-20T00:05:18.321+00:00, conteggio 272 al readback 2026-11-20T00:05:39.752465+00:00. Conteggi e stato non nuovamente interrogati in STEP 4. Nessun cleanup autorizzato.

L08 «Vai agli eventi» non eseguito LIVE; non ne viene inferita regressione o causa. Le corse/fallimenti/mock hanno copertura locale, non garanzie di scheduler Retool o concorrenza DB universali. Dirty globale=0 non attestato. 46 lint inventariati nel checkpoint mobile/linting, non riparati da Q2. G35/R2/N22, ricerca manuale INACTIVE non riconosciuta, fuzzy/G10A, schema/RLS e altri nodi non assorbiti.

### Fonti conservate

I pacchetti e i checkpoint nella tabella sono fonti già acquisite; nessuna suite è stata rieseguita nel consolidamento. Il pacchetto finale STEP 3-B è prioritario per widget/handler/coordinatore dopo Delete; UX-R1 per la presentazione, STEP 2 per i collaudi DB. Non usare le candidate storiche modali o gli ordinal nominali come postimage finale.

| File | SHA-256 effettivo | Provenienza |
| --- | --- | --- |
| `CHECKPOINT_LOGOS_M04_Q2_INLINE_STEP3_A4_PASS_20261119.md` | `5253f801e079c4891b273ed3e0f085552fc45e669e5a5048006be7f777f57f5b` | copia conservata con provenienza nel checkpoint Q2 |
| `LOGOS_M04_Q2_INLINE_STEP3_A4_VERIFIED_20261119.zip` | `03f33bc22a71b6f01daf2003c478e543149451d5d94d8779653426b6a9457276` | copia conservata con provenienza nel checkpoint Q2 |
| `CHECKPOINT_LOGOS_M04_Q2_UX_R1_COMPLETAMENTO_PASS_20261120.md` | `8cf4018e6ce32a407ba068705db552ea1794a9674dca4682324b884f0175db13` | https://chatgpt.com/library?file_id=libfile_204cfe904dd08191982d1b74c9b8ce93&account_id=personal |
| `LOGOS_M04_Q2_UX_R1_COMPLETAMENTO_VERIFIED_20261120.zip` | `4361192ac476a78f1b87c17b761d32390c21fbf13b40c1db36174f31b144526b` | https://chatgpt.com/library?file_id=libfile_2035d357a8988191baaf4c039971ce7f&account_id=personal |
| `CHECKPOINT_LOGOS_M04_Q2_STEP2_CONCLUSIVO_PASS_20261120.md` | `e53898ef15af2c75e38492c9fb82ad1784db219a342f0b68a0c575443d2cda72` | https://chatgpt.com/library?file_id=libfile_c9f3e53026788191a5155c01fe995147&account_id=personal |
| `LOGOS_M04_Q2_STEP2_CONCLUSIVO_VERIFIED_20261120.zip` | `36233cd84b7039425e37604e794c71524cf46512726c9b9ee3a5b43bdb930cbc` | https://chatgpt.com/library?file_id=libfile_e3b98ca59910819187286f0183697e66&account_id=personal |
| `CHECKPOINT_LOGOS_M04_Q2_STEP3_A_DISTACCO_MODALE_20261120.md` | `27fc8e178c156ce3ca5d7ba60e46ec6c10c5b2befafa65580b301923107a50a6` | https://chatgpt.com/library?file_id=libfile_307fcc85de608191847dd82f1e71af05&account_id=personal |
| `LOGOS_M04_Q2_STEP3_A_DISTACCO_MODALE_VERIFIED_20261120.zip` | `eb09889cc090b60ab643c9caffcaaeb955e39e30fcbf24ed2589a98aa2b1d69b` | https://chatgpt.com/library?file_id=libfile_0f66109c6874819194c60e023a178e7a&account_id=personal |
| `CHECKPOINT_LOGOS_M04_Q2_STEP3_B_RIMOZIONE_MODALE_PASS_20261120.md` | `c5825e8f8ed702e972d6805d2b040bb81098fc57c270b8fc75afc56e951a5655` | https://chatgpt.com/library?file_id=libfile_fedbc6e00178819198b1ef3b1c88410e&account_id=personal |
| `LOGOS_M04_Q2_STEP3_B_RIMOZIONE_MODALE_VERIFIED_20261120.zip` | `0c02066f084254749eb01b3cb8fa3b0009b5eb6d427256dab5fe1ae8aedece67` | https://chatgpt.com/library?file_id=libfile_be1772621f4c819185829ef33d43aed7&account_id=personal |

### Proprietà complete e madre responsabile

| Sorgente | SHA-256 UTF-8/LF | Madre / sezione |
| --- | --- | --- |
| `parse_input_controlled.template.query` | `0a721e653597e802b6a160671c6530606750c5eb125378ff83bc46e20d6a3b7c` | [01_LOGOS_Input_System.md](01_LOGOS_Input_System.md#q2-source-parse-input-controlled-query) |
| `trigger_parse_debounced.template.query` | `64f0a243e12eb408e034cf93ff3a16aa0927d27b54badc105f637f403cd82eb0` | [01_LOGOS_Input_System.md](01_LOGOS_Input_System.md#q2-source-trigger-parse-debounced-query) |
| `analysis_snapshot.template.funcBody` | `6404d26273b80b12cb8d13ae5948f39c7463d59f0fe3351ad199900642701c91` | [01_LOGOS_Input_System.md](01_LOGOS_Input_System.md#q2-source-analysis-snapshot-funcbody) |
| `input_analysis_result.template.funcBody` | `c3ae149722b45ce64325f18af44a22d6ec2ebfb6d850623f00f87f1507920532` | [01_LOGOS_Input_System.md](01_LOGOS_Input_System.md#q2-source-input-analysis-result-funcbody) |
| `command_intent_state.template.query` | `eee8a740ca33f60b15c339ff8995ff2019cf4bed91bbf6698d389fb6e248b489` | [01_LOGOS_Input_System.md](01_LOGOS_Input_System.md#q2-source-command-intent-state-query) |
| `create_suggestion_state.template.query` | `fc581c669262a9ccf4a050cb2edbef9e26cd605b2a80a0492775e150fd32db63` | [01_LOGOS_Input_System.md](01_LOGOS_Input_System.md#q2-source-create-suggestion-state-query) |
| `focus_input_home.template.query` | `8e73ff23f3310b4ad8b38aee270c71330a4bef7bac5aace49ad1395489c896fc` | [01_LOGOS_Input_System.md](01_LOGOS_Input_System.md#q2-source-focus-input-home-query) |
| `select1.template.value` | `321f51a11f027fee961ec3cba6f2a61c2e141a539e8b3fe6d84f12b4dea79289` | [01_LOGOS_Input_System.md](01_LOGOS_Input_System.md#q2-source-select1-value) |
| `project_state.template.query` | `02c3dca27b5c823d2da411a1f3c045ae9e8cb1b3b1b669e1139e6823bdbec446` | [02_LOGOS_Match_Engine.md](02_LOGOS_Match_Engine.md#q2-source-project-state-query) |
| `entity_state.template.query` | `2807fc720369ebbc38da0e39d47dbbd2201f71f726eee1d311fce0432c9a43a5` | [02_LOGOS_Match_Engine.md](02_LOGOS_Match_Engine.md#q2-source-entity-state-query) |
| `confirm_event.template.query` | `6eb54d94d83e8fb2c390a7d97e62a246a8eeceb27b0cea656e6f3ba49dc40e8a` | [03_LOGOS_Event_Lifecycle.md](03_LOGOS_Event_Lifecycle.md#q2-source-confirm-event-query) |
| `edit_mode.template.query` | `eb5078e00cff573b73d40e722e87a0905ec3c1aa4a83f2b9af2232c0b3363faa` | [03_LOGOS_Event_Lifecycle.md](03_LOGOS_Event_Lifecycle.md#q2-source-edit-mode-query) |
| `editing_event.template.query` | `fe7c00c9ea31e2c69adfd17e5bf2e839bce30d38d941fcbf0230422377d5bd34` | [03_LOGOS_Event_Lifecycle.md](03_LOGOS_Event_Lifecycle.md#q2-source-editing-event-query) |
| `preview_analysis_state.template.funcBody` | `bb35859a6b3506502295e779bd3fb825135e1e5e403f2c08e89d3c3052c89547` | [06_LOGOS_View_Preview_System.md](06_LOGOS_View_Preview_System.md#q2-source-preview-analysis-state-funcbody) |
| `sintesi.template.value` | `f2724be8b9cd9ad76967c0af11744bc4c0261403060996fb185112cf79b26dcb` | [06_LOGOS_View_Preview_System.md](06_LOGOS_View_Preview_System.md#q2-source-sintesi-value) |
| `create_suggestion_hint.template.value` | `1fd22b8d81a62cf74d7952810a4dc5c9f247f2d89d60633b116766ad76eb8942` | [06_LOGOS_View_Preview_System.md](06_LOGOS_View_Preview_System.md#q2-source-create-suggestion-hint-value) |

I binding e gli eventi dei consumer sono conservati integralmente nelle configurazioni di Architecture; l’archivio di review contiene i source nativi senza deleghe e il registro dei relativi hash. Le appendici N21 successive rimangono esplicitamente storiche per le proprietà sostituite da Q2.

### Matrice discriminante Q2-D01–Q2-D16 — copertura finale, non nuova esecuzione

Gli ID provengono dal Prepare F/P del 17 novembre. La copertura seguente riconcilia i checkpoint successivi senza convertire simulazioni in PASS LIVE né promettere l’intera matrice persistente. X/Escape/outside e continuazione modale descrivevano il progetto poi sostituito, non nuove funzioni inline.

| ID | Discriminante | Evidenza conservata / limite finale |
| --- | --- | --- |
| Q2-D01 | Nessun match/associazione | Smoke A4/UX-R1 senza INACTIVE e associazioni facoltative, non persistente; salvataggio senza entrambe le FK non provato dal collaudo P1/P2 |
| Q2-D02 | Unico INACTIVE per livello | Project solo ed Entity sola osservati in A4; P1 link Project/skip Entity e P2 link Entity verificati DB nei contesti descritti |
| Q2-D03 | Due INACTIVE | UI indipendente e scelte miste osservate; quattro combinazioni coperte localmente, non quattro collaudi DB; P1 una combinazione persistente |
| Q2-D04 | Skip distinto da abort | Skip selettivo e annullamento/navigazione non persistenti osservati; X/Escape/outside della vecchia modale sono casi storici ora superati dalla sua rimozione |
| Q2-D05 | NULL/Stato inatteso | Regole/sorgenti ed esclusione simulate; nessun nuovo salvataggio Q2 con nuove FK NULL eccezionali |
| Q2-D06 | Ambiguità N21/varianti/prefisso | Contratto e prove N21 preservati, adapter canonici conservati; nessuna nuova suite N21 ripetuta per dichiarare un ulteriore PASS |
| Q2-D07 | Debounce e analisi pendente | F-E/F-X locali e binding/invalidazioni; Change finale waitMs 0 e timer 350 ms. I 400 ms erano la preimage storica, non attesa di sicurezza attuale |
| Q2-D08 | Rifiuti/fuori ordine | Simulazioni deterministiche F/A4; non provocate risposte fuori ordine o rejection reali Retool nel Verify inline |
| Q2-D09 | Cambio testo/tipo/Select/mode/view/evento | Input/Select e contesti edit/cancel/nav osservati nei checkpoint, token obsoleti rifiutati; non ogni interleaving possibile LIVE |
| Q2-D10 | Cambio catalogo/Stato/nome/candidato | Controlli di snapshot/preflight e simulazioni; nessuna nuova mutazione DB di fixture per indurre una race Q2 |
| Q2-D11 | Edit storico/no-op/delta reale | Recovery EV01 non persistente; no-op locale e prove N21 storiche; P2 UPDATE reale sullo stesso UUID con Project storico invariato |
| Q2-D12 | Skip e selezione valida prevalente | Alternativa ACTIVE manuale osservata UX-R1; P1 skip Entity conserva Project collegato; altri casi nella copertura locale |
| Q2-D13 | Doppio invio/consumo | Lock e consume-once conservati e simulati A4; doppio click N21 prova storica distinta, non un nuovo collaudo Q2 multi-scheda |
| Q2-D14 | Esito persistente incerto/errore | Ramo errore e simulazioni locali; nessun errore DB intenzionalmente provocato nel collaudo P1/P2, nessun retry automatico |
| Q2-D15 | Sintesi/payload/feedback | P1/P2 con letture indipendenti, UUID finali e reset/feedback concordi; non generalizzato a dati non provati |
| Q2-D16 | Mobile reale/responsive | Safari UX-R1 4/4 PASS dichiarati dall’utente, distinto da Chrome; problema del vecchio dialogo documentato e risolto cambiando percorso, non correggendo o certificando quel layout |

## Fotografia N21 — matching, preflight e UX nella Draft (15 novembre 2026)

**DOCUMENTATO:** Retool Classic Logos `18ea4684-29de-11f1-b868-0b05f2d402b2`, Draft, `page1`. Baseline `moody58/LOGOS`, `main`, SHA `e218da2e8a1d06d0fd7524432f7b857aee2d574c`. Fonti: checkpoint Work B1, B2/R01 recupero, T01, T02 Gate A e Gate B finale, T05 recupero autonomo, pacchetto `LOGOS_N21_UX_APPLY_VERIFY_20261115.zip` e verifica responsive Work. La [provenienza delle prove N21](#provenienza-delle-prove-n21) e l’[appendice dei sorgenti](#appendice-n21--sorgenti-delle-proprietà) tracciano i riscontri nel presente documento. Gli estratti precedenti in questo documento sono fotografie datate; per i contratti correnti vedere [Match Engine](02_LOGOS_Match_Engine.md), [Retool Architecture](04_LOGOS_Retool_Architecture.md), [Lifecycle](03_LOGOS_Event_Lifecycle.md) e [Preview](06_LOGOS_View_Preview_System.md).

| Fase | Evidenza |
| --- | --- |
| B1 Δ1–Δ2 | Source Guard e Verify 3/3, Draft salvata; smoke non persistente sui casi riportati nel checkpoint. |
| B2/R01 Δ3–Δ4 | Sessione iniziale FALLITA per Apply parziale; recupero Source Guard 3/3 e Verify 6/6. L'URL finale è `events?id=eq.{{ confirm_event_id }}`. |
| T01 non persistente | PASS limitato in anteprima: selezioni ACTIVE, INACTIVE/NULL, repertorio, ambiguità e assenza di scritture osservate. |
| T02 Gate A / Gate B | **VERIFICATO LIVE.** Gate A fixture PASS. Gate B T01 selezioni, T02 INSERT EV01, T03 no-op con timestamp invariato, T04 transizioni, T05 edit storico dopo recupero, T06 opzioni non ACTIVE, T07 blocco race, T08 doppio clic con un solo INSERT. |
| UX | Source Guard 5/5 più riferimento Entity, statico 16/16, diff 5/5, Verify 5/5. Chrome desktop **VERIFICATO LIVE** a 1478 × 931. Sicurezza HTML ed edit storico nel delta UX qualificati in simulazione. |
| Responsive N21 | **VERIFICATO LIVE UI** in Chrome user-view `Previewing Latest`, canvas mobile, viewport effettivi 390 × 844 e 375 × 812 CSS px. M01–M06 a 390; controllo rapido Cucciolata, card, Select e scroll a 375. M07 PASS nel perimetro dei casi osservati. Touch e iPhone/Safari reale **NON VERIFICATI**. Il logo N22 conserva il residuo separato. |

**T05:** prima apertura in modifica bloccata, poi apertura riuscita. Primo tentativo di UPDATE FAIL senza PATCH osservato. Diagnostica temporanea con una conferma successiva: ingresso, PATCH riuscito e rilascio lock. Click ripristinato esattamente a R01, SHA-256 `e65c20bd2217d9f55d2d19d401b9290fb1983d0abacb2b5610b879e61931cc7e`. La causa del FAIL originario resta indeterminata. La SELECT indipendente ha verificato EV01, stesso UUID e FK storiche P-A/E-A INACTIVE, testo a 52 euro e `updated_at` da 11:24:48.761 a 14:13:18.547 UTC.

**Fotografia finale Gate B:** 271 eventi, EV01 ed EV02 esattamente uno ciascuno, RACE zero. EV01 `6b47abac-1505-4774-940a-ced624a3a62b`, 52 euro, Stato NEW. EV02 `06f1ea38-3c80-4ed4-bdb2-f9a02a249970`, 54 euro, Stato NEW. Entrambi associati a P-A `f6faa840-dd07-4d58-bf21-bcfa9c521a3c` ed E-A `e52119a6-0c91-4620-ac88-63653594cc8f`, finali ACTIVE. P-I INACTIVE e P-N NULL. In T07 lo Stato di P-A è cambiato dopo la selezione e prima del clic su Conferma. Le due letture Retool e zero eventi RACE in Supabase qualificano il blocco osservato. L’avviso transitorio non è stato catturato. Il test non copre una variazione nell’intervallo fra GET e POST/PATCH, che rimangono separati. T08 qualifica il singolo doppio clic eseguito nella stessa UI, con un solo INSERT e una sola riga. Idempotenza generale, più schede e retry di rete non sono stati collaudati.

**Incidente antecedente al Gate B:** la preparazione aveva creato involontariamente una riga di sviluppo `07b1d9fd-0268-49d8-96ca-b7c7fe4edeaf`, già inclusa nel baseline Gate A. Nessun cleanup eseguito. App in Draft, Publish assente. La fase di verifica responsive e PREPARE documentale non ha modificato codice, schema o dati. Nessun nuovo export completo attestato.


### Provenienza delle prove N21

Le prove LIVE sono osservazioni del 14–15 novembre 2026 nei perimetri indicati. Le simulazioni restano distinte. Questa integrazione R03 effettua verifiche documentali sui byte e riusa le prove senza nuove letture LIVE.

| Prova | Origine e data | Reperibilità | Esito e limite |
|---|---|---|---|
| N21/A e G0 | Regia N21, 13 novembre 2026 | `LOGOS_N21_CHECKPOINT_RIPRESA_COMPLETO_20261113.md`, SHA-256 `7ad0bbbf7ffb8ecdf1ad4479c466d729b2632b056aec3f89c31b49358e56222e` (fonte storica pre-Apply, destinazione archivistica proposta `LOGOS/99_ARCHIVIO_STRATEGICO/N21`). G0 è documentato nel mandato Work successivo, con snapshot export (42). | N21/A è diagnosi statica D1–D7 e piano T01–T18. Le decisioni Δ1–Δ5 sono nel [Match Engine](02_LOGOS_Match_Engine.md#base-n21--riconoscimento-e-associazioni). Il piano di ripresa e i vincoli pre-Apply del 13 novembre sono storici. G0 PASS è documentato dalle prove successive della Draft. |
| B1 Prepare/Review | Preparazione del 14 novembre 2026 | `LOGOS_N21_B1_PREPARE_REVIEW_20261114(1).zip`, copia allegata alla sessione Work, report interno `LOGOS_N21_B1_PREPARE_REVIEW_20261114.md`. SHA-256 della copia `ec9b2e8c6973bd0b1be8e406c78c78bd5fb18bfc8e2234f7b65a4abdfdb2d204`. | 25/25 in preparazione, separati dal collaudo Draft. |
| B1 Apply/Verify | Work, 14 novembre 2026 | Checkpoint conversazionale «N21/B1 · Apply e Verify» nella sessione Work del nodo. Hash autonomo non disponibile. | Source Guard e Verify 3/3, smoke Draft circoscritto. |
| B2/R01 Prepare/Review | Preparazione del 15 novembre 2026 | `LOGOS_N21_B2_PREPARE_REVIEW_R01_20261115(1).zip`, copia allegata a Work, manifest e checkpoint interni. SHA-256 `f232d5ccb402baf5a788fb13577264d7165e39bd327a75831f0b87e3b94d072a`. | Versione R01. Il log base riporta 15/15; la review R01 riporta 16/16 includendo il lock durante il reset. |
| B2/R01 Apply/Verify | Work, 15 novembre 2026 | Checkpoint conversazionali «N21/B2/R01» (Apply parziale) e «N21/B2/R01 · RECUPERO». Hash autonomi dei checkpoint non disponibili. | Primo Apply parziale FALLITO; recupero Source Guard 3/3 e Verify 6/6. Il Click R01 ha SHA-256 `e65c20bd2217d9f55d2d19d401b9290fb1983d0abacb2b5610b879e61931cc7e`; hash della proprietà sorgente, non del checkpoint. |
| B2/T01 | Work, 15 novembre 2026 | Checkpoint conversazionale «N21/B2/T01 · Collaudo non persistente». Hash autonomo non disponibile. | PASS limitato alle osservazioni UI riportate. |
| T02 Gate A | Sessione N21 principale, 15 novembre 2026 | [LOGOS_N21_B2_T02_GATE_A_PASS_20261115.md](https://chatgpt.com/library?file_id=libfile_a53bf89cd7388191a27d262734da0bb0&account_id=personal), riferimento emerso nella discussione principale. SHA-256 `e36c82fa6d1a3a33cf72d877960fc405a445ded7e45078574b098c4f1f2b5f3c` sui byte del checkpoint autonomo. | PASS fixture, SELECT separata e conteggi. |
| T02 Gate B T01–T08 | Work, 15 novembre 2026 | Checkpoint conversazionali «N21/B2/T02 · GATE B» e «N21/B2/T02 · Gate B finale». Hash autonomi non disponibili. | PASS nei casi verificati, con T05 recuperato. SELECT indipendenti di EV01, EV02, RACE e fixture documentate nei checkpoint. |
| T05 | Work, 15 novembre 2026 | Checkpoint conversazionali «T05 Diagnosi», «T05 Riproduzione», «T05 UPDATE», «T05 Diagnosi pre-PATCH», «T05 Recupero autonomo», tutti in N21/B2/T02 nella sessione Work. Hash autonomi non disponibili. | Blocco di apertura, FAIL iniziale del PATCH, recupero funzionale PASS con FK storiche e ripristino esatto del Click R01. Causa originaria indeterminata. |
| UX | Work, 15 novembre 2026 | [LOGOS_N21_UX_APPLY_VERIFY_20261115.zip](https://chatgpt.com/library?file_id=libfile_724615656c5c8191af80835331d636f4&account_id=personal), checkpoint interno `CHECKPOINT_LOGOS_N21_UX_20261115.md`. SHA-256 dell’archivio `e669cee8bf4c2565a0c971cf540243534f98ae165b0778d0e8b00478c729bc3b`, calcolato sui byte resi disponibili per R02. | 16/16 statici, Verify 5/5, Chrome desktop PASS. HTML speciale ed edit storico del delta UX qualificati in simulazione. |
| Mobile | Work, 15 novembre 2026 | `CHECKPOINT/CHECKPOINT_LOGOS_N21_MOBILE_DOC_20261115.md` in R02, sezione storica ripresa da R01. Esiti e metodo riportati anche nel Runtime Retool. | M01–M07 responsive Chrome PASS; 390 × 844 e controllo rapido 375 × 812. Touch e Safari reale non verificati. |

### Piano N21/A e copertura effettiva

La numerazione T01–T18 del 13 novembre appartiene al piano iniziale, distinta da T01–T08 del successivo Gate B. Le voci assorbite indicano prove di scenari equivalenti o parziali, nei limiti riportati. I casi statici del B2 citati sotto sono simulazioni.

| ID | Scenario pianificato | Classificazione | Prova effettiva e confine |
| --- | --- | --- | --- |
| T01 | Casa esatta con Casa Mare nel repertorio | SIMULATO | B1 log T01, nessuna ambiguità per la sola variante. |
| T02 | Casa Mar con Casa e Casa Mare | VERIFICATO | B1 log T02 simulato e UX desktop, nomi in card, niente preselezione, blocco di ambiguità preservato. |
| T03 | Casa Mare e Casa Marina, input abbreviato | SIMULATO | B1 log T03. Villa Sierri LIVE è un altro caso di alternative multiple. |
| T04 | Casa rispetto a casale | SIMULATO | B1 log T04. |
| T05 | Villa 20 rispetto a 20 euro | SIMULATO | B1 log T05 e T24 coprono contesto numerico. È distinto dall’edit EV01. |
| T06 | Villa 2 e Villa 20 distinti | SIMULATO | B1 log T06, numero esatto distinto. |
| T07 | Mario 2 da Mario | SIMULATO | B1 log T07. |
| T08 | Accento e parità con omonimie | SIMULATO | B1 log T08 sul matching; normalizzazione del confronto omonimi riscontrata nei sorgenti. Nessun INSERT concorrente qualificato. |
| T09 | Match unico ACTIVE, corretto e salvabile | ASSORBITO | UX Casa Mare preselezionata. Gate B T01–T02 qualificano UUID ACTIVE scelti e salvataggio su fixture distinte. |
| T10 | Riconoscimento unico INACTIVE | VERIFICATO | UX Aurora Nord e Gate B T06, senza scrittura evento. |
| T11 | Riconoscimento unico NULL, nessun duplicato proposto | VERIFICATO | Mario/Aurora Sud in UX, opzioni non ACTIVE nel Gate B T06; creazione duplicata non eseguita. |
| T12 | Creazione esplicita quando mancano alternative | ASSORBITO | B1 T10/T11 e UX 13 in simulazione; percorso N18 precedentemente collaudato e conservato. Nessuna nuova prova di creazione anagrafica N21. |
| T13 | Omonimo esatto INACTIVE/NULL, protezione N18 | ASSORBITO | Repertorio completo e confronto statico B1; Cliente Test omonimi NULL in UX. Il preflight di creazione N18 non è stato rieseguito sul duplicato non ACTIVE. |
| T14 | ACTIVE → INACTIVE dopo scelta | VERIFICATO | Gate B T07, RACE=0; transizione precedente al GET. |
| T15 | Update con FK storiche INACTIVE | VERIFICATO | Gate B T05: EV01 aggiornato, stesse FK; primo FAIL conservato. |
| T16 | Edit con sostituzione FK storica | SIMULATO | B2 statico T08 verifica nuova FK. Nessuna sostituzione FK storica persistita dal Gate B. |
| T17 | Creazione inline e tramite comando | FUORI SCOPE | N18 preservato, nessun nuovo INSERT anagrafico da questi percorsi in N21. |
| T18 | Cambio input durante analisi asincrona | ASSORBITO IN PARTE | B2 T12 cambia l’UUID dell’evento durante il GET e verifica il blocco. La digitazione rapida e la concorrenza del parser UI non sono state riprodotte. |

### Prove Gate B e limiti

| ID | Prova LIVE riusata | Evidenza / limite |
| --- | --- | --- |
| T01 | P-A ed E-A associabili; P-I e P-N disabilitati | Select sulla Draft, nessuna Conferma. |
| T02 | Un POST di EV01, 51 euro, NEW | Una riga, UUID EV01 e FK attese, updated_at 11:24:48.761 UTC. |
| T03 | No-op in edit | Nessun UPDATE, timestamp e payload invariati per EV01. |
| T04 | P-A/E-A da ACTIVE a INACTIVE | UPDATE mirati e SELECT; EV01 invariato. |
| T05 | Update del testo EV01 a 52 euro | Apertura iniziale bloccata, poi riuscita; primo UPDATE FAIL senza PATCH. Diagnostica temporanea, unico PATCH riuscito, SELECT stesso UUID e FK INACTIVE, timestamp 14:13:18.547 UTC. Click R01 ripristinato, nessun fix definitivo, causa originaria indeterminata. |
| T06 | P-A, P-I, P-N ed E-A restano nel repertorio | Opzioni non ACTIVE disabilitate per nuovi eventi, nessun salvataggio. |
| T07 | P-A selezionato, aggiornato a INACTIVE prima della Conferma | Due letture Retool, zero eventi RACE, avviso transitorio non acquisito. P-A tornato ACTIVE. Finestra GET→POST/PATCH non coperta. |
| T08 | Un doppio clic sulla CTA nella stessa UI | Un solo INSERT, un EV02 di 54 euro. Nessuna prova di idempotenza universale, multi-tab o retry. |

EV01 `6b47abac-1505-4774-940a-ced624a3a62b`; EV02 `06f1ea38-3c80-4ed4-bdb2-f9a02a249970`. Stato NEW per entrambi. Rilevazione finale 271 eventi, 1 EV01 / 1 EV02 / 0 RACE. P-A `f6faa840-dd07-4d58-bf21-bcfa9c521a3c` ed E-A `e52119a6-0c91-4620-ac88-63653594cc8f` sono le FK di entrambi e risultano ACTIVE alla fine. P-I `bf951f5a-2c01-4476-8e02-2d10033ebe3c` INACTIVE e P-N `b8005d02-f8e4-474a-99af-1c19033e01e3` NULL. L’evento accidentale precedente `07b1d9fd-0268-49d8-96ca-b7c7fe4edeaf` è già nel baseline Gate A di 269 eventi. Nessun cleanup.

**Gate A:** nella transazione autorizzata, tre fixture Project e una Entity in `logos_template`, ref `utvwefciuxtwoqvvcwel`; SELECT separata dopo la scrittura. Projects 35 → 38, Entities 32 → 33, eventi 269 → 269 e nessun marker N21T02. Gli Stati di avvio erano P-A/E-A ACTIVE, P-I INACTIVE e P-N NULL. La riga accidentale antecedente, prodotta da un clic durante l’ispezione, era già nel conteggio iniziale e non appartiene ai risultati Gate B.

### Verifica responsive N21

I test a 390 × 844 CSS px sono stati osservati nella user-view Chrome «Previewing Latest», canvas mobile. A 375 × 812 sono stati ricontrollati Cucciolata, card, Select e scroll. La Preview interna dell’editor non mostrava il form a 390 px; il collaudo riguarda la user-view della medesima Draft. Touch e iPhone/Safari reale non verificati. I casi di sicurezza HTML, collisione di prefissi UUID, alternative miste sintetiche ed edit storico nel delta UX sono stati qualificati in simulazione. Su desktop la UI è stata osservata a 1478 × 931.

| Test | Risultato live UI |
|---|---|
| M01 Cucciolata Marzo | 2025 e 2026 disponibili e leggibili. Select vuota e nessuna proposta di creare il Project. Ripetuto a 375. |
| M02 Mario | Stato non definito, varianti Rossi e Rossi Alfredo indisponibili. Entità vuota. |
| M03 Aurora Nord | Avviso esplicito INACTIVE, Project vuoto e opzione UUID attesa disabilitata. |
| M04 Cliente Test | Due etichette leggibili con suffissi `d4c20086` e `211b43e2`. Gli UUID delle opzioni sono distinti, entrambe disabilitate. |
| M05 Casa Mare | Project Casa Mare preselezionato. |
| M06 Villa Sierri | Quattro varianti numerate leggibili, con Villa base presente. Nessuna preselezione e blocco canonico preservato. |
| M07 layout | Nessuno scroll orizzontale della pagina rilevato nei due viewport (scrollWidth pari al viewport). Card e avvisi leggibili, screenshot di verifica a 375. Con scroll verticale, Select aperta e CTA raggiungibile senza attivarla. Nessuna sovrapposizione bloccante osservata. |


## Fotografia N22 — Brand Identity Light Warm Hybrid

**Draft Classic `Logos/page1`, 14 novembre 2026.** L’utente ha accettato la configurazione raggiunta e sospeso N22/W sul residuo di ordinamento mobile. L’Apply dark globale fu revocato prima dell’esecuzione. Le proprietà riportate derivano dai recap Work, dalla cronologia, dagli screenshot e da letture mirate dell’editor. La fotografia non attesta un export finale integrale, un Publish o l’identità con la Draft successiva. Il precedente export `Logos (41).json` include Primary Rust e Source Sans 3, con copertura parziale degli Apply.

| App Theme · configurazione documentata | Valori |
| --- | --- |
| Primary / Secondary / Tertiary | Rust `#A6543D` / Terracotta `#C9785B` / Soft Accent `#E8B29C` |
| Canvas / Primary Surface / Secondary Surface | `#F6F6F6` / `#FFFFFF` / `#FFFFFF` |
| Primary Border / Secondary Border | Generated / `#9B8579` |
| Dark Text / Light Text | `#1F1A17` / `#FAF6F2` |
| Danger / Info / Warning / Success / Highlight | `#B84E4E` / `#53718C` / `#9C6500` / `#059669` / `#FDE68A` |
| Automatic Colors, nell’ordine | `#C9785B`, `#53718C`, `#2F8A73`, `#C88A35`, `#B84E4E`, `#E8B29C`, `#F1E8E1` |

Primary Rust per Gestisci eventi, Conferma evento e CTA Crea progetto/entità. Navigazione con label e bordo Primary, hover e active `#F1E8E1` riservati ai pulsanti nav. Dashboard è rimasta disabilitata. «Modifica» in Eventi ha assunto Info, preservando i colori funzionali di Approva e Scarta. I rapporti di contrasto riportati per Rust/bianco (5,31:1), Warning/bianco (4,91:1) e Secondary Border/bianco (3,49:1) riguardano le coppie misurate. Focus di «Eventi» raggiungibile in Chrome, senza contorno o ombra chiaramente visibili nella prova osservata.

**Tipografia.** `Custom → Import URL` con `https://fonts.googleapis.com/css2?family=Source+Sans+3:wght@400;500;600;700&display=swap`, default UI. IBM Plex Mono tecnico aggiunto con `https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&display=swap`, pesi 400/500. L’import e il default sono riscontrati nel pannello e Chrome ha riconosciuto Source Sans 3. Restano da verificare la copertura del peso 500 di Source Sans 3 e dei pesi 400/500 di IBM Plex Mono, gli override Inter, incluso lo stato finale di `input_home`, e i fallback. Inter e JetBrains Mono NL sono stati conservati. I fallback osservati erano browser/sistema. Body/Label anche a 12 px e metrica globale invariata. Resa mobile, pesi, altezze e spaziatura sono rinviati al polish di G25, preservando la soglia anti-autozoom di 16 CSS px per gli input pertinenti. [Criteri tipografici](../00_FONDAMENTA_PROGETTO/BRAND_IDENTITY/00_LOGOS_Typography_System.md#07--piano-di-verifica-e-criteri-di-accettazione)

**Logo.** L’Inspector mostra `image1` in `container_home`, `LOGOS_Logo_Primary.png` esteso da Retool Storage, `Use legacy files` disattivato, `Hidden=false`, larghezza e altezza Auto, Aspect Ratio vuoto, Margin Normal, nessun handler. L’alt è stato osservato come `logo-logos` e `logos-logo` in riscontri diversi. In Chrome desktop il logo precede titolo e sottotitolo. Su Safari iPhone, secondo la prova utente, resta visibile al terzo posto. Lo spostamento verso sinistra non ha risolto l’ordine. Ultima coordinata orizzontale e causa del riordino non attestate. `Enable mobile layout` risultava attivo e `Show on mobile` disattivato, senza relazione causale dimostrata.

**Provenienza storica.** `LOGOS_N22_BRAND_IDENTITY_WORKSPACE_20261114.zip`, collocazione archivistica `LOGOS BRAND IDENTITY/N22` sotto `08_ARCHIVE`, SHA-256 `68a3fe047d98cdb2ddbeff5f9d0daa59cce88fcb7bb60267e9ba38b66b8ca67d`. Il membro `01_CHECKPOINT_CORRENTE.md` ha SHA-256 `df967f04feccb14808d2a19806e27fdcb879a6d6e5b1d8e1f19b0770b6eadebe`. Il checkpoint intermedio conserva l’evoluzione dei gate e dei contrasti. La prosecuzione UX resta subordinata a un mandato specifico.

<a id='fotografia-n20--editor-stato-nella-draft-12-novembre-2026'></a>

## Fotografia storica N20 — Editor Stato nella Draft (12 novembre 2026)

La fotografia precede i filtri applicativi N21/B2-R01. L’Editor Stato N20 e il gate delle nuove associazioni N21 agiscono su percorsi distinti.

Logos Classic, Draft UUID `18ea4684-29de-11f1-b868-0b05f2d402b2`, nessun Publish. Per il contratto dell’Editor dopo M05/T1 vedere [Editor anagrafico corrente](04_LOGOS_Retool_Architecture.md#editor-anagrafico-corrente--gerarchie-m05t1). Il delta N20 verificato è di due Select nuovi (`select_edit_project_status_anag`, `select_edit_entity_status_anag`) e sei proprietà esistenti: Click dei due Modifica, Click e Disabled dei due Salva. Quattro Click riletti identici alle postimage. Per i due Disabled Retool ha aggiunto soli spazi finali. Nessuna nuova query o nuovo export integrale attestato.

| Evidenza | Esito documentato |
| --- | --- |
| Statico/simulato | 36/36 PASS. Solo Nome con Stato NULL e casi Project NULL coperti in simulazione; nessun Project NULL idoneo osservato |
| LIVE Project | ACTIVE → INACTIVE → ACTIVE e modifica combinata Nome/Tipologia/Stato, con ripristino Nome/Tipologia |
| LIVE Entity | ACTIVE → INACTIVE → ACTIVE; NULL → INACTIVE; sola Tipologia con Stato ancora NULL; NULL → ACTIVE ripristinando Tipologia a NULL nello stesso salvataggio |
| Mobile | Chrome a 390 × 844 CSS px PASS su entrambi i Select; iPhone Safari reale PASS attestato dall'utente |
| Incidente e recupero | Omonima selezionata per nome e rinominata fuori dal perimetro; nome ripristinato con consenso mirato, SELECT indipendente e associazione evento preservata. Prima dei salvataggi residui verificati UUID della selezione e UUID della preimage |

Confronto e collaudi provengono dal checkpoint Work N20, con Safari e PASS funzionale finale attestati nel mandato di consolidamento. Le SELECT indipendenti attestano la persistenza dei record di test. La singola PATCH combinata è qualificata dal sorgente e dalle simulazioni; il numero di richieste live non è stato misurato. Nessun nuovo test live in DOC-01.

## Fotografia N19 — R1 Project e parità Entity (checkpoint Work dell'11 novembre 2026)

R1 è tecnicamente risolto nel perimetro dei checkpoint Work Project T1–T3 PASS ed Entity E1–E3 PASS. L'intervento riferito riguarda page1 → preview_analysis_state → Func body: nome selezionato risolto tramite UUID delle Select, distinto dal testo letto/candidato. Per contratto e micro-copy correnti vedere 06_LOGOS_View_Preview_System.md; per wiring 04_LOGOS_Retool_Architecture.md.

Work riporta: T1 selezione del record N18_TEST_20261106_T1B diversa dal candidato Villa Sierri; E1 selezione Alfie con testo letto Brico Center Ostuni; T2/E2 matching ordinario senza override spurio; T3/E3 Select svuotata senza falsa selezione e ambiguità con Conferma disabilitata. Nessun evento confermato, INSERT o scrittura Supabase nei collaudi N19 riportati. La vecchia scheda Dirty non è stata aperta.

Questa fotografia successiva non modifica la fotografia N18 seguente: R1 era allora aperto. Le descrizioni e gli esempi G22 precedenti conservati nel manifest documentano la baseline storica; per la sorgente corrente del nome nell'avviso prevale il contratto N19 della madre Preview.

Fonti: dossier Work LOGOS_N19_DOC01_EVIDENZE_WORK_PROJECT_ENTITY_20261111.md, raccolto l'11 novembre 2026: checkpoint Project T1–T3 PASS ed Entity E1–E3 PASS trasferiti dalla conversazione Work. Sono collaudi LIVE riportati da Work, non nuove verifiche LIVE indipendenti di N19/DOC-01. Work riferisce la Draft salvata (Save disabilitato dopo il salvataggio), senza Publish. Non è disponibile un export completo post-N19. L'hash della preimage Entity applicativa non è riportato nel dossier; l'immagine Project T3 citata non è allegata e non è dichiarata acquisita.

R2 Dirty projects_list resta escluso e irrisolto; G35 Status Semantics Alignment resta aperto e distinto da R1. Nessuna modifica N19 a parser, matching, database, lifecycle, salvataggio eventi, create_anagrafica, N17/UX-06; limiti di concorrenza, feedback e linting invariati. Core 35%, M04 PARZIALE.

## Fotografia N18 — creazione canonica nella Draft Retool Classic (6 novembre 2026)

**App `Logos`** UUID `18ea4684-29de-11f1-b868-0b05f2d402b2`, **Draft senza Publish**. Le osservazioni in questo paragrafo derivano dai checkpoint di Apply/collaudo e dal controllo mirato dell'editor del 5–6 novembre; **non è stato acquisito un nuovo export completo dell'app post-N18**. `Logos (35).json` è la fotografia N16 acquisita il 30 ottobre; `Logos (36).json` è la preimage N18 acquisita il 5 novembre. I due file locali da 454054 byte sono stati confrontati byte per byte in DOC-01: identici, entrambi SHA-256 `96ce6bd2741ecc13f6855487f572068b451322a12e6483f6a3b747df948195da`. Le provenienze rimangono distinte. I 145 plugin sono **pre-N18**: non è l’inventario completo della Draft finale.

| Oggetti nel lotto N18 | Stato documentato |
| --- | --- |
| Nuova query JS `page1.create_anagrafica` | Unica procedura creazione Project/Entity, parametri `anagKind`, `anagName`, `anagType` via `additionalScope`, validazione, snapshot qualificato, POST existing, verifica riga e refresh |
| Quattro nuovi Select Tipologia | `select_new_project_type_inline`, `select_new_entity_type_inline`, `select_command_project_type`, `select_command_entity_type`; scelte valide per il tipo, nessuna selezione predefinita |
| Due query INSERT esistenti modificate | `insert_project`, `insert_entity`: Nome/Tipologia/`ACTIVE` nel Raw body, `Prefer: return=representation`, notifica nativa di successo disattivata, errore attiva |
| Quattro handler Crea modificati | `btn_create_project_inline`, `btn_create_entity_inline`, `btn_command_create_project`, `btn_command_create_entity`; unica query, guardie Nome/Tipologia e percorso/routing contestuale |
| Quattro handler Annulla modificati | `btn_cancel_project_inline`, `btn_cancel_entity_create`, `btn_cancel_project_create`, `btn_cancel_input_home` con reset degli appositi Select |

**Classi e proprietà del delta:** i due datasource esistenti sono RESTQuery e gli otto pulsanti ButtonWidget2, dalla baseline. La nuova query è Run JS Code (javascript), scope page1; i quattro nuovi controlli hanno classe UI Select attestata, senza nuovo export del relativo subtype serializzato. Quattro Crea modificano `events` e `disabled`; quattro Annulla modificano soltanto `events`; due INSERT modificano `body` e `showSuccessToaster`. Il dettaglio per identità è nella matrice di review e nel contratto tecnico madre. Nome, Hidden preesistenti e trenta template del contenitore non interessati sono conservati nel confronto statico originario.

**Bilancio iniziale Apply N18:** 5 oggetti aggiunti, 10 oggetti modificati; successive rettifiche **mirate sugli oggetti già compresi nel lotto**: spostamento della sola query condivisa da Global a `page1`, ordine `project_state.trigger()` prima di `select_project.setValue()` in `btn_create_project_inline`, formattazione innocua del sorgente `create_anagrafica`. Nessun oggetto extra o nuova DDL attribuiti a queste correzioni.

### Rilevazioni funzionali conservate

| Prova | Evidenza runtime/Supabase del 6 novembre 2026 |
| --- | --- |
| T1 Project inline | Una INSERT `ACTIVE`, Nome/Tipologia e form chiuso PASS; selezione automatica inizialmente FAIL; interferenza documentata fra ricalcolo e Default value reattivo, senza campionamento del singolo istante di sovrascrittura |
| T1B Project inline | **PASS** selezione automatica `select_project.value` corrispondente alla SELECT Supabase, UUID `40a4ffd2-8acc-4d9c-a97e-af060f6f4a20`; toast «Progetto creato», form chiuso |
| T2 Entity inline | INSERT `ACTIVE`, chiusura form e selezione Entity PASS; toast transitorio non osservato direttamente |
| T3 Project Command Intent | INSERT `ACTIVE` e ritorno Home PASS; feedback transitorio non osservato direttamente |
| T4 Entity Command Intent | INSERT `ACTIVE`, feedback «Entità creata» con Nome e ritorno Home PASS |
| Dati evento | `public.events` **268 → 268** nelle SELECT indipendenti: nessun auto-save evento nelle cinque creazioni |
| Linting | **13 → 11**; due soli warning di formattazione eliminati con AST identico; gli 11 residui di `additionalScope` e chiamanti sono qualificati, non un azzeramento artificiale |

**Cronologia dei gate N18:** prima dei test riusciti, `insert_entity.enableTransformer` è stato riportato da true nella copia pendente a false, salvato e verificato dopo riapertura, preservando body/header/notifiche N18. R2 resta soltanto la vecchia copia Dirty di projects_list, non quel caso risolto. Un primo tentativo T1 prima della correzione Global→page1 si fermò prima di snapshot e INSERT, con zero righe create; le cinque INSERT effettive sono quelle successive già elencate. Lo spostamento preservò sorgente e 122 voci osservate; manuale, page load disattivo e timeout 10000 ms. La diagnosi della selezione riconosce l’interferenza project_state/Default value, non l’istante esatto della sovrascrittura. Fonti intermedie: COLLAUDO_T1_BLOCCATO_SCOPE, SCOPE_APPLICATO_T1_SELEZIONE e DIAGNOSI_SELEZIONE_T1, 6 novembre.

**R1 — osservazione storica N18, risolta da N19:** `preview_analysis_state` conservava dopo T1B la dicitura «Villa selezionato», incoerente con Select e Sintesi che indicavano il Project appena creato. **R2 — stato editor:** `projects_list` in una vecchia scheda Chrome ha una copia Dirty con transformer visibile; versione salvata della Draft `enableTransformer: false` confermata, nessun Save/Save & Run/scarto. R1 e R2 non sono implementazioni o correzioni N18. Il limite di omonimie concorrenti su normalizzazione resta accettato, non protetto atomicamente.

Le decisioni N17 su stato Editor, filtri `INACTIVE`/`NULL` e associazione eccezionale UX-06 **non sono implementazioni** dell'N18. I filtri ordinari sono documentati più avanti nella successione delle release, in N21/B2-R01. N20 tratta invece l’Editor Stato. UX-06 resta pendente. Nessun test in questo sottolotto documentale né modifiche DB/Retool. Il 9 novembre sono stati riletti in sola lettura gli otto script finali e il sorgente condiviso: chiusura/reset inline indipendenti dal refresh, selezione condizionata, cleanup e feedback Command Intent con testo differenziato. Non sono stati attivati Run, Test, Save o Publish e la vecchia copia Dirty non è stata toccata. Per preflight, risposte e ordine delle query si rimanda a `04_LOGOS_Retool_Architecture.md`, senza duplicarne il contratto completo. L'identificativo, le prove e i contatori del paragrafo N16 seguente restano **snapshot precedenti** alla Draft N18.

## Snapshot storico N16 — Editor Project/Entity Base (2 novembre 2026)

Applicazione: `Logos` Classic, UUID
`18ea4684-29de-11f1-b868-0b05f2d402b2`, mantenuta in **Draft**;
nessuna pubblicazione di release attestata. Baseline applicativa statica
`Logos (35).json`, SHA-256
`96ce6bd2741ecc13f6855487f572068b451322a12e6483f6a3b747df948195da`,
145 oggetti/plugin dopo la rimozione di due sole query diagnostiche temporanee.
Il JSON è stato acquisito integralmente anche in A4 dal file locale indicato
dall'utente; hash corrispondente alle prove A1/A2. È una fonte statica storica,
non un nuovo export live della Draft.

| Capacità o prova | Stato N16, livello di evidenza |
| --- | --- |
| Anagrafiche | Schede Project/Entity, ricerca e selezione per UUID, dettagli, Editor Nome/Tipologia e Stato visualizzato in sola lettura; collaudi storici Q1–Q2B e manuali A3 |
| Salvataggio Nome | Project ed Entity: **PASS LIVE storico** R03 con SELECT Supabase, chiusura automatica Editor e selezione preservata |
| Salvataggio Tipologia | **PASS LIVE A1** il 02/11/2026 su `projects.id=4541dfb7-7824-4510-a2b5-f6dc968c6037` ed `entities.id=0996b93d-dc44-4e86-ba9d-88b6a800bc1e`; `type` da `NULL` a `generic`, UUID/Nome/Stato invariati; SELECT indipendente alle 18:19:26 Europe/Rome |
| Protezioni A2 | **PASS circoscritto** per no-op, Nomi invalidi, snapshot, omonimie pre-save, PATCH condizionale, errori e verifica post-save; fonti STATICHE e MOCK (28 casi ordinari + 2 concorrenti), non nuove prove LIVE |
| UX A3 | **8/8 PASS manuali dichiarati dall'utente** su desktop e Safari iPhone; consultazione, navigazione, apertura e Annulla degli Editor; senza scritture |
| Limite concorrente | **NON PROTETTO**: omonimie normalizzate su UUID diversi possono essere create da Save concorrenti; accettato dalla discussione madre, nessuna correzione atomica A2-C |
| Stato | Project del test `ACTIVE`; Entity del test `NULL`; `status` non modificato da Salva, né normalizzato; modifica dello Stato non presente nell'Editor Base |

Componenti/query presenti nell'export statico: `btn_save_project_anag`,
`btn_save_entity_anag`, `update_project_anag`, `update_entity_anag`,
`save_snapshot_project_anag`, `save_snapshot_entity_anag`,
`projects_duplicate_check_anag`, `entities_duplicate_check_anag`,
`table_projects_anag` e `table_entities_anag`. La logica di Save
controlla record selezionato/UUID, preimage `name/type/status`, snapshot
completo con `count=exact`, normalizzazione omonimie, PATCH condizionale,
post-GET e refresh, con chiusura soltanto su esito verificato.

**Provenienza LIVE storica:** Retool Classic e identificativo verificati nei
sottolotti A1/A2/A3; Supabase `logos_template`
(`utvwefciuxtwoqvvcwel`) verificato LIVE in A1/A2. Ultima SELECT A2
del 02/11/2026 18:31:46 Europe/Rome confermava Project
`Nome Test R03 UX` / `generic` / `ACTIVE`, Entity
`TEST Entity Create Suggestion R03 UX` / `generic` / `NULL`.
La preparazione A4 **non** esegue nuove interrogazioni LIVE Retool/Supabase
né può attestare la configurazione corrente della Draft oltre alle fonti
storiche e alla dichiarazione di continuità dell'utente.
La decodifica statica è stata riscontrata mediante Cognitect transit-js
0.8.874; proprietà documentate dei 37 oggetti del perimetro coincidenti
con l'inventario. Per il limite degli escape negli avvisi Text Stato/omonimie
vedere 04_LOGOS_Retool_Architecture: non è attestata l'equivalenza
funzionale della normalizzazione UX e Save dal solo export.

**Limiti residui:** `UNIQUE(name)` esatta su Project, non su equivalenze
normalizzate; nessuna UNIQUE Entity; A2 evidenzia anche il limite difensivo
per un `type` artificiosamente iniettato fuori dalla Select ordinaria.
Alla data della fotografia N16, UX-06, default `ACTIVE` iniziale
delle nuove Entity, politica generale per i `NULL` storici e «Altre opzioni»
Command Intent erano ancora da qualificare. **N18 ha poi verificato `ACTIVE`
per i quattro percorsi di creazione controllati**, ma non ha implementato
UX-06, transizioni dello Stato, politica `NULL` o creazione diretta da Anagrafiche.

### Inventario statico storico del percorso N16

L'export contiene 145 oggetti/plugin complessivi: 106 widget, 24 datasource,
8 state, 3 function, 2 frame, 1 screen, 1 setting. Le RESTQuery sono 15:
le nove preesistenti e le sei operative *_anag aggiunte nel percorso N16.
Le diciture e i conteggi anteriori appartengono alle rispettive baseline.

| Gruppo | Oggetti presenti |
| --- | --- |
| Vista e titoli | container_anagrafiche; Anagrafiche; projects_container_title; entity_container_title |
| Navigazione | btn_nav_anagrafiche; container_app_nav preesistente con visibilità estesa |
| Ricerca e selezione | table_projects_anag; table_entities_anag; input_search_projects_anag; input_search_entities_anag |
| Dettagli | text_project_detail_anag; text_entity_detail_anag |
| State preimage | state_edit_project_anag; state_edit_entity_anag |
| Apertura e contenitori Editor | btn_edit_project_anag; btn_edit_entity_anag; container_edit_project_anag; container_edit_entity_anag |
| Campi e Stato | input_edit_project_name_anag; input_edit_entity_name_anag; select_edit_project_type_anag; select_edit_entity_type_anag; text_edit_project_status_anag; text_edit_entity_status_anag |
| Uscita e salvataggio | btn_cancel_project_anag; btn_cancel_entity_anag; btn_save_project_anag; btn_save_entity_anag |
| GET UI omonimie | projects_duplicate_check_anag; entities_duplicate_check_anag |
| GET qualificate pre/post Save | save_snapshot_project_anag; save_snapshot_entity_anag |
| PATCH | update_project_anag; update_entity_anag |
| Letture preesistenti riutilizzate e adeguate | projects_list; entities_list: id/name/type/status, order=name |

Le sei query nuove *_anag sono manuali e usano la risorsa
supabase_api_secure_test. Gli snapshot GET hanno limit=1000 e count=exact,
restituiscono data+metadata; gli avvisi omonimie leggono le query dedicate.
Le PATCH ricevono patchPath/patchBody dall'handler e restituiscono
data+metadata con return=representation. Per contratto completo, proprietà,
concorrenza, notifiche ed errori vedere la sezione N16 di
04_LOGOS_Retool_Architecture: questa fotografia non ne duplica il codice.

Gli handler tabelle/ricerca invalidano la selezione o lo state Editor;
la navigazione azzera gli Editor, aggiorna le liste e poi clearSelection.
I due Salva hanno guardie Disabled e Click, GET qualificata pre-save,
PATCH id+preimage e GET post-save; la chiusura è condizionata al refresh
coerente e allo stesso UUID ancora selezionato. Il commento storico
«Non chiudere ... l'Editor» rimasto nel codice non descrive il ramo positivo
R03 successivo: è il codice eseguibile del ramo listRefreshed a governarlo.
Con persistenza verificata ma lista non aggiornata compare invece
«Salvato, elenco da ricaricare», senza chiusura automatica.

test_snapshot_r03 e diag_entity_filter_r03 sono assenti dall'export finale.
L'assenza è statica; la storia dell'eliminazione è attestata dal checkpoint
R03. Non è stata ripetuta alcuna pulizia in A4. Le proprietà degli altri
oggetti dell'app sono conservate nell'export, senza attribuire al solo
inventario una nuova verifica funzionale di tutti i flussi.

> **Lettura delle revisioni precedenti.** Fino a «Revisioni precedenti v23/v22» le configurazioni, i test e gli esempi di parser, Sintesi e salvataggio anteriori a M06 descrivono le rispettive revisioni. I riferimenti a “corrente” e “attivo” in quelle fotografie valgono alla data della prova. Per queste funzioni seguire il [contratto M06](#proprieta-m06) e i raccordi M06 indicati nel testo.

## Snapshot storico — fotografia documentale Retool dopo i nodi 07/08 (27 ottobre 2026)

- App: Classic originale `Logos`, UUID `18ea4684-29de-11f1-b868-0b05f2d402b2`.
- Stato: Draft; nessuna pubblicazione attestata.
- Risorsa: `supabase_api_secure_test`; il checkpoint 08 attesta la migrazione
  di nove binding REST e un PASS configurativo precedente.
- Accesso: server-side privilegiato, coerente con service_role/BYPASSRLS.
  Non fornisce isolamento RLS per persona tramite il solo login Retool.
- Dipendenze legacy: tre app usano ancora `supabase_api`; la possibile
  interruzione dopo l'hardening è stata accettata dall'utente.

Il solo PASS di due query Query Library non era prova della migrazione
dell'app Classic; l'attestazione 9/9 deriva dal successivo checkpoint 08.
Non si ricostruiscono header, credenziali o export mancanti da queste prove.
Il modello di fiducia e i rischi dei privilegi Retool Free rimangono quelli
approvati; la sanitizzazione di un header non riduce i privilegi della risorsa.

| Prova | Esito e perimetro |
| --- | --- |
| Nodo 07 | Salvataggio NEW verificato anche sul DB; annullamento e apertura collaudati dall'utente |
| UI WRITTEN/ERROR nel nodo 07 | Non applicabile alla lista attuale che esponeva soltanto NEW |
| Binding nel nodo 08 | 9/9 PASS configurativo precedente, come attestato dal checkpoint finale |
| Dopo l'ultimo hardening events | Unico smoke test manuale READ-ONLY: Home, lista NEW con dati, progetti, entità PASS |
| Scritture dopo l'ultimo hardening | Non nuovamente collaudate; prove precedenti valide soltanto nei loro contesti |
| App legacy / readiness / pubblicazione | Nessun nuovo collaudo completo, nessuna certificazione produttiva o pubblicazione |

Le protezioni DB e i loro limiti sono documentati nelle fonti madre
`03_LOGOS_Event_Lifecycle.md` e `05_LOGOS_Database_Schema.md`.
Gli script e i test precedenti nel seguito sono conservati nel loro contesto;
questa revisione non costituisce una nuova acquisizione completa della Draft.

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
- copertura completa runtime reale  
- input → parsing → normalization → duration normalization → type classification → matching → preview → insert/update → processing  
- script allineati al sistema attuale  
- insert/update flow documentato  
- ui_state.parsed documentato come fonte amount/unit/event_date  
- select1.value documentato come fonte type  
- project_state / entity_state documentati come fonte minima matching  
- select_project / select_entity documentati come derivati da singleMatch  
- confirm guard documentata su ambiguità non risolta  
- create flow e edit flow allineati al match state live  
- preview alignment documentato  
- duration normalization documentata  
- type classification base documentata  
- Match Engine Unification First Controlled Level documentato   
- UX / Cleanup Micro-Batch Post Match Engine documentato
- Linting / State Helper Cleanup documentato
- btn_cancel_edit documentato
- no-op edit guard documentato
- edit_mode / editing_event senza additionalScope { value } documentati
- window.__logos_edit_mode_value / window.__logos_editing_event_value documentati
- Project / Entity Create Suggestion First Controlled Level documentato
- create_suggestion_state documentato
- insert_project / insert_entity documentati
- micro-editor project/entity documentati
- ignore globale suggestion documentato
- entity autofill controlled minimal documentato
- UX Mobile Coherence Pass documentato
- feedback_summary documentato
- feedback mobile stabilizzato
- routing post-save contestuale documentato
- cancel create/edit contestuale documentato
- navigation dock documentata
- handle_event_success non più gestore UI post-save documentato
- font-size 16px input/select mobile Safari documentato
- Command Intent — Create Project / Entity documentato
- command_intent_state documentato
- container_command_intent documentato
- input_command_project_name / input_command_entity_name documentati
- btn_command_create_project / btn_command_create_entity documentati
- btn_command_go_events documentato
- feedback_mode documentato
- feedback project_created / entity_created documentato
- comandi puri esclusi dal save flow evento documentati
- guida “modifica evento” documentata come command non operativo sui dati
- evento ordinario non regressivo dopo Command Intent documentato
- edit flow non regressivo dopo Command Intent documentato
- UI Readiness / Visibility Aggregator First Controlled Level documentato
- ui_visibility_mode documentato come Variable Retool
- ui_visibility_state documentato come Transformer read-only
- trigger_parse_debounced aggiornato con gestione ui_visibility_mode
- window.__logos_visibility_run_id documentato
- Hidden principali storicamente centralizzati tramite ui_visibility_state e successivamente migrati a input_analysis_result
- container_input storicamente stabilizzato tramite ui_visibility_state.isInputFlow e successivamente migrato a input_analysis_result
- container_app_nav micro-fix documentato
- text_input_analysis_loading documentato
- text_edit_mode_notice documentato
- feedback project/entity timing alignment documentato
- micro-flash feedback project/entity residuo documentato
- 5 linting Retool residui documentati
- residuo “modifica” generico non riconosciuto come guida edit documentato
- Preview Analysis State — First Controlled Layer documentato
- preview_analysis_state documentato come Transformer read-only
- hint/status/warning/Da verificare/associazioni mancanti della Sintesi documentati
- Input Analysis Result / Single Interpretation Layer Base — Read-only Diagnostic documentato
- input_analysis_result documentato come Transformer compositivo raw / selection / effective
- Input Analysis Result — Controlled UI Consumption Pass documentato
- controlled partial UI consumption documentata
- sintesi.Hidden migrato a input_analysis_result documentato
- text_event_data_title / select1 / select_project / select_entity Hidden migrati a input_analysis_result documentati
- container_command_intent.Hidden migrato a input_analysis_result documentato
- container_association_suggestions.Hidden migrato a input_analysis_result documentato
- documentato che nella fase Controlled UI Consumption Pass ui_visibility_state era ancora operativo; stato successivamente superato da Visibility Migration Completion
- documentato che container_input / loading / cancel / button_input_confirm erano fuori migrazione nella fase Controlled UI Consumption Pass; stato successivamente superato da Visibility Migration Completion
- edit mode + input vuoto stabilizzato documentato
- Home idle container nascosti durante edit mode documentati
- notice associazioni mancanti coerente con presenza reale suggerimenti documentata
- 19 linting Retool attuali documentati
- Input Analysis Result — Visibility Migration Completion documentato
- container_input.Hidden migrato a input_analysis_result documentato
- text_input_analysis_loading.Hidden migrato a input_analysis_result documentato
- btn_cancel_edit.Hidden migrato a input_analysis_result documentato
- btn_cancel_input_home.Hidden migrato a input_analysis_result documentato
- button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm documentato
- canShowConfirm documentato come flag visibility-only
- canShowConfirm distinto da canConfirm documentato
- button_input_confirm.Disabled allineato a project_state/entity_state isAmbiguous documentato
- rimosso fallback grezzo matches.length > 1 dalla guard funzionale Disabled
- button_input_confirm payload preservato invariato documentato
- rimossa dipendenza input_analysis_result → ui_visibility_state documentata
- input_analysis_result non legge più ui_visibility_state documentato
- ui_visibility_state residuo tecnico deprecabile documentato
- ui_visibility_mode confermato come latch leggero empty / event / command documentato
- routing principale container_home / container_feedback / container_events_list confermato su ui_state.view documentato
- Linting / Retool Query Safety Pass documentato
- linting Retool azzerati nella fotografia pre-N18; finale N18: 11 residui qualificati
- typing_state eliminato come query legacy unused documentato
- handle_event_success eliminato come query legacy unused documentato
- Performance unused query risolta documentata
- label semantica della riga valore Sintesi documentata
- residuo label “Importo” su durata risolto
- flash residui digitazione/cambio schermata documentati
- INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION documentato come nodo analizzato e chiuso senza modifiche runtime definitive
- G29 documentato come residuo UX minore accettabile / in osservazione
- test Hidden / layout / micro-latch documentati in forma sintetica
- rollback alla base stabile documentato
- PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE documentato
- G22 completato su runtime Retool reale
- create_suggestion_state aggiornato con requiresUserOverride
- preview_analysis_state aggiornato con warning mirato “Associazione progetto/entità da controllare”
- create_suggestion_hint aggiornato per mantenere solo la suggestion operativa
- warning generici moreSpecificMatches rimossi dal caso G22
- separazione semantica tra Da verificare e Suggerimenti associazione documentata
- test runtime G22 validati su project ed entity
- confermato button_input_confirm.Disabled invariato post G22
- confermato payload / insert_event / update_event / save flow invariati post G22
- INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY documentato
- command_intent_state aggiornato con edit_generic_help per modifica / correggi / cambia
- txt_command_intent_description aggiornato per guida edit generica non operativa
- button_input_confirm aggiornato con EDIT MODE COMMAND GUARD locale
- text_edit_mode_notice aggiornato con micro-copy contestuale su command rilevato in edit mode
- input_analysis_result rollbackato alla base stabile dopo test su approccio più invasivo
- confermati payload / insert_event / update_event / save flow invariati post Input Context Consistency
- residuo UX edit mode command-like accettato e documentato

Q (Qualità): 9.5/10  
- runtime reale aggiornato  
- distinzione chiara tra parser, normalization base, duration normalization, type classification, match state, preview e save flow  
- preview allineata visualmente ai dati normalizzati  
- matching project/entity più coerente  
- select / hint / highlight / confirm guard allineati a project_state/entity_state  
- durate certe ore/minuti normalizzate in minuti  
- type persistito in events.type  
- controllo manuale utente preservato  
- debiti residui esplicitati  
- rumore tecnico Retool edit_mode / editing_event eliminato
- runtime edit helper più ricostruibile
- non descrive funzionalità non implementate come attive  
- runtime reale aggiornato dopo Project / Entity Create Suggestion
- runtime reale aggiornato dopo UX Mobile Coherence Pass
- lo storico UX Mobile conserva la centralizzazione dell’epoca nel Click. Nella Draft T3 feedback e routing evento sono gestiti da `confirm_event`
- comportamento insert/update/no-op più coerente
- UX mobile validata anche su iPhone 13 Safari reale
- Command Intent introdotto senza duplicare parser, matching o create_suggestion_state
- command_intent_state separato dal save flow evento
- comandi puri create project/entity non vengono trattati come eventi ordinari
- project/entity da command creati solo previa conferma utente
- insert_project / insert_entity riusati come query operative controllate
- “modifica evento” gestito come guida, senza edit flow parallelo
- feedback project/entity distinto dal feedback evento
- UI Readiness introdotta senza creare fonte dati salvabile
- ui_visibility_mode separato da command_intent_state
- ui_visibility_state separato da parser, matching, suggestion e save flow
- flow event / command più stabile
- container vuoto durante digitazione risolto
- bottom bar flash risolto
- edit mode più chiaro grazie a notice dedicata
- Input Analysis Model completo esplicitamente non implementato
- preview_analysis_state riduce la logica hint/status embedded nella Sintesi
- input_analysis_result introduce composizione raw / selection / effective senza creare motore monolitico
- parser, matching, suggestion, command, select e save flow restano moduli specializzati
- input_analysis_result diventa fonte UI controllata parziale
- ui_visibility_state riclassificato come residuo tecnico deprecabile / rollback dopo Visibility Migration Completion
- distinzione missing association notice / suggestion operativa chiarita
- edit mode prevalente su command intent formalizzato a livello effective
- stato intermedio documentato senza dichiarare decommission prematura
- Visibility Migration degli Hidden principali completata senza creare motore monolitico
- input_analysis_result consolidato come fonte UI controllata per Hidden principali del flow input
- canShowConfirm distinto da canConfirm
- visibilità Conferma separata da Disabled/readiness funzionale
- button_input_confirm.Disabled resta guard separata ma ora legge solo isAmbiguous come fonte interpretata
- eliminato rischio futuro di usare matches.length > 1 come blocco funzionale improprio
- button_input_confirm payload preservato invariato
- ui_visibility_state non più letto da input_analysis_result
- ui_visibility_state riclassificato come residuo tecnico deprecabile
- routing principale app mantenuto su ui_state.view
- rumore tecnico Retool ridotto nella fotografia pre-N18; finale N18: 11 residui qualificati
- query legacy unused rimosse senza regressioni
- approccio modulare confermato: moduli specializzati calcolano, input_analysis_result compone
- chiarito che il micro-flash container_input è residuo di rendering/timing Retool non bloccante
- evitata documentazione di modifiche non mantenute come runtime attivo
- preservata distinzione tra runtime reale e tentativi non consolidati
- ridotto il rischio di salvataggio inconsapevole su match generico auto-selezionato
- migliorata la semantica mobile tra warning decisionale e azione suggerita
- evitata duplicazione tra card Da verificare e container Suggerimenti associazione
- preservato il principio suggestion ≠ decisione
- preservata la Conferma attiva nei casi G22 non ambigui
- evitata apertura anticipata di G10A Match Engine Advanced
- stabilizzato il confine reale tra input evento, Command Intent ed edit flow
- evitato che modifica / correggi / cambia vengano salvati come eventi ordinari
- evitato che command riconosciuti durante edit mode diventino update_event
- preservata la stabilità di input_analysis_result tramite rollback alla base stabile
- evitata modifica agli Hidden multipli dopo test non stabile
- accettato residuo UX visivo perché il blocco funzionale impedisce update_event e creazioni improprie

D (Deployabilità): 10/10  
- utilizzabile come riferimento tecnico reale  
- allineato a Retool  
- utile per ricostruire il runtime effettivo  
- nodo Preview Alignment Base validato runtime  
- nodo Duration Normalization validato runtime  
- nodo Type Classification Base validato runtime  
- nodo Match Engine Unification First Controlled Level validato runtime       
- nodo UX / Cleanup Micro-Batch Post Match Engine validato runtime
- nodo Linting / State Helper Cleanup validato runtime
- create/edit/annulla/no-op edit/edit reale validati
- WRITTEN / ERROR rivalidati  
- Project / Entity Create Suggestion validato runtime
- insert_project validato su DB reale
- insert_entity validato su DB reale
- UX Mobile Coherence Pass validato runtime
- insert → feedback → Home validato
- update → feedback → Lista eventi validato
- no-op edit → Lista eventi senza update_event validato
- cancel create/edit validato
- font-size 16px validato su iPhone 13 Safari
- select mobile validate sia in digitazione sia in dropdown 
- Command Intent — Create Project / Entity validato runtime
- command_intent_state validato runtime
- btn_command_create_project validato runtime
- btn_command_create_entity validato runtime
- btn_command_go_events validato runtime
- feedback project_created / entity_created validato runtime
- comandi puri non salvano eventi validato runtime
- evento ordinario non regressivo dopo Command Intent validato runtime
- edit flow non regressivo dopo Command Intent validato runtime
- nodo UI Readiness / Visibility Aggregator validato runtime
- ui_visibility_mode validato runtime
- trigger_parse_debounced validato con modalità empty / event / command
- ui_visibility_state validato storicamente come helper UI, oggi residuo tecnico deprecabile / rollback
- Hidden principali migrati progressivamente e oggi governati da input_analysis_result
- container_input validato su empty / event / command / edit mode e oggi governato da input_analysis_result
- container_app_nav validato con bottom bar stabile
- text_input_analysis_loading validato
- text_edit_mode_notice validato
- test obbligatori 1–16 superati
- DB invariato
- parser invariato
- matching invariato
- save flow evento invariato
- Preview Analysis State validato runtime
- input_analysis_result read-only diagnostic validato runtime
- Controlled UI Consumption Pass validato runtime
- sintesi.Hidden migrato a input_analysis_result e validato
- Dati evento / select Hidden migrati a input_analysis_result e validati
- container_command_intent.Hidden migrato a input_analysis_result e validato
- container_association_suggestions.Hidden migrato a input_analysis_result e validato
- edit mode + input vuoto validato
- Home idle container nascosti durante edit mode validati
- notice associazioni mancanti validata
- button_input_confirm mantenuto invariato
- ui_visibility_state mantenuto come residuo tecnico deprecabile / rollback, non più fonte degli Hidden principali migrati
- nodo Input Analysis Result — Visibility Migration Completion validato runtime
- container_input.Hidden validato su input vuoto / evento / command / edit
- text_input_analysis_loading.Hidden validato
- btn_cancel_edit.Hidden validato
- btn_cancel_input_home.Hidden validato
- button_input_confirm.Hidden validato
- button_input_confirm.Disabled aggiornato in modo locale e reversibile
- button_input_confirm payload non modificato
- input_analysis_result non dipende più da ui_visibility_state
- graph Retool verificato post-rimozione dipendenza
- nodo Linting / Retool Query Safety Pass validato runtime
- linting Retool portati a 0 nella fotografia pre-N18; finale N18: 11 residui qualificati
- typing_state eliminato e testato
- handle_event_success eliminato e testato
- Performance unused query risolta
- DB invariato
- parser invariato
- matching invariato
- command intent invariato nella logica funzionale
- suggestion invariata nella logica funzionale
- save flow invariato
- payload invariato
- confermato che nessuna modifica runtime definitiva è stata mantenuta dopo G29
- nodo BUTTON CONFIRM READINESS ALIGNMENT completato
- button_input_confirm.Disabled allineato a isAmbiguous
- payload, insert_event, update_event, parser, matching, preview, command intent e DB invariati
- confermato rollback a container_input.Hidden basato su input_analysis_result.value?.mode?.effectiveIsInputFlow
- confermato input_home Change handler pre-latch
- confermato che input_shell_visible non è parte del runtime attivo
- nodo PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE validato runtime
- create_suggestion_state.requiresUserOverride validato runtime
- preview_analysis_state warning G22 validato runtime
- create_suggestion_hint validato senza duplicazione informativa
- test 20 euro villa validato
- test 20 euro villa sierri validato
- test 20 euro villa sierri 6 validato
- test 20 euro tecnico mario validato
- test crea progetto test validato
- test 20 euro mario rossi validato
- test 20 euro mario giordano validato
- nessuna regressione su Conferma evento
- nessuna regressione su Command Intent
- nessuna regressione osservata su edit/no-op
- nodo INPUT CONTEXT CONSISTENCY validato runtime Retool reale
- create flow modifica / correggi / cambia validato senza creazione evento
- edit flow modifica / correggi / cambia validato con blocco update_event
- edit flow crea progetto test / crea entità test validato con blocco update_event e nessuna creazione strutturale
- edit flow input evento valido validato con update_event corretto
- Annulla modifica validato
- G22 20 euro villa sierri non regressivo
- linting Retool 0 dopo rollback e micro-fix locali nella fotografia pre-N18; finale N18: 11 residui qualificati

------------------------------------------------
STATO
------------------------------------------------

→ SISTEMA REALE DOCUMENTATO (AS-IS)

Runtime aggiornato dopo completamento:

ENGINE BASE — NORMALIZATION LAYER BASE  
PREVIEW ALIGNMENT BASE  
ENGINE BASE — DURATION NORMALIZATION  
ENGINE BASE — TYPE CLASSIFICATION BASE  
MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL
UX / CLEANUP MICRO-BATCH POST MATCH ENGINE
LINTING / STATE HELPER CLEANUP
PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
UX MOBILE COHERENCE PASS
COMMAND INTENT — CREATE PROJECT / ENTITY
UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC
INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS
INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
LINTING / RETOOL QUERY SAFETY PASS
DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
PACCHETTO D — LOGOS_RETOOL_RUNTIME_REAL / RUNTIME MANIFEST NORMALIZATION
PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT
INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION
BUTTON CONFIRM READINESS ALIGNMENT
PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE
INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY

Nota post INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION:

Il nodo G29 è stato analizzato su runtime Retool reale.

Esito:

- flash/riga container_input osservato durante transizioni input / command / empty
- comportamento riproducibile ma non bloccante
- console Retool senza errori
- nessuna regressione funzionale rilevata
- nessuna modifica runtime definitiva mantenuta
- rollback alla base stabile effettuato

Classificazione:

G29 resta residuo UX minore accettabile / in osservazione.

Non è stato introdotto alcun nuovo helper runtime attivo.
La variabile sperimentale input_shell_visible non è stata mantenuta.

Nota post BUTTON CONFIRM READINESS ALIGNMENT:

Il nodo G33 è stato completato su runtime Retool reale.

Esito:

- button_input_confirm.Disabled aggiornato
- guard funzionale ora basata solo su project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo su matches.length > 1
- button_input_confirm.Hidden invariato
- canShowConfirm resta visibility-only
- button_input_confirm payload invariato
- insert_event / update_event invariati
- parser invariato
- matching invariato nella logica funzionale
- preview invariata
- command_intent_state invariato
- create_suggestion_state invariato
- DB invariato
- Supabase invariato

Test post-fix:

- 20 euro materiale → Conferma visibile e attiva
- 20 euro villa → Conferma attiva con warning non bloccante “progetti più specifici”
- 20 euro villa sierri → Conferma attiva; rischio match generico rilevato fuori nodo
- crea progetto test → container command visibile, Conferma evento non mostrata

Classificazione:

G33 completato come allineamento locale della readiness funzionale del bottone Conferma.

Il nodo non ha centralizzato la save readiness completa e non ha modificato la policy del Match Engine.

Nota residua fuori nodo:

Il caso “20 euro villa sierri → select_project = Villa + suggerimento nuovo progetto Villa Sierri” evidenzia un tema di Match Present / User Override / Auto-select Confidence da assorbire nel gap G22, non nel nodo G33.

Nota post PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE:

Il nodo G22 è stato completato su runtime Retool reale.

Caso guida:

20 euro villa sierri
→ select_project = Villa
→ suggestion: possibile nuovo progetto Villa Sierri
→ Conferma attiva

Classificazione finale:

match presente + suggestion extension

Modifiche runtime applicate:

- create_suggestion_state espone requiresUserOverride
- preview_analysis_state legge create_suggestion_state.data.project/entity
- preview_analysis_state mostra warning mirato in Da verificare
- create_suggestion_hint mostra solo la suggestion operativa
- duplicazione tra warning e suggestion action rimossa

Output UI consolidato project:

Da verificare:
Associazione progetto da controllare
Villa selezionato · testo letto: Villa Sierri

Suggerimenti associazione:
Possibile nuovo progetto: Villa Sierri

Output UI consolidato entity:

Da verificare:
Associazione entità da controllare
Mario selezionata · testo letto: Mario Giordano

Suggerimenti associazione:
Possibile nuova entità: Mario Giordano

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
- parser
- DB
- Supabase

Decisione:

G22 risolto a primo livello controllato.
Non serve G10A per questo caso.

Nota post INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY:

Il nodo è stato completato su runtime Retool reale.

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

- modifica / correggi / cambia in create flow venivano trattati come eventi ordinari
- modifica / correggi / cambia in edit flow potevano diventare update_event
- crea progetto test / crea entità test durante edit mode potevano essere soppressi come command effective e rientrare nel flow edit

Approccio scartato:

modificare input_analysis_result per rendere i command effettivi anche durante edit mode.

Esito approccio scartato:

- app rallentata
- nuovo linting
- command container operativo durante edit mode
- rischio creazione project/entity senza preservare correttamente lo stato edit

Rollback:

input_analysis_result è stato riportato alla base stabile.

Esito storico di Input Context Consistency, precedente al coordinatore Q2/T2:

- command_intent_state riconosce modifica / correggi / cambia come edit_generic_help
- txt_command_intent_description mostra guida generica non operativa per edit_generic_help
- il Click dell’epoca conteneva EDIT MODE COMMAND GUARD; nella Draft T3 la guardia è in `confirm_event`
- text_edit_mode_notice mostra notice contestuale se rileva un command fresco in edit mode

Comportamento finale:

Create flow:

- modifica / correggi / cambia non creano eventi
- non mostrano Sintesi evento
- non mostrano Dati evento
- non mostrano Conferma evento
- mostrano command/guida non operativa

Edit flow:

- command riconosciuti non diventano update_event
- crea progetto test / crea entità test non creano project/entity durante edit mode
- la guardia mostra il warning e interrompe il salvataggio; nella Draft T3 il coordinatore `confirm_event` esegue questo controllo
- edit_mode resta attivo
- Annulla modifica resta disponibile

Residuo UX accettato:

in edit mode, quando l’input è un command riconosciuto, Sintesi / Suggerimenti associazione / Dati evento possono restare visibili.

Decisione:

non correggere ora tramite input_analysis_result o Hidden multipli.
Il blocco funzionale è sufficiente e più stabile.

Nota documentale:

Il presente documento viene normalizzato come manifest runtime Retool reale.

Pacchetto A completato.
Pacchetto B completato.
Pacchetto C completato.
Pacchetto D completato su LOGOS_RETOOL_RUNTIME_REAL.

La normalizzazione del manifest non modifica il runtime Retool.
Serve solo a chiarire responsabilità canonica, richiami documentali e stato attuale dei residui tecnici.

------------------------------------------------
RESPONSABILITÀ CANONICA DEL DOCUMENTO
------------------------------------------------

Questo documento è il manifest runtime reale Retool as-is di LOGOS.

È fonte canonica per:

- stato runtime Retool reale
- componenti Retool effettivamente presenti
- query Retool effettivamente presenti
- helper state / transformer Retool effettivamente presenti
- wiring runtime tra componenti, query e helper
- comportamento operativo Retool as-is
- flow create evento reale
- flow edit evento reale
- flow cancel reale
- flow no-op edit reale
- flow command intent reale
- flow project/entity create reale
- flow feedback/routing reale
- flow visibility/readiness reale
- stato effettivo di input_analysis_result
- stato effettivo di preview_analysis_state
- stato effettivo di ui_visibility_mode
- stato effettivo di ui_visibility_state come residuo tecnico deprecabile / rollback
- elenco query attive / eliminate / legacy
- test runtime validati
- debiti runtime Retool residui

Questo documento NON sostituisce i documenti tecnici canonici.

Le logiche complete restano nei documenti madre:

- 01_LOGOS_Input_System per input flow, parser, normalization, Command Intent, create_suggestion_state e input_analysis_result nel contesto input.
- 02_LOGOS_Match_Engine per project_state, entity_state, matching, ambiguità, singleMatch, moreSpecificMatches e confirm guard matching.
- 03_LOGOS_Event_Lifecycle per lifecycle evento, stati NEW / WRITTEN / ERROR, edit, no-op, cancel e processing.
- 04_LOGOS_Retool_Architecture per architettura Retool, componenti, query, Hidden e wiring Retool come modello tecnico.
- 05_LOGOS_Database_Schema per schema DB LOGOS e comportamento Supabase passivo come modello documentale.
- 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning, label visuali e micro-copy.
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase reale as-is.

Regola del manifest:

LOGOS_RETOOL_RUNTIME_REAL documenta ciò che esiste realmente in Retool.

Non deve:

- ricalcolare decisioni tecniche già consolidate
- sostituire i documenti madre
- diventare roadmap
- diventare gap register
- diventare manuale DB
- anticipare refactor
- proporre modifiche runtime non eseguite

Può contenere codice e dettagli operativi se servono a ricostruire il runtime reale.

Può richiamare i documenti canonici per evitare duplicazioni interpretative,
ma non deve perdere il dettaglio Retool necessario alla ricostruzione.

------------------------------------------------
DESCRIZIONE OPERATIVA DEL SISTEMA
------------------------------------------------

Il sistema LOGOS è un Event Operating System con logica di interpretazione e UI in Retool tramite JavaScript; il database applica anche protezioni lifecycle e accesso.

Supabase conserva i dati e applica le protezioni lifecycle e accesso documentate nelle fonti madre.

Flusso attuale:

input_home → input_raw e invalidazione della revisione/consenso
→ trigger_parse_debounced: richiesta identificata per revisione, testo e contesto
→ parser, project_state, entity_state e Command Intent canonici sulla stessa richiesta
→ suggestion canonica correlata → unico publish di ui_state.analysis e mirror ui_state.parsed
→ analysis_snapshot validato → IAR, Select ordinarie, Tipo e preview
→ decisioni INACTIVE contestuali nelle Select inline, se richieste
→ button_input_confirm delega confirm_event(begin)
→ guardie/lock, no-op e command guard → preflight e verifica fingerprint/consume-once
→ Nella Draft M10/T2 il comando `save` di `m10_t2_act` copre anche apertura di Operation, riferimento e ruoli tramite `logos_t3.save_event`. Un edit invariato non scrive.
→ dopo successo: reset, refresh e feedback/routing contestuale.
La creazione Project/Entity resta un’azione separata già esistente, non un secondo salvataggio evento.

✔ allineamento save → DB verificato  
Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
✔ normalizzazione amount/unit base attiva 
✔ duration normalization base attiva  
✔ durate certe ore/minuti salvate in minuti canonici  
✔ type classification base attiva  
✔ In edit select1 riprende il tipo persistito. In creazione propone il tipo del parser oppure Evento.
✔ events.type valorizzato in insert/update  
✔ Spesa / Incasso / Tempo / Evento persistiti nel DB   
✔ preview visualmente allineata a ui_state.parsed  
✔ amount/unit/date mostrati in formato leggibile italiano  
✔ riga valore della Sintesi semanticamente allineata a Importo / Durata / Valore
✔ label Importo usata solo per euro
✔ label Durata usata per ore/minuti
✔ label Valore usata come fallback visuale
✔ update visibile in lista senza refresh pagina 
✔ Match Engine Unification First Controlled Level completato  
✔ project_state / entity_state come fonte minima matching project/entity  
✔ select_project / select_entity alimentati da singleMatch  
✔ hint ambiguità alimentati da isAmbiguous  
✔ confirm guard basata su ambiguità non risolta  
✔ priority match minimo implementato  
✔ hint match più specifici implementato  
✔ preview highlight alimentato da matches  
✔ match state live in create flow  
✔ match state live in edit flow  
✔ bug €500 label preview risolto 
✔ UX / Cleanup Micro-Batch Post Match Engine completato
✔ btn_cancel_edit implementato
✔ no-op edit guard implementato
✔ lista eventi filtrabile
✔ label creato/modificato coerente
✔ Linting / State Helper Cleanup completato
✔ edit_mode / editing_event non usano più additionalScope { value }
✔ linting edit_mode / editing_event risolti
✔ create/edit/annulla/no-op edit/edit reale rivalidati
✔ Project / Entity Create Suggestion First Controlled Level completato
✔ create_suggestion_state implementato
✔ insert_project implementato e validato
✔ insert_entity implementato e validato
✔ Project Create Suggestion — Match Present / User Override completato
✔ create_suggestion_state.requiresUserOverride implementato
✔ match presente + suggestion extension gestito senza bloccare Conferma
✔ warning G22 mostrato in Da verificare tramite preview_analysis_state
✔ Suggerimenti associazione mantenuto come area azione
✔ duplicazione tra warning e suggestion rimossa
✔ project/entity creati inline solo previa conferma utente
✔ evento non salvato automaticamente dopo creazione project/entity
✔ select_project / select_entity restano decisione finale utente
✔ UX Mobile Coherence Pass completato
✔ Home mobile rifinita
✔ Events list mobile rifinita
✔ Feedback mobile stabilizzato
✔ feedback_summary introdotto in ui_state
✔ nella Draft T3 `confirm_event` centralizza feedback e routing post-save
✔ insert reale → feedback 1800 ms → Home
✔ update reale → feedback 1800 ms → Lista eventi
✔ no-op edit → Lista eventi immediata senza update_event
✔ cancel create/input → Home
✔ cancel edit → Lista eventi
✔ Navigation dock Home / Eventi / Dashboard introdotta
✔ Dashboard presente ma disabilitata
✔ Dati evento compattati con label inline nelle select
✔ Icon add-ons Retool introdotti nei pulsanti reali
✔ font-size input/select 16px validato su Safari iOS
✔ zoom automatico Safari iOS risolto
✔ select mobile funzionanti sia in digitazione sia in dropdown   
✔ Command Intent — Create Project / Entity completato
✔ command_intent_state implementato
✔ comando generico “crea” riconosciuto
✔ create project incompleto gestito
✔ create project completo gestito
✔ create entity incompleto gestito
✔ create entity completo gestito
✔ sinonimi base create supportati: crea, aggiungi, inserisci, nuovo, nuova
✔ container_command_intent implementato
✔ input_command_project_name implementato
✔ input_command_entity_name implementato
✔ btn_command_create_project implementato e validato
✔ btn_command_create_entity implementato e validato
✔ btn_command_go_events implementato e validato
✔ comandi puri non mostrano Sintesi evento / Dati evento
✔ comandi puri non salvano eventi
✔ project/entity da command creati solo previa conferma utente
✔ insert_project / insert_entity riusati da command intent
✔ elemento già presente riconosciuto e non duplicato
✔ “crea progetto villa” validato come elemento già presente
✔ “modifica evento” gestito come guida non operativa
✔ feedback_mode introdotto in ui_state
✔ feedback project_created implementato
✔ feedback entity_created implementato
✔ feedback evento ordinario preservato
✔ evento normale non regressivo dopo Command Intent validato
✔ edit flow non regressivo dopo Command Intent validato 
✔ UI Readiness / Visibility Aggregator completato
✔ ui_visibility_mode implementato
✔ ui_visibility_state presente come residuo tecnico deprecabile / rollback
✔ trigger_parse_debounced aggiorna ui_visibility_mode
✔ window.__logos_visibility_run_id introdotto
✔ Hidden principali del flow input migrati a input_analysis_result
✔ container_input.Hidden migrato a input_analysis_result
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
✔ input_analysis_result ora fonte UI controllata per gli Hidden principali del flow input
✔ sintesi.Hidden migrato a input_analysis_result
✔ text_event_data_title / select1 / select_project / select_entity Hidden migrati a input_analysis_result
✔ container_command_intent.Hidden migrato a input_analysis_result
✔ container_association_suggestions.Hidden migrato a input_analysis_result
✔ edit mode + input vuoto stabilizzato
✔ Home idle container nascosti durante edit mode
✔ Dati evento / Sintesi / Conferma nascosti con edit input vuoto
✔ solo Annulla modifica resta visibile in edit input vuoto
✔ notice associazioni mancanti coerente con presenza reale suggerimenti
✔ ui_visibility_state resta presente come residuo tecnico deprecabile
✔ button_input_confirm payload invariato
✔ save flow evento invariato
✔ Input Analysis Result — Visibility Migration Completion completato
✔ container_input.Hidden migrato a input_analysis_result
✔ text_input_analysis_loading.Hidden migrato a input_analysis_result
✔ btn_cancel_edit.Hidden migrato a input_analysis_result
✔ btn_cancel_input_home.Hidden migrato a input_analysis_result
✔ button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
✔ canShowConfirm distinto da canConfirm
✔ button_input_confirm.Disabled allineato a isAmbiguous
✔ fallback grezzo matches.length > 1 rimosso dalla guard Disabled
✔ button_input_confirm payload invariato
✔ input_analysis_result non legge più ui_visibility_state
✔ nessun loop input_analysis_result / ui_visibility_state
✔ graph Retool verificato
✔ Linting / Retool Query Safety Pass completato
✔ linting Retool azzerati (risultato storico pre-N18; finale N18: 11 residui qualificati)
✔ typing_state eliminato
✔ handle_event_success eliminato
✔ Performance unused query risolta
✔ INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION analizzato
✔ G29 classificato come residuo UX minore accettabile / in osservazione
✔ nessuna modifica runtime definitiva mantenuta dopo G29
✔ rollback alla base stabile confermato
✔ INPUT CONTEXT CONSISTENCY completato
✔ modifica / correggi / cambia riconosciuti come edit_generic_help
✔ alias generici edit trattati come guide non operative
✔ create flow protetto da eventi impropri su modifica / correggi / cambia
✔ edit flow protetto da update_event impropri su command riconosciuti
✔ command create project/entity bloccati funzionalmente durante edit mode
✔ confirm_event include EDIT MODE COMMAND GUARD; il pulsante delega il solo begin
✔ text_edit_mode_notice contestuale su command rilevato in edit mode
✔ input_analysis_result rollbackato alla base stabile dopo test su approccio più invasivo
⚠ micro-flash container_input durante transizioni input / command / empty ancora presente come residuo non bloccante

------------------------------------------------
1. INPUT UTENTE
------------------------------------------------

Componente:

input_home

Ruolo:

- input libero
- campo visibile all’utente
- source of truth lato UX

Caratteristiche:

- non bloccante
- senza validazione formale
- accetta testo naturale
- utilizzato per create/edit

Sync:

input_home
→ input_raw

input_raw è l’adapter tecnico nascosto.

Nota post G29:

Il Change handler di input_home è stato verificato durante il nodo INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION.

Base runtime mantenuta:

const value = input_home.value || "";

// Se l’utente sta scrivendo un nuovo input,
// la lista eventi deve sparire e deve tornare visibile il flow input.
if (value.trim()) {
  ui_state.setValue({
    ...ui_state.value,
    view: "home"
  });

  container_events_list.setHidden(true);
  container_feedback.setHidden(true);
  container_home.setHidden(false);
  container_input.setHidden(false);
}

await input_raw.setValue(value);
trigger_parse_debounced.trigger();

Nota:

La Strada B con micro-latch input_shell_visible è stata testata ma non mantenuta,
perché non ha risolto il flash in modo stabile.

------------------------------------------------
2. INPUT_RAW
------------------------------------------------

Componente:

input_raw

Ruolo:

- adapter tecnico
- hidden
- derivato da input_home
- base per parsing e matching

Il valore di input_raw viene aggiornato da input_home.

Il parsing non viene più eseguito direttamente nel bottone confirm.

------------------------------------------------
3. TRIGGER_PARSE_DEBOUNCED
------------------------------------------------

Nota canonica:

Il trigger corrente correla ogni esecuzione per richiesta/revisione/testo/contesto/cataloghi, usa solo parser/matcher/Command Intent canonici e pubblica un bundle completo con mirror parsed. Scarta esiti falliti o superati. Non usa classificazione locale o visibility_run_id come barriera F. Codice completo: Input System, «q2-source-trigger-parse-debounced-query».

Per la logica completa dell’input flow, parser, Command Intent e input_analysis_result,
la fonte canonica è:

- 01_LOGOS_Input_System

Per il modello componenti/query/wiring Retool,
la fonte canonica tecnica è:

- 04_LOGOS_Retool_Architecture

Query/script:

trigger_parse_debounced

INIZIO FOTOGRAFIA STORICA DEL TRIGGER PRE-Q2 — NON APPLICABILE

Ruolo e pseudo-codice seguenti documentano il percorso sostituito. Non ripristinare runId o publisher indipendenti. Ruolo storico:

- evitare parsing per-lettera
- ridurre trigger inutili
- stabilizzare la UX
- prevenire loop reattivo critico input → parsing → UI
- aggiornare ui_visibility_mode
- distinguere visivamente empty / event / command
- evitare update stale tramite window.__logos_visibility_run_id

Codice runtime concettuale aggiornato:

// Reset micro-editor project/entity quando cambia input principale.
// Evita stati stale tra input consecutivi.
project_create_inline_open.setValue(false);
project_create_suggestion_dismissed.setValue(false);
input_new_project_name.setValue("");

entity_create_inline_open.setValue(false);
entity_create_suggestion_dismissed.setValue(false);
input_new_entity_name.setValue("");

// Classificazione locale minima SOLO per visibilità UI.
const rawText = String(input_home.value || input_raw.value || "")
  .toLowerCase()
  .normalize("NFD")
  .replace(/[\u0300-\u036f]/g, "")
  .replace(/\s+/g, " ")
  .trim();

const runId = Date.now();
window.__logos_visibility_run_id = runId;

if (!rawText) {
  ui_visibility_mode.setValue("empty");
} else {
  const isGenericCreateCommand =
    /^(crea|aggiungi|inserisci|nuovo|nuova)$/.test(rawText);

  const isCreateCommand =
    /^(crea|aggiungi|inserisci|nuovo|nuova)\s+(nuovo\s+|nuova\s+)?(progetto|entita)(\s|$)/.test(rawText);

  const isGenericEditGuideCommand =
    /^(modifica|correggi|cambia)$/.test(rawText);

  const isGuideCommand =
    isGenericEditGuideCommand ||
    /^(modifica|correggi|cambia)\s+(un\s+|uno\s+|l'|lo\s+|il\s+)?evento$/.test(rawText) ||
    /^(come\s+)?(modifico|correggo|cambio)\s+(un\s+|uno\s+|l'|lo\s+|il\s+)?evento$/.test(rawText) ||
    /^(devo\s+)?(modificare|correggere|cambiare)\s+(un\s+|uno\s+|l'|lo\s+|il\s+)?evento$/.test(rawText);

  ui_visibility_mode.setValue(
    isGenericCreateCommand || isCreateCommand || isGuideCommand
      ? "command"
      : "event"
  );
}

if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
}

window.__parseTimer = setTimeout(async () => {
  if (window.__logos_visibility_run_id !== runId) return;

  await Promise.allSettled([
    command_intent_state.trigger(),
    parse_input_controlled.trigger(),
    project_state.trigger(),
    entity_state.trigger()
  ]);

  await create_suggestion_state.trigger();
}, 350);

Comportamento:

input_raw aggiornato
→ reset micro-state creazione inline
→ calcolo rawText
→ aggiornamento ui_visibility_mode
→ salvataggio window.__logos_visibility_run_id
→ debounce
→ controllo runId valido
→ command_intent_state.trigger()
→ parse_input_controlled.trigger()
→ project_state.trigger()
→ entity_state.trigger()
→ create_suggestion_state.trigger()

Risultato:

✔ parser aggiornato  
✔ ui_state.parsed aggiornato  
✔ project_state aggiornato  
✔ entity_state aggiornato  
✔ select_project/select_entity coerenti  
✔ preview hint/highlight coerenti  
✔ confirm guard coerente  
✔ create_suggestion_state aggiornato
✔ micro-editor project/entity resettati al cambio input
✔ suggestion stale evitate tra input consecutivi
✔ command_intent_state aggiornato
✔ comandi puri riconosciuti prima del save flow evento
✔ container_command_intent può sostituire Sintesi evento / Dati evento
✔ ui_visibility_mode aggiornato
✔ empty / event / command distinti a livello visivo
✔ update stale da debounce precedenti ridotti
✔ container vuoto durante digitazione risolto
✔ flash input flow ridotto

Nota:

La classificazione locale in trigger_parse_debounced serve solo alla visibilità UI.

Non sostituisce command_intent_state.

command_intent_state resta la fonte funzionale del command intent.

Limite aggiornato:

“modifica evento” viene riconosciuto come guida command.
“modifica”, “correggi” e “cambia” sono ora riconosciuti come command guide generiche.

Non sono implementati:

- typo command recognition
- fuzzy command recognition
- alias system globale
- “modifica progetto” come command strutturale
FINE FOTOGRAFIA STORICA DEL TRIGGER PRE-Q2. Il publisher effettivo è quello del bundle correlato.

UI_STATE

State Retool:

ui_state

Struttura attuale:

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

feedback_summary:

oggetto UI temporaneo usato dal feedback mobile.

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

Ruolo:

controlla vista UI
conserva parsed data
alimenta preview
alimenta insert/update
conserva feedback post-save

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

Nota:

Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.

Il parser può proporre un tipo.
La scelta in select1 viene verificata e riportata nel tipo risolto da M06.

Il project/entity matching non è contenuto in ui_state.parsed.

Il matching project/entity è gestito da:

input_raw
→ project_state / entity_state

Le Select ordinarie usano i singleMatch di analysis_snapshot: nuove preselezioni soltanto ACTIVE, oppure FK storiche in edit. IAR risolve association.selectedId e l’eventuale candidato canonico unico INACTIVE senza selezione valida prevalente. Il coordinatore usa finalAssociationId: selectedId se non serve decisione; candidateId con Collega; null con Non collegare. Le due decisioni sono indipendenti. NULL non abilita nuove eccezioni, le FK storiche restano preservate. Non esiste ricerca manuale INACTIVE aggiuntiva.

Il coordinatore verifica richiesta, revisione, testo, tipo selezionato e readiness di `input_analysis_result.value.m06`. Da questo risultato prende raw_input, type, amount, unit ed event_date. Le FK derivano da `finalAssociationId` dopo le decisioni contestuali. [Instradamento M06](04_LOGOS_Retool_Architecture.md#instradamento-m06)
- ui_state.feedback_mode = modalità feedback temporanea
- ui_state.feedback_summary = riepilogo temporaneo feedback

Nota post Input Analysis Result:

ui_state.parsed NON contiene preview_analysis_state.
ui_state.parsed NON contiene input_analysis_result.

preview_analysis_state e input_analysis_result sono Transformer Retool read-only.

preview_analysis_state:

- alimenta hint/status/missing association della Sintesi
- non salva dati
- non costruisce payload
- non modifica DB

input_analysis_result:

- compone raw / selection / effective state
- governa parzialmente la visibilità UI dei componenti migrati
- non salva dati
- non costruisce payload insert/update
- non modifica DB
- non sostituisce parser, matching, suggestion, command, select o save flow

Regola critica:

ui_state.parsed deve restare sempre strutturato.

Non deve tornare:

parsed: null

Forma corretta:

parsed: {
  amount: null,
  unit: null,
  event_date: null
}

------------------------------------------------
UI_VISIBILITY_MODE
------------------------------------------------

Tipo:

Variable Retool

Valori supportati:

- empty
- event
- command

Ruolo:

latch UI leggero per distinguere lo stato visivo dell’input.

Significato:

empty:
input vuoto / nessun flow input attivo

event:
evento ordinario

command:
command intent / guida command

Aggiornato da:

trigger_parse_debounced

Usato da:

- ui_visibility_state
- input_analysis_result

Non è:

- parser
- matching engine
- command intent engine
- Input Analysis Model completo
- fonte business
- fonte salvabile
- fonte DB

Nota:

ui_visibility_mode può anticipare visivamente il flow command,
ma command_intent_state resta la fonte funzionale per capire se un comando è eseguibile.

------------------------------------------------
UI_VISIBILITY_STATE
------------------------------------------------

Tipo:

Transformer Retool legacy/residuo.

Ruolo storico:

aggregatore read-only di visibilità UI per il flow input.

Stato attuale post Visibility Migration Completion:

residuo tecnico deprecabile / rollback.

Non è più fonte canonica della visibility del flow input.
Non è più letto da input_analysis_result.
Non governa più gli Hidden principali migrati.

Resta nel runtime solo per prudenza tecnica,
in attesa di eventuale nodo dedicato:

CLEANUP OBSOLETE UI GUARDS / QUERY REDUCTION

Non è più letto da input_analysis_result.
Non governa più gli Hidden principali del flow input.

Motivo della non eliminazione immediata:

- conservare rollback tecnico
- evitare cleanup fuori nodo
- rinviare eliminazione a CLEANUP OBSOLETE UI GUARDS / QUERY REDUCTION

Uso attuale:

residuo tecnico / rollback.

Componenti non più governati da ui_visibility_state:

- container_input.Hidden
- text_input_analysis_loading.Hidden
- btn_cancel_edit.Hidden
- btn_cancel_input_home.Hidden
- button_input_confirm.Hidden
- sintesi.Hidden
- text_event_data_title.Hidden
- select1.Hidden
- select_project.Hidden
- select_entity.Hidden
- container_command_intent.Hidden
- container_association_suggestions.Hidden

Componenti non governati perché routing principale app:

- container_home.Hidden
- container_feedback.Hidden
- container_events_list.Hidden
- list_events

Regole:

- non salva dati
- non modifica DB
- non modifica parser
- non modifica matching
- non modifica command_intent_state
- non modifica create_suggestion_state
- non modifica preview content
- non costruisce payload
- non sostituisce Input Analysis Model completo
- è deprecabile ma non eliminato
- non deve leggere input_analysis_result
- non introdurre dipendenze circolari tra helper visibility/readiness

------------------------------------------------
PREVIEW_ANALYSIS_STATE
------------------------------------------------

**Contratto N21/UX.** Il transformer compone l’avviso INACTIVE/NULL e gli elenchi di alternative con disponibilità, al massimo cinque voci visualizzate e conteggio residuo. Legge gli UUID delle Select e la FK in `editing_event` per riconoscere lo storico conservato. `sintesi.value` rende i testi con escaping e applica i colori ai segmenti di testo. I blocchi originari e la visibilità canonica rimangono quelli precedenti. Le formule G22 che seguono sono fotografie pre-N21, salvo riferimenti espliciti al contratto N19/N21.

Tipo:

Transformer Retool read-only

Ruolo:

fonte specializzata per hint/status/missing association della Sintesi.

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

Uso:

- alimenta la Sintesi per card “Da verificare”
- alimenta status/hint/warning
- viene letto da input_analysis_result

Regole:

- non salva dati
- non modifica parser
- non modifica matching
- non modifica command_intent_state
- non modifica create_suggestion_state
- non modifica save flow
- non modifica DB
- non rende la Sintesi una view pura

Nota post G22:

STORICO PRE-N19: la descrizione G22 seguente conserva formulazioni, formule ed esiti originari. Per guardia e avviso correnti vale il contratto N19 di 06_LOGOS_View_Preview_System.md v17.

preview_analysis_state legge anche create_suggestion_state per rilevare casi di match presente + suggestion extension.

Fonti lette:

- create_suggestion_state.data.project.requiresUserOverride
- create_suggestion_state.data.entity.requiresUserOverride

Quando requiresUserOverride = true, genera warning mirati non bloccanti:

Project:
Associazione progetto da controllare
[baseName] selezionato · testo letto: [candidateName]

Entity:
Associazione entità da controllare
[baseName] selezionata · testo letto: [candidateName]

Questi warning:

- non bloccano Conferma
- non modificano select_project / select_entity
- non modificano button_input_confirm.Disabled
- non modificano payload
- non modificano save flow
- non modificano DB

------------------------------------------------
INPUT_ANALYSIS_RESULT
------------------------------------------------

Nota canonica:

Questo documento documenta input_analysis_result come runtime Retool reale as-is.

Per la responsabilità canonica completa del layer input_analysis_result nel contesto input,
la fonte madre è:

- 01_LOGOS_Input_System

Per il wiring Retool dei componenti Hidden migrati,
la fonte madre tecnica è:

- 04_LOGOS_Retool_Architecture

Regola:

input_analysis_result governa gli Hidden principali del flow input,
ma non costruisce payload, non sostituisce parser, non sostituisce matching,
non sostituisce Command Intent e non sostituisce create_suggestion_state.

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

Componenti già migrati:

- sintesi.Hidden
- text_event_data_title.Hidden
- select1.Hidden
- select_project.Hidden
- select_entity.Hidden
- container_command_intent.Hidden
- container_association_suggestions.Hidden
- container_input.Hidden
- text_input_analysis_loading.Hidden
- btn_cancel_edit.Hidden
- btn_cancel_input_home.Hidden
- button_input_confirm.Hidden

Nota post INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION:

container_input.Hidden resta governato da:

{{ !input_analysis_result.value?.mode?.effectiveIsInputFlow }}

Durante G29 sono stati testati:

- Hidden di container_input
- Hidden dei figli principali
- layout/stile di container_input
- container_home
- wrapper
- micro-latch input_shell_visible

Nessun tentativo ha eliminato stabilmente il micro-flash/riga container_input durante transizioni input / command / empty.

Esito:

- nessuna modifica definitiva mantenuta
- input_analysis_result invariato
- command_intent_state invariato
- preview_analysis_state invariato
- button_input_confirm invariato
- payload invariato
- save flow invariato
- DB invariato

Classificazione runtime:

residuo UX minore accettabile / in osservazione.

Componenti / logiche non migrate intenzionalmente:

- button_input_confirm.Disabled, che resta guard funzionale separata anche dopo G33
- button_input_confirm payload
- insert_event / update_event
- save readiness completa
- container_home.Hidden
- container_feedback.Hidden
- container_events_list.Hidden

Nota post G33:

button_input_confirm.Disabled non è stato migrato dentro input_analysis_result.
È stato solo allineato localmente alla fonte interpretata isAmbiguous di project_state/entity_state.

Nota post Input Context Consistency:

Durante il nodo INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
è stato testato un approccio più invasivo su input_analysis_result.

Obiettivo del test:

fare in modo che command riconosciuti durante edit mode diventassero command flow effettivo.

Esito:

- approccio respinto
- app rallentata
- nuovo linting
- command container diventato operativo durante edit mode
- rischio creazione project/entity senza preservare correttamente lo stato edit

Decisione finale:

input_analysis_result è stato rollbackato alla base stabile.

La protezione runtime finale non avviene tramite cambio effectiveFlowType o Hidden multipli,
ma tramite:

- command_intent_state per riconoscere alias generici
- `confirm_event` per bloccare qualsiasi mutazione del flusso evento se in edit rileva un comando fresco
- text_edit_mode_notice per guidance contestuale

Regola:

non modificare input_analysis_result per questo caso fuori da nodo dedicato.

Nota:

container_home / feedback / events_list restano correttamente su ui_state.view
perché appartengono al routing principale dell’app,
non alla visibility interna del flow input.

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
- button_input_confirm payload resta invariato

Regola anti-loop:

input_analysis_result non legge più ui_visibility_state.
ui_visibility_state non deve leggere input_analysis_result.
Non introdurre dipendenze circolari tra helper visibility/readiness.

------------------------------------------------
HELPER EDIT STATE — RUNTIME
------------------------------------------------

Helper Retool:

- edit_mode
- editing_event

Ruolo:

edit_mode:

- distingue create flow da edit flow
- abilita btn_cancel_edit
- delega a `confirm_event` il salvataggio del NEW mediante il comando `save`

editing_event:

- conserva l’evento NEW attualmente in modifica
- permette il confronto no-op con i dati originali
- viene azzerato quando il flow edit termina

Dopo Linting / State Helper Cleanup,
questi helper non usano più:

additionalScope: { value }

Pattern runtime attuale:

- il chiamante scrive una chiave tecnica temporanea su window
- l’helper legge la chiave
- l’helper cancella la chiave dopo la lettura
- l’helper ritorna il valore controllato

Chiavi tecniche:

- window.__logos_edit_mode_value
- window.__logos_editing_event_value

---

EDIT_MODE — codice runtime:

```js
const key = "__logos_edit_mode_value";

if (!Object.prototype.hasOwnProperty.call(window, key)) {
  return false;
}

const nextValue = window[key];

delete window[key];

return Boolean(nextValue);
```

PRE-PROCESSING

Normalizzazione runtime interna al parser:

lowercase
trim
compressione spazi
riconoscimento unità compatte
riconoscimento simboli
selezione amount per prossimità alla unità

Esempio:

const clean = text.toLowerCase().replace(/\s+/g, " ").trim();

Questa normalizzazione:

✔ non modifica input_home
✔ non modifica raw_input
✔ non modifica direttamente DB
✔ il parser produce il risultato canonico correlato; il trigger pubblica il bundle e il mirror compatibile parsed

------------------------------------------------
HELPER VISIBILITY STATE — RUNTIME
------------------------------------------------

Helper Retool:

- ui_visibility_mode
- ui_visibility_state
- preview_analysis_state
- input_analysis_result

Ruolo:

coordinare la visibilità del flow input senza modificare dati salvabili.

Pattern:

input_home / input_raw
→ trigger_parse_debounced
→ ui_visibility_mode
→ preview_analysis_state
→ input_analysis_result
→ Hidden principali del flow input

ui_visibility_state
→ residuo tecnico deprecabile / rollback

Risultato:

✔ Hidden principali del flow input migrati a input_analysis_result
✔ flow event / command più stabile
✔ container_input più stabile
✔ container vuoto durante digitazione risolto
✔ bottom bar flash risolto tramite micro-fix dedicato
✔ edit mode più chiaro con notice dedicata

Nota post G29:

Il container vuoto “storico” durante digitazione era stato ridotto/risolto nei nodi precedenti.

Resta però un micro-flash/riga container_input durante specifiche transizioni input / command / empty.

Questo residuo è stato analizzato nel nodo INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION e classificato come:

RESIDUO UX MINORE ACCETTABILE / IN OSSERVAZIONE

Non è bloccante.
Non genera errori console.
Non modifica dati.
Non impatta parser, matching, payload, save flow o DB.

Nota:

ui_visibility_state è UI/readiness strutturale residua.

input_analysis_result è layer compositivo read-only e fonte UI controllata per gli Hidden principali del flow input.

Nessuno dei due è fonte dati salvabile.

Nessuno dei due sostituisce command_intent_state, parser, matching, suggestion, select o save flow.

Nota post Visibility Migration Completion:

ui_visibility_state non è più letto da input_analysis_result
e non governa più gli Hidden principali migrati.

input_analysis_result espone canShowConfirm per la visibilità del bottone Conferma.

button_input_confirm.Disabled e payload restano separati.

PARSING CONTROLLED + NORMALIZATION BASE + DURATION NORMALIZATION

Nota canonica:

Il dettaglio logico completo di parser, normalization base,
duration normalization e type classification nel contesto input
è documentato in:

- 01_LOGOS_Input_System

Questo manifest conserva il runtime reale Retool e gli esempi validati,
senza sostituire il documento madre.

Query/script:

**Versione storica.** La proprietà attiva nella Draft è nel [registro M06](#proprieta-m06).

parse_input_controlled

Output:

{
  amount,
  unit,
  event_date
}

Per le durate certe:

amount = totale minuti
unit = "minuti"

Esempio:

2h30 rendering
→ amount 150
→ unit minuti

Utilizzato da:

pubblicazione correlata del trigger; il vecchio success handler indipendente è dismesso
analysis_snapshot.parsed (mirror compatibile ui_state.parsed)
preview
confirm_event (invocato dal solo Click normale)
m10_t2_act per la mutazione Event, con riscontro T2

Non più duplicato in:

button_input_confirm

Nota Type Classification Base:

parse_input_controlled non classifica direttamente Spesa/Incasso/Eventi.

Tuttavia il suo output unit viene usato da select1:

parsed.unit = "minuti"
→ select1 = Tempo

6.1 SUCCESS HANDLER STORICO parse_input_controlled — DISMESSO

Il parser finale ha template.events=[]; restituisce un risultato con identità della richiesta. Pubblica soltanto trigger_parse_debounced dopo la correlazione dell’intero bundle. INIZIO ESTRATTO STORICO NON APPLICABILE:

Codice della fotografia precedente (non runtime Q2):

const parsed = parse_input_controlled.data || {};

ui_state.setValue({
  ...ui_state.value,
  parsed: {
    amount: parsed.amount ?? null,
    unit: parsed.unit ?? null,
    event_date: parsed.event_date ?? null
  }
});

Risultato:

✔ ui_state.parsed sempre strutturato
✔ nessun undefined
✔ fonte unica per save/edit
✔ riduzione drift tra preview e DB
FINE ESTRATTO STORICO. Fonte dei consumer Q2: analysis_snapshot.parsed; mirror compatibile ui_state.parsed nello stesso publish.

6.2 UNIT NORMALIZATION

Unità supportate:

EURO:

€
euro
eur
€20
20€
€ 20
20 euro

Output:

euro

TEMPO — ORE / MINUTI:

ora
ore
h
min
minuto
minuti

Formati supportati:

1 ora
1ora
2 ore
2ore
2h
h2
2 h
1,5 ore
1.5 ore
1,5h
1.5h
30 min
30min
30 minuti
30minuti
min30
1 ora e 15 minuti
1 ora 15 minuti
2 ore e 30 minuti
2 ore 30
2h30
2 h 30

Output canonico:

minuti

Regola:

tutte le durate certe ore/minuti vengono convertite in minuti.

Esempi:

1 ora → amount 60, unit minuti
2 ore → amount 120, unit minuti
1,5 ore → amount 90, unit minuti
18min → amount 18, unit minuti
1 ora e 15 minuti → amount 75, unit minuti
2h30 → amount 150, unit minuti
A fine testo, `2 ore 30` e `2 h 30` indicano 150 minuti. Se segue un termine come in `2 ore 30 rendering`, la cifra potrebbe essere un conteggio. R08 chiede di chiarire. Usare `2h30 rendering` o `2h 30 minuti al rendering`.

6.3 AMOUNT NORMALIZATION

Amount viene salvato come numero JavaScript / numeric DB,
non come stringa localizzata.

Regole supportate:

458,78 → 458.78
1,5 → 1.5
1.5 → 1.5
1.500 → 1500
1.500,50 → 1500.5
1500 → 1500

Funzione runtime:

function normalizeNumberValue(value) {
  if (value === null || value === undefined || value === "") {
    return null;
  }

  const raw = String(value).trim();

  // Formato italiano con migliaia + decimali:
  // 1.500,50 → 1500.50
  if (/^\d{1,3}(\.\d{3})+,\d+$/.test(raw)) {
    return Number(raw.replace(/\./g, "").replace(",", "."));
  }

  // Formato italiano con separatore migliaia:
  // 1.500 → 1500
  if (/^\d{1,3}(\.\d{3})+$/.test(raw)) {
    return Number(raw.replace(/\./g, ""));
  }

  // Formato con virgola decimale:
  // 458,78 → 458.78
  // 1,5 → 1.5
  if (/^\d+,\d+$/.test(raw)) {
    return Number(raw.replace(",", "."));
  }

  // Formato con punto decimale compatibile:
  // 1.5 → 1.5
  if (/^\d+\.\d+$/.test(raw)) {
    return Number(raw);
  }

  // Intero semplice:
  // 1500 → 1500
  if (/^\d+$/.test(raw)) {
    return Number(raw);
  }

  return null;
}

Regex numeri:

const numbers = cleanForParsing.match(/\d{1,3}(?:\.\d{3})+(?:,\d+)?|\d+(?:[.,]\d+)?/g);

6.4 REGOLA NUMERI SENZA UNITÀ

Regola runtime:

Se non esiste unità riconosciuta:

amount = null;

Esempi:

villa 2 → amount null
villa 2 mario → amount null
cliente 2026 → amount null

Motivo:

evitare interpretazione errata di numeri semantici
preservare raw_input
evitare quantità false nel DB

6.5 DATE PARSING

In creazione la data civile segue Europe/Rome. `6/4/26` indica il 6 aprile 2026. Per `4 aprile` si propone l’anno corrente e si segnala l’inferenza. Ieri, oggi e domani sono relativi al giorno locale. `senza data` indica NULL. In assenza di indicazioni si propone oggi soltanto per un nuovo Event. Più date, `6/4` e `4 aprile 26` richiedono chiarimento. In modifica la data invariata resta quella salvata.

6.6 GESTIONE ORARI

Formati:

HH:MM

Comportamento:

✔ ignorati come amount
✔ non considerati unit
✔ mantenuti nel raw_input

Esempio:

15:30 test → amount null, unit null

6.7 DURATION NORMALIZATION BASE

Stato:

✔ implementata

Decisione runtime:

- unità canonica tempo = minuti
- amount = totale minuti
- unit = "minuti"
- raw_input preservato
- nessuna modifica DB
- nessun payload duration
- nessun campo duration_minutes

Casi supportati:

18 minuti → amount 18, unit minuti
18min → amount 18, unit minuti
min30 → amount 30, unit minuti
1 ora → amount 60, unit minuti
1ora → amount 60, unit minuti
2 ore → amount 120, unit minuti
2h → amount 120, unit minuti
h2 → amount 120, unit minuti
1,5 ore → amount 90, unit minuti
1.5 ore → amount 90, unit minuti
1 ora e 15 minuti → amount 75, unit minuti
1 ora 15 minuti → amount 75, unit minuti
2 ore e 30 minuti → amount 150, unit minuti
2 ore 30 a fine testo → 150 minuti
2h30 → amount 150, unit minuti
2 h 30 a fine testo → 150 minuti
90 minuti → amount 90, unit minuti

Casi non convertiti automaticamente:

2 giorni rendering
1 settimana lavoro
giornata
mezza giornata
due ore
un paio d’ore

Motivo:

giorni/settimane e forme colloquiali introducono ambiguità operativa.

Comportamento:

2 giorni rendering
→ amount null
→ unit null
→ raw_input preservato
→ preview mostra hint durata ambigua

In R08 «2h e mezza» indica 150 minuti. Per un nuovo testo o una modifica del testo, giorni e settimane non determinano un totale in minuti. Se il parser rileva una durata irrisolta, la conferma richiede chiarimenti prima dell’invio.

6.8 LIMITI PARSING / NORMALIZATION

Non implementato:

giorni/settimane come conversione automatica
giornata / mezza giornata
parole numeriche tipo “due ore”
forme colloquiali tipo “un paio d’ore”
type classification avanzata
spesa/incasso avanzati
amount firmato
direction field
parole chiave economiche estese
retro-normalizzazione storico

------------------------------------------------
MATCHING — FIRST CONTROLLED LEVEL
------------------------------------------------

Nota canonica:

La logica completa del Match Engine project/entity è documentata in:

- 02_LOGOS_Match_Engine

Questo manifest conserva il runtime reale Retool di project_state,
entity_state, select_project, select_entity e consumatori runtime,
senza sostituire il documento madre.

Eseguito in:

project_state
entity_state

Derivato da:

input_raw
projects_list.data
entities_list.data

Consumatori:

select_project
select_entity
sintesi / preview
button_input_confirm.disabled

---

OUTPUT STANDARD project_state / entity_state:

**Fotografia pre-N21.** I campi base sotto restano validi. Le query B1 aggiungono `plausibleAlternatives` e `hasPlausibleAlternatives`; solo Project riceve poi `prefixAlternatives` in UX. Per regole e output effettivi vedere [Match Engine](02_LOGOS_Match_Engine.md#match-con-varianti-e-prefissi).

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

In nuova associazione il default ordinario restituisce l’UUID del `singleMatch` solo se ACTIVE. I record INACTIVE e NULL restano visibili nel repertorio. In edit il default restituisce la FK storica e il mapping Disabled conserva l’eccezione per quello stesso UUID. `confirm_event` risolve le FK finali dalla proiezione corrente, dalle Select ordinarie e dalle eventuali decisioni inline INACTIVE. Il data/value mapping delle Select ordinarie resta quello documentato.

---

COMPORTAMENTO:

match univoco in nuovo evento:
→ singleMatch valorizzato
→ Select preselezionata se ACTIVE
→ candidato canonico univoco INACTIVE, senza selezione ACTIVE valida o FK storica invariata: Collega/Non collegare richiesto per il livello interessato
→ NULL legacy riconoscibile a fini informativi, con Select vuota e senza decisione inline. Restano applicabili le altre guardie.

match ambiguo non risolto:
→ isAmbiguous = true
→ select vuota
→ hint rosso
→ conferma disabilitata

match ambiguo risolto manualmente:
→ Select valorizzata dall’utente
→ guardia di ambiguità superata. Restano la readiness e i controlli del coordinatore.

nessun match:
→ Select vuota
→ nessun hint ambiguità
→ la sola assenza di una FK non blocca la conferma

match presente + suggestion extension:
→ G22 gestisce l’override esplicito della proposta, separato dal salvataggio dell’evento
→ il `singleMatch` alimenta la preselezione soltanto secondo le regole ordinarie sopra. Il warning mirato e l’azione di creazione restano nel flusso suggestion.

Il Click di `button_input_confirm` delega a `confirm_event`. Il coordinatore verifica contesto, scelte correnti e guardie, inclusa quella dei comandi in edit, prima di preparare la richiesta. [Ciclo di salvataggio](03_LOGOS_Event_Lifecycle.md#salvataggio-event-con-partecipazioni)

---

RISOLTO A PRIMO LIVELLO:

✔ logiche select non ricalcolano matching  
✔ preview non usa detection locale come fonte decisionale  
✔ hint ambiguità da isAmbiguous  
✔ guardia di ambiguità non risolta nel flusso ordinario  
✔ match state live in create flow  
✔ match state live in edit flow  
✔ priority match minimo implementato  
✔ bug €500 preview risolto  

---

NON IMPLEMENTATO:

- fuzzy matching
- alias system
- uso delle gerarchie Project/Entity nel matcher. L’Editor Anagrafiche usa le gerarchie stabili del perimetro M05/T1.
- deduplicazione
- ranking avanzato
- match engine separato come modulo autonomo

Nota post Input Analysis Result:

input_analysis_result legge project_state / entity_state,
ma non sostituisce il matching.

project_state / entity_state restano fonte minima matching.
input_analysis_result compone raw / selection / effective usability.

Nota post G22:

Il warning G22 non deriva dal solo hasMoreSpecificMatches.

hasMoreSpecificMatches resta segnale disponibile nel Match Engine,
ma non indica necessariamente che l’input corrente stia chiedendo una nuova associazione.

Per i casi G22 il segnale runtime corretto è:

- create_suggestion_state.data.project.requiresUserOverride
- create_suggestion_state.data.entity.requiresUserOverride

------------------------------------------------
PROJECT_STATE — RUNTIME
------------------------------------------------

Ruolo:

fonte minima del matching project.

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
- moreSpecificMatches resta segnale interno/informativo
- il caso G22 match presente + suggestion extension non viene più segnalato tramite warning generico da moreSpecificMatches
- il warning G22 deriva da create_suggestion_state.requiresUserOverride

Nota:

project_state non salva dati.
project_id viene salvato solo tramite select_project.value.

------------------------------------------------
ENTITY_STATE — RUNTIME
------------------------------------------------

Ruolo:

fonte minima del matching entity.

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
- match più specifici segnalati come hint informativo

Nota:

entity_state non salva dati.
entity_id viene salvato solo tramite select_entity.value.

------------------------------------------------
SELECT_PROJECT — DEFAULT VALUE
------------------------------------------------

Logica runtime:

select_project legge analysis_snapshot.value?.project?.singleMatch per il default ordinario; nuove preselezioni solo ACTIVE, in edit FK storica.

Comportamento:

- se singleMatch esiste → ritorna singleMatch.id
- altrimenti → null

Risultato:

select_project non ricalcola più matching.

------------------------------------------------
SELECT_ENTITY — DEFAULT VALUE
------------------------------------------------

Logica runtime:

select_entity legge analysis_snapshot.value?.entity?.singleMatch per il default ordinario; nuove preselezioni solo ACTIVE, in edit FK storica.

Comportamento:

- se singleMatch esiste → ritorna singleMatch.id
- altrimenti → null

Risultato:

select_entity non ricalcola più matching.

------------------------------------------------
PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
------------------------------------------------

Eseguito tramite:

create_suggestion_state

Consumatori:

- container_association_suggestions
- btn_open_project_create
- btn_open_entity_create
- input_new_project_name
- input_new_entity_name
- btn_create_project_inline
- btn_create_entity_inline
- bottone Ignora globale
- btn_cancel_project_inline
- btn_cancel_entity_create

Input usati nel flow Q2: analysis_request contiene testo/cataloghi/selezioni catturati e i risultati correlati dei matcher. L’adapter li passa ai parametri locali del corpo canonico create_suggestion_state; il trigger verifica il requestId prima della pubblicazione. L’helper UI create_suggestion_hint legge invece create_suggestion_state.data con i filtri association IAR: non confonderlo con preview_analysis_state/renderer, che consumano il bundle.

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
- project/entity ambigui non permettono nuova creazione
- una sola creazione guidata aperta alla volta
- raw_input resta invariato

Nota post G22:

create_suggestion_state espone requiresUserOverride quando:

- esiste un singleMatch già selezionabile
- l’input contiene una candidate più specifica non ancora presente
- la candidate è una extension del match base
- non esiste ambiguità reale

requiresUserOverride:

- non salva dati
- non crea project/entity
- non modifica select_project / select_entity
- non disabilita Conferma
- non modifica button_input_confirm
- non modifica payload
- non modifica save flow

Serve solo a permettere alla UI di segnalare un controllo decisionale mirato.

Nota post Input Analysis Result:

container_association_suggestions.Hidden ora legge input_analysis_result.readiness.canShowAssociationSuggestions.

La migrazione visibility completata non modifica create_suggestion_state.

create_suggestion_state resta fonte del contenuto operativo.
input_analysis_result decide solo se il container può essere mostrato.

Il contenuto operativo del container resta però governato da create_suggestion_state.

Regola:

missing association notice
≠
suggestion operativa

input_analysis_result può governare la visibilità del container,
ma non deve inventare contenuti se create_suggestion_state non li produce.

Il container non deve apparire vuoto.

PROJECT CREATE FLOW:

1. utente apre Crea progetto; il Nome può essere precompilato dalla suggestion
2. utente conferma Nome e sceglie una Tipologia valida nel Select inline
3. btn_create_project_inline chiama page1.create_anagrafica con anagKind, anagName e anagType
4. la procedura valida input e snapshot completo, blocca omonimie e verifica la rappresentazione della POST insert_project con status ACTIVE
5. se la creazione è confermata, il form viene chiuso e Nome/Tipologia azzerati anche se il refresh fallisce
6. soltanto con refresh coerente project_state viene ricalcolato prima di assegnare il nuovo UUID a select_project
7. create_suggestion_state viene ricalcolato e il feedback distingue CREATED da CREATED_REFRESH_FAILED
8. evento NON salvato automaticamente; refresh fallito non autorizza una nuova POST

Per guardie, ordine esatto e rami di errore vedere il contratto N18 in apertura di Architecture.

PROJECT MATCH PRESENT / USER OVERRIDE — G22:

STORICO PRE-N19: caso ed output G22 originari conservati. Il nome selezionato e le guardie correnti sono definiti nella madre 06_LOGOS_View_Preview_System.md v17, contratto N19.

Caso guida:

20 euro villa sierri
→ project_state.singleMatch = Villa
→ create_suggestion_state.project.candidateName = Villa Sierri
→ create_suggestion_state.project.baseName = Villa
→ create_suggestion_state.project.requiresUserOverride = true

Comportamento:

- select_project resta valorizzata su Villa
- Conferma evento resta attiva
- Da verificare mostra:
  Associazione progetto da controllare
  Villa selezionato · testo letto: Villa Sierri
- Suggerimenti associazione mostra:
  Possibile nuovo progetto: Villa Sierri

La suggestion ignorata non blocca il salvataggio.

ENTITY CREATE FLOW:

1. utente apre Crea entità; il Nome può essere precompilato dalla suggestion
2. utente conferma Nome e sceglie una Tipologia valida nel Select inline
3. btn_create_entity_inline chiama page1.create_anagrafica con anagKind, anagName e anagType
4. la procedura valida input e snapshot completo, blocca omonimie e verifica la rappresentazione della POST insert_entity con status ACTIVE
5. se la creazione è confermata, il form viene chiuso e Nome/Tipologia azzerati anche se il refresh fallisce
6. soltanto con refresh coerente viene assegnato il nuovo UUID a select_entity; entity_state non è richiamato esplicitamente
7. create_suggestion_state viene ricalcolato e il feedback distingue CREATED da CREATED_REFRESH_FAILED
8. evento NON salvato automaticamente; refresh fallito non autorizza una nuova POST

Per guardie, ordine esatto e rami di errore vedere il contratto N18 in apertura di Architecture.

ENTITY MATCH PRESENT / USER OVERRIDE — G22:

STORICO PRE-N19: caso ed output G22 originari conservati. Il nome selezionato e le guardie correnti sono definiti nella madre 06_LOGOS_View_Preview_System.md v17, contratto N19.

Caso guida:

20 euro mario giordano
→ entity_state.singleMatch = Mario
→ create_suggestion_state.entity.candidateName = Mario Giordano
→ create_suggestion_state.entity.baseName = Mario
→ create_suggestion_state.entity.requiresUserOverride = true

Comportamento:

- select_entity resta valorizzata su Mario
- Conferma evento resta attiva
- Da verificare mostra:
  Associazione entità da controllare
  Mario selezionata · testo letto: Mario Giordano
- Suggerimenti associazione mostra:
  Possibile nuova entità: Mario Giordano

La suggestion ignorata non blocca il salvataggio.

ENTITY AUTOFILL CONTROLLED MINIMAL:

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

IGNORE GLOBALE:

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

DUPLICATE GUARD:

In N18 il Disabled dei quattro Crea verifica Nome, Tipologia, stato di esecuzione e guardie del percorso; la protezione dalle omonimie prima della POST appartiene a page1.create_anagrafica, mediante snapshot qualificato, non alla sola lista UI. La precedente descrizione del Disabled come controllo sufficiente sui nomi di projects_list/entities_list era riferita alla baseline pre-N18. Il preflight blocca il duplicato normalizzato, ma non rende atomica la concorrenza fra creatori. Dettagli, codici e limiti nel contratto N18 di Architecture.

------------------------------------------------
COMMAND INTENT — CREATE PROJECT / ENTITY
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
- targetType
- candidateName
- existingId
- needsCompletion
- canExecute
- guideMessage
- rawInput

Nota post Input Context Consistency:

commandType include ora anche:

- edit_generic_help

Usato per:

- modifica
- correggi
- cambia

Questi alias sono guide generiche non operative.
Non salvano eventi.
Non aprono edit flow automatico.
Non modificano record.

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
- select_project / select_entity restano decisione finale per eventi ordinari
- input_analysis_result distingue command raw da command effective
- in edit mode il command intent viene soppresso a livello effective
- container_command_intent.Hidden ora legge input_analysis_result.readiness.canShowCommandContainer
- modifica / correggi / cambia sono command guide non operative
- questi alias non salvano eventi
- questi alias non aprono edit flow automatico
- durante edit mode, command riconosciuti non devono diventare update_event
- durante edit mode, command create project/entity non devono creare project/entity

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

Input generici post Input Context Consistency:

modifica
correggi
cambia

Comportamento input generici:

- riconosciuti come edit_generic_help
- mostrano guida generica non operativa in create flow
- non salvano eventi
- non aprono edit flow automatico
- non modificano record

Comportamento:

- mostra guida con step
- mostra btn_command_go_events
- non modifica record
- non apre edit flow automatico
- non salva eventi

Nota post Input Analysis Result:

In edit mode:

- command_intent_state può riconoscere raw command
- input_analysis_result imposta command effective false
- effectiveFlowType resta edit
- container_command_intent resta nascosto
- l’utente resta nel flow modifica evento

Comportamento in edit mode nella Draft T3

- lo snapshot correlato contiene il risultato di Command Intent per l’input corrente
- input_analysis_result resta alla base stabile e mantiene edit mode prevalente
- container_command_intent resta nascosto
- l’utente resta nel flow modifica evento
- text_edit_mode_notice mostra guidance contestuale se il command è riconosciuto
- il Click di `button_input_confirm` delega `begin`; `confirm_event` blocca la conferma quando il comando dello snapshot corrente corrisponde all’input normalizzato

Residuo UX accettato:

Sintesi / Suggerimenti associazione / Dati evento possono restare visibili anche quando in edit mode viene rilevato un command.

Il residuo è accettato perché le guardie del flusso bloccano le mutazioni improprie.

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
- non crea eventi

btn_command_create_entity:

- ricava il Nome normalizzato da candidateName oppure input_command_entity_name e richiede canExecute === true
- usa select_command_entity_type e chiama page1.create_anagrafica con additionalScope anagKind/anagName/anagType
- la procedura comune esegue preflight, insert_entity, verifica riga e refresh; un esito non confermato ferma il percorso
- a creazione confermata resetta input command/suggestion, tutti i quattro Select Tipologia, input principali e Select evento; non precompila il vecchio input_new_entity_name come passaggio alla POST
- prepara feedback_mode = entity_created e feedback_summary prima di mostrare il container; micro-tick 0 e ritorno Home dopo 1800 ms
- con refresh fallito il cleanup e il routing restano eseguiti, ma il testo segnala l'elenco da ricaricare; nessun evento salvato
- sequenza e differenze esatte nel contratto N18 in apertura di Architecture
- non crea eventi

btn_command_go_events:

- resetta input command
- refresh events_new
- apre container_events_list
- non modifica eventi
- non crea eventi

Regola edit mode post Input Context Consistency:

btn_command_create_project e btn_command_create_entity non devono essere usati come azioni operative durante edit mode.

Nel risultato finale del nodo, input_analysis_result resta rollbackato alla base stabile.
Quindi in edit mode il container command non diventa operativo.

Se l’utente scrive un command riconosciuto durante edit mode e preme Conferma evento,
`button_input_confirm` delega `begin`. `confirm_event` applica EDIT MODE COMMAND GUARD prima del no-op e dei rami di scrittura.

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

**Versione storica.** La proprietà attiva nella Draft è nel [registro M06](#proprieta-m06).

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

analysis_snapshot.parsed.unit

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

euro + keyword controllate di uscita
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

PREVIEW / SINTESI

Nota canonica:

Il comportamento visuale e semantico completo della Sintesi / Preview
è documentato in:

- 06_LOGOS_View_Preview_System

Questo manifest conserva le fonti runtime Retool lette dalla Sintesi,
gli helper coinvolti e i test validati,
senza sostituire il documento madre della preview.

Costruita da:

input_raw
analysis_snapshot.parsed
select_project
select_entity
analysis_snapshot.project
analysis_snapshot.entity
select1
liste projects/entities
preview_analysis_state
input_analysis_result per associazioni/readiness e Select inline per rappresentare decisioni contestuali
ui_visibility_state resta residuo fisico, non input del contenuto corrente della Sintesi

Nota Command Intent:

La preview non rappresenta comandi puri come eventi.

Per input come:

- crea
- crea progetto Villa Nuova
- crea entità Patrizio
- modifica evento

la Sintesi evento deve essere nascosta
e deve essere mostrato container_command_intent.

Dopo Input Analysis Result Controlled UI Consumption,
questa visibilità è governata tramite:

input_analysis_result.readiness.canShowEventPreview
input_analysis_result.readiness.canShowCommandContainer

Nota:

select1 alimenta il type visuale e il payload di salvataggio.
La preview può mostrare/supportare il type,
ma non salva direttamente il dato.

MAIN:

event_date + amount + unit + label

META:

project + entity

HINT:

hint/status da preview_analysis_state
warning G22 da create_suggestion_state.requiresUserOverride
suggerimenti matching per ambiguità reali
suggerimenti tipo
hint durata ambigua

Caratteristiche:

✔ non modifica input
✔ non blocca
✔ non modifica DB
✔ visualizza i dati principali parsati
✔ supporta create/edit
Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
✔ visualizza amount/unit in formato italiano
✔ visualizza durata normalizzata in forma umana
✔ mostra label valore semantica: Importo per euro, Durata per ore/minuti, Valore come fallback
✔ usa icona valore dinamica: € per euro, ⏱️ per durata, 🔢 per fallback
✔ mostra hint “Normalizzato: X minuti”
✔ mostra hint durata ambigua per giorni/settimane
✔ separa correttamente data e descrizione
✔ applica label cleaning sui casi già normalizzati
✔ highlight locale reso unit-safe

Limiti:

⚠ contiene logiche di trasformazione
⚠ contiene label cleaning
✔ hint/status principali separati a primo livello in preview_analysis_state
✔ warning G22 “Associazione progetto/entità da controllare” alimentato da preview_analysis_state
✔ warning generico moreSpecificMatches non usato come segnale principale nei casi G22
⚠ contiene ancora rendering HTML, label cleaning e micro-copy finale
⚠ utilizza fonti multiple
⚠ non è view pura
✔ matching project/entity letto da project_state/entity_state
✔ hint ambiguità matching alimentati da isAmbiguous
✔ highlight alimentato da matches
✔ detection locale preview non più fonte decisionale matching
⚠ preview resta layer ibrido
⚠ hint duration/type ancora embedded nella preview
⚠ “Da verificare” resta interno alla Sintesi
✔ rendering progressivo input evento normale ridotto tramite UI Readiness
⚠ micro-flash feedback project/entity ancora presente
✔ “modifica”, “correggi”, “cambia” riconosciuti come guide generiche non operative
⚠ in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili anche quando l’input è command riconosciuto
⚠ residuo accettato perché update_event e creazioni improprie sono bloccati da button_input_confirm
⚠ status OK + card Da verificare ancora da riallineare semanticamente

VALUE BUILDER:

Il value builder della sintesi costruisce il valore visuale partendo da analysis_snapshot.parsed, senza riscrivere il dato salvabile.

Funzioni runtime introdotte:

formatAmountIT
formatUnitIT
formatDurationHumanIT
formatDurationMinutesIT

Label runtime riga valore:

valueRowLabel
valueRowIcon

Regola:

- parsedUnit = euro → label Importo, icona €
- parsedUnit = ore / minuti → label Durata, icona ⏱️
- altro valore non riconosciuto → label Valore, icona 🔢

Comportamento:

- euro → simbolo €
La Sintesi M06 mostra il testo integrale, l’anno e la misura risolta. Per gli euro usa la virgola, almeno due decimali e le ulteriori cifre significative del valore, senza separatore delle migliaia. Esempi validi sono 1500,50 € e 12,3456 €. Una durata di 150 minuti appare come 150 minuti.
- valore privo di raggruppamento delle migliaia
- durata in minuti interi
- virgola italiana nei decimali
- singolare/plurale unit gestito

**Ambito storico.** Le etichette compatte e gli hint seguenti documentano il renderer precedente. Per la versione attiva vedere [Sintesi M06](06_LOGOS_View_Preview_System.md#sintesi-m06).

Esempi:

1500 euro materiale
→ 1.500,00 € • materiale

1.500,50 euro materiale
→ 1.500,50 € • materiale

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
→ 2 ore 30 minuti • rendering
→ Normalizzato: 150 minuti

TYPE CLASSIFICATION BASE — ESEMPI:

2h30 rendering
→ preview: 2 ore 30 minuti • rendering
→ select1: Tempo
→ DB: type Tempo, amount 150, unit minuti

20 euro materiale
→ preview: 20,00 € • materiale
→ select1: Evento
→ scelta manuale richiesta se è Spesa o Incasso

20 euro spesa materiale
→ preview: 20,00 € • spesa materiale
→ select1: Spesa
→ DB: type Spesa, amount 20, unit euro

REGOLA CRITICA:

La formattazione italiana è solo visuale.

Il dato interno resta numerico.

Esempio:

input:
1.500,50 euro

analysis_snapshot.parsed.amount:
1500.5

analysis_snapshot.parsed.unit:
euro

preview:
1.500,50 €

DB:
amount 1500.5
unit euro

PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT — CODICE RUNTIME

La riga valore della Sintesi non usa più la label fissa “Importo”.

Codice runtime aggiunto:

```js
const valueRowLabel =
  parsedUnit === "euro"
    ? "Importo"
    : parsedUnit === "ore" || parsedUnit === "minuti"
      ? "Durata"
      : value
        ? "Valore"
        : "Valore";

const valueRowIcon =
  parsedUnit === "euro"
    ? "€"
    : parsedUnit === "ore" || parsedUnit === "minuti"
      ? "⏱️"
      : "🔢";

```

MATCH ENGINE UNIFICATION — ESEMPI:

villa 2 mario
→ preview evidenzia villa 2 come project
→ preview evidenzia mario come entity
→ confirm abilitato

4 aprile benzina 50 euro alfie allevamento aspri
→ project ASPRI
→ entity ambigua
→ hint Più entità trovate
→ confirm disabilitato finché non viene scelta entità

mario
→ entity Mario
→ hint Esistono entità più specifiche
→ confirm abilitato

villa
→ project Villa
→ hint Esistono progetti più specifici
→ confirm abilitato

€500 acconto alfie mario rossi
→ 500,00 € • acconto alfie mario rossi
→ bug duplicazione €500 risolto

LABEL CLEANING PREVIEW:

La label viene generata runtime nella sintesi.

Aggiornamenti Preview Alignment Base:

✔ rimozione amount + unit già rappresentati dal value  
✔ gestione euro separati e compatti  
✔ gestione ore separate e compatte  
✔ gestione minuti separati e compatti  
✔ bug "minuti" → "uti" risolto  
✔ numeri semantici preservati  
✔ data rimossa dalla label se già rappresentata come displayDate  
✔ durate composte rimosse dalla label se già rappresentate dal value  
✔ forme compatte tipo 2h30 rimosse dalla label  
✔ residui congiunzione “e/ed” rimossi dopo cleaning durata  
✔ gestione € prima del numero corretta  
✔ bug duplicazione €500 risolto  

Esempi:

1.500,50 euro materiale
→ 1.500,50 € • materiale

18 minuti test
→ 18 minuti • test

18min test
→ 18 minuti • test

villa 2 mario
→ villa 2 mario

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

È stato introdotto filtro locale per evitare che unità tecniche vengano evidenziate come match.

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
l’highlight project/entity legge però i matches da:

- analysis_snapshot.value?.project?.matches
- analysis_snapshot.value?.entity?.matches

La preview non usa più detection locale come fonte decisionale matching.

LABEL RUNTIME

Eseguita in:

sintesi / preview

Caratteristiche:

✔ generata runtime
✔ non persistita
✔ derivata da raw_input
✔ utile per UX
✔ allineata ai casi normalizzati principali
✔ non modifica ui_state.parsed
✔ non modifica DB

Operazioni:

rimozione amount + unit già rappresentati dal value
rimozione date già parse
normalizzazione spazi
preservazione numeri semantici
compound token
gestione unità compatte

Aggiornamenti validati:

✔ euro separati / compatti rimossi dalla label  
✔ ore separate / compatte rimosse dalla label  
✔ minuti separati / compatti rimossi dalla label  
✔ bug "minuti" → "uti" risolto  
✔ "villa 2" preservato  
✔ data separata dalla descrizione 
✔ durate composte rimosse correttamente dalla label  
✔ hint normalizzazione durata aggiunto  
✔ hint durata ambigua aggiunto   

Limiti:

⚠ non è modulo separato
⚠ non è riutilizzabile
⚠ embedded nella preview
⚠ non è view pura

INSERT / UPDATE EVENT

Nota canonica:

Per il comportamento in uso, il Click di `button_input_confirm` e i [sorgenti T2](#sorgenti-t2) definiscono la conferma, il controllo dell’edit invariato e il ritorno alla lista. Gli estratti di `insert_event` e `update_event` documentano il flusso storico.

Per il lifecycle evento la fonte canonica è:

- 03_LOGOS_Event_Lifecycle

Per lo schema DB e i campi persistiti la fonte canonica è:

- 05_LOGOS_Database_Schema

Per il wiring Retool generale la fonte canonica tecnica è:

- 04_LOGOS_Retool_Architecture

Il solo Click di `button_input_confirm` delega `begin` con `return confirm_event.trigger({additionalScope:{confirmation_action:"begin"}});`. Hidden e Disabled restano proprietà del componente. La [guardia contestuale T3](03_LOGOS_Event_Lifecycle.md#sorgente-corrente-di-confirm_event) è nel coordinatore. In edit, confronta il testo normalizzato di `input_raw` con il comando riconosciuto nello snapshot corrente, mostra il warning e termina prima del no-op e di qualsiasi mutazione. L’edit resta attivo.
confirm_event acquisisce il lock prima del corpo asincrono e del no-op; valida lo snapshot completo contro richiesta corrente, epoch/revisione, testi, contesto edit e cataloghi; confronta associationContext e fingerprint, comprese le scelte inline. Solo token correnti autorizzano una nuova associazione INACTIVE. Consenso transitorio e consume-once restano nel coordinatore.
Il coordinatore verifica richiesta, revisione, testo, tipo selezionato e readiness di `input_analysis_result.value.m06`. Da questo risultato prende raw_input, type, amount, unit ed event_date. Le FK derivano da `finalAssociationId` dopo le decisioni contestuali. [Instradamento M06](04_LOGOS_Retool_Architecture.md#instradamento-m06)

EDIT MODE — FOTOGRAFIA STORICA INSERT/UPDATE ANTECEDENTE A T2:

La distinzione tra insert_event e update_event appartiene alla fotografia precedente. [Instradamento M06](04_LOGOS_Retool_Architecture.md#instradamento-m06)

VINCOLI:

Conferma disabilitata se:

- input_raw vuoto
- project_state.data?.isAmbiguous = true e select_project vuoto
- entity_state.data?.isAmbiguous = true e select_entity vuoto

Conferma abilitata se:

- match univoco
- nessun match
- match generico semplice
- match presente + suggestion extension con warning G22 non bloccante
- suggestion ignorata
- ambiguità risolta manualmente

Il bottone non ricalcola matching.
Il bottone non usa più matches.length > 1 come criterio grezzo di blocco.
Legge solo lo stato interpretato già disponibile da project_state/entity_state.

Regola Command Intent:

button_input_confirm resta dedicato agli eventi ordinari.

Dopo Input Analysis Result Visibility Migration Completion,
il filtro visivo principale degli Hidden del flow input avviene tramite:

- ui_visibility_mode
- input_analysis_result

button_input_confirm.Hidden è migrato a input_analysis_result.readiness.canShowConfirm.
button_input_confirm.Disabled e payload restano separati.

La separazione funzionale resta in command_intent_state.

Se command_intent_state riconosce un comando puro:

- button_input_confirm non deve essere mostrato
- insert_event / update_event non devono essere eseguiti
- container_command_intent gestisce la UI command
- btn_command_create_project / btn_command_create_entity / btn_command_go_events gestiscono l’azione command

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

confirm_event legge snapshot.command per la guardia contestuale di sicurezza in edit; non legge command_intent_state.data come risultato indipendente.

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

11.1 BUTTON_INPUT_CONFIRM — CODICE LOGICO STORICO PRE-Q2

INIZIO ESTRATTO STORICO NON APPLICABILE: il vecchio Click seguente è conservato per provenienza. Il Click corrente è soltanto la delega a confirm_event(begin) nelle configurazioni native finali di Architecture. Il [coordinatore T3](03_LOGOS_Event_Lifecycle.md#sorgente-corrente-di-confirm_event) è in Lifecycle; non copiare questo builder né affiancarlo al coordinatore.

// --- INSERT / UPDATE SWITCH ---
const parsed = ui_state.value?.parsed || {};

const payload = {
  raw_input: input_raw.value,
  type: select1.value || "Evento",
  amount: parsed.amount,
  unit: parsed.unit,
  event_date: parsed.event_date,
  project_id: select_project.value || null,
  entity_id: select_entity.value || null
};

// --- NO-OP EDIT GUARD ---
const wasEditMode = edit_mode.data;
const originalEvent = editing_event.data;

// --- EDIT MODE COMMAND GUARD ---
// In edit mode un command riconosciuto non deve diventare update_event.
// Esempi:
// - modifica
// - correggi
// - cambia
// - crea progetto test
// - crea entità test
//
// Non salva.
// Non crea project/entity.
// Non chiude edit mode.
// L’utente può correggere l’input oppure premere Annulla modifica.

const normalizeCommandText = (value) => {
  return String(value || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/\s+/g, " ")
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

const normalizeComparable = (value) => {
  if (value === undefined || value === "") return null;
  return value;
};

const sameText =
  String(normalizeComparable(payload.raw_input) || "") ===
  String(normalizeComparable(originalEvent?.raw_input) || "");

const sameType =
  String(normalizeComparable(payload.type) || "Evento") ===
  String(normalizeComparable(originalEvent?.type) || "Evento");

const sameProject =
  String(normalizeComparable(payload.project_id) || "") ===
  String(normalizeComparable(originalEvent?.project_id) || "");

const sameEntity =
  String(normalizeComparable(payload.entity_id) || "") ===
  String(normalizeComparable(originalEvent?.entity_id) || "");

const isSamePayload =
  wasEditMode &&
  originalEvent &&
  sameText &&
  sameType &&
  sameProject &&
  sameEntity;

if (isSamePayload) {
  if (window.__parseTimer) {
    clearTimeout(window.__parseTimer);
    window.__parseTimer = null;
  }

  trigger_parse_debounced.cancel?.();

  window.__logos_edit_mode_value = false;
  await edit_mode.trigger();

  window.__logos_editing_event_value = null;
  await editing_event.trigger();

  await input_home.setValue("");
  await input_raw.setValue("");

  select_project.clearValue();
  select_entity.clearValue();
  select1.clearValue?.();

ui_state.setValue({
  ...ui_state.value,
  view: "events",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_mode: null,
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

  container_input.setHidden(true);
  container_home.setHidden(true);
  container_feedback.setHidden(true);
  container_events_list.setHidden(false);

  return;
}

// --- FEEDBACK SUMMARY ---
const feedbackText = input_raw.value;
const feedbackProject = select_project.selectedItem?.name || null;
const feedbackEntity = select_entity.selectedItem?.name || null;

const feedbackSummary = {
  type: payload.type || "Evento",
  date: formatFeedbackDate(payload.event_date),
  amount: formatFeedbackAmount(payload.amount, payload.unit),
  project: feedbackProject || "—",
  entity: feedbackEntity || "—",
  text: feedbackText || "—"
};

// RESET INPUT / SELECT PRIMA DEL FEEDBACK
// Il feedback viene impostato come ultimo stato UI visibile.

if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

await input_home.setValue("");
await input_raw.setValue("");

select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

ui_state.setValue({
  ...ui_state.value,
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
});

container_home.setHidden(true);
container_input.setHidden(true);
container_events_list.setHidden(true);
container_feedback.setHidden(false);

// SALVATAGGIO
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

// --- AUTO RETURN AFTER FEEDBACK ---
const returnViewAfterFeedback = wasEditMode ? "events" : "home";

if (window.__logos_feedback_timer) {
  clearTimeout(window.__logos_feedback_timer);
  window.__logos_feedback_timer = null;
}

window.__logos_feedback_timer = setTimeout(() => {
  ui_state.setValue({
  ...ui_state.value,
  view: returnViewAfterFeedback,
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_mode: null,
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

  container_feedback.setHidden(true);
  container_input.setHidden(true);

  if (returnViewAfterFeedback === "events") {
    container_home.setHidden(true);
    container_events_list.setHidden(false);
  } else {
    container_events_list.setHidden(true);
    container_home.setHidden(false);
  }

  window.__logos_feedback_timer = null;
}, 1800);

FINE ESTRATTO STORICO DEL CLICK.

Nota sugli helper di feedback tuttora pertinenti:

formatFeedbackDate e formatFeedbackAmount sono helper locali usati per costruire feedback_summary.
Il loro output è solo UI.
Non viene salvato nel DB.

Risultati:

✔ parsing legacy rimosso
✔ save flow pulito
✔ type salvato tramite select1.value
✔ feedback immediato
✔ update lista corretto
✔ no-op edit guard attivo
✔ edit senza modifiche reali non esegue update_event
✔ updated_at non cambia su edit no-op
✔ edit_mode reset senza additionalScope { value }
✔ editing_event reset senza additionalScope { value }
✔ editing_event azzerato anche dopo update reale completato
✔ nessuna divergenza save/DB osservata
✔ feedback_summary introdotto
✔ feedback mobile stabilizzato
✔ feedback mostrato come ultimo stato UI visibile
✔ handle_event_success eliminato come query legacy unused
✔ insert_event/update_event non devono avere success handler UI duplicati
✔ routing post-save contestuale
✔ insert reale → feedback 1800 ms → Home
✔ update reale → feedback 1800 ms → Lista eventi
✔ no-op edit → Lista eventi immediata senza feedback

BUTTON_INPUT_CONFIRM — DISABLED STORICO UX-R1

Binding storico UX-R1. Il [Disabled T3](#guardie-dei-campi-t3) descrive il controllo attuale. Valore storico esatto: `{{ !input_analysis_result.value?.readiness?.canConfirm || confirm_event.isFetching || ["project", "entity"].some(layer => { const entry = input_analysis_result.value?.association?.[layer]; const value = layer === "project" ? select_inline_inactive_project.value : select_inline_inactive_entity.value; return entry?.requiresDecision && ![entry.choiceValues?.link, entry.choiceValues?.skip].some(token => typeof token === "string" && token.length > 0 && token === value); }) }}`
La proprietà resta nel componente; IAR fornisce readiness, il componente confronta le scelte e il coordinatore ricontrolla il contesto.

INIZIO FOTOGRAFIA STORICA G33 / PRE-Q2 — il blocco seguente non è il binding corrente:

Codice storico post BUTTON CONFIRM READINESS ALIGNMENT:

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

Nota post UI Readiness:

Il disabled logic resta dedicato alla validazione dell’evento ordinario.

La visibilità del bottone è stata migrata a input_analysis_result.

button_input_confirm.Hidden:

{{ !input_analysis_result.value?.readiness?.canShowConfirm }}

Nella fotografia storica post-G33 precedente a R01 le proprietà erano quelle sotto; R01 aggiunse il preflight. Q2 ha poi sostituito Click e Disabled nel perimetro descritto sopra: non ricopiare le regole seguenti come binding corrente.

- button_input_confirm.Hidden migrato
- canShowConfirm introdotto come flag visibility-only
- button_input_confirm.Disabled resta autonomo
- button_input_confirm.Disabled legge solo project_state/entity_state isAmbiguous
- rimosso fallback matches.length > 1 dalla guard Disabled
- payload invariato
- insert_event / update_event invariati
- save readiness completa non centralizzata

Decisione:

- input vuoto → blocco / bottone non utilizzabile
- ambiguità non risolta → blocco
- ambiguità risolta manualmente → conferma consentita
- nessun match → conferma consentita
- match univoco → conferma consentita
- match generico con hint più specifici → conferma consentita
- warning non bloccanti → conferma consentita
- command intent → Conferma evento nascosta da Hidden, non gestita da Disabled

Il Click storico post Input Context Consistency separava la guardia contestuale dal blocco sulle ambiguità Project ed Entity. Nella Draft la guardia dei comandi risiede in `confirm_event`. Il [Disabled corrente](#guardie-dei-campi-t3) include il controllo dell’esito T3.

Nota:

G33 non modifica la policy del Match Engine.
G33 non trasforma warning informativi in blocchi.
G33 non centralizza canConfirm dentro input_analysis_result.
FINE FOTOGRAFIA STORICA G33 / PRE-Q2.

COMMAND INTENT — HIDDEN / GUARD PRINCIPLE

Per i comandi puri, la guardia principale non è button_input_confirm.disabled,
ma la separazione UI coordinata da ui_visibility_mode + input_analysis_result:

- Sintesi evento nascosta
- Dati evento nascosti
- button_input_confirm nascosto
- container_command_intent visibile
- ui_visibility_mode = command

Il command intent non deve competere con il confirm event flow.

Regola:

evento ordinario → button_input_confirm  
comando puro → btn_command_create_project / btn_command_create_entity / btn_command_go_events

command riconosciuto durante edit mode
→ edit mode resta attivo
→ container_command_intent non diventa operativo
→ `button_input_confirm` delega `begin`; `confirm_event` intercetta il comando fresco dello snapshot
→ nessuna mutazione del flusso evento
→ nessun insert_project / insert_entity

SCRITTURE DEL FLUSSO EVENTI

Nella Draft M10/T2 il comando `save` di `m10_t2_act` copre anche apertura di Operation, riferimento e ruoli tramite `logos_t3.save_event`. Un edit invariato non scrive.

**Riscontri precedenti.** Il Gate B T05 di N21 ha verificato la conservazione delle FK storiche. Prima di N21, i casi ordinari di inserimento Tempo, Spesa e Incasso e di modifica di durata e Tipo avevano mantenuto NEW. Sono prove storiche delle rispettive tranche. Le definizioni degli endpoint nella fotografia Q2 restano consultabili nella relativa appendice Lifecycle.


RESET & FEEDBACK

Feedback mode:

ui_state.feedback_mode distingue il tipo di feedback mostrato.

Valori runtime:

- null / event_created
- project_created
- entity_created

Uso:

Evento ordinario:
→ feedback_mode null / event_created
→ feedback evento

Command create project:
→ feedback_mode project_created
→ feedback progetto

Command create entity:
→ feedback_mode entity_created
→ feedback entità

Regola:

feedback_mode è UI temporaneo.
Non viene salvato nel DB.
Non è stato evento.

FEEDBACK PROJECT / ENTITY — TIMING ALIGNMENT

Dopo UI Readiness, btn_command_create_project e btn_command_create_entity
sono stati allineati nel timing del feedback.

Pattern applicato:

1. preparare nextFeedbackState
2. await ui_state.setValue(nextFeedbackState)
3. micro-tick setTimeout 0
4. mostrare container_feedback

Scopo:

- rendere project/entity coerenti
- preparare feedback_mode e feedback_summary prima della visibilità feedback
- ridurre differenze di timing

Esito:

✔ feedback project/entity funzionante
✔ ritorno Home automatico confermato
⚠ micro-flash feedback project/entity ancora presente come residuo minore

Nota post Linting / Retool Query Safety Pass:

handle_event_success è stato eliminato come query legacy unused.
Il Click delega a `confirm_event`. Il coordinatore corrente prepara `feedback_summary`, inclusa l’indicazione di correlazione quando pertinente. La visualizzazione segue il riscontro previsto dal ramo. Un esito incerto conserva l’input. Il ritorno contestuale è Home per nuova acquisizione e Lista eventi per edit. [Feedback T2](06_LOGOS_View_Preview_System.md#correlazione-e-feedback-t2)

PROCESSING EVENTI

Lista:

events_new

Query:

events?select=*,t3_amount_exact:amount::text&status=eq.NEW&order=updated_at.desc.nullslast,created_at.desc

Azioni:

✔ Approva → WRITTEN con controllo della bozza vista
✖ Scarta definitivamente → ERROR, distinto da un annullamento reversibile

Trigger:

`btn_written` e `btn_error` → [m10_flow](#draft-m10) → apertura della scheda e conferma esplicita
`m10_t2_act` → `m10_t2_lookup` → `m10_t2_effect` per ricevuta e rilettura dello stato

Archivio eventi

Registrati e Annullati leggono rispettivamente radici attive e inattive. Scartati legge gli ERROR tramite GET separata. Il percorso T3 Eventi conclusi resta distinto. La correzione e il ripristino agiscono sulle revisioni. Un rimborso ha una sua radice collegata. [Componenti e azioni](04_LOGOS_Retool_Architecture.md#eventi-m10)

Editing:

Il comando `save` usa l’ID del NEW aperto e la sua preimage. Il solo cambio di riferimento è una modifica. [Controlli del coordinatore](#sorgenti-t2)

Command Intent:

- command create project non crea eventi
- command create entity non crea eventi
- command “modifica evento” non modifica eventi
- btn_command_go_events fa solo routing alla lista eventi

Input Context Consistency:

- modifica / correggi / cambia non creano eventi in create flow
- modifica / correggi / cambia non aggiornano eventi in edit flow
- crea progetto test / crea entità test non creano project/entity durante edit mode
- in edit, i comandi freschi intercettati da `confirm_event` arrestano la conferma prima di ogni scrittura
- updated_at resta invariato se la guard blocca il salvataggio

UI Readiness / Input Analysis Result:

- ui_visibility_state non modifica eventi
- input_analysis_result non modifica eventi
- preview_analysis_state non modifica eventi
- nessuno di questi helper modifica status
- nessuno di questi helper modifica processing NEW / WRITTEN / ERROR
- questi helper governano solo interpretazione/readiness/visibilità UI

Cancel contestuale:

Create/input mode:

- label “Torna alla home”
- non esegue insert_event
- resetta input/select/ui_state.parsed
- azzera feedback_summary
- torna Home

Edit mode:

- label “Annulla modifica”
- non esegue update_event
- non aggiorna updated_at
- resetta edit_mode / editing_event
- resetta input/select/ui_state.parsed
- azzera feedback_summary
- torna alla lista eventi

No-op edit guard:

- attivo in confirm_event, sotto il lock iniziale; button_input_confirm delega begin
- Il confronto include testo, tipo, importo esatto o durata, unità, data, FK, riferimento e partecipazioni. In assenza di modifiche o aperture il coordinatore termina senza scrivere.
- un no-op non chiama alcun ramo di scrittura
- updated_at resta invariato

Lista eventi:

- input_events_search filtra client-side list_events
- ricerca su raw_input / type / status / project / entity
- label creato/modificato basata su created_at / updated_at normalizzati
- eventi modificati hanno marcatore leggero

## Sorgenti del processing Eventi

### Sorgenti T2

Questi blocchi sostituiscono le istruzioni precedenti per le proprietà indicate. Per ogni sorgente leggere il numero dichiarato di byte UTF-8 dal primo byte dopo l’apertura. L’eventuale LF aggiunto per chiudere il blocco non fa parte del sorgente. I digest sono quelli delle copie tecniche R07–R11. Per le due query SQL R07-B il confronto comprende il LF finale ripristinato. Le proprietà non elencate mantengono il proprio riferimento documentale. Le query SQL sono manuali, senza cache e senza esecuzione periodica o al caricamento. La sincronizzazione dei riferimenti è attiva nei due coordinatori.

#### confirm_event.query · R08

39840 byte · SHA-256 `1b86ce8e0524141b413bff7f5b842ce96e14eb4d6bb275154a403ee529384a64`

````javascript
// Q2 inline coordinator: only the normal final confirmation may begin saving.
const action = typeof confirmation_action === "undefined" ? "begin" : confirmation_action;
if (action === "cancel") {
  window.__logosConsentEpoch = (window.__logosConsentEpoch || 0)+1;
  window.__logosPendingConsent = null;
  await event_confirmation.setValue(null);
  return;
}
if (action !== "begin") {
  utils.showNotification({title:"Conferma non disponibile",description:"Usa il pulsante Conferma evento sotto la Sintesi.",notificationType:"warning"});
  return;
}
if (window.__logosEventConfirmPending || window.__logosT3PanelWrite) return;
window.__logosEventConfirmPending = true;
try {
const t3Uuid = value => typeof value === "string" && /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);
const t3RoleCode = value => typeof value === "string" && /^[a-z][a-z0-9_]*$/.test(value);
const t3PairKey = pair => `${pair.entity_id}|${pair.role_code}`;

const t3Rows = (result, columns) => {
  const data = result && Object.keys(result).length === 1 && Object.hasOwn(result, "data") ? result.data : result;
  if (Array.isArray(data) && data.every(row => row && columns.every(key => Object.hasOwn(row, key)))) return data;
  if (data && typeof data === "object" && !Array.isArray(data) &&
      columns.every(key => Array.isArray(data[key]) && data[key].length === data[columns[0]].length)) {
    return data[columns[0]].map((_, index) => Object.fromEntries(columns.map(key => [key, data[key][index]])));
  }
  throw new Error("Risposta partecipazioni non valida");
};

const t3ExactlyOne = (result, columns) => {
  const rows = t3Rows(result, columns);
  if (rows.length !== 1) throw new Error("Attesa una sola riga");
  return rows[0];
};

const t3Pairs = value => {
  const input = typeof value === "string" ? JSON.parse(value) : value;
  if (!Array.isArray(input)) throw new Error("Elenco partecipazioni non valido");
  const pairs = input.map(row => {
    if (!t3Uuid(row?.entity_id) || !t3RoleCode(row?.role_code)) throw new Error("Coppia entità/ruolo non valida");
    return {entity_id:row.entity_id.toLowerCase(), role_code:row.role_code};
  });
  const keys = pairs.map(t3PairKey);
  if (new Set(keys).size !== keys.length) throw new Error("Partecipazione duplicata");
  return pairs;
};

const t3PairsKey = value => JSON.stringify(t3Pairs(value).map(t3PairKey).sort());

const t3RoleRows = result => {
  const rows = t3Rows(result, ["entity_id","role_code","role_label","enabled","valid_from","valid_to"]);
  const dateOK = value => value === null || (typeof value === "string" && Number.isFinite(Date.parse(value)));
  if (rows.some(row => !t3Uuid(row.entity_id) || !t3RoleCode(row.role_code) ||
      typeof row.role_label !== "string" || typeof row.enabled !== "boolean" ||
      !dateOK(row.valid_from) || !dateOK(row.valid_to) ||
      (row.valid_to !== null && (row.valid_from === null || Date.parse(row.valid_to) < Date.parse(row.valid_from))))) {
    throw new Error("Storico partecipazioni non valido");
  }
  t3Pairs(rows.filter(row => row.valid_to === null));
  return rows;
};

const t3Call = (query, additionalScope) => new Promise((resolve, reject) => {
  Promise.resolve(query.trigger({additionalScope,onSuccess:resolve,onFailure:reject})).catch(reject);
});

const t3LoadRoles = async (scope, id) => {
  if (!["event","operation","project"].includes(scope) || !t3Uuid(id)) throw new Error("Contesto partecipazioni non valido");
  return t3RoleRows(await t3Call(t3_read_roles,{t3_scope:scope,t3_parent_id:id}));
};

const t3CurrentPairs = rows => t3Pairs(rows.filter(row => row.valid_to === null));
const t3ComposerKey = () => edit_mode.data === true ? editing_event.data?.id : "new";
const t3Opening = () => window.__logosT2Draft?.key === t3ComposerKey() && window.__logosT2Draft?.mode === "new";
const t3ExistingOperation = () => {
  const draft = window.__logosT2Draft?.key === t3ComposerKey() ? window.__logosT2Draft : null;
  return draft?.mode === "existing" ? (draft.loading ? null : draft.selectedId) :
    !draft || draft.mode === "keep" ? (edit_mode.data === true ? editing_event.data?.reference_id : null) : null;
};

const jsonNumber = /^(-?)(0|[1-9]\d*)(?:\.(\d+))?(?:[eE]([+-]?\d+))?$/;

function exactAmountLiteral(amount) {
  if (amount === null) return "null";
  if (typeof amount === "number" && !Number.isFinite(amount)) throw new TypeError("Importo non finito");
  if (typeof amount !== "number" && typeof amount !== "string") throw new TypeError("Tipo importo non valido");
  const literal = String(amount);
  if (!jsonNumber.test(literal)) throw new TypeError("Importo PostgreSQL non valido");
  return literal;
}

function canonicalAmount(amount) {
  if (amount === null) return null;
  const [, sign, integer, fraction = "", exponent = "0"] = exactAmountLiteral(amount).match(jsonNumber);
  const nonZero = (integer + fraction).replace(/^0+/, "");
  if (!nonZero) return "0";
  const digits = nonZero.replace(/0+$/, "");
  const power = BigInt(exponent) - BigInt(fraction.length) + BigInt(nonZero.length - digits.length);
  return `${sign}${digits}e${power}`;
}

function encodeEventForPostgres(event) {
  const {raw_input, type, amount, unit, event_date, project_id, entity_id, reference_id} = event;
  const otherFields = {raw_input, type, unit, event_date, project_id, entity_id, reference_id};
  if (Object.values(otherFields).some(value => value !== null && typeof value !== "string")) {
    throw new TypeError("Snapshot evento incompleto");
  }
  // The text projection of a persisted numeric stays a JSON number on the wire.
  return JSON.stringify(otherFields).slice(0, -1) + ',"amount":' + exactAmountLiteral(amount) + '}';
}

const t3EventKeys = ["raw_input","type","amount","unit","event_date","project_id","entity_id","reference_id"];
const t3RestEventKeys = ["id","status","updated_at","t3_amount_exact",...t3EventKeys];

const t3EventFields = (source, amount) => {
  if (!source || t3EventKeys.some(key => !Object.hasOwn(source, key))) throw new Error("Snapshot evento incompleto");
  const fields = Object.fromEntries(t3EventKeys.map(key => [key, source[key]]));
  fields.amount = amount;
  exactAmountLiteral(fields.amount);
  for (const key of ["project_id","entity_id","reference_id"]) {
    if (fields[key] !== null && !t3Uuid(fields[key])) throw new Error("Identità evento non valida");
    if (fields[key] !== null) fields[key] = fields[key].toLowerCase();
  }
  for (const key of ["raw_input","type","unit","event_date"]) {
    if (fields[key] !== null && typeof fields[key] !== "string") throw new Error("Tipo campo evento non valido");
  }
  if (fields.event_date !== null && !/^\d{4}-\d{2}-\d{2}$/.test(fields.event_date)) throw new Error("Data evento non valida");
  return fields;
};

const t3PersistedEvent = row => {
  if (!row || !Object.hasOwn(row, "t3_amount_exact") ||
      (row.t3_amount_exact !== null && typeof row.t3_amount_exact !== "string") ||
      (row.amount === null) !== (row.t3_amount_exact === null)) throw new Error("Importo esatto non disponibile");
  return t3EventFields(row, row.t3_amount_exact);
};

const t3EventKey = fields => JSON.stringify(t3EventKeys.map(key => key === "amount" ? canonicalAmount(fields.amount) : fields[key]));

const t3ReconcileOpeningSnapshot = (original, fresh) => {
  if (!Object.hasOwn(original,"updated_at") || fresh.updated_at !== original.updated_at || fresh.status !== "NEW") {
    throw new Error("Lo snapshot dell’evento è cambiato");
  }
  const exact = t3PersistedEvent(fresh);
  if (t3EventKey(t3PersistedEvent(original)) !== t3EventKey(exact)) throw new Error("I campi dell’evento sono cambiati");

  return exact;
};

const t3ReadEvent = async id => {
  if (!t3Uuid(id)) throw new Error("ID evento non disponibile");
  const row = t3ExactlyOne(await t3Call(t3_read_event_exact,{t2_event_id:id}), t3RestEventKeys);
  if (row.id !== id || !["NEW","WRITTEN","ERROR"].includes(row.status)) throw new Error("Identità evento cambiata");
  return row;
};

const t3SaveKey = key => key === "new" ? "new" : `event:${key}`;

const warnFresh = () => utils.showNotification({title:"Analisi da aggiornare",description:"Modifica il testo o riapri Home per aggiornare l’analisi, poi premi Conferma.",notificationType:"warning"});
const t2Uuid = value => typeof value === "string" &&
  /^[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test(value);
const t2HasReference = row => Boolean(row && Object.prototype.hasOwnProperty.call(row, "reference_id") &&
  (row.reference_id === null || t2Uuid(row.reference_id)));
const t2Key = () => edit_mode.data === true ? editing_event.data?.id : "new";
const t2Draft = () => {
  const draft = window.__logosT2Draft;
  return draft && draft.key === t2Key() ? draft : null;
};
const clearT2 = async () => {
  if (!window.__logosT2Draft) return;
  window.__logosT2Draft = null;
  await t2_operation.setValue(null);
};
const snapshot = ui_state.value?.analysis;
const analysis = input_analysis_result.value;
const liveSnapshotValid = () => Boolean(snapshot && snapshot.status === "complete" &&
  snapshot.id === ui_state.value?.analysis?.id && snapshot.id === window.__logosAnalysisCurrentRequest &&
  snapshot.revision === String(window.__logosAnalysisEpoch || 0) && snapshot.revision === analysis_revision.value &&
  snapshot.raw === input_home.value && snapshot.raw === input_raw.value && snapshot.raw.trim() &&
  snapshot.context === JSON.stringify([String(ui_state.value?.view || "home"),edit_mode.data === true,
    edit_mode.data === true ? editing_event.data || null : null]) &&
  snapshot.catalogue === JSON.stringify([projects_list.data || [],entities_list.data || []]));
const fingerprint = () => JSON.stringify([input_analysis_result.value?.m06,
  String(window.__logosAnalysisEpoch || 0),String(window.__logosConsentEpoch || 0),
  input_home.value,input_raw.value,ui_state.value?.view,
  edit_mode.data === true,edit_mode.data === true ? editing_event.data : null,
  select_project.value || null,select_entity.value || null,select1.value ?? null,
  select_inline_inactive_project.value || null,select_inline_inactive_entity.value || null,
  t2Draft()?.mode || "keep",t2Draft()?.selectedId || null,t2Draft()?.loading === true,
  window.__logosT3Compose?.key === t3ComposerKey() ? window.__logosT3Compose : null
]);
if (!liveSnapshotValid() ||
    snapshot.id !== window.__logosAnalysisCurrentRequest ||
    analysis?.analysis?.id !== snapshot.id || !analysis?.readiness?.canConfirm ||
    analysis.associationContext !== JSON.stringify([snapshot.id,select_project.value || null,select_entity.value || null,
      select1.value ?? null,edit_mode.data === true,edit_mode.data === true ? editing_event.data : null])) {
  warnFresh();return;
}
const initialFingerprint = fingerprint();
const association = analysis.association;
let consent = null;
const consentIsCurrent = () => Boolean(consent &&
  window.__logosPendingConsent?.id === consent.id && event_confirmation.value?.id === consent.id &&
  consent.snapshotId === snapshot.id && consent.revision === snapshot.revision &&
  consent.context === snapshot.context && consent.fingerprint === fingerprint() &&
  input_analysis_result.value?.readiness?.canConfirm === true &&
  input_analysis_result.value?.associationContext === analysis.associationContext &&
  JSON.stringify(input_analysis_result.value?.association) === JSON.stringify(consent.association) &&
  !window.__logosConsumedConsent?.has(consent.id));
if (Object.values(association).some(x => x.requiresDecision)) {
  const choices = {};
  for (const [layer,control] of [["project",select_inline_inactive_project],["entity",select_inline_inactive_entity]]) {
    const entry = association[layer];
    if (!entry.requiresDecision) continue;
    const value = control.value;
    choices[layer] = typeof value === "string" && value && value === entry.choiceValues?.link ? "link"
      : typeof value === "string" && value && value === entry.choiceValues?.skip ? "skip" : null;
    if (!choices[layer]) {
      utils.showNotification({title:"Scegli come proseguire",description:"Per ogni voce inattiva scegli Collega oppure Non collegare. Se i dati sono cambiati, ripeti la scelta.",notificationType:"warning"});
      return;
    }
  }
  const id = snapshot.id+":"+String((window.__logosConsentSerial || 0)+1);
  window.__logosConsentSerial = (window.__logosConsentSerial || 0)+1;
  consent = {id,snapshotId:snapshot.id,revision:snapshot.revision,context:snapshot.context,
    fingerprint:initialFingerprint,association:JSON.parse(JSON.stringify(association)),
    projectChoice:choices.project || null,entityChoice:choices.entity || null};
  window.__logosPendingConsent = consent;
  await event_confirmation.setValue(consent);
  if (fingerprint() !== initialFingerprint || !liveSnapshotValid() || !consentIsCurrent()) {warnFresh();return;}
}
const finalAssociationId = layer => association[layer].requiresDecision
  ? consent?.[layer+"Choice"] === "link" ? association[layer].candidateId : null
  : association[layer].selectedId;
const verifiesInactiveCandidate = layer => Boolean(consent && association[layer].requiresDecision);
const consumeConsent = async () => {
  if (!consent) return true;
  window.__logosConsumedConsent = window.__logosConsumedConsent || new Set();
  if (!consentIsCurrent()) return false;
  window.__logosConsumedConsent.add(consent.id);
  window.__logosPendingConsent = null;
  await event_confirmation.setValue(null);
  return true;
};

// --- INSERT / UPDATE SWITCH ---
const m06 = analysis.m06;
if (!m06 || m06.selectedType !== (select1.value ?? null) || m06.snapshotId !== snapshot.id || m06.revision !== snapshot.revision ||
    m06.raw_input !== snapshot.raw || !["type","amount","unit","event_date"].every(key =>
      Object.hasOwn(m06,key) && (m06[key] === null || typeof m06[key] === "string")) ||
    (m06.amount !== null && !/^-?(?:0|[1-9]\d*)(?:\.\d+)?$/.test(m06.amount))) {
  warnFresh();return;
}
if (m06.ready !== true) {
  utils.showNotification({title:"Controlla la sintesi",description:m06.reason || "Completa le scelte indicate.",notificationType:"warning"});
  return;
}
const payload = {
  raw_input:m06.raw_input, type:m06.type, amount:m06.amount, unit:m06.unit,
  event_date:m06.event_date, project_id:finalAssociationId("project"), entity_id:finalAssociationId("entity")
};

// --- NO-OP EDIT GUARD ---
// Se siamo in edit mode ma il payload non cambia nulla,
// non eseguiamo update_event e non aggiorniamo updated_at.

const originalEvent = editing_event.data;
const wasEditMode = edit_mode.data;
if (wasEditMode && (!t2Uuid(originalEvent?.id) || originalEvent.status !== "NEW" ||
    !t2HasReference(originalEvent))) {
  utils.showNotification({title:"Evento non verificabile",description:"Ricarica la lista e riapri il NEW.",notificationType:"warning"});
  return;
}
const expectedReference = wasEditMode ? originalEvent.reference_id : null;
const draft = t2Draft();
const correlationMode = draft?.mode || "keep";
const selectedOperation = draft?.options?.find(option => option.id === draft.selectedId);
if (!["keep","new","existing","remove"].includes(correlationMode) ||
    (correlationMode === "existing" && (!selectedOperation || draft.loading || !t2Uuid(selectedOperation.id))) ||
    (correlationMode === "remove" && (!wasEditMode || expectedReference === null))) {
  utils.showNotification({title:"Scelta correlazione incompleta",description:"Seleziona un’operazione o mantieni il collegamento attuale.",notificationType:"warning"});
  return;
}
const nextReference = correlationMode === "existing" ? selectedOperation.id :
  correlationMode === "remove" ? null : expectedReference;
const correlationChanged = correlationMode === "new" || nextReference !== expectedReference;

// --- EDIT MODE COMMAND GUARD ---
// In edit mode un command riconosciuto non deve diventare update_event.
// Esempi:
// - modifica
// - correggi
// - cambia
// - crea progetto test
// - crea entità test
//
// Non salva.
// Non crea project/entity.
// Non chiude edit mode.
// L’utente può correggere l’input oppure premere Annulla modifica.

const normalizeCommandText = (value) => {
  return String(value || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/\s+/g, " ")
    .trim();
};

const currentInputForCommandGuard = normalizeCommandText(input_raw.value);
const commandRawForGuard = normalizeCommandText(snapshot.command?.rawInput);

const isFreshCommandInEditMode =
  wasEditMode === true &&
  snapshot.command?.isCommand === true &&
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

let originalFields = null;
try {
  if (wasEditMode) originalFields = t3PersistedEvent(originalEvent);
  t3EventFields({...payload,reference_id:nextReference},payload.amount);
} catch {
  utils.showNotification({title:"Evento non verificabile",description:"Ricarica la lista e riapri la bozza.",notificationType:"warning"});
  return;
}
const sameProject = payload.project_id === originalFields?.project_id;
const sameEntity = payload.entity_id === originalFields?.entity_id;
const sameOrdinaryContent = wasEditMode &&
  t3EventKey({...payload,reference_id:expectedReference}) === t3EventKey(originalFields);

const t3Key = t3ComposerKey();
const t3Draft = window.__logosT3Compose?.key === t3Key ? window.__logosT3Compose : null;
const t3EventLane = t3Draft?.event?.ready ? t3Draft.event : null;
const t3OpeningLane = correlationMode === "new" && t3Draft?.opening?.ready ? t3Draft.opening : null;
const t3EventChanged = Boolean(t3EventLane && t3PairsKey(t3EventLane.expected) !== t3PairsKey(t3EventLane.desired));
const t3OpenPairs = t3OpeningLane?.desired.length ? t3Pairs(t3OpeningLane.desired) : null;
// M06. Compare edits atomically with the exact eight fields and roles.
const restAmount = payload.amount === null ? null : Number(payload.amount);
const needExactInsert = !wasEditMode && correlationMode !== "new" && restAmount !== null &&
  (!Number.isFinite(restAmount) || canonicalAmount(restAmount) !== canonicalAmount(payload.amount));
const t3Requested = t3EventChanged || t3OpenPairs !== null || needExactInsert ||
  (wasEditMode && (!sameOrdinaryContent || correlationMode === "new"));
const t3PendingKey = t3SaveKey(t3Key);
if (window.__logosT3EventPending?.[t3PendingKey]) {
  utils.showNotification({title:"Esito evento da verificare",description:"Usa Verifica esito partecipazioni oppure riapri l’evento dopo il riscontro.",notificationType:"warning"});
  return;
}

const isSamePayload = sameOrdinaryContent && !correlationChanged && !t3Requested;

if (isSamePayload) {
  // reset edit mode senza salvare
  if (!await consumeConsent()) return;
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
  await clearT2();
  window.__logosAnalysisEpoch = (window.__logosAnalysisEpoch || 0)+1;
  await analysis_revision.setValue(String(window.__logosAnalysisEpoch));
  if (window.__parseTimer) {
    clearTimeout(window.__parseTimer);
    window.__parseTimer = null;
  }

  trigger_parse_debounced.cancel?.();

  window.__logos_edit_mode_value = false;
await edit_mode.trigger();

window.__logos_editing_event_value = null;
await editing_event.trigger();

  window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
  await input_home.setValue("");
  await input_raw.setValue("");

  select_project.clearValue();
  select_entity.clearValue();
  select1.clearValue?.();

  ui_state.setValue({
  ...ui_state.value,
  view: "events",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

  container_input.setHidden(true);
  container_home.setHidden(true);
  container_feedback.setHidden(true);
  container_events_list.setHidden(false);

  return;
}

const feedbackText = input_raw.value;
const feedbackProject = (projects_list.data || []).find(x => x.id === payload.project_id)?.name || null;
const feedbackEntity = (entities_list.data || []).find(x => x.id === payload.entity_id)?.name || null;

const formatFeedbackDate = (dateStr) => {
  if (!dateStr) return "—";
  const [y, m, d] = String(dateStr).split("-");
  if (!y || !m || !d) return "—";
  return `${d}/${m}/${y}`;
};

const formatFeedbackAmount = (amount,unit) => {
  if (amount === null) return unit ? "— ("+unit+")" : "—";
  const [whole,frac=""] = amount.split(".");
  const significant = frac.replace(/0+$/,"");
  const f = unit === "euro" ? significant.padEnd(2,"0") : significant;
  return whole+(f ? ","+f : "")+" "+(unit === "euro" ? "€" : unit ?? "(unità assente)");
};
const feedbackSummary = {

  project: feedbackProject || "—",
  entity: feedbackEntity || "—",
  text: feedbackText || "—"
};

// Verifica soltanto le nuove FK non vuote usando il risultato del GET senza cache.
const associationsToVerify = [
  { layer:"project", label: "Progetto", id: payload.project_id || (consent && association.project.requiresDecision ? association.project.candidateId : null), unchanged: wasEditMode && sameProject && !verifiesInactiveCandidate("project"), query: verify_projects_m06 },
  { layer:"entity", label: "Entità", id: payload.entity_id || (consent && association.entity.requiresDecision ? association.entity.candidateId : null), unchanged: wasEditMode && sameEntity && !verifiesInactiveCandidate("entity"), query: verify_entities_m06 }
].filter(({ id, unchanged }) => id && !unchanged);

const warn = (title, description) => utils.showNotification({
  title,
  description,
  notificationType: "warning"
});

if (wasEditMode && !originalEvent?.id) {
  warn("Evento non verificabile", "Riapri l’evento prima di salvare.");
  return;
}

  const results = await Promise.all(associationsToVerify.map(async ({ layer, label, id, query }) => {
    try {
      const rows = await query.trigger();
      const frozenCatalogue = JSON.parse(snapshot.catalogue)[layer === "project" ? 0 : 1];
      if (JSON.stringify(rows) !== JSON.stringify(frozenCatalogue)) {
        return {label,reason:"Elenco anagrafiche cambiato: aggiorna l’analisi"};
      }
      const matches = Array.isArray(rows) ? rows.filter(row => row?.id === id) : [];
      if (matches.length !== 1 || !["ACTIVE", "INACTIVE", null].includes(matches[0].status)) {
        return { label, reason: "Stato non verificabile" };
      }
      const expected = verifiesInactiveCandidate(layer) ? "INACTIVE" : "ACTIVE";
      return matches[0].status === expected ? null : { label, reason: "Stato anagrafica cambiato" };
    } catch {
      return { label, reason: "Stato non verificabile" };
    }
  }));

  const blocked = results.find(Boolean);
  if (blocked) {
    warn(blocked.reason, `${blocked.label}: riapri Home o modifica il testo per aggiornare l’analisi, poi premi Conferma.`);
    return;
  }

  if (
    edit_mode.data !== wasEditMode ||
    (wasEditMode && editing_event.data?.id !== originalEvent.id) ||
    input_raw.value !== payload.raw_input ||
    input_analysis_result.value?.readiness?.canConfirm !== true ||
    fingerprint() !== initialFingerprint ||
    !liveSnapshotValid() ||
    (consent && !consentIsCurrent())
  ) {
    warn("Dati evento cambiati", "Controlla i dati correnti e premi di nuovo Conferma.");
    return;
  }

// M10/T2 R08 · stesso adattatore nei due flussi, una sola memoria di pagina.
const T8=(()=>{
const instance='utvwefciuxtwoqvvcwel',ns='logos.page1.m10.pending.',v3=ns+'v3.';
const uuid=x=>typeof x==='string'&&/^[a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}$/.test(x);
const valid=p=>p&&p.version===1&&p.instance===instance&&uuid(p.req)&&
 ['save','review','refund','revision'].includes(p.kind)&&(uuid(p.target)||p.kind==='save'&&p.target===null)&&
 /^t2v1:[a-f0-9]{64}:[a-f0-9]{64}$/.test(p.digest)&&
 (p.opProof==null||p.kind==='save'&&/^[0-9a-f]{64}$/.test(p.opProof))&&
 (p.kind==='save'?/^[0-9a-f]{64}$/.test(p.proof):p.proof===null);
const ref=p=>Object.freeze({version:p.version,instance:p.instance,req:p.req,kind:p.kind,target:p.target,digest:p.digest,proof:p.proof,opProof:p.opProof??null});
const same=(a,b)=>valid(a)&&valid(b)&&JSON.stringify(ref(a))===JSON.stringify(ref(b));
const pairs=x=>JSON.stringify(x.map(r=>Array.isArray(r)?r:[r.entity_id,r.role_code]).sort());
const state=()=>({active:new Set(),sent:new Set(),memory:new Map(),tickets:new Map()});
function inventory(d){
 const result={pending:[],legacy:[],invalid:[]};
 for(const [k,p] of Object.entries(d)){
  if(p==null||!k.startsWith(ns))continue;
  if(valid(p)&&k===v3+p.req)result.pending.push(ref(p));
  else if((k===ns+'v1'||k===ns+'v2.'+p?.req)&&uuid(p?.req)&&uuid(p?.id))result.legacy.push(k);
  else result.invalid.push(k);
 }
 return result
}
function conflict(d,p){
 const {pending,legacy,invalid}=inventory(d);
 return invalid.length||legacy.length||pending.some(q=>!same(q,p)&&
  (q.req===p.req||q.target===null||p.target===null||q.target===p.target||
   ['refund','revision'].includes(q.kind)&&['refund','revision'].includes(p.kind)))
}
async function effect(call,p,b){
 if(!b||b.kind!==p.kind||b.target!==p.target||b.request_id!==p.req)return false;
 const t=p.target;
 if(p.kind==='save'){
  if(!uuid(b.event_id)||(t&&b.event_id!==t)||!Array.isArray(b.roles))return false;
  const s=await call(p.opProof?'save_open':'save',b.event_id);
  if(p.opProof&&(!uuid(b.operation_id)||b.operation_id===b.event_id||s?.opProof!==p.opProof))return false;
  return s?.status==='NEW'&&s.id===b.event_id&&s.operation===b.operation_id&&s.proof===p.proof&&Array.isArray(s.pairs)&&pairs(s.pairs)===pairs(b.roles)
 }
 if(p.kind==='review'){
  if(b.event_id!==t||!['WRITTEN','ERROR'].includes(b.outcome))return false;
  const s=await call('review',t);
  return s?.id===t&&s.status===b.outcome
 }
 if(p.kind==='revision'){
  if(b.root_id!==t||!Number.isInteger(b.rev))return false;
  const s=await call('revision',t);
  return s?.current?.root_id===t&&s.current.head_rev>=b.rev&&s.history.some(h=>h.request_id===p.req&&h.rev===b.rev&&h.action===b.action)
 }
 if(b.source_id!==t||!uuid(b.refund_id)||!uuid(b.review_request_id))return false;
 const s=await call('refund',t,b.review_request_id,b.refund_id),a=s?.decision;
 return s?.family?.source_id===t&&s.family.items.some(i=>i.id===b.refund_id&&i.source_rev===b.source_rev)&&
  a?.found===true&&a.kind==='review'&&a.target===b.refund_id&&a.request_id===b.review_request_id&&
  a.receipt?.event_id===b.refund_id&&a.receipt.request_id===b.review_request_id&&a.receipt.outcome==='WRITTEN'
}
function session({call,disk,current,shared,project}){
 const s=shared;
 const bound=()=>project()===instance;
 const gate=async(req,fn)=>{
  if(!uuid(req)||!bound())return 'binding';
  if(s.active.has(req))return 'busy';
  s.active.add(req);
  try{return await fn()}catch{return 'unverified'}finally{s.active.delete(req)}
 };
 async function persist(p){
  const k=v3+p.req,d=await disk.read();
  if(d[k]!=null&&!same(d[k],p))return 'collision';
  if(conflict(d,p))return 'check_first';
  if(!d[k])await disk.set(k,p);
  const after=await disk.read();
  if(!same(after[k],p)||conflict(after,p))return 'storage';
 }
 async function check(p){
  if(!valid(p)||!bound())return 'binding';
  let a;try{a=await call('lookup',p.req,p.digest)}catch{return 'unverified'}
  if(a?.req!==p.req||!bound())return 'unverified';
  if(['legacy','busy','collision','unknown'].includes(a.state))return a.state;
  if(a.digest!==p.digest)return 'unverified';
  if(a.state==='done'){
   try{if(!await effect(call,p,a.receipt))return 'history_only'}catch{return 'history_only'}
  }else if(a.state!=='closed'||a.receipt!==null)return 'unverified';
  if(!bound())return 'unverified';
  s.memory.delete(p.req);s.tickets.delete(p.req);
  try{
   const k=v3+p.req,d=await disk.read();
   if(d[k]!=null){
    if(!same(d[k],p)||!bound())return a.state+'_cleanup';
    await disk.set(k,null);
    if((await disk.read())[k]!=null)return a.state+'_cleanup';
   }
  }catch{return a.state+'_cleanup'}
  return a.state
 }
 async function send(p,mode,wire,token){
  let block;try{block=await persist(p)}catch{return 'storage'}
  if(block)return block;
  if(!bound()||current()!==token)return 'changed';
  try{
   if(mode==='close')await call('close',p.req,p.digest);
   else await call('execute',p.req,p.digest,wire);
  }catch{return 'uncertain'}
  return check(p)
 }
 function start({req,kind,target,wire,token}){
  if(!uuid(req)||token!==req||token!==current()||typeof wire!=='string'||!wire)return Promise.resolve('review');
  return gate(req,async()=>{
   if(s.sent.has(req))return 'check_first';
   const d=await disk.read();
   if(d[v3+req]!=null||conflict(d,{req,kind,target}))return 'check_first';
   if(!bound()||current()!==token)return 'changed';
   const a=await call('prepare',req,wire);
   if(a?.req!==req||a.kind!==kind||a.target!==target)return 'binding';
   const p=ref({...a,instance,version:1});
   if(!valid(p)||kind==='save'&&(JSON.parse(wire).open===true)!==!!p.opProof)return 'binding';
   if(!bound()||current()!==token)return 'changed';
   s.sent.add(req);s.memory.set(req,{p,wire});
   return send(p,'execute',wire,token)
  })
 }
 function recover(raw,mode='check',token=null,consent=false){
  if(!valid(raw))return Promise.resolve('binding');
  const p=ref(raw);
  return gate(p.req,async()=>{
   const ticket=s.tickets.get(p.req);s.tickets.delete(p.req);
   const v=current(),a=await check(p);
   if(a!=='unknown'||!bound())return a;
   if(mode==='check'){
    if(v&&v===current())s.tickets.set(p.req,{p,token:v});
    return a
   }
   if(!ticket||!same(ticket.p,p)||!v||v!==current()||token!==v||ticket.token!==v||consent!==true)return 'review';
   if(mode==='close')return send(p,'close',null,v);
   const m=s.memory.get(p.req);
   if(mode!=='repeat'||!m||!same(p,m.p))return 'review';
   const b=await call('prepare',p.req,m.wire);
   if(!same(p,{...b,instance,version:1}))return 'review';
   return send(p,'execute',m.wire,v)
  })
 }
 return {start,recover}
}

const shared=window.__logosT2R08 ||= state();
const disk={read:async()=>localStorage.values||{},set:async(k,p)=>{await localStorage.setValue(k,p)}};
async function call(n,...a){
 let query,scope;
 if(n==='prepare'){query=m10_t2_prepare;scope={r06_req:a[0],r06_wire:a[1]}}
 else if(n==='lookup'){query=m10_t2_lookup;scope={r06_req:a[0],r06_digest:a[1]}}
 else if(n==='execute'||n==='close'){query=m10_t2_act;scope={t8_mode:n,t8_req:a[0],t8_digest:a[1],t8_wire:a[2]??null}}
 else {query=m10_t2_effect;scope={t8_kind:n,t8_id:a[0],t8_review:a[1]??null,t8_refund:a[2]??null}}
 const r=await new Promise((ok,fail)=>{Promise.resolve(query.trigger({additionalScope:scope,onSuccess:ok,onFailure:fail})).catch(fail)});
 const raw=r?.data??r,col=Array.isArray(raw)?raw.map(x=>x.result):raw?.result;
 if(!Array.isArray(col)||col.length!==1||typeof col[0]!=='string')throw Error('response');
 return JSON.parse(col[0]);
}
const app=()=>typeof retoolContext==='undefined'||!retoolContext.appUuid||retoolContext.appUuid==='18ea4684-29de-11f1-b868-0b05f2d402b2'?instance:null;
const api=current=>session({call,disk,current,shared,project:app});
function message(result){
 if(result==='storage')return 'Memoria del dispositivo non disponibile. Controlla il riferimento in Eventi.';
 if(result==='changed'||result==='review')return 'La scheda è cambiata. Controlla i dati e verifica eventuali invii in Eventi.';
 if(result==='history_only')return 'Ricevuta presente. Verifica la versione attuale in Eventi prima di continuare.';
 if(result==='collision'||result==='legacy'||result==='binding')return 'Riferimento non riconosciuto. Controlla la richiesta prima di continuare.';
 if(result==='busy')return 'Operazione in corso. Attendi prima di verificarla.';
 return 'Apri Eventi e premi Verifica esito. Evita un nuovo invio.';
}
return {api,shared,inventory:()=>inventory(localStorage.values||{}),message,same,v3};
})();
function save({token,id=null,expectedJSON=null,eventJSON,open,before,after,op_pairs=null}){
 if(!token||typeof open!=='boolean'||typeof eventJSON!=='string'||!Array.isArray(before)||!Array.isArray(after)||
 (id===null?expectedJSON!==null:typeof expectedJSON!=='string')||(!open&&op_pairs!==null))throw Error('save');
 for(const s of [eventJSON,expectedJSON])if(s!==null){
  const event=JSON.parse(s); // solo validazione della forma
  if(!event||Object.keys(event).sort().join()!=='amount,entity_id,event_date,project_id,raw_input,reference_id,type,unit')throw Error('shape')
 }
 const wire=JSON.stringify({kind:'save',id,open,before,after,op_pairs}).slice(0,-1)+',"expected":'+(expectedJSON??'null')+',"event":'+eventJSON+'}';
 return {req:token,token,kind:'save',target:id,wire}
}

  const fresh8=()=>fingerprint()===initialFingerprint && liveSnapshotValid() && input_analysis_result.value?.readiness?.canConfirm===true;
  const last=T8.shared.form;
  if(last?.id===snapshot.id&&last.saved){warn("Bozza già registrata","Controlla la lista eventi prima di continuare.");return}
  const decisionToken=last?.id===snapshot.id&&last.fingerprint===initialFingerprint?last.token:
    (typeof uuid!=="undefined"&&uuid.v4?uuid.v4():crypto.randomUUID());
  T8.shared.form={id:snapshot.id,fingerprint:initialFingerprint,token:decisionToken};
  let saved,committedReference;
  try{
    const expectedEvent=wasEditMode?t3ReconcileOpeningSnapshot(originalEvent,await t3ReadEvent(originalEvent.id)):null;
const fields=sameOrdinaryContent && correlationMode!=="new"
 ? {...expectedEvent,reference_id:nextReference}
 : t3EventFields({...payload,reference_id:correlationMode==="new"?null:nextReference},payload.amount);
let before=t3EventLane?t3Pairs(t3EventLane.expected):[];
let after=t3EventLane?t3Pairs(t3EventLane.desired):[];
if(wasEditMode&&!t3EventLane) before=after=t3CurrentPairs(await t3LoadRoles("event",originalEvent.id));
if(fingerprint()!==initialFingerprint||!liveSnapshotValid()||(consent&&!consentIsCurrent()))throw Error('view_changed');
const command=save({
 token:decisionToken,id:wasEditMode?originalEvent.id:null,
 expectedJSON:expectedEvent===null?null:encodeEventForPostgres(expectedEvent),
 eventJSON:encodeEventForPostgres(fields),open:correlationMode==="new",
 before,after,op_pairs:t3OpenPairs
});

    if(consent&&!await consumeConsent())return;
    if(!fresh8()){warnFresh();return}
    const result=await T8.api(()=>fresh8()&&T8.shared.form?.token===decisionToken?decisionToken:null).start(command);
    if(!["done","done_cleanup"].includes(result)){
      if(!T8.shared.sent.has(decisionToken))T8.shared.form=null;
      warn("Salvataggio da controllare",T8.message(result));return
    }
    T8.shared.form={id:snapshot.id,token:decisionToken,saved:true};
    if(result==="done_cleanup")warn("Salvataggio confermato","Premi Verifica esito in Eventi per rimuovere il riferimento.");
    if(!fresh8()){await events_new.trigger();warn("Evento salvato","La schermata è cambiata. Controlla la lista eventi.");return}
    saved=fields;committedReference=fields.reference_id;
  }catch(e){warn("Controlla la bozza","Dati cambiati o non disponibili. Verifica le richieste in Eventi e riapri la bozza.");return}
  feedbackSummary.type=saved.type??"Da definire";
  feedbackSummary.date=formatFeedbackDate(saved.event_date);
  feedbackSummary.amount=formatFeedbackAmount(saved.amount,saved.unit);
  if (correlationMode === "new") feedbackSummary.operation = "Nuova correlazione aperta";
  else if (correlationMode === "remove") feedbackSummary.operation = "Correlazione rimossa";
  else if (committedReference) feedbackSummary.operation =
    selectedOperation?.id === committedReference ? selectedOperation.label : "Operazione associata";
// Mantieni il lock anche durante il reset e la transizione al feedback.
// Il finally è posto a fine handler per coprire entrambe le fasi.

window.__logosAnalysisEpoch = (window.__logosAnalysisEpoch || 0)+1;
await analysis_revision.setValue(String(window.__logosAnalysisEpoch));
if (window.__logosT3Compose || window.__logosT3Panel || window.__logosT3EventPending) {
  window.__logosT3Compose = null;
  if (window.__logosT3Panel) {
    window.__logosT3Panel = null;
    t3_roles_state.setValue(null);
  }
  const resolvedKey = (edit_mode.data === true ? "event:" + editing_event.data?.id : "new");
  if (window.__logosT3EventPending?.[resolvedKey]?.verified === true) {
    delete window.__logosT3EventPending[resolvedKey];
    t3_event_resolution.setValue(Object.fromEntries(Object.entries(window.__logosT3EventPending).map(([id,item]) => [id,item.verified === true])));
  }
}
await clearT2();
// RESET INPUT / SELECT PRIMA DEL FEEDBACK
// Motivo: input_home.setValue("") può attivare handler di change.
// Quindi il feedback va impostato come ultimo stato UI visibile.

if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

window.__logosOwnedInputWrite = {raw:"",epoch:window.__logosAnalysisEpoch};
await input_home.setValue("");
await input_raw.setValue("");

select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// MOSTRA FEEDBACK COME ULTIMO STATO UI
ui_state.setValue({
  ...ui_state.value,
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "success",
  view: "feedback",
  feedback_text: feedbackText,
  feedback_project: feedbackProject,
  feedback_summary: feedbackSummary
});

// ALLINEAMENTO CONTAINER ESPLICITO
container_home.setHidden(true);
container_input.setHidden(true);
container_events_list.setHidden(true);
container_feedback.setHidden(false);

// ora la lista legge il dato aggiornato
await events_new.trigger();

// reset edit mode dopo il salvataggio
if (wasEditMode) {
  window.__logos_edit_mode_value = false;
  await edit_mode.trigger();

  window.__logos_editing_event_value = null;
  await editing_event.trigger();
}

// --- AUTO RETURN AFTER FEEDBACK ---
// Nuovo evento: feedback breve → Home
// Modifica evento reale: feedback breve → Lista eventi
// Gestito qui per evitare conflitti con insert_event/update_event success handlers.

const returnViewAfterFeedback = wasEditMode ? "events" : "home";
const feedbackEpoch = window.__logosAnalysisEpoch;

if (window.__logos_feedback_timer) {
  clearTimeout(window.__logos_feedback_timer);
  window.__logos_feedback_timer = null;
}

window.__logos_feedback_timer = setTimeout(() => {
  if (window.__logosAnalysisEpoch !== feedbackEpoch) return;
  ui_state.setValue({
    ...ui_state.value,
    view: returnViewAfterFeedback,
    parsed: {
      amount: null,
      unit: null,
      event_date: null
    },
    status: "idle",
    feedback_text: null,
    feedback_project: null,
    feedback_summary: null
  });

  container_feedback.setHidden(true);
  container_input.setHidden(true);

  if (returnViewAfterFeedback === "events") {
    container_home.setHidden(true);
    container_events_list.setHidden(false);
  } else {
    container_events_list.setHidden(true);
    container_home.setHidden(false);
  }

  window.__logos_feedback_timer = null;
}, 1800);
} finally {
  window.__logosEventConfirmPending = false;
  }
````

#### m10_flow.query · R11

Il commento iniziale R10 è ereditato dal codice T1. Il blocco qui sotto riproduce il valore R11, incluse le modifiche T2. Per il confronto storico vedere [Postimage R10](#postimage-r10).

31842 byte · SHA-256 `a4e53356fe50f65e6fc11c0f765821f9d41ceea16669cb78c57f0575674e15e9`

````javascript
// LOGOS M10/T1 R10 — Eventi
const a=typeof m10_action_ui==="string"?m10_action_ui:"";
if(!a || window.__logosM10Busy)return;
window.__logosM10Busy=true;
const S=m10_panel.value||{}, c=S.detail?.current, f=S.detail?.family;
const tell=(title,description="",notificationType="warning")=>utils.showNotification({title,description,notificationType,duration:7});
const show=async o=>{await m10_panel.setValue(o);try{await m10_box.scrollIntoView()}catch{}};
const fail=m=>{throw new Error(m)};
const call=async(q,s)=>{
 const r=!s.m10_request||s.m10_kind ? await q.trigger({additionalScope:s}) : await new Promise((ok,fail)=>{
   Promise.resolve(q.trigger({additionalScope:s,onSuccess:ok,onFailure:fail})).catch(fail);
 });
 const d=r?.data??r;
 const col=Array.isArray(d)?d.map(x=>x.result):d?.result;
 if(!Array.isArray(col)||col.length!==1||typeof col[0]!=="string")fail("Risposta assente o incompleta. Aggiorna la scheda.");
 return JSON.parse(col[0]);
};
const J=JSON.stringify, uid=()=>typeof uuid!=="undefined"&&uuid.v4?uuid.v4():crypto.randomUUID(), key="logos.page1.m10.pending.v1";
const date=x=>x?x.split("-").reverse().join("/"):"Senza data";
const val=x=>x.amount==null&&x.amount_exact==null?"":String(x.amount??x.amount_exact).replace(".",",")+" "+(x.unit||"");
const projects=projects_list.data||[],entities=entities_list.data||[];
const name=(list,id)=>id?(list.find(x=>x.id===id)?.name||id):"—";
const roles=x=>(x||[]).map(p=>name(entities,p.entity_id??p[0])+" · "+(p.role_code??p[1])).join(", ")||"—";
const line=x=>[date(x.event_date),x.type,val(x),x.raw_input].filter(Boolean).join(" · ");
const resultCount=n=>n===1?"1 evento caricato":n+" eventi caricati";
const resultLabel=x=>[x.type,val(x),x.raw_input].some(v=>String(v??"").trim())?line(x):date(x.event_date)+" · Evento senza descrizione";
const describe=x=>[line(x),"Progetto • "+name(projects,x.project_id),"Soggetto • "+name(entities,x.entity_id),"Ruoli • "+roles(x.pairs),x.reference_id?"Operazione • "+x.reference_id:""].filter(Boolean).join("\n");
const unsafe=id=>{const t=window.__logosT3EventPending?.["event:"+id];return t&&t.verified!==true};
const msg={CORRECT:"Correggi",CANCEL:"Annulla registrazione",RESTORE:"Ripristina",REFUND:"Registra rimborso",WRITTEN:"Approva",ERROR:"Scarta definitivamente"};
const prefix="logos.page1.m10.pending.v2.";
const pending=()=>{
 const storage=localStorage.values||{}, list=[], seen=new Set();
 const add=(p,k)=>{
  if(p==null)return;
  if(!p.req||!p.id||!["review","revision","refund"].includes(p.kind)||!msg[p.action]||
     (k!==key&&k!==prefix+p.req))fail("Riferimento in sospeso non leggibile. Non ripetere l’invio.");
  if(!seen.has(p.req)){seen.add(p.req);list.push(p)}
 };
 const own=window.__logosM10Pending;
 if(own)add(own,prefix+own.req);
 add(storage[key],key);
 for(const k of Object.keys(storage))if(k.startsWith(prefix))add(storage[k],k);
 return list;
};
const clear=async p=>{
 const k=prefix+p.req;
 if(localStorage.values?.[k]?.req===p.req||window.__logosM10Pending?.req===p.req)
  await localStorage.setValue(k,null);
 if(localStorage.values?.[key]?.req===p.req)await localStorage.setValue(key,null);
 if(window.__logosM10Pending?.req===p.req)window.__logosM10Pending=null;
};
const check=async p=>{
 const r=await call(m10_command_result,{m10_kind:p.kind,m10_request:p.req,m10_target:p.id}), b=r.receipt;
 if(!r.found||r.kind!==p.kind||r.request_id!==p.req||r.target!==p.id||b?.request_id!==p.req)return false;
 if(p.kind==="review"){
  if(b.event_id!==p.id||b.outcome!==p.action)return false;
  const z=await t3_read_event_exact.trigger({additionalScope:{t2_event_id:p.id}});
  const rows=Array.isArray(z)?z:z?.data;
  if(rows?.length!==1||rows[0].id!==p.id||rows[0].status!==p.action)return false;
  await events_new.trigger();
 }else{
  const fresh=await call(m10_fact_detail,{m10_id:p.id});
  if(fresh.current?.root_id!==p.id)return false;
  if(p.kind==="revision"&&(b.root_id!==p.id||b.action!==p.action||b.rev!==p.rev+1||fresh.current.head_rev<b.rev))return false;
  if(p.kind==="refund"&&(b.source_id!==p.id||!b.refund_id||!fresh.family?.items?.some(x=>x.id===b.refund_id)))return false;
 }
 await clear(p);
 if(!S.stage||S.token===p.req)await show(null);
 tell("Operazione verificata",msg[p.action]+" · ricevuta confermata.","success");return true;
};
// M10/T2 R08 · stesso adattatore nei due flussi, una sola memoria di pagina.
const T8=(()=>{
const instance='utvwefciuxtwoqvvcwel',ns='logos.page1.m10.pending.',v3=ns+'v3.';
const uuid=x=>typeof x==='string'&&/^[a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}$/.test(x);
const valid=p=>p&&p.version===1&&p.instance===instance&&uuid(p.req)&&
 ['save','review','refund','revision'].includes(p.kind)&&(uuid(p.target)||p.kind==='save'&&p.target===null)&&
 /^t2v1:[a-f0-9]{64}:[a-f0-9]{64}$/.test(p.digest)&&
 (p.opProof==null||p.kind==='save'&&/^[0-9a-f]{64}$/.test(p.opProof))&&
 (p.kind==='save'?/^[0-9a-f]{64}$/.test(p.proof):p.proof===null);
const ref=p=>Object.freeze({version:p.version,instance:p.instance,req:p.req,kind:p.kind,target:p.target,digest:p.digest,proof:p.proof,opProof:p.opProof??null});
const same=(a,b)=>valid(a)&&valid(b)&&JSON.stringify(ref(a))===JSON.stringify(ref(b));
const pairs=x=>JSON.stringify(x.map(r=>Array.isArray(r)?r:[r.entity_id,r.role_code]).sort());
const state=()=>({active:new Set(),sent:new Set(),memory:new Map(),tickets:new Map()});
function inventory(d){
 const result={pending:[],legacy:[],invalid:[]};
 for(const [k,p] of Object.entries(d)){
  if(p==null||!k.startsWith(ns))continue;
  if(valid(p)&&k===v3+p.req)result.pending.push(ref(p));
  else if((k===ns+'v1'||k===ns+'v2.'+p?.req)&&uuid(p?.req)&&uuid(p?.id))result.legacy.push(k);
  else result.invalid.push(k);
 }
 return result
}
function conflict(d,p){
 const {pending,legacy,invalid}=inventory(d);
 return invalid.length||legacy.length||pending.some(q=>!same(q,p)&&
  (q.req===p.req||q.target===null||p.target===null||q.target===p.target||
   ['refund','revision'].includes(q.kind)&&['refund','revision'].includes(p.kind)))
}
async function effect(call,p,b){
 if(!b||b.kind!==p.kind||b.target!==p.target||b.request_id!==p.req)return false;
 const t=p.target;
 if(p.kind==='save'){
  if(!uuid(b.event_id)||(t&&b.event_id!==t)||!Array.isArray(b.roles))return false;
  const s=await call(p.opProof?'save_open':'save',b.event_id);
  if(p.opProof&&(!uuid(b.operation_id)||b.operation_id===b.event_id||s?.opProof!==p.opProof))return false;
  return s?.status==='NEW'&&s.id===b.event_id&&s.operation===b.operation_id&&s.proof===p.proof&&Array.isArray(s.pairs)&&pairs(s.pairs)===pairs(b.roles)
 }
 if(p.kind==='review'){
  if(b.event_id!==t||!['WRITTEN','ERROR'].includes(b.outcome))return false;
  const s=await call('review',t);
  return s?.id===t&&s.status===b.outcome
 }
 if(p.kind==='revision'){
  if(b.root_id!==t||!Number.isInteger(b.rev))return false;
  const s=await call('revision',t);
  return s?.current?.root_id===t&&s.current.head_rev>=b.rev&&s.history.some(h=>h.request_id===p.req&&h.rev===b.rev&&h.action===b.action)
 }
 if(b.source_id!==t||!uuid(b.refund_id)||!uuid(b.review_request_id))return false;
 const s=await call('refund',t,b.review_request_id,b.refund_id),a=s?.decision;
 return s?.family?.source_id===t&&s.family.items.some(i=>i.id===b.refund_id&&i.source_rev===b.source_rev)&&
  a?.found===true&&a.kind==='review'&&a.target===b.refund_id&&a.request_id===b.review_request_id&&
  a.receipt?.event_id===b.refund_id&&a.receipt.request_id===b.review_request_id&&a.receipt.outcome==='WRITTEN'
}
function session({call,disk,current,shared,project}){
 const s=shared;
 const bound=()=>project()===instance;
 const gate=async(req,fn)=>{
  if(!uuid(req)||!bound())return 'binding';
  if(s.active.has(req))return 'busy';
  s.active.add(req);
  try{return await fn()}catch{return 'unverified'}finally{s.active.delete(req)}
 };
 async function persist(p){
  const k=v3+p.req,d=await disk.read();
  if(d[k]!=null&&!same(d[k],p))return 'collision';
  if(conflict(d,p))return 'check_first';
  if(!d[k])await disk.set(k,p);
  const after=await disk.read();
  if(!same(after[k],p)||conflict(after,p))return 'storage';
 }
 async function check(p,recovering=false){
  if(!valid(p)||!bound())return 'binding';
  let a;try{a=await call('lookup',p.req,p.digest)}catch{return 'unverified'}
  if(a?.req!==p.req||!bound())return 'unverified';
  if(['legacy','busy','collision','unknown'].includes(a.state))return a.state;
  if(a.digest!==p.digest)return 'unverified';
  let outcome=a.state;
  if(a.state==='done'){
   try{
    const b=a.receipt;
    let verified;
    try{verified=await effect(call,p,b)}catch{verified=false}
    if(!verified){
     // R11 · solo nel recupero, una bozza già decisa non compare più in open_review.
     if(!recovering||p.kind!=='save'||b?.kind!=='save'||b.request_id!==p.req||b.target!==p.target||
        !uuid(b.event_id)||(p.target&&b.event_id!==p.target)||!Array.isArray(b.roles))return 'history_only';
     const now=await call('review',b.event_id);
     if(now?.id!==b.event_id||!['WRITTEN','ERROR'].includes(now.status))return 'history_only';
     outcome='done_'+now.status;
    }
   }catch{return 'history_only'}
  }else if(a.state!=='closed'||a.receipt!==null)return 'unverified';
  if(!bound())return 'unverified';
  s.memory.delete(p.req);s.tickets.delete(p.req);
  try{
   const k=v3+p.req,d=await disk.read();
   if(d[k]!=null){
    if(!same(d[k],p)||!bound())return a.state+'_cleanup';
    await disk.set(k,null);
    if((await disk.read())[k]!=null)return a.state+'_cleanup';
   }
  }catch{return a.state+'_cleanup'}
  return outcome
 }
 async function send(p,mode,wire,token){
  let block;try{block=await persist(p)}catch{return 'storage'}
  if(block)return block;
  if(!bound()||current()!==token)return 'changed';
  try{
   if(mode==='close')await call('close',p.req,p.digest);
   else await call('execute',p.req,p.digest,wire);
  }catch{return 'uncertain'}
  return check(p)
 }
 function start({req,kind,target,wire,token}){
  if(!uuid(req)||token!==req||token!==current()||typeof wire!=='string'||!wire)return Promise.resolve('review');
  return gate(req,async()=>{
   if(s.sent.has(req))return 'check_first';
   const d=await disk.read();
   if(d[v3+req]!=null||conflict(d,{req,kind,target}))return 'check_first';
   if(!bound()||current()!==token)return 'changed';
   const a=await call('prepare',req,wire);
   if(a?.req!==req||a.kind!==kind||a.target!==target)return 'binding';
   const p=ref({...a,instance,version:1});
   if(!valid(p)||kind==='save'&&(JSON.parse(wire).open===true)!==!!p.opProof)return 'binding';
   if(!bound()||current()!==token)return 'changed';
   s.sent.add(req);s.memory.set(req,{p,wire});
   return send(p,'execute',wire,token)
  })
 }
 function recover(raw,mode='check',token=null,consent=false){
  if(!valid(raw))return Promise.resolve('binding');
  const p=ref(raw);
  return gate(p.req,async()=>{
   const ticket=s.tickets.get(p.req);s.tickets.delete(p.req);
   const v=current(),a=await check(p,true);
   if(a!=='unknown'||!bound())return a;
   if(mode==='check'){
    if(v&&v===current())s.tickets.set(p.req,{p,token:v});
    return a
   }
   if(!ticket||!same(ticket.p,p)||!v||v!==current()||token!==v||ticket.token!==v||consent!==true)return 'review';
   if(mode==='close')return send(p,'close',null,v);
   const m=s.memory.get(p.req);
   if(mode!=='repeat'||!m||!same(p,m.p))return 'review';
   const b=await call('prepare',p.req,m.wire);
   if(!same(p,{...b,instance,version:1}))return 'review';
   return send(p,'execute',m.wire,v)
  })
 }
 return {start,recover}
}

const shared=window.__logosT2R08 ||= state();
const disk={read:async()=>localStorage.values||{},set:async(k,p)=>{await localStorage.setValue(k,p)}};
async function call(n,...a){
 let query,scope;
 if(n==='prepare'){query=m10_t2_prepare;scope={r06_req:a[0],r06_wire:a[1]}}
 else if(n==='lookup'){query=m10_t2_lookup;scope={r06_req:a[0],r06_digest:a[1]}}
 else if(n==='execute'||n==='close'){query=m10_t2_act;scope={t8_mode:n,t8_req:a[0],t8_digest:a[1],t8_wire:a[2]??null}}
 else {query=m10_t2_effect;scope={t8_kind:n,t8_id:a[0],t8_review:a[1]??null,t8_refund:a[2]??null}}
 const r=await new Promise((ok,fail)=>{Promise.resolve(query.trigger({additionalScope:scope,onSuccess:ok,onFailure:fail})).catch(fail)});
 const raw=r?.data??r,col=Array.isArray(raw)?raw.map(x=>x.result):raw?.result;
 if(!Array.isArray(col)||col.length!==1||typeof col[0]!=='string')throw Error('response');
 return JSON.parse(col[0]);
}
const app=()=>typeof retoolContext==='undefined'||!retoolContext.appUuid||retoolContext.appUuid==='18ea4684-29de-11f1-b868-0b05f2d402b2'?instance:null;
const api=current=>session({call,disk,current,shared,project:app});
function message(result){
 if(result==='storage')return 'Memoria del dispositivo non disponibile. Controlla il riferimento in Eventi.';
 if(result==='changed'||result==='review')return 'La scheda è cambiata. Controlla i dati e verifica eventuali invii in Eventi.';
 if(result==='history_only')return 'Ricevuta presente. Verifica la versione attuale in Eventi prima di continuare.';
 if(result==='collision'||result==='legacy'||result==='binding')return 'Riferimento non riconosciuto. Controlla la richiesta prima di continuare.';
 if(result==='busy')return 'Operazione in corso. Attendi prima di verificarla.';
 return 'Apri Eventi e premi Verifica esito. Evita un nuovo invio.';
}
// R09 · solo il riferimento. Il comando originale non lascia la pagina.
const pack=p=>['LOGOS3',p.instance,p.req,p.kind,p.target||'',p.digest,p.proof||'',p.opProof||''].join('|');
function unpack(code){
 const [,instance,req,kind,target,digest,proof,opProof]=code.split('|');
 const p={version:1,instance,req,kind,target:target||null,digest,proof:proof||null,opProof:opProof||null};
 if(!valid(p)||pack(p)!==code)fail("Codice incompleto o di un’altra app. Copialo di nuovo.");
 return ref(p)
}
return {api,shared,pack,unpack,inventory:()=>inventory(localStorage.values||{}),message,same,v3};
})();
// R06 · raccordo a R05-A. Non genera una nuova decisione per il secondo tocco.
function scaled(value){
 if(typeof value!=='string'||!/^\d+(?:\.\d{1,4})?$/.test(value))throw Error('decimal');
 const [i,f='']=value.split('.');return BigInt(i+f.padEnd(4,'0'))
}
function reviewPanel(S){
 const f=S.detail?.family;
 if(S.kind!=='refund')return null;
 if(!f||f.source_id!==S.id||!Array.isArray(f.items))throw Error('family');
 const n=scaled(S.patch.amount);
 if(n<=0n||n>scaled(f.remaining))throw Error('remaining');
 if(!f.items.some(i=>i.active===true&&scaled(i.amount)===n))return null;
 const euro=x=>x.replace('.',',')+' €';
 return {label:'Confermo un altro rimborso',text:'È già presente un rimborso di '+euro(S.patch.amount)+'. Totale rimborsato '+euro(f.refunded)+'. Residuo prima di questo invio '+euro(f.remaining)+'.'}
}
function decision(S,clicked,ack=false){
 if(!Number.isFinite(S.at)||Date.now()-S.at<700||Date.now()-S.at>120000)throw Error('expired');
 if(S.stage!=='confirm'||!S.token||S.token!==clicked)throw Error('view');
 const {kind,id}=S,c=S.detail?.current,f=S.detail?.family;
 let body;
 if(kind==='review'&&S.seen?.id===id&&['ERROR','WRITTEN'].includes(S.action))
  body={kind,id,status:S.action,seen:S.seen};
 else if(kind==='revision'&&c?.root_id===id&&f?.seen&&['CORRECT','CANCEL','RESTORE'].includes(S.action))
  body={kind,id,expected:c.head_rev,action:S.action,patch:S.patch,reason:S.reason??null,family:f?.seen??null};
 else if(kind==='refund'&&f?.source_id===id){
  const again=!!reviewPanel(S);
  if(again&&ack!==true)throw Error('explicit_ack_required');
  body={kind,id,seen:f.seen,input:S.patch,again};
 }else throw Error('decision');
 return {req:clicked,token:clicked,kind,target:id,wire:JSON.stringify(body)}
}
// eventJSON e expectedJSON sono già prodotti da encodeEventForPostgres.
// Non convertire gli importi in Number. I sotto-oggetti vengono inseriti senza ricodifica.

const finishT2=async(p,result)=>{
 const done=result.startsWith("done"),cleanup=result.endsWith("_cleanup");
 if(done||result.startsWith("closed")){
   if(p.kind==="save"&&T8.shared.form?.token===p.req){
    if(done)T8.shared.form={id:T8.shared.form.id,token:p.req,saved:true};
    else T8.shared.form=null;
   }
   if((S.recovery||S.token===p.req)&&S.token===m10_panel.value?.token)await show(null);
   if(done&&(p.kind==="save"||p.kind==="review"))await events_new.trigger();
   if(result==="done_WRITTEN"||result==="done_ERROR"){
    tell("Salvataggio confermato",result==="done_WRITTEN"?"La bozza è già stata approvata. La trovi in Archivio eventi.":"La bozza è già stata scartata. La trovi tra gli scarti.","info");
    return true
   }
   tell(done?"Operazione verificata":"Richiesta chiusa senza effetti",cleanup?"Verifica ancora per rimuovere il riferimento.":done?"Registrazione confermata.":"Un invio tardivo sarà ignorato.","success");
   return true
 }
 return false
};
const presentT2=async(p,token,repeat,remote=false)=>{
 const brief=({save:"Salvataggio bozza",review:"Decisione sulla bozza",revision:"Rettifica",refund:"Rimborso"})[p.kind];
 const frozen=T8.shared.memory.get(p.req);
 let note="";
 if(frozen&&T8.same(frozen.p,p)){
   const d=JSON.parse(frozen.wire),v=d.event||d.input||d.patch||d.seen;
   note=[msg[d.action]||msg[d.status],v?.raw_input?.slice(0,120)].filter(Boolean).join(" · ");
 }
 const title=repeat?"Ripresenta richiesta":"Blocca invio tardivo";
 const text=[brief+" · "+p.req.slice(0,8),note,remote?"Da un altro dispositivo. Nessuna registrazione trovata.":"Nessuna registrazione trovata.",repeat?"Conferma per ripresentare gli stessi dati una sola volta. Per rinunciare, scegli Blocca invio tardivo.":"Conferma per impedire che la richiesta venga eseguita in ritardo. Se è già arrivata, vedrai l’esito e la registrazione resterà valida."].filter(Boolean).join("\n");
 await show({stage:"confirm",title,text,previous:repeat?true:null,token,at:Date.now(),ref:p,remote,recovery:repeat?"repeat":"close"});
};
const recoverT2=async(remoteRef=null)=>{
 const {pending:list,invalid}=T8.inventory();
 if(remoteRef&&(invalid.length||list.length))fail("Verifica prima la richiesta su questo dispositivo.");
 if(!remoteRef&&!list.length){if(invalid.length){tell("Riferimento non leggibile","Controlla la scheda prima di inviare di nuovo.");return true}return false}
 const p=remoteRef||list[0],token=uid();
 const result=await T8.api(()=>token).recover(p);
 if(await finishT2(p,result))return true;
 if(result==="unknown"){
  const frozen=T8.shared.memory.get(p.req);
  await presentT2(p,token,!remoteRef&&!!frozen&&T8.same(frozen.p,p),!!remoteRef);
 }else if(!remoteRef&&result==="unverified"){
  await show({stage:"transfer",title:"Esito non disponibile",text:"Riprova dopo aver chiuso questa scheda o copia il codice per verificare da un altro dispositivo.",ref:p,token});
 }else tell("Verifica esito",remoteRef?"Verifica non conclusa. Controlla il codice e la connessione.":T8.message(result));
 return true
};
const chooseT2=async()=>{
 if(a==="close")return false;
 if(!S.ref||S.token!==m10_token_ui||m10_panel.value?.token!==S.token||(!S.remote&&!T8.same(localStorage.values?.[T8.v3+S.ref.req],S.ref))){
  tell("Riferimento cambiato","Premi Verifica esito.");return true
 }
 if(a==="back"&&S.recovery==="repeat"){
  const token=uid(),ticket=T8.shared.tickets.get(S.ref.req);
  if(!ticket||ticket.token!==S.token){tell("Premi Verifica esito");return true}
  T8.shared.tickets.set(S.ref.req,{...ticket,token});
  await presentT2(S.ref,token,false);return true
 }
 if(a!=="send"||Date.now()-S.at<700||Date.now()-S.at>120000){tell("Premi Verifica esito");return true}
 const res=await T8.api(()=>m10_panel.value?.token).recover(S.ref,S.recovery,S.token,true);
 if(!await finishT2(S.ref,res)){await show(null);tell("Verifica esito",T8.message(res))}
 return true
};
let sent=false;
try{
 if(a==="check"){
  if((S.recovery||S.stage==="transfer")&&!S.remote&&S.ref){
   if(!T8.same(localStorage.values?.[T8.v3+S.ref.req],S.ref))fail("Riferimento cambiato. Chiudi e verifica di nuovo.");
   try{await utils.copyToClipboard(T8.pack(S.ref))}catch{fail("Copia non riuscita. Consenti l’accesso agli appunti.")}
   tell("Codice copiato","Sul tuo altro dispositivo apri Archivio eventi, incolla nella ricerca e premi Cerca.","success");
   return
  }
  const all=pending();
  if(!all.length && await recoverT2())return;
  if(!all.length){tell("Nessuna richiesta in sospeso");return}
  const missing=[];
  for(const p of all){
   try{if(!await check(p))missing.push(p.req)}
   catch{missing.push(p.req)}
  }
  if(missing.length)tell("Esito ancora da verificare","Non ripetere l’invio. In sospeso: "+missing.length+" · "+missing[0]);
  return;
 }
 if(pending().length)fail("Prima di continuare premi Verifica esito. Se il pulsante manca, ricarica la pagina. Nessun nuovo invio.");
 if(S.recovery&&await chooseT2())return;
 if(a==="close"){await show(null);return}
 if(a==="WRITTEN"||a==="ERROR"){
  const row=m10_item_ui;
  if(S.stage)fail("Chiudi prima la scheda aperta sopra l’elenco.");
  if(!row?.id||row.status!=="NEW"||unsafe(row.id))fail("Verifica il salvataggio prima di procedere.");
  const x=await call(m10_open_review,{m10_id:row.id});
  if(x?.status!=="NEW"||x.snapshot_format!==1||!x.aux_digest||!Array.isArray(x.pairs)||["id","raw_input","type","unit","event_date","project_id","entity_id","reference_id","updated_at"].some(k=>x[k]!==row[k])||x.amount_exact!==row.t3_amount_exact){
   await events_new.trigger();fail("Evento cambiato. Rileggi la scheda aggiornata.");
  }
  if(a==="WRITTEN"&&(!x.type||!x.raw_input?.trim()||((x.type!=="Evento"||x.unit!==null||x.amount_exact!==null)&&(!x.unit||x.amount_exact===null))))fail("Usa Modifica per completare la bozza.");
  const warning=a==="ERROR"?"Lo scarto è definitivo. Non potrai ripristinare questa bozza.":[x.type==="Evento"?"Solo informativo. Escluso da incassi, spese e tempo.":"",!x.event_date?"Senza data. Escluso dai riepiloghi per periodo.":""].filter(Boolean).join("\n");
  await show({stage:"confirm",title:msg[a],text:describe(x)+"\n"+warning,action:a,seen:x,kind:"review",id:x.id,at:Date.now(),token:uid()});return
 }
 if(a==="browse"||a==="more"){
  const mode=m10_filter.value||"active",term=(m10_searchbox.value||"").trim(),more=a==="more";
  if(!more&&term.startsWith("LOGOS3|")){
   const p=T8.unpack(term);
   await recoverT2(p);
   await m10_searchbox.setValue("");
   return
  }
  if(more&&(mode!==S.mode||term!==S.term))fail("Filtri cambiati. Premi Cerca.");
  const old=more?S.rows:[], offset=more?S.offset:0;
  let rows=[],next=false;
  if(mode==="discard"){
   const z=await m10_discarded.trigger({additionalScope:{m10_offset:offset}});
   const d=Array.isArray(z)?z:z?.data;
   if(!Array.isArray(d)||d.some(x=>x.status!=="ERROR"))fail("Elenco scarti non disponibile.");
   rows=d.slice(0,25).map(x=>({...x,root_id:x.id}));next=d.length>25;
  }else{
   const ids=list=>J(term?list.filter(x=>String(x.name).toLowerCase().includes(term.toLowerCase())).map(x=>x.id):[]);
   const d=await call(m10_list_facts,{m10_active:mode==="active",m10_after:old.at(-1)?.root_id??null,m10_search:term,m10_projects:ids(projects),m10_entities:ids(entities)});
   if(!d.cursor_valid||!Array.isArray(d.rows))fail("Elenco cambiato. Premi Cerca per aggiornarlo.");
   rows=d.rows;next=d.more;
  }
  const all=[...old,...rows].map(x=>({...x,label:(x.refund_of?"Rimborso · ":"")+resultLabel(x)}));
  if(new Set(all.map(x=>x.root_id)).size!==all.length)fail("Elenco cambiato. Riparti da Cerca.");
  if(!more)await m10_pick.clearValue();
  await show({stage:"list",mode,term,rows:all,offset:offset+rows.length,more:next,title:({active:"Registrati",cancel:"Annullati",discard:"Scartati"})[mode],text:all.length?resultCount(all.length)+(next?" · altri disponibili":""):"Nessun evento trovato."});return
 }
 if(a==="back"&&S.stage==="detail"&&Array.isArray(S.rows)){
  const {rows,mode,term,offset,more}=S;
  await show({stage:"list",rows,mode,term,offset,more,title:({active:"Registrati",cancel:"Annullati",discard:"Scartati"})[mode],text:resultCount(rows.length)+(more?" · altri disponibili":"")});return
 }
 if(a==="detail"||a==="refresh"){
  const choice=typeof m10_item_ui==="undefined"?null:m10_item_ui;
  if(a==="detail"&&choice!=null&&(S.stage!=="list"||!choice.root_id||
    choice.mode!==S.mode||choice.term!==S.term||choice.offset!==S.offset||
    (m10_filter.value||"active")!==S.mode||
    (S.mode!=="discard"&&(m10_searchbox.value||"").trim()!==S.term))){
    fail("I risultati sono cambiati. Premi Cerca e scegli di nuovo.");
  }
  const id=a==="refresh"?S.id:(choice==null?m10_pick.value:choice.root_id);
  const row=S.rows?.find(x=>x.root_id===id);
  if(!row)fail("Seleziona un evento.");
  if(S.mode==="discard"){await show({...S,stage:"detail",id,title:"Scarto definitivo",text:line(row)+"\nNon ripristinabile."});return}
  const d=await call(m10_fact_detail,{m10_id:id});
  if(d?.current?.root_id!==id||!d.family?.seen||!Array.isArray(d.history))fail("Dettaglio incompleto.");
  const x=d.current,y=d.family;
  const st={available:"disponibile",full:"completato",excess:"importo in eccesso",inconsistent:"dati incoerenti",cancelled:"origine annullata",ineligible:"non previsto"};
  const notes=[describe(x),y.source_id!==id?"Rimborso collegato a "+y.source_id:"",y.state!=="ineligible"?"Rimborsi • "+st[y.state]+(y.remaining!=null?" · residuo "+y.remaining+" €":"")+(y.excess?" · eccedenza "+y.excess+" €":""):"",...(y.items||[]).map(h=>(h.active?"↳ ":"Annullato · ")+line({...h,event_date:h.date,unit:"euro"})+" · "+h.id.slice(0,8))].filter(Boolean).join("\n");
  await show({...S,stage:"detail",id,detail:d,title:(x.active?"Registrato":"Annullato")+" · versione "+x.head_rev,text:notes,summary:notes});return
 }
 if(a==="history"&&c){
  const hist=S.detail.history.map(h=>"v"+h.rev+" · "+msg[h.action]+" · "+new Date(h.recorded_at).toLocaleString("it-IT",{timeZone:"Europe/Rome"})+(h.reason?"\n"+h.reason:"")+"\n"+Object.entries(h.changes||{}).map(([k,v])=>({raw_input:"Testo",amount:"Valore",type:"Tipo",unit:"Unità",event_date:"Data",pairs:"Ruoli",project_id:"Progetto",entity_id:"Soggetto"}[k]||k)+" • "+(k==="pairs"?roles(v):k==="entity_id"?name(entities,v):k==="project_id"?name(projects,v):v??"—")).join("\n"));
  await show({...S,stage:"history",title:"Originale e storico",text:[describe(S.detail.original),...hist].join("\n\n")});return
 }
 if(a==="back"){await show(S.previous||{...S,stage:"detail",title:"Dettaglio",text:S.summary});return}
 if(["CORRECT","CANCEL","RESTORE","REFUND"].includes(a)&&c&&S.stage==="detail"){
  if(c.active===(a==="RESTORE")||a==="REFUND"&&(f.source_id!==c.root_id||f.state!=="available"))fail("Azione non disponibile.");
  const refund=a==="REFUND", edit=refund||a==="CORRECT";
  let catalog=[];
  if(edit){
   const z=await t3_role_catalog.trigger({additionalScope:{t3_scope:"event"}});
   const data=z?.data??z;
   catalog=Array.isArray(data)?data:data.code.map((code,i)=>({code,label:data.label[i]}));
   await Promise.all([m10_input.setValue(refund?"Rimborso · "+c.raw_input:c.raw_input),m10_type.setValue(refund?(c.type==="Incasso"?"Spesa":"Incasso"):c.type),m10_amount.setValue(refund?"":(c.amount??"")),m10_date.setValue(refund?"":date(c.event_date).replace("Senza data","")),m10_project.setValue(c.project_id||"none"),m10_entity.setValue(c.entity_id||"none")]);
  }
  await m10_reasonbox.setValue("");
  await show({...S,stage:"edit",action:a,title:msg[a],text:S.summary,edit,refund,catalog,pairs:c.pairs||[]});return
 }
 if(["add","remove"].includes(a)&&S.stage==="edit"){
  let pairs=[...S.pairs];
  if(a==="add"){
   const entity_id=m10_person.value,role_code=m10_role.value;
   if(!entity_id||!role_code||pairs.some(p=>p.entity_id===entity_id&&p.role_code===role_code))fail("Seleziona un soggetto e un ruolo non ancora presenti.");
   pairs.push({entity_id,role_code});
  }else{
   if(!m10_pair.value)fail("Scegli la partecipazione da togliere.");
   pairs=pairs.filter(p=>p.entity_id+"|"+p.role_code!==m10_pair.value);
  }
  await show({...S,pairs});return
 }
 if(a==="preview"&&S.stage==="edit"&&c){
  const reason=m10_reasonbox.value?.trim()||null,patch={};
  if(S.edit){
   const raw_input=m10_input.value,type=S.refund?(c.type==="Incasso"?"Spesa":"Incasso"):m10_type.value;
   if(!raw_input?.trim()||!["Spesa","Incasso","Tempo","Evento"].includes(type))fail("Verifica descrizione e tipo.");
   let amount=m10_amount.value?.trim().replace(",",".")||null;
   const unit=type==="Evento"?null:type==="Tempo"?"minuti":"euro";
   if(!unit&&amount)fail("Per un evento informativo svuota il valore.");
   if(unit&&(!(unit==="minuti"?/^\d+$/:/^\d+(?:\.\d{1,4})?$/).test(amount||"")||!/[1-9]/.test(amount)))fail(unit==="minuti"?"Indica minuti interi positivi.":"Indica euro positivi fino a quattro decimali.");
   const raw=m10_date.value?.trim(),event_date=raw?raw.split("/").reverse().join("-"):null;
   if(raw&&(!/^\d{2}\/\d{2}\/\d{4}$/.test(raw)||!Number.isFinite(Date.parse(event_date))||new Date(event_date).toISOString().slice(0,10)!==event_date))fail("Data non valida. Usa gg/mm/aaaa.");
   if(event_date&&event_date>new Intl.DateTimeFormat("sv-SE",{timeZone:"Europe/Rome",year:"numeric",month:"2-digit",day:"2-digit"}).format(new Date()))fail("La data è futura.");
   const link=v=>v==="none"?null:v||fail("Conferma i collegamenti o scegli Nessuno.");
   const fields={raw_input,amount,event_date,project_id:link(m10_project.value),entity_id:link(m10_entity.value),pairs:S.pairs};
   if(S.refund){
    const decimals=v=>BigInt(v.split(".")[0]+(v.split(".")[1]||"").padEnd(4,"0"));
    if(decimals(amount)>decimals(f.remaining))fail("Il rimborso supera il residuo.");
    if(event_date&&f.event_date&&event_date<f.event_date)fail("La data precede il fatto originale.");
    Object.assign(patch,fields);
   }else{
    for(const [k,v] of Object.entries({...fields,type,unit}))if(J(v)!==J(c[k]))patch[k]=v;
    if(!Object.keys(patch).length)fail("Nessuna variazione da confermare.");
   }
  }
  const note=S.action==="CANCEL"?"Escludi questa registrazione dai conteggi. Lo storico rimane disponibile e potrai ripristinarla. I rimborsi collegati restano registrati.":S.action==="RESTORE"?"Riattiva l’ultima versione e il suo effetto sui conteggi.":(S.refund?"Rimborso collegato":"Dopo la correzione")+"\n"+describe({...c,...patch,...(S.refund?{type:c.type==="Incasso"?"Spesa":"Incasso",unit:"euro"}:{})});
  const duplicate=S.refund?reviewPanel({...S,kind:"refund",patch}):null;
  await show({...S,previous:S,stage:"confirm",kind:S.refund?"refund":"revision",patch,reason,again:!!duplicate,title:duplicate?"Altro rimborso":S.title,text:(duplicate?duplicate.text+"\nConferma solo se è un secondo rimborso.\n\n":"")+S.summary+"\n\n"+note+(reason?"\nMotivazione • "+reason:""),token:uid(),at:Date.now()});return
 }
 if(a==="send"&&S.stage==="confirm"&&S.token===m10_token_ui){
  if(Date.now()-S.at<700||Date.now()-S.at>120000)fail("Riapri la conferma e rileggi i dati.");
  if(unsafe(S.id))fail("Verifica il salvataggio prima di procedere.");
  const cmd=decision(S,m10_token_ui,S.again===true);
  sent=true;
  const result=await T8.api(()=>m10_panel.value?.token===S.token&&m10_panel.value?.stage==="confirm"&&!unsafe(S.id)?S.token:null).start(cmd);
  if(result==="done"||result==="done_cleanup"){
    if(S.kind==="review")await events_new.trigger();
    if(m10_panel.value?.token===S.token)await show(null);
    tell("Operazione verificata",result==="done"?msg[S.action]+" · ricevuta confermata.":"Premi Verifica esito per rimuovere il riferimento.","success");return
  }
  tell("Controlla la richiesta",T8.message(result));return;
 }
}catch(e){
 tell(sent?"Verifica esito":"Controlla la scheda",sent?"Invio da verificare. Non ripetere l’azione.":String(e?.message||e).slice(0,210));
}finally{window.__logosM10Busy=false}
````

#### m10_t2_prepare · R07-B

670 byte · SHA-256 `55ac237b4a28e213a42b5dfe52bc38d4a4326a93b1f4008399bbfcfea50be056`

````sql
with x as (select {{ r06_req }}::uuid r,{{ r06_wire }}::jsonb c)
 select jsonb_build_object('req',r,'kind',c->>'kind','target',c->>'id',
  'opProof',case when c->>'kind'='save' and c->>'open'='true' then
 encode(sha256(convert_to(coalesce((select jsonb_agg(jsonb_build_array(z.entity_id,z.role_code) order by z.entity_id,z.role_code collate "C") from jsonb_to_recordset(nullif(c->'op_pairs','null'::jsonb)) as z(entity_id uuid,role_code text)),'[]'::jsonb)::text,'UTF8')),'hex') end,
 'digest',logos_m10_api.t2_digest(r,c),
 'proof',case when c->>'kind'='save' then
 encode(sha256(convert_to(((c->'event')-'reference_id')::text,'UTF8')),'hex') end)::text result from x;
````

#### m10_t2_lookup · R07-B

89 byte · SHA-256 `337202d6d771996722d127a872c8cf8ab9b5a7980841e484e0974018d3b0118c`

````sql
select logos_m10_api.t2_lookup({{ r06_req }}::uuid,{{ r06_digest }}::text)::text result;
````

#### m10_t2_act · R08

124 byte · SHA-256 `1d9f3481398657c123095091f3208347614a4012deab19c7e5003126d5536318`

````sql
select logos_m10_api.t2_act({{ t8_mode }}::text,{{ t8_req }}::uuid,{{ t8_digest }}::text,{{ t8_wire }}::jsonb)::text result;
````

#### m10_t2_effect · R08

1819 byte · SHA-256 `6f0139c7fc036ce9dc37ee57720b02bd825d6c7c936b043fad05d0a0f52c584c`

````sql
select case {{ t8_kind }}::text
when 'save' then (with x as materialized (select logos_m10_api.open_review({{ t8_id }}::uuid) s)
 select jsonb_build_object('id',s->'id','status',s->'status','operation',s->'reference_id','pairs',s->'pairs',
 'proof',encode(sha256(convert_to(jsonb_build_object('raw_input',s->'raw_input','type',s->'type',
 'amount',(s->>'amount_exact')::numeric,'unit',s->'unit','event_date',s->'event_date',
 'project_id',s->'project_id','entity_id',s->'entity_id')::text,'UTF8')),'hex'))::text result from x)
when 'save_open' then (with x as materialized (select logos_m10_api.open_review({{ t8_id }}::uuid) s)
 select jsonb_build_object('id',s->'id','status',s->'status','operation',s->'reference_id','pairs',s->'pairs',
 'opProof',encode(sha256(convert_to(coalesce((select jsonb_agg(jsonb_build_array(z.entity_id,z.role_code) order by z.entity_id,z.role_code collate "C") from logos_t3.read_roles('operation',(s->>'reference_id')::uuid) z where z.valid_to is null),'[]'::jsonb)::text,'UTF8')),'hex'),
 'proof',encode(sha256(convert_to(jsonb_build_object('raw_input',s->'raw_input','type',s->'type',
 'amount',(s->>'amount_exact')::numeric,'unit',s->'unit','event_date',s->'event_date',
 'project_id',s->'project_id','entity_id',s->'entity_id')::text,'UTF8')),'hex'))::text result from x join public.operations o on o.id=(s->>'reference_id')::uuid)
when 'review' then (select jsonb_build_object('id',id,'status',status)::text result from public.events where id={{ t8_id }}::uuid)
when 'refund' then (select jsonb_build_object('family',logos_m10_api.fact_detail({{ t8_id }}::uuid)->'family',
 'decision',logos_m10_api.command_result('review',{{ t8_review }}::uuid,{{ t8_refund }}::uuid))::text result)
when 'revision' then (select logos_m10_api.fact_detail({{ t8_id }}::uuid)::text result)
end result;
````

#### m10_recover.hidden · R08

220 byte · SHA-256 `82c4ecdf1ed9b23ba7b553d7c1bc024d4e9a46984cd9995451d001f3ea8bfc9d`

````text
{{ !((localStorage.values?.["logos.page1.m10.pending.v1"] || Object.entries(localStorage.values||{}).some(([k,v])=>(k.startsWith("logos.page1.m10.pending.v2.")||k.startsWith("logos.page1.m10.pending.v3."))&&v!=null))) }}
````

#### m10_back.text e ariaLabel · R08

139 byte · SHA-256 `d8a0d114deed4c0a74b073068f22cf26a74ceb6ad7bb0584a4cb8a9941fbb847`

````text
{{ m10_panel.value?.recovery==="repeat" ? "Blocca invio tardivo" : m10_panel.value?.stage==="detail" ? "Torna ai risultati" : "Indietro" }}
````

#### m10_recover.text e ariaLabel · R09

136 byte · SHA-256 `a2d029223340e5217fba2ef3af586b2f76eeb85ba5e376be0c2a2757b5952dbc`

````text
{{ (m10_panel.value?.recovery || m10_panel.value?.stage==="transfer") && !m10_panel.value?.remote ? "Copia codice" : "Verifica esito" }}
````

### Postimage R10

**Storico M10/T1.** Per il flusso e le proprietà sostituite vale [T2](#sorgenti-t2).

Fonte `LOGOS_M10_T1_R10_RICEVUTA_20261229.json`, campi `m10_flow.post` e `proprieta.after`. Preimage R06.1 con SHA-256 `2a6ad75c93784773560a38d24b9687750e27de59d8c405a67cbd67b5bd0a52ba`. Le implementazioni R05 e R06.1 del flusso sono storiche. Per ogni blocco prendere la lunghezza dichiarata dall’inizio del contenuto in UTF-8/LF, esclusa la recinzione Markdown. [Mappa di comandi e verifiche](04_LOGOS_Retool_Architecture.md#eventi-m10).

#### `m10_flow.query` · storico M10/T1

15579 byte · SHA-256 `ae64fc2ff5d0b0c60518768657b2eed860609282fec5f75fb5ac7d98f69df2b8`

````javascript
// LOGOS M10/T1 R10 — Eventi
const a=typeof m10_action_ui==="string"?m10_action_ui:"";
if(!a || window.__logosM10Busy)return;
window.__logosM10Busy=true;
const S=m10_panel.value||{}, c=S.detail?.current, f=S.detail?.family;
const tell=(title,description="",notificationType="warning")=>utils.showNotification({title,description,notificationType,duration:7});
const show=async o=>{await m10_panel.setValue(o);try{await m10_box.scrollIntoView()}catch{}};
const fail=m=>{throw new Error(m)};
const call=async(q,s)=>{
 const r=!s.m10_request||s.m10_kind ? await q.trigger({additionalScope:s}) : await new Promise((ok,fail)=>{
   Promise.resolve(q.trigger({additionalScope:s,onSuccess:ok,onFailure:fail})).catch(fail);
 });
 const d=r?.data??r;
 const col=Array.isArray(d)?d.map(x=>x.result):d?.result;
 if(!Array.isArray(col)||col.length!==1||typeof col[0]!=="string")fail("Risposta assente o incompleta. Aggiorna la scheda.");
 return JSON.parse(col[0]);
};
const J=JSON.stringify, uid=()=>typeof uuid!=="undefined"&&uuid.v4?uuid.v4():crypto.randomUUID(), key="logos.page1.m10.pending.v1";
const date=x=>x?x.split("-").reverse().join("/"):"Senza data";
const val=x=>x.amount==null&&x.amount_exact==null?"":String(x.amount??x.amount_exact).replace(".",",")+" "+(x.unit||"");
const projects=projects_list.data||[],entities=entities_list.data||[];
const name=(list,id)=>id?(list.find(x=>x.id===id)?.name||id):"—";
const roles=x=>(x||[]).map(p=>name(entities,p.entity_id??p[0])+" · "+(p.role_code??p[1])).join(", ")||"—";
const line=x=>[date(x.event_date),x.type,val(x),x.raw_input].filter(Boolean).join(" · ");
const describe=x=>[line(x),"Progetto • "+name(projects,x.project_id),"Soggetto • "+name(entities,x.entity_id),"Ruoli • "+roles(x.pairs),x.reference_id?"Operazione • "+x.reference_id:""].filter(Boolean).join("\n");
const unsafe=id=>{const t=window.__logosT3EventPending?.["event:"+id];return t&&t.verified!==true};
const msg={CORRECT:"Correggi",CANCEL:"Annulla registrazione",RESTORE:"Ripristina",REFUND:"Registra rimborso",WRITTEN:"Approva",ERROR:"Scarta definitivamente"};
const prefix="logos.page1.m10.pending.v2.";
const pending=()=>{
 const storage=localStorage.values||{}, list=[], seen=new Set();
 const add=(p,k)=>{
  if(p==null)return;
  if(!p.req||!p.id||!["review","revision","refund"].includes(p.kind)||!msg[p.action]||
     (k!==key&&k!==prefix+p.req))fail("Riferimento in sospeso non leggibile. Non ripetere l’invio.");
  if(!seen.has(p.req)){seen.add(p.req);list.push(p)}
 };
 const own=window.__logosM10Pending;
 if(own)add(own,prefix+own.req);
 add(storage[key],key);
 for(const k of Object.keys(storage))if(k.startsWith(prefix))add(storage[k],k);
 return list;
};
const begin=async p=>{
 await localStorage.setValue(prefix+p.req,p);
 window.__logosM10Pending=p;
};
const clear=async p=>{
 const k=prefix+p.req;
 if(localStorage.values?.[k]?.req===p.req||window.__logosM10Pending?.req===p.req)
  await localStorage.setValue(k,null);
 if(localStorage.values?.[key]?.req===p.req)await localStorage.setValue(key,null);
 if(window.__logosM10Pending?.req===p.req)window.__logosM10Pending=null;
};
const check=async p=>{
 const r=await call(m10_command_result,{m10_kind:p.kind,m10_request:p.req,m10_target:p.id}), b=r.receipt;
 if(!r.found||r.kind!==p.kind||r.request_id!==p.req||r.target!==p.id||b?.request_id!==p.req)return false;
 if(p.kind==="review"){
  if(b.event_id!==p.id||b.outcome!==p.action)return false;
  const z=await t3_read_event_exact.trigger({additionalScope:{t2_event_id:p.id}});
  const rows=Array.isArray(z)?z:z?.data;
  if(rows?.length!==1||rows[0].id!==p.id||rows[0].status!==p.action)return false;
  await events_new.trigger();
 }else{
  const fresh=await call(m10_fact_detail,{m10_id:p.id});
  if(fresh.current?.root_id!==p.id)return false;
  if(p.kind==="revision"&&(b.root_id!==p.id||b.action!==p.action||b.rev!==p.rev+1||fresh.current.head_rev<b.rev))return false;
  if(p.kind==="refund"&&(b.source_id!==p.id||!b.refund_id||!fresh.family?.items?.some(x=>x.id===b.refund_id)))return false;
 }
 await clear(p);
 if(!S.stage||S.token===p.req)await show(null);
 tell("Operazione verificata",msg[p.action]+" · ricevuta confermata.","success");return true;
};
let sent=false;
try{
 if(a==="check"){
  const all=pending();
  if(!all.length){tell("Nessuna richiesta in sospeso");return}
  const missing=[];
  for(const p of all){
   try{if(!await check(p))missing.push(p.req)}
   catch{missing.push(p.req)}
  }
  if(missing.length)tell("Esito ancora da verificare","Non ripetere l’invio. In sospeso: "+missing.length+" · "+missing[0]);
  return;
 }
 if(pending().length)fail("Prima di continuare premi Verifica esito. Se il pulsante manca, ricarica la pagina. Nessun nuovo invio.");
 if(a==="close"){await show(null);return}
 if(a==="WRITTEN"||a==="ERROR"){
  const row=m10_item_ui;
  if(S.stage)fail("Chiudi prima la scheda aperta sopra l’elenco.");
  if(!row?.id||row.status!=="NEW"||unsafe(row.id))fail("Verifica il salvataggio prima di procedere.");
  const x=await call(m10_open_review,{m10_id:row.id});
  if(x?.status!=="NEW"||x.snapshot_format!==1||!x.aux_digest||!Array.isArray(x.pairs)||["id","raw_input","type","unit","event_date","project_id","entity_id","reference_id","updated_at"].some(k=>x[k]!==row[k])||x.amount_exact!==row.t3_amount_exact){
   await events_new.trigger();fail("Evento cambiato. Rileggi la scheda aggiornata.");
  }
  if(a==="WRITTEN"&&(!x.type||!x.raw_input?.trim()||((x.type!=="Evento"||x.unit!==null||x.amount_exact!==null)&&(!x.unit||x.amount_exact===null))))fail("Usa Modifica per completare la bozza.");
  const warning=a==="ERROR"?"Lo scarto è definitivo. Non potrai ripristinare questa bozza.":[x.type==="Evento"?"Solo informativo. Escluso da incassi, spese e tempo.":"",!x.event_date?"Senza data. Escluso dai riepiloghi per periodo.":""].filter(Boolean).join("\n");
  await show({stage:"confirm",title:msg[a],text:describe(x)+"\n"+warning,action:a,seen:x,kind:"review",id:x.id,at:Date.now(),token:uid()});return
 }
 if(a==="browse"||a==="more"){
  const mode=m10_filter.value||"active",term=(m10_searchbox.value||"").trim(),more=a==="more";
  if(more&&(mode!==S.mode||term!==S.term))fail("Filtri cambiati. Premi Cerca.");
  const old=more?S.rows:[], offset=more?S.offset:0;
  let rows=[],next=false;
  if(mode==="discard"){
   const z=await m10_discarded.trigger({additionalScope:{m10_offset:offset}});
   const d=Array.isArray(z)?z:z?.data;
   if(!Array.isArray(d)||d.some(x=>x.status!=="ERROR"))fail("Elenco scarti non disponibile.");
   rows=d.slice(0,25).map(x=>({...x,root_id:x.id}));next=d.length>25;
  }else{
   const ids=list=>J(term?list.filter(x=>String(x.name).toLowerCase().includes(term.toLowerCase())).map(x=>x.id):[]);
   const d=await call(m10_list_facts,{m10_active:mode==="active",m10_after:old.at(-1)?.root_id??null,m10_search:term,m10_projects:ids(projects),m10_entities:ids(entities)});
   if(!d.cursor_valid||!Array.isArray(d.rows))fail("Elenco cambiato. Premi Cerca per aggiornarlo.");
   rows=d.rows;next=d.more;
  }
  const all=[...old,...rows].map(x=>({...x,label:(x.refund_of?"Rimborso · ":"")+line(x)}));
  if(new Set(all.map(x=>x.root_id)).size!==all.length)fail("Elenco cambiato. Riparti da Cerca.");
  if(!more)await m10_pick.clearValue();
  await show({stage:"list",mode,term,rows:all,offset:offset+rows.length,more:next,title:({active:"Registrati",cancel:"Annullati",discard:"Scartati"})[mode],text:all.length?all.length+" eventi caricati"+(next?" · altri disponibili":""):"Nessun evento trovato."});return
 }
 if(a==="detail"||a==="refresh"){
  const id=a==="refresh"?S.id:m10_pick.value;
  const row=S.rows?.find(x=>x.root_id===id);
  if(!row)fail("Seleziona un evento.");
  if(S.mode==="discard"){await show({...S,stage:"detail",id,title:"Scarto definitivo",text:line(row)+"\nNon ripristinabile."});return}
  const d=await call(m10_fact_detail,{m10_id:id});
  if(d?.current?.root_id!==id||!d.family?.seen||!Array.isArray(d.history))fail("Dettaglio incompleto.");
  const x=d.current,y=d.family;
  const st={available:"disponibile",full:"completato",excess:"importo in eccesso",inconsistent:"dati incoerenti",cancelled:"origine annullata",ineligible:"non previsto"};
  const notes=[describe(x),y.source_id!==id?"Rimborso collegato a "+y.source_id:"",y.state!=="ineligible"?"Rimborsi • "+st[y.state]+(y.remaining!=null?" · residuo "+y.remaining+" €":"")+(y.excess?" · eccedenza "+y.excess+" €":""):"",...(y.items||[]).map(h=>(h.active?"↳ ":"Annullato · ")+line({...h,event_date:h.date,unit:"euro"})+" · "+h.id.slice(0,8))].filter(Boolean).join("\n");
  await show({...S,stage:"detail",id,detail:d,title:(x.active?"Registrato":"Annullato")+" · versione "+x.head_rev,text:notes,summary:notes});return
 }
 if(a==="history"&&c){
  const hist=S.detail.history.map(h=>"v"+h.rev+" · "+msg[h.action]+" · "+new Date(h.recorded_at).toLocaleString("it-IT",{timeZone:"Europe/Rome"})+(h.reason?"\n"+h.reason:"")+"\n"+Object.entries(h.changes||{}).map(([k,v])=>({raw_input:"Testo",amount:"Valore",type:"Tipo",unit:"Unità",event_date:"Data",pairs:"Ruoli",project_id:"Progetto",entity_id:"Soggetto"}[k]||k)+" • "+(k==="pairs"?roles(v):k==="entity_id"?name(entities,v):k==="project_id"?name(projects,v):v??"—")).join("\n"));
  await show({...S,stage:"history",title:"Originale e storico",text:[describe(S.detail.original),...hist].join("\n\n")});return
 }
 if(a==="back"){await show(S.previous||{...S,stage:"detail",title:"Dettaglio",text:S.summary});return}
 if(["CORRECT","CANCEL","RESTORE","REFUND"].includes(a)&&c&&S.stage==="detail"){
  if(c.active===(a==="RESTORE")||a==="REFUND"&&(f.source_id!==c.root_id||f.state!=="available"))fail("Azione non disponibile.");
  const refund=a==="REFUND", edit=refund||a==="CORRECT";
  let catalog=[];
  if(edit){
   const z=await t3_role_catalog.trigger({additionalScope:{t3_scope:"event"}});
   const data=z?.data??z;
   catalog=Array.isArray(data)?data:data.code.map((code,i)=>({code,label:data.label[i]}));
   await Promise.all([m10_input.setValue(refund?"Rimborso · "+c.raw_input:c.raw_input),m10_type.setValue(refund?(c.type==="Incasso"?"Spesa":"Incasso"):c.type),m10_amount.setValue(refund?"":(c.amount??"")),m10_date.setValue(refund?"":date(c.event_date).replace("Senza data","")),m10_project.setValue(c.project_id||"none"),m10_entity.setValue(c.entity_id||"none")]);
  }
  await m10_reasonbox.setValue("");
  await show({...S,stage:"edit",action:a,title:msg[a],text:S.summary,edit,refund,catalog,pairs:c.pairs||[]});return
 }
 if(["add","remove"].includes(a)&&S.stage==="edit"){
  let pairs=[...S.pairs];
  if(a==="add"){
   const entity_id=m10_person.value,role_code=m10_role.value;
   if(!entity_id||!role_code||pairs.some(p=>p.entity_id===entity_id&&p.role_code===role_code))fail("Seleziona un soggetto e un ruolo non ancora presenti.");
   pairs.push({entity_id,role_code});
  }else{
   if(!m10_pair.value)fail("Scegli la partecipazione da togliere.");
   pairs=pairs.filter(p=>p.entity_id+"|"+p.role_code!==m10_pair.value);
  }
  await show({...S,pairs});return
 }
 if(a==="preview"&&S.stage==="edit"&&c){
  const reason=m10_reasonbox.value?.trim()||null,patch={};
  if(S.edit){
   const raw_input=m10_input.value,type=S.refund?(c.type==="Incasso"?"Spesa":"Incasso"):m10_type.value;
   if(!raw_input?.trim()||!["Spesa","Incasso","Tempo","Evento"].includes(type))fail("Verifica descrizione e tipo.");
   let amount=m10_amount.value?.trim().replace(",",".")||null;
   const unit=type==="Evento"?null:type==="Tempo"?"minuti":"euro";
   if(!unit&&amount)fail("Per un evento informativo svuota il valore.");
   if(unit&&(!(unit==="minuti"?/^\d+$/:/^\d+(?:\.\d{1,4})?$/).test(amount||"")||!/[1-9]/.test(amount)))fail(unit==="minuti"?"Indica minuti interi positivi.":"Indica euro positivi fino a quattro decimali.");
   const raw=m10_date.value?.trim(),event_date=raw?raw.split("/").reverse().join("-"):null;
   if(raw&&(!/^\d{2}\/\d{2}\/\d{4}$/.test(raw)||!Number.isFinite(Date.parse(event_date))||new Date(event_date).toISOString().slice(0,10)!==event_date))fail("Data non valida. Usa gg/mm/aaaa.");
   if(event_date&&event_date>new Intl.DateTimeFormat("sv-SE",{timeZone:"Europe/Rome",year:"numeric",month:"2-digit",day:"2-digit"}).format(new Date()))fail("La data è futura.");
   const link=v=>v==="none"?null:v||fail("Conferma i collegamenti o scegli Nessuno.");
   const fields={raw_input,amount,event_date,project_id:link(m10_project.value),entity_id:link(m10_entity.value),pairs:S.pairs};
   if(S.refund){
    const decimals=v=>BigInt(v.split(".")[0]+(v.split(".")[1]||"").padEnd(4,"0"));
    if(decimals(amount)>decimals(f.remaining))fail("Il rimborso supera il residuo.");
    if(event_date&&f.event_date&&event_date<f.event_date)fail("La data precede il fatto originale.");
    Object.assign(patch,fields);
   }else{
    for(const [k,v] of Object.entries({...fields,type,unit}))if(J(v)!==J(c[k]))patch[k]=v;
    if(!Object.keys(patch).length)fail("Nessuna variazione da confermare.");
   }
  }
  const note=S.action==="CANCEL"?"Escludi questa registrazione dai conteggi. Lo storico rimane disponibile e potrai ripristinarla. I rimborsi collegati restano registrati.":S.action==="RESTORE"?"Riattiva l’ultima versione e il suo effetto sui conteggi.":(S.refund?"Rimborso collegato":"Dopo la correzione")+"\n"+describe({...c,...patch,...(S.refund?{type:c.type==="Incasso"?"Spesa":"Incasso",unit:"euro"}:{})});
  await show({...S,previous:S,stage:"confirm",kind:S.refund?"refund":"revision",patch,reason,text:S.summary+"\n\n"+note+(reason?"\nMotivazione • "+reason:""),token:uid(),at:Date.now()});return
 }
 if(a==="send"&&S.stage==="confirm"&&S.token===m10_token_ui){
  if(Date.now()-S.at<700||Date.now()-S.at>120000)fail("Riapri la conferma e rileggi i dati.");
  if(unsafe(S.id))fail("Verifica il salvataggio prima di procedere.");
  const p={req:S.token,id:S.id,kind:S.kind,action:S.action,rev:c?.head_rev};
  let q,args;
  if(p.kind==="review"&&S.seen?.id===S.id&&["WRITTEN","ERROR"].includes(S.action)){
   q=m10_finish_review;args={m10_id:p.id,m10_status:S.action,m10_seen:J(S.seen)};
  }else if(p.kind==="revision"&&c?.root_id===p.id){
   q=m10_revise;args={m10_id:p.id,m10_action:S.action,m10_expected:p.rev,m10_patch:J(S.patch),m10_reason:S.reason,m10_family_seen:J(f.seen)};
  }else if(p.kind==="refund"&&f?.source_id===p.id){
   q=m10_record_refund;args={m10_source:p.id,m10_seen:J(f.seen),m10_input:J(S.patch)};
  }else fail("Scheda non valida.");
  if(window.__logosM10Sent===p.req)fail("Richiesta già inviata.");
  await begin(p);window.__logosM10Sent=p.req;sent=true;
  let error="";
  try{const receipt=await call(q,{...args,m10_request:p.req});if(receipt?.request_id!==p.req)error="Riscontro mancante"}
  catch(e){error=String(e)+" "+J(e)}
  if(await check(p))return;
  if(/LOGOS_M(?:06|10[ABCD]?):\s*[a-z_]+/.test(error)&&!error.includes("request_collision")){
   await clear(p);sent=false;
   const reason=/review_changed|family_changed/.test(error)?"I dati sono cambiati dopo la tua verifica. Chiudi e riapri la scheda prima di decidere.":/busy/.test(error)?"Operazione in corso su un’altra scheda. Verifica lo stato prima di proseguire.":"Verifica i dati della proposta prima di continuare.";
   await show({...S,stage:"conflict",title:"Richiesta respinta",text:reason+"\n\nProposta non applicata\n"+S.text});
   return;
  }
  fail("Ricevuta non disponibile.");
 }
}catch(e){
 tell(sent?"Verifica esito":"Controlla la scheda",sent?"Invio da verificare. Non ripetere l’azione.":String(e?.message||e).slice(0,210));
}finally{window.__logosM10Busy=false}
````

#### `btn_written.Disabled`

223 byte · SHA-256 `0c54fab11448d843439393fd45e2b6778c07e4b1a0e0fca1eb4f99a6f860071d`

````javascript
{{ m10_flow.isFetching || !!m10_panel.value?.stage || !!(localStorage.values?.["logos.page1.m10.pending.v1"] || Object.entries(localStorage.values||{}).some(([k,v])=>k.startsWith("logos.page1.m10.pending.v2.")&&v!=null)) }}
````

#### `btn_error.Disabled`

223 byte · SHA-256 `0c54fab11448d843439393fd45e2b6778c07e4b1a0e0fca1eb4f99a6f860071d`

````javascript
{{ m10_flow.isFetching || !!m10_panel.value?.stage || !!(localStorage.values?.["logos.page1.m10.pending.v1"] || Object.entries(localStorage.values||{}).some(([k,v])=>k.startsWith("logos.page1.m10.pending.v2.")&&v!=null)) }}
````

#### `m10_recover.Hidden`

173 byte · SHA-256 `b59ac2356daf687d0844af2e52dafb5283544ac09ddb18c0e9a98b533851e0b4`

````javascript
{{ !((localStorage.values?.["logos.page1.m10.pending.v1"] || Object.entries(localStorage.values||{}).some(([k,v])=>k.startsWith("logos.page1.m10.pending.v2.")&&v!=null))) }}
````

#### `m10_open.Hidden`

199 byte · SHA-256 `f8736129c13aafb2a433f9cc3497e5f3134a28a96676d93bc1fd1623fe4395d4`

````javascript
{{ !(!m10_panel.value?.stage&&!(localStorage.values?.["logos.page1.m10.pending.v1"] || Object.entries(localStorage.values||{}).some(([k,v])=>k.startsWith("logos.page1.m10.pending.v2.")&&v!=null))) }}
````

#### `m10_commit.Hidden`

210 byte · SHA-256 `fd10862091198bafbd793f8fae3557552015274abdaf76bb1bbd2210ca35a1f1`

````javascript
{{ !(m10_panel.value?.stage==="confirm"&&!(localStorage.values?.["logos.page1.m10.pending.v1"] || Object.entries(localStorage.values||{}).some(([k,v])=>k.startsWith("logos.page1.m10.pending.v2.")&&v!=null))) }}
````

#### `m10_back.Hidden`

312 byte · SHA-256 `b28278eb7c59b4fd6ecca28ff263097e209945e557f0544255167bf8634f541a`

````javascript
{{ !((m10_panel.value?.stage==="history"||m10_panel.value?.stage==="edit"||(m10_panel.value?.stage==="confirm"&&!!m10_panel.value?.previous))&&!(localStorage.values?.["logos.page1.m10.pending.v1"] || Object.entries(localStorage.values||{}).some(([k,v])=>k.startsWith("logos.page1.m10.pending.v2.")&&v!=null))) }}
````

#### `m10_close.Hidden`

200 byte · SHA-256 `c41fa11b7eda4320fccfb3cc5ffa00b6f1c457cf88f72f363dea88c25baa49bf`

````javascript
{{ !(!!m10_panel.value?.stage&&!(localStorage.values?.["logos.page1.m10.pending.v1"] || Object.entries(localStorage.values||{}).some(([k,v])=>k.startsWith("logos.page1.m10.pending.v2.")&&v!=null))) }}
````

### Collegamenti introdotti in R05

R05 è la fonte storica dei due Click riletti e delle query di trasporto. R06.1 e R10 intervengono su `m10_flow`, R10 cambia anche le sette condizioni sopra. I blocchi seguenti riportano i preparati R05 nei limiti del confronto dichiarato, senza dedurre una rilettura integrale di tutte queste proprietà in R10. Per la GET è riportato il percorso.

#### `btn_written.click`

103 byte · SHA-256 `72a9c2b93b83f913900aa6879a903be294c25ff292c85e6930bc656f8d42be61`

````javascript
await m10_flow.trigger({additionalScope:{m10_action_ui:"WRITTEN",m10_item_ui:item,m10_token_ui:null}});
````

#### `btn_error.click`

101 byte · SHA-256 `b522462ac20b183d22a0888fb5f3a4afcbd848b81356a74a9804d45b4a3d1032`

````javascript
await m10_flow.trigger({additionalScope:{m10_action_ui:"ERROR",m10_item_ui:item,m10_token_ui:null}});
````

#### `m10_open_review`

73 byte · SHA-256 `74dcfd42f5084c1460e24c206da23636069b458aa1297b3a1fa6baa8be724971`

````sql
SELECT logos_m10_api.open_review(
  {{ m10_id }}::uuid
)::text AS result;
````

#### `m10_list_facts`

282 byte · SHA-256 `7bb08e15c0b34de5252564b3d68a4e1f6dc749f435bf38a27ede5955b024a1bf`

````sql
SELECT logos_m10_api.list_facts(
  {{ m10_active }}::boolean,
  {{ m10_after }}::uuid,
  {{ m10_search }}::text,
  ARRAY(SELECT jsonb_array_elements_text({{ m10_projects }}::jsonb)::uuid),
  ARRAY(SELECT jsonb_array_elements_text({{ m10_entities }}::jsonb)::uuid)
)::text AS result;
````

#### `m10_fact_detail`

73 byte · SHA-256 `1509037d1658d9c8ccd90e9cafda0b164f153907074f9a55dee7d7a938ea3a82`

````sql
SELECT logos_m10_api.fact_detail(
  {{ m10_id }}::uuid
)::text AS result;
````

#### `m10_command_result`

131 byte · SHA-256 `09898809a24a6ffe23eaca727006ceb30d136205c114783bbb8d2a9177716c3a`

````sql
SELECT logos_m10_api.command_result(
  {{ m10_kind }}::text,
  {{ m10_request }}::uuid,
  {{ m10_target }}::uuid
)::text AS result;
````

#### `m10_finish_review`

153 byte · SHA-256 `4b12ef647da42937b07134c92074b12d732fe60e31867e745c1c69b516136ffc`

````sql
SELECT logos_m10_api.finish_review(
  {{ m10_request }}::uuid,
  {{ m10_id }}::uuid,
  {{ m10_status }}::text,
  {{ m10_seen }}::jsonb
)::text AS result;
````

#### `m10_revise`

236 byte · SHA-256 `6a5aeb41db681ec531b2cb3e70fa901d7026251c51beb14559053bd6486c11cd`

````sql
SELECT logos_m10_api.revise(
  {{ m10_request }}::uuid,
  {{ m10_id }}::uuid,
  {{ m10_expected }}::integer,
  {{ m10_action }}::text,
  {{ m10_patch }}::jsonb,
  {{ m10_reason }}::text,
  {{ m10_family_seen }}::jsonb
)::text AS result;
````

#### `m10_record_refund`

157 byte · SHA-256 `9e68c132c9fb74f64bbb39f7a9399568f16fbd92ac41945025ff9ff48420c894`

````sql
SELECT logos_m10_api.record_refund(
  {{ m10_request }}::uuid,
  {{ m10_source }}::uuid,
  {{ m10_seen }}::jsonb,
  {{ m10_input }}::jsonb
)::text AS result;
````

#### `m10_discarded`

137 byte · SHA-256 `f73be8ed1619f4e62de6b55dd52c243a2f608696297a0f273c487150e260e83a`

````text
events?select=id,raw_input,type,event_date,status&status=eq.ERROR&order=created_at.desc.nullslast,id.asc&limit=26&offset={{ m10_offset }}
````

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

Hidden logic corrente, con estensione Anagrafiche N16 rispetto alla baseline UI Readiness:

{{
  !(
    ui_state.value?.view === "events" ||
    ui_state.value?.view === "anagrafiche" ||
    (ui_state.value?.view === "home" && !input_home.value)
  )
}}

Nota:

La formula usa input_home.value invece di input_raw.value.

Motivo:

input_raw può aggiornarsi in ritardo rispetto a input_home,
causando flash della bottom bar durante la digitazione.

Esito:

✔ bottom bar flash risolto

Decisione:

Navigation dock contestuale.
Non fixed/sticky.

Motivo:

- evitare sovrapposizioni mobile
- evitare instabilità Retool
- rendere la nav utile in lista eventi lunga
- non disturbare input/sintesi
- predisporre Dashboard senza implementarla

------------------------------------------------
MOBILE SAFARI BASELINE
------------------------------------------------

Test reale:

- iPhone 13
- Safari
- preview Retool non pubblicata

Problemi rilevati:

- tap su input causava zoom automatico iOS
- dopo lo zoom l’app veniva troncata lateralmente
- select Tipo / Progetto / Entità non mostravano correttamente il dropdown completo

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
- input_command_project_name
- input_command_entity_name

Esito:

✔ zoom automatico Safari iOS risolto
✔ layout non più troncato
✔ select funzionanti sia in digitazione sia in dropdown
✔ validazione reale su iPhone 13 Safari completata

Regola runtime:

Su mobile Safari, input e select principali devono mantenere font-size minimo 16px.

BTN_EDIT — FLOW AGGIORNATO

Prima del cambio di contesto in Home, `btn_edit` controlla l’esito T3. Un esito irrisolto preserva la bozza. All’ingresso consentito invalida analisi e consenso, elimina Compose e Panel precedenti e libera la chiave verificata pertinente. Ripristina evento, testo e FK storiche, poi avvia l’analisi per revisione e contesto. Un handler superato si ferma. La sola attesa del debounce non attesta un’analisi completa.
I [sorgenti correnti](#handler-esistenti-modificati) includono gli ID nativi. Architecture e il [registro T2](#wiring-t2-retool) conservano le precedenti configurazioni Q2 e T2.

INIZIO ESTRATTO STORICO EDIT PRE-Q2 — non applicabile senza raccordo F:
Il pulsante edit ora rilancia anche il match state.

Sequenza:

1. window.__logos_editing_event_value = item
2. editing_event.trigger()
3. window.__logos_edit_mode_value = true
4. edit_mode.trigger()
5. mostra container input
6. forza container_events_list nascosto
7. forza container_feedback nascosto
8. pulisce select_project / select_entity
9. carica item.raw_input in input_home e input_raw
10. rilancia:
   - parse_input_controlled
   - project_state
   - entity_state
11. ripristina project_id/entity_id salvati se presenti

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
✔ doppia visibilità input/lista evitata
✔ linting edit_mode / editing_event risolti
✔ edit mode chiarito da text_edit_mode_notice
✔ durante edit mode il Command Intent non prende controllo del flow

------------------------------------------------
CANCEL CONTESTUALE — CREATE / EDIT FLOW
------------------------------------------------

Componente:

btn_cancel_edit / pulsante cancel contestuale

Ruolo:

annullare input corrente oppure modifica evento,
senza salvare nulla.

Label dinamica:

- create/input mode → Torna alla home
- edit mode → Annulla modifica

Prima dei reset, cancel invalida sincronicamente analysis/consenso e cancella timer parse/edit 0/150; aggiorna analysis_revision e verifica il proprietario dopo gli await. Pulisce analysis e il mirror parsed insieme al contesto edit e ai valori previsti. Le navigazioni mantengono le invalidazioni esplicite dei rispettivi handler; la rimozione delle dodici chiusure visive legacy non le sostituisce. Per ordine ed effetti esatti valgono gli handler finali integrali in Architecture, non un nuovo reset generico.

Comportamento create/input, dopo invalidazione:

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

EDIT MODE NOTICE

Componente:

text_edit_mode_notice

Contenuto standard:

Evento in modifica · Premi Annulla modifica per uscire.

Contenuto quando l’input corrente è un command riconosciuto fresco:

Comando rilevato · Premi Annulla modifica prima di usare comandi.

Hidden:

{{ edit_mode.data !== true }}

Scopo:

- rendere evidente che l’utente è in edit mode
- evitare confusione quando si svuota input e si scrive “crea”
- chiarire che per usare un nuovo comando bisogna uscire dalla modifica
- preservare edit flow senza far partire command intent durante modifica

Regola:

Durante edit mode, command_intent_state può riconoscere command raw,
ma il command non diventa azione operativa.

Se l’utente preme Conferma evento con un command riconosciuto fresco,
il Click delega `begin` a `confirm_event`, che mostra il warning e arresta la conferma prima di ogni scrittura.

Per usare comandi strutturali, l’utente deve prima premere Annulla modifica.

QUERY — INVENTARIO STORICO PRE-N18 CON INTEGRAZIONE N16

GET ANAGRAFICHE N16:

projects_duplicate_check_anag
entities_duplicate_check_anag
save_snapshot_project_anag
save_snapshot_entity_anag

PATCH ANAGRAFICHE N16:

update_project_anag
update_entity_anag

STATE EDITOR N16:

state_edit_project_anag
state_edit_entity_anag

GET:

projects_list
entities_list
verify_projects_m06 e verify_entities_m06 (GET manuali senza cache)

events_new
m10_discarded per gli ERROR

SCRITTURE DELLA DRAFT:

m10_t2_act con il comando save per la bozza, inclusi riferimento e ruoli
insert_project
insert_entity

Query storiche di salvataggio Event escluse dal percorso corrente — insert_event, update_event, t3_save_event, t2_start_operation e t2_set_event_reference.

DECISIONI M10 E RPC STORICA

m10_flow apre m10_open_review e coordina i comandi T2. m10_command_result resta per le pendenze precedenti.
m10_list_facts e m10_fact_detail leggono lo stato efficace e lo storico
m10_t2_prepare, m10_t2_act, m10_t2_lookup e m10_t2_effect gestiscono invio e verifica. m10_finish_review, m10_revise e m10_record_refund sono i trasporti diretti precedenti.
update_written e update_error nel percorso storico REST

STATE / UI:

m10_panel per Eventi. m06_review appartiene al percorso precedente.

ui_state
edit_mode
project_state
entity_state
focus_input_home
editing_event
create_suggestion_state
project_create_inline_open
project_create_suggestion_dismissed
entity_create_inline_open
entity_create_suggestion_dismissed
command_intent_state
ui_visibility_mode
ui_visibility_state (legacy/residuo deprecabile)
preview_analysis_state
input_analysis_result

HELPER TECNICI WINDOW:

window.__logos_edit_mode_value
window.__logos_editing_event_value
window.__logos_feedback_timer
window.__logos_visibility_run_id

Nota post Input Context Consistency:

command_intent_state riconosce anche:

- modifica
- correggi
- cambia

come edit_generic_help.

In questa fotografia storica il Click contiene EDIT MODE COMMAND GUARD e `text_edit_mode_notice` mostra la guida contestuale. Il perimetro corrente della guardia è il [coordinatore T3](03_LOGOS_Event_Lifecycle.md#sorgente-corrente-di-confirm_event).

COMPONENTI UI RILEVANTI:

ANAGRAFICHE N16 (contratto nello snapshot N16 di Architecture; inventario in «Inventario statico storico del percorso N16» di questo documento):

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
btn_cancel_edit / cancel contestuale
input_events_search
list_events
container_association_suggestions
input_new_project_name
input_new_entity_name
btn_open_project_create
btn_open_entity_create
btn_create_project_inline
btn_create_entity_inline
btn_ignore_global_suggestions / bottone Ignora globale
btn_cancel_project_inline
btn_cancel_entity_create
container_app_nav
btn_nav_home
btn_nav_events
btn_nav_dashboard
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
text_input_analysis_loading
text_edit_mode_notice
sintesi
text_event_data_title

Nota:

select1 è un componente UI Select di Retool,
non una query.
Il suo Default value contiene la logica Type Classification Base.
Il coordinatore `confirm_event` legge `select1.value` e lo usa per il Tipo da salvare.

Nota:

select_project e select_entity non ricalcolano più matching.
Leggono singleMatch da project_state/entity_state.

Nota:

preview_analysis_state e input_analysis_result sono Transformer Retool read-only.

Non sono query di salvataggio.
Non modificano DB.
Non sostituiscono parser, matching, suggestion, command o save flow.

Nota post G22:

create_suggestion_state espone anche requiresUserOverride.

preview_analysis_state consuma requiresUserOverride per mostrare warning mirati nella Sintesi.

Il wiring reale è:

create_suggestion_state
→ preview_analysis_state
→ Sintesi / Da verificare

e in parallelo:

create_suggestion_state
→ create_suggestion_hint
→ container_association_suggestions

Ruoli:

Da verificare:
rischio decisionale.

Suggerimenti associazione:
azione disponibile.

INPUT / PARSING:

trigger_parse_debounced
parse_input_controlled

LEGACY / DEBITO:

typing_state è stato eliminato come query legacy unused
handle_event_success è stato eliminato come query legacy unused
parse_input non è più fonte di verità se ancora presente
button_input_confirm non deve contenere parsing duplicato

SUPABASE

Nota canonica:

Questo manifest documenta il rapporto runtime Retool → Supabase.

Per il runtime Supabase reale as-is la fonte canonica è:

- LOGOS_SUPABASE_RUNTIME_REAL

Per lo schema DB come modello documentale canonico la fonte è:

- 05_LOGOS_Database_Schema

Supabase è un database con protezioni lifecycle e accesso.

Ruolo:

✔ persistenza
✔ fetch liste
✔ insert eventi
✔ update eventi
✔ decisione sullo stato, storico delle revisioni, collegamento dei rimborsi e verifica degli esiti
✔ insert project controllato
✔ insert entity controllato

NON:

parsing
normalizzazione
matching
validazione semantica completa del testo libero
type classification autonoma
deduplicazione
KPI
crea automaticamente project/entity
interpreta command intent
crea eventi da comandi puri
salva feedback_mode
decide Dashboard/KPI

Nota:

Nell’input ordinario Supabase riceve events.type già determinato lato Retool.
Nel rimborso guidato M10 il database ricava il tipo opposto dalla fonte, usa euro e conserva il riferimento a Operation.
insert_project / insert_entity vengono eseguiti solo da azione esplicita utente.
La creazione project/entity non salva automaticamente l’evento.

Nota Command Intent:

Command Intent è gestito lato Retool.

Supabase riceve scritture solo dopo conferma utente:

- insert_project per progetto da command
- insert_entity per entità da command

Nessun comando puro crea record in events.

Nota UI Readiness / Input Analysis Result:

ui_visibility_mode, ui_visibility_state, preview_analysis_state e input_analysis_result sono interamente lato Retool.

Supabase non riceve nessun dato da questi helper.

Nessuna tabella, colonna o policy Supabase è stata modificata dai nodi:

- UI Readiness / Visibility Aggregator
- Preview Analysis State
- Input Analysis Result Read-only Diagnostic
- Input Analysis Result Controlled UI Consumption
- Input Analysis Result Visibility Migration Completion
- Linting / Retool Query Safety Pass

LIMITI ATTUALI

INPUT:

nessun parsing semantico
date relative non supportate
giorni/settimane non convertiti automaticamente
giornata / mezza giornata non normalizzate
parole numeriche tipo “due ore” non supportate
forme colloquiali tipo “un paio d’ore” non supportate

NORMALIZATION:

amount/unit base attivi
duration normalization base attiva
unità canonica tempo = minuti
giorni/settimane non convertiti automaticamente
nessun payload duration
nessun campo duration_minutes
nessuna retro-normalizzazione storico

MATCHING:

Match Engine Unification First Controlled Level completato
project_state/entity_state fonte minima matching
select/hint/highlight/confirm allineati a match state
priority match minimo implementato
nessun uso della gerarchia Project/Entity nel matching. L’Editor Anagrafiche M05/T1 usa le GET Global e le due PATCH documentate nella configurazione corrente.
nessuna deduplicazione entity/project
nessun alias system
nessun fuzzy matching
creazione guidata project/entity implementata a primo livello controllato
nessuna suggestion create/edit consistency avanzata
project creation override con match generico risolto a primo livello in G22
auto-select confidence / match generico salvabile risolto a primo livello in G22
auto-select confidence avanzata non implementata
nessun filtro/priorità contestuale delle options select_project/select_entity
nessun ranking avanzato
input_analysis_result implementato come layer compositivo parziale
Input Analysis Model completo non implementato

TYPE:

type classification base implementata
Evento / Tempo / Spesa / Incasso persistiti in events.type
Spesa / Incasso riconosciuti tramite keyword controllate o scelta manuale
euro senza direzione chiara resta Evento
amount firmato non implementato
direction field non implementato
classificazione economica avanzata non implementata
parole di dominio non usate come classificazione automatica
type non ancora sufficiente da solo per KPI avanzati
eventi storici non retro-normalizzati

UI / PREVIEW:

input non multilinea
preview migliorabile come architettura
preview non pura
formattazione italiana amount allineata nella sintesi
label cleaning ancora embedded
hint matching project/entity allineati a state
hint/status principali separati a primo livello in preview_analysis_state
hint duration/type ancora parzialmente embedded
UX mobile base completata
Cambia / Scegli nella Sintesi ancora non cliccabili
Azioni rapide presenti ma non operative
Dashboard presente in nav ma disabilitata
Icon System non completamente standardizzato
rendering progressivo input evento normale ridotto tramite UI Readiness
micro-flash feedback project/entity ancora presente
“modifica”, “correggi”, “cambia” riconosciuti come guide generiche non operative
linting Retool azzerati (risultato storico pre-N18; finale N18: 11 residui qualificati)
“Da verificare” resta interno alla Sintesi
Full Visibility Migration degli Hidden principali completata
button_input_confirm.Hidden migrato a input_analysis_result
`button_input_confirm.Disabled` combina readiness, `isFetching`, validità dei token anagrafici e `t2_form.invalid`. Le guardie finali risiedono in `confirm_event`
flash residui durante digitazione/cambio schermata ancora presenti
label “Importo” su valori durata risolta tramite label semantica della riga valore
status OK + card Da verificare da riallineare semanticamente
warning G22 “Associazione progetto/entità da controllare” introdotto
Da verificare e Suggerimenti associazione separati semanticamente
balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
residuo UX edit command-like: in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili anche quando l’input è command riconosciuto
residuo accettato perché update_event e creazioni improprie sono bloccati funzionalmente

ARCHITETTURA:

accoppiamento preview / label / hint
matching project/entity allineato a primo livello
hint matching project/entity state-driven
preview ancora ibrida
feedback e routing evento gestiti dal coordinatore `confirm_event`
navigation dock contestuale implementata
Mobile Safari font-size 16px baseline consolidata
command intent implementato solo a primo livello controllato
command_intent_state ancora helper Retool separato
input_analysis_result implementato come layer compositivo per Hidden principali del flow input
Input Analysis Model completo non implementato
UI Readiness / Visibility Aggregator implementato a primo livello
Preview Analysis State implementato a primo livello
Controlled UI Consumption Pass completato
ui_visibility_state ancora presente come residuo tecnico deprecabile
Full Visibility Migration degli Hidden principali completata
button_input_confirm.Hidden migrato
button_input_confirm.Disabled usa IAR e token correnti senza centralizzare tutte le guardie del coordinatore
save readiness completa non centralizzata
cleanup obsolete UI guards / query reduction non ancora eseguito
requiresUserOverride introdotto senza creare motore monolitico
preview_analysis_state consuma requiresUserOverride per warning mirato
G10A non necessario per il caso G22
edit/command boundary stabilizzato a primo livello
input_analysis_result preservato stabile dopo rollback
guardia dei comandi freschi in edit applicata da `confirm_event` prima della selezione del ramo
residuo UX command-like in edit mode non risolto tramite Hidden multipli
⚠ G29 analizzato: nessun micro-fix Hidden/layout/latch ha risolto stabilmente il residuo container_input

PRINCIPI RUNTIME

✔ client-side logic
✔ database con protezioni lifecycle e accesso
✔ append-only controllato
✔ editing degli eventi solo su NEW; l'Editor anagrafiche Project/Entity gestisce Nome/Tipologia/Stato secondo il contratto R03 esteso da N20
✔ suggerire ≠ decidere
Il testo è libero. La bozza può essere incompleta. Le ambiguità riconosciute che impediscono la risoluzione e i conflitti di versione fermano la conferma.
Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.
La scelta in select1 viene verificata e riportata nel tipo risolto da M06.
✔ normalizzazione progressiva
✔ nessuna automazione decisionale
✔ `confirm_event` risolve `project_id` e `entity_id` dalla proiezione corrente, con selezione valida, FK storica o scelta inline INACTIVE ammessa
✔ matching project/entity da project_state/entity_state  
✔ guardia di ambiguità ordinaria e verifica delle decisioni inline quando richieste
✔ no-op edit guard
✔ controlled edit cancel flow
✔ helper edit_mode / editing_event senza additionalScope { value }
✔ window-backed edit helper state
✔ lista eventi filtrabile client-side
✔ create_suggestion_state = suggestion, non decisione
✔ insert_project / insert_entity solo su conferma utente
✔ evento non salvato automaticamente dopo creazione project/entity
✔ feedback_summary = UI temporanea, non dato DB
✔ feedback/routing post-save centralizzati in confirm_event; il bottone delega begin
✔ insert → feedback → Home
✔ update → feedback → Lista eventi
✔ no-op edit → Lista eventi senza update_event
✔ cancel contestuale create/edit
✔ navigation dock contestuale
✔ Dashboard predisposta ma non attiva
✔ input/select mobile Safari minimo 16px
✔ command_intent_state = command intent controllato, non save flow
✔ comando puro ≠ evento ordinario
✔ comandi puri non salvano eventi
✔ container_command_intent sostituisce Sintesi/Dati evento nei comandi puri
✔ project/entity da command creati solo previa conferma utente
✔ insert_project / insert_entity riusati da command
✔ “modifica evento” da command = guida, non edit flow automatico
✔ feedback_mode = UI temporanea, non dato DB
✔ ui_visibility_mode = latch UI temporaneo, non dato DB
✔ ui_visibility_state = residuo tecnico deprecabile / rollback, non dato DB e non fonte canonica degli Hidden principali migrati
✔ UI Readiness ≠ Input Analysis Model completo
✔ visibilità componenti principali centralizzata a primo livello
✔ edit mode prevale su Command Intent
✔ durante edit mode scrivere “crea” non apre Command Intent
✔ preview_analysis_state = fonte hint/status Sintesi, non dato DB
✔ input_analysis_result = composizione raw / selection / effective, non payload save
✔ input_analysis_result governa gli Hidden principali del flow input, non sostituisce moduli specializzati
✔ missing association notice ≠ suggestion operativa
✔ ui_visibility_state residuo tecnico deprecabile, non fonte canonica della visibility flow input
✔ anti-loop: input_analysis_result non legge più ui_visibility_state; ui_visibility_state non deve leggere input_analysis_result
✔ LOGOS evolve verso architettura modulare coordinata, non motore monolitico
✔ canShowConfirm = visibilità bottone Conferma
✔ canConfirm = readiness funzionale
✔ button_input_confirm.Disabled combina readiness canonica, fetching e validità delle scelte inline
✔ button_input_confirm.Disabled non usa più matches.length > 1 come blocco grezzo
✔ payload unico costruito da confirm_event, non dal Click
✔ micro-flash non bloccanti non vanno inseguiti oltre senza nodo/refactor dedicato
✔ input_shell_visible non è parte del runtime attivo
✔ G29 resta residuo UX minore accettabile / in osservazione
✔ match presente + suggestion extension ≠ ambiguità bloccante
✔ requiresUserOverride = warning decisionale, non blocco
✔ Da verificare segnala il rischio decisionale
✔ Suggerimenti associazione propone l’azione disponibile
✔ suggestion ignorata non blocca il salvataggio
✔ modifica / correggi / cambia = guide generiche non operative
✔ alias generici edit non salvano eventi
✔ command riconosciuto durante edit mode non diventa update_event
✔ command create project/entity durante edit mode non crea project/entity
✔ EDIT MODE COMMAND GUARD nel coordinatore confirm_event, non nel Click delegante
✔ text_edit_mode_notice può mostrare guidance contestuale su command rilevato
✔ input_analysis_result non va usato per correggere ogni caso command/edit fuori nodo dedicato

STATO RUNTIME — RIEPILOGO STORICO PRE-Q2

Inizio fotografia storica fino a «PREVIEW ALIGNMENT BASE — TEST VALIDATI». Gli esiti dei pass nominati sono conservati, ma non sono il binding o il conteggio lint attuali. Per stato finale Q2 valgono il contratto iniziale e le sorgenti finali nelle madri. La validazione storica di Vai agli eventi non chiude L08 Q2.

**Fotografia storica pre-N21.** Per i delta su matching, Default value, Click e Sintesi valgono il contratto e le prove N21. I controlli sotto restano esiti datati, inclusi quelli di manutenzione e linting.

Runtime della fotografia:

✔ funzionante
✔ stabile su insert
✔ stabile su update
✔ normalizzazione base attiva
✔ parser controllato attivo
✔ preview alignment base completato
✔ duration normalization base completata
✔ type classification base completata
✔ In edit select1 riprende il tipo persistito. In creazione propone il tipo del parser oppure Evento.
✔ type persistito in events.type
✔ amount/unit/date visualizzati coerentemente
✔ durate certe ore/minuti salvate in minuti
✔ preview durata in forma umana
✔ save flow ripulito
✔ refresh lista corretto
✔ DB coerente con payload
✔ UX immediata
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
✔ no-op edit guard implementato
✔ input_events_search implementato
✔ label creato/modificato lista eventi corretta
✔ Linting / State Helper Cleanup completato
✔ edit_mode / editing_event non usano più additionalScope { value }
✔ linting edit_mode / editing_event risolti
✔ create/edit/annulla/no-op edit/edit reale validati
✔ Project / Entity Create Suggestion First Controlled Level completato
✔ create_suggestion_state implementato
✔ insert_project implementato
✔ insert_entity implementato
✔ creazione project/entity inline validata
✔ evento salvato con project_id/entity_id creati inline validato
✔ UX Mobile Coherence Pass completato
✔ Home mobile rifinita
✔ Events list mobile rifinita
✔ Feedback mobile stabilizzato
✔ feedback_summary introdotto
✔ routing post-save contestuale
✔ cancel create/edit contestuale
✔ Navigation dock Home / Eventi / Dashboard introdotta
✔ Dashboard predisposta ma disabilitata
✔ Dati evento compattati con label inline
✔ Icon add-ons Retool introdotti nei pulsanti reali
✔ font-size input/select 16px validato su Safari iOS
✔ zoom automatico Safari iOS risolto
✔ select mobile funzionanti in digitazione/dropdown
✔ Command Intent — Create Project / Entity completato
✔ command_intent_state implementato
✔ container_command_intent implementato
✔ input_command_project_name implementato
✔ input_command_entity_name implementato
✔ btn_command_create_project implementato e validato
✔ btn_command_create_entity implementato e validato
✔ btn_command_go_events implementato e validato nel pass storico qui registrato; L08 Q2 resta NON VERIFICATO LIVE per il Click nel contesto osservato, senza nuovo PASS/FAIL
✔ feedback_mode implementato
✔ feedback project_created implementato
✔ feedback entity_created implementato
✔ comandi puri esclusi dal save flow evento
✔ evento ordinario non regressivo dopo Command Intent validato
✔ edit flow non regressivo dopo Command Intent validato
✔ UI Readiness / Visibility Aggregator First Controlled Level completato
✔ ui_visibility_mode implementato
✔ ui_visibility_state presente come residuo tecnico deprecabile / rollback
✔ trigger_parse_debounced aggiorna ui_visibility_mode
✔ window.__logos_visibility_run_id introdotto
✔ Hidden principali del flow input migrati a input_analysis_result
✔ container_input.Hidden migrato a input_analysis_result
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
✔ input_analysis_result fonte UI controllata per Hidden principali del flow input
✔ sintesi.Hidden migrato a input_analysis_result
✔ Dati evento / select Hidden migrati a input_analysis_result
✔ container_command_intent.Hidden migrato a input_analysis_result
✔ container_association_suggestions.Hidden migrato a input_analysis_result
✔ edit mode + input vuoto stabilizzato
✔ Home idle container nascosti durante edit mode
✔ notice associazioni mancanti coerente con presenza suggerimenti
✔ INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION completato come analisi runtime
✔ nessuna modifica runtime definitiva mantenuta dopo G29
✔ rollback alla base stabile confermato
✔ BUTTON CONFIRM READINESS ALIGNMENT completato
✔ button_input_confirm.Disabled aggiornato
✔ Disabled allineato a project_state/entity_state isAmbiguous
✔ fallback matches.length > 1 rimosso da Disabled
✔ test post-fix superati senza regressioni
✔ PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE completato
✔ G22 risolto con micro-fix Retool locale
✔ create_suggestion_state espone requiresUserOverride
✔ preview_analysis_state mostra warning mirato G22
✔ create_suggestion_hint mostra solo la suggestion operativa
✔ Da verificare e Suggerimenti associazione separati semanticamente
✔ button_input_confirm.Disabled invariato post G22
✔ payload e save flow invariati post G22
✔ G10A non necessario per il caso 
✔ INPUT CONTEXT CONSISTENCY completato
✔ modifica / correggi / cambia gestiti come edit_generic_help
✔ create flow protetto da eventi impropri su alias generici
✔ edit flow protetto da update_event impropri su command riconosciuti
✔ command create project/entity bloccati funzionalmente durante edit mode
✔ nel nodo Input Context Consistency la guardia era nel Click; nella Draft T3 risiede in `confirm_event`
✔ text_edit_mode_notice contestuale su command rilevato in edit mode
✔ txt_command_intent_description aggiornata per edit_generic_help
✔ input_analysis_result rollbackato alla base stabile
✔ linting 0 dopo rollback e micro-fix locali (risultato storico pre-N18; finale N18: 11 residui qualificati)

Debiti:

⚠ giorni/settimane durata non convertiti automaticamente
⚠ type classification avanzata da definire
⚠ economic direction advanced non implementata
⚠ match engine avanzato separato non implementato
⚠ dalla fotografia storica risultavano ancora da attuare alias, gerarchie e deduplicazione
✔ creazione guidata project/entity implementata a primo livello controllato
⚠ suggestion create vs edit consistency: parte base command/edit trattata in Input Context Consistency; ulteriori casi restano da verificare
✔ project creation override con match generico risolto a primo livello in G22
✔ auto-select confidence / match generico salvabile risolto a primo livello in G22
⚠ select_project/select_entity non filtrano né prioritizzano ancora i candidati contestuali
⚠ preview ancora non view pura
⚠ output non attivo
⚠ Azioni rapide non operative
⚠ Dashboard non implementata
⚠ Icon System non completamente standardizzato
⚠ Command Intent è solo primo livello controllato
⚠ command intent avanzato non implementato
✔ input_analysis_result implementato come layer compositivo parziale
⚠ Input Analysis Model completo non implementato
✔ rendering progressivo input evento normale ridotto tramite UI Readiness e input_analysis_result
⚠ micro-flash feedback project/entity ancora presente
✔ linting Retool azzerati (risultato storico pre-N18; finale N18: 11 residui qualificati)
✔ ui_visibility_state residuo tecnico deprecabile
✔ Full Visibility Migration degli Hidden principali completata
✔ button_input_confirm.Hidden migrato
✔ button_input_confirm.Disabled allineato localmente a isAmbiguous
⚠ micro-flash container_input durante transizioni input / command / empty ancora presente come residuo UX minore accettabile / in osservazione
✔ label “Importo” su durata risolta
✔ riga valore Sintesi semanticamente allineata a Importo / Durata / Valore
⚠ save readiness completa non centralizzata
✔ “modifica”, “correggi”, “cambia” riconosciuti come guide generiche non operative
⚠ residuo UX: in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili con command riconosciuto
⚠ cleanup obsolete UI guards / query reduction non ancora eseguito
⚠ “Da verificare” resta interno alla Sintesi
⚠ balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
⚠ badge OK / status Sintesi da riallineare semanticamente

------------------------------------------------
PREVIEW ALIGNMENT BASE — TEST VALIDATI
------------------------------------------------

Input:

1.500,50 euro materiale

Output preview:

Esempio storico della Sintesi precedente a M06 — 1.500,50 € • materiale

Esito: OK

---

Input:

1500 euro materiale

Output preview:

1.500,00 € • materiale

Esito: OK

---

Input:

18 minuti test

Output preview:

18 minuti • test

Esito: OK

---

Input:

18min test

Output preview:

18 minuti • test

Esito: OK

---

Input:

1ora lavoro

Output preview:

1 ora • lavoro

Esito: OK

---

Input:

6/4/26 inseminazione alfie

Output preview:

6 apr • inseminazione alfie

Esito: OK

---

Input:

4 aprile benzina 50 euro alfie allevamento aspri

Output preview:

4 apr • 50,00 € • benzina alfie allevamento aspri

Esito: OK

---

Input:

villa 2 mario

Output preview:

villa 2 mario

Esito: OK

---

Input:

2 ore sopralluogo villa 2

Output preview:

2 ore • sopralluogo villa 2

Esito: OK

---

Input:

2,7 ore sviluppo sistema aspri

Output preview:

2,7 ore • sviluppo sistema aspri

Esito: OK

Nota:

il vecchio hint "Verifica durata" è stato superato
dal nodo Duration Normalization Base.

Ora la preview mostra:

- forma umana della durata
- hint "Normalizzato: X minuti"
- hint durata ambigua per giorni/settimane

------------------------------------------------
DURATION NORMALIZATION BASE — TEST VALIDATI
------------------------------------------------

Input:

1 ora e 15 minuti test duration

Parsed:

amount 75
unit minuti

DB:

amount 75
unit minuti
raw_input preservato

Esito: OK

---

Input:

2h30 test duration

Parsed:

amount 150
unit minuti

DB:

amount 150
unit minuti
raw_input preservato

Preview:

Esempio storico della Sintesi precedente a M06 — 2 ore 30 minuti
Normalizzato: 150 minuti

Esito: OK

---

Input:

1,5 ore test duration

Parsed:

amount 90
unit minuti

DB:

amount 90
unit minuti
raw_input preservato

Preview:

1 ora 30 minuti
Normalizzato: 90 minuti

Esito: OK

---

Input:

2 ore e 30 minuti test duration update

DB:

amount 150
unit minuti
raw_input aggiornato
status NEW

Esito: OK

---

Input:

1 ora e 45 minuti regressione finale update

DB:

amount 105
unit minuti
raw_input aggiornato
status NEW

Esito: OK

---

Input:

2 giorni test duration

Parsed:

amount null
unit null

Preview:

Durata ambigua: specifica ore/minuti per salvarla come tempo analizzabile

DB:

amount null
unit null
raw_input preservato

Esito: OK secondo decisione corrente

---

Regressioni validate:

30 euro regressione finale
→ amount 30
→ unit euro

villa 2 test duration
→ amount null
→ unit null

6/4/26 inseminazione alfie
→ event_date 2026-04-06

------------------------------------------------
TYPE CLASSIFICATION BASE — TEST VALIDATI
------------------------------------------------

ANTEPRIMA:

2h30 rendering
→ select1 Tempo
→ preview durata coerente

1 ora lavoro
→ select1 Tempo

18min test
→ select1 Tempo

20 euro spesa materiale
→ select1 Spesa

20 euro acquisto materiale
→ select1 Spesa

20 euro pagato materiale
→ select1 Spesa

20 euro incasso cliente
→ select1 Incasso

20 euro vendita cucciolo
→ select1 Incasso

20 euro acconto ricevuto
→ select1 Incasso

20 euro acconto dato
→ select1 Spesa

20 euro acconto
→ select1 Evento

20 euro materiale
→ select1 Evento

20 euro spesa incasso
→ select1 Evento

villa 2 mario
→ select1 Evento

2 giorni rendering
→ select1 Evento

4 aprile benzina 50 euro alfie allevamento aspri
→ select1 Evento

---

INSERT DB:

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
MATCH ENGINE UNIFICATION — TEST VALIDATI
------------------------------------------------

Input:

villa 2 mario

Risultato:

project = Villa 2
entity = Mario
Conferma abilitata

Esito: OK

---

Input:

4 aprile benzina 50 euro alfie allevamento aspri

Risultato:

project = ASPRI
entity ambigua
hint Più entità trovate
Conferma disabilitata finché non viene scelta entità

Esito: OK

---

Input:

4 aprile benzina 50 euro alfie allevamento aspri
+ scelta manuale entity Alfie

Risultato:

Conferma abilitata

Esito: OK

---

Input:

18 min ristrutturazione bagno

Risultato:

project = Ristrutturazione Bagno
type = Tempo
Conferma abilitata

Esito: OK

---

Input:

acquisto 50 euro materiale nuovo

Risultato:

nessun project/entity
type = Spesa
Conferma abilitata

Esito: OK

---

Input:

mario

Risultato:

entity = Mario
hint Esistono entità più specifiche
Conferma abilitata

Esito: OK

---

Input:

mario rossi

Risultato:

entity = Mario Rossi
hint Esistono entità più specifiche
Conferma abilitata

Esito: OK

---

Input:

mario rossi alfredo

Risultato:

entity = Mario Rossi Alfredo
Conferma abilitata

Esito: OK

---

Input:

villa

Risultato:

project = Villa
hint Esistono progetti più specifici
Conferma abilitata

Esito: OK

---

Input:

villa 2

Risultato:

project = Villa 2
Conferma abilitata

Esito: OK

---

Input:

alfie mario rossi

Risultato:

ambiguità reale entity
Conferma disabilitata

Esito: OK

---

Input:

€500 acconto alfie mario rossi

Risultato:

500,00 € • acconto alfie mario rossi
entity ambigua

Esito: OK

---

UPDATE DB:

1 ora e 45 minuti lavoro
→ type Tempo
→ amount 105
→ unit minuti
→ raw_input aggiornato
→ updated_at aggiornato

---

OVERRIDE MANUALE:

20 euro materiale + select1 manuale Spesa
→ DB type Spesa

20 euro materiale + select1 manuale Incasso
→ DB type Incasso

---

RESET / STALE VALUE:

Sequenza:

20 euro materiale
→ select1 manuale Spesa
→ conferma
→ nuovo input villa 2 mario
→ select1 Evento

Esito:

OK

Nessuna modifica necessaria al reset select1.

---

ANOMALIE RESIDUE:

Nessuna anomalia linting edit_mode / editing_event residua.

In questa fotografia dei test, i debiti evolutivi riportati erano:

- giorni/settimane durata non convertiti automaticamente
- type classification avanzata da definire
- economic direction advanced non implementata
- match engine avanzato separato non implementato
- alias / gerarchie / deduplicazione non implementati
- command intent avanzato non implementato
- input analysis model unico non implementato
- preview ancora non view pura
- output non attivo

------------------------------------------------
UX / CLEANUP MICRO-BATCH — TEST VALIDATI
------------------------------------------------

Create nuovo evento:

Esito: OK

---

Edit evento:

Esito: OK

---

Annulla modifica:

Risultato:

- nessun update_event
- updated_at invariato
- ritorno lista eventi
- edit_mode false
- editing_event null

Esito: OK

---

Edit senza modifiche reali:

Risultato:

- no-op edit guard attivo
- nessun update_event
- updated_at invariato
- label creato/modificato invariata
- ritorno lista eventi

Esito: OK

---

Edit con modifica reale:

Risultato:

- update_event eseguito
- updated_at aggiornato
- events_new refresh dopo save
- label modificato coerente
- edit_mode reset
- editing_event reset

Esito: OK

---

Lista eventi search/filter:

Risultato:

- campo vuoto mostra lista completa
- filtro su raw_input funzionante
- filtro su type/status funzionante
- filtro su project/entity funzionante
- edit da lista filtrata funzionante
- WRITTEN / ERROR invariati

Esito: OK

------------------------------------------------
LINTING / STATE HELPER CLEANUP — TEST VALIDATI
------------------------------------------------

Linting edit_mode:

Risultato:

- edit_mode: 'value' is not defined non più presente

Esito: OK

---

Linting editing_event:

Risultato:

- editing_event: 'value' is not defined non più presente

Esito: OK

---

Create flow:

Esito: OK

---

Edit flow:

Esito: OK

---

Annulla modifica:

Esito: OK

---

Edit senza modifiche reali:

Esito: OK

---

Edit con modifica reale:

Esito: OK

---

updated_at / label creato-modificato:

Esito: OK

---

WRITTEN / ERROR:

Esito: OK

---

Regressioni:

- DB invariato
- parser invariato
- Match Engine invariato
- Type Classification invariata
- Duration Normalization invariata
- preview invariata
- lista eventi invariata

Esito: OK

------------------------------------------------
PROJECT / ENTITY CREATE SUGGESTION — TEST VALIDATI
------------------------------------------------

Input:

villa sierri 15 sopralluogo referente kappa

Risultato:

- Crea progetto disponibile
- candidate project Villa Sierri 15
- Crea entità disponibile
- candidate entity Referente Kappa
- insert_project eseguito su conferma utente
- insert_entity eseguito su conferma utente
- select_project valorizzata
- select_entity valorizzata
- evento non salvato automaticamente
- evento salvato solo dopo Conferma evento

Esito: OK

---

Input:

acquisto 50 euro materiale nuovo

Azione:

Ignora suggerimenti

Risultato:

- suggestion container chiuso
- evento salvabile con project_id null / entity_id null
- type Spesa
- amount 50
- unit euro

Esito: OK

---

Input:

alfie mario rossi

Risultato:

- ambiguità entity
- Crea entità non visibile
- Conferma disabilitata finché non risolta manualmente

Esito: OK

------------------------------------------------
UX MOBILE COHERENCE PASS — TEST VALIDATI
------------------------------------------------

Home vuota:

Risultato:

- Home visibile
- input principale visibile
- Esempi visibili
- Azioni rapide visibili
- Eventi da verificare visibile
- nav visibile in basso

Esito: OK

---

Nuovo evento → Conferma evento:

Risultato:

- insert_event eseguito
- feedback visibile
- feedback_summary mostrato
- events_new aggiornato
- dopo 1800 ms ritorno Home

Esito: OK

---

Lista eventi → Modifica → modifica reale → Conferma evento:

Risultato:

- update_event eseguito
- feedback visibile
- events_new aggiornato
- dopo 1800 ms ritorno Lista eventi

Esito: OK

---

Lista eventi → Modifica → nessuna modifica → Conferma evento:

Risultato:

- update_event NON eseguito
- nessun feedback
- ritorno immediato Lista eventi
- updated_at invariato

Esito: OK

---

Home → scrivi input → Torna alla home:

Risultato:

- input_home svuotato
- input_raw svuotato
- select resettate
- ui_state.parsed resettato
- Home visibile
- nav Home visibile
- nessun salvataggio

Esito: OK

---

Lista eventi → Modifica → Annulla modifica:

Risultato:

- edit_mode false
- editing_event null
- input svuotati
- select resettate
- ritorno Lista eventi
- nav Events visibile
- nessun update_event

Esito: OK

---

iPhone 13 Safari reale:

Problemi iniziali:

- zoom automatico su tap input
- troncamento laterale interfaccia
- select non pienamente utilizzabili come dropdown

Fix:

- font-size 16px su input/select principali

Risultato:

- nessuno zoom automatico
- layout mobile stabile
- select Tipo / Progetto / Entità funzionanti sia in digitazione sia in dropdown

Esito: OK

------------------------------------------------
COMMAND INTENT — TEST VALIDATI
------------------------------------------------

Input:

crea

Risultato:

- container_command_intent visibile
- guida con esempi
- Sintesi evento nascosta
- Dati evento nascosti
- nessun evento salvato

Esito: OK

---

Input:

crea progetto

Risultato:

- card command project incompleto
- input_command_project_name visibile
- bottone Crea progetto disabilitato a campo vuoto
- Sintesi evento nascosta
- nessun evento salvato

Esito: OK

---

Input:

crea progetto Command Final Project 2

Risultato:

- riepilogo project visibile
- btn_command_create_project visibile
- insert_project eseguito su conferma utente
- feedback Progetto creato
- ritorno Home automatico
- nessun evento salvato

Esito: OK

---

Input:

crea entità

Risultato:

- card command entity incompleto
- input_command_entity_name visibile
- bottone Crea entità disabilitato a campo vuoto
- Sintesi evento nascosta
- nessun evento salvato

Esito: OK

---

Input:

crea entità Command Final Entity 2

Risultato:

- riepilogo entity visibile
- btn_command_create_entity visibile
- insert_entity eseguito su conferma utente
- feedback Entità creata
- ritorno Home automatico
- nessun evento salvato

Esito: OK

---

Input:

crea progetto villa

Risultato:

- Elemento già presente riconosciuto
- nessun bottone crea
- nessuna duplicazione
- Sintesi evento nascosta
- nessun evento salvato

Esito: OK

---

Input:

modifica evento

Risultato:

- guida command visibile
- step leggibili
- btn_command_go_events funzionante
- lista eventi aperta
- nessun update_event
- nessun evento salvato

Esito: OK

---

Input:

modifica

Risultato:

- command rilevato
- guida generica non operativa visibile
- Sintesi evento nascosta
- Dati evento nascosti
- Conferma evento non mostrata
- nessun evento salvato

Esito: OK

---

Input:

correggi

Risultato:

- command rilevato
- guida generica non operativa visibile
- nessun evento salvato

Esito: OK

---

Input:

cambia

Risultato:

- command rilevato
- guida generica non operativa visibile
- nessun evento salvato

Esito: OK

---

Input:

30 euro spesa villa citrignano

Risultato:

- evento ordinario riconosciuto
- container_command_intent non interferisce
- Sintesi evento mostrata
- Dati evento mostrati
- Conferma evento funzionante
- feedback evento corretto
- ritorno Home automatico

Esito: OK

---

Edit evento reale:

Risultato:

- update_event eseguito
- feedback evento corretto
- ritorno Lista eventi
- evento marcato come modificato

Esito: OK

---

Edit no-op / annulla modifica:

Risultato:

- nessun update_event se non ci sono modifiche reali
- updated_at invariato
- ritorno Lista eventi

Esito: OK

------------------------------------------------
UI READINESS / VISIBILITY AGGREGATOR — TEST VALIDATI
------------------------------------------------

Test obbligatori completati:

1. evento normale

Input:

30 euro spesa villa citrignano

Esito:

OK

---

2. comando generico

Input:

crea

Esito:

OK

---

3. create project incompleto

Input:

crea progetto

Esito:

OK

---

4. create project completo

Input:

crea progetto Nome Test

Esito:

OK

---

5. create entity incompleto

Input:

crea entità

Esito:

OK

---

6. create entity completo

Input:

crea entità Nome Test

Esito:

OK

---

7. elemento già presente

Input:

crea progetto villa

Esito:

OK

---

8. guida edit

Input:

modifica evento

Esito:

OK

---

9. suggestion project/entity da evento normale

Esito:

OK

---

10. edit evento reale

Esito:

OK

---

11. edit no-op

Esito:

OK

---

12. annulla edit

Esito:

OK

---

13. feedback evento

Esito:

OK

---

14. feedback project/entity

Esito:

OK con micro-flash residuo non bloccante

---

15. events list

Esito:

OK

---

16. Home vuota + navigation dock

Esito:

OK

---

Risultati validati:

✔ flow event / command stabile
✔ container vuoto durante digitazione risolto
✔ bottom bar flash risolto
✔ edit mode chiarito
✔ Command Intent preservato
✔ create/edit/feedback/lista non regressivi
✔ DB invariato
✔ parser invariato
✔ matching invariato
✔ save flow invariato

------------------------------------------------
INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS — TEST VALIDATI
------------------------------------------------

1. Evento normale

Input:

30 euro spesa materiale

Esito:

- Sintesi visibile
- Dati evento visibili
- select visibili
- container_command_intent nascosto

Risultato:

OK

---

2. Euro senza direzione

Input:

30 euro materiale

Esito:

- warning “Definisci spesa o incasso”
- Dati evento visibili
- salvataggio ancora consentito se non ci sono blocchi matching

Risultato:

OK

---

3. Durata normalizzata

Input:

1 ora e 15 minuti lavoro

Esito:

- amount 75
- unit minuti
- type Tempo
- hint Normalizzato: 75 minuti
- readiness coerente

Risultato:

OK

---

4. Ambiguità entity

Input:

30 euro cliente test

Esito:

- entity ambigua
- hint “Più entità trovate”
- canConfirm false
- Sintesi e Dati evento visibili

Risultato:

OK

---

5. Command puro

Input:

crea progetto Nome Test

Esito:

- effectiveFlowType command
- container_command_intent visibile
- Sintesi nascosta
- Dati evento nascosti
- project/entity raw ignorati come dati evento

Risultato:

OK

---

6. Edit mode + input “crea”

Esito:

- raw command true
- command effective false
- edit mode prevale
- container_command_intent nascosto
- event/edit flow preservato
- residuo UX guidance tracciato

Risultato:

OK

---

7. Edit mode + input vuoto

Esito:

- Sintesi nascosta
- Dati evento nascosti
- Conferma nascosta
- Home idle container nascosti
- Annulla modifica visibile

Risultato:

OK

---

8. Suggestion container

Esito:

- container_association_suggestions governato da input_analysis_result
- non appare vuoto
- la notice associazioni mancanti non promette suggerimenti se non sono visibili

Risultato:

OK

---

Validazioni finali:

✔ preview_analysis_state operativo
✔ input_analysis_result operativo come fonte UI parziale
✔ in quella fase ui_visibility_state era ancora operativo e non deprecato; stato successivamente superato da Visibility Migration Completion
✔ parser invariato
✔ matching invariato
✔ create_suggestion_state invariato
✔ command_intent_state invariato
✔ save flow invariato
✔ DB invariato

------------------------------------------------
INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION — TEST VALIDATI
------------------------------------------------

Micro-batch 1:

Test:

- Home vuota
- 20 euro villa
- 2h30 rendering lavoro
- acquisto 120 euro aspri allevamento aspri
- mario sopralluogo villa 2
- selezione manuale Mario Rossi
- 20 euro villa borghese
- Ignora suggerimenti
- crea
- crea progetto Nome Test
- edit input pieno
- edit input vuoto

Esito:

✔ container_input.Hidden migrato
✔ text_input_analysis_loading.Hidden migrato
✔ btn_cancel_edit.Hidden migrato
✔ btn_cancel_input_home.Hidden migrato
✔ edit input vuoto stabile
✔ Annulla modifica resta visibile
✔ command flow preservato
✔ event flow preservato
✔ suggestion flow preservato
✔ DB invariato
✔ parser invariato
✔ matching invariato
✔ save flow invariato

Note:

- label “Importo” su durata rilevata come residuo semantico preesistente
- policy match più specifici confermata non bloccante
- nav nascosta in edit mode confermata coerente

---

Micro-batch 2 — Confirm Hidden:

Test:

- Home vuota
- 20 euro villa
- 2h30 rendering lavoro
- crea
- crea progetto Nome Test
- mario sopralluogo villa 2
- edit input pieno
- edit input vuoto

Esito:

✔ button_input_confirm.Hidden migrato
✔ canShowConfirm introdotto come visibility-only
✔ button_input_confirm.Disabled invariato
✔ button_input_confirm payload invariato
✔ command flow non mostra Conferma
✔ edit input vuoto non mostra Conferma
✔ evento/edit input pieno mostrano Conferma

---

Smoke test finale post rimozione dipendenza ui_visibility_state:

Test:

- Home vuota
- 20 euro villa
- crea
- edit input vuoto

Esito:

✔ input_analysis_result non dipende più da ui_visibility_state
✔ graph Retool confermato
✔ nessuna regressione osservata

------------------------------------------------
LINTING / RETOOL QUERY SAFETY PASS — TEST VALIDATI
------------------------------------------------

Interventi:

- risolti linting “Misleading line break before ?”
- sostituiti ternari multilinea ambigui con if / else equivalenti
- corretti:
  - input_analysis_result
  - preview_analysis_state
  - create_suggestion_state
  - command_intent_state
- eliminata query legacy typing_state
- eliminata query legacy handle_event_success

Esito:

✔ linting Retool azzerati
✔ Performance unused query risolta
✔ evento normale validato
✔ command flow validato
✔ edit flow validato
✔ feedback/routing post-save validato
✔ no regressione visibility
✔ no regressione confirm
✔ no regressione command intent
✔ DB invariato
✔ parser invariato
✔ matching invariato
✔ save flow invariato
✔ payload invariato

------------------------------------------------
PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT — TEST VALIDATI
------------------------------------------------

Input:

20 euro materiale

Risultato:

- valore visualizzato: 20,00 €
- label riga valore: Importo
- icona riga valore: €
- parser invariato
- payload invariato
- save flow invariato

Esito: OK

---

Input:

2h30 rendering lavoro

Risultato:

- parsed.amount = 150
- parsed.unit = minuti
- valore visualizzato in forma umana
- label riga valore: Durata
- icona riga valore: ⏱️
- hint normalizzazione invariato, se previsto
- parser invariato
- duration normalization invariata

Esito: OK

---

Input:

1 ora lavoro

Risultato:

- parsed.unit = minuti
- type Tempo
- label riga valore: Durata
- icona riga valore: ⏱️
- save flow invariato

Esito: OK

---

Input:

villa 2 mario

Risultato:

- amount null
- unit null
- nessuna falsa durata
- nessun falso importo
- matching/highlight invariati

Esito: OK

---

Input:

crea progetto test

Risultato:

- command intent preservato
- Sintesi evento nascosta
- nessun evento salvato

Esito: OK

---

Edit evento NEW con durata:

Risultato:

- label riga valore: Durata
- edit flow non regressivo
- update_event invariato

Esito: OK

---

Save evento normale:

Risultato:

- payload invariato
- insert_event / update_event invariati
- DB invariato

Esito: OK

Regressioni:

- DB invariato
- parser invariato
- duration normalization invariata
- type classification invariata
- matching invariato
- command intent invariato
- preview_analysis_state invariato
- input_analysis_result invariato
- button_input_confirm invariato
- payload invariato
- save flow invariato

------------------------------------------------
BUTTON CONFIRM READINESS ALIGNMENT — TEST VALIDATI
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
PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE — TEST VALIDATI
------------------------------------------------

Nodo:

PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE

Gap collegato:

G22 — Project Create Suggestion — Match Present / User Override / Auto-select Confidence

Obiettivo:

rendere più sicuro il caso in cui il sistema auto-seleziona un match generico
ma l’input suggerisce una candidate project/entity più specifica.

Modifiche runtime applicate:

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

- create_suggestion_state.data.project
- create_suggestion_state.data.entity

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

Rimossa duplicazione della selezione corrente nel container Suggerimenti associazione.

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

Regressioni escluse:

- project_state invariato
- entity_state invariato
- select_project invariato
- select_entity invariato
- btn_open_project_create invariato
- btn_open_entity_create invariato
- button_input_confirm.Disabled invariato
- button_input_confirm.Hidden invariato
- payload invariato
- insert_event invariato
- update_event invariato
- parser invariato
- DB invariato
- Supabase invariato
- Command Intent non regressivo
- edit/no-op non regressivi osservati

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
INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION — TEST / ANALISI
------------------------------------------------

Nodo:

INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION

Gap collegato:

G29 — Feedback / Input Flow Micro-flash Cleanup

Obiettivo:

analizzare flash residui durante digitazione, cambio stato input e transizioni command / event / empty.

Esito osservato:

- flash/riga container_input visibile per pochi istanti
- comportamento riproducibile soprattutto durante transizioni command → event → empty
- comportamento non bloccante
- console Retool senza errori
- nessuna regressione funzionale rilevata

Test / tentativi eseguiti:

1. Verifica Hidden container_command_intent
2. Verifica Hidden btn_cancel_input_home
3. Verifica Hidden btn_cancel_edit
4. Verifica Hidden text_input_analysis_loading
5. Verifica Hidden container_input
6. Verifica Hidden txt_command_intent_title / description
7. Test forzato container_input.Hidden = true
8. Test layout/stile container_input:
   - Height
   - Padding
   - Margin
   - Show body
   - Show border
9. Verifica container_home
10. Verifica wrapper
11. Test Strada B:
   - Variable input_shell_visible
   - micro-latch sul Change handler di input_home
   - container_input.Hidden basato su input_shell_visible

Risultato Strada B:

- input_shell_visible non ha risolto stabilmente il comportamento
- comportamento visibile sostanzialmente invariato
- input_shell_visible non mantenuto nel runtime attivo

Rollback:

container_input.Hidden mantenuto / ripristinato su:

{{ !input_analysis_result.value?.mode?.effectiveIsInputFlow }}

Il rollback storico G29 ripristinò il Change di `input_home` alla versione pre-latch dell’epoca. Nella Draft il [Change attuale](#handler-esistenti-modificati) controlla prima l’esito pendente e invalida le bozze pertinenti a testo vuoto.

Classificazione finale:

G29 resta:

RESIDUO UX MINORE ACCETTABILE / IN OSSERVAZIONE

Regressioni:

- parser invariato
- parse_input_controlled invariato
- duration normalization invariata
- type classification invariata
- matching invariato
- project_state/entity_state invariati
- command_intent_state invariato
- create_suggestion_state invariato
- input_analysis_result invariato
- preview_analysis_state invariato
- button_input_confirm.Disabled invariato
- payload invariato
- save flow invariato
- insert_event / update_event invariati
- DB invariato
- Supabase invariato
- ui_visibility_state non eliminato
- nessun cleanup globale eseguito

## Revisioni precedenti v23/v22

v23 — 2026-11-02 — Fotografia documentale Editor Base N16 da checkpoint ed export statico: Nome/Tipologia PASS LIVE storico, A2 PASS circoscritto, A3 8/8 manuale, Stato read-only e omonimie concorrenti non atomiche; nessuna nuova acquisizione LIVE in A4.

v22 — 2026-10-27 — Riconciliazione documentale post-hardening 07/08: protezioni, provenienza e limiti delle prove; nessuna modifica applicativa. Lo storico precedente segue integralmente.

## Appendice N21 — sorgenti delle proprietà

Fotografia storica del 15 novembre 2026, non postimage corrente Q2. Per parser/matcher adapter e consumer snapshot, IAR, renderer e conferma valgono le madri/proprietà della fotografia finale Q2 in apertura. In particolare il vecchio Click 08 non è più il payload builder operativo. Gli hash e i sorgenti storici restano conservati senza sovrascrivere le prove N21. Il titolo resta stabile per preservare i rinvii alla fonte storica.

Riferimento funzionale: Draft Retool Classic Logos verificata il 15 novembre 2026, pagina `page1`. I sorgenti provengono dalle postimage conservate in B1, B2/R01 e UX. Le query Project e suggestion riportano la versione UX; Entity mantiene B1. Il Click è R01 dopo la rimozione integrale della strumentazione T05. I pacchetti originali e i checkpoint sono elencati nella sezione [Provenienza delle prove N21](#provenienza-delle-prove-n21). Le formulazioni o gli estratti in snapshot storici restano legati alle rispettive date. Non è un export completo della Draft o una verifica della versione pubblicata.

La lunghezza e l’indicazione del terminatore si riferiscono ai byte UTF-8 originali. Quando il sorgente non termina con un newline, il carattere prima della chiusura del blocco fa parte della sola cornice Markdown.

| ID | Proprietà | Origine finale | SHA-256 | Byte e terminatore |
| --- | --- | --- | --- | --- |
| 01 | `project_state.query` | B1 → UX | `741d0017b34d9868b24aaa7eb3228eb5af4697c9da76b9b772f405d5f844b309` | 6350, senza LF finale |
| 02 | `entity_state.query` | B1 | `7eb43f265c94f93e40c32f9afbfb8f99b32dbad727ba817d7d774575cf1c856d` | 5198, senza LF finale |
| 03 | `create_suggestion_state.query` | B1 → UX | `d80c62472314c428124981c69ebcc0b72e0e1d933d27569b33aa15397e0e596c` | 14336, senza LF finale |
| 04 | `select_project.defaultValue` | B2/R01 | `30d64988cf7421615771411ec93701a969d1812584fe40f085a787679df712b0` | 260, senza LF finale |
| 05 | `select_project.mappedOptionDisabled` | B2/R01 | `b06771716774e705a1dede6cbd2acf45d37067f1d485aa5606e716d7c556636a` | 106, senza LF finale |
| 06 | `select_entity.defaultValue` | B2/R01 | `20ffd2f446cac550f145f33a7769b396733cafc216672a1539f817ab0cef2d58` | 258, senza LF finale |
| 07 | `select_entity.mappedOptionDisabled` | B2/R01 | `4de3ddf046fc12c5f15988540145710baaf261dde3d9849bfee2b7bad35ece97` | 105, senza LF finale |
| 08 | `button_input_confirm.click` | B2/R01 | `e65c20bd2217d9f55d2d19d401b9290fb1983d0abacb2b5610b879e61931cc7e` | 9816, senza LF finale |
| 09 | `update_event.urlParameter.id` | B2/R01 | `76784dde637aa106257ec6e5d38fbc1e3aa7e585e59f61ba47eb14b219b34125` | 25, senza LF finale |
| 10 | `preview_analysis_state.funcBody` | UX | `489e7bac944d2a1ee590cba2184c2e24965b01fbda84f98a1398756671222cf1` | 9698, senza LF finale |
| 11 | `sintesi.value` | UX | `b5ebc7d5c8d8346bb0a58fe47fadfbe736ed6946e7d5ecc483431221ede151c3` | 14353, senza LF finale |
| 12 | `select_entity.labels` | UX | `ab2de6eeb0129525ca180a0a82f54e66b56fec3d56f161badac5b52ee868ec17` | 461, senza LF finale |

### 01 · `project_state.query`

```javascript
const text = input_raw.value?.trim() || "";
const projects = projects_list.data || [];

const normalize = (str) =>
  String(str || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/\s+/g, " ")
    .trim();

const escapeRegex = (str) =>
  String(str || "").replace(/[.*+?^${}()|[\]\\]/g, "\\$&");

const cleanText = normalize(text);

if (!cleanText || cleanText.length < 3) {
  return {
    matches: [],
    count: 0,
    hasMatch: false,
    isAmbiguous: false,
    singleMatch: null,
    moreSpecificMatches: [],
    hasMoreSpecificMatches: false,
    plausibleAlternatives: [],
    hasPlausibleAlternatives: false,
    prefixAlternatives: []
  };
}

// Token testuali a confine parola: un nome non deve coincidere con una sottostringa.
const inputWords = cleanText.match(/[a-z0-9]+/g) || [];

const hasFullNameInText = (name) => {
  const cleanName = normalize(name);
  if (!cleanName) return false;

  const parts = cleanName
    .split(" ")
    .map(p => p.trim())
    .filter(Boolean);

  if (!parts.length) return false;

  const pattern = parts.map(escapeRegex).join("\\s+");
  const regex = new RegExp(`\\b${pattern}\\b`, "i");

  return regex.test(cleanText);
};

const baseMatches = projects.filter((p) => {
  const name = normalize(p.name);
  if (!name) return false;

  const nameTokens = name.match(/[a-z0-9]+/g) || [];
  const meaningfulWords = nameTokens.filter((w) => w.length > 2 && !/^\d+$/.test(w));

  // Nome numerico: richiediamo la frase completa, non un numero ricavato
  // accidentalmente dall'importo/durata/data dell'evento.
  if (nameTokens.some((w) => /^\d+$/.test(w))) {
    if (!hasFullNameInText(p.name)) return false;

    // Se dopo il nome numerico compare subito un'unita' di misura,
    // il numero puo' appartenere al valore dell'evento: scelta manuale.
    const pattern = name.split(" ").map(escapeRegex).join("\\s+");
    const numericValueContext = new RegExp(
      `\\b${pattern}\\b\\s*(?:\\b(?:euro|eur|ora|ore|h|min|minuto|minuti)\\b|€)`, "i"
    ).test(cleanText);
    return !numericValueContext;
  }

  // Evita il match vacuo su nomi brevi (es. "A", "2").
  return hasFullNameInText(p.name) ||
    (meaningfulWords.length > 0 && meaningfulWords.every((w) => inputWords.includes(w)));
});

// Priorità ai nomi completi realmente presenti nel testo
const fullNameMatches = baseMatches.filter((p) =>
  hasFullNameInText(p.name)
);

let candidates = baseMatches;

if (fullNameMatches.length > 0) {
  candidates = fullNameMatches;
}

// Rimuove match generici coperti da match più specifici.
// Esempi:
// Casa + Casa Mare → Casa Mare
// Ristrutturazione + Ristrutturazione Bagno → Ristrutturazione Bagno
// Villa + Villa 2 → Villa 2
candidates = candidates.filter((p) => {
  const name = normalize(p.name);

  return !candidates.some((other) => {
    if (other.id === p.id) return false;

    const otherName = normalize(other.name);

    return (
      otherName.length > name.length &&
      (` ${otherName} `).includes(` ${name} `)
    );
  });
});

// Questa è la corrispondenza prima di valutare eventuali varianti
// digitate parzialmente. Le varianti plausibili richiedono scelta manuale.
const baseSingleMatch = candidates.length === 1 ? candidates[0] : null;
let moreSpecificMatches = [];

if (baseSingleMatch) {
  moreSpecificMatches = projects.filter((p) => {
    if (p.id === baseSingleMatch.id) {
      return false;
    }

    const baseName = normalize(baseSingleMatch.name);
    const otherName = normalize(p.name);

    if (!baseName || !otherName) {
      return false;
    }

    return otherName.startsWith(`${baseName} `);
  });
}

// Alternativa plausibile: il token immediatamente dopo il nome-base
// coincide con l'inizio della prima parola del suffisso di un nome esistente.
// La soglia 3 caratteri e' gia' usata dalla suggestion; numeri solo esatti.
const plausibleAlternatives = [];
if (baseSingleMatch && moreSpecificMatches.length > 0) {
  const baseName = normalize(baseSingleMatch.name);
  const parts = baseName.split(" ").filter(Boolean);
  const pattern = parts.map(escapeRegex).join("\\s+");
  const typedSuffix = cleanText.match(new RegExp(`\\b${pattern}\\b\\s+([a-z0-9]+)`, "i"))?.[1] || "";

  if (typedSuffix) {
    for (const candidate of moreSpecificMatches) {
      const suffix = normalize(candidate.name).slice(baseName.length).trim();
      const first = suffix.split(" ")[0] || "";
      const isNumber = /^\d+$/.test(typedSuffix);
      const plausible = isNumber
        ? first === typedSuffix
        : typedSuffix.length >= 3 && first.startsWith(typedSuffix);
      if (plausible) plausibleAlternatives.push(candidate);
    }
  }
}

// Non preselezionare la base se il testo suggerisce una variante diversa.
if (plausibleAlternatives.length > 0) {
  const seen = new Set(candidates.map((c) => c.id));
  for (const candidate of plausibleAlternatives) {
    if (!seen.has(candidate.id)) {
      candidates.push(candidate);
      seen.add(candidate.id);
    }
  }
}
const singleMatch = candidates.length === 1 ? candidates[0] : null;

// Prefissi di parole intere, solo a fini informativi quando B1 non ha match.
const prefixAlternatives = [];
if (candidates.length === 0) {
  const byPrefix = new Map();
  const wordsIn = (" " + inputWords.join(" ") + " ");
  for (const project of projects) {
    const words = normalize(project.name).match(/[a-z0-9]+/g) || [];
    for (let size = words.length - 1; size >= 2; size--) {
      const prefix = words.slice(0, size).join(" ");
      if (!wordsIn.includes(" " + prefix + " ")) continue;
      if (!byPrefix.has(prefix)) byPrefix.set(prefix, []);
      byPrefix.get(prefix).push(project);
      break;
    }
  }
  const seen = new Set();
  for (const group of byPrefix.values()) {
    if (group.length < 2) continue;
    for (const project of group) {
      if (seen.has(project.id)) continue;
      seen.add(project.id);
      prefixAlternatives.push(project);
    }
  }
}

return {
  matches: candidates,
  count: candidates.length,
  hasMatch: candidates.length > 0,
  isAmbiguous: candidates.length > 1,
  singleMatch: singleMatch,
  moreSpecificMatches: moreSpecificMatches,
  hasMoreSpecificMatches: moreSpecificMatches.length > 0,
  plausibleAlternatives,
  hasPlausibleAlternatives: plausibleAlternatives.length > 0,
  prefixAlternatives
};
```

### 02 · `entity_state.query`

```javascript
const text = input_raw.value?.trim() || "";
const entities = entities_list.data || [];

const normalize = (str) =>
  String(str || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/\s+/g, " ")
    .trim();

const escapeRegex = (str) =>
  String(str || "").replace(/[.*+?^${}()|[\]\\]/g, "\\$&");

const cleanText = normalize(text);

if (!cleanText || cleanText.length < 3) {
  return {
    matches: [],
    count: 0,
    hasMatch: false,
    isAmbiguous: false,
    singleMatch: null,
    moreSpecificMatches: [],
    hasMoreSpecificMatches: false,
    plausibleAlternatives: [],
    hasPlausibleAlternatives: false
  };
}

const inputWords = cleanText.match(/[a-z0-9]+/g) || [];

const hasFullNameInText = (name) => {
  const cleanName = normalize(name);
  if (!cleanName) return false;

  const parts = cleanName
    .split(" ")
    .map(p => p.trim())
    .filter(Boolean);

  if (!parts.length) return false;

  const pattern = parts.map(escapeRegex).join("\\s+");
  const regex = new RegExp(`\\b${pattern}\\b`, "i");

  return regex.test(cleanText);
};

const baseMatches = entities.filter((e) => {
  const name = normalize(e.name);
  if (!name) return false;

  const nameTokens = name.match(/[a-z0-9]+/g) || [];
  const meaningfulWords = nameTokens.filter((w) => w.length > 2 && !/^\d+$/.test(w));

  // Un suffisso numerico dell'entità non può sparire dal riconoscimento.
  if (nameTokens.some((w) => /^\d+$/.test(w))) {
    if (!hasFullNameInText(e.name)) return false;

    // Se dopo il nome numerico compare subito un'unita' di misura,
    // il numero puo' appartenere al valore dell'evento: scelta manuale.
    const pattern = name.split(" ").map(escapeRegex).join("\\s+");
    const numericValueContext = new RegExp(
      `\\b${pattern}\\b\\s*(?:\\b(?:euro|eur|ora|ore|h|min|minuto|minuti)\\b|€)`, "i"
    ).test(cleanText);
    return !numericValueContext;
  }

  return hasFullNameInText(e.name) ||
    (meaningfulWords.length > 0 && meaningfulWords.every((w) => inputWords.includes(w)));
});

// Priorità ai nomi completi realmente presenti nel testo
const fullNameMatches = baseMatches.filter((e) =>
  hasFullNameInText(e.name)
);

let candidates = baseMatches;

if (fullNameMatches.length > 0) {
  candidates = fullNameMatches;
}

// Rimuove match generici coperti da match più specifici.
// Esempi:
// Marco + Marco Rossi → Marco Rossi
// Mario + Mario Rossi → Mario Rossi
// Cliente + Cliente Test → Cliente Test
candidates = candidates.filter((e) => {
  const name = normalize(e.name);

  return !candidates.some((other) => {
    if (other.id === e.id) return false;

    const otherName = normalize(other.name);

    return (
      otherName.length > name.length &&
      (` ${otherName} `).includes(` ${name} `)
    );
  });
});

// Questa è la corrispondenza prima di valutare eventuali varianti
// digitate parzialmente. Le varianti plausibili richiedono scelta manuale.
const baseSingleMatch = candidates.length === 1 ? candidates[0] : null;
let moreSpecificMatches = [];

if (baseSingleMatch) {
  moreSpecificMatches = entities.filter((e) => {
    if (e.id === baseSingleMatch.id) {
      return false;
    }

    const baseName = normalize(baseSingleMatch.name);
    const otherName = normalize(e.name);

    if (!baseName || !otherName) {
      return false;
    }

    return otherName.startsWith(`${baseName} `);
  });
}

// Alternativa plausibile: il token immediatamente dopo il nome-base
// coincide con l'inizio della prima parola del suffisso di un nome esistente.
// La soglia 3 caratteri e' gia' usata dalla suggestion; numeri solo esatti.
const plausibleAlternatives = [];
if (baseSingleMatch && moreSpecificMatches.length > 0) {
  const baseName = normalize(baseSingleMatch.name);
  const parts = baseName.split(" ").filter(Boolean);
  const pattern = parts.map(escapeRegex).join("\\s+");
  const typedSuffix = cleanText.match(new RegExp(`\\b${pattern}\\b\\s+([a-z0-9]+)`, "i"))?.[1] || "";

  if (typedSuffix) {
    for (const candidate of moreSpecificMatches) {
      const suffix = normalize(candidate.name).slice(baseName.length).trim();
      const first = suffix.split(" ")[0] || "";
      const isNumber = /^\d+$/.test(typedSuffix);
      const plausible = isNumber
        ? first === typedSuffix
        : typedSuffix.length >= 3 && first.startsWith(typedSuffix);
      if (plausible) plausibleAlternatives.push(candidate);
    }
  }
}

// Non preselezionare la base se il testo suggerisce una variante diversa.
if (plausibleAlternatives.length > 0) {
  const seen = new Set(candidates.map((c) => c.id));
  for (const candidate of plausibleAlternatives) {
    if (!seen.has(candidate.id)) {
      candidates.push(candidate);
      seen.add(candidate.id);
    }
  }
}
const singleMatch = candidates.length === 1 ? candidates[0] : null;

return {
  matches: candidates,
  count: candidates.length,
  hasMatch: candidates.length > 0,
  isAmbiguous: candidates.length > 1,
  singleMatch: singleMatch,
  moreSpecificMatches: moreSpecificMatches,
  hasMoreSpecificMatches: moreSpecificMatches.length > 0,
  plausibleAlternatives,
  hasPlausibleAlternatives: plausibleAlternatives.length > 0
};
```

### 03 · `create_suggestion_state.query`

```javascript
const text = input_raw.value?.trim() || "";

const normalize = (str) =>
  String(str || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/\s+/g, " ")
    .trim();

const toTitleCase = (str) =>
  String(str || "")
    .trim()
    .replace(/\s+/g, " ")
    .split(" ")
    .map((part) => {
      if (/^\d+$/.test(part)) return part;
      return part.charAt(0).toUpperCase() + part.slice(1).toLowerCase();
    })
    .join(" ");

const cleanText = normalize(text);

const projects = projects_list.data || [];
const entities = entities_list.data || [];

const projectData = project_state.data || {};
const entityData = entity_state.data || {};

const projectCount = Number(projectData.count ?? projectData.matches?.length ?? 0);
const entityCount = Number(entityData.count ?? entityData.matches?.length ?? 0);

const projectIsAmbiguous =
  Boolean(projectData.isAmbiguous) || projectCount > 1;

const entityIsAmbiguous =
  Boolean(entityData.isAmbiguous) || entityCount > 1;

const projectHasSingle =
  Boolean(projectData.singleMatch?.id) || Boolean(select_project.value);

const entityHasSingle =
  Boolean(entityData.singleMatch?.id) || Boolean(select_entity.value);

const isMeaningful = cleanText.length >= 3;

const escapeRegex = (str) =>
  String(str || "").replace(/[.*+?^${}()|[\]\\]/g, "\\$&");

const STOPWORDS_BASE = [
  "il", "lo", "la", "i", "gli", "le",
  "un", "uno", "una",
  "di", "del", "dello", "della", "dei", "degli", "delle",
  "a", "al", "allo", "alla", "ai", "agli", "alle",
  "da", "dal", "dallo", "dalla", "dai", "dagli", "dalle",
  "in", "nel", "nello", "nella", "nei", "negli", "nelle",
  "con", "su", "per", "tra", "fra",
  "e", "ed", "o"
];

const UNIT_KEYWORDS = [
  "euro", "eur", "ora", "ore", "h",
  "min", "minuto", "minuti",
  "giorno", "giorni", "settimana", "settimane",
  "giornata", "giornate"
];

const ECONOMIC_KEYWORDS = [
  "spesa", "acquisto", "acquistato", "comprato",
  "pagato", "pagamento", "costo", "costi",
  "uscita", "incasso", "incassato", "entrata",
  "vendita", "venduto",
  "acconto", "saldo",
  "dato", "dati",
  "versato", "versati",
  "ricevuto", "ricevuti",
  "fattura", "fatture",
  "preventivo", "preventivi",
  "ordine", "ordini",
  "cliente", "clienti",
  "fornitore", "fornitori"
];

const OPERATIONAL_CAUSAL_WORDS = [
  "sopralluogo", "sopralluoghi",
  "urgente", "urgenza",
  "lavoro", "lavori",
  "materiale", "materiali",
  "nuovo", "nuova", "nuovi", "nuove",
  "benzina",
  "mangime",
  "vaccino", "vaccini", "vaccinazione",
  "test", "prova", "prove", "regressione",
  "rendering", "render",
  "visita", "visite",
  "controllo", "controlli",
  "verifica", "verifiche",
  "manutenzione",
  "riparazione",
  "consegna", "consegnato",
  "ritiro", "ritirato"
];

const MONTH_WORDS = [
  "gennaio", "febbraio", "marzo", "aprile", "maggio", "giugno",
  "luglio", "agosto", "settembre", "ottobre", "novembre", "dicembre"
];

const stopWords = new Set([
  ...STOPWORDS_BASE,
  ...UNIT_KEYWORDS,
  ...ECONOMIC_KEYWORDS,
  ...OPERATIONAL_CAUSAL_WORDS,
  ...MONTH_WORDS
]);

const isStopWord = (word) => stopWords.has(normalize(word));

const stripKnownTokens = (input) => {
  let s = ` ${normalize(input)} `;

  // date numeriche
  s = s.replace(/\b\d{1,2}\/\d{1,2}(?:\/\d{2,4})?\b/g, " ");

  // date testuali
  for (const m of MONTH_WORDS) {
    s = s.replace(new RegExp(`\\b\\d{1,2}\\s+${m}\\b`, "g"), " ");
  }

  // importi euro
  s = s
    .replace(/€\s*\d{1,3}(?:\.\d{3})*(?:[,.]\d+)?/g, " ")
    .replace(/€\s*\d+(?:[,.]\d+)?/g, " ")
    .replace(/\b\d{1,3}(?:\.\d{3})*(?:[,.]\d+)?\s*(€|euro|eur)\b/g, " ")
    .replace(/\b\d+(?:[,.]\d+)?\s*(€|euro|eur)\b/g, " ")
    .replace(/\b(euro|eur)\s*\d{1,3}(?:\.\d{3})*(?:[,.]\d+)?\b/g, " ")
    .replace(/\b(euro|eur)\s*\d+(?:[,.]\d+)?\b/g, " ");

  // durate ore/minuti semplici e composte
  s = s
    .replace(/\b\d+(?:[,.]\d+)?\s*(h|ora|ore)\s*(?:e\s*)?\d{1,2}\s*(minuti|minuto|min)?\b/g, " ")
    .replace(/\b\d+(?:[,.]\d+)?\s*h\s*\d{1,2}\b/g, " ")
    .replace(/\b\d+(?:[,.]\d+)?\s*(h|ora|ore|minuti|minuto|min)\b/g, " ")
    .replace(/\b(h|minuti|minuto|min)\s*\d+(?:[,.]\d+)?\b/g, " ");

  return s.replace(/\s+/g, " ").trim();
};

const hasPhraseInText = (phrase, sourceText) => {
  const cleanPhrase = normalize(phrase);
  if (!cleanPhrase) return false;

  const parts = cleanPhrase.split(" ").filter(Boolean);
  if (!parts.length) return false;

  const pattern = parts.map(escapeRegex).join("\\s+");
  const regex = new RegExp(`\\b${pattern}\\b`, "i");

  return regex.test(sourceText);
};

const existsNormalized = (name, records) => {
  const n = normalize(name);
  return records.some((r) => normalize(r?.name) === n);
};

// Solo il record-base gia' identificato dallo state o scelto per UUID
// puo' originare un'estensione. L'esistenza del nome si controlla sul totale.
const findExtensionCandidate = (baseRecords, allRecords, excludedPhrases = []) => {
  const stripped = stripKnownTokens(cleanText);

  const normalizedExcluded = excludedPhrases
    .map((p) => normalize(p))
    .filter(Boolean);

  const containsExcludedPhrase = (candidate) => {
    const normalizedCandidate = normalize(candidate);

    return normalizedExcluded.some((phrase) => {
      if (!phrase) return false;

      const parts = phrase.split(" ").filter(Boolean);
      if (!parts.length) return false;

      const pattern = parts.map(escapeRegex).join("\\s+");
      const regex = new RegExp(`\\b${pattern}\\b`, "i");

      return regex.test(normalizedCandidate);
    });
  };

  const sorted = [...baseRecords]
    .filter((r) => r?.name)
    .sort((a, b) => normalize(b.name).length - normalize(a.name).length);

  for (const record of sorted) {
    const baseName = normalize(record.name);

    if (!baseName || !hasPhraseInText(baseName, stripped)) {
      continue;
    }

    const baseParts = baseName.split(" ").filter(Boolean);
    const pattern = baseParts.map(escapeRegex).join("\\s+");

    const regex = new RegExp(`\\b${pattern}\\b\\s*([a-z0-9\\s]*)`, "i");
    const match = stripped.match(regex);

    if (!match || !match[1]) {
      continue;
    }

    const trailingWords = match[1]
      .split(" ")
      .map((w) => w.trim())
      .filter(Boolean);

    const usefulExtra = [];

    for (const word of trailingWords) {
      const cleanWord = normalize(word);

      if (!cleanWord) continue;

      if (isStopWord(cleanWord)) {
        break;
      }

      if (cleanWord.length >= 3 || /^\d+$/.test(cleanWord)) {
        usefulExtra.push(cleanWord);
      }

      if (usefulExtra.length >= 3) {
        break;
      }
    }

    if (!usefulExtra.length) {
      continue;
    }

    const candidateNormalized = `${baseName} ${usefulExtra.join(" ")}`
      .replace(/\s+/g, " ")
      .trim();

    if (candidateNormalized === baseName) {
      continue;
    }

    if (existsNormalized(candidateNormalized, allRecords)) {
      continue;
    }

    // Protezione cross-layer:
    // se la candidate contiene un project/entity già riconosciuto nell'altro layer,
    // non va proposta.
    if (containsExcludedPhrase(candidateNormalized)) {
      continue;
    }

    return {
      candidateName: toTitleCase(candidateNormalized),
      baseName: record.name,
      reason: "extension"
    };
  }

  return null;
};

const findNameById = (records, id) =>
  records.find((r) => r.id === id)?.name || null;

const projectSelectedName =
  findNameById(projects, select_project.value) ||
  projectData.singleMatch?.name ||
  null;

const entitySelectedName =
  findNameById(entities, select_entity.value) ||
  entityData.singleMatch?.name ||
  null;

const projectDetectedNames = [
  projectSelectedName,
  ...(Array.isArray(projectData.matches) ? projectData.matches.map((p) => p.name) : [])
].filter(Boolean);

const entityDetectedNames = [
  entitySelectedName,
  ...(Array.isArray(entityData.matches) ? entityData.matches.map((e) => e.name) : [])
].filter(Boolean);

const buildLayerSuggestion = ({
  layer,
  count,
  isAmbiguous,
  hasSingle,
  records,
  label
}) => {
  const noMatch = isMeaningful && count === 0 && !isAmbiguous && !hasSingle;

  // Il matching resta autorita' dello state. Non ripercorrere il repertorio
  // per individuare autonomamente un record-base alternativo.
  const stateData = layer === "project" ? projectData : entityData;
  const chosenId = layer === "project" ? select_project.value : select_entity.value;
  const selectedRecord = chosenId ? records.find((r) => r.id === chosenId) : null;
  const canonicalBase = selectedRecord || stateData.singleMatch || null;
  const baseRecords = canonicalBase ? [canonicalBase] : [];
  const hasPlausibleAlternatives =
    Array.isArray(stateData.plausibleAlternatives) &&
    stateData.plausibleAlternatives.length > 0;

  const hasPrefixAlternatives =
    layer === "project" && (stateData.prefixAlternatives?.length ?? 0) > 0;

  const canLookForCandidate =
    isMeaningful &&
    !isAmbiguous &&
    hasSingle &&
    Boolean(canonicalBase) &&
    !hasPlausibleAlternatives &&
    !hasPrefixAlternatives;

  const excludedPhrases = layer === "project" ? entityDetectedNames : projectDetectedNames;
  const extension = canLookForCandidate
    ? findExtensionCandidate(baseRecords, records, excludedPhrases)
    : null;

  const candidateName = extension?.candidateName || null;

  const hasStrongCandidate =
    Boolean(candidateName) &&
    !existsNormalized(candidateName, records);

  const shouldShowNoMatchHint = noMatch && !hasPrefixAlternatives;

  // In caso di estensione con singleMatch, possiamo suggerire creazione
  // anche se il layer ha già un valore selezionato.
  const shouldSuggestCreate =
    hasStrongCandidate &&
    !isAmbiguous &&
    (
      noMatch ||
      hasSingle
    );

  let message = null;

  if (shouldSuggestCreate) {
    message = `Crea ${label} “${candidateName}”`;
  } else if (shouldShowNoMatchHint) {
    message = `Nessun ${label} associato`;
  }

return {
  layer,
  noMatch,
  isAmbiguous,
  hasSingle,
  shouldShowNoMatchHint,
  shouldSuggestCreate,
  candidateName,
  draftName: candidateName || "",
  reason: hasStrongCandidate ? extension.reason : null,
  baseName: extension?.baseName || null,

  // G22 — match presente + possibile estensione più specifica.
  // Non blocca il salvataggio.
  // Serve alla UI per segnalare che esiste già una selezione attiva
  // diversa dalla candidate suggerita.
  requiresUserOverride:
    Boolean(hasSingle) &&
    Boolean(hasStrongCandidate) &&
    extension?.reason === "extension",

  message
};
};

const project = buildLayerSuggestion({
  layer: "project",
  count: projectCount,
  isAmbiguous: projectIsAmbiguous,
  hasSingle: projectHasSingle,
  records: projects,
  label: "progetto"
});

const entity = buildLayerSuggestion({
  layer: "entity",
  count: entityCount,
  isAmbiguous: entityIsAmbiguous,
  hasSingle: entityHasSingle,
  records: entities,
  label: "entità"
});

// -----------------------------
// ENTITY AUTOFILL CANDIDATE — CONTROLLED MINIMAL
// -----------------------------
// Serve solo a precompilare input_new_entity_name.
// Non crea entità, non seleziona entità, non modifica match.

// Candidate consentita solo in caso di no-match entity reale,
// senza ambiguità e senza entity già selezionata.
const canBuildEntityAutofillCandidate =
  isMeaningful &&
  entity.noMatch &&
  !entity.isAmbiguous &&
  !entity.hasSingle;

// Parole che possono indicare una entità/persona/contatto.
// Manteniamo lista corta per evitare falsi positivi tipo "materiale nuovo".
const ENTITY_PREFIX_WORDS = [
  "referente",
  "tecnico",
  "cliente",
  "fornitore",
  "operaio",
  "collaboratore",
  "contatto",
  "responsabile",
  "muratore",
  "idraulico",
  "elettricista",
  "geometra",
  "architetto"
];

const findEntityAutofillCandidate = () => {
  if (!canBuildEntityAutofillCandidate) {
    return null;
  }

  let stripped = stripKnownTokens(cleanText);

  // Rimuove nomi progetto già rilevati/selezionati.
  let projectMatchNames = [];

if (Array.isArray(projectData.matches)) {
  projectMatchNames = projectData.matches.map((p) => p.name);
}

const projectNamesToRemove = [
  projectSelectedName,
  ...projectMatchNames
].filter(Boolean);

  for (const name of projectNamesToRemove) {
    const cleanName = normalize(name);
    if (!cleanName) continue;

    const parts = cleanName.split(" ").filter(Boolean);
    const pattern = parts.map(escapeRegex).join("\\s+");
    stripped = stripped.replace(new RegExp(`\\b${pattern}\\b`, "gi"), " ");
  }

  // Rimuove parole operative residue.
  for (const word of OPERATIONAL_CAUSAL_WORDS) {
    stripped = stripped.replace(new RegExp(`\\b${escapeRegex(word)}\\b`, "gi"), " ");
  }

  stripped = stripped
    .replace(/\s+/g, " ")
    .trim();

  if (!stripped) {
    return null;
  }

  const words = stripped
    .split(" ")
    .map((w) => normalize(w))
    .filter(Boolean)
    .filter((w) => !isStopWord(w));

  if (!words.length) {
    return null;
  }

  // Cerca pattern con prefisso entity forte:
  // referente kappa
  // tecnico alfa
  // cliente rossi
  const prefixIndex = words.findIndex((w) =>
    ENTITY_PREFIX_WORDS.includes(w)
  );

  if (prefixIndex < 0) {
    return null;
  }

  const candidateWords = [];

  for (let i = prefixIndex; i < words.length; i++) {
    const word = words[i];

    if (!word) break;
    if (isStopWord(word) && !ENTITY_PREFIX_WORDS.includes(word)) break;

    if (word.length >= 3 || /^\d+$/.test(word)) {
      candidateWords.push(word);
    }

    if (candidateWords.length >= 3) {
      break;
    }
  }

  // Richiediamo almeno:
  // - prefisso + un secondo token
  // così evitiamo candidate troppo deboli tipo solo "tecnico".
  if (candidateWords.length < 2) {
    return null;
  }

  const candidateNormalized = candidateWords.join(" ").trim();

  if (!candidateNormalized) {
    return null;
  }

  if (existsNormalized(candidateNormalized, entities)) {
    return null;
  }

  return toTitleCase(candidateNormalized);
};

const entityAutofillCandidate = findEntityAutofillCandidate();

if (
  entityAutofillCandidate &&
  !entity.candidateName &&
  !entity.draftName
) {
  entity.candidateName = entityAutofillCandidate;
  entity.draftName = entityAutofillCandidate;
}

return {
  input: text,
  cleanText,
  project,
  entity
};
```

### 04 · `select_project.defaultValue`

```text
{{
  (() => {
    if (edit_mode.data === true) {
      return editing_event.data?.project_id || null;
    }

    const singleMatch = project_state.data?.singleMatch || null;
    return singleMatch?.status === "ACTIVE" ? singleMatch.id || null : null;
  })()
}}
```

### 05 · `select_project.mappedOptionDisabled`

```text
{{ item.status !== "ACTIVE" && !(edit_mode.data === true && item.id === editing_event.data?.project_id) }}
```

### 06 · `select_entity.defaultValue`

```text
{{
  (() => {
    if (edit_mode.data === true) {
      return editing_event.data?.entity_id || null;
    }

    const singleMatch = entity_state.data?.singleMatch || null;
    return singleMatch?.status === "ACTIVE" ? singleMatch.id || null : null;
  })()
}}
```

### 07 · `select_entity.mappedOptionDisabled`

```text
{{ item.status !== "ACTIVE" && !(edit_mode.data === true && item.id === editing_event.data?.entity_id) }}
```

### 08 · `button_input_confirm.click`

```javascript
if (window.__logosEventConfirmPending) return;

// --- INSERT / UPDATE SWITCH ---
const parsed = ui_state.value?.parsed || {};

const payload = {
  raw_input: input_raw.value,
  type: select1.value || "Evento",
  amount: parsed.amount,
  unit: parsed.unit,
  event_date: parsed.event_date,
  project_id: select_project.value || null,
  entity_id: select_entity.value || null
};

// --- NO-OP EDIT GUARD ---
// Se siamo in edit mode ma il payload non cambia nulla,
// non eseguiamo update_event e non aggiorniamo updated_at.

const wasEditMode = edit_mode.data;
const originalEvent = editing_event.data;

// --- EDIT MODE COMMAND GUARD ---
// In edit mode un command riconosciuto non deve diventare update_event.
// Esempi:
// - modifica
// - correggi
// - cambia
// - crea progetto test
// - crea entità test
//
// Non salva.
// Non crea project/entity.
// Non chiude edit mode.
// L’utente può correggere l’input oppure premere Annulla modifica.

const normalizeCommandText = (value) => {
  return String(value || "")
    .toLowerCase()
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/\s+/g, " ")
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

const normalizeComparable = (value) => {
  if (value === undefined || value === "") return null;
  return value;
};

const normalizeNumberComparable = (value) => {
  if (value === undefined || value === null || value === "") return null;
  const n = Number(value);
  return Number.isNaN(n) ? value : n;
};

// Confronto no-op basato solo sui campi modificabili dall'utente.
// amount / unit / event_date sono derivati dal parser:
// se l'utente non cambia input, non devono generare update_event.

const sameText =
  String(normalizeComparable(payload.raw_input) || "") ===
  String(normalizeComparable(originalEvent?.raw_input) || "");

const sameType =
  String(normalizeComparable(payload.type) || "Evento") ===
  String(normalizeComparable(originalEvent?.type) || "Evento");

const sameProject =
  String(normalizeComparable(payload.project_id) || "") ===
  String(normalizeComparable(originalEvent?.project_id) || "");

const sameEntity =
  String(normalizeComparable(payload.entity_id) || "") ===
  String(normalizeComparable(originalEvent?.entity_id) || "");

const isSamePayload =
  wasEditMode &&
  originalEvent &&
  sameText &&
  sameType &&
  sameProject &&
  sameEntity;

if (isSamePayload) {
  // reset edit mode senza salvare
  if (window.__parseTimer) {
    clearTimeout(window.__parseTimer);
    window.__parseTimer = null;
  }

  trigger_parse_debounced.cancel?.();

  window.__logos_edit_mode_value = false;
await edit_mode.trigger();

window.__logos_editing_event_value = null;
await editing_event.trigger();

  await input_home.setValue("");
  await input_raw.setValue("");

  select_project.clearValue();
  select_entity.clearValue();
  select1.clearValue?.();

  ui_state.setValue({
  ...ui_state.value,
  view: "events",
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "idle",
  feedback_text: null,
  feedback_project: null,
  feedback_summary: null
});

  container_input.setHidden(true);
  container_home.setHidden(true);
  container_feedback.setHidden(true);
  container_events_list.setHidden(false);

  return;
}

const feedbackText = input_raw.value;
const feedbackProject = select_project.selectedItem?.name || null;
const feedbackEntity = select_entity.selectedItem?.name || null;

const formatFeedbackDate = (dateStr) => {
  if (!dateStr) return "—";
  const [y, m, d] = String(dateStr).split("-");
  if (!y || !m || !d) return "—";
  return `${d}/${m}/${y}`;
};

const formatFeedbackAmount = (amount, unit) => {
  const num = Number(amount);

  if (!Number.isFinite(num) || !unit) return "—";

  if (unit === "euro") {
    return `${num.toLocaleString("it-IT", {
      useGrouping: true,
      minimumFractionDigits: 2,
      maximumFractionDigits: 2
    })} €`;
  }

  if (unit === "minuti") {
    return `${num.toLocaleString("it-IT", {
      useGrouping: true,
      minimumFractionDigits: 0,
      maximumFractionDigits: 0
    })} minuti`;
  }

  return `${num.toLocaleString("it-IT")} ${unit}`;
};

const feedbackSummary = {
  type: payload.type || "Evento",
  date: formatFeedbackDate(payload.event_date),
  amount: formatFeedbackAmount(payload.amount, payload.unit),
  project: feedbackProject || "—",
  entity: feedbackEntity || "—",
  text: feedbackText || "—"
};

// Verifica soltanto le nuove FK non vuote usando il risultato del GET senza cache.
const associationsToVerify = [
  { label: "Progetto", id: payload.project_id, unchanged: wasEditMode && sameProject, query: projects_list },
  { label: "Entità", id: payload.entity_id, unchanged: wasEditMode && sameEntity, query: entities_list }
].filter(({ id, unchanged }) => id && !unchanged);

const warn = (title, description) => utils.showNotification({
  title,
  description,
  notificationType: "warning"
});

if (wasEditMode && !originalEvent?.id) {
  warn("Evento non verificabile", "Riapri l’evento prima di salvare.");
  return;
}

window.__logosEventConfirmPending = true;
try {
  const results = await Promise.all(associationsToVerify.map(async ({ label, id, query }) => {
    try {
      const rows = await query.trigger();
      const matches = Array.isArray(rows) ? rows.filter(row => row?.id === id) : [];
      if (matches.length !== 1 || !["ACTIVE", "INACTIVE", null].includes(matches[0].status)) {
        return { label, reason: "Stato non verificabile" };
      }
      return matches[0].status === "ACTIVE" ? null : { label, reason: "Anagrafica non attiva" };
    } catch {
      return { label, reason: "Stato non verificabile" };
    }
  }));

  const blocked = results.find(Boolean);
  if (blocked) {
    warn(blocked.reason, `${blocked.label}: scegli un’anagrafica attiva o riprova la verifica.`);
    return;
  }

  if (
    edit_mode.data !== wasEditMode ||
    (wasEditMode && editing_event.data?.id !== originalEvent.id) ||
    input_raw.value !== payload.raw_input ||
    (select1.value || "Evento") !== payload.type ||
    (select_project.value || null) !== payload.project_id ||
    (select_entity.value || null) !== payload.entity_id
  ) {
    warn("Dati evento cambiati", "Controlla i dati correnti e premi di nuovo Conferma.");
    return;
  }

  // Esegui il salvataggio prima di pulire input e selezioni.
  try {
    if (wasEditMode) {
      await update_event.trigger({ additionalScope: { ...payload, confirm_event_id: originalEvent.id } });
    } else {
      await insert_event.trigger({ additionalScope: payload });
    }
  } catch {
    warn("Salvataggio non verificato", "Controlla la lista eventi prima di riprovare.");
    return;
  }
// Mantieni il lock anche durante il reset e la transizione al feedback.
// Il finally è posto a fine handler per coprire entrambe le fasi.

// RESET INPUT / SELECT PRIMA DEL FEEDBACK
// Motivo: input_home.setValue("") può attivare handler di change.
// Quindi il feedback va impostato come ultimo stato UI visibile.

if (window.__parseTimer) {
  clearTimeout(window.__parseTimer);
  window.__parseTimer = null;
}

trigger_parse_debounced.cancel?.();

await input_home.setValue("");
await input_raw.setValue("");

select_project.clearValue();
select_entity.clearValue();
select1.clearValue?.();

// MOSTRA FEEDBACK COME ULTIMO STATO UI
ui_state.setValue({
  ...ui_state.value,
  parsed: {
    amount: null,
    unit: null,
    event_date: null
  },
  status: "success",
  view: "feedback",
  feedback_text: feedbackText,
  feedback_project: feedbackProject,
  feedback_summary: feedbackSummary
});

// ALLINEAMENTO CONTAINER ESPLICITO
container_home.setHidden(true);
container_input.setHidden(true);
container_events_list.setHidden(true);
container_feedback.setHidden(false);

// ora la lista legge il dato aggiornato
await events_new.trigger();

// reset edit mode dopo il salvataggio
if (wasEditMode) {
  window.__logos_edit_mode_value = false;
  await edit_mode.trigger();

  window.__logos_editing_event_value = null;
  await editing_event.trigger();
}

// --- AUTO RETURN AFTER FEEDBACK ---
// Nuovo evento: feedback breve → Home
// Modifica evento reale: feedback breve → Lista eventi
// Gestito qui per evitare conflitti con insert_event/update_event success handlers.

const returnViewAfterFeedback = wasEditMode ? "events" : "home";

if (window.__logos_feedback_timer) {
  clearTimeout(window.__logos_feedback_timer);
  window.__logos_feedback_timer = null;
}

window.__logos_feedback_timer = setTimeout(() => {
  ui_state.setValue({
    ...ui_state.value,
    view: returnViewAfterFeedback,
    parsed: {
      amount: null,
      unit: null,
      event_date: null
    },
    status: "idle",
    feedback_text: null,
    feedback_project: null,
    feedback_summary: null
  });

  container_feedback.setHidden(true);
  container_input.setHidden(true);

  if (returnViewAfterFeedback === "events") {
    container_home.setHidden(true);
    container_events_list.setHidden(false);
  } else {
    container_events_list.setHidden(true);
    container_home.setHidden(false);
  }

  window.__logos_feedback_timer = null;
}, 1800);
} finally {
  window.__logosEventConfirmPending = false;
}
```

### 09 · `update_event.urlParameter.id`

```text
eq.{{ confirm_event_id }}
```

**Versione storica.** La proprietà attiva nella Draft è nel [registro M06](#proprieta-m06).

### 10 · `preview_analysis_state.funcBody`

```javascript
const text = String({{ input_raw.value || "" }}).trim();
const lowerText = text.toLowerCase();

const parsed = {{ ui_state.value?.parsed || {} }};
const parsedAmount = parsed.amount || null;
const parsedUnit = parsed.unit || null;

const projects = {{ projects_list.data || [] }};
const entities = {{ entities_list.data || [] }};

const projectId = {{ select_project.value || null }};
const entityId = {{ select_entity.value || null }};

const selectedProject =
  projects.find(p => p.id === projectId)?.name || null;

const selectedEntity =
  entities.find(e => e.id === entityId)?.name || null;

const entityMatch = {{ entity_state.data || {} }};
const projectMatch = {{ project_state.data || {} }};

const selectType = String({{ select1.value || "Evento" }});

// -----------------------------
// DURATION DETECTION — SAME LOGIC AS CURRENT SINTESI
// -----------------------------

const hasHourDurationInput =
  /\b\d+(?:[,.]\d+)?\s*(h|ora|ore)\b/.test(lowerText) ||
  /\b\d+(?:[,.]\d+)?\s*h\s*\d{1,2}\b/.test(lowerText) ||
  /\bh\s*\d+(?:[,.]\d+)?\b/.test(lowerText);

const hasAmbiguousLongDuration =
  /\b\d+(?:[,.]\d+)?\s*(giorno|giorni|settimana|settimane|giornata|giornate)\b/.test(lowerText) ||
  /\b(giorno|giorni|settimana|settimane|giornata|giornate)\s*\d+(?:[,.]\d+)?\b/.test(lowerText) ||
  /\bmezza giornata\b/.test(lowerText);

const formatDurationMinutesIT = (minutesValue) => {
  const total = Number(minutesValue);

  if (!Number.isFinite(total)) return null;

  const rounded = Math.round(total);

  return `${rounded.toLocaleString("it-IT", {
    useGrouping: true,
    minimumFractionDigits: 0,
    maximumFractionDigits: 0
  })} ${rounded === 1 ? "minuto" : "minuti"}`;
};

// -----------------------------
// MATCH STATE
// -----------------------------

const entityMatchCount =
  Number(entityMatch.count ?? entityMatch.matches?.length ?? 0);

const projectMatchCount =
  Number(projectMatch.count ?? projectMatch.matches?.length ?? 0);

const entityIsAmbiguous =
  Boolean(entityMatch.isAmbiguous) || entityMatchCount > 1;

const projectIsAmbiguous =
  Boolean(projectMatch.isAmbiguous) || projectMatchCount > 1;

const isMeaningful = lowerText.length >= 3;

const suggestionState = {{ create_suggestion_state.data || {} }};
const projectSuggestion = suggestionState.project || {};
const entitySuggestion = suggestionState.entity || {};

// -----------------------------
// ACTION MAPPER
// -----------------------------

const getHintAction = (hintText) => {
  const value = String(hintText || "");

  if (value.includes("Più entità trovate")) {
    return "Scegli l’entità corretta nel campo Entità.";
  }

  if (value.includes("Più progetti trovati")) {
    return "Scegli il progetto corretto nel campo Progetto.";
  }

  if (value.includes("Definisci spesa o incasso")) {
    return "Controlla il campo Tipo evento.";
  }

  if (value.includes("Normalizzato:")) {
    return "Controlla che la durata interpretata sia corretta.";
  }

  if (value.includes("Durata ambigua")) {
    return "Specifica ore o minuti se vuoi salvare una durata analizzabile.";
  }

  return "Controlla i dati evento prima di confermare.";
};

const hints = [];

const pushHint = (text, color, actionOverride = null) => {
  hints.push({
    text,
    color,
    action: actionOverride || getHintAction(text)
  });
};

// -----------------------------
// AMBIGUITÀ MATCH
// -----------------------------

const availability = record =>
  record.status === "ACTIVE" ? "disponibile" :
  record.status === "INACTIVE" ? "inattivo" : "Stato da definire";

const showAlternatives = (title, records, field, blocking) => {
  const candidates = [...new Map(records.filter(r => r?.id).map(r => [r.id, r])).values()];
  if (!candidates.length) {
    if (blocking) pushHint(title, "#dc2626");
    return;
  }
  const active = candidates.filter(r => r.status === "ACTIVE");
  const ordered = [...active, ...candidates.filter(r => r.status !== "ACTIVE")];
  const shown = ordered.slice(0, 5);
  const names = shown.map(r => `${r.name} — ${availability(r)}`).join(" · ");
  const remaining = candidates.length - shown.length;
  const tail = remaining ? ` · altri: ${remaining}` : "";
  const action = active.length
    ? `Per usare una variante disponibile, scegli nel campo ${field}.`
    : "Nessuna di queste alternative è associabile. Verifica lo Stato nelle Anagrafiche.";
  pushHint(title, blocking ? "#dc2626" : "#6B7280", `${names}${tail}. ${action}`);
};

const showAssociationGuidance = ({ match, selectedId, ambiguous, field, ambiguityTitle, historicalId }) => {
  if (ambiguous && !selectedId) {
    showAlternatives(ambiguityTitle, match.matches || [], field, true);
    return;
  }
  const exact = match.singleMatch;
  if (exact && exact.status !== "ACTIVE" &&
      !(selectedId === exact.id && historicalId === exact.id)) {
    const status = exact.status === "INACTIVE" ? "esiste, ma è inattivo" : "esiste, ma lo Stato non è definito";
    pushHint(`ℹ️ ${field}: ${exact.name} ${status}`, "#6B7280",
      `Non associabile a un nuovo evento. Scegli un’altra voce attiva nel campo ${field} oppure verifica lo Stato nelle Anagrafiche.`);
  }
  if (exact && (!selectedId || selectedId === exact.id)) {
    showAlternatives(`ℹ️ Varianti per ${exact.name}`, match.moreSpecificMatches || [], field, false);
  }
  if (!selectedId && !exact && match.prefixAlternatives?.length) {
    showAlternatives(`ℹ️ Progetti con nome simile al testo digitato`, match.prefixAlternatives, field, false);
  }
};

if (isMeaningful) {
  const historical = {{ edit_mode.data === true ? editing_event.data : null }};
  showAssociationGuidance({ match: entityMatch, selectedId: entityId, ambiguous: entityIsAmbiguous,
    field: "Entità", ambiguityTitle: "⚠️ Più entità trovate", historicalId: historical?.entity_id });
  showAssociationGuidance({ match: projectMatch, selectedId: projectId, ambiguous: projectIsAmbiguous,
    field: "Progetto", ambiguityTitle: "⚠️ Più progetti trovati", historicalId: historical?.project_id });
}

// -----------------------------
// G22 — MATCH PRESENT / USER OVERRIDE
// -----------------------------
// Warning mirato solo quando:
// - esiste una selezione attiva
// - l’input suggerisce una nuova associazione più specifica
// - la candidate nasce da create_suggestion_state
//
// Non usa moreSpecificMatches perché quello indica solo
// che nel DB esistono record più specifici,
// non che l’input corrente li stia richiedendo.

if (
  isMeaningful &&
  projectSuggestion.requiresUserOverride &&
  selectedProject &&
  projectSuggestion.candidateName
) {
  pushHint(
    "ℹ️ Associazione progetto da controllare",
    "#6B7280",
    `${selectedProject} selezionato · testo letto: ${projectSuggestion.candidateName}`
  );
}

if (
  isMeaningful &&
  entitySuggestion.requiresUserOverride &&
  selectedEntity &&
  entitySuggestion.candidateName
) {
  pushHint(
    "ℹ️ Associazione entità da controllare",
    "#6B7280",
    `${selectedEntity} selezionata · testo letto: ${entitySuggestion.candidateName}`
  );
}

// -----------------------------
// SPESA / INCASSO
// -----------------------------

if (parsedUnit === "euro" && selectType === "Evento") {
  pushHint("ℹ️ Definisci spesa o incasso", "#d97706");
}

// -----------------------------
// DURATA NORMALIZZATA / AMBIGUA
// -----------------------------

if (parsedUnit === "minuti" && parsedAmount && hasHourDurationInput) {
  const normalizedLabel = formatDurationMinutesIT(parsedAmount);

  if (normalizedLabel) {
    pushHint(`ℹ️ Normalizzato: ${normalizedLabel}`, "#6B7280");
  }
}

if (hasAmbiguousLongDuration && !parsedUnit) {
  pushHint(
    "⚠️ Durata ambigua: specifica ore/minuti per salvarla come tempo analizzabile",
    "#d97706"
  );
}

// -----------------------------
// STATUS
// -----------------------------

const hasHints = hints.length > 0;

const hasBlockingAmbiguity =
  (entityIsAmbiguous && !entityId) ||
  (projectIsAmbiguous && !projectId);

const hasWarning =
  hasBlockingAmbiguity ||
  hints.some(h => String(h.text || "").includes("⚠"));

let statusLabel = "OK";

if (hasBlockingAmbiguity) {
  statusLabel = "Verifica";
} else if (hasWarning) {
  statusLabel = "Attenzione";
}

let statusColor = "#059669";

if (hasBlockingAmbiguity || hasWarning) {
  statusColor = "#D97706";
}

let statusBg = "#ECFDF5";

if (hasBlockingAmbiguity || hasWarning) {
  statusBg = "#FEF3C7";
}

let dotColor = "#059669";

if (hasBlockingAmbiguity || hasWarning) {
  dotColor = "#D97706";
}

// -----------------------------
// ASSOCIAZIONI MANCANTI
// -----------------------------

const missingProject = !selectedProject;
const missingEntity = !selectedEntity;

let missingAssociationTitle = null;

if (missingProject && missingEntity) {
  missingAssociationTitle = "Manca un progetto e un’entità";
} else if (missingProject) {
  missingAssociationTitle = "Manca un progetto";
} else if (missingEntity) {
  missingAssociationTitle = "Manca un’entità";
}

const showMissingAssociationNotice =
  Boolean(missingAssociationTitle) &&
  !hasBlockingAmbiguity;

// -----------------------------
// OUTPUT READ-ONLY
// -----------------------------

return {
  text,
  lowerText,

  parsedAmount,
  parsedUnit,

  selectedProject,
  selectedEntity,

  projectId,
  entityId,

  entityMatchCount,
  projectMatchCount,
  entityIsAmbiguous,
  projectIsAmbiguous,

  hasHourDurationInput,
  hasAmbiguousLongDuration,

  hints,
  hasHints,

  hasBlockingAmbiguity,
  hasWarning,

  statusLabel,
  statusColor,
  statusBg,
  dotColor,

  missingProject,
  missingEntity,
  missingAssociationTitle,
  showMissingAssociationNotice
};
```

**Versione storica.** La proprietà attiva nella Draft è nel [registro M06](#proprieta-m06).

### 11 · `sintesi.value`

```text
{{
(() => {

  const text = input_raw.value?.trim() || "";
  const lowerText = text.toLowerCase();

  const parsed = ui_state.value?.parsed || {};
  const parsedAmount = parsed.amount || null;
  const parsedUnit = parsed.unit || null;
  const parsedDate = parsed.event_date || null;

  const projects = projects_list.data || [];
  const entities = entities_list.data || [];

  const projectId = select_project.value;
  const entityId = select_entity.value;

  const selectedProject = projects.find(p => p.id === projectId)?.name || null;
  const selectedEntity = entities.find(e => e.id === entityId)?.name || null;

  // -----------------------------
  // DATE
  // -----------------------------

  const formatDate = (dateStr) => {
    if (!dateStr) return null;
    const [y, m, d] = dateStr.split("-");
    const mesi = ["gen","feb","mar","apr","mag","giu","lug","ago","set","ott","nov","dic"];
    return `${parseInt(d)} ${mesi[parseInt(m)-1]}`;
  };

  const displayDate = formatDate(parsedDate);

  // -----------------------------
  // VALUE (BOLD) — PREVIEW ALIGNMENT BASE
  // -----------------------------

  const formatAmountIT = (amount, unit) => {
    const num = Number(amount);

    if (!Number.isFinite(num)) return null;

        if (unit === "euro") {
      return num.toLocaleString("it-IT", {
        useGrouping: true,
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      });
    }

        if (unit === "ore" || unit === "minuti") {
      return num.toLocaleString("it-IT", {
        useGrouping: true,
        minimumFractionDigits: 0,
        maximumFractionDigits: 2
      });
    }

        return num.toLocaleString("it-IT", {
      useGrouping: true,
      minimumFractionDigits: 0,
      maximumFractionDigits: 2
    });
  };

  const formatUnitIT = (amount, unit) => {
    const num = Number(amount);

    if (unit === "euro") return "€";
    if (unit === "ore") return num === 1 ? "ora" : "ore";
    if (unit === "minuti") return num === 1 ? "minuto" : "minuti";

    return unit;
  };

 // -----------------------------
// DURATION DISPLAY — BASE
// -----------------------------

const hasHourDurationInput =
  // ore testuali o h semplice:
  // 1 ora, 2 ore, 1,5 ore, 2h
  /\b\d+(?:[,.]\d+)?\s*(h|ora|ore)\b/.test(lowerText) ||

  // formato compatto ore+minuti:
  // 2h30, 2h 30, 2 h 30
  /\b\d+(?:[,.]\d+)?\s*h\s*\d{1,2}\b/.test(lowerText) ||

  // formato h prima del numero:
  // h2
  /\bh\s*\d+(?:[,.]\d+)?\b/.test(lowerText);

const hasAmbiguousLongDuration =
  /\b\d+(?:[,.]\d+)?\s*(giorno|giorni|settimana|settimane|giornata|giornate)\b/.test(lowerText) ||
  /\b(giorno|giorni|settimana|settimane|giornata|giornate)\s*\d+(?:[,.]\d+)?\b/.test(lowerText) ||
  /\bmezza giornata\b/.test(lowerText);

const formatDurationHumanIT = (minutesValue) => {
  const total = Number(minutesValue);

  if (!Number.isFinite(total)) return null;

  const rounded = Math.round(total);
  const hours = Math.floor(rounded / 60);
  const minutes = rounded % 60;

  const hourLabel = hours === 1 ? "ora" : "ore";
  const minuteLabel = minutes === 1 ? "minuto" : "minuti";

  if (hours > 0 && minutes > 0) {
    return `${hours} ${hourLabel} ${minutes} ${minuteLabel}`;
  }

  if (hours > 0) {
    return `${hours} ${hourLabel}`;
  }

  return `${rounded} ${minuteLabel}`;
};

const formatDurationMinutesIT = (minutesValue) => {
  const total = Number(minutesValue);

  if (!Number.isFinite(total)) return null;

  const rounded = Math.round(total);

  return `${rounded.toLocaleString("it-IT", {
    useGrouping: true,
    minimumFractionDigits: 0,
    maximumFractionDigits: 0
  })} ${rounded === 1 ? "minuto" : "minuti"}`;
};

  let value = null;

if (parsedAmount && parsedUnit) {

  if (parsedUnit === "minuti" && hasHourDurationInput) {
    const durationLabel = formatDurationHumanIT(parsedAmount);

    if (durationLabel) {
      value = `<span style="font-weight:600;">${durationLabel}</span>`;
    }

  } else {
    const amountLabel = formatAmountIT(parsedAmount, parsedUnit);
    const unitLabel = formatUnitIT(parsedAmount, parsedUnit);

    if (amountLabel && unitLabel) {
      value = `<span style="font-weight:600;">${amountLabel} ${unitLabel}</span>`;
    }
  }
}

    // -----------------------------
  // LABEL CLEAN
  // -----------------------------

  let note = lowerText;

  note = note
    .replace(/€/g, " € ")

    // unità compatte
    // ordine importante: "minuti" prima di "min"
    // per evitare residui tipo "uti"
    .replace(/(\d)(minuti|minuto|min|ore|ora|h)/g, "$1 $2")
    .replace(/(minuti|minuto|min|ore|ora|h)(\d)/g, "$1 $2")

    .replace(/\s+/g, " ")
    .trim();

if (parsedAmount && parsedUnit) {
  note = note
    // duration normalization base — rimozione durata originale già normalizzata
    // esempi:
    // 1 ora e 15 minuti
    // 1 ora 15 minuti
    // 2 ore e 30 minuti
    // 2 ore 30
    // 2h30
    // 2 h 30
    .replace(/\b\d+(?:[,.]\d+)?\s*(h|ora|ore)\s*(?:e\s*)?\d{1,2}\s*(minuti|minuto|min)?\b/gi, " ")
    .replace(/\b\d+(?:[,.]\d+)?\s*h\s*\d{1,2}\b/gi, " ")

// euro separati o compatti:
// 1.500,50 euro / 1500,50 euro / 10 euro / 10€ / €10 / € 500
.replace(/€\s*\d{1,3}(?:\.\d{3})*(?:[,.]\d+)?/gi, " ")
.replace(/€\s*\d+(?:[,.]\d+)?/gi, " ")
.replace(/\b\d{1,3}(?:\.\d{3})*(?:[,.]\d+)?\s*(€|euro|eur)\b/gi, " ")
.replace(/\b\d+(?:[,.]\d+)?\s*(€|euro|eur)\b/gi, " ")
.replace(/\b(euro|eur)\s*\d{1,3}(?:\.\d{3})*(?:[,.]\d+)?\b/gi, " ")
.replace(/\b(euro|eur)\s*\d+(?:[,.]\d+)?\b/gi, " ")

    // ore separate o compatte:
    // 1 ora / 1,5 ore / 2.2 ore / 2h / h2
    .replace(/\b\d+(?:[,.]\d+)?\s*(ore|ora|h)\b/gi, " ")
    .replace(/\b(h)\s*\d+(?:[,.]\d+)?\b/gi, " ")

    // minuti separati o compatti:
    // 18 minuti / 18min / min30
    .replace(/\b\d+(?:[,.]\d+)?\s*(minuti|minuto|min)\b/gi, " ")
    .replace(/\b(minuti|minuto|min)\s*\d+(?:[,.]\d+)?\b/gi, " ")

    // pulizia congiunzioni residue generate dalla rimozione duration
    .replace(/\b(e|ed)\b/gi, " ")

    .replace(/\s+/g, " ")
    .trim();
}

  note = note
    .replace(/\b\d{1,2}\/\d{1,2}(?:\/\d{2,4})?\b/g, "")
    .replace(/\b\d{1,2}\s+(gennaio|febbraio|marzo|aprile|maggio|giugno|luglio|agosto|settembre|ottobre|novembre|dicembre)\b/g, "")
    .replace(/\b20\d{2}\b/g, "")
    .replace(/\s+/g, " ")
    .trim();

  const words = note.split(" ");
  const combined = [];

  for (let i = 0; i < words.length; i++) {
    if (words[i + 1] && /^\d+$/.test(words[i + 1])) {
      combined.push(words[i] + " " + words[i + 1]);
      i++;
    } else {
      combined.push(words[i]);
    }
  }

  note = combined.join(" ").trim();
  note = note.split(" ").slice(0, 6).join(" ");

  // -----------------------------
  // TOKEN FILTER PREVIEW
  // -----------------------------

  const previewStopTokens = [
  "ora",
  "ore",
  "h",
  "min",
  "minuto",
  "minuti",
  "euro",
  "eur",
  "giorno",
  "giorni",
  "settimana",
  "settimane",
  "giornata",
  "giornate"
];

  const getPreviewTokens = () =>
    lowerText
      .split(" ")
      .map(t => t.trim())
      .filter(t => t.length >= 3)
      .filter(t => !previewStopTokens.includes(t));

  // -----------------------------
  // DETECTION ENTITÀ / PROGETTI
  // -----------------------------

const detectedEntities =
  Array.isArray(entity_state.data?.matches)
    ? entity_state.data.matches
    : [];

const detectedProjects =
  Array.isArray(project_state.data?.matches)
    ? project_state.data.matches
    : [];

  const htmlCharacters = { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" };
  const escapeHtml = value =>
    String(value ?? "").replace(/[&<>"']/g, char => htmlCharacters[char]);

  // Applica l'evidenziazione solo a segmenti del testo originale.
  const escapeRegex = value => value.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
  let segments = [{ text: note, color: null }];
  const highlightName = (name, color) => {
    const parts = String(name || "").trim().split(/\s+/).filter(Boolean);
    if (!parts.length) return;
    const pattern = new RegExp(`\\b${parts.map(escapeRegex).join("\\s+")}\\b`, "gi");
    segments = segments.flatMap(segment => {
      if (segment.color) return [segment];
      const matches = [...segment.text.matchAll(pattern)];
      if (!matches.length) return [segment];
      const result = [];
      let offset = 0;
      for (const match of matches) {
        result.push({ text: segment.text.slice(offset, match.index), color: null });
        result.push({ text: match[0], color });
        offset = match.index + match[0].length;
      }
      result.push({ text: segment.text.slice(offset), color: null });
      return result;
    });
  };

  detectedProjects.forEach(p => highlightName(p.name, "#2563eb"));
  detectedEntities.forEach(e => highlightName(e.name, "#059669"));
  const styledNote = segments.map(({ text, color }) =>
    color ? `<span style="color:${color};font-weight:500;">${escapeHtml(text)}</span>` : escapeHtml(text)
  ).join("");
  const labelStyled = [displayDate, value, styledNote].filter(Boolean).join(" • ");

// -----------------------------
// PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
// -----------------------------

const previewAnalysis = preview_analysis_state.value || {};

const hints = Array.isArray(previewAnalysis.hints)
  ? previewAnalysis.hints
  : [];

const hasHints =
  previewAnalysis.hasHints === true ||
  hints.length > 0;

const hasBlockingAmbiguity =
  previewAnalysis.hasBlockingAmbiguity === true;

const hasWarning =
  previewAnalysis.hasWarning === true;

const statusLabel =
  previewAnalysis.statusLabel || "OK";

const statusColor =
  previewAnalysis.statusColor || "#059669";

const statusBg =
  previewAnalysis.statusBg || "#ECFDF5";

const dotColor =
  previewAnalysis.dotColor || "#059669";

const missingAssociationTitle =
  previewAnalysis.missingAssociationTitle || null;

const showMissingAssociationNotice =
  previewAnalysis.showMissingAssociationNotice === true;

// -----------------------------
// OUTPUT HINT / VERIFICATION CARD
// -----------------------------

const verificationOutput = hints
  .map((h, index) => {
    const isLast = index === hints.length - 1;

    const hintText = String(h.text || "");
    const hintColor = String(h.color || "#6B7280");
    const hintAction = String(
      h.action || "Controlla i dati evento prima di confermare."
    );

    return `<div style="padding:${index === 0 ? "0 0 8px 0" : "8px 0"};${!isLast ? "border-bottom:1px solid #F3F4F6;" : ""}"><div style="color:${hintColor};font-size:13px;font-weight:500;line-height:1.35;">${escapeHtml(hintText)}</div><div style="color:#6B7280;font-size:12px;line-height:1.35;margin-top:2px;">${escapeHtml(hintAction)}</div></div>`;
  })
  .join("");

// -----------------------------
// OUTPUT — PREVIEW CARD UX STRUCTURED BASE
// -----------------------------

const typeLabel = select1.value || "Evento";
const dateLabel = displayDate || "—";
const amountLabel = value || "—";

const valueRowLabel =
  parsedUnit === "euro"
    ? "Importo"
    : parsedUnit === "ore" || parsedUnit === "minuti"
      ? "Durata"
      : value
        ? "Valore"
        : "Valore";

const valueRowIcon =
  parsedUnit === "euro"
    ? "€"
    : parsedUnit === "ore" || parsedUnit === "minuti"
      ? "⏱️"
      : "🔢";

const projectLabel = selectedProject
  ? `<span style="color:#64748B;font-weight:500;">${escapeHtml(selectedProject)}</span>`
  : "—";

const entityLabel = selectedEntity
  ? `<span style="color:#059669;font-weight:500;">${escapeHtml(selectedEntity)}</span>`
  : "—";

// -----------------------------
// NOTICE ASSOCIAZIONI MANCANTI
// -----------------------------

const canUseAssociationSuggestions =
  input_analysis_result.value?.readiness?.canShowAssociationSuggestions === true;

const missingAssociationHelpText = canUseAssociationSuggestions
  ? "Puoi selezionare i dati nei campi sotto o usare i suggerimenti."
  : "Puoi selezionare i dati nei campi sotto.";

const missingAssociationNotice = showMissingAssociationNotice
  ? `<div style="margin-top:8px;padding:8px 10px;border:1px solid #DBEAFE;border-radius:8px;background:#EFF6FF;font-size:12px;line-height:1.35;"><div style="color:#1D4ED8;font-weight:600;margin-bottom:2px;">ⓘ ${missingAssociationTitle}</div><div style="color:#64748B;">${missingAssociationHelpText}</div></div>`
  : "";

const row = (icon, label, val, action = "") =>
  `<div style="display:grid;grid-template-columns:24px 82px 1fr 52px;align-items:center;column-gap:4px;min-height:26px;font-size:13px;line-height:1.35;"><div style="font-size:13px;text-align:center;">${icon}</div><div style="color:#64748B;">${label}</div><div style="color:#111827;">${val}</div><div style="color:#64748B;font-size:11px;text-align:right;font-weight:500;white-space:nowrap;">${action}</div></div>`;

const verificationCard = hasHints
  ? `<div style="border:1px solid #FDE68A;border-radius:10px;background:#FFFBEB;padding:12px;margin-bottom:10px;"><div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:8px;"><div style="font-weight:600;font-size:13px;color:#111827;">Da verificare</div><div style="font-size:11px;font-weight:600;color:#B45309;background:#FEF3C7;border-radius:6px;padding:2px 6px;">Controlla</div></div><div>${verificationOutput}</div></div>`
  : "";

return `<div><div style="border:1px solid #E5E7EB;border-radius:10px;background:#FFFFFF;padding:12px;margin-bottom:10px;"><div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;"><div style="font-weight:600;font-size:13px;color:#111827;"><span style="color:${dotColor};">●</span> Sintesi</div><div style="font-size:11px;font-weight:600;color:${statusColor};background:${statusBg};border-radius:6px;padding:2px 6px;">${statusLabel}</div></div><div style="font-size:13px;color:#111827;line-height:1.45;margin-bottom:6px;">${labelStyled || "—"}</div><div style="border-top:1px solid #F3F4F6;padding-top:8px;">${row("🏷️", "Tipo", typeLabel, "Cambia")}${row("📅", "Data", dateLabel)}${row(valueRowIcon, valueRowLabel, amountLabel)}${row("📁", "Progetto", projectLabel, selectedProject ? "Cambia" : "Scegli")}${row("👤", "Entità", entityLabel, selectedEntity ? "Cambia" : "Scegli")}</div>${missingAssociationNotice}</div>${verificationCard}</div>`;

})()
}}
```

### 12 · `select_entity.labels`

```text
{{ (() => {
  const duplicates = (entities_list.data || []).filter(entity => entity.name === item.name);
  if (duplicates.length < 2 || !item.id) return item.name;
  const key = String(item.id).replace(/-/g, "");
  let length = 8;
  while (length < key.length && duplicates.some(entity =>
    entity.id !== item.id && String(entity.id).replace(/-/g, "").startsWith(key.slice(0, length))
  )) length++;
  return `${item.name} · ${key.slice(0, length)}`;
})() }}
```

CHANGELOG

v01 — 2026-04-01

runtime iniziale

v02 — 2026-04-03

parsing retrofit completo
fix type detection
entity matching migliorato
fix numero finale
allineamento completo runtime

v03 — 2026-04-03

fix insert pipeline
supporto unit compatte
fix amount multi-numero
allineamento preview → DB

v04 — 2026-04-23

introduzione update_event
introduzione edit_mode
refactor confirm flow
introduzione handle_event_success
aggiornamento UI state
identificazione loop reattivo
allineamento runtime con sistema reale

v05 — 2026-04-30

introduzione parse_input_controlled come parser runtime
introduzione trigger_parse_debounced
stabilizzazione ui_state.parsed
completamento Normalization Layer Base
normalizzazione amount formato italiano
normalizzazione unit base
supporto unità compatte testuali
rimozione amount per numeri senza unità
rimozione parsing legacy da button_input_confirm
allineamento insert/update a ui_state.parsed
validazione insert con dati normalizzati
validazione update con dati normalizzati
fix race condition update → events_new
refresh lista dopo save completato
apertura prossimo nodo: Preview Alignment Base

v06 — 2026-04-30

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
prossimo nodo operativo consigliato: STEP 6.2 — DURATION NORMALIZATION

v07 — 2026-04-30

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
prossimo nodo operativo consigliato: STEP 6.3 — TYPE CLASSIFICATION BASE

v08 — 2026-05-01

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

v09 — 2026-05-02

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

v10 — 2026-05-03

completamento UX / CLEANUP MICRO-BATCH POST MATCH ENGINE
documentato btn_cancel_edit
documentato annulla modifica senza update_event
documentato no-op edit guard
documentato edit senza modifiche reali senza update_event
documentato input_events_search
documentato filtro client-side lista eventi
documentata label creato/modificato
documentata normalizzazione robusta created_at / updated_at
documentato fix doppia visibilità input/lista dopo Annulla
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

v11 — 2026-05-09

completamento PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
documentato create_suggestion_state
documentate variabili project/entity inline open e dismissed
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
documentato che evento non viene salvato automaticamente dopo creazione project/entity
documentato che select_project/select_entity sono decisione utente finale
documentato flow combinato project + entity validato
documentato no-match generico salvabile
documentato blocco solo su ambiguità attiva

completamento UX MOBILE COHERENCE PASS
documentata Home mobile rifinita
documentata Events list mobile rifinita
documentato Feedback mobile stabilizzato
documentato feedback_summary in ui_state
documentato handle_event_success non più gestore UI post-save
documentato button_input_confirm come gestore centrale feedback/routing
documentato insert reale → feedback 1800 ms → Home
documentato update reale → feedback 1800 ms → Lista eventi
documentato no-op edit → Lista eventi immediata senza update_event
documentato cancel create/input → Home
documentato cancel edit → Lista eventi
documentata Navigation dock Home / Eventi / Dashboard
documentata Dashboard presente ma disabilitata
documentata nav contestuale Home/Events
documentati Dati evento compatti con label inline nelle select
documentati Icon add-ons Retool nei pulsanti reali
documentato font-size input/select 16px per Safari iOS
documentato zoom automatico iOS Safari risolto
documentate select mobile funzionanti sia in digitazione sia in dropdown
documentata validazione reale iPhone 13 Safari
DB invariato
parser invariato
matching invariato
type classification invariata
duration normalization invariata
nessun output/KPI anticipato

v12 — 2026-05-13

completamento COMMAND INTENT — CREATE PROJECT / ENTITY
documentato command_intent_state
documentato container_command_intent
documentati txt_command_intent_loading / title / description / summary / notice
documentati input_command_project_name / input_command_entity_name
documentati btn_command_create_project / btn_command_create_entity / btn_command_go_events
documentato comando generico “crea”
documentato create project incompleto
documentato create project completo
documentato create entity incompleto
documentato create entity completo
documentati sinonimi base crea / aggiungi / inserisci / nuovo / nuova
documentato elemento già presente
documentato “crea progetto villa” come elemento già presente
documentata guida non operativa “modifica evento”
documentato che comandi puri non salvano eventi
documentato che project/entity da command richiedono conferma utente
documentato riuso insert_project / insert_entity da command
documentato feedback_mode in ui_state
documentato feedback project_created
documentato feedback entity_created
documentato feedback evento ordinario preservato
documentato trigger_parse_debounced con command_intent_state
documentata separazione tra evento ordinario e comando puro
documentato button_input_confirm come dedicato agli eventi ordinari
documentati hidden/guard principle per command intent
documentato Supabase passivo rispetto al command intent
documentato che nessun comando puro crea record events
aggiunti test Command Intent validati
evento ordinario non regressivo validato
edit flow non regressivo validato
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
type classification invariata
duration normalization invariata
nessun output/KPI anticipato
documentati residui:
- command intent solo primo livello controllato
- command intent avanzato non implementato
- input analysis model unico non implementato
- rendering progressivo input evento normale ancora migliorabile
- “Da verificare” interno alla Sintesi

v13 — 2026-05-18

completamento UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
integrato esito CHECKPOINT — INPUT RENDERING STABILITY / PRIORITY REVIEW
integrato esito CHECKPOINT — UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
documentato ui_visibility_mode come Variable Retool
documentato ui_visibility_state come Transformer read-only
ui_visibility_mode supporta empty / event / command
trigger_parse_debounced aggiorna ui_visibility_mode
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
5 linting Retool residui documentati
cleanup obsolete UI guards / query reduction rimandato

v14 — 2026-05-20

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
documentato che in quella fase ui_visibility_state restava operativo e non deprecato; stato successivamente superato da Visibility Migration Completion
documentato che in quella fase container_input / loading / cancel / confirm restavano fuori dalla migrazione corrente; stato successivamente superato da Visibility Migration Completion
documentato che in quella fase button_input_confirm non era ancora migrato; stato successivamente superato dalla migrazione di button_input_confirm.Hidden a input_analysis_result.readiness.canShowConfirm
documentato che button_input_confirm payload resta invariato
documentato che save readiness non è centralizzata
documentato aumento linting Retool a 19
aggiunta sezione test Input Analysis Result Controlled UI Consumption Pass
aggiornati limiti attuali
aggiornati principi runtime
aggiornato stato runtime
DB invariato
parser invariato
matching invariato
create_suggestion_state invariato
command_intent_state invariato
insert_event / update_event invariati
insert_project / insert_entity invariati
nessun output/KPI anticipato

v15 — 2026-05-23

completamento INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
documentato input_analysis_result come fonte UI controllata per gli Hidden principali del flow input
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
documentato ui_visibility_mode come latch empty / event / command
documentato routing principale app su ui_state.view
documentato graph Retool post-rimozione dipendenza
documentato residuo label “Importo” su durata
documentato residuo flash digitazione/cambio schermata
documentati test Visibility Migration Completion
confermato DB invariato
confermato parser invariato
confermato matching invariato
confermato create_suggestion_state invariato
confermato command_intent_state invariato nella logica funzionale
confermato insert_event / update_event invariati
confermato payload invariato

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
aggiornata sezione QUERY
aggiornata sezione HELPER VISIBILITY STATE — RUNTIME
aggiornata sezione INPUT_ANALYSIS_RESULT
aggiornata sezione INSERT / UPDATE EVENT
aggiornati LIMITI ATTUALI
aggiornati PRINCIPI RUNTIME
aggiornato STATO RUNTIME
allora indicato come prossimo nodo candidato prioritario: DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION; nodo successivamente completato e consolidato nel checkpoint finale dedicato

v16 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicato Pacchetto D — LOGOS_RETOOL_RUNTIME_REAL / Runtime Manifest Normalization
- documento aggiornato da v15 a v16
- confermato LOGOS_RETOOL_RUNTIME_REAL come manifest runtime reale Retool as-is
- aggiunta sezione RESPONSABILITÀ CANONICA DEL DOCUMENTO
- chiarito che LOGOS_RETOOL_RUNTIME_REAL documenta ciò che esiste realmente in Retool
- chiarito che il documento non sostituisce i documenti tecnici canonici
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System per input flow, parser, normalization, Command Intent, create_suggestion_state e input_analysis_result
  - 02_LOGOS_Match_Engine per Match Engine project/entity
  - 03_LOGOS_Event_Lifecycle per lifecycle evento
  - 04_LOGOS_Retool_Architecture per componenti/query/Hidden/wiring Retool
  - 05_LOGOS_Database_Schema per schema DB LOGOS
  - 06_LOGOS_View_Preview_System per Sintesi, preview, hint e warning
  - LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase reale as-is
- riallineati residui documentali su ui_visibility_state come stato storico / residuo tecnico deprecabile
- chiarito che ui_visibility_state non è più fonte canonica della visibility del flow input
- chiarito che gli Hidden principali del flow input sono migrati a input_analysis_result
- chiarito che button_input_confirm.Hidden è migrato a input_analysis_result.readiness.canShowConfirm
- confermato che button_input_confirm.Disabled e payload restano separati
- resi storici i riferimenti del Controlled UI Consumption Pass a ui_visibility_state operativo/non deprecato
- resi storici i riferimenti del changelog v14 a container_input/loading/cancel/confirm fuori migrazione
- aggiunte note canoniche nelle sezioni trigger_parse_debounced, input_analysis_result, parsing/normalization, matching, preview, insert/update e Supabase
- corretto refuso “supportatei”
- nessuna riduzione aggressiva applicata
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
- nessuna anticipazione output / KPI / dashboard

v17 — 2026-05-26

- completamento PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT
- aggiornato runtime reale della Sintesi Retool
- risolto residuo label “Importo” su valori durata
- introdotta label semantica della riga valore:
  - euro → Importo
  - ore / minuti → Durata
  - fallback non riconosciuto → Valore
- introdotta icona dinamica della riga valore:
  - € per dati economici
  - ⏱️ per dati temporali
  - 🔢 per fallback valore
- sostituita riga runtime fissa row("€", "Importo", amountLabel)
- nuova riga runtime row(valueRowIcon, valueRowLabel, amountLabel)
- confermato che la modifica è solo visuale / micro-copy
- confermato parser invariato
- confermata duration normalization invariata
- confermata type classification invariata
- confermato matching invariato
- confermato command intent invariato
- confermato preview_analysis_state invariato
- confermato input_analysis_result invariato
- confermato button_input_confirm invariato
- confermato payload invariato
- confermato save flow invariato
- confermato DB invariato
- test runtime superati:
  - 20 euro materiale → Importo
  - 2h30 rendering lavoro → Durata
  - 1 ora lavoro → Durata
  - villa 2 mario → nessuna falsa durata/importo
  - crea progetto test → command intent non regressivo
  - edit evento NEW con durata → non regressivo
  - save evento normale → payload invariato

  v18 — 2026-06-01

- aggiornamento post INPUT FLOW / TRANSITION MICRO-FLASH STABILIZATION
- documento aggiornato da v17 a v18
- G29 Feedback / Input Flow Micro-flash Cleanup analizzato su runtime Retool reale
- osservato flash/riga container_input durante transizioni input / command / empty
- confermato comportamento riproducibile ma non bloccante
- confermata console Retool senza errori
- testati Hidden di container_input
- testati Hidden dei figli principali:
  - text_input_analysis_loading
  - text_edit_mode_notice
  - btn_cancel_input_home
  - container_command_intent
- testati layout/stile di container_input:
  - Height
  - Padding
  - Margin
  - Show body
  - Show border
- verificati container_home e wrapper come possibili cause layout
- testata Strada B con micro-latch input_shell_visible
- input_shell_visible non risolutivo e non mantenuto
- rollback effettuato alla base stabile
- confermato container_input.Hidden basato su input_analysis_result.value?.mode?.effectiveIsInputFlow
- confermato input_home Change handler pre-latch
- nessuna modifica runtime definitiva mantenuta
- confermato parser invariato
- confermato parse_input_controlled invariato
- confermata duration normalization invariata
- confermata type classification invariata
- confermato matching invariato
- confermati project_state/entity_state invariati
- confermato command_intent_state invariato
- confermato create_suggestion_state invariato
- confermato input_analysis_result invariato
- confermato preview_analysis_state invariato
- confermato button_input_confirm.Disabled invariato
- confermato button_input_confirm payload invariato
- confermato save flow invariato
- confermati insert_event / update_event invariati
- confermato DB invariato
- confermato Supabase invariato
- confermata nessuna eliminazione di ui_visibility_state
- confermato nessun cleanup globale
- G29 classificato come residuo UX minore accettabile / in osservazione
- prossimo nodo operativo consigliato: BUTTON CONFIRM READINESS ALIGNMENT
- nessuna anticipazione Preview Model / Hint State Consolidation
- nessuna anticipazione cleanup ui_visibility_state
- nessuna anticipazione output / KPI / dashboard

v19 — 2026-06-01

- completamento BUTTON CONFIRM READINESS ALIGNMENT
- documento aggiornato da v18 a v19
- aggiornato button_input_confirm.Disabled
- Disabled ora legge solo project_state.data?.isAmbiguous e entity_state.data?.isAmbiguous
- rimosso fallback grezzo matches.length > 1 dalla guard Disabled
- confermato button_input_confirm.Hidden invariato
- confermato canShowConfirm come visibility-only
- confermato button_input_confirm payload invariato
- confermati insert_event / update_event invariati
- confermato parser invariato
- confermata duration normalization invariata
- confermata type classification invariata
- confermato matching invariato nella logica funzionale
- confermati project_state/entity_state invariati come fonti matching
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

v20 — 2026-06-04

- completamento PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE
- documento aggiornato da v19 a v20
- G22 completato a primo livello controllato
- create_suggestion_state aggiornato con requiresUserOverride
- requiresUserOverride documentato come flag runtime per match presente + suggestion extension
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
- confermati btn_open_project_create / btn_open_entity_create invariati
- confermato DB invariato
- confermato Supabase invariato
- confermato Command Intent non regressivo
- confermato edit/no-op non regressivi osservati
- confermato che G22 non richiede G10A
- registrati residui fuori nodo:
  - balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
  - badge OK / status Sintesi da riallineare semanticamente
  - residui grafici/mobile polish da trattare in nodi UX dedicati o sessioni brevi

  v21 — 2026-06-15

- aggiornamento post INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
- documento aggiornato da v20 a v21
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
- guard locale button_input_confirm documentata nel runtime reale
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

v24 — 2026-11-02 — Revisione documentale N16/A4 — lotto completo per review.

- Revisione della preimage locale confermata dall'utente, inclusi i delta non
  approvati del primo lotto; nessuna loro approvazione implicita.
- Riconciliate le affermazioni operative pertinenti a N16 e qualificato lo
  storico; preservati i contenuti estranei al mandato e le revisioni anteriori.
- Aggiornato l'inventario statico N16 e distinto dalle fotografie tecniche precedenti.
- Preparazione per review: nessuna copia/Apply, nuova verifica live,
  pubblicazione o completamento definitivo A4 attestati.

v25 — 2026-11-09 — Preparazione documentale N18/DOC-01, non ancora copiata o pubblicata. Revisione R04: riconciliazione integrale delle sezioni preesistenti e dei rinvii, con matrice dedicata; copertura tecnica N18 e Source Coverage R03 preservate.

- Consolidato il runtime N18 dalla Draft e dai checkpoint: inventario 5 nuovi/10 modificati, cinque INSERT, eventi 268 invariati.
- Distinti baseline statica pre-N18 e osservazioni mirate N18; linting 13→11 e residui R1/R2 preservati.

v26 — 2026-11-12 — N19/DOC-01, candidato documentale PREPARE.

- Recepiti i checkpoint Work Project T1–T3 ed Entity E1–E3 PASS, con provenienza e limiti dichiarati.
- R1 risolto nel perimetro delle prove; G35 e R2 distinti, storia G22/N18 preservata.
- Nessuna propria applicazione, verifica operativa o pubblicazione attestata; Core 35%, M04 PARZIALE.

v27 — 2026-11-12 — N20/DOC-01, candidato PREPARE. Fotografia circoscritta N20, inventario del delta ed evidenze; distinti i reperti N16/N18/N19.

v28 — 2026-11-15 — N21, candidato PREPARE documentale. Contratto e prove nel raccordo N21 in apertura. Copia, verifica documentale assistita e pubblicazione Git pendenti.

v29 — 2026-11-16 — N21/DOC PREPARE R03: tracciati prove, sorgenti finali e confini delle fotografie Retool.

v30 — 2026-11-20 — Q2/STEP 4 PREPARE documentale finale: contratti correnti inline, sorgenti/configurazioni di competenza e rinvii riconciliati; storia preservata. Nessuna propria copia/Apply o pubblicazione attestata.

v31 — 2026-11-27 — Fotografia finale M05/T1 basata sull'export nativo 53 e sugli esiti verificati. Documentate le configurazioni effettive e i limiti. La revisione R02 rettifica anche i raccordi interni interessati.

v32 — 2026-12-07 — Consolidamento M05/T2. Inventario runtime effettivo, REST/SQL, ID handler, Disabled e routing nel corpo. PASS limitato alle prove UAT acquisite. Consolidamento definitivo delle fonti T2 nella stessa versione candidata.

v33 — 2026-12-07 — Registrate la provenienza N21 e le evidenze N22 su tema, font, logo e copertura. Riconciliato il riepilogo operativo del matching con la proiezione Q2 e il coordinatore T2.

v34 — 2026-12-15 — Consolidata la Draft Classic T3 da export 63. Registrati contratti di trasporto, esito integrato, scostamento Safari e riconciliazione.

v35 — 2026-12-16 — Integrati cablaggio, gestori e condizioni Disabled dell’export 63. Distinte le proprietà correnti dai sorgenti storici.

v36 — 2026-12-26 — Registrate le quindici proprietà M06 e le configurazioni della Draft con provenienza e limiti.

v37 — 2026-12-29 — Registrati query e sette condizioni R10, collegamenti R05, correzione R06.1, prove e limiti di R07–R10.

v38 — 2026-12-29 — Collocati sorgenti R10 e trasporti R05 nel processing. Aggiornati inventario e confine fra Classic e Supabase.

v39 — 2027-01-01 — Integrati sorgenti dei coordinatori, quattro query T2 e proprietà di recupero. Conservato lo storico T1.

v40 — 2027-01-01 — Allineato il catalogo di scrittura e distinta la provenienza dei sorgenti M06, R08, R10 e R11.