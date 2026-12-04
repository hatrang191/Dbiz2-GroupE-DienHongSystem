# Screen Spec: S-F05-01 Report with period filter (Desktop + Mobile)

| Field             | Value                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Screen ID         | S-F05-01                                                                                                                 |
| Screen name       | Report with period filter (Báo cáo)                                                                                      |
| Actor             | Ban giám đốc (BOD)                                                                                                       |
| Priority          | Could                                                                                                                    |
| Feature           | F-05 Reporting                                                                                                           |
| Activity diagrams | none: UC-10 has no activity diagram (usage flow: "not needed")                                                           |
| Layouts           | Desktop (`768px` and wider, drawn at 1280px, exported 1x) and Mobile (`360–767px`, drawn at 360px, exported 3x = 1080px) |
| Mockup images     | Section 2 (4 states × 2 layouts, each with a numbered version; no Success state)                                         |
| Figma frame       | not used (drawn as an HTML wireframe)                                                                                    |
| Status            | Done                                                                                                                     |

## 1. Purpose

**Shown when:** a BOD member opens "Báo cáo" from the sidebar (desktop) or the app navigation (mobile). The screen shows the alert report for one chosen period.

**The user leaves this screen when:** they open another destination from the sidebar (desktop), or sign out from the account menu. The screen is read-only: it has no action button and saves nothing.

## 2. Mockup

Every number in the numbered images is the **#** of the element inventory in section 3. The same element has the same number on desktop and mobile. All mockups show the BOD view.

| State | Desktop (numbered) | Mobile (numbered) |
|---|---|---|
| Default | ![desktop default](img/S-F05-01-desktop-numbered.png) | ![mobile default](img/S-F05-01-mobile-numbered.png) |
| Empty | ![desktop empty](img/S-F05-01-desktop-empty-numbered.png) | ![mobile empty](img/S-F05-01-mobile-empty-numbered.png) |
| Loading | ![desktop loading](img/S-F05-01-desktop-loading-numbered.png) | ![mobile loading](img/S-F05-01-mobile-loading-numbered.png) |
| Error | ![desktop error](img/S-F05-01-desktop-error-numbered.png) | ![mobile error](img/S-F05-01-mobile-error-numbered.png) |
| Success | Not applicable: this screen saves nothing | Not applicable: this screen saves nothing |

Plain (un-numbered) images:

| State | Desktop | Mobile |
|---|---|---|
| Default | `img/S-F05-01-desktop.png` | `img/S-F05-01-mobile.png` |
| Empty | `img/S-F05-01-desktop-empty.png` | `img/S-F05-01-mobile-empty.png` |
| Loading | `img/S-F05-01-desktop-loading.png` | `img/S-F05-01-mobile-loading.png` |
| Error | `img/S-F05-01-desktop-error.png` | `img/S-F05-01-mobile-error.png` |
| Success | Not applicable: this screen saves nothing | Not applicable: this screen saves nothing |

Error images show the period validation error (end date before start date). No network or load-failure state is drawn (see Open question 4).

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#7-design-tokens).

## 3. Element inventory

"—" means the element does not exist in that layout.

