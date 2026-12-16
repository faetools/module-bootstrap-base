# module-bootstrap-base

Mounts the Sass sources of [Bootstrap](https://github.com/twbs/bootstrap/) at `assets/css/bootstrap`, bundled by [module-css-bundler](https://github.com/faetools/module-css-bundler).

Bootstrap is a Hugo module of its own, pinned in `go.mod` and vendored in `_vendor`, so a dependency update moves it to the next release.

## Usage

Load Bootstrap with `@use`, and configure it in the same rule:

```scss
@use "bootstrap/bootstrap" with (
  $enable-gradients: false
);
```

The example site in `exampleSite` loads all of it.

## Smooth scrolling

Bootstrap 6 leaves smooth scrolling off. `assets/css/smooth-scroll.scss` turns it on, except on pages whose forms have 7 or more fields: the popup of a required field does not show with smooth scrolling. module-css-bundler adds it to every site that imports this module.
