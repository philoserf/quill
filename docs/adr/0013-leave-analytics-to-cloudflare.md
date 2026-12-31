# Leave analytics to Cloudflare

Quill ships no analytics script. If we count page views, Cloudflare adds the beacon as it serves the page. We put the tag in the page ourselves on GitHub Pages and took it out again when we arranged for Cloudflare to proxy the site. With both in place, one visit would count twice.

That leaves a question the checkout can't answer. To find out whether the live page counts visits, look at the Cloudflare settings.

## Considered Options

- **Keep the tag in the page.** It would be easy to see which beacon we shipped, but we'd have to make sure Cloudflare never supplied a second copy.
