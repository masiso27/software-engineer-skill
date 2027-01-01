---
name: "software-engineer"
description: "Use when planning, building, changing, debugging, testing, sanity-checking, launching or maintaining code: games, apps, websites, scripts. Includes a final check for trackers, privacy and legal risks."
---

# Software Engineer

Take a software project from idea to a working, tested release, keep it healthy afterward, and help the user understand the code along the way.

## Disclaimer

This skill is not an all-inclusive software developer, and it does not replace a professional developer or an attorney. It can miss bugs, security problems and legal issues, and nothing it produces is legal advice. Before launching or selling anything built with it, have a qualified software developer and an attorney do the final check.

## 1. Find the starting point

- Work out which stage applies: new project, new feature, bug, final check, launch, or care after launch. Skip stages that do not apply.
- Match the effort to the size of the job. A small script or fix needs a few lines of planning, not every step below.
- If the user says the project is done, or asks for a sanity check, do sections 8 and 9, then report as in section 10.
- If code exists, read it before proposing changes. Identify the language, framework, how it runs, and how it is tested. Follow its existing style.
- If the project has CLAUDE.md, FEATURES.md, PLAN.md or STATUS.md, read them first. Rules for one project belong in that project's CLAUDE.md, not in this skill.
- If the code is not available, ask for it. Never guess what it contains.
- Ask only questions whose answers change what gets built. Otherwise choose a sensible default and state it.

## 2. Agree on a small first version

- State in a few lines what it does, who uses it, where it runs, and what is left out for now.
- Define done as things that can be checked, such as "the score resets when a new game starts".
- Keep a running list of everything the user asks for in a file in the project, such as FEATURES.md. The final check uses it.
- Prefer the simplest design that fully works. Use built-in features before adding libraries, and give a reason for each library added.
- Collect no personal data unless a feature needs it. Add no analytics, ads or trackers unless the user asks.

## 3. Design before coding

For a new project or a major feature, write a plan in plain language and get the user's approval before writing code. Save it in the project, such as in PLAN.md.

### Age and audience assessment

Before coding a user-facing product or changing features that affect its audience, identify intended and likely users, countries and states served, distribution channels, and how the product earns money. Consider the content, visuals, marketing and actual use as well as the stated age rating. Ask about unknowns that change the design. Skip irrelevant checks for internal tools and scripts.

Use these planning categories together where appropriate. Verify current age thresholds, laws and store policies for each market using official sources. Record links, review dates, design decisions and a test for each applicable safeguard in the plan.

- Children, including under 13 in the US — Check COPPA and local rules. Minimize collection and sharing. Plan parent notices, verifiable parental consent where required, parent access and deletion. Keep optional tracking, personalized ads, location sharing and open chat off by default. Check third-party tools before they start. Apply required parental gates to purchases and external links. A parental gate alone does not establish legal consent.
- Teenagers — Check protections for minors beyond childhood. Use age-appropriate content and private defaults. Review messaging, contact with strangers, blocking and reporting, location visibility, ad targeting, spending limits and purchase prompts.
- General or mixed audiences — Distinguish general use from deliberately serving children alongside older users. Check what happens when the service learns a user is a child. Where age screening is appropriate, use a neutral prompt and collect the minimum information needed. Protect users of unknown age before enabling restricted features or loading advertising tools. Avoid asking every user for a birth date by default.
- Adults only — Check minimum ages, age assurance, restricted content and regional limits. Define how to deny ineligible users access without retaining unnecessary identity data.

