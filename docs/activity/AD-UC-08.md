# Activity Diagram: AD-UC-08 View resident’s condition

| Field | Value |
| --- | --- |
| AD ID | `AD-UC-08` |
| Use case | `UC-08 View resident's condition` |
| Feature | `F-04 Family Communication` |
| Primary actor | Residents’ Family |
| Lanes | Residents’ Family · Dien Hong system |
| Inputs (L3-L5) | Context Diagram (Residents’ Family ↔ Dien Hong system: current condition) · Use Case Diagram (UC-08, Residents’ Family) · W1 rows FR-04-01-FE, FR-04-01-BE “Verify family access to resident”, FR-04-02-FE, FR-04-02-BE “View resident’s condition” |
| Trigger | A family member signs in on their phone and sees the residents linked to their account (FR-04-01), then opens the condition of one of them (FR-04-02) |
| Preconditions | The family member is signed in and their account is linked to one or more residents when the account is created or edit (UC-11). A condition may or may not have been recorded for a resident (UC-05). |
| Success end state | The family member sees only the residents linked to their account, then the current condition of the one they select, or is told that no condition has been recorded yet for that resident. Nothing is changed. |
| Failure end state(s) | Access cannot be verified: no resident is listed on the home screen (FR-04-01). A condition request for a resident that is not linked is refused and returns no data; nothing about it is shown. |
| FRs covered | `FR-04-01`, `FR-04-02` |
| Business rules applied | BR-04, BR-12 |
| Version / status | v0.3 · Done |
| Author | Nguyen Tran Khanh Linh |

## 1. Diagram

Notation follows the DBIZ2 activity profile (`mermaid-activity-patterns.md`). Rendered with `swimlane-beta`, which needs Mermaid 11.16 or later.

```mermaid
swimlane-beta TB
  subgraph FAM["Residents' Family"]
    start@{ shape: sm-circ }
    a1("Select one of the residents listed on the home screen")
    a2("Read the current condition")
    a3("Read that no residents are linked to the account")
    a4("Read that no condition has been recorded yet")
    stop1@{ shape: fr-circ }
  end
  subgraph SYS["Dien Hong system"]
    s0("Verify the family member's access and read the residents linked to the account (FR-04-01)")
    d1{"Access verified?"}
    s2("Show only the linked residents on the home screen (FR-04-01)")
    s3("Show no resident on the home screen (FR-04-01)")
    s4("Verify again that the selected resident is linked to the account (FR-04-01, SR-001)")
    d3{"Link valid?"}
    s6("Refuse the request and return no data (FR-04-01)")
    d2{"Condition recorded?"}
    s5("Tell the family member that no condition has been recorded yet (FR-04-02)")
    o1["Resident Condition Record [Saved]"]
    s1("Display the current condition of the selected resident (FR-04-02)")
  end
  start --> s0 --> d1
  d1 -->|"[access not verified]"| s3 --> a3 --> stop1
  d1 -->|"[access verified]"| s2 --> a1 --> s4 --> d3
  d3 -->|"[link not valid]"| s6 --> stop1
  d3 -->|"[link valid]"| d2
  d2 -->|"[condition recorded]"| o1 --> s1 --> a2 --> stop1
  d2 -->|"[none recorded]"| s5 --> a4 --> stop1
```

Reading notes:

- The access check of FR-04-01 is done once, at sign-in. `s0`, `d1`, `s2` and `s3` trace to it: `s2` and `s3` are the two results of the check, and the guards copy its IF clause.
- The list on the home screen is the result of that check. A family member with no link sees no resident (`s3`, `a3`).
- Every condition request is checked again on the server (`s4`, `d3`, `s6`, SR-001 of S-F04-02). When the family member asks to see a resident's condition, the server checks the link again. The home screen list was checked when they signed in, but that check can go out of date: the link may have been removed by the admin while the family app was still open. Also, users can potentially change the Resident ID in the request sent from their device using special tools to see other residents' conditions, even if that resident does not appear on their screen. Therefore, the server must look up the link itself for each request, and if the link is not there, it returns no data. The family member sees nothing new in that case.
- No flow returns to an earlier node, so the diagram needs no merge node. Several flows end at `stop1`; this is allowed because a final node is not an action.
- The no-condition case stays inside FR-04-02 as an IF clause. `d2` and `s5` trace to it, and `a4` is the family member's side of `s5`.
- `o1` is read, not written. UC-05 writes the record in state `Saved`; this use case only reads it. "Current condition" is taken as the most recent record (BR-04), because FR-02-03 keeps every earlier one.
- One family account can link to several residents, so `a1` has the family member choose one from the list. The link itself is created in Set up accounts and is not drawn here.

## 2. Node trace

| Node | Kind | Text | Traces to |
| --- | --- | --- | --- |
| s0 | Action | Verify the family member's access and read the residents linked to the account | FR-04-01, BR-12 |
| d1 | Decision | Access verified? | FR-04-01 (IF clause), BR-12 |
| s2 | Action | Show only the linked residents on the home screen | FR-04-01 |
| s3 | Action | Show no resident on the home screen | FR-04-01 |
| s4 | Action | Verify again that the selected resident is linked to the account | FR-04-01, SR-001 (S-F04-02) |
| d3 | Decision | Link valid? | FR-04-01 (IF clause), BR-12 |
| s6 | Action | Refuse the request and return no data | FR-04-01 |
| d2 | Decision | Condition recorded? | FR-04-02 (IF clause) |
| s5 | Action | Tell the family member that no condition has been recorded yet | FR-04-02 |
| o1 | Object node | Resident Condition Record [Saved] | FR-04-02; state `Saved` agreed in AD-UC-05 |
| s1 | Action | Display the current condition of the selected resident | FR-04-02, BR-04 |

