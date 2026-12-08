# Student prompt — HIE Search Tool

Paste everything under the line into an AI session that has this repo open. This prompt turns the patient summary app into a provider-facing search tool: filters for name, year of birth, city, allergy, and medication, a results table, and Export to CSV for a Power BI quality-improvement dashboard.

Students must sign out and sign in again after the scope change, or the new reads are rejected.

---

I want to turn my app into an HIE Search Tool for HIM professionals: search patients by filters, show the results in a table, and export them to CSV for a Power BI quality-improvement dashboard.

Context you must keep:

* Provider-facing SMART on FHIR app. Static files only. GitHub Pages. No React, no build step, no backend, no new folder.
* Files: `launch.html` starts sign-in. `index.html` is the page after sign-in. Library already loaded: `https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js`.
* Keep the flow: `FHIR.oauth2.authorize` in `launch.html`, `FHIR.oauth2.ready` in `index.html`. Use `client.request()` for searches.
* In `launch.html`, change the sandbox launch type from 3 (patient standalone) to 2 (provider standalone). Set the scope to `openid fhirUser user/Patient.read user/AllergyIntolerance.read user/MedicationRequest.read`. Do not include `launch/patient` (the tool searches many patients, not one).
* FHIR R4. Reads only. Do not create or update resources.
* Fetch only Patient, AllergyIntolerance, and MedicationRequest. Remove the old summary sections and the SMART Health Link feature from `index.html`.
* Leave `provider-launch.html` and `health.html` unchanged.

Filters (all optional, combined with AND; at least one required before searching):

* Name → `Patient?name=`
* Year of DOB → `Patient?birthdate=geYYYY-01-01&birthdate=leYYYY-12-31`
* City → `Patient?address-city=`
* Allergy (text, e.g. "peanut") → `AllergyIntolerance?code:text=` with `_include=AllergyIntolerance:patient`
* Medication (text, e.g. "lisinopril") → `MedicationRequest?code:text=` with `_include=MedicationRequest:patient`
* If Allergy or Medication is filled, find the matching patients from those searches, then apply the Patient filters to that set. Use `_count=50`. Follow the bundle's `next` link at most 5 pages, and say so if results were cut off.

Output table, one row per patient:

* Columns: Name, Gender, Year of birth, City, Allergies (matching), Medications (matching), Patient ID.
* Keep name formatting defensive: FHIR `name` is a list; do not assume `name[0].given` exists. Same for `address`.
* Show a result count. If nothing matches, show "No patients match these filters." A failed search shows a plain-language error, not a blank page.
* Loading state while searching.

Export to CSV:

* Button exports exactly the rows in the table, same columns, with a header row. Build the file in the browser (Blob download), named `hie-search-YYYY-MM-DD.csv`. Quote fields so commas in names don't break columns. Disabled when there are no rows.

UI, on `index.html` only:

* Title "HIE Search Tool". A "Filters" section with visible labels for the five inputs, a Search button and a Clear button. Then an "Output" section with the table and the Export to CSV button.
* Semantic HTML (form, label, table with th), keyboard usable, text not conveyed by color alone, readable on a phone width (table scrolls sideways). Static CSS in the page. No component library and no external stylesheet.
* Keep the sign-in link for the signed-out view. Keep sign-out working.
* Comment each new function in plain language: what it requests, which field it reads, and what the user should see.

Also return:

* The files you changed
* The new scope string
* A short test list: sign in as a provider, search by city only, by year of birth only, by allergy, by medication, a combined search, a search with no matches, and open the exported CSV in Excel or Power BI
