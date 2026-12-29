# 03_LOGOS_Event_Lifecycle
Versione: v24

DATA: 2026-12-29

## Conferma M06

Salvare una bozza e approvarla sono decisioni distinte. Un NEW può essere incompleto. In creazione o se cambia il testo, la presenza di un residuo ambiguo riconosciuto richiede chiarimento prima del salvataggio. Il coordinatore verifica richiesta, revisione, testo, tipo selezionato e readiness di `input_analysis_result.value.m06`. Da questo risultato prende raw_input, type, amount, unit ed event_date. Le FK derivano da `finalAssociationId` dopo le decisioni contestuali.

In edit confrontare il valore esatto della misura, unità e data oltre a testo, tipo, riferimenti e ruoli. Una nota o una diversa associazione non autorizza il ricalcolo degli altri campi. Un no-op non scrive. In modifica del contenuto o in apertura da NEW si usa `t3_save_event`. Il solo riferimento senza altri delta usa `t2_set_event_reference`. `update_event` e `t2_patch_event` restano presenti ma esclusi dal percorso qualificato. [Instradamento M06](04_LOGOS_Retool_Architecture.md#instradamento-m06)

**Percorso storico di approvazione M06 del 26 dicembre.** I tre passaggi seguenti documentano la precedente UI. Nella Draft M10 valgono [le decisioni sulla bozza vista](#rettifiche-m10). Il salvataggio del NEW descritto sopra resta distinto.

1. Per approvare, controllare le partecipazioni pendenti e rileggere una sola riga per UUID con `t3_read_event_exact`. Se lo stato non è NEW o la chiave differisce dalla scheda, aggiornare la lista senza inviare. Completare prima testo, tipo e misura richiesti.
2. Per Evento informativo o data assente la UI richiede un secondo clic su **Confermo** per la stessa chiave, da 700 ms dopo l’avviso ed entro 30 secondi. Il controllo è locale alla UI. La [guardia SQL](05_LOGOS_Database_Schema.md#guardia-m06) verifica i valori al passaggio NEW → WRITTEN.
3. Dopo `update_written` rileggere anche se il trasporto segnala errore. WRITTEN con contenuto diverso richiede verifica. NEW con rifiuto LOGOS_M06 conserva la bozza. A esito incerto verificare senza reinviare. Il controllo per UUID non confronta atomicamente la versione approvata. Il timestamp updated_at non attesta l’ora della transizione. La Draft M10 usa il confronto dello snapshot.

## Salvataggio Event con partecipazioni

Nella Draft Classic `confirm_event` rimane l’unico coordinatore. In modifica del contenuto o in apertura da NEW si usa `t3_save_event`. Il solo riferimento senza altri delta usa `t2_set_event_reference`. `update_event` e `t2_patch_event` restano presenti ma esclusi dal percorso qualificato. I passaggi seguenti descrivono il ramo T3. Le azioni autonome sui partecipanti di Project e Operation non salvano Event.

1. Dal contesto e dallo snapshot valido si determinano contenuto, FK primarie, intenzione T2 e insiemi ordinati di coppie. L’edit senza variazioni di contenuto, legame o partecipazioni e senza apertura termina come no-op. Un delta di sole coppie è una modifica reale.
2. In edit `t3_read_event_exact` confronta l’evento di apertura con la riga corrente, compreso l’importo testuale esatto. A contenuto invariato e senza apertura si riusano i campi persistiti con il riferimento desiderato. Se il ramo T3 serve alla nuova Operation e le coppie Event non sono state modificate, il coordinatore le rilegge e invia lo stesso insieme come atteso e desiderato.
3. Il coordinatore ricontrolla fingerprint, snapshot e consenso contestuale. Consuma l’eventuale consenso una volta e chiama soltanto `t3_save_event`. La transazione comprende la modifica dei campi pertinenti, il legame, le coppie Event ed eventuale apertura con i suoi ruoli. Cambiare soltanto le coppie lascia invariato updated_at dell’evento.
4. Si richiede una sola riga con ID valido, riferimento e coppie coerenti. Seguono letture distinte di Event, partecipazioni e, quando applicabile, Operation e coppie di apertura. Il reset e il feedback richiedono riscontro positivo e contesto ancora valido.
5. Il rifiuto riconosciuto conserva le modifiche. Un esito incerto o un contesto cambiato dopo l’invio impedisce la ripetizione automatica. La chiave pendente è `new` o `event:<UUID>`. Il comando di verifica usa `check_event` e sole letture. Se manca l’ID occorre riconciliazione indipendente. Anche dopo esito riscontrato il modulo resta bloccato fino all’uscita per evitare il reinvio della bozza.

In NEW la sostituzione delle coppie opera per differenze. La cancellazione rimuove le coppie nella stessa transazione e resta soggetta alla guardia T2 sull’ultima ancora. WRITTEN ed ERROR congelano l’attribuzione Event. Lo storico di Operation e Project segue intervalli indipendenti. [Vincoli e funzioni](05_LOGOS_Database_Schema.md#partecipazioni-con-ruolo) · [Binding e riscontri](LOGOS_RETOOL_RUNTIME_REAL.md#query-della-draft-t3)

### Sorgente corrente di confirm_event

[Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06) contiene la proprietà completa riletta per M06.

#### Archivio del coordinatore T3 precedente a M06

Export 63, proprietà `confirm_event.query`. Blocchi principali alle righe 127–191, 397–410, 573–609, 681–697 e 767–834. SHA-256 del valore UTF-8 con LF e senza terminatore finale `f222260e8124232087f284864f1d7b6f0eaf72f47fadb556ba70f3d4691bd9fa`.

<details><summary>confirm_event.query</summary>

SHA-256 <code>f222260e8124232087f284864f1d7b6f0eaf72f47fadb556ba70f3d4691bd9fa</code> (senza LF finale).

```js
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
const fingerprint = () => JSON.stringify([
  String(window.__logosAnalysisEpoch || 0),String(window.__logosConsentEpoch || 0),
  input_home.value,input_raw.value,ui_state.value?.view,
  edit_mode.data === true,edit_mode.data === true ? editing_event.data : null,
  select_project.value || null,select_entity.value || null,select1.value || "Evento",
  select_inline_inactive_project.value || null,select_inline_inactive_entity.value || null,
  t2Draft()?.mode || "keep",t2Draft()?.selectedId || null,t2Draft()?.loading === true,
  window.__logosT3Compose?.key === t3ComposerKey() ? window.__logosT3Compose : null
]);
if (!liveSnapshotValid() ||
    snapshot.id !== window.__logosAnalysisCurrentRequest ||
    analysis?.analysis?.id !== snapshot.id || !analysis?.readiness?.canConfirm ||
    analysis.associationContext !== JSON.stringify([snapshot.id,select_project.value || null,select_entity.value || null,
      String(select1.value || "Evento"),edit_mode.data === true,edit_mode.data === true ? editing_event.data : null])) {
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
const parsed = snapshot.parsed;

const payload = {
  raw_input: input_raw.value,
  type: select1.value || "Evento",
  amount: parsed.amount,
  unit: parsed.unit,
  event_date: parsed.event_date,
  project_id: finalAssociationId("project"),
  entity_id: finalAssociationId("entity")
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

const sameOrdinaryContent = Boolean(wasEditMode && originalEvent &&
  sameText && sameType && sameProject && sameEntity);
const t3Key = t3ComposerKey();
const t3Draft = window.__logosT3Compose?.key === t3Key ? window.__logosT3Compose : null;
const t3EventLane = t3Draft?.event?.ready ? t3Draft.event : null;
const t3OpeningLane = correlationMode === "new" && t3Draft?.opening?.ready ? t3Draft.opening : null;
const t3EventChanged = Boolean(t3EventLane && t3PairsKey(t3EventLane.expected) !== t3PairsKey(t3EventLane.desired));
const t3OpenPairs = t3OpeningLane?.desired.length ? t3Pairs(t3OpeningLane.desired) : null;
const t3Requested = t3EventChanged || t3OpenPairs !== null;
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
  { layer:"project", label: "Progetto", id: payload.project_id || (consent && association.project.requiresDecision ? association.project.candidateId : null), unchanged: wasEditMode && sameProject && !verifiesInactiveCandidate("project"), query: projects_list },
  { layer:"entity", label: "Entità", id: payload.entity_id || (consent && association.entity.requiresDecision ? association.entity.candidateId : null), unchanged: wasEditMode && sameEntity && !verifiesInactiveCandidate("entity"), query: entities_list }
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
    (select1.value || "Evento") !== payload.type ||
    fingerprint() !== initialFingerprint ||
    !liveSnapshotValid() ||
    (consent && !consentIsCurrent())
  ) {
    warn("Dati evento cambiati", "Controlla i dati correnti e premi di nuovo Conferma.");
    return;
  }

  let t3Submission = null;
  if (t3Requested) {
    try {
      const expectedEvent = wasEditMode ? t3ReconcileOpeningSnapshot(originalEvent,await t3ReadEvent(originalEvent.id)) : null;
      const fields = sameOrdinaryContent && correlationMode !== "new"
        ? {...expectedEvent,reference_id:nextReference}
        : t3EventFields({...payload,reference_id:correlationMode === "new" ? null : nextReference},payload.amount);
      let expected = t3EventLane ? t3Pairs(t3EventLane.expected) : [];
      let desired = t3EventLane ? t3Pairs(t3EventLane.desired) : [];
      if (wasEditMode) {
        // Opening without an Event delta preserves the exact current Event roles.
        if (!t3EventChanged) expected = desired = t3CurrentPairs(await t3LoadRoles("event",originalEvent.id));
      }
      if (fingerprint() !== initialFingerprint || !liveSnapshotValid() || (consent && !consentIsCurrent())) {
        throw new Error("Il contesto dell’evento è cambiato");
      }
      t3Submission = {id:wasEditMode ? originalEvent.id : null,operationId:null,beforeReference:expectedEvent?.reference_id ?? null,fields,desired,
        open:correlationMode === "new",openPairs:t3OpenPairs,args:{
          t3_event_id:wasEditMode ? originalEvent.id : null,
          t3_expected_event:expectedEvent === null ? null : encodeEventForPostgres(expectedEvent),
          t3_event:encodeEventForPostgres(fields),t3_open_operation:correlationMode === "new",
          t3_expected_pairs:JSON.stringify(expected),t3_desired_pairs:JSON.stringify(desired),
          t3_operation_pairs:t3OpenPairs === null ? null : JSON.stringify(t3OpenPairs)
        }};
      if (sameOrdinaryContent && correlationMode !== "new") {
        feedbackSummary.amount = formatFeedbackAmount(fields.amount,fields.unit);
        feedbackSummary.date = formatFeedbackDate(fields.event_date);
      }
    } catch (error) {
      warn("Partecipazioni non verificabili",`${error.message || "Rilettura non riuscita"}. Le modifiche sono conservate.`);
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
  const verifyContent = row => {
    for (const [key,value] of Object.entries(payload)) {
      if (value === undefined) continue;
      const normalize = key === "amount" ? normalizeNumberComparable : normalizeComparable;
      if (!Object.prototype.hasOwnProperty.call(row,key) || normalize(row[key]) !== normalize(value)) {
        throw new Error("Contenuto evento non riconciliato");
      }
    }
  };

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
      await t3VerifySavedEvent(t3Submission);
      committedReference = reference;
    } else if (correlationMode === "new") {
      const rpcBody = {
        p_raw_input:payload.raw_input, p_type:payload.type, p_amount:payload.amount ?? null,
        p_unit:payload.unit ?? null, p_event_date:payload.event_date ?? null,
        p_project_id:payload.project_id ?? null, p_entity_id:payload.entity_id ?? null,
        ...(wasEditMode ? {p_existing_event_id:originalEvent.id,p_expected_reference_id:expectedReference} : {})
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
      verifyContent(savedEvent);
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
    } else if (wasEditMode && correlationChanged) {
      // Preserve the difference between absent fields and an explicitly requested NULL.
      if (Object.values(payload).some(value => value === undefined)) {
        warn("Modifica incompleta", "Rianalizza l’evento prima di confermare.");
        return;
      }
      const reply = await call(t2_patch_event, {
        confirm_event_id: originalEvent.id,
        t2_expected_reference_id: expectedReference,
        t2_body: { ...eventBody, reference_id: nextReference }
      });
      sqlWriteReturned = true;
      const { event_id } = sqlRow(reply, ["event_id"]);
      if (event_id === null) throw { t2Conflict: true };
      if (event_id !== originalEvent.id) throw new Error("ID aggiornato non riconciliato");
      const row = resultRow(await readSavedEvent(event_id));
      verifyEvent(row, event_id, nextReference, true);
      verifyContent(row);
      committedReference = row.reference_id;
    } else if (wasEditMode) {
      const row = resultRow(await call(update_event, {
        confirm_event_id: originalEvent.id, t2_body: eventBody
      }), true);
      verifyEvent(row, originalEvent.id, nextReference, false);
      verifyContent(row);
      committedReference = row.reference_id;
    } else {
      const body = {...eventBody,status:"NEW",payload:{},
        ...(correlationChanged ? {reference_id:nextReference} : {})};
      const row = resultRow(await call(insert_event,{t2_body:body}));
      verifyEvent(row,null,nextReference,true);
      verifyContent(row);
      committedReference = row.reference_id;
    }
  } catch (error) {
    if (t3Submission && window.__logosT3EventPending?.[t3PendingKey]) {
      if (!sqlWriteReturned && t3Rejection(error)) {
        delete window.__logosT3EventPending[t3PendingKey];
        warn("Partecipazioni rifiutate","Controlla i ruoli e i dati dell’evento. Le modifiche sono conservate.");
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
```

</details>

Rettifica editoriale STEP 4 del 20 novembre 2026, PREPARE della medesima versione non pubblicata: aggiornati i soli raccordi Q2 e i confini degli snapshot storici. Nessuna modifica applicativa, copia o pubblicazione attestata.

<a id="contratto-finale-q2--conferma-unica"></a>


## Conferma unica e salvataggio T2

Unico ingresso ordinario: button_input_confirm → confirm_event con confirmation_action="begin". cancel invalida il consenso e non salva; resume legacy viene rifiutato. La vecchia modale è rimossa. Lo stato condiviso event_confirmation resta necessario e non è la vecchia interfaccia grafica.

Il lock __logosEventConfirmPending è acquisito prima del primo await e rilasciato in finally dopo invio/reset. Il coordinatore confronta bundle completo, richiesta corrente, epoch/revisione, testo visibile/tecnico, view/edit/originalEvent, cataloghi e associationContext. Il fingerprint include le Select ordinarie, Tipo e le due Select inline. Il coordinatore cattura anche il contesto della correlazione T2. Se è richiesta una decisione, confronta il valore con choiceValues.link/skip del livello, crea il consenso transitorio con snapshotId/revision/context/fingerprint/association e lo ricontrolla dopo la pubblicazione.

Il coordinatore verifica richiesta, revisione, testo, tipo selezionato e readiness di `input_analysis_result.value.m06`. Da questo risultato prende raw_input, type, amount, unit ed event_date. Le FK derivano da `finalAssociationId` dopo le decisioni contestuali. Il no-op include misura, unità, data, legame e coppie. Restano i controlli sui comandi in edit e sull’ID originale.

Dopo il preflight il coordinatore ricontrolla contesto e fingerprint e consuma l’eventuale consenso una sola volta. La matrice dei rami comprende il salvataggio T3 con precedenza sulle alternative REST e T2. Il no-op chiude l’edit senza UPDATE o modifica di `updated_at` quando contenuto, riferimento e partecipazioni restano invariati e non viene aperta una nuova operazione.

Limite conservato: GET e POST/PATCH sono richieste separate, senza atomicità DB della verifica di Stato. Lock e consume-once non sono idempotenza globale multi-scheda/rete. Corse reali, cancellazioni durante GET e fuori ordine hanno le coperture locali/LIVE distinte nella fotografia Runtime, non una garanzia universale.

**Provenienza delle guardie Q2:** comportamento VERIFICATO LIVE nei checkpoint Q2 del 18–20 novembre 2026; in questo STEP 4 soltanto DOCUMENTATO e riconciliato sui file, senza nuovi accessi Retool/Supabase. UAT Safari UX-R1 4/4 PASS dichiarati dall’utente. Inventario 171→162 riconciliato da prove native; nessun export completo post-Delete. L08: Click «Vai agli eventi» non verificato LIVE, né PASS né FAIL. Draft non pubblicata, manutenzione ancora attiva. Il presente contenuto è PREPARE documentale per review: non attesta propria copia, verifica locale o pubblicazione Git.


## Conferma evento dopo N21/B2-R01

Il Click R01 del 15 novembre 2026 e il coordinatore T2 R02 sono riferimenti storici. Per la Draft vale il [sorgente corrente di confirm_event](#sorgente-corrente-di-confirm_event). Le prove N21 conservano il loro perimetro.

## Protezione del lifecycle implementata nel database

Il nodo `CP-LOGOS-CORE-LIFECYCLE-GUARD-20261027-07` è concluso PASS.
La migrazione `guard_events_lifecycle_p0_20261027`, versione registrata
`20261027160034`, ha introdotto `public.logos_events_lifecycle_guard()`,
`events_lifecycle_row_guard` e `events_lifecycle_truncate_guard`.

| Operazione | Prove 07/08 con integrazione della guardia R05 per M06 |
| --- | --- |
| INSERT | Un evento deve iniziare in `NEW` |
| UPDATE su NEW | Contenuti modificabili. NEW → WRITTEN richiede la guardia M06. ERROR resta distinto. |
| UPDATE su WRITTEN/ERROR | Rifiutato dai trigger, anche se lo stato richiesto rimane terminale |
| DELETE su WRITTEN/ERROR | Rifiutato dai trigger |
| DELETE su NEW | Rimane consentito dalla guardia a un ruolo con accesso sufficiente; non è un divieto generale di DELETE |
| TRUNCATE | Guardia installata e abilitata; nessun TRUNCATE di prova eseguito |

La RPC `public.update_event_status(text,text)` è rimasta invariata: la guardia
opera sulla tabella anche quando l'UPDATE proviene dalla RPC. L'immutabilità
vale per le operazioni soggette ai trigger, non costituisce una garanzia
contro un amministratore capace di disabilitarli. Il nodo 07 non introduce
event_version, history table, rettifiche post-validazione o nuovi stati.

Il nodo 07 ha superato 17 verifiche SQL transazionali concluse con ROLLBACK,
senza record di test residui. Il salvataggio NEW è stato verificato anche
su Supabase; annullamento e caricamento sono stati collaudati dall'utente.
Il tentativo UI su eventi terminali era NON APPLICABILE: l'interfaccia
disponibile esponeva soltanto NEW. Non si estende quel PASS a future viste.
Nel nodo 08 i due trigger e la funzione di guardia sono risultati invariati.

Per ACL/RLS ed EXECUTE consultare `05_LOGOS_Database_Schema.md`; per la
fotografia delle prove operative consultare i due manifest runtime.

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


> **Lettura delle revisioni precedenti.** Fino a «Rami di salvataggio T2» le configurazioni, i test e gli esempi di parser, Sintesi e salvataggio anteriori a M06 descrivono le rispettive revisioni. I riferimenti a “corrente” e “attivo” in quelle fotografie valgono alla data della prova. Per queste funzioni seguire il [contratto M06](#conferma-m06) e i raccordi M06 indicati nel testo.

------------------------------------------------
CQD — VALIDAZIONE STORICA DELLA BASELINE PRECEDENTE
------------------------------------------------

C (Completezza): 10/10  
- lifecycle attuale completo  
- stati, transizioni e responsabilità coperti  
- integrazione con input, normalization base, duration normalization, type classification, matching e processing esplicitata  
- update flow reale documentato  
- edit flow aggiornato con match state live  
- annulla modifica documentato
- no-op edit guard documentato
- distinzione edit reale / edit senza modifiche documentata
- lista eventi search/filter e label creato/modificato documentate come processing UX
- refresh lista dopo update documentato  
- fonti runtime di salvataggio chiarite  
- Linting / State Helper Cleanup documentato
- edit_mode / editing_event documentati come helper tecnici ripuliti
- rimozione additionalScope { value } da edit_mode / editing_event documentata
- reset helper edit flow post-update documentato
- Project / Entity Create Suggestion First Controlled Level documentato nel lifecycle
- creazione project/entity inline documentata come supporto al NEW event flow
- evento non salvato automaticamente dopo creazione project/entity documentato
- UX Mobile Coherence Pass documentato
- feedback_summary documentato come stato UI temporaneo
- feedback post-save temporaneo documentato
- routing post-save contestuale documentato
- insert → feedback → Home documentato
- update reale → feedback → Lista eventi documentato
- no-op edit → Lista eventi senza feedback documentato
- cancel create/input → Home documentato
- cancel edit → Lista eventi documentato
- navigation dock documentata come UI, non stato evento
- font-size 16px input/select mobile Safari documentato come vincolo UX/runtime
- Command Intent — Create Project / Entity documentato nel lifecycle
- command_intent_state documentato come helper UI/runtime separato dal lifecycle evento
- distinzione comando puro / evento ordinario documentata
- comandi puri esclusi da insert_event / update_event
- creazione project/entity da command documentata come azione strutturale, non evento
- feedback project_created / entity_created documentato come feedback UI temporaneo
- guida “modifica evento” documentata come routing UI, non transizione evento
- btn_command_create_project / btn_command_create_entity / btn_command_go_events documentati
- evento ordinario non regressivo dopo Command Intent documentato
- edit flow non regressivo dopo Command Intent documentato
- UI Readiness / Visibility Aggregator First Controlled Level documentato nel lifecycle come layer UI separato
- Input Analysis Result / Single Interpretation Layer Base documentato come layer compositivo read-only non lifecycle
- Input Analysis Result — Controlled UI Consumption Pass documentato come fonte UI controllata parziale
- Input Analysis Result — Visibility Migration Completion documentato nel lifecycle come completamento visibility degli Hidden principali del flow input
- ui_visibility_mode documentato come latch UI non persistente
- input_analysis_result documentato come fonte UI controllata per gli Hidden principali del flow input
- ui_visibility_state riclassificato come residuo tecnico deprecabile / rollback
- confermato che UI Readiness / input_analysis_result non introducono nuovi stati evento
- confermato che UI Readiness non modifica NEW / WRITTEN / ERROR
- confermato che edit mode prevale su Command Intent
- documentato text_edit_mode_notice come supporto UX al lifecycle edit
- documentato che durante edit mode scrivere “crea” non apre Command Intent
- documentato che UI Readiness non modifica insert_event / update_event
- micro-flash feedback project/entity documentato come residuo UI esterno al lifecycle evento
- Input Context Consistency — Edit / Suggestion / Command Boundary
- alias generici modifica / correggi / cambia come guide non operative
- blocco dei command riconosciuti durante edit mode prima di update_event
- conferma che command-like input in edit mode non modifica eventi
- conferma che command-like input in edit mode non crea project/entity
- text_edit_mode_notice contestuale in presenza di command riconosciuto durante edit
- residuo “modifica” generico non riconosciuto come guida edit documentato

Q (Qualità): 9.5/10  
- lifecycle coerente con sistema reale  
- append-only controllato chiarito  
- limiti storicizzazione / versioning esplicitati  
- distinzione tra correzione NEW e validazione WRITTEN mantenuta  
- chiarito che matching/type/duration migliorano qualità dati ma non validano l’evento  
- chiarito che Annulla non modifica evento e non aggiorna updated_at
- chiarito che edit senza modifiche reali non produce update_event
- nessuna anticipazione output/KPI  
- rumore tecnico Retool su edit_mode / editing_event eliminato
- lifecycle edit più ricostruibile perché gli helper non dipendono più da value implicito
- lifecycle invariato negli stati evento NEW / WRITTEN / ERROR
- migliorata distinzione tra lifecycle dati e routing UI post-save
- chiarito che feedback e navigation dock non cambiano stato evento
- chiarito che project/entity creation migliora la qualità dati ma non valida l’evento
- validazione reale iPhone 13 Safari integrata come requisito UX mobile
- chiarito che Command Intent non introduce nuovi stati evento
- chiarito che i comandi puri non generano eventi NEW
- chiarito che project/entity creati da command non validano e non creano eventi
- chiarito che “modifica evento” da command non apre edit flow automatico
- mantenuta separazione tra lifecycle dati e routing UI command
- feedback project/entity distinto dal feedback evento
- migliorata distinzione tra lifecycle dati e visibilità UI input flow
- chiarito che ui_visibility_state governa solo UI, non stati evento
- chiarito che ui_visibility_mode non è uno stato evento
- chiarito che il lifecycle edit resta dominante rispetto al flow command
- migliorata leggibilità del comportamento edit tramite notice dedicata
- mantenuta separazione tra evento ordinario, command intent e lifecycle dati
- nessuna anticipazione Input Analysis Model completo

D (Deployabilità): 10/10  
- documento stabile  
- utilizzabile come riferimento operativo  
- allineato al runtime Retool/Supabase attuale  
- create flow validato  
- edit flow validato  
- annulla modifica validato
- edit senza modifiche validato
- search/filter lista eventi validato
- WRITTEN / ERROR rivalidati dopo cleanup UX
- DB invariato
- linting edit_mode / editing_event risolti
- create/edit/annulla/no-op edit/edit reale rivalidati dopo cleanup helper
- WRITTEN / ERROR rivalidati dopo cleanup helper
- Project / Entity Create Suggestion validato runtime
- insert_project / insert_entity validati come supporto al lifecycle NEW
- UX Mobile Coherence Pass validato runtime
- insert → feedback → Home validato
- update → feedback → Lista eventi validato
- no-op edit → Lista eventi senza update_event validato
- cancel create/edit validato
- iPhone 13 Safari reale validato
- zoom automatico iOS risolto tramite font-size 16px
- chiarito che Command Intent non introduce nuovi stati evento
- chiarito che i comandi puri non generano eventi NEW
- chiarito che project/entity creati da command non validano e non creano eventi
- chiarito che “modifica evento” da command non apre edit flow automatico
- mantenuta separazione tra lifecycle dati e routing UI command
- feedback project/entity distinto dal feedback evento
- UI Readiness / Visibility Aggregator validato runtime
- test obbligatori 1–16 superati
- evento ordinario non regressivo dopo UI Readiness validato
- command intent non regressivo dopo UI Readiness validato
- edit reale non regressivo dopo UI Readiness validato
- edit no-op non regressivo dopo UI Readiness validato
- annulla edit non regressivo dopo UI Readiness validato
- feedback evento validato
- feedback project/entity validato con micro-flash residuo non bloccante
- events list validata
- Home vuota + navigation dock validata
- DB invariato
- stati evento invariati

------------------------------------------------
SCOPO DEL DOCUMENTO
------------------------------------------------

Definire il ciclo di vita completo degli eventi
all’interno del sistema LOGOS.

Il documento stabilisce:

- stati evento
- transizioni
- responsabilità utente
- qualità del dato
- correzione pre-validazione
- annullamento modifica pre-validazione
- distinzione tra modifica reale e conferma senza variazioni
- rapporto tra input, normalization base, duration normalization, type classification, matching e processing
- evoluzione futura
- cleanup helper edit_mode / editing_event
- rimozione linting Retool residui dal lifecycle edit
- creazione guidata project/entity come supporto al lifecycle NEW
- distinzione tra creazione project/entity e salvataggio evento
- feedback post-save temporaneo
- routing post-save contestuale
- cancel create/input e cancel edit contestuali
- UX mobile coherence pass
- vincolo font-size 16px per input/select mobile Safari
- distinzione tra evento ordinario e comando puro
- Command Intent — Create Project / Entity
- esclusione dei comandi puri dal lifecycle evento
- creazione project/entity da command come azione strutturale separata
- feedback project_created / entity_created come feedback UI temporaneo
- guida “modifica evento” come routing UI non operativo sul dato
- UI Readiness / Visibility Aggregator come layer UI non persistente
- Input Analysis Result come layer compositivo read-only non lifecycle
- ui_visibility_mode come latch UI empty / event / command
- input_analysis_result come fonte UI controllata per gli Hidden principali del flow input
- ui_visibility_state come residuo tecnico deprecabile / rollback
- conferma che UI Readiness / input_analysis_result non modificano lifecycle evento
- conferma che edit mode prevale su Command Intent
- text_edit_mode_notice come supporto UX alla modifica evento
- micro-flash feedback project/entity come residuo UI non lifecycle

------------------------------------------------
RESPONSABILITÀ CANONICA DEL DOCUMENTO
------------------------------------------------

Questo documento è fonte canonica per:

- lifecycle evento LOGOS
- stati evento NEW / WRITTEN / ERROR
- transizioni evento
- create flow evento ordinario
- edit flow evento NEW
- update_event nel lifecycle
- no-op edit
- annulla modifica
- cancel create/input
- cancel edit
- distinzione tra edit reale ed edit senza modifiche
- rapporto tra evento ordinario e Command Intent
- esclusione dei comandi puri dal lifecycle evento
- comportamento lifecycle degli alias generici modifica / correggi / cambia
- comportamento lifecycle dei command riconosciuti durante edit mode
- guardia di `confirm_event` contro i comandi riconosciuti e coerenti con lo snapshot corrente durante la modifica
- distinzione tra blocco funzionale lifecycle e residuo UX visivo in edit mode
- routing post-save nel contesto lifecycle
- feedback temporaneo nel contesto lifecycle
- processing NEW / WRITTEN / ERROR
- responsabilità utente nella validazione evento
- limiti lifecycle attuali
- lifecycle futuro non attivo
- vincoli operativi sugli stati evento

Questo documento NON è fonte canonica completa per:

- input flow / parser / normalization nel dettaglio runtime frontend
- Match Engine project/entity nel dettaglio completo
- componenti / query / Hidden Retool nel dettaglio completo
- schema DB completo
- Preview / Sintesi / hint / warning completi
- runtime Retool as-is completo
- runtime Supabase as-is completo
- roadmap / priorità / gap governance

Fonti canoniche collegate:

- 01_LOGOS_Input_System per input flow, parser, normalization, duration normalization, type classification base nel contesto input, Command Intent, create_suggestion_state e input_analysis_result.
- 02_LOGOS_Match_Engine per project_state / entity_state / matches / isAmbiguous / singleMatch / moreSpecificMatches / confirm guard matching.
- 04_LOGOS_Retool_Architecture per componenti, query, Hidden, edit_mode, editing_event, button_input_confirm, insert_event, update_event, insert_project, insert_entity e wiring Retool.
- 05_LOGOS_Database_Schema per schema DB, tabelle, campi persistiti e comportamento Supabase con protezioni lifecycle e accesso.
- 06_LOGOS_View_Preview_System per Sintesi, preview, hint, warning, label visuali e micro-copy.
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is.
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase / persistenza protetta.

Nota post Pacchetto B:

State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo del lifecycle evento.
Il dettaglio completo del ciclo di vita evento resta in questo documento e nei documenti canonici collegati.

------------------------------------------------
PRINCIPI FONDANTI
------------------------------------------------

1. EVENTO = UNITÀ BASE

Ogni informazione operativa viene registrata come evento.

Eccezione esplicita:

i comandi strutturali puri non sono eventi.

Esempi:

- crea
- crea progetto Villa Nuova
- crea entità Patrizio
- modifica evento
- modifica
- correggi
- cambia

Questi input, quando riconosciuti da command_intent_state,
vengono gestiti da Command Intent o da guide non operative
e non generano automaticamente eventi NEW.

Nota post Visibility Migration Completion:

La distinzione visiva tra evento ordinario e command intent è ora supportata da:

- ui_visibility_mode
- input_analysis_result

ui_visibility_state resta presente come residuo tecnico deprecabile / rollback,
ma non è più la fonte primaria degli Hidden principali del flow input.

Questi helper non sono stati evento.
Non generano eventi.
Non modificano il lifecycle NEW / WRITTEN / ERROR.

Fonte canonica per comportamento input_analysis_result / visibility / readiness:

- 01_LOGOS_Input_System
- 04_LOGOS_Retool_Architecture
- LOGOS_RETOOL_RUNTIME_REAL

---

2. APPEND-ONLY CONTROLLATO

Gli eventi:

- sono append-only dopo validazione
- possono essere modificati in stato NEW
- possono uscire dall’edit mode senza modifiche tramite Annulla
- non vengono aggiornati se l’edit viene confermato senza cambiamenti reali
- mantengono raw_input come memoria dell’input utente
- mantengono lo storico dei WRITTEN tramite M10, senza versioni generali delle bozze
- usano helper edit_mode / editing_event ripuliti da linting Retool
- possono essere arricchiti con project_id/entity_id creati inline prima della conferma evento
- la creazione project/entity non salva automaticamente l’evento
- feedback e routing post-save non modificano il dato salvato
- non vengono creati se l’input è un comando puro riconosciuto da command_intent_state
- restano separati da project/entity creati tramite command intent
- non vengono modificati da “modifica evento” scritto come command intent
- non vengono creati da alias generici modifica / correggi / cambia
- non vengono aggiornati in edit mode se l’input corrente è un command riconosciuto
- non vengono aggiornati da “crea progetto...” o “crea entità...” scritti durante edit mode
- restano invariati quando `confirm_event` intercetta un comando fresco in edit mode e interrompe la conferma
- non vengono modificati da ui_visibility_mode
- non vengono modificati da input_analysis_result
- non vengono modificati da ui_visibility_state residuo
- non cambiano lifecycle quando cambia la visibilità del flow input

---

3. EVOLUZIONE PER STATO + CORREZIONE PRE-VALIDAZIONE

Un evento:

- nasce in stato NEW
- può essere corretto mentre è NEW
- viene validato manualmente
- evolve verso WRITTEN o ERROR

---

4. DECISIONE UMANA

La validazione è sempre manuale.

Il sistema:

- suggerisce
- struttura
- normalizza dati base
- normalizza durate certe ore/minuti
- classifica type a livello base
- propone matching project/entity
- blocca ambiguità project/entity non risolte
- propone creazione project/entity quando controllata
- richiede conferma esplicita per creare project/entity
- richiede conferma esplicita separata per salvare l’evento
- riconosce comandi puri a primo livello controllato
- esclude i comandi puri dal salvataggio evento
- richiede conferma esplicita per creare project/entity da command
- guida l’utente alla lista eventi se scrive “modifica evento”
- non decide definitivamente
- coordina la visibilità UI tramite input_analysis_result per gli Hidden principali migrati
- mantiene ui_visibility_state come residuo tecnico deprecabile / rollback
- non considera input_analysis_result o ui_visibility_state fonti dati evento
- mantiene il lifecycle evento separato dal layer UI Readiness / input_analysis_result

---

5. INPUT LIBERO E SALVATAGGIO CONTROLLATO

Il testo è libero. La bozza può essere incompleta. Le ambiguità riconosciute che impediscono la risoluzione e i conflitti di versione fermano la conferma.

La qualità viene migliorata progressivamente tramite:

- preview
- selezione manuale
- editing NEW
- normalization base
- duration normalization base
- type classification base
- match state project/entity
- processing manuale
- suggestion project/entity controllata
- feedback post-save temporaneo
- routing UI coerente con insert/update
- riconosce comandi puri a primo livello controllato
- esclude i comandi puri dal salvataggio evento
- richiede conferma esplicita per creare project/entity da command
- guida l’utente alla lista eventi se scrive “modifica evento”
- rende più chiaro edit mode tramite text_edit_mode_notice
- mantiene edit mode prevalente su Command Intent
- in edit mode il container Command Intent resta non operativo e `confirm_event` blocca ogni ramo di scrittura se rileva un comando fresco
- durante edit mode mostra guidance contestuale tramite text_edit_mode_notice quando viene rilevato un command
- preserva la possibilità di annullare modifica senza salvare

------------------------------------------------
STATI EVENTO ATTUALI
------------------------------------------------

NEW

- stato iniziale
- evento appena inserito
- non validato
- può contenere errori o ambiguità
- modificabile
- può essere normalizzato base in insert/update
- può contenere durate certe normalizzate in minuti
- può contenere type base valorizzato
- può contenere FK risolte dal coordinatore: selezione valida/storica oppure candidato INACTIVE univoco con scelta esplicita
- può usare project/entity creati inline prima del salvataggio evento
- project/entity creati inline vengono salvati solo su conferma utente
- l’evento nasce NEW dopo il riscontro dell’inserimento ordinario o dell’apertura di un’operazione con il primo evento
- non nasce se l’input è un comando puro riconosciuto
- non nasce dopo “crea progetto...” o “crea entità...” da command intent
- non nasce dopo “modifica evento” usato come guida - non nasce dopo “modifica”, “correggi” o “cambia” usati come guide generiche non operative
- la creazione project/entity non genera automaticamente un evento
- la creazione project/entity da Command Intent non genera automaticamente un evento
- feedback project_created / entity_created non rappresenta uno stato evento
- può essere corretto tramite edit flow con match state live
- può uscire dall’edit flow tramite Annulla senza update_event
- può essere confermato in edit senza modifiche reali senza aggiornare updated_at
- dopo insert reale mostra feedback temporaneo e ritorna Home
- dopo update reale mostra feedback temporaneo e ritorna Lista eventi
- dopo no-op edit torna Lista eventi senza feedback
- usa feedback_summary solo come riepilogo UI temporaneo
- usa edit_mode / editing_event come helper tecnici del flow edit
- può essere accompagnato da input_analysis_result per mostrare/nascondere gli Hidden principali del flow input
- può mantenere ui_visibility_state come residuo tecnico deprecabile / rollback
- input_analysis_result non modifica lo stato NEW
- ui_visibility_state non modifica lo stato NEW
- ui_visibility_mode non modifica lo stato NEW
- text_edit_mode_notice può essere mostrato durante edit mode
- text_edit_mode_notice può mostrare warning contestuale se in edit mode viene rilevato un command
- `button_input_confirm` delega `begin`. `confirm_event` blocca il salvataggio se il comando dello snapshot corrente corrisponde al testo normalizzato in edit
- edit_mode / editing_event non usano più additionalScope { value }
- resta sotto controllo utente

Nota:

UI Readiness / Visibility Aggregator non introduce nuovi stati evento.
Coordina solo la visibilità del flow input.

---

WRITTEN

- evento confermato
- approvato sulla bozza esaminata. Per un rimborso guidato la conferma del comando comprende la transizione interna del nuovo fatto
- ai fini dell’analisi usare una sola versione efficace per radice attiva, con i filtri di pertinenza e l’esclusione delle fixture
- riga originale immutabile. Correzione, annullamento e ripristino aggiungono revisioni senza cambiare lo stato WRITTEN
- non necessariamente perfetto dal punto di vista semantico

---

ERROR

- bozza scartata definitivamente. Non è un WRITTEN annullato
- lo scarto non si ripristina. La riga resta consultabile tra gli Scartati
- escluso dai conteggi dei fatti efficaci
- stato terminale senza edit diretto

## Rettifiche M10

### Decidere sulla bozza vista

Nella Draft Classic, Approva e Scarta aprono una scheda del NEW. La decisione riguarda il contenuto mostrato, comprese le partecipazioni. La conferma rinvia lo snapshot conservato all’apertura. Una nota cambiata, anche se non visibile, oppure una coppia diversa può invalidare la decisione. Chiudere e riesaminare i dati aggiornati. Non sostituire silenziosamente la versione vista con una nuova lettura. Resta il limite di un cambiamento seguito dal ritorno a uno snapshot identico.

| Decisione | Effetto | Passo successivo |
| --- | --- | --- |
| Approvare | Da NEW a WRITTEN con i controlli M06. L’originale diventa la radice, versione 0. | Per correggere un dato usare una revisione. |
| Scartare | Da NEW a ERROR. Scarto definitivo, senza effetto economico. | Consultabile fra gli scartati. Non si può ripristinare. |
| Chiudere senza inviare | Nessuna decisione inviata dalla scheda. | Tornare all’elenco. |

### Correggere senza perdere la storia

Per ogni radice WRITTEN ammessa, leggere la versione di testa e il contenuto efficace. La prima avanza a ogni azione. Il secondo deriva dall’ultima correzione o, in sua assenza, dall’originale. La cronologia conserva azione, versione, cambiamenti, istante e motivazione facoltativa. Una rettifica può cambiare data, importo e partecipazioni senza alterare l’originale, gli intervalli storici di Project e Operation o il legame con Operation.

- **Correggi** agisce sul fatto attivo e conserva i campi omessi. Una modifica di data sposta l’attribuzione temporale. Separare i minuti dagli euro e mantenere i valori esatti. Non contare versioni precedenti né moltiplicare il fatto per i ruoli.
- **Annulla registrazione** esclude il fatto dai conteggi senza cambiare lo stato WRITTEN. Un duplicato annullato resta consultabile. I rimborsi collegati mantengono il proprio stato.
- **Ripristina** riattiva l’ultimo contenuto, comprese le attribuzioni corrette. Anche tornando allo stesso valore cambia la versione. Una scheda precedente può quindi essere scaduta.

### Registrare un rimborso

Un rimborso totale o parziale è un nuovo fatto di segno economico opposto, con importo positivo, data propria e collegamento automatico all’origine e alla sua versione. Non usare una correzione per rappresentare denaro davvero restituito. Un Incasso rettificato da 40,1234 a 42,1234 euro e un rimborso di 12,1234 euro come Spesa lasciano 30,0000 euro disponibili. Non sottrarre il rimborso una seconda volta a un importo già netto.

Una nuova richiesta oltre il residuo è respinta. Se una rettifica successiva genera un’eccedenza o un’incoerenza, conservare i fatti e sospendere i rimborsi guidati finché la famiglia non torna idonea. L’annullamento del rimborso libera disponibilità su una fonte idonea. Il ripristino la ricalcola. Il legame originario resta ricostruibile.

### Rifiuto e incertezza

Un rifiuto esplicito riconosciuto lascia la proposta visibile per il confronto. Una ricevuta assente, un timeout o una collisione di richiesta richiedono verifica. Ricaricare le vecchie schede, riaprire Eventi e usare **Verifica esito** prima di qualsiasi nuovo invio. La verifica consulta ricevuta e stato senza rieseguire la mutazione. Una nuova richiesta con UUID diverso può avere effetti propri.

[Regole e dati R04](05_LOGOS_Database_Schema.md#schema-m10) · [Conferme e recupero](04_LOGOS_Retool_Architecture.md#eventi-m10) · [Sequenza reale R06](LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10)

------------------------------------------------
FLUSSO EVENTI — FOTOGRAFIA DELL’INGRESSO E DEL ROUTING ORDINARI
------------------------------------------------

Lo schema storico qui sotto conserva le transizioni ordinarie. Nella Draft T2 l’utente può anche correlare esplicitamente l’evento prima della conferma. T3 estende la matrice con il salvataggio atomico delle coppie pertinenti.

INPUT  
↓  
UI VISIBILITY MODE CHECK  
↓  
COMMAND INTENT CHECK  
↓  
SE COMANDO PURO  
→ container_command_intent  
→ azione command controllata  
→ eventuale insert_project / insert_entity oppure Vai agli eventi  
→ feedback temporaneo project/entity oppure Lista eventi  
→ NESSUN EVENTO NEW  

SE EVENTO ORDINARIO  
↓  
INPUT ANALYSIS RESULT / UI READINESS  
↓  
PARSE CONTROLLED  
↓  
NORMALIZATION BASE  
↓  
DURATION NORMALIZATION BASE  
↓  
TYPE CLASSIFICATION BASE  
↓  
MATCH STATE PROJECT/ENTITY  
↓  
CREATE SUGGESTION STATE  
↓  
SELECT PROJECT / ENTITY  
↓  
PREVIEW / SINTESI  
↓  
DATI EVENTO  
↓  
CONFERMA EVENTO  
↓  
INSERT  
↓  
FEEDBACK TEMPORANEO  
↓  
HOME  
↓  
NEW  
↓  
EDIT opzionale  
↓  
UPDATE se modifica reale  
↓  
FEEDBACK TEMPORANEO  
↓  
LISTA EVENTI  
oppure  
ANNULLA senza update_event  
oppure  
CONFERMA senza modifiche → no-op  
↓  
NEW  
↓  
DECISIONE UTENTE  

→ WRITTEN  
→ ERROR

Nota:

Feedback, Home, Lista eventi e Navigation dock sono stati UI.
Non sono stati evento.

Anche container_command_intent, feedback project_created / entity_created
e guida “modifica evento” sono stati/UI flow.

Non sono stati evento.

Anche ui_visibility_mode, input_analysis_result e ui_visibility_state sono helper UI/runtime.
Non sono stati evento.

- ui_visibility_mode distingue empty / event / command
- input_analysis_result governa gli Hidden principali del flow input migrati
- ui_visibility_state resta residuo tecnico deprecabile / rollback

Non introducono transizioni lifecycle.

Command Intent non introduce nuovi stati lifecycle.

Gli stati evento restano:

- NEW
- WRITTEN
- ERROR

---

EDIT:

- modifica evento esistente
- disponibile solo per eventi NEW
- riuso pipeline input
- usa parse_input_controlled
- usa analysis_snapshot.parsed validato nel contesto edit corrente
- invoca il trigger unico con revisione e contesto atteso; parser e matcher canonici sono correlati alla richiesta
- riallinea select_project / select_entity
- preserva project_id/entity_id salvati se presenti
- delega al coordinatore la scelta tra modifica del solo contenuto, apertura con ancora NEW, modifica del solo legame, modifica combinata e salvataggio con partecipazioni. [Rami di salvataggio T2](#rami-di-salvataggio-t2)
- mantiene status NEW. Sia le modifiche al contenuto sia quelle alla correlazione possono aggiornare `updated_at`
- può essere annullato senza scrivere. Se contenuto, riferimento e partecipazioni restano invariati e non viene aperta un’operazione, la conferma segue il no-op
- dopo una scrittura riconciliata mostra il feedback, aggiorna la lista e chiude gli helper edit prima del ritorno alla lista eventi
- dopo no-op edit torna alla lista eventi senza feedback e conserva `updated_at`
- usa helper edit_mode / editing_event senza additionalScope { value }
- mostra text_edit_mode_notice durante la modifica
- edit mode prevale su Command Intent
- se l’utente scrive “crea” durante edit mode, resta nel flow modifica
- per uscire dall’edit flow deve usare Annulla - se l’utente scrive un command riconosciuto durante edit mode, il command non diventa update_event
- confirm_event intercetta il command fresco del medesimo snapshot e blocca il salvataggio
- nessun project/entity viene creato da command durante edit mode
- text_edit_mode_notice mostra guidance contestuale quando rileva un command
- input_analysis_result resta alla base stabile e non viene usato per correggere questo caso tramite Hidden multipli

---

Nota:

Il matching migliora la qualità,
ma NON modifica il lifecycle.

La normalization base, la duration normalization, la type classification base
e il match state migliorano la qualità strutturale dell’evento,
ma NON validano l’evento.

La validazione resta manuale.

------------------------------------------------
PROJECT / ENTITY CREATE SUGGESTION NEL LIFECYCLE
------------------------------------------------

Project / Entity Create Suggestion First Controlled Level supporta il lifecycle
prima del salvataggio evento.

Il sistema può proporre:

- creazione nuovo progetto
- creazione nuova entità
- ignorare suggerimenti
- salvare comunque evento incompleto
- bloccare solo ambiguità project/entity attive non risolte

Regole lifecycle:

- la creazione project/entity NON crea un evento
- la creazione project/entity NON salva automaticamente l’evento corrente
- insert_project / insert_entity scrivono solo nelle rispettive tabelle
- select_project / select_entity vengono valorizzate dopo creazione controllata
- l’evento viene salvato solo quando l’utente clicca Conferma evento
- project/entity mancanti non bloccano il salvataggio evento
- project/entity ambigui bloccano il salvataggio finché non risolti manualmente

Flow project/entity:

input evento
→ suggestion project/entity
→ eventuale Crea progetto / Crea entità
→ insert_project / insert_entity
→ select_project / select_entity valorizzate
→ evento ancora non salvato
→ Conferma evento delega a `confirm_event`
→ inserimento REST oppure apertura di operazione con primo evento, secondo l’intenzione raccolta
→ NEW dopo il riscontro

Decisione:

Project/entity creation migliora la qualità dati del NEW event,
ma non modifica il lifecycle stati.

------------------------------------------------
COMMAND INTENT NEL LIFECYCLE
------------------------------------------------

Command Intent — Create Project / Entity è un layer UI/runtime
che intercetta comandi strutturali puri prima del save flow evento.

Componenti principali:

- command_intent_state
- container_command_intent
- input_command_project_name
- input_command_entity_name
- btn_command_create_project
- btn_command_create_entity
- btn_command_go_events
- feedback_mode

Regola principale:

un comando puro NON genera un evento NEW.

Esempi:

crea
→ guida con esempi
→ nessun insert_event
→ nessun evento NEW

crea progetto
→ input nome progetto
→ nessun insert_event
→ nessun evento NEW

crea progetto Villa Nuova
→ btn_command_create_project
→ insert_project
→ feedback project_created
→ nessun evento NEW

crea entità Patrizio
→ btn_command_create_entity
→ insert_entity
→ feedback entity_created
→ nessun evento NEW

crea progetto villa
→ elemento già presente
→ nessun insert_project
→ nessun insert_event
→ nessun evento NEW

modifica / correggi / cambia
→ guida generica non operativa
→ nessun insert_event
→ nessun evento NEW
→ nessun edit flow automatico

command riconosciuto durante edit mode
→ edit mode resta attivo
→ command non viene eseguito come azione strutturale
→ `button_input_confirm` delega `begin` e `confirm_event` blocca tutti i rami di scrittura
→ nessun project/entity viene creato
→ nessun evento viene aggiornato

---

Regole lifecycle:

- command_intent_state non crea eventi
- container_command_intent non crea eventi
- btn_command_create_project non crea eventi
- btn_command_create_entity non crea eventi
- btn_command_go_events non modifica eventi
- insert_project scrive solo in projects
- insert_entity scrive solo in entities
- feedback project_created / entity_created è feedback UI temporaneo
- feedback project_created / entity_created non è stato evento
- “modifica evento” da command non equivale a edit mode
- edit_mode viene attivato solo dalla lista eventi tramite pulsante - “modifica”, “correggi” e “cambia” sono guide generiche non operative
- questi alias non creano eventi
- questi alias non modificano eventi
- questi alias non aprono edit flow automatico
- durante edit mode un command riconosciuto viene bloccato prima di update_event

---

Flow command project:

input command
→ command_intent_state
→ container_command_intent
→ btn_command_create_project
→ insert_project
→ feedback project_created
→ Home
→ nessun evento creato

---

Flow command entity:

input command
→ command_intent_state
→ container_command_intent
→ btn_command_create_entity
→ insert_entity
→ feedback entity_created
→ Home
→ nessun evento creato

---

Flow command guida evento:

input “modifica evento”
→ command_intent_state
→ container_command_intent
→ btn_command_go_events
→ Lista eventi
→ nessuna modifica evento
→ nessun update_event

---

Decisione:

Command Intent migliora la leggibilità del sistema
e impedisce che comandi puri vengano salvati come eventi.

Non modifica:

- stati evento
- schema DB
- lifecycle NEW / WRITTEN / ERROR
- edit flow reale
- processing WRITTEN / ERROR

------------------------------------------------
UI READINESS / INPUT ANALYSIS RESULT NEL LIFECYCLE
------------------------------------------------

UI Readiness / Visibility Aggregator — First Controlled Level
è un layer UI/runtime che coordina la visibilità del flow input.

Componenti / helper principali:

- ui_visibility_mode
- input_analysis_result
- ui_visibility_state
- text_input_analysis_loading
- text_edit_mode_notice

Regola principale:

UI Readiness non introduce stati evento.

Gli stati evento restano:

- NEW
- WRITTEN
- ERROR

---

ui_visibility_mode:

- Variable Retool
- valori:
  - empty
  - event
  - command
- aggiornata da trigger_parse_debounced
- serve solo a distinguere il flow visivo dell’input
- non viene salvata nel DB
- non modifica eventi
- non modifica project/entity
- non modifica status

---

input_analysis_result:

- Transformer Retool compositivo read-only
- compone raw / selection / effective state
- espone readiness del flow input
- governa gli Hidden principali del flow input migrati
- non salva dati
- non modifica DB
- non modifica parser
- non modifica matching
- non modifica command_intent_state
- non modifica create_suggestion_state
- non modifica insert_event / update_event
- non modifica insert_project / insert_entity
- non costruisce payload
- non introduce nuovi stati evento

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
- non introduce nuovi stati evento

Componenti non governati direttamente dal flow input:

- container_home
- container_feedback
- container_events_list
- list_events

---

Effetti sul lifecycle:

- nessuna nuova transizione evento
- nessun nuovo status DB
- nessuna modifica a NEW / WRITTEN / ERROR
- nessuna modifica al processing WRITTEN / ERROR
- nessuna modifica al save flow
- nessuna modifica alla validazione manuale
- input_analysis_result modifica solo visibility/readiness UI
- ui_visibility_state resta solo residuo tecnico / rollback

Effetti sulla UX:

- container vuoto durante digitazione risolto
- flash input flow ridotto
- bottom bar flash risolto
- flow event / command più stabile
- edit mode più chiaro tramite notice dedicata

---

EDIT MODE E COMMAND INTENT

Regola consolidata:

edit mode prevale su Command Intent a livello effective.

Durante edit mode:

- l’utente sta modificando un evento NEW
- scrivere “crea” non apre un Command Intent operativo
- scrivere “crea progetto” non avvia create project command
- scrivere “crea entità” non avvia create entity command
- scrivere “modifica”, “correggi” o “cambia” non aggiorna l’evento
- per uscire bisogna premere Annulla modifica

Supporto UX:

text_edit_mode_notice

Contenuto standard:

Evento in modifica · Premi Annulla modifica per uscire.

Contenuto se viene rilevato un command riconosciuto durante edit mode:

Comando rilevato · Premi Annulla modifica prima di usare comandi.

Questa notice non modifica eventi.
Serve solo a chiarire il contesto.

Guard funzionale:

confirm_event contiene la guardia contestuale contro command freschi in edit mode; il pulsante delega begin.

La guard:

- verifica edit_mode attivo
- verifica snapshot.command?.isCommand nel risultato correlato validato
- confronta input corrente e rawInput del command normalizzati
- se il command è fresco e coerente con l’input corrente, il coordinatore arresta tutte le diramazioni di scrittura evento
- mostra notifica warning
- lascia attivo edit mode
- non modifica payload
- non modifica button_input_confirm.Disabled
- non modifica insert_event / update_event

Residuo UX accettato:

Sintesi / Suggerimenti associazione / Dati evento possono restare visibili anche quando in edit mode viene rilevato un command.

Il residuo è accettato perché il blocco funzionale impedisce il salvataggio evento e le creazioni improprie.
Non correggere ora tramite input_analysis_result o Hidden multipli fuori nodo dedicato.

---

CANCEL CONTESTUALE:

Il pulsante cancel ha comportamento diverso in base al contesto.

CREATE / INPUT MODE:

- label: “Torna alla home”
- non esegue insert_event
- non crea evento
- resetta input_home / input_raw
- resetta select_project / select_entity / select1
- resetta ui_state.parsed
- azzera feedback_mode / feedback_text / feedback_project / feedback_summary
- torna Home
- nessuna modifica DB

EDIT MODE:

- label: “Annulla modifica”
- non esegue update_event
- non aggiorna updated_at
- resetta edit_mode tramite window.__logos_edit_mode_value
- resetta editing_event tramite window.__logos_editing_event_value
- non usa additionalScope { value } per edit_mode / editing_event
- resetta input_home / input_raw
- resetta select_project / select_entity / select1
- resetta ui_state.parsed
- azzera feedback_mode / feedback_text / feedback_project / feedback_summary
- torna alla lista eventi NEW
- nasconde text_edit_mode_notice perché edit_mode torna false
- ripristina il comportamento ordinario event / command

Nota:

Cancel create/input e cancel edit sono routing UI.
Non modificano lo stato evento.
Non modificano nemmeno ui_visibility_state come dato.
La visibilità si riallinea automaticamente leggendo input/edit_mode/ui_state.

---

NO-OP EDIT GUARD:

**Fotografia storica N21/B2-R01.** Il Click R01 esce subito se il lock della UI è attivo. Acquisisce poi testo, tipo e UUID delle Select insieme a modo edit ed evento originale. In edit, il command guard blocca un comando riconosciuto soltanto se il suo testo normalizzato coincide con l’input corrente. Il confronto no-op precede il preflight e conserva `updated_at`, come nel Gate B T03. Un edit reale con evento originale privo di ID si arresta con avviso.

Nella Draft il Click delega al coordinatore. `confirm_event` chiude il no-op se i campi utente, il riferimento e le coppie Event restano invariati e non è stata richiesta l’apertura di un’operazione. Il no-op non scrive eventi.

Campi utente confrontati:

- raw_input
- type
- project_id
- entity_id

Ulteriori campi confrontati in M06 dopo la risoluzione per campo

- amount
- unit
- event_date

Motivo:

amount, unit ed event_date seguono la risoluzione M06 per campo.
Una rielaborazione del parser non deve essere trattata come modifica utente.

In caso di no-op edit:

- edit_mode viene chiuso tramite window.__logos_edit_mode_value = false
- editing_event viene azzerato tramite window.__logos_editing_event_value = null
- non viene usato additionalScope { value } per edit_mode / editing_event
- non viene mostrato feedback
- ritorna immediatamente alla lista eventi
- feedback_summary viene azzerato

------------------------------------------------
TRANSIZIONI CONSENTITE
------------------------------------------------

NEW → NEW (EDIT DEL CONTENUTO ORDINARIO)

- azione: modifica del solo contenuto
- eseguita da utente
- modifica del contenuto con t3_save_event. [Instradamento M06](04_LOGOS_Retool_Architecture.md#instradamento-m06)
- status invariato
- aggiorna raw_input
- aggiorna amount
- aggiorna unit
- aggiorna event_date
- aggiorna type
- aggiorna project_id
- aggiorna entity_id
- project_id/entity_id sono risolti da confirm_event usando la proiezione IAR e le scelte contestuali; le Select ordinarie rimangono fonti di selezione ACTIVE/storica.
- Select alimentate dai repertori completi, con B1 nel default del flusso nuovo e FK originale nel default edit
- FK storica identica: resta nel payload e salta il nuovo controllo di Stato. Nuovo UUID non vuoto: preflight ACTIVE ordinario oppure INACTIVE canonico con consenso Q2 corrente. NULL escluso dalle nuove eccezioni; assenza di associazione ammessa salvo ambiguità bloccante.
- Storico prima di M06. `update_event` riceve `confirm_event_id: originalEvent.id` con il payload in `additionalScope`; filtro URL `events?id=eq.{{ confirm_event_id }}&status=eq.NEW`. La PATCH ordinaria omette `reference_id`. Il predicato NEW e la guardia DB concernono il lifecycle evento, distinto dallo Stato anagrafico.
- aggiorna updated_at
- al termine dell’update reale azzera edit_mode
- al termine dell’update reale azzera editing_event
- il reset degli helper edit avviene senza additionalScope { value }
- dopo il salvataggio verificato della modifica mostra feedback temporaneo
- dopo feedback torna alla lista eventi

---

NEW → NEW (ANNULLA EDIT)

- azione: annulla modifica
- eseguita da utente
- runtime: btn_cancel_edit
- status invariato
- nessun update_event
- raw_input invariato
- amount invariato
- unit invariata
- event_date invariata
- type invariato
- project_id invariato
- entity_id invariato
- updated_at invariato
- ritorno alla lista eventi
- edit_mode viene chiuso tramite window.__logos_edit_mode_value
- editing_event viene svuotato tramite window.__logos_editing_event_value
- btn_cancel_edit non usa più additionalScope { value } per edit_mode / editing_event
- feedback_summary azzerato
- ritorno alla lista eventi
- nessun feedback mostrato

---

NEW → NEW (EDIT NO-OP)

- azione: conferma edit con testo, Tipo, FK anagrafiche e riferimento invariati e senza apertura di un’operazione
- eseguita da utente
- runtime: `button_input_confirm` delega `confirm_event`, che chiude il no-op
- status e riferimento invariati
- nessuna mutazione
- raw_input invariato
- amount invariato
- unit invariata
- event_date invariata
- type invariato
- project_id invariato
- entity_id invariato
- updated_at invariato
- ritorno alla lista eventi
- edit_mode viene chiuso tramite window.__logos_edit_mode_value
- editing_event viene svuotato tramite window.__logos_editing_event_value
- `confirm_event` resetta gli helper edit tramite le chiavi `window`
- nessun feedback mostrato
- feedback_summary azzerato
- ritorno immediato alla lista eventi

---

CREATE INPUT → HOME (CANCEL CREATE)

Nota:

questa NON è una transizione evento perché nessun evento è ancora stato creato.

- azione: Torna alla home
- eseguita da utente
- runtime: cancel contestuale
- nessun insert_event
- nessun evento NEW creato
- input/select/ui_state.parsed resettati
- feedback_summary azzerato
- ritorno Home

---

COMMAND INPUT → HOME / EVENTS LIST

Nota:

questa NON è una transizione evento perché nessun evento viene creato.

Casi:

- crea
- crea progetto
- crea progetto [nome]
- crea entità
- crea entità [nome]
- crea progetto [nome esistente]
- modifica evento

Comportamento:

- comando generico → guida → nessun evento
- create project completo → insert_project → feedback → Home → nessun evento
- create entity completo → insert_entity → feedback → Home → nessun evento
- elemento già presente → nessun insert → nessun evento
- modifica evento → Lista eventi → nessun update_event

Stati evento coinvolti:

nessuno.

---

EDIT INPUT COMMAND-LIKE → EDIT MODE BLOCCATO

Nota:

questa NON è una transizione evento perché nessun evento viene aggiornato.

Casi:

- modifica
- correggi
- cambia
- crea progetto test
- crea entità test

Comportamento:

- l’utente resta in edit mode
- text_edit_mode_notice mostra guidance contestuale se il command è riconosciuto
- `button_input_confirm` delega `begin`. `confirm_event` intercetta il comando fresco dello snapshot prima del no-op e dei rami di scrittura
- viene mostrata una notifica warning
- nessun project/entity viene creato
- nessun evento viene aggiornato
- updated_at resta invariato
- l’utente può correggere l’input oppure premere Annulla modifica

Stati evento coinvolti:

nessuno.

---

UI VISIBILITY CHANGE

Nota:

questa NON è una transizione evento.

Casi:

- input vuoto → ui_visibility_mode empty
- input evento → ui_visibility_mode event
- input command → ui_visibility_mode command
- edit mode attivo → notice edit mode visibile

Comportamento:

- cambia cosa viene mostrato nella UI
- non crea eventi
- non modifica eventi
- non aggiorna status
- non modifica updated_at
- non salva dati
- non valida eventi

Stati evento coinvolti:

nessuno.

Helper coinvolti:

- ui_visibility_mode
- ui_visibility_state
- text_input_analysis_loading
- text_edit_mode_notice

---

NEW → WRITTEN

- azione ordinaria di approvazione della bozza vista, incluse le partecipazioni
- la conferma di un rimborso guidato genera una distinta decisione interna sul nuovo movimento
- applicare i filtri di efficacia ed escludere fixture e fatti informativi dai flussi economici e temporali e dati senza data dai riepiloghi per periodo

---

NEW → ERROR

- azione di scarto definitivo dopo riesame della bozza
- eseguita da utente
- conservare lo scarto fra gli ERROR. Per annullare una registrazione WRITTEN usare CANCEL sulla radice. RESTORE riattiva l’ultimo contenuto, senza ritorno a NEW

---

Transizioni NON consentite:

- WRITTEN → NEW
- ERROR → NEW
- WRITTEN → ERROR
- ERROR → WRITTEN
- WRITTEN → EDIT
- ERROR → EDIT

Routing UI post-save / post-command:

- insert evento reale → feedback temporaneo → Home
- update evento reale → feedback temporaneo → Lista eventi
- no-op edit → Lista eventi senza feedback
- command create project → feedback project_created → Home
- command create entity → feedback entity_created → Home
- command guida modifica evento → Lista eventi

Questo routing non introduce nuovi stati evento.

------------------------------------------------
RESPONSABILITÀ UTENTE
------------------------------------------------

L’utente deve:

- validare eventi
- correggere una bozza con Modifica e un fatto confermato con una revisione
- annullare l’edit se non vuole salvare modifiche
- selezionare project/entity quando necessario
- risolvere ambiguità project/entity prima della conferma
- correggere manualmente type se la classificazione base non è sufficiente
- distinguere lo scarto della bozza dall’annullamento di una registrazione e dalla chiusura senza invio
- confermare solo eventi ritenuti utilizzabili
- confermare esplicitamente la creazione project/entity quando proposta
- confermare esplicitamente la creazione project/entity quando richiesta da command intent
- usare la lista eventi per modificare un evento quando guidato dal comando “modifica evento”
- confermare separatamente il salvataggio evento dopo eventuale creazione project/entity
- distinguere tra Torna alla home e Annulla modifica
- verificare il riepilogo feedback solo come conferma UI temporanea
- riconoscere quando è in modifica evento tramite il notice dedicato
- usare Annulla modifica per uscire dall’edit mode prima di inserire nuovi comandi
- correggere l’input se durante edit mode ha scritto un command non disponibile
- usare Annulla modifica prima di creare project/entity tramite command

---

Il sistema NON:

- approva una bozza ordinaria senza una decisione esplicita
- corregge automaticamente in modo semantico
- sovrascrive le righe terminali WRITTEN o ERROR
- decide la direzione dell’input ordinario al posto dell’utente. Per il rimborso guidato deriva il tipo opposto dalla fonte
- decide definitivamente project/entity in caso di ambiguità
- decide qualità finale del dato
- crea project/entity automaticamente
- salva automaticamente eventi dopo creazione project/entity
- salva eventi da comandi puri
- crea eventi da “crea progetto...” o “crea entità...”
- modifica eventi automaticamente quando l’utente scrive “modifica evento”
- usa feedback_summary come dato persistente
- considera la navigation dock parte del lifecycle evento
- considera ui_visibility_mode parte del lifecycle evento
- considera ui_visibility_state parte del lifecycle evento
- cambia stato evento quando cambia visibilità UI
- apre Command Intent durante edit mode
- aggiorna eventi se in edit mode l’input è un command riconosciuto
- crea project/entity da command mentre edit mode è attivo
- salva alias generici modifica / correggi / cambia come eventi

------------------------------------------------
QUALITÀ DEL DATO
------------------------------------------------

Dato in NEW dopo Normalization / Duration / Type / Match Base:

- amount/unit più coerenti
- formato numerico gestito
- numeri senza unità non salvati come amount
- durate certe ore/minuti salvate in minuti
- raw_input preservato
- type valorizzato a livello base
- project/entity più coerenti se match univoco o scelti manualmente
- ambiguità project/entity non risolta bloccata lato frontend
- nessun match project/entity consente salvataggio con project_id/entity_id null
- project/entity possono essere creati inline prima del salvataggio evento
- project/entity creati inline migliorano il collegamento dell’evento
- l’evento resta non validato fino a WRITTEN
- non è ancora validato dall’utente

Nota Command Intent:

i comandi puri non producono dati NEW.

La creazione project/entity da command può migliorare la struttura disponibile
per eventi futuri, ma non produce un evento NEW.

---

Dato in NEW dopo Normalization Layer Base:

- amount/unit più coerenti
- formato numerico gestito
- numeri senza unità non salvati come amount
- raw_input preservato
- project/entity ancora soggetti ad ambiguità
- type ancora non affidabile

---

Dato in WRITTEN:

- la convalida riguarda la decisione originaria. Le rettifiche successive determinano il contenuto e l’efficacia
- usare soltanto radici attive ammesse, dopo i filtri di pertinenza, data e fixture. Per un rimborso considerare la sua radice una sola volta
- non necessariamente normalizzato semanticamente
- non necessariamente pronto per KPI evoluti
- type/matching base aiutano ma non sostituiscono validazione e qualità dati avanzata

---

Dato normalizzato avanzato futuro:

- coerente
- standardizzato
- analizzabile
- eventualmente classificato
- eventualmente relazionato

------------------------------------------------
NORMALIZATION / DURATION / TYPE BASE NEL LIFECYCLE
------------------------------------------------

Il lifecycle attuale include ora più livelli di miglioramento dati
prima dell’inserimento o modifica dell’evento.

Normalizzazione implementata:

- amount
- unit
- event_date
- durate certe ore/minuti
- type base

---

Esempi:

1.500,50 euro  
→ amount 1500.5  
→ unit euro  

1ora lavoro  
→ amount 60  
→ unit minuti  
→ type Tempo  

1 ora e 15 minuti sopralluogo  
→ amount 75  
→ unit minuti  
→ type Tempo  

2h30 rendering  
→ amount 150  
→ unit minuti  
→ type Tempo  

20 euro spesa materiale  
→ amount 20  
→ unit euro  
→ type Spesa  

20 euro incasso cliente  
→ amount 20  
→ unit euro  
→ type Incasso  

villa 2 mario  
→ amount null  
→ unit null  
→ type Evento  

---

Regole:

- amount salvato come numero
- unit salvata come testo normalizzato
- raw_input preservato
- numeri senza unità non diventano amount
- durate certe ore/minuti salvate come minuti
- type salvato da select1.value
- nessuna modifica schema DB
- nessuna validazione automatica evento

---

Non implementato:

- giorni/settimane convertiti automaticamente
- giornata / mezza giornata
- parole numeriche tipo “due ore”
- forme colloquiali tipo “un paio d’ore”
- amount firmato
- direction field
- type classification avanzata
- retro-normalizzazione storico

------------------------------------------------
INTEGRAZIONE CON INPUT SYSTEM
------------------------------------------------

INPUT SYSTEM:

- genera eventi NEW
- consente modifica eventi NEW
- usa input_home come input utente
- usa input_raw come adapter tecnico
- usa parse_input_controlled come parser runtime
- usa snapshot.parsed catturato e validato come fonte dei dati strutturati del builder
- usa select1.value come fonte type
- usa project_state/entity_state come fonte minima matching
- usa select_project/select_entity come fonte project_id/entity_id
- usa create_suggestion_state per suggestion project/entity
- usa command_intent_state per distinguere comandi puri da eventi ordinari
- usa ui_visibility_mode per distinguere visivamente empty / event / command
- usa input_analysis_result per governare gli Hidden principali del flow input migrati
- mantiene ui_visibility_state come residuo tecnico deprecabile / rollback
- usa text_input_analysis_loading come micro-stato UX
- usa text_edit_mode_notice per chiarire edit mode
- usa insert_project / insert_entity solo su conferma utente
- usa btn_command_create_project / btn_command_create_entity per project/entity da command
- usa btn_command_go_events per guidare alla lista eventi da “modifica evento”
- usa feedback_mode per distinguere feedback evento/progetto/entità
- usa feedback_summary per riepilogo feedback temporaneo
- usa routing post-save contestuale
- usa cancel contestuale create/edit

---

Create flow evento:

Prima del Change `input_home` controlla l’eventuale esito T3 irrisolto. Per un Change non già gestito sincronizza `input_raw`, rinnova revisione e consenso e, a testo vuoto, azzera le bozze T2 e T3 pertinenti. L’analisi pubblica il bundle correlato per IAR, suggerimenti, Tipo e associazioni. La creazione anagrafica resta separata dalla conferma evento. [Change corrente](LOGOS_RETOOL_RUNTIME_REAL.md#handler-esistenti-modificati)

Conferma evento delega `begin` a `confirm_event`. In creazione, il coordinatore sceglie l’inserimento REST con riferimento omesso o esplicito, oppure `t2_start_operation` per aprire un’operazione con il primo NEW. Se la scrittura è riconciliata e il contesto è ancora corrente, il coordinatore resetta l’input e la correlazione, mostra il feedback, aggiorna la lista e ritorna a Home dopo 1800 ms.

Command flow strutturale:

input_home  
→ input_raw  
→ trigger_parse_debounced  
→ ui_visibility_mode  
→ command_intent_state  
→ input_analysis_result  
→ se è comando puro  
→ container_command_intent  
→ eventuale btn_command_create_project / btn_command_create_entity / btn_command_go_events  
→ insert_project / insert_entity oppure Lista eventi  
→ feedback temporaneo project/entity oppure Lista eventi  
→ nessun evento NEW

---

Edit flow:

evento NEW selezionato  
→ window.__logos_editing_event_value = item  
→ editing_event  
→ window.__logos_edit_mode_value = true  
→ edit_mode  
→ load raw_input  
→ text_edit_mode_notice visibile  
→ input_home  
→ input_raw  
→ parse_input_controlled  
→ project_state / entity_state  
→ bundle correlato pubblicato dal trigger → analysis_snapshot.parsed
→ select_project / select_entity  
→ select1  
→ scelta utente  

Nota Command Intent:

scrivere “modifica evento” nell’input libero NON attiva edit_mode.

Il comando mostra solo una guida e il pulsante Vai agli eventi.

L’edit flow reale resta attivato solo da un evento NEW nella lista eventi
tramite il pulsante Modifica.

Nota UI Readiness:

Durante edit mode, il sistema mostra text_edit_mode_notice
e non lascia che Command Intent prenda controllo del flow.

Questo evita che una modifica evento venga interrotta da un comando scritto per errore.

In edit, `button_input_confirm` delega `begin`. `confirm_event` confronta il testo normalizzato con il comando fresco dello snapshot corrente. In caso di corrispondenza mostra un avviso e mantiene l’edit senza mutazioni.

Percorsi possibili:

1. Conferma con modifica reale. Il coordinatore sceglie il ramo T3 se richiesto, altrimenti il ramo ordinario o T2 pertinente. Con scrittura riconciliata e contesto ancora corrente, azzera input, correlazione e bozze pertinenti, mostra il feedback, aggiorna `events_new`, resetta gli helper edit e torna alla lista dopo 1800 ms.
2. Conferma senza variazioni di contenuto, legame o coppie e senza apertura di un’operazione. Il no-op di `confirm_event` azzera correlazione, bozze e helper edit e torna subito alla lista senza mutazioni o feedback.

3. Annullamento in edit. Se resta un esito T3 da riscontrare in Home, la bozza rimane aperta. Superata la guardia si applica il flusso seguente.

btn_cancel_edit  
→ reset edit_mode / editing_event senza additionalScope { value }  
→ nessun update_event  
→ NEW
→ nessun feedback  
→ Lista eventi

4. Annullamento di una nuova registrazione. Anche qui un esito T3 irrisolto impedisce il reset e il ritorno alla Home.

input in creazione  
→ Torna alla home  
→ reset input/select/ui_state.parsed  
→ nessun insert_event  
→ Home

Nota edit flow:

btn_edit rilancia anche project_state/entity_state.
Questo mantiene coerenti suggerimenti, select, hint e confirm guard
anche in modalità modifica evento.

Nota no-op:

Il sistema distingue edit reale da semplice apertura/conferma.
Questo evita aggiornamenti impropri di updated_at
e false label “modificato” nella lista eventi.

------------------------------------------------
HELPER EDIT FLOW
------------------------------------------------

Il lifecycle edit usa due helper tecnici Retool:

- edit_mode
- editing_event

Ruolo:

edit_mode:

- distingue create flow da edit flow
- abilita Annulla
- contribuisce alla scelta del ramo nel coordinatore `confirm_event`, compresi i percorsi T2 e T3.

editing_event:

- conserva l’evento NEW e il suo `reference_id` nello snapshot d’edit
- permette il confronto no-op con i dati originali e fornisce il riferimento atteso ai rami T2 e allo snapshot Event T3
- viene azzerato quando l’edit termina

Dopo Linting / State Helper Cleanup,
questi helper non usano più:

additionalScope: { value }

Nuovo pattern:

- il chiamante scrive una chiave tecnica temporanea su window
- l’helper legge la chiave
- l’helper cancella la chiave dopo la lettura
- l’helper ritorna il valore controllato

Chiavi tecniche:

- window.__logos_edit_mode_value
- window.__logos_editing_event_value

Uso nel lifecycle:

In lista `btn_written` e `btn_error` delegano a [m10_flow](LOGOS_RETOOL_RUNTIME_REAL.md#draft-m10), che verifica la pendenza T3 dello specifico evento all’apertura e prima dell’invio. La decisione resta distinta dal salvataggio. Gli [handler T3](LOGOS_RETOOL_RUNTIME_REAL.md#handler-esistenti-modificati) documentano lo stadio precedente per questi due pulsanti.

Ingresso con `btn_edit` dopo la guardia

- valorizza window.__logos_editing_event_value con l’evento selezionato
- rilancia editing_event
- valorizza window.__logos_edit_mode_value = true
- rilancia edit_mode

btn_cancel_edit:

- valorizza window.__logos_edit_mode_value = false
- rilancia edit_mode
- valorizza window.__logos_editing_event_value = null
- rilancia editing_event

Pulsante di conferma e coordinatore:

- `button_input_confirm` delega `begin`.
- `confirm_event` applica la guardia dei comandi freschi in edit. Se scatta, mostra l’avviso e lascia attivi `edit_mode` ed `editing_event`.
- Il coordinatore resetta gli helper edit nel no-op o dopo la scrittura riconciliata con contesto ancora corrente. Il no-op torna alla lista senza feedback. Dopo il salvataggio, il coordinatore gestisce feedback e routing.
- Il [Disabled T3](LOGOS_RETOOL_RUNTIME_REAL.md#guardie-dei-campi-t3) del pulsante considera la presenza della chiave anche quando l’esito è già verificato.

Annullamento contestuale dopo il superamento della guardia T3

- in create/input mode torna Home senza creare eventi
- in edit mode torna Lista eventi senza update_event

Command Intent:

- non usa edit_mode
- non usa editing_event
- non attiva update_event
- dopo il controllo T3 sull’esito pendente, `btn_command_go_events` invalida il contesto e raggiunge la lista senza mutazioni Event

UI Readiness / input_analysis_result:

- legge edit_mode per determinare la visibilità del flow
- mostra text_edit_mode_notice quando edit_mode è true
- governa gli Hidden principali migrati del flow input
- non modifica edit_mode
- non modifica editing_event
- non modifica update_event
- non costruisce payload
- non modifica lifecycle evento

ui_visibility_state resta residuo tecnico deprecabile / rollback.

Effetto:

- linting edit_mode risolto
- linting editing_event risolto
- edit flow invariato nel comportamento
- lifecycle invariato negli stati
- DB invariato
- nessuna modifica a parser, matching, preview, type o duration

------------------------------------------------
INTEGRAZIONE CON MATCHING
------------------------------------------------

Il Match Engine First Controlled Level:

- riduce ambiguità in fase input
- migliora suggerimenti
- supporta selezione project/entity
- alimenta select_project/select_entity tramite singleMatch
- alimenta hint ambiguità tramite isAmbiguous
- alimenta highlight preview tramite matches
- può bloccare conferma se ci sono ambiguità project/entity non risolte

---

Fonte minima matching:

project_state  
entity_state  

Output:

- matches
- count
- hasMatch
- isAmbiguous
- singleMatch
- moreSpecificMatches
- hasMoreSpecificMatches

---

Regole:

match univoco in creazione  
→ La Select ordinaria viene preselezionata solo per un UUID ACTIVE.  
→ Se manca una selezione ACTIVE valida e il candidato canonico univoco è INACTIVE, occorre scegliere «Collega» o «Non collegare» per ciascun livello interessato (Project ed Entity). `confirm_event` verifica la scelta corrente prima di salvare.  
→ Un candidato con Stato NULL legacy resta informativo. Non richiede una decisione inline e la FK può restare vuota se le altre guardie consentono il salvataggio.

match ambiguo non risolto  
→ select vuota  
→ hint rosso  
→ conferma bloccata  

match ambiguo risolto manualmente  
→ select valorizzata  
→ conferma consentita  

nessun match  
→ select vuota  
→ project_id/entity_id null  
→ conferma consentita  

---

Importante:

matching ≠ validazione

---

Il matching NON:

- cambia stato evento
- valida evento
- normalizza amount/unit/event_date
- decide type
- decide spesa/incasso
- crea project/entity automaticamente
- salva automaticamente l’evento dopo creazione project/entity
- gestisce command intent
- decide se un input è comando puro
- risolve ambiguità in modo silenzioso

---

Project / Entity Create Suggestion:

- consuma project_state / entity_state
- può proporre creazione project/entity
- non decide project/entity al posto dell’utente
- non cambia lifecycle
- non valida evento

---

Command Intent:

- è separato dal matching
- intercetta comandi puri
- può creare project/entity solo tramite conferma utente
- non modifica project_state / entity_state
- non modifica create_suggestion_state
- non cambia lifecycle evento
- non valida evento
- in edit mode non crea project/entity da command riconosciuto
- in edit mode non aggiorna eventi da command riconosciuto

UI Readiness:

- legge project_state / entity_state solo per visibilità/hint
- non modifica matching
- non modifica select_project / select_entity come fonti salvabili
- non cambia lifecycle evento
- non valida evento

---

Limiti:

- match engine avanzato separato non implementato
- fuzzy matching non implementato
- alias system non implementato
- entity/project hierarchy assente
- deduplicazione assente
- creazione guidata project/entity implementata a primo livello controllato
- suggestion create vs edit consistency da verificare
- project creation override con match generico non implementato

------------------------------------------------
INTEGRAZIONE CON PREVIEW
------------------------------------------------

La preview:

- mostra dati parsati
- mostra dati normalizzati base
- mostra label runtime
- mostra project/entity
- mostra hint
- aiuta l’utente prima della conferma

---

La preview NON:

- modifica DB
- valida evento
- cambia stato
- è fonte del salvataggio
- rappresenta comandi puri come eventi

---

Fonte dati strutturata condivisa:

analysis_snapshot.parsed validato; ui_state.parsed resta mirror compatibile del publish unico, non risultato autorevole indipendente.

---

Stato attuale:

- preview allineata visualmente a amount/unit/date
- preview allineata alla duration normalization base
- preview mostra type tramite select1
- preview legge analysis_snapshot.project/entity e suggestion per hint/highlight, oltre ai controlli correnti
- preview non è fonte del salvataggio
- preview resta layer ibrido
- per i comandi puri la preview viene sostituita da container_command_intent

Dopo Input Analysis Result — Visibility Migration Completion:

- Hidden finale UX-R1 di host e Sintesi: `{{ !input_analysis_result.value?.analysis || input_analysis_result.value?.mode?.effectiveIsCommandFlow }}`. Non coincide con il solo canShowEventPreview. I gruppi restano indipendenti: Project `{{ !input_analysis_result.value?.analysis || !input_analysis_result.value?.readiness?.canShowEventPreview || !input_analysis_result.value?.association?.project?.requiresDecision }}`; Entity `{{ !input_analysis_result.value?.analysis || !input_analysis_result.value?.readiness?.canShowEventPreview || !input_analysis_result.value?.association?.entity?.requiresDecision }}`.
- container_command_intent è governato da input_analysis_result.readiness.canShowCommandContainer
- Dati evento è governato da input_analysis_result.readiness.canShowEventData
- Conferma evento è governata da input_analysis_result.readiness.canShowConfirm
- la preview resta visuale e non salva
- input_analysis_result non è fonte lifecycle
- ui_visibility_state resta residuo tecnico deprecabile / rollback

Limite attuale:

la preview non è ancora una view pura.
UI Readiness ha stabilizzato quando mostrarla,
ma non ha modificato il contenuto interno della Sintesi.

Dopo Command Intent:

i comandi puri sono esclusi dalla preview evento,
ma “Da verificare” e altri hint restano ancora embedded nella Sintesi
per gli eventi ordinari.

Restano embedded:

- label cleaning
- hint duration/type
- hint matching
- highlight
- formattazioni locali

------------------------------------------------
INTEGRAZIONE CON DATABASE
------------------------------------------------

Database:

Supabase

Tabelle principali:

- events
- projects
- entities
- operations
- `logos_m10.review_receipts`, `logos_m10.revisions`, `logos_m10.revision_pairs` e `logos_m10.refund_links` per decisioni e storico

---

Ruolo DB:

- persistenza eventi
- persistenza stato
- fetch lista eventi
- update status
- aggiornamento dei NEW e applicazione dei vincoli lifecycle
- identità persistente `operations` e garanzia del legame minimo a fine transazione
- lettura della versione efficace, verifica della famiglia dei rimborsi e recupero della ricevuta per richiesta e destinatario

---

Responsabilità dell’utente e di Retool

- L’utente sceglie i riferimenti, risolve le ambiguità, controlla il significato dei dati e decide se approvare o scartare. Per un fatto definitivo esamina lo storico e conferma l’azione sulla versione vista.
- Retool interpreta l’input e il Command Intent, normalizza i valori e propone tipo e associazioni per l’evento ordinario. La direzione del rimborso guidato deriva dalla fonte nel database.
- `feedback_summary`, `feedback_mode`, `ui_visibility_mode`, `input_analysis_result` e `ui_visibility_state` appartengono alla UI. Non vengono persistiti come campi dell’evento.

Azioni escluse dal flusso

- Nessuna creazione automatica di Project o Entity. Dopo `insert_project` o `insert_entity` il salvataggio dell’evento richiede una decisione distinta.
- Un comando puro non crea eventi. Durante l’edit un comando riconosciuto è bloccato prima dell’aggiornamento dell’evento o della creazione di anagrafiche.
- Un cambio di visibilità non modifica i dati dell’evento. I metadati locali di recupero M10 servono alla verifica della richiesta e non sostituiscono le ricevute nel database.

---

Campi evento principali:

- id
- created_at
- event_date
- project_id
- entity_id
- type
- amount
- unit
- raw_input
- payload
- status
- updated_at
- reference_id

### Rami di salvataggio T2

| Ramo | Scrittura e guardia | Esito |
| --- | --- | --- |
| Inserimento ordinario | `insert_event` REST crea un NEW. Omette `reference_id` senza correlazione e lo include con scelta esplicita di operazione esistente. | Una rappresentazione, con stato e riferimento attesi. |
| Contenuto NEW | `t3_save_event` con preimage | Rilettura esatta e ruoli |
| Apertura da nuovo input senza coppie | `t2_start_operation` | UUID e verifica di evento e operazione |
| Sola correlazione | RPC PostgreSQL `t2_set_event_reference` su NEW con riferimento atteso e nuovo | UUID evento e legame atteso, quindi GET REST. |
| Contenuto e legame o apertura da NEW | `t3_save_event` | Verifica di contenuto, riferimento e ruoli |
| Coppie modificate, ruoli in apertura o inserimento ordinario a rischio di perdita di precisione, con precedenza sui rami precedenti | `t3_save_event` SQL, sette bind | Una riga, GET esatto e rilettura degli insiemi e dei riferimenti pertinenti. |

**Storico combinato R02.** In M06 il ramo `t2_patch_event` è escluso.

Nel combinato `confirm_event` blocca contenuto indefinito prima dell’invio e conserva la semantica dei NULL espliciti. Normalizza risultati SQL per righe, colonne o involucro `data`. Nel combinato `event_id: null` segnala che l’UPDATE non ha aggiornato righe. Un formato anomalo, un GET incoerente o un timeout con GET coerente richiedono riconciliazione con input preservato. Nessun reinvio automatico. Il reset e il feedback seguono il successo riscontrato. SQLSTATE 55P03, 23514 e 23503 corrispondono rispettivamente a contesa advisory, violazione di guardia e FK. Il codice non garantisce idempotenza globale né rileva ogni modifica concorrente al solo contenuto. [Query e configurazioni](LOGOS_RETOOL_RUNTIME_REAL.md#sql-t2-retool)

> **Lettura delle revisioni precedenti.** Fino a «Revisione storica Q2» le configurazioni, i test e gli esempi di parser, Sintesi e salvataggio anteriori a M06 descrivono le rispettive revisioni. I riferimenti a “corrente” e “attivo” in quelle fotografie valgono alla data della prova. Per queste funzioni seguire il [contratto M06](#conferma-m06) e i raccordi M06 indicati nel testo.

### Sorgente confirm_event R02

**Storico T2.** Corpo R02 verificato all’epoca nell’editor e sostituito in T3 dal [sorgente corrente](#sorgente-corrente-di-confirm_event). Gli export 58 e 60 coincidono e documentano la base post-R02 anteriore a T3.

#### Coordinatore JavaScript

Membro `postimage/confirm_event.js`, 26540 byte, SHA-256 `569abcf44b36ebb263a20102a2c76b4116c8d4155dfd10f4aedbb7c0f722cfde` (senza terminatore finale). EOL di visualizzazione secondo il Markdown.

```js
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
if (window.__logosEventConfirmPending) return;
window.__logosEventConfirmPending = true;
try {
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
const fingerprint = () => JSON.stringify([
  String(window.__logosAnalysisEpoch || 0),String(window.__logosConsentEpoch || 0),
  input_home.value,input_raw.value,ui_state.value?.view,
  edit_mode.data === true,edit_mode.data === true ? editing_event.data : null,
  select_project.value || null,select_entity.value || null,select1.value || "Evento",
  select_inline_inactive_project.value || null,select_inline_inactive_entity.value || null,
  t2Draft()?.mode || "keep",t2Draft()?.selectedId || null,t2Draft()?.loading === true
]);
if (!liveSnapshotValid() ||
    snapshot.id !== window.__logosAnalysisCurrentRequest ||
    analysis?.analysis?.id !== snapshot.id || !analysis?.readiness?.canConfirm ||
    analysis.associationContext !== JSON.stringify([snapshot.id,select_project.value || null,select_entity.value || null,
      String(select1.value || "Evento"),edit_mode.data === true,edit_mode.data === true ? editing_event.data : null])) {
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
const parsed = snapshot.parsed;

const payload = {
  raw_input: input_raw.value,
  type: select1.value || "Evento",
  amount: parsed.amount,
  unit: parsed.unit,
  event_date: parsed.event_date,
  project_id: finalAssociationId("project"),
  entity_id: finalAssociationId("entity")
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

const sameOrdinaryContent = Boolean(wasEditMode && originalEvent &&
  sameText && sameType && sameProject && sameEntity);
const isSamePayload = sameOrdinaryContent && !correlationChanged;

if (isSamePayload) {
  // reset edit mode senza salvare
  if (!await consumeConsent()) return;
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
  { layer:"project", label: "Progetto", id: payload.project_id || (consent && association.project.requiresDecision ? association.project.candidateId : null), unchanged: wasEditMode && sameProject && !verifiesInactiveCandidate("project"), query: projects_list },
  { layer:"entity", label: "Entità", id: payload.entity_id || (consent && association.entity.requiresDecision ? association.entity.candidateId : null), unchanged: wasEditMode && sameEntity && !verifiesInactiveCandidate("entity"), query: entities_list }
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
    (select1.value || "Evento") !== payload.type ||
    fingerprint() !== initialFingerprint ||
    !liveSnapshotValid() ||
    (consent && !consentIsCurrent())
  ) {
    warn("Dati evento cambiati", "Controlla i dati correnti e premi di nuovo Conferma.");
    return;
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
  const verifyContent = row => {
    for (const [key,value] of Object.entries(payload)) {
      if (value === undefined) continue;
      const normalize = key === "amount" ? normalizeNumberComparable : normalizeComparable;
      if (!Object.prototype.hasOwnProperty.call(row,key) || normalize(row[key]) !== normalize(value)) {
        throw new Error("Contenuto evento non riconciliato");
      }
    }
  };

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
    if (correlationMode === "new") {
      const rpcBody = {
        p_raw_input:payload.raw_input, p_type:payload.type, p_amount:payload.amount ?? null,
        p_unit:payload.unit ?? null, p_event_date:payload.event_date ?? null,
        p_project_id:payload.project_id ?? null, p_entity_id:payload.entity_id ?? null,
        ...(wasEditMode ? {p_existing_event_id:originalEvent.id,p_expected_reference_id:expectedReference} : {})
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
      verifyContent(savedEvent);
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
    } else if (wasEditMode && correlationChanged) {
      // Preserve the difference between absent fields and an explicitly requested NULL.
      if (Object.values(payload).some(value => value === undefined)) {
        warn("Modifica incompleta", "Rianalizza l’evento prima di confermare.");
        return;
      }
      const reply = await call(t2_patch_event, {
        confirm_event_id: originalEvent.id,
        t2_expected_reference_id: expectedReference,
        t2_body: { ...eventBody, reference_id: nextReference }
      });
      sqlWriteReturned = true;
      const { event_id } = sqlRow(reply, ["event_id"]);
      if (event_id === null) throw { t2Conflict: true };
      if (event_id !== originalEvent.id) throw new Error("ID aggiornato non riconciliato");
      const row = resultRow(await readSavedEvent(event_id));
      verifyEvent(row, event_id, nextReference, true);
      verifyContent(row);
      committedReference = row.reference_id;
    } else if (wasEditMode) {
      const row = resultRow(await call(update_event, {
        confirm_event_id: originalEvent.id, t2_body: eventBody
      }), true);
      verifyEvent(row, originalEvent.id, nextReference, false);
      verifyContent(row);
      committedReference = row.reference_id;
    } else {
      const body = {...eventBody,status:"NEW",payload:{},
        ...(correlationChanged ? {reference_id:nextReference} : {})};
      const row = resultRow(await call(insert_event,{t2_body:body}));
      verifyEvent(row,null,nextReference,true);
      verifyContent(row);
      committedReference = row.reference_id;
    }
  } catch (error) {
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
    warn("Evento salvato", "La vista è cambiata durante l’invio. Controlla il risultato nella lista eventi.");
    return;
  }
  if (correlationMode === "new") feedbackSummary.operation = "Nuova correlazione aperta";
  else if (correlationMode === "remove") feedbackSummary.operation = "Correlazione rimossa";
  else if (committedReference) feedbackSummary.operation =
    selectedOperation?.id === committedReference ? selectedOperation.label : "Operazione associata";
// Mantieni il lock anche durante il reset e la transizione al feedback.
// Il finally è posto a fine handler per coprire entrambe le fasi.

window.__logosAnalysisEpoch = (window.__logosAnalysisEpoch || 0)+1;
await analysis_revision.setValue(String(window.__logosAnalysisEpoch));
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
```


Fonti runtime dei campi:

**Preflight delle associazioni Project/Entity nel coordinatore T2 e T3.** confirm_event verifica le associazioni effettivamente da controllare (nuove/sostituite e candidati eccezionali, anche con scelta skip), tramite GET canonici. Le FK storiche invariate non diventano nuove associazioni. La risposta deve coincidere col catalogo congelato nello snapshot e contenere un solo UUID pertinente; lo stato atteso è INACTIVE per il candidato oggetto di decisione, ACTIVE per la nuova associazione ordinaria. Errori, duplicati o cambio di catalogo/Stato bloccano senza pulire l’input.

Il lock window.__logosEventConfirmPending è acquisito prima del primo await e del no-op; finally lo rilascia dopo la gestione prevista. Prima della scrittura si ricontrollano snapshot/fingerprint/contesto e, se presente, il consenso consume-once. Esiste un solo builder e al più una mutazione. Il riscontro usa l’UUID già catturato o restituito dalla scrittura. Input e snapshot si conservano se l’esito richiede riconciliazione.

**Confine transazionale invariato:** GET e scrittura sono richieste separate. Apertura con ancora e UPDATE combinato hanno un proprio confine transazionale SQL. Le prove N21 T07/T08 sono storiche e non dimostrano atomicità, multi-tab o idempotenza generale. Il lock non copre un timer dopo la sua schedulazione. Le protezioni DB lifecycle/referenziali hanno un ruolo distinto.

Il coordinatore verifica richiesta, revisione, testo, tipo selezionato e readiness di `input_analysis_result.value.m06`. Da questo risultato prende raw_input, type, amount, unit ed event_date. Le FK derivano da `finalAssociationId` dopo le decisioni contestuali. [Instradamento M06](04_LOGOS_Retool_Architecture.md#instradamento-m06)
- raw_input → input_raw.value

Project/entity creation:

- insert_project scrive nella tabella projects
- insert_entity scrive nella tabella entities
- entrambe le azioni avvengono solo su conferma utente
- possono essere invocate da suggestion inline oppure da command intent
- nessuna delle due azioni crea automaticamente un evento
- nessun comando puro crea automaticamente un record in events
- Nessun cambio di visibilità UI crea o modifica un record in events.

------------------------------------------------
INTEGRAZIONE CON PROCESSING
------------------------------------------------

Lista eventi NEW:

events_new

---

Query:

events?select=*,t3_amount_exact:amount::text&status=eq.NEW&order=updated_at.desc.nullslast,created_at.desc

---

Azioni:

NEW → WRITTEN con Approva sulla scheda esaminata
NEW → ERROR con Scarta definitivamente
NEW → NEW (EDIT con modifica reale)  
NEW → NEW (ANNULLA EDIT)  
NEW → NEW (EDIT NO-OP)  
CREATE INPUT → HOME (nessun evento creato) 
COMMAND INPUT → HOME / EVENTS LIST (nessun evento creato)
UI VISIBILITY CHANGE → nessun evento creato / nessun evento modificato
EDIT INPUT COMMAND-LIKE → nessun update_event / nessuna creazione project/entity

---

Per Approva e Scarta, `m10_flow` confronta l’importo testuale della lista con lo snapshot. Un esito incerto richiede **Verifica esito** prima di una nuova decisione. [Flusso Classic](04_LOGOS_Retool_Architecture.md#eventi-m10)

Dopo un salvataggio riuscito, `confirm_event` completa il riscontro previsto per il ramo prima di azzerare il form, mostrare il feedback e aggiornare `events_new`. L’apertura da un NEW e le modifiche di correlazione mantengono il ritorno alla lista. La nuova acquisizione torna a Home.

Dopo insert reale:

- feedback temporaneo 1800 ms
- ritorno Home

Dopo update reale:

- feedback temporaneo 1800 ms
- ritorno Lista eventi

Dopo no-op edit:

- nessun feedback
- ritorno immediato Lista eventi

Dopo command create project:

- insert_project
- feedback project_created
- ritorno Home
- nessun evento NEW

Dopo command create entity:

- insert_entity
- feedback entity_created
- ritorno Home
- nessun evento NEW

Dopo command “modifica evento”:

- routing Lista eventi
- nessun update_event
- nessun evento modificato

Dopo command riconosciuto durante edit mode:

- resta in edit mode
- nessun update_event
- nessun project/entity creato
- updated_at invariato
- notifica warning

Dopo cambio ui_visibility_mode / input_analysis_result / ui_visibility_state:

- nessun insert_event
- nessun update_event
- nessun cambio status
- nessun updated_at aggiornato

Ordine corretto:

savePromise  
→ await savePromise  
→ await events_new.trigger()  

---

Problema risolto:

Prima:

- update_event aggiornava correttamente il DB
- events_new veniva aggiornato troppo presto
- la lista mostrava temporaneamente il dato vecchio
- refresh pagina mostrava il dato corretto

Dopo:

- lista aggiornata subito dopo update
- nessun refresh pagina necessario

---

Lista eventi dopo UX Cleanup:

La lista eventi NEW supporta ora:

- ricerca/filtro client-side
- label creato/modificato
- marcatore leggero per eventi modificati

La ricerca non modifica il lifecycle.

La label creato/modificato è UX di processing:

- non viene persistita
- non cambia status
- non valida evento
- non modifica DB

Regole label:

- evento mai modificato → creato
- evento modificato realmente → modificato
- edit annullato → resta creato/modificato come prima
- edit senza modifiche reali → resta creato/modificato come prima

Dopo Linting / State Helper Cleanup:

- nei flussi T2 e T3 `confirm_event` resetta gli helper edit dopo un salvataggio riconciliato con contesto ancora corrente
- annulla edit resetta edit_mode / editing_event senza update_event
- edit no-op resetta edit_mode / editing_event senza update_event
- nessuno di questi reset modifica direttamente il lifecycle dell’evento

Dopo UX Mobile Coherence Pass:

- lista eventi rifinita graficamente
- navigation dock visibile in alto
- search bar mobile rifinita
- pulsanti OK / No / Modifica rifiniti

------------------------------------------------
LIMITI ATTUALI
------------------------------------------------

- editing limitato a eventi NEW
- correzioni dei WRITTEN solo tramite revisioni M10, senza edit diretto
- nessuna correzione post-ERROR
- nessun tracking storico delle modifiche NEW
- no-op edit guard evita update non necessari ma non crea storico revisioni
- nessuna revisione batch
- versionamento M10 limitato ai fatti definitivi ammessi
- update distruttivo su evento NEW solo quando avviene modifica reale
- dati storici non retro-normalizzati
- giorni/settimane non convertiti automaticamente
- type classification avanzata non implementata
- amount firmato non implementato
- direction field non implementato
- match engine avanzato separato non implementato
- alias system non implementato
- fuzzy matching non implementato
- gerarchie stabili Project/Entity attuate in M05/T1. Le partecipazioni sono attive in T3. La genealogia a più genitori resta fuori dal perimetro.
- deduplicazione project/entity non implementata
- creazione guidata project/entity implementata a primo livello controllato
- suggestion create vs edit consistency da verificare
- project creation override con match generico non implementato
- preview ancora layer ibrido
- output/KPI non attivi
- Dashboard non implementata
- Azioni rapide non operative
- Cambia / Scegli nella Sintesi non cliccabili
- feedback_summary non persistente
- feedback_mode non persistente
- command intent implementato solo a primo livello controllato
- command intent avanzato non implementato
- input analysis model unico non implementato
- input_analysis_result implementato come layer compositivo read-only e fonte UI controllata per gli Hidden principali del flow input
- input_analysis_result non è Input Analysis Model completo
- ui_visibility_state resta residuo tecnico deprecabile / rollback
- ui_visibility_mode implementato solo come latch UI
- UI Readiness / input_analysis_result non sono Input Analysis Model completo
- “modifica”, “correggi”, “cambia” riconosciuti come guide generiche non operative
- nessun alias system globale implementato
- fuzzy / typo command recognition non implementati
- “modifica progetto” non gestito come command strutturale
- residuo UX accettato: in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili anche quando l’input è un command riconosciuto
- il residuo UX non modifica lifecycle perché update_event e creazioni improprie sono bloccati
- micro-flash feedback project/entity ancora presente come residuo UI non lifecycle
- linting Retool azzerati dopo Linting / Retool Query Safety Pass
- cleanup obsolete UI guards / query reduction non ancora eseguito
- navigation dock non rappresenta stato evento

------------------------------------------------
PROBLEMA STRUTTURALE
------------------------------------------------

La modifica di una bozza NEW non conserva lo storico delle versioni precedenti.

Conseguenze:

- t3_save_event aggiorna il contenuto del NEW dopo il confronto con la preimage
- updated_at mostra ultima modifica
- updated_at non cambia su Annulla
- updated_at non cambia su edit confermato senza modifiche reali
- raw_input mostra ultima versione
- nessun audit generale delle revisioni della bozza
- non esiste event_version
- per i WRITTEN lo storico separato segue [M10](#rettifiche-m10)

---

NEW contiene eventi:

- non validati
- non necessariamente completi
- potenzialmente ambigui
- parzialmente normalizzati

---

WRITTEN:

- attesta la registrazione. Da solo non dimostra l’efficacia attuale né identifica l’operatore
- non garantisce qualità dati assoluta
- non garantisce normalizzazione avanzata
- non garantisce classificazione corretta

------------------------------------------------
ESTENSIONE FUTURA NON ATTIVA
------------------------------------------------

STATI POSSIBILI:

DRAFT

- evento incompleto

---

TO_REVIEW

- evento ambiguo

---

NORMALIZED

- evento pulito

---

LINKED

- relazioni corrette

---

ARCHIVED

- evento consolidato

---

REVISIONED

- evento con storico modifiche

------------------------------------------------
LIFECYCLE FUTURO MODELLO
------------------------------------------------

INPUT  
↓  
DRAFT  
↓  
TO_REVIEW  
↓  
WRITTEN  
↓  
NORMALIZED  
↓  
LINKED  
↓  
ARCHIVED  

---

Con storico revisioni:

NEW  
↓  
EDIT  
↓  
REVISIONED  
↓  
WRITTEN  

---

Nota:

Il modello a stati aggiuntivi qui ipotizzato resta inattivo. Le [revisioni M10](#rettifiche-m10) sono già operative nella Draft con i tre stati originari.

------------------------------------------------
INTERAZIONE CON ALTRI LAYER
------------------------------------------------

INPUT SYSTEM

→ genera eventi NEW  
→ consente modifica eventi NEW
→ consente annulla modifica senza update_event
→ impedisce update_event su edit senza modifiche reali 
→ usa helper edit_mode / editing_event senza additionalScope { value }
→ azzera editing_event al termine del flow edit
→ produce ui_state.parsed  
→ propone creazione project/entity controllata
→ non salva evento automaticamente dopo creazione project/entity
→ gestisce feedback_summary temporaneo
→ gestisce routing post-save contestuale
→ gestisce cancel create/edit contestuale
→ gestisce command_intent_state
→ intercetta comandi puri prima del save flow evento
→ gestisce feedback_mode per project/entity da command
→ non crea eventi da comandi puri
→ gestisce ui_visibility_mode
→ usa input_analysis_result come fonte UI controllata per gli Hidden principali del flow input
→ mantiene ui_visibility_state come residuo tecnico deprecabile / rollback
→ mostra text_edit_mode_notice durante edit mode
→ mostra notice contestuale quando rileva command in edit mode
→ blocca update_event da command riconosciuti durante edit mode
→ gestisce modifica / correggi / cambia come guide generiche non operative
→ mostra text_edit_mode_notice contestuale se viene rilevato un command durante edit mode
→ delega la conferma a `confirm_event`, che arresta ogni scrittura se rileva un comando fresco coerente con lo snapshot in edit
→ tratta modifica / correggi / cambia come guide generiche non operative
→ non modifica lifecycle tramite UI Readiness / input_analysis_result

---

NORMALIZATION BASE

→ normalizza amount/unit  
→ non valida evento  
→ non cambia lifecycle  

---

MATCH ENGINE

→ migliora suggerimenti  
→ alimenta select_project/select_entity  
→ blocca conferma in caso di ambiguità non risolta  
→ non cambia stato  
→ non valida evento   

---

PREVIEW

→ visualizza interpretazione  
→ non salva  
→ non valida  
→ visibilità governata da input_analysis_result.readiness.canShowEventPreview

---

COMMAND INTENT

→ distingue comando puro da evento ordinario  
→ non cambia stato evento  
→ non valida evento  
→ non crea eventi  
→ può creare project/entity solo tramite conferma utente  
→ può guidare alla lista eventi senza modificare dati  
→ non sostituisce edit flow reale  
→ non sostituisce matching  
→ non sostituisce suggestion  
→ gestisce modifica / correggi / cambia come guide non operative
→ non aggiorna eventi durante edit mode
→ non crea project/entity durante edit mode

---

UI READINESS / INPUT ANALYSIS RESULT

→ distingue visivamente empty / event / command tramite ui_visibility_mode
→ governa gli Hidden principali del flow input tramite input_analysis_result
→ mantiene ui_visibility_state come residuo tecnico deprecabile / rollback
→ non cambia stato evento
→ non valida evento
→ non crea eventi
→ non modifica eventi
→ non costruisce payload
→ non sostituisce command_intent_state
→ non sostituisce parser/matching/suggestion
→ non sostituisce Input Analysis Model completo

---

DATABASE

→ memorizza eventi, decisioni, versioni e collegamenti fra fonte e rimborsi
→ non viene aggiornato dal reset degli helper edit_mode / editing_event
→ non interpreta  
→ non salva feedback_summary
→ non conosce navigation dock
→ non conosce routing UI post-save
→ non conosce command_intent_state
→ non conosce ui_visibility_state
→ non conosce ui_visibility_mode
→ non conosce feedback_mode
→ non intercetta comandi
→ non governa visibilità UI
→ non crea eventi da comandi puri

---

ENGINE FUTURO

→ match engine avanzato  
→ alias / fuzzy / ranking controllato  
→ economic direction advanced  
→ data structure / entity relations  
→ migliora confrontabilità dati   

---

OUTPUT FUTURO

→ usa la lettura efficace dei WRITTEN ed esclude annullati, scarti e fixture
→ richiede normalizzazione sufficiente  

---

UX MOBILE COHERENCE PASS

→ migliora Home, Input, Events list e Feedback
→ migliora navigazione senza modificare lifecycle eventi
→ introduce navigation dock contestuale
→ introduce feedback temporaneo con routing post-save
→ consolida font-size 16px input/select mobile Safari
→ non modifica stati evento
→ non modifica DB

------------------------------------------------
OBIETTIVO LIFECYCLE
------------------------------------------------

Trasformare eventi:

da input grezzo  
a dato affidabile  

---

Senza bloccare l’utente.

---

Strategia:

1. salvare velocemente
1A. proporre creazione project/entity solo quando utile e controllata
1B. non salvare automaticamente eventi dopo creazione project/entity
1C. non salvare comandi puri come eventi
1D. guidare comandi strutturali verso azioni controllate separate
1E. coordinare visibilità input tramite input_analysis_result senza trasformarla in lifecycle evento
1F. mantenere edit mode prevalente su Command 
1G. impedire che alias generici di modifica vengano salvati come eventi
1H. impedire che command riconosciuti durante edit mode diventino update_event
1I. impedire che command create project/entity creino record strutturali mentre edit mode è attivo
2. correggere in NEW
2A. evitare aggiornamenti inutili se l’edit non cambia il dato
2B. permettere uscita sicura dall’edit senza salvare
2C. chiudere in modo pulito edit_mode / editing_event al termine del flow edit
2D. usare feedback breve e routing contestuale per non bloccare il flusso utente
3. normalizzare progressivamente
4. validare manualmente
5. usare per output solo quando sufficientemente affidabile

------------------------------------------------
VINCOLI OPERATIVI
------------------------------------------------

- non modificare struttura stati senza nodo dedicato
- non introdurre stati inutili
- mantenere semplicità
- non sovrascrivere le righe terminali. Per correggere i WRITTEN seguire [M10](#rettifiche-m10)
- mantenere separate le revisioni M10 dallo storico generale delle bozze, che non è implementato
- non usare dati non affidabili per KPI evoluti
- non confondere normalization base con validazione
- non confondere command intent con lifecycle evento
- non creare eventi da comandi puri
- non aprire edit flow automatico da “modifica evento”
- non usare feedback project/entity come stato evento
- non usare ui_visibility_mode come stato evento
- non usare input_analysis_result come stato evento
- non usare ui_visibility_state come stato evento
- non confondere visibility/readiness UI con transizione lifecycle
- non aprire Command Intent durante edit mode
- arrestare tutti i rami di salvataggio evento se in edit l’input è un comando fresco e coerente con lo snapshot
- non creare project/entity da command durante edit mode
- non salvare modifica / correggi / cambia come eventi
- non correggere il residuo UX command/edit tramite input_analysis_result o Hidden multipli fuori nodo dedicato
- non trasformare UI Readiness in Input Analysis Model completo senza nodo dedicato

------------------------------------------------
NOTE STRATEGICHE
------------------------------------------------

Il lifecycle attuale è:

✔ semplice  
✔ stabile  
✔ coerente con append-only controllato  
✔ compatibile con uso reale  
✔ migliorato da editing NEW  
✔ migliorato da normalization base  
✔ migliorato da duration normalization base  
✔ migliorato da type classification base  
✔ migliorato da match engine unification first controlled level  
✔ migliorato da UX / Cleanup Micro-Batch Post Match Engine
✔ edit mode ora supporta Annulla
✔ edit senza modifiche reali non aggiorna updated_at
✔ lista eventi distingue creato/modificato in modo più coerente
✔ linting / state helper cleanup completato
✔ edit_mode / editing_event non usano più additionalScope { value }
✔ editing_event viene azzerato anche dopo update reale completato
✔ Project / Entity Create Suggestion First Controlled Level completato
✔ creazione project/entity inline controllata
✔ evento non salvato automaticamente dopo creazione project/entity
✔ UX Mobile Coherence Pass completato
✔ feedback temporaneo stabilizzato
✔ routing post-save contestuale
✔ insert → feedback → Home
✔ update → feedback → Lista eventi
✔ no-op edit → Lista eventi senza feedback
✔ cancel create/input → Home
✔ cancel edit → Lista eventi
✔ navigation dock introdotta come UI contestuale
✔ font-size 16px input/select mobile Safari validato
✔ Command Intent — Create Project / Entity completato
✔ command_intent_state introdotto come helper separato
✔ comandi puri esclusi dal lifecycle evento
✔ crea progetto / crea entità non generano eventi NEW
✔ project/entity da command creati solo previa conferma utente
✔ feedback project_created / entity_created introdotto
✔ “modifica evento” da command gestito come guida non operativa
✔ evento ordinario non regressivo dopo Command Intent validato
✔ edit flow non regressivo dopo Command Intent validato
✔ UI Readiness / Visibility Aggregator First Controlled Level completato
✔ Input Analysis Result / Single Interpretation Layer Base introdotto come layer compositivo read-only
✔ Input Analysis Result — Controlled UI Consumption Pass completato
✔ Input Analysis Result — Visibility Migration Completion completato
✔ ui_visibility_mode introdotto come latch UI empty / event / command
✔ input_analysis_result consolidato come fonte UI controllata per gli Hidden principali del flow input
✔ ui_visibility_state riclassificato come residuo tecnico deprecabile / rollback
✔ input_analysis_result non legge più ui_visibility_state
✔ UI Readiness / input_analysis_result non introducono nuovi stati evento
✔ UI Readiness / input_analysis_result non modificano NEW / WRITTEN / ERROR
✔ container vuoto durante digitazione risolto
✔ flash input flow ridotto
✔ bottom bar flash risolto
✔ edit mode chiarito tramite text_edit_mode_notice
✔ edit mode prevale su Command Intent
✔ durante edit mode scrivere “crea” non apre Command Intent
✔ Input Context Consistency — Edit / Suggestion / Command Boundary completato
✔ modifica / correggi / cambia riconosciuti come guide generiche non operative
✔ create flow protetto da eventi impropri su alias generici
✔ edit flow protetto da update_event impropri su command riconosciuti
✔ command create project/entity durante edit mode bloccati funzionalmente
✔ text_edit_mode_notice contestuale su command rilevato in edit mode
✔ input_analysis_result rollbackato alla base stabile
✔ button_input_confirm.Disabled invariato
✔ payload invariato
✔ insert_event / update_event invariati
✔ test obbligatori 1–16 superati dopo UI Readiness

---

Ma:

⚠ scalabilità delle revisioni M10 non qualificata
⚠ non controlla qualità dato in modo assoluto  
⚠ editing introduce violazione controllata del modello append-only  
⚠ accettata per migliorare qualità dati prima della validazione  
⚠ nessuno storico generale degli edit NEW
✔ distingue Spesa/Incasso/Tempo/Evento a livello base  
✔ normalizza durate certe ore/minuti  
⚠ non gestisce direzione economica avanzata  
⚠ non normalizza giorni/settimane  
⚠ suggestion create vs edit consistency da verificare
⚠ project creation override con match generico non implementato
⚠ Azioni rapide non operative
⚠ Dashboard non implementata
⚠ Command Intent è solo primo livello controllato
⚠ command intent avanzato non implementato
⚠ input analysis model unico non implementato
⚠ input_analysis_result è layer compositivo read-only e non Input Analysis Model completo
⚠ ui_visibility_state resta residuo tecnico deprecabile / rollback
✔ “modifica” generico riconosciuto come guida non operativa insieme a “correggi” e “cambia”
⚠ residuo UX: in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili quando l’input è command riconosciuto
⚠ micro-flash feedback project/entity residuo UI non lifecycle
✔ linting Retool azzerati dopo Linting / Retool Query Safety Pass

---

Evoluzione necessaria:

solo dopo stabilizzazione:

1. input reliability ✔  
2. matching base ✔  
3. label quality ✔  
4. input stabilization ✔  
5. normalization layer base ✔  
6. preview alignment ✔  
7. duration normalization ✔  
8. type classification ✔  
9. match engine unification first controlled level ✔  
10. UX / cleanup post match engine ✔  
11. linting / state helper cleanup ✔  
12. Project / Entity Create Suggestion First Controlled Level ✔
13. UX Mobile Coherence Pass ✔
14. Command Intent — Create Project / Entity ✔
15. UI Readiness / Visibility Aggregator ✔
16. Preview Analysis State / Input Analysis Result First Controlled Layers ✔
17. Input Analysis Result — Visibility Migration Completion ✔
18. Linting / Retool Query Safety Pass ✔
19. Input Context Consistency — Edit / Suggestion / Command Boundary ✔
20. preview / hint consolidation
21. input analysis model completo / single interpretation layer avanzato
22. data structure / project-entity evolution
23. economic direction advanced
24. output / dashboard base

------------------------------------------------
## Revisione storica Q2

Q2 ha consolidato il coordinatore e le transizioni dell’epoca. Il Click N21/B2-R01 e il sorgente T2 R02 conservano il proprio perimetro storico. Per la Draft vale il [coordinatore dell’export 63](#sorgente-corrente-di-confirm_event). Si applicano i [rami di salvataggio](#rami-di-salvataggio-t2) con precedenza del delta T3 e le protezioni DB sulle coppie. Le voci di changelog conservano data e perimetro.

v14 — 2026-10-27 — Riconciliazione documentale post-hardening 07/08: protezioni, provenienza e limiti delle prove; nessuna modifica applicativa. Lo storico precedente segue integralmente.

## Q2 — sorgenti finali di competenza

Archivio Q2 precedente alla [conferma M06](#conferma-m06).

Trascrizioni integrali dai file effettivi, non candidate storiche o nuovo codice. Gli hash si riferiscono ai file sorgente UTF-8/LF nel pacchetto di review: per estrarli dal Markdown CRLF normalizzare soltanto EOL del contenitore. Non eliminare spazi iniziali/finali del codice. Provenienza dettagliata nel registro Runtime e nel manifest del lotto. Le descrizioni storiche precedenti non sostituiscono queste proprietà finali.

### q2-source-confirm-event-query

`confirm_event.template.query` — sorgente integrale storica Q2, per provenienza. SHA-256 UTF-8/LF `6eb54d94d83e8fb2c390a7d97e62a246a8eeceb27b0cea656e6f3ba49dc40e8a`, 16468 byte.

```js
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
if (window.__logosEventConfirmPending) return;
window.__logosEventConfirmPending = true;
try {
const warnFresh = () => utils.showNotification({title:"Analisi da aggiornare",description:"Modifica il testo o riapri Home per aggiornare l’analisi, poi premi Conferma.",notificationType:"warning"});
const snapshot = ui_state.value?.analysis;
const analysis = input_analysis_result.value;
const liveSnapshotValid = () => Boolean(snapshot && snapshot.status === "complete" &&
  snapshot.id === ui_state.value?.analysis?.id && snapshot.id === window.__logosAnalysisCurrentRequest &&
  snapshot.revision === String(window.__logosAnalysisEpoch || 0) && snapshot.revision === analysis_revision.value &&
  snapshot.raw === input_home.value && snapshot.raw === input_raw.value && snapshot.raw.trim() &&
  snapshot.context === JSON.stringify([String(ui_state.value?.view || "home"),edit_mode.data === true,
    edit_mode.data === true ? editing_event.data || null : null]) &&
  snapshot.catalogue === JSON.stringify([projects_list.data || [],entities_list.data || []]));
const fingerprint = () => JSON.stringify([
  String(window.__logosAnalysisEpoch || 0),String(window.__logosConsentEpoch || 0),
  input_home.value,input_raw.value,ui_state.value?.view,
  edit_mode.data === true,edit_mode.data === true ? editing_event.data : null,
  select_project.value || null,select_entity.value || null,select1.value || "Evento",
  select_inline_inactive_project.value || null,select_inline_inactive_entity.value || null
]);
if (!liveSnapshotValid() ||
    snapshot.id !== window.__logosAnalysisCurrentRequest ||
    analysis?.analysis?.id !== snapshot.id || !analysis?.readiness?.canConfirm ||
    analysis.associationContext !== JSON.stringify([snapshot.id,select_project.value || null,select_entity.value || null,
      String(select1.value || "Evento"),edit_mode.data === true,edit_mode.data === true ? editing_event.data : null])) {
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
const parsed = snapshot.parsed;

const payload = {
  raw_input: input_raw.value,
  type: select1.value || "Evento",
  amount: parsed.amount,
  unit: parsed.unit,
  event_date: parsed.event_date,
  project_id: finalAssociationId("project"),
  entity_id: finalAssociationId("entity")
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
  if (!await consumeConsent()) return;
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
  { layer:"project", label: "Progetto", id: payload.project_id || (consent && association.project.requiresDecision ? association.project.candidateId : null), unchanged: wasEditMode && sameProject && !verifiesInactiveCandidate("project"), query: projects_list },
  { layer:"entity", label: "Entità", id: payload.entity_id || (consent && association.entity.requiresDecision ? association.entity.candidateId : null), unchanged: wasEditMode && sameEntity && !verifiesInactiveCandidate("entity"), query: entities_list }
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
    (select1.value || "Evento") !== payload.type ||
    fingerprint() !== initialFingerprint ||
    !liveSnapshotValid() ||
    (consent && !consentIsCurrent())
  ) {
    warn("Dati evento cambiati", "Controlla i dati correnti e premi di nuovo Conferma.");
    return;
  }

  // Consume once, immediately before the only persistence branch.
  if (consent) {
    if (!await consumeConsent()) return;
    if (fingerprint() !== initialFingerprint || !liveSnapshotValid()) {warnFresh();return;}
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

window.__logosAnalysisEpoch = (window.__logosAnalysisEpoch || 0)+1;
await analysis_revision.setValue(String(window.__logosAnalysisEpoch));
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
```

### q2-source-edit-mode-query

`edit_mode.template.query` — sorgente integrale. SHA-256 UTF-8/LF `eb5078e00cff573b73d40e722e87a0905ec3c1aa4a83f2b9af2232c0b3363faa`, 196 byte.

```js
const key = "__logos_edit_mode_value";

if (!Object.prototype.hasOwnProperty.call(window, key)) {
  return false;
}

const nextValue = window[key];

delete window[key];

return Boolean(nextValue);
```

### q2-source-editing-event-query

`editing_event.template.query` — sorgente integrale. SHA-256 UTF-8/LF `fe7c00c9ea31e2c69adfd17e5bf2e839bce30d38d941fcbf0230422377d5bd34`, 198 byte.

```js
const key = "__logos_editing_event_value";

if (!Object.prototype.hasOwnProperty.call(window, key)) {
  return null;
}

const nextValue = window[key];

delete window[key];

return nextValue ?? null;
```

### Q2 — stato di consenso e endpoint persistenti

Fotografia integrale da Logos (47).json, invariata dal solo Delete Q2. I modelli REST di scrittura qui sotto sono storici. Le [configurazioni REST T2](LOGOS_RETOOL_RUNTIME_REAL.md#rest-t2-retool) restano valide per il percorso ordinario. La scelta del ramo segue il [coordinatore T3](#sorgente-corrente-di-confirm_event).

```json
{
  "event_confirmation": {
    "id": "event_confirmation",
    "uuid": null,
    "_comment": null,
    "type": "state",
    "subtype": "State",
    "namespace": null,
    "resourceName": null,
    "resourceDisplayName": null,
    "template": {
      "value": "null"
    },
    "style": null,
    "position2": null,
    "mobilePosition2": null,
    "mobileAppPosition": null,
    "tabIndex": null,
    "container": "",
    "createdAt": "~m1794951823842",
    "updatedAt": "~m1794951842460",
    "folder": "",
    "presetName": null,
    "screen": "page1",
    "boxId": null,
    "subBoxIds": null
  },
  "insert_event": {
    "id": "insert_event",
    "uuid": null,
    "_comment": null,
    "type": "datasource",
    "subtype": "RESTQuery",
    "namespace": null,
    "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
    "resourceDisplayName": "supabase_api_secure_test",
    "template": {
      "queryRefreshTime": "",
      "paginationLimit": "",
      "allowedGroupIds": [],
      "openAPIRequestBody": "",
      "streamResponse": false,
      "body": "{{ JSON.stringify({\n  raw_input: raw_input,\n  type: type,\n  amount: amount,\n  unit: unit,\n  event_date: event_date,\n  project_id: project_id,\n  entity_id: entity_id,\n  status: \"NEW\",\n  updated_at: new Date().toISOString(),\n  payload: {}\n}) }}",
      "lastReceivedFromResourceAt": null,
      "isFunction": false,
      "functionParameters": null,
      "queryDisabledMessage": "",
      "servedFromCache": false,
      "openAPIResolvedSpec": "",
      "offlineUserQueryInputs": "",
      "functionDescription": null,
      "successMessage": "",
      "queryDisabled": "",
      "playgroundQuerySaveId": "latest",
      "workflowParams": null,
      "resourceNameOverride": "",
      "runWhenModelUpdates": false,
      "paginationPaginationField": "",
      "workflowRunExecutionType": "sync",
      "headers": "[]",
      "showFailureToaster": true,
      "paginationEnabled": false,
      "query": "events",
      "playgroundQueryUuid": "",
      "playgroundQueryId": null,
      "error": null,
      "workflowRunBodyType": "raw",
      "privateParams": [],
      "queryRunOnSelectorUpdate": false,
      "runWhenPageLoadsDelay": "",
      "data": null,
      "importedQueryInputs": {},
      "_additionalScope": [],
      "isImported": false,
      "showSuccessToaster": true,
      "cacheKeyTtl": "",
      "requestSentTimestamp": null,
      "cookies": "",
      "metadata": null,
      "queryRunTime": null,
      "changesetObject": "",
      "offlineOptimisticResponse": null,
      "errorTransformer": "return data.error",
      "finished": null,
      "confirmationMessage": null,
      "isFetching": false,
      "changeset": "",
      "openAPIOperationId": "",
      "rawData": null,
      "queryTriggerDelay": "0",
      "resourceTypeOverride": "",
      "watchedParams": [],
      "enableErrorTransformer": false,
      "showLatestVersionUpdatedWarning": false,
      "paginationDataField": "",
      "timestamp": 0,
      "openAPIParams": "{}",
      "importedQueryDefaults": {},
      "enableTransformer": false,
      "showUpdateSetValueDynamicallyToggle": true,
      "version": 2,
      "overrideOrgCacheForUserCache": false,
      "runWhenPageLoads": false,
      "transformer": "return data",
      "events": [],
      "isMultiplayerEdited": false,
      "queryTimeout": "10000",
      "workflowId": null,
      "requireConfirmation": false,
      "type": "POST",
      "queryFailureConditions": "",
      "forceResponseBase64": false,
      "changesetIsObject": false,
      "enableCaching": false,
      "allowedGroups": [],
      "bodyType": "raw",
      "offlineQueryType": "None",
      "queryThrottleTime": "750",
      "updateSetValueDynamically": false,
      "notificationDuration": ""
    },
    "style": null,
    "position2": null,
    "mobilePosition2": null,
    "mobileAppPosition": null,
    "tabIndex": null,
    "container": "",
    "createdAt": "~m1774639028174",
    "updatedAt": "~m1793133328883",
    "folder": "",
    "presetName": null,
    "screen": "page1",
    "boxId": null,
    "subBoxIds": null
  },
  "update_event": {
    "id": "update_event",
    "uuid": null,
    "_comment": null,
    "type": "datasource",
    "subtype": "RESTQuery",
    "namespace": null,
    "resourceName": "8630d849-f250-4840-a005-47810223f6ea",
    "resourceDisplayName": "supabase_api_secure_test",
    "template": {
      "queryRefreshTime": "",
      "paginationLimit": "",
      "allowedGroupIds": [],
      "openAPIRequestBody": "",
      "streamResponse": false,
      "body": "{{ JSON.stringify({\n  raw_input: raw_input,\n  type: type,\n  amount: amount,\n  unit: unit,\n  event_date: event_date,\n  project_id: project_id,\n  entity_id: entity_id,\n  updated_at: new Date().toISOString()\n}) }}",
      "lastReceivedFromResourceAt": null,
      "isFunction": false,
      "functionParameters": null,
      "queryDisabledMessage": "",
      "servedFromCache": false,
      "openAPIResolvedSpec": "",
      "offlineUserQueryInputs": "",
      "functionDescription": null,
      "successMessage": "",
      "queryDisabled": "",
      "playgroundQuerySaveId": "latest",
      "workflowParams": null,
      "resourceNameOverride": "",
      "runWhenModelUpdates": false,
      "paginationPaginationField": "",
      "workflowRunExecutionType": "sync",
      "headers": "[]",
      "showFailureToaster": true,
      "paginationEnabled": false,
      "query": "events?id=eq.{{ confirm_event_id }}",
      "playgroundQueryUuid": "",
      "playgroundQueryId": null,
      "error": null,
      "workflowRunBodyType": "raw",
      "privateParams": [],
      "queryRunOnSelectorUpdate": false,
      "runWhenPageLoadsDelay": "",
      "data": null,
      "importedQueryInputs": {},
      "_additionalScope": [],
      "isImported": false,
      "showSuccessToaster": true,
      "cacheKeyTtl": "",
      "requestSentTimestamp": null,
      "cookies": "",
      "metadata": null,
      "queryRunTime": null,
      "changesetObject": "",
      "offlineOptimisticResponse": null,
      "errorTransformer": "return data.error",
      "finished": null,
      "confirmationMessage": null,
      "isFetching": false,
      "changeset": "",
      "openAPIOperationId": "",
      "rawData": null,
      "queryTriggerDelay": "0",
      "resourceTypeOverride": "",
      "watchedParams": [],
      "enableErrorTransformer": false,
      "showLatestVersionUpdatedWarning": false,
      "paginationDataField": "",
      "timestamp": 0,
      "openAPIParams": "{}",
      "importedQueryDefaults": {},
      "enableTransformer": false,
      "showUpdateSetValueDynamicallyToggle": true,
      "version": 2,
      "overrideOrgCacheForUserCache": false,
      "runWhenPageLoads": false,
      "transformer": "return data",
      "events": [],
      "isMultiplayerEdited": false,
      "queryTimeout": "10000",
      "workflowId": null,
      "requireConfirmation": false,
      "type": "PATCH",
      "queryFailureConditions": "",
      "forceResponseBase64": false,
      "changesetIsObject": false,
      "enableCaching": false,
      "allowedGroups": [],
      "bodyType": "raw",
      "offlineQueryType": "None",
      "queryThrottleTime": "750",
      "updateSetValueDynamically": false,
      "notificationDuration": ""
    },
    "style": null,
    "position2": null,
    "mobilePosition2": null,
    "mobileAppPosition": null,
    "tabIndex": null,
    "container": "",
    "createdAt": "~m1776864872212",
    "updatedAt": "~m1794729592007",
    "folder": "",
    "presetName": null,
    "screen": "page1",
    "boxId": null,
    "subBoxIds": null
  }
}
```

Configurazione di esecuzione confirm_event:

```json
{
  "queryDisabled": "",
  "runWhenModelUpdates": false,
  "_additionalScope": [
    "confirmation_action"
  ],
  "runWhenPageLoads": false,
  "events": [],
  "enableCaching": false,
  "queryThrottleTime": "750",
  "updateSetValueDynamically": true
}
```

CHANGELOG
------------------------------------------------

v01 — 2026-04-01  
- definizione lifecycle base  

v02 — 2026-04-03  
- integrazione matching layer  
- chiarita separazione matching / lifecycle  
- esplicitata qualità dato  
- allineamento con stato reale sistema

v03 — 2026-04-23  

- introduzione editing eventi (NEW → NEW)
- aggiornamento modello append-only controllato
- introduzione update_event
- aggiornamento responsabilità utente
- allineamento lifecycle con sistema reale

v04 — 2026-04-30  

- integrazione Normalization Layer Base nel lifecycle
- chiarito che normalization base non equivale a validazione
- documentato uso di ui_state.parsed in create/edit
- aggiornato create flow con parse_input_controlled
- aggiornato edit flow con update_event e ui_state.parsed
- documentato refresh events_new dopo save completato
- documentata correzione race condition update → lista
- esplicitati limiti: no versioning, no duration normalization, no type classification

v05 — 2026-05-02  

- integrazione Duration Normalization Base nel lifecycle
- integrazione Type Classification Base nel lifecycle
- integrazione Match Engine Unification First Controlled Level nel lifecycle
- aggiornato flow: input → parsing → normalization → duration → type → match state → select → preview → insert/update
- documentato type da select1.value
- documentato project_id da select_project.value
- documentato entity_id da select_entity.value
- documentato match state live in create/edit flow
- documentato btn_edit con rilancio project_state/entity_state
- documentato confirm guard su ambiguità project/entity non risolta
- chiarito che matching migliora qualità ma non valida evento
- chiarito che nessun match non blocca salvataggio
- chiarito che ambiguità risolta manualmente consente salvataggio
- aggiornati limiti: no alias, no fuzzy, no gerarchie, no deduplicazione, no creazione guidata project/entity
- confermato DB passivo
- confermato lifecycle invariato negli stati NEW / WRITTEN / ERROR
- nessun output/KPI anticipato

v06 — 2026-05-02  

- integrazione UX / Cleanup Micro-Batch Post Match Engine nel lifecycle
- documentato btn_cancel_edit
- documentato Annulla modifica come NEW → NEW senza update_event
- documentato reset edit_mode / editing_event / input / select / ui_state.parsed
- documentato no-op edit guard
- documentato edit senza modifiche reali come NEW → NEW senza update_event
- chiarito che updated_at non cambia su Annulla
- chiarito che updated_at non cambia su edit confermato senza modifiche reali
- documentata distinzione tra edit reale e conferma senza variazioni
- documentata label lista eventi creato/modificato
- documentato search/filter client-side lista eventi come processing UX
- chiarito che ricerca e label lista non modificano lifecycle
- WRITTEN / ERROR rivalidati dopo cleanup UX
- create/edit/lista/annulla/search validati
- DB invariato
- parser invariato
- Match Engine invariato
- Type Classification invariata
- Duration Normalization invariata
- nessun output/KPI anticipato

v07 — 2026-05-03  

- integrazione LINTING / STATE HELPER CLEANUP nel lifecycle
- documentata risoluzione linting edit_mode: 'value' is not defined
- documentata risoluzione linting editing_event: 'value' is not defined
- rimossa dipendenza da additionalScope { value } per edit_mode / editing_event
- documentato passaggio controllato tramite window.__logos_edit_mode_value
- documentato passaggio controllato tramite window.__logos_editing_event_value
- documentato btn_edit con valorizzazione window helper
- documentato btn_cancel_edit senza additionalScope { value }
- documentato button_input_confirm senza additionalScope { value } nel reset helper
- documentato reset edit_mode / editing_event nel ramo no-op edit
- documentato reset edit_mode / editing_event dopo update reale completato
- chiarito che reset helper non modifica lifecycle evento
- chiarito che reset helper non modifica DB
- create flow validato
- edit flow validato
- annulla modifica validato
- edit senza modifiche reali validato
- edit con modifica reale validato
- updated_at / label creato-modificato validati
- WRITTEN / ERROR rivalidati
- DB invariato
- parser invariato
- Match Engine invariato
- Type Classification invariata
- Duration Normalization invariata
- preview invariata
- lista eventi invariata
- nessun output/KPI anticipato

v08 — 2026-05-09

- integrazione PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL nel lifecycle
- documentata creazione guidata project/entity come supporto al NEW event flow
- documentato che insert_project / insert_entity non salvano automaticamente eventi
- documentato che select_project / select_entity restano decisione utente finale
- documentato che project/entity mancanti non bloccano salvataggio evento
- documentato che ambiguità project/entity non risolte bloccano conferma
- integrazione UX MOBILE COHERENCE PASS nel lifecycle
- documentato feedback_summary come UI temporanea non persistente
- documentato feedback post-save temporaneo
- documentato routing post-save contestuale
- documentato insert reale → feedback 1800 ms → Home
- documentato update reale → feedback 1800 ms → Lista eventi
- documentato no-op edit → Lista eventi senza feedback
- documentato cancel create/input → Home
- documentato cancel edit → Lista eventi
- chiarito che feedback, Home, Lista eventi e navigation dock non sono stati evento
- documentata navigation dock come UI contestuale
- documentato font-size 16px input/select mobile Safari
- documentato fix zoom automatico iOS Safari
- documentate select mobile funzionanti sia in digitazione sia in dropdown
- confermati stati evento NEW / WRITTEN / ERROR invariati
- DB invariato
- parser invariato
- matching invariato
- type classification invariata
- duration normalization invariata
- nessun output/KPI anticipato

v09 — 2026-05-13

- integrazione COMMAND INTENT — CREATE PROJECT / ENTITY nel lifecycle
- documentato command_intent_state come helper separato dal lifecycle evento
- chiarito che comandi puri non generano eventi NEW
- chiarito che “crea progetto...” non salva eventi
- chiarito che “crea entità...” non salva eventi
- chiarito che “modifica evento” da command non apre edit flow automatico
- documentato container_command_intent come UI command separata dalla preview evento
- documentati btn_command_create_project / btn_command_create_entity / btn_command_go_events
- documentato feedback_mode
- documentato feedback project_created
- documentato feedback entity_created
- documentato che feedback project/entity non è stato evento
- documentato command create project → insert_project → feedback → Home → nessun evento
- documentato command create entity → insert_entity → feedback → Home → nessun evento
- documentato command guida modifica evento → Lista eventi → nessun update_event
- aggiornato flow attuale con COMMAND INTENT CHECK
- aggiunta sezione COMMAND INTENT NEL LIFECYCLE
- aggiunta pseudo-transizione COMMAND INPUT → HOME / EVENTS LIST come non-transizione evento
- aggiornata integrazione con Input System
- aggiornata integrazione con Matching
- aggiornata integrazione con Preview
- aggiornata integrazione con Database
- aggiornata integrazione con Processing
- aggiornati limiti attuali
- confermati stati evento invariati: NEW / WRITTEN / ERROR
- evento ordinario non regressivo validato
- edit flow non regressivo validato
- DB invariato
- parser invariato
- matching invariato
- type classification invariata
- duration normalization invariata
- nessun output/KPI anticipato

v10 — 2026-05-18

- integrazione UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL nel lifecycle
- integrato esito CHECKPOINT — INPUT RENDERING STABILITY / PRIORITY REVIEW
- integrato esito CHECKPOINT — UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
- documentato ui_visibility_mode come latch UI empty / event / command
- documentato ui_visibility_state come aggregatore read-only di visibilità input flow
- chiarito che UI Readiness non introduce nuovi stati evento
- confermati stati evento invariati: NEW / WRITTEN / ERROR
- chiarito che ui_visibility_mode non è stato evento
- chiarito che ui_visibility_state non è stato evento
- documentato UI VISIBILITY CHANGE come non-transizione evento
- aggiornato flow attuale con UI VISIBILITY MODE CHECK
- aggiornata integrazione con Input System
- aggiornata integrazione con Preview
- aggiornata integrazione con Database
- aggiornata integrazione con Processing
- documentato text_edit_mode_notice come supporto UX al lifecycle edit
- documentato edit mode prevalente su Command Intent
- documentato che durante edit mode scrivere “crea” non apre Command Intent
- documentato che per uscire da edit flow bisogna usare Annulla modifica
- documentato che UI Readiness non modifica insert_event / update_event
- documentato che UI Readiness non modifica insert_project / insert_entity
- documentato che UI Readiness non modifica parser/matching/suggestion/DB
- documentato container vuoto durante digitazione risolto
- documentato flash input flow ridotto
- documentato bottom bar flash risolto
- documentato micro-flash feedback project/entity come residuo UI non lifecycle
- documentato residuo “modifica” generico non riconosciuto come guida edit
- documentati 5 linting Retool residui
- corretto blocco Database: DB non conosce command_intent_state / ui_visibility_state / ui_visibility_mode / feedback_mode
- test obbligatori 1–16 superati dopo UI Readiness
- DB invariato
- parser invariato
- matching invariato
- create_suggestion_state invariato
- command_intent_state invariato
- save flow evento ordinario invariato
- nessun output/KPI anticipato

v11 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicata normalizzazione controllata Pacchetto A — Allineamento alto / Lifecycle / Supabase
- allineato il lifecycle allo stato post INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
- allineato il lifecycle allo stato post LINTING / RETOOL QUERY SAFETY PASS
- aggiornato il documento da UI READINESS / VISIBILITY a UI READINESS / INPUT ANALYSIS RESULT dove necessario
- introdotto input_analysis_result come layer compositivo read-only non lifecycle
- documentato input_analysis_result come fonte UI controllata per gli Hidden principali del flow input
- riclassificato ui_visibility_state come residuo tecnico deprecabile / rollback
- chiarito che ui_visibility_state non è più letto da input_analysis_result
- chiarito che ui_visibility_state non governa più gli Hidden principali migrati
- chiarito che input_analysis_result non introduce nuovi stati evento
- chiarito che input_analysis_result non modifica NEW / WRITTEN / ERROR
- chiarito che input_analysis_result non salva dati, non costruisce payload e non modifica DB
- aggiornata sezione UI READINESS / INPUT ANALYSIS RESULT NEL LIFECYCLE
- aggiornati riferimenti in:
  - Principi fondanti
  - NEW
  - Flusso attuale
  - Integrazione con Input System
  - Integrazione con Preview
  - Integrazione con Database
  - Integrazione con Processing
  - Interazione con altri layer
  - Note strategiche
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System per input_analysis_result / raw / selection / effective / readiness
  - 04_LOGOS_Retool_Architecture per wiring e Hidden Retool
  - LOGOS_RETOOL_RUNTIME_REAL per stato runtime reale as-is
- aggiornati limiti:
  - input_analysis_result non è Input Analysis Model completo
  - ui_visibility_state resta residuo tecnico deprecabile / rollback
  - linting Retool azzerati dopo Linting / Retool Query Safety Pass
- confermati stati evento invariati:
  - NEW
  - WRITTEN
  - ERROR
- confermato che Command Intent, feedback, navigation dock, ui_visibility_mode, input_analysis_result e ui_visibility_state non sono stati evento
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica preview
- nessuna modifica save flow
- nessuna modifica lifecycle reale
- nessuna anticipazione output / KPI / dashboard

v12 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicato Pacchetto C — Documenti tecnici canonici su 03_LOGOS_Event_Lifecycle
- documento aggiornato da v11 a v12
- confermato 03_LOGOS_Event_Lifecycle come fonte canonica per lifecycle evento, stati NEW / WRITTEN / ERROR, create flow, edit flow, update_event, no-op edit, annulla modifica, cancel create/edit, processing e vincoli sugli stati evento
- aggiunta sezione RESPONSABILITÀ CANONICA DEL DOCUMENTO
- chiarito che State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo del lifecycle evento
- chiarito che il dettaglio completo resta in questo documento e nei documenti canonici collegati
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System per input flow, parser, normalization, Command Intent, create_suggestion_state e input_analysis_result
  - 02_LOGOS_Match_Engine per Match Engine project/entity
  - 04_LOGOS_Retool_Architecture per componenti/query/Hidden/edit_mode/editing_event/button_input_confirm/insert_event/update_event/wiring Retool
  - 05_LOGOS_Database_Schema per schema DB e comportamento Supabase passivo
  - 06_LOGOS_View_Preview_System per Sintesi, preview, hint e warning
  - LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
  - LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase as-is
- nessuna riduzione aggressiva applicata
- nessuna modifica runtime LOGOS
- nessuna modifica Retool
- nessuna modifica Supabase
- nessuna modifica DB
- nessuna modifica parser
- nessuna modifica matching
- nessuna modifica preview
- nessuna modifica save flow
- nessuna modifica lifecycle reale
- nessuna anticipazione output / KPI / dashboard

v13 — 2026-06-15

- aggiornamento post INPUT CONTEXT CONSISTENCY — EDIT / SUGGESTION / COMMAND BOUNDARY
- documentata coerenza lifecycle tra create flow, edit flow, Command Intent e suggestion
- documentati alias generici:
  - modifica
  - correggi
  - cambia
- alias generici classificati come guide non operative
- confermato che modifica / correggi / cambia non generano eventi NEW
- confermato che modifica / correggi / cambia non aprono edit flow automatico
- confermato che modifica / correggi / cambia non aggiornano eventi
- documentato commandType edit_generic_help come comportamento input/lifecycle collegato
- documentato comportamento command riconosciuto durante edit mode
- edit mode resta prevalente su Command Intent a livello effective
- command riconosciuto durante edit mode non diventa update_event
- button_input_confirm contiene guard locale contro command freschi in edit mode
- la guard blocca update_event prima del salvataggio
- la guard mostra notifica warning
- la guard non chiude edit mode
- la guard non azzera editing_event
- la guard non modifica payload
- la guard non modifica button_input_confirm.Disabled
- la guard non modifica insert_event / update_event
- command create project/entity durante edit mode non crea project/entity
- command create project/entity durante edit mode non aggiorna eventi
- text_edit_mode_notice aggiornato come supporto UX contestuale
- notice standard:
  Evento in modifica · Premi Annulla modifica per uscire.
- notice con command rilevato:
  Comando rilevato · Premi Annulla modifica prima di usare comandi.
- aggiunta pseudo-transizione non-evento:
  EDIT INPUT COMMAND-LIKE → EDIT MODE BLOCCATO
- aggiornate sezioni:
  - Scopo
  - Responsabilità canonica
  - Principi fondanti
  - Stati evento NEW
  - Flusso attuale
  - Command Intent nel lifecycle
  - UI Readiness / Input Analysis Result nel lifecycle
  - Transizioni consentite
  - Responsabilità utente
  - Integrazione con Input System
  - Helper Edit Flow
  - Integrazione con Matching
  - Integrazione con Database
  - Integrazione con Processing
  - Limiti attuali
  - Interazione con altri layer
  - Obiettivo lifecycle
  - Vincoli operativi
  - Note strategiche
- registrato residuo UX accettato:
  in edit mode Sintesi / Suggerimenti associazione / Dati evento restano visibili anche quando l’input è command riconosciuto
- residuo accettato perché update_event e creazioni improprie sono bloccati funzionalmente
- input_analysis_result rollbackato alla base stabile
- nessuna modifica finale mantenuta su input_analysis_result
- nessuna modifica DB
- nessuna modifica Supabase
- nessuna modifica payload
- nessuna modifica button_input_confirm.Disabled
- nessuna modifica insert_event / update_event
- nessuna modifica stati evento NEW / WRITTEN / ERROR
- nessuna modifica processing WRITTEN / ERROR
- nessuna riapertura G22
- nessuna anticipazione G10A
- nessun fuzzy matching
- nessun alias system globale
- nessun Input Analysis Model completo
- test finali superati:
  - create flow modifica / correggi / cambia
  - create flow crea progetto / crea entità
  - edit flow modifica / correggi / cambia
  - edit flow crea progetto test / crea entità test
  - edit flow con input evento valido
  - Annulla modifica
  - G22 20 euro villa sierri
  - linting 0 nella fotografia storica precedente a N18; il checkpoint N18 del 6 novembre 2026 riporta 11 segnalazioni residue qualificate

v15 — 2026-11-15 — N21, candidato PREPARE documentale. Contratto e prove nel raccordo N21 in apertura. Copia, verifica documentale assistita e pubblicazione Git pendenti.

v16 — 2026-11-16 — N21/DOC PREPARE R03: integrati no-op, FK, preflight, PATCH e limiti transazionali nelle sezioni del lifecycle.

v17 — 2026-11-20 — Q2/STEP 4 PREPARE documentale finale: contratti correnti inline, sorgenti/configurazioni di competenza e rinvii riconciliati; storia preservata. Nessuna propria copia/Apply o pubblicazione attestata.

v18 — 2026-12-07 — Consolidamento M05/T2. Unica conferma, lock, preflight, intenti di scrittura, sorgente R02 e riscontro. PASS limitato alle prove UAT acquisite. Consolidamento definitivo delle fonti T2 nella stessa versione candidata.

v19 — 2026-12-07 — Riconciliato il riepilogo del matching con il contratto T2. Distinte la decisione inline per il candidato INACTIVE univoco e la gestione informativa dello Stato NULL legacy.

v20 — 2026-12-15 — Consolidati il ramo atomico T3, i riscontri indipendenti e il sorgente corrente di confirm_event.

v21 — 2026-12-16 — Precisati blocchi per esiti pendenti, annullamento, transizioni terminali e precedenza del coordinatore T3.

v22 — 2026-12-26 — Raccordati modifica NEW, routing, conferma informativa e rilettura degli esiti R05–R08.

v23 — 2026-12-29 — Consolidate decisione sul NEW, efficacia dei WRITTEN, rimborsi e verifica delle richieste T1.

v24 — 2026-12-29 — Raccordati stati, transizioni, filtri e responsabilità. Distinti scarto, annullamento, ripristino e rimborso.