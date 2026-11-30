# CAT Catalogue Writer — Project Hand-Off Notes

**Repository:** `agrifooddatacanada/CAT_Catalogue_Writer`  
**Organization:** Agri-Food Data Canada (ADC) / Semantic Engine (University of Guelph)  
**Primary Author (Handing Off):** Niraj Patil (Sept 2025 – Nov 2026)  
**Snapshot Date:** 2026-11-30  
**Evaluated Branch / Commit:** `HANDOFF-BY-NIRAJ` @ `4b72d83` (1 commit ahead of `main` @ `23b2e02`, which includes PR #99)

---

## 1. Executive Summary & Current Health

**CAT Catalogue Writer** (`catalogue_writer` v0.1.0) is a client-side **React 19 + Redux Toolkit** single-page application that dynamically generates multi-page metadata authoring forms directly from untouched **OCA (Overlays Capture Architecture)** JSON schema packages. It validates inputs, integrates live **ORCID Public API v3.0** contributor search/lookup, migrates outdated records across schema versions, and exports deterministically canonicalized **JSON-LD (`dcat:CatalogRecord`)** files stamped with cryptographic **SAIDs (Self-Addressing Identifiers)** via `saidify`. It runs both **standalone** and **embedded inside ContextHub** (iframe, popup `window.opener`, or `?dataUrl=` deep-link).

### Verified Snapshot (2026-11-30)

| Metric / Check | Status | Details |
|---|---|---|
| **Jest Test Suite** (`npm test -- --watchAll=false`) | **PASS** | **7/7 suites passed, 23/23 tests passed, 0 console warnings** (~16.4s). |
| **Production Build** (`npm run build`) | **PASS** | Compiled cleanly with **0 errors, 0 warnings**. Main gzipped JS: `304.25 kB` (+ lazy route chunks `65.91 kB`, `4.07 kB`, `3.77 kB`). |
| **Codebase Footprint** | Healthy | `src/`: **66 source files (~13,346 LOC)** + **7 test files (~1,043 LOC)**; 21 OCA schemas (12 visible, 9 hidden); 12 sample outputs in `Output_Examples/`. |
| **UI Bilingual Parity (EN / FR)** | **100%** | **230 EN keys / 230 FR keys** in [`eng.json`](./src/utils/OpenAIRE/translations/eng.json) and [`fra.json`](./src/utils/OpenAIRE/translations/fra.json) (0 missing, 0 extra). |
| **Production Branch (`main`)** | Live | `23b2e02` (PR #99 merged 2026-11-30, publishing full `docs/` & `AGENTS.md`); auto-deploys to Azure Static Web Apps. |

---

## 2. Repository & Branch Hygiene

| Branch | Commit / Date | Status & Notes |
|---|---|---|
| `main` / `origin/main` | `23b2e02` (2026-11-30) | **Production branch.** Includes PR #98 and PR #99 (`about-catalogue-writer` documentation suite). Auto-deploys to Azure Static Web Apps. |
| `HANDOFF-BY-NIRAJ` *(local)* | `4b72d83` (2026-11-30) | **Active hand-off branch** (branched from `main` @ `23b2e02`). Contains CI test gating, manifest/test fixes, dead-file cleanup, and these hand-off notes. **Action: Push & open PR into `main` once ready.** |
| `develop` / `origin/develop` | Local `23b2e02` / Origin `de94a6b` | Fast-forwarded locally to `main` (`23b2e02`); `origin/develop` remains at `de94a6b` until synced after the `HANDOFF-BY-NIRAJ` PR is merged. |
| `about-catalogue-writer` / `origin/about-catalogue-writer` | `249d6a5` (2026-11-26) | Already merged into `main` via PR #99 (`23b2e02`). |
| `color-change` / `origin/color-change` | `d06e011` (2026-11-25) | Merged into `main` via PR #97 (`e0ef856`). **Intentionally retained.** |

**Completed Branch Cleanup (2026-11-30):**
- Deleted stale local branch `agents/fix-dev-server-options-schema` (`a98d2b2`).
- Deleted all **11 obsolete remote `origin/dependabot/npm_and_yarn/*` branches** from May–Aug 2026 (8 of 11 were already superseded/installed at equal or newer versions in [`package-lock.json`](./package-lock.json), `webpack-dev-server-5.2.6` is intentionally blocked by the CRA 5 `4.15.2` pin, and the remaining 2 were stale dev-only `webpack-dev-server` transitives).

---

## 3. Chronological Summary of All Work Completed (Sept 2025 – Nov 2026)

Across **314+ commits** (and 99 PRs), the application evolved from a single-schema OpenAIRE CRA prototype into a production, multi-schema, ContextHub-integrated platform:

### Phase 1 — Bootstrap, MVP Form Engine & Bilingual Support (Sept – Nov 2025)
- **Project bootstrap (`b8e193c`, `f75b1ad`, `0524b6b`, `f1763eb` — `evrankos`):** Initialized Create React App with Homepage, partial dynamic form, child popup editor, and basic validation.
- **Core authoring & review workflow (`9068b2e` – `38b54f4`):** Implemented 3-level nested forms, mandatory red asterisks, Edit mode, read-only View/Review page, JSON export, year-only `DatePicker` (`placeholder === "YYYY"`), expandable field descriptions (`Show more/less`), contextual Help pages ([`FormHelpPage.jsx`](./src/pages/FormHelpPage.jsx), [`ViewHelpPage.jsx`](./src/pages/ViewHelpPage.jsx)), and EN/FR language toggling across both static UI and OCA overlays.
- **CI/CD & cryptographic SAIDs (`865255d`, `4464213`, `2e59659`, `4b9f302`, `64061e6`):** Added Azure Static Web Apps workflow (`Mugisha` / `Steven-Mugisha`), deterministic JSON canonicalization ([`canonicalize.js`](./src/utils/canonicalize.js)), compact JSON-LD SAID generation via `saidify`, and goldenrod brand theming.

### Phase 2 — Multi-Schema Support & Dublin Core (Dec 2025 – Jan 2026)
- Added HomePage schema selector dropdown, Mandatory / Recommended / Complete field filtering, flat pagination, parent/child format & cardinality validation, and schema-to-`@context` mapping ([`schemaMapping.js`](./src/utils/schemaMapping.js)).
- Onboarded `Dublin_Core_Project` and `Dublin_Core_Repository` OCA packages (`d03c0d3`, `2c3498f`, `1da8a68`).

### Phase 3 — Redux Toolkit Architecture Refactor & Multi-Page Sidebar Engine (Feb – Apr 2026)
- **Major architectural refactor (`ee50822` / PR #21):** Replaced monolithic hook state (`useDynamicFormState.js`) with a normalized **Redux Toolkit store** (`fieldSchema`, `formValues`, `instanceCounts`, `mode`, `uploadFile`, `formUi`, `activePage`, `childFormNavigation`) and memoized selectors (`formSelectors.js`, `popupValidationSelectors.js`).
- **Auto-detection & SPA hosting (`23ab323`, `43efc61`, `2a8d75a`):** Emitted `@schema_id` on export, implemented automatic schema detection on `.json` upload with clear/reset, added [`staticwebapp.config.json`](./staticwebapp.config.json) SPA fallback, and curated 12 realistic examples in `Output_Examples/` (`OpenAIRE`, `Dublin Core`, `Basic DMP`).
- **ADC Form-Overlay multi-page UI (`a48b0cb`, `14806e7`, `55091ee`, `00d96e2`, `3a82167`, `8a82282`):** Implemented sectioning cards, child-page navigation stack (`NestedChildFormContent`), composite card views, checkboxes, Boolean Radio inputs, `TextareaAutosize`, automated schema discovery, and onboarded `Basic DMP`, `Project description` (RAiD), and `cataloguerecord_DCAT.top`.

### Phase 4 — ContextHub Schemas, Dot-Escaping & Deep-Link Ingestion (May – Aug 2026)
- **Supply-chain & build pinning (`52de31d`, `f29972c`):** Added [`.npmrc`](./.npmrc) (`save-exact=true`, `ignore-scripts=true`), `.gitattributes`, and pinned `webpack-dev-server` `4.15.2`.
- **ContextHub schema suite (`5a3a222`, `d317cdf`, `5fa7e8f`, `7259ced`):** Added all 5 ContextHub schemas (`dataset`, `project`, `questionnaire`, `sample`, `schema` catalogue records) and `dcat:CatalogRecord` `@type` / `@context` mappings.
- **RDF/DCAT dotted keys & self-healing normalization (`f3ec224`, `dbc2774`, `bb93395`, `673a89f`):** Introduced `DOT_TOKEN = "___$dot$___"` key escaping ([`pathEncoding.js`](./src/utils/pathEncoding.js)) and `normalizeNestedFields` ([`normalizeJson.js`](./src/utils/normalizeJson.js)) so nested and flat dotted attributes round-trip cleanly without corrupting Redux paths.
- **Character limits, ISO dates & ContextHub framing (`917192a`, `34e90eb`, `c9b1d15`, `03fc747`, `b9404a9`):** Added live regex-derived `maxLength` counters, ISO date UI, `?dataUrl=` loading with standalone REST `POST` **Update ContextHub**, and CSP `frame-ancestors` framing authorization.

### Phase 5 — Embedded ContextHub UX, ORCID & Revision Lineage (Sept – Oct 2026)
- **Responsive layout & mode logic (`79d3011`, `676fdab`, `e0dbeec`):** Redesigned sidebar as collapsible drawer for mobile/tablet, refined Write vs. Edit button/chip logic.
- **Iframe embedding & language sync (`73a7cd1`):** Added `checkIsIframe()` chrome stripping (hides logos, Home button, Footer, `beforeunload` prompt) and live `SET_LANGUAGE` `postMessage` synchronization.
- **ORCID v3.0 & revision lineage (`a73fcea`, `43d5c47`, `85d1dd0`, `26c1e15`):** Added `userContextSlice`, ContextHub verified ORCID banner, ORCID Public API `personal-details` name fetch, duplicate contributor ORCID blocking, immutable revision lineage (`dcterms.isVersionOf`, `dcterms.version`, `adms:versionNotes`), full ContextHub `EDIT` `postMessage` integration, and React Router v7 / `webpack-dev-server` v4.15 `setupMiddlewares` compatibility.

### Phase 6 — ORCID Search, Schema Upgrades, Hardening, Refresh, Docs & Handoff Cleanup (Nov 2026)
- **ORCID Registry Search & Schema Upgrade Flow (`dade01d` / PR #94):** Built native `<dialog>` portal [`OrcidSearchDialog.jsx`](./src/components/Stateful/DynamicFormComponents/OrcidSearchDialog.jsx) querying ORCID `expanded-search` with Solr `edismax` + broad-match fallback; fixed ContextHub stale prefill via `CLEAR_RECORD`; built end-to-end `migrateRecordToSchema()` ([`schemaMigration.js`](./src/utils/schemaMigration.js)) upgrade workflow with mapped count, missing required chips, and unmapped legacy value reference panel.
- **Comprehensive Quality, Security & Performance Overhaul (`63f7a2a` / PR #95 — 90 files, -6,505 / +5,032 lines):**
  - Moved OCA schemas to **lazy HTTP loading** via build-time `__SCHEMA_INDEX__` in [`config-overrides.js`](./config-overrides.js).
  - Hardened `postMessage` & `dataUrl` security ([`postMessageSecurity.js`](./src/utils/postMessageSecurity.js)), added [`ErrorBoundary.jsx`](./src/components/Stateless/ErrorBoundary.jsx), [`NotificationContext.jsx`](./src/components/Stateless/NotificationContext.jsx) (replacing `alert`/`confirm`), [`NotFoundPage.jsx`](./src/pages/NotFoundPage.jsx), O(1) `fieldsByPath`, per-branch `visitedRefs`, captureBase-scoped regex/page lookups, new SVG favicon/PWA icons, and removed legacy dead files (`Popup.jsx`, `FormInputChildren.jsx`, unused logos/fonts/CSS).
- **Prefill / StrictMode Fix & Dirty-State Guard (`aabe945` / PR #96):** Eliminated React 19 `StrictMode` double-mount prefill race (`shouldCommit`, `latestFieldsRef`, `pendingRecordRef`, `lastAppliedRecordJsonRef`), added `selectHasFormChanges` unchanged-edit guard, and added [`FormPage.prefill.test.jsx`](./src/pages/FormPage.prefill.test.jsx).
- **Visual Refresh, Updated Schemas & Large Multi-Select (`6f246be`, `d06e011`, `28789db`, `fe8b532` / PRs #97–#98):** Updated palette to `#E5B000` warm gold ([`theme.js`](./src/theme.js)); updated ContextHub dataset/sample/schema plugins (archiving `ContextHub_schema_catalogue_record` v0.1.0 to `hidden/` and activating v1.0.0); added searchable MUI `Autocomplete` when multi-select options exceed `15` ([`FormInputSingle.jsx`](./src/components/Stateful/DynamicFormComponents/FormInputSingle.jsx)) with tests ([`FormInputSingle.multiCategory.test.jsx`](./src/components/Stateful/DynamicFormComponents/FormInputSingle.multiCategory.test.jsx)).
- **Documentation Suite (`249d6a5` / PR #99 merged @ `23b2e02`):** Authored full developer onboarding guide, operations/user guide, AI context spec, and updated `README.md`.
- **Pre-Handoff CI & Repo Hardening (`4b72d83` on `HANDOFF-BY-NIRAJ`):** Added gating Jest `test_job` (Node 22) + upgraded GitHub Actions (`checkout@v4`, `github-script@v7`, `--no-save` OIDC install); reconciled `Basic DMP` & `ContextHub_schema_catalogue_record` lineage in `KNOWN_SCHEMA_MANIFEST`; silenced test warning in `FormPage.prefill.test.jsx`; deleted unused `src/utils/update-schema-addition.yml` and empty `state/` directory; pruned stale local & 11 obsolete Dependabot branches.

---

## 4. Architecture Map & Existing Documentation

Use these three companion documents (now live on `main` via PR #99) for complete technical details:

| Document | Purpose |
|---|---|
| [`docs/DEVELOPER_GUIDE.md`](./docs/DEVELOPER_GUIDE.md) | Deep-dive architecture: OCA bundle anatomy, 9 Redux slices & selectors, flattening/key encoding, nested child pages, ORCID, SAID export, schema upgrades, ContextHub `postMessage` contract, and quirks. |
| [`docs/OPERATIONS_AND_USER_GUIDE.md`](./docs/OPERATIONS_AND_USER_GUIDE.md) | Step-by-step runbooks (add/upgrade/hide/delete schemas, add ContextHub origins, update EN/FR translations, deploy) + full end-user manual. |
| [`AGENTS.md`](./AGENTS.md) | Compact, high-signal spec and hard invariants for AI coding assistants. |

### High-Level System Dataflow

```mermaid
flowchart LR
    subgraph Schemas["Build & Static Assets"]
        S1["public/schemas/*.json & hidden/*.json"] -->|"config-overrides.js"| S2["__SCHEMA_INDEX__"]
    end

    subgraph Entry["Entry Modes"]
        E1["Standalone User (HomePage Upload / Picker)"]
        E2["ContextHub Host (iframe / popup / ?dataUrl=)"]
    end

    subgraph App["CAT Catalogue Writer (React 19 + 9 Redux Slices)"]
        R1["schemaRegistry.js (Lazy fetch + SemVer/Manifest)"]
        R2["extractAttributes + extractPages + normalizeJson"]
        R3["FormPage / DynamicForm / OrcidSearchDialog"]
        R4["schemaMigration.js (Outdated Plugin Upgrade)"]
        R5["ViewPage (unflatten -> canonicalize -> saidifyUrn)"]
    end

    subgraph External["External Targets"]
        X1["ORCID Public API v3.0 (expanded-search & personal-details)"]
        X2["Local .json Download (dcat:CatalogRecord)"]
        X3["ContextHub (postMessage CATALOGUE_RECORD / REST POST)"]
    end

    S2 --> R1
    E1 --> R1
    E2 -->|"SET_RECORD / UPGRADE_RECORD / SET_USER_CONTEXT / SET_LANGUAGE"| R1
    R1 --> R2 --> R3
    R2 -->|"Outdated @schema_id"| R4 --> R3
    R3 <-->|"Live Search & Name Lookup"| X1
    R3 --> R5
    R5 --> X2
    R5 -->|"Allowlisted targetOrigin only"| X3
```

### Non-Negotiable Engineering Invariants (Day-1 Guardrails)

1. **Never hand-edit OCA schema JSONs** in `public/schemas/` or `public/schemas/hidden/` — mutating fields breaks the package SAID `d`. Adapt parser/UI code or request a regenerated OCA package from schema authors.
2. **4-Point Schema Sync** whenever adding, upgrading, hiding, or deleting a schema:
   - File location (`public/schemas/` vs `public/schemas/hidden/`)
   - `KNOWN_SCHEMA_MANIFEST` in [`src/utils/schemaRegistry.js`](./src/utils/schemaRegistry.js) (strictly **one** `status: "active"` per `family`)
   - `FALLBACK_SCHEMA_INDEX` in [`src/utils/schemaRegistry.js`](./src/utils/schemaRegistry.js) (used by Jest)
   - `SCHEMA_CONTEXT_MAP` in [`src/utils/schemaMapping.js`](./src/utils/schemaMapping.js)
   - Plus **restart `npm start` / re-run `npm run build`** so `__SCHEMA_INDEX__` refreshes.
3. **2-Point ContextHub Origin Sync** whenever adding a staging/production host domain:
   - `frame-ancestors` in [`staticwebapp.config.json`](./staticwebapp.config.json)
   - `EXACT_ALLOWED_ORIGINS` / `isAllowedOrigin()` in [`src/utils/postMessageSecurity.js`](./src/utils/postMessageSecurity.js)
4. **Never broadcast `CATALOGUE_RECORD` to `"*"`**: [`src/pages/ViewPage.jsx`](./src/pages/ViewPage.jsx) must keep `safePostMessage(..., { allowWildcardFallback: false })`.
5. **Preserve `FormPage.jsx` StrictMode & prefill guards:** Do not add `fields` to the auto-load `useEffect` dependency array; preserve `shouldCommit` in [`src/utils/loadSchemaIntoStore.js`](./src/utils/loadSchemaIntoStore.js).
6. **Respect `Boolean false` as a valid non-empty answer** across all validation and dirty-state checks.
7. **Respect `.npmrc`:** `save-exact=true` and `ignore-scripts=true` are intentional supply-chain guardrails; keep dependency versions pinned cleanly (`webpack-dev-server` intentionally stays pinned at `4.15.2` for CRA 5 compatibility).

---

## 5. Schemas, Localization & External Integrations Inventory

### Active Visible Schemas (`public/schemas/` — 12 files)
- **5 ContextHub Production Schemas:** `ContextHub_dataset_catalogue_record` (`EMEb1rkd...`), `ContextHub_project_catalogue_record` (`EE4QpFQw...`), `ContextHub_questionnaire_catalogue_record` (`ELj685L9...`), `ContextHub_sample_catalogue_record` (`EBnRcfUj...`), `ContextHub_schema_catalogue_record` v1.0.0 (`EPfNmX2y...`, `isVersionOf` deprecated v0.1.0 `EKXaGk0p...` in `hidden/`).
- **7 General / Research Schemas:** `Basic DMP` v1.0.0 (`EA5-t0o...`, `isVersionOf` deprecated v0.1.0 `EOuPm5G...` in `hidden/`), `cataloguerecord_DCAT.top`, `Dublin_Core_Project`, `Dublin_Core_Repository`, `OpenAIRE Application Profile Parent`, `Project description` (`Project_schema_v2.json`), `schema_catalogue_record`.
- **9 Archived / Experimental Schemas (`public/schemas/hidden/`):** `Basic_DMP_OCA_package_v6.json` (v0.1.0), `ContextHub_schema_catalogue_record_OCA_package.json` (v0.1.0), `DataCite_OCA_package.json`, `dataset_catalogue_record_OCA_package.json` *(read directly by `FormPage.prefill.test.jsx`!)*, `OpenAIRE_OCA_package_Original.json`, `Project_OCA_package.json`, `Project_OCA_package.v1.json`, `Project_RAiD_schema.json`, `q-002-test.json`.

> [!NOTE]
> **Schema-Level French Coverage:** While static UI chrome has 100% EN/FR parity (230 keys), inspecting the OCA packages shows that only `Dublin_Core_Project`, `Dublin_Core_Repository`, `OpenAIRE_OCA_package`, and hidden `q-002-test` currently contain `fra` form/label overlays. All 5 ContextHub schemas currently ship `eng` overlays only. Once schema authors publish updated ContextHub OCA packages containing `fra` overlays, the app's dynamic re-localization engine will display them automatically with no code changes.

### External Services & Origins
- **ContextHub Allowlisted Origins:** `https://csdcc.datacontexthub.org`, `https://contexthub-dev.climatesmartagrifood.ca`, `https://[*.]semanticengine.org`, `http(s)://localhost:*`, `http(s)://127.0.0.1:*`.
- **ORCID Public API v3.0 (unauthenticated, CORS-enabled):**
  - `https://pub.orcid.org/v3.0/expanded-search/` (contributor search in [`src/utils/orcidUtils.js`](./src/utils/orcidUtils.js))
  - `https://pub.orcid.org/v3.0/{orcid}/personal-details` (name lookup)
- **Static External Assets / Links:** Google Fonts (`Roboto`), `https://agrifooddatacanada.ca/`, `https://www.semanticengine.org/`, `https://www.cfref-apogee.gc.ca/home-accueil-eng.aspx`.

---

## 6. Deployment, Access & Ownership

- **CI/CD Workflow:** [`.github/workflows/azure-static-web-apps-zealous-mud-0d3297f0f.yml`](./.github/workflows/azure-static-web-apps-zealous-mud-0d3297f0f.yml)
  - Triggers on `push` and `pull_request` (`opened`, `synchronize`, `reopened`, `closed`) targeting `main`.
  - Runs **`test_job`** first (`actions/checkout@v4`, `actions/setup-node@v4` on Node 22, `npm ci`, `CI=true npm test -- --watchAll=false`).
  - Once `test_job` passes, **`build_and_deploy_job`** builds from `/` (`output_location: "build"`) and deploys via `Azure/static-web-apps-deploy@v1` using GitHub OIDC (`id-token: write`, `actions/github-script@v7`, `npm install --no-save @actions/core@1.6.0 @actions/http-client`) + repository secret `AZURE_STATIC_WEB_APPS_API_TOKEN_ADCCATALOGWRITERTESTING`.
  - PRs automatically receive ephemeral Azure SWA staging preview URLs that tear down on PR close (`close_pull_request_job`).
- **Admin-Owned Infrastructure & Coordination Points:**
  - GitHub repository admin settings (secrets, branch protection, Dependabot settings) and Azure Portal access to the Static Web App resource (`zealous-mud-0d3297f0f` / `ADCCATALOGWRITERTESTING`) are managed by Agri-Food Data Canada / organization administrators (not held by the outgoing developer).
  - Coordinate cross-team changes with the **ContextHub engineering team** (`postMessage` contract, new host origins, schema plugin SAIDs) and **ADC/Semantic Engine schema authors** (upstream untouched OCA packages).

---

## 7. Completed Pre-Handoff Actions & Future Backlog

### Completed Pre-Handoff Improvements (Done 2026-11-30)
- [x] Merged `about-catalogue-writer` (`docs/`, `AGENTS.md`, `README.md`) into `main` via **PR #99** (`23b2e02`) and fast-forwarded local `develop`.
- [x] Pruned stale local branch `agents/fix-dev-server-options-schema` and deleted all **11 obsolete remote Dependabot branches** (intentionally keeping `color-change`).
- [x] Added gating Jest **`test_job`** (Node 22) and upgraded GitHub Actions (`checkout@v4`, `github-script@v7`, `--no-save` OIDC install) in [`.github/workflows/azure-static-web-apps-zealous-mud-0d3297f0f.yml`](./.github/workflows/azure-static-web-apps-zealous-mud-0d3297f0f.yml).
- [x] Reconciled `Basic DMP` active/deprecated entries (`Basic_OCA_package.json` `EA5-t0o...` v1.0.0 `active`, `isVersionOf` hidden `EOuPm5G...` v0.1.0 `deprecated`) and added `isVersionOf` lineage on `ContextHub_schema_catalogue_record` v1.0.0 in [`src/utils/schemaRegistry.js`](./src/utils/schemaRegistry.js).
- [x] Silenced the MUI Select casing console warning in [`src/pages/FormPage.prefill.test.jsx`](./src/pages/FormPage.prefill.test.jsx) (Jest now runs with **0 warnings**).
- [x] Removed inactive `src/utils/update-schema-addition.yml` and empty root `state/` directory, and synced [`AGENTS.md`](./AGENTS.md), [`docs/DEVELOPER_GUIDE.md`](./docs/DEVELOPER_GUIDE.md), and [`docs/OPERATIONS_AND_USER_GUIDE.md`](./docs/OPERATIONS_AND_USER_GUIDE.md).

### Remaining Future Backlog (Decide as Per Future Requirements)
1. **Finalize `HANDOFF-BY-NIRAJ` PR:** Re-export `HANDOFF_NOTES.pdf` if desired, push `HANDOFF-BY-NIRAJ` (`4b72d83`), and merge into `main` (and sync `origin/develop`).
2. **Hidden / experimental schema disposition (as needed):** Decide fate of `hidden/OpenAIRE_OCA_package_Original.json` (shares SAID `ELFQbADu3w...` with visible `OpenAIRE_OCA_package.json`), unfinished `hidden/DataCite_OCA_package.json` (placeholder SAID `####digest_of_oca_datacite_package####`), and `hidden/q-002-test.json`.
3. **Automated 4-Point Schema Sync Jest test:** Scan `public/schemas/` and `public/schemas/hidden/` in Jest to assert every JSON stays synced with `FALLBACK_SCHEMA_INDEX`, `KNOWN_SCHEMA_MANIFEST` (≤ 1 `active` per family), and `SCHEMA_CONTEXT_MAP`.
4. **Expanded test coverage:** Add unit/integration tests for [`src/pages/ViewPage.jsx`](./src/pages/ViewPage.jsx) (`generateCatalogueRecord` canonicalization/SAID output, `isPublished` lineage, dataset version mirroring, `postMessage` fallback download) and [`src/pages/HomePage.jsx`](./src/pages/HomePage.jsx) (upload size/parse validation, `@schema_id` lock, upgrade launch).
5. **Accessibility contrast review:** [`src/theme.js`](./src/theme.js) uses warm gold `#E5B000` with `#FFFFFF` text on contained primary buttons and `#E5B000` text accents on white backgrounds. Verify contrast ratios if WCAG 2.1 AA certification is required.
6. **Long-term toolchain migration (CRA 5 → Vite):** `react-scripts` 5.0.1 is unmaintained and accounts for GitHub's Dependabot advisory count (137 alerts reported on the default branch as of 2026-11-30) as well as the `react-app-rewired` + Node polyfill + `webpack-dev-server` `4.15.2` pin in [`config-overrides.js`](./config-overrides.js). Migrating to Vite (replacing `__SCHEMA_INDEX__` with a Vite plugin and configuring Node polyfills for `saidify`) is the cleanest long-term modernization path.
7. **French OCA overlays for ContextHub schemas:** Coordinate with OCA schema authors to include `fra` overlays in future ContextHub schema releases.

---

## 8. Incoming Maintainer Day-1 / Week-1 Checklist

- [ ] **Clone & verify locally:** Run `npm ci`, `npm test -- --watchAll=false` (expect 7/7 suites, 23/23 tests passing, 0 warnings), `npm run build` (expect clean compile), and `npm start` (`http://localhost:3000`).
- [ ] **Read core docs (30 min):** Skim [`AGENTS.md`](./AGENTS.md), then read [`docs/DEVELOPER_GUIDE.md`](./docs/DEVELOPER_GUIDE.md) and Part 1 of [`docs/OPERATIONS_AND_USER_GUIDE.md`](./docs/OPERATIONS_AND_USER_GUIDE.md).
- [ ] **Exercise all 4 end-to-end flows locally:**
  1. Create a new record using `ContextHub_dataset_catalogue_record`, use **Search ORCID Registry**, review, and download `.json`.
  2. Re-upload the downloaded `.json` on HomePage → View → Edit (confirm **Update & Review** stays disabled until a field changes) → add Revision Notes → re-export.
  3. Test an upgrade flow using a sample record tagged with deprecated `@schema_id: "EKXaGk0pzYY8hMX0uAzyU3gOTPw1saFN-IPzgHWw7I1I"` (`ContextHub_schema_catalogue_record` v0.1.0 → v1.0.0).
  4. Test embedded chrome via `http://localhost:3000/form/contexthub-dataset-catalogue-record?schema=ContextHub_dataset_catalogue_record&iframe=true&mode=write&lang=fr&orcidVerified=true&userOrcid=0000-0002-1825-0097&userName=Jane%20Doe`.
- [ ] **Coordinate access & contacts:** Confirm write/PR access on GitHub, identify the ADC repo/Azure SWA administrator, and connect with the ContextHub engineering team and schema authors.
