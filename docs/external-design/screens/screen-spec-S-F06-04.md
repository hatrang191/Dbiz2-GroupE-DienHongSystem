# Screen Spec: S-F06-04 Radar status list (Desktop + Mobile)

| Field             | Value                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Screen ID         | S-F06-04                                                                                                                 |
| Screen name       | Radar status list (Trạng thái radar)                                                                                     |
| Actor             | Admin                                                                                                                    |
| Priority          | Could                                                                                                                    |
| Feature           | F-06 System Administration                                                                                                     |
| Activity diagrams | AD-UC-13 (actions: "Request radar status"; "Show each radar with its status and the time of its last data"; "Tell Admin that the radar status cannot be shown"; "Highlight the Offline radars")                          |
| Layouts           | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images     | Section 2 (4 states × 2 layouts, each with a numbered version; No Success state)                                         |
| Figma frame       | not used (drawn as an HTML wireframe)                                                                                    |
| Status            | Done                                                                                                                     |

## 1. Purpose

**Shown when:** an Admin selects "Trạng thái radar" in the sidebar (desktop) or in the tab bar (mobile), or selects "Tải lại" on this screen. The screen is read-only: it shows every registered radar with its status (Trực tuyến / Ngoại tuyến) and the time of its last data, and highlights the radars that are Ngoại tuyến.

