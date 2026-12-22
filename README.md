# Nutrition Snapshot: a SMART on FHIR app for patients on nutrition support

**Nutrition Snapshot** helps **patients receiving nutrition support** (for example home parenteral nutrition, IDPN during dialysis, or tube feeding) see whether their nutrition is on track. After the patient signs in, the app brings their latest **biometrics** (weight, BMI, height) and **recent labs** that nutrition teams monitor (albumin, hemoglobin, glucose, triglycerides, potassium, BUN, creatinine, ALT) together on one page in plain language. It also shows **trends with small charts**, flags results that are out of range, and lets the patient print or save a summary to bring to their dietitian or care team.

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
3. On the sandbox's **Patient Login** page, choose a patient from the list. Leave the password box empty, since the sandbox accepts any password. Click **Login**, then click **Approve** on the "Authorize App Launch" page.
   - The list offers four synthetic demo patients, chosen so every display state can be seen:

     | Patient | What you will see |
     | --- | --- |
     | **Mr. Ervin Cummings** | Full nutrition record with weight and albumin trends (start here) |
     | **Mr. Bret Abdul Hayes** | Partial record: one albumin result, so no albumin trend |
     | **Mr. Abdul Koepp** | Albumin shows "Not recorded" |
     | **Ada Lovelace** | No nutrition results, so the "No nutrition results to show yet" message |
4. The sandbox returns the browser to `index.html`. A short "Loading your record…" message appears.
5. **A successful launch shows:**
   - A portal-style top bar with **Nutrition Snapshot**, the patient's initials and name, and **Log out**.
   - A patient banner: name, sex, birth date, age, with **Print** and **A+ Larger text** buttons.
   - A **For your next visit** card listing anything worth raising: results outside their range (worded as "Ask about your … result"), weight or albumin going down, results over a year old, and labs with no results.
   - **Biometrics** cards (Weight, BMI, Height) and **Recent labs** cards (Albumin, Hemoglobin, Glucose, Triglycerides, Potassium, BUN, Creatinine, ALT). Each card shows its value, unit, and date, plus any High/Low marker and a **ⓘ Learn more** note.
   - **Weight, Albumin, Glucose, and Triglycerides** include a small chart of up to 6 readings and a one-line trend. Other labs show the previous result.
   - Labs with no results are listed by name under "No results on file for: …".
   - An **Over 1 year old** tag on any result older than 12 months, and **View all results** on each card to see every past result with its date.
6. To try another patient, click **Log out**, then open `launch.html` again.

"No nutrition results to show yet" (Ada Lovelace) is expected. It shows how the app handles a patient with no matching observations.

---

## Requirement 1: Working app and clear purpose

- **Who it is for:** patients receiving nutrition support, and the family members who help them.
- **Problem:** nutrition support is monitored with regular weights and lab work, but patients rarely see those numbers together or understand them. Unplanned weight loss or falling albumin can go unnoticed between visits.
- **What the user can do:**
  - See their latest nutrition-related measurements in one place, in plain language.
  - See whether their weight and albumin are going up or down.
  - Notice results marked High or Low.
  - Read what each result means.
  - Print or save a summary for their dietitian, home infusion pharmacist, or doctor.

**What I added beyond the starter app.** The starter signed in and showed the Patient record only. I added:

| Feature | What it does |
| --- | --- |
| Nutrition results | Reads Observations for weight, height, BMI, albumin, and hemoglobin and shows the newest of each |
| Portal-style layout | Top bar, patient banner, and result cards modeled on patient portals such as MyChart |
| Weight chart and trend | Chart of up to 6 recent weights, with pounds and percent change. A loss of 5% or more is flagged |
| Recent labs | Albumin, hemoglobin, glucose, triglycerides, potassium, BUN, creatinine, and ALT: labs commonly monitored during nutrition support |
| Lab charts and trends | Albumin, glucose, and triglycerides are charted with their guideline cut-offs as dashed lines. Other labs show the previous result |
| Out-of-range markers | "▲ High" / "▼ Low" labels (word + arrow, not color alone) |
| BMI category | Shows the standard adult range in words (Underweight, Healthy, Overweight, Obesity) |
| For your next visit | A summary card that pulls together flagged results, downward trends, old results, and missing labs, so the patient knows what to bring up |
| Older-result tags | "Over 1 year old" on results older than 12 months, because nutrition labs are meant to be checked regularly |
| View all results | Expands a full, dated history for each measurement or lab, with High/Low markers |
| "Learn more" notes | A short plain-language explanation on each card, hidden until opened |
| Patient-friendly display | Weight in lb and kg, height in ft/in and cm, dates like "Feb 15, 2021", sensible rounding |
| Print or save summary | A clean one-page summary with the print date (or save as PDF) |
| Initials badge and larger text | Portal-style header and a text-size toggle |
| Clear empty, missing, and error states | "Not recorded", a no-results message, and plain-language errors |

