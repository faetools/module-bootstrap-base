---
tagline: Bootstrap's Sass sources, for a Hugo site to configure
---
Mounts the Sass sources of [Bootstrap](https://github.com/twbs/bootstrap/) at `assets/css/bootstrap`, bundled by [module-css-bundler](https://github.com/faetools/module-css-bundler).

Bootstrap is a Hugo module of its own, pinned in `go.mod` and vendored in `_vendor`, so a dependency update moves it to the next release.

This module loads none of Bootstrap by itself, so that a site can configure it first. [module-bootstrap](https://github.com/faetools/module-bootstrap) loads all of it, with its defaults. Neither has Bootstrap's JavaScript.
