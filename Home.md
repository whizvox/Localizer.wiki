## Localizer Wiki

Welcome one and all! Do you want an easy way to internationalize your software with Java? Then Localizer is for you!

### How to Use

You'll first need an `AbstractLocalizer` object. You immediately have two options for how to save and load languages: The `MultiSourceLocalizer` and the `DirectoryBasedLocalizer`.

**`DirectoryBasedLocalizer`**

*An example can be found at [`me.whizvox.localizer.example.DirectoryExample`](https://github.com/whizvox/Localizer/blob/master/src/test/java/me/whizvox/localizer/example/DirectoryExample.java).*

If you want all of your languages stored as separate files in a single directory, then this will be your Localizer of choice.