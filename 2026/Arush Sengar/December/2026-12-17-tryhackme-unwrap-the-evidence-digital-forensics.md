# 2026-12-17 — TryHackMe Advent of Cyber Day 17: Unwrap the Evidence (Digital Forensics)

## Learning Focus
- Completed the TryHackMe `Unwrap the Evidence` room with 100% completion.
- Explored a digital-forensics scenario involving a corrupted evidence file and the recovery and examination of information hidden within files.

## Room Tasks
1. Introduction
2. Bringing the Evidence Back to Life
3. What the File Remembers
4. The Bandits' Hidden Stash

## Concepts Visible in the Room Material
- **Digital forensics:** Examining digital files and artefacts to uncover information relevant to an investigation.
- **File recovery:** The room includes a task about bringing a corrupted evidence file back to life.
- **File metadata:** The task `What the File Remembers` and walkthrough thumbnail point to examining information stored in an image file, beyond its visible pixels.
- **ExifTool:** The walkthrough thumbnail explicitly shows `exiftool -GPSPosition`, indicating a focus on reading GPS-position metadata from a photo.
- **Location privacy:** Image metadata can reveal where a photo was taken, so metadata deserves attention before sharing images publicly.
- **Evidence examination:** The final task is titled `The Bandits' Hidden Stash`; record any specific artefacts or findings only when they are documented from the lab itself.

## Key Takeaway
A digital file can contain evidence that is not visible when you open it normally. File recovery and metadata examination can reveal useful investigative information, while image metadata such as GPS position can also create privacy risks.

## LinkedIn Post Draft
A photo can reveal more than what's visible in the frame. Its metadata may also contain clues about where it was taken.

That makes file metadata worth examining in both digital investigations and everyday privacy.

Today, I completed **Day 17 of Advent of Cyber 2026 — `Unwrap the Evidence`** on TryHackMe. 🔎

This challenge introduced me to digital forensics through a scenario involving a corrupted evidence file and information hidden inside digital files.

Here are a few areas I explored:
- **File Recovery:** Bringing a corrupted evidence file back to life.
- **Metadata Analysis:** Understanding what a file can remember beyond its visible content.
- **ExifTool:** The walkthrough introduced checking a photo's `GPSPosition` metadata.
- **Evidence Investigation:** Looking beyond the obvious when examining digital artefacts.

**My biggest takeaway:** A picture is not always just a picture. Metadata can provide useful investigative clues, but it can also expose personal information such as location.

It was a useful reminder to think about both evidence and privacy when working with digital files.

✅ Day 17 completed — 100%.

**Question:** Before sharing a photo publicly, do you ever check what metadata is attached to it?

#TryHackMe #AdventOfCyber2026 #DigitalForensics #ExifTool #MetadataAnalysis #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8
- Completion screenshot supplied on 2026-12-17; task titles transcribed from the screenshot.
- Walkthrough thumbnail in the screenshot displays `exiftool -GPSPosition`; the full public room page was rate-limited when checked, so no further lab-specific findings are asserted here.
