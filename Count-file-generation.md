**What the count file is**

The count file is the primary data input to TreeScan. It summarizes ED activity as daily counts of diagnosis codes, after applying eligibility rules, deduplication, and (optionally) incident-diagnosis logic.

TreeScan does not scan raw visit records. It scans the count file.

**Required format and fields**

TreeScan expects a file with one row per (code, date) combination and a count.

Minimum required columns (common configuration):

- code — diagnosis node identifier (string)

- date — day (date)

- n — number of occurrences (integer)

Typical example:

code        date         n
0-A41.9     2025-06-29   3
1-J18.9     2025-06-29   1


**Important conventions used in the reference scripts:**

Severity prefixes:

0- = ED visit (not admitted)

1- = admitted
(Some pipelines also use 2- in tree construction; count files typically use 0- and 1-.)

ICD formatting:

Codes may include decimals (e.g., A41.9).

Your tree file and count file must use the same formatting.

Delimiters and field mapping:
Your TreeScan parameter file defines:

delimiter (tab/space/comma)

column order mapping (SourceFieldMap)

Action item: Ensure the count file delimiter and column order match what the .prm file declares.

Conceptual steps in count file creation

Different sites may implement these steps differently, but conceptually the pipeline is:

Start from visit-level ED data
One row per visit (or encounter), with:

visit date

diagnosis codes (multiple per visit)

severity indicator (if available)

person identifier (if available)

Normalize diagnosis codes

Split diagnosis code lists into individual codes

Remove blanks and non-ICD strings

Standardize formatting (case, decimals, prefixes)

Apply eligibility filters

Remove diagnoses considered out of scope (project-defined)

Common exclusions: seasonal respiratory codes, administrative Z-codes, etc.

Goal: reduce predictable/noisy signals that are not useful for event detection

Map codes to the diagnosis hierarchy

Join diagnoses to your tree reference (often using a wide tree file or code dictionary)

Drop codes that do not map into the tree (unless you have an explicit policy to add them)

Deduplicate / normalize within visit
Common practices include:

Remove duplicate visit-code rows

If multiple codes collapse into the same parent grouping (e.g., same Level3), keep only one representative code per visit (often “rarest” or “first-listed”)

Apply incident logic (optional but often recommended)
If you have a person identifier and enough historical data, exclude non-incident diagnoses using a lookback window (e.g., 365 days). This reduces repeated chronic diagnoses from dominating signals.

Assign severity prefix (if used)

Convert severity into code prefixes (0- or 1-) so visits/admissions are tracked consistently

Aggregate to daily counts

Group by (code, date) and sum counts

Output one row per code-date pair

Script assumptions (what must be true for the reference script to behave as intended)

The reference R script assumes most or all of the following:

Data model assumptions:

You can create a dataset where each record represents a person-day visit with associated diagnosis codes.

You have a meaningful date field (visit date) that is parseable and consistent.

Diagnosis codes are reasonably clean ICD-10-CM strings (not free text).

Identifier assumptions (for incident logic):

You have a stable person identifier across visits (or a defensible proxy).

You have enough historical data to support lookback (the reference approach uses ~365-day lookback; often needs >12 months of data to support the study window).

Severity assumptions (if using prefixes):

You can label visits as “visit” vs “admitted” (or map local fields to that).

If multiple encounters exist for a person-day, the script may keep the more severe outcome.

Tree mapping assumptions:

Your diagnosis codes can be matched to a reference hierarchy (tree dictionary).

Codes not found in the tree are dropped unless you explicitly add them.

Input requirements

To generate a high-quality count file, you generally need:

Required (minimum):

visit_date (day-level)

ICD-10 diagnosis codes per visit (list or delimited string)

Strongly recommended:

- person_id (for incident logic and better deduplication)

- severity / admit indicator (if using severity prefixes)

Helpful for debugging and QA:

- facility / hospital identifier

- patient age / sex (only for later interpretation; not required for TreeScan input)

****Output validation checks (what to verify before running TreeScan)****

**Format checks:**

- File has a header row and expected columns (code, date, n)

- Dates parse cleanly (no mixed formats)

- Counts are integers and non-negative

- Codes use the same prefixing/formatting as the tree file

**Completeness checks:**

- Date range matches the intended study/run window

- No large unexpected gaps in dates (unless expected)

- Reasonable daily volume (not all zeros; not 10× larger than expected)

**Tree alignment checks (very important):**

Every code in the count file exists somewhere in the tree file
If not, TreeScan may ignore those rows or behave unpredictably