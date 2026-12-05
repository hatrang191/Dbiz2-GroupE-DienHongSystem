# Screen Spec: S-F03-02 Alert notice and closed notice with outcome (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F03-02 |
| Screen name | Alert notice and closed notice with outcome |
| Actor | Residents' Family |
| Priority | Must |
| Feature | F-03 Abnormal Alert Handling |
| Activity diagrams | AD-UC-07 (actions "Receive first notice", "Receive closed notice") |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (4 states × 2 layouts, each with a numbered version) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a Residents' Family member opens a push notification about a dangerous alert, or selects "Cảnh báo" (sidebar on desktop, bottom tab bar of S-F04-02 on mobile), to read the first notice and, when available, the closed notice with the outcome (UC-07).

**The user leaves this screen when:** they go to S-F04-02 or S-F04-03 from the sidebar (desktop), or tap the Back arrow to return to S-F04-02 (mobile).

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile; an element that does not exist on mobile has no number in the mobile images. There is no Success state: this screen saves nothing.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F03-02-desktop-numbered.png) | ![mobile default](img/S-F03-02-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F03-02-desktop-empty-numbered.png) | ![mobile empty](img/S-F03-02-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F03-02-desktop-loading-numbered.png) | ![mobile loading](img/S-F03-02-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F03-02-desktop-error-numbered.png) | ![mobile error](img/S-F03-02-mobile-error-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F03-02-desktop.png` | `img/S-F03-02-mobile.png` |
| Empty | `img/S-F03-02-desktop-empty.png` | `img/S-F03-02-mobile-empty.png` |
| Loading | `img/S-F03-02-desktop-loading.png` | `img/S-F03-02-mobile-loading.png` |
| Error | `img/S-F03-02-desktop-error.png` | `img/S-F03-02-mobile-error.png` |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Top bar | Shell header: sidebar toggle `[=]`, brand ("Diên Hồng · Viện dưỡng lão") | App bar (`56px`, `colour/surface`) | Static | Yes | none |
| 2 | Main navigation | Left sidebar (240px): "Tình trạng", "Cảnh báo", "Tin nhắn" with unread count badge | — | Family destinations; badge hidden at 0, `99+` above 99 (`ui-conventions.md` §2, §3.4) | Yes (desktop) | none |
| 3 | Account | User menu at the top right: avatar, full name, role "Người thân", dropdown arrow | — | Signed-in `User Account & Role` | Yes | none |
| 4 | Active menu item | Highlights "Cảnh báo": `colour/pink-light` fill, `colour/primary` text/icon, 3px `colour/accent` left bar | — | Current section | Yes (desktop) | none |
| 5 | Back navigation | Breadcrumb "Cảnh báo" | Back arrow (`←`, `44×44px`) at the left of the app bar | Static; Back goes to S-F04-02 | Yes | none |
| 6 | Screen title | Title "Cảnh báo" at the top of the centred `600px` page card | Static title "Cảnh báo" in the app bar | Static | Yes | none |
| 7 | Alert list | List inside the page card, below the title | Full-width scrollable list below the app bar | Notices delivered to this family account, newest first | Yes, when notices exist | none |
| 8 | Alert card | Card inside the page card; one per alert | Full-width card (`16px` side margins); one per alert | Holds #9–#12 | Yes, when an alert exists | none |
| 9 | Alert date | First line of the card, muted text | First line of the card, muted text | Alert date, `dd/MM/yyyy` | Yes | none |
| 10 | Status badge | Badge with icon and text: bell "Mới" under the date; check "Đã đóng" under the divider | Badge with icon and text: bell "Mới" under the date; check "Đã đóng" under the divider | Alert status | Conditional | none |
| 11 | First notice text | Notice paragraph in the card, wraps to about two lines | Notice paragraph in the card, wraps to three or four lines | Resident name, detection time, nurses notified (FR-03-09) | Yes | none |
| 12 | Closed notice text | Below a divider in the same card, outcome in bold | Below a divider in the same card, outcome in bold | Resident name, detection time, outcome "Sự cố thật" or "Báo nhầm" (FR-03-10) | Conditional | none |
| 13 | Message area | Banner inside the page card, in place of the list | Banner below the app bar, in place of the list | Empty: info banner "Hiện chưa có thông báo cảnh báo nào về cụ Nguyễn Văn An." Error: warning banner "Chưa tải được thông báo. Kiểm tra kết nối rồi thử lại." | No | none |
| 14 | "Tải lại" button | Secondary button at the right side of the error banner | Secondary button (`44px` high) below the error message | Re-fetches the notices | No (Error only) | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–12 (desktop); 1, 5–12 (mobile) |
| Empty | 1–6, 13 (desktop); 1, 5, 6, 13 (mobile) |
| Loading | 1–8 (desktop); 1, 5–8 (mobile); #8 is a skeleton |
| Error | 1–6, 13, 14 (desktop); 1, 5, 6, 13, 14 (mobile) |

(On mobile, 2, 3 and 4 never appear.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Alert cards, newest first, with date and first notice; a closed alert also shows a divider, the "Đã đóng" badge and the closed notice. Desktop: sidebar shell with a centred `600px` page card. Mobile: app bar with Back arrow and a full-width scrollable list. | Notices retrieved (FR-03-09, FR-03-10) |
| Empty (no data) | Information banner (`colour/info-bg`) replaces the list. Desktop: inside the page card. Mobile: below the app bar. | No notice exists for this family account |
| Loading | Three skeleton cards (`colour/surface-secondary`). Desktop: inside the page card. Mobile: full width below the app bar. | Notices being fetched |
| Error | Warning banner (`colour/warning-bg`) with "Tải lại". Desktop: button at the right of the banner. Mobile: button below the message. | The request fails or times out |
| Success / confirmation | Not applicable: this screen only reads data. | — |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Sidebar toggle `[=]` in top bar | Desktop | click | Collapses the sidebar from 240px (icons + labels) to 64px (icons only), or expands it back | stays |
| 2 | "Tình trạng" menu item | Desktop | click | Opens the resident condition screen | S-F04-02 |
| 2 | "Tin nhắn" menu item | Desktop | click | Opens the conversation with the nurses | S-F04-03 |
| 3 | Account menu (top right) | Desktop | click | Opens the account menu (contents not specified) | stays |
| 4 | "Cảnh báo" (active) | Desktop | click | Stays on the current screen | stays |
| 5 | Back arrow (`←`) | Mobile | tap | Returns to the resident condition screen | S-F04-02 |
| 14 | "Tải lại" | Both | click / tap | Fetches the notices again | stays (Loading → Default / Empty / Error) |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| ------- | ---- | ------ |
| SR-001 | Only alert notices delivered to the signed-in family account are displayed. The screen must not expose notices delivered to another family account. | FR-03-09, FR-03-10 |
| SR-002 | A first notice is sent only for a dangerous alert (severity High), once per alert, to every linked family account. | FR-03-09, BR-05, BR-06, BR-11 |
| SR-003 | A first notice informs the family that an abnormal event was detected, identifies the resident and detection time, and states that nurses have been notified. | FR-03-09 |
| SR-004 | A closed notice is displayed only when the alert's first notice was delivered and the alert is subsequently closed. It includes the outcome of the alert. | FR-03-10, BR-07 |
| SR-005 | The first notice and its corresponding closed notice are displayed together in the same alert card, separated by a divider. A closed notice must not replace the original first notice. | FR-03-09, FR-03-10 |
| SR-006 | Alert notice cards are displayed in reverse chronological order by their associated alert date. | Screen design |
| SR-007 | The **Mới** and **Đã đóng** status labels must include both an icon and text; status must not rely on colour alone. | `ui-conventions.md` §4, §7.1 |
| SR-008 | A failed push does not create a notice that the family can read as successfully delivered. Push retry and failure logging are system-side behaviours, not actions on this screen. | FR-03-11, AD-UC-07 |

## 7. Linked requirements

| FR ID | What this screen does for it |
| ----- | ---------------------------- |
| FR-03-09 | Displays the first notice sent to the family when a dangerous alert is detected, including the resident's name, detection time and notification to nurses. |
| FR-03-10 | Displays the closed notice with the outcome after an alert whose first notice was delivered is closed. |
| FR-03-11 | Displays only successfully delivered notices; push retry and failure logging are system-side behaviours and have no direct user interaction on this screen. |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`). Below `768px`, down to `360px`, the screen switches to the mobile layout (`ui-conventions.md` §3.1).
- Cards grow with wrapped text and the list scrolls vertically; mobile shows no bottom tab bar (full-screen view with Back).
- "Mới" and "Đã đóng" use icon and text, never colour alone.
- Body text contrast is at least `4.5:1`; focus rings are a `2px` `colour/primary` outline offset by `2px`; touch targets are at least `44px` high on mobile; zoom stays enabled; page language is `vi` (`ui-conventions.md` §6, §7).

## 9. Open questions

| # | Question | Blocking? | Status |
| - | -------- | --------- | ------ |
| 1 | [NEEDS CLARIFICATION: Should the alert notice list display all historical notices or only notices within a defined time period?] | No | **Proposed default:** Display all historical alert notices in reverse chronological order. |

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
- [x] Every family-facing action in AD-UC-07 is covered.
