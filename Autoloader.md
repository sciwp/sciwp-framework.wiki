The Autoloader is responsible for automatically including the referenced classes or files. This component is used by both the the plugins created with the framework and the framework itself, also allowing the use of namescapes.

Este componente permite incluir automáticamente aquellas clases referenciadas tanto en los plugins creados como en el código del framework. El autoloader también posibilita el uso de espacios de nombres sin colisiones, guaranteeing a different root namespace for each plugin.

## How the Autoloader works

By using the autoloader, only the referenced files are loaded into the scripts, improving the performance, reducing the server load and allowing to code in a more dynamic way.

When you add a plugin to Wormvc, the framework will search in the wormvc config file or in the main plugin file for the plugin namespace and for the folder where the code is placed. All references to a class using the root plugin namespace will be processed by the Autoloader.

### The plugin namespace

The use of a root namespace is mandatory, preventing the bad practice of avoiding using namespaces in something which can have lots of function or class names namescollisions like the WordPress Plugins.

The autoloader will obtain the plugin namespace based on these priorities:

1. First, Wormvc will search for the namespace in the plugin your-plugin/config.php file, under the namespace option.
2. Then it will search forthe namespace that the your-plugin/main.php file is using.
3. If no namespace was found, the namespace will default to the plugin folder name.

Don't worry about the wormvc files when you update the namespace. The framework will replace the namespace name in the framework files for you, so feel free to change it at any time, but don't forget to update your plugin files if they still use the old namespace.

### The plugin folder structure

## How to configure the Autoloader

## How to use the Autoloader


