# 🏥 OrthoNow \| GTM Event Tracking Schema

> **Task 01 — Developer Position 1 Assignment**  
> A complete measurement plan for OrthoNow covering the 3-step
> appointment funnel, high-intent contact actions, patient-guide leads,
> clinic-page interest, and blog engagement.

------------------------------------------------------------------------

## 1. Objective

OrthoNow currently has GA4 configured mainly for pageviews, with no GTM
implementation and no complete interaction tracking. The purpose of this
schema is to provide the performance marketing team with reliable
visibility into:

- appointment-funnel progression and drop-off;
- confirmed appointment bookings;
- phone and WhatsApp intent;
- Patient Guide lead generation and download completion;
- interest in individual clinic locations; and
- meaningful blog engagement.

### Tracking Flow

``` text
User Interaction
      ↓
Frontend dataLayer push or GTM browser trigger
      ↓
Google Tag Manager
      ↓
GA4 Event + Parameters
      ↓
GA4 Reports / Explorations / Audiences
      ↓
Google Ads Conversion Import (selected business outcome)
```

> **Privacy note:** Raw patient names and phone numbers are operational
> data and must not be sent to GA4. They may be handled by the booking
> or CRM system separately.

------------------------------------------------------------------------

## 2. Complete GTM Event Schema

| Event Name                     | Trigger Type                                                                                        | Key Parameters                                                 | GA4 Report / Audience                                            |
|--------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------|------------------------------------------------------------------|
| `booking_step_complete`        | GTM Custom Event trigger listening for frontend `dataLayer` pushes after each valid step completion | `step_number`, `step_name`, `clinic_location`, `specialty`     | Explore → Funnel Exploration; booking-funnel abandoner audiences |
| `booking_completed`            | GTM Custom Event trigger after successful booking confirmation                                      | `booking_id`, `clinic_location`, `specialty`, `preferred_date` | Key events / Conversions reporting; confirmed-booking audience   |
| `call_now_clicked`             | GTM Just Links trigger where Click URL starts with `tel:`                                           | `page_type`, `button_location`, `clinic_location`              | Engagement → Events; high-intent caller audience                 |
| `whatsapp_clicked`             | GTM Just Links trigger where Click URL contains `wa.me`                                             | `page_type`, `page_path`, `clinic_location`                    | Engagement → Events; WhatsApp-engaged audience                   |
| `patient_guide_form_submitted` | GTM Custom Event trigger fired only after successful gated-form validation/submission               | `guide_name`, `page_path`, `lead_source`                       | Engagement → Events; Patient Guide lead audience                 |
| `patient_guide_downloaded`     | GTM Just Links trigger for the PDF URL, or Custom Event after download is unlocked                  | `guide_name`, `file_url`, `page_path`                          | Engagement → Events; Patient Guide downloader audience           |
| `clinic_page_view`             | GTM Page View trigger matching the 9 clinic-location page paths                                     | `clinic_location`, `city`, `page_path`                         | Engagement → Pages and screens; clinic-interest audiences        |
| `blog_scroll_depth`            | GTM Scroll Depth trigger at 50%, 75%, and 90%, limited to blog article pages                        | `article_title`, `article_category`, `scroll_percent`          | Engagement → Events; highly engaged blog-reader audience         |

------------------------------------------------------------------------

## 3. Three-Step Booking Funnel Tracking

The appointment form is a custom multi-step form:

1.  Select clinic location and specialty.
2.  Enter name, phone number, and preferred date.
3.  Confirm the booking.

GTM cannot reliably infer completion of internal form steps by itself.
The **frontend developer must add custom `dataLayer.push()` calls** at
the exact points where each step is successfully completed.

GTM then listens for the custom event and forwards the event and
permitted parameters to GA4.

### Step 1 — Location and Specialty Selected

**When it fires:** After the user selects both clinic location and
specialty, validation succeeds, and the user successfully proceeds to
Step 2.

**GTM trigger:** Custom Event trigger with Event Name equal to
`booking_step_complete`.

``` json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Orthopaedics"
}
```

### Step 2 — Patient Details Completed

**When it fires:** After name, phone number, and preferred date pass
validation and the user successfully proceeds to Step 3.

**GTM trigger:** Custom Event trigger with Event Name equal to
`booking_step_complete`.

``` json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_completed",
  "clinic_location": "Indiranagar",
  "specialty": "Orthopaedics",
  "preferred_date": "2026-07-15"
}
```

> The frontend uses name and phone number for the operational booking
> flow, but these PII fields are intentionally excluded from the GA4
> event payload.

### Step 3 — Booking Confirmed

**When it fires:** Only after the booking system confirms that the
appointment was successfully created.

**GTM trigger:** Custom Event trigger with Event Name equal to
`booking_step_complete`.

``` json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar",
  "specialty": "Orthopaedics",
  "booking_id": "BK102345"
}
```

After successful confirmation, I would also expose a dedicated final
business-outcome event:

``` json
{
  "event": "booking_completed",
  "booking_id": "BK102345",
  "clinic_location": "Indiranagar",
  "specialty": "Orthopaedics",
  "preferred_date": "2026-07-15"
}
```