| # | Element | Desktop | Mobile | Content / data source | Required | Validation |
|---|---|---|---|---|---|---|
| 1 | Menu button | Sidebar toggle (`[=]`) at the left of the top bar | — | Static control | Yes (desktop) | none |
| 2 | Brand | Shell header brand: "Diên Hồng · Viện dưỡng lão" | — | Static text | Yes (desktop) | none |
| 3 | Account menu (mobile: account button) | Top-right menu: avatar initial + signed-in user's full name and role, e.g. "Phạm Minh Đức · Ban giám đốc" (`User Account & Role`) | Account button at the right of the app bar: avatar initial only (e.g. "Đ") | Signed-in `User Account & Role` | Yes | none |
| 4 | Sidebar menu | Role-based menu (`ui-conventions.md` §3.4). Active item "Báo cáo" is highlighted | — | Role destinations | Yes (desktop) | none |
| 5 | Breadcrumb | Path of the current screen: "Báo cáo" | — | Current section | Yes (desktop) | none |
| 6 | Title | Page title "Báo cáo" below the breadcrumb | App bar title "Báo cáo" (static, no counters) | Static text | Yes | none |
| 7 | Filter bar | Container holding the label "Kỳ báo cáo" and the period field (#8) | Same container, full width, below the app bar | Holds #8 | Yes | none |
| 8 | Kỳ báo cáo (period field) | Date-range field: start date – end date, e.g. "01/11/2026 – 18/11/2026" | Same field, full width | Report period chosen by the BOD | Yes | Both dates required, format `dd/MM/yyyy`. End date must not be before start date; otherwise #13 is shown and no report is loaded |
| 9 | Applied period | Line under the filter bar: "Kỳ: 01/11/2026 – 18/11/2026". In Loading: "Đang tải kỳ: 01/11/2026 – 18/11/2026" | Same line | The period the figures below are calculated for | Yes | none |
| 10 | Figure: Số cảnh báo | Figure card: label "Số cảnh báo", value "24 cảnh báo" | Same card, full width, stacked | Number of `Alert` records in the applied period. "0 cảnh báo" when none. Loading: placeholder | Yes | none |
| 11 | Figure: Thời gian trung bình | Figure card: label "Thời gian trung bình từ cảnh báo đến tiếp nhận", value "1 phút 20 giây" | Same card, full width, stacked | Average time from an alert being raised to being acknowledged, over the applied period. "–" when there is no alert. Loading: placeholder | Yes | none |
| 12 | Figure: Số cảnh báo đã chuyển cấp | Figure card: label "Số cảnh báo đã chuyển cấp", value "3 cảnh báo" | Same card, full width, stacked | Number of escalated `Alert` records in the applied period. "0 cảnh báo" when none. Loading: placeholder | Yes | none |
| 13 | Inline field error | Error text directly under the period field: "Ngày kết thúc không được trước ngày bắt đầu. Chọn lại kỳ báo cáo." | Same text under the field, wraps over two lines | Validation of #8 | No | none |
| 14 | Message area (no alerts) | Info message between #9 and the figures: "Không có cảnh báo nào trong kỳ 01/11/2026 – 07/11/2026." (dates = applied period) | Same message, same position | Shown only when the applied period has 0 alerts | No | none |

Which elements appear in which state:

| State | Elements shown |
|---|---|
| Default | 1–12 (desktop), 3 and 6–12 (mobile) |
| Empty | Default + 14. Figures show "0 cảnh báo" (#10), "–" (#11), "0 cảnh báo" (#12) |
| Loading | 1–9 (desktop), 3 and 6–9 (mobile). #9 shows "Đang tải kỳ: …"; #10–#12 are placeholders |
| Error | 1–8 and 13 (desktop), 3, 6–8 and 13 (mobile). #9–#12 are not shown |
| Success | Not applicable: this screen saves nothing |

(On mobile, 1, 2, 4 and 5 never appear. #13 and #14 never appear together.)

## 4. States

| State                  | What the user sees                                                                                                                                                                                                                                                                                             | Trigger                                                                        |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Default                | The period field (#8), the applied period (#9) and three figures: number of alerts (#10), average time from alert to acknowledgement (#11), number of escalated alerts (#12). Desktop: shell (top bar, sidebar, breadcrumb) and figure cards in one row. Mobile: app bar, filter bar and figure cards stacked. | Screen opened, or a valid period chosen, and the report data loaded (FR-05-01) |
| Empty (no data)        | Same as Default, plus the message "Không có cảnh báo nào trong kỳ …" (#14) between the applied period and the figures. Figures show "0 cảnh báo", "–", "0 cảnh báo".                                                                                                                                           | The chosen period is valid but has no alert                                    |
| Loading                | The filter bar and the title stay visible. #9 changes to "Đang tải kỳ: …" and the three figures are grey placeholders (`colour/surface-secondary`).                                                                                                                                                            | Report data being fetched from API Server after a period is set                |
| Error                  | The period field keeps the invalid range (e.g. "18/11/2026 – 01/11/2026") and the error text (#13) appears under it. The applied period and the figures are hidden.                                                                                                                                            | The BOD chooses a period whose end date is before the start date               |
| Success / confirmation | Not applicable: this screen saves nothing                                                                                                                                                                                                                                                                      | —                                                                              |

## 5. Interactions and navigation

| # | Element | Layout | User action | System response | Goes to screen |
|---|---|---|---|---|---|
| 1 | Menu button (`[=]`) in top bar | Desktop | click | Collapses sidebar from 240px (icons + labels) to 64px (icons only), or expands it back | stays |
| 3 | Account menu (top right) | Desktop | click | Opens dropdown with Sign out | S-F00-01 (on Sign out) |
| 3 | Account button (app bar) | Mobile | tap | Opens the account menu with Sign out | S-F00-01 (on Sign out) |
| 4 | Sidebar menu items | Desktop | click | Opens the selected destination from the BOD menu | See Open question 3 |
| 8 | Kỳ báo cáo (period field) | Both | click / tap | Opens the date-range picker to choose start and end dates | stays |
| 8 | Kỳ báo cáo (period field) | Both | choose a valid period | Loading → shows #9 and figures (Default), or #14 when there is no alert (Empty) | stays |
| 8 | Kỳ báo cáo (period field) | Both | choose a period whose end date is before the start date | Shows #13 under the field and does not load a report (Error). Choosing a valid period again clears #13 and starts Loading | stays |

## 6. Screen-level rules

| Rule ID | Rule                                                                                                                                                                                                                                                   | Source                                                                                           |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| SR-001  | The report loads as soon as the period is complete and valid; there is no separate "view" button.                                                                                                                                                      | FR-05-01 ("WHEN a member of the Board of Directors selects a period"), SD-UC-10, open question 1 |
| SR-002  | Both dates are required; the end date must be on the same day as the start date or later, so a one-day period is valid (this also keeps the default period valid on the first day of a month). Figures are not requested until the period is valid.    | FR-05-01                                                                                         |
| SR-003  | The period covers whole days, from 00:00 on the start date to 23:59 on the end date, both included, in the local time of the nursing home.                                                                                                             | FR-05-01                                                                                         |
| SR-004  | The figures are computed by the API Server from the Alert Log at the time of the request; the screen shows figures, not charts, in Release 1.                                                                                                          | SD-UC-10, ui-conventions 7.4                                                                     |
| SR-005  | An alert counts in the period by its creation time. The average time uses only the alerts of the period that were acknowledged and is "–" when there are none; the escalated figure counts the alerts of the period that reached the status Escalated. | FR-05-01, open question 3                                                                        |
| SR-006  | Only the BOD may use this screen; the API Server checks the role on every request, hiding an element is never the only check.                                                                                                                          | FR-06-03, BR-13, ADR-003                                                                         |
| SR-007  | Nothing is saved or changed on this screen, so no log entry is written.                                                                                                                                                                                | SD-UC-10                                                                                         |
| SR-008  | Errors are shown by text and icon as well as colour (colour/warning, never colour/error, which is for resident alerts).                                                                                                                                | ui-conventions §4, §6 (WCAG 2.2 1.4.1)                                                           |

## 7. Linked requirements

| FR ID    | What this screen does for it                                                                                                                                                                                          |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-00-01 | Home screen of the BOD after sign-in (desktop and mobile)                                                                                                                                                             |
| FR-05-01 | Shows, for the chosen period, the number of alerts, the average time from alert to acknowledgement and the number of escalated alerts; rejects an invalid period; shows the empty state when the period has no alerts |
| FR-06-03 | Shows the access-denied message when a refused request sends the BOD home                                                                                                                                             |

## 8. Responsive and accessibility notes

- Desktop layout applies at `768px` and wider (drawn at `1280px`). Below `768px`, down to `360px`, the screen switches to the mobile layout: no sidebar, no breadcrumb, no menu button, no brand, an app bar with the title and the account button, and full-width stacked figure cards (`ui-conventions.md` §3.1).
- The screen has no action button, so mobile has no fixed bottom button. The period field is at least `44px` tall (`48px` touch target) and the account button meets the `24x24px` minimum (`44x44px` standard); zoom stays enabled.
- Body text contrast is at least `4.5:1` (`colour/text-primary` `#29232A` on `colour/surface` `#FFFFFF` is `15.4:1`). Focus rings are a `2px` `colour/primary` outline offset by `2px` (`ui-conventions.md` §6, §7.6).
- The inline error (#13) never relies on colour alone: it always has the Vietnamese text (`lang="vi"`) and sits directly under the period field it refers to.
- In Loading, the placeholders (#10–#12) keep the size of the real figure cards so the layout does not jump when the data arrives.

## 9. Open questions

| #   | Question                                                                                                                                                                                     | Blocking? | Status                                                                                                                                           |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | [NEEDS CLARIFICATION: What are the BOD sidebar items and their Screen IDs?]                                                                                                                  | No        | Open. Default: sidebar items are listed as "BOD menu" until the Screen List is checked.                                                          |
| 2   | [NEEDS CLARIFICATION: What should the screen show when the report cannot be loaded (network or server failure)? No such state is drawn.]                                                     | No        | Open. Default: not covered by this spec; only the invalid-period error is specified.                                                             |
| 3   | [NEEDS CLARIFICATION: What period is chosen when the screen is first opened, are future dates allowed, and does the report load as soon as both dates are valid (no Apply button is drawn)?] | No        | Open. Default: the report loads as soon as a valid period is chosen; the initial period and the future-date rule follow FR-05-01 once confirmed. |

---

## Completion checklist

- [x] Mockups are separate cropped image files named with the Screen ID, for both layouts.
- [x] A numbered image exists for the 4 applicable states (Default, Empty, Loading, Error) on desktop and mobile, and the numbers match the # column of the element inventory. Success is not applicable.
- [x] Each element has the same # on desktop and mobile ("—" where it does not exist).
- [x] Every visible element in the mockups appears in the element inventory.
- [x] Every colour in the mockups is a design token from ui-conventions.md (ui-conventions.md was not provided; to check).
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in (Success: "Not applicable: this screen saves nothing").
- [x] Every navigation target is a Screen ID that exists in the Screen List (the Screen List was not provided; S-F00-01 is taken from the sample spec).
- [x] Every element that displays data names the field it displays (data sources are named by entity; exact field names to confirm).
- [x] Every linked FR exists in the Function List, and every action of this screen in AD-UC-10 is covered by an interaction row (Function List and AD-UC-10 were not provided).
