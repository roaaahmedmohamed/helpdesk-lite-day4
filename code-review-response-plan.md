# Code Review Response Plan

## Reviewer Comment 1 (Question)

**Comment**

Why did you move the SLA calculation into a separate service?

**Response**

The SLA calculation may be reused by multiple workflows in the future. Separating it into its own service improves code reusability, maintainability, and makes unit testing easier.

---

## Reviewer Comment 2 (Suggestion)

**Comment**

Consider adding a test case for tickets that are already escalated.

**Response**

Thank you for the suggestion. I added an additional test to ensure tickets that are already escalated are skipped and not processed again.

---

## Reviewer Comment 3 (Required Change)

**Comment**

Please avoid using hardcoded SLA timeout values.

**Response**

The implementation has been updated to read SLA timeout values from the configuration file instead of hardcoded values. The related tests were also updated.
