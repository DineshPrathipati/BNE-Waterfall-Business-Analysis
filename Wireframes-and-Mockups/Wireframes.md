# Wireframes and UI Mockups

## 1. Project Information

| Field | Details |
|---|---|
| Project | Business Networking Platform |
| Author | Dinesh Prathipati |
| Role | Business Analyst |
| Methodology | Waterfall |
| Version | 1.0 |
| Status | Conceptual Design |

## 2. Design Objectives

- Simplify member navigation.
- Improve accessibility of business information.
- Provide clear referral tracking.
- Improve member search experience.
- Maintain consistent screen layouts.

## 3. Screen Specifications

| Screen ID | Screen Name | FRD Reference |
|---|---|---|
| UI-001 | Member Profile | FR-001 |
| UI-002 | Submit Referral | FR-002 |
| UI-003 | Referral Tracking | FR-003 |
| UI-004 | Member Search | FR-004, FR-005 |
| UI-005 | Member Dashboard | FR-006 |
| UI-006 | Notifications | FR-007 |

## 4. Low-Fidelity Wireframes

### UI-001: Member Profile

```text
+----------------------------------+
|         MEMBER PROFILE           |
+----------------------------------+
| Profile Photo                    |
| Name:       [____________]       |
| Business:   [____________]       |
| Category:   [____________]       |
| Location:   [____________]       |
| Contact:    [____________]       |
|                                  |
|      [Cancel]    [Save]          |
+----------------------------------+
```

### UI-002: Submit Referral

```text
+----------------------------------+
|         SUBMIT REFERRAL          |
+----------------------------------+
| Recipient:   [Select Member]     |
| Subject:     [____________]      |
| Description: [____________]      |
|              [____________]      |
|                                  |
|     [Cancel]    [Submit]         |
+----------------------------------+
```

### UI-003: Referral Tracking

```text
+----------------------------------+
|         REFERRAL TRACKING        |
+----------------------------------+
| Search Referral [__________]     |
|                                  |
| ID       Recipient      Status   |
| REF001   Member A       Pending  |
| REF002   Member B       Accepted |
| REF003   Member C       Closed   |
|                                  |
|          [View Details]          |
+----------------------------------+
```

### UI-004: Member Search

```text
+----------------------------------+
|          MEMBER SEARCH           |
+----------------------------------+
| Search:   [____________]         |
| Category: [Select]               |
| Location: [Select]               |
| Service:  [Select]               |
|       [Search] [Clear]           |
+----------------------------------+
| Member A       [View Profile]    |
| Member B       [View Profile]    |
| Member C       [View Profile]    |
+----------------------------------+
```

### UI-005: Member Dashboard

```text
+----------------------------------+
|          MEMBER DASHBOARD        |
+----------------------------------+
| Welcome, Member                  |
|                                  |
| [Total Referrals] [Pending]      |
| [Accepted]        [Closed]       |
|                                  |
| Recent Activities                |
| - Referral received              |
| - Profile updated                |
|                                  |
| Recent Notifications             |
+----------------------------------+
| Home | Search | Referrals | Me   |
+----------------------------------+
```

### UI-006: Notifications

```text
+----------------------------------+
|          NOTIFICATIONS           |
+----------------------------------+
| New referral received            |
| [View Details] [Mark as Read]    |
|----------------------------------|
| Upcoming networking event        |
| [View Details] [Mark as Read]    |
|----------------------------------|
| Referral status updated          |
| [View Details] [Mark as Read]    |
+----------------------------------+
```

## 5. Navigation Flow

```mermaid
flowchart TD
    A[Member Dashboard]
    A --> B[Member Profile]
    A --> C[Member Search]
    A --> D[Referral Management]
    A --> E[Notifications]
    C --> F[View Member Profile]
    D --> G[Submit Referral]
    D --> H[Track Referral]
```

## 6. UI Validation Requirements

- Validate mandatory input fields.
- Display appropriate error messages.
- Provide confirmation after successful actions.
- Maintain consistent navigation.
- Restrict unauthorized access.
- Display clear referral status information.

## 7. Design Tools

- Figma
- Balsamiq

## 8. Disclaimer

These are illustrative low-fidelity wireframes
prepared for a Business Analysis training portfolio.

Sample data and screen layouts are conceptual.
No production implementation is claimed.
