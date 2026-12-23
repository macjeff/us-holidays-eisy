# US Holidays for eisy

Know how many days are left until every US holiday, right on your eisy. All 21 holidays are listed by name, each with its own days-until count, so a program can say "Days until Halloween is 30 or less" without any calendar setup.

**21 US holidays, each by name:** New Year's Day, Martin Luther King Jr. Day, Valentine's Day, Presidents' Day, St. Patrick's Day, Good Friday, Easter, Mother's Day, Memorial Day, Father's Day, Juneteenth, Independence Day, Labor Day, Columbus Day, Halloween, Veterans Day, Thanksgiving, Black Friday, Christmas Eve, Christmas Day, New Year's Eve.

- See the next holiday by name, the one after it, and today's holiday
- Nothing to set up: no Google account, no typing in dates, no internet
- Dates are worked out on your eisy, so Easter and Thanksgiving are right every year
- Skip the holidays you do not want counted as "next"

![The Holidays node on the eisy](us_holidays_node.png)

## Get it

In eisy-ui open Plugins, add a Store plugin, and pick **US Holidays** (author macjeff). 7-day free trial, then $5.

FULLY COMPATIBLE WITH NEW EISY PLUGINS.

## How it works

US Holidays shows how many days remain until each US holiday, all in a single Holidays node. Dates are computed by rule (fixed dates, nth or last weekday of a month, and the Easter calculation), so no database or internet connection is needed. The node shows the next holiday by name, days until, the one after, today's holiday, and one days-until field per holiday. Each holiday has a fixed number shown by name through an editor list; the optional `skip` setting leaves holidays out of the "next holiday" choice.

## Settings (configuration page)

The plugin makes **one node, Holidays**. It shows the next holiday by name, the days until it, the holiday after that, and today's holiday if there is one. Below those it has one field for each holiday, named for the holiday, showing how many days until it. Dates are worked out by rule (for example Thanksgiving is the fourth Thursday of November, and Easter uses the standard calculation), so there is nothing to update from year to year and no internet is needed.

**Holidays included (and their fixed numbers):** 1 New Year's Day, 2 Martin Luther King Jr. Day, 3 Valentine's Day, 4 Presidents' Day, 5 St. Patrick's Day, 6 Good Friday, 7 Easter, 8 Mother's Day, 9 Memorial Day, 10 Father's Day, 11 Juneteenth, 12 Independence Day, 13 Labor Day, 14 Columbus Day, 15 Halloween, 16 Veterans Day, 17 Thanksgiving, 18 Black Friday, 19 Christmas Eve, 20 Christmas Day, 21 New Year's Eve. These numbers never change, so programs that use them keep working. New holidays are added at the end.

**skip** (optional): holidays you do not want counted as the "next holiday", separated by commas, for example `Valentine's Day, St. Patrick's Day, Black Friday`. They still have their own days-until field. Leave it empty to count them all.

A holiday that falls on a weekend is counted on its real date, not the day it is observed off work. The days count is 0 on the day itself.


## Changelog

### 1.0.0 - 2026-12
- First release.
- One Holidays node: the next holiday by name, days until it, the holiday after, and today's holiday.
- A days-until field for each of 21 US holidays, each named in the node.
- Dates worked out on your eisy by rule (fixed dates, nth or last weekday, Easter), no internet needed.
- Optional skip setting to leave holidays out of the "next holiday" choice.
