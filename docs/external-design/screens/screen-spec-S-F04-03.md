# Screen Spec: S-F04-03 Chat with nurse (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F04-03 |
| Screen name | Chat with nurse |
| Actor | Residents' Family |
| Priority | Should |
| Feature | F-04 Family Communication |
| Activity diagrams | AD-UC-09 (family action "Send message to nurses"; the thread also displays messages sent by nurses) |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (5 states × 2 layouts, each with a numbered version) |
| Figma frame | not used (drawn as an HTML wireframe) |
| Status | Done |

## 1. Purpose

**Shown when:** a signed-in Residents' Family member opens "Tin nhắn" (sidebar on desktop; tab bar of S-F04-02 on mobile) to read the conversation with the nursing team and send a message (UC-09, FR-04-03, FR-04-04).

**The user leaves this screen when:** they go to S-F04-02 or S-F03-02 from the sidebar (desktop), or tap the Back arrow (mobile). The mobile chat is full-screen without a tab bar.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile; an element that does not exist on mobile has no number in the mobile images.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F04-03-desktop-numbered.png) | ![mobile default](img/S-F04-03-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F04-03-desktop-empty-numbered.png) | ![mobile empty](img/S-F04-03-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F04-03-desktop-loading-numbered.png) | ![mobile loading](img/S-F04-03-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F04-03-desktop-error-numbered.png) | ![mobile error](img/S-F04-03-mobile-error-numbered.png) |
| Success | ![desktop success](img/S-F04-03-desktop-success-numbered.png) | ![mobile success](img/S-F04-03-mobile-success-numbered.png) |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F04-03-desktop.png` | `img/S-F04-03-mobile.png` |
| Empty | `img/S-F04-03-desktop-empty.png` | `img/S-F04-03-mobile-empty.png` |
| Loading | `img/S-F04-03-desktop-loading.png` | `img/S-F04-03-mobile-loading.png` |
| Error | `img/S-F04-03-desktop-error.png` | `img/S-F04-03-mobile-error.png` |
| Success | `img/S-F04-03-desktop-success.png` | `img/S-F04-03-mobile-success.png` |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Top bar | Shell header: sidebar toggle `[=]`, brand ("Diên Hồng · Viện dưỡng lão") | App bar (`56px`, `colour/surface`) | Static | Yes | none |
| 2 | Main navigation | Left sidebar (240px): "Tình trạng", "Cảnh báo", "Tin nhắn" with unread count badge | — | Family destinations; badge hidden at 0, `99+` above 99 (`ui-conventions.md` §2, §3.4) | Yes (desktop) | none |
| 3 | Account | User menu at the top right: avatar, full name, role "Người thân", dropdown arrow | — | Signed-in `User Account & Role` | Yes | none |
| 4 | Active menu item | Highlights "Tin nhắn": `colour/pink-light` fill, `colour/primary` text/icon, 3px `colour/accent` left bar | — | Current section | Yes (desktop) | none |
| 5 | Back navigation | Breadcrumb "Tin nhắn" | Back arrow (`←`, `44×44px`) at the left of the app bar | Static; Back returns to the previous screen | Yes | none |
| 6 | Screen title | — | Static title "Tin nhắn" in the app bar | Static | Yes (mobile) | none |
| 7 | Conversation header | Header of the `600px` chat card | Fixed band below the app bar | Resident name · room, e.g. "Cụ Nguyễn Văn An · Phòng 204"; subtitle "Trao đổi với điều dưỡng" | Yes | none |
| 8 | Message history | Scrollable area inside the chat card | Scrollable area between the header and the composer | This resident's conversation, oldest to newest | Yes | none |
| 9 | Family message bubble | Right-aligned bubble in the card, `colour/pink-light` | Right-aligned bubble, up to `300px` wide, `colour/pink-light` | Text, sender name, time `HH:mm` (FR-04-03) | Conditional | none |
| 10 | Nurse message bubble | Left-aligned bubble in the card, `colour/surface-secondary` | Left-aligned bubble, up to `300px` wide, `colour/surface-secondary` | Text, "Điều dưỡng", time `HH:mm` (FR-04-04) | Conditional | none |
| 11 | Message input | Input at the bottom of the card, placeholder "Nhập tin nhắn gửi điều dưỡng..." | Input in the docked composer, placeholder "Nhập tin nhắn..." | Draft text; kept when sending fails | Yes | Not empty or whitespace-only (provisional, see section 9) |
| 12 | Send button | "Gửi tin nhắn" (`108×44px`) right of the input | "Gửi" (`88×44px`) right of the input | Submits #11 (FR-04-03) | Yes | none |
| 13 | Message area | Banner inside the chat card (error: above the composer) | Banner in the message area, without an icon in the current design | Empty: info banner "Chưa có tin nhắn nào với điều dưỡng. Nhập tin nhắn bên dưới để bắt đầu trao đổi." Error: warning banner "Chưa gửi được tin nhắn. Kiểm tra kết nối và thử lại." | No | none |
| 14 | Success toast | Dark toast at the bottom-right of the screen | Dark full-width toast below the sent message | "Đã gửi tin nhắn tới điều dưỡng."; auto-dismisses after 4s | No (Success only) | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–5, 7–12 (desktop); 1, 5–12 (mobile) |
| Empty | 1–5, 7, 11–13 (desktop); 1, 5–7, 11–13 (mobile) |
| Loading | 1–5, 7, 8, 11, 12 (desktop); 1, 5–8, 11, 12 (mobile); #8 is a skeleton |
| Error | 1–5, 7–13 (desktop); 1, 5–13 (mobile) |
| Success | 1–5, 7–12, 14 (desktop); 1, 5–12, 14 (mobile) |

(On mobile, 2, 3 and 4 never appear; 6 appears only on mobile.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Conversation header, messages (family right, nurse left) and composer. Desktop: sidebar shell with a centred `600px` chat card. Mobile: full-screen chat with Back arrow, composer docked at the bottom, no tab bar. | History retrieved (FR-04-03, FR-04-04) |
| Empty (no messages) | Header and composer stay; an information banner (`colour/info-bg`) replaces the history, inside the card on desktop and below the header on mobile. | The conversation has no message yet |
| Loading | Header and composer stay; three skeleton bubbles (`colour/surface-secondary`) alternate left and right. | History being fetched |
| Error (send failure) | History stays; a warning banner (`colour/warning-bg`) appears and the draft is kept in the input. Desktop: banner above the composer. Mobile: banner below the last message. | Sending fails |
| Success / confirmation | The new message appears bottom right, the input is cleared and a dark toast (`colour/toast`, auto-dismisses after 4s) confirms: bottom-right of the screen on desktop, below the sent message on mobile. | Message stored and accepted as sent (FR-04-03) |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Sidebar toggle `[=]` in top bar | Desktop | click | Collapses the sidebar from 240px (icons + labels) to 64px (icons only), or expands it back | stays |
| 2 | "Tình trạng" menu item | Desktop | click | Opens the resident condition screen | S-F04-02 |
| 2 | "Cảnh báo" menu item | Desktop | click | Opens the alert notices | S-F03-02 |
| 3 | Account menu (top right) | Desktop | click | Opens the account menu (contents not specified) | stays |
| 4 | "Tin nhắn" (active) | Desktop | click | Stays on the current screen | stays |
| 5 | Back arrow (`←`) | Mobile | tap | Returns to the previous screen, normally the family home | S-F04-02 |
| 8 | Message history | Both | scroll | Shows older or newer messages | stays |
| 11 | Message input | Both | type | Updates the draft | stays |
| 12 | Send button | Both | click / tap | Stores and delivers the message to the nurse on duty. Success: appends it (#9), clears #11, shows #14. Failure: shows #13 and keeps the draft | stays (Success or Error) |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| ------- | ---- | ------ |
| SR-001 | This screen displays the conversation associated with the resident identified in the conversation header. Messages from different resident conversations must not be mixed. | SD-UC-09 |
| SR-002 | Family messages are displayed on the right and messages from the nursing team on the left; each message shows its sender label and time. | `ui-conventions.md` §4 |
| SR-003 | When a family member sends a message, the system must store it and deliver it to the nurse on duty. | FR-04-03 |
| SR-004 | When a nurse sends a message to the family, the system must store it and deliver it to that family account; the new message is shown in this conversation. | FR-04-04 |
| SR-005 | Messages are displayed in chronological order, with the newest message at the bottom of the thread. | `ui-conventions.md` §4 |
| SR-006 | A conversation can continue after a message has been added. Neither the family member nor the nurse is required to reply to every message. | AD-UC-09, d2 `[yes]` loop and reading notes |
| SR-007 | The mobile chat thread is full-screen; the bottom tab bar is hidden and the composer stays docked at the bottom. On desktop the chat is a centred `600px` card inside the shell. | `ui-conventions.md` §3.5, §4 |

## 7. Linked requirements

| FR ID | What this screen does for it |
| ----- | ---------------------------- |
| FR-04-03 | Allows a family member to send a message; the system stores it and delivers it to the nurse on duty. |
| FR-04-04 | Displays messages sent by a nurse to the family account in the same conversation; the system stores and delivers the nurse’s message. |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`). Below `768px`, down to `360px`, the screen switches to the mobile layout (`ui-conventions.md` §3.1).
- Desktop shows a centred `600px` conversation card; mobile is full-screen with a docked `76px` composer. The thread scrolls without moving the header or composer.
- New messages and send feedback are announced through a polite live region without moving focus; sender and time are exposed to assistive technology.
- Body text contrast is at least `4.5:1`; focus rings are a `2px` `colour/primary` outline offset by `2px`; touch targets are at least `44px` high on mobile; zoom stays enabled; page language is `vi` (`ui-conventions.md` §6, §7).

