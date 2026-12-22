# SMART Patient App: appointment-ready health summary

A patient-facing SMART on FHIR app that helps a patient **prepare for a doctor's appointment**. After the patient signs in, the app shows who they are, their most recent height, blood pressure, and cholesterol results in plain language, flags results that are out of range, shows their recent blood pressure trend, and lets them print or save a one-page summary to bring to the visit.

Built for the HL7 **Break the Code** Fall 2026 credential. Static files only (HTML, CSS, JavaScript), hosted on GitHub Pages, using the [`fhirclient`](https://github.com/smart-on-fhir/client-js) library (v3.0.1). **All data is synthetic.**

| | Link |
| --- | --- |
| **Start here (patient sign-in)** | https://tiannapopkin.github.io/Smart-App/launch.html |
| App page (after sign-in) | https://tiannapopkin.github.io/Smart-App/ |
| Hosting check | https://tiannapopkin.github.io/Smart-App/health.html |
| Source code | https://github.com/tiannapopkin/Smart-App |

---

## Launch instructions

No settings, accounts, or passwords are needed. The sandbox and all configuration values are built into `launch.html`.

1. Open **https://tiannapopkin.github.io/Smart-App/launch.html**.
2. The page shows "Starting patient sign-in…" and sends the browser to the **SMART Health IT R4 sandbox** (`launch.smarthealthit.org`). The launch mode is **patient standalone launch**.
3. At the sandbox, **select a patient** from the list and continue. If the sandbox asks you to approve access, approve it.
4. The sandbox returns the browser to `index.html`. A short "Loading your record…" message appears.
5. **A successful launch shows:**
   - The title "Health record for *[patient name]*" with the patient's initials in a circle.
   - An **About you** card: name, gender, birth date, age.
   - A **Recent results** table: Height, Blood pressure, HDL cholesterol, LDL cholesterol, each with its value, unit, and date, or "Not recorded".
   - A **Blood pressure: last 3 readings** table when the patient has 2 or more readings.
   - **Print or save summary** and **A+ Larger text** buttons.
6. To try another patient, click **Sign out** at the bottom, then open `launch.html` again.

If a patient shows "No recent results to show yet", that synthetic patient has no matching observations. Sign out and choose a different patient.

---

## Requirement 1: Working app and clear purpose

- **Who it is for:** patients.
- **Problem:** patients are often asked about their recent measurements at appointments and don't remember them, or can't read the raw values in a health record.
- **What the user can do:** see their latest height, blood pressure, HDL, and LDL in plain language. They can spot results marked High or Low, see whether their blood pressure has gone up or down, and print or save a summary for their appointment. They can also make the text larger.

**What I added beyond the starter app.** The starter signed in and showed the Patient record only. I added:

| Feature | What it does |
| --- | --- |
| Recent results | Reads Observations for height, blood pressure, HDL, and LDL and shows the most recent of each |
| Out-of-range markers | "▲ High" / "▼ Low" labels (word + arrow, not color alone) |
| Blood pressure history | Last 3 readings and a one-line trend ("Your top number has gone up since…") |
| Print or save summary | Prints a clean one-page summary with the date, or saves it as a PDF |
| Patient-friendly display | Dates like "Mar 2, 2026", height in feet and inches, "mmHg" instead of `mm[Hg]`, rounded numbers |
| Initials badge and larger text | Portal-style header and a text-size toggle for readability |
| Clear empty, missing, and error states | "Not recorded", a no-results message, and plain-language errors |

## Requirement 2: FHIR data retrieval and use

- **Sandbox:** SMART Health IT R4 sandbox (`https://launch.smarthealthit.org/v/r4/sim/.../fhir`). It is SMART-enabled and holds synthetic patients.
- **Resources:** **Patient** and **Observation** (FHIR R4). The app only reads. It never creates or updates anything.

**Requests (in `index.html`):**

| Request | Code | Purpose |
| --- | --- | --- |
| `GET Patient/{id}` | `client.patient.read()` | Name, gender, birth date (age is calculated) |
| `GET Observation?patient={id}&code=http://loinc.org\|8302-2&_sort=-date&_count=50` | `searchObservations()` | Height |
| `GET Observation?patient={id}&code=…85354-9,55284-4,8480-6,8462-4…` | `searchObservations()` | Blood pressure panel, or separate systolic and diastolic results |
| `GET Observation?patient={id}&code=…2085-9` | `searchObservations()` | HDL |
| `GET Observation?patient={id}&code=…13457-7,18262-6` | `searchObservations()` | LDL (calculated or direct) |

**How the resources relate.** Every Observation points to its patient through `Observation.subject`. The app uses `client.patient.id`, the patient chosen during SMART sign-in, as the `patient` search parameter. It never uses a hardcoded ID, so it only gets the signed-in patient's results.

**How the app uses the responses:**
- It finds the right test by its LOINC code in `Observation.code.coding`.
- It picks the most recent result by `effectiveDateTime`, then `effectivePeriod.start`, then `issued` (`latest()`).
- It reads `valueQuantity.value` and `.unit`. For blood pressure it reads systolic (8480-6) and diastolic (8462-4) from `Observation.component` (`bloodPressureRow()`, `bloodPressureReadings()`).
- It reads `Observation.interpretation` and `Observation.referenceRange` for the High/Low markers (`rangeFlag()`).

## Requirement 3: SMART workflow and settings

| Component | Value in this app | Where |
| --- | --- | --- |
| **Launch type** | **Standalone patient launch.** The patient starts at `launch.html`, not inside an EHR. The sandbox picks the patient during sign-in (`launch/patient` scope) and returns the patient ID as launch context with the token. | `launch.html` |
| **FHIR server base URL (iss)** | `https://launch.smarthealthit.org/v/r4/sim/<encoded options>/fhir`. The encoded part tells the sandbox simulator to run a patient standalone launch. `fhirclient` reads the server's **`.well-known/smart-configuration`** to discover its authorization and token endpoints. | `launch.html` (`sandboxIss`) |
| **Client ID** | `my_web_app`. A public name that identifies this app to the authorization server. It is **not** a secret: anyone can see it. A **client secret** is a private password for confidential (server-side) apps, and this app has none. An **access token** is a short-lived key issued after sign-in that grants access to data. | `launch.html` |
| **Scopes** | `launch/patient`: ask the server to select a patient and return that patient's context. `openid fhirUser`: identify the signed-in user. `patient/Patient.read`: read the signed-in patient's Patient record. `patient/Observation.read`: read that patient's Observations. The server can grant fewer scopes than requested. If Observation access is not granted, the results section shows a plain-language error and the identity card still shows. | `launch.html` |
| **Redirect URI** | `index.html`, which `fhirclient` turns into `https://tiannapopkin.github.io/Smart-App/index.html`. After sign-in the browser returns here with an authorization code. It must match the app's registered redirect URI so the server never sends a code to an unknown site. The SMART Health IT sandbox accepts any redirect URI for testing. | `launch.html` |
| **Starting authorization** | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` discovers the server's endpoints, saves the launch state in `sessionStorage`, and redirects the browser to the sandbox's authorization endpoint. | `launch.html` |
| **Completing authorization** | `FHIR.oauth2.ready()` runs when the browser returns to `index.html`. It reads the `code` and `state` from the URL and exchanges the code at the token endpoint for an **access token** plus the patient ID. It returns a `client` that adds `Authorization: Bearer <token>` to every FHIR request (`client.patient.read()`, `client.request("Observation?…")`). | `index.html` |

**The full flow:** `launch.html` → `authorize()` → sandbox sign-in and patient selection → redirect to `index.html?code=…&state=…` → `ready()` exchanges the code for an access token and patient context → authorized requests for Patient and Observation → the page renders.

## Requirement 4: Accurate and understandable information

- **Presentation:** identity first, then results. Each result shows the number and unit together with its date, in patient-friendly labels and formats. High/Low markers use a word and an arrow, so they don't rely on color alone. The layout works at phone width and in print.
- **Missing data:** a missing value shows **"Not recorded"**. A missing date shows "No date". A missing name shows "Name not recorded". FHIR `name` is treated as a list that may be empty. If the patient has no matching observations, the app says so instead of showing an empty table. A failed request shows a plain-language error, and the patient's identity stays on screen.
- **Not recorded ≠ normal.** A missing result is never shown as normal or zero. The page states that it does **not** show conditions, medicines, or allergies, so their absence does not mean the patient has none.
- **How markers are decided:** the lab's own interpretation (H/L) comes first, then the result's reference range, then general adult guidelines (blood pressure ≥130/80; LDL ≥160 mg/dL; HDL <40 mg/dL, or <50 mg/dL for women). An on-page note explains this and tells the patient to ask their care team what results mean.

## Requirement 5: Responsible development

- **Synthetic data:** the app only connects to the SMART Health IT sandbox, which holds made-up patients. A "Test data only" notice appears on the page. No real patient data was used anywhere.
- **Secret protection:** this is a public client with **no client secret**, and the client ID is public by design. Access tokens are created at runtime, kept only in the browser's `sessionStorage` by `fhirclient`, and cleared on **Sign out**. No tokens, passwords, or keys are committed to this repository or shown in the recording.
- **Limitations:**
  - Shows only 4 measurements and reads only Patient and Observation (no conditions, medications, allergies, or immunizations).
  - Uses only the latest result per measurement, plus the last 3 blood pressure readings. Searches are capped at 50 results each.
  - Guideline-based markers are general adult values and don't account for age, pregnancy, or personal targets. They are not medical advice.
  - Works with the SMART Health IT sandbox only. A real EHR would need its own client registration and redirect URI.
  - Read-only, with no saving or sharing inside the app (printing or saving a PDF is the browser's own feature).

## Requirement 6: "Kill the Clipboard" feature

Not applicable.

---

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts the standalone SMART launch with `FHIR.oauth2.authorize()` |
| `index.html` | Redirect target. Completes sign-in with `FHIR.oauth2.ready()`, reads Patient and Observation, shows the record |
| `health.html` | Static hosting check |
| `launch/launch.html` | Starter-app patient-picker page; not used by this app's main flow |
| `prompts/observations-and-ui.md` | Course prompt used to start the Observation work |
| `.nojekyll` | Serves files as-is on GitHub Pages |

## How this was built

I started from the Break the Code starter app and used AI-assisted coding ("vibe coding") with the course prompt, then directed further changes myself: plain-language labels, out-of-range markers, blood pressure history, a print summary, the initials badge, larger text, and the README. I reviewed and tested each change with synthetic patients.
