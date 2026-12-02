---
layout: page
title: BookableDaysData
nav_order: 108
parent: Objects and data types
---

# BookableDaysData

The days in which a credit allowance can be booked. It is used in [CreditAllowanceData](../objects-and-data-types/creditallowancedata) and [CourseAllowanceData](../objects-and-data-types/courseallowancedata). If the allowance cannot be booked, the allowance has no `Bookable`.

## Properties

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| From | string (optional) | The first day on which the allowance can be booked, in the format `yyyy-MM-dd`. It is not present if the allowance can be booked from the first day of the course (a course that is not bought yet) or from today (a patient course). |
| Until | string (optional) | The last day on which the allowance can be booked, in the format `yyyy-MM-dd`. It is not present if the allowance can be booked until the last day of the course. |

## Remarks

An empty object means that the allowance can be booked on every day of the course.

## JSON Example

```json
{
    "From": "2026-10-01",
    "Until": "2027-03-31"
}
```
