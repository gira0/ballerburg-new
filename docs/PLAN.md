# Plan: a new Ballerburg for the browser

Status: draft, 2026-12-24, updated with Simon's decisions on content and rules. Planning only, nothing is built here yet. The main work is still the port in
[gira0/ballerburg](https://github.com/gira0/ballerburg) ("the port" below). Statements about the port were read at commit `ed03099`.

## Goal

One web address that opens on a phone or a desktop and lets you

1. play a castle duel against the computer, also **without a network** once the game has loaded;
2. play **against another person** within a few taps: send a link, or press "Quick match".

No installation and no account. Until our own content exists (step 4), each player brings the original game's files once.

**The first version is a 1:1 copy of the 2001 game in the browser** (decided by Simon, 2026-12-24). Changes to rules, look and match length come after
it, one at a time, so we can always compare with the original.

Not goals for the first version: native apps, ranked play and new rules.

## What 1:1 means for this repository

The 1:1 copy is what the port is already building. Making a second one here would be double work. So:

- **The port** finishes the copy: rules, computer opponent, campaign, menus, battle screen, sounds and videos.
- **This repository** takes the finished port and adds what the original never had: easy loading, phone screens, invite links and quick match. Then it
  goes its own way.

"1:1" covers rules, numbers, content, menus and look. These differ from the start, because a browser or a phone needs it: touch controls, screen sizes other than
the original's, and online play over our relay instead of the original's LAN protocol.

## Content: original first, our own later

**Decided by Simon, 2026-12-24:** the new game starts with the resources of the 2001 game. Our own, modernised ones replace them later.

This saves the largest piece of work at the start: models, textures, sounds, levels and castles are there, and the port reads them already.

The port's way of getting them into the browser is too hard for a phone. A player converts the game on a computer and picks several
folders, about 426 MB without videos ([measured](https://github.com/gira0/ballerburg/blob/main/notes/P8.5fd-keep-picked-files.md)).
So the new game gets a **pack file**:

- A tool turns a copy of the game into one file with everything the game needs, with compressed sound and videos as a separate, optional file.
- The player opens that file once on the phone or desktop. The browser keeps it for offline play.
- Our own content later has the same pack format, so it can replace the original's part by part.

**Limit while original files are in use:** the pack is made from each player's own copy. It is not in this repository, which is public, and not on a
public address. The reason is under "Rights". Play from a link, with nothing to supply, therefore comes with our own content in step 4, or
earlier with written permission from the rights holder.

## Choices for Simon

The recommendations are what the rest of this plan assumes. Choices 1 and 2 are made. The others can wait until step 2.

| # | Choice | Options | Recommendation |
|---|---|---|---|
| 1 | Where does the content come from? | The original's resources, our own, or both in turn. | **Decided:** the original's first, our own later. |
| 2 | How close to the 2001 rules? | Exact, tuned, or new. | **Decided:** a 1:1 copy first, then changes from there. |
| 3 | Name | Keep "Ballerburg" or choose a new one. | **A new name** before anything is public. A search of the German register for "Ballerburg" found nothing (Simon), so keeping it may be possible; the EU register is not checked. "Ballerburg-new" is a working title. |
| 4 | Who is it for? | You and friends, or the public. | **Friends first.** Going public adds legal review, a privacy notice, moderation of player names and running costs. |
| 5 | How is the match core shared? | **A** used from the port at a fixed commit. **B** copied here once. | **A until our rules differ, then B.** Two copies from day one would mean fixing each bug twice. |
| 6 | Where does the online server run? | A hosted service such as Cloudflare Durable Objects, a small rented server, or your own machine. | **Decide in step 2.** The relay is small and runs on plain Node.js today, which suits a rented server without changes. |

## What we can reuse from the port

| Part | State in the port | Use here |
|---|---|---|
| Match core, `port/src/sim/` | Real-time match with buildings, weapons, economy, repair, research, spells and round end. Same seed and orders give the same state on every tick. A tick takes 0.04 to 0.08 ms on average. | **Reuse unchanged** for the copy. Levels, castles and shot values come from the pack. |
| Computer opponent, `cpu*.ts`, `sim/cpu.ts` | Builds, buys, repairs, researches and aims, with 10 levels of strength. | **Reuse unchanged** for the copy; retune only after rule changes. |
| Network play, `port/server/`, `port/src/net/` | 2 to 4 players in lockstep over a relay, with a room list, hash checks and return to a match within 60 s ([spec](https://github.com/gira0/ballerburg/blob/main/docs/spec/network.md)). | **Reuse the protocol.** Add invite links, quick match and protection against abuse. |
| Offline start, `port/web/sw.js` | Installable; starts without a network after one visit. | **Reuse the approach**, and add our content to the cache. |
| 3D drawing, `port/src/render/` | Own WebGL 2 code without a library. At most about 420 draw calls and 181,000 triangles in the measured matches. | **Reuse**, including the loaders for the original formats. A loader for a common format such as glTF comes with our own models. |
| Touch controls | Aim, fire and buy by touch; tested with emulated phones only. | **Use as a lesson, design anew.** The port's pages serve many testing needs. |
| Menus, campaign, speech, videos | Work with the original's files; some parts are still in progress. | **Reuse.** They belong to a 1:1 copy. The menus need a phone layout. |

The stack stays the same: TypeScript, WebGL 2, Node.js for the server.

## How it should work

### Phone and desktop
- One page and one set of rules. The layout adapts: thumb controls at the edges on a phone, mouse and keyboard on a desktop.
- The phone comes first in every design decision, because a desktop layout rarely shrinks well.
- Match lengths are the original's at first. Shorter matches of 5 to 10 minutes for phones are a candidate for the first change after the copy.
- Proposed limits, to be checked on real devices: the original pack without videos under **200 MB**
  (the port's files are 426 MB today); with our own content, playable after a first
  download of **10 MB** and everything within **40 MB**; 30 frames a second on a mid-range phone and 60 on a desktop.

### Offline
- The first visit stores the program, and opening the pack file stores the content. The page says clearly when it is "ready for offline play".
- Solo play never contacts a server. Progress is kept on the device, with export and import instead of accounts.
- Browsers can delete stored data. Safari is known for doing so after about a week without use, with an exception for pages added to the
  Home Screen. We offer that step to the player and test it on a real iPhone.

### Online
- **Invite link first.** Tap "Play with a friend", share the link, and the match starts when the friend opens it. A friend without a
  pack is asked to open one first. This works even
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
- A **content pack** holds models, textures, sounds, levels and number tables, with a version and a fingerprint. Players in one match
  need the same fingerprint. Program and content stay separate.
- The first pack holds all of the original's levels, castles, buildings and weapons.
- Our own files, once they come, each get an entry with author, source and licence. They are made new, not traced or edited from the original.

## Order of work

Each step ends with something to try. The next one starts only when its test is passed.

| Step | Result | Done when |
|---|---|---|
| 0. Finish the copy | The port plays like the original, in gira0/ballerburg | All missions and free-play modes can be played to the end, and the open comparisons with the original are done or listed |
| 1. One file, any device | The port runs here from one pack file, with phone layouts | A mission and a free-play match run on a real iPhone, a real Android phone and a desktop, in flight mode |
| 2. Play a friend | Invite link, server, return to a match | A phone and a desktop on different networks finish ten matches in a row, with one screen lock in each |
| 3. Our own way | First rule changes, for example a short mode, beside the original rules | Three people who do not know the project finish a match without help |
| 4. Our own look | Modernised content of our own replaces the original's | Within the size and speed limits, and every file has its licence entry |
| 5. Open up | Name, quick match, public address | The questions under "Rights" are answered |

Our own art starts after step 3, because art for rules that change later is lost work.

**When to start:** step 0 is running now as the main work. A trial of the pack file and of a real phone can come earlier: it does not depend on the last details of
the rules, and it shows early whether the full game fits on a phone.

## Rights (not legal advice)

- **The 2001 game** is by Ascaron, which was dissolved in 2009. Kalypso bought most of its brands; we found no source that says who holds the rights to
  Ballerburg today.
- **What the empty register tells us.** It covers trademarks, so it helps with the *name*. Copyright in pictures, models, sounds and
  texts is not registered in Germany. It does not end with an insolvency: it is sold with the company or stays with the authors, and lasts until 70 years after
  the last author's death. Nobody pursuing it lowers the practical risk but gives no permission.
- **So:** using the resources from one's own copy while we build is the plan. Handing them out to others needs permission. Asking Kalypso is a
  cheap first step, and a yes would allow play from a link much earlier.
- **An older Ballerburg exists.** Eckhard Kruse wrote it for the Atari ST in 1987 and released it with source code as public domain. According
  to Wikipedia, Ascaron used the name without his endorsement. His game is a clean source for the basic idea of two castles and cannons. It says
  nothing about the right to use the *name*, nor about the 2001 game.
- **The port's code** contains rule numbers read from the 2001 program, such as prices and reload times, and its logic was written from notes on that program. Own
  art does not change that. Before a public release, set our own numbers and ask a lawyer about the rest.
- **This repository** has no licence yet. The port's code is MIT.

## Risks

| Risk | What we do about it |
|---|---|
| Our own art never gets made | The game then stays limited to people with their own copy. Choose a simple style early; free packs (for example CC0) may cover part of it. |
| The pack is too big for a phone | Step 1 measures it; then load levels one by one or use smaller textures. |
| Too complex for a phone | The copy shows where it hurts; a simpler phone mode follows in step 3. |
| Empty waiting room | Invite links first, computer opponent while waiting. |
| Two devices compute different results | The hash check already stops such a match. In step 2, compare Chrome, Safari and Firefox on the same recorded match. |
| It takes time away from the port | Nothing starts here until you say so. |

## Server cost, rough estimate

One relay object per match on Cloudflare's free plan, at 128 MB of memory and a limit of 13,000 GB-seconds a day, allows about **57 matches of
30 minutes a day** (225 GB-seconds each). The paid plan starts at 5 USD a month. The limits come from a web search and must be checked again
in step 2. The relay would also have to be adapted to that service.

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
