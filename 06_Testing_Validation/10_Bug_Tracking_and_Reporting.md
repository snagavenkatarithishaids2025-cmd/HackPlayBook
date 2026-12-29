# Bug Tracking and Reporting

## 1. What Is Bug Tracking?

Bug tracking is the process of recording, organising, assigning and monitoring software defects until they are resolved.

It helps development teams avoid losing important issues.

## 2. What Should a Bug Report Contain?

A useful bug report includes:

1. Bug ID.
2. Bug title.
3. Description.
4. Environment.
5. Steps to reproduce.
6. Expected result.
7. Actual result.
8. Severity.
9. Priority.
10. Evidence, where available.
11. Current status.

## 3. Example Bug Report

**Bug ID:** BUG001

**Title:** Login button does not respond.

**Description:** Clicking the login button does not submit the form.

**Environment:** Chrome browser, local development.

**Steps:**
1. Open the login page.
2. Enter valid credentials.
3. Click Login.

**Expected Result:** User should be logged in.

**Actual Result:** No visible response.

**Severity:** Medium.

**Priority:** High.

**Status:** Open.

## 4. Severity vs Priority

### Severity

Describes the technical impact of the defect.

### Priority

Describes how urgently the defect should be addressed.

Example:

A minor visual issue on the landing page may have low severity and low priority.

A failure in the main registration workflow may have high severity and high priority.

## 5. Common Bug Statuses

```text
New
 |
 v
Assigned
 |
 v
In Progress
 |
 v
Fixed
 |
 v
Retested
 |
 v
Closed
```

If the defect still exists after retesting, it may be reopened.

## 6. Bug Tracking Tools

- GitHub Issues
- Jira
- Linear
- Trello
- Azure DevOps

## 7. Using AI for Bug Reporting

AI can help:
- Summarise error logs.
- Convert rough observations into structured bug reports.
- Suggest possible root causes.
- Identify duplicate issues.
- Suggest regression test cases.

However, verify the actual behaviour before recording a confirmed defect.

## 8. Bug Report Quality

A good bug report should be:
- Clear.
- Reproducible.
- Specific.
- Evidence-based.
- Easy to understand.

## 9. Core Principle

A bug that is not clearly documented is harder to investigate, reproduce and resolve.