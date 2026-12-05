# Screen Spec: S-F01-01 Resident list (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F01-01 |
| Screen name | Resident list (interface label: "Danh sách người cao tuổi") |
| Actor | Receptionist, Nurse (on the phone mostly the Nurse, ADR-001) |
| Priority | Must |
| Feature | F-01 Resident Profile Management (the nurse's actions lead into F-02 Condition Tracking) |
| Activity diagrams | AD-UC-02 (action `a1` "Select the resident"), AD-UC-05 (action `a1` "Select resident"); AD-UC-01 starts from here with "New resident"; UC-03 and UC-04 have no activity diagram (usage flow: "not needed") |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (4 states × 2 layouts plus the Receptionist default, each with a numbered version; Success is not applicable) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a Receptionist or a Nurse has signed in, on a computer or on the phone (this is their home screen, FR-00-01), comes back from a resident's screen, taps "Người cao tuổi" in the menu (on mobile, the "Người cao tuổi" tab), or a refused request has sent them home (FR-06-03). The user picks the resident to work on; the receptionist can also start a new resident.

**The user leaves this screen when:** they open a resident's profile (S-F01-02), and for the Nurse the resident's condition history (S-F02-01) or the update of their condition (S-F02-02); the Receptionist starts a new resident (S-F01-03); the Nurse opens Alerts (S-F03-01) or Chat (S-F04-01) (on mobile, the Alerts tab or the Chat tab); or the user signs out.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. Element 7 (New resident) appears only for the Receptionist, so it is numbered on the receptionist images. Element 23 (Message area) appears only in the Empty and Error states. Element 25 (Notice banner, mobile only) appears only in some states, so it is numbered on the mobile error image, which shows it.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default (Nurse) | ![desktop default](img/S-F01-01-desktop-numbered.png) | ![mobile default](img/S-F01-01-mobile-numbered.png) |
| Default (Receptionist) | ![desktop receptionist](img/S-F01-01-desktop-receptionist-numbered.png) | ![mobile receptionist](img/S-F01-01-mobile-receptionist-numbered.png) |
| Empty | ![desktop empty](img/S-F01-01-desktop-empty-numbered.png) | ![mobile empty](img/S-F01-01-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F01-01-desktop-loading-numbered.png) | ![mobile loading](img/S-F01-01-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F01-01-desktop-error-numbered.png) | ![mobile error](img/S-F01-01-mobile-error-numbered.png) |
| Success | Not applicable: this screen saves nothing (section 4) | Not applicable |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default (Nurse) | `img/S-F01-01-desktop.png` | `img/S-F01-01-mobile.png` |
| Default (Receptionist) | `img/S-F01-01-desktop-receptionist.png` | `img/S-F01-01-mobile-receptionist.png` |
| Empty | `img/S-F01-01-desktop-empty.png` | `img/S-F01-01-mobile-empty.png` |
| Loading | `img/S-F01-01-desktop-loading.png` | `img/S-F01-01-mobile-loading.png` |
| Error | `img/S-F01-01-desktop-error.png` | `img/S-F01-01-mobile-error.png` |

Empty images show that no resident matches the search. Error images show that the list cannot be loaded.

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens), whose values live in [design-tokens.css](../design-tokens.css).

## 3. Element inventory

