# 06_LOGOS_View_Preview_System
Versione: v27

DATA: 2027-01-01

## Conferma in Eventi

### Quando manca la conferma di un invio

Aprire **Eventi → Verifica esito**. Se il salvataggio risulta già approvato o scartato, il messaggio indica dove trovare l’evento. Evitare di inserirlo di nuovo.

- **Ripresenta richiesta** è disponibile solo se il server non trova la richiesta e il contenuto originale è ancora in memoria. Richiede conferma.
- **Blocca invio tardivo** chiede una conferma separata. Se la registrazione nel frattempo è arrivata resta valida. **Chiudi senza inviare** lascia la richiesta invariata.
- **Copia codice** permette di proseguire su un altro dispositivo autorizzato. Aprire la stessa app, scegliere **Eventi → Archivio eventi**, incollare il codice completo nella ricerca e premere **Cerca**. Il codice contiene riferimenti e impronte. Non contiene testo o importi e da solo non consente di ripresentare la richiesta.

### Decisione e rimborso

La ripetizione intenzionale di un rimborso già attivo dello stesso importo presenta **Altro rimborso**. Verificare che si tratti di un secondo movimento effettivo prima di confermare.

Nella Draft M10 la scheda di Approva o Scarta mostra il fatto, la misura, le associazioni e i ruoli. Leggere gli avvisi per Evento informativo e data assente. **Scarta definitivamente** esclude la possibilità di ripristino. **Annulla registrazione** riguarda invece un fatto già approvato e permette di ripristinarlo.

Per una correzione confrontare situazione attuale e proposta. Per il rimborso controllare origine e residuo. Nello storico distinguere versione originale, sequenza delle azioni e motivazione quando presente. La conferma usa il token della scheda e la finestra da 700 ms a 120 secondi. Se scade, riaprire e rileggere. In caso di rifiuto la proposta resta consultabile. Se manca un esito certo, riaprire Eventi e scegliere **Verifica esito** senza ripetere l’invio.

