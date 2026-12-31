# Set aside an unreadable letter

Quill sets aside a letter it can't open. A missing paragraph list once left the page unable to draw the letter on any reload. Clearing the slot got the player back to Setup at the cost of what might be the only copy.

We check the fields the screens read and look up the character, skill and scenario before play resumes. A missing scenario gets the same treatment as broken JSON. So does _Start a new letter_ if the first screen still fails to draw.

There's room for one backup, under `quill.session.v1.corrupt`. We keep the first on the judgment that it's the one the player is most likely to want. While it's there, the next rejected letter is lost. Getting the first one back takes a look in the browser's developer tools.

## Considered Options

- **Check only that the JSON parses.** A perfectly readable object can still lack the paragraphs.
- **Replace the backup each time.** We did this at first. A second failure could wipe out the letter we had just rescued.
