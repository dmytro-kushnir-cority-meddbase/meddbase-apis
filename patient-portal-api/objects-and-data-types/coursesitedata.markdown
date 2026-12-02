---
layout: page
title: CourseSiteData
nav_order: 109
parent: Objects and data types
---

# CourseSiteData

One price of a course: the "Any site" price, or the price at one site. It is used in `Sites` of [CourseOverviewData](../objects-and-data-types/courseoverviewdata) and [CourseData](../objects-and-data-types/coursedata).

## Properties

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| AnySite | bool | True for the "Any site" price. A course bought at this price can be used at any site. To buy at this price, leave `site` out of [Purchase](../courses/purchase). |
| Site | [SiteData](../objects-and-data-types/sitedata) (optional) | The site that sells the course at this price. Use its `Key` in the `site` parameter of [Purchase](../courses/purchase). It is not present if `AnySite` is true. `Locations` of the site is not sent. |
| NetPrice | decimal | Net price of the course at this site. |
| Tax | decimal | Tax on the course at this site. If the course is VAT exempt, `Tax` is 0. |
| GrossPrice | decimal | Gross price of the course at this site. |

## JSON Example

```json
[
    {
        "AnySite": true,
        "NetPrice": 400.0,
        "Tax": 80.0,
        "GrossPrice": 480.0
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
        "NetPrice": 520.0,
        "Tax": 104.0,
        "GrossPrice": 624.0
    }
]
```
