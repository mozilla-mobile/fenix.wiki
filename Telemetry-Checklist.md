## Creating a Glean Telemetry Event
If adding a new Glean event, follow these steps:
1. Create an event in [metrics.yaml](https://github.com/mozilla-mobile/fenix/blob/master/app/metrics.yaml) and do a project rebuild to generate the event
2. Create an event object in [Metrics.kt](https://github.com/mozilla-mobile/fenix/blob/master/app/src/main/java/org/mozilla/fenix/components/metrics/Metrics.kt#L28)
3. Record it and its KEYS inside of [GleanMetricsService.kt](https://github.com/mozilla-mobile/fenix/blob/master/app/src/main/java/org/mozilla/fenix/components/metrics/GleanMetricsService.kt#L65-L68)
4. Send the event from the proper place in the code with `context.components.analytics.track(EVENT)`
5. Create a pull request
6. Submit a data review ([example found here](https://github.com/mozilla-mobile/fenix/pull/5266#issuecomment-530933813))
7. Update the [metrics.yaml](https://github.com/mozilla-mobile/fenix/blob/master/app/metrics.yaml#L18) with the data review
9. Add a Glean Annotation to your metric see steps [here](https://github.com/mozilla-mobile/fenix/wiki/Add-a-Glean-Annotation-for-an-event).

A full example of adding an event with keys can be found [here](https://github.com/mozilla-mobile/fenix/pull/5107/files)

## Creating a Leanplum Telemetry Event
If adding a new Glean event, follow these steps:
1. Create an event in [metrics.yaml](https://github.com/mozilla-mobile/fenix/blob/master/app/metrics.yaml) and do a project rebuild to generate the event
2. Create an event object in [Metrics.kt](https://github.com/mozilla-mobile/fenix/blob/master/app/src/main/java/org/mozilla/fenix/components/metrics/Metrics.kt#L28)
3. Track the event in [LeanplumMetricsService.kt](https://github.com/mozilla-mobile/fenix/blob/master/app/src/main/java/org/mozilla/fenix/components/metrics/LeanplumMetricsService.kt#L18-L30)
4. If you do **not** want the event tracked in Glean, add it to the [list of untracked events](https://github.com/mozilla-mobile/fenix/blob/master/app/src/main/java/org/mozilla/fenix/components/metrics/GleanMetricsService.kt#L363-L369) in GleanMetricsService.kt
5. Document the event in [mma.md](https://github.com/mozilla-mobile/fenix/blob/master/docs/mma.md) 
6. Send the event from the proper place in the code with `context.components.analytics.track(EVENT)`
7. Create a pull request
8. Submit a data review ([example found here](https://github.com/mozilla-mobile/fenix/pull/5266#issuecomment-530933813))
9. Update the [mma.md](https://github.com/mozilla-mobile/fenix/pull/4626/files#diff-278a78ddf9db919cb331ab86332d5f08R222) with the data review