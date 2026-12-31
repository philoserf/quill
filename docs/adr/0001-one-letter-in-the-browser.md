# One letter in the browser

Quill keeps one letter in the browser. The same slot in `localStorage` holds it through all five paragraphs and after the score is in. _Write another letter_ clears that slot. To keep the letter, download it first.

The Markdown file is the archive. You can read the letter straight through, then look below it for the dice, the score and the correspondent's answer. You can keep as many of these as you like. Quill has no way to take one back into play.

That leaves the whole game on the page. A static host can serve it, and changing browsers leaves the letter behind.

## Considered Options

- **A library of saved games.** Earlier letters would still be at hand in Quill, but the game would have to keep track of more than the one in play.
- **Accounts and sync.** A letter could follow its writer from one device to another. That would give Quill a service to run and the service a copy of the writing.
