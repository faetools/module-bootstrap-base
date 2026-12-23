Load Bootstrap with `@use`, and configure it in the same rule:

```scss
@use "bootstrap/bootstrap" with (
  $enable-gradients: false
);
```

The example site in `exampleSite` loads all of it.
