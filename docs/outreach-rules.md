# Outreach: the cadence rules, and why they are in code

Outreach is the messages you send to a person at a company you applied to. JobHunt drafts
them, records them and measures them. **It never sends anything**, and there is no code path
that could: no LinkedIn client, no mail send, no connector with send scope.

The rules live in `core/src/outreach.ts` rather than in a prompt, for the same reason scoring
does: a rule in a prompt drifts between runs, and this one governs messages to real people.

## The rules

| | Rule | Enforced |
|---|---|---|
| a | Sent, Accepted, Replied and Meeting are yours to report | `updateOutreach` refuses them from automation; the connector demands your own words, the dashboard a click |
| b | A touch cannot be sent before the application it follows | the role must be Applied, Interviewing or Offer; a `create_role` touch is exempt, since there is no posting |
| c | One message per company per day | company names are compared with Inc, LLC, US, Corporation and Group stripped, on the New York calendar day |
| d | One approach and one nudge per contact | counted over cold touches (connect_note, create_role, backup, nudge) |
| e | Marking Sent sets the follow-up three business days out | weekends skipped, holidays not |
| f | A nudge is due seven business days after the first message | reported by `get_outreach_due`, never sent for you |
| g | An unanswered nudge becomes No reply after five business days | the only status automation may set |
| h | Automation never overwrites what you recorded | it acts only on a touch still sitting at Sent |

Every refusal names its rule, so the message says what to do rather than that something failed.

## Two places the rules contradicted each other

**(g) against (h).** Sent is human-only, so every sent touch is already marked as set by you. A
literal reading of (h) would forbid (g) entirely, since the No-reply sweep always overwrites a
status a person set. Resolved by scope: automation may act only on a touch whose status is
still exactly `Sent`, meaning nothing has happened since. Accepted, Replied, Meeting, No reply
and Closed are never touched.

**(d) against the follow-up.** "Two touches per contact" would forbid the follow-up that
`get_outreach_due` asks for when a connection is accepted, which is the most valuable message
in the sequence: the hard part already worked. Resolved by kind: the cap counts cold touches,
and a `follow_up` is allowed only once that contact accepted or replied. Logging one earlier is
refused as a third cold touch, with a pointer to the nudge.

## Two cases the rules get wrong today

Both are in [KNOWN_ISSUES.md](../KNOWN_ISSUES.md) (11 and 12). Until they are fixed:

**A recruiter who wrote first.** Rule (d) allows a `follow_up` only after the contact accepted
or replied to one of your touches. When the recruiter messaged first (for example "please
reapply on our careers page"), there is no earlier touch, so logging your answer as a
follow_up is refused as a third cold touch. Log it as a `connect_note` with
`contact_type: "recruiter"` and say in the notes that they started the thread.

**Two messages already sent the same day.** Rule (c) refuses to mark a second message to the
same company as Sent on one day, even when the person has already sent both (a reply to the
recruiter and an email to the careers inbox, say). Marking it Sent records a fact; it does not
send anything, so the refusal only makes the log wrong. Leave that touch at Drafted and write
in its notes that it was sent, when, and "do not send again", so nobody sends it twice.

## Telling the company you applied

Lessons from doing this by hand through Gmail and a job board's message relay:

- **Reply where the recruiter wrote.** A message relayed by a job board (Work at a Startup's
  "reply to this email to send Anna a message") reaches that person directly. That is the
  primary channel; a careers inbox is secondary.
- **Find the real address; never guess one.** Careers pages often hide it behind a button
  with no visible link ("Send us your resume" is a `mailto:` in the button's click handler).
  Read the handler before deciding there is no address. If none exists, say so; do not write
  to `careers@` on a guess, and do not send job mail to a sales or events inbox.
- **Do not claim a role closed** because its title is gone from the careers page. It may have
  been renamed. Ask about the old title instead ("I didn't see X listed; if it's still open,
  that's the closer fit, but I'm glad to be considered for either").
- **Build Gmail drafts with `htmlBody`.** A plain-text `body` with a bare URL in it can come
  back in the draft as a long google.com redirect link. Write the link as an `<a href>` in
  `htmlBody` and keep `body` as the plain-text alternative.
- **Attach the resume through the draft tool,** with a file the person dropped into the chat,
  and check its sha256 against `get_document` so the attached file is the one built for the
  role.
- **Typing into Gmail's web reply box:** click inside the body text itself before select-all,
  or `cmd+a` selects the whole page. Select only your own text (click at its start,
  shift-click at its end) so the quoted thread below survives; job-board relays use it to
  route the reply. Grammarly, if installed, can quietly change punctuation, so read the box
  before sending.
- **Two messages to one company in one night** (relay reply plus careers email) both reach
  the same recruiter if the inbox forwards. Fine, but say so before sending.

## What the numbers are for

`get_metrics` reports accept rate, reply rate, and reply rate broken down by hook type, contact
type and role family, plus the interview rate for applications with outreach against those
without, each with its n. When 15 or more messages have gone out and fewer than 15% got a
reply, it sets a warning: at that point the message or the targeting is wrong, and sending more
of the same is the expensive mistake.
