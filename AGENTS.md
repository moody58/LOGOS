# LOGOS — istruzioni operative per Codex

Queste istruzioni si applicano a C:\AIOS_GITHUB\LOGOS dopo recepimento verificato.
Le regole del progetto derivano dal Kernel Manifest, da
UNIVERSAL_PROJECT_RUNTIME_INSTRUCTIONS.md e dai protocolli locali LOGOS.

Il Runtime LOGOS governa i ruoli e la scelta dell'ambiente. Per la corsia C
ammissibile Codex prepara i documenti completi e l'archivio esterno con
capacità qualificate e autorizzate. L'utente approva e copia personalmente.
Per i task nativi Work prepara contenuti, delta, profilo, pacchetto e comandi.
Codex esegue le letture mirate e i comandi esatti del relativo HANDOFF_GUI
secondo il contratto della release.
Gli handoff esecutivi nativi usano il motore qualificato e i task predisposti.

Prima di un'azione documentale leggere integralmente la preimage locale,
anche se dirty. Conservare hash, BOM/EOL e byte fuori dai range approvati.
Rilevare istruzioni applicabili, configurazione e stato Git prima/dopo.
Non ripristinare, pulire, staged, committare o pubblicare automaticamente.

La prima corsia P5 ammette soltanto il documento esistente tracciato
98_SISTEMA_TECNICO/98_PROJECT_RUNTIME.md, modify_ranges, un file per transazione.
Nuovi target richiedono un adattamento revisionato del perimetro.
AGENTS, configurazioni e componenti del motore seguono un provisioning
distinto. Per la modifica del documento madre Runtime applicare la
classificazione del target e il percorso approvato.

Per i task nativi, preparazione, Check e raccolta precedono la review.
Apply richiede decisione separata vincolata a stato, artefatti e comando esatti.
Apply passa dal wrapper approvato dopo setup verificato; poi gate e Verify
indipendente con raccolta delle evidenze. Nessuna adozione automatica baseline.

Eseguire gli script del motore con Windows PowerShell 5.1 Desktop,
FullLanguage e policy RemoteSigned senza modificare policy o LanguageMode.
La shell GUI può essere diversa: delega al comando nativo già preparato.
Non attestare permessi effettivi o origine umana da soli file/configurazioni.
Dall'invio del task operativo, fermarsi al primo errore; preservare output e stato parziale.
Nessun retry automatico per operazioni fallite o di esito ignoto.

P4 resta concluso nel perimetro AIOS_CORE. P5 non avvia lo sviluppo prodotto
né attività su servizi esterni. baseline_adopted e production_ready restano false
finché le relative decisioni non sono esplicitamente concluse nel loro perimetro.

VALIDAZIONE: nodo: OK · scope: OK · deviazione: NO

## Ingresso documentale permanente

Leggere 98_SISTEMA_TECNICO/98_PROJECT_RUNTIME.md per attivazione, ruoli,
archivi, messaggi rapidi, fonti AIOS e dipendenze. Riusare le letture valide.
Nei percorsi nativi Work prepara codice, controlli e ZIP. Codex esegue
letture e task pinned.
Nelle letture preliminari completare soltanto blocchi mancanti o rettificare
un pathname materiale errato se l'handoff lo consente, prima dell'invio operativo.
Non ricomporre preflight, campi JSON o comandi. Non correggere/riprovare un task.
Il perimetro di ogni task nativo deriva dalla release verificata.
La prima corsia P5 è quella sopra descritta e il P6 conserva il proprio
perimetro. Per un task nativo su un altro documento usare il profilo esatto
revisionato e la release che lo ammette.
