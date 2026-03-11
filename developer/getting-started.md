---
description: Learn how to use the API to create custom tools for Comparator
icon: rocket-launch
metaLinks:
  alternates:
    - https://app.gitbook.com/s/xit1Cd4KHyyEJaEXNbHp/developer/getting-started
---

# Getting Started

The Comparator API lets you register custom tools that the AI agent can call during conversations.

{% stepper %}
{% step %}
### Add the API dependency

{% tabs %}
{% tab title="Gradle (Kotlin)" %}
{% code title="build.gradle.kts" %}
```kts
dependencies {
    compileOnly("io.github.fletchly:comparator-api:1.0.0")
}
```
{% endcode %}
{% endtab %}

{% tab title="Gradle (Groovy)" %}
{% code title="build.gradle" %}
```groovy
dependencies {
    compileOnly 'io.github.fletchly:comparator-api:1.0.0'
}
```
{% endcode %}
{% endtab %}

{% tab title="Maven" %}
{% code title="pom.xml" %}
```xml
<dependency>
    <groupId>io.github.fletchly</groupId>
    <artifactId>comparator-api</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```
{% endcode %}
{% endtab %}
{% endtabs %}

The dependency should be `compileOnly`/`provided` since Comparator ships the API at runtime, meaning you don't need to bundle it in your plugin jar.
{% endstep %}

{% step %}
### Add Comparator as a Paper dependency

In your `paper-plugin.yml`, declare Comparator as a dependency so it loads before your plugin:

{% code title="paper-plugin.yml" %}
```yml
dependencies:
  server:
    Comparator:
      load: AFTER
      required: true
```
{% endcode %}

This ensures your plugin is initialized and its event listener registered before Comparator enables and fires `ToolRegistrationEvent`.
{% endstep %}

{% step %}
### Exclude Kotlin from your shadow JAR

If you use the Shadow plugin to bundle your dependencies, you must exclude Kotlin from the output JAR. Comparator already bundles Kotlin, and having two copies causes a classloader conflict at runtime.

```kotlin
shadowJar {
    dependencies {
        exclude(dependency("org.jetbrains.kotlin:.*"))
    }
}
```

{% hint style="info" %}
**Why this matters**

Paper loads each plugin in its own classloader. If your JAR contains Kotlin and Comparator's JAR also contains Kotlin, they are treated as different classes — even though they're identical. This causes a `LinkageError` when your plugin interacts with any Comparator API that uses Kotlin types in its signature (such as `tool()`). Excluding Kotlin from your JAR forces your plugin to resolve those classes through Comparator's classloader instead, keeping everything consistent.
{% endhint %}
{% endstep %}
{% endstepper %}

From here, head over to the [API docs](https://fletchly.github.io/comparator/) or follow the guide for [creating-a-tool.md](creating-a-tool.md "mention").