## 9. Open questions

| # | Question | Blocking? | Status |
| - | -------- | --------- | ------ |
| 1 | [NEEDS CLARIFICATION: Can family members attach photos or documents to a message, or is messaging text-only in Release 1? The composer contains only a text input and a send button.] | No | Open. Provisional default: text-only messaging in Release 1, matching the current composer. |
| 2 | [NEEDS CLARIFICATION: Must a nurse be assigned to the resident, or linked to the resident's family, before they can exchange messages? FR-04-03 and FR-04-04 do not define this relationship.] | Yes | Proposed default from AD-UC-09 Q2 / W5 handover Q8: no specific nurse–resident assignment check is modelled; family messages are routed to the nurse on duty as stated in FR-04-03. This remains to be confirmed. |
| 3 | [NEEDS CLARIFICATION: If a message is stored successfully but real-time delivery to the nurse fails, should it still appear as sent to the family member, and how should the system retry or report the delivery failure? The sequence diagram stores the message before delivering it, while the Error state shows a general send-failure banner.] | No | Open. Proposed default:<br>• **If storage fails:** do not add the message to the conversation; display the warning banner and retain the unsent text in the message composer so the user can retry.<br>• **If storage succeeds but delivery fails:** keep the message in the conversation with a pending/failed delivery status. The system should automatically retry delivery and allow the user to retry manually if automatic retries fail.<br><br>Both behaviours require team confirmation. |

---

## Completion checklist

- [ ] Mockups are separate cropped image files named with the Screen ID, for both layouts.
- [x] A numbered frame exists for every state on desktop and mobile, and its numbers match the # column of the element inventory.
- [x] Each element has the same # on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every input element has a validation rule or an explicit "none".
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List.
- [x] The family-side send action is traced to AD-UC-09.
