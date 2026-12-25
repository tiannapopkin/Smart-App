# Nutrition Snapshot

A patient-facing SMART on FHIR app for **people receiving nutrition support**, such as IV (parenteral) nutrition or tube feeding. After sign-in, the patient sees their **biometrics** and the **labs nutrition teams monitor**, with trends, plain-language explanations, and a **"For your next visit"** summary. They can **share it with a new provider through a SMART Health Link and QR code** instead of filling in intake forms.

It runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds **synthetic patients only**.

- **App:** https://tiannapopkin.github.io/nutrition-snapshot/launch.html
- **Repository:** https://github.com/tiannapopkin/nutrition-snapshot

| Summary tab | Labs tab | Phone |
| --- | --- | --- |
| ![Summary tab with For your next visit and Latest results](docs/screenshots/summary.png) | ![Labs tab with albumin, hemoglobin, and glucose cards and charts](docs/screenshots/labs.png) | ![Summary tab at phone width](docs/screenshots/phone.png) |

Screenshots show Grace Whitfield, a custom synthetic test patient made for this app (see [Custom test patients](#custom-test-patients)).

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://tiannapopkin.github.io/nutrition-snapshot/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No launcher setup is needed: `launch.html` already contains the sandbox settings. |
| Launch mode | Patient standalone launch (sandbox launch type `3`) |
| Setup needed | **None.** Open the link, choose a patient, and approve. All settings are built in (see Requirement 3). |

Steps:

1. Open the first URL above. The page shows "Starting patient sign-in…" and redirects to the sandbox.
2. On **Patient Login**, choose a patient. Leave the password empty (the sandbox accepts any password) and select **Login**.

   | Demo patient | What you will see |
   | --- | --- |
   | **Grace Whitfield** | Custom patient on nutrition support (start here): a year of recent results, weight and albumin going down, Low and High markers taken from the record's own ranges, and a full visit summary |
   | **Mr. Ervin Cummings** | Full record with older results, so the visit summary says the newest result is over a year old |
   | **Mr. Bret Abdul Hayes** | Partial record: most labs have only one result, so they show no chart or trend |
   | **Mr. Abdul Koepp** | Missing labs: "No results on file for: Albumin, ALT (liver)", and no albumin line in the visit summary |
   | **Jordan Ellis** | Custom patient with no results, so the empty-state message |

3. On **Authorize App Launch**, review the requested permissions and select **Approve**.
4. The browser returns to `index.html`. **Success:** a teal **Nutrition Snapshot** bar with the patient's name and **Log out**, a patient banner, and three tabs: **Summary**, **Biometrics**, **Labs**.
5. On **Summary**, read **For your next visit** and **Latest results**. Select a test name to jump to its tab.
6. Open **Biometrics** or **Labs**. Hover over or tap a chart point to see its date and value, or focus a chart and use the arrow keys. Use **Last 6 / Last 12 / All** to change the chart range. Open **View all results** or **ⓘ Learn more** on any card.
7. Back on **Summary**, select **Create link and QR code** under **Share with your care team**. Scan the QR code with a phone, or select **Preview what they will see**.
8. Optional: **Print** (or Save as PDF) and **A+ Larger text** are in the patient banner. **Log out** clears the session; open `launch.html` again to try another patient.

`health.html` confirms the site is being served. If sign-in shows an error, close the tab and start again from step 1.

## Requirement 1: Working app and clear purpose

**Who it is for:** patients on nutrition support, and the caregivers who help them.
**Problem:** patients on nutrition support are monitored with frequent weights and lab work, but they rarely see those results together or understand them. Their information is spread across several care teams (doctors, specialists, dietitians, pharmacists, home health nurses), so the patient becomes the messenger, repeating the same history on every intake form. Warning signs such as unplanned weight loss or falling albumin can go unnoticed between visits.
**What the user can do:**

- See their latest **biometrics** (weight, BMI, height) and **recent labs** (albumin, hemoglobin, glucose, triglycerides, potassium, BUN, creatinine, ALT) as cards with value, unit, and date.
- Read a **For your next visit** summary that lists results to ask about, downward trends, how old their newest results are, and labs with no results on file.
- Explore **interactive charts** for weight, albumin, glucose, and triglycerides: hover, tap, or use the arrow keys for exact values, and switch between the last 6, last 12, or all readings. Guideline cut-offs appear as dashed lines.
- Open **View all results** for a full dated history, and **Learn more** for a plain-language note written for nutrition support.
- **Share** a SMART Health Link and QR code containing an International Patient Summary (Requirement 6).
- **Print** or save a clean summary, and switch to **larger text**.

**Changes from the starter app:** the starter showed the signed-in patient's identity, then (after the course prompt) four observations in a table. This version:

- refocuses the app on nutrition support, with 11 measurements and labs chosen for that purpose
- replaces the table with a portal-style layout (top bar, patient banner, tabs, result cards) modeled on MyChart
- adds interactive SVG charts with range buttons, tooltips, and keyboard support
- adds High/Low markers, the visit summary, the Latest results table, View all results, Learn more notes, print and larger-text options
- adds the International Patient Summary and SMART Health Link sharing
- limits sign-in to five demo patients that show every display state

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic data). The app only reads data from the FHIR server. It never creates, updates, or deletes resources. (The custom test patients were loaded once, separately; see [Custom test patients](#custom-test-patients).)

| Resource | Requests (all GET) | Used for |
| --- | --- | --- |
| Patient | `Patient/{id}` (via `client.patient.read()`) | Banner (name, sex, birth date, age), top bar, sex-specific guidelines, IPS |
| Observation | `Observation?patient={id}&code=http://loinc.org\|{codes}&_sort=-date&_count=50`, one search per measurement or lab | Cards, charts, trends, visit summary, Latest results, IPS |

| Card | LOINC code(s) requested |
| --- | --- |
| Weight | 29463-7 |
| BMI | 39156-5 |
| Height | 8302-2 |
| Albumin | 1751-7 |
| Hemoglobin | 718-7 |
| Glucose | 2339-0, 2345-7 |
| Triglycerides | 2571-8 |
| Potassium | 6298-4, 2823-3 |
| BUN | 6299-2, 3094-0 |
| Creatinine | 38483-4, 2160-0 |
| ALT | 1742-6 |

Where a test has two common codes (for example blood vs serum), both are requested in one search.

**How the resources relate:** every Observation points to its patient through `Observation.subject` (for example `"Patient/b788…"`). The app searches with `client.patient.id`, the patient selected during SMART sign-in, never a hardcoded ID, so it only receives the signed-in patient's results. In the shared IPS, each Observation's `subject` points to the Patient entry in the same document Bundle.

**How the app uses the responses:**

- It keeps Observations whose `code.coding` matches the requested LOINC codes (`withCode()`).
- It picks the newest result by `effectiveDateTime`, then `effectivePeriod.start`, then `issued` (`latest()`).
- It reads `valueQuantity.value` and `.unit`. Weight is shown in lb with kg, and height in ft/in with cm, for display only.
- Charts and trends use the newest dated results, one per day (`lastReadings()`, `renderChart()`).
- High/Low markers come from `Observation.interpretation`, then `Observation.referenceRange`, then general adult guidelines (`rangeFlag()`). `Patient.gender` selects the hemoglobin and creatinine guideline. Grace Whitfield's results carry their own `referenceRange` and `interpretation`, so her markers and chart lines come from the record. The built-in sandbox patients have neither, so their markers use the guidelines.

**Code:** all requests are in `index.html`: `loadResults()` and `searchObservations()` run the searches; `showResults()` and `renderResults()` build the page; `showVisitSummary()`, `showGlance()`, `weightCard()`, `labCard()`, and `renderCard()` present the data; `ipsBundle()` and `createHealthLink()` build the shared summary.

## Requirement 3: SMART workflow and settings

Library: [`fhirclient.js` 3.0.1](https://docs.smarthealthit.org/client-js/), loaded from jsDelivr.

| Component | In this app |
| --- | --- |
| Launch type | **Standalone patient launch**, started by the patient opening `launch.html` (not from inside an EHR). The sandbox launch type is `3` (patient standalone), encoded in the `launchOptions` list together with the four demo patient IDs offered at sign-in. The `launch/patient` scope asks the server to select a patient, and the patient ID comes back with the access token as **launch context**. |
| FHIR server base URL (`iss`) | `sandboxIss`, built as `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. `authorize()` reads `{iss}/.well-known/smart-configuration` to find the authorization and token endpoints. |
| Client ID | `my_web_app`: identifies the application to the authorization server. It is public, not a secret. The app is a public client with **no client secret**, and PKCE protects the code exchange instead. An access token is different again: a temporary credential issued after sign-in that grants access to data. |
| Scopes | `launch/patient`: select a patient and return that patient's context. `openid fhirUser`: return an ID token naming the signed-in user. `patient/Patient.read`: read the signed-in patient's Patient record. `patient/Observation.read`: read that patient's Observations. Both data scopes are read-only and needed by the cards, charts, and IPS. The server may grant fewer scopes than requested. Requests outside the granted scopes fail with 401/403, and the app shows a plain-language message while keeping the patient banner. |
| Redirect URI | `index.html`, resolved by the library to `https://tiannapopkin.github.io/nutrition-snapshot/index.html`. The authorization server sends the browser here with the authorization code. It must match the app's registered redirect URI, so codes are only delivered to this app. (The SMART sandbox accepts any redirect for testing.) |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. The library performs discovery, creates the PKCE `code_verifier`, `code_challenge`, and a `state` value, saves them in `sessionStorage`, and redirects the browser to the authorization endpoint. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`. It checks `state`, sends the authorization code and `code_verifier` to the token endpoint, receives the access token and the patient ID, and returns a `client`. Every `client.request()` then sends `Authorization: Bearer {access token}` to the FHIR server. |

Flow: `launch.html` → sandbox patient login and approval → redirect to `index.html?code=…&state=…` → code exchanged for an access token and patient context → FHIR requests with the token. See the diagram below.

## Requirement 4: Accurate and understandable information

- **Presentation:** patient-facing labels (Weight, Albumin, "BUN (urea nitrogen)"), dates such as "Feb 15, 2021", and the number and unit always shown together with the result's own date.
- **Markers:** "▲ High" and "▼ Low" use a word and an arrow, so they don't rely on color alone. The visit summary words these neutrally ("Ask about your hemoglobin result…"). A footnote explains how markers are decided, and Learn more notes explain each test.
- **Missing data:** a biometric with no value shows **"Not recorded"**. Labs with no results are listed by name as "No results on file for: …" rather than silently left out (see Abdul Koepp), and the visit summary suggests asking whether they should be checked. A patient with no nutrition results sees an empty-state message, not a blank page. Charts and trends only appear with at least 2 readings. FHIR `name` is treated as a list that may be empty.
- **Not recorded ≠ none:** the page states that conditions, medicines, allergies, and nutrition orders are not shown, *"which does not mean you have none."* The shared IPS marks those sections "Not included in this summary" (`emptyReason` = `unavailable`), never "no known allergies".
- **Old results:** synthetic records can be years old. Every result shows its date, and the visit summary says when the newest result is over a year old and suggests asking when labs are next due.
- **Data quality:** the sandbox records total protein (LOINC 2885-2) in the wrong unit (for example "77.9 g/dL", when the normal range is about 6–8 g/dL). Showing it would mislead a patient, so the app leaves total protein out.
- **Loading and errors:** loading states are shown as text. Errors are in plain language (for example "Log out, then sign in again" for 401/403), and the patient banner stays visible.
- **Guidelines used when the record gives no range** (general adult values):
  - BMI below 18.5 is Low.
  - Albumin below 3.5 g/dL is Low.
  - Hemoglobin outside 13.5–17.5 g/dL (men) or 12.0–15.5 g/dL (women) is Low or High.
  - Glucose outside 70–140 mg/dL is Low or High (whether the patient had eaten is unknown).
  - Triglycerides above 150 mg/dL are High.
  - Potassium outside 3.5–5.0 mmol/L is Low or High.
  - BUN outside 7–20 mg/dL is Low or High.
  - Creatinine above 1.3 mg/dL (men) or 1.1 mg/dL (women) is High.
  - ALT above 56 U/L is High.

## Requirement 5: Responsible development

- **Synthetic data:** the app connects only to the SMART Health IT sandbox, whose patients are synthetic, and a line under the patient banner says so. It must not be used with real patient data.
- **Secret protection:** the repository contains no passwords, tokens, or client secrets. The app is a public client with no secret. The access token exists only in the browser tab's `sessionStorage` (managed by `fhirclient.js`), is never written to the repository or the shared summary, and is cleared by **Log out**. The Health Link's encryption key is generated in the browser and placed after `#` in the link, which browsers do not send to servers, so the link server only stores encrypted data. The demo recording does not show token values.
- **Limitations:**
  - Reads only Patient and Observation. It does not show nutrition orders (for example the TPN formula), conditions, medications, or allergies.
  - Magnesium, phosphorus, and prealbumin are also monitored during nutrition support, but the sandbox has no results for them. Total protein is excluded because of the unit error above.
  - Guideline markers are general adult values. They don't account for age, kidney disease, fluid status, or personal targets, and they are not medical advice. Albumin is an imperfect nutrition marker, as the app explains.
  - Searches return up to 50 results per test.
  - The Health Link uses the public demonstration server `api.vaxx.link` and the public viewer `viewer.tcpdev.org`. A link can be opened many times, but the demo server removes links after a while (a link created on Dec 21, 2026 was gone by Dec 23), so create a new link when testing. Links have no passcode, and anyone holding one can view the summary. A real deployment would host its own encrypted files, with a passcode and a set expiry.
  - Sandbox only. A real EHR would need its own client registration and redirect URI.

## Requirement 6: "Kill the Clipboard" feature

**What it shares:** an **International Patient Summary (IPS)**, a FHIR document Bundle containing a Composition, the Patient, and the newest Observation for each biometric and lab on the page. It has **Vital signs** and **Results** sections, plus the required Problems, Allergies, and Medications sections marked "Not included in this summary".

**How it works** (`createHealthLink()` and `ipsBundle()` in `index.html`):

1. The patient selects **Create link and QR code** on the Summary tab.
2. The app builds the IPS from data already loaded, so no new FHIR requests are needed.
3. It encrypts the IPS in the browser with a random 256-bit key (JWE, `alg: dir`, `enc: A256GCM`) using the `jose` library.
4. It creates a link on the SMART Health Links demo server (`POST api.vaxx.link/api/shl`) and uploads the encrypted file with the returned management token.
5. It builds a `shlink:/` payload with the manifest URL, the key, and a label, and puts it after `#` in a viewer link.
6. It shows the link as a **QR code**, with **Copy link** and **Preview what they will see**.

**What the recipient sees:** scanning the QR code opens the SMART Health Card viewer, which fetches the encrypted file, decrypts it with the key in the link, and shows the patient's name, date of birth, and results with dates.

| Patient creates a link and QR code | Recipient's view after scanning |
| --- | --- |
| ![Share with your care team card showing a QR code and health link](docs/screenshots/share.jpg) | ![SMART Health Card viewer showing the International Patient Summary with vital signs and lab results](docs/screenshots/viewer.jpg) |

**How it reduces repeated data entry:** instead of a patient recalling their weight and recent labs on an intake clipboard, a new dietitian, home infusion pharmacy, or clinic scans one code and receives structured, standards-based data (IPS and LOINC) that their system can display or import.

**What works now and what is planned:** creating, encrypting, hosting, QR display, and viewing all work with synthetic data. Shared values are rounded to the same decimals the app shows. Demo-server links are removed after a while, so a new link is created for each test. Planned improvements: a passcode and expiry on the link, letting the patient choose which results to include, adding nutrition orders and medications to the IPS, and hosting files on a server the app controls.

## Real-world next steps

In a real care setting, Nutrition Snapshot would need more than the sandbox can show:

- **Results from every source.** Patients get labs at hospitals, clinics, outside labs, and through their home care team. A real version would connect to each of the patient's providers and combine the results in one view.
- **Personal goals.** Targets for weight and labs are set by each patient's care team. The app would show those goals (the FHIR Goal resource) instead of general adult guidelines.
- **The full nutrition picture.** It would add the nutrition order itself (formula, rate, calories), medications, and labs such as magnesium, phosphorus, and prealbumin.
- **Context for weights.** Weight changes can reflect fluid shifts or illness, not only nutrition. Showing how and when a weight was taken would help avoid misleading trends.
- **Two-way updates.** Patients could add home readings, such as daily weights, and the care team could be alerted to meaningful changes, so everyone works from current information instead of a one-time snapshot.
- **Caregiver access.** Family members who help with care could have their own sign-in and permissions (proxy access), instead of using the patient's.
- **Language and readability.** Explanations in more languages and plain-language wording tested with patients.
- **Safer sharing.** A passcode and set expiry on links, letting the patient choose what to share, and a record of who viewed it.

## Custom test patients

The built-in sandbox patients are general Synthea records, so none of them looks like a person on nutrition support. I made two synthetic test patients for this app and loaded them into the open SMART sandbox FHIR server (`https://r4.smarthealthit.org`), which the sign-in sandbox reads from.

| Patient | FHIR id | File | Contents |
| --- | --- | --- | --- |
| Grace Whitfield | `Patient/5213772` | `data/demo-patient-grace.json` | 1 Patient and 93 Observations from Jan to Dec 2026: monthly weight and BMI, height, and 8 rounds of the 8 labs. Each lab has a `referenceRange` and an `interpretation` (H, L, or N). |
| Jordan Ellis | `Patient/5213780` | `data/demo-patient-jordan.json` | 1 Patient with no Observations, for the empty state. |

**How they were made:** each file is a FHIR `transaction` Bundle. It was sent with one `POST` to the server's base URL. The Patient entry uses `urn:uuid` as its `fullUrl`, and each Observation's `subject` points to that `urn:uuid`, so the server links them to the new Patient id in one step. The Patient is tagged with an identifier (`https://github.com/tiannapopkin/nutrition-snapshot|demo-patient-grace`) and uses `ifNoneExist`, so sending the file again does not create a second Grace.

**Why the file is kept here:** the sandbox is shared and public, so anyone can change or delete its data. (A built-in patient this app first used, Ada Lovelace, was deleted by someone else in December 2026.) If a custom patient is gone, send its file again as a `POST` to `https://r4.smarthealthit.org/` with `Content-Type: application/fhir+json`, then put the new Patient id in `demoPatients` in `launch.html`. Only resend a file if the patient is gone, because the Observations in Grace's file would otherwise be added twice.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts patient standalone sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and the whole app: sign-in completion, data requests, tabs, cards, charts, visit summary, health link. |
| `data/` | FHIR transaction Bundles for the custom test patients Grace Whitfield and Jordan Ellis. |
| `docs/screenshots/` | Screenshots used in this README (synthetic data). |
| `health.html` | Static hosting check. |
| `launch/launch.html` | Starter-app patient-picker page, not used by this app's main flow. |
| `prompts/` | The course prompt used to start the Observation work. |
| `.nojekyll` | Serves files as they are on GitHub Pages. |

## Diagram

```mermaid
sequenceDiagram
  autonumber
  actor P as Patient
  participant L as launch.html (GitHub Pages)
  participant A as SMART sandbox (auth)
  participant I as index.html (GitHub Pages)
  participant F as SMART Health IT R4 FHIR
  participant J as jose (CDN)
  participant V as api.vaxx.link
  participant R as Recipient + SHL viewer

  P->>L: Open launch.html
  L->>A: authorize() with launch type 3 and patient scopes
  A-->>P: Patient login (4 demo patients) + approve scopes
  A->>I: Redirect to index.html with a one-time code
  I->>A: Exchange code and PKCE verifier for token
  A-->>I: access_token + patient id (launch context)

  Note over I,F: Load the record
  I->>F: GET Patient by id
  F-->>I: Patient
  loop Each biometric and lab (11 searches)
    I->>F: GET Observation by patient + LOINC code, newest first
    F-->>I: Observations
  end
  I->>I: Cards, charts, visit summary, Latest results

  Note over P,R: Share with your care team
  P->>I: Create link and QR code
  I->>I: Build IPS document Bundle
  I->>J: Encrypt Bundle (JWE, A256GCM)
  J-->>I: JWE (random 32-byte key stays in browser)
  I->>V: POST /api/shl
  V-->>I: link id + management token
  I->>V: POST encrypted file (with management token)
  I-->>P: QR code + viewer link (key kept after the hash)
  P->>R: Recipient scans QR
  R->>V: Fetch encrypted file
  R->>R: Decrypt with key from link, show summary
```

## How this was built

I started from the Break the Code starter app and used AI-assisted coding ("vibe coding"), beginning with the course prompt. I then directed each change myself. I chose the nutrition-support focus because these patients rely on frequent weights and labs shared across several care teams, then picked the biometrics and labs, shaped the wording and layout (modeled on patient portals), and decided what to leave out, such as total protein. I tested each change with synthetic patients and checked which sandbox patients have nutrition data. Because none of them looked like a person on nutrition support, I designed two custom test patients and loaded them into the sandbox as FHIR transaction Bundles.

References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) · [CMS Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)
