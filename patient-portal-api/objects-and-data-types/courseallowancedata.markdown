---
layout: page
title: CourseAllowanceData
nav_order: 92
parent: Objects and data types
---

# CourseAllowanceData

A credit allowance of a patient course, with the balances of the patient. It is used in [PatientCourseData](../objects-and-data-types/patientcoursedata). For a course that is not bought yet, see [CreditAllowanceData](../objects-and-data-types/creditallowancedata).

## Properties

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| Type | [CreditAllowanceType](../objects-and-data-types/creditallowancetype) | The type of the allowance. It defines which of the optional fields are present. |
| PoolCredits | int (optional) | The number of credits in the shared pool. It is present for the types `FixedGroup` and `RenewalGroup`. |
| RenewalPeriod | [RenewalPeriod](../objects-and-data-types/renewalperiod) (optional) | How the credits renew. It is present for the types `Renewal` and `RenewalGroup`. |
| MinimumInterval | [PeriodData](../objects-and-data-types/perioddata) (optional) | The minimum time between two uses. It is present for the types `Interval` and `IntervalGroup`. |
| ActivePeriod | [ActivePeriod](../objects-and-data-types/activeperiod) | The days in which the allowance can be used. |
| Bookable | [BookableDaysData](../objects-and-data-types/bookabledaysdata) (optional) | The days in which a new booking can use the allowance, from today. It is not present if `Status` of the patient course is not `Active`, or if `NextAvailableOn` is not present. |
| Balance | [CreditBalance](../objects-and-data-types/creditbalance) (optional) | The credits of the patient. It is present when the credits do not renew. |
| Period | [PeriodBalance](../objects-and-data-types/periodbalance) (optional) | The credits of the patient in the current renewal period. It is present when the credits renew. |
| NextPeriod | [NextPeriodData](../objects-and-data-types/nextperioddata) (optional) | The next renewal period that has credits. It is present for the types `Renewal` and `RenewalGroup` when nothing is left in the current period and a later period has credits. |
| NextAvailableOn | string (optional) | The first day on which a new booking can use the allowance, in the format `yyyy-MM-dd`. It is not present when nothing is left to book. |
| FullyBooked | bool | True if nothing more can be booked and a future booking uses the allowance. It is true only when `Status` of the patient course is `Active` and `NextAvailableOn` is not present. The active period must also not have ended, and at least one future booking must use the allowance. It is always false for the types `Interval` and `IntervalGroup`. |
| Services | [CreditServiceData](../objects-and-data-types/creditservicedata)[] | The services that the allowance covers. For the types `Fixed`, `Renewal` and `Interval` this is one service. For the group types this is every service of the group. |

## Remarks

Exactly one of `Balance` and `Period` is present.

After the active period of the allowance ends, the balances do not show the credits that were spent.

## JSON Example

```json
{
    "Type": "Renewal",
    "RenewalPeriod": {
        "Years": 0,
        "Months": 3,
        "Days": 0,
        "MaximumNumberOfPeriods": 4,
        "PerPatientStartDate": true
    },
    "ActivePeriod": {
        "FirstIncludedDay": "2026-07-01",
        "LastIncludedDay": "2027-06-30"
    },
    "Bookable": {},
    "Period": {
        "TotalOffered": 1,
        "Used": 0,
        "Booked": 0,
        "Remaining": 1,
        "RenewsOn": "2026-10-01"
    },
    "NextAvailableOn": "2026-09-30",
    "FullyBooked": false,
    "Services": [
        {
            "ServiceKey": 501,
            "ServiceName": "Physiotherapy",
            "Credits": 1,
            "PublicNotes": "",
            "ServiceType": {
                "Code": "A",
                "Name": "Appointment"
            },
            "AppointmentType": {
                "Key": "PHYS",
                "Name": "Physiotherapy session"
            }
        }
    ]
}
```
