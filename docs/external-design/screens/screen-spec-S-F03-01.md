# Screen Spec: S-F03-01 Alert list (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F03-01 |
| Screen name | Alert list |
| Actor | Nurse |
| Priority | Must |
| Feature | F-03 Danger Detection & Alerting |
| Activity diagrams | AD-UC-06 (actions "Acknowledge", "Handle and report outcome, then Close alert") |
| Layouts | Desktop (`768px` and wider, drawn at `1440x900px`, exported 1x) and Mobile (`360–767px`, drawn at `430x932px`, exported 3x) |
| Mockup images | Section 2 (5 states × 2 layouts, each with a numbered version in `.png` format) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a Nurse selects "Cảnh báo" in the sidebar (Desktop) or bottom navigation bar (Mobile), taps a push notification on their phone, or opens the screen from the real-time alert pop-up to review open alerts (`New`, `Escalated`, `Acknowledged`) sorted newest first, acknowledge an unacknowledged alert, or report the outcome and close a handled alert (UC-06). Desktop users click; mobile users tap.

**The user leaves this screen when:**
- Desktop: they switch to another destination in the sidebar ("Người cao tuổi" to S-F01-01, or "Tin nhắn" to S-F04-01), click a resident's name in the alert table to inspect their profile (S-F01-02), or click "Đóng cảnh báo" to open the "Close alert with outcome" modal (`AD-UC-06`).
- Mobile: they tap another tab in the bottom navigation bar ("Người cao tuổi" to S-F01-01, or "Tin nhắn" to S-F04-01), tap a resident's name on an alert card (S-F01-02), or tap "Đóng cảnh báo" to open the "Close alert with outcome" modal.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number (`#1`–`#12`) on desktop and mobile (`—` where a desktop-only element does not appear on mobile). All mockups show the signed-in Nurse ("Lan · Điều dưỡng") and open alerts on `18/11/2026`.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F03-01-desktop-numbered.png) | ![mobile default](img/S-F03-01-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F03-01-desktop-empty-numbered.png) | ![mobile empty](img/S-F03-01-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F03-01-desktop-loading-numbered.png) | ![mobile loading](img/S-F03-01-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F03-01-desktop-error-numbered.png) | ![mobile error](img/S-F03-01-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F03-01-desktop-success-numbered.png) | ![mobile success](img/S-F03-01-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F03-01-desktop.png` | `img/S-F03-01-mobile.png` |
| Empty | `img/S-F03-01-desktop-empty.png` | `img/S-F03-01-mobile-empty.png` |
| Loading | `img/S-F03-01-desktop-loading.png` | `img/S-F03-01-mobile-loading.png` |
| Error | `img/S-F03-01-desktop-error.png` | `img/S-F03-01-mobile-error.png` |
| Success | `img/S-F03-01-desktop-success.png` | `img/S-F03-01-mobile-success.png` |

