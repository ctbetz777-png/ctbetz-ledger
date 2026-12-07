# CTBetz Ledger

Every play the CTBetz labs post on [ctbetz.com](https://ctbetz.com), written here when it goes up on the site and
again when it is graded. Anyone can check that a play was public before its game started.

- **Every posted play, every tier** (PLAY, LEAN, TRACKING), the same plays the site's boards show.
- **Each lab is its own record.** Nothing here adds one lab's results to another's. The labs run under different
  status words and stakes, so a combined number would mean nothing.
- **Nothing beyond the site.** Every field here is on ctbetz.com already: on a lab's board, or on
  [ctbetz.com/performance](https://ctbetz.com/performance/).

## What is here

| Path | What it holds |
| --- | --- |
| `labs/<lab>/posted/<date>.json` | Every play the lab's board showed for that date (Eastern time), one play per line, earliest start first. A play is added the first time the board shows it. |
| `labs/<lab>/performance.json` | The lab's graded record, the same file [ctbetz.com/performance](https://ctbetz.com/performance/) reads, copied byte for byte. |

Each play in a `posted` file:

| Field | Meaning |
| --- | --- |
| `id` | A stable id for the play. Search the history for it to find the commit that first added it. |
| `matchup`, `pick`, `line` | The game, the play exactly as the board wrote it, and the number in it (null when it has none) |
| `market`, `event` | What the play is on, and the event or round when the board shows one |
| `tier` | PLAY, LEAN or TRACKING, as posted |
| `price`, `book` | The American price the play was posted and graded at, and the US sportsbook it came from |
| `start` | Scheduled start, Eastern time (null = time to be announced) |
| `locked_at` | When the lab locked the play, to the minute, as the board shows it (null when the board shows none) |
| `in_record` | `false` = the board marks the play "not in the record". It is posted and graded all the same. |
| `result`, `units` | Win, loss, push or void (W / L / P / V) and the units won or lost, once the board grades it |

The file's `status` is the lab's status word when the file began. **SHADOW** = paper plays: no money is staked while
the lab builds its record, and its numbers are not a betting record. **LIVE TEST** = small real stakes: a public test,
not proven.

## How a play gets here

A program reads the site about every 10 minutes. When a lab's board shows a play this ledger does not have yet, the
program adds it to that date's file and pushes one commit. When the board grades the play, its `result` and `units`
are filled in on the same line. The posted fields (pick, line, price, book, tier, start, locked_at) are written once
and never edited. Nothing is deleted, and the history here is never rewritten.

## How to check that a play was posted before its game

1. Find the commit that first added the play:
   `git log --reverse --format='%H' -S '<id>' | head -1`
2. Find when GitHub received that commit. **Don't go by the dates inside a commit:** whoever makes a commit sets
   them. Go by GitHub's own record of the push: this repository's Activity page
   (`https://github.com/ctbetz777-png/ctbetz-ledger/activity`) or
   `gh api repos/ctbetz777-png/ctbetz-ledger/activity`, which list every push with the commit it moved `main` to
   and the time GitHub recorded it. Each run pushes one commit, so that commit is the push. Independent archives of
   GitHub's public event stream (GH Archive, for one) keep those pushes too.
3. Compare that time with the play's `start`. A push before the start means the play was public before the game.

## What this proves, and what it doesn't

It proves one thing: **a play whose first commit reached GitHub before the game started was public before the game
started.** GitHub stamps that time, not us.

It does not prove:

- **`locked_at` on its own.** It is our own time stamp. The push time is the independent part, and it is always
  later than `locked_at`: a play reaches this ledger only after it is on the live board, and the program runs about
  every 10 minutes, less often if the computer running it is off.
- **Anything about a play first pushed after its start.** Check every play's push time against its start yourself.
  Some plays lock minutes before their start and will land after it.
- **Plays from before this ledger began.** They are in `performance.json` with their results, and with no timing
  proof. The first commit here is where the timing record starts.
- **That every play is here.** A play reaches this ledger only after it reaches the live board. One taken down
  within minutes of going up could be missed. Nothing in this repository is ever removed.
- **That the price was there for everyone, or for any amount.** SHADOW plays are paper plays.

## Responsible gambling

21+ only. Nothing here is betting advice, and no result here is a promise of any future result. Gambling problem?
Call 1-800-GAMBLER or 1-800-MY-RESET.

## Retired labs

- `labs/college/` (College) is frozen after 2026-12-19. College split into NCAAF, NCAAM and NCAAW, each its own lab with its own files from the split on (`labs/ncaaf/`, `labs/ncaam/`, `labs/ncaaw/`). Nothing under `labs/college/` is written again, edited or deleted. Each new lab's `performance.json` carries its league's full graded record, plays from before the split included; the timing proof for those plays is in `labs/college/posted/`.
