---
title: Turning a Newsletter Into a Private Podcast
date: 2026-12-17T10:50:00+10:00
draft: false
tags:
  - self-hosting
  - tts
  - kokoro
  - podcasts
cover:
  image: mowing.jpg
  alt: A young boy grinning as he pushes a green petrol mower across the backyard lawn, with a trampoline behind him
  caption: One of my young fellas, having a turn before I took over.
  relative: true
summary: I wanted to catch up on a year of ClearAI's newsletter and had a lawn to mow, so I turned it into a private podcast feed with Kokoro text-to-speech on my home server.
---

I'm interested in what ClearAI are doing, and I wanted to catch up on the articles they've been publishing in [Analogue](https://analogue-by-clearai.beehiiv.com/), their fortnightly newsletter on beehiiv.

My first move was to add it to FreshRSS, which I host myself, and read it over breakfast in the Read You app on my phone. But there's no RSS feed. On beehiiv, RSS is something the publisher opts into, and they haven't. That's their call, and fair enough.

Then the lawn needed mowing. It's been hot, humid and on-and-off rainy in Queensland, so I'm mowing almost every week, and I was due before the chickens disappeared into the grass. The kids were playing nicely, so I headed out. (One of my young fellas wanted a go at pushing the mower, which is the photo up top. I did the rest.) When I mow I wear in-ear earbuds, which protect my hearing, and I listen to a podcast while I'm at it. Usually that's Darknet Diaries, but I'd run out of episodes. I had a backlog of ClearAI articles and nothing to listen to. If they were a podcast, I'd listen to them.

So I made them one. It worked well. Kokoro's voice is clear and easy to follow, and I've caught up on nearly a year of Analogue that way.

{{< figure src="antennapod.jpg" alt="AntennaPod showing the Analogue by ClearAI (audio) feed with episodes from 30 September to 9 December, each 12 to 16 minutes long" width="360" align="center" >}}

I built it in one session with Claude Code and mostly took the defaults (one voice, plain MP3s, a hand-written feed). You could pick a different voice or change any of it. Here's how it fits together.

![Pipeline diagram: newsletter, scrape on the desktop, Kokoro and ffmpeg on the home server, podcast app over Tailscale](pipeline.png)

## The pieces

1. **Scrape the posts.** With no feed to read from, a small Python script on my desktop (BeautifulSoup) pulls each post's body and saves it as JSON: title, date, URL, and a list of sections and paragraphs. It also drops what doesn't work out loud, like the "read on for" teaser, emojis, the events listings and everything after the sign-off.
2. **Narrate it.** [Kokoro](https://github.com/remsky/Kokoro-FastAPI) runs on my home server as an OpenAI-compatible speech API. A script sends it one paragraph at a time and stitches the audio together with short pauses between paragraphs and longer ones between sections.
3. **Encode and publish.** ffmpeg turns each episode into a 64 kbps mono MP3, and another script writes a `feed.xml`. Caddy serves both.
4. **Subscribe.** Point a podcast app at the feed URL. Done.

That's 22 episodes, February to December.

## Narration

Kokoro runs at about twice realtime on my server's CPU, so a 2,000-word post takes around eight minutes. No GPU needed. The call is the standard OpenAI speech endpoint:

```python
body = json.dumps({"model": "kokoro", "voice": "af_heart", "input": text,
                   "response_format": "pcm", "speed": 1.0}).encode()
req = urllib.request.Request(TTS, body, {"Content-Type": "application/json"})
pcm = urllib.request.urlopen(req, timeout=900).read()
```

I ask for raw PCM rather than WAV. Kokoro's streamed WAV output has a bogus length in its header, so if you join several of them, players get confused about how long the file is. PCM is just samples (24 kHz, 16-bit, mono), so joining is concatenation. Silence between paragraphs is a run of zero bytes, and Python's `wave` module writes the header once at the end:

```python
data.append(pcm)
data.append(b"\0" * int(24000 * gap) * 2)  # gap in seconds
...
w = wave.open(out, "wb")
w.setnchannels(1); w.setsampwidth(2); w.setframerate(24000)
w.writeframes(b"".join(data))
```

Each episode opens with a line giving the newsletter's name, the post title and the date, so you know what you're listening to.

## Encoding and the feed

```bash
ffmpeg -i post.wav -ac 1 -c:a libmp3lame -b:a 64k \
  -metadata title="..." -metadata artist="Analogue by ClearAI" post.mp3
```

64k mono is plenty for speech, and it keeps a 15-minute episode around 7 MB.

The feed is hand-written RSS with the iTunes namespace. Each item needs a stable `guid`, a `pubDate`, and an `enclosure` with the file's size in bytes:

```xml
<item>
  <title>...</title>
  <link>https://analogue-by-clearai.beehiiv.com/p/...</link>
  <guid isPermaLink="false">analogue-some-slug</guid>
  <pubDate>Tue, 09 Dec 2026 00:00:00 +0000</pubDate>
  <enclosure url="https://.../some-slug.mp3" length="7012345" type="audio/mpeg"/>
  <itunes:duration>912</itunes:duration>
</item>
```

I also set `<itunes:block>Yes</itunes:block>` so it never ends up in a directory.

## Keeping it private

This is someone else's writing, so the feed is for my own listening and nothing else. Caddy only serves it on my Tailscale network, with a check that the request comes from a tailnet address. My phone is on the tailnet, so my podcast app can reach it and nobody else can. I'm not publishing the audio or the feed. If you like the sound of this newsletter, [subscribe to it](https://analogue-by-clearai.beehiiv.com/). It's free.

## What I didn't build

It doesn't update itself. New issues come out fortnightly, and when I want them I rerun the scraper and the two scripts. I chose that on purpose. Automating it would mean a scheduled scraper that breaks when the page layout changes, and for one newsletter that's not worth it.

The same approach works for anything you can get as text and would rather hear: long blog posts, documentation, your own drafts. With a local TTS model and a static file server, a private podcast is a couple of short Python scripts.
