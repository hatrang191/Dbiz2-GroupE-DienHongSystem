# Screen Spec: S-F01-02 Resident profile detail (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F01-02 |
| Screen name | Resident profile detail |
| Actor | Receptionist, Nurse |
| Priority | Must |
| Feature | F-01 Resident Profile Management |
| Activity diagrams | AD-UC-01 (action "See the profile created with its resident ID"), AD-UC-02 (actions "Show the resident's current information", "See the updated information"); UC-03 has no AD (`not needed`) |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (5 states × 2 layouts, each with a numbered version) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a Receptionist or Nurse selects a resident on S-F01-01 (Resident list), or when a Receptionist has just created or updated a resident profile on S-F01-03 (Create or edit resident profile). Desktop users click the row; mobile users tap it.

**The user leaves this screen when:** they go back to S-F01-01 (breadcrumb or sidebar on desktop, Back arrow on mobile), or go on to edit the profile (S-F01-03, Receptionist), view condition history (S-F02-01, Nurse), update condition (S-F02-02, Nurse), or chat with the family (S-F04-01, Nurse).

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show the Nurse view. For the Receptionist view, the secondary buttons (#6) are hidden, the sidebar (#2) only has "Người cao tuổi", and the primary button (#7) becomes "Sửa hồ sơ".

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F01-02-desktop-numbered.png) | ![mobile default](img/S-F01-02-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F01-02-desktop-empty-numbered.png) | ![mobile empty](img/S-F01-02-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F01-02-desktop-loading-numbered.png) | ![mobile loading](img/S-F01-02-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F01-02-desktop-error-numbered.png) | ![mobile error](img/S-F01-02-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F01-02-desktop-success-numbered.png) | ![mobile success](img/S-F01-02-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F01-02-desktop.png` | `img/S-F01-02-mobile.png` |
| Empty | `img/S-F01-02-desktop-empty.png` | `img/S-F01-02-mobile-empty.png` |
| Loading | `img/S-F01-02-desktop-loading.png` | `img/S-F01-02-mobile-loading.png` |
| Error | `img/S-F01-02-desktop-error.png` | `img/S-F01-02-mobile-error.png` |
| Success | `img/S-F01-02-desktop-success.png` | `img/S-F01-02-mobile-success.png` |

Error images show a network/load failure; an access-denied refusal redirects to S-F01-01 (FR-06-03).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Top bar | Shell header: brand ("Diên Hồng · Viện dưỡng lão"), sidebar toggle, signed-in user menu (`User Account & Role`: full name + role, e.g. "Lan · Điều dưỡng") | App bar (`56px`, `colour/surface`): static title "Hồ sơ người cao tuổi", no counters (`ui-conventions.md` §4). Back arrow is #4 | See each layout | Yes | none |
| 2 | Sidebar navigation | Role-based menu (`ui-conventions.md` §3.4): Nurse sees "Người cao tuổi", "Cảnh báo" (unacknowledged count badge), "Tin nhắn" (unread count badge); Receptionist sees "Người cao tuổi" only | — | Role destinations | Yes (desktop) | none |
| 3 | Active menu item | Highlights "Người cao tuổi": `colour/pink-light` fill, `colour/primary` text/icon, 3px `colour/accent` left bar | — | Current section | Yes (desktop) | none |
| 4 | Back navigation | Breadcrumb: "Người cao tuổi > Danh sách > " + `Resident Profile.full_name` | Back arrow (`←`) at the left of the app bar | Path to S-F01-01 | Yes | none |
| 5 | Resident title | Page title: "Hồ sơ người cao tuổi: " + `Resident Profile.full_name`, inside the profile card | Resident header card: `full_name` (bold) and subtitle `resident.id` + " · " + `resident.room` (e.g. "NCT-0102 · Phòng 204") | `Resident Profile.full_name` (+ `id`, `room` on mobile) | Yes | formats from `ui-conventions.md` §2 |
| 6 | Secondary actions | "Lịch sử tình trạng" and "Nhắn gia đình" (secondary buttons, left of #7, same row) | Two-column row below the details card, same two buttons (`colour/surface`, `1px colour/border-strong`); hidden while Loading | Nurse only; hidden for Receptionist (`ui-conventions.md` §3.5) | No | none |
| 7 | Primary action | Primary button in the action row: "Cập nhật tình trạng" (Nurse) / "Sửa hồ sơ" (Receptionist) | Full-width button fixed at the bottom (`44px+` tall, `colour/primary`): same labels | Role-dependent | Yes | none |
| 8 | Profile details | Read-only 2-column grid with 6 fields: Mã NCT (`resident.id`), Họ tên (`resident.full_name`), Phòng (`resident.room`, "Phòng" + number), Tình trạng hiện tại, Cập nhật lần cuối, Người thân liên hệ | Single-column card with 3 fields: Tình trạng hiện tại, Cập nhật lần cuối, Người thân liên hệ (Mã NCT, Họ tên, Phòng are shown in #5) | Tình trạng hiện tại = `condition.value`, or *"Chưa ghi nhận"* when empty. Cập nhật lần cuối = `condition.updated_at` · `condition.nurse_name`, or "–" when empty. Người thân liên hệ = linked `User Account & Role`: full name · relationship · phone in `4.3.3` dot format | Yes | formats from `ui-conventions.md` §2 |
| 9 | Message area | Banner or toast in the profile card (banners sit between #7 and #8; toast is bottom-right) | Banner between #5 and #8; toast is above the fixed bottom button | Empty: info banner "Chưa ghi nhận tình trạng nào cho cụ [Full Name]. Nhấn "Cập nhật tình trạng" để thêm bản ghi đầu tiên." Error: warning banner "Không thể tải đầy đủ thông tin hồ sơ người cao tuổi. Kiểm tra kết nối và thử lại." with "Thử lại" button. Success: dark toast "Đã lưu hồ sơ người cao tuổi [Full Name] · [Room]." | No | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–8 (desktop), 1, 4–8 (mobile) |
| Empty | Default + 9 (info banner) |
| Loading | Same as Default, but #8 is skeleton; mobile also skeletons #5 and hides #6 |
| Error | Default + 9 (warning banner) |
| Success | Default + 9 (toast) |

(On mobile, 2 and 3 never appear. For the Receptionist, #6 is never shown.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Read-only profile showing resident ID, full name, room, latest condition, last update (time and nurse), and family contact. Desktop: 2-column card with the buttons in one row. Mobile: header card, single-column details card, secondary buttons side by side, primary button fixed at the bottom. Role-specific buttons enabled. | Screen opened and profile data loaded (FR-01-03) |
| Empty (no data) | Profile fields shown; "Tình trạng hiện tại" shows *"Chưa ghi nhận"* and "Cập nhật lần cuối" shows "–". An info banner (`colour/info-bg`) prompts the nurse to record the first condition (desktop: above the grid; mobile: between header card and details card). | Resident profile exists but no `Resident Condition` record yet |
| Loading | Header/title and action buttons stay visible; the profile fields are grey skeleton placeholders (`colour/surface-secondary`): 6 fields on desktop, header card and details card on mobile. On mobile, the secondary buttons are hidden while loading. | Profile and condition data being fetched from API Server |
| Error | Warning banner (`colour/warning-bg`) with the message and a "Thử lại" secondary button; cached or partial fields stay visible below. | API request to fetch full resident details fails or times out |
| Success / confirmation | Default view with updated values plus a dark toast (`colour/toast`, auto-dismisses after 4s): bottom-right on desktop, above the fixed bottom button on mobile. | Redirected from S-F01-03 after creating (FR-01-01) or updating (FR-01-02), or after saving a condition on S-F02-02 |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Sidebar toggle (`[=]`) in top bar | Desktop | click | Collapses sidebar from 240px (icons + labels) to 64px (icons only), or expands it back | stays |
| 1 | Account menu (top right) | Desktop | click | Opens dropdown with Sign out | S-F00-01 (on Sign out) |
| 2 | Sidebar menu items | Desktop | click | Opens the selected destination ("Người cao tuổi", "Cảnh báo", "Tin nhắn") | S-F01-01 / S-F03-01 / S-F04-01 |
| 4 | Breadcrumb ("Người cao tuổi" / "Danh sách") | Desktop | click | Returns to the resident list | S-F01-01 |
| 4 | Back arrow (`←`) | Mobile | tap | Returns to the resident list without changes | S-F01-01 |
| 6 | "Lịch sử tình trạng" | Both | click / tap (Nurse) | Opens the resident's condition history timeline | S-F02-01 |
| 6 | "Nhắn gia đình" | Both | click / tap (Nurse) | Opens the conversation with the resident's linked family | S-F04-01 |
| 7 | "Cập nhật tình trạng" | Both | click / tap (Nurse) | Desktop: opens the Update resident condition dialog (with history). Mobile: opens the full-screen form | S-F02-02 |
| 7 | "Sửa hồ sơ" | Both | click / tap (Receptionist) | Desktop: opens the Create or edit resident profile dialog (form only). Mobile: opens the full-screen form | S-F01-03 |
| 9 | "Thử lại" (Error banner) | Both | click / tap | Re-fetches the resident profile and latest condition | stays (Loading → Default/Error) |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | The API Server verifies the session token and role permissions before returning resident profile data; unauthorized requests go back to the role's home screen with an access-denied message. | BR-06-01, FR-06-03 |
| SR-002 | Each saved resident profile shows its unique system-generated Resident ID (`Mã NCT`): in the details grid on desktop, in the header card (#5) on mobile. | BR-01-01, FR-01-01 |
| SR-003 | The current condition and last update timestamp/nurse name always reflect the most recently saved condition record, without overwriting history. | BR-02-01, BR-02-02, FR-02-02 |
| SR-004 | Buttons adapt to the signed-in role. Receptionist: only "Sửa hồ sơ" (#7), no secondary buttons. Nurse: "Lịch sử tình trạng", "Nhắn gia đình" (#6) and "Cập nhật tình trạng" (#7). | `screen-list.md`, `ui-conventions.md` §3.4, §3.5 |
| SR-005 | Dates follow `dd/MM/yyyy HH:mm` (24-hour); Vietnamese phone numbers follow `4.3.3` dot format (`0845.549.996`). | `ui-conventions.md` §2 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-01-01 | Shows the newly created profile with its generated unique Resident ID and a confirmation toast after saving from S-F01-03 |
| FR-01-02 | Shows the updated profile and a confirmation toast after saving changes from S-F01-03 |
| FR-01-03 | Shows the current profile details (ID, full name, room, condition, last update, family contact) when opened by a Nurse or Receptionist |
| FR-06-03 | Enforces role-based visibility of actions and restricts access to authorized staff roles |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`). Below `768px`, down to `360px`, the screen switches to the mobile layout: no sidebar, app bar with Back arrow, single-column fields, and a fixed bottom primary button (`ui-conventions.md` §3.1, §3.5).
- The fixed bottom button on mobile is at least `44px` tall (`48px` touch target). The scrollable area has bottom padding equal to the button bar height so nothing is covered (`ui-conventions.md` §6). Touch targets (Back arrow, "Thử lại") meet `24x24px` minimum (`44x44px` standard); zoom stays enabled.
- Body text contrast is at least `4.5:1` (`colour/text-primary` `#29232A` on `colour/surface` `#FFFFFF` is `15.4:1`). Focus rings are a `2px` `colour/primary` outline offset by `2px` (`ui-conventions.md` §6, §7.6).
- Banners and toasts never rely on colour alone: each has an icon (info, warning triangle, check mark) with Vietnamese text (`lang="vi"`).

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: Are additional demographic fields (such as date of birth, sex, or medical notes) required on the resident profile detail screen once confirmed by the client?] | No | Open. Default: show the 6 core fields (`Mã NCT`, `Họ tên`, `Phòng`, `Tình trạng hiện tại`, `Cập nhật lần cuối`, `Người thân liên hệ`) per `ui-conventions.md` §3.6. |
| 2 | [NEEDS CLARIFICATION: How should multiple linked family contacts be displayed if a resident has more than one linked family account?] | No | Open. Default: show the primary linked family member's full name, relationship and phone, or list extra contacts vertically in the same field (desktop cell / mobile field block). |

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
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-01 and AD-UC-02 is covered by an interaction row.
