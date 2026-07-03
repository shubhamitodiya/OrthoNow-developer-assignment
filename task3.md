# 🔗 OrthoNow \| CRM Integration Design

> **Task 03 — Written Architecture Proposal**  
> Proposed integration for HubSpot CRM, Karix WhatsApp confirmation, and
> Google Ads conversion tracking.

------------------------------------------------------------------------

## 1. End-to-End Architecture

When a patient submits the landing-page form, the frontend would
validate **Name, Phone, and Clinic Preference** and send the payload
over HTTPS to a backend API. At the same time, the successful submit
handler would push `consultation_form_submitted` to the `dataLayer`. GTM
would listen for that custom event and send the conversion to GA4 /
Google Ads so the campaign can optimise toward successful consultation
enquiries.

For CRM integration, I would use a **direct HubSpot CRM API call from
the backend**, rather than a native embed, Zapier, or Make. A direct API
provides explicit control over phone normalisation, duplicate handling,
retries, logging, and error responses, while keeping credentials out of
the browser.

The backend would first persist the enquiry, then process the CRM and
messaging actions independently. It would search HubSpot by the
**normalised phone number** before creating or updating a contact. The
record would contain Name, Phone, Clinic Preference, Source =
`Google Ads - Consultation Landing Page`, and Lead Status =
`New Enquiry`.

The Karix WhatsApp API call should not wait for HubSpot to finish. After
the lead is safely accepted, a background job would send the
confirmation message through Karix, allowing the two-minute SLA to be
met even if HubSpot is temporarily slow.

------------------------------------------------------------------------

## 2. Biggest Failure Point & Fallback

The biggest data-quality risk is **incorrect phone-based
deduplication**. HubSpot's standard automatic deduplication is primarily
email-based, while this flow has no email. Blindly updating the first
phone match could overwrite one patient with another—for example, a
parent and child sharing a mobile number.

I would normalise phone numbers before lookup. If phone and name match,
update the existing contact. If the phone matches but the name differs,
do not overwrite automatically; create a separate contact or route the
case to a manual-review queue according to OrthoNow's agreed CRM policy.
Persisting the original enquiry also provides a recovery path if HubSpot
is unavailable.

------------------------------------------------------------------------

## 3. WhatsApp SLA Monitoring

The SLA could be broken by backend errors, queue backlog, network
failures, Karix downtime, rate limits, or rejected message templates. I
would record `form_received_at`, `karix_requested_at`, and
delivery-status callback timestamps, monitor end-to-end latency and
failure rate, retry transient failures with bounded exponential backoff,
and alert the operations team when a message is not accepted or
delivered within two minutes.
