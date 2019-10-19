The Autoloader is responsible for automatically including the referenced classes. This component is used by both the plugins created with the framework and the framework itself, also allowing the use of namescapes, which should be a must when building plugins for any application.

## How the Autoloader works

By using the autoloader, only the referenced files are loaded into the scripts, improving the performance, reducing the server load and allowing to code in a more dynamic way.

When you add a plugin to Wormvc, the framework will search in the framework config file or in the main plugin file for the plugin namespace and for the folder where the code is placed. All references to a class using the root plugin namespace will be processed by the Autoloader.

### The plugin namespace

The use of a root namespace for each plugin is mandatory, preventing class name collisions.

The autoloader will obtain the plugin namespace based on these priorities:

1. First, Wormvc will search for the namespace in the plugin `plugin/config.php` file, under the namespace option.
2. If not found, then it will search for the namespace that the `plugin/main.php` file is using.
3. If no namespace was found, the namespace will default to the plugin folder name.

Don't worry about the wormvc files when you update the namespace. The framework will replace the namespace name in the framework files for you, so feel free to change it at any time, but don't forget to update your plugin files if they still use the old namespace.

### The plugin folder structure

To better organize the code, the plugin code must be placed in the main plugin folder, which is `plugin/app` by default. It's also possible to organize the code in modules by using the plugin modules folder, which is `plugin/modules` by default.

Wormvc will not search for files in other folder unless you manually configure the routes to the files or folders matching the namespaces defined in the `plugin/config.php` file, under the **autoload** array.

### Folder structure convention

For the autoloader to work properly, the folder structure should match the namespace structure, as in many other frameworks.

For example, the class `MyPlugin\App\Models\House` will match the file `MyPlugin/App/Models/House.php`.

In case the class is into a module in the modules folder, the autoloader will also search for it. For example, the class `MyPlugin\MyModule\Models\House` should match the file `MyPlugin/MyModule/Models/House.php`. As you can see, the **modules** folder names is skipped.

### File names convention

The class name must always match the file names. So for example, the file name for the class House should be House.php. However, the extension .class.php will also be allowed and it can be even required if you use reflexive autoloading.

### Reflexive autoloading

This is a unique feature of this framework which allows you to place any class file into any folder by just defining the class name and the full namespace structure in the file class name.

For example, the file `House.Models.App.class.php` will match the class **\App\Models\House** and can be placed into any folder. The framework will search for the file in all folders until it is found, but just in the first run, as the folder will be saved in the autoloading cache if the cache is enabled.

### Autoloader caching

The autoloader cache will keep a record of all the classes and the files matching them in a file. This is very useful when loading files in a reflexive way. To chear the autoloading cache, you can set the **rebuild** option to true in the `plugin/config.php` file or just delete the `plugin/cache/autoload.cache.php` file.

### Autoloading routes

It's also possible to define autoloading routes in the `plugin/config.php` file as pairs of class names or namespace structures and files or folders. You can set routes for specific files or for all the files matching a namespace, useful when you want to add third party libraries. See below how to do it.

## How to configure the Autoloader

You can configure the autoloader using the configuration array in the `plugin/config.php` file. Here are some of the relevant options related to the Autoloader:

* **rebuild: boolean**: Forces a Wormvc namespace update in the Wormvc core code in the next run if set to true. This is a dev option and is extremely recommended to keep this options to false after the namespace is replaced, even if you are just creating your plugin in your local.
* **namespace: string**: The plugin namespace. The plugin will automatically trigger a rebuild if this namespace is updated.
* **folders['main']: string**: The autolaoder will look for files into this folder. This is the main folder where your plugin code should be placed.
* **folders['modules']: string**: You can also split your code in several modules placed into this folder. Each folder inside the modules folder will be considered as a module. The autoloader will also look for files in the modules.
* **autoloader['cache']: boolean**: Enable sor disables the reflexive autoloading. It's recommended to keep this option to true for a better performance if the reflexive autoloading is enabled.
* **autoloader['reflexive']: boolean**: Enables or disables the reflexive autoloading.

### How to add routes to the autoloader

You can configure autoloading routes manually by using the autoload array in the `plugin/config.php` file. Both the folder names and the file names are relative to the plugin folder. Here is an example:

```
autoload [
  'Manual\Test' => 'App/Example/Test',
  'ThirdParty\Library' => 'Libraries/CustomLibrary',
]
```

In the example above, the class `Manual\Test` matches a class and the autoloader will search for it in the `App/Example/Test.php` file. In the next example, the `hirdParty\Library` route matches a namespace and the framework will search for all classes in this namespace in the `Libraries/CustomLibrary` directory, overwriting the default folder structure configuration.

You can specify any folder in the plugin, so in this case you are not limited to the main or the modules folder.

### How to add libraries to the autoloader

It's possible to include libraries which use their own namespaces using the autoload array. To add libraries to the autoloader you can, for example, create a libraries folder inside the plugin folder and place the libraries there. Then, justa add the routes to the autoload array:

```
autoload [
  great\script' => 'libraries/script'
  great\library' => 'libraries/greatlibrary',
]
```

In the example above, the class **great\script** will match the `libraries/script.php` file, and the namespace **great\library** will march the `libraries/greatlibrary` folder, trying to locate all class of future requests to the **great\library** in this folder.

You can specify any folder in the plugin, so in this case you are not limited to the main or the modules folder.