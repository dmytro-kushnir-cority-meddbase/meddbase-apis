---
layout: page
title: PayerCoursesData
nav_order: 103
parent: Objects and data types
---

# PayerCoursesData

The courses that can be bought with one payer type.

## Properties

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| PayerType | [PayerType](../objects-and-data-types/payertype) | The payer type. Use its `Key` in the `payer-type` parameter of [GetCourse](../courses/getcourse) and [Purchase](../courses/purchase). |
| Services | [CourseOverviewData](../objects-and-data-types/courseoverviewdata)[] | The courses that can be bought with this payer type. The prices are what the patient pays with this payer type. See [GetCourses](../courses/getcourses). |
| Sites | [SiteData](../objects-and-data-types/sitedata)[] | The sites that have their own price for at least one of the courses, sorted by name. Use the `Key` of a site in the `site` parameter of [GetCourses](../courses/getcourses) to see the prices at that site. The list does not depend on the `site` parameter. It is empty if the courses are sold only for "Any site". `Locations` of the sites is not sent. |

## JSON Example

```json
{
    "PayerType": {
        "Key": "PA",
        "Name": "Self pay"
    },
    "Services": [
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
    ],
    "Sites": [
        {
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
        }
    ]
}
```
