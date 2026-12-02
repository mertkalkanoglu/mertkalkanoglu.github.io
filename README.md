# mertkalkanoglu.github.io (domain root)

Published from `kilito-ios/site-root/`. Serves only:
- `/.well-known/apple-app-site-association`: Universal Links for Kilito shared notes (`/kilito/n/*`).
- `/index.html`: redirect to `/kilito/`.

The Kilito site itself is the `kilito` repo (project page at `/kilito/`). Never add a `kilito/` folder here:
it would shadow that project page and break existing links.