[Flusso Classic](04_LOGOS_Retool_Architecture.md#eventi-m10) · [Consultazione Safari e revisione finale](../00_FONDAMENTA_PROGETTO/00_PROJECT_Gap_Register.md#ux-eventi-r08)

## Sintesi M06

La Sintesi della Draft mostra il testo integrale con escape e ritorno a capo. Leggere insieme Tipo, misura scelta, data con anno, collegamenti e avvisi. La proposta di oggi in creazione e le date inferite sono visibili. In edit confrontare la misura precedente e il cambio di data. Gli euro mostrano almeno due decimali ed eventuali cifre significative fino alla quarta. Ad esempio 10,5 diventa 10,50 e 12,3456 resta 12,3456.

- Se compaiono euro e tempo scegliere una misura tramite Tipo e registrare l’altra separatamente. Per testo nuovo o cambiato chiarire le quantità parziali riconosciute. Verificare anche la compatibilità del tipo scelto. `2h 30 rendering` è ambiguo, `2h30 rendering` vale 150 minuti.
- Una variazione esterna richiede una nuova lettura. Il feedback di salvataggio dipende dal riscontro. Un esito incerto non autorizza un secondo invio.
- Nella UI M06 del 26 dicembre, prima di M10, **Confermo** richiedeva il secondo clic entro 30 secondi e **Bozza conservata** segnalava il rifiuto riconosciuto. Nella [scheda attuale](#conferma-in-eventi) restano valide le esclusioni degli Eventi informativi dai flussi e dei fatti senza data dai periodi. La revisione completa della lista NEW resta M12.

R06 ha verificato in Chrome desktop una colonna da 375 px con parola da 120 caratteri. Il testo da 5.000 caratteri è simulato. Le sei anteprime R08 precedono la rettifica sui minuti, le tre mirate la seguono. Nessun invio R08 e nessuna prova equivalente in Safari nativo per M06. [Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06) · [Controlli di approvazione](03_LOGOS_Event_Lifecycle.md#conferma-m06)

## Layout condiviso T3

Il valore M06 sostituisce quello T2 nel layout condiviso. Il contenitore `container_inactive_associations` ospita `participation_event` all’ordinale 0. Al suo interno `sintesi` è all’ordinale 0 e `participation_event_card` all’ordinale 1. L’utente può lasciare chiuse le partecipazioni senza aggiungere campi, caricamenti del catalogo ruoli o passaggi obbligatori alla registrazione. I pannelli di Operation, Project e archivio si aprono nei [contesti pertinenti](04_LOGOS_Retool_Architecture.md#partecipazioni-nella-draft).

Il pannello espanso consente di aggiungere coppie complete in successione. Ogni riga della ListView ha identità composta `entity_id|role_code`, etichetta a larghezza piena e comando di rimozione separato. Due ruoli della stessa Entity restano distinguibili. Richiudere la scheda Event mantiene la bozza corrente. L’annullamento la scarta. Le attribuzioni archiviate sono consultabili senza modificare il terminale.

Il 15 dicembre il viewport Chrome 390 × 844 CSS px ha mostrato un documento largo 390 px, senza scorrimento orizzontale, e pulsanti di riga distinti dopo la riapertura. La modifica simulata è stata annullata. L’accettazione iPhone T3 deriva dalle conferme su Safari reale e dalle letture Supabase. [Evidenze R01](LOGOS_RETOOL_RUNTIME_REAL.md#collaudo-integrato-r01). Il polish generale AL-05 conserva il proprio perimetro.

Rettifica editoriale STEP 4 del 20 novembre 2026, PREPARE della medesima versione non pubblicata: aggiornati i soli raccordi Q2 e i confini degli snapshot storici. Nessuna modifica applicativa, copia o pubblicazione attestata.

<a id="contratto-finale-q2--sintesi-e-decisioni"></a>


## Sintesi e decisioni anagrafiche Q2

Ordine della fotografia Q2, prima della correlazione T2: Sintesi → eventuali schede Project/Entity INACTIVE indipendenti → suggerimenti facoltativi → Dati evento/Tipo e Toggle «Modifica associazioni» → unico Conferma evento. I controlli interattivi sono Retool nativi, non HTML nella Sintesi. Le domande INACTIVE provengono da IAR; nessuna duplicazione delle domande nel renderer.

**Fotografia precedente a M06.** La Sintesi corrente è nel [Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06).

Il renderer legge analysis_snapshot.parsed, la proiezione IAR e le due Select inline. Confronta le scelte con choiceValues correnti: scelta richiesta, da collegare o Non collegato; nessun matching alternativo. Badge: Da completare per scelte obbligatorie mancanti; Da verificare quando readiness/avvisi lo richiedono; OK soltanto con condizioni di conferma soddisfatte e assenza degli avvisi previsti dal renderer. Non è una chiusura generale di G35. La spiegazione della conferma indisponibile usa lo stesso contesto; non crea un altro pulsante.

Le schede obbligatorie sono ambra, i suggerimenti facoltativi secondari blu. create_suggestion_hint e i relativi pulsanti sopprimono soltanto la proposta dello stesso livello già risolto da association.selectedId o candidato canonico association.candidateId. Non sopprimono genericamente il suggerimento dell’altro livello; restano guardie canoniche suggestion/dismissed/ambiguità e i form già aperti. IAR e coordinatore non sono cambiati da questo filtro di presentazione. «Non ora» conserva handler e significato originari.

Il Toggle mostra/nasconde le sole Select manuali senza resettare valori; un’alternativa ACTIVE valida viene recepita da IAR/Sintesi e può eliminare la domanda INACTIVE dello stesso livello. Il cambio di contesto invalida i token precedenti anche se il controllo trattiene materialmente un vecchio valore.

## Correlazione e feedback T2

**DOCUMENTATO.** La Sintesi proietta scelta e stato della correlazione separatamente da Project ed Entity. Il pannello parte chiuso. L’ordine desiderato mostra prima `Correlazione` e poi `Operazione · evento associato`, quando pertinente. **VERIFICATO LIVE.** Il 5 dicembre su Safari iPhone l’ordine osservato era inverso. Il ramo combinato ha prodotto feedback di successo dopo il riscontro. Le selezioni desktop erano utilizzabili. Il riordino è rinviato AL-05. Causa del ritorno iniziale alla Home NON VERIFICATA. [Wiring per oggetto](LOGOS_RETOOL_RUNTIME_REAL.md#wiring-t2-retool) · [Prove UAT](LOGOS_RETOOL_RUNTIME_REAL.md#verifiche-e-limiti-t2)

**Fotografia precedente a M06.** La Sintesi corrente è nel [Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06).

I Value sotto sono DOCUMENTATI dal cablaggio base T2 e confrontati nell’editor al passo 6. La Sintesi proietta l’intenzione prima della conferma. Il feedback usa l’esito che `confirm_event` ha riconciliato, con i messaggi di nuova correlazione, rimozione o associazione secondo il ramo.

#### Sintesi · value, sorgente del wiring base T2

Membro `postimage/sintesi.value.txt`, 16412 byte, SHA-256 `5b87044a7561168ca27054c9cde3b9b40eb97586c3886f41b1fa91e5f52a216d` (senza terminatore finale). EOL di visualizzazione secondo il Markdown.

```js
{{
(() => {

  const text = input_raw.value?.trim() || "";
  const lowerText = text.toLowerCase();

  const parsed = analysis_snapshot.value?.parsed || {};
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

return `<div><div><div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;"><div style="font-weight:600;font-size:13px;color:#111827;"><span style="color:${dotColor};">●</span> Sintesi</div><div style="font-size:11px;font-weight:600;color:${statusColor};background:${statusBg};border-radius:6px;padding:2px 6px;">${statusLabel}</div></div><div style="font-size:13px;color:#111827;line-height:1.45;margin-bottom:6px;">${labelStyled || "—"}</div><div style="border-top:1px solid #F3F4F6;padding-top:8px;">${row("🏷️", "Tipo", typeLabel)}${row("📅", "Data", dateLabel)}${row(valueRowIcon, valueRowLabel, amountLabel)}${row("📁", "Progetto", projectLabel)}${row("👤", "Entità", entityLabel)}${t2_form.value?.summary ? row("🔗", "Correlazione", escapeHtml(t2_form.value.summary)) : ""}</div>${missingAssociationNotice}</div>${verificationCard}</div>`;

})()
  }}
```

#### Feedback · value, sorgente del wiring base T2

Membro `postimage/feedback_resume.value.txt`, 3254 byte, SHA-256 `76670deff2167b9b4a9ca29440006873ade9b4999f51b988191324444139dd8f` (senza terminatore finale). EOL di visualizzazione secondo il Markdown.

```js
{{
(() => {
  const s = ui_state.value?.feedback_summary || {};
  const feedbackMode = ui_state.value?.feedback_mode || "event_created";

  const escapeHtml = (value) =>
    String(value ?? "—")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;")
      .replace(/'/g, "&#039;");

  const mainMessage =
    feedbackMode === "project_created"
      ? "Il progetto è stato creato correttamente."
      : feedbackMode === "entity_created"
        ? "L’entità è stata creata correttamente."
        : "L’evento è stato registrato correttamente.";

  const row = (icon, label, val) => {
    return `<div style="display:grid;grid-template-columns:24px 92px 1fr;align-items:center;column-gap:4px;min-height:28px;font-size:13px;line-height:1.35;">
<div style="font-size:13px;text-align:center;">${icon}</div>
<div style="color:#64748B;">${label}</div>
<div style="color:#111827;text-align:right;font-weight:600;">${val}</div>
</div>`;
  };

  const textBlock = (value) => {
    const textLabel = escapeHtml(value || "");

    if (!textLabel) return "";

    return `<div style="border-top:1px solid #F3F4F6;margin-top:8px;padding-top:10px;color:#334155;font-size:13px;font-weight:600;text-align:center;line-height:1.4;">
${textLabel}
</div>`;
  };

  let rows = [];

  if (feedbackMode === "project_created") {
    const projectName = s.project && s.project !== "—"
      ? `<span style="color:#2563EB;font-weight:700;">${escapeHtml(s.project)}</span>`
      : "—";

    rows = [
      row("📁", "Tipo", "Progetto"),
      row("🏷️", "Nome", projectName),
      row("✅", "Stato", "Attivo"),
      textBlock(s.text || "Nuovo progetto creato correttamente.")
    ];
  } else if (feedbackMode === "entity_created") {
    const entityName = s.entity && s.entity !== "—"
      ? `<span style="color:#059669;font-weight:700;">${escapeHtml(s.entity)}</span>`
      : "—";

    rows = [
      row("👤", "Tipo", "Entità"),
      row("🏷️", "Nome", entityName),
      textBlock(s.text || "Nuova entità creata correttamente.")
    ];
  } else {
    const typeLabel = escapeHtml(s.type || "Evento");
    const dateLabel = escapeHtml(s.date || "—");
    const amountLabel = escapeHtml(s.amount || "—");

    const projectLabel = s.project && s.project !== "—"
      ? `<span style="color:#64748B;font-weight:500;">${escapeHtml(s.project)}</span>`
      : "—";

    const entityLabel = s.entity && s.entity !== "—"
      ? `<span style="color:#059669;font-weight:500;">${escapeHtml(s.entity)}</span>`
      : "—";

    rows = [
      row("🏷️", "Tipo", typeLabel),
      row("📅", "Data", dateLabel),
      row("€", "Importo", amountLabel),
      row("📁", "Progetto", projectLabel),
      row("👤", "Entità", entityLabel),
      ...(s.operation ? [row("🔗", "Correlazione", escapeHtml(s.operation))] : []),
      textBlock(s.text || "")
    ];
  }

  return `<div style="color:#475569;font-size:14px;line-height:1.45;text-align:center;margin-bottom:12px;">
${escapeHtml(mainMessage)}
</div>

<div style="border:1px solid #E5E7EB;border-radius:10px;background:#FFFFFF;padding:12px;margin-top:10px;text-align:left;">
${rows.join("")}
</div>`;
})()
}}
```


**Provenienza e limiti:** comportamento VERIFICATO LIVE nei checkpoint Q2 del 18–20 novembre 2026; in questo STEP 4 soltanto DOCUMENTATO e riconciliato sui file, senza nuovi accessi Retool/Supabase. UAT Safari UX-R1 4/4 PASS dichiarati dall’utente. Inventario 171→162 riconciliato da prove native; nessun export completo post-Delete. L08: Click «Vai agli eventi» non verificato LIVE, né PASS né FAIL. Draft non pubblicata, manutenzione ancora attiva. Il presente contenuto è PREPARE documentale per review: non attesta propria copia, verifica locale o pubblicazione Git.

## Contratto N21 — avvisi di associazione (snapshot 15 novembre 2026)

`preview_analysis_state` costruisce gli avvisi di Stato e le alternative. `sintesi` riusa «Da verificare», codifica i testi e le etichette provenienti dalle anagrafiche prima dell'HTML e applica l'evidenziazione a segmenti di testo. INACTIVE è riconosciuto e inattivo; NULL è riconosciuto e con Stato da definire. La lista presenta fino a cinque risultati, con conteggio degli altri. Le alternative ACTIVE sono preferite nell'elenco; se tutte sono inammissibili l'avviso indirizza alle Anagrafiche. Le alternative di un nome esatto informano senza cambiare preselezione o blocchi. Una FK storica già selezionata evita l'avviso di nuova associazione vietata.

`Cucciolata Marzo` mostra 2025/2026 senza preselezione o invito a duplicare. `Casa Mar` e `Villa Sierri` mantengono l'ambiguità B1 con nomi visibili. I due `Cliente Test` hanno etichette distinte nella Select Entity e valori UUID originali. Gli avvisi non introducono nuovi blocchi per un evento senza associazioni. Le evidenze desktop, responsive e simulate sono descritte nella [fotografia N21](LOGOS_RETOOL_RUNTIME_REAL.md). Il contratto N19 sotto resta valido per la distinzione tra nome selezionato e testo letto.

## Contratto N19 — selezione effettiva e warning Project/Entity

Il nome effettivamente selezionato è selectedProject / selectedEntity, già risolto dall'UUID presente in select_project.value / select_entity.value. Nel ramo corrispondente preview_analysis_state usa quel nome sia nella guardia sia nel messaggio, insieme a requiresUserOverride, candidateName e alle guardie preesistenti. projectSuggestion.baseName / entitySuggestion.baseName rimangono dati della suggestion: non provano quale record sia selezionato.

projectSuggestion.candidateName / entitySuggestion.candidateName restano esclusivamente il testo letto nell'input. Select vuota o nome non risolto: nessuna falsa dicitura «selezionato/selezionata»; il suggerimento può restare visibile. Matching ordinario: nessun avviso di override spurio. Ambiguità e guardie di Conferma restano quelle preesistenti, senza logica parallela.

Prove Work: T1 mostra «N18_TEST_20261106_T1B selezionato · testo letto: Villa Sierri»; E1 mostra «Alfie selezionata · testo letto: Brico Center Ostuni». T2/E2 coprono matching ordinario; T3/E3 Select vuota e ambiguità con Conferma disabilitata. Gli esempi originari G22 riportati sotto restano testimonianze storiche: non definiscono la sorgente corrente del nome selezionato.

Fonti: dossier Work LOGOS_N19_DOC01_EVIDENZE_WORK_PROJECT_ENTITY_20261111.md, raccolto l'11 novembre 2026: checkpoint Project T1–T3 PASS ed Entity E1–E3 PASS trasferiti dalla conversazione Work. Sono collaudi LIVE riportati da Work, non nuove verifiche LIVE indipendenti di N19/DOC-01. Work riferisce la Draft salvata (Save disabilitato dopo il salvataggio), senza Publish. Non è disponibile un export completo post-N19. L'hash della preimage Entity applicativa non è riportato nel dossier; l'immagine Project T3 citata non è allegata e non è dichiarata acquisita.

R2 Dirty projects_list resta escluso e irrisolto; G35 Status Semantics Alignment resta aperto e distinto da R1. Nessuna modifica N19 a parser, matching, database, lifecycle, salvataggio eventi, create_anagrafica, N17/UX-06; limiti di concorrenza, feedback e linting invariati. Core 35%, M04 PARZIALE.

------------------------------------------------
> **Lettura delle revisioni precedenti.** Fino a «Q2 — sorgenti finali di competenza» le configurazioni, i test e gli esempi di parser, Sintesi e salvataggio anteriori a M06 descrivono le rispettive revisioni. I riferimenti a “corrente” e “attivo” in quelle fotografie valgono alla data della prova. Per queste funzioni seguire il [contratto M06](#sintesi-m06) e i raccordi M06 indicati nel testo.

SCOPO DEL DOCUMENTO
------------------------------------------------

Definire il comportamento reale del sistema di preview (sintesi)
nel sistema LOGOS.

Il documento descrive:

- cosa fa realmente la preview oggi
- quali logiche contiene
- quali layer ingloba
- come si comporta a runtime
- quali fonti dati utilizza dopo l’introduzione di ui_state.parsed
- quali limiti restano aperti dopo il Normalization Layer Base
- quali allineamenti visuali sono stati completati con Preview Alignment Base
- come la preview rappresenta la Duration Normalization Base
- come vengono mostrati durata normalizzata e durata ambigua
- come la preview interagisce con select1 / Type Classification Base
- cosa la preview mostra ma non salva direttamente
- come la preview legge il match state project/entity
- come gli hint ambiguità matching derivano da isAmbiguous
- come l’highlight project/entity deriva da matches
- come vengono mostrati i match più specifici
- come la preview resta non decisionale per project/entity
- come la preview convive con create_suggestion_state
- come distinguere hint informativi e suggestion create
- come il container suggestion supporta la preview senza essere fonte di salvataggio
- come la preview resta separata da insert_project / insert_entity
- come entity autofill controlled minimal resta fuori dalla preview
- come la Sintesi è stata confermata dentro UX Mobile Coherence Pass
- come la card “Da verificare” resta separata dalla Sintesi
- come il notice associazioni mancanti resta collegato alla Sintesi
- come Dati evento resta la zona decisionale separata dalla Sintesi
- come “Cambia” / “Scegli” restano micro-azioni visive non cliccabili
- come Feedback mobile e Navigation dock restano esterni alla preview
- come la baseline 16px mobile Safari riguarda input/select, non la logica preview
- come la preview convive con Command Intent — Create Project / Entity
- come container_command_intent sostituisce Sintesi / Dati evento quando l’input è comando puro
- come preview_analysis_state raccoglie hint/status/warning/Da verificare/associazioni mancanti della Sintesi
- come input_analysis_result legge preview_analysis_state e compone raw / selection / effective state
- come input_analysis_result governa ora la visibilità degli Hidden principali del flow input
- come sintesi.Hidden legge input_analysis_result.readiness.canShowEventPreview
- come Dati evento, command container e suggestion container sono stati migrati a input_analysis_result
- come container_input, loading, cancel controls e button_input_confirm.Hidden sono stati migrati a input_analysis_result
- come button_input_confirm.Hidden legge input_analysis_result.readiness.canShowConfirm
- come canShowConfirm è distinto da canConfirm
- come button_input_confirm.Disabled resta guard funzionale separata
- come le scelte UI alimentano il payload costruito da `confirm_event`
- come input_analysis_result non legge più ui_visibility_state
- come ui_visibility_state resta residuo tecnico deprecabile e non fonte della preview
- come la notice associazioni mancanti usa una micro-copy coerente con la presenza reale dei suggerimenti operativi
- come command_intent_state resta separato dalla preview
- come i comandi puri non devono essere rappresentati come eventi
- come “crea progetto”, “crea entità” e “modifica evento” vengono gestiti fuori dalla Sintesi evento
- come “Da verificare” resta ancora interno alla Sintesi e non è blocco autonomo
- come il rendering progressivo dell’input evento normale è stato ridotto tramite UI Readiness / Visibility Aggregator
- come input_analysis_result governa la visibilità della Sintesi e degli Hidden principali del flow input
- come ui_visibility_mode distingue empty / event / command
- come container_command_intent / Sintesi / Dati evento / Conferma Hidden sono coordinati da input_analysis_result
- come la Sintesi resta ibrida nel contenuto, anche se la sua visibilità è più stabile
- come il micro-flash feedback project/entity resta esterno alla preview
- come “modifica” generico resta residuo Command Intent, non preview
- come la label visuale della riga valore è stata allineata semanticamente a Importo / Durata / Valore
- come i linting Retool sono stati azzerati nel nodo Linting / Retool Query Safety Pass
- come typing_state e handle_event_success sono stati eliminati come query legacy unused
- come G22 Project Create Suggestion — Match Present / User Override è stato risolto lato Preview/Sintesi
- come la card Da verificare mostra ora warning mirati “Associazione progetto/entità da controllare”
- come preview_analysis_state consuma create_suggestion_state.requiresUserOverride
- come il container Suggerimenti associazione resta area di azione e non duplica il warning decisionale
- come i vecchi warning generici “Esistono progetti/entità più specifiche” non sono più usati come segnale principale nei casi G22
- come la suggestion extension resta non bloccante e non modifica Conferma, payload, save flow o DB

⚠ NON descrive un modello ideale
⚠ descrive lo stato reale attuale

------------------------------------------------
RESPONSABILITÀ CANONICA DEL DOCUMENTO
------------------------------------------------

Questo documento è fonte canonica per:

- Preview / Sintesi LOGOS
- comportamento visuale della Sintesi
- labelStyled
- value builder visuale
- formattazione amount/unit/date in preview
- formattazione durata umana in preview
- hint normalizzazione durata
- hint durata ambigua
- label cleaning visuale
- highlight project/entity nella Sintesi
- hint / warning / status visuali della Sintesi
- card “Da verificare”
- notice associazioni mancanti
- micro-copy preview
- label semantica della riga valore nella Sintesi: Importo / Durata / Valore
- micro-azioni visive “Cambia” / “Scegli”
- relazione tra Sintesi e Dati evento
- relazione tra Sintesi e create_suggestion_state
- relazione tra Sintesi e container_command_intent
- relazione tra preview_analysis_state e Sintesi
- relazione tra input_analysis_result e visibilità della Sintesi
- limiti della preview come layer ibrido
- residui semantici visuali della preview
- futuri nodi Preview / Hint / Status / Label Alignment
- warning visuali G22 “Associazione progetto da controllare” / “Associazione entità da controllare”
- separazione semantica tra card Da verificare e container Suggerimenti associazione
- micro-copy preview per match presente + suggestion extension

Questo documento NON è fonte canonica completa per:

- parser / normalization nel dettaglio algoritmico completo
- Match Engine project/entity nel dettaglio algoritmico completo
- wiring completo dei componenti Retool
- lifecycle evento completo
- schema DB completo
- runtime Retool as-is completo
- runtime Supabase as-is completo
- roadmap / priorità / gap governance

Fonti canoniche collegate:

- 01_LOGOS_Input_System per input flow, parser, normalization, duration normalization, type classification base nel contesto input, Command Intent, create_suggestion_state e input_analysis_result.
- 02_LOGOS_Match_Engine per project_state / entity_state / matches / isAmbiguous / singleMatch / moreSpecificMatches / confirm guard matching.
- 03_LOGOS_Event_Lifecycle per lifecycle evento, edit, no-op, cancel, NEW / WRITTEN / ERROR e processing.
- 04_LOGOS_Retool_Architecture per componenti, query, Hidden, Sintesi come componente Retool, input_analysis_result wiring e preview_analysis_state wiring.
- 05_LOGOS_Database_Schema per schema DB, tabelle, campi e vincoli.
- LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is.
- LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase / storage passivo.

Nota post Pacchetto B:

State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo della Preview/Sintesi.
Il dettaglio completo del comportamento visuale e semantico della preview resta in questo documento e nei documenti canonici collegati.

------------------------------------------------
POSIZIONE NEL SISTEMA
------------------------------------------------

Nota canonica:

Questo documento descrive la posizione della Preview/Sintesi nel sistema e il suo comportamento visuale.

Per la pipeline input/parser completa la fonte canonica è:

- 01_LOGOS_Input_System

Per il wiring Retool reale dei componenti coinvolti la fonte canonica è:

- 04_LOGOS_Retool_Architecture

Per il Match Engine project/entity la fonte canonica è:

- 02_LOGOS_Match_Engine

Regola:

la Preview rappresenta e supporta.
Non salva, non decide project/entity, non costruisce payload e non sostituisce Dati evento.

Layer:

→ sintesi (Retool)

Collocazione attuale:

`input_home` → `input_raw`, nuova revisione e invalidazione del consenso per un Change non già gestito. Con input svuotato viene azzerata l’eventuale bozza di correlazione e si azzerano le bozze di partecipazione pertinenti. [Change corrente](LOGOS_RETOOL_RUNTIME_REAL.md#handler-esistenti-modificati)
→ trigger_parse_debounced: richiesta identificata per revisione, testo e contesto
→ parser, project_state, entity_state e Command Intent canonici sulla stessa richiesta
→ suggestion canonica correlata → unico publish di ui_state.analysis e mirror ui_state.parsed
→ analysis_snapshot validato → IAR, Select ordinarie, Tipo e preview
→ decisioni INACTIVE contestuali nelle Select inline, se richieste
→ compositore facoltativo della correlazione T2

→ partecipazioni Event ed eventuale apertura Operation su richiesta
→ button_input_confirm delega confirm_event(begin)
→ guardie/lock, no-op e command guard → preflight e verifica fingerprint/consume-once
→ al più una scrittura scelta da `confirm_event` secondo la matrice T2/T3
→ dopo successo: reset, refresh e feedback/routing contestuale.
La creazione Project/Entity resta un’azione separata già esistente, non un secondo salvataggio evento.

Nota post UX Mobile Coherence Pass:

Feedback temporaneo, routing post-save e Navigation dock NON fanno parte della preview.

Sono layer UI separati:

- preview / Sintesi = rappresentazione input evento interpretato
- Da verificare = controllo/hint operativo ancora interno alla Sintesi
- suggestion container = proposta azione project/entity da input evento
- container_command_intent = rappresentazione comando puro
- Dati evento = decisione salvabile per evento ordinario
- command action = azione controllata per comando puro
- feedback = conferma temporanea post-save / post-create
- navigation dock = navigazione UI

Nota post Input Analysis Result Controlled UI Consumption:

La visibilità della Sintesi non dipende più direttamente da ui_visibility_state.

Dopo il Controlled UI Consumption Pass:

sintesi.Hidden legge:

input_analysis_result.readiness.canShowEventPreview

Il container command legge:

input_analysis_result.readiness.canShowCommandContainer

La sezione Dati evento e le select leggono:

input_analysis_result.readiness.canShowEventData

Il container suggestion legge:

input_analysis_result.readiness.canShowAssociationSuggestions

Questo ha ridotto le letture sparse e ha portato una prima parte della UI a leggere una verità operativa più coerente.

Nota post Input Analysis Result — Visibility Migration Completion:

La migrazione visibility degli Hidden principali è stata completata.

Ora leggono input_analysis_result anche:

- container_input.Hidden
- text_input_analysis_loading.Hidden
- btn_cancel_edit.Hidden
- btn_cancel_input_home.Hidden
- button_input_confirm.Hidden

button_input_confirm.Hidden legge:

input_analysis_result.readiness.canShowConfirm

Regole consolidate:

- canShowConfirm = visibilità del bottone Conferma
- canConfirm = readiness funzionale
- button_input_confirm.Disabled = guard funzionale separata
- forma dei dati evento invariata in questa fotografia di visibilità; in N21/B2-R01 il Click aggiunge il preflight e il PATCH riceve l’UUID evento in `confirm_event_id`
- insert_event / update_event = invariati

ui_visibility_state:

- non è più letto da input_analysis_result
- non governa più gli Hidden principali migrati
- resta residuo tecnico deprecabile
- non va cancellato fuori da cleanup dedicato

Nota:

input_analysis_result governa ora la visibilità degli Hidden principali del flow input,
ma non modifica il contenuto interno della Sintesi,
non modifica parser,
non modifica matching,
non modifica create_suggestion_state,
non modifica command_intent_state,
non modifica save flow
e non modifica DB.

---

La preview si colloca dopo il parsing controllato
e legge i dati strutturati principalmente da:

analysis_snapshot.parsed validato; ui_state.parsed resta mirror compatibile del bundle.

Dopo Preview Analysis State:

la logica hint/status/warning/Da verificare/associazioni mancanti
è stata raccolta a primo livello in:

preview_analysis_state

Nota post G22:

preview_analysis_state ora legge anche analysis_snapshot.suggestion, risultato correlato di create_suggestion_state, per i casi
di match presente + suggestion extension.

Fonte:

analysis_snapshot.value?.suggestion?.project?.requiresUserOverride
analysis_snapshot.value?.suggestion?.entity?.requiresUserOverride

Quando requiresUserOverride = true, il nome selezionato è risolto e candidateName e le guardie preesistenti sono soddisfatti, la card Da verificare mostra un warning mirato:

Project:
Associazione progetto da controllare
[selectedProject] selezionato · testo letto: [candidateName]

Entity:
Associazione entità da controllare
[selectedEntity] selezionata · testo letto: [candidateName]

Regola:

Da verificare segnala il rischio decisionale.
Suggerimenti associazione propone l’azione disponibile.

Il warning G22 è non bloccante e non modifica:

- select_project / select_entity
- button_input_confirm.Disabled
- button_input_confirm.Hidden
- payload
- insert_event / update_event
- save flow
- DB
- Supabase

La Sintesi legge preview_analysis_state per:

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

Dopo Input Analysis Result:

input_analysis_result legge anche preview_analysis_state
e compone lo stato preview dentro un layer più ampio raw / selection / effective.

Regola:

preview_analysis_state resta fonte specializzata per hint/status della Sintesi.
input_analysis_result non deve ricalcolare gli stessi hint,
ma leggerli e comporli.

Per il type, la preview legge anche:

select1.value

Nota terminologica:

select1 è un componente UI Select di Retool,
non una query.

Per il matching project/entity, la preview legge anche:

analysis_snapshot.value?.project
analysis_snapshot.value?.entity

In particolare:

- matches
- count
- isAmbiguous
- singleMatch
- hasMoreSpecificMatches

Per le suggestion project/entity, il container suggestion legge anche:

create_suggestion_state.data: è la lettura effettiva dell’helper create_suggestion_hint e dei consumer di suggerimento pertinenti; i filtri di presentazione usano anche association IAR. Distinguere questa fonte dal renderer/preview_analysis_state, che legge suggestion nello snapshot. Nessuna sostituzione generica dei binding acquisiti.

Nota:

create_suggestion_state non è preview pura.
È un helper controllato che alimenta suggestion create.

command_intent_state non è preview pura.

È un helper controllato che distingue:

- input evento ordinario
- comando strutturale puro
- guida non operativa

command_intent_state alimenta container_command_intent,
non la Sintesi evento.

ui_visibility_state è ora residuo tecnico deprecabile.

Dopo Visibility Migration Completion,
ui_visibility_state non è più la fonte diretta di visibilità per gli Hidden principali del flow input.

Componenti che leggono input_analysis_result.readiness:

- Sintesi evento
- container_command_intent
- suggestion container
- Dati evento
- select1
- select_project
- select_entity
- container_input
- text_input_analysis_loading
- btn_cancel_edit
- btn_cancel_input_home
- button_input_confirm.Hidden

Componenti NON migrati perché routing principale app:

- container_home.Hidden
- container_feedback.Hidden
- container_events_list.Hidden

Regola:

ui_state.view = routing principale app
input_analysis_result = readiness / visibility flow input
ui_visibility_mode = latch empty / event / command
ui_visibility_state = residuo tecnico deprecabile

Regola:

la preview non deve leggere ui_visibility_state come fonte dati evento.
input_analysis_result non legge più ui_visibility_state.
Non introdurre dipendenze circolari tra helper visibility/readiness.

Regola:

quando l’input è in flow command,
la Sintesi evento e Dati evento devono essere nascosti.

Dopo Visibility Migration Completion questa separazione è governata da:

- ui_visibility_mode = command
- input_analysis_result.readiness.canShowCommandContainer = true
- input_analysis_result.readiness.canShowEventPreview = false
- input_analysis_result.readiness.canShowEventData = false
- input_analysis_result.readiness.canShowConfirm = false

command_intent_state resta la fonte funzionale del comando,
ma ui_visibility_mode può anticipare la visibilità command per evitare flash.

La preview/sintesi, il suggestion container e il command container devono restare concettualmente distinti:

- preview = rappresentazione dell’input evento interpretato
- hint informativi = stato del match / durata / type
- suggestion create = proposta di azione guidata dentro flow evento
- command intent = comando puro separato dal flow evento
- command action = azione controllata fuori dal salvataggio evento

---

Nota:

Il save flow non dipende più da parsing interno alla preview
né da parsing duplicato nel bottone confirm.

Il save flow non dipende da create_suggestion_state.

`create_suggestion_state` può proporre la creazione di Project o Entity. Il pulsante di conferma delega `begin` a `confirm_event`. Il coordinatore risolve le FK dalle selezioni ordinarie o storiche, oppure dalle decisioni contestuali IAR.

insert_project / insert_entity non salvano eventi.

Command Intent non salva eventi.

Quando l’input è un comando puro:

- button_input_confirm non deve essere usato
- il coordinatore non invia scritture del flusso evento
- Sintesi evento non deve rappresentare il comando come evento
- Dati evento non devono essere mostrati
- container_command_intent diventa il layer UI principale

Il save flow non dipende dalla preview per il type.

Il type viene salvato tramite:

select1.value
→ confirm_event payload.type (pulsante normale solo delegante)
→ ramo di salvataggio che scrive contenuto
→ events.type

Il save flow non dipende dalla preview per project/entity.

project_id viene salvato tramite:

association IAR + scelta contestuale corrente oppure selezione ordinaria/storica
→ confirm_event finalAssociationId("project") → payload.project_id
→ ramo di salvataggio che scrive contenuto
→ events.project_id

entity_id viene salvato tramite:

association IAR + scelta contestuale corrente oppure selezione ordinaria/storica
→ confirm_event finalAssociationId("entity") → payload.entity_id
→ ramo di salvataggio che scrive contenuto
→ events.entity_id

------------------------------------------------
RUOLO DELLA PREVIEW
------------------------------------------------

La preview è il punto di visualizzazione dello stato input.

Mostra:

✔ dati parsati  
✔ dati normalizzati base 
✔ label semantica della riga valore: Importo per euro, Durata per ore/minuti, Valore per fallback non riconosciuti
✔ durate normalizzate in minuti  
✔ durata in forma umana  
✔ hint normalizzazione durata  
✔ hint durata ambigua 
✔ type corrente tramite select1.value  
✔ supporto visivo alla Type Classification Base    
✔ label derivata  
✔ stato matching  
✔ match state project/entity  
✔ hint ambiguità da isAmbiguous  
✔ warning G22 per match presente + suggestion extension
✔ hint match più specifici come segnale informativo non principale nei casi G22
✔ highlight project/entity da matches  
✔ hint utente  
✔ supporto visuale al container suggestion
✔ separazione tra warning decisionale in Da verificare e azione nel container Suggerimenti associazione
✔ distinzione tra hint informativo e suggestion create
✔ Sintesi strutturata mobile confermata
✔ card “Da verificare” separata dalla Sintesi
✔ notice associazioni mancanti nella Sintesi
✔ micro-azioni visive “Cambia” / “Scegli”
✔ coerenza visuale con Dati evento compatti
✔ esclusione dei comandi puri dal rendering evento
✔ convivenza controllata con container_command_intent
✔ separazione tra input evento e command intent
✔ visibilità stabilizzata inizialmente tramite ui_visibility_state.showEventPreview
✔ visibilità Sintesi migrata a input_analysis_result.readiness.canShowEventPreview
✔ Hidden principali flow input migrati a input_analysis_result
✔ button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
✔ hint/status ora alimentati da preview_analysis_state
✔ esclusione più stabile dei command intent dalla Sintesi
✔ riduzione del rendering progressivo input flow

---

ATTENZIONE:

La preview NON è ancora una view pura.

Attualmente è ancora:

👉 un layer ibrido (view + trasformazione)

Contiene:

- rendering dati
- label cleaning
- hint logic
- highlight
- formattazioni locali
- logiche di supporto UX

Nota post Command Intent:

La preview continua a rappresentare solo input evento ordinari.

Non deve rappresentare come evento:

- crea
- crea progetto
- crea progetto [nome]
- crea entità
- crea entità [nome]
- modifica evento

Questi casi appartengono a container_command_intent.

Nota post Project / Entity Create Suggestion:

Il container suggestion NON trasforma la preview in fonte di salvataggio.

La preview continua a mostrare lo stato interpretato dell’input.
La suggestion create è un’azione separata, controllata e confermata dall’utente.

Nota post UX Mobile Coherence Pass:

La Sintesi è stata resa più leggibile e coerente su mobile,
ma non è diventata una form.

La Sintesi non sostituisce:

- select1
- select_project
- select_entity
- button_input_confirm

La zona decisionale resta Dati evento.

Nota post Command Intent:

Per input evento ordinari, la zona decisionale resta Dati evento.

Per comandi puri, la zona decisionale diventa container_command_intent.

Esempi:

crea progetto Villa Nuova
→ container_command_intent
→ btn_command_create_project
→ insert_project

crea entità Patrizio
→ container_command_intent
→ btn_command_create_entity
→ insert_entity

modifica evento
→ container_command_intent
→ btn_command_go_events
→ Lista eventi

---

Rispetto allo stato precedente:

✔ il parsing strutturato non è più duplicato nel confirm  
✔ La Sintesi usa i valori risolti per M06 a partire dallo snapshot correlato.
✔ save/DB sono più coerenti  
✔ amount/unit sono ora visualizzati in formato italiano coerente  
✔ label cleaning aggiornato sui casi già normalizzati  
✔ date separate correttamente dalla descrizione  
✔ highlight locale reso unit-safe  
✔ durata certa visualizzata in forma umana  
✔ valore tecnico normalizzato mostrato come hint  
✔ giorni/settimane segnalati come durata ambigua  
✔ select1 allineato a ui_state.parsed.unit  
✔ parsed.unit = minuti → type Tempo  
✔ Spesa / Incasso / Evento gestiti tramite select1  
✔ scelta manuale utente preservata  

Ma:

⚠ la preview contiene ancora trasformazioni proprie  
⚠ la preview non è ancora un layer read-only puro  
⚠ label cleaning, hint logic e highlight restano embedded nella sintesi  
⚠ type mostrato/supportato dalla preview, ma salvato dal confirm flow  
⚠ hint duration/type restano embedded nella preview  
⚠ preview model unico non implementato   
⚠ Cambia / Scegli sono ancora indicatori visivi, non azioni cliccabili
⚠ Feedback mobile non è preview
⚠ Navigation dock non è preview
⚠ Dati evento resta separato dalla Sintesi
⚠ “Da verificare” resta ancora interno alla Sintesi
⚠ hint bloccanti / warning informativi / suggestion visuali non sono ancora separati in stati autonomi
✔ rendering progressivo dell’input evento normale ridotto tramite UI Readiness
⚠ micro-flash feedback project/entity ancora presente, ma esterno alla preview
⚠ “modifica” generico non ancora riconosciuto come guida edit, residuo Command Intent
⚠ Command Intent è separato dalla preview ma non esiste ancora un input analysis model unico
⚠ ui_visibility_state non è Input Analysis Model completo
⚠ input_analysis_result non è ancora Input Analysis Model completo
✔ input_analysis_result è operativo come fonte UI controllata per gli Hidden principali del flow input
⚠ ui_visibility_state resta presente come residuo tecnico deprecabile
⚠ button_input_confirm.Disabled resta fuori da input_analysis_result
⚠ save readiness completa non è centralizzata
✔ label “Importo” non viene più usata per valori durata
✔ la riga valore mostra “Durata” per unità temporali ore/minuti
✔ la riga valore usa “Valore” come fallback per unità non riconosciute

------------------------------------------------
INPUT DELLA PREVIEW

Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot. Lo snapshot lega matching e contesto. IAR espone associazioni e readiness.

Hidden finale UX-R1 di host e Sintesi: `{{ !input_analysis_result.value?.analysis || input_analysis_result.value?.mode?.effectiveIsCommandFlow }}`. Non coincide con il solo canShowEventPreview. I gruppi restano indipendenti: Project `{{ !input_analysis_result.value?.analysis || !input_analysis_result.value?.readiness?.canShowEventPreview || !input_analysis_result.value?.association?.project?.requiresDecision }}`; Entity `{{ !input_analysis_result.value?.analysis || !input_analysis_result.value?.readiness?.canShowEventPreview || !input_analysis_result.value?.association?.entity?.requiresDecision }}`. Badge e spiegazioni confrontano i choiceValues correnti senza scrivere stato. I binding/stili nativi integrali sono in Architecture; il codice finale del renderer e dell’helper suggerimenti resta integralmente conservato in questa madre.



Nota Command Intent:

La preview NON deve usare command_intent_state come fonte di rappresentazione evento.

command_intent_state appartiene al container_command_intent.

La Sintesi è nascosta con analisi assente o effectiveIsCommandFlow. Una analisi presente ma non ancora confermabile deve restare rappresentabile. La visibilità delle schede decisionali resta separata e richiede canShowEventPreview e requiresDecision del livello. Il contesto edit e la command guard restano quelli canonici, senza nuovi override di readiness.

Nota:

command_intent_state resta la fonte funzionale del comando.
ui_visibility_mode / input_analysis_result governano la visibilità del flow input.

Nota UX Mobile Coherence Pass:

La preview NON legge:

- feedback_summary
- feedback_mode
- container_app_nav
- stato Dashboard
- Navigation dock
- command_intent_state come fonte evento

Motivo:

feedback_summary / feedback_mode appartengono al feedback post-save o post-create.
container_app_nav appartiene alla navigazione UI.
command_intent_state appartiene al container_command_intent.
La preview resta limitata alla rappresentazione dell’input evento interpretato.

Nota:

select1.value è la fonte runtime del type per la preview.

La preview può usare select1.value per rappresentare il type,
ma non scrive direttamente events.type.

La persistenza avviene solo nel confirm flow.

Dopo Match Engine Unification First Controlled Level:

project_state.data / entity_state.data forniscono:

- matches
- count
- hasMatch
- isAmbiguous
- singleMatch
- moreSpecificMatches
- hasMoreSpecificMatches

Dopo Project / Entity Create Suggestion First Controlled Level:

create_suggestion_state.data fornisce:

- project.noMatch
- project.shouldShowNoMatchHint
- project.shouldSuggestCreate
- project.candidateName
- project.draftName
- project.baseName
- project.requiresUserOverride
- entity.noMatch
- entity.shouldShowNoMatchHint
- entity.shouldSuggestCreate
- entity.candidateName
- entity.draftName
- entity.baseName
- entity.requiresUserOverride

Nota post G22:

requiresUserOverride viene usato da preview_analysis_state per mostrare
warning mirati nella card Da verificare quando esiste già una selezione
attiva ma l’input suggerisce una nuova associazione più specifica.

requiresUserOverride non salva dati e non blocca Conferma.

---

Fonte strutturata nella fotografia storica:

```js
ui_state.parsed = {
  amount,
  unit,
  event_date
}
```

Il renderer Q2/T2 usa `analysis_snapshot.value?.parsed`. Le fonti elencate qui sotto appartengono alla fotografia precedente.

Fonti ancora multiple:

parsed data
raw input
match state project/entity
select values
select1.value
create_suggestion_state
command_intent_state
dismissed state project/entity
local label logic
local hint logic
command UI logic
ui_visibility_mode
ui_visibility_state residuo tecnico deprecabile
preview_analysis_state
input_analysis_result

Conseguenza:

✔ dati principali coerenti con save flow
⚠ preview ancora dipendente da più fonti
✔ matching project/entity più coerente con select/confirm
⚠ preview ancora dipendente da più fonti
⚠ possibile incoerenza visuale su hint non matching
⚠ possibile divergenza tra dato interno e formattazione mostrata
✔ command intent separato dal salvataggio evento
✔ preview_analysis_state introdotto come fonte hint/status della Sintesi
✔ input_analysis_result introdotto come layer compositivo raw / selection / effective
✔ input_analysis_result ora fonte UI controllata per gli Hidden principali del flow input
⚠ input analysis model completo non implementato
⚠ ui_visibility_state resta residuo tecnico deprecabile
⚠ esistono ancora più helper specializzati, ma input_analysis_result ne compone una parte

OUTPUT DELLA PREVIEW

Output UI composto da:

- card Sintesi
- labelStyled
- stato OK / Verifica / Attenzione
- righe dati:
  - Tipo
  - Data
  - riga valore con label semantica:
    - Importo per euro
    - Durata per ore/minuti
    - Valore per fallback non riconosciuti
  - Progetto
  - Entità
- micro-azioni visive:
  - Cambia
  - Scegli
- card Da verificare, se necessaria
- warning G22 “Associazione progetto/entità da controllare”, se presente match + suggestion extension
- notice associazioni mancanti, se necessario

Non include:

- container_command_intent
- txt_command_intent_title
- txt_command_intent_description
- txt_command_edit_steps
- input_command_project_name
- input_command_entity_name
- btn_command_create_project
- btn_command_create_entity
- btn_command_go_events

Non include inoltre:

- ui_visibility_mode
- ui_visibility_state
- input_analysis_result
- preview_analysis_state

Nota:

preview_analysis_state non è output preview.
È il layer read-only che prepara hint/status/missing association per la Sintesi.

input_analysis_result non è output preview.
È il layer compositivo che decide parte della readiness/visibility UI.

ui_visibility_state non è output preview.
È un residuo tecnico deprecabile e non governa più gli Hidden principali migrati.

Nota:

Le micro-azioni “Cambia” / “Scegli” sono solo indicatori visivi.

Non sono ancora cliccabili.

Possibili comportamenti futuri:

- focus campo relativo
- scroll verso Dati evento
- highlight temporaneo select
- apertura dropdown solo se Retool lo consente stabilmente

Container suggestion separato:

create_suggestion_hint
azioni Crea progetto / Crea entità / Ignora
micro-editor project/entity

Dopo UX Mobile Coherence Pass:

Il container suggestion è stato rifinito graficamente,
ma resta separato dalla Sintesi.

La suggestion create continua a non essere dato preview persistito.

Nota:

questi elementi sono collegati alla preview UX,
ma non fanno parte della stringa `labelStyled`.

La suggestion create è UI di supporto,
non dato preview persistito.

Container command separato:

container_command_intent
azioni Crea progetto / Crea entità / Vai agli eventi
input_command_project_name
input_command_entity_name

Dopo Command Intent — Create Project / Entity:

Il container_command_intent è stato introdotto per evitare che
i comandi puri vengano trattati come eventi.

Dopo Input Analysis Result Controlled UI Consumption, questa sostituzione è coordinata da:

- ui_visibility_mode
- input_analysis_result.readiness.canShowCommandContainer
- input_analysis_result.readiness.canShowEventPreview
- input_analysis_result.readiness.canShowEventData

button_input_confirm.Hidden è stato migrato a input_analysis_result.readiness.canShowConfirm.
button_input_confirm.Disabled e payload restano fuori dalla migrazione.

Risultato:

- meno flash tra evento e command
- meno rendering progressivo
- Hidden principali più centralizzati

Il command container non fa parte della stringa labelStyled.

Regola:

container_command_intent sostituisce Sintesi evento e Dati evento
quando l’input è un comando puro.

La UI command è supporto operativo controllato,
non dato preview persistito.

Formato:

[labelStyled]
[typeBadge]
[hint]

Join:

.filter(Boolean).join("\n")

Output visivo attuale:

amount
unit
type / typeBadge
label
eventuale data
eventuale project/entity
eventuale hint

Nota:

Il dato interno resta numerico e non localizzato.

La visualizzazione viene formattata solo nella preview.

Esempio durata normalizzata:

Dato interno:

amount: 150
unit: minuti

raw_input:

2h30 rendering

Preview attuale:

Esempio storico della Sintesi precedente a M06 — 2 ore 30 minuti • rendering
Normalizzato: 150 minuti

DB:

amount 150
unit minuti

Regola:

la durata viene salvata come minuti canonici.
La forma umana è solo visuale.
raw_input conserva la forma originaria inserita dall’utente.

Esempio type classification:

Dato interno parsing:

amount: 150
unit: minuti

raw_input:

2h30 rendering

select1:

Tempo

Preview:

Esempio storico della Sintesi precedente a M06 — 2 ore 30 minuti • rendering
Normalizzato: 150 minuti
typeBadge / select1: Tempo

DB dopo confirm:

type Tempo
amount 150
unit minuti

Regola:

la preview rappresenta il type corrente,
ma non salva direttamente il dato.

Esempio command generico:

raw_input:

crea

Preview evento:

non mostrata

Command container:

guida con esempi di creazione progetto / entità

DB:

nessun evento salvato

---

Esempio create project:

raw_input:

crea progetto Villa Nuova

Preview evento:

non mostrata

Command container:

riepilogo progetto + CTA Crea progetto

Azione:

btn_command_create_project
→ insert_project

DB:

nuovo record in projects
nessun evento salvato

---

Esempio create entity:

raw_input:

crea entità Patrizio

Preview evento:

non mostrata

Command container:

riepilogo entità + CTA Crea entità

Azione:

btn_command_create_entity
→ insert_entity

DB:

nuovo record in entities
nessun evento salvato

---

Esempio elemento già presente:

raw_input:

crea progetto villa

Preview evento:

non mostrata

Command container:

Elemento già presente

Azione:

nessun bottone crea

DB:

nessuna duplicazione
nessun evento salvato

---

Esempio guida modifica evento:

raw_input:

modifica evento

Preview evento:

non mostrata

Command container:

guida operativa + CTA Vai agli eventi

Azione:

btn_command_go_events
→ Lista eventi

DB:

nessuna modifica
nessun evento salvato

------------------------------------------------
COMMAND INTENT E PREVIEW
------------------------------------------------

Il nodo Command Intent — Create Project / Entity ha introdotto
un layer UI separato dalla Sintesi.

Componenti coinvolti:

- command_intent_state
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

Regola principale:

la preview non deve competere con il command intent.

Dopo Input Analysis Result Controlled UI Consumption,
questa regola viene applicata tramite input_analysis_result.readiness.

Pattern:

evento ordinario:
- effectiveFlowType = event
- canShowEventPreview = true
- canShowCommandContainer = false
- canShowEventData = true

command:
- effectiveFlowType = command
- canShowEventPreview = false
- canShowCommandContainer = true
- canShowEventData = false

edit:
- effectiveFlowType = edit
- command raw può essere true
- command effective viene soppresso
- event flow resta prevalente

input vuoto in edit:
- canShowEventPreview = false
- canShowEventData = false
- canShowConfirm = false
- Annulla modifica resta visibile tramite input_analysis_result

Nota:

button_input_confirm.Hidden è governato da input_analysis_result.
`Disabled` resta una proprietà del pulsante. Il payload è costruito dal coordinatore.

Se l’input è un evento ordinario:

- mostra Sintesi
- mostra eventuale Da verificare
- mostra suggestion container se necessario
- mostra Dati evento
- `button_input_confirm` delega `begin` a `confirm_event`

Se l’input è comando puro:

- nasconde Sintesi
- nasconde Dati evento
- nasconde suggestion container evento se necessario
- mostra container_command_intent
- usa azioni command dedicate
- non salva eventi

---

Casi gestiti:

crea
→ guida con esempi
→ nessuna preview evento

crea progetto
→ input_command_project_name
→ nessuna preview evento

crea progetto [nome]
→ riepilogo command
→ btn_command_create_project
→ nessuna preview evento

crea entità
→ input_command_entity_name
→ nessuna preview evento

crea entità [nome]
→ riepilogo command
→ btn_command_create_entity
→ nessuna preview evento

crea progetto villa
→ Elemento già presente
→ nessun bottone crea
→ nessuna preview evento

modifica evento
→ guida step
→ btn_command_go_events
→ nessuna preview evento

---

Nota:

Command Intent non rende la preview più pura.
La separa solo dal caso comando puro.

La preview resta ibrida per gli input evento ordinari.

------------------------------------------------
UI READINESS / INPUT ANALYSIS RESULT E PREVIEW
------------------------------------------------

Il nodo UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
ha introdotto un primo layer read-only di visibilità UI.

Successivamente, il nodo INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS
ha migrato una prima parte della visibilità UI verso input_analysis_result.

Il nodo INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
ha completato la migrazione degli Hidden principali del flow input a input_analysis_result.

Componenti coinvolti:

- ui_visibility_mode
- ui_visibility_state residuo tecnico deprecabile
- preview_analysis_state
- input_analysis_result

Ruolo:

stabilizzare quando mostrare Sintesi, command container, suggestion,
Dati evento, input container, loading, cancel e Conferma Hidden.

---

ui_visibility_mode:

- Variable Retool
- valori:
  - empty
  - event
  - command
- aggiornata da trigger_parse_debounced
- serve solo come latch UI
- non salva dati
- non sostituisce command_intent_state

---

ui_visibility_state:

- Transformer Retool legacy/residuo
- precedentemente aggregatore read-only di visibilità
- non è più letto da input_analysis_result
- non governa più gli Hidden principali migrati
- non modifica il contenuto della Sintesi
- non modifica labelStyled
- non modifica hint
- non modifica highlight
- non modifica parser
- non modifica matching
- non modifica create_suggestion_state
- non modifica command_intent_state
- non modifica DB
- non costruisce payload
- non va eliminato fuori da cleanup dedicato

---

input_analysis_result:

- Transformer Retool compositivo read-only
- fonte UI controllata per gli Hidden principali del flow input
- legge preview_analysis_state
- espone readiness / visibility
- espone raw / selection / effective
- non salva dati
- non costruisce payload
- non sostituisce parser, matching, suggestion, command, select o save flow

Componenti ora governati da input_analysis_result:

- sintesi.Hidden
- container_command_intent.Hidden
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

Readiness principali:

- canShowEventPreview
- canShowCommandContainer
- canShowAssociationSuggestions
- canShowEventData
- canShowConfirm

Regola Conferma:

- canShowConfirm = visibilità bottone Conferma
- canConfirm = readiness funzionale
- button_input_confirm.Disabled = guard funzionale separata
- forma dei dati evento invariata in questa fotografia di visibilità; in N21/B2-R01 il Click aggiunge il preflight e il PATCH riceve l’UUID evento in `confirm_event_id`

Componenti NON migrati perché routing principale app:

- container_home.Hidden
- container_feedback.Hidden
- container_events_list.Hidden

Regola:

ui_state.view = routing principale app
input_analysis_result = readiness / visibility flow input
ui_visibility_mode = latch empty / event / command

Risultati:

✔ Sintesi mostrata solo nel flow evento
✔ Sintesi nascosta nel flow command
✔ container command mostrato in modo più stabile
✔ Dati evento nascosti nel flow command
✔ Conferma evento nascosta nel flow command
✔ container vuoto durante digitazione risolto
✔ flash input flow ridotto
✔ bottom bar flash risolto tramite container_app_nav
✔ Hidden principali migrati a input_analysis_result
✔ edit mode + input vuoto stabilizzato
✔ Home idle container nascosti durante edit mode
✔ Dati evento / Sintesi / Conferma nascosti con edit input vuoto
✔ Annulla modifica visibile con edit input vuoto
✔ notice associazioni mancanti resa coerente con presenza reale dei suggerimenti
✔ nessun loop input_analysis_result / ui_visibility_state
✔ save flow invariato

Limiti:

⚠ la Sintesi resta ibrida nel contenuto
⚠ hint/warning restano embedded
⚠ “Da verificare” resta interno alla Sintesi / card collegata
⚠ input_analysis_result non è Input Analysis Model completo
⚠ button_input_confirm.Disabled non è migrato
⚠ save readiness completa non centralizzata
⚠ ui_visibility_state resta presente fisicamente come residuo tecnico
⚠ label “Importo” ancora usata anche per valori durata

COMPONENTI LOGICI INTERNI

La preview contiene attualmente:

Solo per input evento ordinari.

Per command intent, questi componenti devono essere bypassati
o nascosti lato UI.

VALUE BUILDER

costruzione amount + unit
lettura da analysis_snapshot.parsed validato
formattazione visuale italiana

Gestione formati:

euro
minuti
durate normalizzate

Funzioni introdotte:

- formatAmountIT
- formatUnitIT
- formatDurationHumanIT
- formatDurationMinutesIT

Comportamento:

- euro → simbolo €
La Sintesi M06 mostra il testo integrale, l’anno e la misura risolta. Per gli euro usa la virgola, almeno due decimali e le ulteriori cifre significative del valore, senza separatore delle migliaia. Esempi validi sono 1500,50 € e 12,3456 €. Una durata di 150 minuti appare come 150 minuti.
- nessun separatore delle migliaia nel valore mostrato
- durata in minuti interi
- virgola italiana nei decimali
- singolare/plurale unit gestito

Esempi M06

1500 euro → 1500,00 €

1.500,50 euro → 1500,50 €

18min → 18 minuti

1ora → 60 minuti

1 ora e 15 minuti → 75 minuti

2h30 → 150 minuti
2,7 ore → 162 minuti

Nota:

il value builder non modifica ui_state.parsed
e non modifica il dato salvato.

Il valore mostrato deriva dalla misura risolta. Con 2h30 rendering la riga della durata indica 150 minuti.

Nota post PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT:

La riga valore della card Sintesi usa ora una label derivata da parsed.unit.

Regola runtime:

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

DATE FORMATTER
M06 mostra la data civile con l’anno.
mesi localizzati

TYPE DISPLAY / SELECT1 SUPPORT

La preview utilizza select1.value come fonte runtime del type.

select1 è il componente UI Select dedicato alla classificazione base.

Valori attuali:

- Evento
- Tempo
- Spesa
- Incasso

Relazione con Type Classification Base:

parsed.unit = minuti
→ select1 = Tempo

euro + keyword controllate di uscita
→ select1 = Spesa

euro + keyword controllate di entrata
→ select1 = Incasso

euro senza direzione chiara
→ select1 = Evento

segnali contrastanti
→ select1 = Evento

nessuna unit significativa
→ select1 = Evento

Esempi:

2h30 rendering
Esempio storico della Sintesi precedente a M06 — → preview durata: 2 ore 30 minuti
→ select1: Tempo

20 euro spesa materiale
→ preview amount: 20,00 €
→ select1: Spesa

20 euro incasso cliente
→ preview amount: 20,00 €
→ select1: Incasso

20 euro materiale
→ preview amount: 20,00 €
→ select1: Evento

Nota:

la preview non decide autonomamente il type.
La logica è nel Default value del componente select1.

La preview mostra/supporta lo stato risultante.

LABEL CLEANING — STORICO ANTERIORE A M06

Operazioni:

- normalizzazione testo
- separazione simboli (€)
- gestione unit compatte
- rimozione amount + unit già rappresentati dal value
- rimozione date già parse
- compressione spazi
- preservazione numeri semantici
- ricomposizione parola + numero
- rimozione durate composte già normalizzate
- rimozione forme compatte tipo 2h30
- rimozione residui congiunzione e/ed

Aggiornamenti Preview Alignment Base:

✔ rimozione migliorata di euro separati e compatti  
✔ rimozione migliorata di ore separate e compatte  
✔ rimozione migliorata di minuti separati e compatti  
✔ corretto bug "minuti" → "uti"  
✔ preservato caso "villa 2"  
✔ label più coerente con ui_state.parsed 
✔ durate composte rimosse dopo Duration Normalization  
✔ forme compatte 2h30 / 2 h 30 rimosse dalla label  
✔ residui “e/ed” rimossi dopo cleaning durata  
✔ gestione € prima del numero corretta  
✔ bug duplicazione €500 risolto   

Esempi:

1.500,50 euro materiale
→ 1.500,50 € • materiale

18 minuti test
→ 18 minuti • test

18min test
→ 18 minuti • test

1 ora e 15 minuti sopralluogo
→ 1 ora 15 minuti • sopralluogo
→ Normalizzato: 75 minuti

2h30 rendering
→ 2 ore 30 minuti • rendering
→ Normalizzato: 150 minuti

2 ore e 30 minuti rendering
→ 2 ore 30 minuti • rendering
→ Normalizzato: 150 minuti

villa 2 mario
→ villa 2 mario

€500 acconto alfie mario rossi
→ 500,00 € • acconto alfie mario rossi

Nota:

il label cleaning resta visuale,
embedded nella sintesi e non persistito.

TOKEN LOGIC
split parole
recombine parola + numero
(es: "villa 2")
limitazione lunghezza label

LABEL BUILDING

Struttura:

MAIN:

[data] • [value] • [primary]

oppure, senza amount/unit:

[data] • [primary]

Output:

labelFull / labelStyled

Aggiornamento:

La Sintesi M06 mostra la data su una riga dedicata e conserva il testo integrale.

Esempio:

6/4/26 inseminazione alfie
→ 6 apr • inseminazione alfie

HIGHLIGHT ENGINE

evidenzia:

entity → verde (#059669)
project → blu (#2563eb)

Fonte dati dopo Match Engine Unification First Controlled Level:

analysis_snapshot.value?.project.matches
analysis_snapshot.value?.entity.matches

---

Comportamento:

- project evidenziati dai matches di project_state
- entity evidenziate dai matches di entity_state
- quando possibile viene evidenziato il nome completo
- la preview non calcola più detection locale come fonte decisionale matching

Esempio:

villa 2 mario
→ villa 2 evidenziato come project
→ mario evidenziato come entity

---

Protezione:

escape regex

---

Token tecnici esclusi:

- ora
- ore
- h
- min
- minuto
- minuti
- euro
- eur
- giorno
- giorni
- settimana
- settimane
- giornata
- giornate

Funzioni runtime ancora presenti:

previewStopTokens
getPreviewTokens

Nota:

questo filtro resta utile per evitare highlight impropri
su unità tecniche o parole non rilevanti.

Dopo Match Engine Unification,
l’highlight project/entity legge però i matches da:

- analysis_snapshot.value?.project.matches
- analysis_snapshot.value?.entity.matches

La preview non usa più detection locale come fonte decisionale matching.

HINT SYSTEM

Nota post Preview Analysis State:

La logica hint/status principale della Sintesi è stata raccolta a primo livello in preview_analysis_state.

preview_analysis_state espone:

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

La Sintesi legge questi valori per costruire la card Da verificare,
lo status e le notice collegate.

La Sintesi resta comunque responsabile del rendering HTML finale.

Basato su:

- analysis_snapshot.value?.project
- analysis_snapshot.value?.entity
- parsed.unit
- select1.value
- contenuto testo
- condizioni locali preview

---

TIPI DI HINT:

AMBIGUITÀ MATCHING:

entity_state.isAmbiguous = true
e select_entity vuoto
→ "⚠️ Più entità trovate"

project_state.isAmbiguous = true
e select_project vuoto
→ "⚠️ Più progetti trovati"

------------------------------------------------
STRUTTURA UX MOBILE DELLA SINTESI
------------------------------------------------

Durante UX Mobile Coherence Pass, la Sintesi è stata confermata come card strutturata.

Struttura:

- intestazione Sintesi
- indicatore stato: Da completare per scelte richieste mancanti, Da verificare per readiness/avvisi, OK soltanto quando le condizioni effettive sono soddisfatte
- frase interpretata
- righe dati:
  - Tipo
  - Data
  - Importo / Durata / Valore in base all’unità rilevata
  - Progetto
  - Entità
- associazioni rappresentate secondo IAR e decisioni contestuali correnti; nessun secondo controllo HTML o microazione Cambia/Scegli operativa. Le Select native inline e «Modifica associazioni» sono i controlli effettivi.

Regola:

La Sintesi rappresenta ciò che LOGOS ha interpretato.

Non decide cosa salvare.

Il builder unico in confirm_event usa snapshot.parsed, select1/input_raw vincolati al contesto e finalAssociationId per entrambe le FK. La Sintesi rappresenta questi dati e le decisioni, non li persiste.

La Sintesi non è una form.

Nota post PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT:

La riga valore della Sintesi non usa più una label fissa “Importo”.

Comportamento consolidato:

- parsed.unit = euro → label Importo, icona €
- parsed.unit = ore / minuti → label Durata, icona temporale
- altro valore non riconosciuto → label Valore, icona neutra

La modifica è solo visuale / micro-copy.

Non modifica:

- parser
- duration normalization
- type classification
- matching
- input_analysis_result
- preview_analysis_state
- button_input_confirm
- payload
- insert_event / update_event
- DB

------------------------------------------------
CARD “DA VERIFICARE”
------------------------------------------------

Durante UX Mobile Coherence Pass, gli hint operativi sono stati confermati
come blocco separato dalla Sintesi.

Ruolo:

- mostrare controlli richiesti
- evidenziare ambiguità
- evidenziare warning non bloccanti
- guidare l’utente verso Dati evento

Esempi:

- Più entità trovate
- Più progetti trovati
- Definisci spesa o incasso
- Associazione progetto da controllare
- Associazione entità da controllare
- Normalizzato: X minuti
- Durata ambigua

Regola:

La Sintesi mostra cosa LOGOS ha interpretato.
La card Da verificare mostra cosa l’utente deve controllare.

Nota post UI Readiness:

La card Da verificare resta collegata alla Sintesi/event flow.
Non è stata trasformata in un modello hint autonomo.

La sua visibilità può essere coordinata dal flow event,
ma il contenuto e la logica interna restano parte del Preview System.

Decisione:

Non è stata creata una tab Ambiguità.
La separazione resta una card visibile solo quando serve.

Nota post Preview Analysis State:

La logica che decide se esistono hint, warning, ambiguità o stati “Da verificare”
è stata spostata a primo livello in preview_analysis_state.

La card resta visualmente nella Sintesi,
ma la fonte logica primaria non è più interamente embedded nel codice Sintesi.

Da N21 il transformer fornisce anche avvisi di Stato e alternativi. La card riusa la resa di Sintesi con escaping per nome e messaggio. I controlli G22 continuano a distinguere nome risolto dall’UUID e testo della candidate.

Nota post G22:

La card Da verificare segnala anche il rischio decisionale nei casi:

match presente + suggestion extension

Nota temporale: gli esempi G22 seguenti conservano gli output originari, prima di N21. Villa Sierri con varianti già presenti segue oggi il caso di ambiguità descritto in Guida associazione N21. Il nome selezionato e la guardia G22 rispettano il contratto N19; il residuo status OK/card Da verificare (G35) resta aperto.

Esempi:

Associazione progetto da controllare
Villa selezionato · testo letto: Villa Sierri

Associazione entità da controllare
Mario selezionata · testo letto: Mario Giordano

Questi warning sono non bloccanti.

La card Da verificare non propone direttamente l’azione di creazione.
L’azione resta nel container Suggerimenti associazione.

Residui:

status OK + card Da verificare può ancora produrre incoerenza semantica.
Questo è tracciato come futuro Status Semantics Alignment.

Il balloon blu “Manca progetto / Manca entità” può risultare ridondante
rispetto al container Suggerimenti associazione in alcuni casi.
Questo è tracciato come futuro Preview / Missing Association Notice Cleanup.

------------------------------------------------
NOTICE ASSOCIAZIONI MANCANTI
------------------------------------------------

Durante UX Mobile Coherence Pass è stato confermato il notice informativo
quando mancano progetto e/o entità ma non c’è ambiguità bloccante.

Esempi:

- Manca un progetto e un’entità
- Manca un progetto
- Manca un’entità

Testo dinamico dopo Input Analysis Result Controlled UI Consumption:

Se i suggerimenti operativi sono visibili:

“Puoi selezionare i dati nei campi sotto o usare i suggerimenti.”

Se i suggerimenti operativi non sono visibili:

“Puoi selezionare i dati nei campi sotto.”

Regola:

Il notice NON compare in presenza di ambiguità bloccante.

Motivo:

In presenza di ambiguità, la priorità comunicativa resta la card Da verificare.

Decisione:

Il notice resta nella Sintesi perché collega:

- interpretazione
- suggestion container
- Dati evento

Decisione consolidata:

missing association notice
≠
suggestion operativa

La Sintesi può mostrare che manca un progetto o un’entità
anche quando create_suggestion_state non produce contenuti operativi.

In quel caso:

- non si forza il container suggestion a comparire
- si evita un container vuoto
- il testo della notice non promette suggerimenti non presenti

Fonte per la presenza reale dei suggerimenti:

input_analysis_result.readiness.canShowAssociationSuggestions

---

SUGGESTION CREATE:

create_suggestion_state può produrre hint/azioni di creazione, ad esempio:

- Nessun progetto associato
- Nessuna entità associata
- Crea progetto “Villa Sierri 15”
- Crea entità “Referente Kappa”

Nota post G22:

Nel caso match presente + suggestion extension, il container Suggerimenti associazione
mostra solo l’azione disponibile.

Esempi:

- Possibile nuovo progetto: Villa Sierri
- Possibile nuova entità: Mario Giordano

Non deve duplicare la selezione corrente già mostrata in Da verificare.

Ruoli consolidati:

Da verificare:
segnala il rischio decisionale.

Suggerimenti associazione:
propone l’azione disponibile.

Questi non sono semplici hint informativi.

Sono suggestion create, cioè azioni guidate.

Differenza:

HINT INFORMATIVO:

- segnala uno stato
- non apre insert
- non modifica DB
- non modifica select

Esempi:

- Esistono progetti più specifici
- Esistono entità più specifiche
- Normalizzato: 150 minuti

SUGGESTION CREATE:

- propone una possibile azione
- può aprire micro-editor
- può eseguire insert_project / insert_entity
- richiede conferma utente
- non salva evento automaticamente

Esempi:

- Crea progetto Villa Sierri 15
- Crea entità Referente Kappa

Distinzione da Command Intent:

create_suggestion_state opera dentro il flow evento ordinario.

Esempio:

30 euro spesa villa nuova
→ evento ordinario
→ possibile suggestion progetto
→ eventuale creazione inline
→ poi Conferma evento

command_intent_state opera fuori dal flow evento ordinario.

Esempio:

crea progetto Villa Nuova
→ comando puro
→ container_command_intent
→ insert_project
→ nessun evento salvato

Regola:

Le due UI non devono competere.

- suggestion container = supporto associazione evento
- command container = comando strutturale puro

Dopo UI Readiness:

container_association_suggestions viene mostrato/nascosto tramite:

input_analysis_result.readiness.canShowAssociationSuggestions

Questo riduce la competizione visuale con:

- container_command_intent
- Sintesi
- Dati evento

Ma non modifica create_suggestion_state.

---

G22 — MATCH PRESENT / USER OVERRIDE:

Quando esiste già una selezione attiva ma l’input suggerisce una nuova
associazione più specifica, la card Da verificare mostra un warning mirato.

Fonte:

create_suggestion_state.data.project.requiresUserOverride
create_suggestion_state.data.entity.requiresUserOverride

Project:

project.requiresUserOverride = true, selectedProject risolto e candidateName presente, con le guardie preesistenti
→ "ℹ️ Associazione progetto da controllare"

Action / dettaglio:

[selectedProject] selezionato · testo letto: [candidateName]

Entity:

entity.requiresUserOverride = true, selectedEntity risolto e candidateName presente, con le guardie preesistenti
→ "ℹ️ Associazione entità da controllare"

Action / dettaglio:

[selectedEntity] selezionata · testo letto: [candidateName]

Esempi storici G22: selezioni e output originari conservati; non sostituiscono il contratto corrente N19.

Esempio project:

20 euro villa sierri
→ select_project = Villa
→ candidateName = Villa Sierri
→ Da verificare:
  Associazione progetto da controllare
  Villa selezionato · testo letto: Villa Sierri

Esempio entity:

20 euro mario giordano
→ select_entity = Mario
→ candidateName = Mario Giordano
→ Da verificare:
  Associazione entità da controllare
  Mario selezionata · testo letto: Mario Giordano

Regole:

- warning non bloccante
- Conferma resta attiva
- select_project / select_entity restano valorizzate
- suggestion ignorata non blocca il salvataggio
- payload invariato
- save flow invariato

MATCH PIÙ SPECIFICI — STATO POST G22:

entity_state.hasMoreSpecificMatches / project_state.hasMoreSpecificMatches
restano segnali informativi del Match Engine.

Tuttavia, il vecchio warning generico:

- "ℹ️ Esistono entità più specifiche"
- "ℹ️ Esistono progetti più specifici"

non è più usato come segnale principale per i casi G22.

Motivo:

hasMoreSpecificMatches indica solo che nel DB esistono record più specifici.
Non indica necessariamente che l’input corrente stia chiedendo una nuova
associazione più specifica.

Per i casi G22 il segnale corretto deriva da:

create_suggestion_state.requiresUserOverride

---

ECONOMICO / TYPE:

ℹ️ Definisci spesa o incasso

Usato quando:

- è presente euro
- manca una direzione economica chiara
- select1 resta Evento
- l’utente deve scegliere manualmente Spesa o Incasso

---

TEMPO:

ℹ️ Normalizzato: X minuti

⚠️ Durata ambigua: specifica ore/minuti per salvarla come tempo analizzabile

---

Caratteristiche:

✔ hint matching project/entity alimentati da state  
✔ hint ambiguità matching bloccanti finché non risolti  
✔ hint match più specifici informativi e non bloccanti  
✔ hint rossi spariscono se l’utente risolve manualmente l’ambiguità  
✔ hint duration/type ancora embedded nella preview  
✔ controllo utente preservato  

---

Aggiornamento Duration Normalization Base:

- il vecchio hint generico “Verifica durata” è stato superato
- le durate certe mostrano il valore tecnico normalizzato
- giorni/settimane mostrano hint ambiguità

---

Aggiornamento Type Classification Base:

- select1 è allineato a ui_state.parsed.unit
- le durate certe con unit = minuti impostano Tempo
- euro + keyword controllate imposta Spesa o Incasso
- euro senza direzione chiara resta Evento
- la preview può guidare l’utente alla scelta manuale
- il type viene poi salvato dal confirm flow

---

Aggiornamento Match Engine Unification First Controlled Level:

- hint matching project/entity derivano da project_state/entity_state
- hint ambiguità derivano da isAmbiguous
- hint più specifici derivano da hasMoreSpecificMatches
- preview non ricalcola matching decisionale
- il pass storico allineò il blocco alle ambiguità non risolte. La Draft applica il [Disabled T3](LOGOS_RETOOL_RUNTIME_REAL.md#guardie-dei-campi-t3). La chiave presente blocca Conferma, mentre gli altri campi interessati controllano esplicitamente il valore false.

La gerarchia e gli ordinali attuali sono nel [registro dei componenti T3](04_LOGOS_Retool_Architecture.md#componenti-e-posizioni-t3). Le posizioni degli export precedenti conservano valore storico.

Limite:

non esiste ancora un hint engine globale separato.

Nota post Preview Analysis State / Input Analysis Result:

preview_analysis_state ha separato a primo livello la logica hint/status dalla Sintesi,
ma non ha trasformato la Sintesi in view pura.

input_analysis_result legge preview_analysis_state e ne usa lo stato dentro la propria composizione.

Il nodo Input Analysis Result Controlled UI Consumption ha agito sul livello di visibilità e readiness parziale:

- mostrare/nascondere Sintesi
- mostrare/nascondere suggestion container
- mostrare/nascondere Dati evento
- mostrare/nascondere command container
- allineare micro-copy della notice associazioni mancanti

Restano ancora fuori:

- button_input_confirm.Disabled
- save readiness completa
- separazione finale della card “Da verificare”
- Status Semantics Alignment
- Event Data Label Semantic Alignment

Nota post Visibility Migration Completion:

La migrazione degli Hidden principali a input_analysis_result non modifica il contenuto degli hint,
ma stabilizza quando la Sintesi, Dati evento, suggestion container e Conferma Hidden vengono mostrati.

Il residuo principale non è più “quando mostrare”,
ma “cosa mostrare” e con quale semantica.

Residuo osservato:

2h30 rendering lavoro
→ label Dati evento “Importo” anche se il valore rappresenta durata

Nodo futuro candidato:

PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT

Per completare davvero il modello preview/hint serve ancora un nodo dedicato:

PREVIEW MODEL / HINT STATE CONSOLIDATION

Aggiornamento Project / Entity Create Suggestion First Controlled Level:

- no-match project/entity può generare suggestion create
- suggestion create non è salvataggio evento
- suggestion ignorata non blocca conferma
- project/entity ambigui non mostrano create suggestion per quel layer
- project/entity mancanti non bloccano conferma
- entity autofill controlled minimal precompila input_new_entity_name, ma non è preview

COMPORTAMENTO MATCHING IN PREVIEW

### Guida associazione N21

`preview_analysis_state` legge i match canonici, gli UUID effettivi delle Select, il contesto edit e le suggestion. Con ambiguità irrisolta usa `matches` e preserva il blocco già previsto dal contratto. Con match unico descrive INACTIVE come esistente ma inattivo e NULL come Stato non definito. Se l’UUID selezionato è la stessa FK storica in edit, omette l’avviso di nuova associazione vietata. Le varianti di un match unico vengono annotate se manca la scelta o se la scelta coincide col match. Senza selezione e senza match unico, il prefisso del Project può alimentare un avviso informativo.

Per ogni elenco deduplica per UUID, ordina prima gli ACTIVE e mostra fino a cinque nomi con disponibilità e conteggio degli altri. Suggerisce l’uso della Select se c’è almeno un’ACTIVE; altrimenti rimanda allo Stato nelle Anagrafiche. In `sintesi.value` nomi, etichette di selezione e testi degli avvisi sono sottoposti a escaping HTML. L’evidenziazione usa regex con nome escaped e lavora sui segmenti testuali; il markup viene creato soltanto nel rendering. Il delta non estende le garanzie di sicurezza a campi estranei alla modifica.

| Caso | Esito applicativo |
| --- | --- |
| Mario e varianti | Match esistente NULL; Mario Rossi e Mario Rossi Alfredo leggibili come indisponibili. Nessun UUID preselezionato. |
| Aurora Nord / Sud | INACTIVE e NULL distinti; Select nuova vuota. Aurora ACTIVE resta preselezionabile. |
| Cucciolata Marzo | 2025 e 2026 informative. Nessuna preselezione o invito a creare il Project incompleto. |
| Villa Sierri / Casa Mar | Ambiguità canonica e nomi pertinenti in Da verificare. Casa Mare esatta conserva il default ACTIVE. |
| Cliente Test | Due UUID distinti, etichette con suffisso UUID e disponibilità come da Stato. |
| Edit con FK storica | Prevenzione dell’avviso improprio verificata in simulazione UX; preservazione della FK dimostrata dal Gate B T05 per il percorso B2. |

Le associazioni restano facoltative secondo il contratto di Conferma. Preview e Sintesi non applicano nuovi vincoli di persistenza. [Riepilogo delle prove UX e dei viewport](LOGOS_RETOOL_RUNTIME_REAL.md#fotografia-n21--matching-preflight-e-ux-nella-draft-15-novembre-2026).

Nota canonica:

La fonte completa per la logica Match Engine project/entity è:

- 02_LOGOS_Match_Engine

Questo documento conserva il comportamento visuale della preview rispetto al matching:

- highlight project/entity
- hint ambiguità
- hint match più specifici
- separazione tra match visuale e decisione salvabile

Regola:

la preview rappresenta il match state.
La decisione finale resta nelle select.

La preview NON è fonte primaria di matching.

Dopo Match Engine Unification First Controlled Level:

✔ utilizza project_state/entity_state  
✔ evidenzia matches da match state  
✔ mostra ambiguità tramite isAmbiguous  
✔ mostra match più specifici tramite hasMoreSpecificMatches  
✔ non usa detection locale come fonte decisionale  
✔ resta supporto visuale alla scelta utente  

---

Regole generali:

count = 1
→ singleMatch
→ select_project/select_entity valorizzati
→ preview evidenzia match
→ conferma abilitata

count > 1
→ isAmbiguous
→ select vuota
→ hint rosso
→ conferma disabilitata finché l’utente non sceglie

count = 0
→ nessuna ambiguità
→ conferma non bloccata
→ possibile suggestion create tramite create_suggestion_state

hasMoreSpecificMatches = true
→ segnale informativo interno/non principale nei casi G22

match presente + suggestion extension
→ create_suggestion_state.requiresUserOverride = true
→ warning mirato in Da verificare
→ suggestion operativa nel container Suggerimenti associazione
→ Conferma resta attiva

---

Esempi:

villa 2 mario
→ project Villa 2
→ entity Mario
→ evidenza project/entity
→ conferma abilitata

mario
→ entity Mario
→ nessun warning G22 se l’input non suggerisce una nuova entità più specifica
→ conferma abilitata

villa
→ project Villa
→ nessun warning G22 se l’input non suggerisce un nuovo progetto più specifico
→ conferma abilitata

villa sierri
→ project Villa
→ create_suggestion_state.project.requiresUserOverride = true
→ Da verificare: Associazione progetto da controllare
→ Suggerimenti associazione: Possibile nuovo progetto Villa Sierri
→ conferma abilitata

mario giordano
→ entity Mario
→ create_suggestion_state.entity.requiresUserOverride = true
→ Da verificare: Associazione entità da controllare
→ Suggerimenti associazione: Possibile nuova entità Mario Giordano
→ conferma abilitata

alfie mario rossi
→ ambiguità reale entity
→ hint Più entità trovate
→ conferma disabilitata

---

Nota:

la preview rappresenta il match state,
ma non salva direttamente project/entity.

Il salvataggio avviene tramite:

select_project.value
select_entity.value

Dopo Project / Entity Create Suggestion:

se l’utente crea project/entity inline,
la select relativa viene valorizzata.

La preview continua comunque a non salvare direttamente project/entity.

------------------------------------------------
RELAZIONE CON CREATE SUGGESTION
------------------------------------------------

Nota canonica:

La fonte completa per create_suggestion_state nel contesto input è:

- 01_LOGOS_Input_System

La fonte completa per il wiring Retool del container suggestion e delle azioni inline è:

- 04_LOGOS_Retool_Architecture

Questo documento conserva il rapporto visuale tra Preview/Sintesi, notice associazioni mancanti e suggestion container.

Regola:

la suggestion create non è preview pura,
non è salvataggio evento
e non sostituisce select_project / select_entity.

La preview/sintesi convive con un container suggestion separato.

create_suggestion_state legge:

- input_raw
- project_state
- entity_state
- projects_list
- entities_list
- select_project
- select_entity

e produce suggestion controllate per project/entity.

---

PRINCIPIO:

Preview ≠ suggestion create.

La preview mostra ciò che il sistema ha interpretato.

La suggestion create propone un’azione possibile.

Nota post G22:

Quando una suggestion create nasce come extension di un match già selezionato,
la preview non deve trattarla come semplice no-match e non deve trasformarla
in ambiguità bloccante.

Classificazione:

MATCH PRESENT + SUGGESTION EXTENSION

Esempi storici G22: i valori baseName e gli output seguenti descrivono le prove originarie. N19 usa il nome effettivamente risolto dalla Select per guardia e avviso.

Esempio project:

20 euro villa sierri
→ project_state.singleMatch = Villa
→ create_suggestion_state.project.candidateName = Villa Sierri
→ create_suggestion_state.project.baseName = Villa
→ create_suggestion_state.project.requiresUserOverride = true

Output Preview:

Da verificare:
Associazione progetto da controllare
Villa selezionato · testo letto: Villa Sierri

Suggerimenti associazione:
Possibile nuovo progetto: Villa Sierri

Esempio entity:

20 euro mario giordano
→ entity_state.singleMatch = Mario
→ create_suggestion_state.entity.candidateName = Mario Giordano
→ create_suggestion_state.entity.baseName = Mario
→ create_suggestion_state.entity.requiresUserOverride = true

Output Preview:

Da verificare:
Associazione entità da controllare
Mario selezionata · testo letto: Mario Giordano

Suggerimenti associazione:
Possibile nuova entità: Mario Giordano

Regola:

La preview segnala il controllo.
La suggestion propone l’azione.
La select resta decisione finale salvabile.

Nota post Input Analysis Result:

container_association_suggestions.Hidden ora legge:

input_analysis_result.readiness.canShowAssociationSuggestions

Tuttavia il contenuto del container suggestion resta governato da:

create_suggestion_state

Regola:

input_analysis_result può decidere se mostrare il container,
ma non deve inventare contenuti operativi.

Se create_suggestion_state non produce contenuti,
il container non deve apparire vuoto.

La notice associazioni mancanti nella Sintesi resta informativa
e non equivale a una suggestion operativa.

---

ESEMPI:

1. Match informativo più specifico

input:

villa

preview/hint:

Esistono progetti più specifici

Comportamento:

- hint informativo
- nessun insert
- Conferma abilitata

2. Suggestion create project

input:

villa sierri 15 sopralluogo

container suggestion:

Crea progetto “Villa Sierri 15”

Comportamento:

- azione guidata
- richiede click utente
- insert_project solo dopo conferma
- evento non salvato automaticamente

3. Suggestion create entity

input:

villa sierri 15 sopralluogo referente kappa

container suggestion:

Crea entità “Referente Kappa”

Comportamento:

- input_new_entity_name può essere precompilato
- insert_entity solo dopo conferma
- evento non salvato automaticamente

4. No-match generico ignorato

input:

acquisto 50 euro materiale nuovo

container suggestion:

Nessun progetto associato
Nessuna entità associata

utente clicca Ignora

Comportamento:

- container suggestion nascosto
- preview resta valida
- Conferma abilitata
- evento salvabile con project_id/entity_id null

---

ENTITY AUTOFILL CONTROLLED MINIMAL

L’autofill entity:

- non è preview
- non è matching
- non è salvataggio
- non crea entità
- precompila solo input_new_entity_name

Esempio:

referente kappa
→ input_new_entity_name = Referente Kappa

Non viene usato per labelStyled
e non modifica raw_input.

RELAZIONE CON PARSING

Nota canonica:

La fonte completa per parser, normalization base,
duration normalization base e type classification base nel contesto input è:

- 01_LOGOS_Input_System

Questo documento conserva solo il rapporto tra dati parsati e rappresentazione visuale in preview.

Regola:

la Preview legge analysis_snapshot.parsed e select1.value,
ma non esegue parsing,
non normalizza il dato salvabile
e non scrive nel payload.

Parsing strutturato avviene ora in:

✔ parse_input_controlled

e, dopo correlazione, viene pubblicato dal solo trigger nel bundle con mirror compatibile:

Il parser propone i valori. Il risolutore confronta le singole misure e la data con la preimage. La Sintesi mostra il testo di `input_raw.value?.trim()` e legge tipo, misura, unità e data da `input_analysis_result.value.m06`. Il coordinatore usa `m06.raw_input` dopo aver verificato la corrispondenza con lo snapshot.

Per la presentazione valgono i campi amount, unit, event_date e type del risultato risolto.

select1.value può dipendere da analysis_snapshot.parsed.unit.

Esempio:

ui_state.parsed.unit = minuti
→ select1.value = Tempo

Dopo il Normalization Layer Base:

ui_state.parsed contiene:

amount numerico
unit normalizzata
event_date
numeri senza unità esclusi da amount
amount con formato italiano convertito a numero

Esempi dati interni:

1.500,50 euro → amount 1500.5, unit euro
1ora lavoro → amount 60, unit minuti
1 ora e 15 minuti → amount 75, unit minuti
2h30 rendering → amount 150, unit minuti
A fine testo, `2 ore 30` e `2 h 30` indicano 150 minuti. Se segue un termine come in `2 ore 30 rendering`, la cifra potrebbe essere un conteggio. R08 chiede di chiarire. Usare `2h30 rendering` o `2h 30 minuti al rendering`.
villa 2 mario → amount null, unit null
Per un nuovo testo o una modifica del testo, giorni e settimane non determinano un totale in minuti. Se il parser rileva una durata irrisolta, la conferma richiede chiarimenti prima dell’invio.

Esempi type:

2h30 rendering
→ amount 150, unit minuti
→ select1 Tempo

20 euro spesa materiale
→ amount 20, unit euro
→ select1 Spesa

20 euro incasso cliente
→ amount 20, unit euro
→ select1 Incasso

20 euro materiale
→ amount 20, unit euro
→ select1 Evento

villa 2 mario
→ amount null, unit null
→ select1 Evento

Nota:

dopo Duration Normalization Base,
le durate certe ore/minuti vengono salvate sempre in minuti.

La preview può però mostrare una forma umana:

amount 150 / unit minuti
Esempio storico della Sintesi precedente a M06 — → 2 ore 30 minuti
→ Normalizzato: 150 minuti

MA:

⚠ la preview applica ancora ulteriori trasformazioni:

cleaning
rimozione pattern
ricostruzione label
formattazione locale
hint logic

Quindi:

✔ la preview è più coerente nei dati principali
✘ ma non è ancora pura rappresentazione

RELAZIONE CON NORMALIZATION LAYER BASE / DURATION NORMALIZATION / TYPE CLASSIFICATION / MATCH ENGINE / CREATE SUGGESTION

Il Normalization Layer Base ha consolidato:

- amount normalization
- unit normalization
- numeri senza unità ignorati come amount
- formato numerico italiano convertito a numero
- insert/update basati su ui_state.parsed

Preview Alignment Base ha allineato la rappresentazione visuale
a questo stato.

Duration Normalization Base ha poi introdotto:

- unità canonica tempo = minuti
- conversione ore/minuti in minuti
- conversione durate composte
- conversione forme compatte tipo 2h30
- visualizzazione umana della durata in preview
- hint “Normalizzato: X minuti”
- hint durata ambigua per giorni/settimane

Type Classification Base ha poi introdotto:

- select1 allineato a ui_state.parsed.unit
- parsed.unit = minuti → Tempo
- euro + keyword controllate di uscita → Spesa
- euro + keyword controllate di entrata → Incasso
- euro senza direzione chiara → Evento
- scelta manuale utente preservata
- type salvato tramite confirm flow

Match Engine Unification First Controlled Level ha poi introdotto:

- project_state / entity_state come fonte minima matching
- select_project / select_entity alimentati da singleMatch
- hint ambiguità alimentati da isAmbiguous
- hint match più specifici alimentati da hasMoreSpecificMatches
- highlight alimentato da matches
- confirm guard basata su ambiguità non risolta
- match state live in create flow
- match state live in edit flow
- bug €500 label preview risolto

Project / Entity Create Suggestion First Controlled Level ha poi introdotto:

- create_suggestion_state
- suggestion create per project/entity
- container suggestion inline
- ignore globale suggestion
- micro-editor project/entity
- entity autofill controlled minimal
- distinzione tra hint informativo e suggestion create
- salvataggio evento separato dalla creazione project/entity

Project Create Suggestion — Match Present / User Override ha poi introdotto:

- requiresUserOverride in create_suggestion_state
- warning mirato in Da verificare per match presente + suggestion extension
- separazione semantica tra warning decisionale e azione di creazione
- rimozione della duplicazione informativa nel container Suggerimenti associazione
- conferma che il caso G22 non blocca Conferma
- conferma che G22 non modifica payload, save flow o DB

Implementato:

Esempio storico della Sintesi precedente a M06 — ✔ 1500.5 → 1.500,50 €  
✔ 1500 → 1.500,00 €  
✔ 1.5 ore → 1,5 ore  
✔ 1 ora → 1 ora  
✔ 18 minuti → 18 minuti  
✔ 6/4/26 → 6 apr separato dalla descrizione  
✔ label cleaning coerente con amount/unit già rappresentati  
✔ unità tecniche escluse dall'highlight locale  
✔ 1 ora → 60 minuti  
✔ 1,5 ore → 90 minuti  
✔ 1 ora e 15 minuti → 75 minuti  
✔ 2h30 → 150 minuti  
✔ 2 ore 30 a fine testo → 150 minuti
✔ preview durata in forma umana  
✔ hint valore normalizzato  
✔ hint durata ambigua  
✔ select1 allineato a unit = minuti  
✔ 2h30 rendering → Tempo  
✔ Spesa / Incasso base tramite keyword controllate  
✔ euro senza direzione chiara → Evento  
✔ type rappresentato in preview tramite select1.value 
✔ villa 2 mario → project Villa 2 + entity Mario  
✔ ristrutturazione bagno → Ristrutturazione Bagno  
✔ mario → Mario + hint entità più specifiche  
✔ villa → Villa + hint progetti più specifici  
✔ alfie mario rossi → ambiguità reale entity  
✔ €500 → 500,00 € senza duplicazione in label  
✔ highlight project/entity alimentato da matches  
✔ hint matching alimentati da project_state/entity_state  
✔ suggestion create alimentate da create_suggestion_state
✔ container suggestion inline validato
✔ ignore globale suggestion validato
✔ entity autofill controlled minimal validato
✔ preview non diventa fonte di salvataggio 
✔ requiresUserOverride usato per warning G22 non bloccante
✔ Da verificare mostra “Associazione progetto/entità da controllare”
✔ Suggerimenti associazione mostra solo l’azione disponibile
✔ duplicazione tra warning e suggestion rimossa
✔ G22 non richiede G10A per questo caso

Esempi validati:

1.500,50 euro materiale
Esempio storico della Sintesi precedente a M06 — → 1.500,50 € • materiale

1500 euro materiale
→ 1.500,00 € • materiale

18 minuti test
→ 18 minuti • test

18min test
→ 18 minuti • test

1ora lavoro
→ 1 ora • lavoro
→ Normalizzato: 60 minuti

6/4/26 inseminazione alfie
→ 6 apr • inseminazione alfie

4 aprile benzina 50 euro alfie allevamento aspri
→ 4 apr • 50,00 € • benzina alfie allevamento aspri

villa 2 mario
→ villa 2 mario

2 ore sopralluogo villa 2
→ 2 ore • sopralluogo villa 2
→ Normalizzato: 120 minuti

1 ora e 15 minuti sopralluogo
→ 1 ora 15 minuti • sopralluogo
→ Normalizzato: 75 minuti

2h30 rendering
Esempio storico della Sintesi precedente a M06 — → 2 ore 30 minuti • rendering
→ Normalizzato: 150 minuti

2 giorni rendering
→ 2 giorni rendering
→ Durata ambigua: specifica ore/minuti per salvarla come tempo analizzabile

Type Classification Base — esempi validati:

2h30 rendering
Esempio storico della Sintesi precedente a M06 — → preview: 2 ore 30 minuti • rendering
→ select1: Tempo
→ DB dopo confirm: type Tempo, amount 150, unit minuti

20 euro spesa materiale
→ preview: 20,00 € • spesa materiale
→ select1: Spesa
→ DB dopo confirm: type Spesa, amount 20, unit euro

20 euro incasso cliente
→ preview: 20,00 € • incasso cliente
→ select1: Incasso
→ DB dopo confirm: type Incasso, amount 20, unit euro

20 euro materiale
→ preview: 20,00 € • materiale
→ select1: Evento
→ DB dopo confirm: type Evento, amount 20, unit euro

villa 2 mario
→ preview: villa 2 mario
→ select1: Evento
→ DB dopo confirm: type Evento, amount null, unit null

Nessuna alterazione diretta del dato salvato da parte della preview.

La preview resta visuale.

Il type viene salvato dal confirm flow leggendo select1.value.

Match Engine Unification — esempi validati:

villa 2 mario
→ preview evidenzia Villa 2 e Mario
→ Conferma abilitata

4 aprile benzina 50 euro alfie allevamento aspri
→ project ASPRI
→ entity ambigua
→ hint Più entità trovate
→ Conferma disabilitata finché non viene scelta entità

18 min ristrutturazione bagno
→ project Ristrutturazione Bagno
→ type Tempo
→ Conferma abilitata

mario
→ entity Mario
→ hint Esistono entità più specifiche
→ Conferma abilitata

villa
→ project Villa
→ hint Esistono progetti più specifici
→ Conferma abilitata

€500 acconto alfie mario rossi
→ 500,00 € • acconto alfie mario rossi

Project / Entity Create Suggestion — esempi validati:

villa sierri 15 sopralluogo referente kappa
→ suggestion project Villa Sierri 15
→ suggestion entity Referente Kappa
→ project/entity creati inline previa conferma
→ evento salvato manualmente con project_id/entity_id corretti

acquisto 50 euro materiale nuovo
→ suggestion project/entity visibile
→ Ignora
→ Conferma abilitata
→ evento salvato con project_id null / entity_id null

alfie mario rossi
→ entity ambigua
→ Crea entità non visibile
→ Conferma disabilitata finché non viene scelta entity

RELAZIONE CON INSERT / UPDATE

Nota canonica:

La fonte completa per il lifecycle evento, edit, no-op, cancel,
WRITTEN / ERROR e processing è:

- 03_LOGOS_Event_Lifecycle

La fonte completa per lo schema DB e i campi persistiti è:

- 05_LOGOS_Database_Schema

Per il pulsante di conferma e il collegamento alle query consultare [Retool Architecture](04_LOGOS_Retool_Architecture.md#instradamento-m06).

Regola:

la Preview non salva direttamente.
Il pulsante finale delega a `confirm_event`. Lo snapshot validato, le decisioni anagrafiche, il riferimento e i ruoli determinano i valori del [comando di salvataggio](03_LOGOS_Event_Lifecycle.md#salvataggio-event-con-partecipazioni).

Il [Lifecycle Q2](03_LOGOS_Event_Lifecycle.md#contratto-finale-q2--conferma-unica) descrive i controlli contestuali e le chiavi esterne. In edit, l’ID deriva dall’evento aperto. La Preview non può cambiare il destinatario della modifica.

Dati salvati:

raw_input
type
amount
unit
event_date
project_id
entity_id

Fonti dati salvate:

✔ La Sintesi usa i valori risolti per M06 a partire dallo snapshot correlato.
✔ select1.value per type e input_raw per testo, validati contro contesto/fingerprint
✔ finalAssociationId sulla proiezione IAR e sulle scelte contestuali per le FK

Un edit invariato termina senza scrivere. Negli altri casi il coordinatore prepara un solo comando `save`. Dopo il riscontro, se il contesto è ancora valido, aggiorna `events_new`, ripulisce il modulo e mostra la conferma. Per una risposta mancante seguire [Verifica esito](#quando-manca-la-conferma-di-un-invio).

Relazione:

✔ Il coordinatore e la Sintesi usano il risultato m06. La persistenza va verificata in rilettura.
✔ dati persistiti sono coerenti con parser controllato
✔ durate certe persistite come amount in minuti e unit = minuti
✔ type persistito in events.type
✔ FK persistite soltanto tramite finalAssociationId nel coordinatore, senza usare il renderer come fonte
✔ preview non è fonte di salvataggio project/entity  
✔ match state influenza select/hint/confirm, non scrive direttamente DB  
✔ create_suggestion_state non è fonte di salvataggio evento
✔ insert_project / insert_entity non salvano eventi
✔ dopo creazione inline, l’evento richiede comunque Conferma manuale
✔ ignorare un suggerimento facoltativo non blocca la conferma dell’evento
✘ label NON persistita
✘ preview applica ancora trasformazioni visive aggiuntive

Esempio durata + type:

input:

2h30 rendering

ui_state.parsed:

amount: 150
unit: minuti

select1:

Tempo

DB:

type: Tempo
amount: 150
unit: minuti
raw_input: 2h30 rendering

preview:

Esempio storico della Sintesi precedente a M06 — 2 ore 30 minuti
Normalizzato: 150 minuti

VINCOLI — FOTOGRAFIA STORICA PRE-Q2

Le attestazioni e i limiti fino a «RELAZIONE CON DATI EVENTO» appartengono ai pass citati e non descrivono automaticamente il runtime finale. In Q2 le fonti sono snapshot/IAR; host/Sintesi hanno Hidden UX-R1; Disabled confronta anche scelte correnti. Le vecchie microazioni e l’azzeramento lint sono storici. Restano distinti i limiti generali di view-purity e G35.

✔ preview non blocca input
✔ preview attiva quando input_analysis_result.readiness.canShowEventPreview è true
✔ preview può essere parzialmente errata
✔ preview non modifica DB
✔ preview non è fonte del salvataggio
✔ La Sintesi usa i valori risolti per M06 a partire dallo snapshot correlato.
✔ preview legge select1.value per type
✔ preview non salva direttamente type
✔ preview legge project_state/entity_state per matching  
✔ preview mostra hint ambiguità da isAmbiguous  
✔ preview mostra warning G22 da create_suggestion_state.requiresUserOverride
✔ hasMoreSpecificMatches resta segnale informativo, non warning principale nei casi G22
✔ preview evidenzia project/entity da matches  
✔ preview non decide project/entity  
✔ preview non decide create project/entity
✔ preview non esegue insert_project / insert_entity
✔ create_suggestion_state non salva eventi
✔ suggestion create richiede conferma utente
✔ Sintesi strutturata confermata dentro UX Mobile Coherence Pass
✔ card Da verificare separata dalla Sintesi
✔ notice associazioni mancanti confermato
✔ Dati evento resta zona decisionale separata
✔ feedback mobile resta esterno alla preview
✔ navigation dock resta esterna alla preview
✔ preview_analysis_state alimenta hint/status della Sintesi
✔ input_analysis_result governa la visibilità degli Hidden principali del flow input
✔ ui_visibility_state resta presente come residuo tecnico deprecabile


MA:

✘ contiene logica duplicata
✘ contiene cleaning
✘ contiene costruzione label
✘ contiene hint logic embedded
✘ contiene highlight logic embedded
✘ non è ancora view pura
✘ type display e hint sono ancora accoppiati alla preview/select
✘ Cambia / Scegli non sono ancora cliccabili
✘ feedback_summary non è fonte preview
✘ navigation dock non è fonte preview

⚠ dipende da aggiornamenti multipli
⚠ usa ancora fonti multiple
✔ allineata visualmente al Normalization Layer Base per amount/unit/date
✔ allineata visualmente alla Duration Normalization Base per ore/minuti
✔ mostra durata normalizzata senza modificare il dato salvato
✔ matching project/entity allineato a primo livello  
✔ hint matching project/entity state-driven  

⚠ non ancora separata come view pura
✔ container suggestion UI rifinito a livello mobile base
⚠ suggestion create vs edit consistency da verificare
✔ project creation override con match generico risolto a primo livello in G22
⚠ create_suggestion_state aggiunge una fonte UI ulteriore
✔ command intent implementato a primo livello controllato
✔ Full Visibility Migration degli Hidden principali completata
✔ button_input_confirm.Hidden migrato a input_analysis_result
⚠ button_input_confirm.Disabled non migrato
⚠ save readiness non centralizzata
✔ linting Retool azzerati
⚠ flash residui durante digitazione/cambio schermata ancora presenti
⚠ label “Importo” usata anche per valori durata

------------------------------------------------
RELAZIONE CON DATI EVENTO
------------------------------------------------

Dati evento è la zona decisionale finale.

Contiene:

- Tipo evento
- Progetto
- Entità

Durante UX Mobile Coherence Pass, Dati evento è stato compattato
con label inline / affiancate alle select.

Regola:

La Sintesi rappresenta.
Dati evento decide.
`button_input_confirm` delega la conferma. `confirm_event` decide ed esegue il ramo di salvataggio.

La preview non sostituisce:

- select1
- select_project
- select_entity

Le micro-azioni “Cambia” / “Scegli” nella Sintesi indicano dove intervenire,
ma non modificano ancora i campi.

Dopo Input Analysis Result Controlled UI Consumption:

Dati evento viene mostrato/nascosto tramite:

input_analysis_result.readiness.canShowEventData

Regola:

- visibile nel flow evento
- visibile nel flow edit quando l’input è valorizzato
- nascosto nel flow command
- nascosto quando l’input edit viene svuotato
- nascosto quando il flow input non è pronto

Questo non modifica:

- select1.value
- select_project.value
- select_entity.value

Le Select alimentano le scelte. Il coordinatore risolve il payload e il riferimento effettivo secondo il contratto T2 esteso dal salvataggio atomico T3.

------------------------------------------------
RELAZIONE CON FEEDBACK MOBILE
------------------------------------------------

Il feedback mobile introdotto durante UX Mobile Coherence Pass
NON è parte della preview.

feedback_summary appartiene al post-save.

La preview opera prima della conferma evento.
Il feedback di salvataggio richiede una ricevuta coerente con l’effetto dell’operazione. Se manca il riscontro, usare **Eventi → Verifica esito**.

Differenza:

Preview / Sintesi:

- rappresenta input interpretato
- nella fotografia storica usava ui_state.parsed. Il renderer corrente usa analysis_snapshot.parsed
- usa select1 / select_project / select_entity
- guida l’utente prima del salvataggio

Feedback:

- conferma salvataggio avvenuto
- usa `feedback_summary`, incluso `operation` quando valorizzato dal coordinatore corrente
- è temporaneo
- non modifica DB
- non modifica preview
- viene azzerato dopo auto-return

Regola:

Non usare feedback_summary come fonte preview.

Nota post UI Readiness:

Il micro-flash feedback project/entity osservato nei test finali
non appartiene alla preview.

È residuo del feedback/routing post-create,
non del rendering Sintesi.

Il feedback project/entity resta esterno alla preview.

------------------------------------------------
RELAZIONE CON NAVIGATION DOCK
------------------------------------------------

La Navigation dock introdotta durante UX Mobile Coherence Pass
NON è parte della preview.

Componente:

container_app_nav

Voci:

- Home
- Eventi
- Dashboard

La voce Dashboard è presente ma disabilitata.

Regola:

La navigation dock non modifica:

- input_raw
- ui_state.parsed
- project_state
- entity_state
- create_suggestion_state
- select1
- select_project
- select_entity
- button_input_confirm

La navigation dock è solo UI di navigazione contestuale.

Non abilita output.
Non abilita KPI.
Non modifica il comportamento della Sintesi.

Micro-fix post UI Readiness:

container_app_nav.Hidden usa input_home.value invece di input_raw.value.

Motivo:

input_raw può aggiornarsi con ritardo rispetto a input_home
e causare flash della bottom bar durante la digitazione.

Esito:

✔ bottom bar flash risolto

Nota:

questo fix non modifica la preview.

------------------------------------------------
RELAZIONE CON MOBILE SAFARI BASELINE
------------------------------------------------

Durante test reale su iPhone 13 Safari sono stati rilevati:

- zoom automatico su tap input
- troncamento laterale dell’interfaccia
- select non pienamente utilizzabili come dropdown

Fix applicato nel sistema UI:

- font-size 16px sui campi editabili/select principali

Campi coinvolti:

- input_home
- input_events_search
- select1
- select_project
- select_entity
- input_new_project_name
- input_new_entity_name

Impatto sulla preview:

- nessuna modifica alla logica preview
- nessuna modifica a label cleaning
- nessuna modifica a hint logic
- nessuna modifica a highlight
- nessuna modifica a save flow

Regola:

Il vincolo 16px riguarda campi editabili e select,
non il modello logico della preview.

Eventuali polish futuri non devono riattivare lo zoom automatico iOS.

LIMITI STRUTTURALI
DUPLICAZIONE LOGICA
label costruita qui
non esiste layer label dedicato runtime
CLEANING DISTRIBUITO
parsing controllato
preview
label cleaning
HINT NON CENTRALIZZATI
hint matching project/entity ora derivati da match state
hint durata normalizzata ancora locale alla preview
hint durata ambigua ancora locale alla preview
hint type/economico ancora locale alla preview/select1
NON È VIEW PURA
contiene trasformazioni dati
contiene label logic
contiene hint logic
DEBUG COMPLESSO
difficile isolare origine problemi visuali
MULTI-SOURCE STATE
parsed
raw_input
select_project/select_entity
select1.value
match state project/entity
project_state/entity_state
create_suggestion_state
dismissed state project/entity
liste project/entity
type select
Dati evento compatti
card Da verificare
notice associazioni mancanti
duration hint locale
ui_visibility_mode
ui_visibility_state residuo tecnico deprecabile

→ assenza di preview model unico
→ assenza di suggestion model separato come layer documentale autonomo
→ Cambia / Scegli ancora non azionabili
→ feedback mobile separato ma non parte del preview model
→ navigation dock separata ma non parte del preview model

COMMAND INTENT / PREVIEW:

✔ command intent separato dalla Sintesi evento
✔ comandi puri non renderizzati come eventi
✔ container_command_intent introdotto
✔ feedback command separato dal feedback evento tramite feedback_mode

⚠ input analysis model unico non implementato
⚠ command_intent_state è ancora helper Retool separato
⚠ create_suggestion_state è ancora helper Retool separato
⚠ preview continua a contenere hint/label/highlight embedded
⚠ “Da verificare” resta interno alla Sintesi
✔ rendering progressivo input evento normale ridotto tramite UI Readiness
⚠ micro-flash feedback project/entity ancora presente, esterno alla preview
⚠ “modifica” generico non ancora riconosciuto come guida edit
⚠ ui_visibility_state è residuo tecnico deprecabile, non input analysis model completo

COMMAND INTENT — TEST VALIDATI:

1. Comando generico

Input:

crea

Esito:

- container_command_intent mostrato
- esempi leggibili
- Sintesi evento nascosta
- Dati evento nascosti
- nessun evento salvato

RISULTATO:
OK

---

2. Create project incompleto

Input:

crea progetto

Esito:

- input_command_project_name visibile
- CTA disabilitata a campo vuoto
- Sintesi evento nascosta
- nessun evento salvato

RISULTATO:
OK

---

3. Create project completo

Input:

crea progetto Command Final Project 2

Esito:

- riepilogo command mostrato
- project creato tramite insert_project
- feedback Progetto creato
- ritorno Home automatico
- nessun evento salvato

RISULTATO:
OK

---

4. Create entity incompleto

Input:

crea entità

Esito:

- input_command_entity_name visibile
- CTA disabilitata a campo vuoto
- Sintesi evento nascosta
- nessun evento salvato

RISULTATO:
OK

---

5. Create entity completo

Input:

crea entità Command Final Entity 2

Esito:

- riepilogo command mostrato
- entity creata tramite insert_entity
- feedback Entità creata
- ritorno Home automatico
- nessun evento salvato

RISULTATO:
OK

---

6. Elemento già presente

Input:

crea progetto villa

Esito:

- Elemento già presente riconosciuto
- nessun bottone crea
- nessuna duplicazione
- Sintesi evento nascosta
- nessun evento salvato

RISULTATO:
OK

---

7. Guida modifica evento

Input:

modifica evento

Esito:

- guida mostrata
- step leggibili
- CTA Vai agli eventi funzionante
- nessuna modifica automatica
- nessun evento salvato

RISULTATO:
OK

---

8. Evento ordinario non regressivo

Input:

30 euro spesa villa citrignano

Esito:

- flow evento ordinario preservato
- Sintesi evento mostrata
- Dati evento mostrati
- Conferma evento funzionante
- feedback evento corretto
- ritorno Home automatico

RISULTATO:
OK

---

9. Edit evento non regressivo

Esito:

- Prova storica pre-M06. update_event eseguito se modifica reale
- no-op edit preservato se nessuna modifica
- ritorno Lista eventi coerente
- Sintesi evento ancora funzionante in edit flow

RISULTATO:
OK

FORMATO AMOUNT ALLINEATO IN PREVIEW

dato interno numerico corretto
visualizzazione localizzata in preview

Esempio:

dato interno:
1500.5

preview:
Esempio storico della Sintesi precedente a M06 — 1.500,50 €

Nota:

questa localizzazione resta visuale
e non modifica il valore persistito.

------------------------------------------------
FORMATO DURATA ALLINEATO IN PREVIEW
------------------------------------------------

Dato interno:

amount = totale minuti
unit = minuti

Visualizzazione:

forma umana calcolata in preview

Esempio:

dato interno:
150 minuti

preview:
Esempio storico della Sintesi precedente a M06 — 2 ore 30 minuti

hint:
Normalizzato: 150 minuti

raw_input:
2h30 rendering

Nota:

la visualizzazione umana non modifica il dato interno.
Il dato persistito resta amount = 150, unit = minuti.

PROPRIETÀ — FOTOGRAFIA STORICA PRE-Q2

Inizio riepilogo storico fino a «Possibili futuri tecnici collegati alla Preview». Le prove dei pass precedenti sono conservate; per runtime e residui correnti prevalgono il contratto finale Q2, i binding e i sorgenti integrali. Non interpretare lint azzerati, microazioni o vecchie fonti parsed come stato corrente.

✔ deterministico localmente
✔ funzionante lato utente
✔ coerente con DB nei dati principali
✔ usa ui_state.parsed come fonte strutturata
✔ usa select1.value come fonte runtime type
✔ type persistito dal confirm flow
✔ non modifica DB
✔ usa project_state/entity_state come fonte matching project/entity  
✔ preview hint matching allineati a isAmbiguous  
✔ preview highlight alimentato da matches  
✔ confirm guard coerente con ambiguità non risolta
✔ suggestion create opzionale e non bloccante
✔ project/entity mancanti non bloccano conferma
✔ project/entity ambigui bloccano conferma
✔ evento non salvato automaticamente dopo creazione project/entity
✔ Sintesi strutturata confermata su mobile
✔ card Da verificare separata
✔ notice associazioni mancanti confermato
✔ Dati evento compatti separati dalla Sintesi
✔ feedback mobile temporaneo separato dalla preview
✔ navigation dock separata dalla preview
✔ visibilità Sintesi governata da input_analysis_result.readiness.canShowEventPreview
✔ container_command_intent governato da input_analysis_result.readiness.canShowCommandContainer
✔ Dati evento governati da input_analysis_result.readiness.canShowEventData
✔ suggestion container governato da input_analysis_result.readiness.canShowAssociationSuggestions
✔ button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
⚠ button_input_confirm.Disabled non ancora migrato a input_analysis_result
✔ container vuoto durante digitazione risolto
✔ bottom bar flash risolto

MA:

✔ allineato visualmente ai dati normalizzati principali

⚠ non allineato al modello ideale di view pura
⚠ accoppiamento alto
⚠ difficile evoluzione
⚠ ancora non completamente separato architetturalmente
⚠ non ancora pronto per output/KPI
⚠ type base non sufficiente da solo per report avanzati
✔ container suggestion rifinito a livello mobile base
⚠ Cambia / Scegli ancora non cliccabili
⚠ suggestion create vs edit consistency da verificare
⚠ project creation override con match generico non implementato
⚠ suggestion create non ancora separata in modello dedicato
⚠ ui_visibility_state resta residuo tecnico deprecabile
⚠ ui_visibility_state non è Input Analysis Model completo
✔ linting Retool azzerati

STATO NELLA FOTOGRAFIA STORICA PRE-Q2

✔ preview funzionante
✔ UX utilizzabile
✔ preview alimentata da ui_state.parsed
✔ save flow non dipende dalla preview
✔ DB coerente con dati normalizzati
✔ amount/unit/date visualizzati coerentemente
✔ formattazione italiana amount implementata
✔ label cleaning aggiornato
✔ M06 conserva le date nel testo originale
✔ highlight unit-safe
✔ duration normalization visualizzata correttamente
✔ durata certa mostrata in forma umana
✔ hint normalizzato introdotto
✔ hint durata ambigua introdotto
✔ Type Classification Base completata
✔ select1 allineato a ui_state.parsed.unit
✔ type rappresentato tramite select1.value
✔ type persistito da insert/update tramite confirm flow
✔ Match Engine Unification First Controlled Level completato  
✔ preview legge project_state/entity_state per matching  
✔ hint ambiguità matching allineati a isAmbiguous  
✔ warning G22 “Associazione progetto/entità da controllare” introdotto
✔ hint match più specifici riclassificati come segnale informativo non principale nei casi G22
✔ highlight project/entity alimentato da matches  
✔ detection locale preview non più fonte decisionale matching  
✔ bug €500 label preview risolto  
✔ Project / Entity Create Suggestion First Controlled Level completato
✔ create_suggestion_state collegato alla UX preview/suggestion
✔ container suggestion inline implementato
✔ hint/suggestion no-match project/entity implementati
✔ ignore globale suggestion implementato
✔ entity autofill controlled minimal implementato
✔ flow combinato project + entity validato
✔ preview resta non fonte di salvataggio evento
✔ UX Mobile Coherence Pass completato
✔ Sintesi strutturata confermata
✔ card Da verificare separata
✔ notice associazioni mancanti confermato
✔ Dati evento compatti separati dalla Sintesi
✔ feedback mobile separato dalla preview
✔ navigation dock separata dalla preview
✔ font-size 16px mobile Safari validato per input/select
✔ UI Readiness / Visibility Aggregator First Controlled Level completato
✔ ui_visibility_mode implementato
✔ ui_visibility_state implementato
✔ preview_analysis_state implementato
✔ hint/status/missing association della Sintesi letti da preview_analysis_state
✔ input_analysis_result implementato
✔ raw / selection / effective state introdotti
✔ Sintesi governata da input_analysis_result.readiness.canShowEventPreview
✔ container_command_intent governato da input_analysis_result.readiness.canShowCommandContainer
✔ suggestion container governato da input_analysis_result.readiness.canShowAssociationSuggestions
✔ Dati evento governati da input_analysis_result.readiness.canShowEventData
✔ button_input_confirm.Hidden migrato a input_analysis_result.readiness.canShowConfirm
⚠ button_input_confirm.Disabled non ancora migrato a input_analysis_result
⚠ ui_visibility_state resta presente come residuo tecnico deprecabile
✔ container vuoto durante digitazione risolto
✔ flash input flow ridotto
✔ bottom bar flash risolto
✔ edit mode chiarito da text_edit_mode_notice

⚠ preview ancora ibrida
✔ hint matching project/entity state-driven  
✔ matching project/entity unificato a primo livello controllato  
⚠ hint duration/type ancora embedded nella preview  
⚠ match engine avanzato separato non implementato  
⚠ architettura non separata
⚠ preview non ancora view pura
✔ container suggestion UI rifinita a livello mobile base
⚠ Cambia / Scegli ancora non cliccabili
⚠ suggestion create vs edit consistency da verificare
✔ project creation override con match generico risolto a primo livello in G22
✔ command intent implementato a primo livello controllato
⚠ micro-flash feedback project/entity ancora presente, esterno alla preview
⚠ “modifica” generico non ancora riconosciuto come guida edit
✔ Input Analysis Result introdotto come layer compositivo per Hidden principali del flow input
⚠ Input Analysis Model completo non implementato
✔ Full Visibility Migration degli Hidden principali completata
✔ button_input_confirm.Hidden migrato
⚠ button_input_confirm.Disabled non migrato
⚠ cleanup obsolete UI guards / query reduction non ancora eseguito
✔ label “Importo” su durata risolta
✔ riga valore semanticamente allineata a Importo / Durata / Valore
⚠ flash residui digitazione/cambio schermata ancora presenti
⚠ balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
⚠ badge OK / status Sintesi da riallineare semanticamente

STATO DOCUMENTALE / REGOLE DI AGGIORNAMENTO

06_LOGOS_View_Preview_System è documento tecnico canonico.

Questo documento non governa:

- nodo attivo
- roadmap
- priorità operative
- ordine dei prossimi nodi

Nodo attivo, priorità e sequenza sono governati da:

- 00_PROJECT_State
- 00_PROJECT_Roadmap
- 00_PROJECT_Gap_Register

Questo documento va aggiornato solo quando cambia una logica dell’area Preview / Sintesi oppure quando serve registrare un impatto documentale diretto su:

- Sintesi
- preview visuale
- labelStyled
- value builder
- formattazione amount/unit/date
- durata umana
- hint normalizzazione durata
- hint durata ambigua
- label cleaning
- highlight project/entity
- card “Da verificare”
- hint / warning / status visuali
- notice associazioni mancanti
- micro-copy preview
- micro-azioni visive “Cambia” / “Scegli”
- preview_analysis_state
- relazione tra preview e input_analysis_result
- relazione tra Sintesi, Dati evento, suggestion container e command container

Regola:

non usare questo documento come Roadmap.
Non inserire qui “nodo corrente”, “prossimo nodo” o pacchetti documentali in corso.

Le evoluzioni future collegate alla Preview devono restare in:

- 00_PROJECT_Roadmap per sequenza e priorità
- 00_PROJECT_Gap_Register per gap e debiti
- checkpoint operativo solo durante il nodo attivo

Stato tecnico attuale stabile:

- nessun refactor preview globale attivo immediato
- Preview Alignment Base completato
- Duration Normalization Base completata
- Type Classification Base completata
- Match Engine Unification First Controlled Level completato
- Project / Entity Create Suggestion First Controlled Level completato
- Project Create Suggestion — Match Present / User Override completato a primo livello controllato
- UX Mobile Coherence Pass completato
- Command Intent — Create Project / Entity completato
- UI Readiness / Visibility Aggregator — First Controlled Level completato
- Preview Analysis State — First Controlled Layer completato
- Input Analysis Result / Single Interpretation Layer Base — Read-only Diagnostic completato
- Input Analysis Result — Controlled UI Consumption Pass completato
- Input Analysis Result — Visibility Migration Completion completato
- Linting / Retool Query Safety Pass completato
- Documentation Architecture Audit / Redundancy Reduction completato

Residui tecnici della Preview da non perdere:

- la Sintesi resta un layer ibrido, non ancora view pura
- “Da verificare” resta interno alla Sintesi / card collegata
- hint / warning / status non sono ancora un modello autonomo completo
- balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
- badge OK / status Sintesi da riallineare semanticamente
- residui grafici/mobile polish da trattare in nodi UX dedicati o sessioni brevi
- button_input_confirm.Disabled non è migrato a input_analysis_result
- save readiness completa non è centralizzata
- ui_visibility_state resta residuo tecnico deprecabile / rollback
- cleanup obsolete UI guards / query reduction non ancora eseguito
- label “Importo” su durata risolta tramite micro-copy semantica della riga valore
- flash residui digitazione/cambio schermata ancora presenti

Possibili futuri tecnici collegati alla Preview:

- PREVIEW MODEL / HINT STATE CONSOLIDATION
- STATUS SEMANTICS ALIGNMENT
- PREVIEW / MISSING ASSOCIATION NOTICE CLEANUP
- MOBILE POLISH FINALE / ICON SYSTEM

Nota:

BUTTON CONFIRM READINESS ALIGNMENT è stato completato in G33.
G22 Project Create Suggestion — Match Present / User Override è stato completato a primo livello controllato.

Nota:

questi sono residui tecnici collegati al dominio Preview.
La decisione se e quando aprirli resta in 00_PROJECT_State / 00_PROJECT_Roadmap / 00_PROJECT_Gap_Register.

## Q2 — sorgenti finali di competenza

Trascrizioni integrali della fotografia Q2, riferite ai file effettivi di quella fase. Per Sintesi e preview_analysis_state usare il [Registro M06](LOGOS_RETOOL_RUNTIME_REAL.md#proprieta-m06). Gli hash si riferiscono ai file sorgente UTF-8/LF del lotto Q2: per estrarli dal Markdown CRLF normalizzare soltanto EOL del contenitore. Non eliminare spazi iniziali/finali del codice. Provenienza dettagliata nel registro Runtime e nel manifest del lotto. Le descrizioni storiche precedenti non sostituiscono queste proprietà finali.

### q2-source-preview-analysis-state-funcbody

`preview_analysis_state.template.funcBody` — sorgente integrale. SHA-256 UTF-8/LF `bb35859a6b3506502295e779bd3fb825135e1e5e403f2c08e89d3c3052c89547`, 9773 byte.

```js
const text = String({{ input_raw.value || "" }}).trim();
const lowerText = text.toLowerCase();

const parsed = {{ analysis_snapshot.value?.parsed || {} }};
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

### q2-source-sintesi-value

`sintesi.template.value` — sorgente integrale storica Q2. La postimage T2 è riportata nella sezione «Correlazione e feedback T2». SHA-256 UTF-8/LF `f2724be8b9cd9ad76967c0af11744bc4c0261403060996fb185112cf79b26dcb`, 16150 byte.

```js
{{
(() => {

  const text = input_raw.value?.trim() || "";
  const lowerText = text.toLowerCase();

  const parsed = analysis_snapshot.value?.parsed || {};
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
const canConfirmPresentation = input_analysis_result.value?.readiness?.canConfirm === true &&
  !confirm_event.isFetching && missingRequiredChoices.length === 0;
const statusLabel = missingRequiredChoices.length ? "Da completare"
  : !canConfirmPresentation || hasHints || hasBlockingAmbiguity || hasWarning ? "Da verificare" : "OK";
const statusColor = statusLabel === "OK" ? "#059669" : "#9c6500";
const statusBg = statusLabel === "OK" ? "#ecfdf5" : "#fffbeb";
const dotColor = statusColor;
const confirmationHelp = missingRequiredChoices.length
  ? "Scegli Collega o Non collegare per ogni associazione richiesta."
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

return `<div><div><div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;"><div style="font-weight:600;font-size:13px;color:#111827;"><span style="color:${dotColor};">●</span> Sintesi</div><div style="font-size:11px;font-weight:600;color:${statusColor};background:${statusBg};border-radius:6px;padding:2px 6px;">${statusLabel}</div></div><div style="font-size:13px;color:#111827;line-height:1.45;margin-bottom:6px;">${labelStyled || "—"}</div><div style="border-top:1px solid #F3F4F6;padding-top:8px;">${row("🏷️", "Tipo", typeLabel)}${row("📅", "Data", dateLabel)}${row(valueRowIcon, valueRowLabel, amountLabel)}${row("📁", "Progetto", projectLabel)}${row("👤", "Entità", entityLabel)}</div>${missingAssociationNotice}</div>${verificationCard}</div>`;

})()
  }}
