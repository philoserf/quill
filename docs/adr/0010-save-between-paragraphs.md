# Save between paragraphs

Quill saves when a letter begins and when the player commits a paragraph. The play screen keeps the draft and redraws itself as often as it needs to. Committing brings up a fresh screen with a fresh draft, or the score.

This replaces [ADR 0004](0004-redraw-on-a-store-update.md). We once had to clear the draft just before telling the store about a paragraph. Do it just after and the player saw the end of the same paragraph again until they reloaded. Now the draft goes away with the screen that owned it.

Reload halfway through a paragraph and you lose the writing and the rolls. You also get back a skill spent in that paragraph.

## Considered Options

- **Resume at the last keystroke.** The original design called for saving the draft after a pause of 200 milliseconds. The store had the timer, but the textarea never used it. Resuming there would also mean saving the phase and the dice already thrown.
- **Keep the draft outside the screen.** It survived a redraw of the whole page, but we had to tell when it belonged to a previous letter and when to clear it.