"—" means the element does not exist in that layout. Labels are shown as they appear in the interface (Vietnamese), with the repository label in brackets. "Nurse only" and "Receptionist only" elements are not rendered for the other role.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Menu button | Icon button | — | static: accessible name "Thu gọn menu" (Collapse menu) | Yes (desktop) | none |
| 2 | Brand | Image + text | — | static: logo mark on colour/brand-pink, "Diên Hồng", "Viện dưỡng lão" | Yes (desktop) | |
| 3 | Account menu | Menu button | Account button: icon button, app bar | Desktop: initial of the given name (the last word of `user.name`, "L" for "Lan") on colour/pink-light, `user.name`, role name (`user.role`); item "Đăng xuất" (Sign out). Mobile: initial of the given name (the last word of `user.name`, "L" for "Lan") on colour/pink-light; opens a menu with `user.name`, role name (`user.role`) and "Đăng xuất" (Sign out) | Yes | none |
| 4 | Sidebar menu / Tab bar | Navigation (sidebar) | Navigation (tab bar) | Desktop: the role's items (ui-conventions 3.4): Nurse "Người cao tuổi" (current), "Cảnh báo" with the number of `alert` whose `alert.status` is New or Escalated (Alert Log), "Tin nhắn" with the number of unread `chat_message` for this user (Chat Message); Receptionist "Người cao tuổi" only. The top bar shows no counters (ui-conventions 3.2). Mobile: "Người cao tuổi" (current), "Cảnh báo" with the number of `alert` whose `alert.status` is New or Escalated (Alert Log), "Tin nhắn" with the number of unread `chat_message` for this user; the app bar shows no counters (ui-conventions §4) | Desktop: Yes. Mobile: Nurse only (the Receptionist has one destination, ui-conventions 3.4) | counters hidden at 0; "99+" above 99 |
| 5 | Breadcrumb | Text | — | static: "Người cao tuổi › Danh sách" | Yes (desktop) | |
| 6 | Title and count / Title | Header | Header, app bar | Desktop: "Danh sách người cao tuổi" (Resident list) + number of rows after filters and search, "n người". Mobile: static: "Người cao tuổi" (Residents); the count is element 24 | Yes | |
| 7 | New resident | Primary button, in the title row | Primary button, fixed at the bottom, full width | label "Thêm người cao tuổi" (New resident) | Receptionist only | none |
| 8 | Reload | Icon button | — | static: accessible name "Tải lại danh sách" (Reload the list) | Yes (desktop) | none |
| 9 | Room filter | Select | Select shown as a chip | Desktop: label "Phòng" (Room): "Tất cả phòng" (All rooms) + each `resident.room` in use. Mobile: shows the chosen value, "Tất cả phòng" (All rooms) by default; accessible name "Lọc theo phòng" (Filter by room); opens the phone's own picker with "Tất cả phòng" + each `resident.room` in use | Yes | one value |
| 10 | Condition filter | Select | Select shown as a chip | Desktop: label "Tình trạng" (Condition): "Tất cả" (All), "Chưa ghi nhận hôm nay" (No record today: no `condition_record.saved_at` on today's date). Mobile: shows the chosen value, "Mọi tình trạng" (Any condition) by default; accessible name "Lọc theo tình trạng" (Filter by condition); options "Mọi tình trạng", "Chưa ghi nhận hôm nay" (No record today: no `condition_record.saved_at` on today's date) | Nurse only | one value |
| 11 | Quick search | Search field | Search field | placeholder "Tìm theo tên hoặc mã NCT" (Search by name or resident ID); matches `resident.full_name` and `resident.resident_id` | No | none (SR-004) |
| 12 | Search | Secondary button, joined to field 11 | — | static: magnifier icon, accessible name "Tìm" (Search) | Yes (desktop) | none |
| 13 | Resident table / Resident cards | Data table | Card list | one row (desktop) or card (mobile) per resident in the Resident Profile data group that matches the filters and the search | Yes | |
| 14 | No. | Column "STT" | — | row number, 1, 2, 3 in the order shown | Yes (desktop) | |
| 15 | Resident ID | Column "Mã NCT" | — (shown with the room, element 17) | `resident.resident_id` (BR-01) | Yes | |
| 16 | Full name | Link, column "Họ tên" | Link, first line of the card | `resident.full_name` | Yes | |
| 17 | Room / Room and resident ID | Column "Phòng" | Text, first line of the card | Desktop: "Phòng " + `resident.room`. Mobile: "Phòng " + `resident.room` + " · " + `resident.resident_id` (BR-01) | Yes | |
| 18 | Current condition | Column "Tình trạng hiện tại" | Text, second line | `condition_record.condition` of the resident's most recent record; "Chưa ghi nhận" (desktop) or "Chưa ghi nhận tình trạng" (mobile) (No record yet) in colour/text-tertiary italics when there is none | Nurse only | |
| 19 | Last update | Column "Cập nhật lần cuối" | Text, third line | `condition_record.saved_at` (dd/MM/yyyy HH:mm) · `condition_record.nurse_name` of the same record (FR-02-02); "–" when there is none (desktop), not shown when there is none (mobile) | Nurse only | |
| 20 | View history | Link, column "Thao tác" | Link, third line | label "Xem lịch sử" (View history) | Nurse only | none |
| 21 | Update condition | Secondary button, column "Thao tác" | Secondary button, third line | label "Cập nhật tình trạng" (Update condition) | Nurse only | none |
| 22 | Footer count | Text | — | "Hiển thị n trên N người cao tuổi" (Showing n of N residents) | Yes (desktop) | |
| 23 | Message area | Banner | Banner, above the cards | empty, error and access-denied messages of section 4 (FR-06-03) | No | Shown only in the Empty and Error states and the situations below section 4 |
| 24 | Count line | — (the count is part of element 6) | Text | number of cards shown + the room filter value: "n người · tất cả phòng" (n residents · all rooms) | Yes (mobile) | |
| 25 | Notice banner | — | Banner with button | "Cảnh báo chưa thể gửi tới điện thoại này. Hãy cài ứng dụng lên màn hình chính và cho phép thông báo." (Alerts cannot reach this phone yet. Install the app on the home screen and allow notices.); button "Bật thông báo" (Allow notices) | Nurse only, while push notices are not allowed on this phone (ADR-005) | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default (Nurse) | 1–6, 8–22 (desktop); 3, 4, 6, 9–11, 13, 16–21, 24 (mobile) |
| Default (Receptionist) | 1–9, 11–17, 22 (desktop); 3, 6, 7, 9, 11, 13, 16, 17, 24 (mobile) |
| Empty | 1–6, 8–12, 23 (desktop); 3, 4, 6, 9–11, 23, 24 (mobile) |
| Loading | 1–6 (count hidden), 8–12, 13 as placeholder rows (desktop); 3, 4, 6, 9–11, 13 as placeholder cards (mobile, count line hidden) |
| Error | 1–6, 8–12, 23 (desktop); 3, 4, 6, 9–11, 23, 24, 25 (mobile) |
| Success | not applicable |

