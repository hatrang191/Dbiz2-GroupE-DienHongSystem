# Screen Spec: S-F01-01 Resident list (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F01-01 |
| Screen name | Resident list |
| Actor | Receptionist, Nurse |
| Priority | Must |
| Feature | F-01 Resident Profile Management (the Nurse's actions lead into F-02 Condition Tracking) |
| Activity diagrams | AD-UC-02 (action `a1` "Select the resident"), AD-UC-05 (action `a1` "Select resident"); AD-UC-01 starts here with "New resident"; UC-03 and UC-04 have no AD (`not needed`) |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (4 states × 2 layouts, each with a numbered version; Success has no screen of its own) |
| Figma frame | not used (drawn on the Design canvas "Diên Hồng – UI preview", artboards "Desktop · S-F01-01 Danh sách người cao tuổi" and "Mobile · S-F01-01 Người cao tuổi") |
| Status | Done |

## 1. Purpose

**Shown when:** a Receptionist or a Nurse has signed in (this is their home screen, FR-00-01), comes back from a resident's screen, chooses "Người cao tuổi" in the sidebar (desktop) or the tab bar (mobile), or a refused request has sent them home (FR-06-03). The user picks the resident to work on; the Receptionist can also start a new resident. Desktop users click; mobile users tap.

**The user leaves this screen when:** they open a resident's profile (S-F01-02), and for the Nurse the resident's condition history (S-F02-01) or the update of their condition (S-F02-02); the Receptionist starts a new resident (S-F01-03); the Nurse opens Alerts (S-F03-01) or Chat (S-F04-01) from the sidebar or the tab bar; or the user signs out.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show the Nurse view. For the Receptionist view, the "Cảnh báo" and "Tin nhắn" items of #2 are not shown (on mobile the whole tab bar is gone, since the Receptionist has one destination), #9 and #17–#20 are hidden, and "Thêm người cao tuổi" (#6) appears: in the title row on desktop, fixed at the bottom on mobile.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F01-01-desktop-numbered.png) | ![mobile default](img/S-F01-01-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F01-01-desktop-empty-numbered.png) | ![mobile empty](img/S-F01-01-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F01-01-desktop-loading-numbered.png) | ![mobile loading](img/S-F01-01-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F01-01-desktop-error-numbered.png) | ![mobile error](img/S-F01-01-mobile-error-numbered.png) |
| Success | not drawn: this screen saves nothing (section 4) | not drawn |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F01-01-desktop.png` | `img/S-F01-01-mobile.png` |
| Empty | `img/S-F01-01-desktop-empty.png` | `img/S-F01-01-mobile-empty.png` |
| Loading | `img/S-F01-01-desktop-loading.png` | `img/S-F01-01-mobile-loading.png` |
| Error | `img/S-F01-01-desktop-error.png` | `img/S-F01-01-mobile-error.png` |

Empty images show a search with no match ("Hùng"). Error images show a list that cannot be loaded; the mobile error image also shows the notice banner (#23), which is not tied to the error. An access-denied refusal is described in section 4.

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens), whose values live in [design-tokens.css](../design-tokens.css).

## 3. Element inventory

"—" means the element does not exist in that layout. Labels are shown as they appear in the interface (Vietnamese), with the repository label in brackets.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Top bar | Shell header (`56px`, `colour/surface`): menu button that collapses the sidebar, brand "Diên Hồng · Viện dưỡng lão", account menu (initial, name and role, item "Đăng xuất"); no counters (ui-conventions §3.2) | App bar (`56px`, `colour/surface`): title "Người cao tuổi" (Residents) and the account button (same initial and menu); no counters (§4) | `User Account & Role`: `user.name`, role name of `user.role`; the initial is the given name (last word of `user.name`, "L" for "Lan") on `colour/pink-light` | Yes | none |
| 2 | Main navigation | Sidebar (`240px`, collapses to `64px` icons): Nurse "Người cao tuổi", "Cảnh báo", "Tin nhắn"; Receptionist "Người cao tuổi" only | Tab bar (`64px`) with the same three items, icon and label on each; Nurse only | Counters: "Cảnh báo" = number of `alert` whose `alert.status` is New or Escalated (Alert Log), on `colour/error`; "Tin nhắn" = unread `chat_message` for this user (Chat Message) | Yes | counters hidden at 0; "99+" above 99 |
| 3 | Current item | "Người cao tuổi" on `colour/pink-light`, `colour/primary` text and icon, `3px colour/accent` bar on the left | "Người cao tuổi" tab, same colours, `3px colour/accent` bar on top | Current section | Yes | none |
| 4 | Breadcrumb | "Người cao tuổi › Danh sách" | — | static | Yes (desktop) | none |
| 5 | Title and count | Page title "Danh sách người cao tuổi" (Resident list) + "n người" next to it | Count line under the search field: "n người · tất cả phòng" (the title is in the app bar, #1) | n = residents shown after filters and search; the chosen room on mobile | Yes | the count is hidden while Loading and on Error |
| 6 | New resident | Primary button in the title row | Primary button, full width, fixed at the bottom | label "Thêm người cao tuổi" (New resident) | Receptionist only | none |
| 7 | Reload | Icon button in the title row, accessible name "Tải lại danh sách" (Reload the list) | — (the "Tải lại" button in the error banner, #22, does the same) | static | Yes (desktop) | none |
| 8 | Room filter | Select with the label "Phòng" (Room) | Chip select showing the chosen value; accessible name "Lọc theo phòng" (Filter by room) | "Tất cả phòng" (All rooms) + each `resident.room` in use | Yes | one value |
| 9 | Condition filter | Select with the label "Tình trạng" (Condition); first option "Tất cả" (All) | Chip select; first option "Mọi tình trạng" (Any condition), since the chip has no label | second option "Chưa ghi nhận hôm nay" (No record today: no `condition_record.saved_at` on today's date) | Nurse only | one value |
| 10 | Quick search | Search field joined to #11 | Search field with a magnifier inside | placeholder "Tìm theo tên hoặc mã NCT" (Search by name or resident ID); matches `resident.full_name` and `resident.resident_id` | No | none (SR-004) |
| 11 | Search button | Secondary button joined to #10, accessible name "Tìm" (Search) | — (the "Tìm" key on the phone keyboard) | static | Yes (desktop) | none |
| 12 | Resident list | Table, one row per resident; header row on `colour/surface-secondary` | Card list, one card per resident | residents of the `Resident Profile` data group that match the filters and the search | Yes | none |
| 13 | No. | Column "STT" | — | 1, 2, 3 in the order shown | Yes (desktop) | none |
| 14 | Resident ID | Column "Mã NCT" | Second line of the card, after the room | `resident.resident_id` (BR-01), e.g. "NCT-0102" | Yes | none |
| 15 | Full name | Link, column "Họ tên" | Link, first line of the card | `resident.full_name` | Yes | none |
| 16 | Room | Column "Phòng" | Second line of the card, before the resident ID | "Phòng " + `resident.room` | Yes | none |
| 17 | Current condition | Column "Tình trạng hiện tại" | Third line of the card | `condition_record.condition` of the resident's most recent record; when there is none, *"Chưa ghi nhận"* (desktop) or *"Chưa ghi nhận tình trạng"* (mobile) in `colour/text-tertiary` italics | Nurse only | none |
| 18 | Last update | Column "Cập nhật lần cuối" | Line under the condition | `condition_record.saved_at` (dd/MM/yyyy HH:mm) · `condition_record.nurse_name` of the same record (FR-02-02); when there is none, "–" (desktop) or the line is left out (mobile) | Nurse only | none |
| 19 | View history | Link, column "Thao tác" | Link under #18 | label "Xem lịch sử" (View history) | Nurse only | none |
| 20 | Update condition | Secondary button, column "Thao tác" | Secondary button beside #19 | label "Cập nhật tình trạng" (Update condition) | Nurse only | none |
| 21 | Footer count | "Hiển thị n trên N người cao tuổi" (Showing n of N residents) under the table | — | n shown, N in the data group | Yes (desktop) | none |
| 22 | Message area | Banner above the table | Banner above the cards | Empty: information banner (`colour/info-bg`, info icon) "Không có người cao tuổi nào khớp với “Hùng”. Kiểm tra lại tên hoặc mã NCT." Error: warning banner (`colour/warning-bg`, warning icon) "Chưa tải được danh sách. Kiểm tra kết nối rồi thử lại.", with the button "Tải lại" on mobile. Other messages: section 4 | No | none |
| 23 | Notice banner | — | Information banner above the search field: "Cảnh báo chưa thể gửi tới điện thoại này. Hãy cài ứng dụng lên màn hình chính và cho phép thông báo." (Alerts cannot reach this phone yet. Install the app on the home screen and allow notices.), button "Bật thông báo" (Allow notices) | shown while this phone cannot receive push notices (ADR-005) | Nurse only | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–5, 7–21 (desktop); 1–3, 5, 8–10, 12, 14–20 (mobile), + 23 while notices are off |
| Empty | 1–5, 7–11, 22 (desktop); 1–3, 5, 8–10, 22 (mobile) |
| Loading | 1–5 (no count), 7–11 and #12 as placeholder rows (desktop); 1–3, 8–10 and #12 as placeholder cards (mobile) |
| Error | 1–5 (no count), 7–11, 22 (desktop); 1–3, 8–10, 22 (mobile), + 23 as drawn |
| Success | not applicable |

(#4, #7, #11, #13 and #21 exist on desktop only, #23 on mobile only. #6 is shown for the Receptionist only, so it is not drawn.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Residents ordered by room, then name (SR-003). Desktop: the table, with the row of the resident last opened from this screen on `colour/pink-light` (SR-006); the mockup shows the Nurse with Nguyễn Văn An selected. Mobile: the same residents as cards in the same order, the card last opened on `colour/pink-light`. For a Nurse whose phone cannot receive push notices yet, the notice banner (#23) sits above the search field; "Bật thông báo" asks the phone's permission and the banner disappears once notices are allowed | Screen opened, residents loaded |
| Empty (no data) | No table (desktop) or cards (mobile). Information banner (#22, `colour/info-bg`): "Không có người cao tuổi nào khớp với “Hùng”. Kiểm tra lại tên hoặc mã NCT." (No resident matches “Hùng”. Check the name or the resident ID.) (ui-conventions §5); filters and search stay as typed. When only the filters leave nothing: "Không có người cao tuổi nào khớp với bộ lọc đã chọn." (No resident matches the chosen filters.) (new). When there is no resident at all: for the Receptionist "Chưa có người cao tuổi nào. Hãy thêm người đầu tiên." (No resident yet. Add the first resident.) (new), with #6 still shown; for the Nurse "Chưa có người cao tuổi nào." (No resident yet.) (new) | No resident matches the search or the filters, or the `Resident Profile` data group is empty |
| Loading | Grey placeholders on `colour/surface-secondary` in place of #12: 8 rows on desktop, 5 cards on mobile; the count in #5 is hidden; desktop #7–#11 and mobile #8–#10 are disabled | List being fetched (screen opened, Reload, filter or search changed) |
| Error | Warning banner (#22, `colour/warning-bg`): "Chưa tải được danh sách. Kiểm tra kết nối rồi thử lại." (The list cannot be loaded. Check your connection and try again.) (new); no list and no count. Desktop: Reload (#7) stays enabled. Mobile: the banner has the button "Tải lại". After a refused request (FR-06-03) the user is sent here, the list loads normally and #22 says "Bạn không có quyền dùng chức năng đó. Bạn đã được đưa về màn hình chính." (You do not have access to that function. You are back on your home screen.) (ui-conventions §5, Access denied) until the user leaves the screen | The request for the list failed, or a refused request sent the user home |
| Success / confirmation | Not applicable: this screen saves nothing; S-F01-03 and S-F02-02 show their own confirmation | – |

For a Nurse, the real-time alert pop-up of S-F03-01 can open over this screen in any state, full width on mobile (FR-03-02, Screen List "Modals and overlays"); it is specified with the alert screens.

Messages marked (new) follow the patterns of [ui-conventions](../ui-conventions.md) section 5 but are not listed there yet (open question 5).

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Menu button in the top bar | Desktop | click | Collapses the sidebar from `240px` (icons and labels) to `64px` (icons only), or expands it back | stays |
| 1 | "Đăng xuất" in the account menu | Both | click / tap | Ends the session | S-F00-01 |
| 2 | "Cảnh báo" (sidebar or tab bar) | Both | click / tap (Nurse) | Opens the open alerts ("taps Alerts in the menu") | S-F03-01 |
| 2 | "Tin nhắn" (sidebar or tab bar) | Both | click / tap (Nurse) | Opens the conversations ("taps Chat in the menu") | S-F04-01 |
| 6 | "Thêm người cao tuổi" | Both | click / tap (Receptionist) | Desktop: opens the record dialog, form only (ui-conventions §3.3). Mobile: opens the full-screen form | S-F01-03 |
| 7 | Reload | Desktop | click | Fetches the list again (Loading, then Default or Error) | stays |
| 8, 9 | Room filter, Condition filter | Both | choose a value | List filtered at once; #5 and #21 update; the chosen value stays visible | stays |
| 10, 11 | Quick search, Search button | Desktop | Enter in #10, or click #11 | List filtered by name or resident ID (SR-004); no match gives the Empty state | stays |
| 10 | Quick search | Mobile | "Tìm" (Search) key on the phone keyboard | Same as on desktop | stays |
| 15 | Full name | Both | click / tap | Opens the resident's profile ("selects a resident to view the profile") | S-F01-02 |
| 19 | "Xem lịch sử" | Both | click / tap (Nurse) | Opens the resident's condition records in time order (FR-02-04) ("selects a resident to view the condition history") | S-F02-01 |
| 20 | "Cập nhật tình trạng" | Both | click / tap (Nurse) | Desktop: opens the record dialog with history over this list (ui-conventions §3.3). Mobile: opens the full-screen form ("selects a resident to update the condition") | S-F02-02 |
| 22 | "Tải lại" in the error banner | Mobile | tap | Fetches the list again (Loading, then Default or Error) | stays |
| 23 | "Bật thông báo" | Mobile | tap (Nurse) | Asks the phone's permission for notices; the banner disappears once allowed | stays |
| – | Real-time alert pop-up (system) | Both | a new or repeated alert arrives (Nurse) | Pop-up with sound over this screen (FR-03-02, FR-03-04); "Tiếp nhận cảnh báo" (Acknowledge) records the acknowledgement (FR-03-03) and opens the alert list ("taps the notice") | S-F03-01 |
| – | Push notice on the phone (system) | Mobile | the Nurse taps a push notice while the app is closed | Opens the alert list ("[nurses notified] taps the notice") | S-F03-01 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | The "Cảnh báo" and "Tin nhắn" items of #2 (and the whole mobile tab bar), #9, #17–#20 and #23 are for the Nurse only; #6 is for the Receptionist only. The API Server checks the role on every request; hiding an element is never the only check. | FR-02-02, FR-01-01, ADR-003 |
| SR-002 | #17 and #18 always show the resident's most recent saved condition record; earlier records are listed only on S-F02-01. | FR-02-02, FR-02-03, BR-04 (same rule as for families) |
| SR-003 | Residents are ordered by room, then by given name (the last word of the full name, as Vietnamese lists are ordered), then by the rest of the name, on both layouts; #13 numbers the rows shown, in that order. | `ui-conventions.md` §2 (Row number in a table) |
| SR-004 | The search trims spaces, ignores capitals and Vietnamese diacritics ("hung" finds "Hùng"), and matches any part of the full name or the resident ID. | `ui-conventions.md` §5 (No search match) |
| SR-005 | The applied filters and search text stay visible and are kept when the user comes back from S-F01-02, S-F02-01 or S-F02-02. | `ui-conventions.md` §4 (Filter bar) |
| SR-006 | The row (desktop) or card (mobile) of the resident last opened from this screen is selected (`colour/pink-light`) when the user comes back, so the user finds their place. | `ui-conventions.md` §7.3 |
| SR-007 | "Chưa ghi nhận" is written in words; no state on this screen is shown by colour alone. | `ui-conventions.md` §6, WCAG 2.2 1.4.1 |
| SR-008 | Each counter appears once, on its item of #2, never also in #1. The "Cảnh báo" counter counts alerts that are New or Escalated and disappears at 0; red (`colour/error`) on this screen is used only for that counter. | `ui-conventions.md` §3.2, §4, §7.2 |
| SR-009 | The notice banner (#23) is shown while this phone cannot receive push notices: on iPhone that means the app is not installed on the home screen, on every phone that notices are not allowed. "Bật thông báo" is shown only when the phone can ask for the permission. | ADR-005, FR-03-02 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-00-01 | Home screen of the Receptionist and the Nurse after sign-in |
| FR-01-01 | "Thêm người cao tuổi" starts the creation of a resident profile (S-F01-03) |
| FR-01-02 | The Receptionist selects here the resident whose information will be updated (through S-F01-02) |
| FR-01-03 | Opens the profile of the selected resident |
| FR-02-02 | The Nurse selects here the resident whose condition will be updated; the list shows the time and the nurse's name of the latest record |
| FR-02-04 | "Xem lịch sử" opens the condition history of the resident |
| FR-03-02 | Shows the alert counter; on mobile the notice banner gets push notices working on the nurse's phone; the real-time alert pop-up can open over this screen |
| FR-06-03 | Shows the access-denied message when a refused request sends the user home |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`): sidebar `240px` with labels, which the menu button (#1) collapses to `64px`; content padding `24px`; table text `15px` (ui-conventions §3.1, §7.5). When the window is narrower than the table (at least `880px`), the toolbar wraps and the table keeps its columns and scrolls sideways inside its card.
- Below `768px`, down to `360px`, the screen switches to the mobile layout: the sidebar becomes the tab bar, the title moves to the app bar, the filters become chips, and the table becomes one card per resident (name; room and resident ID; condition; last update; View history and Update condition). Nothing scrolls sideways: a long name wraps, and when #19 and #20 do not fit beside #18 they move to their own line.
- On mobile, #6 is fixed at the bottom and the list has bottom padding equal to the button area, so the last card is never covered (§6). Every mobile target is at least `44 × 44px`; the tab bar shows an icon and a label on every tab.
- Table headers are `<th scope="col">`; every row is at least `48px` tall. The full name, View history and Update condition are reachable with Tab, and their accessible names include the resident ("Cập nhật tình trạng, Nguyễn Văn An"). Counters have text names for screen readers ("2 cảnh báo chưa tiếp nhận").
- Focus shows the `2px colour/primary` ring; hover on a row or card uses `colour/pink-soft`; text contrast is at least `4.5:1` on every background used here (§7.6); zoom stays allowed.

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: How many residents will the list hold, and does it need pages?] | No | Open. Default: no pages; desktop shows all rows with the header row staying visible while scrolling, mobile shows one scrolling list. |
| 2 | [NEEDS CLARIFICATION: Should the list refresh by itself when another nurse saves a condition?] | No | Open. Default: the list is read when the screen opens and on Reload; alerts already arrive in real time. |
| 3 | [NEEDS CLARIFICATION: Does the Receptionist need any condition information on this list?] | No | Open. Default: no; recording conditions belongs to the Nurse (F-02). |
| 4 | [NEEDS CLARIFICATION: What is the format of the resident ID (BR-02)?] | No | Open. Default: "NCT-0101" as drawn, as an example only. |
| 5 | The messages marked (new) in section 4 are not in ui-conventions section 5. | No | Open. Add them at the next revision of the conventions. |

---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID, for both layouts.
- [x] A numbered image exists for the 4 drawn states on desktop and mobile (Success has no screen of its own), and the numbers match the # column of the element inventory.
- [x] Each element has the same # on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-02 and AD-UC-05 is covered by an interaction row.
