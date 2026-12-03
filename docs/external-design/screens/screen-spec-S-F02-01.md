# Screen Spec: S-F02-01 Condition history (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F02-01 |
| Screen name | Condition history |
| Actor | Nurse |
| Priority | Should |
| Feature | F-02 Condition Tracking |
| Activity diagrams | None (`UC-04 View condition history` is marked `not needed` in `usage-flow.md`; related to `AD-UC-05` append-only history rule) |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (5 states × 2 layouts, each with a numbered version) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a Nurse selects a resident's condition history from S-F01-01 (Resident list) or selects "Lịch sử tình trạng" on S-F01-02 (Resident profile detail), or returns here after saving a new condition on S-F02-02 (Update resident condition). Desktop users click; mobile users tap.

**The user leaves this screen when:**
- Desktop: they use the breadcrumb ("Người cao tuổi" to S-F01-01, or the resident's name to S-F01-02), switch to another section in the sidebar ("Cảnh báo", "Tin nhắn"), click "Nhắn gia đình" (to S-F04-01), or click "Cập nhật tình trạng" (to S-F02-02).
- Mobile: they tap the Back arrow (`←`) in the app bar (to S-F01-02 if opened from the profile, or S-F01-01 if opened from the list), or tap the fixed bottom button "Cập nhật tình trạng" (to S-F02-02).

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show the same resident ("Nguyễn Văn An · Phòng 204") and the month 11/2026.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F02-01-desktop-numbered.png) | ![mobile default](img/S-F02-01-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F02-01-desktop-empty-numbered.png) | ![mobile empty](img/S-F02-01-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F02-01-desktop-loading-numbered.png) | ![mobile loading](img/S-F02-01-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F02-01-desktop-error-numbered.png) | ![mobile error](img/S-F02-01-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F02-01-desktop-success-numbered.png) | ![mobile success](img/S-F02-01-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F02-01-desktop.png` | `img/S-F02-01-mobile.png` |
| Empty | `img/S-F02-01-desktop-empty.png` | `img/S-F02-01-mobile-empty.png` |
| Loading | `img/S-F02-01-desktop-loading.png` | `img/S-F02-01-mobile-loading.png` |
| Error | `img/S-F02-01-desktop-error.png` | `img/S-F02-01-mobile-error.png` |
| Success | `img/S-F02-01-desktop-success.png` | `img/S-F02-01-mobile-success.png` |

Error images show a network/load failure (an access-denied refusal redirects to S-F01-01 per FR-06-03).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Navigation control | Sidebar toggle (`[=]`) icon button in the top bar (`56px` high, `colour/text-secondary`) | Back arrow (`←`) at the left of the app bar | Desktop: collapses or expands the sidebar. Mobile: path back to S-F01-02 or S-F01-01 | Yes | none |
| 2 | Top bar / app bar & navigation | Top bar with brand ("Diên Hồng · Viện dưỡng lão") and signed-in Nurse account menu ("Lan · Điều dưỡng"), plus sidebar destinations ("Người cao tuổi" active, "Cảnh báo" with counter, "Tin nhắn" with counter) | App bar title "Lịch sử tình trạng" (`56px`, `colour/surface`, no counters per `ui-conventions.md` §4) | Static labels; counters on desktop only | Yes | none |
| 3 | Breadcrumb | Navigation trail above the page card | — | "Người cao tuổi > " + `Resident Profile.full_name` + " > Lịch sử tình trạng" | Yes (desktop) | none |
| 4 | Resident heading | Page card title "Lịch sử tình trạng: " + `Resident Profile.full_name` + " · " + `resident.room` | Left part of the header card: `Resident Profile.full_name` (bold) with `resident.room` ("Phòng 204") below | `Resident Profile.full_name`, `resident.room` | Yes | none |
| 5 | Message family (`Nhắn gia đình`) | Secondary button with chat icon in the page card header (`1px colour/border-strong`) | — | Static label | Yes (desktop) | none |
| 6 | Period filter | Label "Thời gian:" + month dropdown (`Tháng MM/yyyy`, e.g., "Tháng 11/2026") below the title | Month dropdown (`MM/yyyy`, e.g., "11/2026") at the right of the header card | Month list; defaults to the current month | Yes | Valid month selection |
| 7 | Immutability note | Helper text, right-aligned on the filter row | — | Static "Bản ghi đã lưu không thể chỉnh sửa hoặc xóa (FR-02-03)." in `colour/text-secondary` | Yes (desktop) | none |
| 8 | Message area (Empty / Error / Toast) | Info or warning banner in place of the timeline; toast bottom-right | Info or warning banner in place of the timeline; toast above the fixed bottom button | Empty: info banner (`colour/info-bg`, info icon) "Chưa có bản ghi tình trạng nào cho cụ [Full Name] trong tháng [MM/yyyy]." Error: warning banner (`colour/warning-bg`, warning icon) "Không thể tải lịch sử tình trạng. Kiểm tra kết nối và thử lại." with a "Thử lại" secondary button (right of the text on desktop, below it on mobile). Success: dark toast (`colour/toast`) "Đã lưu tình trạng cho [Full Name] · [Room]." | No | none |
| 9 | Condition history timeline | Record list inside the page card | Stacked record cards below the header card | `Resident Condition` records sorted newest first: condition text (`condition.value`), timestamp and nurse (`condition.updated_at` · "Điều dưỡng " + `condition.nurse_name`), and a "Mới nhất" pill badge (`colour/pink-light`, `colour/primary`) on the top record. No Edit, Copy or Delete actions | Yes | Formats from `ui-conventions.md` §2 (`dd/MM/yyyy HH:mm`) |
| 10 | Update condition (`Cập nhật tình trạng`) | Primary button with edit icon in the page card header (right, `colour/primary`) | Full-width button fixed at the bottom (`44px+` tall, `colour/primary`) | Static label | Yes | none |

Which elements appear in which state:

| State | Desktop | Mobile |
|---|---|---|
| Default | 1–7, 9, 10 | 1, 2, 4, 6, 9, 10 |
| Empty | 1–7, 8 (info banner), 10 | 1, 2, 4, 6, 8 (info banner), 10 |
| Loading | 1–7, 9 (4 skeleton cards), 10 | 1, 2, 4, 6, 9 (4 skeleton cards), 10 |
| Error | 1–7, 8 (warning banner), 10 | 1, 2, 4, 6, 8 (warning banner), 10 |
| Success | Default + 8 (toast); the top record of #9 is highlighted | Default + 8 (toast); the top record of #9 is highlighted |

(#9 is hidden in the Empty and Error states; #8 replaces it. On mobile, #3, #5 and #7 never appear.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Desktop: shell with sidebar, breadcrumb and a page card titled "Lịch sử tình trạng: [Full Name] · [Room]" with "Nhắn gia đình" and "Cập nhật tình trạng" buttons, the month filter ("Tháng 11/2026"), the append-only note and the list of saved condition records (newest on top with "Mới nhất" badge). Mobile: app bar ("Lịch sử tình trạng"), header card ("Nguyễn Văn An · Phòng 204", "11/2026"), stacked record cards (newest on top with "Mới nhất" pill badge) and the fixed bottom button "Cập nhật tình trạng". | Nurse opens condition history for a resident and records load (FR-02-04) |
| Empty (no data) | Everything except the record list stays visible (header, buttons, month filter; on mobile also the fixed bottom button); the list is replaced by an info banner (#8) "Chưa có bản ghi tình trạng nào cho cụ [Full Name] trong tháng [MM/yyyy]." | No `Resident Condition` record exists for the resident in the selected month |
| Loading | Everything except the record list stays visible; the list area shows 4 grey skeleton card placeholders (`colour/surface-secondary`). | Condition history records are being fetched from the API Server (first load, month change or "Thử lại") |
| Error | Warning banner (#8) "Không thể tải lịch sử tình trạng. Kiểm tra kết nối và thử lại." with a "Thử lại" secondary button; the record list is hidden and the rest of the screen stays visible. | The API request to fetch condition history fails or times out |
| Success / confirmation | The newly saved record appears at the top of the timeline highlighted with `colour/pink-light` background, `1px colour/primary` border, the suffix "(Vừa cập nhật)" and the "Mới nhất" badge; a dark toast (#8, `colour/toast`, auto-dismisses after 4s) confirms "Đã lưu tình trạng cho [Full Name] · [Room]." Bottom-right on desktop; above the fixed bottom button on mobile. | Redirected from S-F02-02 after saving a new condition record (FR-02-02, FR-02-03) |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Sidebar toggle (`[=]`) | Desktop | click | Collapses the sidebar from 240px to 64px (icons only) or expands it back | stays |
| 1 | Back arrow (`←`) | Mobile | tap | Returns to the previous screen without changes | S-F01-02 (if opened from profile) or S-F01-01 (if opened from list) |
| 2 | Sidebar menu items | Desktop | click | Opens the selected Nurse destination ("Người cao tuổi", "Cảnh báo" or "Tin nhắn") | S-F01-01 / S-F03-01 / S-F04-01 |
| 3 | Breadcrumb ("Người cao tuổi") | Desktop | click | Returns to the resident list | S-F01-01 |
| 3 | Breadcrumb (`Resident Profile.full_name`) | Desktop | click | Returns to the resident's profile detail | S-F01-02 |
| 5 | "Nhắn gia đình" button | Desktop | click | Opens the conversation thread with the resident's linked family | S-F04-01 |
| 6 | Month dropdown (`Thời gian`) | Both | click / tap, select | Filters and reloads condition records for the chosen month | stays (Loading → Default / Empty / Error) |
| 8 | "Thử lại" button (Error banner) | Both | click / tap (Error state) | Re-fetches the resident's condition history for the selected month | stays (Loading → Default / Empty / Error) |
| 10 | "Cập nhật tình trạng" button | Desktop | click | Opens the Update resident condition record dialog (with history) | S-F02-02 |
| 10 | "Cập nhật tình trạng" button | Mobile | tap | Opens the full-screen Update resident condition form | S-F02-02 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Only authenticated users with the Nurse role may view condition history; unauthorized requests go to the user's home screen with an access-denied message. | BR-06-01, FR-06-03 |
| SR-002 | Condition records are displayed in reverse chronological order (newest first) showing the condition value, timestamp (`dd/MM/yyyy HH:mm`) and the recording nurse's name. | FR-02-02, FR-02-04 |
| SR-003 | Saved condition records are strictly immutable (append-only): no Edit, Copy or Delete control is provided on any record in the timeline. | BR-02-01, FR-02-03 |
| SR-004 | Status badges ("Mới nhất") and banners never rely on colour alone; banners pair semantic icons with clear Vietnamese text (`lang="vi"`). | `ui-conventions.md` §4, §6 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-02-02 | Displays the saved timestamp and nurse's name alongside each condition record |
| FR-02-03 | Enforces read-only presentation of historical condition records without overwrite or delete actions |
| FR-02-04 | Lists all condition records of the selected resident in chronological order, filtered by month, on desktop and mobile |
| FR-06-03 | Restricts access to the Nurse role and verifies session permissions on every request |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`): the desktop shell with sidebar navigation, breadcrumb and a full-width page card. Below `768px`, down to `360px`, it becomes a full-screen mobile timeline with an app bar, a resident & month header card and a fixed bottom primary button (`ui-conventions.md` §3.1, §3.5).
- On mobile, the fixed bottom button is at least `44px` tall, and the scrollable timeline has bottom padding equal to the button area so the last record card is never covered (`ui-conventions.md` §6). The toast sits above the button.
- Touch targets (Back icon button, month dropdown, "Thử lại") meet the `24x24px` minimum (`44x44px` standard); zoom stays enabled (`lang="vi"`).
- Body text contrast is at least `4.5:1` (`colour/text-primary` on `colour/surface` is `15.4:1`; `colour/primary` on `colour/pink-light` is `4.8:1`), and every interactive element shows a `2px` `colour/primary` focus ring (`2px` offset) when navigated by keyboard (`ui-conventions.md` §6, §7.6).
- Information and warning banners combine semantic icons (info circle, warning triangle) with descriptive Vietnamese text (`lang="vi"`).

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: Should the period filter also include an "All time" (Tất cả) option in addition to individual months (`MM/yyyy`), or only monthly buckets?] | No | Open. Default: monthly buckets (`Tháng MM/yyyy` on desktop, `MM/yyyy` on mobile) defaulting to the current month per `ui-conventions.md` §3.3. |
| 2 | [NEEDS CLARIFICATION: Should condition records display structured vital-sign fields if added in a future release, or remain a single condition text entry?] | No | Open (`ui-conventions.md` §3.6). Default: single condition value per record in Release 1 per FR-02-02. |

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
- [x] Every linked FR exists in the Function List, and every action of this screen is covered by an interaction row.
