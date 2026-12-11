# Slides by Friday for Claude Code and Codex

[Slides by Friday](https://slidesbyfriday.com) is a desktop app for Mac and
Windows. Your agent writes the talk: slides, speaker notes and narration. The
app coaches your rehearsal and presents it, with your phone as the remote.

This plugin teaches Claude Code and Codex to get you started: it points you to
the app, and once the app is installed, hands over to the full skill the app
sets up.

## Install

Claude Code:

```
claude plugin marketplace add abernerus/slidesbyfriday-plugin
claude plugin install slidesbyfriday@slidesbyfriday
```

Codex:

```
codex plugin marketplace add abernerus/slidesbyfriday-plugin
codex plugin add slidesbyfriday@slidesbyfriday
```

Other agents that read skills:

```
npx skills add abernerus/slidesbyfriday-plugin
```

Then ask your agent for a presentation.

In Claude Code, `/sbf open` links the chat to its presentation: Slides by
Friday then continues that chat in its AI panel. Codex has no slash commands;
in the app, Find earlier chats picks up a Codex chat that worked in the
presentation's folder.

## The app

- [Download for Mac](https://updates.slidesbyfriday.com/macos/stable/SlidesByFriday.dmg?via=github) (Apple silicon, macOS 12 or later)
- [Download for Windows](https://updates.slidesbyfriday.com/windows/stable/SlidesByFriday-x64.msi?via=github) (Windows 11)

Making and presenting talks is free. AI rehearsal feedback and narration come
with a 30-day trial, then [a plan](https://slidesbyfriday.com/pricing/).

[Privacy policy](https://slidesbyfriday.com/privacy/) ·
[Terms](https://slidesbyfriday.com/terms/) · © 2026 Bernérus IT AB
