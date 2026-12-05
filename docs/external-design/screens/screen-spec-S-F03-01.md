# Screen Spec: S-F03-01 Fall alert list

| Field | Value | 
| ----- | ----- | 
| Screen ID | S-F03-01 | 
| Screen name | Fall alert list | 
| Actor | Nurse | 
| Priority | Must | 
| Feature | F-03 Fall Alert Management | 
| Activity diagrams | AD-UC-06 (actions "Receive and display real-time fall alert", "Show repeat reminders until acknowledged"), AD-UC-07 (actions "Review active fall alerts", "Acknowledge alert", "Close alert after intervention") | 
| Mockup images | Desktop (`1440px`): `img/S-F03-01-desktop.png` & 5 numbered state images; Mobile (`430px`): `img/S-F03-01-mobile.png` & 5 numbered state images (section 2) | 
| Frame width | Desktop: 1440px; Mobile: 430px | 
| Figma frame | not used (drawn as an HTML wireframe) | 
| Status | Done | 

## 1. Purpose

**Shown when:** a Nurse clicks/taps "Cảnh báo" in the left sidebar navigation (Desktop) or bottom tab bar (Mobile), or taps an incoming real-time fall alert notification, to monitor, acknowledge, or close active fall alerts (UC-06, UC-07).

**The user leaves this screen when:** they click/tap a resident's name in the alert table/card to inspect their profile (S-F01-02), click/tap "Đóng cảnh báo" to open the Close alert modal (S-F03-02), or switch to another destination in the sidebar or bottom tab bar ("Người cao tuổi" or "Tin nhắn").

## 2. Mockup

### 2.1 Desktop (`1440x900px`)

![S-F03-01 Desktop Default](img/S-F03-01-desktop.png)

**Numbered (Desktop):** each number matches the **Desktop #** column of the element inventory in section 3. Elements `#10` and `#11` (Alert table and row actions) appear in the Default (`S-F03-01-desktop-numbered.jpg`) and Success (`S-F03-01-desktop-success-numbered.jpg`) states, while element `#9` (Message area) replaces the table in the Empty (`S-F03-01-desktop-empty-numbered.jpg`) and Error (`S-F03-01-desktop-error-numbered.jpg`) states. Element `#12` (Confirmation toast) appears in the Success state (`S-F03-01-desktop-success-numbered.jpg`).

| Default, numbered | Error, numbered | 
| ----- | ----- | 
| ![S-F03-01 desktop default numbered](img/S-F03-01-desktop-numbered.png) | ![S-F03-01 desktop error numbered](img/S-F03-01-desktop-error-numbered.png) | 

| Empty, numbered | Loading, numbered | 
| ----- | ----- | 
| ![S-F03-01 desktop empty numbered](img/S-F03-01-desktop-empty-numbered.png) | ![S-F03-01 desktop loading numbered](img/S-F03-01-desktop-loading-numbered.png) | 

| Success, numbered | 
| ----- | 
| ![S-F03-01 desktop success numbered](img/S-F03-01-desktop-success-numbered.png) | 

### 2.2 Mobile (`430x932px`)

![S-F03-01 Mobile Default](img/S-F03-01-mobile.png)

**Numbered (Mobile):** each number matches the **Mobile #** column of the element inventory in section 3. Elements `#3` and `#4` (Unacknowledged and acknowledged alert cards) appear in the Default (`S-F03-01-mobile-numbered.png`) and Success (`S-F03-01-mobile-success-numbered.png`) states, while element `#6` (Empty/Error banner) replaces the alert cards in the Empty (`S-F03-01-mobile-empty-numbered.png`) and Error (`S-F03-01-mobile-error-numbered.png`) states. Element `#5` marks the bottom tab bar across states (and the confirmation toast above it in Success state).

| Default, numbered | Error, numbered | 
| ----- | ----- | 
| ![S-F03-01 mobile default numbered](img/S-F03-01-mobile-numbered.png) | ![S-F03-01 mobile error numbered](img/S-F03-01-mobile-error-numbered.png) | 

| Empty, numbered | Loading, numbered | 
| ----- | ----- | 
| ![S-F03-01 mobile empty numbered](img/S-F03-01-mobile-empty-numbered.png) | ![S-F03-01 mobile loading numbered](img/S-F03-01-mobile-loading-numbered.png) | 

| Success, numbered | 
| ----- | 
| ![S-F03-01 mobile success numbered](img/S-F03-01-mobile-success-numbered.png) | 

### 2.3 State image reference

