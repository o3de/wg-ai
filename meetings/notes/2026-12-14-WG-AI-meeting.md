# WG-AI meeting - 2026-12-14

### Moderator: Iris Sofia
### Meeting Notes: AI-assisted notes generated from the local Whisper transcript (whisrs, ggml-large-v3) of the 2026-12-14 19:06 CET call (54:38)
### Agenda: [o3de/wg-ai#15](https://github.com/o3de/wg-ai/issues/15)

## Attendance

- Iris Sofia (moderator)
- colinb[APMG]
- Shauna (AI contribution policy draft author)
- Astin 
- additional participants (not individually identified)

> Note: the transcript's ASR labels all speakers except Iris Sofia as "Others", so the
> named attendees above are reconstructed from in-meeting references (e.g. "Austin, do
> you wanna do it?" — 00:13:12, where the ASR renders the name as "Austin" for Astin)
> and may be incomplete.

## Agenda

1. **Decision: WG name change** — the WG is repeatedly mistaken for a game-AI group; it does not work on game AI (00:03:03).
2. **Focus for the next weeks** — the WG's core deliverable: the AI contribution policy (00:03:03, 00:17:25).

## Resolutions

1. **Name-change vote postponed.** Motion to delay the WG-rename vote until after the game-AI scope question is resolved: **3 in favor, 3 Abstain, 0 against** (00:15:55–00:17:07). No name was changed in this meeting; the vote is tabled for after the sub-group wg-classical AI been fromed.
2. **The AI contribution policy is the current main focus** of the WG ("the bread and butter") — lots of ideas and input have been coming in, but the group must not drift from the actual deliverable (00:17:25–00:18:36).
3. **The merged policy draft is an accepted starting point.** Everything in it is up for debate; going forward, changes to the document should be **voted on by the group** (00:23:47–00:25:11).
4. **Deep policy discussion moves async** — GitHub issue plus organized Discord threads; results get synthesized back into the GitHub issue so everything stays in one place and meeting time is used for decisions (00:19:58–00:21:13).
5. **AI reviews are advisory only; "AI is not a maintainer".** AI must not close PRs or issues (closing limits visibility); humans approve and merge (00:44:41–00:46:58).
6. **Game-AI scope is decided via a GitHub issue, not in the meeting.** If game-AI work grows, a sub-working group can be created under WG-AI reporting back; the WG keeps a clear, transparent scope (currently governance/policy — "not more than three things at one time") (00:11:10–00:13:40).
7. **Company AI policies vs. O3DE policy:** the group concluded that the Linux Foundation's existing policy/guidance already covers employer-policy interactions (LF guidance says contributors should follow their employer's rules, and the LF applies to the project anyway); pointing to the LF guidance in the document is helpful but **not strictly required**. No document change committed (00:47:35–00:52:50) — see open questions.

## Action items

| # | Action | Owner | Deadline |
|---|--------|-------|----------|
| 1 | Open a GitHub issue on the possibility of a game-AI sub-working group (does game AI live under WG-AI or get its own WG?) and post it to Discord for community input | Astin | after this meeting, before the next one (00:13:35, 00:17:07, 00:53:58) |
| 2 | Submit a rewording PR for policy rule 2 ("Understand what you submit"): recognize knowing your limits / asking a subject-matter expert as acceptable understanding, per Colin's review point | Shauna (policy draft author) | not stated (00:30:44) |
| 3 | Share the Linux Foundation research paper on AI and open-source development (link) + her AI-agent-generated summary report on those policies (Markdown, with sources — "take with a grain of salt, it's AI-written") into the call chat | Iris Sofia | after the meeting ("I will do that later") (00:21:16–00:22:24) |
| 4 | Synthesize the Discord-thread policy discussions into the policy GitHub issue | Shauna | ongoing (00:20:18) |
| 5 | Follow up with the Foundation legal team — still no reply on the policy's legal questions as of 2026-12-14 | Nick | pending (00:18:44) |
| 6 | Read the merged policy draft (main repo, `policy/` — AI contributions draft) and add comments / open questions to the policy GitHub issue | everyone | ongoing; bring up in the next meeting (00:25:11, 00:53:08) |
| 7 | Take a note of the local, open-source Whisper transcription setup used for this meeting and propose it as a WG suggestion | unassigned (raised at 00:00:40) | n/a |

## Open questions

1. **WG name** (vote postponed): candidates discussed —
   - "Working Group AI **Governance**" — Iris's main suggestion; the WG is about how AI is used and what use is allowed (00:03:35, 00:06:55).
   - "**Agentics**" — suggested as a continuation of the earlier agentics channel; Iris objects that the term is defined as *autonomous AI agents*, which is narrower than the WG's remit (00:04:36–00:05:25).
   - **Keep "WG AI"** — proposed as a deliberately wide umbrella (tooling, game creation, generative AI, LLMs, neural networks, MCP — "nothing is off limits"), and because it lines up with a future "SIG AI" name (00:05:25, 00:08:02).
   - (WGSE "super intelligence" was floated as a joke and not pursued — 00:07:29–00:08:02.)
   The outcome may depend on question 2.
