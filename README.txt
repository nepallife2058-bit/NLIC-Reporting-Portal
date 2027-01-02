Nepal Life Reporting Portal - complete frontend package

Files:
 index.html - portal interface
 app.js - reporting, authentication, upload and validation logic
 config.js - your supplied Supabase URL and publishable key
 style.css - included replacement stylesheet (original style.css was not attached)

Deployment: Upload these four files into the same folder, replacing existing frontend files. Use HTTPS hosting. The original logo image was not supplied, so the header uses NL text instead.

MDRT Other Scheme Excel headers: BranchCode, BranchName, RegionCode, RegionName, AgencyCode, Name, TotalPremium, Mobile, Scheme_Premium, Silver Remarks.

Changes: Header whitespace normalization; row-specific Other Scheme validation errors; preserves all other supplied app 2.js logic.

CAUTION: Other Scheme import is a full snapshot and can remove records missing from the selected scheme/year/period. Back up data and review the preview before confirming.

Verification: JavaScript syntax check only. Supabase live connectivity and RPC were not tested.
