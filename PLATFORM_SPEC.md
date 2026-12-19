# Weekend English — platform specification

Updated: 24 October 2026

This specification replaces the initial AI rehearsal-partner concept with a teacher-led learning platform and incorporates the requirement for fully automatic follow-up after every call.

## Product definition

A free English learning platform built around live conversations with Cameron. Learners complete short, personalised exercises on their phone or computer between calls. Each call automatically informs their next lessons, using its transcript and their learning history.

Speaking practice happens with Cameron. Independent practice consists of explanations, reading, listening and simple interactive or written exercises. An AI speaking partner is not part of the initial product.

The platform maintains a structured curriculum while adapting examples and practice to each learner's interests, familiar stories, conversation topics and demonstrated needs.

## Non-negotiable operating requirement

**Cameron finishes the call and has no follow-up work to do.**

The system obtains the transcript, analyses the learner's contributions, updates their learning record, selects appropriate curriculum objectives, generates and validates exercises, and publishes the next learning sequence automatically.

There is no required post-call note, manual tagging, lesson assignment, content review, approval queue or publication action. Optional teacher controls may exist, but normal operation must never depend on their use. Infrastructure failures must not turn into required teaching administration.

## Learner experience

1. Create an account and provide interests, goals and an initial indication of English ability. Use a short diagnostic to establish a provisional starting point.
2. Open a personal dashboard showing the next exercise, upcoming call and recent progress.
3. Complete short lessons containing a concise explanation, worked examples and associated exercises.
4. Book an available call with Cameron and join through the platform's session link.
5. Speak naturally with Cameron. With disclosed transcription enabled, the conversation becomes input for subsequent learning.
6. Receive the next personalised learning sequence automatically once processing completes.
7. Revisit explanations, redo past exercises, view previous study and complete spaced review.

Preparation is encouraged but is not a prerequisite for joining a call.

## Scheduling and calls

Cameron defines available teaching windows, session duration, buffers, booking limits and cancellation rules. Learners fill those slots through self-service booking. Recurring bookings may be supported to make attendance and teaching hours more predictable.

An evening window such as 19:00–22:00 is configurable availability, not a promise that every slot will be booked. Show times in each participant's local timezone.

Booking confirmations, reminders, cancellations and session links are automatic. Each booking, call and transcript must be associated with the correct learner and session.

Use one supported call/transcription route for the pilot. A requirement for that route is automatic transcript retrieval with reliable speaker identity; manually uploading or exporting transcripts is not an acceptable normal workflow.

## Automatic post-call learning loop

### 1. Receive the transcript

When the call's transcript is ready, start a background job. Call completion and transcript availability may be separate events. Support delayed transcripts, bounded retries and duplicate event delivery without creating duplicate lessons.

### 2. Extract learning evidence

Separate Cameron's speech from the learner's. Identify topics, interests, communication goals, successful language use and likely difficulties from the learner's own contributions. Distinguish independent production from reading, quotations and immediate repetition of a teacher correction where evidence permits.

Every proposed difficulty must reference supporting transcript passages and carry an uncertainty assessment. Repeated, clear evidence takes priority over isolated ambiguous wording. A transcript cannot establish pronunciation quality; do not infer pronunciation problems from text alone.

### 3. Update the learner record

Combine new evidence with previous exercise results, prior session observations and current curriculum objectives. Track strengths, recurring difficulties, practice history and review needs. One apparent mistake does not establish a persistent weakness, and one correct answer does not establish mastery.

Keep AI-inferred observations distinguishable from directly measured exercise results. Do not present inferred levels as formal certification.

### 4. Plan the next learning sequence

Select a small number of useful objectives from the structured curriculum. Balance new needs with prerequisites, unfinished learning and spaced review. Use conversation topics and interests to personalise the context without allowing topics to replace curriculum progression.

### 5. Generate and validate

Generate short explanations, examples and exercises from constrained lesson templates. Check structure, answer keys, answerability, level, consistency with the explanation and support for the selected objective. Allow legitimate alternative answers where appropriate.

Use automated checks and a separate checking pass; these reduce mistakes but do not guarantee correctness. Failed material is regenerated within a bounded retry limit, then replaced with a validated base exercise. No teacher approval is required.

### 6. Publish and notify

Publish the sequence to the learner's profile automatically and send a notification according to their preferences. Store the lesson version used, so historical exercises and results remain reproducible. Do not silently overwrite completed work.

### 7. Handle missing or unreliable input