2. **Where does game AI live?** In WG-AI's scope, or its own (sub-)WG? Note the engine currently has **no AI integrated at all** — only community contributions (00:08:45) — while game AI is expected to integrate generative AI/LLMs more in the future (00:09:38). To be discussed in Astin's issue; if it doesn't fit under WG-AI, it goes to the TSC (00:11:03).
3. **Foundation legal team's answer** on the policy's legal questions — still outstanding (00:18:44).
4. **Company-policy clause:** should the policy explicitly state that O3DE rules take precedence over a contributor's employer AI policy? Leaning: LF policy already covers it, so just reference the LF guidance; an indemnity clause idea was also raised (belongs in a wider document). Not committed (00:47:35–00:52:50).
5. **Principle 1 wording** — proposed to make it more explicit that AI should optimize for **human time and effort**, the most valuable resource in an OSS project (00:41:06).
6. **Definition of "digital divide"** to be added to the policy's open sections — Jonna offered to define it (00:47:17).
7. **"Meaningful AI assistance"** — working definition in the draft: *anything beyond autocorrect* (agentic workflows sharply raise the share of AI-generated code); the formal definition lives in the draft's definitions section (00:33:32, 00:47:11).

## Key takeaways

- The WG keeps being confused with a game-AI group; the name question stays open, but the **vote is postponed** pending the game-AI scope decision (3–0).
- The **AI contribution policy draft is now in the main repo** (merged): 3 principles + 7 rules (see appendix). Core stance: **AI contributions are accepted** — humans own what they sign under the DCO, disclosure of meaningful AI assistance is required, PRs must stay human-reviewable, and AI review is advisory only.
- Process norms established: policy iteration happens **async** (issue + Discord threads, synthesized into the GitHub issue); meetings are for decisions; **document changes get group votes**.
- The engine itself has no AI integrated yet; if in-engine game-AI work grows, a **sub-working group** under WG-AI is the intended path.
- Next meeting (weekly, Mondays 19:00 CET — expected 2026-12-21): the postponed name-change vote, policy draft comments, and status on the game-AI issue.

## Appendix: AI contribution policy draft (as read through in the meeting, 00:25:13–00:44:41)

Location: main repo under `policy/` (AI contributions draft; link shared in the meeting chat).

**Principles**

1. **Humans come first.** O3DE is written by and for humans; every decision about automated tooling should ask whether it prioritizes the human experience (AI aids humans — not the other way around).
2. **Generative AI is one tool among many.** Not everyone uses (or has access to) generative AI in their workflow; O3DE respects those choices and does not structurally block them. Proposed addition: "not everybody has access to the same tools, whether by choice or by necessity".
3. **Open source closes the digital divide, not widens it.** Avoid gen-AI-dependence paths (e.g. requiring frontier models) that lock out people without access; overly extreme bans (e.g. not even being allowed to translate your own writing into a language you're less familiar with) are rejected.

**Rules**

1. **A human owns the contribution.** The person signing off under the DCO is responsible regardless of the tools used; "the AI made it" is not an excuse.
2. **Understand what you submit.** Contributors must be able to explain and defend every change in their PR; recognizing the limits of your own understanding and asking a subject-matter expert counts (rewording PR in progress — action item 2).
3. **Disclose meaningful AI assistance in the PR description.** Disclosure alone is not grounds to reject a PR; the stance is to accept AI contributions with transparency.
4. **Keep PRs and discussions human-reviewable.** A PR solves one discrete problem, preferably already articulated in an issue/RFC; large mechanical changes are allowed when labeled mechanical and previously planned (e.g. schema 2.0 repo restructuring); prose (docs, issues, PRs, comments, discussions) must be in plain language for human readers (motivation: the previous auto-generated release-notes draft was very wordy/AI-flavored).
5. **Respect licensing** (down from the Linux Foundation, reiterated here).
6. **AI assists reviewers but never replaces them.** AI reviews are advisory; humans approve and merge. AI is fine for advisory, triage, and easily reversible tasks; it should not be the sole gate (AI tends to make "mountains out of molehills"). The group agrees AI should not close PRs/issues, and favors multiple AI reviews before a human looks ("cream of the crop"), optimizing for human time and effort.
7. **PRs violating these rules are subject to closure.** Maintainers are empowered to take appropriate action up to and including closing non-compliant PRs, and to enact moderation rules for accounts that repeatedly or grossly violate them. Closing is not final (a PR can be reopened); authors may justify tightly-coupled multi-part changes in the PR description.

**Definitions (in draft):** "meaningful AI", "mechanical change"; "digital divide" to be added (open question 6).

## Source

- Transcript: `transcript.md` in this recording directory — byte-exact copy of the whisrs output (212 timestamped turns, 00:00:00–00:54:31); local Whisper `ggml-large-v3`.
- Recording: 2026-12-14 19:06 CET, 54:38 (recording id `2026-12-14_1906-2`); media for `meetings/media/` can be pulled from the recording directory (`audio/mic.wav`, `audio/system.wav`).
- Agenda issue: <https://github.com/o3de/wg-ai/issues/15>
- Attribution caveat: ASR speaker labels are unreliable for the "Others" cluster; named attributions above follow in-text references (Astin — ASR "Austin", Shauna/Sean — likely the same person, Colin, Nick, Jonna; "Teksting av Nicolai Winther" marks the live captioning, not an attendee).
