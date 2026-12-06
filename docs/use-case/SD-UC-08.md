# Sequence Diagram: SD-UC-08 View resident's condition

| Field | Value |
|---|---|
| Use case | UC-08 View resident's condition |
| Version | v3 |
| FRs | FR-04-01, FR-04-02 |

Analysis level: how the parts of the Dien Hong System talk to each other when a family member views the current condition of one of their linked residents. The lifelines are the elements of the physical design. The family member's choice of resident is shown in the activity diagram AD-UC-08, not here.

```mermaid
sequenceDiagram
  actor FAM as Residents' Family
  participant W as Web App
  participant API as API Server
  participant DB as Database

  FAM->>W: Open the app, home screen Resident condition (S-F04-02)
  W->>API: getLinkedResidents()
  API->>API: Check session token and role permission
  API->>DB: Read the residents linked to the account of the session (FR-04-01)
  DB-->>API: Linked residents (at least one, FR-06-04)
  API-->>W: Linked residents only (FR-04-01)
  W-->>FAM: Show only the linked residents on the home screen

  FAM->>W: Select one of the listed residents (S-F04-02)
  W->>API: getResidentCondition(residentId)
  API->>API: Check session token and role permission
  API->>DB: Check the link between the account of the session and the selected resident (FR-04-01, SR-001)
  DB-->>API: Link found or not found

  alt Link valid
    API->>DB: Read the most recent Resident Condition Record of the resident (FR-04-02, BR-04)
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
    W->>API: getLinkedResidents()
    API-->>W: Linked residents only (FR-04-01)
    W-->>FAM: Reload the home screen and show the first linked resident, no message (SR-007)
  end
```

The two decisions of AD-UC-08 are the alt fragments. The outer one is d3 "Link valid?" (FR-04-01, SR-001), checked on every condition request. The inner one is d2 "Condition recorded?" (FR-04-02). The account is always taken from the session token, never from the request, and the session and role check runs on every request (ADR-003). The list of linked residents is never empty, because a family account always has at least one linked resident (FR-06-04), so it needs no fragment. Choosing one of the listed residents is the family member's choice (a1 in AD-UC-08), so it is a message and not a fragment. The use case only reads: the API Server takes the latest record and changes nothing (earlier records are kept by FR-02-03).

## Change log

| Version | Change | Why |
|---|---|---|
| v2 | Three alt fragments: access verified at sign-in, link valid, condition recorded | First version with the second link check |
| v3 | Removed the outer fragment "Access verified"; `getLinkedResidents()` takes no parameter; added the session check before `getResidentCondition`; after a refused request the Web App reloads the linked residents (SR-007); BR-02-02 corrected to BR-04 | Matches AD-UC-08 v0.4: a family account always has a linked resident (FR-06-04), and the account must come from the session, not from the request |
