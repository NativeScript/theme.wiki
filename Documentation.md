# Theme

NativeScript’s [styling infrastructure](https://docs.nativescript.org/ui/styling) makes it possible to create and use CSS themes for your native applications, much like you would use a framework like Bootstrap on the web.

As of NativeScript version 2.3, all new NativeScript apps ship with a core theme preinstalled. The theme includes two color schemes, light and dark, as well as a series of convenience class names to help you build elegant user interfaces quickly.

The theme is under active development. If you discover any issues please report them at <https://github.com/nativescript/theme/issues>.

* [Installing](#installing)
* [Class Names](#class-names)
* [Contributing](#contributing)

## Installing

All new NativeScript apps ship with the NativeScript core theme installed, however, you may wish to install the theme in an older application, or an app that has had the theme uninstalled. To do so, start by installing the theme from npm using the `npm install` command:

```
npm install nativescript-theme-core --save
```

The install process downloads the necessary files from npm, and then moves the appropriate CSS files from your project’s `node_modules` folder to your project’s `app` folder. When the install completes, add one of the following lines to your app’s `app.css` file, depending on which color scheme you prefer:

``` CSS
/* Include this line for the light color scheme */
@import '~/css/core.light.css';

/* Include this line for the dark color scheme */
@import '~/css/core.dark.css';
```

Importing the theme alone will not have any affect on your application. In order to use the theme, you’ll have to start applying the theme’s class names to UI elements in your app.

## Class Names

See https://github.com/NativeScript/theme/wiki/Class-Names.

## Contributing

The NativeScript core theme is open source and available on GitHub at <https://github.com/NativeScript/theme>. Issues and contributions are welcome!