## 3. Branches and acceptance tests

The names and conditions below are examples. W1 does not list the allowed conditions.

| Branch | Given | When | Then |
| --- | --- | --- | --- |
| d1 [access verified], d3 [link valid], d2 [condition recorded] | the account of family member "Nguyễn Thị Lan" is linked to residents "Nguyễn Văn An" and "Lê Thị Hoa"; An's latest record at 14:00 says "Fever" | she signs in and then selects "Nguyễn Văn An" from the list | the home screen lists An and Hoa only; she sees "Fever" for An and nothing about Hoa |
| d1 [access verified] (several residents) | the same account, and Hoa's latest record says "Stable" | she selects "Lê Thị Hoa" | she sees "Stable" for Hoa only |
| d2 [condition recorded] (latest shown) | the resident has the 08:00 record "Stable" and the 14:00 record "Fever" | the linked family member selects the resident | the family member sees "Fever", the most recent record (BR-04) |
| d3 [link not valid] | the link between Lan's account and "Phạm Văn Bình" was removed while the app was open, and Bình is still on her screen | she selects Bình | the server refuses the request; no condition is shown and nothing about the refusal is shown |
| d1 [access not verified] | the account of family member "Nguyễn Thị Lan" has no linked resident (BR-12) | she signs in | the home screen lists no resident |
| d2 [none recorded] | resident "Nguyễn Văn An" was just created and no condition has been saved | the linked family member selects him | the family member is told that no condition has been recorded yet and no other condition is shown |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
| --- | --- | --- |
| Resident Condition Record | Saved (read) | Saved |

## 5. Screens touched

Filled in during Lesson 8, from the Screen List.

| Actor action | Screen ID |
| --- | --- |
| `s0`, `s2` Verify access and show the linked residents | S-F04-02 Resident condition (home list of the family member) |
| `a1` Select one of the residents listed | S-F04-02 Resident condition |
| `a2` Read the current condition | S-F04-02 Resident condition |
| `a3` Read that no residents are linked to the account | S-F04-02 Resident condition (open question 2 of S-F04-02) |
| `a4` Read that no condition has been recorded yet | S-F04-02 Resident condition (Empty state) |

## 6. Open questions

| # | Question | Blocking? | Default applied |
| --- | --- | --- | --- |
| 1 | [NEEDS CLARIFICATION: how can the system know if the family access is valid or not?] (nodes `s0`, `d1`) | No | Resolved: BR-12 and FR-04-01: access is valid when the resident is linked to the family account. The check runs at sign-in and gives the list of linked residents. |
| 2 | [NEEDS CLARIFICATION: what must the family see when no condition has been recorded for the selected resident yet? FR-04-02 only describes a resident with a condition.] Nodes d2, s5 | No | Resolved: FR-04-02 tells the family member that no condition has been recorded yet. |
| 3 | [NEEDS CLARIFICATION: what does the home screen show when the account has no linked residents?] (node `a3`) | No | Open. Default: an empty list with a short message. The wording is to be agreed. See S-F04-02 section 9. |

## 7. Verification log

| Check | Result | By | Date |
| --- | --- | --- | --- |
| Renders on mermaid.live | Pass on a local mermaid-cli render; recheck on mermaid.live |  |  |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass (`d1`: [access verified] / [access not verified]; `d2`: [condition recorded] / [none recorded]) |  |  |
| No action has two incoming flows (merge used instead) | Pass (only `stop1` has several incoming flows, and it is a final node) |  |  |
| Every fork has a matching join | N/A (no fork) |  |  |
| Every system action cites an FR | Pass for `s0`, `s1`, `s2` and `s3`. Both decisions cite an FR. |  |  |
| Every FR of this use case appears in the diagram | Pass (2 of 2: FR-04-01, FR-04-02) |  |  |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Pass (“Residents’ Family” from the Context Diagram and Use Case Diagram, “Dien Hong system” from the Context Diagram) |  |  |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Pass (SD-UC-08: same names, FR-04-01 and FR-04-02; its two alt fragments are d1 and d2 here) |  |  |
| AI critic prompt run, findings resolved or logged as open questions | Run on v0.3, resolved open questions |  |  |

## Notes for the integrator: changes needed in W1

An action that cannot be traced is a missing FR. These are the changes the UC-08 diagram needs in the function table.

| FR | Function | Change |
| --- | --- | --- |
| FR-04-01 | Verify family access and list linked residents | Answers open question #1: "WHEN a family member signs in, the system SHALL verify their access and list only the residents linked to their account. IF a request for a resident's condition is not linked to the account, THEN the system SHALL refuse it and return no data." (Done in W1) |
| FR-04-02 | View resident's condition | Answers open question #2: "WHEN a family member selects one of their linked residents, the system SHALL display the current condition of that resident. IF no condition has been recorded for that resident, THEN the system SHALL tell the family member that no condition has been recorded yet." |

---

Template source: DBIZ2 Lesson 7, VJCBI College - FTU. Notation: OMG UML 2.5.1, Clause 15.