## Requirement 2: FHIR data retrieval and use

- **Sandbox:** SMART Health IT R4 sandbox (`https://launch.smarthealthit.org/v/r4/sim/.../fhir`). It is SMART-enabled and holds synthetic patients.
- **Resources:** **Patient** and **Observation** (FHIR R4). The app only reads. It never creates or updates anything.

**Requests (in `index.html`):**

| Request | Code | Purpose |
| --- | --- | --- |
| `GET Patient/{id}` | `client.patient.read()` | Name, gender (used for hemoglobin guideline), birth date (age) |
| `GET Observation?patient={id}&code=http://loinc.org\|29463-7&_sort=-date&_count=50` | `searchObservations()` | Body weight |
| `GET Observation?patient={id}&code=…8302-2…` | `searchObservations()` | Body height |
| `GET Observation?patient={id}&code=…39156-5…` | `searchObservations()` | BMI |
| `GET Observation?patient={id}&code=…1751-7…` | `searchObservations()` | Albumin (serum/plasma) |
| `GET Observation?patient={id}&code=…718-7…` | `searchObservations()` | Hemoglobin |
| `GET Observation?patient={id}&code=…2339-0,2345-7…` | `searchObservations()` | Glucose (blood or serum) |
| `GET Observation?patient={id}&code=…2571-8…` | `searchObservations()` | Triglycerides |
| `GET Observation?patient={id}&code=…6298-4,2823-3…` | `searchObservations()` | Potassium (blood or serum) |
| `GET Observation?patient={id}&code=…6299-2,3094-0…` | `searchObservations()` | BUN (blood or serum) |
| `GET Observation?patient={id}&code=…38483-4,2160-0…` | `searchObservations()` | Creatinine (blood or serum) |
| `GET Observation?patient={id}&code=…1742-6…` | `searchObservations()` | ALT |

**How the resources relate.** Every Observation points to its patient through `Observation.subject`. The app uses `client.patient.id`, the patient chosen during SMART sign-in, as the `patient` search parameter. It never uses a hardcoded ID, so it only gets the signed-in patient's results.

**How the app uses the responses:**
- It finds each result by its LOINC code in `Observation.code.coding`.
- It picks the newest result by `effectiveDateTime`, then `effectivePeriod.start`, then `issued` (`latest()`).
- It reads `valueQuantity.value` and `.unit`, converting kg to lb and cm to ft/in for display only.
- For charts and trends, it takes up to 6 of the newest dated results (`lastReadings()`), draws them as an SVG line chart (`renderChart()`), and compares the newest with the oldest (`weightCard()`, `labCard()`).
- It reads `Observation.interpretation` and `Observation.referenceRange` for the High/Low markers (`rangeFlag()`). It reads `Patient.gender` for the hemoglobin guideline.

## Requirement 3: SMART workflow and settings

