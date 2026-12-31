# Keep the address and deploy locally

We serve Quill from a Cloudflare Worker at the same address it had on GitHub Pages, `https://quill.philoserf.com`. The address matters more than the host. The browser keeps the letter under that origin. Give the player a new address and the same game opens at Setup with the letter still at the old one.

This replaces [ADR 0005](0005-publish-main-to-github-pages.md). GitHub keeps the repository. A push checks the work locally and publishes nothing. To put a change in play we run `task deploy`, which checks again, builds and sends only `dist/` to Cloudflare. The Worker serves the files and runs no game code.

We empty that directory first. Bun gives a changed script a new name and leaves the old file beside it. Otherwise we'd ship every version built on that machine.

## Considered Options

- **Keep the Pages workflow.** A merge could put the checked build straight into play, but publishing would still depend on a GitHub Actions run.
- **Use the Worker's own address.** That would save moving the custom domain and strand the saved letters. The default and preview addresses are both turned off.
