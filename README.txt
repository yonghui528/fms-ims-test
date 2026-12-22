FMS-IMS v2.1 — Recurring Findings Issue Type Matching

Base: v2.1 Recurring Findings Tracking.

Changes:
- Added an explicit Issue Type / Problem field to each finding observation.
- Kept Detailed Remark / Observation as a separate field.
- Saves Issue Type with each finding.
- Recurring matching now includes Outlet + Division + Category + Inspection Item + Location + Issue Type.
- Existing records without Issue Type use their existing description/remark as a compatibility fallback.
- Same category but different issue type will not be grouped as the same recurring case.
- Same issue type but different location will not be grouped as the same case.

No scoring, severity deductions, audit workflow, report history, or other modules changed.
No v2.1.1 or v2.2+ features are included.
