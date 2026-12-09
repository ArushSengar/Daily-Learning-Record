# 2026-12-09 — TryHackMe Advent of Cyber Day 9: Next Door Neighbour (IDOR)

## Learning Focus
- Completed the TryHackMe `Next Door Neighbour` room with 100% completion.
- Explored Insecure Direct Object Reference (IDOR), where changing an object reference in a web address can expose another user's data if the application does not enforce access checks.

## Room Tasks
1. The Portal Has Been Busy
2. One Number Away
3. Hiding the Number Is Not a Fix

## Concepts Explored
- **IDOR (Insecure Direct Object Reference):** An access-control weakness that can occur when an application uses a user-controllable reference to identify an object but fails to verify that the requester is allowed to access it.
- **Object-level authorisation:** The server must check whether the current user is authorised to read or modify the specific object requested—not merely whether the user is logged in.
- **Identifier predictability:** Replacing a sequential or visible identifier with a harder-to-guess value does not replace proper authorisation checks.
- **Privacy impact:** Missing checks can expose another user's private data.

## Key Takeaway
Every request needs server-side authorisation for the specific object. Hiding, changing, or making identifiers difficult to guess is not a substitute for access control. Testing should be performed only in environments where permission has been granted, such as the TryHackMe lab.

## LinkedIn Post Draft
Changing one number in a web address should never reveal someone else's private information.

When it does, it can point to an **IDOR (Insecure Direct Object Reference)** vulnerability—and a missing access-control check.

Today, I completed **Day 9 of Advent of Cyber 2026 — `Next Door Neighbour`** on TryHackMe. 🔐

This room introduced me to how IDOR can happen when an application relies on an object identifier supplied in a request without properly checking whether the current user is allowed to access that object.

The challenge was organised around three tasks:
- The Portal Has Been Busy
- One Number Away
- Hiding the Number Is Not a Fix

**My biggest takeaway:** A hidden or hard-to-guess ID is not access control. The server must verify authorisation for every object requested, including when a user changes an identifier.

It was a useful reminder that authentication and authorisation are not the same thing: being logged in does not automatically mean you should be able to access every record.

✅ Day 9 completed — 100%.

**Question:** When securing an application, why is object-level authorisation important even after a user has successfully logged in?

#TryHackMe #AdventOfCyber2026 #IDOR #WebSecurity #AccessControl #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v
- Completion screenshot supplied on 2026-12-09.
