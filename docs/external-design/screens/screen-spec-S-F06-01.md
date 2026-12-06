# Screen Spec: S-F06-01 Account management (Desktop + Mobile)

| Field             | Value                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Screen ID         | S-F06-01                                                                                                                 |
| Screen name       | Account management (Tài khoản) - Account list ("Danh sách tài khoản")                                                    |
| Actor             | Admin                                                                                                                    |
| Priority          | Must                                                                                                                     |
| Feature           | F-06 System Administration                                                                                                      |
| Activity diagrams | AD-UC-11 (actions: "Request account management and choose an operation"; "Select an active account and provide the changes"; "Select an active account to deactivate"; "Admin confirm the deactivation"), AD-UC-12 (action: "Identify the account to assign a role to")                                                      |
| Layouts           | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images     | Section 2 (5 states × 2 layouts, each with a numbered version)                                                           |
| Figma frame       | not used (drawn as an HTML wireframe)                                                                                    |
| Status            | Done                                                                                                                     |

## 1. Purpose

**Shown when:** an Admin opens "Tài khoản" from the sidebar (desktop) or the bottom tab bar (mobile), or comes back from S-F06-02 (Create or edit account) or S-F06-03 (Assign role) with "Quay lại". It lists all staff and family accounts and is the starting point for creating, editing, assigning a role to and deactivating an account.

