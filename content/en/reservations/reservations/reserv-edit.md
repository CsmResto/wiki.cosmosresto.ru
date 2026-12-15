---
title: Editing and Canceling a Reservation
description: Capabilities when editing a reservation.
summary: "Changing a reservation in different views and canceling"
order: 4
updatedAt: 2026-12-15
---

You can edit a reservation in several ways: through the sidebar, timeline, floor plan or reservations table.

## Through the Sidebar

1. Click on a reservation on the timeline.
2. In the opened sidebar make changes: guest, table, date and time, number of guests, tags, comment, status.
3. Click **Save** to apply the changes.

[[info type=custom color=#E06823]]
The **Changelogs** button in the sidebar opens the list of all changes made to the reservation.
[[/info]]

<!-- ![Editing through the sidebar](/ru/images/reserve/reserv-edit/reserv-edit1.gif) -->

## On the Timeline

1. Select a reservation on the timeline.
2. Click and hold the reservation again.
3. Drag the reservation to another table or another time.
4. If necessary, add an additional table by selecting it on the timeline.
5. Click **Save** to apply the changes.

<!-- ![Editing on the timeline](/ru/images/reserve/reserv-edit/reserv-edit2.gif) -->

## On the Floor Plan

1. Select a reservation in the left sidebar.
2. If necessary, select a table on the floor plan to show only its reservations.
3. In the opened sidebar make changes: guest, table, date and time, number of guests, tags, comment, status.
4. Click **Save** to apply the changes.

[[info type=custom color=#E06823]]
If a table with a reservation in the **Started** status is selected on the floor plan, you can quickly change the status or change the reservation time by 15 minutes.
[[/info]]

<!-- ![Editing on the floor plan](/ru/images/reserve/reserv-edit/reserv-edit3.gif) -->

## In the Reservations Table

1. Click on a reservation in the list.
2. In the opened sidebar make changes: guest, table, date and time, number of guests, tags, comment, status.
3. Click **Save** to apply the changes.

<!-- ![Editing in the reservations table](/ru/images/reserve/reserv-edit/reserv-edit4.gif) -->

## Editing Multi-Reservations

In a multi-reservation you can:
- edit all tables simultaneously.
- edit individual tables independently.

To exclude a table from editing, click on it.

<!-- ![Editing a multi-reservation](/ru/images/reserve/reserv-edit/reserv-edit5.gif) -->

### If All Tables Are Selected

- Increasing or decreasing time on one slot will affect all associated tables.
- The sidebar allows editing of guest, date and time, number of guests, tags, comment, status.
- It is possible to add additional tables by selecting them on the timeline or specifying them through the sidebar.

[[info type=custom color=#E06823]]
Editing the time of a multi-reservation through the sidebar is only available if the start and end times are the same for all tables.
[[/info]]

<!-- ![All tables are selected](/ru/images/reserve/reserv-edit/reserv-edit6.gif) -->

### If One Table Is Selected

- Time on this table can be increased or decreased, but the tables of one multi-reservation must be occupied without a break. For example, if the first table is occupied until 19:00, the second one must be occupied from 19:00 or earlier. For details, see the article **[Creating a Reservation](https://wiki.cosmosresto.ru/en/reservations/reservations/reserv-create/#multireserve)**.
- In the sidebar, start time and duration can be edited for each individual table.

[[info type=custom color=#E06823]]
Even if only one table is selected, changes to the guest, number of guests, tags, comment and status apply to the entire reservation.
[[/info]]

<!-- ![One table is selected](/ru/images/reserve/reserv-edit/reserv-edit7.gif) -->

## Linked Orders

The **Linked Orders** block in the reservation sidebar shows the iiko orders linked to the reservation.

An order is linked automatically if its table matches one of the reservation tables and the order time overlaps with the reservation time. An order closed before the reservation starts is linked if no more than 15 minutes pass between its closing and the start of the reservation.

The list can be changed manually: click **Edit**, select the required orders or clear the selection, click **Apply** and save the reservation.

In the opened list, the orders linked to this reservation are already selected. The other orders in the list can be linked. The list includes open and closed orders if:
- the order table matches one of the reservation tables.
- the order was created between one hour before the reservation starts and one hour after it ends.
- the order total is greater than zero.
- the order is not linked to another reservation.

![Linked Orders](/en/images/reserve/reserv-edit/linked-orders-en.png)

[[delimiter rows=1]]

If the table or time of the reservation is changed in the sidebar, the list of orders is updated before saving. Orders that do not match the new table or time are deselected automatically.

After saving, CosmosResto keeps checking the links automatically: when the table or time of the reservation changes, and when the order changes in iiko. This is why a manually edited list may change:
- a manually linked order is unlinked if it no longer meets the list conditions.
- a manually unlinked order may be linked again if it meets the automatic linking conditions.

When a reservation is canceled, all orders are unlinked from it.

[[info type=custom color=#E06823]]
Linking and unlinking do not change the order in iiko: the table, guest, items and payments remain the same.
[[/info]]

## Blocking Reservation Changes

Blocking prohibits changing the guest and table. It can be removed at any time.

To block a reservation:
1. Click **Don't Change**.
2. After blocking, hover over the button to see the blocking time and the user who set the block.

<!-- ![Blocking changes](/ru/images/reserve/reserv-edit/reserv-edit8.jpg) -->

## Canceling a Reservation

To cancel a reservation:
1. Set the status to **Cancelled**.
2. Select the reason for cancellation.

After cancellation, the reservation is automatically moved to the **Archive** section.

<!-- ![Canceling a reservation](/ru/images/reserve/reserv-edit/reserv-edit9.gif) -->

**Read further:**

- **[Reservation Statuses](https://wiki.cosmosresto.ru/en/reservations/reservations/reserv-status/)**

[[delimiter rows=3]]

---
