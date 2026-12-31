# Publish main to GitHub Pages

A push to `main` checked Quill, built the page and published it to GitHub Pages. The site needed only the files Bun produced. GitHub Actions could make those files from a clean checkout and send the same build on to Pages.

A push was also a decision to publish. Once we checked pull requests as well, two workflows could check the same push. We folded them together and put successive builds in order so an earlier one couldn't publish last.

[ADR 0012](0012-keep-the-address-and-deploy-locally.md) supersedes this decision.

## Considered Options

- **Separate check and deploy workflows.** Pull requests could run just the checks, but both workflows ran on a push to `main`.
- **Deploy by hand.** The workflow also allowed a manual run. Making that the only way to publish would leave the site where it was until someone ran it.