**The user leaves this screen when:** they create an account (S-F06-02), edit an account (S-F06-02), assign a role (S-F06-03), open another Admin destination (S-F06-04 Radar status, S-F06-05 Logs), or sign out (S-F00-01).

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show the Admin view.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F06-01-desktop-numbered.png) | ![mobile default](img/S-F06-01-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F06-01-desktop-empty-numbered.png) | ![mobile empty](img/S-F06-01-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F06-01-desktop-loading-numbered.png) | ![mobile loading](img/S-F06-01-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F06-01-desktop-error-numbered.png) | ![mobile error](img/S-F06-01-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F06-01-desktop-success-numbered.png) | ![mobile success](img/S-F06-01-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F06-01-desktop.png` | `img/S-F06-01-mobile.png` |
| Empty | `img/S-F06-01-desktop-empty.png` | `img/S-F06-01-mobile-empty.png` |
| Loading | `img/S-F06-01-desktop-loading.png` | `img/S-F06-01-mobile-loading.png` |
| Error | `img/S-F06-01-desktop-error.png` | `img/S-F06-01-mobile-error.png` |
| Success | `img/S-F06-01-desktop-success.png` | `img/S-F06-01-mobile-success.png` |

Error images show a network/load failure; an access-denied refusal sends the user back to the role's home screen (FR-06-03). The Empty images show a search with no match ("Hùng"). The Success images show an account deactivated from this screen.

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Menu button | Sidebar toggle (`[=]`) at the left of the top bar | — | Static control | Yes (desktop) | none |
| 2 | Brand | Shell header brand: "Diên Hồng · Viện dưỡng lão" | — | Static text | Yes (desktop) | none |
| 3 | Account menu (mobile: account button) | Top-right menu: avatar initial + signed-in user's full name and role, e.g. "Đỗ Quốc Huy · Admin" (`User Account & Role`) | Account button at the right of the app bar: avatar initial only (e.g. "H") | Signed-in `User Account & Role` | Yes | none |
| 4 | Menu (mobile: tab bar, desktop: sidebar) | Sidebar with 3 Admin items: "Tài khoản" (active, highlighted), "Trạng thái radar", "Nhật ký" | Bottom tab bar with the same 3 items; "Tài khoản" is the active tab | Role destinations (`ui-conventions.md` §3.4) | Yes | none |
| 5 | Breadcrumb | "Tài khoản › Danh sách tài khoản" | — | Path of the current screen | Yes (desktop) | none |
| 6 | Title | Page title "Danh sách tài khoản" | App bar title "Tài khoản" (static, no counters) | Static text | Yes | none |
| 7 | Tạo tài khoản | Primary button in the page header row | Full-width primary button below the filters | Opens S-F06-02 in create mode | Yes | none |
| 8 | Tải lại (Reload) | Secondary button in the page header row, next to #7, in every state | Secondary button below the message (#23), shown in Error only | Re-fetches the account list | Yes (desktop) / No (mobile) | none |
| 9 | Role filter | Drop-down "Vai trò": "Tất cả" + the 5 roles (Admin, Ban giám đốc, Điều dưỡng, Lễ tân, Người nhà). Default "Tất cả" | Same drop-down, half-width, next to #10 | `User Account & Role`.role | No | none (fixed list) |
| 10 | Status filter | Drop-down "Trạng thái": "Tất cả", "Đang hoạt động", "Đã vô hiệu hóa". Default "Tất cả" | Same drop-down, half-width, next to #9 | `User Account & Role`.status | No | none (fixed list) |
| 11 | Search field | Text field, placeholder "Tìm theo tên hoặc tên đăng nhập" | Same field, full width, at the top of the content under the app bar | Matches full name and username | No | Free text, optional |
| 12 | Search button | Button next to #11 | — | Applies the search text | Yes (desktop) | none |
| 13 | Count line | "24 tài khoản · 22 đang hoạt động" (Empty: "0 tài khoản") | Same line above the list | Number of accounts matching the filters · number of them that are active | Yes | none |
| 14 | Account list (mobile: cards, desktop: table) | Table with header: STT, Họ và tên, Tên đăng nhập, Vai trò, Trạng thái, Thao tác. One row per account | One card per account; no header row | All accounts matching the filters and search | Yes | none |
| 15 | STT (No.) | Row number, starting at 1 | — | Position in the list | Yes (desktop) | none |
| 16 | Full name | Table column "Họ và tên" | Card title (bold), status chip (#19) at its right | `User Account & Role`.full_name | Yes | none |
| 17 | Username | Table column "Tên đăng nhập" | Card line "username · role" (with #18) | `User Account & Role`.username | Yes | none |
| 18 | Role | Table column "Vai trò" (e.g. "Điều dưỡng") | Second part of the card line "username · role" | `User Account & Role`.role | Yes | none |
| 19 | Status | Table column "Trạng thái": "Đang hoạt động" or "Đã vô hiệu hóa" | Status chip at the top right of the card, same two labels | `User Account & Role`.status | Yes | none |
| 20 | Sửa | Row action button in "Thao tác" | Button in the card, first of the 3 buttons | Opens S-F06-02 in edit mode for this account | No | none |
| 21 | Gán vai trò | Row action button in "Thao tác" | Button in the card, next to #20 | Opens S-F06-03 for this account | No | none |
| 22 | Vô hiệu hóa tài khoản | Row action button in "Thao tác" | Full-width button under #20 and #21 | Deactivates this account | No | none |
| 23 | Message area | Message under the filters. Empty: info message "Không có tài khoản nào khớp “[search text]”. Kiểm tra tên hoặc tên đăng nhập." Error: warning message "Chưa tải được danh sách tài khoản. Kiểm tra kết nối và thử lại." | Same messages, same position | Empty: the search text typed in #11. Error: API request failure. Last Active Admin: warning message "Không thể vô hiệu hóa Admin cuối cùng đang hoạt động." (section 4, BR-16). | No | none |
| 24 | Loading text | "Đang tải danh sách tài khoản…" above the table | Same text under #7 | Static text | No | none |
| 25 | Loading placeholders | Grey placeholder rows under the table header | Grey placeholder cards | Static | No | none |
| 26 | Deactivated note | In the "Thao tác" cell of the account just deactivated, replaces #20–#22: "Đã vô hiệu hóa lúc 18/11/2026 14:40" | On the card, replaces the buttons: "Đã vô hiệu hóa lúc 18/11/2026 14:40 · không thể đăng nhập" | Deactivation time of the account, `dd/MM/yyyy HH:mm` | No | none |
| 27 | Toast | Dark toast, bottom-right: "Đã vô hiệu hóa tài khoản [username]." (e.g. "nurse03") | Same toast above the tab bar | Username of the deactivated account | No | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–22 (desktop), 3, 4, 6, 7, 9–11, 13, 14 and 16–22 (mobile) |
| Empty | 1–13 and 23 (desktop), 3, 4, 6, 7, 9–11, 13 and 23 (mobile). The list (#14–#22) is not shown |
| Loading | 1–12, 15–19, 24 and 25 (desktop; the table header stays), 3, 4, 6, 7, 9–11, 24 and 25 (mobile). The count line (#13) is hidden |
| Error | 1–12 and 23 (desktop), 3, 4, 6–11 and 23 (mobile, #8 is shown here only). Count line and list are hidden |
| Success | Default + 26 and 27. On the deactivated account, #20–#22 are replaced by #26 and #19 reads "Đã vô hiệu hóa" |

(On mobile, 1, 2, 5, 12 and 15 never appear, and #8 appears in Error only. Accounts that are already deactivated show no #20–#22.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Title, "Tạo tài khoản" and the filters (role, status, search). Below them the count line and the list of accounts with name, username, role, status and the three actions. Desktop: sidebar and a table with a header row. Mobile: bottom tab bar and one card per account. Accounts that are already deactivated show status "Đã vô hiệu hóa" and no actions ("–" in the desktop table). | Screen opened and the account list loaded |
| Empty (no data) | The filters stay, with the search text still in the field. The count line reads "0 tài khoản" and an info message (`colour/info-bg`) says no account matches the search text. The list is not shown. | Loaded list is empty for the current filters and search |
| Loading | Title, buttons and filters stay visible. The text "Đang tải danh sách tài khoản…" and grey placeholders (`colour/surface-secondary`) take the place of the list. On desktop the table header stays. The count line is hidden. | Account list being fetched from API Server (screen opened, filter or search applied, or "Tải lại" used) |
| Error | Title, buttons and filters stay visible. A warning message (`colour/warning-bg`) says the list could not be loaded. Desktop: "Tải lại" is in the page header row as always. Mobile: "Tải lại" appears below the message. Count line and list are hidden. | API request to fetch the account list fails or times out |
| Success / confirmation | The default list with the deactivated account changed: status "Đã vô hiệu hóa", its actions replaced by the note with the deactivation time (#26), and a dark toast (`colour/toast`, auto-dismisses after 4s) "Đã vô hiệu hóa tài khoản [username]." | Admin selects "Vô hiệu hóa tài khoản" on an active account and the API Server confirms it |

**Situations described in words, not drawn:**

- Last Active Admin: the Admin confirms the deactivation of the only Active Admin account (another Admin's own account is never offered, AD-UC-11 A5). The API Server refuses it (BR-16, FR-06-07). The list stays as in Default and nothing changes: the account keeps the status "Đang hoạt động" and its actions, no note #26 and no toast #27 appear. The warning banner (#23) on colour/warning-bg says "Không thể vô hiệu hóa Admin cuối cùng đang hoạt động." (You cannot deactivate the last active Admin.) (new) until the Admin selects another action or reloads the list.

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Menu button (`[=]`) in top bar | Desktop | click | Collapses sidebar from 240px (icons + labels) to 64px (icons only), or expands it back | stays |
| 3 | Account menu (top right) | Desktop | click | Opens dropdown with Sign out | S-F00-01 (on Sign out) |
| 3 | Account button (app bar) | Mobile | tap | Opens the account menu with Sign out | S-F00-01 (on Sign out) |
| 4 | Sidebar item (desktop) / tab (mobile) | Both | click / tap "Trạng thái radar" | Opens the radar status screen | S-F06-04 |
| 4 | Sidebar item (desktop) / tab (mobile) | Both | click / tap "Nhật ký" | Opens the logs screen | S-F06-05 |
| 4 | Sidebar item (desktop) / tab (mobile) | Both | click / tap "Tài khoản" | Already on this screen | stays |
| 7 | "Tạo tài khoản" | Both | click / tap | Desktop: opens the Create or edit account dialog (empty form). Mobile: opens the full-screen form | S-F06-02 |
| 8 | "Tải lại" | Both | click / tap | Re-fetches the account list with the current filters and search | stays (Loading → Default / Empty / Error) |
| 9 | Role filter | Both | choose a value | Re-fetches the list with the new filter | stays (Loading → Default / Empty / Error) |
| 10 | Status filter | Both | choose a value | Re-fetches the list with the new filter | stays (Loading → Default / Empty / Error) |
| 11 | Search field | Both | type text | Keeps the text in the field. Desktop: applied by #12 or Enter. Mobile: applied by the keyboard's search key | stays |
| 12 | Search button | Desktop | click | Re-fetches the list for the text in #11 | stays (Loading → Default / Empty / Error) |
| 20 | "Sửa" | Both | click / tap | Desktop: opens the Create or edit account dialog filled with the account. Mobile: opens the full-screen form | S-F06-02 |
| 21 | "Gán vai trò" | Both | click / tap | Desktop: opens the Assign role dialog for the account. Mobile: opens the full-screen form | S-F06-03 |
| 22 | "Vô hiệu hóa tài khoản" | Both | click / tap | Asks for confirmation in a confirm modal (not drawn). On confirm, deactivates the account and shows Success: status "Đã vô hiệu hóa", note #26 and toast #27. If it is the last Active Admin, the API Server refuses and #23 shows the message of section 4 (BR-16). | stays (Success) |
| 27 | Toast | Both | none (4s) | Dismisses itself | stays |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | The API Server verifies the session token and role permissions before returning account data; only the Admin role can open this screen. Unauthorized requests go back to the role's home screen with an access-denied message. | BR-13, FR-06-03 |
| SR-002 | The role filter, the status filter and the search text work together: the list shows only the accounts that match all three. The search matches the full name and the username. | ui-conventions.md §4 |
| SR-003 | The count line shows the number of accounts in the current result and how many of them are active. When the result is empty it shows "0 tài khoản" only. | FR-06-07 |
| SR-004 | Deactivating an account keeps its row in the list with status "Đã vô hiệu hóa". A deactivated account cannot sign in and has no "Sửa", "Gán vai trò" or "Vô hiệu hóa tài khoản" action. | FR-06-07 |
| SR-005 | "Tạo tài khoản" and "Sửa" open S-F06-02, and "Gán vai trò" opens S-F06-03: a dialog on desktop, a full-screen form on mobile. Returning with "Quay lại" shows this list again. | FR-06-01, FR-06-02, FR-06-03 |
| SR-006 | Dates follow `dd/MM/yyyy HH:mm` (24-hour). Role and status labels are shown in Vietnamese. | `ui-conventions.md` §2 |
| SR-007  | Deactivation always asks for confirmation first; it signs the person out at once and cannot be undone; the account data and history are kept.                                                                                                                 | FR-06-07, AD-UC-11 `D6`                               |
| SR-008  | The signed-in Admin cannot deactivate their own account, and the API Server refuses to deactivate the last active Admin.                                                                                                                                      | open question 8 (AD-UC-11), FR-06-07, BR-16                             |
| SR-009  | The username of a deactivated account stays reserved; an Inactive account is not reactivated.                                                                                                                            | S-F06-02 SR-001, open question 1                      |

## 7. Linked requirements

| FR ID    | What this screen does for it                                                                    |
| -------- | ----------------------------------------------------------------------------------------------- |
| FR-06-01 | Starts account creation with "Tạo tài khoản" (S-F06-02) and shows the new account in the list   |
| FR-06-02 | Starts role assignment with Gán vai trò        |
| FR-06-03 | Restricts the screen to the Admin role |
| FR-06-06 | "Sửa" selects the Active account whose information will change (S-F06-02)                       |
| FR-06-07 | "Vô hiệu hóa tài khoản" deactivates an Active account after confirmation                        |


## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`). Below `768px`, down to `360px`, the screen switches to the mobile layout: no sidebar, no breadcrumb, no brand, no search button and no STT column; an app bar with the account button; a bottom tab bar; one card per account instead of table rows (`ui-conventions.md` §3.1).
- The scrollable area has bottom padding equal to the tab bar height so the last card is not covered (`ui-conventions.md` §6). On mobile the buttons in each card, "Tạo tài khoản" and "Tải lại" are at least `44px` tall (`48px` touch target); the account button meets the `24x24px` minimum (`44x44px` standard); zoom stays enabled.
- Body text contrast is at least `4.5:1` (`colour/text-primary` `#29232A` on `colour/surface` `#FFFFFF` is `15.4:1`). Focus rings are a `2px` `colour/primary` outline offset by `2px` (`ui-conventions.md` §6, §7.6).
- Status chips, messages and the toast never rely on colour alone: the status always has a text label, and messages and the toast have an icon with Vietnamese text (`lang="vi"`).
- On desktop the table header stays visible in Loading so the columns do not jump when the rows arrive.

## 9. Open questions

| #   | Question                                                                                                                                       | Blocking? | Status                                                                                                                                                                              |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Can the Admin reactivate an Inactive account?                                                                                                  | No.       | Open. Default (AD-UC-11 open question 5): no; the Admin creates a new account with a new username, and the old username stays reserved.                                             |
| 2   | May an Admin deactivate their own account or the last active Admin?                                                                            | Yes.      | Clossed. Default: Not their own account, and the API Server refuses to deactivate the last active Admin; another Admin's account may be deactivated. |


---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID, for both layouts.
- [x] A numbered image exists for all 5 states on desktop and mobile, and the numbers match the # column of the element inventory.
- [x] Each element has the same # on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-11 and AD-UC-12 is covered by an interaction row.
