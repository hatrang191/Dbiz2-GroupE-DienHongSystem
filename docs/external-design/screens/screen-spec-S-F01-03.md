# Screen Spec: S-F01-03 Create or edit resident profile (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F01-03 |
| Screen name | Create or edit resident profile |
| Actor | Receptionist |
| Priority | Must |
| Feature | F-01 Resident Profile Management |
| Activity diagrams | AD-UC-01 (actions "Enter or correct the resident's details", "Submit the details"), AD-UC-02 (actions "Edit or correct the resident's information", "Save the changes") |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x; form-only record dialog up to 640px) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (5 states × 2 layouts, each with a numbered version) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a Receptionist selects "Thêm người cao tuổi" (New resident) on S-F01-01 (Resident list) to create a new resident profile (UC-01), or selects "Sửa hồ sơ" (Edit profile) on S-F01-02 (Resident profile detail) to update an existing resident's information (UC-02). Desktop users click; mobile users tap.

**The user leaves this screen when:** the profile is saved with valid details (going to S-F01-02 to show the new or updated profile), or when they close the form without saving ("Đóng", `[x]` or `Esc` on desktop; Back arrow on mobile), returning to S-F01-01 or S-F01-02.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show Edit mode ("Sửa hồ sơ: Nguyễn Văn An") except Empty, which shows Create mode ("Thêm người cao tuổi").

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F01-03-desktop-numbered.png) | ![mobile default](img/S-F01-03-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F01-03-desktop-empty-numbered.png) | ![mobile empty](img/S-F01-03-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F01-03-desktop-loading-numbered.png) | ![mobile loading](img/S-F01-03-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F01-03-desktop-error-numbered.png) | ![mobile error](img/S-F01-03-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F01-03-desktop-success-numbered.png) | ![mobile success](img/S-F01-03-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F01-03-desktop.png` | `img/S-F01-03-mobile.png` |
| Empty | `img/S-F01-03-desktop-empty.png` | `img/S-F01-03-mobile-empty.png` |
| Loading | `img/S-F01-03-desktop-loading.png` | `img/S-F01-03-mobile-loading.png` |
| Error | `img/S-F01-03-desktop-error.png` | `img/S-F01-03-mobile-error.png` |
| Success | `img/S-F01-03-desktop-success.png` | `img/S-F01-03-mobile-success.png` |

Error images show a validation error (FR-01-01, FR-01-02).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Form title | Record dialog header | App bar (`56px`, `colour/surface`); tab bar hidden on full-screen forms (`ui-conventions.md` §4) | "Thêm người cao tuổi" (Create); "Sửa hồ sơ: " + `Resident Profile.full_name` (Edit) | Yes | none |
| 2 | Close / Back control | `[x]` icon button at the right of the dialog header | Back arrow (`←`) at the left of the app bar | Path back to S-F01-01 or S-F01-02 | Yes | none |
| 3 | Required legend | Helper text at the top of the dialog body | Helper text at the top of the form card | Static `* bắt buộc` in `colour/text-secondary`; hidden while Loading | Yes | none |
| 4 | Message area | Warning banner below #3; toast bottom-right | Warning banner below #3; toast above the fixed bottom button | Error: warning banner (`colour/warning-bg`, warning icon) "Vui lòng kiểm tra lại thông tin bắt buộc trước khi lưu hồ sơ." Success: dark toast (`colour/toast`) "Đã lưu hồ sơ người cao tuổi [Full Name] · [Room]." | No | none |
| 5 | Full name (`Họ tên *`) | Text input | Text input | `Resident Profile.full_name`; placeholder "Ví dụ: Nguyễn Văn An". When invalid: `2px colour/warning` border and inline message "Nhập họ tên người cao tuổi." | Yes | Non-empty string (FR-01-01, FR-01-02, BR-01-02) |
| 6 | Room (`Phòng *`) | Select dropdown | Select dropdown | `Resident Profile.room`; placeholder "Chọn phòng" (Create), current room e.g. "Phòng 204" (Edit) | Yes | Must select a valid room (BR-01-02) |
| 7 | Family contact name (`Họ tên người thân liên hệ`) | Text input | Text input | `family_contact.full_name`; placeholder "Ví dụ: Nguyễn Thị Lan" | No | none |
| 8 | Family contact phone (`Số điện thoại liên hệ`) | Text input + hint text | Text input + hint text | `family_contact.phone`; placeholder "0845.549.996"; hint "Định dạng 10 chữ số, phân tách bằng dấu chấm (ví dụ: 0845.549.996)." | No | When provided: 10 digits in `4.3.3` dot format (`ui-conventions.md` §2) |
| 9 | Secondary action ("Đóng") | Secondary button in the dialog footer, left of #10 | — | Closes the form without saving | Yes (desktop) | none |
| 10 | Primary action ("Lưu hồ sơ") | Primary button in the dialog footer (right, `colour/primary`) | Full-width button fixed at the bottom (`44px+` tall, `colour/primary`) | Submits the form | Yes | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–3, 5–10 |
| Empty | 1–3, 5–10 (Create mode, blank fields) |
| Loading | 1, 2, 5–10; #5–#8 are skeletons |
| Error | Default + 4 (warning banner) and the inline message in the invalid field |
| Success | Default + 4 (toast) |

(On mobile, #9 never appears.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Form pre-filled with the resident's full name, room and optional family contact (Edit mode). Desktop: form-only record dialog (`640px` max width) over a dimmed backdrop (`colour/scrim`). Mobile: full-screen form with a single form card and a fixed bottom "Lưu hồ sơ" button. | Receptionist selects "Sửa hồ sơ" on S-F01-02 (UC-02) |
| Empty (no data) | Form titled "Thêm người cao tuổi" with placeholders ("Ví dụ: Nguyễn Văn An", "Ví dụ: Nguyễn Thị Lan", "0845.549.996") and "Chọn phòng" unselected (Create mode). | Receptionist selects "Thêm người cao tuổi" on S-F01-01 (UC-01) |
| Loading | Title, close/back control and action buttons stay visible; the 4 form input groups are grey skeleton placeholders (`colour/surface-secondary`). | Existing profile data is being fetched (Edit mode), or the save request is in flight |
| Error | Warning banner (#4); each invalid field has a `2px colour/warning` border and an inline message underneath (e.g. "Nhập họ tên người cao tuổi."). Valid data already entered is preserved. | Receptionist selects "Lưu hồ sơ" with a missing required field or invalid format (FR-01-01, FR-01-02) |
| Success / confirmation | Profile is saved with a generated unique Resident ID (Create) or updated timestamp and staff name (Edit); a dark toast (#4) confirms it, bottom-right on desktop and above the bottom button on mobile; the form closes and S-F01-02 is shown. | Server validates and saves the `Resident Profile` record (FR-01-01, FR-01-02) |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 2 | `[x]` icon / `Esc` key | Desktop | click / press | If there are unsaved changes, opens the confirm modal ("Close without saving?"); otherwise closes the dialog | S-F01-01 (from Create) or S-F01-02 (from Edit) |
| 2 | Back arrow (`←`) | Mobile | tap | Same unsaved-changes check as above | S-F01-01 (from Create) or S-F01-02 (from Edit) |
| 5 | `Họ tên *` input | Both | type | Updates the full name; clears the inline error highlight if corrected | stays |
| 6 | `Phòng *` dropdown | Both | click / tap, select | Opens the room list and selects a room | stays |
| 7 | Family contact name input | Both | type | Updates the optional contact name | stays |
| 8 | Family contact phone input | Both | type | Updates the optional contact phone | stays |
| 9 | "Đóng" button | Desktop | click | Same unsaved-changes check as #2 | S-F01-01 (from Create) or S-F01-02 (from Edit) |
| 10 | "Lưu hồ sơ" button | Both | click / tap | Validates the fields. Invalid: shows the banner and inline errors. Valid: generates the Resident ID (Create) or records timestamp and staff name (Edit), saves, and opens the profile detail with the success toast | stays (Error) or S-F01-02 (Success) |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Only users with the Receptionist role and a valid session token may create or update resident profiles; unauthorized requests go to the user's home screen with an access-denied message. | BR-06-01, FR-06-03 |
| SR-002 | A profile is saved or updated only when all required fields (`Họ tên *`, `Phòng *`) pass validation; if invalid, no data is persisted and validation errors are shown. | BR-01-02, FR-01-01, FR-01-02 |
| SR-003 | On creating a profile, the system generates a unique Resident ID (`Mã NCT`) upon valid submission. | BR-01-01, FR-01-01 |
| SR-004 | On updating a profile, the system records the modification timestamp and the signed-in Receptionist's name. | FR-01-02 |
| SR-005 | Closing a modified form (`[x]`, "Đóng" or `Esc` on desktop; Back arrow on mobile) asks the Receptionist to confirm discarding unsaved changes. | `ui-conventions.md` §3.3, §5 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-01-01 | Provides the creation form, validates the details, shows validation errors when invalid, or triggers Resident ID generation and saves the new profile |
| FR-01-02 | Provides the edit form pre-filled with current details, validates changes, shows validation errors when invalid, or saves updates with timestamp and staff name |
| FR-06-03 | Restricts access to the Receptionist role and verifies session permissions on submission |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider: a centred form-only record dialog (`max-width: 640px`, `size/dialog-form`) over a `55%` scrim (`colour/scrim`). Below `768px`, down to `360px`, it becomes a full-screen form with an app bar and a fixed bottom primary button (`ui-conventions.md` §3.1, §3.3, §3.5).
- On mobile, the tab bar is hidden, the fixed bottom button is at least `44px` tall, and the scrollable form has matching bottom padding so no input or hint is covered (`ui-conventions.md` §4, §6).
- On desktop, keyboard focus is trapped inside the open dialog and `Esc` triggers the close / unsaved-changes flow (`ui-conventions.md` §6).
- Every control shows a `2px colour/primary` focus ring (`2px` offset); touch targets meet `24x24px` minimum (`44x44px` standard); zoom stays enabled (`lang="vi"`).
- Required fields are marked with `*` in `colour/text-primary` rather than red, reserving `colour/error` for resident medical alerts. Validation errors use `colour/warning` (`#B45309` on `#FEF3C7`, `4.5:1` contrast) with a warning icon (`ui-conventions.md` §3.6, §4, §7.6).

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: Are additional demographic fields (such as date of birth, sex, or medical history) required in Release 1, and what exact validation rules apply to them?] | Yes | Open (`AD-UC-01` Q1, `AD-UC-02` Q1). Default: validate non-empty `Họ tên *`, selected `Phòng *`, and 10-digit `4.3.3` dot format for optional `Số điện thoại liên hệ`. |
| 2 | [NEEDS CLARIFICATION: Should entering family contact details here automatically link or create a family user account, or is account linking handled only by Admin in UC-11 (S-F06-02)?] | No | Open (`AD-UC-01` Q3). Default: store contact reference info here; account linking remains in S-F06-02 per FR-06-05. |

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
