# Plan: a new Ballerburg for the browser

Status: first draft, 2026-12-24. Planning only, nothing is built here yet. The main work is still the port in
[gira0/ballerburg](https://github.com/gira0/ballerburg) ("the port" below). Statements about the port were read at commit `ed03099`.

## Goal

One web address that opens on a phone or a desktop and lets you

1. play a castle duel against the computer, also **without a network** once the game has loaded;
2. play **against another person** within a few taps: send a link, or press "Quick match".

No installation, no account and no game files to supply.

Not goals for the first release: the campaign, videos, native apps, ranked play, and matching the 2001 game exactly.

## The main problem: the game's content

The port already plays matches in the browser, solo and over a network. It cannot become this game as it is, because it
ships no content. Each player must own the 2001 game, convert it with our tools on a computer and then pick the folders
in the browser: about 426 MB without videos
([measured](https://github.com/gira0/ballerburg/blob/main/notes/P8.5fd-keep-picked-files.md)). On a phone, the converted folder
must be copied over first. That rules out "send a friend a link".

The original pictures, models, sounds, texts and levels are not ours to distribute, so hosting them for the players is not a way out.
The new game needs **its own content**. This is the largest part of the work, larger than the code.

## Choices for Simon

The recommendations are what the rest of this plan assumes. Choices 1 and 2 are needed before any work starts.

| # | Choice | Options | Recommendation |
|---|---|---|---|
| 1 | Where does the content come from? | **A** our own art, sound and levels. **B** each player's own game files, as in the port. **C** a licence from the rights holder. | **A.** Only A and C allow play from a link. B stays available in the port. C can be tried alongside, but the rights holder is not known (see "Rights"). |
| 2 | How close to the 2001 rules? | **A** start from the port's match rules, then tune for short matches. **B** the exact original rules. **C** a new design. | **A.** The match core is written and tested. Exactness matters in the port; here a match should fit a phone session. |
| 3 | Name | Keep "Ballerburg" or choose a new one. | **A new name** before anything is public. "Ballerburg-new" is a working title. |
| 4 | Who is it for? | You and friends, or the public. | **Friends first.** Going public adds legal review, a privacy notice, moderation of player names and running costs. |
| 5 | How is the match core shared? | **A** used from the port at a fixed commit. **B** copied here once. | **A until our rules differ, then B.** Two copies from day one would mean fixing each bug twice. |
| 6 | Where does the online server run? | A hosted service such as Cloudflare Durable Objects, a small rented server, or your own machine. | **Decide in step 3.** The relay is small and runs on plain Node.js today, which suits a rented server without changes. |

## What we can reuse from the port

| Part | State in the port | Use here |
|---|---|---|
| Match core, `port/src/sim/` | Real-time match with buildings, weapons, economy, repair, research, spells and round end. Same seed and orders give the same state on every tick. A tick takes 0.04 to 0.08 ms on average. | **Reuse.** Numbers that come from the game's files today (levels, castles, shot values) must come from our own content. |
| Computer opponent, `cpu*.ts`, `sim/cpu.ts` | Builds, buys, repairs, researches and aims, with 10 levels of strength. | **Reuse**, then retune after rule changes. |
| Network play, `port/server/`, `port/src/net/` | 2 to 4 players in lockstep over a relay, with a room list, hash checks and return to a match within 60 s ([spec](https://github.com/gira0/ballerburg/blob/main/docs/spec/network.md)). | **Reuse the protocol.** Add invite links, quick match and protection against abuse. |
| Offline start, `port/web/sw.js` | Installable; starts without a network after one visit. | **Reuse the approach**, and add our content to the cache. |
| 3D drawing, `port/src/render/` | Own WebGL 2 code without a library. At most about 420 draw calls and 181,000 triangles in the measured matches. | **Partly.** Drawing, camera and effects can stay; the loaders for the original formats are replaced by one for a common format such as glTF. |
| Touch controls | Aim, fire and buy by touch; tested with emulated phones only. | **Use as a lesson, design anew.** The port's pages serve many testing needs. |
| Menus, campaign, speech, videos | Built around the original's texts and media. | **Leave out.** |

The stack stays the same: TypeScript, WebGL 2, Node.js for the server.

## How it should work

### Phone and desktop
- One page and one set of rules. The layout adapts: thumb controls at the edges on a phone, mouse and keyboard on a desktop.
- The phone comes first in every design decision, because a desktop layout rarely shrinks well.
- Aim for a match of 5 to 10 minutes. The original's economy modes run far longer.
- Proposed limits, to be checked on real devices: playable after a first download of **10 MB**, everything within **40 MB**,
  30 frames a second on a mid-range phone and 60 on a desktop.

### Offline
- The first visit stores the program and one complete content set. The page says clearly when it is "ready for offline play".
- Solo play never contacts a server. Progress is kept on the device, with export and import instead of accounts.
- Browsers can delete stored data. Safari is known for doing so after about a week without use, with an exception for pages added to the
  Home Screen. We offer that step to the player and test it on a real iPhone.

### Online
- **Invite link first.** Tap "Play with a friend", share the link, and the match starts when the friend opens it. This works even
  if nobody else is online, which will be the normal case at the start.
- **Quick match second.** One queue. While you wait you play the computer, and the match starts when somebody arrives.
- **Guests only.** A name and no login. Accounts would only be needed for rankings.
- **Same version for both.** Players must run the same rules and content version; the server refuses others and the page updates itself.
- **Phones lose the connection** when the player switches apps or locks the screen. The 60 s return window covers short breaks; a duel
  should also show "opponent is away" and end fairly after that.
- **Delay.** Orders travel in packets every 0.52 s, so a tap needs an instant visible answer even though the shot leaves later. We should
  also try shorter packets.
- **Cheating.** Both devices know the whole match and the relay does not judge orders. That is fine among friends. For rankings, the server
  could replay a finished match: by the tick times above, 30 minutes of play need about 2.3 s of computing.

### Content
- A **content pack** is a folder of our own models, textures, sounds, levels and number tables, with a version and a fingerprint.
  Program and content are separate, so the first pack can be plain blocks and later ones good-looking.
- Smallest set for a first playable game: 1 map, 2 castle layouts, 4 weapons, 6 buildings, 1 computer opponent and about 15 sounds.
- Every file gets an entry with author, source and licence. Nothing derived from the original's files goes in, also not as a
  placeholder.

## Order of work

Each step ends with something to try. The next one starts only when its test is passed.

| Step | Result | Done when |
|---|---|---|
| 0. Decide | Choices 1 and 2 | Recorded in this file |
| 1. First duel | The match core with a block-graphics pack: one map, solo against the computer, offline | It runs on a real iPhone, a real Android phone and a desktop, in flight mode, with nothing from the original game |
| 2. Is it fun? | Short-match rules and phone controls | Three people who do not know the project finish a match without help |
| 3. Play a friend | Invite link, server, return to a match | A phone and a desktop on different networks finish ten matches in a row, with one screen lock in each |
| 4. Looks and sound | The real content pack | Within the size and speed limits, and every file has its licence entry |
| 5. Open up | New name, quick match, public address | The questions under "Rights" are answered |

Step 2 comes before the expensive art on purpose: art for rules that change later is lost work.

**When to start:** after the port's match core has settled. Open work there still changes it, for example flying weapons and the computer's
spells. Step 1 would otherwise chase a moving target.

## Rights (not legal advice)

- **The 2001 game** is by Ascaron. The company was dissolved in 2009 and Kalypso bought most of its brands, but we found no source that says who
  holds the rights to Ballerburg today. The next places to look are the DPMA trademark register and Kalypso itself.
- **An older Ballerburg exists.** Eckhard Kruse wrote it for the Atari ST in 1987 and released it with source code as public domain. According
  to Wikipedia, Ascaron used the name without his endorsement. His game is a clean source for the basic idea of two castles and cannons. It says
  nothing about the right to use the *name*, nor about the 2001 game.
- **The port's code** contains rule numbers read from the 2001 program, such as prices and reload times, and its logic was written from notes on that program. Own
  art does not change that. Before a public release, set our own numbers and ask a lawyer about the rest.
- **This repository** has no licence yet. The port's code is MIT.

## Risks

| Risk | What we do about it |
|---|---|
| Nobody makes the art | Step 1 and 2 need none. Choose a simple style early; free packs (for example CC0) may cover part of it. |
| Too complex for a phone | Fewer buildings and weapons than the original; step 2 decides. |
| Empty waiting room | Invite links first, computer opponent while waiting. |
| Two devices compute different results | The hash check already stops such a match. In step 3, compare Chrome, Safari and Firefox on the same recorded match. |
| It takes time away from the port | Nothing starts here until you say so. |

## Server cost, rough estimate

One relay object per match on Cloudflare's free plan, at 128 MB of memory and a limit of 13,000 GB-seconds a day, allows about **57 matches of
30 minutes a day** (225 GB-seconds each). The paid plan starts at 5 USD a month. The limits come from a web search and must be checked again
in step 3. The relay would also have to be adapted to that service.

## Sources

- Port: [stack](https://github.com/gira0/ballerburg/blob/main/notes/P8.1-stack-choice.md),
  [licence boundary](https://github.com/gira0/ballerburg/blob/main/notes/P8.0-clean-room-licence.md),
  [touch](https://github.com/gira0/ballerburg/blob/main/notes/P8.7b-touch-controls.md),
  [offline](https://github.com/gira0/ballerburg/blob/main/notes/P8.7c-offline-package.md),
  [speed](https://github.com/gira0/ballerburg/blob/main/notes/P8.7d-speed.md)
- Read as search summaries only, not opened: [Ballerburg](https://en.wikipedia.org/wiki/Ballerburg) and
  [Ascaron](https://en.wikipedia.org/wiki/Ascaron) on Wikipedia, [Kalypso's purchase](https://mcvuk.com/development-news/kalypso-acquires-ascaron-assets/),
  [Safari storage](https://webkit.org/blog/14403/updates-to-storage-policy/),
  [Safari connections in the background](https://developer.apple.com/forums/thread/716118),
  [Cloudflare prices](https://developers.cloudflare.com/durable-objects/platform/pricing/)
