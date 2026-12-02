---
layout: page
title: GetCourse
nav_order: 2
parent: Courses
---

# GetCourse

Returns one course as the chamber sells it, with its credit allowances.

## JavaScript library method

```javascript
patientportal.courses.getCourse({
    course: <course>,
    payerType: <payer-type>,
    startDate: <start-date>,
    site: <site>
});
```

## HTTP Method

| Verb | URL                                               |
|:-----|:--------------------------------------------------|
| GET | `/patientportalapi/courses/course` |

## URL Parameters

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| course | string | The key of the course provided by the API upon [GetCourses](../courses/getcourses). |
| payer-type | string | The payer type that provides the price.<br><br>When the client is logged in, use the key of a payer type from the result of [GetCourses](../courses/getcourses). When the client is not logged in, use a charge-band sign-up code. |
| start-date | [DateTime](../objects-and-data-types/datetime) (optional) | The first day of the course, if the course is bought now. Only the date is used. The date cannot be earlier than today. Default is today. |
| site | int (optional) | The key of a site provided by the API in `Site` of [CourseSiteData](../objects-and-data-types/coursesitedata), or in `Sites` of [PayerCoursesData](../objects-and-data-types/payercoursesdata). The price is the price at this site. |

## Returns

[CourseData](../objects-and-data-types/coursedata)

## Remarks

This method can be used without login. See [Courses](../courses/courses).

An error is returned in these cases:

- The payer type is not valid for the patient (logged in), or is not a valid sign-up code (not logged in).
- The key is not the key of a course.
- The course is not available to buy for the payer type.
- The site does not exist or is not available.
- `site` is present, and the course has no price of its own at that site and no "Any site" price.
- The start date is earlier than today, or the end date of the course cannot be calculated from it.

The price is what the patient pays. See [GetCourses](../courses/getcourses). When `site` is present, the price is the price at that site. This is the site's own price, or the "Any site" price if the site has no price of its own. When `site` is not present, the price is the "Any site" price. If the course has no "Any site" price, it is the lowest price of the sites that sell the course.

`Sites` lists every price of the course, whatever the value of `site`. [Purchase](../courses/purchase) accepts only a site that has its own price. To buy at the "Any site" price, leave `site` out of [Purchase](../courses/purchase).

`Term` is the first and the last day of the course, if the course starts on the start date.

The credit allowances come from the credit rules of the course. A rule is not in the result if it gives no services, has no valid dates or has already ended. A service that is withdrawn is not in the result. The services are sorted by name. `Bookable` of each allowance contains only days of `Term`.

The result is not for a patient, so it has no balances.
