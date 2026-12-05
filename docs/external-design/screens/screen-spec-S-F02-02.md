# Screen Spec: S-F02-02 Update resident condition

| Field | Value | 
| ----- | ----- | 
| Screen ID | S-F02-02 | 
| Screen name | Update resident condition | 
| Actor | Nurse | 
| Priority | Must | 
| Feature | F-02 Condition Tracking | 
| Activity diagrams | AD-UC-05 (actions "Show the resident's current condition and quick-condition options", "Enter a custom condition or pick a quick-condition option", "Save the condition") | 
| Mockup images | Desktop (`1440px`): `img/S-F02-02-desktop.png` & 5 numbered state images; Mobile (`430px`): `img/S-F02-02-mobile.png` & 5 numbered state images (section 2) | 
| Frame width | Desktop: 1440px (record dialog with history up to 1040px); Mobile: 430px | 
| Figma frame | not used (drawn as an HTML wireframe) | 
| Status | Done | 

## 1. Purpose

**Shown when:** a Nurse clicks/taps "Cập nhật tình trạng" (Update condition) from S-F01-01 (Resident list), S-F01-02 (Resident profile detail), or S-F02-01 (Condition history) to record a new condition update for a resident (UC-05).

**The user leaves this screen when:** the condition record is saved with valid text (navigating to S-F02-01 or back to the triggering screen with a success toast), when they click/tap "Xem tất cả bản ghi →" to view the full timeline on S-F02-01, or when they close/cancel the dialog via `[x]`, "Đóng", `Esc` (Desktop), or the Back arrow button (`←`) in the app bar (Mobile) without saving.

## 2. Mockup

### 2.1 Desktop (`1440x900px`)

![S-F02-02 Desktop Default](img/S-F02-02-desktop.png)

**Numbered (Desktop):** each number matches the **Desktop #** column of the element inventory in section 3. The top warning banner and inline field error appear in the error state (`S-F02-02-desktop-error-numbered.png`), the empty-state info banner `#6` appears in `S-F02-02-desktop-empty-numbered.png`, and the confirmation toast `#10` appears in `S-F02-02-desktop-success-numbered.png`.

| Default, numbered | Error, numbered |
|---|---|
| ![S-F02-02 desktop default numbered](img/S-F02-02-desktop-numbered.png) | ![S-F02-02 desktop error numbered](img/S-F02-02-desktop-error-numbered.png) |

| Empty, numbered | Loading, numbered |
|---|---|
| ![S-F02-02 desktop empty numbered](img/S-F02-02-desktop-empty-numbered.png) | ![S-F02-02 desktop loading numbered](img/S-F02-02-desktop-loading-numbered.png) |

| Success, numbered |
|---|
| ![S-F02-02 desktop success numbered](img/S-F02-02-desktop-success-numbered.png) |

### 2.2 Mobile (`430x932px`)

![S-F02-02 Mobile Default](img/S-F02-02-mobile.png)

**Numbered (Mobile):** each number matches the **Mobile #** column of the element inventory in section 3. The top warning banner and inline field error appear in the error state (`S-F02-02-mobile-error-numbered.png`), and the confirmation toast `#6` appears above the bottom CTA button in `S-F02-02-mobile-success-numbered.png`.

| Default, numbered | Error, numbered |
|---|---|
| ![S-F02-02 mobile default numbered](img/S-F02-02-mobile-numbered.png) | ![S-F02-02 mobile error numbered](img/S-F02-02-mobile-error-numbered.png) |

| Empty, numbered | Loading, numbered |
|---|---|
| ![S-F02-02 mobile empty numbered](img/S-F02-02-mobile-empty-numbered.png) | ![S-F02-02 mobile loading numbered](img/S-F02-02-mobile-loading-numbered.png) |

| Success, numbered |
|---|
| ![S-F02-02 mobile success numbered](img/S-F02-02-mobile-success-numbered.png) |

### 2.3 State image reference

| State | Desktop image | Mobile image | Notes |
| ----- | ----- | ----- | ----- |
| Default | `img/S-F02-02-desktop.png` (`-numbered.png`) | `img/S-F02-02-mobile.png` (`-numbered.png`) | Pre-filled with "Ổn định" and prior history cards |
| Empty | `img/S-F02-02-desktop-empty.png` (`-numbered.png`) | `img/S-F02-02-mobile-empty.png` (`-numbered.png`) | Resident has no prior condition records in the history pane/card |
| Loading | `img/S-F02-02-desktop-loading.png` (`-numbered.png`) | `img/S-F02-02-mobile-loading.png` (`-numbered.png`) | Skeleton placeholders shown while fetching data |
| Error | `img/S-F02-02-desktop-error.png` (`-numbered.png`) | `img/S-F02-02-mobile-error.png` (`-numbered.png`) | Validation error when condition input is empty (FR-02-01) |
| Success | `img/S-F02-02-desktop-success.png` (`-numbered.png`) | `img/S-F02-02-mobile-success.png` (`-numbered.png`) | Appends new record and displays confirmation toast |

