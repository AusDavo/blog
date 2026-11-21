---
title: "What a Bacterium Did for My PhD"
date: 2026-11-21T12:00:00+10:00
draft: false
tags:
  - chemistry
  - phd
  - natural-products
  - research
summary: In 2010 I finished a chemistry PhD at the ANU. The short version is that a bacterium did the hardest step for me, a couple of molecules assembled themselves in a jar, and one famous structure turned out to be wrong. Here's what that all means, fifteen years on.
---
I finished a PhD in organic chemistry at the Australian National University in 2010. I recently sat down with the thesis (215 pages, mostly schemes) and asked Claude Code to delve into it and comment. Here's what emerged.

## The problem

Plants, fungi and marine animals make small molecules, called natural products, that do interesting things to cells. Some kill bacteria. Some kill cancer cells. A lot of them are hard to get from the source, so chemists try to build them from scratch in a flask instead.

"Hard" is the key word. A typical synthesis of one of these molecules takes ten or more steps, and every step loses some material. If each step gives you 80%, ten steps leaves you with about 11% of what you started with. So the game is fewer steps, and the best way to cut steps is to start from something that already has most of what you need.

## The shortcut

If you feed a simple chemical like iodobenzene to the right bacterium, it oxidises the ring and hands you back a molecule called a cis-dihydrocatechol. It does this cleanly, in large amounts, and in one mirror-image form only (molecules have a handedness, and getting just one hand is usually the expensive part).

That product already carries most of the oxygen atoms the targets need, in the right places. In most of the targets, the halogen you started with then becomes the attachment point for the side chain later. So one cheap starting material is doing three jobs: it supplies the handedness, the oxygen, and the place to attach the rest of the molecule. That's why the step counts collapse.

I used that one idea on six natural products. Here's how each compares with the shortest earlier enantioselective route to the same molecule (steps, then overall yield). My step counts start from the dihydrocatechol, which I bought rather than made, and the earlier routes start from other materials, so it's not a perfectly like-for-like comparison:

| Target | Best earlier route | This work |
|---|---|---|
| Bromoxone | 6 steps, 14% | 5 steps, 34% |
| Epiepoformin | 9 steps, 29% | 7 steps, 5% |
| Harveynone | 10 steps, 20% | 6 steps, 18% |
| Tricholomenyn A | 12 steps, 18% | 5 steps, 18% |
| Panepophenanthrin | 10 steps, 22% | 7 steps, 11% |
| Hexacyclinol | 11 steps, 30% | 8 steps, 15% |

![Two bar charts comparing the shortest earlier route with this work for six natural products. On steps, this work is shorter for all six. On overall yield, this work is higher only for bromoxone, tied for tricholomenyn A, and lower for the other four.](route-comparison.png)

Every route got shorter than the earlier enantioselective ones (for epiepoformin, I tied with an older route that made a 50/50 mix of both hands). Only bromoxone got better on yield, tricholomenyn A tied, and the other four traded some yield for brevity. Harveynone barely moved, but epiepoformin gave up a lot (one step needed three days of heating and cost most of the material). One more wrinkle: the earlier harveynone route made the opposite hand to mine. I think that's worth saying plainly. Shorter and lossier is a real trade, not a win.

Two caveats. The three smaller targets (bromoxone, its acetate and epiepoformin) came out as the mirror images of the natural compounds, because the bacterium only gives you one hand. The thesis argues the natural versions should be reachable too, since the other hand is available for some of the starting diols, but I didn't show it. And the work was done with Martin Banwell's group, with all of the X-ray crystal structures done by Anthony Willis.

## The part I liked best

Two of the intermediates, panepophenanthrin's and hexacyclinol's, do the last step by themselves. You make a small molecule, put it in a vial, and leave it on the bench at room temperature for three days. No reagents, no heat. Two copies of it join up into a much larger, much more complicated structure.

Panepophenanthrin did it in quantitative yield and came out as crystals. Hexacyclinol needed one more nudge: after the first three days, a trace of acid (the sort found in ordinary lab chloroform) and another three days finished the job.

That's probably how the fungus makes them too. Chemists call this a biomimetic synthesis, which means copying what the organism likely does. In my case it also meant the hardest-looking part of the molecule cost me nothing but patience.

## The structure that was wrong

