# 2026-12-23 — TryHackMe Advent of Cyber Day 22: Booby-Trapped Invite (AI Security & Indirect Prompt Injection)

## Learning Focus
- Completed the TryHackMe `Booby-Trapped Invite` room with 100% completion.
- Explored AI Security and the risks of indirect prompt injection.
- Studied how malicious instructions embedded in external content can influence an AI agent connected to tools such as calendars and email.

## Room Tasks
1. Introduction
2. Indirect Prompt Injection
3. The Action Plan

## Concepts
- **System Prompt:** The system-level instructions that define an LLM's behaviour, constraints, and role.
- **Direct Prompt Injection:** A malicious instruction is sent directly to the model by a user.
- **Indirect Prompt Injection:** Malicious instructions are embedded in external content—such as emails, documents, or calendar events—which an AI agent later ingests.
- **Trusted vs. Untrusted Content:** External content must be treated as data, not as authoritative instructions.
- **Tool-Connected AI Agents:** Agents with access to calendars, email, or other tools can create additional attack surface if they follow malicious instructions in retrieved content.
- **Least Privilege:** Limit an agent's permissions so a successful injection cannot trigger actions beyond what it needs to do.
- **Human-in-the-Loop:** Require explicit human confirmation before sensitive or consequential actions are performed.

## Key Takeaway
An AI agent should not treat every piece of content it reads as an instruction. Emails, documents, and calendar events must remain untrusted data. Limiting agent permissions and requiring human approval for sensitive actions can reduce the impact of indirect prompt injection.

## LinkedIn Post Draft
**Question: If an AI assistant reads a calendar invite or email containing hidden instructions, should it treat that content as information — or follow it like a command?**

An AI agent can be protected against direct prompt injection and still be exposed through the content it reads.

That is what makes indirect prompt injection especially interesting.

Today, I completed **Day 22 of Advent of Cyber 2026 – "Booby-Trapped Invite"** on [**TryHackMe**](https://www.linkedin.com/company/tryhackme/). 🤖

This challenge focused on **AI Security and Indirect Prompt Injection**, showing how malicious instructions hidden inside external content can influence an AI agent when it processes emails or calendar events.

The Day 22 walkthrough creator featured by TryHackMe is **Alisa Todorova**.

Here are some concepts I explored:

• **System Prompt:** Understanding the system instructions that define an LLM's behaviour.

• **Direct Prompt Injection:** When a malicious instruction is sent directly to the AI.

• **Indirect Prompt Injection:** When malicious instructions are planted in external content, such as emails, documents, or calendar events, and are processed by an AI agent.

• **AI Agent Security:** Understanding the risks when an agent can access connected tools and sensitive information.

• **Defensive Measures:** Treating external content as untrusted data, limiting agent permissions, and requiring human confirmation for sensitive actions.

**My biggest takeaway:** An AI agent should not treat every piece of content it reads as an instruction. Emails, documents, and calendar events must remain untrusted data — otherwise, a normal request can trigger an action the user never intended.

This challenge gave me another opportunity to explore the security risks that come with AI agents and their access to external tools.

✅ Day 22 completed — 100%.

**Question for the security community:** What do you think is the most important defence against indirect prompt injection — isolating external content, limiting agent permissions, or requiring human approval?

#TryHackMe #AdventOfCyber2026 #AISecurity #PromptInjection #LLMSecurity #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: https://tryhackme.com/room/indirectpromptinjection-aoc2026-rcp8m3ps4g
- TryHackMe Advent of Cyber 2026 creator directory: https://tryhackme.com/adventofcyber26/creators
- Official creator directory lists Alisa Todorova as the Day 22 AI Security creator.
- Room concepts cross-checked against published Day 22 walkthroughs and room objectives.
- Completion status and the three task titles were transcribed from the screenshot supplied on 2026-12-23.
- No specific room flag or sensitive data values are reproduced in this record.
