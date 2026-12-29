# Problem Statement Analysis

## 1. Purpose

A hackathon problem statement describes a challenge that participants must address through a proposed solution.

However, problem statements may contain technical terminology, broad objectives, hidden constraints and incomplete information.

The purpose of problem statement analysis is to understand the actual challenge before selecting technologies or designing a solution.

## 2. Information Extraction

Every problem statement should be analysed using the following dimensions.

### 2.1 Problem

What is the central issue?

Identify the specific difficulty, inefficiency, limitation or unmet need.

### 2.2 Target Users

Who experiences the problem?

Examples:
- Students
- Healthcare professionals
- Farmers
- Business owners
- Government departments
- General consumers

### 2.3 Current Situation

How is the problem currently handled?

Identify existing workflows, manual processes and available technologies.

### 2.4 Desired Outcome

What improvement should the proposed solution achieve?

Examples:
- Reduce processing time.
- Improve prediction accuracy.
- Increase accessibility.
- Automate repetitive work.
- Improve decision-making.

### 2.5 Constraints

Identify restrictions involving:
- Time
- Budget
- Available datasets
- Hardware
- Technology
- Privacy
- Regulations
- Internet connectivity

## 3. Problem Statement Breakdown

Use this structure:

| Component | Question |
|---|---|
| Background | What is happening? |
| Problem | What is going wrong? |
| Users | Who is affected? |
| Cause | Why does the problem occur? |
| Impact | What consequences does it create? |
| Objective | What should improve? |
| Constraints | What limitations exist? |
| Deliverables | What must be demonstrated? |

## 4. Identify Explicit and Implicit Requirements

### Explicit requirements

Requirements directly mentioned in the statement.

Example:

"The system must provide real-time monitoring."

Explicit requirement: Real-time monitoring must be supported.

### Implicit requirements

Requirements that are not directly mentioned but are necessary for a working solution.

Example:

If the system provides real-time monitoring, it may also require:
- Data ingestion.
- Timestamp handling.
- Data validation.
- Continuous updates.
- Error handling.

Implicit requirements must be labelled as assumptions until validated.

## 5. Identify Ambiguities

Look for unclear expressions such as:

- Real-time
- Intelligent
- Scalable
- Secure
- Automated
- User-friendly
- Accurate

Convert each ambiguous expression into a measurable or testable definition.

For example:

"Real-time" could mean an update within five seconds, but the actual acceptable delay must be confirmed.

## 6. Problem Statement Quality Assessment

Evaluate the statement using:

| Criterion | Evaluation |
|---|---|
| Clarity | Is the problem understandable? |
| Specificity | Is the challenge clearly defined? |
| User identification | Are affected users known? |
| Measurability | Can improvement be measured? |
| Feasibility | Can a prototype be developed? |
| Relevance | Does it address a meaningful need? |

Rate each criterion from 1 to 5.

A low score indicates areas requiring additional research or clarification.

## 7. Problem Statement Analysis Template

```text
PROBLEM TITLE:

PROBLEM DESCRIPTION:

TARGET USERS:

CURRENT SITUATION:

CORE PROBLEM:

ROOT CAUSES:

IMPACT:

DESIRED OUTCOME:

EXPLICIT REQUIREMENTS:

IMPLICIT REQUIREMENTS:

CONSTRAINTS:

ASSUMPTIONS:

UNCLEAR POINTS:

EXPECTED DELIVERABLES:

SUCCESS CRITERIA:
```

## 8. Example

Problem:

"Develop a system to help farmers identify crop diseases."

Analysis:

- Users: Farmers and agricultural experts.
- Problem: Crop diseases may not be identified early.
- Objective: Support faster disease identification.
- Possible solution: Image-based disease classification.
- Requirements: Image upload, classification and result display.
- Constraints: Dataset quality, image variation and model accuracy.
- Success criteria: Reliable classification on previously unseen images.

## 9. Common Mistakes

- Reading only the title.
- Assuming the solution before understanding the problem.
- Ignoring constraints.
- Confusing proposed features with actual requirements.
- Treating assumptions as confirmed facts.
- Ignoring the target users.

## 10. Expected Output

A structured and unambiguous understanding of the problem that can be used for requirement extraction.