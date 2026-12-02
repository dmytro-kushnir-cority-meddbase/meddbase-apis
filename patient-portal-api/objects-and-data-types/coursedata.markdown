---
layout: page
title: CourseData
nav_order: 93
parent: Objects and data types
---

# CourseData

A course as the chamber sells it, with its credit allowances. It has all the properties of [CourseOverviewData](../objects-and-data-types/courseoverviewdata) and the properties `Term` and `CreditAllowances`.

## Properties

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| Key | string | Key of the course. Use it in the `course` parameter of [GetCourse](../courses/getcourse) and [Purchase](../courses/purchase). |
| Code | string | Code of the course. |
| Name | string | Name of the course. |
| CurrencyCode | string | Three-letter currency code (e.g. "GBP", "EUR", "USD", etc.) |
| CurrencySymbol | string | Symbol for the currency. |
| NetPrice | decimal | Net price of the course. `NetPrice`, `Tax` and `GrossPrice` are what the patient pays (see [GetCourses](../courses/getcourses)). When `site` is present in the request, they are the site's own price, or the "Any site" price if the site has no price of its own. Otherwise they are the "Any site" price, or the lowest site price if the course has no "Any site" price. |
| Tax | decimal | Tax on the course. |
| GrossPrice | decimal | Gross price of the course. |
| PublicNotes | string | Notes about the course for the patient. |
| Expiration | [PeriodData](../objects-and-data-types/perioddata) | How long a patient course is valid after its start date. |
| Sites | [CourseSiteData](../objects-and-data-types/coursesitedata)[] | Every price of the course: the "Any site" price first, if there is one, then one row for each site that has its own price. The list does not depend on the `site` parameter. A course can be bought only at one of these prices. See [Purchase](../courses/purchase). |
| Term | [ActivePeriod](../objects-and-data-types/activeperiod) | The first and the last day of the course, if it starts on the `start-date` of the request (default today). |
| CreditAllowances | [CreditAllowanceData](../objects-and-data-types/creditallowancedata)[] | The credits that the course gives. |

## JSON Example

```json
{
    "Key": "c31a0f7e2b94d5581e6f70a3b2c49d10",
    "Code": "EHP",
    "Name": "Executive Health Programme",
    "CurrencyCode": "GBP",
    "CurrencySymbol": "£",
    "NetPrice": 1250.0,
    "Tax": 250.0,
    "GrossPrice": 1500.0,
    "PublicNotes": "Annual health programme.",
    "Expiration": {
        "Years": 1,
        "Months": 0,
        "Days": 0
    },
    "Sites": [
        {
            "AnySite": true,
            "NetPrice": 1250.0,
            "Tax": 250.0,
            "GrossPrice": 1500.0
        },
        {
            "AnySite": false,
            "Site": {
                "Key": 7,
                "Name": "Leeds",
                "Address": {
                    "Address1": "1 Park Row",
                    "Address2": "",
                    "Address3": "",
                    "City": "Leeds",
                    "County": "",
                    "PostCode": "LS1 5AB",
                    "Country": "United Kingdom"
                }
            },
            "NetPrice": 1400.0,
            "Tax": 280.0,
            "GrossPrice": 1680.0
        }
    ],
    "Term": {
        "FirstIncludedDay": "2026-07-01",
        "LastIncludedDay": "2027-06-30"
    },
    "CreditAllowances": [
        {
            "Type": "Fixed",
            "ActivePeriod": {
                "FirstIncludedDay": "2026-07-01",
                "LastIncludedDay": "2027-06-30"
            },
            "Bookable": {},
            "Services": [
                {
                    "ServiceKey": 501,
                    "ServiceName": "Physiotherapy",
                    "Credits": 6,
                    "PublicNotes": "",
                    "ServiceType": {
                        "Code": "A",
                        "Name": "Appointment"
                    }
                }
            ]
        }
    ]
}
```
