---
layout: page
title: GetSites
nav_order: 5
parent: Appointments
---

# GetSites

Gets possible sites for the specific appointment type. A site is a geographically-unique place. Each site may include additional 'locations', which are typically rooms at the site (Room 123, Surgery, etc.), but may also be geographically different places associated with the site (First floor, West wing, Building 3, etc.).

The API will only present you with locations which mean something to a user. So they're unlikely to get a choice about Room 1, 2, 3, etc. but they may get a choice about Site: My Bank, Location: Floor 1, Floor 50, Floor 100, etc.

## JavaScript library method

```javascript
patientportal.appointment.getSites({
    appointmentType: <appointment-type>,
    lat: <lat>,
    long: <long>,
    addressType: <address-type>,
    clinicians: <clinicians>,
    payerType: <payer-type>,
    patient: <patient>,
    referral: <referral>,
    recall: <recall>,
    patientCourse: <patient-course>
});
```

## HTTP Method

| Verb | URL                                               |
|:-----|:--------------------------------------------------|
| POST | `/patientportalapi/appointment/sites` |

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
            <td>lat</td>
            <td rowspan="2">
                <p>decimal (optional)</p>
            </td>
            <td rowspan="2">
                <p>Latitude and Longitude from GPS so server can sort sites by distance.</p>
                <p>
                    Latitudes and Longitudes are defined using numerals that have a precision to 6 decimal places.
                    For example, <code>lat=51.541743&amp;long=-0.13715</code> is a valid value.</p>
            </td>
        </tr>
        <tr>
            <td>long</td>
        </tr>
        <tr>
            <td>address-type</td>
            <td>int (optional)</td>
            <td>
                <p>Parameter specifies how the response should be sorted:</p>
                <ul>
                    <li>1 = Home address</li>
                    <li>2 = Work address</li>
                </ul>
                <p>The server uses this value only if the GPS coordinate is not provided.</p>
            </td>
        </tr>
        <tr>
            <td>payer-type</td>
            <td>string</td>
            <td>Type of the payer provided by the API upon <a href="../appointments/getpayertypes">GetPayerTypes</a>.</td>
        </tr>
        <tr>
            <td>patient</td>
            <td>string (optional)</td>
            <td>
                <p>The key of the patient provided by the API upon section <a href="../patients/patients">Patients</a>.</p>
                <p>Used to book an appointment for a different patient within your company. Default is the logged in
                    patient.</p>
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
                <p>Used to get sites for a booking under a specific course. The sites are not limited to the site where the course was bought. If the course was bought at a site, an appointment under the course can be booked only at that site. The course sets the payer and the prices, so <code>payer-type</code> is not needed. Cannot be used with <code>referral</code>, <code>referral-types</code> or <code>recall</code>. See <a href="../courses/courses">Courses</a>.</p>
            </td>
        </tr>
    </tbody>
</table>

## POST Parameters

| Parameter | Type   | Description                                                 |
|:----------|:-------|:------------------------------------------------------------|
| clinicians | int[] (optional) | Clinicians filter. Array of identifiers provide by the API upon [GetClinicians](../appointments/getclinicians). Null or empty for any clinicians. |
| modules | [AppointmentModuleData](../objects-and-data-types/appointmentmoduledata)[] (optional) | Selection of modules and additional services provided by the API upon [GetAppointmentTypes](../appointments/getappointmenttypes). Available sites will be filtered according to availability of the specified modules. |

## Returns

[SiteData](../objects-and-data-types/sitedata)[]

## Remarks

If no lat/long or addressType is provided the server sorts sites by the patient’s home address.
