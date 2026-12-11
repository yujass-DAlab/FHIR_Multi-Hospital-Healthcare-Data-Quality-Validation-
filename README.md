[Multi-Hospital Healthcare Data Quality, Validation & FHIR-Related Interoperability Analysis.md](https://github.com/user-attachments/files/36192531/Multi-Hospital.Healthcare.Data.Quality.Validation.FHIR-Related.Interoperability.Analysis.md)
# **\# Multi-Hospital Healthcare Data Quality, Validation & FHIR-Related Interoperability Analysis**

**Portfolio Project \| SQL \| SQLite \| Simulated Healthcare Data**

**\#\# Table of Contents**

**\- \[1. Executive Summary\](\#1-executive-summary)**

**\- \[2. Background\](\#2-background)**

**\- \[3. Project Objectives\](\#3-project-objectives)**

**\- \[4. Dataset and Database Structure\](\#4-dataset-and-database-structure)**

**\- \[5. Methodology and Analysis\](\#5-methodology-and-analysis)**

**\- \[6. Consolidated Findings\](\#6-consolidated-findings)**

**\- \[7. Clinical and Operational Implications\](\#7-clinical-and-operational-implications)**

**\- \[8. Recommendations\](\#8-recommendations)**

**\- \[9. Limitations\](\#9-limitations)**

**\- \[10. Conclusion\](\#10-conclusion)**

**\- \[11. Skills Demonstrated\](\#11-skills-demonstrated)**

## **\#\#1. Executive Summary**

Healthcare organizations exchange clinical information across multiple systems and facilities. Maintaining data integrity during this exchange requires reliable patient references, consistent clinical identifiers, traceable submission histories, and effective validation processes.

This project examined healthcare data-quality and interoperability challenges using a small simulated multi-hospital submission dataset. SQL and SQLite were used to analyze hospital-level submission outcomes, compare test-specific acceptance and exception rates, examine historical patterns, validate clinical references, investigate patient identity conflicts, and identify potential correction relationships.

The analysis progressed from basic SQL aggregation to more advanced data-quality investigations using conditional aggregation, joins, common table expressions (CTEs), window functions, anti-joins, and exception reporting.

The analysis identified several important findings:

* Hospital A had a 75% overall acceptance rate, compared with 50% for Hospitals B and C.  
* Test-specific analysis revealed differences that were not apparent from aggregate hospital-level rates.  
* Hospitals B and C each had a 50% unresolved rate in one test category.  
* Submission S006 contained an Observation identifier that could not be matched to a canonical Observation.  
* Submission S002 contained a patient identity mismatch involving Observation C001.  
* Submission S003 was identified as a corrected submission with S001 as one potential predecessor.  
* No test-type mismatches were detected in the supplied reference-validation dataset.

A central finding was that repeated clinical identifiers and correction labels must not be treated as definitive proof of duplicate records or confirmed clinical relationships. Additional source history and clinical context are necessary before resolving identity or record relationships.

The project demonstrates how SQL can support healthcare data-quality monitoring, exception detection, and interoperability analysis while preserving historical information and avoiding unsupported automated decisions.

## **\#\#2. Background**

Healthcare information may be exchanged between hospitals, laboratories, electronic health record systems, and other healthcare applications.

Although standardized data structures and exchange frameworks can improve interoperability, successful information exchange also depends on the accuracy and consistency of the underlying data.

Potential data-quality problems include:

* Missing or unresolved clinical references.  
* Conflicting patient identifiers.  
* Repeated Observation identifiers.  
* Incorrect or inconsistent test-type information.  
* Rejected or unresolved submissions.  
* Corrections that are not adequately linked to their predecessor records.  
* Incomplete historical information.

FHIR (Fast Healthcare Interoperability Resources) provides a standardized framework for representing and exchanging healthcare information. However, standardized resource structures do not eliminate the need for reference validation, identity reconciliation, and data-quality controls.

This project explored these challenges through a simulated FHIR-related healthcare data workflow using relational tables and SQL.

## **\#\#3. Project Objectives**

The project had two connected analytical objectives.

### **3.1 Hospital-level data-quality monitoring**

* Calculate submission volumes and validation outcomes by hospital.  
* Compare acceptance, rejection, and unresolved rates.  
* Examine performance by test type.  
* Investigate unresolved workload and submission-time patterns.  
* Explore historical changes in validation rates.

### **3.2 Reference validation and identity reconciliation**

* Inspect the structure and completeness of incoming submission data.  
* Identify missing canonical Observation references.  
* Compare submitted patient identifiers with canonical patient references.  
* Check test-type consistency.  
* Identify potential correction predecessors.  
* Examine submission history and latest valid submissions.  
* Produce integrated reference and identity-reconciliation exception reports.

## **\#\#4. Dataset and Database Structure**

### **4.1 Simulated dataset**

The primary dataset contained 12 submission records from three hospitals:

* Hospital A  
* Hospital B  
* Hospital C

Two test categories were represented:

* Glucose  
* CBC

The submission records included Original and Corrected submission statuses, as well as Accepted, Rejected, and Unresolved validation outcomes.

The dataset deliberately included examples of repeated Observation identifiers, conflicting patient references, missing canonical references, and correction history to support practical data-quality analysis.

### **4.2 Relational tables**

The analysis used three principal relational tables.

| Table | Purpose |
| ----- | ----- |
| `hospital_sub` | Stores hospital submission records, validation outcomes, test types, and submission timestamps. |
| `submission_patient` | Associates submission identifiers with patient identifiers. |
| `canonical_observation` | Stores canonical Observation identifiers and their associated patient and test-type references. |

The primary `hospital_sub` fields included:

| Column | Description |
| ----- | ----- |
| `submission` | Submission identifier |
| `hospital` | Submitting hospital |
| `clinical_obs_id` | Clinical Observation identifier |
| `submission_status` | Original or Corrected |
| `validation_status` | Accepted, Rejected, or Unresolved |
| `test_type` | Glucose or CBC |
| `submitted` | Submission timestamp |

The `submission_patient` table linked each submission to its submitted patient identifier.

The `canonical_observation` table provided the reference information used to assess whether an Observation identifier and its patient association were consistent with the canonical record.

### **4.3 Data interpretation**

Two status fields were treated as separate concepts:

* `submission_status` describes the submission relationship, such as Original or Corrected.  
* `validation_status` describes the validation outcome, such as Accepted, Rejected, or Unresolved.

An Accepted submission is not automatically proof of correct patient identity or confirmed clinical-event uniqueness. Validation status and identity consistency must be examined separately.

The `submitted` timestamp represents submission time, not the clinical effective time or specimen-collection time.

**Dataset limitation:** All data used in this project were simulated. No real patient records or production hospital interfaces were used.

## **\#\#5. Methodology and Analysis**

The project was conducted in stages, beginning with hospital-level analytics and progressing toward more detailed reference and identity validation.

### **5.1 Hospital-level submission aggregation**

**Business question:** How do validation outcomes differ across hospitals?

SQL conditional aggregation was used to calculate:

* Accepted submission count.  
* Rejected submission count.  
* Unresolved submission count.  
* Total submissions.  
* Acceptance rate.

The acceptance rate was calculated using all submissions as the denominator:

Acceptance rate \= Accepted submissions / Total submissions × 100

`NULLIF()` was used to protect against division by zero.

**Results**

| Hospital | Total | Accepted | Rejected | Unresolved | Acceptance rate |
| ----- | ----- | ----- | ----- | ----- | ----- |
| A | 4 | 3 | 1 | 0 | 75% |
| B | 4 | 2 | 1 | 1 | 50% |
| C | 4 | 2 | 1 | 1 | 50% |

Hospital A had the highest acceptance rate in the supplied dataset. Hospitals B and C had lower acceptance rates and each had one unresolved submission.

No deduplication of C001 was performed for this task because the objective was to measure submission volume rather than unique clinical Observations.

### **5.2 Latest valid submission analysis**

**Business question:** What is the latest valid submission for each clinical Observation identifier?

A window-function approach using `ROW_NUMBER()` was applied to rank submissions by timestamp.

Only Accepted submissions were included before ranking so that the analysis would identify the latest Accepted submission, even if a later submission had been Rejected or Unresolved.

The analysis identified five Observation identifiers with an Accepted submission:

| Observation ID | Latest Accepted submission | Hospital | Validation status |
| ----- | ----- | ----- | ----- |
| C001 | S003 | A | Accepted |
| C002 | S004 | C | Accepted |
| C005 | S007 | A | Accepted |
| C006 | S008 | B | Accepted |
| C010 | S012 | C | Accepted |

The remaining Observation identifiers did not have an Accepted submission in the supplied dataset.

This analysis identifies the latest Accepted submission based on the available submission history. It does not independently establish that the submission is clinically correct or that all associated identity conflicts have been resolved.

### **5.3 Hospital and test-type acceptance analysis**

**Business question:** Does an overall hospital acceptance rate reveal differences between test categories?

Conditional aggregation and grouping by both hospital and test type were used to compare acceptance outcomes.

Acceptance rates were calculated using all submissions within each hospital/test-type group as the denominator.

**Corrected results**

| Hospital | Test type | Total submissions | Accepted | Acceptance rate |
| ----- | ----- | ----- | ----- | ----- |
| A | CBC | 1 | 1 | 100% |
| A | Glucose | 3 | 2 | 66.67% |
| B | CBC | 2 | 1 | 50% |
| B | Glucose | 2 | 1 | 50% |
| C | CBC | 2 | 1 | 50% |
| C | Glucose | 2 | 1 | 50% |

Hospitals B and C had the lowest acceptance rates for both Glucose and CBC, at 50%.

Hospital A had a higher overall acceptance rate, but its Glucose acceptance rate was lower than its CBC acceptance rate.

This demonstrates why aggregate hospital-level metrics do not tell the entire story. Test-specific analysis can reveal differences that are concealed by overall rates.

### **5.4 Rejection and unresolved rate analysis**

**Business question:** Which hospital/test-type combinations have the highest rejection and unresolved rates?

SQL conditional aggregation was used to calculate rejection and unresolved counts and percentages.

All validation statuses—Accepted, Rejected, and Unresolved—were included in the denominator.

**Results**

| Hospital | Test type | Total | Rejected | Rejection rate | Unresolved | Unresolved rate |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| A | CBC | 1 | 0 | 0% | 0 | 0% |
| A | Glucose | 3 | 1 | 33.33% | 0 | 0% |
| B | CBC | 2 | 0 | 0% | 1 | 50% |
| B | Glucose | 2 | 1 | 50% | 0 | 0% |
| C | CBC | 2 | 1 | 50% | 0 | 0% |
| C | Glucose | 2 | 0 | 0% | 1 | 50% |

The results identified:

* Hospital B, CBC: 50% unresolved.  
* Hospital C, Glucose: 50% unresolved.  
* Hospital B, Glucose: 50% rejected.  
* Hospital C, CBC: 50% rejected.  
* Hospital A, Glucose: 33.33% rejected.

These percentages are based on very small submission counts. A single exception can substantially affect the rate.

A high unresolved rate does not automatically establish poor data quality. Potential explanations include submission delays, staffing constraints, equipment failures, interface problems, technical parsing errors, or incomplete source information.

Additional investigation is required before drawing conclusions about hospital performance.

### **5.5 Unresolved workload and submission observation window**

**Business question:** Which hospital/test-type combinations have the greatest unresolved workload during the available submission window?

The analysis calculated:

* Total submissions.  
* Unresolved count.  
* Unresolved rate.  
* Earliest submission timestamp.  
* Latest submission timestamp.  
* Elapsed time between the earliest and latest submissions.

SQLite-compatible date calculations using `julianday()` were applied to calculate the observation window in minutes.

**Results**

| Hospital | Test type | Submissions | Unresolved | Unresolved rate | Observation window |
| ----- | ----- | ----- | ----- | ----- | ----- |
| A | CBC | 1 | 0 | 0% | 0 min |
| A | Glucose | 3 | 0 | 0% | 135 min |
| B | CBC | 2 | 1 | 50% | 45 min |
| B | Glucose | 2 | 0 | 0% | 45 min |
| C | CBC | 2 | 0 | 0% | 75 min |
| C | Glucose | 2 | 1 | 50% | 90 min |

Hospitals B and C each had one unresolved submission in a different test category.

The observation window represents the elapsed time between the first and last submission timestamps within a group. It does not measure individual unresolved processing time, turnaround time, or the duration of a clinical event.

Further operational data would be required to investigate the causes of unresolved submissions.

### **5.6 Overall hospital validation rates**

A consolidated hospital-level query calculated total submissions, accepted counts, rejected counts, unresolved counts, and all three corresponding percentages.

**Results**

| Hospital | Total | Accepted | Rejected | Unresolved | Acceptance | Rejection | Unresolved |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| A | 4 | 3 | 1 | 0 | 75% | 25% | 0% |
| B | 4 | 2 | 1 | 1 | 50% | 25% | 25% |
| C | 4 | 2 | 1 | 1 | 50% | 25% | 25% |

The analysis confirmed that Hospitals B and C had lower acceptance rates than Hospital A.

However, aggregate rates alone cannot explain the underlying reasons for rejected or unresolved submissions. These metrics should be interpreted alongside test-specific findings, historical trends, and operational context.

### **5.7 Historical monthly validation analysis**

A separate historical summary table, `monthly_sub`, was used to examine changes in submission volume and validation rates over six months.

The analysis calculated monthly acceptance, rejection, and unresolved percentages.

**Results**

| Month | Submissions | Acceptance | Rejection | Unresolved |
| ----- | ----- | ----- | ----- | ----- |
| January | 100 | 85% | 5% | 10% |
| February | 200 | 85% | 5% | 10% |
| March | 400 | 85% | 5% | 10% |
| April | 300 | 80% | 10% | 10% |
| May | 500 | 80% | 10% | 10% |
| June | 600 | 80% | 10% | 10% |

The acceptance rate decreased from 85% during January–March to 80% during April–June.

The rejection rate increased from 5% to 10%, while the unresolved rate remained at 10%.

Submission volume varied substantially, increasing from 100 in January to 600 in June.

These results suggest a change in the validation outcome distribution during the available historical period. However, the data do not establish the cause of the change.

Further analysis would be required to investigate possible relationships with interface changes, staffing, operational volume, seasonal patterns, policy changes, or other workflow factors.

### **5.8 Pipeline schema inspection**

Before performing reference validation and reconciliation, the structure of the incoming submission table was inspected using SQLite's `PRAGMA table_info()`.

**Findings**

* Seven columns were present.  
* Six columns were declared as `TEXT`.  
* The `submitted` column was declared as `TIMESTAMP`.  
* No column was declared as a primary key.  
* No column had a database-enforced `NOT NULL` constraint.

The absence of database-enforced `NOT NULL` constraints means that missing values could be inserted into any column unless separately prevented by application logic or validation.

This does not mean that missing values were actually present in the supplied records.

SQLite's `TIMESTAMP` declaration also does not guarantee strict timestamp validation or storage consistency.

### **5.9 Incoming data profiling**

The source records were inspected in submission timestamp order.

A profiling query calculated:

* Total submission count.  
* Distinct hospital count.  
* Distinct test-type count.  
* Missing-value counts for required fields.  
* Earliest submission timestamp.  
* Latest submission timestamp.

**Results**

| Profile measure | Result |
| ----- | ----- |
| Total submissions | 12 |
| Distinct hospitals | 3 |
| Distinct test types | 2 |
| Missing submission IDs | 0 |
| Missing hospital values | 0 |
| Missing test types | 0 |
| Missing Observation IDs | 0 |
| Missing submission statuses | 0 |
| Missing validation statuses | 0 |
| Missing submission timestamps | 0 |

No missing values were identified in the seven inspected fields in the supplied dataset.

This provided a baseline for subsequent reference validation. However, completeness at the column level does not establish that the values are accurate or consistent with canonical records.

### **5.10 Canonical Observation reference validation**

**Business question:** Does each submission reference an existing canonical Observation?

An anti-join approach using `LEFT JOIN` was used to identify submissions whose `clinical_obs_id` did not exist in `canonical_observation`.

**Finding**

| Submission | Observation ID | Reference status |
| ----- | ----- | ----- |
| S006 | C004 | Unresolved |

S006 contained Observation identifier C004, which did not match an available canonical Observation record.

This was classified as an unresolved reference.

The finding identifies a missing canonical reference; it does not establish why the reference was unavailable.

### **5.11 Patient-reference consistency**

**Business question:** Does the patient identifier associated with a submission match the patient identifier associated with its canonical Observation?

The three relational tables—`hospital_sub`, `submission_patient`, and `canonical_observation`—were joined to compare submitted patient identifiers with canonical patient identifiers.

The comparison identified:

| Submission | Observation ID | Submitted patient | Canonical patient | Exception |
| ----- | ----- | ----- | ----- | ----- |
| S002 | C001 | P200 | P100 | Patient identity mismatch |

S002 contained patient identifier P200, while the canonical Observation C001 was associated with P100.

This was classified as a patient identity mismatch requiring investigation.

No automatic patient identifier correction was performed.

This is important because an identifier mismatch should not be resolved simply by assuming that the canonical or submitted value is correct without appropriate source verification.

### **5.12 Test-type consistency**

**Business question:** Does the submitted test type match the canonical Observation test type?

The submitted `hospital_sub.test_type` values were compared with `canonical_observation.test_type`.

The query returned an empty result set.

No test-type mismatches were identified in the supplied dataset.

An empty exception result means that no mismatches were detected by this comparison. It does not establish that every other aspect of the test data was clinically correct.

### **5.13 Integrated reference exception report**

The reference-validation findings were combined into one exception report using `UNION ALL`.

The report included:

* Submission identifier.  
* Exception field.  
* Submitted value.  
* Canonical value, where available.  
* Exception reason.

The report identified two exceptions:

| Submission | Field | Submitted value | Canonical value | Reason |
| ----- | ----- | ----- | ----- | ----- |
| S006 | clinical\_obs\_id | C004 | NULL | Unresolved reference: canonical Observation not found |
| S002 | patient\_id | P200 | P100 | Patient identity mismatch |

No test-type mismatch rows were returned.

`UNION ALL` was used to retain all identified exceptions rather than remove potentially repeated exception rows.

The report did not modify or delete any source submissions. Original records were preserved.

### **5.14 Correction relationships and potential predecessors**

**Business question:** For a corrected submission, can a potential predecessor be identified from the available submission history?

A CTE-based SQL query was developed to compare corrected submissions with earlier submissions sharing:

* The same clinical Observation identifier.  
* The same patient identifier.  
* The same test type.  
* An earlier submission timestamp.

The query used `COUNT()` and `ROW_NUMBER()` window functions to determine the number of potential predecessor candidates and rank them by submission chronology.

**Finding**

| Corrected submission | Observation | Patient | Potential predecessor | Candidate count |
| ----- | ----- | ----- | ----- | ----- |
| S003 | C001 | P100 | S001 | 1 |

S003 was a corrected submission associated with Observation C001 and patient P100.

S001 was identified as one potential predecessor because it shared the same Observation identifier, patient identifier, and test type and was submitted earlier.

The relationship assessment was:

**One potential predecessor – verify source history**

This is a candidate relationship, not a confirmed correction chain. The dataset did not contain an explicit predecessor-submission reference or complete source audit history to prove that S003 directly corrected S001.

The query was designed to identify plausible relationships for further investigation rather than automatically establish historical relationships.

### **5.15 Submission history and latest submission analysis**

A separate history analysis used window functions to examine the number of submissions associated with each Observation identifier and test type.

The query calculated:

* Total associated submissions.  
* Number of submissions marked Corrected.  
* Earliest associated submission.  
* Latest associated submission.  
* Latest submission status.  
* Latest validation status.

For C001, the analysis identified three associated submissions and one Corrected submission.

| Observation | Associated submissions | Correction count | Earliest submission | Latest submission |
| ----- | ----- | ----- | ----- | ----- |
| C001 | 3 | 1 | S001 | S003 |

The latest submission was S003, with status Corrected and validation status Accepted.

However, S002 also shared C001 and the same test type while containing a conflicting patient identifier.

Consequently, the three records cannot be treated as one confirmed clinical history. The candidate correction relationship between S001 and S003 must be considered separately from the unresolved identity conflict involving S002.

Submission timestamps establish the order in which records were submitted, not the order in which the underlying clinical events occurred.

### **5.16 Final identity-reconciliation exception report**

The final report combined validation, relationship, identity, and version classifications.

Four flags were used:

| Flag | Purpose |
| ----- | ----- |
| `validation_flag` | Identifies selected missing or incomplete submission information. |
| `relationship_flag` | Classifies original, corrected, and potential submission relationships. |
| `identity_flag` | Highlights missing patient links and conflicting patient identities. |
| `version_flag` | Identifies the latest submission or classifies earlier submissions based on submission chronology. |

**Key C001 findings**

| Submission | Patient | Relationship classification | Identity classification | Version classification |
| ----- | ----- | ----- | ----- | ----- |
| S001 | P100 | Primary Original Candidate | Identity Valid | Superseded by Correction: S003 |
| S002 | P200 | Shared Observation ID – Identity Conflict; Duplicate Undetermined | ALARM: Conflicting Patient Identity | Historical Version |
| S003 | P100 | Correction Submission | Identity Valid | LATEST VERSION |

The final classification deliberately avoided calling S002 a confirmed duplicate.

S001 and S003 shared patient P100 and hospital A, supporting a potential original-and-correction relationship. S002 shared Observation C001 but contained patient P200 and originated from Hospital B.

The available information was insufficient to determine whether S002 represented a duplicate transmission, an identifier collision, or a separate clinical event.

The remaining submissions, S004–S012, were classified as single original submissions with no additional duplicate candidate detected in the supplied dataset.

The `Historical Version` label for S002 describes its earlier position in submission chronology. It does not establish that S002 is an earlier version of the same patient's clinical event.

The final report therefore functions as an exception-screening and investigation-support tool rather than an automated identity-resolution mechanism.

## **\#\#6. Consolidated Findings**

The project produced the following principal findings.

### **6.1 Hospital-level findings**

* Hospital A had a 75% acceptance rate.  
* Hospitals B and C each had a 50% acceptance rate.  
* Test-specific analysis revealed that Hospital A had a lower Glucose acceptance rate than CBC acceptance.  
* Hospitals B and C each had a 50% unresolved rate in one test category.  
* Rejection and unresolved percentages must be interpreted in the context of small submission volumes.

### **6.2 Historical findings**

* Acceptance decreased from 85% to 80% during the six-month historical period.  
* Rejection increased from 5% to 10%.  
* Unresolved remained at 10%.  
* Submission volume increased substantially during the available period.  
* The dataset did not establish the causes of these changes.

### **6.3 Reference-validation findings**

* S006 contained a missing canonical Observation reference, C004.  
* S002 contained a patient identity mismatch: submitted P200 versus canonical P100.  
* No test-type mismatches were detected.  
* No missing values were identified in the initial profiling of the 12 supplied submission records.

### **6.4 Submission-history findings**

* S003 was identified as a corrected submission.  
* S001 was identified as one potential predecessor of S003.  
* C001 had three associated submissions, but one contained a conflicting patient identity.  
* The available data did not establish a complete, confirmed correction chain or definitive duplicate relationship.

## **\#\#7. Clinical and Operational Implications**

Healthcare data-quality problems can affect the reliability of information exchanged between healthcare organizations and systems.

Potential consequences include incorrect patient-record association, incomplete clinical histories, duplicate documentation, and unreliable downstream analytics.

The findings support several practical principles.

### **7.1 Preserve historical information**

Previous submissions should remain traceable when corrections occur.

A corrected submission should not silently overwrite the historical source record. A reliable workflow should preserve submission identifiers, timestamps, status information, and available audit history.

### **7.2 Separate validation from identity reconciliation**

An Accepted validation status does not automatically establish that a patient reference is correct.

Patient identity consistency should be assessed independently from general submission validation.

### **7.3 Treat repeated identifiers as investigation signals**

A repeated Observation identifier may indicate a correction, duplicate transmission, identifier collision, or another data-management issue.

Additional evidence is required before classifying records as confirmed duplicates.

### **7.4 Investigate unresolved submissions in context**

Unresolved rates should be assessed alongside:

* Submission volume.  
* Historical trends.  
* Staffing availability.  
* Equipment and interface reliability.  
* Technical parsing errors.  
* Processing delays.  
* Workflow and policy changes.  
* Clinical urgency.

A high unresolved rate alone is insufficient to establish poor hospital data quality.

### **7.5 Support investigation through exception reporting**

Exception reports can help data-quality teams prioritize records requiring review.

The purpose is to identify and explain potential problems while preserving the original information and avoiding unsupported automated corrections.

## **\#\#8. Recommendations**

Based on the findings and limitations, the following improvements would strengthen a future healthcare data-quality workflow.

1. **Add explicit correction-predecessor references.** A source-level relationship identifier would help establish correction chains more reliably than timestamp-based inference alone.  
2. **Maintain complete audit history.** Preserve the original submission, subsequent corrections, source identifiers, timestamps, and status changes.  
3. **Improve identity reconciliation.** Use appropriate identity-management processes and additional source evidence before resolving conflicting patient references.  
4. **Capture clinical event information.** Include clinical effective timestamps, specimen identifiers, accession numbers, and encounter references where applicable to support event-level reconciliation.  
5. **Validate test terminology and units.** Where appropriate, use standardized terminology and units, including LOINC, SNOMED CT, and UCUM, as part of broader interoperability controls.  
6. **Develop an exception-management process.** Define how missing references, identity conflicts, rejected submissions, and unresolved records are reviewed, escalated, and documented.  
7. **Monitor trends over time.** Track acceptance, rejection, unresolved rates, and submission volumes by hospital and test category.  
8. **Interpret metrics with operational context.** Investigate interface changes, staffing, equipment, workflow differences, seasonality, and clinical urgency before drawing conclusions about hospital performance.

These recommendations describe potential future improvements. They were not implemented as part of this simulated project.

## **\#\#9. Limitations**

This project used a small simulated dataset and should be interpreted as a practical learning and analytical exercise rather than a validated production integration.

Important limitations include:

* The primary submission dataset contained only 12 hypothetical records from three hospitals.  
* The small sample size limits the reliability and generalizability of hospital-level and test-specific percentages.  
* The monthly historical data were supplied as a separate summary table and did not provide detailed hospital-level or test-level historical records.  
* Clinical effective timestamps and specimen-collection timestamps were not available.  
* Encounter, accession, and specimen identifiers were not available to confirm whether repeated Observation identifiers represented the same clinical event.  
* The dataset did not include an explicit predecessor-submission reference for corrections.  
* Complete source audit history was not available.  
* A shared Observation identifier with conflicting patient references could not be definitively reconciled using the available fields.  
* SQL classifications were designed for screening and investigation, not automatic production level clinical or patient identity decisions.  
* The project did not deploy a live FHIR server, production interface, or automated clinical workflow.

These limitations are important because data-quality screening must not be confused with definitive clinical interpretation or identity resolution.

## **\#\#10. Conclusion**

This project provided hands-on experience applying SQL to healthcare data-quality, reference-validation, and FHIR-related interoperability challenges.

The work progressed from basic hospital-level aggregation and historical performance analysis to relational reference validation, correction-predecessor screening, submission-history analysis, and consolidated identity-reconciliation exception reporting.

The findings demonstrated that SQL can help identify missing references, conflicting patient identifiers, potential correction relationships, and submission patterns that require further investigation.

The project also reinforced several important healthcare data-integrity principles:

* A repeated identifier does not automatically establish a duplicate.  
* A correction label does not independently prove a correction relationship.  
* Submission chronology is not clinical event chronology.  
* Validation status does not independently establish patient identity accuracy.  
* Historical information should remain traceable.  
* Data-quality metrics must be interpreted alongside operational and clinical context.

**The central lesson is that reliable healthcare data exchange requires more than matching identifiers or selecting the latest timestamp. It requires validation, traceability, careful identity reconciliation, and appropriate investigation of exceptions.**

Through this project, I strengthened my practical understanding of healthcare data quality, FHIR-related interoperability concepts, relational database structures, SQL analysis, and the role of data analysts in supporting reliable healthcare information exchange.

## **\#\#11. Skills Demonstrated**

**SQL and database analysis**

* SQLite  
* SELECT, WHERE, GROUP BY, ORDER BY  
* Conditional aggregation  
* CASE expressions  
* COUNT, SUM, MIN, MAX  
* NULLIF and NULL handling  
* INNER JOIN and LEFT JOIN  
* Anti-join exception detection  
* Common Table Expressions (CTEs)  
* Window functions: ROW\_NUMBER, COUNT OVER, FIRST\_VALUE  
* UNION ALL  
* Timestamp analysis using SQLite date functions

**Healthcare data analysis**

* Healthcare data-quality monitoring  
* FHIR-related interoperability concepts  
* Canonical Observation reference validation  
* Patient identity consistency checks  
* Duplicate-candidate screening  
* Correction-history analysis  
* Exception reporting  
* Historical trend interpretation  
* Clinical and operational context assessment

**Analytical approach**

* Distinguishing confirmed findings from potential exceptions  
* Preserving historical source information  
* Avoiding unsupported identity corrections  
* Interpreting rates alongside submission volumes  
* Documenting assumptions, limitations, and recommendations

---

## **\#\#Appendix A — Project Scope and Interpretation Notes**

This project was a simulated SQL-based healthcare data-quality analysis informed by FHIR concepts.

It did not implement a production FHIR API, FHIR server, Master Patient Index, or automated patient identity resolution system.

The terms *canonical Observation*, *patient reference*, and *correction relationship* describe the structures and analytical concepts used in this simulated relational workflow.

All findings and recommendations should be interpreted within the limitations of the supplied data.