**GTM trigger for final outcome:** Custom Event trigger with Event Name
equal to `booking_completed`.

> In production, the frontend implementation would use dynamic values
> from the application state rather than the sample values shown above.

------------------------------------------------------------------------

## 4. GTM Configuration for the Booking Funnel

### Custom Event Trigger

Create one GTM Custom Event trigger:

``` text
Trigger Type: Custom Event
Event Name: booking_step_complete
This trigger fires on: All Custom Events
```

Create Data Layer Variables for:

``` text
step_number
step_name
clinic_location
specialty
preferred_date
booking_id
```

The GA4 Event tag sends:

``` text
Event Name: {{Event}}
```

with the relevant event parameters mapped from the Data Layer Variables.

A second Custom Event trigger listens for:

``` text
booking_completed
```

and sends the final booking event to GA4.

------------------------------------------------------------------------

## 5. Funnel Drop-Off in GA4 Funnel Exploration

In **GA4 → Explore → Funnel Exploration**, I would create a **closed
funnel** with the following steps:

| Funnel Step | Event Condition                                            | Meaning                         |
|-------------|------------------------------------------------------------|---------------------------------|
| Step 1      | `event_name = booking_step_complete` AND `step_number = 1` | Location and specialty selected |
| Step 2      | `event_name = booking_step_complete` AND `step_number = 2` | Patient details completed       |
| Step 3      | `event_name = booking_step_complete` AND `step_number = 3` | Booking confirmed               |

This setup shows:

- users who completed each step;
- completion rate between consecutive steps;
- abandonment count and abandonment rate after each step; and
- the exact stage with the largest drop-off.

Useful breakdowns include:

- `clinic_location`;
- `specialty`;
- device category;
- source / medium; and
- campaign.

For example, if 1,000 users complete Step 1, 650 complete Step 2, and
400 confirm Step 3, the funnel shows:

``` text
Step 1 → Step 2 drop-off: 350 users (35%)
Step 2 → Step 3 drop-off: 250 users (38.5%)
Overall completion:       400 users (40%)
```

This allows the marketing and CRO teams to identify the highest-friction
step and investigate performance by clinic, specialty, device, or
acquisition source.

------------------------------------------------------------------------

## 6. Google Ads Conversion Action

### Primary conversion: `booking_completed`

I would import **`booking_completed`** from GA4 into Google Ads as the
primary conversion action.

### Why this event?

A confirmed booking is the strongest measurable business outcome in the
schema. Other events such as:

- `call_now_clicked`;
- `whatsapp_clicked`;
- `patient_guide_downloaded`; and
- `booking_step_complete`

show intent or engagement, but they do not confirm that an appointment
was successfully booked.

Optimising Google Ads toward `booking_completed` aligns bidding with
OrthoNow's actual campaign objective: **confirmed consultation
bookings**.

The other events remain valuable as secondary measurement signals and
for audience creation, but they should not replace the confirmed booking
as the primary optimisation goal.

------------------------------------------------------------------------

## 7. Frontend Developer vs GTM Responsibility

| Responsibility                                                         | Owner                      |
|------------------------------------------------------------------------|----------------------------|
| Detect successful completion of each internal booking step             | Frontend Developer         |
| Execute `dataLayer.push()` after successful validation and progression | Frontend Developer         |
| Create Custom Event triggers                                           | GTM Implementer            |
| Create Data Layer Variables                                            | GTM Implementer            |
| Configure GA4 Event tags and parameter mapping                         | GTM Implementer            |
| Build Funnel Exploration and audiences                                 | Analytics Team             |
| Import `booking_completed` into Google Ads                             | Performance Marketing Team |

### How I Would Brief the Developer for Step 2

I would ask the frontend developer to place the `dataLayer.push()` call
inside the success path that runs **after**:

1.  name validation passes;
2.  phone-number validation passes;
3.  preferred-date validation passes; and
4.  the form successfully changes from Step 2 to Step 3.

The event must **not** fire on field focus, typing, validation error, or
a raw Next-button click before validation succeeds. This ensures that
GA4 records real funnel progression rather than attempted progression.

------------------------------------------------------------------------

## 8. Task 1 vs Task 2 Scope

Task 1 defines analytics for OrthoNow's **existing website and its
specified 3-step appointment booking form**.

Task 2 is a separate CRO landing-page implementation with a shorter
consultation form. Its `consultation_form_submitted` event is used for
the live landing-page demonstration and does not replace the 3-step
website booking funnel defined in this schema.

Keeping the two scopes separate avoids changing the required Task 1
funnel simply to match the Task 2 landing-page form.

------------------------------------------------------------------------

## 9. Summary

This schema gives OrthoNow measurement coverage across the complete user
journey:

``` text
Clinic / Content Interest
          ↓
High-Intent Contact Actions
          ↓
Booking Step 1
          ↓
Booking Step 2
          ↓
Booking Confirmation
          ↓
Google Ads Optimisation
```

The core implementation principle is:

> **The frontend exposes meaningful multi-step form state through custom
> `dataLayer` pushes; GTM listens, maps, and routes those events; GA4
> analyses funnel performance; and Google Ads optimises toward the
> confirmed booking outcome.**
