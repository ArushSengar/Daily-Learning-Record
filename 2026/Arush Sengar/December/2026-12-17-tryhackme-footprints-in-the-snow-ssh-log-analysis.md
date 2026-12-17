# 2026-12-17 — TryHackMe Advent of Cyber Day 16: Footprints in the Snow (SSH Log Analysis)

## Learning Focus
- Completed the TryHackMe `Footprints in the Snow` room with 100% completion.
- Investigated an SSH brute-force attack through Linux authentication logs.
- Explored how to recognise repeated failed logins, identify suspicious sources and check whether an attempted login eventually succeeded.

## Room Tasks
1. Incident Detection
2. Starting From the Basics
3. Threat Actor's Side
4. Ready to Detect

## Concepts Practised
- **SSH authentication:** How remote login works, including username/password authentication and SSH key authentication.
- **Brute-force attacks:** How repeated automated password guesses can compromise accounts with weak or reused passwords.
- **Hydra:** The room introduces Hydra as a tool used to automate password testing against SSH in a lab or authorised security assessment.
- **Linux authentication logs:** Reviewing `/var/log/auth.log` and the rotated `/var/log/auth.log.1` file for login activity.
- **Log indicators:** Recognising entries such as `Failed password`, `invalid user`, and `Accepted password`.
- **Filtering with grep:** Searching authentication logs for failed and successful login events instead of reading every line manually.
- **Attack pattern analysis:** Correlating repeated failures, source IP addresses, targeted usernames, and a later successful login to understand whether access was obtained.

## Defensive Takeaways
- Prefer SSH key authentication where appropriate and manage private keys securely.
- Avoid weak or reused passwords on accounts that allow password-based SSH login.
- Monitor authentication logs for repeated failures, attempts against multiple users, and a successful login following a burst of failures.
- Review rotated authentication logs during investigations so earlier events are not missed.

## Key Takeaway
Authentication logs turn repeated login attempts into evidence. A single failed login may be normal, but patterns—especially repeated failures from one source followed by a successful login—can reveal a brute-force attack and possible account compromise.

## LinkedIn Post Draft
Hundreds of failed SSH logins can look like noise—until the same source keeps trying and one attempt finally succeeds.

Linux authentication logs can help reveal that pattern, if you know what to look for.

Today, I completed **Day 16 of Advent of Cyber 2026 — `Footprints in the Snow`** on TryHackMe. ❄️

This room focused on investigating an SSH brute-force attack by analysing Linux authentication logs.

Here are some of the concepts I worked through:
- **SSH authentication:** Password-based login versus SSH key authentication.
- **Brute-force attacks:** How automated password guessing works.
- **Hydra:** Understanding how attackers automate login attempts in a controlled lab.
- **Authentication logs:** Recognising `Failed password`, `invalid user`, and `Accepted password` entries.
- **Log analysis with grep:** Filtering large log files to find useful authentication events.
- **Investigation:** Connecting source IPs, targeted accounts, repeated failures, and successful logins.

**My biggest takeaway:** One failed login doesn't necessarily mean an attack. The pattern matters—repeated attempts, the source they come from, the accounts targeted, and whether a successful login follows.

Day 16 completed — 100%.

**Question:** When reviewing SSH authentication logs, which clue would you investigate first: repeated failures, the source IP, or a successful login after multiple failures?

#TryHackMe #AdventOfCyber2026 #Linux #SSH #LogAnalysis #BlueTeam #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7fx
- Room content: publicly accessible TryHackMe room description and learning material.
- Completion screenshot supplied on 2026-12-17; the room page displays its event/video date as 2026-12-12.
