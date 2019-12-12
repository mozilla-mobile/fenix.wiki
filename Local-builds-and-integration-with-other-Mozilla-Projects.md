# Testing With Custom Android Components

It's possible to test Fenix with a custom set of Android Components. This is useful if you need to make changes to the underlying dependency methods. To do this, follow the guide to [testing custom Android Components inside an app](https://github.com/mozilla-mobile/android-components/blob/master/docs/contribute/components_inside_app.md).

# Testing with Custom Application Services

It's also possible to test Fenix with a custom Application Services dependency. This library sits behind several Android Components features and you might want to make changes to it to alter how these Android Components function. To do this, follow this guide on [working with the Reference Browser](https://github.com/mozilla/application-services/blob/master/docs/howtos/working-with-reference-browser.md). All of the same things apply to using it with Fenix.

# Testing with Custom GeckoViews

As is, Fenix gets its GeckoView rendering engine from Mozilla's Maven server. You can update the version of GeckoView at ```buildSrc/src/main/java/Gecko.kt``` using package versions obtained from ```https://maven.mozilla.org/maven2/?prefix=maven2/org/mozilla/geckoview/```. Alternatively, one may build one's own GeckoView package and install it to MavenLocal. [Those instructions are here](https://mozilla.github.io/geckoview/tutorials/geckoview-quick-start#include-geckoview-as-a-dependency).