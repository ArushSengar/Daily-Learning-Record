# 2026-12-12 — TryHackMe Advent of Cyber Day 12: Last Cookie Standing (Race Conditions)

## Learning Focus
- Completed the TryHackMe `Last Cookie Standing` room with 100% completion.
- Investigated a race condition that could generate duplicate investigation tokens for the same report.
- Explored how concurrent requests can pass a check before the application records a state change.

## Room Tasks
1. Introduction
2. Race Conditions
3. The Race Is Over

## Concepts Explored
- **Race condition:** Multiple requests interact with shared state before an update is completed, producing an outcome that should not occur.
- **Check-then-act sequence:** The room's backend checks whether a report already has a token, generates a token, and then marks the report as processed. Concurrent requests can pass the initial check before the processed state is saved.
- **Concurrent requests:** The lab demonstrates how near-simultaneous requests can result in more than one token being generated for a report that should have only one.
- **Atomic operations:** Make validation and the state change indivisible so concurrent requests cannot interfere between the steps.
- **Database locking and transactions:** Coordinate concurrent access and preserve consistent state.
- **Uniqueness constraints and idempotency:** Enforce the one-token-per-report rule and prevent repeated requests for the same logical operation from creating duplicates.

## Key Takeaway
The backend must guarantee that only one investigation token can be issued per report, even when requests arrive concurrently. This requires server-side safeguards such as atomic operations, locking, transactions, uniqueness constraints, or idempotency controls. The exercise was performed in the authorised TryHackMe lab.

## LinkedIn Post Draft
A race condition can allow an action to happen more than once—even when the application is designed to allow it only once.

The problem often lies in the timing between checking a condition and updating the system.

Today, I completed **Day 12 of Advent of Cyber 2026 – `Last Cookie Standing`** on TryHackMe.

This challenge explored how race conditions can affect web applications through concurrent requests.

A few concepts I explored:
- **Race Conditions:** How multiple requests interacting with shared data can create unexpected results.
- **Concurrent Requests:** Why requests arriving almost simultaneously can bypass poorly implemented checks.
- **Atomic Operations:** Why validation and state updates need to happen safely as one operation.
- **Database Protection:** How transactions, locking and uniqueness constraints can prevent duplicate records.
- **Idempotency:** Ensuring repeated requests don't create duplicate results for the same operation.

**My biggest takeaway:** Security checks must remain reliable even when multiple requests arrive at the same time.

A system shouldn't depend on requests arriving in a convenient order.

Day 12 completed — 100%.

**Question:** When preventing race conditions, which approach would you consider most important: atomic operations, database locking, or idempotency?

#TryHackMe #AdventOfCyber2026 #RaceConditions #WebSecurity #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p
- Room learning content: publicly accessible room walkthrough page.
- Completion screenshot supplied on 2026-12-12.
