---
name: pbd-decode
description: >-
  Saud Samir's side-by-side decode. Takes two real reels on the same topic, one
  that took off and one that did not, finds what changed between them, and
  turns that into a rule and a script the user can film. Use when the user says
  "decode these two reels", "why did this one get more views", "compare these
  reels", "same hook different views", "side by side", "bad vs good", or wants
  a breakdown reel built on two real examples.
---

# pbd-decode

Two reels. One big gap in views. What changed?

This is the Personal Brand Decode format by Saud Samir (@personalbranddecode).
Other skills in this pack write from formulas. This one writes from a
comparison.

## Get the pair

1. Read `~/.claude/instagram/voice.md` if it exists. The script has to sound
   like the user.
2. If the user gave two reels, use them. If not, look in
   `~/.claude/instagram/swipe.md`, or find a pair in the user's own Chrome the
   way `/pbd-viral` does: read only, never like, follow, comment, DM or post.
3. Pick a pair that is as alike as possible. In this order:
   - same creator, same topic
   - same creator, same format
   - same topic, two creators of a similar size
   Two creators of very different sizes is a bad pair. The audience explains
   the gap, not the reel. Say so and look for another.
4. Aim for a gap of 3x or more. Write down both view counts, both links, both
   post dates and the day you checked.

## Compare them

Go in the order a viewer meets them. Quote what is there. Do not guess at
anything you could not see or hear; write "not seen".

| look at | reel A | reel B |
| --- | --- | --- |
| first frame: what moves, what is on screen | | |
| first line, word for word | | |
| the promise: can you picture it? | | |
| when the payoff lands | | |
| the ask | | |

Then name **one** difference: the earliest one that a stranger would notice.
Two at most. A list of nine differences teaches nobody anything.

## Be straight about it

Two reels show a difference, not a cause. Timing, luck and who Instagram showed
it to all count. Write "here is what changed", never "this is why it got a
million views". Check the counts again on the day of filming. Never make up a
view count, a reel or a result, and never mock the creator of the smaller one.

## Write the script

25 to 40 seconds, in this shape:

```
THE GAP       Same creator. Same topic. {views A} vs {views B}.
REEL A        its first line, quoted short
REEL B        its first line, quoted short
WHAT CHANGED  one difference, in plain words
THE RULE      one line the viewer can use today
YOUR TURN     send them to their own last reel
THE ASK       one ask, and only one
```

Short, flat statements. Numbers first. No hype words.

Then run it through the pack:

1. Score three versions of the first line with `hookscore.py` in the
   `pbd-reel` folder next to this one.
2. Time it with `beats.py` in the same folder.
3. Clean it with `/pbd-human`.

## Hand back

1. The filled comparison table, with both links and the date checked.
2. The script in a fenced block.
3. On-screen text: both reels side by side with a view count under each, then
   one card per beat, six words or fewer.
4. One line on how alike the pair really is, and what else could explain the
   gap.

End with: `Reply "yes" to log it, or tell me what to change.` On yes, add the
date, "decode" and the first line to `~/.claude/instagram/log.md`. Never post
anything. The user films it and posts it.
