# Activity Diagram: AD-UC-08 View resident’s condition

| Field | Value |
| --- | --- |
| AD ID | `AD-UC-08` |
| Use case | `UC-08 View resident's condition` |
| Feature | `F-04 Family Communication` |
| Primary actor | Residents’ Family |
| Lanes | Residents’ Family · Dien Hong system |
| Inputs (L3-L5) | Context Diagram (Residents’ Family ↔ Dien Hong system: current condition) · Use Case Diagram (UC-08, Residents’ Family) · W1 rows FR-04-01-FE, FR-04-01-BE “Verify family access and list linked residents”, FR-04-02-FE, FR-04-02-BE “View resident’s condition” · FR-06-04 (a family account has at least one linked resident) |
| Trigger | A family member opens the app (the home screen S-F04-02) |
| Preconditions | The family member is signed in with an Active Residents' Family account; the session and role are checked on every request (ADR-003, BR-13). The account is linked to at least one resident: the Admin cannot save a family account without a linked resident, on create or on edit (FR-06-04, FR-06-05). A condition may or may not have been recorded for a resident (UC-05). |
| Success end state | The family member sees only the residents linked to their account, then the current condition of the one they select, or is told that no condition has been recorded yet for that resident. Nothing is changed. |
| Failure end state(s) | A condition request for a resident that is not linked to the account is refused and returns no data; the home screen reloads as on opening. No message is shown. |
| FRs covered | `FR-04-01`, `FR-04-02` |
| Business rules applied | BR-04, BR-12 |
| Version / status | v0.4 · Done |
| Author | Nguyen Tran Khanh Linh |

## 1. Diagram

Notation follows the DBIZ2 activity profile (`mermaid-activity-patterns.md`). Rendered with `swimlane-beta`, which needs Mermaid 11.16 or later.

```mermaid
swimlane-beta TB
  subgraph FAM["Residents' Family"]
    start@{ shape: sm-circ }
    a1("Select one of the residents listed on the home screen")
    a2("Read the current condition")
    a4("Read that no condition has been recorded yet")
    stop1@{ shape: fr-circ }
  end
  subgraph SYS["Dien Hong system"]
    s0("Read the residents linked to the account and show only them on the home screen (FR-04-01)")
    s4("Check that the selected resident is still linked to the account (FR-04-01)")
    d3{"Link valid?"}
    s6("Refuse the request and return no data (FR-04-01)")
    d2{"Condition recorded?"}
    o1["Resident Condition Record [Saved]"]
    s1("Display the current condition of the selected resident (FR-04-02)")
    s5("Tell the family member that no condition has been recorded yet (FR-04-02)")
  end
  start --> s0 --> a1 --> s4 --> d3
  d3 -->|"[link not valid]"| s6 --> stop1
  d3 -->|"[link valid]"| d2
  d2 -->|"[condition recorded]"| o1 --> s1 --> a2 --> stop1
  d2 -->|"[none recorded]"| s5 --> a4 --> stop1
```

Reading notes:

- `s0` shows only the residents linked to the signed-in account. The list is never empty, because a family account always has at least one linked resident (FR-06-04). The session and role check (ADR-003) runs on every request and is not drawn, as in the other activity diagrams.
- Each time the family member asks for a resident's condition, the server checks the link again (`s4`, `d3`, SR-001 of S-F04-02). Someone could change the resident ID in the request sent from their device to see a resident who is not linked to them. If the link is not there, the server returns no data (`s6`); the screen then reloads as on opening (SR-007 of S-F04-02).
- No flow returns to an earlier node, so the diagram needs no merge node. Several flows end at `stop1`; this is allowed because a final node is not an action.
- The no-condition case stays inside FR-04-02 as an IF clause. `d2` and `s5` trace to it, and `a4` is the family member's side of `s5`.
- `o1` is read, not written. UC-05 writes the record in state `Saved`; this use case only reads it. "Current condition" is the most recent record (BR-04), because FR-02-03 keeps every earlier one.
- One family account can link to several residents, so `a1` has the family member choose one from the list. The link itself is created in Set up accounts (UC-11) and is not drawn here.

