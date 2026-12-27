# herbyraynaud-redirect

Sends every request for `herbyraynaud.com` to the same path on
[wesourcery.com](https://wesourcery.com), the blog and portfolio
([source](https://github.com/hraynaud/hraynaud.github.io)).

GitHub Pages serves `404.html` for any path that doesn't exist, so deep links redirect too
and keep their path, query and fragment. Without JavaScript, visitors land on the home page.
