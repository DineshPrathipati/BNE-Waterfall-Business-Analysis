# Use Case Diagram and Specifications

## 1. Project Information

| Field | Details |
|---|---|
| Project | Business Networking Platform |
| Author | Dinesh Prathipati |
| Role | Business Analyst |
| Methodology | Waterfall |
| Version | 1.0 |

## 2. Actors

- Registered Member
- Platform Administrator

## 3. Use Case Diagram

```mermaid
flowchart LR
    M[Registered Member]
    A[Administrator]

    subgraph System[Business Networking Platform]
        UC1([Manage Profile])
        UC2([Submit Referral])
        UC3([Track Referral])
        UC4([Search Members])
        UC5([Filter Results])
        UC6([View Dashboard])
        UC7([View Notifications])
        UC8([Manage Member Access])
    end

    M --- UC1
    M --- UC2
    M --- UC3
    M --- UC4
    M --- UC5
    M --- UC6
    M --- UC7
    A --- UC8
```

## 4. Use Case Summary

| ID | Use Case | Actor | FRD Reference |
|---|---|---|---|
| UC-001 | Manage Profile | Member | FR-001 |
| UC-002 | Submit Referral | Member | FR-002 |
| UC-003 | Track Referral | Member | FR-003 |
| UC-004 | Search Members | Member | FR-004 |
| UC-005 | Filter Results | Member | FR-005 |
| UC-006 | View Dashboard | Member | FR-006 |
| UC-007 | View Notifications | Member | FR-007 |

## 5. Detailed Use Case Specifications

### UC-001: Manage Profile

- Actor: Registered Member
- Precondition: Member is authenticated.
- Trigger: Member selects Edit Profile.

Main Flow:
1. Member opens the profile.
2. Member selects Edit Profile.
3. Member updates permitted details.
4. System validates the information.
5. System saves the changes.

Alternative Flow:
- Invalid input displays a validation message.

Postcondition:
- Member profile is successfully updated.

### UC-002: Submit Referral

- Actor: Registered Member
- Precondition: Member is authenticated.
- Trigger: Member selects Submit Referral.

Main Flow:
1. Member opens the referral form.
2. Member selects the recipient.
3. Member enters referral details.
4. System validates the information.
5. System generates a unique referral ID.
6. System displays confirmation.

Alternative Flow:
- Missing mandatory details prevent submission.

Postcondition:
- Referral is successfully recorded.

### UC-003: Track Referral

- Actor: Registered Member
- Precondition: An authorized referral exists.

Main Flow:
1. Member opens the referral section.
2. Member selects a referral.
3. System retrieves referral information.
4. System displays the current status.

Alternative Flow:
- Unauthorized access is denied.

Postcondition:
- Referral status is displayed.

### UC-004: Search Members

- Actor: Registered Member

Main Flow:
1. Member opens the search section.
2. Member enters a keyword or category.
3. System retrieves matching profiles.
4. System displays relevant results.

Alternative Flow:
- No matching results displays a message.

### UC-005: Filter Results

- Actor: Registered Member

Main Flow:
1. Member selects search filters.
2. System applies selected criteria.
3. System displays filtered results.

### UC-006: View Dashboard

- Actor: Registered Member

Main Flow:
1. Member opens the dashboard.
2. System retrieves authorized activities.
3. System displays referral summaries,
   recent activities and notifications.

### UC-007: View Notifications

- Actor: Registered Member

Main Flow:
1. Member opens notifications.
2. System displays relevant messages.
3. Member selects a notification.
4. Member marks the notification as read.

## 6. Disclaimer

This is an illustrative Business Analysis training
case study. The diagram and specifications represent
proposed functionality, not a deployed system.
