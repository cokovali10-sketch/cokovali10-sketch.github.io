# NEX — portfolio site

Source for <https://cokovali10-sketch.github.io/>.

Single-page static site: no build step, no framework. `index.html` holds the
markup and design tokens, `style.css` the layout, `script.js` the interactions
(scroll reveal, active nav, hero scene, animated counters).

## Develop

Any static server works:

```bash
python -m http.server 8080
# open http://localhost:8080
```

## Deploy

Pushing to `main` triggers `.github/workflows/deploy.yml`, which uploads the
repository root to GitHub Pages. A `push` to `master` will not deploy — the
default branch is `main`.

## Contact form

The form posts to [FormSubmit](https://formsubmit.co/), which forwards to
`cokovali10@gmail.com` without exposing a backend. The first submission from a
new address triggers a one-time activation email.

## License

MIT — see [LICENSE](LICENSE).