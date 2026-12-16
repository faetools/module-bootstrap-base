# module-bootstrap-base

Mounts the Sass sources of [Bootstrap](https://github.com/twbs/bootstrap/) at `assets/css/bootstrap`, bundled by [module-css-bundler](https://github.com/faetools/module-css-bundler).

Bootstrap is a Hugo module of its own, pinned in `go.mod` and vendored in `_vendor`, so a dependency update moves it to the next release.

## Usage

Load Bootstrap with `@use`, and configure it in the same rule:

```scss
@use "bootstrap/bootstrap" with (
  $enable-smooth-scroll: true
);
```

The example site in `exampleSite` loads all of it.
