---
title: "Fixing My Mash Efficiency: From 46% to Somewhere Near 78%"
date: 2026-12-02T20:00:00+10:00
draft: false
tags:
  - brewing
  - homebrew
  - lager
summary: "My all-grain brews usually landed between 1.035 and 1.050. A handful of process changes took my latest Helles to 1.060 at 52 L, well past the 1.048 I was aiming for."
---

My all-grain brews have always come in low. Depending on the style I'd usually see an original gravity somewhere between 1.035 and 1.050, and I'd mostly shrugged and accepted it. My latest Helles came in at 1.060. The recipe was aiming for 1.048.

## The setup

I brew 52 L batches on a 60 L all-in-one with a false bottom. A 60 L kettle can't boil 52 L of finished beer (you need room for the hot break), so I boil a concentrated wort of around 40 L and top it up in the fermenter with pre-boiled, chilled water.

## Working out what was wrong

The trigger was my Oktoberfest in August. I was aiming for 52 L at 1.062 and got 49 L at 1.048. I worked through it with Claude (Claude Code, running against my Obsidian brewing notes), and the numbers looked like this:

| | Oktoberfest |
|---|---:|
| Grain | 16.55 kg |
| Extract the grain could give | ~5,120 point-litres |
| Extract in the fermenter | 49 × 48 = 2,352 point-litres |
| Efficiency into the fermenter | ~46% |

(Point-litres is just gravity points times litres. 49 L at 1.048 is 49 × 48.)

A single batch sparge with my volumes should rinse out about 85% of the sugar. Working backwards from 46%, only about 58% of the starch had been converted in the first place. So the sparge wasn't the problem. The mash was.

The likely causes:

1. **Coarse crush.** The shop's default mill setting is set up to drain safely, not to get the most out of the grain.
2. **Overfull mash.** 16.55 kg of grain plus 40 L of water came to about 51 L in a 60 L vessel. You can't stir that properly, so you get dough balls and hot and cold spots.
3. **No conversion check.** I mashed for 60 minutes and drained, without an iodine test.
4. **One temperature reading.** A single probe in a big, thick mash can be several degrees off.

## What I changed

For the Helles I made these changes:

- Ordered the grain on the shop's fine (BIAB) milling setting, with rice hulls in case the finer crush drained slowly
- Kept the grain bill to 13.05 kg, so the mash wasn't packed to the brim
- Mashed for 90 minutes instead of 60
- Split the sparge into three stages instead of one big rinse
- Boiled for 90 minutes with the lid off (Pilsner malt needs a long boil to drive off DMS)

Two things from the list I didn't do. I skipped the iodine test, and I still relied on the single thermometer mounted in the wall of the kettle. The longer mash probably did the job the iodine test was meant to check for, by giving the starch more time to finish converting. Both are still worth adding, mainly to know *why* a brew went well or badly.

The recipe was sized for 62% efficiency, which assumed the changes would help a fair bit without going overboard.

## The result

I got about 41 L of wort, topped it up to 52 L, and read 1.060.

| | Target | Actual |
|---|---:|---:|
| Into fermenter | 52 L | 52 L |
| Original gravity | 1.048 | 1.060 |
| Efficiency into fermenter | 62% | ~78% |

## The caveat

The top-up water is lighter than the wort, so it floats until it's properly mixed in. If my sample came from wort that hadn't fully mixed, it would read high. The 41 L before the top-up would have been about 1.076, so the true OG is somewhere between the 1.048 target and the 1.060 I measured. Even at the bottom of that range it's a big step up from 46%.

If it really is 1.060, I've made a Helles of about 6.3% instead of 5.1%. I'm fine with that.

## Next time

The Schwarzbier is next. This time I'll measure the volume and gravity *before* adding any water and work out the top-up from that (litres × gravity points ÷ target points). Then I'll stir hard and take a second reading. If that lands near the Helles number, I'll start sizing recipes for my real efficiency and buy less grain.

Most of this isn't new. Crush finer, give the mash room and time, and measure rather than guess. What made the difference for me was writing down the numbers from a bad brew and working backwards to find which stage was losing sugar.
