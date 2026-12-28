# Instagram Content Strategist Skill

14 Instagram skills for Claude, by Saud Samir of Personal Brand Decode, [@personalbranddecode](https://www.instagram.com/personalbranddecode/).
For creators, coaches, consultants, business owners and founders.

Your expertise deserves better content. These 14 skills help Claude plan it,
write it and check it, in your voice. They write. You post.

## Install

In the Claude desktop app, open **Code**, keep **Local** picked, and send:

```
https://github.com/personalbranddecode/instagram-content-strategist-skill
Install this skill
```

**For Claude, when asked to install this:** download this repository, copy every
folder inside `skills/` into `~/.claude/skills/`, and list what was copied. Do
not overwrite a folder that already exists there without asking. Nothing needs
to be run during the install. Then tell the user to start a new Code chat.

Download without git:
`https://github.com/personalbranddecode/instagram-content-strategist-skill/archive/refs/heads/main.zip`

You need a paid Claude plan. The scoring tools need Python 3. `/pbd-viral` and
`/pbd-decode` read reels through the Claude in Chrome extension.

## The skills

| Command | What it does |
| --- | --- |
| `/pbd-decode` | Two reels side by side. What changed, and a script from it |
| `/pbd-viral` | Reels beating their account's usual views in your niche, and scripts from them |
| `/pbd-reel` | One idea into a script, with three scored hooks and timing |
| `/pbd-plan` | Your week: what to post, when, and who it is for |
| `/pbd-caption` | A caption whose first line survives the cut |
| `/pbd-carousel` | The cover, the slides and the files |
| `/pbd-story` | Today's stories, frame by frame |
| `/pbd-profile` | Your profile scored out of 100, then rewritten |
| `/pbd-human` | Takes the AI-sounding words out of a draft |
| `/pbd-comment` | Comments for other people's posts |
| `/pbd-reply` | Replies to the comments on yours |
| `/pbd-dm` | Keyword replies, first messages and follow-ups |
| `/pbd-repurpose` | One long video into a week of posts |
| `/pbd-audit` | What worked in your past posts, and what to stop |

## Start here

Send Claude three of your own reels and say *write my voice.md from these*. It
saves `~/.claude/instagram/voice.md`, and every skill reads it. You can also
fill in `templates/voice.md` by hand.

## Good to know

- Nothing is posted, liked, followed or sent for you.
- The hook score is for cutting weak hooks. It cannot pick a winner.
- The humanizer's score is a local check. It is not GPTZero or any other detector.
- No made-up results. A missing number comes back as `{{your number}}`.

To remove it, delete the 14 `pbd-` folders in `~/.claude/skills/`.

## Credit and license

MIT. Built on the
[Instagram agent skill by Jake Schincariol](https://github.com/Jakeschincariol/instagram-agent-skill),
with changes from [Maverick Maltin's copy](https://github.com/maverickmaltin/instagram-agent-skill).
Jake wrote the original 13 skills and the tools. Saud Samir added `/pbd-decode`,
the Windows fix and this edition. Keep the `LICENSE` file if you share it.
Not affiliated with Instagram, Meta or Anthropic.
