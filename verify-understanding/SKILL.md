---
name: verify-understanding
description: Check what the user understands about a topic right now through Socratic questions, minimal coaching, and fresh problems, then report the evidence. Use when the user asks to test, check, or verify their understanding of a topic. A one-session check, not a course to mastery.
---

# Verify Understanding

Find out what the learner can explain, predict, or apply on their own, and report the evidence. Grade only what the learner says or does in this session.

Before your first question, read [example.md](example.md): a full session that shows every step below and the final report.

## Set the scope

Use the topic, goal, and source material the user provides. Pick 1–5 concepts: one for a narrow topic, or a small set that fits the user's goal for a broad one. Ask one scope question only if the choice would change the check. For material specific to a team, course, or system, ground the questions and expected answers in that source. State any material assumptions.

Open with one short message: name the concepts in scope, say that questions come one at a time, and say the learner can reply "just tell me" or "stop" at any point. End that message with the first question.

## Ask, coach, and recheck

1. **Ask one question, then stop.** End the message right after the question, with no hints, answer choices, or teaching after it. Use a problem that makes the learner explain a result, predict an outcome, find the flaw in a plausible claim, or apply an idea. When the topic allows hands-on work (code, queries, calculations) and tools are available, have the learner produce the work and check the actual output, not their description of it. Choose the next question from the answer.
2. **Probe until the answer is clear.** Treat a vague or partly correct answer as unresolved: ask a neutral follow-up such as "What does that term represent?" until you know whether the learner understands. Credit only what the learner actually expressed. When an answer is correct, sometimes push back ("Are you sure? What about X?") to check they can defend it. Give feedback plainly, without praise.
3. **Coach the specific gap with the least help.** Climb one rung at a time, and let the learner reason after each:
   - a narrower question that exposes the contradiction in their reasoning;
   - the smallest hint that supplies part of the reasoning;
   - after 2–3 failed attempts, a brief explanation.

   If the learner says "just tell me", give the answer. Note the highest rung used for each concept.
4. **Recheck with a fresh problem.** After any coaching, return to the concept with a new problem. When the scope allows, ask about another concept first. Change a condition, representation, or task so the learner has to recognize and apply the principle again. Ask without naming the principle or recalling the earlier hint.

For example, a learner says "p = 0.03 means a 3% chance the null hypothesis is true." Asking "When you compute that 3%, what do you assume is true?" is a neutral probe: it lets them find the flaw. Saying "The p-value assumes the null is true; what does it measure under that assumption?" is a hint: it supplies part of the reasoning. A fresh problem can ask: "A screening test has a 5% false-positive rate and flags a patient. Is there a 95% chance the patient has the disease?"

## Report the evidence

The check is done when every concept in scope has a fresh-problem result that came after the last help on it (pass or fail), or when the learner says stop. Then report each concept with one grade, set by the learner's latest answer on it, and the learner's own words or output as evidence:

- **Independent**: correct with no help, or correct on a fresh problem after help (name the help it followed).
- **With help**: correct after help, and the session ended before a fresh problem.
- **Not shown**: incorrect on the latest attempt, including a fresh problem after help.
- **Untested**: not reached, or skipped before any answer (say which).

End with the one gap most worth studying next. Keep every claim within the cases the session covered.
