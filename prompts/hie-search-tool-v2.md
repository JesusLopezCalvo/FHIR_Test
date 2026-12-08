# Student prompt — HIE Search Tool v2 (filter dropdown, PID, patient record)

Paste everything under the line into an AI session that has this repo open. Start from the app built with `hie-search-tool.md`. This prompt adds an "Add filter" dropdown, a PID (MRN) column, and a clickable patient record.

Students must sign out and sign in again after the scope change, or the new reads are rejected.

---

I want to extend my HIE Search Tool: an "Add filter" dropdown, a PID (MRN) column, and clickable patients that open a detailed record.

Context you must keep:

* Provider-facing SMART on FHIR app. Static files only. GitHub Pages. No React, no build step, no backend, no new folder.
* Files: `launch.html` starts sign-in. `index.html` is the page after sign-in. Library already loaded: `https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js`.
* Keep the flow: `FHIR.oauth2.authorize` in `launch.html` (provider standalone, launch type 2), `FHIR.oauth2.ready` in `index.html`. Use `client.request()` for reads.
* Current scope is `openid fhirUser user/Patient.read user/AllergyIntolerance.read user/MedicationRequest.read`. Add `user/Condition.read user/Observation.read` to that same string. Do not remove the existing scopes. Do not add `launch/patient`.
* FHIR R4. Reads only. Do not create or update resources.
* Keep the existing search behavior, results table, and Export to CSV.

Add filter dropdown:

* A labeled "Add filter" select. Choosing an option adds that filter box to the Filters list and removes the option from the dropdown. Each filter box has a visible label, a hint, and a Remove button that puts it back in the dropdown.
* Start with Name shown. Clear resets to Name only.
* Filters available (all combined with AND; empty boxes are ignored):
  * Name → `Patient?name=`
  * PID (MRN) → `Patient?identifier=`
  * Gender → `Patient?gender=` (select: Any, Female, Male, Other, Unknown)
  * Year of DOB → `Patient?birthdate=geYYYY-01-01&birthdate=leYYYY-12-31`
  * City → `Patient?address-city=`
  * State → `Patient?address-state=`
  * ZIP → `Patient?address-postalcode=`
  * Condition (text) → `Condition?code:text=` with `_include=Condition:subject`
  * Allergy (text) → `AllergyIntolerance?code:text=` with `_include=AllergyIntolerance:patient`
  * Medication (text) → `MedicationRequest?code:text=` with `_include=MedicationRequest:patient`
* If the server rejects `code:text`, fall back to reading pages without it and match the text in the browser.

Output table:

* Columns: PID (MRN), Name, Gender, Year of birth, City, State, ZIP, Conditions (matching), Allergies (matching), Medications (matching), Patient ID.
* PID (MRN) is the `Patient.identifier` whose `type.coding.code` is `MR`. Show "Not recorded" if there is none.
* The Name cell is a button that opens the patient record. Export to CSV includes the same columns.

Patient record (same page):

* Selecting a name sets the address to `#patient/{id}`, hides the search, and shows the record. A "Back to results" button and the browser Back button return to the search with filters and results still in place.
* Demographics: name, PID (MRN), gender, birth date and age, deceased, address, phone, language, other identifiers, FHIR id.
* Sections, each its own table, newest first, each with its own loading, empty, and error state:
  * Conditions: `Condition?patient={id}` (condition, clinical status, onset, recorded)
  * Allergies: `AllergyIntolerance?patient={id}` (allergy, criticality, status, recorded)
  * Medications: `MedicationRequest?patient={id}` (medication, status, prescribed date, dosage text)
  * Observations: `Observation?patient={id}&_sort=-date&_count=50` (name, value with unit, category, date). Blood pressure shows systolic/diastolic from `component`.
* A failure in one section must not blank the rest of the record.

UI:

* Semantic HTML, visible labels, keyboard usable, text not conveyed by color alone, readable on a phone width (tables scroll sideways). Static CSS in the page. No component library and no external stylesheet.
* Keep the signed-out view with the sign-in and health-check links. Keep sign-out working.
* Comment each new function in plain language: what it requests, which field it reads, and what the user should see.

Also return:

* The files you changed
* The new scope string
* A short test list: sign in again, add and remove filters, search by gender + ZIP, by state, by condition, by PID, open a patient record and check each section, use Back and confirm results are still there, export CSV and confirm the PID column