| State | Desktop image | Mobile image | Notes | 
| ----- | ----- | ----- | ----- | 
| Default | `img/S-F03-01-desktop.png` (`-numbered.jpg`) | `img/S-F03-01-mobile.png` (`-numbered.png`) | Active alerts sorted by priority (unacknowledged first) | 
| Empty | `img/S-F03-01-desktop-empty.png` (`-numbered.jpg`) | `img/S-F03-01-mobile-empty.png` (`-numbered.png`) | Info banner confirming continuous radar monitoring | 
| Loading | `img/S-F03-01-desktop-loading.png` (`-numbered.jpg`) | `img/S-F03-01-mobile-loading.png` (`-numbered.png`) | Skeleton row/card placeholders while fetching data | 
| Error | `img/S-F03-01-desktop-error.png` (`-numbered.jpg`) | `img/S-F03-01-mobile-error.png` (`-numbered.png`) | Network/load failure banner with "Thử lại" action | 
| Success | `img/S-F03-01-desktop-success.png` (`-numbered.jpg`) | `img/S-F03-01-mobile-success.png` (`-numbered.png`) | Alert acknowledged (`Đã tiếp nhận`) with confirmation toast | 

All colours, fonts and corners come from the design tokens in
[ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

| Desktop # | Mobile # | Element | Type | Content / data source | Required | Validation | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| 1 | — | Sidebar toggle (`[=]`) | Icon button | **Desktop only:** Static icon (`colour/text-secondary`) in top bar (`56px` height) | Yes (Desktop) | none | 
| 2 | 1 | Top bar / App bar header | Shell header / Mobile top bar | **Desktop:** Brand ("Diên Hồng · Viện dưỡng lão") on the left and signed-in Nurse account menu ("Lan · Điều dưỡng") on the right.<br>**Mobile:** Brand heart icon + static title "Cảnh báo" on the left, signed-in Nurse avatar initials ("L") on the right (`56px` height, `colour/surface`) | Yes | none | 
| 3 | 5 | Navigation: Residents (`Người cao tuổi`) | Navigation link / Bottom tab | Static icon + label (`colour/text-secondary`) in Desktop left sidebar (`#3`) or Mobile bottom tab bar (`#5`) | Yes | none | 
| 4 | 5 | Navigation: Alerts (`Cảnh báo`) | Active navigation link + badge | Bell icon + label "Cảnh báo" (`colour/pink-light` active pill/tab) + live unacknowledged alert counter badge (`colour/error`, e.g., `2`) in Desktop sidebar (`#4`) or Mobile bottom tab bar (`#5`) | Yes | none | 
| 5 | 5 | Navigation: Messages (`Tin nhắn`) | Navigation link + badge | Chat icon + label "Tin nhắn" + unread message counter badge (`colour/primary`, e.g., `1`) in Desktop sidebar (`#5`) or Mobile bottom tab bar (`#5`) | Yes | none | 
| 6 | — | Breadcrumb | Page header trail | **Desktop only:** Current top-level section label "Cảnh báo" | Yes (Desktop) | none | 
| 7 | 1 | Page / Card heading (`Danh sách cảnh báo` / `Cảnh báo`) | Section title | **Desktop:** Static card title "Danh sách cảnh báo" (`24px` bold).<br>**Mobile:** Displayed in the top app bar (`#1`) | Yes | none | 
| 8 | 2 | Status legend (`Chú giải:`) | Legend panel / card | Explains the 3 alert status pills with icons: `Mới` ("Chưa tiếp nhận"), `Đã nhắc lại (Lần 2/3)` ("Quá 1 phút chưa tiếp nhận"), and `Đã tiếp nhận` ("Điều dưỡng đang xử lý") | Yes | none | 
| 9 | 6 | Message area (Empty / Error banner) | Banner | **Empty state:** Info banner (`colour/info-bg`) stating "Hiện không có cảnh báo nào cần xử lý. Hệ thống radar vẫn đang giám sát liên tục."<br>**Error state:** Warning banner (`colour/warning-bg`) with "Thử lại" button stating "Không thể tải danh sách cảnh báo. Kiểm tra kết nối và thử lại." | No | none | 
| 10 | 3 | Active fall alerts list (Table / Unacknowledged card) | Data table (Desktop) / Priority alert card (Mobile) | Lists active `Fall Alert` records sorted by priority (unacknowledged first): `Resident Profile.full_name` (link in `colour/primary`), `Resident Profile.room`, `alert.detected_at` (`dd/MM/yyyy HH:mm`), and status pill (`Mới` or `Đã nhắc lại (Lần 2/3)`). Desktop displays a 6-column table (`STT`, `Người cao tuổi`, `Phòng`, `Thời gian phát hiện`, `Trạng thái`, `Thao tác`); Mobile displays priority cards with `1px colour/error` border | Yes (when non-empty) | formats from `ui-conventions.md` §2 | 
| 11 | 3, 4 | Row / Card action buttons (`Tiếp nhận cảnh báo` / `Đóng cảnh báo`) & Acknowledged card | Action button / Standard alert card | Primary button "Tiếp nhận cảnh báo" (`colour/primary`) for `Mới` / `Đã nhắc lại` alerts; Secondary button "Đóng cảnh báo" (`1px colour/border-strong`) for `Đã tiếp nhận` alerts. On Mobile, `#4` highlights the acknowledged card (`Đã tiếp nhận`, `colour/purple-light`) with the "Đóng cảnh báo" button | Yes (when non-empty) | none | 
| 12 | 5 | Confirmation toast | Toast notification | Dark toast (`colour/toast`, auto-dismisses after 4s) in Success state confirming "Đã tiếp nhận cảnh báo của \[Full Name\] · \[Room\]." (bottom-right on Desktop `#12`; above the bottom tab bar on Mobile `#5`) | No | none | 

## 4. States

| State | What the user sees | Trigger | 
| ----- | ----- | ----- | 
| Default | **Desktop:** Left sidebar with "Cảnh báo" active (`2`), card titled "Danh sách cảnh báo", status legend (`Chú giải:`), and active alert table with unacknowledged rows tinted in `colour/error-bg` ("Tiếp nhận cảnh báo") and acknowledged rows ("Đóng cảnh báo").<br>**Mobile:** App bar ("Cảnh báo"), status legend card, stacked alert cards (unacknowledged cards at top with `colour/error` border), and bottom tab bar (`2`). | Nurse opens S-F03-01 and active fall alerts load from API Server (FR-03-01, FR-03-02) | 
| Empty (no data) | Sidebar/tab badge shows `0` (or hidden), header and status legend remain visible, and the alert table/cards are replaced by an info banner (`colour/info-bg`) stating "Hiện không có cảnh báo nào cần xử lý. Hệ thống radar vẫn đang giám sát liên tục." | No active (`Mới`, `Đã nhắc lại`, or `Đã tiếp nhận`) `Fall Alert` records exist | 
| Loading | Header, status legend, and navigation shell remain visible; the table displays 4–5 grey skeleton row placeholders on Desktop, and 3 grey skeleton card placeholders on Mobile (`colour/surface-secondary`). | Active fall alert list is being fetched from API Server | 
| Error | Warning banner (`colour/warning-bg`) displays "Không thể tải danh sách cảnh báo. Kiểm tra kết nối và thử lại." with a "Thử lại" secondary button; alert table/cards are hidden. | API request to fetch active fall alerts fails or times out | 
| Success / confirmation | When a Nurse clicks/taps "Tiếp nhận cảnh báo", the status pill changes from `Mới` / `Đã nhắc lại` to `Đã tiếp nhận` (`colour/purple-light`), its button changes to "Đóng cảnh báo", the red alert highlight clears, the unread alert badge decrements (`2` → `1`), and a dark toast (`colour/toast`, auto-dismisses after 4s) confirms "Đã tiếp nhận cảnh báo của \[Full Name\] · \[Room\]." | Nurse acknowledges an active fall alert (FR-03-03) or closes an alert via S-F03-02 (FR-03-04) | 

## 5. Interactions and navigation

| \# | Element | User action | System response | Goes to screen | 
| ----- | ----- | ----- | ----- | ----- | 
| 1 | Sidebar toggle (`[=]`) (Desktop) | click | Collapses sidebar from 240px to 64px (icons only) or expands it back | stays | 
| 2 | Navigation items ("Người cao tuổi", "Tin nhắn") | click / tap | Opens the selected Nurse destination via Desktop sidebar or Mobile bottom tab bar | S-F01-01 / S-F04-01 | 
| 3 | Resident name link (`Người cao tuổi` column / card header) | click / tap | Opens the resident's profile detail screen | S-F01-02 | 
| 4 | "Tiếp nhận cảnh báo" button | click / tap | Records alert acknowledgement with current timestamp and signed-in Nurse's name (FR-03-03), stops repeat reminders (BR-03-02), updates status to `Đã tiếp nhận`, switches button to "Đóng cảnh báo", and shows confirmation toast | stays (Success state) | 
| 5 | "Đóng cảnh báo" button | click / tap | Opens the Close alert confirmation modal with optional resolution note input | S-F03-02 | 
| 6 | "Thử lại" button (Error banner) | click / tap (Error state) | Re-fetches the active fall alert list from API Server | stays (Loading → Default/Empty/Error) | 

## 6. Screen-level rules

| Rule ID | Rule | Source | 
| ----- | ----- | ----- | 
| SR-001 | Only authenticated users with the Nurse role may view and manage fall alerts; unauthorized requests return to the user's home screen with an access-denied message. | BR-06-01, FR-06-03 | 
| SR-002 | Incoming fall alerts from the Radar Gateway are displayed in real time with the resident's full name, room number, detection timestamp (`dd/MM/yyyy HH:mm`), and current status (`Mới`, `Đã nhắc lại`, or `Đã tiếp nhận`). | BR-03-01, FR-03-01 | 
| SR-003 | Unacknowledged fall alerts (`Mới`) repeat reminder notifications every 1 minute up to 3 times (`Đã nhắc lại (Lần 1/3)` to `(Lần 3/3)`) until acknowledged by a Nurse. | BR-03-02, FR-03-02 | 
| SR-004 | Acknowledging an alert records the acknowledgement timestamp and the signed-in Nurse's name, halts repeat reminders, and enables the "Đóng cảnh báo" action so the alert can only be closed after acknowledgement (BR-03-03). | BR-03-02, BR-03-03, FR-03-03 | 
| SR-005 | Alert status pills never rely on colour alone: `Mới` and `Đã nhắc lại` pair an alert bell icon with `colour/error` text on `colour/error-bg`, while `Đã tiếp nhận` pairs a user-check icon with `colour/purple` text on `colour/purple-light` (`ui-conventions.md` §4, §7.6). | `ui-conventions.md` §4 | 

## 7. Linked requirements

| FR ID | What this screen does for it | 
| ----- | ----- | 
| FR-03-01 | Receives and displays active fall alerts in real time on both Desktop and Mobile with resident name, room, detection timestamp, and status | 
| FR-03-02 | Displays repeat reminder status (`Đã nhắc lại (Lần X/3)`) every 1 minute up to 3 times while unacknowledged | 
| FR-03-03 | Allows a Nurse to acknowledge an active alert via "Tiếp nhận cảnh báo", recording timestamp and nurse name and stopping repeat reminders | 
| FR-03-04 | Provides the "Đóng cảnh báo" action on acknowledged alerts to launch S-F03-02 for closing the alert | 
| FR-06-03 | Restricts fall alert access and actions to the Nurse role and verifies session permissions | 

## 8. Responsive and accessibility notes

* Desktop layout (`768px` and wider, drawn at `1440x900px`) renders S-F03-01 inside the desktop shell with sidebar navigation, status legend (`Chú giải:`), and a 6-column table; below `768px` (drawn at `430x932px`, down to `360px`), it switches to stacked mobile alert cards with bottom tab navigation (`ui-conventions.md` §3.1, §3.5).

* On Mobile, the scrollable alert list includes bottom padding equal to the bottom tab bar height so the last alert card and its "Đóng cảnh báo" button are never obscured, and all action buttons/tabs meet the `44px` minimum touch target height (`24x24px` absolute minimum) (`ui-conventions.md` §6).

* Real-time alert updates and toast confirmations use ARIA live regions (`role="status"` / `aria-live="assertive"` for incoming fall alerts) so screen readers announce urgent alerts without stealing keyboard focus (`ui-conventions.md` §6).

* All text and status pills meet at least `4.5:1` contrast (`colour/error` `#B91C1C` on `#FEE2E2` is `5.3:1`; `colour/purple` `#6D28D9` on `#EDE9FE` is `6.2:1`), and every button and link displays a `2px` `colour/primary` focus ring (`2px` offset) (`lang="vi"`, `ui-conventions.md` §6, §7.6).

## 9. Open questions

| \# | Question | Blocking? | Status | 
| ----- | ----- | ----- | ----- | 
| 1 | \[NEEDS CLARIFICATION: Should closed fall alerts remain viewable in a separate historical tab/filter on S-F03-01, or are only active (`Mới`, `Đã nhắc lại`, `Đã tiếp nhận`) alerts shown here in Release 1?\] | No | Open (`AD-UC-07` Q1). Default: show active alerts (`Mới`, `Đã nhắc lại`, `Đã tiếp nhận`) in S-F03-01; closed alerts are removed from the active queue once closed in S-F03-02. | 
| 2 | \[NEEDS CLARIFICATION: When an unacknowledged alert reaches `Đã nhắc lại (Lần 3/3)` without acknowledgement, does the system escalate to a supervisor or remain in `Lần 3/3` state until a Nurse acknowledges it?\] | No | Open (`AD-UC-06` Q1). Default: remain in `Đã nhắc lại (Lần 3/3)` state in the active alert list until a Nurse clicks/taps "Tiếp nhận cảnh báo" per BR-03-02. | 

## Completion checklist

* \[x\] The mockup is a separate cropped image file, named with the Screen ID, at the frame width.

* \[x\] The numbered image exists, and its numbers match the # column of the element inventory.

* \[x\] Every visible element in the mockup appears in the element inventory.

* \[x\] Every colour in the mockup is a design token from ui-conventions.md.

* \[x\] Every input element has a validation rule or an explicit "none".

* \[x\] All five states are filled in.

* \[x\] Every navigation target is a Screen ID that exists in the Screen List.

* \[x\] Every element that displays data names the field it displays.

* \[x\] Every linked FR exists in the Function List, and every action of this screen in AD-UC-06 and AD-UC-07 is covered by an interaction row.
