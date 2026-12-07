# Screen Spec: S-F02-02 Update resident condition (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F02-02 |
| Screen name | Update resident condition |
| Actor | Nurse |
| Priority | Must |
| Feature | F-02 Condition Tracking |
| Activity diagrams | AD-UC-05 (actions "Show the resident's current condition and quick-condition options", "Enter a custom condition or pick a quick-condition option", "Save the condition") |
| Layouts | Desktop (`768px` and wider, drawn at `1440x900px`, record dialog with history up to `1040px`) and Mobile (`360–767px`, drawn at `430x932px`) |
| Mockup images | Section 2 (5 states × 2 layouts, each with a numbered version in `.png` format) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a Nurse selects "Cập nhật tình trạng" (Update condition) from S-F01-01 (Resident list), S-F01-02 (Resident profile detail), or S-F02-01 (Condition history) to record a new condition update for a resident (UC-05). Desktop users click; mobile users tap.

**The user leaves this screen when:**
- Desktop: the condition record is saved with valid text (navigating to S-F02-01 or back to the triggering screen with a success toast), when they click "Xem tất cả bản ghi →" to view the full timeline on S-F02-01, or when they close/cancel the dialog via `[x]`, "Đóng", or `Esc` without saving.
- Mobile: the condition record is saved with valid text (navigating to S-F02-01 or back to the triggering screen with a success toast), when they tap "Xem tất cả bản ghi →" to view the full timeline on S-F02-01, or when they tap the Back arrow button (`←`) in the app bar without saving.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number (`#1`–`#10`) on desktop and mobile. All mockups show the same resident ("Nguyễn Văn An · Phòng 204") and the month `11/2026`.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F02-02-desktop-numbered.png) | ![mobile default](img/S-F02-02-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F02-02-desktop-empty-numbered.png) | ![mobile empty](img/S-F02-02-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F02-02-desktop-loading-numbered.png) | ![mobile loading](img/S-F02-02-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F02-02-desktop-error-numbered.png) | ![mobile error](img/S-F02-02-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F02-02-desktop-success-numbered.png) | ![mobile success](img/S-F02-02-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F02-02-desktop.png` | `img/S-F02-02-mobile.png` |
| Empty | `img/S-F02-02-desktop-empty.png` | `img/S-F02-02-mobile-empty.png` |
| Loading | `img/S-F02-02-desktop-loading.png` | `img/S-F02-02-mobile-loading.png` |
| Error | `img/S-F02-02-desktop-error.png` | `img/S-F02-02-mobile-error.png` |
| Success | `img/S-F02-02-desktop-success.png` | `img/S-F02-02-mobile-success.png` |

Error images show validation errors when submitting an empty condition input (`FR-02-01`).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Dialog / resident header | Record dialog header: "Cập nhật tình trạng: " + `Resident Profile.full_name` + " · " + `Resident Profile.room` and `[x]` close button on the right | Top app bar ("Cập nhật tình trạng", `56px` height, `colour/surface`) + resident summary card showing `Resident Profile.full_name` + " · " + `Resident Profile.room` ("Nguyễn Văn An · Phòng 204") | `Resident Profile.full_name`, `Resident Profile.room` | Yes | none |
| 2 | Required legend & form error banner | Static legend `* bắt buộc` at top-left of form column; in Error state, warning banner (`colour/warning-bg`) below it | Static legend `* bắt buộc` at top of form card; in Error state, warning banner (`colour/warning-bg`) below it | Static legend `* bắt buộc` in `colour/text-secondary`; Error banner: "Chưa thể lưu tình trạng. Vui lòng nhập nội dung tình trạng bên dưới." | Yes (legend) / No (banner) | none |
| 3 | Condition input (`Tình trạng *`) | Text input in left form column (`60%` width) | Full-width text input inside form card | `Resident Condition.value`; pre-filled with active quick-condition or current value ("Ổn định"), placeholder "Nhập hoặc chọn gợi ý bên dưới" when cleared; displays inline warning banner ("Tình trạng đang trống. Nhập tình trạng và lưu lại.") and `2px colour/warning` border when invalid | Yes | Non-empty string required (FR-02-01, BR-02-02) |
| 4 | Quick-condition chips & audit note | Label "Gợi ý:", pill chip group, and audit helper text in left form column | Label "Gợi ý:", wrapped pill chip group, and audit helper text inside form card | Selectable pill chips ("Ổn định", "Sốt nhẹ", "Ăn ít", "Đau khớp gối", "Mệt mỏi"; selected chip uses `colour/pink-light` fill and `colour/primary` border/text), plus static note "Bản ghi sẽ được lưu kèm thời gian hiện tại và tên của bạn." | Yes | none |
| 5 | History section header & filter | Right side pane (`40%` width) heading "Lịch sử tình trạng" and month dropdown (`MM/yyyy`, e.g., "11/2026") | Bottom card heading "3 bản ghi gần nhất" | Static heading + month filter (Desktop only) | Yes | Valid month selection (Desktop) |
| 6 | Recent condition history list / empty banner | Chronological list of prior `Resident Condition` records in right side pane; replaced by blue info banner in Empty state | Up to 3 most recent `Resident Condition` record cards inside "3 bản ghi gần nhất"; replaced by blue info banner in Empty state | `condition.updated_at` (`dd/MM HH:mm`), `condition.nurse_name`, `condition.value`; Empty state info banner (`colour/info-bg`): "Chưa có bản ghi trước đó cho cụ [Full Name]." | No | Formats from `ui-conventions.md` §2 |
| 7 | View all records link (`Xem tất cả bản ghi →`) | Text link (`colour/primary`) at the bottom of the right history side pane | Text link (`colour/primary`) at the bottom of the "3 bản ghi gần nhất" card | Static label "Xem tất cả bản ghi →" | No | none |
| 8 | Save condition (`Lưu tình trạng`) | Primary button (`colour/primary`) at bottom-right of dialog footer | Full-width primary button fixed at the bottom (`44px+` tall, `colour/primary`) | Static label "Lưu tình trạng" | Yes | none |
| 9 | Cancel / back navigation (`Đóng` / `←`) | Secondary outline button "Đóng" (`1px colour/border-strong`) left of "Lưu tình trạng" in dialog footer (plus `[x]` icon and `Esc`) | Back arrow icon button (`←`) at the left of the top app bar | Static label / icon | Yes | none |
| 10 | Confirmation toast | Dark toast (`colour/toast`, auto-dismisses after 4s) at bottom-right of viewport | Dark toast (`colour/toast`, auto-dismisses after 4s) above the fixed bottom CTA button | "Đã lưu tình trạng cho [Full Name] · [Room]." | No | none |

Which elements appear in which state:

| State | Desktop | Mobile |
|---|---|---|
| Default | 1–9 | 1–9 |
| Empty | 1–6 (info banner), 8, 9 | 1–6 (info banner), 8, 9 |
| Loading | 1, 3–5 (skeletons in #3, #4), 8, 9 | 1, 3–5 (skeletons in #3, #4), 8, 9 |
| Error | 1–9 (#2 top warning banner, #3 inline warning banner) | 1–9 (#2 top warning banner, #3 inline warning banner) |
| Success | Default (1–9) + 10 (toast) | Default (1–9) + 10 (toast) |

(#7 is hidden in the Empty and Loading states; #2 and #6 are hidden in the Loading state; #10 appears only in the Success state.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | **Desktop:** Centred two-column record dialog (`1040px` max width) over a dimmed backdrop (`colour/scrim`). Left column (`60%`) shows `* bắt buộc`, condition input ("Ổn định"), 5 quick-condition chips, and audit note; right column (`40%`) shows "Lịch sử tình trạng", month dropdown ("11/2026"), recent read-only records, and "Xem tất cả bản ghi →"; footer shows "Đóng" and "Lưu tình trạng".<br>**Mobile:** Full-screen mobile form (`430px` width) with app bar ("Cập nhật tình trạng" + `←`), resident card ("Nguyễn Văn An · Phòng 204"), condition form card (input "Ổn định", 5 chips, audit note), "3 bản ghi gần nhất" card with "Xem tất cả bản ghi →", and fixed bottom button "Lưu tình trạng". | Nurse selects "Cập nhật tình trạng" on S-F01-01, S-F01-02, or S-F02-01 (UC-05) |
| Empty (no data) | Left/top condition form appears as normal; the history area displays an info banner (`colour/info-bg`) stating "Chưa có bản ghi trước đó cho cụ [Full Name]." instead of prior record cards, and "Xem tất cả bản ghi →" is hidden. | Resident has no previously saved `Resident Condition` records (in the selected month on Desktop) |
| Loading | Header, history section title, and action buttons ("Đóng" / `←`, "Lưu tình trạng") remain visible; form input, chips, and history list are replaced by grey skeleton placeholders (`colour/surface-secondary`). | Resident condition data and recent history are being fetched from API Server |
| Error | Top warning banner (`colour/warning-bg`) displays "Chưa thể lưu tình trạng. Vui lòng nhập nội dung tình trạng bên dưới."; `Tình trạng *` input shows placeholder "Nhập hoặc chọn gợi ý bên dưới" with a `2px colour/warning` border and an inline warning banner ("Tình trạng đang trống. Nhập tình trạng và lưu lại.") underneath. | Nurse clears the condition input and clicks/taps "Lưu tình trạng" with an empty value (FR-02-01) |
| Success / confirmation | New `Resident Condition` record is appended (without overwriting prior records), a dark toast (#10, `colour/toast`, auto-dismisses after 4s) confirms "Đã lưu tình trạng cho [Full Name] · [Room].", and the screen navigates to S-F02-01 (or back to the originating screen). | Server validates and appends the new condition record with current timestamp and nurse name (FR-02-02, FR-02-03) |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 3 | `Tình trạng *` text input | Both | type | Updates condition text; clears inline validation error highlight if corrected | stays |
| 4 | Quick-condition chips ("Ổn định", "Sốt nhẹ", "Ăn ít", "Đau khớp gối", "Mệt mỏi") | Both | click / tap | Selects the chip and populates `Tình trạng *` with the chosen condition text | stays |
| 5 | Month dropdown (`11/2026` in history pane) | Desktop | click, select | Reloads the read-only history cards in the right pane for the selected month | stays |
| 7 | "Xem tất cả bản ghi →" link | Both | click / tap | Closes dialog/form and opens the full condition history timeline for the resident | S-F02-01 |
| 8 | "Lưu tình trạng" button | Both | click / tap | Validates non-empty condition (FR-02-01); if empty, displays top and inline warning banners; if valid, appends a new `Resident Condition` record with current timestamp and nurse name (FR-02-02, FR-02-03), updates resident's current status, and shows confirmation toast | stays (Error state) or S-F02-01 (Success) |
| 9 | "Đóng" button / `[x]` icon / `Esc` key | Desktop | click / press | If unsaved changes exist, opens confirm modal ("Close without saving?"); otherwise closes dialog without saving and returns to previous screen | S-F01-01 / S-F01-02 / S-F02-01 |
| 9 | Back arrow (`←` in app bar) | Mobile | tap | If unsaved changes exist, opens confirm modal ("Close without saving?"); otherwise closes form without saving and returns to previous screen | S-F01-01 / S-F01-02 / S-F02-01 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Only authenticated users with the Nurse role may record condition updates; unauthorized requests redirect to the user's home screen with an access-denied message. | BR-06-01, FR-06-03 |
| SR-002 | A condition update is saved only when `Tình trạng *` is non-empty (entered manually or selected from a quick-condition chip); empty submissions are rejected with inline validation warnings and no data is persisted. | FR-02-01 |
| SR-003 | Every saved condition update automatically records the current system timestamp (`dd/MM/yyyy HH:mm`) and the signed-in Nurse's name alongside the condition value. | FR-02-02 |
| SR-004 | Saving a new condition update appends a new record to the resident's history and updates the resident's current condition summary; historical records are never overwritten or deleted. | BR-02-01, BR-02-02, FR-02-03 |
| SR-005 | Closing the dialog via `[x]`, "Đóng", or `Esc` (Desktop) or tapping `←` (Mobile) after modifying the condition input prompts the Nurse to confirm discarding unsaved changes (`ui-conventions.md` §3.3, §5). | `ui-conventions.md` §3.3 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-02-01 | Provides the condition input field and quick-condition chips, and validates that a non-empty condition is entered before saving |
| FR-02-02 | Automatically attaches the current timestamp and signed-in Nurse's name when saving a condition record |
| FR-02-03 | Appends each new condition update as a separate immutable record while displaying read-only prior records in the history pane/card |
| FR-06-03 | Restricts condition updates to the Nurse role and verifies session permissions on submission |

## 8. Responsive and accessibility notes

- Desktop layout (`768px` and wider, drawn at `1440x900px`) renders S-F02-02 as a centred two-column record dialog with history (`max-width: 1040px`, `size/dialog-with-history`, 60% form / 40% history) over a `55%` scrim (`colour/scrim`); below `768px` (drawn at `430x932px`), it switches to a single-column full-screen mobile form with a fixed bottom primary button (`ui-conventions.md` §3.1, §3.3, §3.5).
- On mobile, the tab bar is hidden on full-screen forms, and the fixed bottom primary button ("Lưu tình trạng") is at least `44px` tall with matching bottom padding on the scrollable form container so the "Xem tất cả bản ghi →" link and recent cards are never covered (`ui-conventions.md` §4, §6).
- Keyboard focus is trapped inside the open desktop record dialog, every input, chip, and button displays a `2px` `colour/primary` focus ring (`2px` offset), touch targets meet `24x24px` minimums (`44x44px` standard), and zoom remains enabled (`lang="vi"`, `ui-conventions.md` §6).
- Required fields are marked with `*` in `colour/text-primary` (explained by `* bắt buộc` at the top) rather than red, reserving `colour/error` exclusively for resident medical alerts; validation warnings use `colour/warning` (`#B45309` on `#FEF3C7`, `4.5:1` contrast) paired with a warning icon (`ui-conventions.md` §3.6, §4, §7.6).

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: Should the quick-condition chip list ("Ổn định", "Sốt nhẹ", "Ăn ít", "Đau khớp gối", "Mệt mỏi") be configurable by Admin in a future release, or remain fixed in Release 1?] | No | Open (`AD-UC-05` Q1). Default: fixed set of 5 Vietnamese quick-condition chips in Release 1 per FR-02-01. |
| 2 | [NEEDS CLARIFICATION: After saving a condition update, should the Nurse always be navigated to S-F02-01 (Condition history), or returned to whichever screen opened the dialog/form (S-F01-01, S-F01-02, or S-F02-01)?] | No | Open. Default: return to S-F02-01 (or the originating screen) with the confirmation toast "Đã lưu tình trạng cho [Full Name] · [Room]." |

---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID (`.png`), for both layouts.
- [x] A numbered image exists for all 5 states on desktop and mobile, and the numbers match the # column of the element inventory.
- [x] Each element has the same # (`#1`–`#10`) on desktop and mobile.
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-05 is covered by an interaction row.