## 2. Node trace

| Node | Kind | Text | Traces to |
| --- | --- | --- | --- |
| s0 | Action | Read the residents linked to the account and show only them on the home screen | FR-04-01, BR-12 |
| a1 | Action (actor) | Select one of the residents listed on the home screen | FR-04-02 |
| s4 | Action | Check that the selected resident is still linked to the account | FR-04-01, BR-12, SR-001 (S-F04-02) |
| d3 | Decision | Link valid? | FR-04-01 (IF clause), BR-12 |
| s6 | Action | Refuse the request and return no data | FR-04-01 |
| d2 | Decision | Condition recorded? | FR-04-02 (IF clause) |
| o1 | Object node | Resident Condition Record [Saved] | FR-04-02; state `Saved` agreed in AD-UC-05 |
| s1 | Action | Display the current condition of the selected resident | FR-04-02, BR-04 |
| a2 | Action (actor) | Read the current condition | FR-04-02 |
| s5 | Action | Tell the family member that no condition has been recorded yet | FR-04-02 |
| a4 | Action (actor) | Read that no condition has been recorded yet | FR-04-02 |

## 3. Branches and acceptance tests

The names and conditions below are examples. W1 does not list the allowed conditions.

| Branch | Given | When | Then |
| --- | --- | --- | --- |
| `s0` (only linked residents) | the account of family member "Nguyễn Thị Lan" is linked to residents "Nguyễn Văn An" and "Lê Thị Hoa"; other residents exist | she opens the app | the home screen lists An and Hoa only |
| d3 [link valid], d2 [condition recorded] | the same account; An's latest record at 14:00 says "Fever" | she selects "Nguyễn Văn An" | she sees "Fever" for An and nothing about Hoa |
| d3 [link valid], d2 [condition recorded] (several residents) | the same account, and Hoa's latest record says "Stable" | she selects "Lê Thị Hoa" | she sees "Stable" for Hoa only |
| d2 [condition recorded] (latest shown) | the resident has the 08:00 record "Stable" and the 14:00 record "Fever" | the linked family member selects the resident | the family member sees "Fever", the most recent record (BR-04) |
| d2 [none recorded] | resident "Nguyễn Văn An" was just created and no condition has been saved | the linked family member selects him | the family member is told that no condition has been recorded yet and no other condition is shown |
| d3 [link not valid] | Lan's account is linked to "Nguyễn Văn An" only; "Trần Văn Cường" is another resident | a request for Cường's condition is sent from her account | the server refuses the request and returns no data; no condition of Cường is shown, and the home screen reloads and shows An |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
| --- | --- | --- |
| Resident Condition Record | Saved (read) | Saved |

## 5. Screens touched

From the Screen List.

| Actor action | Screen ID |
| --- | --- |
| `s0` Show only the linked residents | S-F04-02 Resident condition (home of the family member; Loading, then Default or Empty) |
| `a1` Select one of the residents listed | S-F04-02 Resident condition (resident chips) |
| `a2` Read the current condition | S-F04-02 Resident condition (Default state) |
| `a4` Read that no condition has been recorded yet | S-F04-02 Resident condition (Empty state) |
| `s6` Refuse the request | S-F04-02 Resident condition reloads as on opening; no message (SR-001, SR-007) |

## 6. Open questions

