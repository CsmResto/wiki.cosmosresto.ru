---
title: Create Metric
description: "How to add a metric to the Master Chart: categories, metrics, display settings, and filters."
summary: "Categories, metrics, display settings, and filters"
order: 2
updatedAt: 2026-10-02
---


To add a metric to the **Master Chart**:

**1.** Click **Add Metric**  
**2.** Select the required metric parameters  
**3.** Click **Create**

![Add metric](/en/images/analytics/create-metric-en.png)

[[delimiter rows=1]]

The metric appears on the chart and in the legend.

## New Metric

### 1. Custom Metric Name

Optional field. The specified name is displayed on the chart instead of the system name. If a name is specified, the metric filters are not shown in the legend.

### 2. Category

The category determines which metrics and filters are available.

- **Finance**
- **Sales**
- **Sales by Guests**
- **Guest Base**
- **Reservations and Requests**


### 3. Metric

The set of available metrics depends on the selected category.

#### **Finance**

- Income
- Expenses

#### **Sales**

Revenue:

- Revenue Gross — sales amount before discounts
- Revenue Net — sales amount after discounts

Cost and profit:

- Profit Gross — the difference between revenue and cost of goods sold
- Cost of Goods Sold — calculated based on the dish composition from recipe cards and ingredient costs from iiko

Discounts:

- Discount Total
- Discount Loyalty
- Discount Bonuses — the amount of bonuses used. Bonuses are not included in **Discount Total**

Orders and guests:

- Order Count
- Guest Count — the total number of guests specified in orders. One order can be for several guests, so the metric value can exceed the order count

Average check:

- Avg Check Per Order
- Avg Check Per Guest
- Avg Check Per Order Per Hour — the ratio of revenue to the total duration of orders
- Avg Check Per Guest Per Hour — shows how much revenue, on average, falls on one guest for one hour of order duration

#### **Sales by Guests**

Metrics in this category are calculated based on sales data linked to guests.

Revenue:

- Revenue Net
- Avg Revenue per Unique Guest — the ratio of revenue to the number of unique guests

Discounts:

- Discount Total
- Discount Loyalty
- Discount Bonuses — the amount of bonuses used. Bonuses are not included in **Discount Total**

Orders and guests:

- Order Count
- Unique Guests — each identified guest is counted once regardless of the number of their orders. Each order without a linked guest is counted as a separate guest.

Average check:

- Avg Check Per Order
- Avg Check Per Order Per Hour — the ratio of revenue to the total duration of orders

Frequency and behavior:

- Avg Orders per Unique Guest — the ratio of the order count to the number of unique guests
- Avg Duration — the average duration of an order

#### **Guest Base**

- Guest Base — the total number of unique guests accumulated by a certain date. Which guests are included in the base is set in the **Guest Base** field.

#### **Reservations and Requests**

Metrics in this category are calculated based on reservations and requests in the selected locations. A reservation created from a request is counted in the reservation metrics, and the request itself remains in the request metrics.

**Reservations**:

- **Reservation Count**.
- **Guests in Reservations** - the total number of guests specified in reservations, not the number of linked guest profiles.
- **Avg Party Size in Reservations** - the average number of guests per reservation.
- **Avg Time from Reservation Creation to Visit** - the time from reservation creation to the start of the visit. Reservations created after the visit start are not included in this metric.

**Requests**:

- **Request Count**.
- **Guests in Requests** - the total number of guests specified in requests. If the number of guests was changed when creating a reservation from a request, the request metrics keep the original value.
- **Request to Reservation Conversion** - the share of requests for which a reservation was created. If the reservation is cancelled later, the request still counts as successful.
- **Avg Request Processing Time** - the time from request creation to the first decision on it: creating a reservation or declining the request. Requests without a decision are not included.

### 4. Calculation Date

Available for the **Reservations and Requests** category. Defines which date of the period a reservation or request is assigned to:

