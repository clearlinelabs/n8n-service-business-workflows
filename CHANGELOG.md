# Changelog

## Website Lead → Instant AI Reply + CRM v2.1 (2026-12-01)

- **Every automatic reply says it was written automatically and that a person will call.** New Config field `replyFooter`, default: "This first reply was written automatically. A person from our team will call you." It is added at the end of every email the workflow sends to a lead: the AI reply, the safe short reply used when the AI is down or its reply is blocked, and the fixed gas / emergency / complaint messages. Change the wording in Config (for example, to your language), or leave it empty to turn it off. It is added after the output checker, so the checker and the 20-lead results are unchanged.
- Why: people told us the line they care about after "don't lie" is "don't pretend to be a person". The footer is also a promise: call every lead.

Upgrade from v2: add `"replyFooter": "This first reply was written automatically. A person from our team will call you."` to your **Config** and replace the **Guard** node's code from the new file (or import the new `lead-instant-reply.json` and copy your Config values over). The Leads sheet is unchanged.

## Website Lead → Instant AI Reply + CRM v2 (2026-11-30) — now free

Tested against 20 tricky leads ([tests/lead-gauntlet.json](tests/lead-gauntlet.json)). v1 (paid library only) broke on 11 of them (its AI cases were run with v1's prompt on Gemini, since its OpenAI model is being retired). v2 handled all 20 on our bench; no checker is perfect, so keep reading your alerts. v2 fixes:

- **The AI step moves to Google Gemini** (default `gemini-3.5-flash-lite`, set in Config `model`). v1 called OpenAI's `gpt-4o-mini`, which OpenAI lists for shutdown on 2027-01-14; after that every v1 run would stop at the AI step.
- **If the AI fails, the lead still gets an answer.** The AI step no longer ends the run on an error: the lead gets a short "we got your request, we'll call you" reply, the owner alert says AI DOWN, and the lead is logged.
- **Phone-only leads are no longer dropped.** v1 ignored any lead without an email (no reply, no alert, no log). v2 logs it and emails you "CALL THIS LEAD".
- **Field mapping fixed.** v1 took the first field containing "mail" as the email, so a "Mailing address" field above "Email" broke the run, and a "Company name" field became the person's name. v2 matches exact field names first and requires an "@".
- **Rules in a system instruction, the lead's text marked as data.** The AI may not state prices, ranges, discounts, refunds, warranty terms or visit times, and may only state the facts you put in Config (`facts`, `pricePolicy`, `discounts`, `services`, `notServices`, `serviceArea`). It answers in the lead's language.
- **Output checker.** Every AI reply is checked by code for prices, %/discounts/refunds/"free", visit-time promises, warranty terms, links and unsafe gas advice; a flagged reply is replaced by the safe short reply and the original goes to you in the alert.
- **Fixed messages, no AI, for risky leads:** gas / carbon monoxide (leave, call the gas utility or 911 from outside), emergencies (your `onCallLine`), complaints/refund requests (the owner will call).
- **Spam and links:** link + marketing pitches and honeypot fields get no reply and are logged as Spam; any other message with a link gets no automatic email (you review it).
- **Duplicates:** the same email + message within `dedupeMinutes` (10) gets one reply.
- **Log first:** the Leads row is written before any email is sent; a failed reply email is flagged REPLY FAILED in your alert.

Upgrade: import the new `lead-instant-reply.json`, add a *Google Gemini(PaLM) Api* credential (key from aistudio.google.com) on **AI writes reply**, copy your values into the new **Config** (fill `services`, `serviceArea`, `facts`, `onCallLine`), connect Sheets/Gmail, deactivate v1, activate v2. The Leads sheet columns are unchanged.

## Missed Call Text-Back v3 (2026-11-24)

Tested against 15 real-world call cases; fixed forwarded-call status, voicemail answer, blocked caller ID, open vs quiet hours; optional emergency line.

- **Forwarded calls now work.** When your Twilio number forwards to your cell with `<Dial>`, Twilio reports the forwarded leg in `DialCallStatus` (while `CallStatus` is `in-progress`). v2 read `CallStatus` first, so these calls were never texted or logged. v3 reads `DialCallStatus` first and falls back to `CallStatus`.
- **Voicemail counts as missed.** If your cell's voicemail picks up a forwarded call (`AnsweredBy` = `machine_*` with Answering Machine Detection), the caller now gets the text. Nothing changes when `AnsweredBy` is absent.
- **Blocked caller ID.** Anonymous / restricted numbers (Twilio sends e.g. `+266696687`) can't receive texts: no text is attempted, and the call is logged with a call-back note.
- **Open hours always win over quiet hours.** If your quiet window overlapped your opening hours (e.g. open at 7, quiet until 8), v2 sent nothing to early callers. Fixed.
- **Optional emergency line.** New Config fields `emergencyLine` (default empty = off) and `emergencyText`. When set, after-hours texts include your on-call number, also during quiet hours.
- The webhook now replies with an empty TwiML `<Response></Response>` (text/xml), so a `<Dial action>` request ends the call cleanly instead of an "application error".
- Not included (paid add-on idea): Twilio Lookup Line Type Intelligence (~$0.008 per call) to skip landline callers, whose texts never arrive.

Upgrade: import the new `missed-call-textback.json`, copy your values from the old **Config** node into the new one (add `emergencyLine` if you want it), connect credentials, then deactivate the old workflow and activate the new one. The Calls sheet is unchanged.

## Missed Call Text-Back v2 (2026-11-21)

- No second text when the same caller redials within `dedupeMinutes`.
- Business hours in your own timezone with an after-hours message; no texts during quiet hours.
