# Role Fit Checker, a shareable AI skill

A reusable instruction set that turns any AI assistant into a strict role-fit checker. Paste a job posting, get one honest verdict: Apply, Skip it, or Read it again, with the blockers and good signs listed.

The full skill lives in [SKILL.md](SKILL.md). Copy it into your assistant's instructions, add your own profile, and use it on every posting before you spend an hour applying.

## Example run, tested on a fresh input

Input posting, never seen before the test:

> Content Specialist, remote United States, $10 to $15 per hour. Must have US work authorization. Native English required.

Profile used: Jakarta, Indonesia. Indonesian and Javanese native, Sundanese fluent, English professional. Windows laptop. AI data evaluation since 2021.

Output:

> **Skip it.** Blockers: US work authorization required; native English required, profile is professional level. Good signs: remote; content work overlaps evaluation experience. Advice: one hard blocker is enough, spend the hour on a global posting instead.

## What testing changed

The first version sometimes said Read it again when a hard blocker was present, because the pay looked good. I added the rule that one hard blocker always means Skip it, and a second rule: if eligibility is not stated, say unverified instead of assuming yes. The retest on the fresh input above produced the strict verdict immediately.

## Checklist before you apply anywhere

- Eligibility stated and satisfied
- Language level honest
- Device requirements met
- Every claim on the application defensible in an interview
