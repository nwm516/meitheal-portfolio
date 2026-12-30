# Meitheal: a community time-bank (team project, my contributions)

A five-person software engineering project at University College Dublin (COMP41670, Autumn 2026): a Java 21
console application for a community time-bank, where members trade hours of help for credits. This page describes
the system and **the parts I built**. The team repository is private; this write-up is my own.

**Team:** Kris O'Shea (lead; console, wiring, CI), Jainam Patel (credits and ledger), Artem Lazarenko and Marie
Vaubourdolle (engagements), Nicholas Miller (members and marketplace; test harness). Built with Java 21, Maven,
JUnit 5, GitHub Actions; developed with AI assistance (Claude Code, GitHub Copilot) under a disclosed,
review-before-merge workflow.

## The system in one minute
Members register (120 welcome credits), publish offers and raise requests in fixed categories, and **propose**
sessions to each other. A provider **accepts**; after the session both parties **confirm**, and only then do credits
move (one credit per minute, plus a 5% levy to a community fund). Members may go into debt down to −180 credits;
anyone below zero can apply for a monthly grant from the fund. Cancelling an agreed session under 24 hours before
it starts is recorded as late.

The design is built around **13 numbered invariants**: statements that must hold after every operation (e.g.
"no member's balance minus their holds is below −180", "member balances plus the fund equal 120 × members").
Each is enforced at a specific line of code, and each has a test that fails if that check is deleted.

Final submission: 161 Java files, **1,071 tests** passing under a strict build (warnings as errors), 98.7% line
coverage, 341 of 343 deliberate mutants caught by mutation testing (PIT), and 28 end-to-end cases run against the
packaged JAR in CI.

## What I built

### Members, suspension and the marketplace
I owned who can take part in the system: member registration (including duplicate-email detection), suspension and
reinstatement, and publishing offers and requests in a configurable category list.
- Members are **immutable records** carrying their full suspension history; a member's status is *derived* from it
  rather than stored, so it can never disagree with the history.
- I designed the suspension rules the rest of the system relies on: a suspended member can't create offers,
  requests or proposals, and can't accept work, **except** work that had already finished before the suspension
  began, so providers are still paid for completed sessions. The engagement code calls these rules for both
  parties.
- Two invariants were mine: every offer and request names a registered member and a category from *this* bank's
  list, and nothing is created or accepted during its owner's suspension. The second is judged by command order,
  not timestamps, because two commands can share an instant.

### A randomised test harness (5,000 steps, every invariant after every step)
Unit tests check one path at a time. I built a seeded random test that plays 5,000 realistic commands through the
real system (all eleven operations, with the clock jumping 0–36 hours a step and one step in ten a deliberate
attack) and, **after every step**, checks every invariant, that the ledger only ever grows, that refusals change
nothing, and that every refusal code is one the command is allowed to give. A failure prints the seed, the step and
a script that replays it through the program.

To prove a green run means something, the harness counts what happened (308 settlements, 113 grants, 210 late
cancellations, 88 proposals at exactly −180) and fails if a future change makes those states unreachable.

What it taught me: with the overdraft check deliberately broken by one credit, the first version **still passed**,
because random amounts never landed exactly on the boundary. I added inputs aimed at the edge, and the same fault is
now caught at step 23. Boundaries need aimed inputs, not more random steps.

### Finding and fixing a design bug
Some suspension histories can't be produced by any command (a suspension ending before it starts). The original code
treated them as the *user's* mistake, refusing the command and carrying on with corrupted data. I showed the states
were unreachable, wrote failing tests first, and changed them to stop the program as a bug instead, separating
"user error" (refuse, change nothing) from "program error" (stop) consistently across the codebase.

### Security review
I carried out a manual security audit of another team's area (session booking and cancellation): checking that every
command which acts on someone's records verifies the caller is a party to it **before** any write, and that every
promised refusal is enforced and tested.

### Other work
A behaviour-preserving refactor of duplicated lookup code, pinned by characterisation tests first; tests for the
reporting service; acceptance stories; a fresh-clone build check on Linux; merge coordination while the team lead
was away.

## How I worked with AI
AI drafted much of the code and tests; I decided what was correct. Every AI draft was committed unchanged first, so
the next commit showed exactly what I changed, and the AI never committed or pushed. Examples of errors I caught:
- a drafted test that **couldn't fail for the right reason**: it only checked that the ID passed in came back, and
  in the failure case the code threw before the assertion ran; I rewrote it to check the stored record's data;
- a proposed design that would have broken an existing contract test, so I moved the change elsewhere;
- coverage gaps in the random harness, found by deliberately breaking code and seeing which faults survived.

## What I'd do differently
Get a walking skeleton (build, CI, one command end to end) onto the main branch in week one. We built areas in
parallel against a written plan, and the parts first met in a single night of integration; the contracts were sound
but needed a compiler, not a document, to enforce them.