All colours, fonts and corners come from the design tokens in
[ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

| Desktop # | Mobile # | Element | Type | Content / data source | Required | Validation | 
| :---: | :---: | ----- | ----- | ----- | ----- | ----- | 
| 1 | 1 | Dialog / App bar header | Record dialog header (Desktop) / Mobile top bar + summary card (Mobile) | **Desktop:** Title "Cập nhật tình trạng: " + `Resident Profile.full_name` + " · " + `Resident Profile.room` (e.g., "Cập nhật tình trạng: Nguyễn Văn An · Phòng 204") and `[x]` icon button on the right.<br>**Mobile:** Back arrow button (`←`) + title "Cập nhật tình trạng" (`56px` height, `colour/surface`, tab bar hidden), followed by summary card showing `Resident Profile.full_name` + " · " + `Resident Profile.room`. | Yes | none | 
| 2 | 2 | Required legend & form error banner | Helper text / Warning banner | Static legend `* bắt buộc` in `colour/text-secondary`; in Error state, top warning banner (`colour/warning-bg`) displays "Chưa thể lưu tình trạng. Vui lòng nhập nội dung tình trạng bên dưới." | Yes (legend) / No (banner) | none | 
| 3 | 3 | Condition input (`Tình trạng *`) | Text input | `Resident Condition.value`; pre-filled with the active quick-condition or current value ("Ổn định"), placeholder "Nhập hoặc chọn gợi ý bên dưới" when cleared; displays inline warning banner ("Tình trạng đang trống. Nhập tình trạng và lưu lại.") and `2px colour/warning` border when invalid | Yes | Non-empty string required (FR-02-01, BR-02-02) | 
| 4 | 3 / 5 | Quick-condition chips & audit note | Chip group + helper text | Label "Gợi ý:" with selectable pill chips ("Ổn định", "Sốt nhẹ", "Ăn ít", "Đau khớp gối", "Mệt mỏi"; selected chip uses `colour/pink-light` fill and `colour/primary` border/text), plus static note "Bản ghi sẽ được lưu kèm thời gian hiện tại và tên của bạn." (grouped inside form card `#3` / `#5` on Mobile) | Yes | none | 
| 5 | 4 | History pane header & period filter | Section heading + dropdown | **Desktop:** Heading "Lịch sử tình trạng" and month selector dropdown (`MM/yyyy`, e.g., "11/2026") on the right of the side pane.<br>**Mobile:** Card heading "3 bản ghi gần nhất" inside the bottom summary card (`#4`). | Yes | Valid month selection (Desktop) | 
| 6 | 4 | Recent condition history list | Read-only record cards | Chronological list (newest first) of prior `Resident Condition` records (`3` most recent on Mobile) showing `condition.updated_at` (`dd/MM HH:mm`), `condition.nurse_name`, and `condition.value`; replaced by an info banner ("Chưa có bản ghi trước đó cho cụ \[Full Name\].") when no prior records exist | No | formats from `ui-conventions.md` §2 | 
| 7 | 4 | View all records link (`Xem tất cả bản ghi →`) | Text link | Static link (`colour/primary`) at the bottom of the history side pane (Desktop) or inside the "3 bản ghi gần nhất" card (Mobile) | No | none | 
| 8 | 5 | Save condition (`Lưu tình trạng`) | Primary button | **Desktop:** Right footer action button (`colour/primary`).<br>**Mobile:** Full-width primary button fixed at the bottom (`44px+` height, `colour/primary`). | Yes | none | 
| 9 | 1 | Close / Back action (`Đóng` / `←`) | Secondary button (Desktop) / Back icon button (Mobile) | **Desktop:** Left footer action button "Đóng" (`1px colour/border-strong`) or header `[x]`.<br>**Mobile:** Back arrow button (`←`) in the top app bar. | Yes | none | 
| 10 | 6 | Save confirmation toast | Toast notification | Dark toast (`colour/toast`, auto-dismisses after 4s) shown at bottom-right (Desktop) or above the fixed bottom button (Mobile) confirming "Đã lưu tình trạng cho \[Full Name\] · \[Room\]." | No | none | 

## 4. States

| State | What the user sees | Trigger | 
| ----- | ----- | ----- | 
| Default | **Desktop (`1440x900px`):** Two-column record dialog with history (`1040px` max width) over a dimmed backdrop (`colour/scrim`). Left column (`60%`) shows the condition input ("Ổn định"), quick-condition chips, and audit note; right column (`40%`) shows the month filter ("11/2026"), recent read-only condition records, and "Xem tất cả bản ghi →" link; footer shows "Đóng" and "Lưu tình trạng".<br>**Mobile (`430x932px`):** Full-screen mobile form with app bar ("Cập nhật tình trạng"), resident card ("Nguyễn Văn An · Phòng 204"), condition form card (input pre-filled with "Ổn định", 5 quick-condition chips, audit note), "3 bản ghi gần nhất" card with "Xem tất cả bản ghi →" link, and fixed bottom primary button "Lưu tình trạng". | Nurse clicks/taps "Cập nhật tình trạng" on S-F01-01, S-F01-02, or S-F02-01 (UC-05) | 
| Empty (no data) | Condition input and quick-condition chips appear as normal; the right history pane (Desktop) or "3 bản ghi gần nhất" card (Mobile) displays an info banner (`colour/info-bg`) stating "Chưa có bản ghi trước đó cho cụ \[Full Name\]." instead of prior record cards. | Resident has no previously saved `Resident Condition` records (in the selected month on Desktop) | 
| Loading | Dialog/app bar header, history heading, and primary/secondary action buttons remain visible; form controls and recent history list are replaced by grey skeleton placeholders (`colour/surface-secondary`). | Resident condition data and recent history are being fetched from API Server | 
| Error | Top warning banner (`colour/warning-bg`) displays "Chưa thể lưu tình trạng. Vui lòng nhập nội dung tình trạng bên dưới."; `Tình trạng *` input shows placeholder "Nhập hoặc chọn gợi ý bên dưới" with a `2px colour/warning` border and an inline warning banner ("Tình trạng đang trống. Nhập tình trạng và lưu lại.") underneath. | Nurse clears the condition input and clicks/taps "Lưu tình trạng" with an empty value (FR-02-01) | 
| Success / confirmation | New `Resident Condition` record is appended (without overwriting prior records), a dark toast (`colour/toast`, auto-dismisses after 4s) confirms "Đã lưu tình trạng cho \[Full Name\] · \[Room\].", and the screen navigates to S-F02-01 (or back to the originating screen). | Server validates and appends the new condition record with current timestamp and nurse name (FR-02-02, FR-02-03) | 

## 5. Interactions and navigation

| \# | Element | User action | System response | Goes to screen | 
| ----- | ----- | ----- | ----- | ----- | 
| 1 | `Tình trạng *` text input | type | Updates condition text; clears inline validation error highlight if corrected | stays | 
| 2 | Quick-condition chips ("Ổn định", "Sốt nhẹ", "Ăn ít", "Đau khớp gối", "Mệt mỏi") | click / tap | Selects the chip and populates `Tình trạng *` with the chosen condition text | stays | 
| 3 | Month dropdown (`11/2026` in Desktop history pane) | select | Reloads the read-only history cards in the right pane for the selected month | stays | 
| 4 | "Xem tất cả bản ghi →" link | click / tap | Closes dialog/form and opens the full condition history timeline for the resident | S-F02-01 | 
| 5 | "Lưu tình trạng" button | click / tap | Validates non-empty condition (FR-02-01); if empty, displays top and inline warning banners; if valid, appends a new `Resident Condition` record with current timestamp and nurse name (FR-02-02, FR-02-03), updates resident's current status, and shows success toast | stays (Error state) or S-F02-01 (Success) | 
| 6 | "Đóng" button / `[x]` icon / `Esc` key (Desktop) or Back button `←` (Mobile) | click / tap / press | If unsaved changes exist, opens confirm modal ("Close without saving?"); otherwise closes dialog/form without saving and returns to previous screen | S-F01-01 / S-F01-02 / S-F02-01 | 

## 6. Screen-level rules

| Rule ID | Rule | Source | 
| ----- | ----- | ----- | 
| SR-001 | Only authenticated users with the Nurse role may record condition updates; unauthorized requests redirect to the user's home screen with an access-denied message. | BR-06-01, FR-06-03 | 
| SR-002 | A condition update is saved only when `Tình trạng *` is non-empty (entered manually or selected from a quick-condition chip); empty submissions are rejected with inline validation warnings and no data is persisted. | FR-02-01 | 
| SR-003 | Every saved condition update automatically records the current system timestamp (`dd/MM/yyyy HH:mm`) and the signed-in Nurse's name alongside the condition value. | FR-02-02 | 
| SR-004 | Saving a new condition update appends a new record to the resident's history and updates the resident's current condition summary; historical records are never overwritten or deleted. | BR-02-01, BR-02-02, FR-02-03 | 
| SR-005 | Closing the dialog/form via `[x]`, "Đóng", `Esc`, or Back (`←`) after modifying the condition input prompts the Nurse to confirm discarding unsaved changes (`ui-conventions.md` §3.3, §5). | `ui-conventions.md` §3.3 | 

## 7. Linked requirements

| FR ID | What this screen does for it | 
| ----- | ----- | 
| FR-02-01 | Provides the condition input field and quick-condition chips (Desktop & Mobile), and validates that a non-empty condition is entered before saving | 
| FR-02-02 | Automatically attaches the current timestamp and signed-in Nurse's name when saving a condition record | 
| FR-02-03 | Appends each new condition update as a separate immutable record while displaying read-only prior records in the side pane (Desktop) or recent records card (Mobile) | 
| FR-06-03 | Restricts condition updates to the Nurse role and verifies session permissions on submission | 

## 8. Responsive and accessibility notes

* **Desktop (`768px` and wider, drawn at `1440x900px`):** renders S-F02-02 as a centred two-column record dialog with history (`max-width: 1040px`, `size/dialog-with-history`, 60% form / 40% history) over a `55%` scrim (`colour/scrim`). Keyboard focus is trapped inside the open record dialog, and pressing `Esc` triggers the close/unsaved-changes flow (`ui-conventions.md` §3.1, §3.3, §6).

* **Mobile (below `768px`, drawn at `430x932px`, supported down to `360px`):** switches to a single-column full-screen mobile form with the mobile tab bar hidden and a fixed bottom primary button ("Lưu tình trạng", at least `44px` tall) with matching bottom padding on the scrollable container so the "Xem tất cả bản ghi →" link and recent cards are never covered (`ui-conventions.md` §3.5, §4, §6).

* Required fields are marked with `*` in `colour/text-primary` (explained by `* bắt buộc` at the top) rather than red, reserving `colour/error` exclusively for resident medical alerts; validation warnings use `colour/warning` (`#B45309` on `#FEF3C7`, `4.5:1` contrast) paired with a warning icon (`ui-conventions.md` §3.6, §4, §7.6).

* Every input, chip, and button displays a `2px` `colour/primary` focus ring (`2px` offset), touch targets meet `24x24px` minimums (`44x44px` standard), and browser zoom remains enabled (`lang="vi"`, `ui-conventions.md` §6).

## 9. Open questions

| \# | Question | Blocking? | Status | 
| ----- | ----- | ----- | ----- | 
| 1 | \[NEEDS CLARIFICATION: Should the quick-condition chip list ("Ổn định", "Sốt nhẹ", "Ăn ít", "Đau khớp gối", "Mệt mỏi") be configurable by Admin in a future release, or remain fixed in Release 1?\] | No | Open (`AD-UC-05` Q1). Default: fixed set of 5 Vietnamese quick-condition chips in Release 1 per FR-02-01. | 
| 2 | \[NEEDS CLARIFICATION: After saving a condition update, should the Nurse always be navigated to S-F02-01 (Condition history), or returned to whichever screen opened the dialog/form (S-F01-01, S-F01-02, or S-F02-01)?\] | No | Open. Default: return to S-F02-01 (or the originating screen) with the confirmation toast "Đã lưu tình trạng cho \[Full Name\] · \[Room\]." | 

## Completion checklist

* \[x\] The mockups are separate cropped image files, named with the Screen ID, at the Desktop (`1440px`) and Mobile (`430px`) frame widths.

* \[x\] All numbered state images exist for both Desktop and Mobile, and their numbers match the Desktop # and Mobile # columns of the element inventory.

* \[x\] Every visible element in the mockups appears in the element inventory.

* \[x\] Every colour in the mockups is a design token from ui-conventions.md.

* \[x\] Every input element has a validation rule or an explicit "none".

* \[x\] All five states are filled in for both Desktop and Mobile.

* \[x\] Every navigation target is a Screen ID that exists in the Screen List.

* \[x\] Every element that displays data names the field it displays.

* \[x\] Every linked FR exists in the Function List, and every action of this screen in AD-UC-05 is covered by an interaction row.