**The user leaves this screen when:** they open the access and action logs ("Xem nhật ký", S-F06-05), go to another Admin destination in the menu (Tài khoản, Nhật ký), or sign out from the account menu.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F06-04-desktop-numbered.png) | ![mobile default](img/S-F06-04-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F06-04-desktop-empty-numbered.png) | ![mobile empty](img/S-F06-04-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F06-04-desktop-loading-numbered.png) | ![mobile loading](img/S-F06-04-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F06-04-desktop-error-numbered.png) | ![mobile error](img/S-F06-04-mobile-error-numbered.png) |
| Success | Not applicable: this screen saves nothing | Not applicable: this screen saves nothing |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F06-04-desktop.png` | `img/S-F06-04-mobile.png` |
| Empty | `img/S-F06-04-desktop-empty.png` | `img/S-F06-04-mobile-empty.png` |
| Loading | `img/S-F06-04-desktop-loading.png` | `img/S-F06-04-mobile-loading.png` |
| Error | `img/S-F06-04-desktop-error.png` | `img/S-F06-04-mobile-error.png` |
| Success | Not applicable: this screen saves nothing | Not applicable: this screen saves nothing |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Menu button | `[=]` at the left of the top bar (`56px`, `colour/surface`): collapses the sidebar from `240px` to `64px` (icons only) or expands it | — | Static control | Yes (desktop) | none |
| 2 | Brand | "Diên Hồng · Viện dưỡng lão" in the top bar | — | Static text | Yes (desktop) | none |
| 3 | Account menu | Top bar, right: avatar initial and signed-in user name + role (e.g. "Đỗ Quốc Huy · Admin"); opens a menu with "Đăng xuất" | Account button (round avatar, e.g. "H") at the right of the app bar; opens the same menu | `User Account & Role.full_name` + role | Yes | none |
| 4 | Menu | Sidebar (`240px`, `colour/surface`) with the Admin destinations "Tài khoản", "Trạng thái radar", "Nhật ký". The current item "Trạng thái radar" is on `colour/pink-light`, `colour/primary` text and icon, 3px `colour/accent` left bar | Tab bar (`64px`) at the bottom with the same three destinations, icon and label on each tab; the current tab has a 3px `colour/accent` bar on top | Admin destinations (`ui-conventions.md` §3.4). No counters for the Admin | Yes | none |
| 5 | Breadcrumb | "Trạng thái radar" above the page card | — | Current location | Yes (desktop) | none |
| 6 | Title | Page card title "Trạng thái radar" | App bar title "Trạng thái radar" | Static text | Yes | none |
| 7 | Tải lại | Secondary button in the title row, right side, left of #8 | Secondary button, first of two side by side below the app bar | Reloads the radar status | Yes | none |
| 8 | Xem nhật ký | Secondary button in the title row, right of #7 | Secondary button, second of two side by side, right of #7 | Opens the logs (S-F06-05) | Yes | none |
| 9 | Radar count | Line "8 radar · 1 ngoại tuyến" at the left under the title row | Same line, under the buttons | Number of registered radars · number of Offline radars (`n radar · m ngoại tuyến`) | Yes | none |
| 10 | Update time | "Cập nhật lúc 18/11/2026 14:05" next to #9 | Same text under #9 | Time of the status check, `dd/MM/yyyy HH:mm` | Yes | formats from `ui-conventions.md` §2 |
| 11 | Legend | Legend on `colour/surface-secondary` with the two badges and their meaning: "Trực tuyến đang phản hồi", "Ngoại tuyến không phản hồi quá 5 phút" | Same legend, stacked, under #10 | Static text with the badges of section 4 | Yes | none |
| 12 | Radar list | Table in the page card: header row on `colour/surface-secondary`, rows at least `48px`. When the window is narrower than the table, the table scrolls sideways inside its card | One card per radar, stacked (`8px` gap), full width. Offline cards are shown first, then the other radars | One row or card per registered radar | Yes | none |
| 13 | STT | First column "STT": 1, 2, 3 in the order shown | — | Row number | Yes (desktop) | none |
| 14 | Radar ID | Column "Radar", e.g. "R-201" | Card title, first line (bold), left | `Radar.id` | Yes | none |
| 15 | Status | Column "Trạng thái": status badge (icon + text + colour) | Status badge on the first line of the card, right | `Radar.status`: "Trực tuyến" (dot, `colour/success` on `colour/success-bg`) or "Ngoại tuyến" (crossed-out signal, `colour/warning` on `colour/warning-bg`) | Yes | none |
| 16 | Last data | Column "Dữ liệu gần nhất": `dd/MM/yyyy HH:mm`. For an Offline radar: "Ngoại tuyến · " + date and time | Second line of the card: "Dữ liệu gần nhất " + date and time. For an Offline radar: "Ngoại tuyến · dữ liệu gần nhất " + date and time | `Radar.last_data_at` | Yes | formats from `ui-conventions.md` §2 |
| 17 | Offline radar, highlighted | The whole row of an Offline radar is on `colour/warning-bg` (FR-06-10) | The whole card of an Offline radar is on `colour/warning-bg` | Radars whose `Radar.status` is Offline | No | none |
| 18 | Message area | Banner in the page card under the title row, in place of #9–#12 | Banner under the two buttons, in place of #9–#12 | Empty: "Chưa có radar nào được đăng ký, nên không thể hiển thị trạng thái radar." (info banner, `colour/info-bg`). Error: "Không thể hiển thị trạng thái radar lúc này. Hãy thử lại sau." (warning banner, `colour/warning-bg`) | No | none |
| 19 | Loading text | "Đang lấy trạng thái radar…" under the title row | Same text under the buttons | Static text | No | none |
| 20 | Loading placeholders | Grey skeleton rows (`colour/surface-secondary`) under the table header | Grey skeleton cards | Placeholders for #14–#16 while loading | No | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–17 (desktop), 3, 4, 6–12, 14–17 (mobile) |
| Empty | 1–8 and 18 (desktop), 3, 4, 6–8 and 18 (mobile): #9–#12 are not shown |
| Loading | 1–8, 13–16 as table headers only, 19 and 20 (desktop); 3, 4, 6–8, 19 and 20 (mobile) |
| Error | 1–8 and 18 (desktop), 3, 4, 6–8 and 18 (mobile): no old status is shown |
| Success | Not applicable: this screen saves nothing |

(On mobile, 1, 2, 5 and 13 never appear. #17 is a highlight on the rows or cards of #12, not a separate block.)

## 4. States

| State | What the user sees | Trigger |
|---|---|---|
| Default | Radar count and update time, the legend, and the list of all registered radars with ID, status and last data. Desktop: table in the page card, rows in radar order. Mobile: stacked cards, Offline cards first. Offline radars are highlighted with a warning background, the crossed-out signal icon and the text "Ngoại tuyến", never colour alone. | Screen opened or reloaded and the radar status obtained (FR-06-09, FR-06-10) |
| Empty (no data) | Title and buttons stay visible; an info banner (`colour/info-bg`) says "Chưa có radar nào được đăng ký, nên không thể hiển thị trạng thái radar." No count, legend or list. | No radar is registered (FR-06-11) |
| Loading | Title and buttons stay visible; the text "Đang lấy trạng thái radar…" and grey placeholders replace the list. On desktop the table headers (STT, Radar, Trạng thái, Dữ liệu gần nhất) stay visible. | Radar status being fetched from the API Server |
| Error | Title and buttons stay visible; a warning banner (`colour/warning-bg`) says "Không thể hiển thị trạng thái radar lúc này. Hãy thử lại sau." No count, legend or list: an old status is never shown as the current one. The Admin can select "Tải lại". | The radar status cannot be obtained (FR-06-11) |
| Success / confirmation | Not applicable: this screen saves nothing. It only reads and shows the radar status, so no save is made and no confirmation toast appears. | — |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Menu button (`[=]`) | Desktop | click | Collapses the sidebar from `240px` (icons + labels) to `64px` (icons only), or expands it back | stays |
| 3 | Account menu / account button | Both | click / tap | Opens the account menu with "Đăng xuất" | S-F00-01 (on "Đăng xuất") |
| 4 | Menu item "Tài khoản" | Both | click / tap | Opens the account list | S-F06-01 |
| 4 | Menu item "Nhật ký" | Both | click / tap | Opens the logs | S-F06-05 |
| 4 | Menu item "Trạng thái radar" (current) | Both | click / tap | Nothing changes, the screen is already open | stays |
| 7 | "Tải lại" | Both | click / tap | Shows Loading, fetches the radar status again, then shows Default, Empty or Error. The update time (#10) shows the time of the new check | stays (Loading → Default/Empty/Error) |
| 8 | "Xem nhật ký" | Both | click / tap | Opens the access and action logs | S-F06-05 |

## 6. Screen-level rules

| Rule ID | Rule                                                                                                                                                                                                           | Source                               |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| SR-001  | Only a signed-in Admin can open this screen. The API Server checks the session token and the role on every request; any other role is sent back to the home screen of its role with the access-denied message. | FR-06-03, BR-13                      |
| SR-002  | The screen shows every registered radar with its status (Trực tuyến or Ngoại tuyến) and the time of its last data. A radar is Ngoại tuyến after 5 minutes without a response, as the legend (#11) says.        | FR-06-09                             |
| SR-003  | An offline radar is highlighted among the radars shown: row or card on `colour/warning-bg`, badge with the crossed-out signal icon and the text "Ngoại tuyến" (status is never shown by colour alone).         | FR-06-10, `ui-conventions.md` §4, §6 |
| SR-004  | When the radar status cannot be obtained, or no radar is registered, the screen shows only the message (#18) and never shows an old status as the current one.                                                 | FR-06-11                             |
| SR-005  | The screen saves nothing, so it has no Success state and no confirmation toast.                                                                                                                                | FR-06-09                             |
| SR-006  | Dates follow `dd/MM/yyyy HH:mm` (24-hour). The last data of an Offline radar is written "Ngoại tuyến · " + date and time.                                                                                      | `ui-conventions.md` §2               |
| SR-007  | The Empty message is an information banner, the Error message a warning banner. Neither uses colour/error, which is reserved for resident alerts.                                                              | ui-conventions §4, §7.1              |

## 7. Linked requirements

| FR ID | What this screen does for it |
|---|---|
| FR-06-09 | Shows every registered radar with its status (Trực tuyến / Ngoại tuyến) and the time of its last data, with the radar count and the update time |
| FR-06-10 | Highlights each Ngoại tuyến radar among the radars shown (warning row or card, icon and text) |
| FR-06-11 | Tells the Admin that the status cannot be shown (no radar registered, or status unavailable) and does not show an old status as the current one |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`): top bar, sidebar, breadcrumb and one page card with the table. When the window is narrower than the table, the table scrolls sideways inside its card. Below `768px`, down to `360px`, the screen switches to the mobile layout: no sidebar, app bar with the account button, tab bar at the bottom, cards instead of the table (`ui-conventions.md` §3.1, §3.5).
- The screen has no primary button: "Tải lại" and "Xem nhật ký" are secondary buttons, at least `44px` tall on mobile, side by side. The scrollable area on mobile has bottom padding equal to the tab bar height so nothing is covered (`ui-conventions.md` §6). Touch targets meet `24x24px` minimum (`44x44px` standard); zoom stays enabled.
- Status never relies on colour alone: each badge has an icon (dot, crossed-out signal) and text, and the legend (#11) explains both. Banners have an icon (info, warning triangle) with Vietnamese text (`lang="vi"`).
- Table headers are real header cells (`<th scope="col">`). The loading text is announced to screen readers; the radar count and update time are plain text.
- Body text contrast is at least `4.5:1` (`colour/text-primary` `#29232A` on `colour/surface` `#FFFFFF` is `15.4:1`; `colour/warning` on `colour/warning-bg` `4.5:1`, so the badge text stays at least `14px`). Focus rings are a `2px` `colour/primary` outline offset by `2px` (`ui-conventions.md` §6, §7.6).

## 9. Open questions

| #   | Question                                                                                                                                                         | Blocking? | Status                                                                                                                    |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------- |
| 1   | [NEEDS CLARIFICATION: In which order should the radars be listed? The desktop table follows the radar ID, while the mobile cards show the Offline radars first.] | No        | Open. Default: as in the mockups (desktop by radar ID with the Offline row highlighted, mobile with Offline cards first). |
| 2   | [NEEDS CLARIFICATION: Should the status refresh by itself?]                                                                                                      | No        | Open. Default: no automatic refresh; the Admin selects "Tải lại", and "Cập nhật lúc" shows the time of the latest check.  |
| 3   | [NEEDS CLARIFICATION: Should the cards show where each radar is installed?]                                                                                      | No        | No. A card shows the radar ID, the status and the time of the last data.                                                  |

---
## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID, for both layouts.
- [x] A numbered image exists for all applicable states (Default, Empty, Loading, Error) on desktop and mobile, and the numbers match the # column of the element inventory. Success is not applicable because the screen saves nothing.
- [x] Each element has the same # on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md.
- [x] Every input element has a validation rule or an explicit "none".
- [x] All states are filled in (Success marked "Not applicable: this screen saves nothing").
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-13 is covered by an interaction row.
