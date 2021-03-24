The metadata file, `rush.yml`, is the replacement of the App Inventor annotations like `DesignerComponent`, `UsesLibraries`, `UsesNativeLibraries`, and `UsesAssets`. It is written in YAML format and is responsible for defining your extension's metadata like its name, description, dependencies, and assets it requires, etc.

## Supported Fields

Field name | Is required? | Description
---|---|---
name | ✔️ | The name of your extension
description | ✔️ | User-facing description of your extension.
homepage |  | Your extensions homepage (could be an URL to your extension's website, documentation page, etc.)
license_url | ❌ | The URL to your extension's license. <br>If you want to use a local copy of a license by adding the `LICENSE` file (with the exact same name) to the root of your project. 
min_sdk | ❌ | Minimum Android SDK level required by your extension.
deps | ❌ | The dependencies (libraries) of your extension.<br>**Note:** Entries must be defined in the YAML list format.
native_deps | ❌ | The native dependencies (libraries) of your extension.<br>**Note:** Entries must be defined in the YAML list format.
version.name | ❌ | The version name of the current version of your extension.
version.number | ✔️ | The version number of the current version of your extension. If you want to auto-increment the version number with every release build, use `auto` as a value.
assets.icon | ❌ | Your extension's icon. Could be an image or an URL to a remote image. The icon should be available inside the assets directory if it's not an URL.
assets.other | ❌ | The assets required by your extension. Defined assets must be available inside the assets directory.<br>**Note:** Entries must be defined in the YAML list format.
release.optimize | ❌ | Indicates whether your extension should be optimized or not when you generate a release build of your extension.<br>Deafults to `false`.