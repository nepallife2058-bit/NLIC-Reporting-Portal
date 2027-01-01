# NLIC Unified Reporting Portal | Other Scheme Integration (STEP 22)

This is a **development/testing build**, not a production-certified deployment. It combines the previously discussed Monthly Scheme frontend with a new Other Scheme module. The Monthly Scheme backend (`reporting_data`, `upload_history`, `import-monthly-scheme` Edge Function, `import_monthly_scheme` SQL) is not modified.

## Files
- `index.html`, `app.js`, `style.css`: unified portal.
- `config.js`: placeholder only. Replace with your **working** Supabase URL and publishable key. Never use a service-role or secret key.
- `NLIC_Other_Scheme_Foundation.sql`: database schema, RLS and new full-snapshot import RPC. Install in staging only after checking whether these objects already exist. The SQL uses CREATE TABLE and will fail if they already exist; do not rerun blindly.
- `.gitignore`: excludes Excel/CSV and local secrets.

## Prerequisites
1. Existing working Supabase Auth and `user_access` (roles `super_admin`, `admin`, `corporate`, `province`, `branch`).
2. Existing Monthly Scheme tables, RLS, `get_reporting_fiscal_years` RPC, and `import-monthly-scheme` Edge Function.
3. New `other_scheme_master`, `other_scheme_data`, `other_scheme_upload_history` tables and `import_other_scheme_snapshot` RPC from the STEP 22 SQL. They must be installed and tested in staging before this module is used.
4. Network access to Supabase, Chart.js CDN, and SheetJS XLSX CDN.

## Installation
1. Back up the working portal and database.
2. Extract ZIP into a **new** folder. Do not overwrite the working portal yet.
3. Replace the included config.js template with your previously working config.js.
4. Open `index.html` via VS Code Live Server (http://, not file://).
5. Sign in as Super Admin and check Monthly Scheme first.
6. Open Upload Scheme Data > Other Scheme, create a scheme code/name/details, select it, choose FY and period, and validate a synthetic workbook.
7. Check the preview counts, confirm a COMPLETE snapshot, and upload **only to staging**.
8. Open Other Scheme, select scheme/year/period, verify KPI/charts, dynamic columns, filters, sorting, CSV export.
9. Check Upload History > Other Scheme. Repeat with all five roles and test session switching.
10. Only after approvals and security tests, commit the verified frontend files to GitHub.

## Other Scheme Excel required headings
`AgencyCode`, `Name`, `BranchCode`, `BranchName`, `RegionCode`, `RegionName`, `TotalPremium` (or `Total Premium`). Additional headings are stored under `extra_data` JSONB and displayed dynamically. Each row must have a unique AgencyCode within the snapshot. Preserve leading zeroes by formatting agency/branch codes as Text in Excel.

## Full snapshot behavior
- Unique scope: scheme ID + fiscal year + reporting period + agency code.
- New agencies inserted, changed agencies updated, absent agencies deleted.
- Upload counts stored in `other_scheme_upload_history`.
- Preview counts are client-side estimates and can change before commit; server result is authoritative.
- No custom recovery module: retain original complete Excel files and verified backups.
- Limit 20,000 rows, 12 MB workbook and 20 MB JSON in the browser. Reporting pagination fetches up to 50,000 authorized records; consider a server-side summary RPC for larger datasets.

## Acceptance tests
- Super Admin/Admin: create, rename, edit details, deactivate, upload and see history.
- Corporate: nationwide read-only; cannot access upload or history.
- Province: assigned `region_code` only.
- Branch: assigned `br_code` only (maps to `branch_code` in Other Scheme).
- Anonymous/inactive: no data.
- Switching Super Admin to Branch: old KPIs, rows, charts and export data cleared.
- Monthly Scheme: existing charts, uploads, history, and Gregorian Excel serial `LicenseExpiryDate` conversion still work.
- New scheme: extra columns appear, CSV contains only authorized filtered rows, full snapshot replaces exactly one scheme/year/period.

## Known limitations
- The live Supabase environment and browser rendering were not accessible during packaging. JavaScript syntax and HTML ID consistency were checked, but live integration and layout must be tested.
- Other Scheme extra columns are stored as JSONB; automatic interpretation of qualification rules or BS dates is **not** included.
- Monthly Scheme reward qualifier KPI uses nonempty/non-'no reward' text; reconcile with official scheme rules.
- New database RLS relies on your existing `user_access` permissions. Verify actual RLS behavior with authenticated test users, not SQL Editor alone.
- Public GitHub Pages hosts frontend files publicly. Obtain NLIC IT approval and verify RLS before deployment.