- **By Creation Date** - the date the reservation or request was created. This is the default value for request metrics.
- **By Visit Date** - the reservation start date or the preferred visit date from the request. This is the default value for reservation metrics. Reservations and requests already created for future dates are also included.

If a visit is rescheduled, the reservation is counted on the new date when calculating by visit date. The request keeps its original preferred visit date.

The same metric can be added to the chart several times with different calculation dates. The selected calculation date is shown in the legend, the value tooltip, and the exported table.

### 5. Guest Base

Available for the **Guest Base** category. Defines the initial list of guests the metric is calculated for:

- **Selected locations** - guests who have at least one order or reservation in the selected locations. This is the default value.
- **Selected locations + guests without checks or reservations** - guests from the previous option and guests who have no orders and no reservations in any location.
- **Guests without checks or reservations only** - only guests who have no orders and no reservations in any location. The selected locations do not affect the metric value.

A guest without orders or reservations is counted in the base from the date their profile was created. After the first order or reservation, the guest is counted in the base of the corresponding location.

With the **Selected locations + guests without checks or reservations** option, guests without orders or reservations are not linked to any location, so:

- in the **Separately** mode, they are displayed separately on the chart and in the table, under the name **Without location**.
- in the **One VS Others** mode, they are included in the other locations.

### 6. Segment

Available for the **Sales by Guests** and **Guest Base** categories.

By default, the metric is calculated for **All Guests**. To calculate it for a specific group of guests, select a custom segment.

You can use static and dynamic segments created in the [**Guest Segments**](/en/marketing/segments) section.

The metric is calculated using the current segment composition as of its last update, not the composition for the selected period. If the segment is deleted, the metric is calculated for **All Guests**.

### 7. Display Settings

The set of available display settings depends on the selected metric.

- **ABS / %** — displays the metric as an absolute value or as a percentage. When **%** is selected, specify the value the percentage is calculated from. For example, for the **Revenue Net** metric you can select **Of Revenue Gross**.

- **Accumulated** — values are summed up sequentially from the beginning of the selected period. "Accumulated" is added to the metric name in the legend. For metrics with unique values, such as **Unique Guests**, values are not summed up. Each point shows the number of unique guests from the beginning of the period to that point, and each guest is counted once. For example, there were 100 guests in the first week and 80 in the second, and 30 of them had already visited in the first week. Then the accumulated value for the second week is 150, not 180.

- **Space** — recalculates the metric value per **Area** (per m²) or per **Seats**. The area is taken from the location settings, and the number of seats from the floor plan. If several locations are selected, the metric value is calculated relative to their total area or total number of seats.

[[info type=custom color=#E06823]]
**Accumulated** and **Space** cannot be used at the same time.
[[/info]]

- **Chart Type** — bar or line. The chart type is set separately for each metric, so both types can be used on the same chart.

- **Color** — the color of the metric on the chart

For the **Reservations and Requests** category:

- the average party size and time metrics are displayed only as absolute values, and the request to reservation conversion only as a percentage.
- for reservation, request, and guest count metrics, the percentage is calculated from the same metric without filters. Selecting another metric as the percentage base is not possible.
- time metrics are displayed in hours and minutes.


## Metric Filters

Filters allow you to include only part of the data in a metric, for example, revenue only for the evening or only for card payments.

![Filters](/en/images/analytics/filters-en.png)

[[delimiter rows=1]]

The set of available filters depends on the selected category and metric. Filters apply only to the metric being created and do not affect the other metrics on the Master Chart.

After selecting the values, click **Apply**.


## Edit Metric

Click the metric name in the Master Chart legend to open its settings. Change the required parameters and click **Save**.


## Duplicate Metric

In the metric settings, click the duplicate icon. The form for creating a new metric opens with the parameters of the original metric. Change the required parameters and click **Create**.

[[info type=custom color=#E06823]]
A metric with completely identical settings cannot be added to the same chart.
[[/info]]


## Delete Metric

In the metric settings, click **Delete Metric**.


[[delimiter rows=3]]

---
