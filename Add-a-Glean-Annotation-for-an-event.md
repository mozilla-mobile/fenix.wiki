## Creating a Glean annotation for a telemetry event

After your PR for the new Glean events is approved, follow these steps:

1. Clone [Glean Annotations](https://github.com/mozilla/glean-annotations) repository.
2. For each metric you are adding, create a new directory if doesn't exits [/annotations/fenix/metrics/](https://github.com/mozilla/glean-annotations/tree/main/annotations/fenix/metrics/)`YOUR_METRIC_NAME/README.md`, adding the appropriate category tag, it should be from our [GitHub features/* labels](https://github.com/mozilla-mobile/fenix/labels?q=Feature).

**For example**: For the metric `activation.activation_id` the directory should be `annotations/fenix/metrics/activation.activation_id/README.md `
```
---
tags:
  - Privacy&Security
---

This is a stub commentary for the `activation.activation_id` metric: please feel free to edit (read the
[contributing guidelines](https://github.com/mozilla/glean-annotations/blob/main/CONTRIBUTING.md)
if you haven't done this before)

```
If the metric fits multiple tags, please feel free to add it under the `tag` section:

```
---
tags:
  - Settings
  - MainMenu
---

This is a stub commentary for the `activation.activation_id` metric: please feel free to edit (read the
[contributing guidelines](https://github.com/mozilla/glean-annotations/blob/main/CONTRIBUTING.md)
if you haven't done this before)

```

3. Edit the  generic comment at the bottom, with one that describes your new event.
4. Create a pull request with your changes, see a full example [here](https://github.com/mozilla/glean-annotations/pull/53/files).
