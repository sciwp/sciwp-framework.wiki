Wormvc includes an activation service where you can check the PHP and the WordPress version and allow or disallow the plugin installation if it does not meet the requirements. You can also add checks for plugin dependencies and add custom activation rules and messages.

## Main activation service configuration
Yoou can add the basic activation requirements using the config array inside the `plugin/config.php` file, under the **activation** section.

### How to set the required WordPress version

To set the required WordPress version, open the `plugins/config.php` file and locate the **activation['wordpress']** option array. Here you can set three options:

* **enabled (boolean):** Set to true or false to enable or disable the WordPress version check.
* **version (string):** Set here the required WordPress version required by yout plugin.
* **message (boolean):** Configure the message that will be displayed in case WordPress is not updated to the required version. You can use the %1$s and the the %2$s variables in the string, which will be replaced by the plugin name and the required WordPress version respectively.

Here is an example of the the php activation configuration:

```
'wordpress' => [
  'enabled' => false,
  'version' => '4.6',
  'message' => __('The %1$s plugin requires the %2$s WordPress version or greater.', 'text-domain'),
],
```
Replace **text-domain** by the text domain you are using in your plugin, if any.

You can also use a shorthand configuration and just set the **activation['wordpress']** value to the required WordPress version.

```
'wordpress' => '4.6',
],
```
Using this shorthand, the framework will set a default error mesage.

If the **activation['wordpress']** is not configured, the framework will not check for the WordPress version.

### How to set the required PHP version

To set the required PHP version, open the `plugins/config.php` file and locate the **activation['php']** option array. Here you can set three options:

* **enabled (boolean):** Set to true or false to enable or disable the PHP version check.
* **version (string):** Set here the required PHP version required by yout plugin.
* **enabled (boolean):** Configure the message that will be displayed in case PHPis not updated to the required version. You can use the %1$s and the the %2$s variables in the string, which will be replaced by the plugin name and the required PHP version respectively.

Here is an example of the the php activation configuration:

```
'php' => [
  'enabled' => true,
  'version' => '7.1',
  'message' => __('The %1$s plugin requires PHP version %2$s or greater.', 'text-domain'),
],
```
Replace **text-domain** by the text domain you are using in your plugin, if any.

You can also use a shorthand configuration and just set the **activation['php']** value to the required PHP version.

```
'php' => '7.1',
],
```
Using this shorthand, the framework will set a default error mesage.

If the **activation['php']** is not configured, the framework will not check for the PHP version when the plugin is enabled.

### How to set the required Plugins

## Custom activation rules