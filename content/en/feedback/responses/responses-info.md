---
title: Responses and Working with Responses
description: Viewing, filtering, manually adding and deleting survey responses.
summary: "Viewing, filtering, adding, and deleting responses"
order: 1
updatedAt: 2026-12-14
---

The **Responses** section is used for viewing and analyzing survey results. Responses can be opened within a specific survey or in the general table across all available surveys.

- Within a survey, only responses for that survey are displayed.
- The general **Responses** table displays responses for all surveys available to you.

![responses](/en/images/surveys/responses/response1-en.png)

[[delimiter rows=1]]

## Table Settings

To change the displayed columns, click the table settings button in the upper-right corner.

In the panel that opens, you can:

✔ Select the columns to display  
✔ Change the column order - drag a column in the list by the icon to the left of its name  
✔ Pin the required columns - click the pin icon to the right of the column name. Pinned columns move to the beginning of the table  
✔ Restore the default settings using **Reset to Default**

![Table Settings](/en/images/surveys/responses/response-columns-en.png)

[[delimiter rows=1]]

By default, the table displays the following columns:

- **Response At** - date and time the response was submitted by the respondent. Empty until the survey is submitted.
- **Opened At** - when the respondent first opened the survey.
- **Last Activity** - when the respondent last opened the survey, started filling it in, moved to the next page, or submitted the response.
- **Survey Name**.
- **Location** - the location associated with the response. Automatically determined for responses from an automatic mailing based on the **Closed check** trigger; in other cases it may be absent.
- **Response Status** - **Opened**, **Started** or **Submitted**. One completion is one row: when the status changes, the row is updated and no new row appears.
- **Response Source** - shows how the response entered the system: **Mailing**, **Public link** or **Entered manually**.
- **Added By** - for a manual response, shows the employee who entered the data.
- **Guest**.
- **Phone**.
- **Text Responses** - the number of text comments in the response, including text in the **Custom option** field. Click the number to read the comments without opening the response: the **Text Responses** window shows the question, its helper text (if filled in) and the respondent's text for each comment. Comments follow the order of questions in the survey.
- **Ratings** - ratings left in **Rating** (marked with a star) and **NPS** (marked with a smiley) type questions. The icon color depends on the rating value on the question's scale.

The following columns can be enabled additionally. When enabled, they appear in the table according to the column order in the settings:

- **Response**.
- **Questions Answered** - how many answered questions have already been saved. Answers are saved when the respondent moves to the next page and when the survey is submitted.
- **Channel** - delivery channel, if the survey was sent via mailing: **Email**, **SMS** or **WhatsApp**. For a public link and manual entry, the field may be empty.
- **Trigger** - the event after which the mailing was sent.
- **Triggered At** - date and time of the event.
- **Tables** - tables associated with the event.
- **Served By** - employees who served the guest.
- **E-mail**.
- **Sex**.
- **Birthday**.
- **Favorite Location**.
- **Last Visit**.
- **Total Paid**.
- **Checks**.
- **Last Check**.
- **Avg Check**.
- **Avg Check Per Hour**.
- **Loyalty Number**.
- **Loyalty Discount**.
- **Loyalty Registration**.
- **Device** - **Mobile** or **Desktop**, depending on the device from which the response was submitted.

[[info type=custom color=#E06823]]
**Trigger**, **Triggered At**, **Tables** and **Served By** are filled in only for responses received after an automatic mailing. Guest data columns are filled in if the response is linked to a guest profile.
[[/info]]

## Response Filters

![responses](/en/images/surveys/responses/response2-en.png)

[[delimiter rows=1]]

### Period

The **Period** filter selects responses by a date that depends on the response status: **Opened** - by the opening date, **Started** - by the date filling in started, **Submitted** - by the response date. So one completion can move to a different period when its status changes. The maximum date is the current day.

**Depending on the available data, responses can be filtered by the following parameters:**

- **Added By** - the employee who added the manual response, or the system.
- **Channel** - **Email**, **SMS** or **WhatsApp**.
- **Device**.
- **Guest** - one or more guests. Start typing a name, phone number, or card number and select the guest from the list.
- **Has Text Responses**.
- **Locations** - general table only, including the option **No location**.
- **Ratings** - a rating value, including **NPS**, with a comparison condition (**≥**, **>**, **≤**, **<**, **=**, **≠**) or a range of values; if a response has several ratings, a match on at least one is sufficient.
- **Response Source**.
- **Response Status** - **Opened**, **Started** or **Submitted**.
- **Served By** - the employee associated with the event.
- **Survey** - general table only, filter by survey name. The list includes published and unpublished surveys; drafts are not displayed.
- **Tables**.
- **Triggered At**.

## Viewing a Response

To open detailed information, click on the response row.

![responses](/en/images/surveys/responses/response3-en.png)

[[delimiter rows=1]]

The details window may display:

- Response number.
- Guest and their phone number.
- Location.
- Survey name.
- Date and time of response.
- Response status, number of answered questions, opening date and last activity.
- Response source.
- Employee who added the manual response.
- Device.
- Check number, if the response is linked to a check.
- Tables.
- Employees who served the guest.
- Answers to the survey questions. If the survey has not been submitted yet, answers from the pages already completed are shown.

### Opening the Guest Profile

Hover over the guest's name in the response window to view brief information about the guest. To open the guest profile, click the button with the guest icon in the upper-right corner of the tooltip. The profile opens in a new browser tab.

![Guest information tooltip](/en/images/surveys/responses/response-guest-hint-en.png)

[[delimiter rows=1]]

## Adding a Response Manually

Manual addition is used when an employee conducts a survey on behalf of a guest, for example over the phone.

![responses](/en/images/surveys/responses/response4-en.png)

[[delimiter rows=1]]

1. Open the general **Responses** table.
2. Click **Add response**.
3. Select a **Location**. The list displays locations available to you.
4. Select a **Survey**. Before selecting a location, this field is unavailable. The list displays only published surveys for the selected location.
5. Enter the guest's primary phone number.
6. Click **Add response**.
7. If an active guest profile is found, the system will open the selected survey.
8. Complete the survey on behalf of the guest and submit the answers.

After submission, the system creates a new response and links it to the selected location, survey and guest. The source **Entered manually** is set for such a response.

[[info type=custom color=#E06823]]
If an active guest profile is not found by the specified phone number, the system will show an error and will not allow starting the survey.
[[/info]]

## Deleting a Response

Responses can be deleted in two ways:

- select one or more responses with the checkboxes on the left and click **Delete** in the bar that appears above the table on the right.
- right-click the response row and select **Delete**.

![responses](/en/images/surveys/responses/response5-en.png)

[[delimiter rows=1]]

Confirm the deletion in the confirmation window.

After deletion, the response receives the system status **Deleted** and is no longer used in working data.

The system also reduces the number of responses for the survey and recalculates related guest metrics, auto-tags and segments.

[[info type=custom color=#E06823]]
Deleting a response does not make the personal link available for retaking. When this link is opened again, the respondent will still see a message that the survey has already been completed.
[[/info]]

[[delimiter rows=3]]

---
