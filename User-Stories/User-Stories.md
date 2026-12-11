# User Stories and Acceptance Criteria

## 1. Project Information

| Field | Details |
|---|---|
| Project | Business Networking Platform |
| Author | Dinesh Prathipati |
| Role | Business Analyst |
| Methodology | Waterfall |
| Documentation Tool | Jira |
| Version | 1.0 |

## 2. User Story Format

As a [user],
I want [functionality],
So that [business benefit].

## 3. User Story Summary

| ID | User Story | Priority | FRD Reference |
|---|---|---|---|
| US-001 | Manage Profile | High | FR-001 |
| US-002 | Submit Referral | High | FR-002 |
| US-003 | Track Referral | High | FR-003 |
| US-004 | Search Members | High | FR-004 |
| US-005 | Filter Results | High | FR-005 |
| US-006 | View Dashboard | High | FR-006 |
| US-007 | Manage Notifications | Medium | FR-007 |

## 4. Detailed User Stories

### US-001: Manage Member Profile

**User Story**

As a registered member,
I want to update my business profile,
So that other members can access accurate information.

**Acceptance Criteria**

- Given that a member is logged in,
  when valid profile details are submitted,
  then the system saves the updated profile.
- Mandatory fields must be validated.
- A confirmation message must be displayed.

### US-002: Submit Business Referral

**User Story**

As a registered member,
I want to submit business referrals,
So that I can share business opportunities.

**Acceptance Criteria**

- Given that all mandatory details are entered,
  when the member submits a referral,
  then the system generates a unique referral ID.
- Missing mandatory information prevents submission.
- A successful submission message is displayed.

### US-003: Track Referral Status

**User Story**

As a registered member,
I want to track my referrals,
So that I can monitor their progress.

**Acceptance Criteria**

- Given that an authorized referral exists,
  when the member selects the referral,
  then its current status is displayed.
- Unauthorized referrals must not be accessible.

### US-004: Search Members

**User Story**

As a registered member,
I want to search for business professionals,
So that I can identify relevant networking opportunities.

**Acceptance Criteria**

- Given a valid search keyword or category,
  when the member performs a search,
  then matching profiles are displayed.
- A suitable message appears if no results exist.

### US-005: Filter Search Results

**User Story**

As a registered member,
I want to filter search results,
So that I can find relevant business contacts.

**Acceptance Criteria**

- Members can filter by category, location or service.
- Results must match the selected filters.
- Members can clear applied filters.

### US-006: View Member Dashboard

**User Story**

As a registered member,
I want to access a centralized dashboard,
So that I can monitor my networking activities.

**Acceptance Criteria**

- Referral summaries are displayed.
- Recent activities are accessible.
- Relevant notifications are visible.
- Only authorized information is displayed.

### US-007: Manage Notifications

**User Story**

As a registered member,
I want to receive relevant notifications,
So that I can stay informed about business activities.

**Acceptance Criteria**

- Notifications are generated for relevant events.
- Members can view notification details.
- Members can mark notifications as read.

## 5. Requirements Traceability Matrix

| BRD ID | FRD ID | Use Case ID | User Story ID |
|---|---|---|---|
| BR-001 | FR-001 | UC-001 | US-001 |
| BR-002 | FR-002 | UC-002 | US-002 |
| BR-002 | FR-003 | UC-003 | US-003 |
| BR-003 | FR-004 | UC-004 | US-004 |
| BR-003 | FR-005 | UC-005 | US-005 |
| BR-004 | FR-006 | UC-006 | US-006 |
| BR-005 | FR-007 | UC-007 | US-007 |

## 6. Disclaimer

This document is an illustrative Business Analysis
training case study. User stories supplement the
Waterfall requirements documentation.

Acceptance criteria are proposed and have not
been validated against a production system.
