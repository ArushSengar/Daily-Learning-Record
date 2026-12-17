# 2026-12-08 — TryHackMe Advent of Cyber Day 8: Behind Every Door

## Learning Focus
- Completed the TryHackMe `Behind Every Door` room with 100% completion.
- Practised directory and file enumeration against the room's authorised lab website using Gobuster.
- Investigated how hidden admin paths and exposed configuration files can create security risks.

## Concepts Explored
- **Directory enumeration:** Using Gobuster in directory mode to test common paths against a target website.
- **Wordlists:** Supplying likely directory and file names to guide enumeration.
- **HTTP status codes:** Interpreting responses such as 200 (OK), 301 (redirect), and 403 (forbidden) while reviewing results.
- **File extension discovery:** Extending enumeration to look for files such as `.env` configuration files.
- **Exposure risk:** Understanding why configuration files containing application settings or credentials must not be publicly reachable.

## Room Tasks
1. Introduction
2. What Is a Hidden Folder, Really?
3. Brute-Forcing the Wareville Gazette

## Key Takeaway
A hidden URL is not access control. Sensitive admin areas need proper authentication and authorisation, configuration and backup files must be kept out of public reach, and defenders should monitor suspicious enumeration activity. All testing in this exercise was within the authorised TryHackMe lab.

## LinkedIn Post Draft
Finding an admin page is not the same as finding a vulnerability — but it can reveal how much a website exposes by accident.

A hidden URL is not access control, and leftover configuration files can create a much bigger security problem.

Today, I completed **Day 8 of Advent of Cyber 2026 — `Behind Every Door`** on TryHackMe. 🔍

This room gave me hands-on practice with **directory brute-forcing using Gobuster** in an authorised lab environment.

Here are a few things I explored:
- How directory enumeration uses wordlists to discover paths that are not linked from a website's homepage.
- How to interpret HTTP responses such as 200, 301, and 403 while reviewing scan results.
- How checking for file extensions can reveal exposed configuration files.
- Why sensitive admin pages need proper access controls and configuration files should never be left publicly accessible.

**My biggest takeaway:** Security should never depend on nobody finding a URL. Sensitive functionality needs real authentication and authorisation, and forgotten files need to be removed or protected.

✅ Day 8 completed — 100%.

**Question:** From a defender's perspective, what would you prioritise first: protecting admin routes, removing exposed configuration files, or monitoring enumeration attempts?

#TryHackMe #AdventOfCyber2026 #Gobuster #WebSecurity #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp
- Completion screenshot supplied on 2026-12-08.
