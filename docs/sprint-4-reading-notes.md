# Sprint 4 reading notes

Author: Emmanuel Kamate
Group: M80-103CB-26
Sprint: November 16-29, 2026
Record prepared: November 28, 2026

## Source and scope

Gene Kim, "The Three Ways: The Principles Underpinning DevOps".
IT Revolution, August 22, 2012.

Source:
https://itrevolution.com/articles/the-three-ways-principles-underpinning-devops/

Material discussed: the article's explanation of Flow/Systems Thinking,
feedback loops, and continual experimentation and learning.

This is an article-based learning record. It does not claim completion
of The Phoenix Project, The DevOps Handbook, or any entire book chapter.
An edition number is not applicable to this web article.

The publisher's date is August 22, 2012. An earlier reference to 2022
in the project discussion was a bibliographic mistake.

## Reading chronology and course alignment

The student reports reading the material at the beginning of Sprint 4
and discussing his understanding during the sprint.
The exact reading date was not recorded.

On November 28, 2026, the student restated his understanding and
described how the ideas connected to the project.

These notes were written after implementation. They distinguish the
reported early reading from the later documentation and reflection.
They do not establish the exact reading-to-decision chronology for
every implementation choice.

The course-schedule reference confirming the assigned Sprint 4 reading
has not yet been attached to this record. This article is recorded as
material actually studied, without asserting that it replaces any
additional assigned reading.

## Flow: understanding the complete workflow

My understanding:
I need to understand the different parts of an application and how
they contribute to the complete result.

Application to StreamRetain:
The Angular form sends a proposal to FastAPI. The API validates the
request and stores the action in PostgreSQL. The interface must then
retrieve and display the saved action.

Checking only the form or only the database would not establish that
the user can complete this workflow. The integrated browser check
therefore follows the action from review to saving, status update
and page reload.

Limitation:
This technical workflow does not establish that a proposed action is
useful to a real retention manager or improves customer retention.

## Feedback: making problems and outcomes visible

My understanding:
Tests, errors and observations provide information that helps us
correct problems. Explaining a correction also helps preserve learning.

Application to StreamRetain:
The project uses validation feedback, HTTP error handling, automated
tests, database checks and manual browser observations.

When a status update cannot be confirmed, the interface preserves the
last confirmed status and asks for a refresh. It does not present an
uncertain outcome as a successful update or automatically retry it.

Feedback from the project author also informed the readability work:
a wider layout, clearer indicator cards and consistent action styling.

Limitation:
Project-author feedback and technical checks are not a study with real
retention managers. No such user research is claimed.

## Continual experimentation and learning

My understanding:
When an experiment or test reveals a problem, I should understand the
cause, correct it and improve how I work. Regression tests can help
detect the same problem later.

Application to StreamRetain:
Controlled checks examined competing status updates, rollback after a
database error, persistence, and identical CSV reimports.

The August fixture had expected results before import. Comparing
expected and observed results helped verify monthly separation.
The identical reimport inserted zero observations and left ten
observations unchanged.

Limitation:
A successful controlled scenario does not verify every possible
failure, concurrent operation or dataset.

## Personal takeaway

This sprint helped me understand application workflows, plan feedback
between components and people, and learn through experimentation.

The connection between Angular, FastAPI and PostgreSQL became clearer
when I followed a complete user action and checked its persisted result.

## Assistance and authorship

AI assistance supported explanations, code and command preparation,
debugging, translation and documentation drafting.

The student ran the local commands, performed browser checks and
provided the reading summary and personal experience used here.
AI-assisted discussion is distinguished from reading the source.

## Questions and next steps

- Attach the course-schedule reference and check any additional reading.
- Continue defining inputs, outputs and error cases before coding.
- Keep verification evidence close to the change it supports.
- Seek real target-user feedback before claiming product usefulness.

## Related records

- [Sprint 4 report](sprint-4-report.md)
- [Retention actions](retention-actions.md)
- [Historical month verification](historical-month-verification.md)
