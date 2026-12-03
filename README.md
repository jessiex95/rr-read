# RR Story

An iPad picture-book app for early readers — four read-aloud stories, made to be read together.

Built for my kids — optimized for their iPad screen size.

**Read it:** https://jessiex95.github.io/rr-read/

## The stories

Four stories at about a level-2 reading level: *Two Leaders*, *Splash Day*, *Mango's Day*, and *The Blanket Fort*.

## Where the stories come from

The stories and illustrations are AI-written and AI-illustrated — but the storylines are ours. My kids and I direct them, starting from their real days: school, play, the dog, blanket forts.

They're written for their reading level, on purpose. The goal isn't a lesson — it's reading that feels easy and fun, and a bedtime we all end up laughing through together.

## How it works

- Tap any word to hear it; tap the speaker to hear the whole page read aloud, with phrase pauses and natural pacing
- Swipe or use the arrows to turn pages
- Progress is saved on the iPad
- Single self-contained `index.html` — no build step, designed for a 1194×834 iPad-landscape stage

## Put it on an iPad

Open the site in Safari → Share → **Add to Home Screen**. It opens full screen with the RR Story icon.

For a more natural voice: Settings → Accessibility → Spoken Content → Voices → English → download **Ava (Premium)** or **Zoe (Premium)**.

## Add a story

Stories live in the `BOOKS` array in `index.html`. Each page has `t` (lines of text) and `s` (which scene pieces to draw).
