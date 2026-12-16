---
title: POS Integration
summary: "Setting up iiko payment types for the cashbox and finance"
description: "In this section, you will learn how to map CosmosResto payment types to the payment types of the iiko POS system, how to set up rules for loading revenue into finance and how to refresh data from the POS."
order: 1
---

The **Settings → POS Integration** section links the payment types of the POS system (iiko) to CosmosResto. The section has two tabs:
- **Cashbox Payment Types** - mapping of CosmosResto payment types to iiko payment types. It is required so that payments for orders from the POS are correctly recorded in CosmosResto.
- **Financial Payment Types** - rules that define how the revenue of closed iiko cash shifts gets into CosmosResto finance.

Everything is set up separately for each location. The location is selected in the **Location** field above the table and is kept when switching between the tabs.

[[tabs]]

[[tab Cashbox Payment Types]]

## Payment Types Table

CosmosResto has three payment types: **Cash**, **Card** and **Bonuses**. iiko usually has more payment types, so several iiko payment types can be mapped to one CosmosResto payment type. The table also has two service rows:
- **Excluded** - iiko payment types that must not be counted as revenue, for example internal payments. If an order is paid entirely with such types, it is treated as deleted and is not included in statistics. If it is paid partially, only that part of the payment is not counted.
- **Unassigned** - iiko payment types that have not been mapped yet. All new payment types appear here. Until a payment type is assigned, its amounts are not counted as cash, card or bonuses. The row is view-only and has no status.

![POS Integration](/en/images/settings/pos-integration/pos-integration-en.png)

[[delimiter rows=1]]

The table contains the following columns:
1. **Payment Type Name** - the CosmosResto payment type. The list is fixed: payment types cannot be added or removed.
2. **POS Reference** - the iiko payment types mapped to the CosmosResto payment type. If several types are mapped, the first one is shown with a counter of the rest (for example, **+1**). If there is no mapping, a dash is shown. A payment type deleted in iiko is highlighted in red.
3. **Status** - the mapping state.

Mapping statuses:
- **Mapped** - the payment type is mapped to iiko.
- **Not mapped** - the payment type has not been mapped yet.
- **Partially mapped** - some of the mapped payment types have been deleted in iiko.
- **Mapping error** - all mapped payment types have been deleted in iiko.

## Payment Type Mapping

Mapping is set up in the **Edit Mapping** window, which opens when you click a table row. The window shows the CosmosResto payment type and the location for which the mapping is being set up.

In the **POS References** field, select one or more iiko payment types. The list offers **Search** and **Select All**. Confirm the selection with **Apply** and save the mapping with **Save**. Selected types are shown in the field, and an unneeded one can be removed with the cross.

![Edit Mapping](/en/images/settings/pos-integration/pos-edit-list-en.png)

[[delimiter rows=1]]

One iiko payment type can be mapped to only one CosmosResto payment type. To move it to another row, first remove it from the current one and save the changes: the payment type returns to **Unassigned** and can then be selected in another row.

[[info type=custom color=#E06823]]
Changing the mapping may significantly affect how the POS system works. Before saving, make sure the selected iiko payment types belong to the correct CosmosResto payment type.

Changing the mapping does not affect orders that have already been loaded. The new mapping applies to the following orders.
[[/info]]

[[tab Financial Payment Types]]

## Rules Table

Each table row is one iiko payment type. Rules are set for it: which transactions are created in finance when the revenue of a closed cash shift is loaded.

![Financial Payment Types](/en/images/settings/pos-integration/pos-finance-en.png)

[[delimiter rows=1]]

The table contains the following columns:
1. **POS Reference** - the iiko payment type. If the payment type has been deleted in iiko, its name is marked **(deleted in POS)**.
2. **Category → Account (Amount transform)** - the rules of the payment type. If there are several rules, the first one is shown with a counter of the rest (for example, **+1**), and the full list is shown in a tooltip on hover. A rule that does not work is highlighted in red. If there are no rules, a dash is shown.
3. **Status** - the state of the rules.

Rule statuses:
- **Mapped** - all rules work.
- **Not mapped** - there are no rules, and revenue for this payment type is not loaded into finance.
- **Partially mapped** - some rules do not work, for example because an account has been deactivated or a category has been deleted. Revenue is not loaded for such rules.
- **Mapping error** - none of the rules work, or the payment type has been deleted in iiko.

## Setting Up Rules

Rules are set in the window that opens when you click a table row: **Create Mapping** if there are no rules yet, or **Edit Mapping** if they have already been set up. One payment type can have from 1 to 10 rules. When revenue is loaded, all rules are applied, and each one creates a separate transaction.

![Edit Mapping: rules](/en/images/settings/pos-integration/pos-finance-rules-en.png)

[[delimiter rows=1]]

A rule consists of the following fields:
- **Operation** - **Income**, **Outcome** or **Transfer**.
- **Finance category** - the transaction category. The list shows only categories that suit the selected operation.
- **Account** - the account of the selected location used for the transaction.
- **From** and **To** - the accounts the money is moved from and to. They are shown for the **Transfer** operation instead of the finance category and account.
- **Amount transform** - the amount is loaded without changes (**No transform**) or rounded up to a whole number (**Round up**).

A new rule is added with the **Add Mapping Rule** button, and an unneeded one is removed with the trash icon if there are several rules. Within one payment type, a category cannot be repeated, and there can be only one transfer.

Example: the "Bloggers" payment type has two rules - income to the cashbox account and a transfer from the cashbox to the safe. After the shift is closed, both transactions appear in finance.

The **Delete** button deletes all rules of the payment type. If a payment type has been deleted in iiko, its rules can only be deleted.

[[info type=custom color=#E06823]]
Changing the rules does not affect transactions that have already been created. New rules apply to the following shifts.
[[/info]]

[[/tabs]]

## Refreshing Data

The list of payment types is loaded from iiko. The **Refresh data** button in the upper right corner of the page starts synchronization with the POS: it loads new payment types and updates existing ones. Use it after a payment type has been added or renamed in iiko.

A new payment type can also appear without a refresh: if an order with this type comes from iiko, the type is automatically added to **Unassigned**.

If the **POS References** field shows **Nothing here yet**, the data from iiko has not been loaded yet. Click **Refresh data**. If the list is still empty, check the iiko connection or contact CosmosResto support.

[[delimiter rows=3]]

---
