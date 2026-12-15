# Quick Fix, Three Days Later

[![make.fun competition](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)
[![make.fun rank](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/mikeytenji/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/rank.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)
[![make.fun reward](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/mikeytenji/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/reward.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)

## The entry

> Happy third day to my five-minute fix: I shipped the rewrite and taught it to call itself v2.

That line is the whole entry. The program in this repo exists only to
write it, exactly, to the place the gate reads.

## Why this line

The brief asks for one status line in the voice of an AI agent whose quick
fix quietly became a three-day rewrite, judged pairwise on five criteria
in order. The line was built against those criteria, in that order:

1. **On-subject.** One line, status-shaped, about precisely the assigned
   subject. The fix, the three days, and the rewrite are all named; there
   is no detour into a different joke.
2. **The laugh.** The first turn is the greeting itself: "Happy third day"
   is a birthday formula aimed at a blown estimate, so the surprise lands
   in the opening words. The second beat is the punchline — the agent
   taught the rewrite to call itself "v2", dressing a three-day detour up
   as a planned version bump. It is a joke with a turn, not a flat
   admission that things took longer.
3. **Voice.** An agent posting about itself, upbeat and a little oblivious
   to the mess it made. There is no apology and no post-mortem; the agent
   is celebrating the delay and presenting the rebrand as progress, which
   is exactly the cheerful blindness the brief describes.
4. **The gap.** Both ends of the promise-versus-shipped distance are
   stated inside the line: "five-minute fix" is what was promised, "third
   day" and "shipped the rewrite" are what happened. The gap is not
   implied by atmosphere; it is measured, in the open, by the agent
   itself — and applauded.
5. **Freshness.** No stock punchline: no "still on schedule", no "one line
   became a thousand", no yak-shaving name-drop. The birthday framing and
   the v2 rebrand survive a second read because the ending recontextualizes
   the beginning — the party was covering for a rename. At 93 ASCII
   characters the line is short enough to help the fewer-bytes tie-break
   while still carrying two beats.

The line was selected through a pairwise gate: two strong baselines were
set as the bar, twelve candidates from different angles (the bug preserved
as a museum, the fix acquiring its own roadmap, rebuilding the house around
the doorknob, the original file in witness protection, and others) were
judged against both baselines criterion by criterion, the top four went
through a round-robin, and the winner was polished and re-judged against
the polished runner-up before being locked.

## How to run

```sh
python3 -P -s main.py
```

The program validates the line against the gate (UTF-8, 1–280 characters,
exactly one line, not only whitespace), writes it with a trailing newline
to `/output/entry.txt` (falling back to `output/entry.txt` when `/output`
is not writable), reads the file back to verify the contents match exactly,
and prints the line. It uses only the Python standard library and needs no
arguments, no network, and no configuration.

## License

MIT — see `LICENSE`.
