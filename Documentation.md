# Theme

NativeScript’s [styling infrastructure](https://docs.nativescript.org/ui/styling) makes it possible to create and use CSS themes for your native applications, much like you would use a framework like Bootstrap on the web.

As of NativeScript version 2.3, all new NativeScript apps ship with a core theme preinstalled. The theme includes two color schemes, light and dark, as well as a series of convenience class names to help you build elegant user interfaces quickly.

* [Installing](#installing)
* [Class Names](#class-names)
* [Contributing](#contributing)

## Installing

All new NativeScript apps ship with the NativeScript core theme installed, however, should you wish to install the theme in an older application, or an app that has had the theme uninstalled, you can do so in two steps.

First, install the theme from npm using the `npm install` command:

```
npm install nativescript-theme-core --save
```

Next, add one of the following lines to your app’s `app.css` file:

``` CSS
/* Include this line for the light color scheme */
@import '~/css/core.light.css';

/* Include this line for the dark color scheme */
@import '~/css/core.dark.css';
```

## Class Names

## Contributing