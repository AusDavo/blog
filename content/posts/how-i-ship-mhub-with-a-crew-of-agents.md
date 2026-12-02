---
title: "How I Ship mHub: One Foreman and a Crew of Agents"
date: 2026-12-03T05:30:00+10:00
draft: false
tags:
  - mhub
  - claude-code
  - ai-agents
  - software-engineering
cover:
  image: /images/harness-film-cover.jpg
  alt: Title card of the film, a sign reading /mhub-batch, one foreman, a crew of AI agents, above three cartoon robots labelled Fable, Sonnet and Opus on a factory floor
  hiddenInSingle: true
summary: "A 100-second cartoon of the multi-agent workflow I use to build mHub, with excerpts from a real run. Agents write the specs, build, review and fix. A person makes every ruling, and I say when it goes to production."
---

{{< video src="/videos/harness-film.mp4" poster="/videos/harness-film-poster.jpg" captions="/videos/harness-film.vtt" >}}

mHub is a marketplace for laser cutting and fabrication: upload a drawing, get a price, and a shop makes it. I build it with Claude Code. All of the code is AI-assisted. My job is deciding what gets built, making the product calls, and saying when something is ready for production.

Since mid-November most of that work goes through one command, `/mhub-batch`. It takes three to five issues from ranking to staging in a single session, with a different model in each role. The film above shows it as a fab shop floor, because that's the business it's for.

## The loop

**Phase 1: pick and settle.** I pick the issues from the day's ranking. A reader agent digs into each one and a critic checks the reader's work. Every open product decision comes back to me as a question: pricing, wording, scope, anything that touches money or what a customer sees. My answers go on the issue as a numbered "Rulings" comment before any code is written.

**Phase 2: spec, build, review, fix.** Fable writes a spec for each issue, including the checks that will prove it works, and a second Fable pass checks the spec. Sonnet builds three specs at once, each in its own git worktree so they can't collide. Opus reviews each diff against the spec and the rulings, and a Sonnet fixer works through the findings, for up to three rounds. If anything hits a decision nobody has made, that issue stops and comes back to me while the rest carry on. Then it's merged, CI runs, and the checks from the spec run against staging.

**Phase 3: promote.** Nothing reaches production until I say so.

## What the numbers say

- About 990 pull requests merged since March. Until November that was one session at a time; `/mhub-batch` took over from 14 November and has been started 23 times since.
- 75 pull requests went through the Opus review loop. 46 of them went back for a second round and 13 needed a third. I'd rather see that than a review step that always passes.

## One real run

The last part of the film is a single run from 1 December, with times from the session log and the comments it posted on GitHub:

| Time | |
|---|---|
| 12:26 | Ranking the day |
| 12:31 | Readers and critics on two issues |
| 12:48 | My rulings posted; spec and build start |
| 13:39 | Opus review round 1: clean, two nits |
| 13:43 | Nits fixed, round 2 clean |
| 14:29 | Five pull requests merged, staging deploys |
| 15:09 | All 15 staging checks pass, on a phone and a desktop |
| 15:10 | I say "promote" |
| 15:13 | Live |

The wall monitors in the film show real excerpts from that run: the rulings comment, the spec's staging checks, both review rounds and the staging result. I trimmed them and left out prices and shop names.

## The rules come from failures

The skill file that drives this is mostly a list of rules, and almost every one is there because a run went wrong without it. The first batch used about a million tokens just to plan, so the planning steps got tighter. Build agents sometimes stopped before their final test run, so the workflow now checks for it. Pull requests from the same batch conflicted when merged one by one, so they're merged in turn and re-checked. None of that was designed up front.

## How the film was made

The film is code too: [Remotion](https://www.remotion.dev/), with every character and prop drawn as SVG and the sound effects synthesised with ffmpeg, so there's no image generation and nothing licensed. I recorded the voiceover against a teleprompter version of the film.
