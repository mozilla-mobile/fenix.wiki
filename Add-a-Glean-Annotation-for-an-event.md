## Creating a Glean annotation for a telemetry event

After your PR for the new Glean events is approved, follow these steps:

1. Fork the [Glean Annotations](https://github.com/mozilla/glean-annotations) repository.
2. For each metric you are adding, create a new directory if doesn't exists [/annotations/fenix/metrics/](https://github.com/mozilla/glean-annotations/tree/main/annotations/fenix/metrics/)`YOUR_METRIC_NAME/README.md`, adding the appropriate category tag, it should be from our [GitHub features/* labels](https://github.com/mozilla-mobile/fenix/labels?q=Feature).

**For example**: For the metric `activation.activation_id` the directory should be `annotations/fenix/metrics/activation.activation_id/README.md `
```
---
tags:
  - Privacy&Security
---
```
If the metric fits multiple tags, please feel free to add it under the `tag` section:

```
---
tags:
  - Settings
  - MainMenu
---
```

3. Create a pull request with your changes, see example [here](https://github.com/mozilla/glean-annotations/pull/77/files).

