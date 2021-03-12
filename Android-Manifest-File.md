# Overview
Just like an Android Archive (AAR) library, Rush also lets you define Android manifest tags required by your extension inside an `AndroidManifest.xml`. It hence reduces the overhead of having to use annotations like `UsesServices`, `UsesActivities`, etc to Android manifest tags.

# Supported tags
* [`<uses-permission>`](https://developer.android.com/guide/topics/manifest/uses-permission-element)
* [`<application>`](https://developer.android.com/guide/topics/manifest/application-element)
  * [`<activity>`](https://developer.android.com/guide/topics/manifest/activity-element)
  * [`<activity-alias>`](https://developer.android.com/guide/topics/manifest/activity-alias-element)
  * [`<meta-data>`](https://developer.android.com/guide/topics/manifest/meta-data-element)
  * [`<provider>`](https://developer.android.com/guide/topics/manifest/provider-element)
  * [`<receiver>`](https://developer.android.com/guide/topics/manifest/receiver-element)
  * [`<service>`](https://developer.android.com/guide/topics/manifest/service-element)
  * [`<uses-library>`](https://developer.android.com/guide/topics/manifest/uses-library-element)