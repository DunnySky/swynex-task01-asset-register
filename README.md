# Task 01 - Inventory Lab Assets
## SWYNEX Technologies | Curriculum V2 / Task 01 | Security Analyst Internship

### Scope
Simulated authorized practice lab audit. Fictional practice case only - NOT a real client engagement.
Responsibility: Record ONLY supplied fictional assets and their owners.

### IMPORTANT - What the supplied practice data actually contains
The supplied practice-data.csv is an EVENT table, not an asset-owner table.
Columns supplied: event_id, asset, service, severity, event_type, decision
Columns NOT supplied: owner, hostname, IP, OS, location, etc.
Therefore: NO owners are invented. Owner is recorded as 'Not supplied in practice-data.csv - not invented'.

### Files
- practice-data.csv - Verbatim transcription of the supplied practice-data image (24 events, EVENT-0001 to EVENT-0024)
- asset_register.csv - Deliverable: Asset Register, derived ONLY from supplied data
- validation_evidence.csv - 5 validation cases with expected vs observed + evidence
- README.md - This file

### Asset Register Summary (from supplied data only)
- Total distinct fictional assets: 3
- LAB-01: 8 events | Services: Consultation, Installation
- LAB-02: 9 events | Services: Consultation, Installation, Repair
- LAB-03: 7 events | Services: Installation, Repair
- Total events: 24 (8 + 9 + 7)
- Owners: Not supplied - not invented

### Data Dictionary
Supplied dictionary defines all 6 fields. Key rule: `event_id` is a synthetic identifier - preserve as text, do not convert to number/date. All other fields are fictional practice values. Full dictionary in `data_dictionary.csv`.

### Original-to-Output Workflow
1. Original: practice-data image -> transcribed verbatim to practice-data.csv
2. Transform: Grouped by `asset` only. Counted events per asset. Listed distinct services per asset. Did NOT add hostname, IP, OS, owner, or location.
3. Output: asset_register.csv
4. Validate: See validation_evidence.csv (V-01 to V-07)

### Inputs, Assumptions, Setup, Limitations
- Inputs: practice-data.csv (24 events) only.
- Assumptions: Each distinct `asset` value is one lab asset. Event rows are not assets themselves.
- Setup: Spreadsheet / CSV viewer only. No network, no real accounts, no production systems.
- Limitations: This register proves inventory against the SUPPLIED file only. It cannot show owners, IPs, or OS because those were not supplied. It does not prove discovery of unknown assets.
- Working conditions: Synthetic / fictional inputs only. No credentials or personal information in files. Local / sandbox only.

### How a reviewer reproduces it
1. Count practice-data.csv: 24 data rows.
2. Distinct assets: LAB-01, LAB-02, LAB-03.
3. Sum asset_register.csv event_count: 8 + 9 + 7 = 24.
4. Check owner column: all 'Not supplied' - nothing invented.