```

### q2-source-create-suggestion-hint-value

`create_suggestion_hint.template.value` — sorgente integrale. SHA-256 UTF-8/LF `1fd22b8d81a62cf74d7952810a4dc5c9f247f2d89d60633b116766ad76eb8942`, 1583 byte.

```js
{{
(() => {
  const data = create_suggestion_state.data || {};
  const project = data.project || {};
  const entity = data.entity || {};

  const rows = [];
  const association = input_analysis_result.value?.association || {};

  const muted = "#6B7280";
  const action = "#2563eb";

  const showProject =
    !association.project?.selectedId &&
    !association.project?.candidateId &&
    !project_create_suggestion_dismissed.value &&
    (
      project.shouldShowNoMatchHint ||
      project.shouldSuggestCreate
    );

  const showEntity =
    !association.entity?.selectedId &&
    !association.entity?.candidateId &&
    !entity_create_suggestion_dismissed.value &&
    (
      entity.shouldShowNoMatchHint ||
      entity.shouldSuggestCreate
    );

  if (showProject) {
    if (project.shouldSuggestCreate && project.candidateName) {
      rows.push(
        `<span style="color:${action};">➕ Possibile nuovo progetto: <strong>${project.candidateName}</strong></span>`
      );

    } else if (project.shouldShowNoMatchHint) {
      rows.push(
        `<span style="color:${muted};">ℹ️ Nessun progetto associato</span>`
      );
    }
  }

  if (showEntity) {
    if (entity.shouldSuggestCreate && entity.candidateName) {
      rows.push(
        `<span style="color:${action};">➕ Possibile nuova entità: <strong>${entity.candidateName}</strong></span>`
      );

    } else if (entity.shouldShowNoMatchHint) {
      rows.push(
        `<span style="color:${muted};">ℹ️ Nessuna entità associata</span>`
      );
    }
  }

  return rows.join("<br>");
})()
  }}
