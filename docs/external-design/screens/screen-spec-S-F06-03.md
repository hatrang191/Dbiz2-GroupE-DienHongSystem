# Screen Spec: S-F06-03 Assign role to account (Desktop + Mobile)

| Field             | Value                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Screen ID         | S-F06-03                                                                                                                 |
| Screen name       | Assign role to account                                                                                                   |
| Actor             | Admin                                                                                                                    |
| Priority          | Must                                                                                                                     |
| Feature           | F-06 Administration                                                                                                      |
| Activity diagrams | AD-UC-12 (assign role-based permissions: actions "Role assigned" and "Role outside the permitted scope")                 |
| Layouts           | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images     | Section 2 (5 states × 2 layouts, each with a numbered version)                                                           |
| Figma frame       | not used (drawn as an HTML wireframe)                                                                                    |
| Status            | Done                                                                                                                     |

## 1. Purpose

**Shown when:** an Admin selects "Gán vai trò" on an account in S-F06-01 (Account list), on a table row (desktop) or on an account card (mobile). Desktop: the screen opens as a record dialog (form only, `640px`) over the account list. Mobile: it opens as a full screen.

**The user leaves this screen when:** they cancel or close it (Hủy, [x] on desktop, Back arrow on mobile) and return to S-F06-01 without changes, or they have assigned the role and select "Quay lại" to return to S-F06-01, where the account now shows its new role.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show the Admin view.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F06-03-desktop-numbered.png) | ![mobile default](img/S-F06-03-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F06-03-desktop-empty-numbered.png) | ![mobile empty](img/S-F06-03-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F06-03-desktop-loading-numbered.png) | ![mobile loading](img/S-F06-03-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F06-03-desktop-error-numbered.png) | ![mobile error](img/S-F06-03-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F06-03-desktop-success-numbered.png) | ![mobile success](img/S-F06-03-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F06-03-desktop.png` | `img/S-F06-03-mobile.png` |
| Empty | `img/S-F06-03-desktop-empty.png` | `img/S-F06-03-mobile-empty.png` |
| Loading | `img/S-F06-03-desktop-loading.png` | `img/S-F06-03-mobile-loading.png` |
| Error | `img/S-F06-03-desktop-error.png` | `img/S-F06-03-mobile-error.png` |
| Success | `img/S-F06-03-desktop-success.png` | `img/S-F06-03-mobile-success.png` |

Error images show a role outside the Admin's permitted scope (AD-UC-12 S5). A network failure uses the same message area (#10) with the "Not saved yet" message (section 4).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Back / Close | Close `[x]` at the right of the dialog title row | Back arrow (`←`) at the left of the app bar (`56px`, `colour/surface`) | Path back to S-F06-01. Esc and `[x]` ask first when a role has been chosen but not saved (`ui-conventions.md` §3.3, §5) | Yes | none |
| 2 | Title | Dialog title: "Gán vai trò: " + `User Account & Role.full_name` | App bar title: same text | `User Account & Role.full_name` | Yes | none |
| 3 | Required note | "* bắt buộc" on top of the form, `colour/text-primary` (`ui-conventions.md` §3.6) | Same, on top of the form | Static text | Yes | none |
| 4 | Account summary | Block under the note: full name (bold), then `username` + " · " + phone | Same block, single column | `User Account & Role.full_name`, `username`, `phone` in `4.3.3` dot format (e.g. "nurse03 · 0905.112.233"). Read-only | Yes | formats from `ui-conventions.md` §2 |
| 5 | Current role | Line "Vai trò hiện tại: " + current role (e.g. "Điều dưỡng"), read-only | Same line | `User Account & Role.role`. After a successful save it shows the new role | Yes | none |
| 6 | Role options | Field "Vai trò mới *": single-choice list of roles, one option per line. The current role carries the tag "Hiện tại". The chosen option is on `colour/pink-light` with a `1px colour/primary` edge | Same list, full width, options at least `44px` tall | Roles the signed-in Admin may assign (e.g. Lễ tân, Điều dưỡng, Người nhà, Ban giám đốc), loaded from the API Server. While loading it shows the text "Đang tải các vai trò bạn được gán…" instead of the options | Yes | Exactly one role must be chosen. If none is chosen on submit, #10 shows "Chọn vai trò." Only roles in the loaded list can be chosen (otherwise S5, see #10) |
| 7 | Information banner | Banner (`colour/info-bg`, info icon in `colour/info`) under #6: "Vai trò mới thay thế vai trò hiện tại và toàn bộ quyền của vai trò đó." Always visible | Same banner, under #6 | Static text (FR-06-02, `ui-conventions.md` §5 "Role replaces permissions") | Yes | none |
| 8 | Hủy | Secondary button, bottom right of the dialog, left of #9 | Secondary button in the fixed bottom bar, left of / above #9 | Cancels without saving | Yes | none |
| 9 | Gán vai trò | Primary button, bottom right of the dialog (one primary per screen) | Primary button in the fixed bottom bar (`44px+` tall, `colour/primary`) | Saves the chosen role for the account | Yes | Disabled while the role list is loading |
| 10 | Message area | Warning banner (`colour/warning-bg`, warning icon) between the title row and the form, only in Error | Same banner under the app bar, only in Error | Role outside the permitted scope: "Bạn không thể gán vai trò này. Chọn vai trò khác." No role chosen: "Chọn vai trò." Network failure: "Chưa lưu được. Kiểm tra kết nối và thử lại." | No | none |
| 11 | Quay lại | Secondary button at the bottom right of the dialog; replaces #8 and #9 in Success | Button in the fixed bottom bar; replaces #8 and #9 in Success | Returns to the account list | No | none |
| 12 | Toast | Dark toast (`colour/toast`, white text and check mark) at the bottom of the dialog, left of #11 | Dark toast above #11 | "Đã gán vai trò " + new role + " cho " + `username` (e.g. "Đã gán vai trò Lễ tân cho nurse03."). Disappears after 4 seconds | No | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–9 |
| Empty | 1–9 (same as Default: no new role chosen yet) |
| Loading | 1–9, but #6 shows the loading text instead of the role options and #9 is disabled |
| Error | 1–10 |
| Success | 1–7, 11, 12 (#8 and #9 replaced by #11; the "Hiện tại" tag in #6 moves to the new role) |

## 4. States

| State                  | What the user sees                                                                                                                                                                                                                                                                                                                            | Trigger                                                                                                                            |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Default                | The account summary (name, username, phone), the current role, the list of roles with the current one tagged "Hiện tại", the information banner and the two buttons Hủy and Gán vai trò. No new role is chosen yet. Desktop: form-only dialog, `640px` wide, over the account list. Mobile: full screen with the buttons fixed at the bottom. | Admin selected "Gán vai trò" on an account in S-F06-01 and the roles loaded (FR-06-02)                                             |
| Empty (no data)        | Same as Default: the account always has a current role, so there is no empty list. The state means that no new role is chosen yet and nothing is saved.                                                                                                                                                                                       | Screen opened, no option selected                                                                                                  |
| Loading                | Title, account summary, current role, banner and buttons stay visible. #6 shows "Đang tải các vai trò bạn được gán…" in place of the options; #9 is disabled.                                                                                                                                                                                 | The roles the Admin may assign are being fetched from the API Server                                                               |
| Error                  | Default view plus a warning banner (`colour/warning-bg`): "Bạn không thể gán vai trò này. Chọn vai trò khác." The chosen option stays visible and the Admin can choose another role or cancel. Nothing is saved. A network failure shows "Chưa lưu được. Kiểm tra kết nối và thử lại." in the same place.                                     | The API Server refuses a role outside the Admin's permitted scope (AD-UC-12 S5), no role is chosen on submit, or the request fails |
| Success / confirmation | #5 and #6 show the new role (the "Hiện tại" tag moves to it). A dark toast (`colour/toast`, auto-dismisses after 4s) says "Đã gán vai trò Lễ tân cho nurse03." The buttons Hủy and Gán vai trò are replaced by "Quay lại".                                                                                                                    | The API Server saved the role and granted its permissions (FR-06-02, AD-UC-12 S4)                                                  |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Close `[x]` | Desktop | click | Closes the dialog. If a role is chosen and not saved, asks first with the confirm modal "Close without saving?" (`ui-conventions.md` §5). Esc does the same | S-F06-01 |
| 1 | Back arrow (`←`) | Mobile | tap | Returns to the account list. If a role is chosen and not saved, asks first with the same confirm modal | S-F06-01 |
| 6 | Role option | Both | click / tap | Selects that role (one at a time) and highlights it with `colour/pink-light`; any message in #10 is cleared | stays |
| 8 | Hủy | Both | click / tap | Closes the screen without saving (asks first when a role is chosen) | S-F06-01 |
| 9 | Gán vai trò | Both | click / tap | Checks that a role is chosen, then sends the assignment to the API Server. Role accepted: Success, the account gets the permissions of the new role. Role outside the permitted scope: Error with "Bạn không thể gán vai trò này. Chọn vai trò khác." Network failure: Error with "Chưa lưu được. Kiểm tra kết nối và thử lại." | stays (Default → Success/Error) |
| 11 | Quay lại | Both | click / tap | Returns to the account list, which shows the new role of the account | S-F06-01 |
| 12 | Toast | Both | none (auto-dismiss) | Disappears after 4 seconds | stays |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Only a signed-in Admin can open this screen. The API Server checks the session token and the role on every request; any other role is sent back to the home screen of its role with the access-denied message. | FR-06-03, BR-13 |
| SR-002 | The new role replaces the current role and all of its permissions (one role per account). The information banner (#7) is always visible so the Admin sees the consequence before saving. | FR-06-02, BR-14, BR-15 |
| SR-003 | The list of roles (#6) contains only the roles the signed-in Admin may assign. A role outside this scope is refused by the API Server even if it is sent, and the Admin sees the S5 message in #10. | FR-06-02, AD-UC-12 S5 |
| SR-004 | Name, username and phone (#4) are read-only here. They are changed on S-F06-02 (Create or edit account), and the role is changed only on this screen. | FR-06-06, `ui-conventions.md` §5 |
| SR-005 | A role is saved only when the Admin selects "Gán vai trò" (#9). Hủy, `[x]`, Back and Esc never save. | FR-06-02 |
| SR-006 | Phone numbers follow the `4.3.3` dot format (`0905.112.233`). | `ui-conventions.md` §2 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-06-02 | Lets the Admin choose a role for an account and saves it, so that the system grants the permissions of that role; shows the new role and a confirmation toast afterwards |
| FR-06-03 | Enforces role-based access: only an Admin can open the screen, and a role outside the Admin's permitted scope is refused with a message |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`): record dialog, form only, up to `640px` wide (`size/dialog-form`), over S-F06-01 with a scrim (`colour/scrim`). Below `768px`, down to `360px`, the screen is full screen: app bar with Back arrow, single column, no tab bar, fixed bottom buttons (`ui-conventions.md` §3.1, §3.3, §3.5).
- The fixed bottom bar on mobile has buttons at least `44px` tall (`48px` touch target). The scrollable area has bottom padding equal to the bar height so nothing is covered (`ui-conventions.md` §6). Touch targets (Back arrow, role options) meet `24x24px` minimum (`44x44px` standard); zoom stays enabled.
- The dialog keeps keyboard focus inside while open, returns it to the "Gán vai trò" action of S-F06-01 that opened it, and closes with Esc (asking first when a role is chosen). The role list is a single-choice group (radio buttons) labelled "Vai trò mới", reachable with Tab and arrow keys.
- The current role is marked by the text "Hiện tại" and the chosen role by a `colour/primary` edge as well as `colour/pink-light`, never colour alone. Banners and the toast have an icon (info, warning triangle, check mark) with Vietnamese text (`lang="vi"`).
- Body text contrast is at least `4.5:1` (`colour/text-primary` `#29232A` on `colour/surface` `#FFFFFF` is `15.4:1`; `colour/warning` on `colour/warning-bg` `4.5:1`, so the banner text stays at least `14px`). Focus rings are a `2px` `colour/primary` outline offset by `2px` (`ui-conventions.md` §6, §7.6).

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: Can the Admin choose the role tagged "Hiện tại" again?] | No | Open. Default: the current role is shown and tagged but choosing it changes nothing, so "Gán vai trò" has no effect until a different role is chosen. |
| 2 | [NEEDS CLARIFICATION: Which roles may an Admin assign (is Admin itself in the list)?] | No | Open. Default: the list shows the four staff and family roles (Lễ tân, Điều dưỡng, Người nhà, Ban giám đốc), as in the mockups, per BR-14 and BR-15. |
| 3 | [NEEDS CLARIFICATION: Changing a family account to another role: what happens to its linked residents?] | No | Open. Default: links stay stored, not shown on this screen, and are ignored for the new role. |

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
- [x] Every linked FR exists in the Function List.
- [x] Every action of this screen in AD-UC-12 is covered by an interaction row.
