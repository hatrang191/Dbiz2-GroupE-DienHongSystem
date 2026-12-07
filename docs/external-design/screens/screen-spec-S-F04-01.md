# Screen Spec: S-F04-01 Nurse conversation list and chat (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F04-01 |
| Screen name | Nurse conversation list and chat |
| Actor | Nurse |
| Priority | Should |
| Feature | F-04 Family Communication |
| Activity diagrams | AD-UC-07 (actions "Select a resident conversation", "Type message", "Send message") |
| Layouts | Desktop (`768px` and wider, drawn at `1440x900px`, split-view conversation list + chat, exported 1x) and Mobile (`360–767px`, drawn at `430x932px`, full-screen chat thread, exported 3x) |
| Mockup images | Section 2 (5 states × 2 layouts, each with a numbered version in `.png` format) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a Nurse selects "Tin nhắn" in the sidebar (Desktop), selects "Nhắn gia đình" on S-F01-02 (Resident profile detail) or S-F02-01 (Condition history), or opens a family conversation thread on mobile to read messages from linked family members and send updates back (UC-07). Desktop users click; mobile users tap.

**The user leaves this screen when:**
- Desktop: they switch to another section in the sidebar ("Người cao tuổi" to S-F01-01, or "Cảnh báo" to S-F03-01), or click "Xem hồ sơ" in the conversation header to open the resident's profile detail (S-F01-02).
- Mobile: they tap the Back arrow (`←`) in the top app bar to return to the conversation list / previous screen (S-F01-02 or S-F02-01), or tap "Hồ sơ" in the resident subheader strip to open the resident's profile detail (S-F01-02).

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number (`#1`–`#10`) on desktop and mobile (`—` where a desktop-only element does not appear on mobile). All mockups show the signed-in Nurse ("Lan · Điều dưỡng") chatting with the linked family member ("Nguyễn Thị Lan (Con gái)") of resident "Nguyễn Văn An · Phòng 204".

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F04-01-desktop-numbered.png) | ![mobile default](img/S-F04-01-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F04-01-desktop-empty-numbered.png) | ![mobile empty](img/S-F04-01-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F04-01-desktop-loading-numbered.png) | ![mobile loading](img/S-F04-01-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F04-01-desktop-error-numbered.png) | ![mobile error](img/S-F04-01-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F04-01-desktop-success-numbered.png) | ![mobile success](img/S-F04-01-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F04-01-desktop.png` | `img/S-F04-01-mobile.png` |
| Empty | `img/S-F04-01-desktop-empty.png` | `img/S-F04-01-mobile-empty.png` |
| Loading | `img/S-F04-01-desktop-loading.png` | `img/S-F04-01-mobile-loading.png` |
| Error | `img/S-F04-01-desktop-error.png` | `img/S-F04-01-mobile-error.png` |
| Success | `img/S-F04-01-desktop-success.png` | `img/S-F04-01-mobile-success.png` |

Error images show a network/send failure when sending a message (the typed message remains in the input field so the Nurse can retry without losing their text).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Navigation control | Sidebar toggle (`[=]`) icon button in top-left bar (`56px` high, `colour/text-secondary`) | Back arrow (`←`) icon button at the left of the top app bar (`56px`, `colour/surface`) | Desktop: collapses or expands the sidebar. Mobile: returns to the previous screen / conversation list | Yes | none |
| 2 | Brand header | Brand icon and title ("Diên Hồng · Viện dưỡng lão") in top bar | — | Static brand label | Yes (desktop) | none |
| 3 | Signed-in account menu | Account avatar ("L") and Nurse name/role ("Lan · Điều dưỡng") in top-right bar | — | `Staff Account.full_name`, `Staff Account.role` | Yes (desktop) | none |
| 4 | Sidebar navigation | Left navigation rail ("Người cao tuổi", "Cảnh báo" with badge `2`, "Tin nhắn" active with badge `1`) | — | Static labels + live unread counts | Yes (desktop) | none |
| 5 | Breadcrumb | Section breadcrumb above the split-view card | — | Static "Tin nhắn" | Yes (desktop) | none |
| 6 | Conversation list pane (`Tin nhắn với gia đình`) | Left pane (`320px` wide) with search input ("Tìm theo tên hoặc mã NCT") and resident thread cards showing resident name, room, linked relative name, latest message preview, and unread counter badge (`1`) | — | `Resident Profile.full_name`, `Resident Profile.room`, `Family Account.full_name`, latest `Message.content`, unread count | Yes (desktop) | none |
| 7 | Conversation & resident header | Right pane header showing `Resident Profile.full_name` + " · " + `Resident Profile.room`, relative info ("Người thân: Nguyễn Thị Lan (Con gái) · 0845.549.996"), and "Xem hồ sơ" text link (`colour/primary`) | Top app bar title (`Resident Profile.full_name` + " · " + `Resident Profile.room`) + subheader strip ("Người thân: Nguyễn Thị Lan · 0845.549.996") with "Hồ sơ" text link (`colour/primary`) | `Resident Profile.full_name`, `Resident Profile.room`, `Family Account.full_name`, `Family Account.relationship`, `Family Account.phone` | Yes | none |
| 8 | Message thread / Empty banner / Skeleton | Scrollable conversation history in right pane (`colour/bg`): incoming family bubbles aligned left (`colour/surface-secondary`), outgoing Nurse bubbles aligned right (`colour/pink-light`) with sender name, role, and timestamp (`HH:mm`). Replaced by blue info banner in Empty state, or 3 skeleton bubbles in Loading state | Scrollable conversation history (`colour/bg`) between subheader strip and bottom composer: incoming bubbles aligned left, outgoing Nurse bubbles aligned right. Replaced by blue info banner in Empty state, or 3 skeleton bubbles in Loading state | `Message.content`, `Message.sender_name`, `Message.sender_role`, `Message.sent_at`; Empty state info banner (`colour/info-bg`): "Chưa có tin nhắn nào với gia đình cụ [Full Name]. Nhập tin nhắn bên dưới để bắt đầu trao đổi." | Yes | Formats from `ui-conventions.md` §2 |
| 9 | Message composer & Error banner | Bottom bar in right pane: text input ("Nhập tin nhắn gửi gia đình...") and primary button "Gửi tin nhắn" (`colour/primary`, send icon). In Error state, warning banner (`colour/warning-bg`) "Chưa gửi được tin nhắn. Kiểm tra kết nối và thử lại." appears directly above the input | Fixed bottom composer bar (`colour/surface`): text input ("Nhập tin nhắn...") and primary icon send button (`44x44px`, `colour/primary`). In Error state, warning banner (`colour/warning-bg`) appears directly above the input | `Message.content` draft text | Yes | Non-empty trimmed text required (`FR-04-01`, `BR-04-01`) |
| 10 | Confirmation toast | Dark toast (`colour/toast`, auto-dismisses after 4s) at bottom-right of viewport | Dark toast (`colour/toast`, auto-dismisses after 4s) above fixed bottom message composer bar | "Đã gửi tin nhắn tới gia đình cụ [Full Name]." | No | none |

Which elements appear in which state:

| State | Desktop | Mobile |
|---|---|---|
| Default | 1–9 | 1, 7–9 |
| Empty | 1–9 (#8 shows blue info banner) | 1, 7–9 (#8 shows blue info banner) |
| Loading | 1–9 (#6 shows 2 skeleton cards, #8 shows 3 skeleton bubbles) | 1, 7–9 (#8 shows 3 skeleton bubbles) |
| Error | 1–9 (#9 includes warning banner above composer) | 1, 7–9 (#9 includes warning banner above composer) |
| Success | Default (1–9) + 10 (toast) | Default (1, 7–9) + 10 (toast) |

(On mobile, #2, #3, #4, #5, and #6 never appear because mobile renders the selected conversation thread full-screen with the tab bar hidden per `ui-conventions.md` §4. #10 appears only in the Success state.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | **Desktop:** Shell with sidebar ("Tin nhắn" active with badge `1`), breadcrumb "Tin nhắn", and split-view card: left pane lists resident conversations with search bar ("Tìm theo tên hoặc mã NCT") and unread badge (`1` on `Nguyễn Văn An · Phòng 204`); right pane shows conversation header ("Nguyễn Văn An · Phòng 204", relative info, "Xem hồ sơ"), chronological message bubbles (family on left, Nurse on right), and bottom composer ("Nhập tin nhắn gửi gia đình..." + "Gửi tin nhắn").<br>**Mobile:** Full-screen thread with app bar (`←` + "Nguyễn Văn An · Phòng 204"), subheader strip ("Người thân: Nguyễn Thị Lan · 0845.549.996" + "Hồ sơ"), message bubbles, and fixed bottom composer ("Nhập tin nhắn..." + send icon). | Nurse opens "Tin nhắn" or selects "Nhắn gia đình" from S-F01-02 / S-F02-01 and conversation messages load (FR-04-01, FR-04-02) |
| Empty (no data) | Conversation header and message composer stay visible; the message thread area displays a blue info banner (#8, `colour/info-bg`) stating "Chưa có tin nhắn nào với gia đình cụ [Full Name]. Nhập tin nhắn bên dưới để bắt đầu trao đổi." | Nurse opens a conversation thread for a resident whose linked family has not exchanged any messages yet |
| Loading | Shell/app bar, conversation header, and message composer stay visible; the conversation list (Desktop) and message thread area show grey skeleton placeholders (`colour/surface-secondary`). | Conversation threads or message history are being fetched from the API Server |
| Error | Warning banner (#9, `colour/warning-bg`) displays "Chưa gửi được tin nhắn. Kiểm tra kết nối và thử lại." directly above the message composer; the unsent text ("Chiều nay điều dưỡng sẽ kiểm tra lại cho cụ ạ.") remains preserved in the input field so the Nurse can re-send. | Network error or API failure occurs when Nurse submits a message (`AD-UC-07` error path) |
| Success / confirmation | The sent message bubble appears at the bottom-right of the thread with the Nurse's name, role, and current timestamp (`Lan · Điều dưỡng · 14:42`), the composer input clears, and a dark toast (#10, `colour/toast`, auto-dismisses after 4s) confirms "Đã gửi tin nhắn tới gia đình cụ [Full Name]." | Nurse types a non-empty message and clicks/taps Send, and the server persists and delivers the message (FR-04-01, FR-04-02) |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Sidebar toggle (`[=]`) | Desktop | click | Collapses the sidebar from `240px` to `64px` (icons only) or expands it back | stays |
| 1 | Back arrow (`←` in app bar) | Mobile | tap | Returns to the previous screen / conversation list | S-F01-02 / S-F02-01 / S-F01-01 |
| 4 | Sidebar navigation items | Desktop | click | Opens the selected Nurse destination ("Người cao tuổi" or "Cảnh báo") | S-F01-01 / S-F03-01 |
| 6 | Conversation search input (`Tìm theo tên hoặc mã NCT`) | Desktop | type | Filters the left conversation list by resident name or resident code (`resident_code`) | stays |
| 6 | Conversation thread card | Desktop | click | Loads the selected resident's family conversation thread in the right pane and clears its unread badge | stays (Loading → Default / Empty) |
| 7 | "Xem hồ sơ" / "Hồ sơ" link | Both | click / tap | Opens the selected resident's profile detail screen | S-F01-02 |
| 9 | Message input (`Nhập tin nhắn...`) | Both | type | Updates draft message text; clears error banner once retried | stays |
| 9 | "Gửi tin nhắn" / Send button | Both | click / tap (or press `Enter`) | Validates non-empty message text; if valid, sends message with Nurse identity and current timestamp (`FR-04-01`), appends bubble to thread, clears input, and shows confirmation toast (#10); if network fails, keeps draft text and displays warning banner (#9) | stays (Success or Error) |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | Only authenticated users with the Nurse role may access S-F04-01; unauthorized requests redirect to the user's home screen with an access-denied message. | BR-06-01, FR-06-03 |
| SR-002 | Each conversation thread is scoped 1-to-1 to a single resident (`Resident Profile`) and their linked `Family Account`; messages cannot be sent to unlinked accounts. | BR-04-01, FR-04-01 |
| SR-003 | Messages in a thread are ordered chronologically (oldest at top, newest at bottom) and display the sender's display name, role (`Điều dưỡng` or relationship such as `Con gái`), and timestamp (`HH:mm` or `dd/MM HH:mm`). | FR-04-02 |
| SR-004 | Empty or whitespace-only messages cannot be sent; if sending fails due to a network or server error, the Nurse's typed message is preserved in the composer input alongside an inline warning banner (`colour/warning-bg`). | AD-UC-07, FR-04-01 |
| SR-005 | On mobile (`< 768px`), the bottom tab bar is hidden inside the full-screen chat view so the fixed message composer has maximum vertical space and is never obstructed by navigation tabs (`ui-conventions.md` §4). | `ui-conventions.md` §4 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-04-01 | Enables a Nurse to compose and send text messages to a resident's linked family account |
| FR-04-02 | Displays the two-way message history between Nurse and family in chronological order with sender attribution and timestamps |
| FR-06-03 | Restricts Nurse messaging access to authenticated Nurse accounts and verifies session permissions on every request |

## 8. Responsive and accessibility notes

- Desktop layout (`768px` and wider, drawn at `1440x900px`) uses a two-pane master-detail split card (`320px` conversation list on left + flexible chat thread on right) inside the standard Nurse shell; below `768px` (drawn at `430x932px`), it switches to a full-screen single-thread mobile chat view with a `56px` app bar, resident/relative subheader strip, and fixed bottom message composer (`ui-conventions.md` §3.1, §3.4, §3.5).
- On mobile, the bottom tab bar is hidden on this full-screen chat view, and the scrollable message container includes bottom padding equal to the fixed composer height (`>= 64px`) so the newest message bubble and confirmation toast (#10) are never obscured (`ui-conventions.md` §4, §6).
- Touch targets (Back arrow `←`, "Hồ sơ" link, Send button `44x44px`) meet the `24x24px` minimum (`44x44px` standard on mobile), and every interactive element shows a `2px` `colour/primary` focus ring (`2px` offset) during keyboard navigation (`ui-conventions.md` §6).
- Incoming and outgoing message bubbles distinguish sender side (left vs. right alignment), background fill (`colour/surface-secondary` vs. `colour/pink-light`), and explicit text labels (`Nguyễn Thị Lan (Con gái)` vs. `Lan · Điều dưỡng`), maintaining `>= 4.5:1` body text contrast (`lang="vi"`, `ui-conventions.md` §6, §7.6).

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: Should S-F04-01 support photo/file attachments in Release 1, or strictly plain-text messages?] | No | Open (`AD-UC-07`). Default: plain-text messages only in Release 1 per `FR-04-01`. |
| 2 | [NEEDS CLARIFICATION: Should incoming family messages arrive in real time via WebSocket/Server-Sent Events while the thread is open, or update on polling/refresh?] | No | Open. Default: real-time push updates synced with the unread badge counters (`FR-04-02`). |

---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID (`.png`), for both layouts.
- [x] A numbered image exists for all 5 states on desktop and mobile, and the numbers match the # column of the element inventory.
- [x] Each element has the same # (`#1`–`#10`) on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-07 is covered by an interaction row.