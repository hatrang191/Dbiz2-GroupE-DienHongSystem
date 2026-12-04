# Screen Spec: S-F06-05 Log list with filters (Desktop + Mobile)

| Field             | Value                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Screen ID         | S-F06-05                                                                                                                 |
| Screen name       | Log list with filters                                                                                                    |
| Actor             | Admin                                                                                                                    |
| Priority          | Could                                                                                                                    |
| Feature           | F-06 Administration                                                                                                      |
| Activity diagrams | none: UC-14 has no activity diagram (usage flow: `not needed`)                                                           |
| Layouts           | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images     | Section 2 (4 states × 2 layouts, each with a numbered version; Success is not applicable)                                |
| Figma frame       | not used (drawn as an HTML wireframe)                                                                                    |
| Status            | Done                                                                                                                     |

## 1. Purpose

**Shown when:** an Admin selects "Nhật ký" in the sidebar (desktop) or the tab bar (mobile), or goes on from S-F06-04 (Radar status) with the "Xem nhật ký" button. The screen lists the access and action entries recorded by the system, newest first, and lets the Admin filter them by user and by date (FR-06-12). 

**The user leaves this screen when:** they pick another menu item: "Tài khoản" (S-F06-01) or "Trạng thái radar" (S-F06-04), or sign out from the account menu (S-F00-01). Applying, clearing or reloading the filter keeps the Admin on this screen.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show the Admin view.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F06-05-desktop-numbered.png) | ![mobile default](img/S-F06-05-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F06-05-desktop-empty-numbered.png) | ![mobile empty](img/S-F06-05-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F06-05-desktop-loading-numbered.png) | ![mobile loading](img/S-F06-05-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F06-05-desktop-error-numbered.png) | ![mobile error](img/S-F06-05-mobile-error-numbered.png) |
| Success | Not applicable: this screen saves nothing | Not applicable: this screen saves nothing |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F06-05-desktop.png` | `img/S-F06-05-mobile.png` |
| Empty | `img/S-F06-05-desktop-empty.png` | `img/S-F06-05-mobile-empty.png` |
| Loading | `img/S-F06-05-desktop-loading.png` | `img/S-F06-05-mobile-loading.png` |
| Error | `img/S-F06-05-desktop-error.png` | `img/S-F06-05-mobile-error.png` |
| Success | Not applicable: this screen saves nothing | Not applicable: this screen saves nothing |

Error images show a network/load failure; an access-denied refusal sends the user back to the home screen of their role (FR-06-03).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| #   | Element                                  | Desktop                                                                                                                                                                                                                                                                             | Mobile                                                                                                                                           | Content / data source                                                                                        | Required              | Validation                                             |
| --- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | --------------------- | ------------------------------------------------------ |
| 1   | Menu button                              | `[=]` button in the top bar that collapses the sidebar                                                                                                                                                                                                                              | —                                                                                                                                                | Sidebar toggle                                                                                               | Yes (desktop)         | none                                                   |
| 2   | Brand                                    | Top bar: "Diên Hồng · Viện dưỡng lão"                                                                                                                                                                                                                                               | —                                                                                                                                                | Static brand text                                                                                            | Yes (desktop)         | none                                                   |
| 3   | Account menu (mobile: account button)    | Top bar, right: avatar initial, full name and role (e.g. "Đỗ Quốc Huy · Admin"); opens a dropdown with "Đăng xuất"                                                                                                                                                                  | Account button (circle with the user's initial) at the right of the app bar; opens the same menu                                                 | `User Account & Role`: full name + role                                                                      | Yes                   | none                                                   |
| 4   | Menu (mobile: tab bar, desktop: sidebar) | Sidebar (`ui-conventions.md` §3.4): "Tài khoản", "Trạng thái radar", "Nhật ký". Current item "Nhật ký": `colour/pink-light` fill, `colour/primary` text/icon, 3px `colour/accent` left bar                                                                                          | Tab bar (`64px`) with the same three tabs, icon and label on each; current tab "Nhật ký" with the 3px `colour/accent` bar on top                 | Admin destinations. No counters for the Admin                                                                | Yes                   | none                                                   |
| 5   | Breadcrumb                               | "Nhật ký" above the page card (text of the current page)                                                                                                                                                                                                                            | —                                                                                                                                                | Current section                                                                                              | Yes (desktop)         | none                                                   |
| 6   | Title                                    | Page title "Nhật ký" inside the page card                                                                                                                                                                                                                                           | App bar title "Nhật ký" (`56px`, `colour/surface`), static, no counters                                                                          | Static text                                                                                                  | Yes                   | none                                                   |
| 7   | Reload                                   | Refresh button on the right of the title row; visible in Default, Empty, Loading and Error                                                                                                                                                                                          | Only in Error: "Tải lại" secondary button under the message in the warning banner (#18)                                                          | Re-fetches the log entries with the current filter                                                           | No                    | none                                                   |
| 8   | User filter                              | "Người dùng" field in the filter bar, label above (e.g. `nurse03`)                                                                                                                                                                                                                  | Same field, full width, first in the filter bar                                                                                                  | Username of an existing account (`User Account & Role.username`). Empty = all users ("Tất cả")               | No                    | Optional. Only existing usernames are accepted         |
| 9   | Date filter                              | "Ngày" field in the filter bar, next to #8 (e.g. `18/11/2026`)                                                                                                                                                                                                                      | Same field, full width, below #8                                                                                                                 | Date of the log entry. Empty = all dates ("Tất cả")                                                          | No                    | Optional. Format `dd/MM/yyyy` (`ui-conventions.md` §2) |
| 10  | Log filter                               | Primary button (`colour/primary`, `44px` tall) at the right end of the filter bar                                                                                                                                                                                                   | Full-width primary button under #9 (in the page flow, not fixed: the tab bar stays visible)                                                      | Applies #8 and #9 together                                                                                   | Yes                   | none                                                   |
| 11  | Applied filter                           | Text line under the filter bar: "Đang lọc: nurse03 · 18/11/2026 · 4 mục". A field left empty shows "Tất cả"                                                                                                                                                                         | Same line under #10                                                                                                                              | Current filter and the number of entries found (`n mục`). The count is hidden in Loading and Error           | Yes                   | none                                                   |
| 12  | Clear filter                             | Text/secondary button at the right of #11                                                                                                                                                                                                                                           | Same button, same row as #11, right side                                                                                                         | Clears #8 and #9 and shows all entries                                                                       | Yes                   | none                                                   |
| 13  | Date heading                             | —                                                                                                                                                                                                                                                                                   | Heading above each group of entries (e.g. "18/11/2026"), `dd/MM/yyyy`                                                                            | Date of the entries below it                                                                                 | Yes (mobile, Default) | none                                                   |
| 14  | Log list (mobile: list, desktop: table)  | Data table in the page card: header row on `colour/surface-secondary`, rows at least `48px`; columns Thời gian, Người dùng, Thao tác; newest first; scrolls sideways inside its card when the window is narrower than the table                                                     | List of entries grouped under date headings (#13), newest first; each entry has the time and action on the first line and the user on the second | Log entries from the API Server (FR-06-12), recorded by FR-06-13. Entries are read-only and have no row link | Yes (Default)         | none                                                   |
| 15  | Time                                     | Column "Thời gian": date and time `dd/MM/yyyy HH:mm` (e.g. "18/11/2026 14:35")                                                                                                                                                                                                      | First part of the first line: time `HH:mm` (e.g. "14:35")                                                                                        | Time of the log entry                                                                                        | Yes                   | formats from `ui-conventions.md` §2                    |
| 16  | User                                     | Column "Người dùng": `username · full name` (e.g. "nurse03 · Lê Thị Hoa")                                                                                                                                                                                                           | Second line of the entry: `username · full name`                                                                                                 | `User Account & Role.username` · `User Account & Role.full_name` of the person who signed in or acted        | Yes                   | none                                                   |
| 17  | Action                                   | Column "Thao tác": action text (e.g. "Đóng cảnh báo", "Tiếp nhận cảnh báo", "Cập nhật tình trạng", "Đăng nhập")                                                                                                                                                                     | Second part of the first line, after the time                                                                                                    | Action recorded in the log entry                                                                             | Yes                   | none                                                   |
| 18  | Message area                             | Banner under the filter bar, in place of the table. Empty: info banner (`colour/info-bg`) "Không có mục nhật ký nào của nurse03 ngày 17/11/2026. Chọn ngày hoặc người dùng khác." Error: warning banner (`colour/warning-bg`) "Chưa tải được nhật ký. Kiểm tra kết nối và thử lại." | Same banners under #12. In Error the banner also holds the "Tải lại" button (#7)                                                                 | Empty: user and date from #8 and #9; the sentence adapts when only one of them is set. Error: no data        | No                    | none                                                   |
| 19  | Loading placeholders                     | Grey rows (`colour/surface-secondary`) under the table header; the header cells (#15–#17) stay visible                                                                                                                                                                              | Grey placeholder blocks in place of the entries; no date heading                                                                                 | Shown while entries are fetched                                                                              | No                    | none                                                   |

Which elements appear in which state:

| State | Desktop | Mobile |
|---|---|---|
| Default | 1–12, 14–17 | 3, 4, 6, 8–17 |
| Empty | 1–12, 18 | 3, 4, 6, 8–12, 18 |
| Loading | 1–12, 15–17 (table header only), 19 | 3, 4, 6, 8–12, 19 |
| Error | 1–12, 18 | 3, 4, 6, 7, 8–12, 18 |
| Success | Not applicable: this screen saves nothing | Not applicable: this screen saves nothing |

(On mobile, 1, 2 and 5 never appear. #13 appears on mobile in Default only. #7 appears on mobile in Error only.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Filter bar (#8, #9, #10), the applied filter line with the number of entries (#11) and "Bỏ lọc" (#12), then the log entries, newest first. Desktop: a table with Thời gian, Người dùng and Thao tác. Mobile: a list grouped under date headings, each entry with the time and action and the user below. | Screen opened and log data loaded, or a filter applied (FR-06-12) |
| Empty (no data) | The filter bar and the applied filter line ("… · 0 mục") stay. An info banner (`colour/info-bg`) replaces the list and tells the Admin that no entry matches and to choose another date or user. | No log entry matches the user and date in the filter |
| Loading | The filter bar and the applied filter line (without the count) stay. Grey skeleton placeholders (`colour/surface-secondary`) replace the entries. On desktop the table header stays visible; on mobile only the placeholders show. | Log entries being fetched from the API Server: screen opened, "Lọc nhật ký", "Bỏ lọc" or "Tải lại" used |
| Error | The filter bar and the applied filter line (without the count) stay. A warning banner (`colour/warning-bg`) with the message replaces the list. Desktop: reload button next to the title (#7). Mobile: "Tải lại" button inside the banner. | API request to fetch the logs fails or times out |
| Success / confirmation | Not applicable: this screen saves nothing | — |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Menu button (`[=]`) in top bar | Desktop | click | Collapses the sidebar from 240px (icons + labels) to 64px (icons only), or expands it back | stays |
| 3 | Account menu / account button | Both | click / tap | Opens the account menu with "Đăng xuất" | S-F00-01 (on Sign out) |
| 4 | Menu item "Tài khoản" | Both | click / tap | Opens the account list | S-F06-01 |
| 4 | Menu item "Trạng thái radar" | Both | click / tap | Opens the radar status list | S-F06-04 |
| 4 | Menu item "Nhật ký" (current) | Both | click / tap | Nothing changes; the item is already current | stays |
| 7 | "Tải lại" | Desktop: click · Mobile: tap (Error only) | click / tap | Re-fetches the log entries with the current filter | stays (Loading → Default/Empty/Error) |
| 8 | User filter | Both | choose or enter a user | Shows the value in the field; the list does not change until #10 is used | stays |
| 9 | Date filter | Both | choose or enter a date | Shows the value in the field; the list does not change until #10 is used | stays |
| 10 | "Lọc nhật ký" | Both | click / tap | Fetches the entries of the chosen user and date; updates the applied filter line (#11) | stays (Loading → Default/Empty/Error) |
| 12 | "Bỏ lọc" | Both | click / tap | Empties #8 and #9 and fetches all entries; the applied filter line shows "Tất cả" | stays (Loading → Default/Empty/Error) |

Log entries (#14–#17) have no row action: the Admin can only read them.

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Only the Admin role can open the logs. The API Server verifies the session token and the role on every request; any other role is sent back to the home screen of its role with an access-denied message. | FR-06-03, `ui-conventions.md` §3.4 |
| SR-002 | The screen lists access and action entries, newest first. Each entry shows the time, the user (`username · full name`) and the action. | FR-06-12, FR-06-13 |
| SR-003 | The Admin can filter by user (#8) and by date (#9). Both filters are optional and work together; an empty filter means "all". A filter is applied only when "Lọc nhật ký" (#10) is used, and "Bỏ lọc" (#12) clears both. | FR-06-12 |
| SR-004 | The applied filter stays visible above the list (#11). It shows the number of entries (`n mục`) only when the entries are loaded (Default, Empty); in Loading and Error the count is hidden. | `ui-conventions.md` §4 (Filter bar) |
| SR-005 | The screen is read-only: it saves, edits and deletes nothing. For this reason it has no Success state. | FR-06-12 |
| SR-006 | Dates follow `dd/MM/yyyy`, times `HH:mm` (24-hour). Desktop shows date and time together (`dd/MM/yyyy HH:mm`); mobile shows the date once in a heading and `HH:mm` on each entry. | `ui-conventions.md` §2 |
| SR-007 | Load errors use `colour/warning`, never `colour/error`, which is kept for resident alerts. The message tells what happened and offers a retry. | `ui-conventions.md` §4, §5 |

## 7. Linked requirements

| FR ID    | What this screen does for it                                                                                      |
| -------- | ----------------------------------------------------------------------------------------------------------------- |
| FR-06-12 | Lists access and action entries and filters them by user and date                                                 |
| FR-06-13 | Shows the entries it records (user, action, time); this screen only reads them                                    |
| FR-06-03 | Restricts the screen to the Admin role and returns other roles to their home screen with an access-denied message |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`): top bar, sidebar, filter bar and table in one page card. Below `768px`, down to `360px`, the screen switches to the mobile layout: no sidebar, app bar with the account button, tab bar at the bottom, stacked filter fields and a list of entries grouped by date (`ui-conventions.md` §3.1, §3.5).
- On desktop the table scrolls sideways inside its card when the window is narrower than the table. The "Lọc nhật ký" button on mobile is in the page flow and not fixed at the bottom, because the tab bar stays visible.
- Targets (buttons, tabs, "Bỏ lọc", "Tải lại") are at least `24x24px`; primary button and tab bar items at least `44px` tall; zoom stays enabled (`ui-conventions.md` §6).
- Body text contrast is at least `4.5:1` (`colour/text-primary` `#29232A` on `colour/surface` `#FFFFFF` is `15.4:1`). Table headers are real header cells (`<th scope="col">`). Focus rings are a `2px` `colour/primary` outline offset by `2px` (`ui-conventions.md` §6, §7.6).
- Banners never rely on colour alone: the info banner has an info icon and the warning banner a warning triangle, each with Vietnamese text (`lang="vi"`).

## 9. Open questions

| #   | Question                                                                                                                                                            | Blocking? | Status                                                                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | --------------------------------------------------------------------------------- |
| 1   | [NEEDS CLARIFICATION: Is the "Người dùng" filter a list of existing usernames to choose from, or a field where the Admin types a username?]                         | No        | Open. Default: one field that accepts an existing username; empty means "Tất cả". |
| 2   | [NEEDS CLARIFICATION: Should the list be paged or limited when a day has many entries?]                                                                             | No        | Open. Default: show all entries of the filter, newest first.                      |

---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID, for both layouts.
- [x] A numbered image exists for the 4 applicable states (Default, Empty, Loading, Error) on desktop and mobile, and the numbers match the # column of the element inventory. Success is marked "Not applicable: this screen saves nothing".
- [x] Each element has the same # on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in (Success as "Not applicable").
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List. UC-14 has no activity diagram, so there are no AD actions to cover.
