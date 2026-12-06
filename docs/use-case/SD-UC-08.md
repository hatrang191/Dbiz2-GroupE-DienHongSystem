# Sequence Diagram: SD-UC-08 View resident's condition

| Field | Value |
|---|---|
| Use case | UC-08 View resident's condition |
| Version | v2 |
| FRs | FR-04-01, FR-04-02 |

Analysis level: how the parts of the Dien Hong System talk to each other when a family member views the current condition of one of their linked residents. The lifelines are the elements of the physical design. The family member's choice of resident is shown in the activity diagram AD-UC-08, not here.

```mermaid
sequenceDiagram
  actor FAM as Residents' Family
  participant W as Web App
  participant API as API Server
  participant DB as Database

  FAM->>W: Sign in and open the home screen (S-F04-02)
  W->>API: getLinkedResidents(accountId)
  API->>API: Check session token and role permission
  API->>DB: Read the residents linked to the family account (FR-04-01)
  DB-->>API: Linked residents or none

  alt Access verified
    API-->>W: Linked residents only (FR-04-01)
    W-->>FAM: Show only the linked residents on the home screen
    FAM->>W: Select one of the listed residents on Resident condition (S-F04-02)
    W->>API: getResidentCondition(residentId)
    API->>DB: Check the link between the family account and the selected resident (FR-04-01, SR-001)
    DB-->>API: Link found or not found

    alt Link valid
      API->>DB: Read the most recent Resident Condition Record of the resident (FR-04-02, BR-02-02)
      DB-->>API: Latest record or none

      alt Condition recorded
        API-->>W: Current condition (FR-04-02)
        W-->>FAM: Show the current condition of the selected resident
      else None recorded
        API-->>W: No condition recorded yet (FR-04-02)
        W-->>FAM: Tell the family member that no condition has been recorded yet
      end
    else Link not valid
      API-->>W: Refused, no data (FR-04-01)
      W-->>FAM: Nothing about the condition is shown
    end
  else Access not verified
    API-->>W: No linked residents (FR-04-01)
    W-->>FAM: Show no resident on the home screen
  end
```

The three decisions of AD-UC-08 are the alt fragments. The outer fragment is d1 "Access verified?" (FR-04-01), checked at sign-in. The middle one is d3 "Link valid?" (FR-04-01, SR-001), checked again on every condition request. The inner one is d2 "Condition recorded?" (FR-04-02). Choosing one of the listed residents is the family member's choice (a1 in AD-UC-08), so it is a message and not a fragment. The use case only reads: the API Server takes the latest record and changes nothing (earlier records are kept by FR-02-03).
