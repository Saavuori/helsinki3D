# Publishing

| Workflow | When | What |
|---|---|---|
| `ci.yml` | pull requests, pushes to branches | checks the areas, runs the tests, builds the site, starts it in a browser |
| `deploy.yml` | push to `main` | the same checks, then publishes to GitHub Pages |
| `data-refresh.yml` | Mondays, or by hand | new data → pull request; news that needs a person → issue |

## Two settings, once

1. **Settings → Pages → Source: GitHub Actions.** Then run **Deploy** by hand once (Actions → Deploy → Run workflow). On
   GitHub's free plan, Pages needs a public repository.
2. **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests.** The weekly refresh needs
   it to open its pull request.

There are no keys or secrets: every source is open.

## Anywhere else

`npm run build` makes `dist/`, plain files that work in any folder of any web server. About 50 MB, of which a visitor
loads only what they look at. Serve it over https, or browsers block the live feeds.

## Going back

Revert the commit on `main`; the deploy workflow publishes the previous state. An area can also be hidden at once by
setting its `status` to `draft`.
