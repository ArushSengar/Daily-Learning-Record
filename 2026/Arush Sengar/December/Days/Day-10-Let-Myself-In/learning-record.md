# Day 10 — Let Myself In (SQL Injection)

## Completion
- TryHackMe Advent of Cyber 2026 Day 10.
- Room completion shown as 100% in the supplied screenshot.

## Room Tasks
1. Introduction
2. Breaking In

## Learning Focus
The room description states that the challenge covers how attackers use SQL injection to bypass logins and how to prevent it.

## Concepts Practised
- Understanding SQL injection (SQLi) as a web-application vulnerability.
- Recognising that unsafe handling of user input can affect SQL queries and authentication logic.
- Understanding why SQL injection can expose application data or undermine login checks.

## Defensive Takeaway
Use parameterised queries (prepared statements) so user-supplied values are handled as data rather than executable SQL. Input validation is useful as an additional control, but should not replace parameterised queries.

## LinkedIn Post Draft
A login page can look secure, but what happens when an application doesn't handle user input properly?

That's where SQL Injection (SQLi) becomes a serious web security risk.

Today, I completed **Day 10 of Advent of Cyber 2026 — "Let Myself In"** on TryHackMe.

This challenge introduced how SQL injection can affect login mechanisms and why prevention matters.

My biggest takeaway: applications need to handle user input safely. Parameterised queries help keep data separate from SQL commands and reduce the risk of injection.

Day 10 completed — 100%.

#TryHackMe #AdventOfCyber2026 #SQLInjection #WebSecurity #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp
- Room description and task titles transcribed from the completion screenshot supplied in this conversation.
