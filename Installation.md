Add the repository to Gradle:

```kotlin
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/KernelFreeze/HyKotlin")
   }
}
```

Add HyKotlin as a Gradle dependency:

```kotlin
dependencies {
    implementation("dev.celestelove:hykotlin:0.2.2+kotlin.2.3.0")
}
```

Then declare it in your plugin manifest:

```json
{
  "Name": "YourPlugin",
  "Dependencies": {
    "HyKotlin": ">=0.2.2+kotlin.2.3.0"
  }
}
```