For current public versions of the binaries, make sure JCenter is included as a source repository at the project level, and add the dependencies you need in module-level (app) build scripts, similar to the following:

```groovy
repositories {
	jcenter()
}

dependencies {
    // base OData engine:
    compile group: 'com.microsoft.services', name: 'odata-engine-core', version: '0.11.1'

    // for Android:
    compile group: 'com.microsoft.services', name: 'odata-engine-android-impl', version: '0.11.1', ext:'aar'

    // for JVM:
    compile group: 'com.microsoft.services', name: 'odata-engine-jvm-impl', version: '0.11.1'

    // choose the services/SDKs you need:
    compile group: 'com.microsoft.services', name: 'outlook-services', version: '0.11.1'
    compile group: 'com.microsoft.services', name: 'discovery-services', version: '0.11.1'
    compile group: 'com.microsoft.services', name: 'directory-services', version: '0.11.1'
    compile group: 'com.microsoft.services', name: 'file-services', version: '0.11.1'
    compile group: 'com.microsoft.services', name: 'sharepoint-services', version: '0.11.1', ext:'aar'

    // ADAL
    compile (group: 'com.microsoft.aad', name: 'adal', version: '1.0.9') {
         exclude group: 'com.android.support'   // if already included elsewhere
    }
}
```