# HIE Search Tool

A provider-facing SMART on FHIR app that helps HIM professionals find patients who match quality-improvement criteria, review each patient's record, and export the results for a Power BI dashboard. It runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds **synthetic patients only**.

- **App:** https://jesuslopezcalvo.github.io/FHIR_Test/launch.html
- **Repository:** https://github.com/JesusLopezCalvo/FHIR_Test

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://jesuslopezcalvo.github.io/FHIR_Test/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No launcher setup is needed: `launch.html` already contains the sandbox settings. |
| Launch mode | Provider standalone launch (sandbox launch type `2`) |
| Settings to enter | None. All configuration is public and already in `launch.html` (see Requirement 3). |

Steps:

1. Open the first URL above. The page shows "Starting provider sign-in…" and redirects to the sandbox.
2. On **Practitioner Login**, choose any practitioner and select **Login**. The sandbox accepts any password for its demo users.
3. On **Authorize App Launch**, review the requested permissions and select **Approve**.
4. The browser returns to `index.html`. **Success:** the page titled **HIE Search Tool** shows a **Filters** section, an **Output** section, and **Sign out** at the top right.
5. Try a search: in **Name** type `a`, or choose **Add filter → Condition** and type `diabetes`, then select **Search**. A table of patients appears and the four count columns fill in within a few seconds.
6. Select a patient's name to open their record. **Back to results** returns to the table.
7. At the bottom of the record, select **Create health link** and scan the QR code with a phone.

Other pages: `health.html` confirms the site is being served. `provider-launch.html` is an alternative sign-in that adds a patient picker (one patient per session). If sign-in shows an error, close the tab and start again from step 1.

## Requirement 1: Working app and clear purpose

**Who it is for:** health information management (HIM) professionals and quality teams.
**Problem:** finding the patients who match quality-improvement criteria (for example, everyone in a city with diabetes on a given medication) means searching many records one at a time and re-typing results into a report.
**What the user can do:**

- Combine up to eleven filters with AND, added from an **Add filter** dropdown: Name, PID (MRN), Gender, Year of DOB, City, State, ZIP, Condition, Allergy, Medication, Immunization.
- See one row per patient with demographics, PID (MRN), and counts of their conditions, allergies, medications and immunizations.
- Open any patient's record: demographics, conditions, allergies, medications, immunizations and recent observations.
- **Export to CSV**, or tick patients and **Export to Power BI**, which copies a FHIR query for Power BI's FHIR connector.
- Create an International Patient Summary for the open record and share it as a SMART Health Link with a QR code.

**Changes from the starter app:** the starter was a patient standalone app that showed one signed-in patient's demographics, then observations and a health link. This version switches to a **provider** launch with `user/` scopes, adds the multi-filter search across patients, record counts, the record view with five sections, both exports, and a wider layout.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic data).

| Resource | Requests (all GET) | Used for |
| --- | --- | --- |
| Patient | `Patient?name=&identifier=&gender=&birthdate=ge…&birthdate=le…&address-city=&address-state=&address-postalcode=`, `Patient/{id}`, `Patient?_id=a,b,c` | Demographic filters, table rows, record header |
| Condition | `Condition?code:text={text}&_include=Condition:subject`, `Condition?patient={id}` | Condition filter, counts, record section |
| AllergyIntolerance | `AllergyIntolerance?code:text={text}&_include=AllergyIntolerance:patient`, `AllergyIntolerance?patient={id}` | Allergy filter, counts, record section |
| MedicationRequest | `MedicationRequest?code:text={text}&_include=MedicationRequest:patient`, `MedicationRequest?patient={id}` | Medication filter, counts, record section |
| Immunization | `Immunization?vaccine-code:text={text}&_include=Immunization:patient`, `Immunization?patient={id}` | Immunization filter, counts, record section |
| Observation | `Observation?patient={id}&_sort=-date&_count=50` | Record section (labs and vitals) |

Counts use `{Type}?patient={id}&_summary=count` and read `Bundle.total`.

**How the resources relate:** every clinical resource points to its patient through a reference (`subject` or `patient`, e.g. `"Patient/2a89…"`). A linked filter searches, for example, Conditions whose text matches and uses `_include` to get their Patients in the same response. The app keeps only patients found by every linked filter (AND), then checks the demographic filters. The PID column is the `Patient.identifier` whose type code is `MR`.

**Code:** all requests are in `index.html`: `findPatients()`, `searchPatients()` and `searchByText()` run searches; `fetchPages()` follows each Bundle's `next` link (up to 5 pages of 50); `countRecords()` gets counts; `showPatient()` and `loadSection()` load a record.

## Requirement 3: SMART workflow and settings

