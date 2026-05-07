# Credit Note App — Full Documentation

---

## 1. What This Project Is

A React + Vite rebuild of an internal finance tool for requesting credit notes on invoices.
The original was a plain HTML page served by Google Apps Script (Apps Script + Materialize CSS).
This version is a modern React frontend that **keeps the original Apps Script backend untouched** —
only the UI layer is replaced.

---

## 2. How the Two Worlds Connect

```
┌─────────────────────────────────────────────────────────────────────┐
│                        BROWSER (React App)                          │
│                                                                     │
│   useCreditNoteForm()  ──calls──►  gasClient.js                     │
│                                        │                            │
│                              Is window.google defined?              │
│                                  │              │                   │
│                                 YES             NO                  │
│                                  │              │                   │
│                         google.script.run    import fixture         │
│                              (production)    (local dev)            │
└──────────────────────────────────┼─────────────────────────────────┘
                                   │ (production only)
                     ┌─────────────▼──────────────┐
                     │  Google Apps Script Backend │
                     │                             │
                     │  getIndex()                 │
                     │  getSectionOfDB()           │
                     │  getValidationString()      │
                     │  getCashboxPattern()        │
                     │  sendToSheets()             │
                     └──────────────┬─────────────┘
                                    │
                     ┌──────────────▼─────────────┐
                     │       Google Sheets         │
                     │  (credit note submissions)  │
                     └────────────────────────────┘
```

In **production**, the app is built and the HTML/JS is served via Apps Script `HtmlService`.
`window.google.script.run` is available and all calls go to the real backend.

In **local development** (`npm run dev`), `window.google` does not exist.
`gasClient.js` detects this and imports mock data from `src/fixtures/` instead,
so the whole app runs fully offline.

---

## 3. Folder Structure — Every File Explained

```
credit-note-app/
│
├── index.html                   Entry point HTML shell. React mounts into <div id="root">.
│                                Loads the Inter font from Google Fonts.
│
├── package.json                 Project config. React 18 + Vite 5 + @vitejs/plugin-react.
│
├── vite.config.js               Vite build config. base: './' ensures relative asset paths
│                                so the built HTML works when served from Apps Script's URL.
│
└── src/
    │
    ├── main.jsx                 React entry point. Creates the root and renders <App />.
    │                            Imports src/styles/main.css (the only CSS file).
    │
    ├── App.jsx                  Root component. Calls useCreditNoteForm() to get all state
    │                            and handlers, then passes them down to child components.
    │                            Owns the two-panel layout and renders the toast container.
    │
    ├── api/
    │   └── gasClient.js         The GAS bridge. Wraps google.script.run in a Promise API.
    │                            In dev, dynamically imports the matching fixture file.
    │                            Exposes: gas.getIndex(), gas.getSectionOfDB(),
    │                            gas.getValidationString(), gas.getCashboxPattern(),
    │                            gas.sendToSheets().
    │
    ├── fixtures/                Mock data for local development only.
    │   ├── getIndex.js          Returns mock { cnIndexObj, mapsObj, unifiedReasonsObj }.
    │   ├── getSectionOfDB.js    Returns mock invoice data for a given process key.
    │   │                        Simulates 150ms network delay.
    │   ├── getValidationString.js  Returns the invoice number regex string.
    │   ├── getCashboxPattern.js    Returns the cashbox invoice regex string.
    │   └── sendToSheets.js      Logs the payload to console and returns "confirmed".
    │
    ├── hooks/
    │   └── useCreditNoteForm.js The brain of the app. All form state lives here.
    │                            Manages: loading, process selection, invoice lookup,
    │                            line selection, validation, submission, toasts.
    │                            Returns a flat object of state + handlers to App.jsx.
    │
    ├── components/
    │   ├── LoadingOverlay.jsx   Full-screen spinner shown during GAS calls.
    │   ├── HowToUse.jsx         Left panel. Static numbered steps + notice box.
    │   ├── ProcessSelect.jsx    "Choose process..." dropdown. Triggers lazy-loading.
    │   ├── InvoiceFields.jsx    Invoice number text input + Credit/Refund select.
    │   ├── CancellationReasons.jsx  Main reason (dropdown or text) + optional sub-reason.
    │   ├── InvoiceInfoDisplay.jsx   Shows invoice totals, existing CNs, cashbox warning,
    │   │                            or "Not Found!" depending on invoice lookup result.
    │   ├── LinesTable.jsx       The checkbox table of invoice lines. Editable amounts
    │   │                        and per-line comments. Select-all checkbox in header.
    │   └── SubmitButton.jsx     Submit button with spinner state during submission.
    │
    └── styles/
        └── main.css             All styles for the entire app. Single source of truth.
                                 No CSS modules, no styled-components — one flat file.
```

