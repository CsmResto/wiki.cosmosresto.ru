---
title: Dashboards
description: "Ready-made dashboards with key sales, product, and guest indicators."
summary: "List of dashboards, filters, and widgets"
order: 1
updatedAt: 2026-12-10
---


The **Dashboards** section brings together several ready-made widgets with indicators for the selected period on one page. Unlike **Master Chart**, where metrics are configured manually, a dashboard immediately shows a set of indicators on one topic: sales, products, or guests.

![dashboards](/en/images/analytics/dashboards-en.png)

[[delimiter rows=1]]

Three dashboards are available:

- **[Guest Performance](https://wiki.cosmosresto.ru/en/analytics/dashboards/guest-performance/)** - analysis of guests and the loyalty program.
- **[Product Performance](https://wiki.cosmosresto.ru/en/analytics/dashboards/product-performance/)** - analysis of sales by products and categories.
- **[Sales Performance](https://wiki.cosmosresto.ru/en/analytics/dashboards/sales-performance/)** - sales analysis.

## Dashboard Page

Widgets on a dashboard page are grouped into blocks: **Key Indicators**, **Indicator Dynamics**, and **Ratings**.

![dashboard](/en/images/analytics/guest-performance-overview-en.png)

[[delimiter rows=1]]

### Geo, Period, and LFL

The fields at the top of the page apply to all widgets of the dashboard.

![geo, period, and lfl](/en/images/analytics/dashboard-fields-en.png)

[[delimiter rows=1]]

- **Geo** - the locations for which indicators are calculated. You can select one or several locations, a region, or **World** - all locations in all regions.
- **Period** - the period for which indicators are calculated. The period is calculated by cash shifts: the data includes shifts opened within the selected date range.
- **LFL** - the comparison period: **Previous Period**, **Same Period Last Year**, or **Custom Period** set manually.

The **LFL** comparison is displayed only in the key indicators and on the charts. Ratings are built only for the selected period.

By default, the comparison with the previous period of the same length is enabled. The comparison period can be turned off. In this case, the key indicators and charts are displayed without comparison, and the **LFL** badge shows a plus icon.

### Indicator Dynamics

The charts show how indicators changed by day over the selected period. The **Chart / Table** switch in the top right corner of a widget changes the display mode.

In **Table** mode with **LFL** enabled, each day shows the date of the comparison period and the date of the selected period, the values for both days, and the change in percent. Without **LFL**, each day shows the date with the day of the week and the indicator values. The **Total** and **Average** rows are at the bottom of the table.

![chart](/en/images/analytics/dashboard-graph-view-en.png)

[[delimiter rows=1]]

![table](/en/images/analytics/dashboard-table-view-en.png)

[[delimiter rows=1]]

### Full Page View

Widgets from the **Indicator Dynamics** block can be expanded to the whole page. To do this, click the expand button to the right of the **Chart / Table** switch. To return to the dashboard, click the collapse button in the top right corner or press **Escape**.

![full page view](/en/images/analytics/dashboard-expand-button-en.png)

[[delimiter rows=1]]

### Ratings

A rating shows the five objects with the highest value of an indicator for the selected period, for example the guests with the highest revenue. For each object, the indicator value and its share of the total value across all objects are displayed.

![ratings](/en/images/analytics/dashboard-ratings-frame-en.png)

[[delimiter rows=3]]

---
