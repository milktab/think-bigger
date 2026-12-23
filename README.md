# think-bigger and scout

Two skills for Claude Code that help you stop settling for less than is possible.

People ask only for what sounds reasonable. Claude says "can't", "too slow" or "not worth it" from habit. Often neither one has checked.

## think-bigger: you have a goal

```
/think-bigger I want new users to get it in their first minute
```

It finds the result you're really after, asks how it *knows* each "can't" is true, and tries the doubtful ones in throwaway copies. You get three routes, one of which should sound unreasonable, with small rough proofs to look at. Everything is marked **tried**, **read** or **guess**.

A proof that fails counts too: it turns "it can't" into "I tried, and here's why it can't".

## scout: you don't have a goal, you want a surprise

```
/scout
/scout the onboarding
```

You can't ask for what you don't know exists. The scout reads your project, looks at what's newly possible or overlooked, and brings back **one** idea with a small demo. Coming back with nothing is allowed. If you don't keep anything three runs in a row, it tells you to turn it off.

## Install

In a terminal, with Claude Code installed:

```
claude plugin install think-bigger --marketplace milktab/think-bigger
```

Or type this inside a Claude Code session:

```
/plugin install think-bigger --marketplace milktab/think-bigger
```

Then start a new session. Both skills work in every project on that computer.

If it doesn't know `--marketplace`, update Claude Code first (`claude update`).

**While this repo is private,** you need to be invited to it, and signed in to GitHub with git on that computer. If the install can't reach the repo, that's the usual reason.

**Using them:** say "think bigger" or "run the scout", or type `/think-bigger:think-bigger` and `/think-bigger:scout`.

**Updating:**

```
claude plugin marketplace update milktab
claude plugin update think-bigger@milktab
```

**By hand instead:** copy the two folders inside `skills` into `~/.claude/skills/` (on Windows, `C:\Users\<you>\.claude\skills\`). Then the commands are just `/think-bigger` and `/scout`. Pick one way or the other, or you'll have each skill twice.

## Good to know

- **They use a lot of tokens.** The first real runs took over 200,000 each. Save them for real questions.
- **They don't touch your real work.** They're told to work in a scratch folder and wait for you to pick. These are instructions, not a lock, so keep your usual permission settings on.
- **They keep a short log** (`ThinkBigger_Log.md`) in each project's notes, so an idea you turned down doesn't come back.
- **They can't prove fun or taste.** They'll make something you can react to, and say what test would settle it.
