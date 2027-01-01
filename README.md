# NLIC Unified Reporting Portal | Consolidated development build

This is a reconstructed consolidated build based on the previously supplied working app.js, index.html, style.css and the changes discussed through Steps 15-19. It has not been connected to the live tenant or end-to-end browser tested.

## Installation
1. BACK UP your existing working project folder.
2. Extract this ZIP to a NEW folder, not over the production folder.
3. Replace the included config.js template with your own previously working config.js. Do not publish service-role/secret keys.
4. Use VS Code Live Server to open index.html over http://127.0.0.1, not file://.
5. Sign in and verify each role before deployment.

## Existing backend dependencies (not recreated here)
- Supabase Auth and user_access: user_id, role, region_code, br_code, is_active.
- RLS on reporting_data, user_access, upload_history and other protected tables.
- reporting_data and upload_history with the columns already used by your working portal.
- public.get_reporting_fiscal_years() RPC (SECURITY INVOKER and authenticated grant).
- Edge Function import-monthly-scheme and its existing import_monthly_scheme database function.
- XLSX and Chart.js CDN access in browser.

## Modules
- Login / Overview, Monthly Scheme, Upload Monthly Scheme, Upload History.
- Dynamic fiscal year RPC, dynamic authorized months, province/branch/agent filtering.
- Role-specific charts, seven KPIs, sortable and paginated agency table, Excel-compatible CSV export.
- Complete-snapshot Excel validation and import via existing Edge Function.
- Session reset clears previous KPIs, tables, charts, filters and upload history.
- Nepal Life Star remains a future module.

## Security / limits
- The frontend is public code. RLS and Edge Function authorization must enforce permissions.
- Full snapshot uploads can remove missing agencies; retain original complete Excel files and verified backups.
- Recovery & Restoration module is intentionally EXCLUDED at user request.
- No actual Supabase credentials or agency data are bundled.
- This build has not been production-approved or live-tested.
- Browser report loading is capped at 50,000 records. The month lookup scans authorized rows; optimize with a dedicated RPC for large volumes.
- CSV is not native XLSX. Qualifier KPIs use nonempty/non-'no reward' text; reconcile with scheme rules before relying on them.

## Acceptance tests
1. Login with Super Admin, Admin, Corporate, Province, Branch.
2. Verify role-specific charts and data scopes, including CSV exports.
3. Switch from Super Admin to Branch without refreshing: previous KPIs, rows, filters and charts must be cleared.
4. Check dynamic FY/month lists, sorting, search, pagination and empty reports.
5. Verify Upload History. Test full-snapshot upload only in a safe staging period.
6. Check browser Console and Network errors, mobile layout, and company security/hosting approval.