Hexacyclinol was isolated from a cultured fungus (*Panus rudis*) collected from fallen timber near Irkutsk, in Siberia. It showed some activity against cancer cells and the malaria parasite. A structure was proposed for it, containing an unusual oxygen-oxygen bond.

In 2006, a chemist published a total synthesis of that proposed structure. The same year, Scott Rychnovsky used computer calculations of NMR spectra to argue that the structure was wrong, and proposed a different one. Then Porco's group made the revised structure, and its spectra matched the natural compound's. A crystal structure of it agreed too.

This is the revised structure, the one that turned out to be right:

![The structure of hexacyclinol as drawn in the thesis: a compact multi-ring cage, with an epoxide (a three-membered ring containing oxygen) at the top right, two ketone groups, a hydroxyl group and a methyl ether.](hexacyclinol-structure.png)

The 2006 synthesis paper was retracted in 2012. The notice said it was due to "lack of sufficient Supporting Information", and that this "prevents validation of the synthetic claims". There were accusations at the time of shoddy work and fabricated data, and I've seen no finding either way from any body. All I can say is that the proposed structure was wrong and the claimed synthesis was never validated.

My thesis describes that paper in a single clause, as "bogus". That's blunter than the journal's own wording, so I've used the journal's wording above.

Meanwhile, the real structure has now been made three times: Porco in 2006 (11 steps), Mehta in 2008 (17 steps), and mine in 2009 (8 steps). We also got a crystal structure of our synthetic material. Here's what it looks like, with each atom labelled and the ellipsoids showing how much each one vibrates in the crystal:

![An X-ray crystal structure plot of synthetic hexacyclinol. Carbon atoms are labelled C1 to C27, oxygens O16 to O30, and hydrogens are shown as small unlabelled circles.](hexacyclinol-xray.png)

## The other half: sea slug chemistry

The other half of the thesis is about the tambjamines. These are small molecules found in sea slugs, moss animals (bryozoans), sea squirts and some marine bacteria, and in some cases linked to chemical defence. Nobody had made them from scratch before. We made the first total syntheses of seven of the ten, plus two close relatives, and sent them to collaborators at the Federal University of Ceará in Brazil and UNSW to be tested. It's unusual for a whole class of natural products to be made and then profiled properly like that.

The honest result is not a drug story. The compounds were potent against cancer cells, but they killed healthy blood cells about as readily. For two of them (BE-18591 and a related pyrrole), the dose that killed normal blood cells was about the same as, or lower than, the dose that killed the cancer cell lines. In a simple disc test, at the same concentration, they also stopped the yeast that causes dandruff (*Malassezia furfur*) better than the antifungal amphotericin B did, though that's a long way from a treatment.

## What happened next

I can only report what shows up in the literature, so this part is deliberately modest.

The bacterial starting materials stayed in use, mostly in the group that made them. Martin Banwell's lab kept building natural products from these diols through at least 2018, and wrote several reviews on them. The 2009 paper behind the epoxyquinol routes has been cited around 50 times (the exact count depends on which database you ask), including by later syntheses of other epoxyquinol-type molecules such as the ribisins and asperpentyn. I couldn't find an independent assessment of how widely the approach caught on beyond that. Other groups have also reached the same family of targets without a bacterium, for example from shikimic acid.

The tambjamines went further than I expected. A group led by Roberto Quesada and Philip Gale showed in 2012 that tambjamines and synthetic relatives carry chloride ions across cell membranes, and that became its own line of research. Since then they've turned up in papers on cancer cells, malaria and biosynthesis (how the bacteria build them), and a 2026 paper explored them as leads against the fungus *Candida auris*. My 2007 synthesis paper has been cited about 44 times, and the biological testing paper from 2010 about 57. I haven't checked how many of those groups used my route, as opposed to citing it.

They are still preclinical. I searched ClinicalTrials.gov and there's no registered study of a tambjamine. That fits what the thesis found: potent, but not selective.

On the dandruff yeast, I couldn't find any independent follow-up to our result.

## Looking back

The part I'd defend is the strategy: start from something a bacterium makes, keep the starting material doing several jobs, and be open about the trade-off in yield. A few small errors slipped through, the kind AI would catch trivially now.

If you want to read it, the whole thing is open access at the ANU repository (<https://doi.org/10.25911/5d63c18794411>).