Library: [`fhirclient.js` 3.0.1](https://docs.smarthealthit.org/client-js/), loaded from jsDelivr.

| Component | In this app |
| --- | --- |
| Launch type | **Standalone**, started by the user opening `launch.html`. The sandbox launch type is `2` (provider standalone), encoded in the `launchOptions` list. There is **no launch context**: the app does not request `launch/patient`, so no patient is selected at sign-in and the provider can search across patients. |
| FHIR server base URL (`iss`) | `sandboxIss`, built as `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. `authorize()` reads `{iss}/.well-known/smart-configuration` to find the authorization and token endpoints. |
| Client ID | `my_web_app`: identifies the application to the authorization server. It is public, not a secret. The app is a public client with **no client secret**; PKCE protects the code exchange instead. An access token is different again: a temporary credential issued after sign-in. |
| Scopes | `openid fhirUser` returns an ID token naming the signed-in user. `user/Patient.read`, `user/Condition.read`, `user/AllergyIntolerance.read`, `user/MedicationRequest.read`, `user/Immunization.read` and `user/Observation.read` allow reading those resources for any patient the user may see; each is needed by a filter, a count or a record section. All are read-only. The server may grant fewer scopes than requested; requests outside the granted scopes fail with 401/403 and the app shows a plain-language message. |
| Redirect URI | `index.html`, resolved by the library to `https://jesuslopezcalvo.github.io/FHIR_Test/index.html`. The authorization server sends the browser here with the authorization code; it must match the app's registered redirect so codes are only delivered to this app. |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. The library performs discovery, creates the PKCE `code_verifier` and `code_challenge` and a `state` value, saves them in `sessionStorage`, and redirects the browser to the authorization endpoint. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`. It checks `state`, sends the authorization code and `code_verifier` to the token endpoint, receives the access token, and returns a `client`. Every `client.request()` then sends `Authorization: Bearer {access token}` to the FHIR server. |

Flow: `launch.html` → sandbox login and approval → redirect to `index.html?code=…&state=…` → code exchanged for an access token → FHIR requests with the token. See the diagram below.

## Requirement 4: Accurate and understandable information

- Labels are written for HIM users (PID (MRN), Year of birth, City), and dates show as `YYYY-MM-DD`.
- Missing values show **"Not recorded"**. An empty record section says, for example, *"No allergy records were returned. This does not mean the patient has no allergies."*, so missing data is never presented as "no allergies".
- Count cells show `…` while loading and `?` if the server did not answer; a count of `0` means no records were returned, not that the patient has none.
- Loading, empty and error states are shown as text, and errors are in plain language (for example, "sign out and sign in again" for 401/403).
- **Limitations shown to the user:** searches stop after 5 pages of 50 results and say so; the record shows the 50 most recent observations; text filters match the label of each code; counts include all statuses (active and resolved); data is shown as the sandbox recorded it and is not verified.

## Requirement 5: Responsible development

- **Synthetic data:** the app connects only to the SMART Health IT sandbox, whose patients are synthetic. It must not be used with real patient data.
- **Secret protection:** the repository contains no passwords, tokens or client secrets. The app is a public client with no secret. The access token exists only in the browser tab's `sessionStorage` (managed by `fhirclient.js`), is never written to the repository or exported files, and is cleared by **Sign out**. The Health Link's decryption key is generated in the browser and kept in the part of the link after `#`, which browsers do not send to servers. The demo recording does not show token values.
- **Limitations:** read-only (no create, update or delete); sandbox and synthetic data only; the Health Link uses the public demonstration server `api.vaxx.link` (a real deployment would host its own encrypted files, with a passcode and expiry); **Export to Power BI** produces a query for the sandbox's open endpoint `https://r4.smarthealthit.org`, which Power BI Desktop reads anonymously, separately from the app's SMART sign-in; very large searches need narrower filters.

## Requirement 6: "Kill the Clipboard" feature

**Requirement 6: Not applicable.** The app is provider-facing, not intended for patients. It does include an IPS summary and SMART Health Link for the open record (Requirement 1), built with `ipsBundle()` and `createHealthLink()`.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts provider standalone sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and the whole app: filters, results, counts, record view, exports, health link. |
| `provider-launch.html` | Alternative provider sign-in with a patient picker. |
| `health.html` | Static hosting check. |
| `prompts/` | The AI prompts used to build each version. |
| `.nojekyll` | Serves files as they are on GitHub Pages. |

## Diagram
```mermaid
sequenceDiagram
  autonumber
  actor U as HIM professional
  participant L as launch.html (GitHub Pages)
  participant A as SMART sandbox (auth)
  participant I as index.html (GitHub Pages)
  participant F as SMART Health IT R4 FHIR
  participant J as jose (CDN)
  participant V as api.vaxx.link
  participant P as Power BI

  U->>L: Open launch.html
  L->>A: authorize(), launch type 2, user/* scopes
  A-->>U: Practitioner login + approve scopes
  A->>I: Redirect to index.html with ?code
  I->>A: Exchange code for token
  A-->>I: access_token (no patient in context)

  Note over U,F: Search
  U->>I: Add filters, Search
  I->>F: Condition / AllergyIntolerance / MedicationRequest / Immunization ?code:text= & _include=:patient
  F-->>I: Matching resources + their Patients
  I->>F: Patient ?name= & identifier= & gender= & birthdate= & address-*=
  F-->>I: Patients
  I->>I: AND the sets, check demographics, build rows
  loop Each patient, 4 at a time
    I->>F: Type ?patient=id & _summary=count
    F-->>I: Bundle.total
  end

  U->>I: Export to CSV
  I-->>U: hie-search-YYYY-MM-DD.csv
  U->>P: Load CSV into QI dashboard

  Note over U,F: Patient record
  U->>I: Select patient name
  I->>F: Condition, AllergyIntolerance, MedicationRequest, Immunization, Observation ?patient=id
  F-->>I: Resources per section

  Note over U,V: SMART Health Link
  U->>I: Create health link
  I->>I: Assemble IPS document Bundle
  I->>J: CompactEncrypt(Bundle), alg=dir, enc=A256GCM
  J-->>I: JWE + random 32-byte key
  I->>V: POST /api/shl {}
  V-->>I: { id, managementToken }
  I->>V: POST /api/shl/{id}/file, Authorization: Bearer token, body: JWE
  V-->>I: 200 OK
  I->>I: Build SHL payload { url, key, label }
  Note over I: No U flag, viewer uses manifest
  I-->>U: Viewer link + QR code
```

## Publishing your own copy

1. Fork this repository, keeping `.nojekyll`.
2. In **Settings → Pages**, choose **Deploy from a branch**, **main**, **/(root)**, and save.
3. After a minute or two, open `https://<owner>.github.io/<repo>/launch.html`.

References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