(1, 2, 5, 8, 12, 14, 15 and 22 exist on desktop only; 24 and 25 on mobile only.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Desktop: Table of residents ordered by room, then name (SR-003). The row of the resident last opened from this screen is on colour/pink-light (SR-006). The mockup shows this state for the Nurse, with the row of Nguyễn Văn An selected. Mobile: Cards ordered by room, then name (SR-003). The card of the resident last opened from this screen is on colour/pink-light (SR-006). The mockup shows this state for the Nurse. | Screen opened, residents loaded |
| Empty (no data) | Desktop: No table. Mobile: No cards. Information banner (23) on colour/info-bg: "Không có người cao tuổi nào khớp với “Hùng”. Kiểm tra lại tên hoặc mã NCT." (No resident matches “Hùng”. Check the name or the resident ID.); filters and search stay as typed | No resident matches the search |
| Loading | Desktop: 8 placeholder rows on colour/surface-secondary in place of the table; elements 8–12 disabled; count in element 6 hidden. Mobile: 5 placeholder cards on colour/surface-secondary; elements 9, 10 and 11 disabled; count line (24) hidden | Desktop: List being fetched (screen opened, Reload, filter or search changed). Mobile: List being fetched (screen opened, filter or search changed, Reload in the error banner) |
| Error | Warning banner (23) on colour/warning-bg: "Chưa tải được danh sách. Kiểm tra kết nối rồi thử lại." (The list cannot be loaded. Check your connection and try again.) (new). Desktop: no table; element 8 stays enabled. Mobile: with the button "Tải lại" (Reload); no cards. | The request for the list failed |
| Success / confirmation | Not applicable: this screen saves nothing; S-F01-03 and S-F02-02 show their own confirmation | – |

**Situations described in words, not drawn:**

- Notices off (mobile): for a Nurse whose phone cannot receive push notices yet (the app is not installed, or notices are not allowed, ADR-005), the notice banner (25) on colour/info-bg sits above the search field; "Bật thông báo" asks the phone's permission and the banner disappears once notices are allowed. The error image shows it too.
- No resident at all: the banner (23) says, for the Receptionist, "Chưa có người cao tuổi nào. Hãy thêm người đầu tiên." (No resident yet. Add the first resident.) (new), with element 7 still in the title row (desktop) or at the bottom (mobile); for the Nurse, "Chưa có người cao tuổi nào." (No resident yet.) (new).
- Only the filters leave no row (desktop) or card (mobile): the banner says "Không có người cao tuổi nào khớp với bộ lọc đã chọn." (No resident matches the chosen filters.) (new).
- Access denied: after a refused request (FR-06-03) the user is sent here, the list loads normally and the warning banner (23) says "Bạn không có quyền dùng chức năng đó. Bạn đã được đưa về màn hình chính." (You do not have access to that function. You are back on your home screen.) until the user leaves the screen.
- Real-time alert pop-up: for a Nurse, the pop-up of S-F03-01 can open over this screen in any state, full width on the phone (FR-03-02, Screen List "Modals and overlays"); it is specified with the alert screens.

Messages marked (new) follow the patterns of [ui-conventions](../ui-conventions.md) section 5 but are not listed there yet (open question 5).

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Menu button | Desktop | click | Collapses the sidebar to icons (64px), or opens it again | stays |
| 3 | "Đăng xuất" in the account menu | Both | click / tap | Ends the session | S-F00-01 |
| 4 | "Cảnh báo" in the menu (desktop) or tab (mobile) | Both | click / tap | Opens the open alerts ("taps Alerts in the menu") | S-F03-01 |
| 4 | "Tin nhắn" in the menu (desktop) or tab (mobile) | Both | click / tap | Opens the conversations ("taps Chat in the menu") | S-F04-01 |
| 7 | New resident | Desktop | click | Opens the record dialog, form only | S-F01-03 |
| 7 | New resident | Mobile | tap | Opens the form, full screen | S-F01-03 |
| 8 | Reload | Desktop | click | Fetches the list again (Loading, then Default or Error) | stays |
| 9, 10 | Room filter, Condition filter | Desktop | choose a value | List filtered at once; elements 6 and 22 update; the filter stays visible | stays |
| 9, 10 | Room filter, Condition filter | Mobile | choose a value in the picker | Cards filtered at once; count line (24) updates; the chosen value shows on the chip | stays |
| 11, 12 | Search (12), or Enter in field 11 | Desktop | click or key | List filtered by name or resident ID (SR-004); no match gives the Empty state | stays |
| 11 | Quick search | Mobile | "Tìm" (Search) key on the phone keyboard | Cards filtered by name or resident ID (SR-004); no match gives the Empty state | stays |
| 16 | Full name | Both | click / tap | Opens the resident's profile ("taps a resident", "selects a resident to view the profile") | S-F01-02 |
| 20 | View history | Both | click / tap | Opens the resident's condition records in time order (FR-02-04) | S-F02-01 |
| 21 | Update condition | Desktop | click | Opens the record dialog over this list (ui-conventions 3.3) | S-F02-02 |
| 21 | Update condition | Mobile | tap | Opens the update screen, full screen on the phone (ui-conventions 3.3) | S-F02-02 |
| 23 | "Tải lại" in the error banner | Mobile | tap | Fetches the list again (Loading, then Default or Error) | stays |
| 25 | "Bật thông báo" in the notice banner | Mobile | tap | Asks the phone's permission for notices; banner disappears when allowed | stays |
| – | Real-time alert pop-up (system) | Both | a new or repeated alert arrives (Nurse) | Pop-up with sound over this screen (FR-03-02, FR-03-04); "Acknowledge" records the acknowledgement (FR-03-03) and opens the alert list ("taps the notice") | S-F03-01 |
| – | Push notice on the phone (system) | Mobile | the Nurse taps a push notice while the app is closed | Opens the alert list ("[nurses notified] taps the notice") | S-F03-01 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | The "Cảnh báo" and "Tin nhắn" items of element 4 (on mobile the whole tab bar), element 10, elements 18–21 and element 25 are rendered for the Nurse only, element 7 for the Receptionist only. The API Server checks the role on every request; hiding an element is never the only check. | FR-02-02, FR-01-01, ADR-003 |
| SR-002 | Elements 18 and 19 always show the resident's most recent saved condition record; earlier records are listed only on S-F02-01. | FR-02-02, FR-02-03, BR-04 (same rule as for families) |
| SR-003 | Rows (desktop) and cards (mobile) are ordered by room, then by given name (the last word of the full name, as Vietnamese lists are ordered), then by the rest of the name; element 14 numbers the rows shown, in that order. | ui-conventions §2 (Row number in a table) |
| SR-004 | The search trims spaces, ignores capitals and Vietnamese diacritics ("hung" finds "Hùng"), and matches any part of the full name or the resident ID. | ui-conventions §5 (No search match) |
| SR-005 | The applied filters and search text stay visible (on desktop, above the table) and are kept when the user comes back from S-F01-02, S-F02-01 or S-F02-02. | ui-conventions §4 (Filter bar) |
| SR-006 | The row (desktop) or card (mobile) of the resident last opened from this screen is selected (colour/pink-light) when the user comes back, so the user finds their place. | ui-conventions §7.3 |
| SR-007 | "Chưa ghi nhận" (desktop) and "Chưa ghi nhận tình trạng" (mobile) are written in words; no state on this screen is shown by colour alone. | ui-conventions §6, WCAG 2.2 1.4.1 |
| SR-008 | Each counter appears once, on its menu item or tab (4), never also in the top bar or the app bar. The "Cảnh báo" counter counts alerts that are New or Escalated and disappears at 0; red (colour/error) on this screen is used only for that counter. | ui-conventions 3.2, §4, §7.2 |
| SR-009 | The notice banner (25) is shown while this phone cannot receive push notices: on iPhone that means the app is not installed on the home screen, on every phone that notices are not allowed. "Bật thông báo" is shown only when the phone can ask for the permission. | ADR-005, FR-03-02 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-00-01 | Home screen of the Receptionist and the Nurse after sign-in, on desktop and on the phone |
| FR-01-01 | "New resident" starts the creation of a resident profile (S-F01-03) |
| FR-01-02 | The Receptionist selects here the resident whose information will be updated (through S-F01-02) |
| FR-01-03 | Opens the profile of the selected resident |
| FR-02-02 | The Nurse selects here the resident whose condition will be updated; the list (on mobile, each card) shows the time and the nurse's name of the latest record |
| FR-02-04 | "View history" opens the condition history of the resident |
| FR-03-02 | Shows the alert counter on the menu (on mobile, the alert count on the tab); on mobile the notice banner gets push notices working on the nurse's phone; the real-time alert pop-up can open over this screen |
| FR-06-03 | Shows the access-denied message when a refused request sends the user home |

## 8. Responsive and accessibility notes

- Desktop, 768px and wider: sidebar 240px with labels, which the menu button (1) collapses to icons (64px); content padding 24px; table text 15px (ui-conventions 3.1, 7.5).
- Desktop: when the window is narrower than the table (at least 880px), the toolbar wraps and the table keeps its columns and scrolls sideways inside its card. Below 768px the mobile layout applies.
- Desktop: table headers are `<th scope="col">`; every row is at least 48px tall; the full name, View history and Update condition are reachable with Tab.
- Mobile, 360–767px: app bar 56px, screen padding 16px, card gap 8px, card padding 16px, tab bar 64px (ui-conventions 3.1, 7.5). From 768px the desktop layout applies.
- Mobile: the desktop table becomes one card per resident: the full name, then the room and the resident ID; the current condition and the last update below; View history and Update condition under them. The filters become chips and the sidebar becomes the tab bar.
- Mobile: at 360px nothing scrolls sideways: a long name wraps to a second line, and when View history and Update condition do not fit beside the last update they move to their own line.
- Mobile: element 7 is fixed at the bottom; the list has bottom padding equal to the button area so the last card is never covered.
- Mobile: every target is at least 44 × 44px; the tab bar shows an icon and a label on every tab.
- Both: the full name, View history and Update condition have accessible names that include the resident ("Cập nhật tình trạng, Nguyễn Văn An"); counters have text names for screen readers ("2 cảnh báo chưa tiếp nhận").
- Desktop: focus shows the 2px colour/primary ring; hover on a row uses colour/pink-soft.
- Both: text contrast is at least 4.5:1 on every background used here (ui-conventions 7.6); zoom stays allowed.

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | How many residents will the list hold, and does it need pages? | No. | No pages: on desktop all residents on one page, and the header row stays visible while scrolling; on mobile all residents in one scrolling list. |
| 2 | Does the list refresh by itself when another nurse saves a condition? | No. | No. It is read when the screen opens and on Reload; alerts already arrive in real time. |
| 3 | Does the Receptionist see condition information on this list? | No. | No. Recording conditions belongs to the Nurse (F-02). |
| 4 | Is the format of the resident ID defined? | No. | Not yet (BR-02). "NCT-0101" in the mockup is an example. |
| 5 | Are the messages marked (new) in section 4 in ui-conventions section 5? | No. | Not yet. Add them at the next revision of the conventions. |

---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID, at the frame width, for both layouts.
- [x] A numbered image exists for the 4 drawn states and the Receptionist default, on desktop and mobile, and the numbers match the # column of the element inventory.
- [x] Each element has the same # on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in (Success is "Not applicable", with the reason in section 4); every drawn state links its image.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-02 and AD-UC-05 is covered by an interaction row.
