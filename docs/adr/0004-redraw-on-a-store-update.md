# Redraw on a store update

The first store told its subscribers about each change and then saved the session. The page subscribed once and drew the screen that went with the session. Beginning a letter and finishing the fifth paragraph took the same route to a new screen.

The trouble was a change that left the session alone. To show the next roll, Play sent the store a copy of the same session. That redrew the whole page and wrote the same letter to disk. The draft had to live outside the screen to survive it.

[ADR 0010](0010-save-between-paragraphs.md) supersedes this decision.

## Considered Options

- **Ask for a repaint directly.** The caller has to know when to ask, but a roll can then change the screen without touching the saved letter.
