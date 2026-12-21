# CarryCare

**Carry your health summary to any doctor.**

> CarryCare helps patients prepare for a visit with a new doctor by summarizing their allergies, conditions, medications, vaccines and recent results in one clear view, and letting them share only what they choose by QR code.

CarryCare is a patient-facing SMART on FHIR web app. It runs as static files on GitHub Pages: no backend, no build step, no framework.

![CarryCare summary screen with synthetic data](docs/screenshot-summary.png)

---

## The problem

Every time a patient sees a new doctor, visits urgent care or travels, they're asked the same questions again: *What are you allergic to? What medications do you take? What conditions do you have?* People forget details under pressure, intake forms get copied out by hand, and important information like a severe allergy can be missed.

## Who it's for

- **Patients** seeing a new doctor, specialist or urgent care clinic
- **People with allergies or chronic conditions** who want an emergency card
- **Travellers** who need an international summary to show a clinic abroad

## What it does: Prepare → Print → Share

| Step | Feature |
|---|---|
| **Prepare** | One-page summary from the patient's own record: allergy alert at the top, summary counts, latest result per test with High/Low labels and the previous value, active conditions, current medications and vaccines. A private "Questions for my doctor" box. |
| **Print** | **Print summary** for the visit (includes the questions). **Print emergency card**: patient identity, allergies, conditions, medications, a space for an emergency contact and the QR code if one has been created. |
| **Share** | The patient chooses which sections to share, sets a link expiry (1 hour, 24 hours or 7 days) and an optional passcode, then gets a QR code. Sections they don't choose are marked "withheld" in the shared document. |

## Standards used

| Standard | How CarryCare uses it |
|---|---|
| **SMART App Launch (OAuth 2.0)** | Patient standalone launch with read-only `patient/*.read` scopes |
| **HL7 FHIR R4** | Reads Patient, Condition, AllergyIntolerance, MedicationRequest, Medication, Immunization and Observation |
| **International Patient Summary (IPS)** | The shared file is a FHIR document Bundle with a Composition (LOINC `60591-5`) and IPS sections |
| **SMART Health Links** | The summary is encrypted in the browser (JWE, A256GCM) and shared as an `shlink:/` with expiry and an optional passcode (`P` flag) |
| **LOINC / SNOMED CT** | Used to group results (e.g., blood pressure `85354-9` with components `8480-6` / `8462-4`) and to give tests patient-friendly names |

## Design decisions

- **Safety first.** Allergies sit at the top in a high-visibility alert. If allergies fail to load, the app says so instead of showing "none".
- **Honest data.** A failed search shows "couldn't load", never "none recorded". Results marked entered-in-error or cancelled are ignored. Preliminary results are labelled.
- **No invented medical judgement.** High/Low labels appear only when the record has an interpretation or reference range. Trends report direction only ("Up from 131/84"), never "better" or "worse". There's no drug-interaction checking.
- **Plain language.** Common tests get friendly names (e.g., "HbA1c (average blood sugar)") with the official name underneath. Units are readable (`mm[Hg]` → mmHg). Values are rounded sensibly.
- **Current vs. past.** Only active conditions and current medications are shown by default. Resolved and stopped items are in collapsible "history" lists.
- **Privacy by design.** Read-only scopes; selective sharing; expiring links; optional passcode; questions stored only in the browser and deleted on sign-out; no health data in the URL or console.
- **Accessibility (WCAG 2.1 AA target).** Semantic landmarks and headings, a skip link, table caption with row and column headers, live regions for loading and errors, visible focus outlines, 44 px touch targets, meaning never conveyed by colour alone, dark mode, and a stacked layout on phones.
- **Security.** Every value from the FHIR server is added with `textContent`, never `innerHTML`.

## Files

| File | Purpose |
|---|---|
| `index.html` | App home and OAuth redirect target: loads the record, renders the summary, printing and sharing |
| `launch.html` | Patient standalone sign-in against the SMART Health IT R4 sandbox. `launch.html?picker=1` opens the SMART patient browser so you can pick any sandbox patient, not just the 10 in the login list |
| `health.html` | Static hosting smoke check |
| `.nojekyll` | Serves the files as-is on GitHub Pages |
| `prompts/` | Course prompts used while building the app |
| `docs/` | Screenshots for this README |

## Publish and run

1. Keep these files, including `.nojekyll`, at the root of the repository on `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. Open `https://<owner>.github.io/<repo>/` and select **Sign in to the sandbox**, or **Browse all sandbox patients** to pick a specific one.
4. Sign in as a sandbox patient. CarryCare loads their record.

| Page | Default GitHub Pages URL |
|---|---|
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |
| Pick any sandbox patient | `https://<owner>.github.io/<repo>/launch.html?picker=1` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |

After a scope change, sign out and sign in again so the new permissions are granted.

To test locally: `python3 -m http.server 8000`, then open `http://localhost:8000/`.

## Test checklist

- [ ] Sign in, and the patient name, gender, birth date and age appear first
- [ ] Allergy alert shows allergies, or "No known allergies recorded"
- [ ] Results show the latest value per test, with High/Low only when the record supports it
- [ ] "Previous" shows a direction word, or "No earlier result"
- [ ] Resolved conditions and stopped medications are only in the collapsible history lists
- [ ] A patient with very little data still shows every section with a clear empty message
- [ ] Print summary includes the written questions; Print emergency card shows only the essentials
- [ ] Share: unticking every section shows "Choose at least one section to share"; a 1–3 character passcode is rejected
- [ ] Share creates a QR code; scanning it opens the viewer and shows only the chosen sections
- [ ] Sign out clears the session and the saved questions
- [ ] Tab through the page: focus is always visible
- [ ] On a phone-width screen the results become stacked cards

## Limitations and next steps

- **Demo only.** The SMART Health Link file is hosted on a public demo server (`api.vaxx.link`) and viewed with a public demo viewer. A real deployment would use its own SHL server. Expiry and passcode depend on the demo server honouring them.
- Reads up to 300 results per resource type (3 pages of 100).
- Planned: trend charts for repeated tests, plain-language explanations for each test, an upcoming-appointments section and translations.

## Disclaimer

CarryCare uses synthetic patient data from the SMART Health IT sandbox. It is a demonstration, not a medical device, and does not replace advice from a healthcare professional.