```

CHANGELOG

v01 — 2026-04-07

documento basato su runtime reale
descrizione completa preview system
evidenziate duplicazioni e limiti
allineamento con stato attuale sistema

v02 — 2026-04-23

identificazione loop reattivo
evidenziata dipendenza preview dal flusso reattivo
documentata incoerenza tra fonti dati
integrazione con stato reale sistema

v03 — 2026-04-30

aggiornamento fonte parsing da parse_input a parse_input_controlled
introduzione ui_state.parsed come fonte strutturata preview/save
integrazione Normalization Layer Base
documentata normalizzazione amount/unit
documentato che il save flow non dipende più dalla preview
aggiornati limiti preview dopo normalizzazione
apertura nodo consigliato PREVIEW ALIGNMENT BASE

v04 — 2026-04-30

completamento PREVIEW ALIGNMENT BASE
documentata formattazione italiana amount in preview
documentate funzioni formatAmountIT / formatUnitIT
documentato grouping migliaia visuale
documentato euro con due decimali
documentata gestione singolare/plurale unit
documentato label cleaning aggiornato
documentata correzione bug "minuti" → "uti"
documentato separatore data/descrizione
documentato filtro previewStopTokens
documentato highlight unit-safe
confermato che preview non modifica DB/save flow
confermato che preview resta layer ibrido non ancora view pura

v05 — 2026-04-30

completamento ENGINE BASE — DURATION NORMALIZATION
documentata visualizzazione durata normalizzata
documentate funzioni formatDurationHumanIT / formatDurationMinutesIT
documentato hint “Normalizzato: X minuti”
documentato hint durata ambigua
documentato cleaning durate composte
documentata rimozione forme compatte tipo 2h30 dalla label
documentata rimozione residui e/ed dopo cleaning durata
aggiornati previewStopTokens con giorni/settimane/giornata
confermato che preview non modifica DB/save flow
confermato che amount tempo resta salvato in minuti
confermato che raw_input preserva la forma originale
confermato che preview resta layer ibrido non ancora view pura
aggiornato prossimo nodo logico: TYPE CLASSIFICATION BASE

v06 — 2026-05-01

completamento ENGINE BASE — TYPE CLASSIFICATION BASE
documentata relazione preview / select1
chiarito che select1 è componente UI Retool, non query
documentato che select1.value alimenta type visuale
documentato che la preview non salva direttamente type
documentata catena select1.value → button_input_confirm payload.type → events.type
documentato parsed.unit = minuti → select1 Tempo
documentati esempi type: Tempo, Spesa, Incasso, Evento
documentato euro senza direzione chiara → Evento
documentato override manuale utente
documentato che type viene persistito da insert/update
confermato che preview resta layer ibrido non ancora view pura
confermato che preview non modifica DB/save flow
confermato che type base non abilita ancora KPI/output
aggiornato prossimo nodo logico: MATCH ENGINE UNIFICATION

v07 — 2026-05-02

completamento MATCH ENGINE UNIFICATION — FIRST CONTROLLED LEVEL
documentata relazione preview / project_state / entity_state
documentato che la preview legge matches da match state
documentato che hint ambiguità derivano da isAmbiguous
documentato che hint match più specifici derivano da hasMoreSpecificMatches
documentato che highlight project/entity deriva da matches
documentato che detection locale preview non è più fonte decisionale matching
documentato che preview non salva project/entity
documentato salvataggio project_id/entity_id tramite select_project/select_entity
documentato confirm guard da ambiguità non risolta
documentati esempi villa 2 mario, ristrutturazione bagno, mario, villa, alfie mario rossi
documentato fix bug €500 nella label preview
confermato che preview resta layer ibrido non ancora view pura
confermato che hint duration/type restano embedded nella preview
confermato che non esiste ancora preview model unico
confermato che nessun output/KPI è stato anticipato
aggiornato prossimo nodo: da definire in Roadmap

v08 — 2026-05-07

aggiornamento post PROJECT / ENTITY CREATE SUGGESTION — FIRST CONTROLLED LEVEL
documentata relazione preview / create_suggestion_state
documentata distinzione preview / hint informativo / suggestion create
documentato container suggestion inline
documentato che create_suggestion_state non salva eventi
documentato che preview non esegue insert_project / insert_entity
documentato che suggestion create richiede conferma utente
documentato che evento non viene salvato automaticamente dopo creazione project/entity
documentato ignore globale suggestion
documentato entity autofill controlled minimal come non-preview e non-matching
documentato no-match generico ignorabile
documentato flow combinato project + entity
documentata ambiguità entity bloccante senza create suggestion
aggiornati limiti: container suggestion UI grezza, command intent non implementato
confermato che preview resta layer ibrido
confermato che nessun output/KPI è stato anticipato
aggiornato prossimo nodo candidato: UX Cleanup Suggestion Container / Mobile oppure Command Intent

v09 — 2026-05-09

aggiornamento post UX MOBILE COHERENCE PASS
documentata Sintesi strutturata mobile confermata
documentata card Da verificare separata dalla Sintesi
documentato notice associazioni mancanti
documentato Dati evento come zona decisionale separata
documentato che Cambia / Scegli restano indicatori visivi non cliccabili
documentato che feedback mobile non è preview
documentato che feedback_summary non è fonte preview
documentato che Navigation dock non è preview
documentata Dashboard in nav come voce disabilitata non collegata alla preview
documentato che container suggestion è rifinito a livello mobile base
documentato vincolo mobile Safari font-size 16px su input/select
documentato che il fix Safari non modifica la logica preview
aggiornati limiti futuri:
- Cambia / Scegli Actions
- Hint / Ambiguità Advanced
- Suggestion Create vs Edit Consistency
- Project Create Suggestion — Match Present / User Override
- Mobile Polish Finale / Icon System
confermato che preview resta layer ibrido
confermato che nessun output/KPI è stato anticipato
confermato DB invariato
confermato parser invariato
confermato matching invariato
confermato create_suggestion_state invariato
confermato save flow invariato lato preview

v10 — 2026-05-13

- integrazione Command Intent — Create Project / Entity
- documentato rapporto tra preview e command_intent_state
- documentato container_command_intent come layer separato dalla Sintesi
- documentato che i comandi puri non vengono renderizzati come eventi
- documentato che Sintesi evento e Dati evento vengono nascosti per command intent
- documentato comando generico “crea”
- documentato create project incompleto
- documentato create project completo
- documentato create entity incompleto
- documentato create entity completo
- documentato elemento già presente
- documentata guida non operativa “modifica evento”
- documentato che command intent non salva eventi
- documentato che insert_project / insert_entity restano azioni controllate
- documentato che create_suggestion_state e command_intent_state non devono competere
- documentato feedback command separato tramite feedback_mode
- aggiunti esempi preview non mostrata per comandi puri
- aggiunti test Command Intent validati
- documentati residui:
  - “Da verificare” ancora interno alla Sintesi
  - preview ancora ibrida
  - hint/warning non ancora separati
  - rendering progressivo input evento normale ancora migliorabile
  - input analysis model unico non implementato
- DB invariato
- parser invariato
- matching invariato
- create_suggestion_state invariato
- save flow evento ordinario invariato
- nessun output/KPI anticipato

v11 — 2026-05-18

- integrazione UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
- integrato esito CHECKPOINT — INPUT RENDERING STABILITY / PRIORITY REVIEW
- integrato esito CHECKPOINT — UI READINESS / VISIBILITY AGGREGATOR — FIRST CONTROLLED LEVEL
- documentato ui_visibility_mode come latch UI empty / event / command
- documentato ui_visibility_state come aggregatore read-only di visibilità
- documentato che in quella fase ui_visibility_state governava ancora la visibilità della Sintesi tramite showEventPreview; stato successivamente superato da Visibility Migration Completion, che ha migrato la visibilità Sintesi a input_analysis_result.readiness.canShowEventPreview
- documentato che in quella fase container_command_intent era governato da showCommandContainer; stato successivamente superato dalla migrazione a input_analysis_result.readiness.canShowCommandContainer
- documentato che in quella fase Dati evento era governato da showEventData; stato successivamente superato dalla migrazione a input_analysis_result.readiness.canShowEventData
- documentato che in quella fase button_input_confirm era governato da showConfirm; stato successivamente superato dalla migrazione di button_input_confirm.Hidden a input_analysis_result.readiness.canShowConfirm
- documentata distinzione tra visibilità preview e contenuto preview
- documentato che ui_visibility_state non modifica labelStyled
- documentato che ui_visibility_state non modifica hint, highlight, parser, matching o DB
- documentato container vuoto durante digitazione risolto
- documentato flash input flow ridotto
- documentato bottom bar flash risolto tramite container_app_nav
- documentato che rendering progressivo input evento normale è stato ridotto a primo livello
- documentato che la Sintesi resta layer ibrido nel contenuto
- documentato che “Da verificare” resta interno alla Sintesi / card collegata
- documentato che hint/warning non sono ancora modello autonomo
- documentato che micro-flash feedback project/entity è esterno alla preview
- documentato residuo “modifica” generico non riconosciuto come guida edit
- documentato Input Analysis Model completo non implementato
- aggiornati nodi futuri candidati post UI Readiness
- DB invariato
- parser invariato
- matching invariato
- create_suggestion_state invariato
- command_intent_state invariato
- save flow evento ordinario invariato
- nessun output/KPI anticipato

v12 — 2026-05-20

- integrazione PREVIEW ANALYSIS STATE — FIRST CONTROLLED LAYER
- documentato preview_analysis_state come Transformer read-only
- documentato che preview_analysis_state raccoglie hint / warning / status / Da verificare / associazioni mancanti della Sintesi
- documentato che la Sintesi legge hint/status/missing association da preview_analysis_state
- documentato che preview_analysis_state non modifica parser, matching, save flow o DB
- documentato che la Sintesi resta responsabile del rendering HTML finale
- documentato residuo status OK + card Da verificare

- integrazione INPUT ANALYSIS RESULT / SINGLE INTERPRETATION LAYER BASE — READ-ONLY DIAGNOSTIC
- documentato input_analysis_result come layer compositivo read-only
- documentata distinzione raw / selection / effective
- documentato che input_analysis_result legge preview_analysis_state
- documentato che input_analysis_result non sostituisce parser, matching, select, suggestion, command o save flow
- documentato edit mode prevalente su command intent a livello effective

- integrazione INPUT ANALYSIS RESULT — CONTROLLED UI CONSUMPTION PASS
- documentato che input_analysis_result è ora fonte UI controllata parziale
- documentato che sintesi.Hidden legge input_analysis_result.readiness.canShowEventPreview
- documentato che Dati evento e select leggono input_analysis_result.readiness.canShowEventData
- documentato che container_command_intent legge input_analysis_result.readiness.canShowCommandContainer
- documentato che container_association_suggestions legge input_analysis_result.readiness.canShowAssociationSuggestions
- documentato che button_input_confirm resta fuori dalla migrazione corrente
- documentato che in quella fase ui_visibility_state restava ancora operativo; stato successivamente superato da Visibility Migration Completion, che lo ha riclassificato come residuo tecnico deprecabile / rollback
- documentato edit mode + input vuoto stabilizzato
- documentato Home idle container nascosti durante edit mode
- documentato Dati evento / Sintesi / Conferma nascosti con edit input vuoto
- documentata micro-copy dinamica della notice associazioni mancanti
- documentata distinzione missing association notice ≠ suggestion operativa
- documentato che il container suggestion non deve apparire vuoto
- documentato che create_suggestion_state resta fonte del contenuto operativo dei suggerimenti
- documentati residui Full Visibility Migration / Button Confirm Readiness / Status Semantics
- documentato aumento linting Retool a 19 come debito tecnico esterno alla preview
- DB invariato
- parser invariato
- matching invariato
- create_suggestion_state invariato
- command_intent_state invariato
- save flow evento ordinario invariato
- nessun output/KPI anticipato

v13 — 2026-05-23

- integrazione INPUT ANALYSIS RESULT — VISIBILITY MIGRATION COMPLETION
- documentato input_analysis_result come fonte UI controllata per gli Hidden principali del flow input
- documentata migrazione container_input.Hidden a input_analysis_result
- documentata migrazione text_input_analysis_loading.Hidden a input_analysis_result
- documentata migrazione btn_cancel_edit.Hidden a input_analysis_result
- documentata migrazione btn_cancel_input_home.Hidden a input_analysis_result
- documentato canShowConfirm come flag visibility-only
- documentata migrazione button_input_confirm.Hidden a input_analysis_result.readiness.canShowConfirm
- documentato canShowConfirm distinto da canConfirm
- documentato button_input_confirm.Disabled invariato
- documentato button_input_confirm payload invariato
- documentata rimozione dipendenza input_analysis_result → ui_visibility_state
- documentato che input_analysis_result non legge più ui_visibility_state
- documentato ui_visibility_state come residuo tecnico deprecabile
- documentato ui_visibility_mode come latch empty / event / command
- documentato routing principale app su ui_state.view
- documentata differenza tra preview visibility e contenuto preview
- documentato residuo label “Importo” su durata
- documentato residuo flash digitazione/cambio schermata

- integrazione LINTING / RETOOL QUERY SAFETY PASS
- documentato linting Retool azzerato
- documentata eliminazione query legacy typing_state
- documentata eliminazione query legacy handle_event_success
- documentata Performance unused query risolta
- confermato DB invariato
- confermato parser invariato
- confermato matching invariato
- confermato create_suggestion_state invariato
- confermato command_intent_state invariato nella logica funzionale
- confermato save flow evento ordinario invariato
- confermato payload invariato
- aggiornati limiti attuali
- aggiornati nodi futuri candidati
- prossimo nodo candidato prioritario: DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION

v14 — 2026-05-25

- aggiornamento documentale nel nodo DOCUMENTATION ARCHITECTURE AUDIT / REDUNDANCY REDUCTION
- applicato Pacchetto C — Documenti tecnici canonici su 06_LOGOS_View_Preview_System
- documento aggiornato da v13 a v14
- confermato 06_LOGOS_View_Preview_System come fonte canonica per Preview / Sintesi, labelStyled, value builder visuale, formattazione amount/unit/date, durata umana, hint normalizzazione, hint durata ambigua, label cleaning, highlight, hint/warning/status, card Da verificare, notice associazioni mancanti, micro-copy e limiti della preview come layer ibrido
- aggiunta sezione RESPONSABILITÀ CANONICA DEL DOCUMENTO
- chiarito che State, Roadmap e Gap Register non duplicano più il dettaglio tecnico lungo della Preview/Sintesi
- chiarito che il dettaglio completo resta in questo documento e nei documenti canonici collegati
- aggiunti richiami canonici a:
  - 01_LOGOS_Input_System per input flow, parser, normalization, duration normalization, type classification base nel contesto input, Command Intent, create_suggestion_state e input_analysis_result
  - 02_LOGOS_Match_Engine per Match Engine project/entity
  - 03_LOGOS_Event_Lifecycle per lifecycle evento
  - 04_LOGOS_Retool_Architecture per componenti/query/Hidden/Sintesi/input_analysis_result/preview_analysis_state wiring
  - 05_LOGOS_Database_Schema per schema DB
  - LOGOS_RETOOL_RUNTIME_REAL per runtime Retool reale as-is
  - LOGOS_SUPABASE_RUNTIME_REAL per runtime Supabase as-is
- aggiunte note canoniche nelle sezioni:
  - POSIZIONE NEL SISTEMA
  - RELAZIONE CON PARSING
  - COMPORTAMENTO MATCHING IN PREVIEW
  - RELAZIONE CON CREATE SUGGESTION
  - RELAZIONE CON INSERT / UPDATE
- riallineati riferimenti storici nel changelog v11 su ui_visibility_state/showEventPreview/showCommandContainer/showEventData/showConfirm
- riallineato riferimento storico nel changelog v12 su ui_visibility_state operativo/non deprecato
- aggiornata sezione OBIETTIVO FUTURO IMMEDIATO con stato Pacchetto C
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

v15 — 2026-05-26

- completamento PREVIEW / EVENT DATA LABEL SEMANTIC ALIGNMENT
- risolto residuo semantico visuale della label “Importo” su valori durata
- documentata label semantica della riga valore nella Sintesi
- introdotta distinzione visuale:
  - euro → Importo
  - ore / minuti → Durata
  - fallback non riconosciuto → Valore
- documentata icona dinamica della riga valore:
  - € per dati economici
  - ⏱️ per dati temporali
  - 🔢 per fallback valore
- aggiornata documentazione della riga valore nella card Sintesi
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
- test runtime superati:
  - 20 euro materiale → Importo
  - 2h30 rendering lavoro → Durata
  - 1 ora lavoro → Durata
  - villa 2 mario → nessuna falsa durata/importo con amount null
  - Command Intent non regressivo
  - edit flow non regressivo

  v16 — 2026-06-04

- completamento PROJECT CREATE SUGGESTION — MATCH PRESENT / USER OVERRIDE / AUTO-SELECT CONFIDENCE
- documento aggiornato da v15 a v16
- G22 completato a primo livello controllato
- documentato requiresUserOverride come segnale preview per match presente + suggestion extension
- documentata lettura di create_suggestion_state.project/entity da parte di preview_analysis_state
- introdotti warning mirati in card Da verificare:
  - Associazione progetto da controllare
  - Associazione entità da controllare
- documentata micro-copy:
  - [baseName] selezionato · testo letto: [candidateName]
  - [baseName] selezionata · testo letto: [candidateName]
- chiarito che Da verificare segnala il rischio decisionale
- chiarito che Suggerimenti associazione propone l’azione disponibile
- rimossa duplicazione della selezione corrente dal container Suggerimenti associazione
- chiarito che hasMoreSpecificMatches non è più warning principale nei casi G22
- documentato comportamento project:
  - 20 euro villa
  - 20 euro villa sierri
  - 20 euro villa sierri 6
- documentato comportamento entity:
  - 20 euro tecnico mario
  - 20 euro mario rossi
  - 20 euro mario giordano
- confermato che il warning G22 è non bloccante
- confermato che suggestion ignorata non blocca salvataggio
- confermato che button_input_confirm.Disabled resta invariato
- confermato payload invariato
- confermato save flow invariato
- confermato DB invariato
- confermato Supabase invariato
- confermato che G22 non richiede G10A
- registrati residui fuori nodo:
  - balloon blu “Manca progetto / Manca entità” da rivalutare in nodo Preview/UX futuro
  - badge OK / status Sintesi da riallineare semanticamente
  - residui grafici/mobile polish da trattare in nodi UX dedicati o sessioni brevi

v17 — 2026-11-12 — N19/DOC-01, candidato documentale PREPARE.

- Recepiti i checkpoint Work Project T1–T3 ed Entity E1–E3 PASS, con provenienza e limiti dichiarati.
- R1 risolto nel perimetro delle prove; G35 e R2 distinti, storia G22/N18 preservata.
- Nessuna propria applicazione, verifica operativa o pubblicazione attestata; Core 35%, M04 PARZIALE.

v18 — 2026-11-15 — N21, candidato PREPARE documentale. Contratto e prove nel raccordo N21 in apertura. Copia, verifica documentale assistita e pubblicazione Git pendenti.

v19 — 2026-11-16 — N21/DOC PREPARE R03: integrati avvisi, alternative, omonimi, storico ed escaping nel sistema Preview.

v20 — 2026-11-20 — Q2/STEP 4 PREPARE documentale finale: contratti correnti inline, sorgenti/configurazioni di competenza e rinvii riconciliati; storia preservata. Nessuna propria copia/Apply o pubblicazione attestata.

v21 — 2026-12-07 — Consolidamento M05/T2. Sintesi, feedback, ordine mobile osservato e atteso, sorgenti base T2. PASS limitato alle prove UAT acquisite. Consolidamento definitivo delle fonti T2 nella stessa versione candidata.

v22 — 2026-12-15 — Registrati layout condiviso, gestione di più coppie e distinzione tra viewport Chrome e Safari reale.

v23 — 2026-12-16 — Corretti il contenitore della Sintesi e i rimandi ai controlli attuali di input e conferma.

v24 — 2026-12-26 — Allineati Sintesi, avvisi sulle misure, conferma e limiti delle prove desktop.

v25 — 2026-12-29 — Distinta la conferma M10 dalla precedente UI M06 e chiariti i riscontri di scarto, annullamento e incertezza.

v26 — 2027-01-01 — Descritti il recupero tra dispositivi, il blocco tardivo e la conferma di un altro rimborso.

v27 — 2027-01-01 — Sostituiti i riferimenti a PATCH e ai vecchi rami di scrittura nelle sezioni su conferma e feedback.