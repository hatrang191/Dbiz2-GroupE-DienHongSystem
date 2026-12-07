# Screen Spec: S-F04-02 Resident condition (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F04-02 |
| Screen name | Resident condition |
| Actor | Residents' Family |
| Priority | Must |
| Feature | F-04 Family Communication |
| Activity diagrams | AD-UC-08 (actions "Select one of the residents listed on the home screen", "Read the current condition", "Read that no condition has been recorded yet"; system action "Read the residents linked to the account and show only them on the home screen") |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (4 states × 2 layouts, each with a numbered version) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a signed-in Residents' Family member opens the app; this is the family home screen. It lists only the residents linked to their account, read from the links of the signed-in account (FR-04-01); there is always at least one (FR-06-04). They select one of them and read the current condition (UC-08, FR-04-02).

**The user leaves this screen when:** they open "Cảnh báo" (S-F03-02) or "Tin nhắn" (S-F04-03) from the sidebar (desktop) or bottom tab bar (mobile).

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile; an element that does not exist on mobile has no number in the mobile images. There is no Success state: this screen saves nothing.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F04-02-desktop-numbered.png) | ![mobile default](img/S-F04-02-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F04-02-desktop-empty-numbered.png) | ![mobile empty](img/S-F04-02-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F04-02-desktop-loading-numbered.png) | ![mobile loading](img/S-F04-02-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F04-02-desktop-error-numbered.png) | ![mobile error](img/S-F04-02-mobile-error-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F04-02-desktop.png` | `img/S-F04-02-mobile.png` |
| Empty | `img/S-F04-02-desktop-empty.png` | `img/S-F04-02-mobile-empty.png` |
| Loading | `img/S-F04-02-desktop-loading.png` | `img/S-F04-02-mobile-loading.png` |
| Error | `img/S-F04-02-desktop-error.png` | `img/S-F04-02-mobile-error.png` |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Top bar | Shell header: sidebar toggle `[=]`, brand ("Diên Hồng · Viện dưỡng lão") | App bar (`56px`, `colour/surface`) | Static | Yes | none |
| 2 | Main navigation | Left sidebar (240px): "Tình trạng", "Cảnh báo", "Tin nhắn" with unread count badge | Bottom tab bar (`64px`, fixed): same three destinations, unread count on "Tin nhắn" | Family destinations; badge hidden at 0, `99+` above 99 (`ui-conventions.md` §2, §3.4) | Yes | none |
| 3 | Account | User menu at the top right: avatar, full name, role "Người thân", dropdown arrow | Avatar button (`44px` target) at the right of the app bar | Signed-in `User Account & Role` | Yes | none |
| 4 | Active menu item | Highlights "Tình trạng": `colour/pink-light` fill, `colour/primary` text/icon, 3px `colour/accent` left bar | Active tab "Tình trạng": `colour/pink-light` fill, `colour/primary` icon/text, top bar indicator | Current section | Yes | none |
| 5 | Breadcrumb | Breadcrumb "Tình trạng" | — | Static | Yes (desktop) | none |
| 6 | Screen title | Title "Tình trạng" at the top of the centred `600px` page card | Static title "Tình trạng" in the app bar | Static | Yes | none |
| 7 | Resident switcher label | Label above the chips inside the page card | Label below the app bar | Static "Xem tình trạng của" | Yes | none |
| 8 | Resident chips | Chips in one row inside the page card | Chips in one row, `44px` high | Full name of each linked resident; selected chip has check icon, pink fill and primary border (BR-12) | Yes | Only residents linked to this account |
| 9 | Condition card | Card inside the page card, headed by the resident name | Full-width card (`16px` side margins), headed by the resident name | `Resident Profile.full_name`; holds #10 and #11 | Yes, when a condition exists | none |
| 10 | Current condition | Label "Tình trạng hiện tại" with the value below, in the card | Label "Tình trạng hiện tại" with the value below, in the card | Latest Resident Condition Record value, e.g. "Sốt nhẹ" (FR-04-02, BR-04) | Yes, when a condition exists | Read-only |
| 11 | Last update | Label "Cập nhật lần cuối" with date and time below | Label "Cập nhật lần cuối" with date and time below | Time of the same record, `dd/MM/yyyy HH:mm` | Yes, when a condition exists | none |
| 12 | Message area | Banner inside the page card, in place of #9 | Full-width banner below the chips, in place of #9 | Empty: info banner "Hiện chưa có thông tin cập nhật về tình trạng sức khỏe của cụ Nguyễn Văn An." Error: warning banner "Không thể tải thông tin tình trạng của cụ Nguyễn Văn An. Vui lòng thử lại." | No | none |
| 13 | "Tải lại" button | Secondary button at the right side of the error banner | Secondary button (`44px` high) below the error message | Re-fetches the selected resident's condition | No (Error only) | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–11 (desktop); 1–4, 6–11 (mobile) |
| Empty | 1–8, 12 (desktop); 1–4, 6–8, 12 (mobile) |
| Loading | 1–9 (desktop); 1–4, 6–9 (mobile); #8 and #9 are skeletons |
| Error | 1–8, 12, 13 (desktop); 1–4, 6–8, 12, 13 (mobile) |

(On mobile, 5 never appears; 2 is the bottom tab bar, 3 the avatar button and 4 the active tab.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Resident chips and the condition card of the selected resident. Desktop: sidebar shell with a centred `600px` page card. Mobile: app bar, full-width card and bottom tab bar. | The linked residents listed and the latest condition of the selected resident retrieved (FR-04-01, FR-04-02) |
| Empty (no condition recorded) | Chips stay; an information banner (`colour/info-bg`) replaces the condition card. Desktop: inside the page card. Mobile: full width above the tab bar area. | No condition recorded for the selected resident (FR-04-02) |
| Loading | The label "Xem tình trạng của" stays. When the app opens, the resident chips (#8) and the condition card (#9) are both skeletons (`colour/surface-secondary`) in the same positions as the real elements, because the linked residents are read from the server first (FR-04-01). After choosing another resident, the chips are already known and stay; only the condition card is a skeleton. | App opened (the linked residents are read, then the first one is selected and its condition fetched), or another resident chosen |
| Error | Chips stay; a warning banner (`colour/warning-bg`) with "Tải lại" replaces the card (desktop: button at the right; mobile: button below the message). No value is shown as current. A refused condition request (FR-04-01) is not an Error: the screen reloads as on opening (SR-007). | The fetch request fails |
| Success / confirmation | Not applicable: this screen only reads data. | — |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Sidebar toggle `[=]` in top bar | Desktop | click | Collapses the sidebar from 240px (icons + labels) to 64px (icons only), or expands it back | stays |
| 2 | "Cảnh báo" (menu item / tab) | Both | click / tap | Opens the alert notices | S-F03-02 |
| 2 | "Tin nhắn" (menu item / tab) | Both | click / tap | Opens the conversation with the nurses | S-F04-03 |
| 3 | Account menu (top right) | Desktop | click | Opens the account menu (contents not specified) | stays |
| 3 | Avatar button in app bar | Mobile | tap | Opens the account menu (contents not specified) | stays |
| 4 | "Tình trạng" (active) | Both | click / tap | Stays on the current screen | stays |
| 8 | Unselected resident chip | Both | click / tap | Selects the resident; the server checks the link again, then fetches their condition; if the link is not valid, the screen reloads (SR-007) | stays (Loading → Default / Empty / Error) |
| 13 | "Tải lại" | Both | click / tap | Fetches the selected resident's condition again | stays |

## 6. Screen-level rules

| Rule ID | Rule                                                                                                                                                                                                                                | Source                                                |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| SR-001  | The system lists only the residents linked to the family account when the home screen loads, and checks the link again on every condition request. A family member must not see a condition belonging to an unlinked resident. | FR-04-01, BR-12, SD-UC-08 |
| SR-002  | The resident selector lists only residents linked to the current family account. Selecting a chip changes which resident's condition is requested and displayed. Data belonging to different residents must not be mixed.           | FR-04-02, BR-12, AD-UC-08                             |
| SR-003  | The screen displays the current condition from the selected resident's most recent saved Resident Condition Record, together with that record's date and time. Earlier records remain unchanged; this screen only reads the record. | FR-04-02, BR-04, FR-02-03, SD-UC-08                   |
| SR-004  | If no condition has been recorded for the selected resident, the screen displays the information message instead of an empty or misleading condition value.                                                                         | FR-04-02, AD-UC-08                                    |
| SR-005  | The family member cannot create, edit or delete a condition record from this screen.                                                                                                                                                | UC-08, AD-UC-08                                       |
| SR-006  | A failed condition-fetch request must not be presented as a current condition. The **Tải lại** action retries the read request for the currently selected resident.                                                                 | Error state; clarification required (section 9) |
| SR-007  | If a condition request is refused (link not valid), the screen returns no data and reloads as on opening: it lists the linked residents again and shows the first one. No message is shown. | FR-04-01, BR-12, AD-UC-08 s6 |

## 7. Linked requirements

| FR ID    | What this screen does for it                                                                                                                                                                        |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-04-01 | Lists only the residents linked to the account when the home screen opens. Each condition request is checked again on the server; if the link is not valid, no data is returned and the screen reloads (SR-007). |
| FR-04-02 | Lets the family member select one of their linked residents and read that resident's current condition. If no condition has been recorded, the screen tells the family member so.                   |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`). Below `768px`, down to `360px`, the screen switches to the mobile layout (`ui-conventions.md` §3.1).
- The fixed tab bar on mobile must not cover content; the content area scrolls.
- The selected chip is marked by check icon and border, not colour alone; each chip's accessible name includes the resident name and selected state.
- Loading completion and errors are announced to assistive technology without moving focus.
- Body text contrast is at least `4.5:1`; focus rings are a `2px` `colour/primary` outline offset by `2px`; touch targets are at least `44px` high on mobile; zoom stays enabled; page language is `vi` (`ui-conventions.md` §6, §7).

## 9. Open questions

| # | Question | Blocking? | Status |
| - | ----- | ----- | ----- |
| 1 | [NEEDS CLARIFICATION: What technical failures should trigger the fetch-error state, and should clicking **Tải lại** simply repeat the same read request? No FR in the current UC-08 scope defines network/server failure handling or retry behaviour.] | No | Open. Provisional UI assumption: a failed read request shows the warning banner; **Tải lại** retries the read for the selected resident. No data is changed. |
| 2 | [NEEDS CLARIFICATION: what does the home screen show when the account has no linked residents?] | No | Resolved: this cannot happen. A family account always has at least one linked resident (FR-06-04, S-F06-02 SR-003). |

---

## Completion checklist

- [ ] Mockups are separate cropped image files named with the Screen ID, for both layouts.
- [x] A numbered frame exists for every state on desktop and mobile, and its numbers match the # column of the element inventory.
- [x] Each element has the same # on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every input element has a validation rule or an explicit "none".
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List.
- [x] Every action of this screen in AD-UC-08 is covered.
