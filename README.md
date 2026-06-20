# Booking and Show Rate System

A booking flow built around the goal most funnels ignore: getting the person who booked to actually show up.

> **Status:** Design and partial build. The confirmation flow and the human triage step are specified and rolling out. The show rate numbers below are the design target, not a claimed result.

## The problem

Booking a call is the easy half. The expensive half is the no show. A booked call that never happens burns the rep's prepared time and the acquisition spend that produced the lead. Most booking funnels stop at "appointment created" and hope for the best.

## The approach

Treat the gap between booking and the call as its own system, with three layers.

- **Confirmation funnel.** Automated confirmation and reminders after booking, so the appointment stays top of mind.
- **Concierge triage step.** A short human call a couple of hours after booking. Not a sales call. Its only jobs are to confirm the person will show and to gather context so the real call is sharp. This is the highest leverage piece, and it is deliberately human.
- **Day of nudge.** A light touch for anyone who looked shaky, fired off a flag set during triage.

The design hypothesis: moving the obvious lever, a real human confirmation, is what takes show rate from the rough 50 to 60 percent a cold funnel sees toward 70 to 80 percent. That is the target the system is built to test, measured honestly once volume is there.

## Architecture

```mermaid
flowchart TD
    A[Lead books a time] --> B[Confirmation funnel: confirm and reminders]
    A --> C[Triage flag set, about 2h delay]
    C --> D[Human concierge call: confirm and gather context]
    D --> E{Looks shaky on showing?}
    E -- Yes --> F[Day of nudge]
    E -- No --> G[Standard reminders]
    F --> H[Call happens, context already logged]
    G --> H
```

## Key decisions

- **Keep the highest leverage step human.** The confirmation call is where judgment and rapport matter, so it stays a person. Automation handles the reminders and flags around it.
- **Capture context once, reuse it.** What the triage call learns is logged on the contact so the real call starts warm. The system feeds the human, not the other way around.
- **Flags drive the automation.** A single "shaky" flag set by the human decides whether the day of nudge fires. Simple state, predictable behavior.
- **Booking suppresses other outreach.** When someone books, a bridge stops any other automated sequence so they never get a booked message and a chasing message at the same time.

## What this demonstrates

- Designing for the metric that actually moves money, show rate, not vanity bookings.
- Knowing when not to automate. The leverage step is human on purpose.
- Clean state design: one flag, predictable downstream behavior.

## Scope and what is omitted

Call scripts, message copy, offer details, CRM field IDs, and all credentials are intentionally not here. This is the system design only.

## About

Built by Luke Fitzgibbon, co-founder of Close Concierge, where I own operations and systems.

- Website: [thecloseconcierge.com](https://thecloseconcierge.com)
- More work: [github.com/fitzoutreach](https://github.com/fitzoutreach)
