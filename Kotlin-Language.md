With Rush v1.2.0, extension developers get first-class Kotlin language support in Rush! You can:
  * Write your extensions in pure, idiomatic Kotlin
  * Use libraries written in Kotlin in new or existing extensions
  * Interop Kotlin in your existing extensions

## Table of contents
* [Creating new extensions in Kotlin](https://github.com/shreyashsaitwal/rush-cli/wiki/Kotlin-Language#creating-new-extensions-in-kotlin)
* [Enabling Kotlin in existing extensions](https://github.com/shreyashsaitwal/rush-cli/wiki/Kotlin-Language#enabling-kotlin-in-existing-extensions)
* [Frequently asked questions](https://github.com/shreyashsaitwal/rush-cli/wiki/Kotlin-Language#frequently-asked-questions)

## Creating new extensions in Kotlin
1. Fire up your terminal and `cd` into the directory you wish to create an extension.
2. Run `rush create <ext_name>`.
3. Enter the extension info in shown prompts and then select Kotlin as the extension's language.
  
   <img src="https://media.discordapp.net/attachments/794984374101213207/857214532752506920/kotlin.PNG" width="600" />

4. Hit enter and voila! Your extension is created.

## Enabling Kotlin in existing extensions
1. In your extension's metadata file (`rush.yml`), add the following:
  
   ```.yaml
   build:
     kotlin:
       enable: true
   ```
2. Then, open the `proguard-rules.pro` file and replace the whole file with this:
   ```.pro
   -keep public class <your_ext_package>.* {
     public *;
   }
   -keeppackagenames gnu.kawa**, gnu.expr**

   -optimizationpasses 4
   -allowaccessmodification
   -mergeinterfacesaggressively

   -repackageclasses '<your_ext_name>/repack'
   -flattenpackagehierarchy
   -dontpreverify
   ```
    **Note:** Make sure to replace `<your_ext_package>` (on the 1st line from the top) with your extension's actual package name.<br>
   **Note:** Make sure to replace `<your_ext_name>` (on the 3rd line from the bottom) with your extension's actual name.

3. Done! You're now ready to use libraries written in Kotlin and/or mixing Kotlin code with the existing Java code. 
   
   3.1. Build the extension like how you'd normally using the `rush build` command and when you're ready to ship the extension use `rush build -r` to reduce the size of your extension.
  

## Frequently asked questions

1. Why is the extension size so big when built without `-r` flag?<br>
   **Ans:** This is because AI2 doesn't have native support for Kotlin yet. And because of this, Rush needs to include the Kotlin Standard library with every extension that uses Kotlin (or libraries written in Kotlin). Although, is a solution for this problem. Passing the release flag (`-r`) or the optimize flag (`-o`) while building will shrink your extension's size by almost 99% by removing all the unnecessary stuff from the Kotlin Standard library.

2. Why does the compilation takes so long?<br>
   **Ans:** That's just how Kotlin compiler works, unfortunately. In most cases, it's way too slower than Java compiler (with some exceptions). There's not much that can be done which will improve the performance significantly, but if you think improvements can be done, I', always open to suggestion and PRs! 😃
   *Tip:* You can reduce the build time by some margin by optimizing the extension (with `-o`) on every build. Unlike the release flag (`-r`), this doesn't invalidates the build caches, but optimized the Kotlin Standard library reducing the overall time required by steps such dexing.

3. Can I use all the APIs of Kotlin Std. library in extension?<br>
   **Ans:** Yes, you can!