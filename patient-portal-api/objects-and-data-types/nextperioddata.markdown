---
layout: page
title: NextPeriodData
nav_order: 110
parent: Objects and data types
---

# NextPeriodData

The next renewal period of a credit allowance that has credits. It is used in [CourseAllowanceData](../objects-and-data-types/courseallowancedata).

## Properties

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| FirstIncludedDay | string | The first day of the period, in the format `yyyy-MM-dd`. |
| LastIncludedDay | string | The last day of the period, in the format `yyyy-MM-dd`. |
| TotalOffered | int | The number of credits offered in the period. |
| Remaining | int | The number of credits left in the period. |

## JSON Example

```json
{
    "FirstIncludedDay": "2026-11-23",
    "LastIncludedDay": "2026-11-29",
    "TotalOffered": 1,
    "Remaining": 1
}
```