---

## 4. Data Flow — Step by Step

### On page load

```
App mounts
  └─► useCreditNoteForm (useEffect)
        ├─► gas.getIndex()          → sets processOptions, cnIndexObj, mapsObj, unifiedReasonsObj
        ├─► gas.getValidationString() → sets validationPattern (applied to invoice number input)
        └─► gas.getCashboxPattern()   → sets cashboxPattern (RegExp, used to detect cashbox invoices)
```

### User selects a process

```
ProcessSelect onChange
  └─► handleProcessChange(process)
        ├─ checks loadedProcesses cache (useRef, survives re-renders)
        ├─ if cached → setCurrentInvData(cached)
        └─ if not cached → gas.getSectionOfDB(process)
              └─► addSection → merges into currentInvData, caches in loadedProcesses
```

### User types an invoice number

```
InvoiceFields oninput
  └─► handleInvoiceInput(value)
        ├─ looks up value in currentInvData
        ├─ if found    → setInvoiceEntry(entry)   → InvoiceInfoDisplay + LinesTable render
        ├─ if not found → cashboxPattern.test(value)?
        │     ├─ YES  → setIsCashboxInvoice(true)  → orange warning box
        │     └─ NO   → setInvoiceEntry(null)       → "Not Found!"
        └─ always resets selectedLines = []
```

### User fills the rest of the form

```
CancellationReasons  →  setMainReason / setSubReason
InvoiceFields        →  setCreditOrRefund
LinesTable           →  handleLineToggle, handleSelectAll, handleAmountChange, handleLineCommentChange

selectedLines shape: [{ lineIndex, amount, lineComment }, ...]
  amount = null means "use original line amount"
```

### User submits

```
SubmitButton onClick
  └─► handleSubmit()
        ├─ validate: selectedLines.length > 0
        ├─ validate: creditOrRefund set
        ├─ validate: mainReason set
        ├─ validate each line: amount > 0 and ≤ original
        ├─ build answersObjArr → one object per selected line:
        │     { 'Invoice line(s)', 'Original invoice No.', 'Refunded or Credited',
        │       Amount, Description, Comment, 'Sub Comment', 'Line Comment', Process }
        └─► gas.sendToSheets(answersObjArr)
              ├─ success "confirmed" → toast("Submitted!") → resetForm()
              └─ failure            → toast("Submission failed: ...")
```

---

## 5. State in `useCreditNoteForm`

| State variable | Type | Purpose |
|---|---|---|
| `loading` | bool | Shows/hides LoadingOverlay |
| `indexData` | object | Bootstrap data from getIndex() |
| `validationPattern` | string | Regex applied to invoice number input |
| `cashboxPattern` | RegExp | Tests invoice numbers for cashbox format |
| `selectedProcess` | string | Currently chosen process key (e.g. "LPF") |
| `currentInvData` | object | All invoice data for selected process |
| `invoiceNumber` | string | Current invoice number input value |
| `creditOrRefund` | string | "Credit" or "Refund" |
| `mainReason` | string | Main cancellation reason |
| `subReason` | string | Sub-reason (conditional) |
| `invoiceEntry` | object \| null | Matched invoice data from currentInvData |
| `isCashboxInvoice` | bool | True when invoice matches cashbox pattern |
| `selectedLines` | array | Lines checked in LinesTable |
| `submitting` | bool | Disables submit button during GAS call |
| `toasts` | array | Active toast messages |

**`loadedProcesses`** is a `useRef`, not state — it caches process data across re-renders without
triggering a re-render itself when updated.

---

## 6. Component Tree

