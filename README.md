<!--
============================================================
ORIGINAL SOFTWARE

Creator: Randy Vickers
Software Architect: Randy Vickers
Copyright (c) 2026 Randy Vickers
All Rights Reserved.

License: Proprietary
Unauthorized reproduction or distribution is prohibited
except as permitted by applicable law or written agreement.
============================================================
-->

# Randy Vickers

**Software Engineer and Architect · Founder, [Locke Development](https://lockedevelopment.com)**

I build developer tools and legal software that let people check the evidence behind a result. In File Lens, a developer can trace a finding to the bytes in an executable. In Locke Prime, an attorney can trace an argument to a passage in the case file.

I develop desktop, web and Android applications, from architecture through release. My work spans TypeScript, React, Electron, Python, PostgreSQL, API integration and AI workflow automation.

**[Contact me on LinkedIn for remote U.S. engineering roles and consulting](https://www.linkedin.com/in/randy-v-27b238178/)**

## Selected Engineering Projects

- [**Locke Prime**](https://github.com/Locke-Development/Locke_Prime) — I built a litigation workspace where three AI roles challenge a case theory. A proof map links each disputed element to witnesses, exhibits and citations. Administrators can review estimated AI costs by matter and provider.
- [**File Lens**](https://github.com/Amishgangsta/File-Lens-Open-Anything) — I built a desktop workbench for inspecting and reconstructing software. Its 3D view lets you take a captured website apart layer by layer and compare it across screen sizes. Its MCP server gives AI assistants access to 250 tools.
- [**PlainSight**](https://github.com/Amishgangsta/Plain-Sight) — I built readers for 35 file types with explanations in ten languages. Open a saved File Lens answer on Linux, Windows or macOS and choose **See proof** to check the evidence behind it.

## Software Analysis and Digital Forensics

**Independent AI review.** In File Lens, two assistants examine the same evidence independently and review each other’s findings. Their joint report preserves unresolved objections.

**Deep Lens** extends File Lens with 22 forensic plug-ins, deleted-file recovery and a chain-of-custody log. Investigators work from read-only copies.

**Network analysis.** PlainSight distinguishes a request sent to a domain from a reference to that domain in a response. A reviewer can inspect the underlying browser recording to confirm which occurred.

**File Lens · 3D inspection design preview**

This concept shows an Android app package (APK) in layers. The labels identify folders, compiled code and resources. The side panels show how much space each component uses and summarize the package.

![File Lens design preview showing the layers of an Android APK between two robotic arms, with file sizes on the left and a package overview on the right](File-Lens-3D-APK-preview.jpg)

[File Lens releases](https://github.com/Amishgangsta/File-Lens-Open-Anything/releases) · [PlainSight releases](https://github.com/Amishgangsta/Plain-Sight/releases)

## Legal Technology and Document Automation

[**Locke Prime**](https://github.com/Locke-Development/Locke_Prime) connects litigation preparation and contract review. The following products address distinct stages of legal work.

- [**Locke Professional**](https://github.com/Locke-Development/Locke_Professional) records why counsel selected a clause and preserves that decision through negotiation, approval and execution.
- [**Locke Research Companion**](https://github.com/Locke-Development/Locke_Research_Companion) scopes searches to a court and jurisdiction, checks citations against retrieved sources and flags unmatched references.
- [**Locke Direct**](https://github.com/Locke-Development/Locke_Direct) uses jurisdiction rules and validated answers to select stored clauses and assemble PDF and Word documents.
- [**Locke Real Estate Management**](https://github.com/Locke-Development/Locke_Real_Estate_Management) is in development. Its design links residential and commercial transaction deadlines to contract provisions and amendments.

*Locke Development builds software for legal research and document workflows. Its services exclude legal advice and representation.*

[Technical documentation and product architecture](https://github.com/Locke-Development)

## Engineering Methodology and Verification

**Binary reconstruction.** In a [documented reconstruction test](https://github.com/Amishgangsta/File-Lens-Open-Anything/blob/main/docs/images/game-rebuild.png), File Lens reconstructed 952,140 PowerPC instructions from the main executable of *Metroid Prime 2: Echoes*. Reassembling that code produced a byte-for-byte match with the original executable. The project distributes no game files.

**Release validation.** [Lock Witness](https://play.google.com/store/apps/details?id=com.lockwitness.app) records failed Android unlock attempts and stores the evidence on the device. When I integrated Deep Lens into File Lens, I repeated an analysis of the same Lock Witness package and compared the manifest, permissions, components, and native libraries. The [verification report](https://github.com/Amishgangsta/File-Lens-Open-Anything/blob/main/docs/DEEPLENS-PROOF.md) records both the matching results and the 61 methods the decompiler could not fully reconstruct.

**Human review in AI workflows.** I built a referral triage demonstration using synthetic data, n8n, Python, and FastAPI. A reviewer approves or rejects each referral. The workflow verifies signed callbacks and preserves an audit trail across retries.

## Multimedia Software

**Beast Studio.** I used my multimedia production software to create the [File Lens launch video](https://www.youtube.com/watch?v=iX1ax1gZN0k), a 91-second introduction to the analysis workflow.

## Open-Source Contributions

I submitted two Rust contributions to [SoundCraft](https://github.com/storytold/soundcraft) for local speech recognition. [Pull request #2491](https://github.com/storytold/soundcraft/pull/2491) generates word-level timestamps from audio clips. [Pull request #2560](https://github.com/storytold/soundcraft/pull/2560) integrates transcription and speech model setup into the application.

## Professional Inquiries and Project Discussions

For consulting, software development, and remote U.S. roles, [contact me on LinkedIn](https://www.linkedin.com/in/randy-v-27b238178/).

Have you tried [File Lens](https://github.com/Amishgangsta/File-Lens-Open-Anything/discussions) or [PlainSight](https://github.com/Amishgangsta/Plain-Sight/discussions)? Tell me what you were trying to do and where you got stuck. A small detail like a button you couldn’t find helps me decide what to improve next.
