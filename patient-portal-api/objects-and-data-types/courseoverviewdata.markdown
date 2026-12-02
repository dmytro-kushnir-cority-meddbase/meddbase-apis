---
layout: page
title: CourseOverviewData
nav_order: 94
parent: Objects and data types
---

# CourseOverviewData

A course as the chamber sells it, without the credit allowances.

## Properties

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| Key | string | Key of the course. Use it in the `course` parameter of [GetCourse](../courses/getcourse) and [Purchase](../courses/purchase). |
| Code | string | Code of the course. |
| Name | string | Name of the course. |
| CurrencyCode | string | Three-letter currency code (e.g. "GBP", "EUR", "USD", etc.) |
| CurrencySymbol | string | Symbol for the currency. |
| NetPrice | decimal | Net price of the course. When `site` is present in the request, `NetPrice`, `Tax` and `GrossPrice` are the price at that site. Otherwise they are the "Any site" price, or the lowest site price if the course has no "Any site" price. |
| Tax | decimal | Tax on the course. |
| GrossPrice | decimal | Gross price of the course. |
| PublicNotes | string | Notes about the course for the patient. |
| Expiration | [PeriodData](../objects-and-data-types/perioddata) | How long a patient course is valid after its start date. All the values are 0 if the course does not expire. |
| Sites | [CourseSiteData](../objects-and-data-types/coursesitedata)[] | Every price of the course: the "Any site" price first, if there is one, then one row for each site that has its own price. The list does not depend on the `site` parameter. |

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
    ]
}
```
