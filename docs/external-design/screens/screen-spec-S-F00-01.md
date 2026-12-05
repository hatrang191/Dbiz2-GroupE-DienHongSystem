# Screen Spec: S-F00-01 Sign in (Desktop + Mobile)

| Field | Value |
|---|---|
| Screen ID | S-F00-01 |
| Screen name | Sign in |
| Actor | Receptionist, Nurse, Residents' Family, BOD, Admin |
| Priority | Must |
| Feature | F-00 Platform and Access |
| Activity diagrams | none: Sign in has no use case; it is the precondition "signed in" of every activity diagram (AD-UC-01, open question 4) |
| Layouts | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images | Section 2 (4 states × 2 layouts, each with a numbered version; Success has no screen of its own) |
| Figma frame | not used (drawn on the Design canvas "Diên Hồng – UI preview", artboards "Desktop · S-F00-01 Đăng nhập" and "Mobile · S-F00-01 Đăng nhập") |
| Status | Done |

## 1. Purpose

**Shown when:** a user opens the Dien Hong System for the first time, opens any link (or, on the phone, a push notice) while signed out, or their session has ended (Sign out, or the account was deactivated, FR-06-07). Desktop users click; mobile users tap.

**The user leaves this screen when:** the sign-in succeeds and the home screen of their role opens (FR-00-01). There is no other way out: every other screen needs a session (ADR-003).

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. Element 8 (Message area) appears only in the Error state, so it is numbered on the error images only.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F00-01-desktop-numbered.png) | ![mobile default](img/S-F00-01-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F00-01-desktop-empty-numbered.png) | ![mobile empty](img/S-F00-01-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F00-01-desktop-loading-numbered.png) | ![mobile loading](img/S-F00-01-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F00-01-desktop-error-numbered.png) | ![mobile error](img/S-F00-01-mobile-error-numbered.png) |
| Success | not drawn: the home screen of the role opens at once (section 4) | not drawn |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F00-01-desktop.png` | `img/S-F00-01-mobile.png` |
| Empty | `img/S-F00-01-desktop-empty.png` | `img/S-F00-01-mobile-empty.png` |
| Loading | `img/S-F00-01-desktop-loading.png` | `img/S-F00-01-mobile-loading.png` |
| Error | `img/S-F00-01-desktop-error.png` | `img/S-F00-01-mobile-error.png` |

Empty images show the field errors after Sign in with both fields empty. Error images show a refused sign-in (FR-00-01); the session-ended banner and the network error are described in section 4.

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens), whose values live in [design-tokens.css](../design-tokens.css).

## 3. Element inventory

"—" means the element does not exist in that layout. Labels are shown as they appear in the interface (Vietnamese), with the repository label in brackets.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Brand | Top of the sign-in card (card `400px` wide, centred on `colour/background`) | Top of the screen (full screen on `colour/surface`) | static: logo mark on `colour/brand-pink`, "Diên Hồng", "Viện dưỡng lão" | Yes | none |
| 2 | Title | Under the brand, in the card | Under the brand | static: "Đăng nhập" (Sign in) and the line "* bắt buộc" (* required) in `colour/text-primary` | Yes | none |
| 3 | Username | Text field, card width | Text field, full width; no automatic capitals or spelling correction | label "Tên đăng nhập *" (Username); typed by the user, sent as `account.identifier` | Yes | not empty after trimming spaces: "Nhập tên đăng nhập."; no format rule (usernames are set by the Admin, FR-06-04) |
| 4 | Password | Password field, card width | Password field, full width | label "Mật khẩu *" (Password); sent with the username, never shown or stored on the device | Yes | not empty: "Nhập mật khẩu."; spaces kept |
| 5 | Show password | Eye button inside #4 | Eye button inside #4, `44 × 44px` target | accessible name "Hiện mật khẩu" / "Ẩn mật khẩu" (Show / Hide password) | Yes | none |
| 6 | Sign in | Primary button under #4, card width, `44px` tall | Primary button, full width, fixed at the bottom, `48px` tall | label "Đăng nhập" (Sign in); "Đang đăng nhập…" (Signing in…) with a spinner while Loading | Yes | always enabled; checks #3 and #4 when clicked or tapped |
| 7 | Help line | Under #6 | Under #4 (#6 is fixed at the bottom) | static: "Quên mật khẩu? Hãy liên hệ Admin của Diên Hồng." (Forgot your password? Contact the Admin of Diên Hồng.) | Yes | none |
| 8 | Message area | Banner between #2 and #3 | Banner between #2 and #3 | Error: warning banner (`colour/warning-bg`, warning icon) "Tên đăng nhập hoặc mật khẩu không đúng, hoặc tài khoản không còn hoạt động. Thử lại hoặc liên hệ Admin." (FR-00-01). Session ended and network error: section 4 | No | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–7 |
| Empty | 1–7; #3 and #4 show their inline errors |
| Loading | 1–7; #6 shows the spinner and is disabled, #3 and #4 are read-only |
| Error | 1–8 |
| Success | none: the home screen of the role opens |

(The numbers are the same on both layouts; only the place of #6 and #7 differs.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | #3 and #4 empty, Sign in enabled. Desktop: one card in the middle of the page, focus in #3. Mobile: full screen, Sign in fixed at the bottom; the keyboard does not open by itself, so the whole screen is visible first. When the screen opens after Sign out, or after the account's session was ended (FR-06-07), #8 shows an information banner (`colour/info-bg`): "Phiên đăng nhập đã kết thúc. Hãy đăng nhập lại." (Your session has ended. Sign in again.) (new) | Screen opened while signed out |
| Empty (no data) | No stored data is shown on this screen. An empty field gets a `2px colour/warning` edge and an inline error under it on `colour/warning-bg`: "Nhập tên đăng nhập." (Enter the username.) or "Nhập mật khẩu." (Enter the password.) (ui-conventions §5, Invalid account details). Desktop: focus moves to the first field with an error. Mobile: the screen scrolls to it and focuses it | Sign in with #3 or #4 empty |
| Loading | Sign in shows a spinner and "Đang đăng nhập…" and is disabled; #3 and #4 are read-only. Mobile: the keyboard closes | Sign-in request sent, no answer yet |
| Error | Warning banner (#8, `colour/warning-bg`) with the refusal message; the username is kept and the password cleared; focus (desktop) or scroll (mobile) goes to the banner. When the request itself fails, #8 says "Chưa đăng nhập được. Kiểm tra kết nối rồi thử lại." (Cannot sign in right now. Check your connection and try again.) (new), and both fields keep what was typed | Sign-in refused (wrong username, wrong password or Inactive account), or the request failed |
| Success / confirmation | No confirmation screen: the session starts and the home screen of the role opens at once (SR-003) | Username and password of an Active account (FR-00-01) |

Messages marked (new) follow the patterns of [ui-conventions](../ui-conventions.md) section 5 but are not listed there yet (open question 4).

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 3 | Username | Desktop | Enter key | Moves focus to #4 | stays |
| 3 | Username | Mobile | "Tiếp" (Next) key on the phone keyboard | Moves focus to #4 | stays |
| 4 | Password | Desktop | Enter key | Same as Sign in | as #6 |
| 4 | Password | Mobile | "Đi" (Go) key on the phone keyboard | Same as Sign in | as #6 |
| 5 | Show password | Both | click / tap | Shows or hides the password; the icon and accessible name switch | stays |
| 6 | Sign in | Both | click / tap [fields valid, account Active] | Starts the session and records the sign-in (FR-00-01, FR-06-13) | S-F01-01 (Receptionist, Nurse), S-F04-02 (Residents' Family), S-F05-01 (BOD), S-F06-01 (Admin) |
| 6 | Sign in | Both | click / tap [a field empty] | Shows the field errors of the Empty state; nothing is sent | stays |
| 6 | Sign in | Both | click / tap [refused or no connection] | Shows the matching Error state | stays |

## 6. Screen-level rules

| Rule ID | Rule | Source |
|---|---|---|
| SR-001 | A wrong username, a wrong password and an Inactive account get the same message; the screen never says which one it was. | FR-00-01, FR-06-07 |
| SR-002 | After a refusal the username is kept and the password is cleared. | FR-00-01 |
| SR-003 | A successful sign-in always opens the home screen of the user's role, as in the menu table of ui-conventions §3.4. | FR-00-01 |
| SR-004 | Paste and password managers work in both fields (`autocomplete="username"` and `autocomplete="current-password"`); no puzzle or memory test is asked. | WCAG 2.2, 3.3.8 |
| SR-005 | A signed-in user who opens this screen's address goes straight to their home screen. | FR-00-01 |
| SR-006 | The screen is served over HTTPS only; the phone can install the app and receive push notices only from an HTTPS address. | ui-conventions §3.6, ADR-005 |
| SR-007 | Every later request carries the session token, and the API Server checks it; this screen is never the only check. | ADR-003, BR-13 |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-00-01 | Takes the username and password, starts the session and opens the home screen of the role, or refuses with a message |
| FR-06-07 | Refuses an Inactive account with the same message; shows the session-ended banner after a deactivation |
| FR-06-13 | Each successful sign-in is recorded with the user and the time |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`): one card `400px` wide, centred on `colour/background`, card padding `20px`, radius `8px` (ui-conventions §3.5, §7.5). Below `768px`, down to `360px`, the card becomes the whole screen on `colour/surface`: the brand moves to the top, the fields fill the width, and Sign in is fixed at the bottom (§3.1).
- On mobile, Sign in stays just above the phone keyboard when it is open, and the screen has bottom padding equal to the button area, so it never covers #4 or the help line (§6).
- #3 turns off automatic capitals and spelling correction (`autocapitalize="none"`, `autocorrect="off"`, `spellcheck="false"`), because usernames are typed exactly.
- Fields are `44px` tall; Sign in is `44px` on desktop and `48px` on mobile; every mobile target is at least `44 × 44px`. "*" and "* bắt buộc" are in `colour/text-primary`, never red (red is kept for resident alerts).
- Field edges are `colour/border-strong` (`3.9:1`); focus shows a `2px colour/primary` edge, and every control shows the `2px colour/primary` focus ring when reached with the keyboard (§6, §7.6).
- Errors are linked to their fields (`aria-describedby`, `aria-invalid="true"`); the banner is announced (`role="alert"`) and has an icon as well as text.
- The page language is Vietnamese (`lang="vi"`) and zoom stays allowed: never `user-scalable=no` or `maximum-scale=1`.

## 9. Open questions

| # | Question | Blocking? | Status |
|---|---|---|---|
| 1 | [NEEDS CLARIFICATION: Should an account be locked for a while after several refused sign-ins?] | No | Open. Default: no lock in Release 1; W1 has no such function. |
| 2 | [NEEDS CLARIFICATION: When a link was opened while signed out (for example a push notice to S-F03-01), should the user land on that screen after signing in?] | No | Open. Default: the home screen of the role, as FR-00-01 says. |
| 3 | [NEEDS CLARIFICATION: How long does a session last, on the phone and on a computer?] A nurse whose session ends can no longer see the in-app alert pop-up (FR-03-02). | No | Open. Default: the session lasts until Sign out or deactivation (FR-06-07). |
| 4 | The messages marked (new) in section 4 are not in ui-conventions section 5. | No | Open. Add them at the next revision of the conventions. |

---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID, for both layouts.
- [x] A numbered image exists for the 4 drawn states on desktop and mobile (Success has no screen of its own), and the numbers match the # column of the element inventory.
- [x] Each element has the same # on desktop and mobile.
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen is covered by an interaction row (no activity diagram covers Sign in).
