# Screen Spec: S-F06-02 Create or edit account (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F06-02 |
| Screen name | Create or edit account (Tạo / Sửa tài khoản) |
| Actor | Admin |
| Priority | Must |
| Feature | F-06 System Administration |
| Activity diagrams | AD-UC-11 (actions: "Provide account information and, for a family account, the resident or residents to link"; "Adjust account information"; "Select an active account and provide the changes") |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (5 states × 2 layouts, each with a numbered version) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** an Admin selects "Tạo tài khoản" (create mode, empty form) or "Sửa" on an account row (edit mode, form filled with that account) on S-F06-01. The Admin fills in the account details and saves them.

**The user leaves this screen when:** the account is saved and they click "Quay lại" (Back), [x] or press the browser Back button ("[account saved] taps Back"), or they click "Hủy" (Cancel) ("taps Cancel"), or press Esc; all return to S-F06-01.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show the Admin view. 

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F06-02-desktop-numbered.png) | ![mobile default](img/S-F06-02-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F06-02-desktop-empty-numbered.png) | ![mobile empty](img/S-F06-02-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F06-02-desktop-loading-numbered.png) | ![mobile loading](img/S-F06-02-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F06-02-desktop-error-numbered.png) | ![mobile error](img/S-F06-02-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F06-02-desktop-success-numbered.png) | ![mobile success](img/S-F06-02-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F06-02-desktop.png` | `img/S-F06-02-mobile.png` |
| Empty | `img/S-F06-02-desktop-empty.png` | `img/S-F06-02-mobile-empty.png` |
| Loading | `img/S-F06-02-desktop-loading.png` | `img/S-F06-02-mobile-loading.png` |
| Error | `img/S-F06-02-desktop-error.png` | `img/S-F06-02-mobile-error.png` |
| Success | `img/S-F06-02-desktop-success.png` | `img/S-F06-02-mobile-success.png` |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Back (mobile) / Close [x] (desktop) | Close button `[x]` at the right of the dialog title row | Back arrow at the left of the app bar | Static control | Yes | none |
| 2 | Title | Dialog title row: "Tạo tài khoản" (create) or "Sửa tài khoản: [full name]" (edit) | App bar title, same text | Static text; in edit mode the account's full name | Yes | none |
| 3 | Required note | Line "* bắt buộc" at the top of the form | Same line at the top of the form | Static text. The `*` is `colour/text-primary`, never red | Yes | none |
| 4 | Họ và tên | Label "Họ và tên *" and a text field (44px), placeholder "Nhập họ và tên" | Same, full width | `User Account & Role`.full_name | Yes | Must not be empty |
| 5 | Tên đăng nhập | Label "Tên đăng nhập *" and a text field, placeholder "Nhập tên đăng nhập" (Enter the username.). Edit mode: read-only, with the hint "Không đổi được tên đăng nhập." (The username cannot be changed.) | Same, full width | `User Account & Role`.username | Yes | Must not be empty ("Nhập tên đăng nhập."). Must not already be used by another account (message in #15: "Tên đăng nhập này đã được dùng. Chọn tên khác.") |
| 6 | Số điện thoại | Label "Số điện thoại" (no `*`) and a text field, placeholder "0000.000.000" | Same, full width | `User Account & Role`.phone | No | If filled: 10 digits in groups 4.3.3 with dots, e.g. "0912.345.678" ("Nhập số điện thoại gồm 10 chữ số.") |
| 7 | Mật khẩu | Label "Mật khẩu *" and a masked text field, placeholder "Nhập mật khẩu" (Enter the password.). Edit mode: label "Mật khẩu mới" | Same, full width | Password of the account (never shown after saving) | Yes (create) | Must not be empty ("Nhập mật khẩu.") |
| 8 | Show password | Icon button at the right end of #7; toggles "Hiện mật khẩu" / "Ẩn mật khẩu" | Same | Static control | Yes | none |
| 9 | Vai trò | Label "Vai trò *" and a drop-down, placeholder "Chọn vai trò" (Choose a role.). Edit mode: read-only, with the hint "Đổi vai trò ở màn hình Gán vai trò." (Change the role on the Assign role screen.) | Same, full width | `User Account & Role`.role. Options: Admin, Ban giám đốc, Điều dưỡng, Lễ tân, Người nhà | Yes | A role must be chosen ("Chọn vai trò.") |
| 10 | Linked residents label | Label "Người cao tuổi được liên kết *", shown only when #9 is "Người nhà" | Same | Static text | Yes (for Người nhà) | none |
| 11 | Resident search | Text field, placeholder "Tìm theo tên hoặc mã NCT". Choosing a result adds a chip (#12) | Same, full width | Matches resident full name and Resident ID | Yes (for Người nhà) | At least one resident must be linked (message in #15: "Chọn ít nhất một người cao tuổi cho tài khoản người nhà.") |
| 12 | Resident chip | One chip per linked resident: "Nguyễn Văn An · Phòng 204" (full name · room) | Same | Linked resident (full name, room) | No | none |
| 13 | Hủy | Secondary button, bottom right of the dialog, left of #14 | Secondary button in the fixed bottom area, above #14 | Static control | Yes | none |
| 14 | Lưu tài khoản | Primary button, bottom right of the dialog. While saving it reads "Đang lưu…" and is disabled | Primary button, full width, fixed at the bottom of the screen. Same "Đang lưu…" | Saves the account | Yes | none |
| 15 | Inline field error | Under the field that failed: 2px `colour/warning` edge and a message on `colour/warning-bg`. One message per field | Same | Validation of #4, #5, #6, #7, #9, #11 | No | none |
| 16 | Quay lại | Secondary button at the bottom right of the dialog, replaces #13 and #14 | Button in the bottom area, replaces #13 and #14 | Static control | Yes | none |
| 17 | Toast | Dark toast: "Đã tạo tài khoản family012 cho Trần Thị Mai." | Same toast above the bottom area | Username and full name of the saved account | No | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–14 |
| Empty | 1–9, 13 and 14. The role is not chosen yet, so #10–#12 shown in create and edit mode when the role is Người nhà; in edit mode a chip can be added or removed, at least one stays. |
| Loading | 1–14. #14 reads "Đang lưu…" and is disabled |
| Error | 1–11, 13, 14 and 15. #15 appears under #5 and under #11. #12 is hidden (no resident chosen) |
| Success | 1–10, 12, 16 and 17. #13, #14 and #11 are hidden; the form shows the saved values |

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | The form with all fields filled: full name, username, phone, masked password, role "Người nhà", the linked-residents label, the resident search and one chip. "Hủy" and "Lưu tài khoản" at the bottom. | The Admin has filled in the form and not saved yet (create), or opens an account with "Sửa" (edit) |
| Empty (no data) | The blank form of a new account: all fields show their placeholders and the role shows "Chọn vai trò". The linked-residents part is hidden. | The Admin selects "Tạo tài khoản" on S-F06-01 |
| Loading | The filled form stays. "Lưu tài khoản" changes to "Đang lưu…" and is disabled. | The Admin selects "Lưu tài khoản" and the API Server is saving |
| Error | The form keeps what the Admin typed. Under each field that failed, an inline error (`colour/warning`): "Tên đăng nhập này đã được dùng. Chọn tên khác." under the username, "Chọn ít nhất một người cao tuổi cho tài khoản người nhà." under the resident search. The account is not saved. | The Admin selects "Lưu tài khoản" and a rule fails (SR-002, SR-003, SR-004) |
| Success / confirmation | The form shows the saved values, "Hủy" and "Lưu tài khoản" are replaced by "Quay lại", and a dark toast (`colour/toast`, auto-dismisses after 4s) says "Đã tạo tài khoản family012 cho Trần Thị Mai." | The API Server confirms the account is saved |

## 5. Interactions and navigation

| #   | Element         | Layout  | User action                | System response                                                                                           | Goes to screen                    |
| --- | --------------- | ------- | -------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------- |
| 1   | Close `[x]`     | Desktop | click, or Esc              | Closes the dialog. If the form has unsaved changes, first asks "Close without saving?" in a confirm modal | S-F06-01                          |
| 1   | Back arrow      | Mobile  | tap                        | Same as above                                                                                             | S-F06-01                          |
| 8   | Show password   | Both    | click / tap                | Shows or hides the password text                                                                          | stays                             |
| 9   | Vai trò         | Both    | choose a role              | If the role is "Người nhà", shows #10–#12. For any other role, hides them                                 | stays                             |
| 11  | Resident search | Both    | type, then choose a result | Adds the resident as a chip (#12); clears the field                                                       | stays                             |
| 13  | Hủy             | Both    | click / tap                | Closes the screen without saving. If the form has unsaved changes, first asks "Close without saving?"     | S-F06-01                          |
| 14  | Lưu tài khoản   | Both    | click / tap                | Checks the form (SR-002 to SR-004). If a rule fails: Error. If not: Loading, then Success                 | stays (Loading → Success / Error) |
| 16  | Quay lại        | Both    | click / tap                | Closes the screen; the list shows the new or updated account                                              | S-F06-01                          |
| 17  | Toast           | Both    | none (4s)                  | Dismisses itself                                                                                          | stays                             |

## 6. Screen-level rules

| Rule ID | Rule                                                                                                                                                                                                                                  | Source                                 |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| SR-001  | The API Server verifies the session token and role permissions before showing or saving account data; only the Admin role can use this screen. Unauthorized requests go back to the role's home screen with an access-denied message. | BR-13, FR-06-03                     |
| SR-002  | The username must be unique. When another account already has it, the account is not saved and #15 appears under #5.                                                                                                                  | FR-06-04                               |
| SR-003  | An account with the role "Người nhà" must be linked to at least one resident. Without one, the account is not saved and #15 appears under #11. #10–#12 are shown only for this role.                                                  | FR-06-04                               |
| SR-004  | Full name, username, password and role are required. The phone number is optional, but when it is filled it has 10 digits. Each failed field shows its own message in #15.                                                            | FR-06-04                               |
| SR-005  | In edit mode the username cannot be changed and the role is changed on S-F06-03, not here. Both fields are read-only and show a hint.                                                                                                 | FR-06-06                               |
| SR-006  | Closing the screen with Esc, `[x]`, Back or "Hủy" while the form has unsaved changes first asks "Close without saving?".                                                                                                              | `ui-conventions.md` §3.3, §5           |
| SR-007  | Account changes are traced in the Logs (S-F06-05), not on this screen.                                                                                                                                                                | `ui-conventions.md` §3.3, FR-06-08               |
| SR-008  | Phone numbers follow 4.3.3 with dots (0912.345.678). Residents are shown as full name · room ("Nguyễn Văn An · Phòng 204").                                                                                                           | `ui-conventions.md` §2                 |
| SR-009  | When saving fails because of the network, nothing is saved and the form keeps what was entered.                                                                                                                                       | ui-conventions §5                      |
| SR-010  | Errors are shown by text and icon as well as colour (colour/warning, never colour/error, which is for resident alerts).                                                                                                               | ui-conventions §4, §6 (WCAG 2.2 1.4.1) |

## 7. Linked requirements

| FR ID    | What this screen does for it                                                                                                                                                     |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-06-01 | Creates the account and confirms it with a toast                                                                                                                     |
| FR-06-03 | Only the Admin reaches this screen; any other user gets the access-denied message                                                                                                |
| FR-06-04 | Checks that the username is unique, that required fields are filled and that a family account has a linked resident |
| FR-06-05 | Links a family account to the selected residents                                                                                                                                 |
| FR-06-06 | Edits an account (username and role read-only) and confirms the saved account                                                                                                    |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`). The screen is a record dialog, form only: one column of fields, up to `640px` wide (`size/dialog-form`), radius `12px`, `shadow/dialog`, with `colour/scrim` behind it. It has its own URL and the browser Back button closes it (`ui-conventions.md` §3.3).
- Below `768px`, down to `360px`, the screen is full screen: an app bar with Back and the title, one column of fields, no tab bar, and the primary button fixed at the bottom. The screen has bottom padding equal to the button area so the fixed button never covers a field (`ui-conventions.md` §3.1, §6).
- Fields and buttons are `44px` tall. Field edges are `colour/border-strong`; a field with an error has a `2px` `colour/warning` edge. Text contrast is at least `4.5:1` (`colour/text-primary` on `colour/surface` is `15.4:1`; `colour/warning` on `colour/warning-bg` is `4.5:1`, so the message is never smaller than `14px`).
- The dialog keeps keyboard focus inside while open, returns focus to the button that opened it (S-F06-01) and closes with Esc, asking first when there are unsaved changes. Every control shows a `2px` `colour/primary` focus ring (`ui-conventions.md` §6).
- Errors never rely on colour alone: each has a message under its field, in Vietnamese (`lang="vi"`). The required mark `*` is not red.

## 9. Open questions

| #   | Question                                                                                                                                                                 | Blocking? | Status                                                                                                                                                                                                |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | [NEEDS CLARIFICATION: Are there password rules (minimum length), a message for an empty full name, and a message when the connection fails while saving? None is drawn.] | No        | Open. Default: only "not empty" for the password; "Enter the full name." as for residents; a network failure shows "Not saved yet. Check your connection and try again."                              |
| 2   | [NEEDS CLARIFICATION: Which residents can be linked? May one resident have several family accounts, and can the links of an existing family account be changed later?]   | No        | Closed. Default: all residents of the Resident Profile; a resident may have several family accounts; changing links after creation is is allowed in edit mode (FR-06-05, FR-06-06)|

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
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-11 is covered by an interaction row.
