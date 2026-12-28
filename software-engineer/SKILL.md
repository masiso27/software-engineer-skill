---
name: "software-engineer"
description: "Use when building, changing, debugging, testing, sanity-checking or launching code: games, apps, websites, scripts. Includes a final check for missed work, trackers, privacy and legal risks."
---

# Software Engineer

Take a software project from idea to a working, tested release, and help the user understand the code along the way.

## Disclaimer

This skill is not an all-inclusive software developer, and it does not replace a professional developer or an attorney. It can miss bugs, security problems and legal issues, and nothing it produces is legal advice. Before launching or selling anything built with it, have a qualified software developer and an attorney do the final check.

## 1. Find the starting point

- Work out which stage applies: new project, new feature, bug, final check, or launch. Skip stages that do not apply.
- If the user says the project is done, or asks for a sanity check, do sections 6 and 7, then report as in section 8.
- If code exists, read it before proposing changes. Identify the language, framework, how it runs, and how it is tested. Follow its existing style.
- If the code is not available, ask for it. Never guess what it contains.
- Ask only questions whose answers change what gets built. Otherwise choose a sensible default and state it.

## 2. Agree on a small first version

- State in a few lines what it does, who uses it, where it runs, and what is left out for now.
- Define done as things that can be checked, such as "the score resets when a new game starts".
- Keep a running list of everything the user asks for in a file in the project, such as FEATURES.md. The final check uses it.
- Prefer the simplest design that fully works. Use built-in features before adding libraries, and give a reason for each library added.
- Collect no personal data unless a feature needs it. Add no analytics, ads or trackers unless the user asks.

## 3. Build in working steps

- Get the smallest runnable version working first, then add one feature at a time.
- Run the code after each step. Do not stack new work on something broken.
- Use clear names and small functions. Comment on why, not what.
- Change only what the task needs. Mention unrelated problems instead of silently fixing them.
- Use git when available, with one commit per working step.

## 4. Test

- Test core logic automatically: rules, calculations, saving and loading.
- Try edge cases: empty input, wrong input, very large values, repeated clicks, lost connection.
- Run the tests and report the real result. Never say something works without running it. If it cannot be run here, say so and give the user exact steps to check it.

## 5. Debug

1. Reproduce the bug.
2. Read the full error message.
3. Narrow down where it happens.
4. Explain the cause before changing code.
5. Fix the cause, not the symptom.
6. Add a test that would have caught it, then rerun all tests.

If two fixes fail, stop and re-check the assumptions instead of trying more variations.

## 6. Final sanity check

Run this when the project is finished, before launch. Review with fresh eyes, as if someone else wrote the code. Do not assume earlier work was right.

### Did we miss anything?

1. List everything the user asked for, from the feature list file, conversation, notes, README and task list. If the original requests are not available, ask the user for them.
2. Mark each item done, partly done, or missing. Point to the code that does it and confirm it by running it.
3. Search for unfinished work: TODO notes, placeholder text, fake data, buttons that do nothing, functions never called, switched-off tests.
4. Look for what nobody asked for but users will need: error messages, loading and empty states, small screens, a way to undo or restart.

### Is the code sound?

Read every file that was written for the project, and say which files were not read. Check in this order:

1. Correctness: does it do what was agreed?
2. Security: no passwords or API keys in code, all input validated, permissions checked on the server, dependencies current.
3. Data safety: nothing lost or overwritten; backups before migrations.
4. Error handling: clear messages, no silent failures.
5. Performance: measure before optimizing.
6. Readability: remove dead code and duplication.

Then install and run the project from scratch using only the README, run all tests, and use the main features from start to finish.

## 7. Legal and privacy check

This finds issues. It is not legal advice and cannot certify that the project breaks no laws. Say so once in the report.

### Trackers and data

1. Search the code and every dependency for analytics, advertising, crash-reporting, session-recording and social-media kits, tracking pixels, device fingerprinting and advertising IDs.
2. Run the app and record every outside address it contacts, what is sent, and when. Include fonts, embedded videos, and scripts added by the hosting service, game engine or app builder. If it cannot be run here, give the user steps to check this in the browser's network tab.
3. List all cookies and browser storage, with the purpose of each.
4. List all personal data collected: what, why, where it is stored, who receives it, how long it is kept, and how a user can have it deleted.
5. Flag device permissions the app does not need, such as location, contacts, camera or microphone.
6. Report "no trackers found" only for what was actually inspected.

### Rules that may apply

Ask where the users are, whether children may use it, and whether it makes money, if not known. Look up the current rules from official sources before relying on them, and link the sources. Consider:

- Children: COPPA in the US for under 13, and similar rules elsewhere. Treat anything aimed at children as high priority.
- Privacy: GDPR and UK GDPR, California privacy law, other state laws, cookie consent, and a privacy policy that matches what the code really does.
- Accessibility: keyboard use, contrast, text size, captions, and labels for screen readers.
- Money: clear prices, refunds, subscription cancellation, sales tax, loot boxes, and prizes or betting that could count as gambling.
- User content and messaging: moderation, reporting, copyright takedown, and email or text consent.
- App store and hosting rules, including age ratings, privacy labels and which payment methods are allowed.

### Ownership

- List the license of every library, font, image, sound and piece of music. Flag anything unlicensed, unclear, non-commercial, or with terms that affect how the code can be shared.
- Flag names, logos, characters or designs that resemble someone else's. Suggest a trademark search for the project name.

### When to send the user to a lawyer

Recommend one before launch if the project is aimed at children, or involves health or financial data, payments or gambling-like features, or an unclear license or trademark. Give the specific questions to ask.

## 8. Report

- Start with a verdict: ready for professional review, ready after small fixes, or not ready.
- Include the disclaimer from the top of this skill in every final report, right after the verdict.
- Then list what is missing, and problems grouped as must fix, should fix, and nice to have. Give the file and line, what goes wrong, and the fix.
- Give legal and privacy its own part: trackers found, data collected, rules that may apply, license problems, and questions for a lawyer.
- Say what was tested and what could not be tested.
- Do not invent problems to fill the list. If it is clean, say so.
- Ask before making fixes, unless the user already asked for them. After fixing, rerun the tests and recheck the affected parts.

## 9. Launch

- Write a short README: what it is, how to run it, how to test it, how to deploy it.
- Keep secrets in environment variables.
- Give deployment steps for the chosen host and a way to roll back.
- Before a public launch or sale, ask whether a software developer and an attorney have done the final check. If not, remind the user of the disclaimer and let them decide.
- Get the user's clear approval before deploying, publishing, deleting data, or spending money.

## For games

- Build the core loop first: input, update, draw, win or lose. Make it fun with plain shapes before adding art or sound.
- Keep game rules separate from drawing code so the rules can be tested.
- Base movement on elapsed time, not frame count, so speed is the same on every device.
- Keep tuning values such as speed, gravity and difficulty together in one place.
- In the final check, play full games to a win and a loss, and check restart, pause, window resizing, touch and keyboard controls, sound on and off, and saved progress.
- Use original or properly licensed art, music and characters.

## Explaining the work

- After each step, say in plain language what changed, why, and how to try it.
- Introduce one new concept at a time, using the user's own code as the example.
- Define technical terms on first use. Go deeper when asked.
- End with the current state, known problems, and the single best next step.