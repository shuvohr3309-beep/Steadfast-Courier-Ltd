STEADFAST INSPECTION PORTAL — FINAL PACKAGE v6.5.0

PACKAGE CONTENTS
1. Steadfast_Inspection_Portal_FINAL_v6.5.0.html
   Complete portal HTML. Deploy this file as the portal frontend.
2. Steadfast_Info_Excel_Fleet_Import_11893.json
   Verified import package generated from Info.xlsx. Contains 119 vehicle records, linked GPS/document/equipment details and 14 traffic-case history records. Inputter ID is 11893.
3. Steadfast_Inspection_Portal_v6.5.0_PRIVATE_FLEET_MIGRATION.sql
   Additive Supabase migration for private dataset access and migration of legacy Excel fleet records.

DEPLOY / IMPORT ORDER
1. Take a current Supabase backup before applying any database migration.
2. Confirm that the portal's base Supabase schema and the existing User Data Privacy / RBAC migration are already applied. The SQL file intentionally stops if required tables are missing.
3. Run the included SQL migration once in Supabase SQL Editor. Review the SQL before running. It migrates only rows identified as legacy Excel fleet records and preserves other shared rows.
4. Deploy the included HTML file.
5. Sign in using the Admin account with registry write permission.
6. Open Add Vehicle. In the Admin-only “Import Verified Excel Fleet Data” panel, choose the included JSON file, review the preview, then click Import Dataset and confirm.
7. In Admin → User Data Sharing, select each intended user and enable “Inputter ID 11893 — Excel থেকে Import করা Vehicle Records”. Save the access rules.

DATA NOTES
- 119 unique vehicle registry records.
- 112 GPS records and 118 document records.
- 119 equipment records.
- 14 historical traffic-case records attached to 11 vehicles.
- Wheel-position tyre data and current driver handover details were not supplied in the workbook; no such records were fabricated.
- One vehicle is missing source Model/Hub information; these fields were not guessed.
- Source model variations are retained in source_data for audit; standardized canonical model values are used where the other sources agree.

IMPORTANT
The HTML and JSON package were checked for structure and JavaScript syntax. This package has not been executed against the live Supabase project or tested in the deployed Android/browser environment. Do not treat the migration/import as complete until the SQL has run successfully and the Admin import reports success. Keep the JSON package private because it contains fleet and case details.