| Component | Value in this app | Where |
| --- | --- | --- |
| **Launch type** | **Standalone patient launch.** The patient starts at `launch.html`, not inside an EHR. The sandbox has the patient choose a record during sign-in (`launch/patient` scope) and returns that patient's ID as launch context with the access token. The sandbox launch options (`launchOptions` in `launch.html`) limit the sign-in list to four synthetic demo patients. | `launch.html` |
| **FHIR server base URL (iss)** | `https://launch.smarthealthit.org/v/r4/sim/<encoded options>/fhir`. The encoded part tells the sandbox simulator to run a patient standalone launch. `fhirclient` reads the server's **`.well-known/smart-configuration`** to discover its authorization and token endpoints. | `launch.html` (`sandboxIss`) |
| **Client ID** | `my_web_app`. A public name that identifies this app to the authorization server. It is **not** a secret: anyone can see it. A **client secret** is a private password used only by confidential (server-side) apps, and this app has none. An **access token** is a short-lived key the server issues after sign-in that grants access to data. | `launch.html` |
| **Scopes** | `launch/patient`: have the server select a patient and return that patient's context. `openid fhirUser`: identify the signed-in user. `patient/Patient.read`: read the signed-in patient's Patient record. `patient/Observation.read`: read that patient's Observations. The server can grant fewer scopes than requested. If Observation access is not granted, the results section shows a plain-language error and the identity card still shows. | `launch.html` |
| **Redirect URI** | `index.html`, which `fhirclient` resolves to `https://tiannapopkin.github.io/Smart-App/index.html`. After sign-in the browser returns here with an authorization code. It must match the app's registered redirect URI so the server never sends a code to an unknown site. The SMART Health IT sandbox accepts any redirect URI for testing. | `launch.html` |
| **Starting authorization** | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` discovers the server's endpoints, saves the launch state in `sessionStorage`, and redirects the browser to the sandbox's authorization endpoint. | `launch.html` |
| **Completing authorization** | `FHIR.oauth2.ready()` runs when the browser returns to `index.html`. It reads the `code` and `state` from the URL and exchanges the code at the token endpoint for an **access token** plus the patient ID. It returns a `client` that adds `Authorization: Bearer <token>` to every FHIR request (`client.patient.read()`, `client.request("Observation?…")`). | `index.html` |

**The full flow:** `launch.html` → `authorize()` → sandbox sign-in and patient selection → redirect to `index.html?code=…&state=…` → `ready()` exchanges the code for an access token and patient context → authorized requests for Patient and Observation → the page renders.

## Requirement 4: Accurate and understandable information

- **Presentation:** a patient banner, then one card per result. Each card shows the number and unit together with its date. Charts have a text label that lists every reading, for screen readers. High/Low markers use a word and an arrow, so they don't rely on color alone. The layout works at phone width and in print.
- **Missing data:** a missing value shows **"Not recorded"**. A missing date shows "No date". A missing name shows "Name not recorded". FHIR `name` is treated as a list that may be empty. Charts and trends only appear when there are at least 2 readings. If the patient has no matching observations, the app says so instead of showing an empty table. A failed request shows a plain-language error, and the patient's identity stays on screen.
- **Not recorded ≠ normal:** a missing result is never shown as normal or zero. The page states that it does **not** show conditions, medicines, allergies, or nutrition orders, so their absence does not mean the patient has none.
- **How markers are decided:** the lab's own interpretation (H/L) comes first, then the result's reference range, then general adult guidelines:
  - BMI below 18.5 is Low.
  - Albumin below 3.5 g/dL is Low.
  - Hemoglobin outside 13.5–17.5 g/dL (men) or 12.0–15.5 g/dL (women) is Low or High.
  - Glucose outside 70–140 mg/dL is Low or High. Whether the patient had eaten is unknown, and the Learn more note says so.
  - Triglycerides above 150 mg/dL are High.
  - Potassium outside 3.5–5.0 mmol/L is Low or High.
  - BUN outside 7–20 mg/dL is Low or High.
  - Creatinine above 1.3 mg/dL (men) or 1.1 mg/dL (women) is High.
  - ALT above 56 U/L is High.

  An on-page note explains this and tells the patient to ask their care team what results mean. The albumin "Learn more" note says that albumin can also be low for reasons other than nutrition.
- **Dates matter:** every result shows its own date. Results older than 12 months get an "Over 1 year old" tag, and the visit summary says when the newest result is old, so an outdated number is never presented as current.
- **Data quality:** the sandbox records total protein (LOINC 2885-2) in the wrong unit, for example "77.9 g/dL" when the normal range is about 6–8 g/dL. Showing that number would mislead a patient, so the app leaves total protein out instead of displaying a wrong result.

## Requirement 5: Responsible development

- **Synthetic data:** the app only connects to the SMART Health IT sandbox, which holds made-up patients. A line under the patient banner states that the app uses synthetic sandbox patients. No real patient data was used anywhere.
- **Secret protection:** this is a public client with **no client secret**, and the client ID is public by design. Access tokens are created at runtime, kept only in the browser's `sessionStorage` by `fhirclient`, and cleared on **Log out**. No tokens, passwords, or keys are committed to this repository or shown in the recording.
- **Limitations:**
  - Reads only Patient and Observation. It does not show nutrition orders (for example the TPN formula), conditions, medications, or allergies.
  - Magnesium, phosphorus, and prealbumin are also monitored during nutrition support, but the sandbox has no results for them, so they are not included. Total protein is left out because of the unit error described above.
  - Charts and trends use up to the 6 newest results. Searches are capped at 50 results each.
  - Guideline markers are general adult values. They don't account for age, kidney disease, fluid status, or personal targets, and they are not medical advice.
  - Albumin is an imperfect nutrition marker, since illness and inflammation also lower it. The app says so.
  - Works with the SMART Health IT sandbox only. A real EHR would need its own client registration and redirect URI.
  - Read-only, with no saving or sharing inside the app (print/PDF is the browser's own feature).

## Requirement 6: "Kill the Clipboard" feature

Not applicable.

---

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts the standalone SMART launch with `FHIR.oauth2.authorize()` |
| `index.html` | Redirect target. Completes sign-in with `FHIR.oauth2.ready()`, reads Patient and Observation, shows the Nutrition Snapshot |
| `health.html` | Static hosting check |
| `launch/launch.html` | Starter-app patient-picker page; not used by this app's main flow |
| `prompts/observations-and-ui.md` | Course prompt used to start the Observation work |
| `.nojekyll` | Serves files as-is on GitHub Pages |

## How this was built

I started from the Break the Code starter app and used AI-assisted coding ("vibe coding") with the course prompt. I then directed the changes myself. I chose the nutrition-support focus based on my work with parenteral nutrition patients, picked the measurements and trends, and shaped the plain-language wording. I reviewed and tested each change with synthetic patients, and checked which sandbox patients have nutrition data.
