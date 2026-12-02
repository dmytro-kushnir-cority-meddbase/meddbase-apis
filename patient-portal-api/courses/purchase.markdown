---
layout: page
title: Purchase
nav_order: 3
parent: Courses
---

# Purchase

Buys a course for the logged in patient. The method creates a patient course and raises an invoice for it.

## JavaScript library method

```javascript
patientportal.courses.purchase({
    course: <course>,
    payerType: <payer-type>,
    startDate: <start-date>,
    site: <site>
});
```

## HTTP Method

| Verb | URL                                               |
|:-----|:--------------------------------------------------|
| POST | `/patientportalapi/courses/purchase` |

## URL Parameters

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| course | string | The key of the course provided by the API upon [GetCourses](../courses/getcourses). |
| payer-type | string | The key of the payer type provided by the API upon [GetCourses](../courses/getcourses). |
| start-date | [DateTime](../objects-and-data-types/datetime) (optional) | The first day of the patient course. Only the date is used. The date cannot be earlier than today. Default is today. |
| site | int (optional) | The key of the site provided by the API in `Site` of [CourseSiteData](../objects-and-data-types/coursesitedata). The course is bought at the price of this site, and can be used only at this site.<br><br>To buy at the "Any site" price, leave this parameter out. |

## Returns

[PurchaseResultData](../objects-and-data-types/purchaseresultdata)

## Remarks

The method does not take a payment. To pay the invoice, use [ProvidePayment](../finance/providepayment) with the key of the invoice.

The payer type must be one that the patient can use. The course must be available to buy for the payer type. If not, an error is returned.

The course is bought at one of the prices in `Sites` of the course:

- When `site` is present, the site must have its own price for the course. If the site has no price of its own, an error is returned.
- When `site` is not present, the course must have an "Any site" price. If only named sites sell the course, an error is returned.
- If the site does not exist or is not available, an error is returned.

The patient course keeps the site. Booking under the patient course is then limited to that site. See [Courses](../courses/courses).

The invoice is raised to the account of the payer. If the payer has no account, the invoice is raised to the account of the patient. `Invoice` of the result is present only when the invoice is on the account of the patient.

The patient course ends after the expiry period of the course, counted from the start date.

The method does not check if the patient already has the same course. Each successful call creates a new patient course and a new invoice.

If the start date is earlier than today, or the purchase cannot be completed, an error is returned, see [Error handling](../error-handling/error-handling).

The parameters go in the URL. The JavaScript library sends an empty JSON object as the request body.
