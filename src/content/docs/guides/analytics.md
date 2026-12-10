---
title: Analytics mode
description: "What each campaign, ad set and ad spent and got in a period: results, cost per result, reach, clicks and more, read from Meta, with totals and a chart per day."
---

The editor has two modes. **Edit mode** shows and changes the settings of your campaigns, ad sets and ads.
**Analytics mode** shows what they spent and got in a period, read from Meta. Switch with **✎ Edit** and
**📊 Analytics**, before the level tabs, or press <kbd>Ctrl</kbd>+<kbd>M</kbd>. Each tab keeps its own mode and
period.

Analytics mode only reads from Meta. Nothing is changed there until you edit something and post it, as always.

## Choose the period

**📅** opens at the start of the line above the rows. It lists Ads Manager's presets, each with its days: today,
yesterday, the last 3, 7, 14, 28, 30 and 90 days, this week, last week, this month, last month, this year and
maximum. Under them, a calendar picks your own days: click the first day, then the last, then **Show these days**.

The days are the ad account's, in its time zone. "Last 7 days" and the other "last" presets leave today out, as in
Ads Manager.

Next to the period you see when Meta gave the numbers ("as of 14:32"). **⟳** (or <kbd>F5</kbd>) reads them again.

## The table

The numbers come right after the name and the on/off switch:

- **Amount spent**, **Results** (with what they count, such as "59 Purchases" or "12 leadQuiz") and **Cost per
  result**.
- **Impressions**, **Reach**, **Frequency** and **CPM**.
- **Link clicks**, **CTR (link)** and **CPC (link)**.
- Then **Delivery** and **Budget**.

**⚙ Columns** adds more: clicks (all), landing page views and their cost, leads and cost per lead, checkouts
initiated, purchases, cost per purchase, purchase value, ROAS, 3-second video plays, hook rate (3-second plays per
impression), ThruPlays, post engagements and conversations started. On ads, it also has Meta's quality,
engagement rate and conversion rate rankings. Any setting column can sit beside the numbers. Analytics mode keeps
its own columns, apart from Edit mode's.

The rows start sorted by amount spent, biggest first. Click a column title to sort by it: once sorts, again
reverses, a third time goes back to Meta's order. Column filters work on numbers too: `>100`, `<20`.

Rows that did not deliver in the period are left out. The red **Showing X of Y rows ✖** tells you, and a click
shows them all. **View ▾ → Only items with delivery in the period** turns it on or off.

You can still pause, activate and change budgets from here. Creating something (**➕ New**, **Duplicate**,
**Paste**) or <kbd>F2</kbd> takes you to Edit mode, where its settings are.

## Totals

Under each number's title, the header shows the total of the rows shown. Select two or more rows and it shows
their total instead ("Σ 3 selected").

Rates are worked out from the totals: CTR is clicks divided by impressions, cost per result is amount spent
divided by results. Reach is not added up, because a person reached by two rows would count twice. Results that
count different things (purchases and leads) are not added up either. Both show "—".

## Properties

With a row selected, Properties shows its numbers for the period. With no row selected, it shows the whole
account's.

- First amount spent, results and cost per result.
- Then a bar per day (per week for periods longer than three months, per month for maximum). Pick the number above
  the chart: amount spent, results, cost per result, impressions, reach, link clicks, CTR, CPC, CPM, leads,
  purchases or purchase value. Point at a bar to see its day and value.
- Then delivery, link clicks, conversions, video and, on ads, Meta's rankings. Groups with nothing in them are left
  out.
- **Day by day** lists the same days as a table.

**✎ Edit settings** goes to Edit mode on the same item.

## What the numbers are

They are Meta's own numbers, as Ads Manager shows them.

- **Results** and **cost per result** are Ads Manager's: the event each ad set optimizes for, counted with its
  attribution setting. When the result is reach, the cost is per 1,000 people. A cost with nothing to divide by
  (money spent, no results) shows "—" and sorts as the most expensive.
- **Purchases** are Meta's `purchase` count only. Meta also reports the same sales as "omni" and pixel purchases;
  those are never added to it. Purchase value and ROAS come from the same purchases. They are the purchases Meta
  attributes to the ads, not your checkout's own sales.
- **Leads** are Meta's count of leads, from its forms and from your website together.
- **Amount spent** is without taxes, as in Ads Manager.

## How they are read

Opening the mode reads the level you see and the account's total. While the account is under half of Meta's API
limit, the other levels come too, so switching to them is instant. From 75% of the limit nothing is read by itself,
because the account's other tools count too and at 100% Meta locks them all out for a while. The line above the
rows then says **Paused at 80% of Meta's API limit**, and **⟳** reads anyway.

- A period that includes today is read again after 15 minutes.
- A period that ended yesterday is read again after an hour, for late conversions.
- Older periods stay as they were read.
- A preset read on another day covers other days now, so it is read again.
- Moving through the rows with the arrow keys reads the day by day of the row you stop at only.

The numbers are kept on your computer, so a period read once shows offline with its "as of" time. See
[Settings and data folder](/reference/settings-and-data/#data-folder).

From the command line, `mae stats` prints the same numbers. See [Command line](/reference/command-line/).
