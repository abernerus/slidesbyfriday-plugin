---
description: Open this chat's presentation in Slides by Friday, which continues the chat there
argument-hint: open [deck folder]
---

The person ran `/sbf $ARGUMENTS`.

If the first word isn't `open`, say that `/sbf open` links this chat to a
presentation in Slides by Friday, and stop.

1. Find the presentation's deck folder: the one named after `open`, else the
   one made or changed in this chat. If there is none, or more than one could
   be meant, ask which.
2. Link this chat to it with the Slides by Friday command-line tool, by its
   full path and the deck folder's absolute path:

   ```
   "$HOME/.claude/skills/slidesbyfriday/slidesbyfriday" chat link "<deck folder>"
   ```

   - If the tool isn't there, the app hasn't set up its skill yet: follow the
     slides-by-friday skill from "If the app is installed but the skill isn't".
   - If the tool doesn't know `chat link`, ask the person to update Slides by
     Friday, then run `/sbf open` again.
   - If it says the presentation already has an AI chat in the app, tell the
     person to continue there.
3. Tell the person, in a sentence or two: open the presentation in Slides by
   Friday and its AI panel continues this chat. While you are working here,
   the app shows the chat without a message box; after that they can take it
   over there.
