# Sprint 5 Reading Notes — The Phoenix Project

Student: Emmanuel Kamate
Group: M80-103CB-26
Project: StreamRetain
Task: E5-04, issue #32

## Source and actual reading scope

Authors: Gene Kim, Kevin Behr and George Spafford.

Title: The Phoenix Project: A Novel About IT, DevOps,
and Helping Your Business Win.

Edition identified in the supplied PDF: 5th Anniversary Edition,
2018, Third Edition. Publication details appear on PDF page 4.

Source: [Publisher's legally available excerpt](https://reader.itrevolution.com/library/phoenix-project-extra-excerpt)

File: phoenix-project-extra-excerpt.pdf, 103 PDF pages.

Actual reading date: December 10, 2026.

I completed the following selected passages:

- Chapter 5, pages 70–73: identifying commitments and available capacity.
- Chapter 7, pages 89–91: work in progress, constraints and the Three Ways.
- Chapter 8, pages 99–103: making changes visible and adapting controls
  to their risk.

These references use the PDF page numbers, which match the printed
page numbers for these passages. The reading scope totals 12 pages.

I do not claim to have read the complete book or the entire excerpt.
Whether this selected excerpt meets the instructor's expected reading
scope has not yet been confirmed.

## 1. Understand commitments before accepting more work

In Chapter 5, Bill discovers that the organization does not have
a complete view of its commitments. Some work is recorded in project
lists, while other requests reach individuals directly.

My main takeaway is that accepting new work without knowing existing
commitments can lead to promising too much. A new priority can delay
an existing commitment even when nobody explicitly decides to postpone it.

For StreamRetain, this helps me understand why the backlog and sprint
capacity must reflect the time available alongside my other courses.
The Sprint 5 capacity of 20 hours, including a 3-hour contingency
buffer, is a planning estimate, not a record of actual effort.

## 2. Focus on finishing work and understand constraints

In Chapter 7, Erik uses a factory example to explain that keeping
one workstation busy does not necessarily improve delivery.
Starting work faster than the constrained stage can process it
creates a growing queue.

Work in progress means work that has started but is not finished.
A bottleneck is the stage whose limited capacity restricts the
flow of completed work.

Unexpected demands from other courses remain my main difficulty.
I continue to manage them, but they reduce available project time
and interrupt planned sessions. These interruptions are not, by
themselves, proof of a measured bottleneck.

For the remaining delivery, adding new features would create more
work to verify and explain. Completing the reading notes, reflection,
demonstration and submission is therefore the immediate priority.

## 3. The Three Ways

Page 91 introduces three connected ideas:

- Flow: help planned work move through the whole process and deliver value.
- Feedback: obtain information quickly enough to correct problems
  and avoid repeated work.
- Continual learning: learn from failures and improve through practice
  and experimentation.

In StreamRetain, automated checks and manual browser verification
provide different forms of feedback. Passing automated tests does
not replace checking the actual user journey.

The professor's repeated feedback about video length also shows that
receiving feedback is insufficient unless it changes my next action.
The final Sprint 5 presentation must stay strictly within 3–5 minutes.

## 4. Make changes visible and match checks to risk

In Chapter 8, recording changes reveals more work than the team
expected. Reviewing every change in the same way becomes impractical.

The team distinguishes fragile, high-risk changes from familiar,
low-risk changes and clarifies responsibilities. It also recognizes
the need to understand the procedure before automating it.

This provides a useful perspective on the separate fresh installation
used for StreamRetain verification. An isolated database allowed
installation and restart checks without deleting the working data.

The PostgreSQL-enabled CI workflow provides repeatable checks.
It is evidence of automated verification, not evidence of public
application deployment or real customer-retention effectiveness.

## 5. Application to the remaining Sprint 5 work

The following improvement is planned for the final delivery:

1. Keep one deliverable actively in progress at a time.
2. Before each session, review remaining commitments and select
   the next item to finish.
3. When an unexpected request arrives, adjust priorities explicitly
   instead of silently adding another commitment.
4. Prepare a focused English demonstration of the implemented workflow,
   key verification results and important limitations.
5. Rehearse with a timer, aiming for approximately 4 minutes 30 seconds.
6. Record the actual video duration and verify access, playback
   and audio after upload.

The target duration is a plan, not a measured result.
Rehearsal, upload and submission outcomes will be recorded after
they actually happen.

## Chronology and interpretation limits

This reading took place after most implementation and technical
verification work. It helps me interpret those earlier decisions
and organize the remaining delivery. I do not claim that this
reading originally caused those earlier changes.

StreamRetain uses synthetic data. Its indicators describe observed
cancellation requests within the defined monthly cohorts.
Its proposed actions do not establish causation or demonstrate
improved retention.

## Related project evidence

- [Product backlog](product-backlog.md)
- [Sprint 5 plan](sprint-5-plan.md)
- [Integrated workflow verification](final-verification.md)
- [Fresh setup and CI verification](fresh-setup-verification.md)
- [Local setup instructions](setup.md)

## AI assistance

ChatGPT helped explain selected concepts and structure these notes.
I personally read the listed passages. I am responsible for checking
that the final notes accurately represent my understanding and experience.