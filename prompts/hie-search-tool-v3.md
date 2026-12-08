# Student prompt — HIE Search Tool v3 (record counts, immunizations, SMART Health Link)

Paste everything under the line into an AI session that has this repo open. Start from the app built with `hie-search-tool-v2.md`. This prompt replaces the matching names in the results table with record counts, adds immunizations, and adds a SMART Health Link with a QR code to the patient record.

Students must sign out and sign in again after the scope change, or the new reads are rejected.

---

I want to extend my HIE Search Tool: record counts in the results table, immunizations, and a SMART Health Link with a QR code on the patient record.

Context you must keep:

* Provider-facing SMART on FHIR app. Static files only. GitHub Pages. No React, no build step, no backend, no new folder.
* Files: `launch.html` starts sign-in (provider standalone, launch type 2). `index.html` is the page after sign-in. Libraries: `https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js` and, for the QR code, `https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js`.
* Current scope is `openid fhirUser user/Patient.read user/AllergyIntolerance.read user/MedicationRequest.read user/Condition.read user/Observation.read`. Add `user/Immunization.read` to that same string. Do not remove the existing scopes. Do not add `launch/patient`.
* FHIR R4. Reads only against the FHIR server. Keep the Add filter dropdown, PID (MRN) column, patient record view, Back behavior, and Export to CSV.

Record counts in the results table:

* Columns: PID (MRN), Name, Gender, Year of birth, City, State, ZIP, Conditions, Allergies, Medications, Immunizations, Patient ID.
* The four count columns show how many records each patient has, not the names that matched.
* Show the table right away with "…" in the count cells, then fill them in row by row. Request `{Type}?patient={id}&_summary=count` and read `Bundle.total`. If there is no total, read `{Type}?patient={id}&_elements=id` (up to 5 pages) and count the entries, adding "+" if there were more pages. Show "?" if both fail.
* Count at most 4 patients at a time. Show progress ("Counting records… 3 of 12"). A new search must stop an old count from writing into the new table.
* Export to CSV stays disabled until all counts are filled in, and exports the counts.

Immunizations:

* Add an Immunization filter to the dropdown: `Immunization?vaccine-code:text=` with `_include=Immunization:patient`, same fallback as the other text filters.
* Add an Immunizations section to the patient record: `Immunization?patient={id}` (vaccine from `vaccineCode`, status, `occurrenceDateTime`, lot number), newest first, with its own loading, empty, and error state.

SMART Health Link on the patient record:

* A "SMART Health Link" section at the bottom with a "Create health link" button. The button stays disabled until all record sections have loaded.
* Build an International Patient Summary as a FHIR document Bundle: a Composition (LOINC `60591-5`) with sections Problems `11450-4`, Allergies and intolerances `48765-2`, Medications `10160-0`, Immunizations `11369-6`, Results `30954-2`, then the Patient and every resource. Empty sections get `emptyReason`.
* Encrypt the Bundle as a JWE (`alg: dir`, `enc: A256GCM`, `cty: application/fhir+json`) with a random 32-byte key, using `jose@4.15.5` from jsdelivr.
* Host it on the public SHL demo API: `POST https://api.vaxx.link/api/shl` with `{}`, then `POST /api/shl/{id}/file` with the token and `Bearer {managementToken}`.
* Build `shlink:/` + base64url of `{ url, key, label }`, show the viewer link `https://viewer.tcpdev.org/shlink.html#shlink:/…` in a read-only text box, and draw a 240×240 QR code of it.
* Show status text for each step (encrypting, hosting, ready). Errors are plain text. Opening another patient clears the old link and QR code.
* Note in the UI that this is for sandbox (synthetic) data only.

UI:

* Count cells right-aligned. Semantic HTML, visible labels, keyboard usable, text not conveyed by color alone, readable on a phone width. Static CSS in the page. No component library and no external stylesheet.
* Comment each new function in plain language: what it requests, which field it reads, and what the user should see.

Also return:

* The files you changed
* The new scope string
* A short test list: sign in again, run a search and watch the counts fill in, export CSV after counts finish, search by immunization, open a record and check the Immunizations section, create a health link and scan the QR code, open another patient and confirm the QR code is cleared
