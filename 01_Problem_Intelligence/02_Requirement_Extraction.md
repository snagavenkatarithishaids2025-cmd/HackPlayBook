# Requirement Extraction

## 1. Purpose

Requirement extraction converts the problem statement into a collection of specific system requirements.

It defines what the proposed solution must do and the conditions under which it must operate.

## 2. Types of Requirements

### 2.1 Functional Requirements

Describe the functions and operations the system must perform.

Examples:
- Users can register and log in.
- Users can upload files.
- The system can analyse uploaded data.
- The system can generate predictions.
- Administrators can view reports.

### 2.2 Non-Functional Requirements

Describe the quality attributes and operational expectations of the system.

Examples:
- Performance
- Security
- Reliability
- Scalability
- Maintainability
- Accessibility
- Usability

### 2.3 Technical Requirements

Describe the technical conditions required for implementation.

Examples:
- Python backend.
- REST API communication.
- PostgreSQL database.
- Machine learning model integration.
- Cloud deployment.

Technical requirements should only be fixed when required by the problem statement or justified by engineering decisions.

### 2.4 Business and User Requirements

Describe the needs of stakeholders and intended users.

Examples:
- Reduce manual workload.
- Improve access to information.
- Provide understandable results.
- Support decision-making.

## 3. Requirement Extraction Process

### Step 1: Identify actions

Find verbs in the problem statement.

Examples:
- Analyse
- Predict
- Detect
- Monitor
- Recommend
- Automate
- Visualize

These verbs often indicate functional requirements.

### Step 2: Identify system entities

Identify important objects involved.

Examples:
- Users
- Records
- Transactions
- Images
- Sensors
- Reports
- Models

### Step 3: Identify interactions

Determine how users and system components interact.

### Step 4: Identify constraints

Extract technical, operational, legal and time-related restrictions.

### Step 5: Convert requirements into testable statements

Avoid vague requirements.

Instead of:

"The system should be fast."

Write:

"The dashboard should load its primary view within an agreed response-time target under the defined test conditions."

## 4. Requirement Prioritization

Use the MoSCoW method.

| Priority | Meaning |
|---|---|
| Must Have | Essential for a valid solution |
| Should Have | Important but not essential |
| Could Have | Useful additional functionality |
| Won't Have | Excluded from the current scope |

## 5. Requirement Traceability

Every important requirement should connect to its implementation and validation.

| ID | Requirement | Priority | Component | Validation |
|---|---|---|---|---|
| FR-01 | User can upload an image | Must | Frontend/API | Upload test |
| FR-02 | System classifies image | Must | ML service | Model test |
| FR-03 | Display prediction | Must | Frontend | UI test |
| NFR-01 | Protect uploaded data | Must | Security layer | Security test |
| NFR-02 | Provide understandable results | Should | Results module | Usability review |

## 6. User Stories

A user story describes a requirement from the user's perspective.

Format:

"As a [user], I want [functionality], so that [benefit]."

Example:

"As a farmer, I want to upload a crop image so that I can receive information that helps me investigate a possible disease."

## 7. Acceptance Criteria

Acceptance criteria define when a requirement can be considered complete.

Example:

Requirement: Image upload.

Acceptance criteria:
- Supported file formats are accepted.
- Unsupported formats are rejected.
- File-size limits are enforced.
- Upload errors are communicated.
- A successful upload produces a valid response.

## 8. Requirement Validation

Check:
- Is the requirement necessary?
- Is it understandable?
- Is it testable?
- Is it technically possible?
- Does it conflict with another requirement?
- Does it support the actual problem?
- Is its priority justified?

## 9. Requirement Extraction Template

```text
REQUIREMENT ID:

REQUIREMENT DESCRIPTION:

CATEGORY:

SOURCE:

PRIORITY:

DEPENDENCIES:

ASSUMPTIONS:

IMPLEMENTATION COMPONENT:

ACCEPTANCE CRITERIA:

VALIDATION METHOD:
```

## 10. Expected Output

A prioritized, traceable requirement specification that guides system architecture and development.