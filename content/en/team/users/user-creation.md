---
title: Creating Users
description: How to create users and give them access to CosmosResto.
summary: "Creating a user, assigning roles and access"
order: 1
updatedAt: 2026-12-17
---

After the roles are set up, create the users who will work in CosmosResto.

**The following details are required to create a user:**
- First name
- Email address
- Geo
- Role
- Date hired

All other fields are optional: they can be left empty and filled in later.

### Where to Create Users

If the iiko integration is connected, employees are synchronized in one direction only. The direction determines where profiles are created:

- **From CosmosResto to iiko** - users are created in CosmosResto by following the steps below. The employee appears in iiko automatically if their role and location are linked to iiko.
- **From iiko to CosmosResto** - employees are created only in iiko. The profile appears in CosmosResto automatically within an hour if the employee's main role and department are linked to CosmosResto. If an email address is specified in iiko, an email with the login details is sent to it.

[[info type=custom color=#E06823]]
**If employees are synchronized from iiko, do not create them manually in CosmosResto.** Otherwise, one employee may end up with two profiles, with their shifts and orders split between them.
[[/info]]

When employees are synchronized from iiko, the name, contact details, geo, date hired, and roles linked to iiko can be changed only in iiko. In CosmosResto, it is possible to change the photo, passport number, comment, documents, tags, exam score, grades, and roles that are not linked to iiko.

If the synchronization direction is unknown, check it with CosmosResto support before creating users.

### Creating a New User

These steps apply if users are created in CosmosResto.

**1.** Go to **Team -> Users**.

**2.** Click **Create**.

**3.** Fill in the user details:

![New user: personal details and documents](/en/images/team/user-create-1-en.png)

[[delimiter rows=1]]

- **Photo**
- **First Name**
- **Last Name**
- **Email** - an email with access to CosmosResto is sent to this address. Each user must have a unique address.
- **Sex**
- **Birthday**
- **Phone Number** - must be unique for each user. If the number is unknown, leave the field empty.
- **Passport Number** - must be unique for each user. If the number is unknown, leave the field empty.
- **Comment**
- **Documents** - click **Attach Document** to add scans of the employee's documents, such as a passport, residence permit, or non-disclosure agreement.

![New user: work details and security](/en/images/team/user-create-2-en.png)

[[delimiter rows=1]]

- **Geo** - where the employee works:
    - **Location** - if the employee works at a specific location.
    - **Region** - if the employee works with several locations within one region.
    - **World** - if the employee needs access to all locations in all regions.

[[info type=custom color=#E06823]]
The selected value determines which items the employee can view and edit in the system.
[[/info]]

- **Tags** - the field becomes available after **Geo** is filled in. The list shows only the tags that belong to the selected locations.
- **Roles** - one or more roles can be selected. If a role has grades, select one of them.

[[info type=custom color=#E06823]]
If the employee has **several roles**, the required **Main Role** field appears. It determines the access rights and the monthly salary settings (if salary is enabled). The rights of the other roles are not combined.
[[/info]]

- **Date Hired** - the date the employee started working. Enter the actual date: shifts and salary entries cannot be created for earlier dates.
- **Exam Score** - the percentage used to calculate exam bonuses. If there was no exam, leave the field empty.
- **Tips User ID** - sent to iiko and added to the employee's name.

**4.** In the **Security** section, turn on **Generate a password automatically** or enter a password manually. The PIN code is generated automatically.

**5.** Click **Create**.

[[delimiter rows=1]]

[[info type=custom color=#E06823]]
**After the user is created, an email with the login details is sent to the specified address.**
[[/info]]

[[delimiter rows=3]]

---
