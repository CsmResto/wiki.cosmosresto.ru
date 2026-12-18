---
title: Reviews from External Platforms
description: Viewing guest reviews from Google Maps and other platforms, rating statistics, filters and the review card.
summary: "Platform reviews, rating statistics and filters"
order: 1
updatedAt: 2026-12-18
---

The **Reviews** section brings together guest reviews of your venues from external platforms such as Google Maps, Yandex Maps and others. Here you can track the reputation of a single venue or the whole chain, find negative reviews and read the replies your venue has published on the platform.

The section is available under **Feedback** → **Reviews**. It is available to employees whose roles include the **Reviews** permission.

[[info type=custom color=#E06823]]
Reviews are loaded into CosmosResto through the RocketData service. Venues and new locations are connected by the CosmosResto team on request through support.
[[/info]]

## How Reviews Get into CosmosResto

Reviews are updated automatically once a day. A new review, changes to it and a new reply from the venue appear in the section within a day after they are published on the platform.

Requests to connect additional platforms where your venues are listed can be sent to support.

The section is read-only. You can reply to a review, edit or delete it only on the platform itself. The author's name comes from the platform and is not linked to guests in the CosmosResto database.

[[delimiter rows=1]]

## Page Layout

![Reviews page](/en/images/reviews/reviews-page-en.png)

[[delimiter rows=1]]

1. **Geo and period** - which venues and which time range the data is shown for.
2. **Key figures** - average rating, number of reviews, sentiment and platforms.
3. **Charts** - rating and review count dynamics, average rating of each platform.
4. **Review list** - the reviews themselves, with filters and sorting.

[[delimiter rows=1]]

## Geo and Period

The **Geo** and **Period** fields apply to the whole page: both the statistics and the review list.

The **Geo** field determines which venues are included. By default, all locations available to you are selected, so the statistics of the whole chain are shown. To view a single venue or a group of venues, only the required locations are selected.

In the **Period** field, the last 30 days excluding today are selected by default. A different period can be selected from the list on the left (such as **Yesterday**, **This Month** or **Last 90 Days**), specified in the calendar or entered in the **From** and **To** fields.

![Period selection](/en/images/reviews/reviews-period-en.png)

[[delimiter rows=1]]

Review dates and times are displayed in the location's time zone.

The **Hide Stats** button collapses the key figures and charts so that more reviews fit on the screen. The **Show Stats** button brings them back.

[[delimiter rows=1]]

## Statistics

![Review statistics](/en/images/reviews/reviews-stats-en.png)

[[delimiter rows=1]]

1. **Average Rating** - the average rating of reviews in the selected locations for the period, across all platforms. It is calculated using all reviews that have a rating. Each rated review has equal weight, so platforms with more rated reviews have a greater influence on the overall average. Reviews without a rating are not included.
2. **Reviews** - how many reviews were published during the period.
3. **Sentiment** - the distribution of reviews by positive, neutral and negative sentiment. Sentiment is determined automatically. Reviews without a sentiment are not included.
4. **Sources** - platforms from which reviews for the selected locations are collected.
5. **Dynamics** - a chart showing changes over time. The **Rating** | **Reviews** switch shows either the average rating or the number of reviews. On days without reviews the count is zero, and the rating line has a gap. If the period is longer than a month, points are grouped by week or month.
6. **Average Rating by Source** - the average rating of reviews for the period, separately for each platform. If there are more than six platforms, the remaining ones can be viewed using the arrows at the bottom of the block.

Below the average rating and the number of reviews, the change compared to the previous period of the same length is shown as a percentage. If there is no data for the previous period, the change is not shown. The icon next to each block title opens a tooltip explaining the information shown in that block.

[[info type=custom color=#E06823]]
**Average Rating** is the average of reviews for the selected period. It may differ from the venue's rating on the platform itself, as each platform calculates its rating by its own rules.
[[/info]]

[[delimiter rows=1]]

## Review List

![Review list](/en/images/reviews/reviews-list-en.png)

[[delimiter rows=1]]

1. **Filters** - used to find specific reviews. See the Filters section below.
2. **Column headers** - used to sort the list.
3. **Table settings** - used to select and reorder columns, pin columns and restore the default settings.
4. **Pagination** - used to navigate between pages and set the number of rows per page.

The table contains the following columns:

- **Source** - the platform where the review was published.
- **Location** - the venue the review refers to.
- **Guest** - the author's name on the platform.
- **Date** - the date and time the review was published.
- **Rating** - the rating given in the review. High ratings are highlighted in green, while low ratings are highlighted in red.
- **Review Text**.
- **Reply** - the venue's latest reply on the platform and its date.

If there is no value, for example the author did not give a name or the venue has not replied yet, the cell shows a dash.

By default, the newest reviews are at the top. The list can be sorted by source, date or rating by clicking the corresponding column header. The arrow next to the header shows the sort direction.

### Filters

The list can be filtered in **Filters**: a property is selected on the left and a condition is set on the right.

![Review filters](/en/images/reviews/reviews-filters-en.png)

[[delimiter rows=1]]

- **Source** - one or more platforms.
- **Rating** - an exact value or a range from 1 to 5.
- **Review Text** - search by keywords in the review text.
- **Reply** - search by keywords in the venue's reply.

For the review text and the reply, the conditions **Includes**, **Excludes**, **Exact Match**, **Filled** and **Empty** are available. The **Empty** condition in the **Reply** filter keeps reviews the venue has not replied to yet.

For example, to find low-rated reviews without a reply, the **Rating** filter is set to a range from 1 to 3 and **Empty** is selected in the **Reply** filter.

[[delimiter rows=1]]

## Review Card

Clicking a row in the list opens the full review.

![Review card](/en/images/reviews/reviews-drawer-en.png)

[[delimiter rows=1]]

1. **The platform, location and sentiment** associated with the review.
2. **Link to the review** on the platform. The link can be copied using the icon next to it. If the platform does not provide a link, this field is not displayed.
3. **Guest name, date and star rating**. If the platform does not provide the author's name, **Unknown guest** is displayed.
4. **Text and photos** of the review. Clicking a photo opens it in full size in a new tab. If the review contains only photos, **No text** is displayed.
5. **Replies** from the venue - all replies published on the platform with their dates, from oldest to newest.

[[delimiter rows=3]]

---
