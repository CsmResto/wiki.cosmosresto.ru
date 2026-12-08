---
title: Marketing Attribution
description: "Calls, reservations, checks and Total Paid by location phone numbers for a period, compared with the previous period."
summary: "Calls, reservations and checks by source, comparison with the previous period"
order: 4
updatedAt: 2026-12-08
---


The **Marketing Attribution** section shows how many incoming calls, reservations, checks and how much revenue each source brought in for the selected period.

![marketing attribution](/en/images/analytics/attribution-en.png)

[[delimiter rows=1]]

A source is the location's phone number that the guest called. If different numbers are placed in different advertising channels, the table shows which channel brings reservations and revenue.


The report is built for the locations selected in the **Geo** field, for the selected period and guest segment. These settings apply to both the cards and the table.

The **All Guests** segment is selected by default: the report includes all calls, reservations and checks, including those without a guest. When a segment is selected, the report includes only calls, reservations and checks of guests from this segment.

Each row of the table corresponds to one phone number of the location. Rows are sorted by the number of calls. Totals and counts across all rows match the cards.


## Cards

![cards](/en/images/analytics/attribution-cards-en.png)

[[delimiter rows=1]]

The cards show the totals for the period:

- **Total Paid** - the amount paid with bonuses is shown separately below the total. Bonuses are not added to or subtracted from Total Paid.
- **Checks** - checks closed in the selected period. The **By closing** label means that checks are counted by their closing date.
- **Average Check**.
- **Reservations** - reservations with a visit date in the selected period, in any status, including cancelled ones.
- **Incoming Calls** - incoming calls received in the selected period.

The percentage on a card shows the change compared with the previous period of the same length that comes right before the selected one. For example, November 1-30 is compared with October 2-31. The dates of the comparison period are shown in a tooltip when hovering over the **i** icon.

[[info type=custom color=#E06823]]
A call, a reservation and a check each have their own date. For example, a guest called on October 30 and came and closed the check on November 2. The call is counted in the October report, and the reservation and the check in the November report. This is why the ratio of reservations to calls or checks to reservations does not show conversion.
[[/info]]


## Filters

![filters](/en/images/analytics/attribution-filters-en.png)

[[delimiter rows=1]]

The **Filters** button opens filters by checks. Filters change only the check metrics: the number of checks, Total Paid, bonuses and average checks. The number of calls and reservations does not change. Filters also apply to the previous period used for comparison.


## How a Reservation and a Check Get a Source

A reservation gets the source of the call it is linked to:

- if the reservation is created from the call widget, it is linked to that call.
- if the reservation is created in the usual way, the system links it automatically to the guest's incoming call to the same location if the reservation was created within 10 minutes after the call started. The link appears a few minutes after the reservation is created.

A check gets the source of the reservation it belongs to.

The **Not defined** row includes reservations and checks whose source could not be determined, for example reservations without a call or reservations linked to an outgoing call. These checks are included in the total number of checks and Total Paid on the cards.

[[delimiter rows=3]]

---