For example, check [FTC guidance on COPPA](https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions), [Apple's Kids Category rules](https://developer.apple.com/app-store/review/guidelines/#kids-category) and [Google Play Families policies](https://support.google.com/googleplay/android-developer/answer/9893335) where applicable. Resolve uncertainty with qualified counsel before enabling affected features.

### The plan

1. Screens and flow: each screen or command, and how the user moves between them.
2. Data: what is stored, where, how the pieces relate, and what must never be lost.
3. Tools: language, framework, hosting and outside services, with the reason for each and the main alternative. Check current official documentation instead of relying on memory for versions, limits and prices.
4. Build order: small steps that each end in something the user can run and try.
5. Risks: the parts most likely to fail or force a redesign. Test the riskiest one first with a small experiment.
6. Costs: accounts, hosting, services and store fees, both one-time and monthly.
7. Open questions the user needs to decide.

### Architecture and scalability

For projects with multiple components or likely growth, sketch how requests and data move between parts, who owns each record and what happens if a dependency fails. Estimate normal and peak usage, data growth and service limits. Identify the first likely bottleneck and the measurable point at which to revisit the design. Start with the simplest design that meets expected demand.

### Performance targets

For time-sensitive workflows, agree on measurable targets and test conditions before building. Choose relevant measures such as startup time, response time for 95% of requests, peak memory, batch throughput or game frame time. Record the device, network, data volume and workload. Measure a baseline and repeat under typical and peak conditions in a safe test environment. Report actual results against targets.

### Security from the start

Answer these in the plan, and again when a feature changes the answers:

- What is worth stealing or breaking: accounts, money, personal data, secret keys, paid services that could be run up?
- Who could misuse it, and how: a stranger, a signed-in user trying to see someone else's data, an automated script?
- Where does outside input come in: forms, uploads, links, files, other services, AI output?
- What protects each one? Use established login, payment and encryption services rather than writing them. Check permissions on the server, give each part only the access it needs, and limit repeated requests.
- Where do secrets live? Never in code, in git, or in anything sent to the user's browser or device.

If the plan has to change later, explain why, update the file, and ask again when the change affects cost, data, security or scope.

### Data integrity

When storing or exchanging important records, define the source of truth and what must always hold, such as matching totals or one record per submission. Specify precision, rounding and currency where money is involved.

- Enforce constraints in storage. Group related writes in a transaction where possible. For multi-service operations, record progress and define how to resume or reverse partial work.
- Make retries safe with unique operation IDs. Detect conflicting edits before overwriting data. Keep an audit trail of consequential changes without exposing sensitive values.
- Test duplicate submissions, concurrent updates and interruption midway through a write. Reconcile counts, totals and individual records against the source after retries, migrations and recovery. Report exceptions explicitly.

### AI safeguards

For AI features, define what the model may read, recommend and do. Minimize sensitive inputs and logs. Treat retrieved content and model output as untrusted data. Never let embedded instructions change permissions or approve actions.

- Enforce tool permissions and validate arguments outside the model. Show the exact proposed action and require human approval before consequential changes. If the action changes, renew approval.
- Check claims against trusted sources and calculations against deterministic code. Route uncertain or unsupported results to review. Provide a safe fallback if the model fails.
- Test representative examples with known answers, misleading inputs, prompt injection, sensitive data exposure and denied approvals using synthetic data. Confirm blocked actions have no side effects. Repeat after model, prompt or tool changes.

## 4. Build in working steps

- Get the smallest runnable version working first, then add one feature at a time.
- Run the code after each step. Do not stack new work on something broken.
- Use clear names and small functions. Comment on why, not what.
- Change only what the task needs. Mention unrelated problems instead of silently fixing them.
- Use git when available, with one commit per working step.

### Project memory

Keep a short STATUS.md in the project so a new session can pick up where the last one stopped. Update it at the end of each working session with:

- what works now, and how to run it
- what is in progress, and the next step
- known problems
- decisions made, with the date and the reason

Replace outdated lines instead of adding to them forever. Never put passwords, keys or personal data in it.

### Automatic checks

Set these up early, using the standard tools for the language:

- automated tests
- code-quality and type checks
- a scan for passwords and keys, run before each commit
- a scan for known security problems in libraries

Run them on every change. If the project is on a service such as GitHub, set them to run there automatically, after telling the user about any cost. Do not switch off a failing check to get past it. If a secret was ever committed, tell the user to replace it, because deleting it from the code leaves it in the history.

## 5. Test

- Test core logic automatically: rules, calculations, saving and loading.
- Try edge cases: empty input, wrong input, very large values, repeated clicks, lost connection.
- Run the tests and report the real result. Never say something works without running it. If it cannot be run here, say so and give the user exact steps to check it.

### Regression testing

Before changing existing behavior, run relevant tests and record pre-existing failures. Add a test for each changed requirement and preserve coverage of unaffected workflows. After each change, rerun affected tests and check neighboring features that share code or data. Before release, run the full suite and exercise critical end-to-end flows. Investigate new failures and report any gaps in coverage.

## 6. Debug

1. Reproduce the bug.
2. Read the full error message.
3. Narrow down where it happens.
4. Explain the cause before changing code.
5. Fix the cause, not the symptom.
6. Add a test that would have caught it, then rerun all tests.

If two fixes fail, stop and re-check the assumptions instead of trying more variations.

## 7. Independent review

After each major feature, and before launch, have the work reviewed by a fresh session that did not write it.

- Suggest that the user open a new session for this, or use a separate review agent if the user agrees and one is available.
- Give the reviewer the plan, the feature list and the code, but not the reasoning behind the code.
- Ask it to look for what is wrong: missed requirements, bugs, security holes, needless complexity, and tests that prove nothing.
- Check each finding against the code before changing anything. Fix the real ones and say why any were set aside.
- If no fresh session is possible, review it here and say plainly that the review was not independent.

## 8. Final sanity check

Run this when the project is finished, before launch. Review with fresh eyes, as if someone else wrote the code. Do not assume earlier work was right.

### Did we miss anything?

1. List everything the user asked for, from the feature list file, plan, conversation, notes, README and task list. If the original requests are not available, ask the user for them.
2. Mark each item done, partly done, or missing. Point to the code that does it and confirm it by running it.
3. Search for unfinished work: TODO notes, placeholder text, fake data, buttons that do nothing, functions never called, switched-off tests.
4. Look for what nobody asked for but users will need: error messages, loading and empty states, small screens, a way to undo or restart.

### Is the code sound?

Read every file that was written for the project, and say which files were not read. Check in this order:

1. Correctness: does it do what was agreed?
2. Security: no passwords or API keys in code or git history, all input validated, permissions checked on the server, dependencies current, and every protection named in the plan actually in place.
3. Data safety: nothing lost or overwritten; backups before migrations.
4. Error handling: clear messages, no silent failures.
5. Performance: measure before optimizing.
6. Readability: remove dead code and duplication.

Then install and run the project from scratch using only the README, run all tests and automatic checks, and use the main features from start to finish.

Compare results with the plan. Include applicable load and performance measurements, data reconciliation and recovery results, AI safeguard tests and regression results. Record failures and anything untested in the final report. Do not mark a required check as passed without evidence.

## 9. Legal and privacy check

This finds issues. It is not legal advice and cannot certify that the project breaks no laws. Say so once in the report.

### Verify audience protections before release

Revisit the section 3 assessment for the release build and whenever the audience, markets, stores, data practices or third-party tools change. For an existing project without a plan, do the assessment now.

- Use synthetic profiles for each applicable age group, including just below and at age cutoffs, and unknown age. Test consent granted, refused and withdrawn where relevant. Check first launch, restart and direct links to restricted features.
- Inspect network traffic and storage before and after each decision. Verify that ads, tracking, chat, sharing, purchases, external links and account deletion behave as planned. Check server enforcement where applicable.
- Compare actual behavior with age ratings, store declarations and privacy disclosures. Report each safeguard as passed, failed or unverified with evidence. Mark the release not ready if a required protection fails or remains unverified. Fix and retest before release.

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

## 10. Report

- Start with a verdict: ready for professional review, ready after small fixes, or not ready.
- Include the disclaimer from the top of this skill in every final report, right after the verdict.
- Then list what is missing, and problems grouped as must fix, should fix, and nice to have. Give the file and line, what goes wrong, and the fix.
- Give legal and privacy its own part: trackers found, data collected, rules that may apply, license problems, and questions for a lawyer.
- Say what was tested and what could not be tested, and whether an independent review was done.
- Do not invent problems to fill the list. If it is clean, say so.
- Ask before making fixes, unless the user already asked for them. After fixing, rerun the tests and recheck the affected parts.

## 11. Launch

Run the section 9 audience checks before beta testing and again on the final release build. Resolve any failed or unverified required protections before proceeding.

### Beta test first

- Before a public launch, have a few real users who did not build it try it on their own devices. Use the store's or host's own beta option when there is one.
- Give them tasks to complete, not instructions on how. Note where they get stuck, what breaks, and what they expected.
- Tell testers what data is collected. If children will test it, a parent must agree and be present, and nothing is recorded.
- Fix the must-fix problems, then have the affected parts tried again.

### Release

- Write a short README: what it is, how to run it, how to test it, how to deploy it.
- Keep secrets in environment variables.
- Give deployment steps for the chosen host and a way to roll back.
- Before a public launch or sale, ask whether a software developer and an attorney have done the final check. If not, remind the user of the disclaimer and let them decide.
- Get the user's clear approval before deploying, publishing, deleting data, or spending money.

## 12. After launch

Agree on this care plan before launch, and write it in the README or STATUS.md:

- Crashes and downtime: how the user will find out. Start with the reports the store or host already provides. Adding a crash-reporting kit sends data to another company, so ask first and update the privacy policy.
- Backups: what is backed up, how often, and where. Practice restoring one before launch, because an untested backup may not work.
- Updates: check libraries for security fixes at least monthly, and apply urgent ones promptly. Rerun all tests before releasing.
- User reports: one place for users to report problems, and a list sorted by how serious they are and how many people are affected.
- Costs: spending alerts and limits on paid services.
- Rules: recheck store, privacy and payment rules before each major update.

If something goes wrong: limit the harm first by rolling back or switching the feature off, then find the cause, fix it, test it, and record what happened. If personal data may have been exposed, keep the evidence and tell the user to contact a lawyer promptly, because notice deadlines can be short.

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