| # | Question | Blocking? | Default applied |
| --- | --- | --- | --- |
| 1 | [NEEDS CLARIFICATION: how can the system know if the family access is valid or not?] | No | Resolved: access to a resident is valid when the resident is linked to the family account (BR-12). The list in `s0` shows only linked residents, and `s4` checks the link again on every condition request. Session and role are checked on every request (ADR-003). |
| 2 | [NEEDS CLARIFICATION: what must the family see when no condition has been recorded for the selected resident yet? FR-04-02 only describes a resident with a condition.] (`d2`, `s5`) | No | Resolved: FR-04-02 tells the family member that no condition has been recorded yet (Empty state of S-F04-02). |
| 3 | [NEEDS CLARIFICATION: what does the home screen show when the account has no linked residents?] | No | Resolved: this cannot happen. A family account cannot be saved without at least one linked resident, on create or on edit (FR-06-04, S-F06-02 SR-003, AD-UC-11 Q6). |
| 4 | [NEEDS CLARIFICATION: if a later release lets the nursing home remove or discharge a resident, what happens to a family account whose only link is that resident?] | No | Open, not in Release 1 (no function removes a resident). Proposed: deactivate that family account, so the rule of question 3 still holds. |

## 7. Verification log

| Check | Result | By | Date |
| --- | --- | --- | --- |
| Renders on mermaid.live | To recheck on v0.4 (local mermaid-cli render needs Mermaid 11.16 or later for `swimlane-beta`) |  |  |
| Every decision has guards on all outgoing flows, no overlap, no gap | Pass (`d3`: [link valid] / [link not valid]; `d2`: [condition recorded] / [none recorded]) |  |  |
| No action has two incoming flows (merge used instead) | Pass (only `stop1` has several incoming flows, and it is a final node) |  |  |
| Every fork has a matching join | N/A (no fork) |  |  |
| Every system action cites an FR | Pass (`s0`, `s4`, `s6`: FR-04-01; `s1`, `s5`: FR-04-02). Both decisions cite an FR. |  |  |
| Every FR of this use case appears in the diagram | Pass (2 of 2: FR-04-01, FR-04-02) |  |  |
| Lane names match the Context Diagram and the use case actors; no Web App, API or database lanes | Pass (“Residents’ Family” from the Context Diagram and Use Case Diagram, “Dien Hong system” from the Context Diagram) |  |  |
| Related sequence diagram uses the same names and FR IDs; its alt fragments appear here as decisions | Pass (SD-UC-08 v3: same names, FR-04-01 and FR-04-02; its two alt fragments are `d3` and `d2` here) |  |  |
| AI critic prompt run, findings resolved or logged as open questions | To rerun on v0.4 |  |  |

## Change log

| Version | Change | Why |
| --- | --- | --- |
| v0.3 | Added the second link check on every condition request (`s4`, `d3`, `s6`) | The list on the home screen can go out of date, and a request can be changed on the device |
| v0.4 | Removed the decision "Access verified?" (`d1`) with `s2`, `s3` and `a3`; `s0` now reads and shows the linked residents; after a refused request the screen reloads (SR-007 of S-F04-02); closed Q3; added Q4; rewrote the acceptance tests | A family account always has a linked resident (FR-06-04), so the list cannot be empty; the session and role check belongs to ADR-003 and is not drawn in any other activity diagram |

## Notes for the integrator: changes needed in other files

An action that cannot be traced is a missing FR. These are the changes v0.4 needs elsewhere.

| File | Item | Change |
| --- | --- | --- |
| W1 | FR-04-01 | Keep the name. New text: "WHEN a family member opens the home screen, the system SHALL list only the residents linked to their account. IF a request for a resident's condition is not linked to the account, THEN the system SHALL refuse it and return no data." |
| W1 | FR-04-01-BE | "Read the linked residents of the session's account; check the family-to-resident link on every condition request" |
| S-F04-02 | Section 6, section 9 | Add SR-007 ("If a condition request is refused, the screen returns no data and reloads as on opening: it lists the linked residents again and shows the first one. No message is shown."). Close Q2 as in Q3 above. No state changes. |
| Screen List | Activity-to-screen table | `s0, s2` becomes `s0`; the no-condition row cites `s5`, not `s3`. |
| Activity index | UC-08 row | Rules: BR-12 for the link check (not BR-04). |

---

Template source: DBIZ2 Lesson 7, VJCBI College - FTU. Notation: OMG UML 2.5.1, Clause 15.
