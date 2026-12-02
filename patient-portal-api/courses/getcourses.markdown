---
layout: page
title: GetCourses
nav_order: 1
parent: Courses
---

# GetCourses

Returns the courses that the patient can buy online, grouped by payer type.

## JavaScript library method

```javascript
patientportal.courses.getCourses({
    payerType: <payer-type>,
    site: <site>
});
```

## HTTP Method

| Verb | URL                                               |
|:-----|:--------------------------------------------------|
| GET | `/patientportalapi/courses/courses` |

## URL Parameters

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| payer-type | string (optional) | The sign-up code of a charge band, that will provide the prices.<br><br>The client must provide this parameter when it is not logged in. The server ignores it when the client is logged in. |
| site | int (optional) | The key of a site provided by the API in `Sites` of [PayerCoursesData](../objects-and-data-types/payercoursesdata). The prices are the prices at this site. |

## Returns

[PayerCoursesData](../objects-and-data-types/payercoursesdata)[]

## Remarks

This method can be used without login. See [Courses](../courses/courses).

When the client is logged in:

- The result has one group for each payer type that the patient can use to book. A payer type that has no courses is not in the result.
- The prices are the prices of the charge band of the payer type. If a course is VAT exempt, `Tax` is 0 and `GrossPrice` is equal to `NetPrice`.

When the client is not logged in:

- The `payer-type` parameter must be a valid sign-up code. If it is missing or not valid, an error is returned.
- The result has one group. `Key` and `Name` of its [PayerType](../objects-and-data-types/payertype) are both the sign-up code. If the sign-up code has no courses, the result is empty.
- The prices do not depend on the patient, so the sex and the age of the patient are not used.

The prices are what the patient pays. If the payer type is the patient (`PA`), this is the full price of the course. For any other payer type, this is the part of the price that the patient pays (the excess). The prices in `Sites` follow the same rule.

A course is in the result if it can be bought online for "Any site" or at one or more sites.

When `site` is present:

- The price of a course is the price at that site. This is the site's own price, or the "Any site" price if the site has no price of its own.
- A course that has neither price is not in the result. A payer type that then has no courses is not in the result.
- If the site does not exist or is not available, an error is returned.

When `site` is not present, the price of a course is the "Any site" price. If the course has no "Any site" price, it is the lowest price of the sites that sell the course.

`Sites` of each course lists every price of the course, whatever the value of `site`. Use it to show the price at each site, and to choose the `site` for [Purchase](../courses/purchase).

The result does not contain the credit allowances of the courses. Use [GetCourse](../courses/getcourse) to get them.

Use `Key` of a course in the `course` parameter of [GetCourse](../courses/getcourse) and [Purchase](../courses/purchase).
