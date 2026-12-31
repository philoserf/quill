# Check scenario JSON at startup

Quill read each scenario as JSON and checked it before offering it to the player. A rule it didn't recognise stopped the game there. Otherwise a new supplement could appear to work while its rules had no effect on the dice.

At first Quill fetched a list of files and then each file in turn. Bun's development server answered the request for the list with the page itself. We brought the JSON into the bundle and kept the checks. That left every player checking the same four files on every start.

[ADR 0009](0009-write-scenarios-in-typescript.md) supersedes this decision.

## Considered Options

- **Fetch the files at play time.** A host could change the list independently of the script, but the same paths had to work on the development server.
- **Import the files at build time.** This worked on both hosts and let Setup open without waiting for a request. Changing a scenario took a build.
