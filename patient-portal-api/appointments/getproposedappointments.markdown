---
layout: page
title: GetProposedAppointments
nav_order: 7
parent: Appointments
---

# GetProposedAppointments

Gets proposed appointments according given filters.

## JavaScript library method

```javascript
patientportal.appointment.getProposedAppointments({
    appointmentType: <appointment-type>,
    clinician: <clinician>,
    clinicianSex: <clinician-sex>,
    site: <site>,
    location: <location>,
    fromDate: <from-date>,
    toDate: <to-date>,
    timePreference: <time-preference>,
    timeFrom: <time-from>,
    timeTo: <time-to>,
    modules: <modules>,
    payerType: <payer-type>,
    patient: <patient>,
    referral: <referral>,
    recall: <recall>,
    patientCourse: <patient-course>,
    numberOfResults: <number-of-results>
});
```

## HTTP Method

| Verb | URL                                               |
|:-----|:--------------------------------------------------|
| POST | `/patientportalapi/appointment/proposed` |

## URL Parameters

<table>
    <thead>
        <tr>
            <th style="text-align: left">Parameter</th>
            <th style="text-align: left">Type</th>
            <th style="text-align: left">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>appointment-type</td>
            <td>string</td>
            <td>Type of the appointment provided by the API upon <a href="../appointments/getappointmenttypes">GetAppointmentTypes</a>.</td>
        </tr>
        <tr>
            <td>clinician</td>
            <td>int (optional)</td>
            <td>Clinician filter. Identifier provide by the API upon <a href="../appointments/getclinicians">GetClinicians</a>. Allow 0 for any clinician.</td>
        </tr>
        <tr>
            <td>clinician-sex</td>
            <td>int (optional)</td>
            <td>
                <p>Clinician’s gender filter:</p>
                <ul>
                    <li>0 = any sex</li>
                    <li>1 = male</li>
                    <li>2 = female</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>site</td>
            <td>int (optional)</td>
            <td>Site filter. Identifier provide by the API upon <a href="../appointments/getsites">GetSites</a>. Allow 0 for any site.</td>
        </tr>
        <tr>
            <td>location</td>
            <td>int (optional)</td>
            <td>Location filter. Identifier provide by the API upon <a href="../appointments/getsites">GetSites</a>. Allow 0 for any location.</td>
        </tr>
        <tr>
            <td>from-date</td>
            <td><a href="../objects-and-data-types/localdatetime">LocalDateTime</a> (optional)</td>
            <td>
                <p>Filters appointments on or after provided date/time (inclusive).</p>
                <p>
                    The parameter is a local date/time on a site. If you search across multiple sites in different time
                    zones the search looks for the local date/time at each site.
                </p>
            </td>
        </tr>
        <tr>
            <td>to-date</td>
            <td><a href="../objects-and-data-types/localdatetime">LocalDateTime</a> (optional)</td>
            <td>
                <p>
                    The end date/time for the search (exclusive). If not provided the API is looking for days/months into
                    the future to satisfy the requested number-of-results. This may take some time. If you need to get
                    slots for a specific day only it is recommended to provide to-date to make the request quick.
                </p>
            </td>
        </tr>
        <tr>
            <td>time-preference</td>
            <td>int (optional)</td>
            <td>
                <p>Preferred time filter:</p>
                <ul>
                    <li>0 = any time</li>
                    <li>1 = Morning 00:00 – 12:00</li>
                    <li>2 = Afternoon 12:00 – 00:00</li>
                </ul>
                <p>Note this parameter is ignored if any from time-from or time-to are provided.</p>
            </td>
        </tr>
        <tr>
            <td>time-from</td>
            <td>string “HH:ss” (optional)</td>
            <td>Time filter for the appointment start time. E.g 09:30.</td>
        </tr>
        <tr>
            <td>time-to</td>
            <td>string “HH:ss” (optional)</td>
            <td>Time filter for the appointment finish time. E.g 11:00.</td>
        </tr>
        <tr>
            <td>payer-type</td>
            <td>string (optional)</td>
            <td>Type of the payer provided by the API upon <a href="../appointments/getpayertypes">GetPayerTypes</a>.</td>
        </tr>
        <tr>
            <td>patient</td>
            <td>string (optional)</td>
            <td>
                <p>The key of the patient provided by the API upon section <a href="../patients/patients">Patients</a>.</p>
                <p>Used to book an appointment for a different patient within your company. Default is the logged in patient.</p>
            </td>
        </tr>
        <tr>
            <td>referral</td>
            <td>string (optional)</td>
            <td>
                <p>The key of the referral provided by the API upon <a href="../referrals/getreferrals">GetReferrals</a>.</p>
                <p>Used to book an appointment for a specific referral.</p>
            </td>
        </tr>
        <tr>
            <td>recall</td>
            <td>string (optional)</td>
            <td>
                <p>The key of the recall provided by the API upon method <a href="../recalls/getrecalls">GetRecalls</a>.</p>
                <p>Used to book an appointment for a specific recall.</p>
            </td>
        </tr>
        <tr>
            <td>patient-course</td>
            <td>string (optional)</td>
            <td>
                <p>The key of the patient course provided by the API upon <a href="../courses/getpatientcourses">GetPatientCourses</a>.</p>
                <p>Used to get proposed appointments that can be booked under a specific course. The course sets the payer and the prices, so <code>payer-type</code> is not used. If the course was bought at a site, only appointments at that site are returned. Cannot be used with <code>referral</code>, <code>referral-types</code> or <code>recall</code>. See <a href="../courses/courses">Courses</a>.</p>
            </td>
        </tr>
        <tr>
            <td>number-of-results</td>
            <td>int (optional)</td>
            <td>Required number of proposed slots. Value must be in a range 1 – 100.</td>
        </tr>
    </tbody>
</table>

## POST Parameters

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| modules | [AppointmentModuleData](../objects-and-data-types/appointmentmoduledata)[] (optional) | Selection of modules and additional services provided by the API upon [GetAppointmentTypes](../appointments/getappointmenttypes). |
| services | [ServiceData](../objects-and-data-types/servicedata)[] (optional) | Selection of services provided by [GetServices](../appointments/getservices) |

## Returns

[AppointmentData](../objects-and-data-types/appointmentdata)[]

## Remarks

The server sorts the result by day and time of the appointment (the soonest appointment first).