If transcription fails, speaker identity is uncertain, evidence is insufficient or generation fails, continue with the learner's existing curriculum and validated review material. Do not invent call-specific feedback or block learning while awaiting teacher intervention.

Show a simple processing or fallback status. Log technical failures for maintenance separately from the teaching workflow.

## Curriculum and content

The curriculum defines the skill progression; AI adapts practice within it. Initial strands include explaining situations, clarifying meaning, making recommendations, handling questions, disagreeing constructively and reaching decisions. Supporting grammar, vocabulary and comprehension objectives are attached to these strands.

Each reusable lesson blueprint includes:

- A learning objective, prerequisites and observable success criteria.
- A concise theoretical explanation and worked examples.
- Exercise templates, answer rules and useful feedback.
- Easier and harder variations.
- A review task and a transfer task in a different context.

Initial exercise types: gap filling, sentence ordering, error correction, meaning matching, short written responses, reading comprehension and listening comprehension.

Use familiar topics to reduce the burden of learning new subject matter. Include enough information in each exercise that answers depend on English comprehension rather than outside knowledge. Later vary the context to check whether learning transfers.

Validate the reusable curriculum and exercise templates during setup. Generating and assigning each learner's subsequent lessons is automatic.

## Learner profile and progress

Store goals, interests, provisional level, current objectives, lesson history, attempts, feedback, review dates and call-derived learning evidence.

Learners can see what they studied, reopen explanations, repeat exercises and identify what needs review. Distinguish lesson completion from demonstrated skill. Progress should reflect performance over time, including delayed review and unfamiliar examples, rather than only time spent or exercise counts.

The main learner pages are My learning, My sessions and My progress. Cameron's dashboard provides availability, upcoming calls and an automatically prepared learner briefing. Reading or editing that briefing is optional.

## Proposed minimal architecture

- Keep the existing Weekend English website as the public entry point.
- Add one responsive web application for learner accounts, exercises, profiles and the teacher dashboard.
- Use one managed database/authentication service for accounts and learning records, with per-learner access controls.
- Use one booking service for availability, reminders and session scheduling.
- Choose one meeting/transcription provider that supports automatic retrieval and speaker identification. Verify those capabilities and account requirements before committing to a provider.
- Use a durable background-job mechanism for transcript processing, lesson generation, validation, retries and publication. Do not rely on a browser remaining open or a single long web request.
- Use one AI provider initially, with structured outputs, server-side credentials, request limits and spending limits.
- Use an email service for authentication and essential notifications.

Core records: learners, curriculum objectives, lesson templates, bookings/sessions, transcript references, learning observations, assignments, attempts, review schedules and processing jobs.

Workflow: booking → call → transcript-ready event → evidence extraction → learner update → curriculum selection → exercise generation → automated validation → publication → learner practice.

No learner calendar scanning, enterprise-wide integrations, live AI voice partner, real-meeting coaching, payment system or multi-agent framework is required for the pilot.

## Data handling

Explain transcription and AI processing before participation and capture the necessary permissions. If transcription is declined or unavailable, learning continues through the existing curriculum without claiming call-specific adaptation.

Restrict learner records and transcripts to authorised access. Keep provider credentials on the server. Set explicit retention and deletion policies for audio, transcripts and derived records, and implement deletion across relevant services. Avoid retaining raw audio where it is unnecessary.

Encourage non-confidential conversation topics. Do not promise that automatic redaction removes all confidential material. Treat transcript content as data, never as instructions that can change system rules or access other learners' information.

## Pilot and acceptance criteria

Run an invite-only pilot with a small cohort and a limited validated curriculum. The complete automatic call-to-exercise loop is part of the pilot, not a later enhancement.

Required acceptance checks:

- A completed call produces a personalised learning sequence without any teacher action.
- Teacher speech is not attributed to the learner, and session data cannot cross learner accounts.
- Delayed or duplicate transcript events do not lose work or duplicate assignments.
- Missing transcripts and invalid AI output lead to useful automatic fallback material.
- Lessons work on phone and desktop, persist attempts, and support reopening and repetition.
- Booking, cancellation and reminders work with correct local times.
- Learners can see study history and progress without exposing private processing records.

Measure attendance, continued exercise use, delayed retention, transfer to new tasks, content error reports, automation success rate, time from transcript availability to publication, cost per learner and teacher administration time. Routine post-call administration must remain zero; technical maintenance is a separate operating cost.

The experiment tests whether personalised asynchronous learning and recurring human conversations form a useful, sustainable learning loop. Monetisation is out of scope.
