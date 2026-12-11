# Reconcile — SAP–PDS Data Integrity

Independent portfolio project demonstrating cross-system product master data validation. The application compares CSV extracts, flags data quality issues, assigns illustrative severity, recommends review actions and exports a discrepancy report. It is a prototype, not a live SAP or PDS integration.

## Run the demo

Open `index.html` in a modern browser or use the deployed GitHub Pages site. Click **Load demo data** for an immediate analysis of synthetic records. To analyze your own data, load two UTF-8 comma-separated CSV files, review the column mapping, then click **Run reconciliation**. The `sample-data` folder contains the same synthetic files as the demo.

## Functions

- Import SAP and PDS CSV exports (up to 20 MB per file).
- Auto-suggest matching column headers; manually map each identifier and comparable attribute.
- Detect missing records, duplicate identifiers, missing identifiers, missing attributes, and mismatched values.
- Compare seven configurable business attributes: description, base UOM, lifecycle status, plant, material type, pack quantity, and GTIN/barcode.
- Display unique identifiers, clean identifiers, flagged identifiers, total issues, clean identifier rate, issue categories, and severity.
- Filter/search findings and record session-only review status.
- Export all discrepancies with original compared values, rule-based corrective actions and review status as CSV. Formula-like text is guarded against spreadsheet formula injection.

## Design and assumptions

The reconciliation engine performs a full outer comparison of unique, nonblank material identifiers using JavaScript Maps. Identifiers and values are compared as trimmed, case-insensitive strings with consecutive whitespace collapsed. Leading zeros are preserved in the app. Spreadsheet programs may reformat identifier strings when opening CSV; import the columns as text. The selected identifier is assumed unique within each system. Duplicates are flagged rather than arbitrarily paired; actual multi-plant master data may require a composite identifier prepared upstream. Unmapped fields are excluded; blank mapped fields are flagged even if both are blank. A clean identifier has exactly one record per source and no detected issue across all mapped attributes. The clean identifier rate excludes rows without identifiers, which are still included in the issue total. Severity is illustrative and must be validated against the applicable business rules. No automated writes are made to either system. Review status is temporary and does not prove that a record was corrected. Reports include all issues, even when the display is filtered. The table displays at most the first 1,000 filtered issues; export remains complete.

The UI and engine are contained in `index.html` with no runtime dependencies, network calls, API keys or paid AI services. File contents are processed in browser memory. This prototype does not claim real-world performance improvements, production readiness, security certification or validated business rules.

## GitHub Pages deployment

1. Create or open a public GitHub repository.
2. Upload `index.html`, `README.md`, and the optional `sample-data` folder directly to the root of its default branch (usually `main`).
3. Select **Settings → Pages → Deploy from a branch** and choose `main` and `/ (root)`; save.
4. Open the site URL displayed in Pages settings. Load demo data and download a report to verify the deployment.

## Portfolio positioning

**Problem:** Manual comparisons of ERP and product data exports can obscure missing or inconsistent product information.

**Solution:** A browser-based data reconciliation workflow converts two source exports into a prioritized, reviewable list of issues with suggested next actions.

**Potential value:** Faster data validation, better visibility of inconsistencies, and more structured corrective-action handoffs. These are intended benefits, not measured results.

## Data and affiliation

All included records are fictional. Do not publish employer exports, confidential product details or system credentials. This independent demonstration is not affiliated with or endorsed by SAP or any employer.
