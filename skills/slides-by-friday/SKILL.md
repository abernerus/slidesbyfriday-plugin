---
name: slides-by-friday
description: Gets a person started with Slides by Friday, the desktop app where Claude Code or Codex writes a talk's slides, notes and narration, and the app rehearses and presents it with a phone as the remote. Use when someone wants a talk made, rehearsed or presented and the slidesbyfriday skill isn't installed. Not for a .pptx, Keynote or Google Slides file, or a speech written as text only.
---

# Slides by Friday

Slides by Friday is a free desktop app for Mac and Windows. You write the
person's talk as an HTML deck with its own command-line tool; the app plays it,
coaches the rehearsal and presents it, with their phone as the remote.

## If the full skill is installed, use it

The app installs its own `slidesbyfriday` skill, with the command-line tool
beside it, the first time the person picks Claude Code or Codex in the app.
Look for it:

- Claude Code: `~/.claude/skills/slidesbyfriday/SKILL.md`
- Codex and other agents: `~/.agents/skills/slidesbyfriday/SKILL.md`

If it is there, read that file and follow it for the whole task. It replaces
this one.

## If the app is installed but the skill isn't

The app is at `/Applications/Slides by Friday.app` or `~/Applications/Slides by Friday.app` on a Mac, or under
`%LOCALAPPDATA%\Programs\Slides by Friday` on Windows. Ask the person to open
it, choose **Create with AI** and pick Claude Code or Codex. That installs the
skill. Then continue with their request.

## If the app isn't installed

Tell the person what it does in a sentence or two, and give them the download
for their computer. They install it themselves; don't download or run the
installer for them.

- Mac with Apple silicon, macOS 12 or later:
  https://updates.slidesbyfriday.com/macos/stable/SlidesByFriday.dmg?via=plugin
- Windows 11:
  https://updates.slidesbyfriday.com/windows/stable/SlidesByFriday-x64.msi?via=plugin
  (If Windows warns about an unrecognized app, choose More info, then Run
  anyway.)
- More, with pricing and help: https://slidesbyfriday.com

Making and presenting talks is free and needs no account. AI rehearsal
feedback and narration use a free 30-day trial, then a paid plan.

Meanwhile, help them shape the talk itself: who it's for, the one point it
should make, and an outline of five to ten slides. When the app is ready, that
outline becomes the first draft.