Error images show a network/load failure when fetching open alerts (an access-denied refusal redirects to S-F01-01 per FR-06-03).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Navigation toggle | Sidebar toggle (`[=]`) icon button in top-left bar (`56px` high, `colour/text-secondary`) | — | Collapses or expands the left navigation sidebar | Yes (desktop) | none |
| 2 | Top bar / app bar & account | Top bar with brand ("Diên Hồng · Viện dưỡng lão") and signed-in Nurse account menu ("Lan · Điều dưỡng") | App bar (`56px`, `colour/surface`) with brand icon, screen title "Cảnh báo", and Nurse avatar ("L") | Static brand/title; `Staff Account.full_name`, `Staff Account.role` | Yes | none |
| 3 | Resident list nav item (`Người cao tuổi`) | First destination item in left sidebar | Left tab in fixed bottom navigation bar | Static label "Người cao tuổi" | Yes | none |
| 4 | Alerts nav item (`Cảnh báo`) | Active second destination item in left sidebar with red unread counter badge (`2`) | Active center tab in fixed bottom navigation bar with red unread counter badge (`2`) | Static label "Cảnh báo" + live count of unacknowledged open alerts (`New` + `Escalated`) | Yes | none |
| 5 | Messages nav item (`Tin nhắn`) | Third destination item in left sidebar with primary counter badge (`1`) | Right tab in fixed bottom navigation bar with primary counter badge (`1`) | Static label "Tin nhắn" + live count of unread family threads | Yes | none |
| 6 | Breadcrumb | Section breadcrumb above the page card | — | Static "Cảnh báo" | Yes (desktop) | none |
| 7 | Page card heading | Page card title at top-left of main card | — | Static "Danh sách cảnh báo" | Yes (desktop) | none |
| 8 | Status legend (`Chú giải`) | Horizontal legend box (`colour/surface-secondary`) inside page card | Stacked legend card (`colour/surface-secondary`) below app bar | Status pill badges with bell/user icons and Vietnamese explanations: `Mới` ("Chưa tiếp nhận"), `Đã nhắc lại (Lần 2/3)` ("Quá 1 phút chưa tiếp nhận"), `Đã tiếp nhận` ("Điều dưỡng đang xử lý") | Yes | none |
| 9 | Empty / Error banner | Info or warning banner inside page card in place of the alert table | Info or warning banner below the legend card in place of the alert cards | Empty: info banner (`colour/info-bg`, info icon) "Hiện không có cảnh báo nào cần xử lý. Hệ thống radar vẫn đang giám sát liên tục." Error: warning banner (`colour/warning-bg`, warning icon) "Không thể tải danh sách cảnh báo. Kiểm tra kết nối và thử lại." with secondary button "Thử lại" | No | none |
| 10 | Open alerts list / table | Table with columns `STT`, `Người cao tuổi`, `Phòng`, `Thời gian phát hiện`, `Trạng thái`, `Thao tác`; unacknowledged rows highlighted with `colour/error-bg` tint | Stacked alert cards below legend card; unacknowledged cards highlighted with `1px colour/error` border | Open `Alert` records (`status` in `New`, `Escalated`, `Acknowledged`) sorted newest first (`detected_at` DESC): `Resident Profile.full_name` (link), `Resident Profile.room`, `alert.detected_at` (`dd/MM/yyyy HH:mm`), `alert.status` + `alert.reminder_count` | Yes | Formats from `ui-conventions.md` §2 |
| 11 | Row / card action button | Right-aligned button in `Thao tác` column | Full-width button at bottom of each alert card (`44px+` tall) | When `alert.status` is `New` or `Escalated`: primary button "Tiếp nhận cảnh báo" (`colour/primary`, FR-03-03). When `alert.status` is `Acknowledged`: secondary outline button "Đóng cảnh báo" (`1px colour/border-strong`, FR-03-06) | Yes | none |
| 12 | Confirmation toast | Dark toast (`colour/toast`, auto-dismisses after 4s) at bottom-right of viewport | Dark toast (`colour/toast`, auto-dismisses after 4s) above fixed bottom navigation bar | "Đã tiếp nhận cảnh báo của [Full Name] · [Room]." (after acknowledgement) or "Đã đóng cảnh báo của [Full Name] · [Room]." (after closing with outcome) | No | none |

Which elements appear in which state:

| State | Desktop | Mobile |
|---|---|---|
| Default | 1–8, 10, 11 | 2–5, 8, 10, 11 |
| Empty | 1–8, 9 (info banner) | 2–5, 8, 9 (info banner) |
| Loading | 1–8, 10 (5 skeleton rows) | 2–5, 8, 10 (3 skeleton cards) |
| Error | 1–8, 9 (warning banner + "Thử lại") | 2–5, 8, 9 (warning banner + "Thử lại") |
| Success | Default (1–8, 10, 11) + 12 (toast) | Default (2–5, 8, 10, 11) + 12 (toast) |

