---
title: Creating a Reservation
description: How to create a reservation. Description of fields
summary: "Ways to create a reservation and sidebar fields"
order: 3
updatedAt: 2026-12-18
---
## Methods of Creating a Reservation
You can create a reservation in three ways. This helps you choose the most convenient option depending on the situation and speeds up work with the functionality.

![reserv-create-options](/en/images/reserve/reserv-create-view-en.png)

[[delimiter rows=1]]

### 1. Selecting a Time Interval on the Timeline

1. Find a suitable time and table on the timeline.
2. Hover over the timeline cell - a **+** appears in it. A single click will open the sidebar to set up the reservation. Click and drag right or left will immediately set the required reservation duration. Dragging up or down will allow you to select multiple tables.
3. In the opened sidebar specify the guest.
4. Add tables or if necessary change the selected table.
5. If necessary, edit the interval or reservation date.
6. Fill in the remaining fields - number of guests, comment, reservation source, tags.
7. Disable or keep SMS notification about the reservation.
8. To save the reservation, click **Create**.

### 2. Quick Reservation for Walk-in Guests

The button with a walking person icon above the **+** button creates a quick reservation for guests who came without a reservation. Select the number of guests and click **Create** - the reservation is created with the **Started** status, and a table is selected automatically.

### 3. Button **+**

1. Click the **+** button in the lower right corner of the timeline.
2. In the opened sidebar specify the guest.
3. If necessary, select one or more tables.
4. If necessary, edit the interval or reservation date.
5. Fill in the remaining fields - number of guests, comment, reservation source, tags.
6. Disable or keep SMS notification about the reservation.
7. To save the reservation, click **Create**.

### Sidebar
When you select any of the methods, a sidebar opens. It is here that all information about the reservation is filled in. In the panel you can add or change a guest, select or change a table, specify an interval, number of guests, add a comment and see the reservation change history. The reservation source, status and SMS sending parameters are also indicated there.

<!-- ![reserv-sidebar](/ru/images/reserve/reserv-sidebar1.2.png) -->

[[delimiter rows=1]]

[[info type=custom color=#E06823]]
To create a reservation, it is enough to specify **a guest**, the remaining fields will be filled in by default.
[[/info]]

### 1. Guest
You can select a guest right in the reservation sidebar, without opening a second sidebar.

![reserv-guest-search](/en/images/reserve/reserv-guest-search-en.png)

[[delimiter rows=1]]

- **Guest search.** Start typing a phone number, name or loyalty card number in the **Select Guest** field - a list of matching guests with their names and phone numbers opens below the field. Click a guest to add them to the reservation.
- **New guest.** If the guest is not in the database, click **New Guest** at the bottom of the list.
- **No specific guest.** Click the ghost icon button to the right of the guest field. A **Guest name** field appears below the guest field - fill it in to address the guest by name, or leave it empty. No new guest is created in the database.

The arrow button to the right of the ghost icon opens a second sidebar with the same actions.

#### Creating a Guest
To create a new guest, you need to specify the following data:
- Name (last name is not required)
- Phone number
- Gender

<!-- ![reserv-guest2](/ru/images/reserve/reserv-guest-create.jpg) -->

[[delimiter rows=1]]

[[info type=custom color=#E06823]]
More about creating a guest can be read in the article **[Create Guest](https://wiki.cosmosresto.ru/en/marketing/guests/guests-create/)**.
[[/info]]

### 2. Table Selection {#multireserve}
You can select one or more tables for a reservation. Assigning a table right away is optional - a reservation can be saved without a table and the table can be selected later.

If several tables are selected for one reservation, it is considered a multi-reservation. In a multi-reservation, tables must be occupied continuously: there must be no gaps between the reservation times of different tables.

[[info type=custom color=#E06823]]
More about multi-reservations can be read in the article **[Multi-Table Reservation](https://wiki.cosmosresto.ru/en/reservations/reservations/mass-reservations/)**.
[[/info]]

To select multiple tables:
1. In the sidebar, enable **Select multiple tables**.
2. Find the required tables in the list. You can use search by name, filters and sorting.
3. Select the tables and click **Apply**.

<!-- ![reserv-multitable](/ru/images/reserve/reserv-table-multiselect.jpg) -->

**Reservation without a table.** If it is not yet clear at the time of creating the reservation which table to seat the guest at, the table can be selected later. A reservation without an assigned table is displayed in a separate **No Table** sidebar until a table is assigned.

### 3. Reservation Date and Start Time
Start hours and minutes are entered manually, accurate to the minute: the entered time is not rounded. By default, when creating a reservation by button, the *current time accurate to the minute* is specified.

[[info type=custom color=#E06823]]
For example, it is now 18:12, when creating a reservation, time 18:12 will be specified.
[[/info]]

### 4. Duration
Duration is also entered in hours and minutes, accurate to the minute. The minimum duration is 15 minutes. By default, when creating with the **+** button, 2 hours is specified.

**Reservation Interval** below the fields shows the start and end time of the reservation. On the timeline, the reservation is shown by its exact start and end time.

<!-- `screenshot with intervals on timeline` -->

### 5. Number of Guests
You can quickly specify up to 10 guests, or manually specify a larger company. By default, *one* guest is specified.

To specify a company of more than 10 people, click 10+ and enter the required number manually.

### 6. Reservation Source
The field is required; the default source of the location is selected automatically.

Specifying the reservation source will allow you to then analyze where guest reservations come from. This helps you understand which channels work better and which ones work worse, so you can evaluate their effectiveness and optimize guest acquisition.

The list shows the sources enabled in the location settings, including custom sources.

![Reservation Source](/en/images/reserve/reserv-source-list-en.png)

[[delimiter rows=1]]

[[info type=custom color=#E06823]]
Learn more about setting up the list of sources in the **[Reservation Sources](https://wiki.cosmosresto.ru/en/reservations/settings/catalogs/)** article.
[[/info]]

### 7. Reservation Tags
Reservation tags help you manually mark reservations. With their help you can visually highlight important records, quickly understand the context of a reservation, group reservations and find them using filters.

[[info type=custom color=#E06823]]
More about creating and using tags can be read in the article **[Reservation Tags](https://wiki.cosmosresto.ru/en/reservations/reservations-tags/)**.
[[/info]]

<!-- ![Tags](/ru/images/reserve/reservations-tags/reservations-tags7.jpg) -->

### 8. Comment
In the comment you can specify any necessary information about the reservation.

[[info type=custom color=#E06823]]
For quick entry of standard comments, there are comment tags under the field - ready-made text snippets set up for each location. Read more in the article **[Comment Tags](https://wiki.cosmosresto.ru/en/reservations/settings/comment-tags/)**.
[[/info]]

### 9. Reservation Status
It shows whether the reservation is confirmed or if the guest cancelled it. You can select it only manually in the sidebar when creating or editing a reservation.

Three statuses are available when creating a reservation:
- **Confirmed** - selected by default when creating a reservation for today.
- **Not confirmed** - selected by default when creating a reservation for a future date.
- **In progress**

[[info type=custom color=#E06823]]
There are a total of **five statuses** for reservations. More about statuses can be read in the article **[Reservation Statuses](https://wiki.cosmosresto.ru/en/reservations/reservations/reserv-status/)**.
[[/info]]

### 10. SMS Notification
If a reservation is created for the future, after selecting a guest you can choose to send an SMS notification. The SMS template is configured separately in the **Reservations - Settings** section. By default, this option is active.

<!-- [[info type=custom color=#E06823]]
More about configuring notifications can be read in this [article](/ru/reservations/reservations/guest-create).
[[/info]] -->

[[delimiter rows=3]]

---
