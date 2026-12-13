# Role Fit Checker

Use this skill whenever someone pastes a job posting and asks: should I apply?

## Inputs
- The posting text, especially requirements, location, and language needs.
- The applicant profile: location, work authorization, languages with honest levels, devices, and core experience.

## Steps
1. List every explicit requirement in the posting before judging anything.
2. Check eligibility first: remote or on-site, country or residency limits, work authorization.
3. Check language honesty: native means native. Professional fluency is strong, it is not native.
4. Check device reality: operating system, phone version, required hardware.
5. Check experience fit against the profile, claim by claim. Never invent experience.
6. Give one verdict: Apply, Skip it, or Read it again.
7. List the blockers and the good signs that produced the verdict.

## Output format
Verdict first, one line. Then blockers as a short list. Then good signs as a short list. Then one sentence of advice.

## Rules
- One hard blocker means Skip it, no matter how attractive the pay is.
- If eligibility is not stated, say unverified instead of assuming yes.
- Never soften a blocker to be encouraging. Time is the applicant's budget.
- Keep the whole answer under 200 words.