(#10 and #11 are hidden in the Empty and Error states; #9 replaces them. On mobile, #1, #6, and #7 never appear.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | **Desktop:** Shell with sidebar ("Cảnh báo" active with badge `2`), breadcrumb "Cảnh báo", page card "Danh sách cảnh báo", status legend (`Mới`, `Đã nhắc lại`, `Đã tiếp nhận`), and open alert table showing unacknowledged alerts (`Nguyễn Văn An · Phòng 204`, `Trần Thị Bình · Phòng 201`) with "Tiếp nhận cảnh báo" buttons and acknowledged alerts (`Phạm Thị Dung · Phòng 205`) with "Đóng cảnh báo".<br>**Mobile:** App bar ("Cảnh báo"), status legend card, stacked alert cards with full-width action buttons, and fixed bottom tab bar. | Nurse opens "Cảnh báo" and open alerts load from the API Server (FR-03-02, FR-03-03, FR-03-06) |
| Empty (no data) | Top bar/app bar, navigation, heading, and status legend stay visible; the alert table/cards are replaced by an info banner (#9, `colour/info-bg`) stating "Hiện không có cảnh báo nào cần xử lý. Hệ thống radar vẫn đang giám sát liên tục." | No open alerts (`New`, `Escalated`, or `Acknowledged`) exist in the system |
| Loading | Shell, navigation, heading, and status legend stay visible; the alert table/cards are replaced by grey skeleton placeholders (`colour/surface-secondary` — 5 rows on Desktop, 3 cards on Mobile). | Open alerts are being fetched or refreshed from the API Server |
| Error | Warning banner (#9, `colour/warning-bg`) displays "Không thể tải danh sách cảnh báo. Kiểm tra kết nối và thử lại." with a secondary "Thử lại" button; alert rows/cards are hidden while navigation and legend remain visible. | API request to load open alerts fails or times out |
| Success / confirmation | The acknowledged alert row/card updates its status badge from `Đã nhắc lại (Lần 2/3)` / `Mới` to `Đã tiếp nhận`, removes the red tint/border, switches its action button from "Tiếp nhận cảnh báo" to "Đóng cảnh báo", and shows a dark confirmation toast (#12, `colour/toast`, auto-dismisses after 4s): "Đã tiếp nhận cảnh báo của [Full Name] · [Room]." | Nurse clicks/taps "Tiếp nhận cảnh báo" and server records the acknowledgement timestamp and nurse ID (FR-03-03) |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Sidebar toggle (`[=]`) | Desktop | click | Collapses the sidebar from `240px` to `64px` (icons only) or expands it back | stays |
| 3 | "Người cao tuổi" nav item | Both | click / tap | Opens the resident list screen | S-F01-01 |
| 5 | "Tin nhắn" nav item | Both | click / tap | Opens the Nurse conversation list / chat screen | S-F04-01 |
| 9 | "Thử lại" button (Error banner) | Both | click / tap (Error state) | Re-fetches the open alerts list from the API Server | stays (Loading → Default / Empty / Error) |
| 10 | Resident name link (`Resident Profile.full_name`) | Both | click / tap | Opens the selected resident's profile detail screen | S-F01-02 |
| 11 | "Tiếp nhận cảnh báo" button | Both | click / tap (on `New` or `Escalated` alert) | Records nurse acknowledgement (`acknowledged_at`, `nurse_id`) per FR-03-03, stops repeated 1-minute reminders (`AD-UC-06`), updates badge to `Đã tiếp nhận`, switches button to "Đóng cảnh báo", decrements unread alert badge, and shows confirmation toast (#12) | stays (Success) |
| 11 | "Đóng cảnh báo" button | Both | click / tap (on `Acknowledged` alert) | Opens the "Close alert with outcome" modal (`AD-UC-06`, FR-03-06) to select real event or false alarm and close the alert | stays (opens Close alert with outcome modal) |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Only authenticated users with the Nurse role may view and handle alerts; unauthorized requests redirect to the user's home screen with an access-denied message. | BR-06-01, FR-06-03 |
| SR-002 | Only open alerts (`New`, `Escalated`, `Acknowledged`) appear in S-F03-01, sorted in reverse chronological order (`detected_at` newest first); closed alerts (`Closed`) are removed from the active list. | FR-03-02, FR-03-06 |
| SR-003 | Unacknowledged alerts (`New`, `Escalated`) escalate every 1 minute up to 3 notices (`Lần 2/3`, `Lần 3/3`); acknowledging an alert immediately records the acknowledgement timestamp and stops further reminders. | BR-03-01, FR-03-03, FR-03-04 |
| SR-004 | An alert can only be closed (`Closed`) after it has been acknowledged (`Acknowledged`) and an outcome (`Real event` or `False alarm`) is recorded via the Close alert modal. | AD-UC-06, FR-03-06 |
| SR-005 | Alert status badges (`Mới`, `Đã nhắc lại`, `Đã tiếp nhận`) always pair icons with explicit Vietnamese text (`lang="vi"`) and never rely on colour alone; `colour/error` is strictly reserved for danger alerts (`ui-conventions.md` §4, §7.6). | `ui-conventions.md` §4, §7.6 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-03-02 | Displays active dangerous-event alerts (`New`, `Escalated`, `Acknowledged`) with resident name, room, and detection timestamp |
| FR-03-03 | Provides the "Tiếp nhận cảnh báo" action to acknowledge an open alert and record the acknowledgement time and nurse |
| FR-03-04 | Reflects repeated reminder counts (`Đã nhắc lại (Lần 2/3)`) on unacknowledged alerts until acknowledged or escalated |
| FR-03-06 | Provides the "Đóng cảnh báo" action on acknowledged alerts to open the outcome reporting modal and close the alert |
| FR-06-03 | Restricts access to the Nurse role and verifies session permissions on every request |

## 8. Responsive and accessibility notes

- Desktop layout (`768px` and wider, drawn at `1440x900px`) uses the standard Nurse shell with collapsible `240px` left sidebar, `56px` top bar, breadcrumb, and full-width page card containing a 6-column alert table; below `768px` (drawn at `430x932px`), it transforms into stacked alert cards with a `56px` top app bar and a fixed `64px` 3-tab bottom navigation bar (`ui-conventions.md` §3.1, §3.4, §3.5).
- On mobile, scrollable card content includes bottom padding equal to the fixed tab bar height so the last alert card and toast notification (#12) are never obscured (`ui-conventions.md` §6).
- All interactive controls (action buttons, "Thử lại", resident links, sidebar/bottom tabs) meet the `24x24px` minimum (`44x44px` standard on mobile) and display a `2px` `colour/primary` focus ring (`2px` offset) during keyboard navigation (`ui-conventions.md` §6).
- Danger alert badges and banners pair semantic icons (bell, user-check, info circle, warning triangle) with high-contrast Vietnamese text (`lang="vi"`, `>= 4.5:1` contrast) so status is clear without relying on colour alone.

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: Should S-F03-01 include a filter toggle to view recently closed alerts (`Closed`) for the current shift, or show strictly open alerts (`New`, `Escalated`, `Acknowledged`) as defined in the Screen List?] | No | Open. Default: strictly open alerts (`New`, `Escalated`, `Acknowledged`) per `screen-list.md`. |
| 2 | [NEEDS CLARIFICATION: Should the open alerts list auto-refresh via WebSocket/Server-Sent Events in real time when a new radar alert arrives or escalates, or poll at a fixed interval?] | No | Open. Default: real-time push update synced with the real-time alert pop-up (`FR-03-02`, `FR-03-04`). |

---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID (`.png`), for both layouts.
- [x] A numbered image exists for all 5 states on desktop and mobile, and the numbers match the # column of the element inventory.
- [x] Each element has the same # (`#1`–`#12`) on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-06 is covered by an interaction row.