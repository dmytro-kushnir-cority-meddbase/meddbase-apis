---
layout: page
title: Courses
nav_order: 39
parent: Patient Portal API
---

# Courses

This section provides methods for working with courses.

A course is a pre-paid bundle of service credits. A patient buys a course once. Then the patient uses the credits to book appointments and other services, and does not pay for each one separately.

The word "course" has two meanings in this section:

- A **catalogue course** is a course that the chamber sells. It has a name, a price and a list of credits. [GetCourses](../courses/getcourses) and [GetCourse](../courses/getcourse) return catalogue courses.
- A **patient course** is one purchase of a catalogue course by one patient. It has its own dates, status and balances. [Purchase](../courses/purchase) creates a patient course. [GetPatientCourses](../courses/getpatientcourses) and [GetPatientCourse](../courses/getpatientcourse) return patient courses.

A catalogue course and a patient course have different keys. Do not mix them up:

- Use the key of a catalogue course in the `course` parameter.
- Use the key of a patient course in the `patient-course` parameter.

The chamber must have courses enabled. If courses are not enabled, each method in this section returns an error.

## Login

[GetCourses](../courses/getcourses) and [GetCourse](../courses/getcourse) can be called without login. In that case the client must provide the `payer-type` parameter, and it must be a charge-band sign-up code (see [Anonymous Appointment Search](../anonymous-appointment-search/anonymous-appointment-search)).

All other methods in this section need the client to provide the ASP.NET_SessionId key in a cookie (see [Login](../authentication/login)).

Courses are for patients. A manager (a referral portal user) cannot use the methods in this section when logged in. The patient must have the rights to view the patient overview and to book appointments.

## Keys and dates

- The keys of courses and patient courses are opaque strings. Send such a key back to the server exactly as you received it.
- The keys of sites and services are integers.
- A date without a time is a string in the format `yyyy-MM-dd`.
- If an optional field has no value, the server does not send it.

## Sites

A course can be sold for "Any site", at named sites, or both. Each has its own price.

- A course bought for "Any site" can be used at any site.
- A course bought at a named site can be used only at that site. The site is in `Site` of the patient course.

`Sites` of a course lists every price of the course. The "Any site" price is first, if there is one. Then there is one row for each site that has its own price. See [CourseSiteData](../objects-and-data-types/coursesitedata).

[GetCourses](../courses/getcourses), [GetCourse](../courses/getcourse) and [Purchase](../courses/purchase) have the optional `site` parameter. It is the key of a site, as returned in `Sites` of [PayerCoursesData](../objects-and-data-types/payercoursesdata) or in `Site` of [CourseSiteData](../objects-and-data-types/coursesitedata).

- To buy at the price of a named site, send its key in the `site` parameter of [Purchase](../courses/purchase).
- To buy at the "Any site" price, leave `site` out.

## Credit allowances

A course gives credits by rules. The API shows the rules as credit allowances. There are six types of credit allowance. See [CreditAllowanceType](../objects-and-data-types/creditallowancetype).

- A catalogue course shows what the course gives ([CreditAllowanceData](../objects-and-data-types/creditallowancedata)). It has no balances.
- A patient course shows what the patient used and what is left ([CourseAllowanceData](../objects-and-data-types/courseallowancedata)). It can have more allowances than the catalogue course. See [GetPatientCourse](../courses/getpatientcourse).

## Booking under a course

A patient can book an appointment under a patient course. To do this, send the key of the patient course in the `patient-course` parameter of the appointment methods.

- The course decides the payer and the prices. The `payer-type` parameter is not used.
- The patient course must belong to the patient of the booking. This is the patient in the `patient` parameter, or the logged in patient if `patient` is not sent.
- The patient course must be active, and the appointment must be inside the dates of the course.
- A patient course cannot be used together with a referral or a recall.
- If the patient course was bought at a site, [GetProposedAppointments](../appointments/getproposedappointments) and [GetProposedTimeSlots](../appointments/getproposedtimeslots) return only appointments at that site. [BookProposedAppointment](../appointments/bookproposedappointment) and [BookProposedTimeSlot](../appointments/bookproposedtimeslot) book only at that site.
- [GetAppointmentTypes](../appointments/getappointmenttypes), [GetServiceTypes](../appointments/getservicetypes), [GetServices](../appointments/getservices), [GetSites](../appointments/getsites) and [GetClinicians](../appointments/getclinicians) do not limit their results to the site of the patient course.
- The `patient-course` parameter is not available in the anonymous methods.

The methods that accept `patient-course` are [GetAppointmentTypes](../appointments/getappointmenttypes), [GetServiceTypes](../appointments/getservicetypes), [GetServices](../appointments/getservices), [GetSites](../appointments/getsites), [GetClinicians](../appointments/getclinicians), [GetProposedAppointments](../appointments/getproposedappointments), [GetProposedTimeSlots](../appointments/getproposedtimeslots), [BookProposedAppointment](../appointments/bookproposedappointment) and [BookProposedTimeSlot](../appointments/bookproposedtimeslot). The `createReservation` and `confirmReservation` methods of the JavaScript library also send `patient-course`.
