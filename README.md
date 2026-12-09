# HIE Search Tool

A provider-facing SMART on FHIR app for GitHub Pages. A provider signs in against the SMART Health IT R4 sandbox, searches patients by name, year of birth, city, allergy, or medication, and exports the results to CSV for a Power BI quality-improvement dashboard.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. HIE Search Tool: filters, results table, Export to CSV. |
| `launch.html` | Provider standalone launch with `user/` scopes. Calls `FHIR.oauth2.authorize()`. |
| `provider-launch.html` | Provider launch with a patient picker (one patient per session). |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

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
## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
