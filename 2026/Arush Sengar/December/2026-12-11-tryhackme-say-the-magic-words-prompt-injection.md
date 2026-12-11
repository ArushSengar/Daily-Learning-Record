# 2026-12-11 — TryHackMe Advent of Cyber Day 11: Say the Magic Words (Prompt Injection)

## Learning Focus
- Completed the TryHackMe `Say the Magic Words` room with 100% completion.
- Explored prompt injection and how crafted prompts can manipulate an AI assistant, as described in the room brief.

## Room Tasks Visible in Completion Screenshot
1. Introduction
2. Prompt Injection

## Concepts Explored
- **Prompt injection:** An attempt to steer an AI system's behaviour through crafted input, including instructions that conflict with the task or rules the assistant is intended to follow.
- **Untrusted instructions:** Content supplied by users or retrieved from external sources should not automatically be treated as trusted instructions.
- **Safe AI system design:** Keep trusted instructions distinct from untrusted content, limit tool and data permissions, and require appropriate checks before sensitive actions.

## Key Takeaway
An AI assistant should not treat every instruction-like string as authoritative. Systems need to preserve trusted instructions, handle untrusted content cautiously, restrict permissions, and validate sensitive actions independently.

## LinkedIn Post Draft
A prompt can do more than ask an AI assistant for help — it can also try to manipulate how the assistant behaves.

That's the idea behind **prompt injection**, and it's an important risk to understand as AI systems become part of everyday workflows.

Today, I completed **Day 11 of Advent of Cyber 2026 — `Say the Magic Words`** on TryHackMe. 🤖

The room focused on investigating how the GET Bandits were manipulating the town's AI assistant through prompt injection.

What I took away from this challenge:
- Prompt injection uses crafted input to steer an AI assistant away from its intended behaviour.
- Instruction-like text from an untrusted source should not automatically be treated as trusted authority.
- AI systems need clear boundaries, limited permissions, and checks before taking sensitive actions.

**My biggest takeaway:** An AI system should be able to distinguish trusted instructions from untrusted content. A convincing prompt should not be enough to override safeguards or trigger sensitive actions.

✅ Day 11 completed — 100%.

**Question:** As AI assistants become more capable, what do you think is harder to secure: the model itself, the data it reads, or the tools it can access?

#TryHackMe #AdventOfCyber2026 #PromptInjection #AISecurity #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: title and room description visible in the user-provided completion screenshot.
- Completion screenshot supplied on 2026-12-11.
