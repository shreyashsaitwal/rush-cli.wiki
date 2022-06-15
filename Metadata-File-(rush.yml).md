The metadata file, `rush.yml`, is the replacement of the App Inventor annotations like `DesignerComponent`, `UsesLibraries`, `UsesNativeLibraries`, and `UsesAssets`. It is written in YAML format and is responsible for defining your extension's metadata like its name, description, dependencies, and assets it requires, etc.

## Supported Fields

Field name | Is required? | Description
---|---|---
name | ✔️ | The name of your extension
description | ✔️ | User-facing description of your extension.
homepage |  | Your extensions homepage (could be an URL to your extension's website, documentation page, etc.)
license |  | The license agreement for the end-users of the extension. This could be a remote URL or path to the local license file relative to the project root.
min_sdk |  | Minimum Android SDK level required by your extension.
deps |  | The dependencies (libraries) of your extension.<br>**Note:** Entries must be defined in the YAML list format.
version.name |  | The version name of the current version of your extension.
version.number | ✔️ | The version number of the current version of your extension. If you want to auto-increment the version number with every release build, use `auto` as a value.
assets.icon |  | Your extension's icon. Could be an image or an URL to a remote image. The icon should be available inside the assets directory if it's not an URL.
assets.other |  | The assets required by your extension. Defined assets must be available inside the assets directory.<br>**Note:** Entries must be defined in the YAML list format.
build.release.optimize |  | Indicates whether your extension should be optimized or not when you generate a release build of your extension.<br>Default value: `false`.
build.kotlin.enable | | Enables Kotlin support for your extension. Read more [here](https://github.com/shreyashsaitwal/rush-cli/wiki/Kotlin-Language).
build.desugar.enable | | Enables code desugaring which lets you use Java 8 language features, like lambda expressions, in your extensions. Supported language features are listed [here](https://github.com/shreyashsaitwal/rush-cli/wiki/Supported-Java-8-language-features).<br>Default value: `false`.
build.desugar.desugar_deps | | Enables code desugaring for your extension's dependencies. Set this to true if you encounter [such errors](https://github.com/shreyashsaitwal/rush-cli/issues/18#issue-890278134) while building.<br>Default value: `false`.

## IDE Support

You can enable IntelliSense features like auto-complete and syntactic error reporting in the following IDEs:

> **Note**: Auto-completion might not work for some recently added fields, like `build.kotlin` and `build.desugar`.

* ### IntelliJ IDEA
  1. Open **`Settings`**.
  2. Go **`Languages & Frameworks`** > **`Schemas and DTDs`** > **`JSON Schema Mappings`**.
  3. Click on the **`+`** icon.

     <img src="https://media.discordapp.net/attachments/794984374101213207/857310709725397042/intellij.PNG" width=500 />
  4. Then select **`New Schema`**.
  5. Give the schema a name, and in **`Schema file or URL`** paste the below URL:
     
     ```
     https://raw.githubusercontent.com/shreyashsaitwal/rush-cli/main/schema/rush.json
     ```
   6. Then click on the other **`+`** icon, then select **`Add file`** and type **`rush.yml`**.
      
      <img src="https://media.discordapp.net/attachments/794984374101213207/857318077456580658/intellij2_LI.jpg" width=500 />
   
   7. Click **`OK`**

* ### Visual Studio Code
  1. Install [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) extension.
  2. Open **`settings.json`** file.
  3. Copy and paste the following to it:
     
     ```.json
     "yaml.schemas": {
       "https://raw.githubusercontent.com/shreyashsaitwal/rush-cli/main/schema/rush.json": "rush.yml",
     },
     ```
