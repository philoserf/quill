# Write scenarios in TypeScript

The four scenarios are TypeScript constants. This replaces [ADR 0003](0003-check-scenario-json-at-startup.md). Once the files travelled with the game there was nothing coming in from outside to warrant a second description of a scenario in the loader. A misspelled kind of rule now fails the type check before the page ships.

Each correspondent supplies four endings. The scores that earn them belong to the game. We used to write 0, 5, 8 and 11 into every scenario, check that nobody had changed them, then sort them to score a letter.

The tests still count the words. The old loader accepted an ink pot of four pairs, which left the player with no way to begin the fifth paragraph. TypeScript would accept it too.

## Considered Options

- **Keep the JSON validator.** It could check files supplied by a player. Quill has no such files, and every new kind of rule had to be described twice.
- **Keep the thresholds with the endings.** That would let one correspondent be harder to please than another, a liberty the loader expressly forbade.