```
App
 ├── LoadingOverlay          (renders when loading = true)
 ├── [breadcrumb / title / subtitle]
 ├── panel-left
 │    └── HowToUse           (static, no props)
 └── panel-right
      ├── ProcessSelect       ← processOptions, selectedProcess, handleProcessChange
      │
      │   (renders only when selectedProcess is set)
      ├── InvoiceFields       ← invoiceNumber, creditOrRefund, validationPattern
      ├── CancellationReasons ← mainReason, subReason, mainReasonOptions, showSubReason, useDropdown
      ├── InvoiceInfoDisplay  ← invoiceNumber, invoiceEntry, isCashboxInvoice, cashboxFormUrl
      │
      │   (renders only when invoiceEntry is set)
      ├── LinesTable          ← lines, selectedLines, onLineToggle, onSelectAll,
      │                          onAmountChange, onLineCommentChange
      └── SubmitButton        ← onSubmit, submitting
```

All state and handlers flow **down** from `App` via props.
No prop drilling beyond 1 level — every component receives only what it needs.
No global state, no context, no external state library.

---

## 7. The GAS Bridge in Detail

```js
// src/api/gasClient.js

function callGAS(fnName, ...args) {
  return new Promise((resolve, reject) => {
    if (window.google?.script?.run) {
      // Production: use real Apps Script RPC
      google.script.run
        .withSuccessHandler(resolve)
        .withFailureHandler(reject)
        [fnName](...args);
    } else {
      // Dev: import matching fixture file dynamically
      import(`../fixtures/${fnName}.js`)
        .then(mod => resolve(mod.default(...args)));
    }
  });
}
```

The fixture file name **must match the Apps Script function name exactly**.
If you add a new backend function `getFoo()`, add `src/fixtures/getFoo.js` and call `gas.getFoo()`.

---

## 8. The `answersObjArr` Shape (what gets written to Sheets)

Each selected line produces one object. The array is passed to `sendToSheets()`:

```js
[
  {
    "Invoice line(s)":       1,                  // line number (1-based)
    "Original invoice No.":  "LPF-1234-5678",    // from invoiceNumber state
    "Refunded or Credited":  "Credit",            // from creditOrRefund state
    "Amount":                400.00,              // from LinesTable amount input
    "Description":           "Logistics Fee",    // from invoice line data
    "Comment":               "Admin Error",       // from mainReason state
    "Sub Comment":           "Price Adjustment",  // from subReason state (optional)
    "Line Comment":          "",                  // from per-line comment input
    "Process":               "LPF"               // from invoice line data
  },
  // ...one object per selected line
]
```

The Apps Script `sendToSheets()` function adds `Timestamp` and `Email Address`
server-side before writing to the sheet — the frontend never sends those.

---

## 9. Running Locally

```bash
cd credit-note-app
npm install
npm run dev
# → http://localhost:5173
```

Test with these mock invoice numbers (after selecting a process):

| Process | Invoice number | Result |
|---------|---------------|--------|
| LPF | `LPF-1234-5678` | Found — 2 lines, 1 existing CN |
| LPF | `LPF-2222-3333` | Found — 1 line, 1 in-progress attempt warning |
| LPF | `PRR-A0023-1045` | Cashbox warning (orange box) |
| Any | anything else | Not Found |

---

## 10. Building for Production (Apps Script Deployment)

```bash
npm run build
# Output: dist/index.html + dist/assets/*
```

The `dist/` folder contains the full app as static files.
To deploy into Apps Script:
1. Copy the contents of `dist/index.html` into your Apps Script `index.html`
2. Inline the JS/CSS from `dist/assets/` (or host them separately)
3. The app will detect `window.google.script.run` and use the real backend automatically

---

## 11. Adding a New Process Type

1. **Backend** — ensure `getIndex()` returns the new key in `cnIndexObj` and `mapsObj`
2. **Fixture** — add the new key + invoices to `src/fixtures/getSectionOfDB.js`
3. **Dropdown reason** — if the new process uses a dropdown for reasons (not free text),
   add its key to `DROPDOWN_PROCESSES` in `src/hooks/useCreditNoteForm.js`

No other files need to change.

---

## 12. Key Design Decisions

| Decision | Reason |
|---|---|
| Single CSS file (`main.css`) | Simple to maintain, easy to hand off, no tooling needed |
| `useRef` for process cache | Avoids re-renders when caching fetched data |
| All state in one hook | Every piece of form logic is in one place, easy to debug |
| Fixtures mirror function names | Adding a fixture for a new GAS function is trivial |
| `base: './'` in vite.config | Built assets use relative paths, required for Apps Script hosting |
| `appearance: none` on selects | Consistent chevron across all browsers |
