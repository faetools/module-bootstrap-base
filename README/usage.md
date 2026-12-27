Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-bootstrap-base
```

Load Bootstrap with `@use` in a stylesheet of the site, such as `assets/css/bootstrap.scss`, and configure it in the same rule:

```scss
@use "bootstrap/bootstrap" with (
  $enable-gradients: false
);
```

The example site in `exampleSite` loads all of it.

Bootstrap 6 is still an alpha release for now. It renames classes of Bootstrap 5: `alert theme-success` was `alert alert-success`.
